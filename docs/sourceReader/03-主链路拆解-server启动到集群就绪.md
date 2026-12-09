# 主链路拆解：server 启动到集群就绪

> 代码基准：`adrian@9058477d1ca155b1f5ea113dab2b08d30e7c6184`（工作区干净，无未提交改动）；核实日期：2026-12-09；范围：把 `k3s server` 从进程启动到"集群可用"的**同一条链路**逐环节拆开，生产步骤与开发步骤**编号一一对应**（S1~S14）。本篇不重复 `02` 的装机细节，也不展开第二个 server 节点加入（`04`）与 agent 侧运行时（`05`）。

---

## 0. 结论速览

### 0.1 这条链路解决什么

`k3s server` 起来之后，**控制面、容器运行时、调度器、控制器、内置清单**要在同一个进程里协调启动。看起来是"启动一堆服务"，实际上是一组**带就绪门闩的 goroutine**：谁先起、谁必须等谁，全部由几个 channel 决定。本篇把这条链按 14 步拆开，每步给出触发条件、可见结果、失败表现与代码落点。

### 0.2 关键结论、适用范围与不做什么

| # | 关键结论 | 证据 |
|---|---|---|
| 1 | **控制面组件不是外部二进制，而是本进程内的 goroutine**：默认走 embedded 执行器，用 kubernetes 的 command 对象在 goroutine 里 `ExecuteContext` | `pkg/executor/embed/embed.go` · `Kubelet+1`、`APIServer+8`、`Scheduler+1`、`ControllerManager+1` |
| 2 | **启动顺序是 PrepareServer → 起 agent → StartServer**，agent 在控制面组件之前 | `pkg/cli/server/server.go` · `run+595`分支、`+597`/`+601` 起 agent，`run+626` 才 `StartServer` |
| 3 | **每个组件都挂在门闩上**：apiserver 等 `ETCDReadyChan`；scheduler/controller-manager/kubelet/kube-proxy 等 `APIServerReadyChan`；scheduler 额外等"有节点被 untaint" | `embed.APIServer+12`、`embed.Scheduler+5`、`+6`、`embed.ControllerManager+5`、`embed.Kubelet+5`、`embed.KubeProxy+5` |
| 4 | **就绪的最终信号是那句日志 `k3s is up and running`**，同时 `systemd.SdNotify("READY=1")` 通知单元 | `pkg/cli/server/server.go` · `run+621`、`+623` |
| 5 | **任一组件异常退出会拖垮整个进程**：`signals.RequestShutdown(errors.WithMessage(err, "... exited"))` | `embed.Kubelet+13`、`embed.APIServer+20`、`embed.Scheduler+14`、`embed.ControllerManager+13` |
| 6 | **`--disable-agent` 也不是"不起 agent"**：走 `agent.RunStandalone`，并把容器运行时端点设成 `/dev/null` | `pkg/cli/server/server.go` · `run+595`~`+597` |
| 7 | **apiserver 起不来会在等待侧直接关机**，不是无限等 | `pkg/util/api.go` · `APIServerReadyChan+4`、`+5` |
| 8 | 非特权且非 `--rootless`、又没关 agent 时**直接拒绝启动**并给出明确原因 | `pkg/cli/server/server.go` · `run+42`~`+45` |

**本篇不覆盖**：etcd 后端与快照（`09`）、agent 侧 containerd/CNI 细节（`05`）、第二个 server 加入（`04`）、证书与鉴权体系（`12`）。

---

## 1. 生产视角：这条链路每一步发生了什么

### 1.1 本节小结

**一句话**：进程起来后，先**准备**（状态目录、权限、配置组装），再**起 agent**，然后**把四个控制面组件挂上门闩**，等 apiserver 就绪后控制器、清单、token、kubeconfig 才依次落地；最后同一进程里的 kubelet 注册 Node、scheduler 等到有节点被 untaint 才开跑，就绪的唯一标志是日志 `k3s is up and running`。

### 1.2 生产步骤表（编号与开发侧一一对应）

