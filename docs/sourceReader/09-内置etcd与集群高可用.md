# 内置 etcd 与集群高可用：pkg/etcd 全链路（启动、成员状态机、快照与加密轮换）

> 代码基准：`adrian@9058477d1ca155b1f5ea113dab2b08d30e7c6184`；核实日期：2026-12-09。范围：`pkg/etcd` 全部生产代码（etcd.go 1695 行、snapshot.go 1021 行、snapshot_controller.go 362 行、snapshot_handler.go 354 行、member_controller.go 135 行、metadata_controller.go 136 行、apiaddresses_controller.go 81 行、etcdproxy.go 107 行、s3/s3.go 603 行、s3/config_secret.go 126 行），外加托管装配 `pkg/cluster/managed.go`、加密配置 `pkg/secretsencrypt/config.go` 与 `pkg/server/handlers/secrets-encrypt.go`、`etcd-snapshot` 子命令（pkg/cli/etcdsnapshot、pkg/cli/cmds/etcd_snapshot.go）。上游 etcd 为 k3s fork，go.mod 锁 `github.com/k3s-io/etcd v3.7.4-k3s1`（本篇只引版本号，不引 fork 内部行号）。
>
> **记法**：`pkg/etcd/etcd.go` · `manageLearners`（1142）= 该文件第 1142 行是 `manageLearners` 的声明行；`manageLearners+25` = 相对声明行偏移 25 行（即第 1167 行）。锚点全部为**当前工作区真实行号**，可用 `grep -n` 复核。**分工**：集群加入/引导链路见 [04-节点加入与集群成员链路.md](04-节点加入与集群成员链路.md)（其 learner 晋升与踢出判据与本篇一致，不重复），server 总启动时序见 [03-主链路拆解-server启动到集群就绪.md](03-主链路拆解-server启动到集群就绪.md)，存储布局与 kine 见 [08-数据存储与状态管理.md](08-数据存储与状态管理.md)。

---

## 0. 结论速览

### 0.1 这一篇解决什么

`pkg/etcd` 是内置 etcd 数据库的"整机控制器"：对外实现 `managed.Driver` 接口，被 `pkg/cluster` 在 server 启动时装配；对内管四摊事——①把内嵌 etcd 进程拉起来（join/cluster-init 两种形态，加入细节见 04 篇）；②维护成员状态机（learner→voter 晋升、停滞 learner 驱逐、成员摘除与 tombstone）；③快照子系统（定时/手动保存、本地与 S3 保留策略、REST API、`etcd-snapshot` 子命令、恢复）；④secrets-encrypt 加密配置生成与轮换。它还挂了一组控制器把 etcd 真实状态投射回 Kubernetes（Node 注解、ETCDSnapshotFile、API 地址 EndpointSlice）。

### 0.2 关键结论、适用范围与不做什么

| # | 关键结论 | 证据 |
|---|---|---|
| 1 | **ETCD 是 managed.Driver 的内置实现**：`assignManagedDriver` 按"磁盘已初始化→无外部 Endpoint→显式 init/join 意图"判定选中它，其 `Start` 会阻塞到库就绪 | `pkg/cluster/managed.go` · `assignManagedDriver`（84）、`start+36`（65）、`pkg/etcd/etcd.go` · `ETCD`（109） |
| 2 | **etcd 进程由 `cluster()` 一次拼装**：成员列表/证书/TLS/压缩参数全在此传入，并带两个关键钩子——`e.config.ExtraEtcdArgs`（`--etcd-arg` 唯一落点）与 `e.Test`（启动自检门） | `pkg/etcd/etcd.go` · `cluster+35`（1061） |
| 3 | **learner 期有两道硬门闩**：`Test` 拒绝以 learner 身份过启动自检；bootstrap 数据在 learner 上只读不写 | `pkg/etcd/etcd.go` · `Test+11/+12`（209/210）、`pkg/cluster/storage.go` · `Save+52~+54`（117-119） |
| 4 | **learner 上限 k3s 不设置**：不传 `--max-learners`，etcd 默认 1；调宽唯一路径是 `--etcd-arg`（cmds→cli/server→daemons/config→etcd 四跳） | `pkg/cli/cmds/server.go:170`、`pkg/cli/server/server.go:175`、`pkg/daemons/config/types.go:230`、`pkg/etcd/etcd.go` · `cluster+35`（1061） |
| 5 | **Node 上 etcd 注解/标签的唯一写入者**是 metadata_controller，且只改本机 Node | `pkg/etcd/etcd.go` · `Register+1`（650）、`pkg/etcd/metadata_controller.go` · `handleSelf`（96） |
| 6 | **tombstone 是"被移除成员"的自救标记**：embed 侧写 `${data-dir}/db/etcd/tombstone`，下次启动 `Register` 检测到就备份旧库并要求带 `--server` 重加 | `pkg/executor/embed/etcd/etcd.go` · `StartETCD+34~+42`（54-62）、`pkg/etcd/etcd.go` · `Register+30~+41`（679-690）、`dbDir`（253） |
| 7 | **db handler（含快照 API）挂载早于 ETCD.Start 返回**：`initClusterAndHTTPS` 同步调 `registerDBHandlers`，/db/snapshot 在 etcd 起来前就已可路由 | `pkg/cluster/https.go` · `initClusterAndHTTPS+21`（114）、`pkg/cluster/managed.go` · `registerDBHandlers`（71） |
| 8 | **快照三入口同汇一处**：cron 定时、REST `POST /db/snapshot`、`k3s etcd-snapshot save` 最终都调 `ETCD.Snapshot` | `pkg/etcd/snapshot.go` · `setSnapshotFunction+2`（928）、`pkg/etcd/snapshot_handler.go` · `handleSave`（95）、`pkg/cli/etcdsnapshot/etcd_snapshot.go` · `save`（111）、`pkg/etcd/snapshot.go` · `Snapshot`（215） |
| 9 | **保留策略本地与 S3 各自独立执行**，默认各留 5 份，按"名称前缀+保留数"裁剪 | 默认值 `pkg/cli/cmds/server.go` · `defaultSnapshotRentention`（13，源码拼写少一个 e）；`--etcd-snapshot-retention` 的 `Value`（`pkg/cli/cmds/server.go:428`）、`--etcd-s3-retention` 的 `Value`（`pkg/cli/cmds/server.go:509`）；裁剪实现 `pkg/etcd/snapshot.go` · `snapshotRetention`（942）、`pkg/etcd/s3/s3.go` · `SnapshotRetention`（390）——两者本身不含默认值，`retention<1` 时直接不裁剪 |
| 10 | **快照恢复走 cluster-reset 一次性通道**：带 `--cluster-reset-restore-path` 时跳过 reset-flag 检查直接 `Reset` | `pkg/cluster/managed.go` · `start`（29）、`pkg/etcd/etcd.go` · `Reset`（320） |
| 11 | **secrets-encrypt 轮换是"加 key→Save→等全集群热加载→reencrypt 删旧 key"四步**，且先校验上一轮已完成才放行 | `pkg/server/handlers/secrets-encrypt.go` · `encryptionRotateKeys+2`（357）、`+28`（383）、`+36`（391） |
| 12 | **HA 的成员摘除只有一条路 `RemovePeer`**：手动注解、Node 删除、learner 驱逐最终都汇到它；"最后 voter 保护"会拒绝删除 | `pkg/etcd/etcd.go` · `RemovePeer+42`（1120）、`pkg/etcd/member_controller.go` · `sync`（41）、`onRemove`（111）、`pkg/etcd/etcd.go` · `trackLearnerProgress+41`（1297） |