| # | 生产环节 | 触发条件 | 用户可见结果 | 失败后的表现 |
|---|---|---|---|---|
| S1 | 进程被 systemd 拉起 | `ExecStart` | 进程出现，日志开始滚动 | systemd 5 秒后重启一轮 |
| S2 | 权限校验 | 未加 `--disable-agent` 且未加 `--rootless` | — | 报 `server requires additional privilege when not run with --rootless and/or --disable-agent` 并退出 |
| S3 | 组装 server 配置 | 始终 | — | 配置文件读不到（`--token-file` 等）时报错退出 |
| S4 | 控制面前置准备 | 始终 | — | 报 `preparing server` / `setup tunnel server` |
| S5 | 起 agent（或 standalone） | `--disable-agent` 决定走哪条 | 容器运行时开始初始化 | 起不来直接返回错误 |
| S6 | 起四个控制面组件 | 四个独立开关 | — | 开关关掉就**完全不起**，不报错 |
| S7 | etcd 就绪 | 内嵌存储可用 | 日志 `ETCD server is now running` | — |
| S8 | apiserver 就绪 | S7 之后 + 端口可连 | 日志 `Kube API server is now running` | `failed to wait for API server to become ready` → 全进程关机 |
| S9 | 控制器启动 | S8 之后 | — | `failed to start controllers` → 进程 `Fatalf` 退出 |
| S10 | 内置资产与清单落地 | S9 内，且未 `--disable-apiserver` | `Writing static file: ...` | `failed to stage files` |
| S11 | 写 token 与 kubeconfig | S9 之后 | 日志出现 token 路径与 `Wrote kubeconfig ...` | kubeconfig 写失败会**返回错误**让进程退出 |
| S12 | kubelet 起并注册 Node | S8 之后 | 集群里出现这台 Node | `kubelet exited` → 全进程关机 |
| S13 | scheduler 开跑 | S8 + 存在被 untaint 的节点 | 日志 `Running kube-scheduler ...`；日志 `Waiting for untainted node` | `failed to wait for untained node` |
| S14 | 打控制面标签 + 通知 systemd | 轮询到 `NODE_NAME` | 日志 `Labels and annotations have been set successfully on node: ...`；单元转 ready | 标签一直打不上，但**集群仍可用** |

### 1.3 就绪时序图

```mermaid
sequenceDiagram
    participant SD as systemd
    participant R as k3s server 主 goroutine
    participant A as agent goroutine
    participant CS as control.Server
    participant API as apiserver goroutine
    participant SC as scheduler goroutine
    participant CM as controller-manager goroutine
    participant KB as kubelet goroutine
    participant NC as 控制器/清单/token

    SD->>R: ExecStart k3s server
    R->>R: S1~S3 权限校验与配置组装
    R->>R: S4 PrepareServer
    R->>A: S5 起 agent（或 RunStandalone）
    R->>CS: S6 control.Server
    CS->>API: 挂 ETCDReadyChan 门闩
    CS->>SC: 挂 APIServerReadyChan + nodeReady 门闩
    CS->>CM: 挂 APIServerReadyChan 门闩
    R->>KB: S8 APIServerReadyChan 门闩
    R->>NC: S9 go startOnAPIServerReady
    Note over API: 等 ETCDReady 后才 Execute
    API-->>R: S7 关 ETCDReadyChan
    API-->>R: S8 关 APIServerReadyChan
    R->>NC: S9 runControllers → S10 解包与清单 → S11 token/kubeconfig
    R->>KB: S12 kubelet Execute → 注册 Node
    NC->>NC: S13 打控制面标签（轮询 NODE_NAME）
    KB-->>R: S13 节点被 untaint 后关 nodeReady
    SC->>SC: S13 scheduler 才 Execute
    R-->>SD: S14 日志 k3s is up and running + SdNotify READY=1
```

**图下说明**：

- **主 goroutine 自己也要等门闩**：`startOnAPIServerReady` 是一个独立 goroutine，阻塞在 `APIServerReadyChan()`（S8），所以 S9~S11 全部排在 S8 之后。
- **apiserver 自己还要等 etcd**：`embed.APIServer+12` 先 `<-e.ETCDReadyChan()`。所以真实启动顺序是 **etcd → apiserver → (控制器 | kubelet | controller-manager) → scheduler**。
- **scheduler 是最后一个开的**：它除了等 apiserver，还等"有节点被 untaint"（`control.scheduler+30`、`+36`、`+38`）。源码注释写明这条等待"会一直等到有未打污点的节点"，目的是让 scheduler 首轮调度就能找到可用节点。
- **S14 的日志是判就绪的唯一可靠标志**：`k3s is up and running`（`pkg/cli/server/server.go` · `run+621`）出现在 `APIServerReadyChan` 关闭**且** `StartupHooksWg.Wait()` 完成之后，随后 `SdNotify("READY=1")`（`run+623`）让 `Type=notify` 的单元进入 ready。

### 1.4 一次真实启动的输出与判读

| 日志行 | 对应步骤 | 说明 |
|---|---|---|
| `server requires additional privilege ...` | S2 失败 | 进程退出，systemd 5 秒重启 |
| `Running kube-controller-manager ...` | S6 | 只是"起了"，不代表它真的在跑（还在等门闩） |
| `Running kube-scheduler ...` | S6 | 只代表"起了 goroutine"，不代表它已在调度；若开了 CCM，紧随其后会看到 `Waiting for untainted node` |
| `ETCD server is now running` | S7 | etcd 就绪 |
| `Kube API server is now running` | S8 | apiserver 就绪 |
| `Writing static file: ...` | S10 | 内置资产解包中 |
| `Server node token is available at ...` | S11 | token 落盘 |
| `Wrote kubeconfig /etc/rancher/k3s/k3s.yaml` | S11 | kubeconfig 落盘 |
| `k3s is up and running` | S14 | **就绪**，此时 systemd 才收到 `READY=1` |
| `Labels and annotations have been set successfully on node: ...` | S14 | 控制面标签已打上 |
| `kubelet exited` / `apiserver exited` / `scheduler exited` | 失败 | **整进程被关闭**，不是单个组件退出 |

---

## 2. 开发视角：当前代码怎样实现

### 2.1 本节小结

**四件事必须先记住**：① 组件是**进程内 goroutine**（embedded 执行器），不是 fork 出来的二进制；② 顺序是 **PrepareServer → agent → StartServer**；③ 所有"等待"都由四个 channel 表达（`ETCDReadyChan`、`APIServerReadyChan`、`CRIReadyChan`、`nodeReady`）；④ 组件失败统一走 `signals.RequestShutdown`，**一个组件挂 = 整个进程退**。

### 2.2 实现地图

| 生产环节 | 承接符号（文件:行） |
|---|---|
| 顶层驱动、权限校验、配置组装 | `pkg/cli/server/server.go` · `run`（61） |
| agent 或 standalone 分支 | `pkg/cli/server/server.go` · `run+595`~`+601` |
| standalone / 完整 agent 实现 | `pkg/agent/run.go` · `RunStandalone`（256）、`Run`（302） |
| 就绪通知 goroutine | `pkg/cli/server/server.go` · `run+611`~`+623` |
| 控制面前置 | `pkg/server/server.go` · `PrepareServer`（54） |
| 组件总控 | `pkg/daemons/control/server.go` · `Server`（69） |
| 四组件参数构造 | `control.server.go` · `apiServer`（203）、`scheduler`（155）、`controllerManager`（108）、`cloudControllerManager`（361） |
| 执行器接口与转发 | `pkg/daemons/executor/executor.go` · `Executor`（32）、`Set`（157）、`APIServer`（193）、`Scheduler`（200）、`ControllerManager`（207）、`APIServerReadyChan`（260） |
| embedded 实现 | `pkg/executor/embed/embed.go` · `Bootstrap`（137）、`Kubelet`（197）、`KubeProxy`（218）、`APIServerHandlers`（239）、`APIServer`（244）、`Scheduler`（272）、`ControllerManager`（294）、`CloudControllerManager`（315）、`APIServerReadyChan`（431） |
| 就绪 channel 构造 | `pkg/util/api.go` · `APIServerReadyChan`（133） |
| 控制器与清单 | `pkg/server/server.go` · `startOnAPIServerReady`（100）、`runControllers`（111）、`stageFiles`（264） |
| 凭据落盘 | `pkg/server/server.go` · `printTokens`（352）、`writeKubeConfig`（408） |
| 节点标签 | `pkg/server/server.go` · `setNodeLabelsAndAnnotations`（537） |

### 2.3 就绪门闩矩阵（谁等谁）