**本篇不覆盖**：kine/SQLite 数据库与存储布局（见 [08-数据存储与状态管理.md](08-数据存储与状态管理.md)）；加入引导、token 与 bootstrap 对账（见 [04-节点加入与集群成员链路.md](04-节点加入与集群成员链路.md)）；TLS 证书签发体系（见 [12-证书体系与认证.md](12-证书体系与认证.md)）；flag 三级取值机制（见 [07-CLI与配置解析设计.md](07-CLI与配置解析设计.md)）；Raft 协议内部实现（上游 fork，按 `v3.7.4-k3s1` 引用）。

---

## 1. 生产视角：这些机制在实际集群里怎么表现

### 1.1 本节小结

内置 etcd 对运维者而言是**被托管**的：你不用（也不该）直接操作 etcd 客户端或数据目录，k3s 在 server 启动、定时、你敲 `k3s etcd-snapshot` / `k3s secrets-encrypt` 时替你把状态机推到底。本节把"生产里会碰到的五件事"（加入、快照保存、成员晋升、恢复、加密轮换）逐件拆成触发条件、可见结果、失败表现；第 2 节再落到每个函数。

### 1.2 生产步骤表（S1–S5）

| # | 生产环节 | 触发条件 | 用户可见结果 | 失败表现 |
|---|---|---|---|---|
| S1 | 节点 etcd 成员加入 | server 启动时 `--cluster-init`，或带 `--server` 加已有集群 | 节点列表新增该 etcd 成员，先以 learner 身份入团再晋升 voter | 缺 token 报 `token is required`；join 失败触发关机而非无限重试（见 04 篇） |
| S2 | 快照保存 | 定时 cron（`EtcdSnapshotCron`）、REST `POST /db/snapshot`、或 `k3s etcd-snapshot save` | `EtcdSnapshotDir`（默认 `${data-dir}/db/snapshots`）下生成 `<name>-<UTC 时间戳>(-sha).zip`，并写 ETCDSnapshotFile 记录 | 磁盘满、S3 凭证失效、learner 上直接跳过；`.part` 残留保留策略会清 |
| S3 | 成员状态同步与晋升 | `manageLearners` 每 15s 在 leader 上跑一次 | 新节点从 `StatusLearner`→`StatusVoter`，Node condition `EtcdIsVoter=voter`；追不上的 learner 5 分钟停滞后被踢 | 晋升失败被打回 learner 继续追；非 leader 节点跳过整段 |
| S4 | 快照恢复 | `--cluster-reset` + `--cluster-reset-restore-path` 一次性启动 | 库被回滚到快照时间点，节点密码 secret 被清理，reset-flag 被清 | 无 restore 路径 → 裸 reset 重建空集群；目录/校验错 → 启动失败并留 reset-flag |
| S5 | Secrets Encryption 轮换 | `k3s secrets-encrypt rotate-keys` / `reencrypt` | 新增一把加密 key，全集群热加载后 Secret 全部用新 key 重加密，旧 key 删除 | 上一轮未完成（annotation 状态不符）→ 拒轮；`waitForReload` 超时 → 中止不删旧 key |

**编排**：S1 由 `pkg/cluster/managed.go` 装配（`pkg/etcd/etcd.go` · `join`（562）），S2 由 `pkg/etcd/snapshot.go` · `Snapshot`（215）与 cron 驱动，S3 由 `pkg/etcd/etcd.go` · `manageLearners`（1142）驱动，S4 由 `pkg/etcd/etcd.go` · `Reset`（320）驱动，S5 由 `pkg/server/handlers/secrets-encrypt.go` · `encryptionRotateKeys`（355）驱动。每件的内部时序分别见 2.5 节对应编号。

### 1.3 快照保存 / 恢复流程图（Mermaid）

```mermaid
flowchart TD
    A[cron 触发 或 REST 或 etcd-snapshot save] --> B[ETCD.Snapshot]
    B --> C{learner?}
    C -- 是 --> D[跳过并 warn,不产快照]
    C -- 否 --> E[等 client.Status 就绪]
    E --> F{EtcdSnapshotCompress}
    F -- 是 --> G[compressSnapshot 打 zip]
    F -- 否 --> H[用原始 db 文件]
    G --> I[写本地快照 + .part 暂存]
    I --> J[etcd Save 写入 datastore 记录]
    J --> K{EtcdS3 配置?}
    K -- 是 --> L[s3.Upload 上传 + metadata]
    K -- 否 --> M[仅本地]
    L --> N[s3.SnapshotRetention 按份数删旧]
    M --> O[snapshotRetention 按份数删旧]
    N & O --> P[生成 ETCDSnapshotFile ConfigMap 供 REST 列表]
```

**S4 恢复**：`--cluster-reset-restore-path` 存在时 `managed.start` 直接进 `ETCD.Reset`（跳过 reset-flag 存在即报错的分支），`Reset` 内把目标快照解压回 db 目录，成功后清 reset 标记（详见 2.5/S4）。

### 1.4 日志判读表

下表为**源码字面量**（`grep` 可复核），非实测日志：

| 场景 | 日志串（源码字面量） | 含义 |
|---|---|---|
| 快照压缩开始 | `Compressing etcd snapshot file:`（`pkg/etcd/snapshot.go` · `compressSnapshot+1`（113）） | 开始打 zip |
| 快照存到 S3 | `Saving etcd snapshot %s to S3`（`pkg/etcd/snapshot.go` · `snapshot+156`（382）） | 上传 S3 |
| learner 不能快照 | `Unable to take snapshot: not supported for learner`（`pkg/etcd/snapshot.go` · `snapshot+29`（255）） | learner 跳过 |
| learner 停滞 | `Learner %s stalled at RaftAppliedIndex=%d for %s`（`pkg/etcd/etcd.go` · `trackLearnerProgress+37`（1293）） | 接近被踢 |
| tombstone 检测 | `tombstone file has been detected, removing ${datadir}/server/db to rejoin the cluster`（`pkg/etcd/etcd.go` · `Register+37`（686）） | 被移除成员重加 |

### 1.5 HA 仲裁、健康检查与失败表现

内置 etcd 是**嵌入式 Raft 集群**（上游 `v3.7.4-k3s1`），k3s 不维护自己的仲裁表，而是把成员健康交给两个独立探针同时观察：**管理侧**用 `pkg/etcd/etcd.go` · `status`（1446）对 `getEndpoints`（851，优先取 `Runtime.EtcdConfig.Endpoints`，否则回退 `https://<loopback>:2379`）的第一个端点做 `clientv3.Status` 探测，`statusTimeout`（30s）超时即判不可用；**请求侧**由 `pkg/etcd/etcdproxy.go` · `createHealthCheck`（77）每 5s 打一次 `https://<addr>:<supervisorPort>/ping`，非 200 判 failed，且**读一次即复位为 Unknown**（避免陈旧结果影响状态）。

> 注意：`getEndpoints` 取的是**第一个**端点——健康判断只探单个成员，不取 Raft 多数派结论；k3s 据此把 etcd 的"有没有可用成员"与"成员间仲裁是否达成"两个问题分开处理（后者由 etcd 内部 Raft 完成）。

```mermaid
flowchart TD
    subgraph 正常 HA（3 成员,多数=2）
        N1[etcd-1 voter] -->|心跳+追加日志| L{Leader}
        N2[etcd-2 voter] --> L
        N3[etcd-3 voter] --> L
        L --> C[提交需 ≥2 确认]
    end
    subgraph 丢 1 个成员
        N1 -.-|断连| X1[etcd-1 失联]
        N2 --> L2{Leader}
        N3 --> L2
        L2 --> C2[仍 ≥2,继续服务]
    end
    subgraph 丢 2 个成员/单点
        N2 -.-|断连| X2[etcd-2 失联]
        N3 -.-|断连| X3[etcd-3 失联]
        L3{N1 单成员} --> C3[只有 1 票,<2 多数 → 停止接受写]
    end
```

**失败表现分层**（对运维者）：

| 故障形态 | 仲裁可用性 | k3s 可见表现 |
|---|---|---|
| 3 节点丢 1 | 仍 ≥2（多数） | 存活的 2 个成员继续服务，leader 竞选正常；`manageLearners` 只处理 learner，不自动补 voter |
| 3 节点丢 2 | <2（失多数） | 剩余单成员**停止接受写入**（etcd 端行为），`status` 探到读超时，apiserver 对 datastore 的写请求报错；`/ping` 探针仍 200（进程活着但不产多数），k3s 不据此摘节点 |
| 偶数集群（4） | 多数=3，丢 2 即失多数 | k3s 不强制奇数成员，但丢半数即停写，故生产推荐奇数成员 |
| 单成员集群 | 多数=1（自包含） | `RemovePeer` 删唯一成员时返回 `ErrMemberNotEnoughStarted`（`RemovePeer+42`，1120）保护不清空 |

成员摘除后有两件事同时发生，方向别搞反：① `apiaddresses_controller` 是 **K8s→etcd 单向写入**——`pkg/etcd/apiaddresses_controller.go` · `registerEndpointsHandlers`（18）watch default namespace 中 label `kubernetes.io/service-name=kubernetes`（`+1`（19）取 `discoveryv1.LabelServiceName`）的 EndpointSlice，`watchEndpointSlice`（50）把索引到的切片经 `pkg/util/api.go` · `GetAddressesFromSlices`（55）编码后 `Put` 进 etcd 键 `AddressKey`（键定义 `pkg/etcd/etcd.go` · `AddressKey`（91）= `version.Program + "/apiaddresses"`；写入点 `pkg/etcd/apiaddresses_controller.go` · `watchEndpointSlice+25`（75））；它**不读成员列表、也不重建 EndpointSlice**（EndpointSlice 由 kube-apiserver 维护）。② 内置 etcd 代理的成员 client URL 由另一条链刷新：`pkg/cluster/managed.go` · `setupEtcdProxy`（108）每 30s 调 `managedDB.GetMembersClientURLs`（`+6`（114），实现 `pkg/etcd/etcd.go` · `GetMembersClientURLs`（1632））、把 URI 削成 host:port 后 `etcdProxy.Update(clientURLs)`（`+20`（128），实现 `pkg/etcd/etcdproxy.go` · `Update`（50））。被摘除节点靠 tombstone 标记自己（见 2.4），确保重启后先备份旧库再重新加入。