| 组件 | 等哪个门闩 | 锚点 | 备注 |
|---|---|---|---|
| apiserver | `ETCDReadyChan()` | `embed.APIServer+12` | 等存储就绪，不等 apiserver 自己（显然） |
| scheduler | `APIServerReadyChan()` **和** `nodeReady` | `embed.Scheduler+5`、`+6` | 双门闩；`nodeReady` 又含"untaint 节点" |
| controller-manager | `APIServerReadyChan()` | `embed.ControllerManager+5` | — |
| kubelet | `APIServerReadyChan()` | `embed.Kubelet+5` | 失败时 `RequestShutdown("kubelet exited")` |
| kube-proxy | `APIServerReadyChan()` | `embed.KubeProxy+5` | 失败时 `RequestShutdown("kube-proxy exited")` |
| cloud-controller-manager | `ccmRBACReady` | `Executor.CloudControllerManager`（接口 42 行） | RBAC 就绪门闩 |
| 控制器/清单/token | `APIServerReadyChan()` | `startOnAPIServerReady+4` | 由 `runControllers` 承接 |
| 就绪通知 goroutine | `ETCDReadyChan()` 然后 `APIServerReadyChan()` 再 `StartupHooksWg.Wait()` | `pkg/cli/server/server.go` · `run+613`、`+617`、`+619` | 决定 `READY=1` 的时机 |

**门闩的构造方式**：`util.APIServerReadyChan`（133）先 `make(chan struct{})`（+1），起 goroutine 调 `WaitForAPIServerReady`（+4），成功才 `close(ready)`（+8）；**失败不关闭 channel**，而是 `signals.RequestShutdown(errors.WithMessage(err, "failed to wait for API server to become ready"))`（+5）——即"等不到就关机"，不是"一直等"。

**未 Bootstrap 会 panic**：`embed.APIServerReadyChan`（431）在 `e.apiServerReady == nil` 时 `panic("executor not bootstrapped")`（+2）。`etcdReady`/`criReady` 同理（438、445）。这是接口契约的硬约束——先 `Bootstrap`，后取 channel。

### 2.4 组件启动参数（真实 argsMap 摘要）

| 组件 | 端口 | 关键参数 | 锚点 |
|---|---|---|---|
| apiserver | `secure-port` = `cfg.APIServerPort`（+34） | `bind-address` 缺省用 `cfg.Loopback(false)`（+36）；`allow-privileged=true`（+10）；`authorization-mode=Node,RBAC`（+13，除非给了 `authorization-config`）；`anonymous-auth=false`（+18，除非给了 `authentication-config`）；`enable-admission-plugins=NodeRestriction`（+64）；`profiling=false`（+65）；`cert-dir` 指向 `<data-dir>/tls/temporary-certs`，`MkdirAll 0700`（+6、+7） | `apiServer`（203） |
| scheduler | `secure-port=10259`（+7） | `bind-address=cfg.Loopback(false)`（+6）；`NoLeaderElect` 时 `leader-elect=false`（+13） | `scheduler`（155） |
| controller-manager | `secure-port=10257`（+16） | `controllers=*,tokencleaner`（+3）；`use-service-account-credentials=true`（+17）；`allocate-node-cidrs=true`（+8）；`NoLeaderElect` 时 `leader-elect=false`（+28）；未关 CCM 时 `configure-cloud-routes=false`（+31） | `controllerManager`（108） |

**三个"用户给了就不设"的守卫值得记**：apiserver 的 `authorization-mode`、`anonymous-auth`、`service-account-signing-key-file`/`service-account-key-file` 都是**先查用户是否已在 `ExtraAPIArgs` 里给了对应键，给了就跳过并打 Warn**（+12、+17、+22）。这是排查"我改了认证行为却没生效"的第一现场——不是没生效，是**被跳过了**。

**节点地址优先级**：`kubelet-preferred-address-types` 默认 `InternalIP,ExternalIP,Hostname`，开了 `--flannel-external-ip` 才换成 `ExternalIP,InternalIP,Hostname`（`apiServer`+51~+54）。多环境（多云/跨网）下这是排障热点。

### 2.5 逐跳调用链（编号对齐生产步骤）