---

## 2. 开发视角

### 2.1 实现地图：pkg/etcd 各文件职责

| 文件 | 职责 | 关键符号 |
|---|---|---|
| `pkg/etcd/etcd.go`（1695 行） | 核心控制器：驱动装配、启动/join/cluster-init、成员状态机、learner 管理、成员摘除、proxy 地址 | `ETCD`（109）、`Start`（434）、`cluster`（1026）、`manageLearners`（1142）、`RemovePeer`（1078） |
| `pkg/etcd/snapshot.go`（1021 行） | 快照保存/压缩/解压、本地保留、ETCDSnapshotFile 记录、cron 装配 | `Snapshot`（215）、`compressSnapshot`（112）、`snapshotRetention`（942）、`setSnapshotFunction`（926） |
| `pkg/etcd/s3/s3.go`（603 行） | S3 上传/下载/保留/列表，minio 客户端构建 | `GetClient`（124）、`Upload`（265）、`SnapshotRetention`（390）、`ListSnapshots`（476） |
| `pkg/etcd/s3/config_secret.go`（126 行） | 从 kube-system Secret 读 S3 配置 | `getConfigFromSecret`（32） |
| `pkg/etcd/snapshot_handler.go`（354 行） | REST `/db/snapshot` 列表/保存/清理/删除 | `handleList`（78）、`handleSave`（95）、`handlePrune`（112）、`handleDelete`（129） |
| `pkg/etcd/snapshot_controller.go`（362 行） | 把 ETCDSnapshotFile 沉淀成 ConfigMap | `sync`（71）、`pruneConfigMap`（335） |
| `pkg/etcd/member_controller.go`（135 行） | 监听 Node，落地成员摘除/重名清理 | `sync`（41）、`onRemove`（111） |
| `pkg/etcd/metadata_controller.go`（136 行） | 本机 Node 的 etcd 注解/标签唯一写入者 | `handleSelf`（96）、`checkReset`（62） |
| `pkg/etcd/apiaddresses_controller.go`（81 行） | 把 kube-system `kubernetes` Service 的 EndpointSlice 地址写进 etcd 键 `AddressKey`（K8s→etcd，反向不成立） | `registerEndpointsHandlers`（18）、`watchEndpointSlice`（50） |
| `pkg/etcd/etcdproxy.go`（107 行） | 内置 etcd 的 HTTP/grpc 反向代理，随成员列表刷新 | `Proxy`（17）、`Update`（50） |

### 2.2 托管装配：ETCD 怎样被选为当前 datastore

`pkg/cluster/managed.go` · `assignManagedDriver`（84）把 driver 从 `managed.Registered()` 里选出来：优先级是"**哪个库已在磁盘初始化**（`IsInitialized`）用哪个"；都未初始化时，若没有外部 `Datastore.Endpoint` 且（`ClusterInit` 或 `Token!="" && JoinURL!=""`）则选 `managed.Default()`——即注册时第一个 `pkg/etcd` 的 `ETCD`。选中后 `start`（29）做三件装配事：检测 reset-flag、挂 `node-password-secret-cleanup` 控制器（仅集群被 reset 过时）、最后 `managedDB.Start(ctx, wg, clientAccessInfo)`（`+36`（65））阻塞到库就绪。`ETCD` 对象通过 `pkg/etcd/etcd.go` · `NewETCD`（163）构造；config 的注入点在 `pkg/cluster/managed.go` · `assignManagedDriver+3`（87）——它在 `managed.Registered()` 循环内逐个调 `pkg/etcd/etcd.go` · `SetControlConfig`（177），故对**所有已注册 driver** 都注入，不只是被选中的那个；该函数的唯一调用点是 `pkg/cluster/bootstrap.go` · `Bootstrap`（37）开头（`+1`（38））。

### 2.3 etcd 启动四态与判定门闩

`ETCD.Start`（434）按 config 现状分流（下表「条件」列即 `Start` 内的代码判据原文，不是配置项名）：

| 分支 | 条件 | 走法 | 关键函数 |
|---|---|---|---|
| 既有库启动 | `IsInitialized==true` | 直接 `cluster` 起进程 | `cluster`（1026） |
| cluster-init（新建） | `IsInitialized==false && clientAccessInfo == nil` | 以单成员新集群起进程 | `newCluster`（900，`Start+39`（473）调用） |
| join | `IsInitialized==false && clientAccessInfo != nil` | 以 learner 加入已有集群 | `join`（562）、`pollJoin`（496，`Start+54`（488）调用） |
| SQLite 迁移 | `newCluster` 内 `!reset` 且存在 `state.db` | 迁移后用内置 etcd | `migrateFromSQLite`（918，`newCluster+11`（911）调用） |

`clientAccessInfo` 由 `pkg/cluster/bootstrap.go` · `Bootstrap`（37）在装载阶段填：仅当 `JoinURL != "" && Token != ""` 时经 `clientaccess.ParseAndValidateToken` 赋值——集群已初始化分支（`+74~+76`（111-113））忽略取回错误，未初始化分支（`+86~+96`（123-133））无 token 直接报 `token is required to join a cluster`。`newCluster` 的 `reset` 参数决定要不要跑迁移：`reset=true` 时跳过（`pkg/etcd/etcd.go` · `newCluster+10`（910））。