```
run+0 （`pkg/cli/server/server.go` · `run+0`）
  ├─ S2 权限校验（run+42~+46）
  ├─ S3 serverConfig 组装（run+65 起，126 行起的大段赋值）
  ├─ S4 run+530 server.PrepareServer → PrepareServer+0
  │     ├─ PrepareServer+1 setupDataDirAndChdir
  │     ├─ PrepareServer+5 setNoProxyEnv
  │     ├─ PrepareServer+9 control.Prepare+0 → control.Prepare+2 prepare、control.Prepare+6 setupTunnel、control.Prepare+14~+17 authArgs、control.Prepare+18 authenticator.FromArgs
  │     └─ PrepareServer+13 Runtime.Handler = handlers.NewHandler
  ├─ S5 run+595 if cfg.DisableAgent → run+597 agent.RunStandalone；else → run+601 agent.Run
  ├─ S6/S7/S8 就绪通知 goroutine（run+611~+624）
  └─ S6 run+626 server.StartServer → StartServer+0
        ├─ StartServer+1 control.Server+0
        │     ├─ control.Server+1  cfg.Cluster.Start（`pkg/cluster/cluster.go` · `Cluster.Start+0`）
        │     ├─ control.Server+11 !DisableAPIServer → control.Server+12 go waitForAPIServerHandlers → control.Server+14 apiServer+0
        │     ├─ control.Server+19 !DisableScheduler → control.Server+20 scheduler+0 → scheduler+45 executor.Scheduler
        │     ├─ control.Server+24 !DisableControllerManager → control.Server+25 controllerManager+0 → controllerManager+44 executor.ControllerManager
        │     └─ control.Server+30 !DisableCCM||!DisableServiceLB → control.Server+31 cloudControllerManager
        ├─ StartServer+11 StartupHooks 逐个跑
        ├─ StartServer+16 go startOnAPIServerReady
        ├─ S11 StartServer+18 printTokens
        └─ S11 StartServer+22 writeKubeConfig
```

| 调用方与符号 | 关系 | 被调用方与符号 | 触发与输入 | 返回与后续处理 | 错误、状态与副作用 |
|---|---|---|---|---|---|
| `pkg/cli/server/server.go` · `run+626` | 同步调用 | `pkg/server/server.go` · `StartServer+0` | serverConfig + cfg | 返回 error | 进程退出 |
| `StartServer+1` | 同步调用 | `control.Server+0` | ctx、wg、Control | 返回 error | 包装为 `starting kubernetes` |
| `control.Server+14` | 同步调用 | `apiServer+0` | Control | 返回 error | 只挂 goroutine，立即返回 |
| `embed.Scheduler+0` | 同步调用 | `executor.Scheduler` → `pkg/executor/embed/embed.go` · `Scheduler+0` | nodeReady + args | 返回 error | 只挂 goroutine，立即返回 |
| `embed.Scheduler+12` | goroutine 内调用 | `command.ExecuteContext(ctx)` | 双门闩解除后 | error 非 nil | `RequestShutdown("scheduler exited")` |
| `startOnAPIServerReady+5` | 同步调用 | `runControllers+0` | ctx、config | 返回 error | `logrus.Fatalf("failed to start controllers")` |
| `runControllers+9` | 同步调用 | `stageFiles+0` | sc、controlConfig | 返回 error | 包装为 `failed to stage files` |
| `runControllers+50` | 起 goroutine | `setNodeLabelsAndAnnotations+0` | NodeClient | 轮询 1 秒 | 打不上只打日志 |
| `pkg/cli/server/server.go` · `run+623` | 同步调用 | `systemd.SdNotify(true, "READY=1\n")` | 无 | — | 单元转 ready |

### 2.6 失败传播与必须保持的规则