**learner 期两道门闩**（04 篇已确认，本篇从调用侧复述）：

| 门闩 | 位置 | 行为 |
|---|---|---|
| 启动自检 | `pkg/etcd/etcd.go` · `Test+11/+12`（209/210） | learner 身份时 `Test` 直接返回 `this server has not yet been promoted from learner to voting member`，拒绝过启动自检 |
| bootstrap 写入 | `pkg/cluster/storage.go` · `Save+52~+54`（117-119） | learner 收到 `ErrGRPCNotSupportedForLearner` 时仅 Debug 跳过，不写 bootstrap key |

**另一处门闩**：快照——`pkg/etcd/snapshot.go` · `snapshot+29`（255）对 learner 直接 Warn 跳过。

### 2.4 成员状态机：从 learner 到 voter，再到被摘除

状态枚举定义在 `pkg/etcd/etcd.go` · `etcdStatusType`（80）：`StatusVoter`="voter"、`StatusLearner`="learner"、`StatusUnhealthy`="unhealthy"、`StatusUnjoined`="unjoined"。成员状态通过 `pkg/etcd/etcd.go` · `setEtcdStatusCondition`（1319）写回 Node condition `EtcdIsVoter`。

```mermaid
stateDiagram-v2
    [*] --> Unjoined: 新节点 / 不在成员列表
    Unjoined --> Learner: MemberAddAsLearner 加入
    Learner --> Voter: 晋升(MemberPromote)
    Learner --> Unhealthy: RaftAppliedIndex 不推进
    Unhealthy --> Learner: 恢复同步
    Learner --> Removed: 停滞超 learnerMaxStallTime(5min) 被踢
    Voter --> Removed: RemovePeer(注解/Node删/驱逐)
    Removed --> [*]: 写 tombstone,需 --server 重加
```

**晋升与驱逐由 leader 单点驱动**：`pkg/etcd/etcd.go` · `manageLearners`（1142）在 `wait.UntilWithContext` 里每 `manageTickerTime`（15s，`pkg/etcd/etcd.go` · `manageTickerTime`（63））跑一轮；开头两道守卫——非 self-hosted 等 `CRIReadyChan`、非 leader（`status.Header.MemberId != status.Leader`）直接 return。每个 learner 成员过 `pkg/etcd/etcd.go` · `trackLearnerProgress`（1256）：先试 `MemberPromote` 直接晋升；失败则把成员 ID/Name 与 `getETCDNodes` 对上的节点做健康登记，遍历 `ClientURLs` 取 `RaftAppliedIndex` 最大值刷新进度；超过 `learnerMaxStallTime`（`pkg/etcd/etcd.go:64`，`time.Minute*5`）未推进就 `MemberRemove` 驱逐并 Warn 日志 `Learner %s stalled at RaftAppliedIndex=%d for %s`（`pkg/etcd/etcd.go` · `trackLearnerProgress+37`（1293））。learner 进度持久化在 etcd 键 `${version.Program}/etcd/learnerProgress`（`pkg/etcd/etcd.go:89`），经 `getLearnerProgress`（1385）/`setLearnerProgress`（1404）读写。

**成员摘除唯一入口 `RemovePeer`**（`pkg/etcd/etcd.go` · `RemovePeer`（1078））：带 `memberRemovalTimeout`（1min，`pkg/etcd/etcd.go:65`）超时，先 `MemberList`，匹配 name/address；`allowSelfRemoval=false` 且目标是本机时拒绝；当自己是集群唯一成员且要删自己时返回 `rpctypes.ErrMemberNotEnoughStarted`（`pkg/etcd/etcd.go` · `RemovePeer+42`（1120））——member_controller 收到该错会**清掉 remove 注解**让控制面可重试，而不是删除失败就放弃。被移除节点侧：embed 的 `StartETCD`（`pkg/executor/embed/etcd/etcd.go` · `StartETCD+34`（54））监到 `rafthttp.ErrMemberRemoved` 就写 `${data-dir}/db/etcd/tombstone`（`pkg/executor/embed/etcd/etcd.go:55`）并关闭；下次启动 `pkg/etcd/etcd.go` · `Register+30~+41`（679-690）检测到 tombstone 就备份旧库并报 `please restart ... to rejoin the cluster`。

**本机自行摘出走 `RemoveSelf`**（`pkg/etcd/etcd.go`（1657））：`+17`（1674）先调 `RemovePeer(ctx, e.name, e.address, true)`（`allowSelfRemoval` 在这条路径上强制为 true，名字为空时先从 `nameFile` 读回），成功后 `+21~+26`（1678-1683）把 `${data-dir}/db/etcd` 整个改名成 `<dbDir>-old-<unix 秒>`——注释原文「backup the data dir to avoid issues when re-enabling etcd」，即自摘留一份带时间戳的旧库备份，之后再启用内置 etcd 不会撞上旧数据。

### 2.5 逐跳调用链（对应 §1.2 的 S1–S5）

#### S1 节点加入（调用链全貌见 04 篇，本篇只补 pkg/etcd 内部步骤）

`ETCD.Start`（434）在 `IsInitialized==false && clientAccessInfo != nil`（判据见 2.3）时起 goroutine 调 `pollJoin`（496，`Start+54`（488）），`pollJoin` 内重试 `join`（562）加 `--server` 的 etcd 成员：`join` 调 etcd 的 `MemberAddAsLearner`（**不是 `MemberAdd`**，`join+63`（625）），把新成员以 learner 身份拉进集群。join 失败如果是不可重试错误（如 token/CA 校验错），`pollJoin+21`（517）触发 `signals.RequestShutdown` 让 server 关机而不是无限重试（04 篇已确认）。加入后 metadata_controller 把本机 Node 打上 etcd 注解/标签。

#### S2 快照保存（核心调用链）

```
cron/REST/save ──> ETCD.Snapshot(215) ──> snapshot(226) ──> client.Status(255 learner跳过)
                                             │
                                             ├─(压缩)→ compressSnapshot(112)
                                             ├─写本地 snapshotDir/<name>-<ts>.zip
                                             ├─ Save(datastore) 写 ETCDSnapshotFile 记录 (351 Sync)
                                             ├─ snapshotRetention(942) 本地按份数删旧
                                             └─(若 EtcdS3≠nil)→ getS3Client(476)→ s3.Upload(265)
                                                        └─ s3.SnapshotRetention(390) S3按份数删旧
```

关键节点：①`pkg/etcd/snapshot.go` · `snapshot+4`（230）用 `snapshotMu.TryLock` 保证同一时刻只有一个快照在跑，撞车直接报 `snapshot save already in progress`；②`extraMetadata` 从 kube-system 的 `snapshot.ExtraMetadataConfigMapName` ConfigMap 拉（`pkg/etcd/snapshot.go` · `snapshot+12~+16`（238-242），core 未就绪仅 Debug）；③learner 判据见 `pkg/etcd/snapshot.go` · `snapshot+29`（255）；④压缩分支在 `pkg/etcd/snapshot.go` · `snapshot+83`（309）调 `compressSnapshot`（112）；⑤本地保留在 `pkg/etcd/snapshot.go` · `snapshot+129`（355）调 `snapshotRetention`（942）；⑥S3 上传在 `pkg/etcd/snapshot.go` · `snapshot+159`（385）调 `getS3Client`（476）→ `pkg/etcd/s3/s3.go` · `Upload`（265），S3 保留在 `pkg/etcd/snapshot.go` · `snapshot+173`（399）调 `pkg/etcd/s3/s3.go` · `SnapshotRetention`（390）。快照文件描述（`ETCDSnapshotFile`）通过 `pkg/etcd/snapshot_controller.go` · `sync`（71）落成 ConfigMap，REST `GET /db/snapshot` 由 `pkg/etcd/snapshot_handler.go` · `handleList`（78）列出。保留份数取 `cfg.EtcdSnapshotRetention`（本地）与 `cfg.EtcdS3Retention`（S3），默认各 5（`pkg/cli/cmds/server.go` · `defaultSnapshotRentention`（13），两条 flag 的 `Value:` 见 `:428`/`:509`）；**server 启动侧也有"S3 继承本地保留数"这条**：`pkg/cli/server/server.go:246-249`——只 set 了 `etcd-snapshot-retention`、没 set `etcd-s3-retention` 时把本地值复制给 S3（注释原文「preserves legacy behavior…」），CLI 侧同逻辑在 `pkg/cli/etcdsnapshot/etcd_snapshot.go:52-56`（见 2.7）。

#### S3 上传内部（`pkg/etcd/s3/s3.go`）

`pkg/etcd/s3/s3.go` · `GetClient`（124）先比对 `defaultEtcdS3` 判断是否用了配置，`ConfigSecret` 非空且为默认配置时从 kube-system Secret 覆盖（`pkg/etcd/s3/config_secret.go` · `getConfigFromSecret`（32））；client 按整个 `EtcdS3` 结构缓存（`clientCache`，`s3.go:124` 内），命中直接复用。Transport 关掉 gzip 压缩（`DisableCompression=true`）、可选 SkipSSLVerify/CA/Proxy。`Upload`（265）用 `PutObjectOptions{NumThreads:2, UserMetadata{k3s-cluster-id,k3s-token-hash,k3s-node-name}}` 走 `FPutObject`，失败写 `Status=failed` + base64 的 `Message`；metadata 单独一个对象放 `Folder/metadata/<name>`。`SnapshotRetention`（390）按 `Retention` 份数保留、新到旧排序后逐个 `DeleteSnapshot`。

#### S3 删除行为（`s3.go` · `DeleteSnapshot`（444））

`StatObject` 存在才 `RemoveObject`，并同法删 metadata；返回第一次 `StatObject` 的 err 供调用方判定 `NotFound`。`pkg/etcd/snapshot.go` · `DeleteSnapshots`（563）对每个名字先查本地（`pkg/etcd/snapshot.go` · `listLocalSnapshots`（416））再查 S3（`pkg/etcd/s3/s3.go` · `ListSnapshots`（476）），各自 `deleteSnapshot`/`DeleteSnapshot`，日志 `Snapshot %s not found locally` / `Snapshot %s not found in S3`（`pkg/etcd/snapshot.go:584/596`）。

#### S4 快照恢复（`ETCD.Reset`）

`pkg/cluster/managed.go` · `start`（29）在 `ClusterReset && ClusterResetRestorePath!=""` 时**跳过 reset-flag 检查**直接调 `managedDB.Reset(ctx, wg, rebootstrap)`（`pkg/cluster/managed.go` · `start+26`（55））→ `pkg/etcd/etcd.go` · `Reset`（320）：`--cluster-reset` 会把库删掉重建，`--cluster-reset-restore-path` 则先把快照解压回 `db/etcd` 再 `pkg/etcd/etcd.go` · `newCluster(reset=true)`（900）。reset 成功后创建 reset-flag 文件（`ResetFile()`）；下次不带 reset 参数启动时，`pkg/cluster/managed.go` · `start` 检测到 resetDone 就挂 `node-password-secret-cleanup` 控制器 `deleteNodePasswdSecret`（`pkg/cluster/managed.go` · `start+32`（61）），把可能和磁盘不一致的 node password secret 清掉，然后 `managedDB.Start` 内部清 reset-flag。

#### S5 Secrets Encryption 轮换