| 规则 | 依据 | 破坏后果 |
|---|---|---|
| **一个组件异常 = 整个进程退** | `embed.Kubelet+13`、`embed.APIServer+20`、`embed.Scheduler+14`、`embed.ControllerManager+13` 都调 `signals.RequestShutdown` | 若改成只打日志，会出现"apiserver 死了但进程还活着、systemd 显示 healthy"的假健康 |
| **`StartServer` 里 `control.Server` 失败必须返回** | `StartServer+1` 包成 `starting kubernetes` | 若吞掉，后面的 token/kubeconfig 会在没有 apiserver 的情况下照样写 |
| **`APIServerReadyChan` 失败必须关机而非阻塞** | `util.APIServerReadyChan+5` | 改成阻塞会让进程永远假活，systemd `Type=notify` 永远不会收到 ready |
| **scheduler 必须等 nodeReady** | `scheduler+30`、`+38`、`embed.Scheduler+6` | 去掉会导致 scheduler 首轮调度找不到可用节点 |
| **etcd 失败不影响 apiserver 门闩** | apiserver 只等 `ETCDReadyChan` | 若 etcd 起不来，apiserver 永远不会 Execute，但**不会**打 `kubelet exited` 之类错误——排查时要看 `ETCD server is now running` 有没有出现 |
| **`IsSelfHosted` 返回 false** | `embed.IsSelfHosted+1` | 该开关决定部分分支，改动会影响"是否自托管"判定 |

```mermaid
flowchart TD
    A["pkg/cli/server/server.go run+626 StartServer"] --> B[control.Server+0]
    B --> B1["control.Server+1 cfg.Cluster.Start<br/>存储/etcd"]
    B --> B2["control.Server+11 !DisableAPIServer<br/>→ apiServer+0 构造 argsMap"]
    B --> B3["control.Server+19 !DisableScheduler<br/>→ scheduler+0 nodeReady"]
    B --> B4["control.Server+24 !DisableControllerManager<br/>→ controllerManager+0"]
    B --> B5["control.Server+30 !DisableCCM||!DisableServiceLB<br/>→ cloudControllerManager"]
    A --> C["StartServer+16 go startOnAPIServerReady"]
    A --> D["StartServer+18 printTokens"]
    A --> E["StartServer+22 writeKubeConfig"]
    B1 -.ETCDReadyChan.-> B2
    B2 -.APIServerReadyChan.-> C
    B2 -.APIServerReadyChan.-> B4
    B2 -.APIServerReadyChan+nodeReady.-> B3
    C --> F[runControllers+0<br/>→ stageFiles / 控制器 / 标签]
    B3 --> G[embed.Scheduler+12 ExecuteContext]
    C --> H[embed.ControllerManager+11 ExecuteContext]
    I[kubelet goroutine<br/>embed.Kubelet+11] -.APIServerReadyChan.-> I
    I --> J[注册 Node → untaint → 关 nodeReady]
    J -.nodeReady.-> B3
```

---

## 3. 验证、缺口与后续修改

### 3.1 本节小结

本篇全部结论为**源码回核**所得，未在任何真实集群上运行；启动耗时与各日志的真实出现顺序标 `[待运行验证]`。回核中**主动订正了一个直觉性错误**：控制面组件常被理解成"fork 出来的外部二进制"，实际默认走 embedded 执行器，是**本进程内的 goroutine**——这意味着它们的崩溃不是"子进程退出"，而是通过 `signals.RequestShutdown` 让主进程退。

### 3.2 代码回核记录

| 核对项 | 方式 | 结果 |
|---|---|---|
| 组件是 goroutine 而非外部进程 | 读 `pkg/executor/embed/embed.go` 137~315 | 已确认 |
| 门闩矩阵 | 逐条读各组件的 `<-...ReadyChan()` | 已确认（8 行矩阵全有锚点） |
| 启动顺序 PrepareServer → agent → StartServer | `grep -n` 命中 591/658/662/687 | 已确认 |
| `--disable-agent` 走 `RunStandalone` 且端点设 `/dev/null` | 读 `run` 656~665 | 已确认 |
| `k3s is up and running` 与 `SdNotify(READY=1)` | 读 `run` 672~685 | 已确认 |
| scheduler 双门闩（含 untaint 等待） | 读 `control.scheduler` 155~200 | 已确认 |
| 三个"用户给了就不设"的守卫 | 读 `apiServer` 215~230 | 已确认 |
| apiserver 就绪失败会关机 | 读 `pkg/util/api.go` 133~145 | 已确认 |

### 3.3 已知缺口和待验证事项

| 项 | 状态 |
|---|---|
| `waitForUntaintedNode` 的具体轮询参数与超时 | 未在本篇展开，属 CCM/污点链路 |
| `waitForAPIServerHandlers`（`control.Server+12`）里 handler 的注册细节 | 未展开，涉及隧道与鉴权，见 `07`、`12` |
| `cloudControllerManager+0` 的参数构造 | 未逐条回核，只确认了开关与门闩 |
| etcd 未起时 apiserver 的**实际卡住表现** | 代码已确认为"永不 Execute"；真实日志顺序 `[待运行验证]` |
| `signals.RequestShutdown` 之后主进程的实际退出时序 | 未展开，见 `10-外部进程与执行器管理.md` 与信号机制 |
| 真实启动下各条日志的出现顺序与耗时 | `[待运行验证]` |

### 3.4 修改联动清单、源码索引与关联文档

**改这块前必查**：

1. 改组件启动条件（四个 `Disable*`）→ 必须同时看 `control.Server+11/+19/+24/+30` 与 `pkg/cli/cmds/server.go` 的 flag 定义，漏一处会出现"flag 存在但组件照起"。
2. 改门闩顺序 → `util.APIServerReadyChan` 的构造点（`embed.Bootstrap+1`）与所有 `<-APIServerReadyChan()` 消费点成对出现；改"谁等谁"必须同步更新本表。
3. 改组件失败语义（比如从"关机"改成"打日志"）→ 四个 `signals.RequestShutdown` 调用点，且会直接影响 systemd `Type=notify` 的就绪判定，务必同步验证 `k3s is up and running` 的出现条件。
4. 改 apiserver 默认参数 → `apiServer` 的 argsMap，注意三个"用户给了就跳过"的守卫（+12、+17、+22）会被静默绕过。
5. 改 scheduler 启动条件 → `scheduler+30`（APIServerReady）与 `+38`（untaint）双门闩，加第三个条件时注意 `embed.Scheduler+6` 也在那个 channel 上等。

**源码索引（文件:函数:行号）**：

| 符号 | 位置 |
|---|---|
| `run` | ``pkg/cli/server/server.go` · `run` `+0`` |
| `PrepareServer` | ``pkg/server/server.go` · `PrepareServer` `+0`` |
| `StartServer` | ``pkg/server/server.go` · `StartServer` `+0`` |
| `startOnAPIServerReady` | ``pkg/server/server.go` · `startOnAPIServerReady` `+0`` |
| `runControllers` | ``pkg/server/server.go` · `runControllers` `+0`` |
| `stageFiles` | ``pkg/server/server.go` · `stageFiles` `+0`` |
| `printTokens` | ``pkg/server/server.go` · `printTokens` `+0`` |
| `writeKubeConfig` | ``pkg/server/server.go` · `writeKubeConfig` `+0`` |
| `setNodeLabelsAndAnnotations` | ``pkg/server/server.go` · `setNodeLabelsAndAnnotations` `+0`` |
| `Prepare` / `Server` | ``pkg/daemons/control/server.go` · `Prepare` `+0`` / `:69` |
| `controllerManager` / `scheduler` / `apiServer` / `cloudControllerManager` | ``pkg/daemons/control/server.go` · `controllerManager` `+0`` / `:155` / `:203` / `:361` |
| `Executor`（接口）/ `Set` / `APIServer` / `Scheduler` / `APIServerReadyChan` | ``pkg/daemons/executor/executor.go` · `Executor` `+0`` / `:157` / `:193` / `:200` / `:260` |
| `Bootstrap` / `Kubelet` / `KubeProxy` / `APIServerHandlers` / `APIServer` / `Scheduler` / `ControllerManager` / `CloudControllerManager` | ``pkg/executor/embed/embed.go` · `e.Bootstrap` `+0`` / `:197` / `:218` / `:239` / `:244` / `:272` / `:294` / `:315` |
| `APIServerReadyChan()`（方法）/ `IsSelfHosted` | ``pkg/executor/embed/embed.go` · `e.APIServerReadyChan` `+0`` / `:452` |
| `APIServerReadyChan`（util） | ``pkg/util/api.go` · `APIServerReadyChan` `+0`` |
| `RunStandalone` / `Run`（agent） | ``pkg/agent/run.go` · `RunStandalone` `+0`` / `:301` |

**关联文档**：`README.md`、`01-系统骨架与生产总览.md`、`02-示例-单节点从安装到集群就绪.md`、`04-节点加入与集群成员链路.md`、`05-agent启动与容器运行时接入.md`、`10-外部进程与执行器管理.md`。