```
k3s secrets-encrypt rotate-keys
  └─ handlers.encryptionRotate(270) ──> encryptionRotateKeys(355)
        ├─ verifyEncryptionHashAnnotation(559)  要求上一轮状态=reencrypt_finished
        ├─ GetEncryptionConfigMetrics(320)      取当前 reload 计数
        ├─ WriteEncryptionHashAnnotation(272)   写 reencrypt_active 注解
        ├─ addAndRotateKeys(327) ──> AppendNewEncryptionKey(485) 生成随机 key(KeySize)并 append
        ├─ cluster.Save(ctx, control, true) (383) 先把新 key 落盘,坏在 reencrypt 也能重启
        ├─ WaitForEncryptionConfigReload(293)   等全集群 controller 热加载新 key
        └─ reencryptAndRemoveKey(394)           对每个 Secret 重加密,完成后删旧 key
```

key 格式：`aescbckey-<RFC3339时间戳>` / `secretboxkey-<RFC3339时间戳>`（`pkg/server/handlers/secrets-encrypt.go` · `AppendNewEncryptionKey`（485），`KeySize` 随机字节 base64）。encryption 配置经 `pkg/secretsencrypt/config.go` · `WriteEncryptionConfig`（105）写 `${data-dir}/server/cred/encryption-config.json`，controller 热加载由 `pkg/secretsencrypt/config.go` · `WaitForEncryptionConfigReload`（293）轮询 `GetEncryptionConfigMetrics`（320）的 reload 计数。轮换是**跨节点协调**：先写 `reencrypt_active` 注解通知其他节点在重加密，全部 reload 成功才删旧 key，避免 key 被提前删导致解密失败。

```mermaid
sequenceDiagram
    participant U as k3s secrets-encrypt rotate-keys
    participant H as handlers.encryptionRotateKeys(355)
    participant S as 任意 server 节点 controller
    participant K as kube-apiserver Secret 存储
    U->>H: 发起轮换
    H->>H: verifyEncryptionHashAnnotation(559)<br/>要求上一轮=reencrypt_finished
    H->>H: GetEncryptionConfigMetrics(320)<br/>记当前 reload 基线
    H->>H: WriteEncryptionHashAnnotation(272)<br/>写 reencrypt_active
    H->>H: addAndRotateKeys(327)→AppendNewEncryptionKey(485)<br/>生成新 key 并 append
    H->>H: cluster.Save(ctx, control, true)(383)<br/>先落盘,坏在 reencrypt 也可重启
    H->>S: WaitForEncryptionConfigReload(293)<br/>轮询每个节点 reload 计数推进
    alt 全部 reload 完成
        H->>K: reencryptAndRemoveKey(394)<br/>Secret 全量用新 key 重加密
        H->>K: 删旧 key(仅剩一把 provider)
        H->>H: 状态→reencrypt_finished
    else 任一节点超时未 reload
        H-->>U: 中止,保留旧 key,reencrypt_active 待下次
    end
```

### 2.6 失败传播与必须保持的规则

| 规则 | 依据 | 破坏后果 |
|---|---|---|
| learner 期不许过启动自检、不许写 bootstrap | `Test`（209/210）、`Save`（117-119） | learner 被当成 voter 参与写路径，数据不一致或自检误判健康 |
| 快照是全局互斥的 | 加锁点只有一处：`pkg/etcd/snapshot.go` · `snapshot+4`（230）的 `e.snapshotMu.TryLock()`（撞车报 `snapshot save already in progress`，`+7`（233）`defer Unlock`）。REST 侧不另建锁——`pkg/etcd/snapshot_handler.go` · `withRequest`（159）在 `+19`（178）把 `ETCD.snapshotMu`（字段 `pkg/etcd/etcd.go`（116）、初始化 `pkg/etcd/etcd.go`（166））传给请求用的 ETCD 副本，故 cron / `POST /db/snapshot` / `etcd-snapshot save` 三条入口共用同一把锁 | 并发快照写同一目录，`.part` 残留、文件互相覆盖 |
| learner 不产快照 | `snapshot+29`（255） | learner 本地库不全，快照无意义且可能残缺 |
| 保留策略只按名称前缀 + 份数 | `snapshotRetention`（942） | 混淆不同前缀快照导致误删，或保留数失效磁盘撑爆 |
| 轮换必须等全集群 reload 完才删旧 key | `pkg/server/handlers/secrets-encrypt.go` · `encryptionRotateKeys`（355）内 `+32`（387）`WaitForEncryptionConfigReload` → `+36`（391）`reencryptAndRemoveKey` | 旧 key 提前删，未 reload 节点无法解密 Secret |
| `RemovePeer` 是唯一摘除通道，最后 voter 保护 | `RemovePeer`（1078）、`RemovePeer+42`（1120） | 绕过保护把集群清空，或并发摘除撕裂成员列表 |

### 2.7 `etcd-snapshot` 子命令的 CLI 落地

`k3s etcd-snapshot <save|delete|prune|list|check> ...` 由 `pkg/cli/cmds/etcd_snapshot.go` · `NewEtcdSnapshotCommands`（172）注册四个动作（delete/list/prune/save），每个动作的 `(app *cli.Context) error` 入口（`pkg/cli/etcdsnapshot/etcd_snapshot.go` · `Save`（104）/`Delete`（148）/`List`（194）/`Prune`（271））先 `InitLogging`，再落到各自的 `*` 小写私有函数。**所有动作共享同一条 `commandSetup`**（34），只改 `sr.Operation`（`SnapshotOperationSave/Delete/Prune/List`）：

| 动作 | CLI 私有函数 | Operation 与关键行为 |
|---|---|---|
| save | `save`（111） | 拒绝带位置参数；**强制 `etcd-snapshot-retention=0` 关闭自动裁剪**（prune 留给你手动做）；`sr.Name=[EtcdSnapshotName]`；`POST /db/snapshot` 后打 `Snapshot %s saved.` |
| delete | `deleteSnapshot`（155） | `sr.Name`=位置参数列表（至少一个）；`POST /db/snapshot` 后对 `resp.Deleted` 打 `deleted.`，对没删掉的打 `not found.` |
| prune | `prune`（278） | 按保留策略裁剪，`sr.Name` 空 |
| list | `list`（212） | 调 `GET /db/snapshot`，支持 `--output` 表/json（`validEtcdListFormat`，203） |

`commandSetup`（34）做四件事：①`proctitle.SetProcTitle` 把 `ps` 里的进程参数换成 `k3s etcd-snapshot`，**避免 S3 凭证/密钥出现在 `ps` 输出**；②把 CLI 上显式 set 的 compress/dir/retention 覆盖进 `SnapshotRequest`，未 set 的走 server 默认；③`cfg.EtcdS3` 为真时填整个 `sr.S3`（含 `AccessKey/SecretKey/ConfigSecret`），且**若只 set 了 `etcd-snapshot-retention` 未 set `etcd-s3-retention`，把本地保留数复制给 S3** 以保留旧行为；并把请求 `timeout` 加上 `EtcdS3Timeout`；④`Token` 为空时读 `${data-dir}/token` 文件，`clientaccess.ParseAndValidateToken(ServerURL, Token, WithUser("server"))` 组装带 `server` 用户标识的访问信息。`timeout` 是包级变量，初值 `2 * time.Minute`（`pkg/cli/etcdsnapshot/etcd_snapshot.go:30`），在 `commandSetup` 里被 `EtcdS3Timeout` 追加（`:74`），四个动作的 `info.Post(..., clientaccess.WithTimeout(timeout))` 都消费它（`:132/:173/:228/:291`）。

命令与 etcd 的对话全走 **HTTP**（不是直接连 etcd 客户端端口）：`info.Post("/db/snapshot", body, timeout)`，由 `pkg/etcd/etcd.go` · `handler`（728）的 `/db/snapshot` 子路由收下，按 `Operation` 分发到 `pkg/etcd/snapshot_handler.go` 的 `handleSave`（95）/`handleDelete`（129）/`handlePrune`（112）/`handleList`（78），最终都回到 `pkg/etcd/snapshot.go` 的对应 `ETCD.*` 方法（S2）。REST 响应统一反序列化成 `managed.SnapshotResult`（`Created/Deleted/Errors` 列表）。

---

## 3. 验证、缺口与后续修改

### 3.1 说明

§0–§2 全部为**源码回核结论**（每处带锚点，`grep` 可复核），未做运行时实测。以下为待验证/未覆盖项，已如实标注，不假装已测。

### 3.2 待验证项

| 项 | 内容 | 性质 |
|---|---|---|
| 1 | `s3client.Upload` 在不同网络延迟/超时（`EtcdS3.Timeout`，默认 5min）下的实测表现 | [待运行验证] 未实测 |
| 2 | 快照 `.part` 残留超过 5 分钟的清理路径（`snapshotRetention`，`snapshot.go:942` 注释）是否在真实保留触发时生效 | [待运行验证] 未实测 |
| 3 | 轮换期间 controller 热加载 `reloadSuccesses` 计数采集时点与真实 reload 完成的对齐 | [待运行验证] 未实测 |

### 3.3 未覆盖（超出本篇 scope）

- etcd fork 内部 Raft/compact/快照触发（上游 `v3.7.4-k3s1`，不引 fork 行号）。
- 跨集群备份恢复（非本集群生成的快照导入）的正确性。
- secrets-encrypt 的算法细节（AES-CBC / Secretbox 的加解密与哈希注解内容）与 `k3s secrets-encrypt status` 输出格式。
- `pkg/cli/cmds/etcd_snapshot.go` 的 `check` 动作与 flag 三级取值机制（07 篇覆盖 flag 取值；`check` 属可选辅助命令，未展开）。

### 3.4 修改联动清单（若未来改这些，须同步的锚点）

| 若修改… | 会波及（源码索引，供 `grep -n` 复核） |
|---|---|
| `learnerMaxStallTime`（`pkg/etcd/etcd.go` · `learnerMaxStallTime`（64）） | `pkg/etcd/etcd.go` · `manageLearners`（1142）、`trackLearnerProgress`（1256） |
| `memberRemovalTimeout`（`pkg/etcd/etcd.go` · `memberRemovalTimeout`（65）） | `pkg/etcd/etcd.go` · `RemovePeer`（1078） |
| `snapshotJitterMax`（`pkg/etcd/etcd.go` · `snapshotJitterMax`（69）） | `pkg/etcd/snapshot.go` · `setSnapshotFunction`（926）、`pkg/etcd/snapshot.go:932` |
| `maxBackupRetention`（`pkg/etcd/etcd.go` · `maxBackupRetention`（78）） | tombstone 备份 `pkg/etcd/etcd.go` · `Register+38`（687）、`backupDirWithRetention`（1563，保留份数判定在其 `+27`（1590）） |
| 快照保留策略 | `pkg/etcd/snapshot.go` · `snapshot`（226）、`snapshot+129`（355）本地保留、`PruneSnapshots`（491）、`snapshotRetention`（942） |
| S3 配置（`EtcdS3`，`pkg/daemons/config/types.go:54`） | `pkg/etcd/s3/config_secret.go` · `getConfigFromSecret`（32）、`pkg/etcd/s3/s3.go` · `GetClient`（124） |

**关联文档**：[03-主链路拆解-server启动到集群就绪.md](03-主链路拆解-server启动到集群就绪.md)、[04-节点加入与集群成员链路.md](04-节点加入与集群成员链路.md)、[08-数据存储与状态管理.md](08-数据存储与状态管理.md)。
