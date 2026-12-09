# agent 启动与容器运行时接入：从进程入口到 kubelet / containerd / CNI / NPC 起来

> 代码基准 `adrian@9058477d1ca155b1f5ea113dab2b08d30e7c6184`（工作区干净，仅 `docs/sourceReader/` 未跟踪）· 核实日期 2026-12-09 · 本篇范围：**k3s agent 进程**从二进制入口（reexec / multicall）→ CLI 参数门 → 向 control-plane 取配置与证书 → 运行时三选一（docker / 外部 CRI endpoint / 内置 containerd 子进程）→ containerd 配置落盘与启动 → kubelet 与 kube-proxy 起来 → CNI（flannel）与网络策略（npc）起来，以及这条链上的硬失败 / 软失败与三个「门闩」channel。**本篇不重复**：安装脚本细节见 02；server 侧启动与集群就绪见 03；节点成员、learner 与 etcd 加入见 04；server 端如何签发证书的内部实现（CSR 审批、signer）本篇只描述调用点，不展开。
> **记法**：`pkg/agent/run.go` · `run`（56）= 该文件第 55 行是 `run` 的声明行；`run+58`（114） = 相对声明行偏移 58 行（即第 113 行）。锚点全部为**当前工作区真实行号**，可用 `grep -n` 复核；偏移一律相对声明行，同名词汇（Run/Agent/Get/Set/Setup/Prepare/Connection/Configure）所在行必须带文件路径。

---

## 0. 结论速览

### 0.1 这条链路解决什么

一台 k3s agent 节点（不带 control-plane 的普通工作节点）要能跑工作负载，必须在同一个进程里把五件事按顺序接起来：

1. **拿到「这个集群长什么样」**——apiserver 地址、cluster-cidr / service-cidr、pause 镜像、snapshotter、是否禁用 kube-proxy 等，全部由 agent 向 control-plane 的 supervisor HTTP 端点取回（`pkg/agent/config/config.go` · `getConfig`（819）），而不是本地配置文件。
2. **拿到「我是谁」的凭证**——节点身份、节点密码、client 证书与 serving 证书；没有 client-kubelet 证书就必须有 `--token`。
3. **把容器运行时（CRI）准备好**——三选一：docker（走 cri-dockerd）、外部 CRI endpoint（k3s 不管进程）、内置 containerd（k3s 生成 config.toml 并 fork 出 containerd 子进程）。
4. **让 kubelet 起来**——kubelet 等的是「CRI 就绪」这个门闩，不是「apiserver 就绪」；配置由 k3s 写成的 drop-in 提供。
5. **把网络接通**——先等 apiserver 就绪，再写 CNI conflist 与 flannel 配置、等 PodCIDR、跑 flannel 后端，最后跑网络策略控制器 npc。

k3s 的巧妙之处是它**不是把 kubelet / containerd 拉成外部程序**，而是把 upstream 代码（kubelet、kube-proxy、cri-dockerd、containerd）编译进同一个二进制，通过一张 `Executor` 接口表（`pkg/daemons/executor/executor.go`）在**本进程内调用**；只有 containerd 是真正 fork 出来的子进程（`pkg/agent/containerd/containerd.go` · `Run`（56））。另一个关键设计是「**软失败优先**」：配置取不到、kube-proxy 配置取不到、ipset 不可用，这些都不让进程退出，只有 containerd 退出、kubelet 退出、flannel 退出这类「核心组件没了」才 `signals.RequestShutdown`。

下面每条结论都给出可回核的锚点。

### 0.2 关键结论、适用范围与不做什么

| # | 关键结论 | 证据 |
|---|---|---|
| 1 | 生产用的 `bin/k3s` 与发行包里的 `k3s` **不是同一个 main**：`bin/k3s` 编 `./cmd/server`，发行包 `k3s` 编 `./cmd/k3s`；两者的 agent 路径都最终走 `pkg/cli/agent` | 构建行见 `scripts/build:184-185`（`CGO_ENABLED=1 "${GO}" build ... -o bin/k3s${BINARY_POSTFIX} ./cmd/server`）与 `scripts/package-cli:74-75`（`CGO_ENABLED=0 "${GO}" build ... -o ${CMD_NAME} ./cmd/k3s`）；这两个脚本没有函数声明，只能记 file:line，详见 §2.2 |
| 2 | containerd / crictl / kubectl / ctr 之所以能作为「同名命令」被 exec 出来，是因为 `reexec.Register` + `reexec.Init()`，不是磁盘上真有这些二进制 | `cmd/server/main.go` · `init+1`（33）`reexec.Register("containerd", containerd.Main)`、`init+2/3/4`（34/35/36）；`main+3`（53）`if reexec.Init() {` |
| 3 | 发行包把 `containerd crictl kubectl k3s-agent k3s-server …` 软链到 `k3s`， multicall 靠 `argv[0]`  basename 分流 | `scripts/package-cli+10~+12` 循环 `ln -s k3s bin/$i`；`pkg/cli/agent/agent.go` · `Run+3`（34）`proctitle.SetProcTitle(os.Args[0] + " agent")` |
| 4 | `cmd/agent/main.go` 既没有 `reexec.Register` 也没有 `initExecutor`/`executor.Set`，它不是构建产物引用的入口 | `cmd/agent/main.go` · `main+4`（19）`cmds.NewAgentCommand(agent.Run)`（全文件 25 行无 `reexec`）；对比 `cmd/server/main.go` · `main+11`（61）`cmds.NewServerCommand(initExecutor(server.Run))` |
| 5 | agent 的两个硬必填门是 `--token is required` 与 `--server is required`，且「有没有 client-kubelet 证书」决定 token 是否必需 | `pkg/cli/agent/agent.go` · `Run+47`（78）、`+48`（79）、`Run+49`（80）`tls.LoadX509KeyPair`、`+51`（82）条件、`+52`（83）`--token is required`、`+55`（86）`--server is required` |
| 6 | 「配置从服务器取」这件事是**无限重试**的：5 秒一轮、factor 1.0、成功即取消 | `pkg/agent/config/config.go` · `Get+10`（66）`wait.JitterUntilWithContext`、`+13`（69）`Waiting to retrieve agent configuration; server is not ready`、`+17`（73）`5*time.Second, 1.0, true` |
| 7 | 运行时三选一在 `pkg/agent/config/config.go` 里一次定完：docker → `RuntimeSocket = CRIDockerd.Address`；外部 endpoint → 原样；否则内置 containerd → `RuntimeSocket = Containerd.Address` | `pkg/agent/config/config.go` · `get+181`（620）、`+185`（624）、`+186`（625）、`+187`（626）、`+188`（627）、`+190`（629）、`+193`（632）、`+196`（635） |
| 8 | 内置 containerd 的 socket 与 state 目录是**Linux 专用常量**，snapshotter 不满足条件时直接报错（不自愈降级） | `pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+1`（18）、`+2`（19）、`+12`（29）、`+18`（35）、`+22`（39）、`+24`（41）、`+28`（45） |
| 9 | containerd 是被 fork 出来的子进程，日志走 lumberjack 轮转；它退出即整机 shutdown | `pkg/agent/containerd/containerd.go` · `Run+7`（63）lumberjack、`+48`（104）`Running containerd …`、`+49`（105）`exec.CommandContext`、`+55`（111）`cmd.Run()`、`+57`（113）`RequestShutdown` |
| 10 | kubelet 等的是 CRI 门闩；kube-proxy 不等 CRI，只等「kube-proxy 是否被禁用」这个问题有答案 | `pkg/daemons/agent/agent.go` · `Agent+6`（41）`<-executor.CRIReadyChan()`、`+13`（48）`config.KubeProxyDisabled`；对比 `pkg/agent/run.go` · `run+107`（163）`<-executor.APIServerReadyChan()` |
| 11 | kubelet 配置是「三层 drop-in」：`00-k3s-defaults.conf` 由代码生成，`10-cli-config.conf` / `20-cli-config-dir` 来自用户 `--kubelet-arg` | `pkg/daemons/agent/agent.go` · `writeKubeletConfig+5`（162）、`extractConfigArgs+34~+35`（137/138）、`+42~+43`（145/146） |
| 12 | CNI 与 NPC 挂在 `executor.CNI` 里，NPC 受 `DisableNPC` 门；ipset 不可用是**软失败**（跳过 NPC，进程继续） | `pkg/executor/embed/embed.go` · `CNI+8/+9`（414/415）、`+12/+13`（418/419）、`+16/+17`（422/423）；`pkg/agent/netpol/netpol.go` · `Run+3/+4`（61/62）`return nil` |
| 13 | flannel 必须先拿到 PodCIDR 才跑后端；apiserver 侧的 RBAC 权限不足会**换 kubeconfig** 而不是报错 | `pkg/agent/flannel/setup.go` · `Run+20/+21`（109/110）、`+23`（112）、`+28/+29`（117/118）、`+33/+34`（122/123）；`waitForPodCIDR+13`（164） |
| 14 | `kube-proxy` 的 conntrack 参数被 k3s 用「借 kube-proxy 的 flag 表解析」的方式提前读出来，再自己写 sysctl；rootless 直接跳过 | `pkg/agent/run.go` · `getConntrackConfig+12`（225）、`+13`（225）、`+14`（226）、`+17`（229）、`+22`（234）、`+27`（239）、`+32`（244）、`+8/+9`（220/221） |
| 15 | 只有 server 返回 `500 Internal Server Error` 才让「取 kube-proxy 配置」硬失败；其它错误（含 401，说明 server 版本太老没有 readyz）走软路径 | `pkg/agent/config/config.go` · `getKubeProxyDisabled+10`（804）、`+15`（808）、`+19`（812） |
| 16 | 网络版本（IPv4 / IPv6 / dual-stack）在 agent 侧做三处交叉校验，Windows agent 直接拒绝 IPv6 | `pkg/agent/run.go` · `run+27`（83）、`+32`（87）、`+40`（95）；`pkg/agent/config/config.go` · `validateNetworkConfig`（836） |
| 17 | 预导入镜像必须走 CRI 客户端，直连 containerd image service 会忽略 mirror / rewrite / registry 配置 | `pkg/agent/containerd/containerd.go` · `PreloadImages+10`（139）`cri.Connection`、`+7~+9`（136~138）注释 |
| 18 | 本文**没有做生产实测**：§1.4 的日志序列是按代码顺序推断出来的；Windows / rootless 分支只做了代码级核对 | 见 §3.3 |

**本篇不覆盖**：server 端 supervisor 路由注册与 CSR 审批实现（见 03）；安装脚本 `install.sh` 与 systemd unit 生成（见 02）；`k3s-server` 的成员加入与 learner 晋升（见 04）；rootless 的完整实现（`pkg/agent/rootless` 只在门闩处引用）；stargz / nix 的 image service 进程本体不在本仓库（见 §3.3）。

---


### 0.3 2026-12-09 代码基准（HEAD@9058477d1c）新增特性与修补
- **apiserver 负载均衡策略 (`--apiserver-lb-policy`)**：新增 `first`（默认，顺序故障转移）与 `weighted-random`（按权重加权随机选择健康 server 节点，刚恢复的 server 获优先权重 `preferredWeight=2`），代理层逻辑在 `pkg/agent/loadbalancer`（`SetPolicy`+0、`getDialOrder`+0）与 `pkg/agent/proxy/apiproxy.go`（`SetAPIServerLBPolicy`+0）。
- **Flannel VXLAN DirectRouting 环境变量**：支持通过 `K3S_FLANNEL_DIRECT_ROUTING` / `VXLAN_DIRECT_ROUTING` 等环境变量控制 CNI 模板中的 DirectRouting 渲染（`pkg/agent/flannel/setup.go` · `renderVXLAN`+0），结构体采用 `EnvSlice`（`pkg/daemons/config/env.go` · `EnvSlice.Equal`+0）以实现环境变量对账。
- **etcd Snapshot 清理与 .part 临时文件防护**：快照保存中断产生的 `.part` 临时文件会被自动剔除（`pkg/etcd/snapshot.go` · `listLocalSnapshots`+0），且在 retention 检查时若超过 5 分钟将被自动清理（`snapshotRetention`+0）。
- **Passwd 稳定顺序写**：/etc/passwd 记录按用户名升序排序写盘（`pkg/passwd/passwd.go` · `Write`+0），消除跨系统差异。
- **组件镜像与依赖升级**：containerd 升至 `v2.3.8`，etcd 升至 `v3.7.4`，local-path-provisioner 升至 `v0.0.38`。

## 1. 生产视角：一台 agent 节点从命令到可跑工作负载

### 1.1 本节小结

一句话：**agent 启动 = 「先证明能连上集群」，再「把运行时弄就绪」，最后「把 kubelet、网络、策略依次放行」**。判据非常清晰——出现 `k3s agent is up and running`（`pkg/agent/run.go` · `run+116`（172））说明网络侧起好了；出现 `containerd is now running`（`pkg/agent/cri/cri.go` · `WaitForService+19`（66））说明 CRI 门闩即将打开；出现 `Running kubelet ...`（`pkg/daemons/agent/agent.go` · `startKubelet+16`（81））说明 kubelet 已交棒。典型失败文案有四条：`--token is required`（`pkg/cli/agent/agent.go` · `Run+52`（83））、`Waiting to retrieve agent configuration; server is not ready: ...`（`pkg/agent/config/config.go` · `Get+13`（69））、`Failed to validate connection to cluster at ...`（`pkg/agent/run.go` · `createProxyAndValidateToken+27`（352））、`failed to start container runtime`（`pkg/agent/run.go` · `run+98`（154））。前两条是「等待」，后两条一条是重试、一条是致命。

### 1.2 生产步骤表

| # | 生产环节 | 触发条件 | 用户可见结果（日志 / 落盘对象） | 失败后的表现 |
|---|---|---|---|---|
| S1 | 命令落到二进制、按 `argv[0]` 决定「是谁在跑」 | `systemctl start k3s-agent`、`k3s agent`，或 `crictl` 这类软链 | 进程名 `k3s agent`；软链命令能直接跑出上游工具的Usage | 软链目标缺失 → shell 报 command not found |
| S2 | CLI 入口做前置门（权限 / token / server / node-ip） | `k3s agent` 带 `--server https://IP:6443 --token …` | `Starting k3s agent v1.xx.y+k3s1`（`pkg/cli/agent/agent.go` · `Run+67`（98）） | `--token is required` / `--server is required` / `agent requires additional privilege if not run with --rootless`（`Run+35`（66））——进程直接退出 |
| S3 | 建 `var/lib/rancher/k3s/agent/` 目录、建 supervisor LB 代理、校验 token | `--data-dir` 可写；token 正确 | `agent/` 目录 0700；多 server 时出现 LB 配置 | `Failed to validate connection to cluster at %s: %v` 每 2 秒刷一次，不退出 |
| S4 | 向 control-plane 取集群配置（HTTP `GET /v1-k3s/config`） | server 可达 | 反复出现 `Waiting to retrieve agent configuration; server is not ready: …` 直到成功 | 5 秒一轮无限重试；成功才取消内部 context |
| S5 | 取 / 生成节点身份与证书（client-ca、server-ca、serving-kubelet、client-kubelet、节点密码、node id） | 有 client 证书时走证书路径，否则用 token + 节点密码 | `agent/client-ca.crt`、`agent/server-ca.crt`、`agent/serving-kubelet.crt/.key`、`agent/client-kubelet.crt/.key`、`etc/rancher/node/password`、`etc/rancher/node/id` | 签发失败即 `get` 返回错误 → 回到 S4 的重试外壳 |
| S6 | 落盘 NODE_NAME 与所有运行时路径 | 上一步成功 | `os.Setenv("NODE_NAME", nodeName)`（`pkg/agent/config/config.go` · `get+77`（516））；`agent/kubelet.kubeconfig`、`agent/etc/kubelet.conf.d`、`agent/etc/containerd/`、`agent/images/` | 目录不可写 → 硬失败 |
| S7 | 运行时三选一决策 + containerd 的 Linux 专有落地 | 未设 `--container-runtime-endpoint`、未开 `--docker` | `agent/etc/containerd/config.toml`（version 3）、`agent/etc/containerd/certs.d/<registry>/hosts.toml` | snapshotter 不被支持 → 明确报错并提示改用哪一个（`pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+9`（26）） |
| S8 | 校验网络版本、读 kube-proxy 的 conntrack 参数、写 sysctl | cluster-cidr / service-cidr / node-ip 齐备 | `net/bridge/bridge-nf-call-iptables`、conntrack 三个 sysctl | cidr 与 node-ip 族不匹配 → 直接退出（`pkg/agent/run.go` · `run+32`（88）） |
| S9 | 建立 executor 门闩与 CNI 路径（含 `host-local` 查找） | 内置 flannel 启用 | `agent/etc/cni/net.d/10-flannel.conflist`、`agent/etc/flannel/net-conf.json`；`agent/etc/crictl.yaml`（`pkg/agent/run_linux.go` · `setupCriCtlConfig+28`（48）） | `failed to find host-local` → 硬失败（`pkg/executor/embed/embed.go` · `Bootstrap+38/+39`（175/176）） |
| S10 | 启动容器运行时（三选一分支落地） | S7 的决策结果 | `Running containerd -c ...`（`pkg/agent/containerd/containerd.go` · `Run+48`（104））或 `Running cri-dockerd ...`（`pkg/agent/cridockerd/cridockerd.go` · `Run+8`（32））；`containerd is now running` | containerd 退出 → `containerd exited` → 整机 shutdown |
| S11 | 预导入 `agent/images/` 里的镜像清单 | 目录里有 `*.tar` / `*.txt` | 导入日志、`k8s.io` namespace 下的 pinned label | 导入失败 → `Run` 返回错误 → shutdown |
| S12 | kubelet 通过 CRI 门闩起来 | CRI 就绪 | `Running kubelet ...`（`pkg/daemons/agent/agent.go` · `startKubelet+16`（81））、`agent/etc/kubelet.conf.d/00-k3s-defaults.conf` | `failed to start kubelet` → shutdown |
| S13 | kube-proxy 起来（除非被禁用） | `--disable-kube-proxy` 未设 | `Running kube-proxy ...`（`pkg/daemons/agent/agent.go` · `startKubeProxy+3`（61）） | `failed to start kube-proxy` → shutdown；server 侧禁用则整段跳过 |
| S14 | 等 apiserver 就绪 → 写 CNI 配置 → 同步节点 annotation → 等 PodCIDR → 跑 flannel | apiserver 可访问、节点被分配 PodCIDR | `Flannel found PodCIDR assigned for node <name>`（`pkg/agent/flannel/setup.go` · `waitForPodCIDR+13`（164））、`Wrote flannel subnet file to /run/flannel/subnet.env`（`pkg/agent/flannel/flannel.go` · `flannel+65`（124））、`Running flannel backend`（`flannel+68`（127）） | `flannel failed to wait for PodCIDR assignment`（`pkg/agent/flannel/setup.go` · `Run+34`（132））→ shutdown |
| S15 | 网络策略控制器 npc 起来 | 未设 `--disable-network-policy` | `Starting network policy controller version ...`（`pkg/agent/netpol/netpol.go` · `Run+127`（185）） | ipset 不可用 → `Skipping network policy controller start, ipset unavailable`（`Run+3`（61））继续运行；等 taint 摘除超时 → 硬失败（`Run+52`（110）） |
| S16 | 通知 systemd 就绪 | 进程由 systemd 拉起（`NOTIFY_SOCKET` 存在） | `k3s agent is up and running` 后 `READY=1` | 非 systemd 启动时这段跳过（`pkg/agent/run.go` · `run+115`（171）判空） |

> 表中的日志文案是从源码逐字抄出的模板（`%s` / `%v` 为源码原样）。**这些文案的真实出现顺序与耗时未在实际集群上验证**，本文只按代码顺序推断，标 `[待运行验证]`。

### 1.3 时序图

涉及文件：`cmd/server/main.go`、`pkg/cli/agent/agent.go`、`pkg/agent/run.go`、`pkg/agent/config/config.go`、`pkg/agent/config/config_linux.go`、`pkg/agent/run_linux.go`、`pkg/executor/embed/embed.go`、`pkg/daemons/executor/executor.go`、`pkg/agent/containerd/containerd.go`、`pkg/agent/cri/cri.go`、`pkg/daemons/agent/agent.go`、`pkg/agent/flannel/setup.go`、`pkg/agent/netpol/netpol.go`。

```mermaid
sequenceDiagram
    autonumber
    participant OP as 运维/systemd
    participant BIN as cmd/server/main.go main+3 reexec.Init
    participant CLI as pkg/cli/agent/agent.go Run+27 token门
    participant RUN as pkg/agent/run.go Run+20 调 run
    participant CFG as pkg/agent/config/config.go Get+10 JitterUntil
    participant CTL as control-plane /v1-k3s/config
    participant SYS as pkg/agent/config/config_linux.go applyContainerdOSSpecificConfig+6
    participant EXE as pkg/daemons/executor/executor.go Set+1 / Bootstrap+2
    participant CRI as pkg/agent/containerd/containerd.go Run+49 fork
    participant KUBE as pkg/daemons/agent/agent.go Agent+6 CRIReadyChan
    participant NET as pkg/agent/run.go run+107 APIServerReadyChan
    participant NPC as pkg/agent/netpol/netpol.go Run+128 npc.Run
    OP->>BIN: S1 k3s agent（或软链名）
    BIN->>CLI: S1 cmd/server/main.go main+12 NewAgentCommand
    CLI->>RUN: S2 pkg/cli/agent/agent.go Run+101 agent.Run
    RUN->>RUN: S3 pkg/agent/run.go createProxyAndValidateToken+24 校验 token（2s 轮询）
    RUN->>CFG: S4 pkg/agent/run.go run+1 config.Get
    CFG->>CTL: S4 pkg/agent/config/config.go getConfig+2 GET /v1-k3s/config
    CTL-->>CFG: S5 控制面配置 + CA + kubelet 证书签发
    CFG->>CFG: S6 pkg/agent/config/config.go get+77 Setenv NODE_NAME
    CFG->>SYS: S7 pkg/agent/config/config.go get+190 applyContainerdOSSpecificConfig
    SYS-->>CFG: S7 Containerd.Address = /run/k3s/containerd/containerd.sock
    RUN->>EXE: S9 pkg/agent/run.go run+58 executor.Bootstrap
    EXE->>EXE: S9 pkg/executor/embed/embed.go Bootstrap+25 host-local 查找 + CNIConfDir
    RUN->>CRI: S10 pkg/agent/run.go run+96 go startCRI → run+97 startCRI+7 executor.Containerd
    CRI->>CRI: S10 pkg/agent/containerd/containerd.go Run+55 cmd.Run（子进程）
    CRI->>EXE: S10 pkg/agent/cri/cri.go WaitForService+19 → executor.go CloseIfNilErr+1 close(criReady)
    RUN->>KUBE: S12 pkg/agent/run.go setupTunnelAndRunAgent+14 agent.Agent
    KUBE->>KUBE: S12 等 CRIReadyChan → startKubelet+18 executor.Kubelet
    KUBE->>KUBE: S13 pkg/daemons/agent/agent.go Agent+13 KubeProxyDisabled → startKubeProxy+4
    RUN->>NET: S14 pkg/agent/run.go run+106 go func + run+107 等 APIServerReadyChan
    NET->>NET: S14 pkg/agent/run.go startNetwork+11 executor.CNI → embed.go CNI+8 flannel.Prepare
    NET->>NPC: S15 pkg/executor/embed/embed.go CNI+17 netpol.Run
    NET-->>OP: S16 pkg/agent/run.go run+116 agent is up and running → run+118 SdNotify READY=1
```

### 1.4 一次 agent 启动的典型日志序列与判读

> **声明：下面这段日志序列是按代码顺序推断的，本文未做生产实测**（见 §3.3）。每行右侧的锚点是该文案在源码中的真实位置，可用来确认「为什么这条日志出现在这里」。

```text
Starting k3s agent v1.31.x+k3s1                    pkg/cli/agent/agent.go Run+42（98）
Failed to validate connection to cluster at ...    pkg/agent/run.go createProxyAndValidateToken+27（351）  ← 可反复出现，2 秒一轮
Waiting to retrieve agent configuration; server is not ready: ...   pkg/agent/config/config.go Get+13（69）  ← 5 秒一轮
Annotations and labels have been set successfully on node: ...      （这条在 S14 才出现，见下）
cgroup v2 controllers are not delegated for rootless. Disabling cgroup.   pkg/agent/containerd/config_linux.go SetupContainerdConfig+7（66）
Using containerd config template at .../config-v3.toml.tmpl         pkg/agent/containerd/config.go writeContainerdConfig+12（56）
Running containerd -c var/lib/rancher/k3s/agent/etc/containerd/config.toml   pkg/agent/containerd/containerd.go Run+48（104）
Waiting for containerd startup: ...                pkg/agent/cri/cri.go WaitForService+15（58）  ← 首轮不打印
containerd is now running                          pkg/agent/cri/cri.go WaitForService+19（66）  ← 这一刻 criReady 被关闭
Running kubelet ...                                pkg/daemons/agent/agent.go startKubelet+16（81）
Running kube-proxy ...                             pkg/daemons/agent/agent.go startKubeProxy+3（61）
Flannel found PodCIDR assigned for node <name>     pkg/agent/flannel/setup.go waitForPodCIDR+13（155）
Wrote flannel subnet file to /run/flannel/subnet.env  pkg/agent/flannel/flannel.go flannel+65（124）
Running flannel backend                            pkg/agent/flannel/flannel.go flannel+68（127）
Starting network policy controller version ...      pkg/agent/netpol/netpol.go Run+127（185）
k3s agent is up and running                         pkg/agent/run.go run+116（171）
```

判读要点（按「看到什么 → 说明什么 → 下一步查哪」）：

| 看到的日志 | 说明 | 下一步核对 |
|---|---|---|
| `Waiting to retrieve agent configuration; server is not ready` | 配置外壳还在轮询，S4 未完成 | `pkg/agent/config/config.go` · `Get+17`（73）的 5 秒周期；server 侧 supervisor 是否可达 |
| `Waiting for containerd startup: ...` | containerd 进程已 fork，但 CRI socket 还没应答 | `pkg/agent/cri/cri.go` · `Connection+16`（33）的 `Version` 握手；`agent/containerd/containerd.log` |
| `containerd is now running` | CRI 门闩即将打开（由 `CloseIfNilErr` 关闭 channel） | `pkg/daemons/executor/executor.go` · `CloseIfNilErr+2`（290）；`pkg/executor/embed/embed.go` · `Containerd+1`（391） |
| `Skipping network policy controller start, ipset unavailable` | NPC 被跳过，NetworkPolicy 不生效，但节点仍可跑负载 | `pkg/agent/netpol/netpol.go` · `Run+3`（61）、`Run+8`（66） |
| `Network policy controller waiting for removal of node.kubernetes.io/unschedulable taint` | npc 在等 CCM 摘 taint（cloud-provider=external 的必然阶段） | `pkg/agent/netpol/netpol.go` · `Run+46/+47`（104/105）；超时文案见 `Run+52`（110） |
| `Waiting to retrieve kube-proxy configuration; server is not ready` | kube-proxy 的开关还没确定，agent 侧继续轮询 | `pkg/agent/config/config.go` · `KubeProxyDisabled+7`（88）；硬失败判据 `getKubeProxyDisabled+10`（804） |

---

## 2. 开发视角：当前代码怎样实现

### 2.1 本节小结

代码上这条链是「一个 CLI 入口 + 一个 orchestrator + 一个 config 拉取器 + 一张 Executor 表 + 三个 daemon 包装」。真正的编排全在 `pkg/agent/run.go`（561 行），它是本篇的主文件；`pkg/agent/config/config.go`（845 行）负责把「服务器给的 JSON」翻译成「本地一堆路径 + 证书 + 运行时选择」；`pkg/daemons/executor/executor.go`（293 行）只提供一张接口与「未初始化就返回 ErrNotInitialized / 返回 nil channel」的守卫；`pkg/executor/embed/embed.go`（461 行）是把 upstream 组件在本进程内调起来的实现；`pkg/daemons/agent/agent.go`（263 行）与 `pkg/daemons/agent/agent_linux.go`（170 行）负责 kubelet / kube-proxy 的参数与 drop-in；`pkg/agent/containerd/` 负责 containerd 的配置文件与子进程；`pkg/agent/flannel/` 与 `pkg/agent/netpol/` 负责 CNI 与网络策略。

### 2.2 实现地图

| 包 / 文件 | 职责（本篇关心的部分） |
|---|---|
| `scripts/build:185`、`scripts/package-cli:75`、`scripts/package-cli:10-12`、`scripts/package-cli:15` | 决定「哪个 main 被编译」以及「哪些软链名存在」。`scripts/build:185` 用 `./cmd/server` 出 `bin/k3s`；`scripts/package-cli:75` 用 `./cmd/k3s` 出发行包；`scripts/package-cli:10-12` 造 `containerd/crictl/kubectl/k3s-agent/k3s-server/…` 软链；`scripts/package-cli:15` 起一段造 CNI 插件二进制（`bandwidth/bridge/firewall/flannel/host-local`） |
| `cmd/server/main.go` | 生产 agent 的真实入口：注册 reexec（containerd/kubectl/crictl/ctr）、`reexec.Init()`、`initExecutor` 里 `embed.New` + `executor.Set`，把 agent 与 server 挂在同一个 CLI 上 |
| `cmd/k3s/main.go` | multicall 入口：先 `runCLIs` 按 `argv[0]` 分流外部 CLI 名，再按子命令名挂 internal/external CLI action |
| `cmd/agent/main.go` | 一个「裸 agent 入口」（`main+4`（19） 调 `agent.Run`），**没有 reexec、没有 executor.Set**；未在构建脚本中被引用 |
| `pkg/cli/agent/agent.go` | agent 命令入口：进程标题、cgroup2 迁移、日志初始化、信号 context、权限门、token/server 门、flannel-iface 反推 node-ip、datadir、spegel bootstrap、metrics/pprof 路由 |
| `pkg/agent/run.go` | agent 编排主文件：`run` / `Run` / `RunStandalone` / `startCRI` / `startNetwork` / `getConntrackConfig` / `configureNode` / `setupTunnelAndRunAgent` |
| `pkg/agent/run_linux.go` | 写 `agent/etc/crictl.yaml`（Linux 专用） |
| `pkg/agent/config/config.go` | 配置获取外壳 `Get`、真正的取数与落盘 `get`、证书与 kubeconfig 生成、运行时三选一、网络参数校验 |
| `pkg/agent/config/config_linux.go` | containerd 的 Linux 落地（state/socket/snapshotter 校验）、BlockIO/RDT、cri-dockerd socket |
| `pkg/agent/containerd/config_linux.go` | 生成 containerd 配置（userns / cgroups 判定、runtime 查找、SELinux）与 `containerd` 启动参数 |
| `pkg/agent/containerd/config.go` | 模板代次选择（v3 / v2）、写 config.toml、写 `certs.d/<registry>/hosts.toml` |
| `pkg/agent/containerd/containerd.go` | fork containerd 子进程 + 轮转日志 + 等 CRI + 预导入镜像（`PreloadImages`） |
| `pkg/agent/cri/cri.go` | CRI gRPC 连接与「等 CRI 可用」的重试循环 |
| `pkg/agent/cridockerd/cridockerd.go` | 在本进程内跑 cri-dockerd 命令（docker 路线） |
| `pkg/agent/templates/templates.go` | containerd 配置模板 v2 / v3 与 hosts.toml 模板 |
| `pkg/daemons/executor/executor.go` | `Executor` 接口 + 全局单例 `Set` / `Get` + 未初始化守卫 + 三个就绪 channel 的 getter |
| `pkg/executor/embed/embed.go` | `Embedded` 实现：`Bootstrap` 建门闩与 CNI 路径；`Kubelet` / `KubeProxy` 调 upstream 命令；`Containerd` / `Docker` / `CRI` 处理运行时；`CNI` 处理 flannel 与 NPC |
| `pkg/daemons/agent/agent.go` | 等 CRI 门闩 → 起 kubelet；判 `KubeProxyDisabled` → 起 kube-proxy；kubelet drop-in 的抽取与写盘 |
| `pkg/daemons/agent/agent_linux.go` | kubelet / kube-proxy 的 Linux 参数表（`CADVISOR_CONTAINERD_ENDPOINT`、cgroup 检查、rootless 配置等） |
| `pkg/agent/flannel/setup.go`、`flannel.go` | 写 CNI conflist、写 flannel net-conf、等 RBAC / PodCIDR、跑 flannel 后端、写 subnet.env |
| `pkg/agent/netpol/netpol.go` | 等节点 Ready 与 taint 摘除，组装并运行 kube-router 的 network policy controller |
| `pkg/agent/loadbalancer/` | agent 侧 apiserver 负载均衡：`LoadBalancer`（`New`+0）按 `Policy`（`first` / `weighted-random`）选健康 server，`servers.go` 的 `serverList` 维护地址表与健康探测（`getDialOrder`+0）；``pkg/agent/run.go` · `createProxyAndValidateToken+14`（339）校验策略合法性 |
| `pkg/agent/proxy/apiproxy.go` | `Proxy` 接口与 `NewSupervisorProxy`：supervisor 地址 / apiserver 端口 / `SetAPIServerLBPolicy`（170）透传到 loadbalancer，`setSupervisorPort`（117）把各 server 的 6443 端口对齐 |
| `pkg/cgroups/cgroups_linux.go` | `Validate`（启动前置）与 `CheckCgroups`（控制器探测，kubelet/containerd 共用） |

> 三条容易被忽略的实现细节：
> 1. `executor` 是**包级单例**（`pkg/daemons/executor/executor.go` · `Set`（157）），没 `Set` 就没有实现——这是 `cmd/agent/main.go` 与 `cmd/server/main.go` 的关键差别。
> 2. `getContainerdArgs`（`pkg/agent/containerd/config_linux.go`（38））里有一段「只有配置版本 < 3 才追加 `-a/--state/--root`」的历史包袱（`getContainerdArgs+9~+13`（47~51））：v3 模板里已经写了 `root`/`state`/`address`，命令行再给会冲突。
> 3. `containerd.Run` 会把父进程的 `NOTIFY_SOCKET` **剔除**（`pkg/agent/containerd/containerd.go` · `Run+32`（88）），避免子进程向 systemd 发出假就绪通知；`CONTAINERD_` 前缀的环境变量被剥掉前缀后透传（`Run+37`（93）、`Run+41`（97））。

### 2.3 运行时三选一决策矩阵

决策发生在 `pkg/agent/config/config.go` · `get+181~+196`（620~635）；进程启动发生在 `pkg/agent/run.go` · `startCRI`（182）；进程实现分别在 `pkg/executor/embed/embed.go`、`pkg/agent/containerd/containerd.go`、`pkg/agent/cridockerd/cridockerd.go`。

| 判据字段 | docker 路线 | 外部 CRI endpoint | 内置 containerd（默认） |
|---|---|---|---|
| 判据来源 | `nodeConfig.Docker`（`--docker`）：`pkg/agent/config/config.go` · `get+181`（620） | `nodeConfig.ContainerRuntimeEndpoint != ""`：`pkg/agent/config/config.go` · `get+187`（626） | 前两条都不成立：`pkg/agent/config/config.go` · `get+190`（629） |
| `RuntimeSocket` 取值 | `nodeConfig.CRIDockerd.Address`：`pkg/agent/config/config.go` · `get+186`（625），值由 `pkg/agent/config/config_linux.go` · `applyCRIDockerdOSSpecificConfig+1`（80）给出 `unix:///run/k3s/cri-dockerd/cri-dockerd.sock` | 用户给的 endpoint 原样：`pkg/agent/config/config.go` · `get+188`（627） | `nodeConfig.Containerd.Address`：`pkg/agent/config/config.go` · `get+196`（635），值由 `pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+2`（19）给出 `/run/k3s/containerd/containerd.sock` |
| 谁启动进程 | k3s 在本进程内跑 cri-dockerd 命令：`pkg/agent/cridockerd/cridockerd.go` · `Run+6`（30）`cmd.NewDockerCRICommand` | **k3s 不启动任何进程**，只等 socket：`pkg/executor/embed/embed.go` · `CRI+3`（401）`cri.WaitForService` | k3s fork 出 containerd 子进程：`pkg/agent/containerd/containerd.go` · `Run+49`（105）`exec.CommandContext` |
| 配置谁写 | `setupDockerCRIConfig`（`pkg/agent/cridockerd/cridockerd.go` · `Run+1`（25）） | 用户自己（k3s 不写） | `pkg/agent/containerd/config_linux.go` · `SetupContainerdConfig`（59）→ `pkg/agent/containerd/config.go` · `writeContainerdConfig`（45） |
| snapshotter 处理 | 不适用（由 docker 管） | 不适用（由外部运行时管） | `pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+6`（23）的 `switch`：`overlayfs` 校验失败报错（`+8/+9`（25/26））、`fuse-overlayfs`（`+12/+13`（29/30））、`stargz`（`+17/+18/+22`（34/35/39））、`nix`（`+23/+24/+28`（40/41/45））；模板侧 `disable_snapshot_annotations` 见 `pkg/agent/templates/templates.go` · `ContainerdConfigTemplateV3+36`（216） |
| image service（额外 socket） | 无 | 无 | `stargz` → `/run/containerd-stargz-grpc/containerd-stargz-grpc.sock`（`pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+22`（39））；`nix` → `${Containerd.State}/nix-snapshotter.sock`（`applyContainerdOSSpecificConfig+28`（45）） |
| CNIPlugin 标志 | `pkg/agent/config/config.go` · `get+185`（624）显式置 `true`（docker 场景由 kubelet 自己配 CNI） | 不置 | 不置 |
| 就绪门闩由谁关 | `pkg/executor/embed/embed.go` · `Docker+1`（395） | `pkg/executor/embed/embed.go` · `CRI+3`（401）或 agentless 分支 `CRI+5`（403） | `pkg/executor/embed/embed.go` · `Containerd+1`（391） |
| `crictl.yaml` 里的 runtime-endpoint | `unix:///run/k3s/cri-dockerd/cri-dockerd.sock`：`pkg/agent/run_linux.go` · `setupCriCtlConfig+4/+5`（24/25） | 用户 endpoint：`setupCriCtlConfig+1`（21） | `unix:///run/k3s/containerd/containerd.sock`：`setupCriCtlConfig+7`（27） |

**注意「降级」不是自动的**：`--snapshotter stargz` 在当前机器上不可用时，k3s 不会悄悄退回 `overlayfs`，而是带文案报错（`pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+19`（36）：`"stargz" snapshotter cannot be enabled for %q, try using "overlayfs" or "native"`）。真正的「降级」发生在**用户显式指定**时（如 `fuse-overlayfs`），而不是代码自动挑选。

### 2.4 配置获取与证书形态

#### 2.4.1 `supervisor /v1-k3s/config` 取的是什么

| 项目 | 取值 / 位置 | 说明 |
|---|---|---|
| 请求路径 | `pkg/agent/config/config.go` · `getConfig+1`（820）：`info.Get("/v1-" + version.Program + "/config")` → 实际 `/v1-k3s/config` | 走 supervisor（默认 6443），不是 apiserver |
| 健康探针 | `pkg/agent/config/config.go` · `getReadyz+1`（831）：`/v1-k3s/readyz` | 用来判断 server 是不是「活着但配置不健康」 |
| 客户端身份 | `pkg/agent/config/config.go` · `get+7`（446）`clientaccess.ParseAndValidateToken(proxy.SupervisorURL(), envInfo.Token, withCert)`；`withCert` 来自 `get+5/+6`（444/445） | 有 client-kubelet 证书就用证书，否则用 token |
| 节点身份头 | `pkg/agent/config/config.go` · `getNodeNamedCrt+13`（151）设置 `version.Program + "-Node-Name"` 请求头 | 让 server 按节点名签发 |
| 拿回的控制面字段 | `ClusterIPRange`、`ServiceNodePortRange`、`SupervisorPort`、`HTTPSPort`、`DisableKubeProxy` 等（`pkg/agent/config/config.go` · `get+23`（462）用 `SupervisorPort != HTTPSPort`；`getKubeProxyDisabled+19`（813）读 `DisableKubeProxy`） | agent 侧不重复配置这些，全部来自 server |
| 端口不一致时 | `pkg/agent/config/config.go` · `get+24`（463）`proxy.SetAPIServerPort(controlConfig.HTTPSPort, ...)`，失败文案见 `+25`（464） | supervisor 端口 ≠ 对外 apiserver 端口的场景（如 LB / 自定义 `--https-port`） |

#### 2.4.2 落盘路径清单（`get` 里逐个拼出）

| 路径（相对 data-dir） | 声明位置 | 用途 |
|---|---|---|
| `agent/`（0700） | `pkg/agent/run.go` · `createProxyAndValidateToken+1/+5`（325/329） | agent 私有目录，证书与 kubeconfig 落这里 |
| `agent/client-ca.crt` | `pkg/agent/config/config.go` · `get+30`（469） | 校验 apiserver 服务端证书链 |
| `agent/server-ca.crt` | `pkg/agent/config/config.go` · `get+35`（474） | supervisor / CA 交叉 |
| `agent/serving-kubelet.crt` / `.key` | `pkg/agent/config/config.go` · `get+40/+41`（479/480） | kubelet 10250 服务端证书 |
| `agent/client-kubelet.crt` / `.key` | `pkg/agent/config/config.go` · `get+4/+5`（443/444）；`pkg/agent/run.go` · `createProxyAndValidateToken+2/+3`（326/327） | agent 访问 apiserver 的客户端证书 |
| `etc/rancher/node/password`、`etc/rancher/node/id` | `pkg/agent/config/config.go` · `get+48/+49`（487/488）、`+52/+53`（491/492）、`+70`（509） | 节点密码（旧路径 `agent/node-password.txt` 由 `+52`（491）识别并迁移）；`--with-node-id` 时后缀进节点名（`+74`（513）） |
| `agent/kubelet.kubeconfig` | `pkg/agent/config/config.go` · `get+79`（518），生成调用 `+314`（753） | kubelet 用 |
| `agent/kubeproxy.kubeconfig` | `pkg/agent/config/config.go` · `get+83`（522） | kube-proxy 用（参数注入见 `pkg/daemons/agent/agent_linux.go` · `kubeProxyArgs+8`（44）） |
| `agent/k3scontroller.kubeconfig` | `pkg/agent/config/config.go` · `get+85`（524） | k3s-controller / npc 用（`pkg/agent/netpol/netpol.go` · `Run+12`（70）） |
| `agent/etc/kubelet.conf.d` | `pkg/agent/config/config.go` · `get+79`（518）、`+88/+89`（527/528） | kubelet 结构化配置 drop-in 目录 |
| `agent/containerd` | `pkg/agent/config/config.go` · `get+130`（569） | containerd `root` |
| `agent/etc/containerd/config.toml` | `pkg/agent/config/config.go` · `get+136`（575） | containerd `config` |
| `agent/etc/containerd`（模板与 drop-in 根） | `pkg/agent/config/config.go` · `get+139`（578） | 用户可放 `config-v3.toml.tmpl` / `config.toml.tmpl` / `config-v3.toml.d/*.toml` |
| `agent/etc/containerd/certs.d` | `pkg/agent/config/config.go` · `get+135`（574） | registry mirror 的 `hosts.toml` 根 |
| `agent/containerd/containerd.log` | `pkg/agent/config/config.go` · `get+134`（573）；轮转见 `pkg/agent/containerd/containerd.go` · `Run+7~+12`（63~68） | containerd 日志 |
| `agent/cri-dockerd` | `pkg/agent/config/config.go` · `get+131`（570） | cri-dockerd root |
| `agent/etc/crictl.yaml` | `pkg/agent/run_linux.go` · `setupCriCtlConfig+28`（48） | 给 `crictl` 用 |
| `agent/images` | `pkg/agent/config/config.go` · `get+112`（551） | 预导入镜像目录（`PreloadImages`） |
| `agent/pod-manifests` | `pkg/agent/config/config.go` · `get+257`（696），常量 `DefaultPodManifestPath`（44） | kubelet static pod 目录（`pkg/daemons/agent/agent_linux.go` · `kubeletArgsAndConfig` 一侧使用 root-dir/cert-dir） |

#### 2.4.3 两类 kubelet 证书（不要混）

| 证书 | 方向 | 生成函数 | 用途 |
|---|---|---|---|
| serving-kubelet | kubelet **对外**（10250 服务端） | `getKubeletServingCert`（`pkg/agent/config/config.go`（247）），调用点 `get+304`（743） | 写进 `defaultKubeletConfig` 的 `TLSCertFile`（`pkg/daemons/agent/agent.go` · `defaultKubeletConfig`，见 §2.5 跳 12） |
| client-kubelet | kubelet / agent **对内**（访问 apiserver） | `getKubeletClientCert`（`pkg/agent/config/config.go`（352）），调用点 `get+309`（748） | 拼 kubeconfig（`+314`（753））；同时也是 token 校验时用的客户端证书（`pkg/agent/run.go` · `createProxyAndValidateToken+21`（346）） |

#### 2.4.4 `NODE_NAME` 为什么要 `Setenv`

`pkg/agent/config/config.go` · `get+77`（516）`os.Setenv("NODE_NAME", nodeName)` 出现在 `--with-node-id` 追加后缀之后。原因是 upstream 组件（kubelet、flannel、npc）里有直接读环境变量的代码路径；k3s 在此把「加了 node-id 后缀的节点名」钉进环境，避免子组件用未经 k3s 改写的名字。`--with-node-id` 的分支在 `+70/+74`（509/513）。

### 2.5 逐跳调用链（编号对齐 1.2）

**跳 1（S1）：进程入口与 reexec —— `cmd/server/main.go`**

- `cmd/server/main.go` · `init`（32）：`init+1`（33）`reexec.Register("containerd", containerd.Main)`，`init+2/+3/+4`（34/35/36）依次注册 `kubectl`、`crictl`、`ctr`。
- `cmd/server/main.go` · `main`（50）：`main+1`（51）`cmd := os.Args[0]`；`main+2`（52）`os.Args[0] = filepath.Base(os.Args[0])`；`main+3`（53）`if reexec.Init() {`——命中注册表就直接以对应 upstream `Main` 跑完并退出；`main+6`（56）把 `os.Args[0]` 还原。
- `cmd/server/main.go` · `main+11/+12`（61/62）把 `initExecutor(server.Run)` 与 `initExecutor(agent.Run)` 挂到 server / agent 子命令上；`initExecutor`（39）里 `+2`（41）`embed.New(app.Context, &cmds.AgentConfig)`、`+6`（45）`executor.Set(ex)`。
- 为什么这样能行：`reexec` 的做法是「第一次 fork 时把自身重命名为注册的名字，子进程启动后 `Init()` 找到注册项直接执行」。所以 agent 里 `exec.Command("containerd", ...)`（`pkg/agent/containerd/containerd.go` · `Run+49`（105））不需要磁盘上有 containerd。
- 发行包侧对应：`scripts/package-cli+10~+12` 造软链；`cmd/k3s/main.go` · `runCLIs`（165）+2/+3（167/168）用 `slices.Contains(externalCLIActions, progName)` 判断「argv[0] 是不是 crictl/ctr/kubectl」（列表见 `externalCLIActions`（31））；`main`（34）的 `+22/+23`（56/57）把 `k3s-server` / `k3s-agent` 挂成 internal CLI action，`+24/+25/+26`（58/59/60）挂 kubectl / crictl / ctr 为 external action。

**跳 2（S2）：CLI 入口门 —— `pkg/cli/agent/agent.go`**

`pkg/cli/agent/agent.go` · `Run`（31）：`Run+3`（34）进程标题（注释 32-33 说明是为了不把数据库口令留在 `ps` 里）；`Run+6`（37）`cmds.EvacuateCgroup2()`（注释 36「在 fork 之前先迁 cgroup v2」）；`Run+12`（43）`cmds.InitLogging()`；`Run+16/+17`（47/48）`klog.EnableContextualLogging(true)` + `logger.NewContext(signals.SetupSignalContext(), version.Program)`；`Run+22~+31`（53~62）的 defer：出错时 `Run+25`（56）`signals.RequestShutdown(nil)`，正常时 `Run+27/+28`（58/59）等 ctx 结束，最后 `Run+30`（61）`wg.Wait()`。
四道门：`pkg/cli/agent/agent.go` · `Run+33/+34/+35`（64/65/66）非 rootless 必须特权；`Run+39/+40/+44`（70/71/75）`--token-file` 读取；`Run+47/+48/+49/+51/+52`（78/79/80/82/83）「没有 client-kubelet 证书对 且 没有 token」→ `--token is required`；`Run+55/+56`（86/87）`--server is required`。
再往后：`pkg/cli/agent/agent.go` · `Run+59/+60/+65`（90/91/96）`--flannel-iface` 且未给 node-ip 时反推 IP；`Run+67`（98）启动横幅；`Run+69`（100）`datadir.LocalHome`；`Run+78`（109）`go cmds.WriteCoverage(ctx)`；`Run+83/+84`（114/115）给 spegel 装 `AgentBootstrapper`；`Run+85/+86`（116/117）、`Run+90/+91`（121/122）、`Run+96/+97`（127/128）分别给 registry / metrics / pprof 装同一个 `https.Start` 路由工厂（注释 111-113、120、126 说明「配置还没拿到，先只装路由，不启动」）；`Run+101`（132）`agent.Run(ctx, wg, cfg)`。

**跳 3（S3）：agentDir、supervisor 代理与 token 校验 —— `pkg/agent/run.go`**

`pkg/agent/run.go` · `Run`（302）：`Run+1`（303）`cgroups.Validate()`；`Run+5`（307）rootless 且未 unshare 时才走 `rootless.Rootless`（`Run+10`（312））；`Run+15`（317）`createProxyAndValidateToken`；`Run+20`（322）`return run(ctx, cfg, proxy)`（`cgroups.Validate` 声明在 `pkg/cgroups/cgroups_linux.go`（20））。
`createProxyAndValidateToken`（325）：`+1`（325）agentDir、`+2/+3`（326/327）client 证书路径、`+5`（329）`os.MkdirAll(agentDir, 0700)`、`+9`（333）`util.GetHostnameAndIPs`、`+14`（338）`proxy.NewSupervisorProxy(...)`（参数含 `!cfg.DisableLoadBalancer`、`cfg.LBServerPort`、`utilsnet.IsIPv6(nodeIPs[0])`）、`+19~+22`（343~346）validation options（`clientaccess.WithUser("node")` + 客户端证书）、`+24/+25`（348/349）**无限 for 循环**校验 token，失败打印 `+27`（351）并 `+29/+30/+31`（353/354/355）`select` 2 秒后 `+33`（357）`continue`；成功时 `+35`（359）把规范化后的 token 写回 `cfg.Token`。

**跳 4（S4/S5/S6）：配置获取外壳 —— `pkg/agent/config/config.go`**

`pkg/agent/config/config.go` · `Get`（56）：`Get+7`（63）建可取消 ctx；`Get+10`（66）`wait.JitterUntilWithContext`；`Get+11`（67）调 `get`；`Get+13`（69）失败打印等待日志并继续；`Get+15`（71）成功后 `cancel()`；`Get+17`（73）周期 `5*time.Second, 1.0, true`（factor 1.0 = 不加抖动放大，`true` = 成功即停）。

**跳 5（S5/S6）：配置取数与落盘 —— `config.go` 的 `get`**

顺序（全部为 `pkg/agent/config/config.go` 的 `get+N`）：`get+2`（441）Debug 标记 → `get+4/+5/+6/+7`（443/444/445/446）证书 + token 解析 → `get+12`（451）`getConfig`（失败文案 `get+14`（453））→ `get+17`（456）`GetHostnameAndIPs`（`get+19`（458））→ `get+23/+24/+25`（462/463/464）端口不一致时改 API 端口 → `get+28`（467）`apiServerURL` → `get+30`（469）client-ca → `get+35`（474）server-ca → `get+40/+41`（479/480）serving-kubelet 证书 → `get+48/+49`（487/488）节点配置目录 0755 → `get+52/+53`（491/492）新旧节点密码路径 → `get+57`（496）cluster-cidr 族与首个 node-ip 族不匹配时交换 `nodeIPs[0]/[1]` → `get+66`（505）node-external-ip 校验 → `get+70/+74`（509/513）node-id → `get+77`（516）`Setenv("NODE_NAME")` → `get+79~+93`（518~532）kubeconfig 与证书路径 + `nodeConfig := &config.Node{` → `get+96`（535）`ContainerRuntimeEndpoint` → `get+105~+108`（544~547）`Flannel` 子结构（Backend / BackendEnv / IPv6Masq / ExternalIP） → `get+112`（551）Images → 各 `Containerd.*` 路径（`get+130/+131/+134/+135/+136/+139`（569/570/573/574/575/578））→ **三选一**（`get+181`（620）/`get+187`（626）/`get+190`（629），详见 §2.3）→ `get+227`（666）PauseImage → `get+241/+243/+245`（680/682/684）`reference.ParseDockerRef` 归一化 pause 镜像 → `get+257`（696）PodManifests → 尾部 `get+294`（733）`validateNetworkConfig`（内部错误文案 `validateNetworkConfig+5`（841）：`incompatible down-level server detected; servers must be upgraded to at least %s, or restarted with --disable-network-policy`）→ `get+301`（740）合并 external/internal IP → `get+304`（743）serving 证书签发 → `get+309`（748）client 证书签发 → `get+314`（753）生成 kubeconfig → `get+319`（758）`getClientCert` 为 kube-proxy / k3s-controller 签发。

**跳 6（S7）：运行时决策与 containerd 落地 —— `config_linux.go`**

`pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig`（17）：`+1`（18）`State = "/run/k3s/containerd"`；`+2`（19）`Address = ${State}/containerd.sock`；`+6`（23）`switch nodeConfig.AgentConfig.Snapshotter`；`overlayfs` 分支 `+8/+9`（25/26）；`fuse-overlayfs` 分支 `+12/+13`（29/30）；`stargz` 分支 `+17/+18/+22`（34/35/39）；`nix` 分支 `+23/+24/+28`（40/41/45）；`+31`（48）`return nil`。
`pkg/agent/config/config_linux.go` · `applyContainerdQoSClassConfigFileIfPresent`（52）：`+1`（53）配置目录、`+3`（55）`blockio_config.yaml`、`+7/+8`（59/60）判定 regular 文件并打印 `BlockIO configuration file found`、`+9`（61）赋值、`+13`（65）`rdt_config.yaml`、`+18/+19`（70/71）RDT 同款。
`pkg/agent/config/config_linux.go` · `applyCRIDockerdOSSpecificConfig`（79）：`+1`（80）socket 常量。
探测函数分别在 `pkg/agent/containerd/config_linux.go`：`OverlaySupported`（126）、`FuseoverlayfsSupported`（130）、`StargzSupported`（134）、`NixSupported`（138）。

**跳 7（S8）：IP 族校验、bridge filter、conntrack sysctl —— `pkg/agent/run.go` 的 `run`**

`pkg/agent/run.go` · `run`（56）：`run+1`（57）`config.Get`（失败包装 `run+3`（59））；`run+6/+10/+14`（61/65/69）分别校验 cluster-cidr / service-cidr / node-ip 的 dual-stack；`run+21~+26`（76~81）取 IPv4/IPv6 判定；`run+27`（83）cidr 族必须一致的错误；`run+31/+32`（86/87）node-ip 必须与 cluster-cidr 同族；`run+35/+36/+40`（90/91/95）`enableIPv6` / `enableIPv4` 与 Windows 拒绝；`run+43/+45`（98/100）`getConntrackConfig`；`run+53`（109）`setBridgeFilter := !config.KubeProxyDisabled(...) || nodeConfig.Flannel.Backend != "none"`（注释 102-107 说明「这两个 sysctl 只有 kube-proxy 和 flannel 需要；两者都禁用说明用了别的 CNI，就别乱动管理员的 sysctl」，并解释为什么写 `"none"` 字面量而不是 `flannel.BackendNone`）；`run+54`（110）`syssetup.Configure(enableIPv6, setBridgeFilter, conntrackConfig)`。
`getConntrackConfig`（213）：`getConntrackConfig+1~+5`（213~217）默认全 0；`getConntrackConfig+8/+9`（220/221）rootless 直接返回（注释 211 引用 kubeadm 的行为）；`getConntrackConfig+12`（225）`app2.NewProxyCommand()`（借 kube-proxy 的 flag 表）、`getConntrackConfig+13`（226）加全局 flag、`getConntrackConfig+14`（227）`cmd.ParseFlags(util.GetArgs(map[string]string{}, ExtraKubeProxyArgs))`；`getConntrackConfig+17/+22/+27/+32`（229/234/239/244）读 `conntrack-max-per-core` / `conntrack-min` / `conntrack-tcp-timeout-established` / `conntrack-tcp-timeout-close-wait`。

**跳 8（S9）：executor 门闩与 CNI 路径 —— `pkg/executor/embed/embed.go`**

`pkg/agent/run.go` · `run+58`（114）调 `executor.Bootstrap`；接口侧守卫在 `pkg/daemons/executor/executor.go` · `Bootstrap+1/+2`（166/167）`if executor == nil { return ErrNotInitialized }`（哨兵声明 `ErrNotInitialized`（24））。
`pkg/executor/embed/embed.go` · `Bootstrap`（137）：`Bootstrap+1`（138）`util.APIServerReadyChan(ctx, KubeConfigK3sController, util.DefaultAPIServerReadyTimeout)`；`Bootstrap+2`（139）`etcdReady`；`Bootstrap+3`（140）`criReady`；`Bootstrap+6`（143）`go once.Do(...)`（`once` 包级 var 声明于 ``pkg/executor/embed/embed.go` · `once` `+0``）；`Bootstrap+10`（147）`context.WithTimeout(ctx, time.Second*120)`；`Bootstrap+13/+15`（150/152）`klog.InitFlags` 与 `flag.Set("v", ...)`；`Bootstrap+25/+28/+29`（162/165/166）非 none 后端时按 `cfg.FlannelIface` 找网卡（`Bootstrap+31`（168）`unable to find interface %s`）；`Bootstrap+35/+36`（172/173）`exec.LookPath("host-local")`；`Bootstrap+38`（175）`failed to find host-local` 硬失败；`Bootstrap+41/+42/+45/+47/+48/+49`（178/179/182/184/185/186）flannel 的 ConfFile 默认值、用户覆盖、`CNIBinDir = filepath.Dir(hostLocal)`、`CNIConfDir = ${data-dir}/agent/etc/cni/net.d`（超时常量 ``pkg/util/api.go` · `DefaultAPIServerReadyTimeout` `+0`` = `15 * time.Minute`）。

**跳 9（S9）：crictl 配置 —— `pkg/agent/run_linux.go`**

`pkg/agent/run_linux.go` · `setupCriCtlConfig`（20）：`setupCriCtlConfig+1`（21）取 endpoint；`setupCriCtlConfig+4/+5`（24/25）docker 用 `criDockerdSock`；`setupCriCtlConfig+7`（27）内置 containerd 用 `containerdSock`（两个常量声明在 `criDockerdSock+0~+1`（14/15））；`setupCriCtlConfig+11/+12/+13`（31/32/33）建 `agent/etc` 0700；`setupCriCtlConfig+20`（40）写 `default-runtime`；`setupCriCtlConfig+23`（43）`runtime-endpoint`；`setupCriCtlConfig+24/+25/+26`（44/45/46）`image-endpoint`（仅当与 runtime 不同）；`setupCriCtlConfig+28`（48）写 `agent/etc/crictl.yaml` 0600。

**跳 10（S10/S11）：CRI 三选一启动 —— `pkg/agent/run.go` 的 `startCRI`**

`pkg/agent/run.go` · `run+96/+97/+98`（151/152/153）：`go func(){ startCRI(...) }`，失败 → `signals.RequestShutdown`。
`startCRI`（182）：`+1/+2`（182/183）docker → `executor.Docker`；`+3`（184）endpoint 非空 → 走 `+9`（190）`executor.CRI`；否则 `+4/+5`（185/186）先生成配置（失败直接 `return err`）、`+7`（188）`executor.Containerd`。
`pkg/executor/embed/embed.go`：`Containerd+1`（391）`executor.CloseIfNilErr(containerd.Run(ctx, cfg), e.criReady)`；`Docker+1`（395）同理包 `cridockerd.Run`；`CRI`（398）`+2/+3/+4`（400/401/402）endpoint 非 `/dev/null` 时只 `cri.WaitForService`（注释 `+1`（399）说明 agentless 用 `/dev/null` 表示不需要 CRI），`+5/+6`（403/404）直接关 channel。
`CloseIfNilErr`（`pkg/daemons/executor/executor.go`（288））`+2/+3`（290/291）：`err == nil` 才 `close(ch)`——这是「门闩打开」的唯一实现。

**跳 11（S10/S11）：containerd 子进程与镜像预导入 —— `pkg/agent/containerd/containerd.go`**

`pkg/agent/containerd/config_linux.go` · `getContainerdArgs`（38）：`+1`（39）`args := []string{"containerd", "-c", cfg.Containerd.Config}`；`+9/+10/+11/+12/+13`（47/48/49/50/51）`ConfigVersion < 3` 才追加 `-a` / `--state` / `--root`（注释 `+6~+8`（44~46）交代历史原因）。
`pkg/agent/containerd/containerd.go` · `Run`（56）：`+1`（57）取参数；`+5`（61）判日志路径；`+6/+7~+12`（62/63~68）lumberjack（`MaxSize 50`、`MaxBackups 3`、`MaxAge 28`、`Compress true`）；`+16/+17`（72/73）`--debug` 时双写；`+25`（81）`go func()`；`+32`（88）剔除 `NOTIFY_SOCKET`；`+34/+36`（90/92）`CONTAINERD_LOG_LEVEL` → `--log-level`；`+37/+41`（93/97）`CONTAINERD_` 前缀剥掉后透传（注释 95-96 举例 `CONTAINERD_https_proxy`）；`+48`（104）`Running containerd %s`；`+49`（105）`exec.CommandContext`；`+54`（110）`addDeathSig(cmd)`；`+55`（111）`cmd.Run()`；`+56/+57`（112/113）非 `context.Canceled` 的错误 → `RequestShutdown(errors.WithMessage(err, "containerd exited"))`；`Run+59`（115）`RequestShutdown(nil)`。
等待与预导入：`pkg/agent/containerd/containerd.go` · `Run+62`（118）`cri.WaitForService(ctx, cfg.Containerd.Address, "containerd")`；`+66`（122）`PreloadImages`。
`PreloadImages`（129）：`+1`（130）containerd client；`+7~+9`（136~138）注释明确「必须走 CRI 客户端，走 image service 会忽略 mirror / rewrite」；`+10`（139）`cri.Connection`；`+17`（146）切 `k8s.io` namespace（常量 `criK8sContainerdNamespace`（51））；`PreloadImages+20/+21`（149/150）`clearLeases`；`+25/+26`（154/155）`clearLabels`；`+29`（158）`importAndWatchImages`。pinned label 常量 `criPinnedImageLabelValue`（50）。

**跳 12（S12）：kubelet 门闩、drop-in 与参数 —— `pkg/daemons/agent/agent.go` + `agent_linux.go`**

`pkg/daemons/agent/agent.go` · `Agent`（35）：`+2/+3`（37/38）`logs.InitLogs()` / `defer logs.FlushLogs()`；`Agent+5/+6`（40/41）`go func(){ <-executor.CRIReadyChan(); startKubelet }`；`Agent+7/+8`（42/43）失败 → `RequestShutdown("failed to start kubelet")`；`Agent+12/+13`（47/48）第二个 goroutine 判 `config.KubeProxyDisabled`；`Agent+14/+15`（49/50）失败 → `RequestShutdown`；`Agent+20`（55）`return nil`（kubelet / kube-proxy 在后台跑）。
`startKubelet`（65）：`+1`（66）`kubeletArgsAndConfig`；`+6/+7`（71/72）`extractConfigArgs`；`+11`（76）`writeKubeletConfig`；`+15/+16`（80/81）`util.GetArgs` + `Running kubelet %s`；`+18`（83）`executor.Kubelet`。
`extractConfigArgs`（103）：`+12`（115）`strings.Cut`；`+23/+24`（126/127）`case "config", "config-dir":`；`+25/+26`（128/129）缺值报错；`+34/+35/+36/+37`（137/138/139/140）把用户给的单文件复制为 `${KubeletConfigDir}/10-cli-config.conf`；`+42/+43/+44/+45`（145/146/147/148）把用户给的目录复制为 `20-cli-config-dir`（`copy.Options{PreserveOwner: true}`）。
`writeKubeletConfig`（157）：`+5`（162）`yaml.Marshal` 后写 `agent/etc/kubelet.conf.d/00-k3s-defaults.conf`（权限 0600）。
`defaultKubeletConfig`（165）关键默认值（均为该函数内真实行）：`+12`（177）`CgroupDriver: "cgroupfs"`、`+15`（180）`FailSwapOn: false`、`+21`（186）`NodeStatusUpdateFrequency: 10s`、`+20`（185）`NodeStatusReportFrequency: 5m`、`+23`（188）`RuntimeRequestTimeout: 2m`、`+24`（189）`StreamingConnectionIdleTimeout: 4h`、`+25`（190）`SyncFrequency: 1m`、`+27/+28`（192/193）与 `+29/+30`（194/195）`EvictionHard`（`imagefs.available` / `nodefs.available` 各 `5%`）、`+31~+34`（196~199）`EvictionMinimumReclaim` `10%`、`+11`（176）`CPUManagerReconcilePeriod: 10s`、`+14`（179）`EvictionPressureTransitionPeriod: 5m`、`+16/+17`（181/182）`FileCheckFrequency` / `HTTPCheckFrequency` `20s`、`+18`（183）`HealthzBindAddress`、`+19`（184）`ImageMinimumGCAge: 2m`、`+22`（187）`ProtectKernelDefaults`；`APIVersion` 为 `kubelet.config.k8s.io/v1beta1`（`+7/+8`（172/173））。
`pkg/daemons/agent/agent_linux.go` · `kubeletArgsAndConfig`（72）：`+1`（73）先取 `defaultKubeletConfig`；`kubeletArgsAndConfig+5/+6/+7`（77/78/79）`argsMap` 起点（`config-dir` = `cfg.KubeletConfigDir`、`kubeconfig`）；`kubeletArgsAndConfig+10`（82）`read-only-port: "0"`（注释 80-81 引用 issue #12164）；`kubeletArgsAndConfig+13/+14/+15`（85/86/87）`root-dir` 与 `cert-dir = ${RootDir}/pki`；`kubeletArgsAndConfig+18`（90）`SerializeImagePulls = false`；`kubeletArgsAndConfig+22/+23/+24`（94/95/96）当 `RuntimeSocket` 含 `containerd` 时 `os.Setenv("CADVISOR_CONTAINERD_ENDPOINT", ...)`（注释 91-93 说明 kubelet 自 v1.37 起不再注册 `--containerd`）；`kubeletArgsAndConfig+27/+28/+30`（99/100/102）外部 endpoint 补 `unix://` 前缀（常量 `socketPrefix`（23））；`kubeletArgsAndConfig+33/+34/+36`（105/106/108）image service endpoint 家族；`+41`（113）`hostname-override`；`+48/+50/+51`（120/122/123）`DisableCCM` 时 `node-ip` 用单值；`+54/+55/+56`（126/127/128）默认 `cloud-provider: "external"` 且 `node-ip = util.JoinIPs(cfg.NodeIPs)`；`kubeletArgsAndConfig+60/+61/+62`（132/133/134）`cgroups.CheckCgroups()` 与 `pids` 缺失报错；`kubeletArgsAndConfig+64/+65/+66`（136/137/138）cpu 控制器缺失时关掉 `CPUCFSQuota`；`+68/+69`（140/141）`KubeletCgroups`、`+71/+72`（143/144）`runtime-cgroups`；`+75`（147）`node-labels`；`+77/+78/+79`（149/150/151）`image-credential-provider-bin-dir` / `-config`；`+83/+84`（155/156）rootless 时 `createRootlessConfig`（声明（25））；`kubeletArgsAndConfig+89/+90`（161/162）满足条件时 `CgroupDriver = "systemd"`；`+93/+94`（165/166）`AllowedUnsafeSysctls`（仅未禁用 ServiceLB 时）。
`Kubelet` 实现侧：`pkg/executor/embed/embed.go` · `Kubelet`（197）`Kubelet+1`（198）`kubelet.NewKubeletCommand`、`Kubelet+2`（199）`SetArgs`、`Kubelet+5~+8`（202~205）panic → `Fatalf("kubelet panic: %v", err)`（带 stack 字段）、`Kubelet+11`（208）`ExecuteContext`、`Kubelet+13`（210）`RequestShutdown("kubelet exited")`、`Kubelet+15`（212）`RequestShutdown(nil)`。接口守卫 `pkg/daemons/executor/executor.go` · `Kubelet+1/+2`（173/174）。

**跳 13（S13）：kube-proxy 参数 —— `agent_linux.go` 的 `kubeProxyArgs`**

`pkg/daemons/agent/agent_linux.go` · `kubeProxyArgs`（36）：`+1/+2`（37/38）bindAddress；`+6`（42）`proxy-mode: "iptables"`；`+7`（43）`healthz-bind-address`；`+8`（44）`kubeconfig`；`+9`（45）`cluster-cidr = util.JoinIPNets(cfg.ClusterCIDRs)`；`kubeProxyArgs+10/+11/+12`（46/47/48）`conntrack-max-per-core: "0"`、`conntrack-tcp-timeout-established: "0s"`、`conntrack-tcp-timeout-close-wait: "0s"`（与跳 7 的 sysctl 保持一致：agent 已经替 kube-proxy 写了 sysctl，所以这里显式归零）；`kubeProxyArgs+14/+15`（50/51）`hostname-override`。
`startKubeProxy`（`pkg/daemons/agent/agent.go`（58））`+1/+2/+3/+4`（59/60/61/62）：取参数、合 `ExtraKubeProxyArgs`、打印 `Running kube-proxy %s`、`executor.KubeProxy`。实现侧 `pkg/executor/embed/embed.go` · `KubeProxy`（218）`+1`（219）`proxy.NewProxyCommand()`、`+2`（220）`SetArgs(util.GetArgs(platformKubeProxyArgs(...), args))`、`+8`（226）panic → `Fatalf`、`+11`（229）`ExecuteContext`、`+13/+14`（231/232）`RequestShutdown("kube-proxy exited")`。

**跳 14（S14）：apiserver 门闩 → CNI 配置 → PodCIDR → flannel 后端 —— `pkg/agent/run.go` + `pkg/agent/flannel/`**

`pkg/agent/run.go` · `run+106/+107`（161/162）：`go func(){ <-executor.APIServerReadyChan(); startNetwork(...) }`；失败 `+109`（164）→ `RequestShutdown("failed to start networking")`。
`startNetwork`（195）：`+2`（196）用 **kubelet kubeconfig** 建 client（注释 195「用 kubelet 的 kubeconfig 给本节点写 annotation」）；`+7`（201）`configureNode`；`+11`（205）`executor.CNI`。
`configureNode`（374）：`+1`（368）`util.NewPatcher[*v1.Node]`；`+2`（369）ListWatch 只盯本节点（`fields.OneTermEqualSelector`）；`+10/+12/+13`（377/379/380）写可变标签并按 `DisableCCM` 走 remove/update 两支（`configureNode+16/+17`（383/384））；`configureNode+21/+22`（388/389）注入 node config 注解与标签；`+24/+25/+26`（391/392/393）patch 失败 → 打印并 `return false, nil`（继续等）；`+28`（395）成功日志；`+31/+32`（398/399）`toolswatch.UntilWithSync`。辅助函数 `updateLegacyAddressLabels`（425）+2/+3（420/421）、`updateAddressAnnotations`（446）+1/+2/+4（440/441/443）、`removeAddressAnnotations`（467）。
`pkg/executor/embed/embed.go` · `CNI`（406）：`+1`（407）判 `Flannel.Backend != flannel.BackendNone`；`+2/+3/+4`（408/409/410）两条 Warn（external-ip 与 insecure backend）；`+8/+9`（414/415）`flannel.Prepare`；`+12/+13`（418/419）`flannel.Run`；`+16/+17`（422/423）`!DisableNPC` → `netpol.Run`。注意接口侧 `pkg/daemons/executor/executor.go` · `CNI`（256）**没有** `executor == nil` 守卫（`+1`（257）直接调用）——与 `Kubelet`（172）不同。
`flannel/setup.go` · `Prepare`（90）：`+1`（82）`createCNIConf(CNIConfDir, ...)`；`+5`（86）`createFlannelConf`。
`createCNIConf`（168）：`+5`（164）`10-flannel.conflist`；`+7/+8/+9`（166/167/168）用户提供 `--cni-conf-name` 时复制内置配置；`+12`（171）`cniConfJSON`；`+24`（183）`agentutil.WriteFile`。
`createFlannelConf`（195）：`+2/+3`（188/189）未定义则 `Flannel configuration not defined`；`+5/+6`（191/192）`ConfOverride` 时 `Using custom flannel conf defined at %s`；`+90/+91`（276/277）未知 backend → `Cannot configure unknown flannel backend '%s'`；`+96`（282）写 net-conf。后端模板常量：`hostGWBackend`（43）、`tailscaledBackend`（47）、`wireguardNativeBackend`（53）、`vxlanBackend`（58）。
`pkg/agent/flannel/setup.go` · `Run`（98）：`Run+1`（99）`Starting flannel with backend %s`；`Run+3/+4`（92/93）kubelet kubeconfig；`Run+9/+10/+11`（98/99/100）先同步 annotation（注释 98-99「k3s-controller 的 RBAC 不允许 create/update nodes」）；`Run+20/+21/+22`（109/110/111）`util.CheckRBAC`；`Run+23/+24/+25/+26/+28`（112/113/114/115/117）改k3s-controller kubeconfig 并 `util.WaitForRBACReady`；`Run+33/+34`（122/123）`waitForPodCIDR`；`Run+37/+38`（126/127）`findNetMode`；`Run+41/+42/+43/+44/+46`（130/131/132/133/135）后台跑 `flannel` 并在退出时 `RequestShutdown`。
`waitForPodCIDR`（151）：`+13`（155）`Flannel found PodCIDR assigned for node ...`。
`pkg/agent/flannel/flannel.go` · `flannel`（59）：`+1`（60）`LookupExtInterface`；`+6~+12`（65~71）`kube.NewSubnetManager`；`+13/+14`（72/73）`failed to create the SubnetManager`；`+22`（81）`backend.NewManager`；`+24/+25`（83/84）`GetBackend`；`+29/+30`（88/89）`RegisterNetwork`；`+33/+34/+35`（92/93/94）`iptables.IPTablesManager` + `Init`；`+44/+45/+47/+48`（103/104/106/107）读旧的 subnet.env（常量 `subnetFile`（44）= `/run/flannel/subnet.env`）；`flannel+49/+50/+52/+53/+54`（108/109/111/112/113）`SetupAndEnsureMasqRules`（`flannelIPv6Masq` 决定是否为 IPv6 做 masq，注释 111 说明「传空 IPv6 网段以抑制 masq」）；`flannel+56/+57`（115/116）`failed to setup masq rules`；`+60`（119）`SetupAndEnsureForwardRules`；`+62`（121）`WriteSubnetFile`；`+63/+64`（122/123）失败包装；`+65`（124）`Wrote flannel subnet file to %s`；`+68`（127）`Running flannel backend`；`+69`（128）`bn.Run(ctx)`（阻塞至 ctx 结束）。写文件实现 `WriteSubnetFile`（188）`+20/+22`（208/210）写 `FLANNEL_NETWORK` / `FLANNEL_SUBNET`。

**跳 15（S15）：网络策略控制器 —— `pkg/agent/netpol/netpol.go`**

`pkg/agent/netpol/netpol.go` · `Run`（58）：`Run+1/+2`（59/60）`utils.NewIPSet`；`Run+3/+4`（61/62）不可用 → Warn 后 `return nil`（**软失败**）；`Run+7/+7/+8/+9`（65/65/66/67）`set.Save()` 失败同样软失败；`Run+12/+13/+14`（70/71/72）用 k3s-controller kubeconfig 建 client；`Run+25`（83）`startTime`；`Run+26/+27`（84/85）`wait.PollUntilContextTimeout(..., util.DefaultAPIServerReadyTimeout, ...)`；`Run+29/+30`（87/88）取 Node；`Run+31`（89）`Network policy controller waiting to get Node %s: %v`；`Run+34~+38`（92~96）取 Ready condition 时间；`Run+39/+40/+41`（97/98/99）Ready 时间未更新则继续等；`Run+44/+45/+46/+47/+48`（102/103/104/105/106）遍历 taint，命中 `cloudproviderapi.TaintExternalCloudProvider` 则等待；`Run+50`（108）`return true, nil`；`Run+51/+52`（109/110）超时 → 硬失败。
参数组装：`pkg/agent/netpol/netpol.go` · `Run+55`（113）`options.NewKubeRouterConfig()`；`Run+63`（121）`NodePortRange` 把 `-` 换成 `:`；`Run+64/+65`（122/123）`HostnameOverride`、`NetPolDefaultDeny = false`（注释 123「k3s 自己在 kubelet / ServiceLB 里处理 default deny」）；`Run+66/+67/+68/+69`（124/125/126/127）`MetricsEnabled`、`RunFirewall`、`RunRouter = false`、`RunServiceProxy = false`（注释 126/127 说明路由与 service proxy 由 flannel / kube-proxy / ServiceLB 负责）；`Run+85/+86/+87/+90`（143/144/145/148）`NewIPTablesHandlers`；`Run+101/+102`（159/160）`NewHealthController`；`Run+115/+117`（173/175）`RunCheck`；`Run+120/+121`（178/179）`NewNetworkPolicyController`；`Run+127/+128`（185/186）打印版本后 `go npc.Run(healthCh, stopCh, wg)`。stub 说明见 `metricsRunCheck`（192，注释 191）。

### 2.6 失败传播与必须保持的规则

#### 2.6.1 channel 门闩：谁等谁

| 门闩 | 谁提供（关闭点） | 谁在等 | 未初始化时的行为 |
|---|---|---|---|
| `APIServerReadyChan` | `pkg/executor/embed/embed.go` · `Bootstrap+1`（138）由 `util.APIServerReadyChan(...)` 建立（超时 15 分钟，`pkg/util/api.go`（33）） | `pkg/agent/run.go` · `run+107`（163）（网络侧）、`pkg/agent/containerd` 侧 spegel（`pkg/agent/run.go` · `run+67`（123）用 `executor.CRIReadyChan()`） | `pkg/daemons/executor/executor.go` · `APIServerReadyChan+2`（262）返回 **nil channel**（读它会永久阻塞）；`pkg/executor/embed/embed.go` · `APIServerReadyChan+2`（433）`panic("executor not bootstrapped")` |
| `CRIReadyChan` | `pkg/executor/embed/embed.go` · `Containerd+1`（391） / `Docker+1`（395） / `CRI+5`（403），统一经 `CloseIfNilErr`（`pkg/daemons/executor/executor.go`（288）`+2`（290）） | `pkg/daemons/agent/agent.go` · `Agent+6`（41）（kubelet） | `pkg/daemons/executor/executor.go` · `CRIReadyChan+2`（276）返回 nil channel；`pkg/executor/embed/embed.go` · `CRIReadyChan+2`（447）panic |
| `ETCDReadyChan` | `pkg/executor/embed/embed.go` · `Bootstrap+2`（139）建立（agent 侧不关） | agent 侧本篇无等待点（server / etcd-agent 场景使用） | `pkg/daemons/executor/executor.go` · `ETCDReadyChan+2`（269）返回 nil channel |

必须保持的规则：
1. **`executor.Set` 必须早于任何 `Bootstrap`/`Kubelet`/`CRI` 调用**，否则拿到 `ErrNotInitialized`（`pkg/daemons/executor/executor.go`（24））或 nil channel。`cmd/server/main.go` · `initExecutor+6`（45）就是为此存在；`cmd/agent/main.go` 没有这一步（`main+4`（19）直接把 `agent.Run` 交给 CLI）。
2. **kubelet 等 CRI，不等 apiserver**；网络侧等 apiserver，不等 CRI。任何「让 kubelet 先等 apiserver」的改动都会把 CRI 起得慢的场景变成启动阻塞。
3. `CNI`（`pkg/daemons/executor/executor.go`（256））是全表里唯一没有 nil 守卫的方法；调用点在 `pkg/agent/run.go` · `startNetwork+11`（206），其前提是 `Bootstrap` 已成功。

#### 2.6.2 硬失败 / 软失败对照

| 位置 | 行为 | 判据 / 文案 |
|---|---|---|
| `pkg/cli/agent/agent.go` · `Run+52`（83）、`+55`（86） | 硬失败（返回 error，进程退出） | `--token is required`、`--server is required` |
| `pkg/cli/agent/agent.go` · `Run+35`（66） | 硬失败 | `agent requires additional privilege if not run with --rootless` |
| `pkg/agent/run.go` · `createProxyAndValidateToken+27`（352） | 软失败：2 秒一轮无限重试 | `Failed to validate connection to cluster at %s: %v`；`+30/+31/+32`（354/355/356） |
| `pkg/agent/config/config.go` · `Get+13`（69） | 软失败：5 秒一轮，成功才取消 | `Waiting to retrieve agent configuration; server is not ready: %v`；周期见 `+17`（73） |
| `pkg/agent/config/config.go` · `KubeProxyDisabled+7/+8`（88/89） | 软失败：轮询并返回 `false, nil` | `Waiting to retrieve kube-proxy configuration; server is not ready: %v` |
| `pkg/agent/config/config.go` · `getKubeProxyDisabled+10`（804） | 只有 `500 Internal Server Error` 才硬失败；其它错误（含 401 = server 太老没有 readyz）走软路径 | `strings.HasSuffix(err.Error(), "500 Internal Server Error")`；对照 `getReadyz+2`（832） |
| `pkg/agent/config/config.go` · `WaitForAPIServers+11/+12`（110/111） | 软失败（token 校验没通过） | `Failed to validate server token: %v` |
| `pkg/agent/config/config.go` · `WaitForAPIServers+16/+17`（115/116） | 返回 error 结束本轮轮询 | `Failed to retrieve list of apiservers from server: %v` |
| `pkg/agent/config/config.go` · `WaitForAPIServers+20/+21`（119/120） | 软失败（server 还没给出 apiserver 列表） | `Waiting for supervisor to provide apiserver addresses` |
| `pkg/agent/config/config.go` · `validateNetworkConfig+5`（841） | 硬失败（server 版本过低且 NPC 未禁用） | `incompatible down-level server detected; ...` |
| `pkg/agent/run.go` · `run+27/+32/+40`（82/87/95） | 硬失败（IP 族不一致 / Windows 上开 IPv6） | 两条 cidr 文案 + `dual-stack or IPv6 are not supported on Windows node` |
| `pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+9/+14/+19/+25`（26/31/36/42） | 硬失败（snapshotter 不支持） | 四条 `"... snapshotter cannot be enabled for %q, try using ..."` |
| `pkg/executor/embed/embed.go` · `Bootstrap+38/+39`（175/176） | 硬失败（找不到 `host-local` CNI 插件） | `failed to find host-local` |
| `pkg/executor/embed/embed.go` · `Bootstrap+31/+32`（168/169） | 硬失败（`--flannel-iface` 指定的网卡不存在） | `unable to find interface %s` |
| `pkg/agent/run.go` · `run+98`（154） | 硬失败（CRI 起不来） | `failed to start container runtime` |
| `pkg/agent/containerd/containerd.go` · `Run+57`（113） | 硬失败（containerd 子进程退出） | `containerd exited`；`+56`（112）排除 `context.Canceled` |
| `pkg/agent/cridockerd/cridockerd.go` · `Run+19`（43） | 硬失败（cri-dockerd 退出） | `cri-dockerd exited` |
| `pkg/executor/embed/embed.go` · `Kubelet+13`（210） / `KubeProxy+13`（231） | 硬失败 | `kubelet exited` / `kube-proxy exited`；panic 走 `Kubelet+8`（205）`Fatalf` |
| `pkg/daemons/agent/agent.go` · `Agent+8/+15`（43/50） | 硬失败 | `failed to start kubelet` / `failed to start kube-proxy` |
| `pkg/agent/run.go` · `run+109`（165） | 硬失败（网络侧起不来） | `failed to start networking` |
| `pkg/agent/flannel/setup.go` · `Run+44`（142） | 硬失败（flannel 后端退出） | `flannel exited` |
| `pkg/agent/flannel/setup.go` · `Run+34`（132） | 硬失败（PodCIDR 等不到） | `flannel failed to wait for PodCIDR assignment` |
| `pkg/agent/flannel/setup.go` · `Run+22/+31`（111/120） | 硬失败（RBAC 检查 / 等待失败） | `failed to check if RBAC allows node list`、`flannel failed to wait for RBAC` |
| `pkg/agent/flannel/flannel.go` · `flannel+13/+56/+63`（72/115/122） | 硬失败 | `failed to create the SubnetManager`、`failed to setup masq rules`、`failed to write flannel subnet file` |
| `pkg/agent/netpol/netpol.go` · `Run+3/+8`（61/66） | **软失败：跳过 NPC，进程继续** | `Skipping network policy controller start, ipset unavailable: %v`、`... ipset save failed: %v` |
| `pkg/agent/netpol/netpol.go` · `Run+52`（110） | 硬失败（taint 等不到摘除 / 取不到 Node） | `network policy controller failed to wait for %s taint to be removed from Node %s` |
| `pkg/agent/run.go` · `configureNode+25/+26`（392/393） | 软失败（patch 失败继续 watch） | `Failed to set annotations and labels on node %s: %v` → `return false, nil` |

#### 2.6.3 四条「改代码时不能破」的规则

1. **NOTIFY_SOCKET 的三段处理**：`pkg/agent/run.go` · `run+93/+94`（148/149）先取出并 Unsetenv；`pkg/agent/containerd/containerd.go` · `Run+32`（88）保证子进程拿不到；`pkg/agent/run.go` · `run+115/+116/+117/+118`（170/171/172/173）在网络侧就绪后才重新设置并 `systemd.SdNotify(true, "READY=1\n")`。任何一段被删都会导致 systemd 判活错误或 containerd 自己发就绪通知。
2. **agent 组件的 context 是延迟取消的**：`pkg/agent/run.go` · `run+91`（147）`util.DelayCancel(ctx, util.DefaultContextDelay)`（常量 `pkg/util/context.go`（10）= 5 秒，注释 143-145 说明「让 etcd 等先清理，再让 agent 组件退出」）。
3. **snapshotter / pause 镜像 / 网络族必须在 `config.Get` 阶段归一化**：pause 归一在 `pkg/agent/config/config.go` · `get+241/+245`（680/684），网络族校验在 `pkg/agent/config/config.go` · `validateNetworkConfig`（836）与 `pkg/agent/run.go` · `run+27/+32`（82/87）两处，两处都要保持（后者是 agent 本地兜底，前者是 server 侧一致性）。
4. **`crictl.yaml` 与 kubelet 的 runtime endpoint 必须同源**：`pkg/agent/run_linux.go` · `setupCriCtlConfig+4/+5/+7`（24/25/27）与 `pkg/agent/config/config.go` · `get+186/+188/+196`（625/627/635）都来自同一个 `RuntimeSocket` 决策；只改一侧会让 `crictl` 和 kubelet 连到不同 socket。

---

## 3. 验证、缺口与后续修改

### 3.1 本节小结

本篇所有偏移都对着当前工作区核对过两遍：一遍对着 `.progress/evidence/` 的锚点表，一遍用脚本逐符号取真实声明行。核对过程中发现证据表里 **6 处**与真实代码不符（详见 §3.2 表），文档采用实测值。缺口主要是「没有生产实测」以及几处「代码存在但不在本仓库 / 未被构建引用」的边界，全部如实列出。

### 3.2 代码回核记录

核对方法（两条命令，基准 commit 与本篇相同；旧的 `sr_tools.py offset` / 按行读源文件（`sed -n`） 已合并进 `sr_tools.py`）：

```text
# 取某符号的真实声明行与函数体范围
python3 docs/sourceReader/.progress/sr_tools.py offset pkg/agent/run.go run

# 读某文件若干真实行的内容（用于确认偏移落点不是空行/闭括号）
sed -n '17p;18p;19p;23p;26p;31p;36p;39p;42p;45p' pkg/agent/config/config_linux.go
```

| 待核事项 | 方法 | 结论 |
|---|---|---|
| `startCRI` / `startNetwork` / `getConntrackConfig` / `RunStandalone` / `Run` 的声明行 | `sr_tools.py offset`（`pkg/agent/run.go`） | `startCRI`（182）、`startNetwork`（195）、`getConntrackConfig`（213）、`RunStandalone`（256）、`Run`（302）、`createProxyAndValidateToken`（325）、`configureNode`（374）、`setupTunnelAndRunAgent`（480）、`waitForAPIServerAddresses`（502）、`tunnelSetup`（539）、`certMonitorSetup`（546）、`getHostname`（555） |
| 证据表 §4 记 `getConntrackConfig` 声明在 213 | `sr_tools.py offset` + 按行读源文件 | **与代码不符**：真实声明行 212（213 是它内部的 `ctConfig :=` 起始行） |
| 证据表 §16 记 `ContainerdConfigTemplateV3` 在 203 | `sr_tools.py offset`（`pkg/agent/templates/templates.go`） | **与代码不符**：真实声明行 180；`version = 3` 在 183，`sandbox = "{{ . }}"` 在 222 |
| 证据表 §A 记 BlockIO / RDT 的 `Infof` 分别在 59 / 69 | 按行读源文件（`sed -n`）（`pkg/agent/config/config_linux.go`） | **与代码不符**：实测 `BlockIO configuration file found` 在 60、赋值在 61；`RDT configuration file found` 在 70、赋值在 71 |
| 证据表 §13 记 `ErrCgroupV1Unified` 这个哨兵 | 全仓 grep + `sr_tools.py offset`（`pkg/cgroups/cgroups_linux.go`） | **与代码不符 / 该符号不存在**：cgroups 侧对外只有 `Validate`（20）与 `CheckCgroups`（76），调用点为 `pkg/agent/run.go`（302）与 `pkg/agent/containerd/config_linux.go`（61） |
| 证据表 §12 记 `run` 里 `getConntrackConfig` 的调用行是 98/99 之一 | 按行读源文件（`sed -n`）（`pkg/agent/run.go`） | 调用在 98（`run+43`（99）），错误包装在 100（`run+45`（101）） |
| 证据表提到的 `Flannel subnet lease expired → RequestShutdown` 文案 | grep `pkg/agent/flannel/` | **未在本文实证**：本仓库 flannel 代码里只找到 `bn.Lease()`（`pkg/agent/flannel/flannel.go`（109）与（112）传参、（208）/（215）写文件用），未找到该文案；该文案若存在应在 vendored flannel 子模块内，本篇不作为证据 |
| 全部落盘路径与 `agent/etc/containerd` 家族 | 按行读源文件（`sed -n`）（`pkg/agent/config/config.go` 517~578） | 与 §2.4.2 表一致 |
| 三选一分支的 620 / 626 / 629 三个条件行 | 按行读源文件（`sed -n`）（`pkg/agent/config/config.go`） | 一致（`get+181`（620）、`get+187`（626）、`get+190`（629）） |
| `CNI` 是否与其它方法一样有 nil 守卫 | 按行读源文件（`sed -n`）（`pkg/daemons/executor/executor.go` 161~292） | 不一致：`Bootstrap`（165）与 `Kubelet`（172）有守卫，`CNI`（256）没有 |

### 3.3 已知缺口和待验证事项

| 项 | 状态 | 说明 |
|---|---|---|
| 生产实测 | **未做** | §1.2 / §1.4 的日志文案是从源码逐字抄的模板，出现顺序、耗时、并发交错均未在真实集群上验证，全部标 `[待运行验证]` |
| `cmd/agent/main.go` 是否被构建引用 | **未找到引用** | 该入口没有 `reexec.Register`、也没有 `initExecutor` / `executor.Set`；`scripts/build`（185）与 `scripts/package-cli`（75）都不构建它。结论：它是等价/历史入口，不是生产路径 `[待验证]` |
| 根 `main.go`（若有）与 `cmd/server` 的关系 | `[待验证]` | 本篇只实证了 `cmd/server/main.go`（50）与 `cmd/k3s/main.go`（34）两个入口；未在构建脚本中找到其它入口的引用 |
| stargz / nix 的 image service 进程 | **不在本仓库** | `pkg/agent/config/config_linux.go`（39）与（45）只写 socket 路径；`containerd-stargz-grpc` / `nix-snapshotter` 本体由外部依赖提供，本篇未实证其启动方式 |
| Windows agent 分支 | **只做代码级核对** | 实证到的只有 `pkg/agent/run.go`（95）的拒绝文案与 `pkg/cgroups/cgroups_windows.go`（5）的空 `Validate`；`pkg/agent/containerd` 的 Windows 变体、`containerd_win.go` 一类文件本篇未展开 |
| rootless 分支 | **只做代码级核对** | 实证到的门闩是 `pkg/agent/run.go`（306）与 `pkg/agent/containerd/config_linux.go`（60/64/66）；`pkg/agent/rootless` 内部（unshare、子进程模型）本篇未读 |
| NPC（kube-router）内部行为 | **只到调用点** | 本篇实证了参数组装（`pkg/agent/netpol/netpol.go`（113）~（186））与 ``pkg/agent/netpol/netpol.go` · `Run` `+128`` 的 `npc.Run` 调用；iptables / ipset 规则实际内容不在本篇范围 |
| spegel 内嵌 registry | **只到调用点** | `pkg/agent/run.go`（117）~（124）的门（`embedded registry mirror requires embedded containerd`）与 `CRIReadyChan` 传参已实证；spegel 内部未读 |
| `agent/etc/kubelet.conf.d` 的 drop-in 优先级 | `[待验证]` | 文件名 `00-` / `10-` / `20-` 前缀在代码里已确认（`pkg/daemons/agent/agent.go`（162）、（139）、（147）），但 kubelet 自身对同名键的合并顺序属于 upstream 行为，本篇未实证 |
| 「同一 token 多 agent 并发启动」的证书签发竞态 | `[待验证]` | 本篇只看到 `--with-node-id` 与 `ensureNodeID`（`pkg/agent/config/config.go`（191））这条规避路径 |

### 3.4 修改联动清单、源码索引与关联文档

**改 X → 必须同步看 Y（编号列表）**

1. 改运行时三选一（`pkg/agent/config/config.go` 的 `get+181~+196`（620~635））→ 同步看 `pkg/agent/run.go` 的 `startCRI+1/+3/+7/+9`（182/184/188/190）、`pkg/executor/embed/embed.go` 的 `Containerd`（390）/ `Docker`（394）/ `CRI`（398）、以及 `pkg/agent/run_linux.go` 的 `setupCriCtlConfig+4/+5/+7`（24/25/27）。只改 `RuntimeSocket` 不改这三处，会出现「kubelet 连 A、crictl 连 B」。
2. 改 containerd 配置模板（`pkg/agent/templates/templates.go` 的 `ContainerdConfigTemplateV3`（180））→ 同步看 `pkg/agent/containerd/config_linux.go` · `getContainerdArgs+9~+13`（47~51）的 `ConfigVersion < 3` 条件、``pkg/agent/containerd/config.go` · `templateGenerations`（31）的 v2/v3 代次、`writeContainerdConfig+4/+14`（49/59）的 `ConfigVersion` 写入，以及用户侧 `config-v3.toml.tmpl` 与 `config-v3.toml.d/*.toml`（模板 ``pkg/agent/templates/templates.go` · `ContainerdConfigTemplateV3+4`（184））。
3. 改 snapshotter 判定（`pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+6~+28`（23~45））→ 同步看模板里的 `ContainerdConfigTemplateV3+35/+36`（215/216）`snapshotter` 与 `disable_snapshot_annotations`，以及 `pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig+22/+28`（39/45）两个 `ImageServiceSocket`。
4. 改 kubelet 默认配置（`pkg/daemons/agent/agent.go` 的 `defaultKubeletConfig`（165））→ 同步看 `pkg/daemons/agent/agent_linux.go` · `kubeletArgsAndConfig+1`（73）与 drop-in 命名 ``pkg/daemons/agent/agent.go` · `writeKubeletConfig+5`（162）、`extractConfigArgs+34~+43`（137~146）；结构化配置与 CLI flag 的分工注释在 `pkg/daemons/agent/agent_linux.go`（68-71）。
5. 改 kubelet 的 containerd 连接方式（`pkg/daemons/agent/agent_linux.go` 的 `kubeletArgsAndConfig+22/+23/+24`（94/95/96）`CADVISOR_CONTAINERD_ENDPOINT`）→ 同步看 `pkg/agent/containerd/config_linux.go` 的 `Containerd.Address`（``pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig` `+2``）与注释（91-93）里的 kubelet 版本前提。
6. 改 CNI 落地路径（`pkg/executor/embed/embed.go` 的 `Bootstrap+48/+49`（185/186）`CNIBinDir`/`CNIConfDir`）→ 同步看 `pkg/agent/flannel/setup.go` 的 `Prepare+1`（91）、`createCNIConf+5/+24`（164/183），以及模板 `pkg/agent/templates/templates.go` 的 cni 段（V3 `ContainerdConfigTemplateV3+46/+47/+48`（226/227/228））。
7. 改 flannel 后端集合（`pkg/agent/flannel/setup.go` 的常量 `hostGWBackend`（43）… `vxlanBackend`（58）与 `createFlannelConf+91`（286）的 default 分支）→ 同步看 `pkg/agent/run.go`（108）用 `"none"` 字面量比较的 `setBridgeFilter`（注释 105-107 解释了这个耦合）与 `pkg/executor/embed/embed.go`（407）的 `BackendNone` 比较。
8. 改 NPC 开关（`--disable-network-policy` → `AgentConfig.DisableNPC`）→ 同步看 `pkg/executor/embed/embed.go`（422）的门与 `pkg/agent/config/config.go`（835）的 `validateNetworkConfig`（server 版本过低时的报错文案 `+5`（840）直接建议用这个 flag）。
9. 改就绪 channel（`pkg/daemons/executor/executor.go` 的 `CRIReadyChan`（274）等）→ 同步看 `CloseIfNilErr`（288）与 `pkg/executor/embed/embed.go` 的 `APIServerReadyChan`（431）/`CRIReadyChan`（445）的 panic 分支，以及 `pkg/agent/run.go`（122）的 spegel 传参。
10. 改 systemd 通知方式 → 同步看 `pkg/agent/run.go`（148/149/170/171/172/173）与 `pkg/agent/containerd/containerd.go`（88）的剔除逻辑（§2.6.3 规则 1）。

**源码索引（文件 · 符号 · 真实声明行）**

| 符号 | 位置 |
|---|---|
| `main` / `init` / `initExecutor` | ``cmd/server/main.go` · `main` `+0`` / `:32` / `:39` |
| `main` / `runCLIs` / `externalCLI` | ``cmd/k3s/main.go` · `main` `+0`` / `:165` / `:185` |
| `main`（裸 agent 入口，未被构建引用） | ``cmd/agent/main.go` · `main` `+0`` |
| `Run`（agent CLI） | ``pkg/cli/agent/agent.go` · `Run` `+0`` |
| `Run` / `RunStandalone` / `run` | ``pkg/agent/run.go` · `RunStandalone` `+0`` / `:255` / `:55` |
| `startCRI` / `startNetwork` | ``pkg/agent/run.go` · `run` `+0`` / `:194` |
| `getConntrackConfig` / `createProxyAndValidateToken` | ``pkg/agent/run.go` · `startNetwork` `+0`` / `:324` |
| `configureNode` / `updateAddressAnnotations` | ``pkg/agent/run.go` · `createProxyAndValidateToken` `+42`` / `:439` |
| `setupTunnelAndRunAgent` / `waitForAPIServerAddresses` | ``pkg/agent/run.go` · `removeAddressAnnotations` `+6`` / `:495` |
| `tunnelSetup` / `certMonitorSetup` / `getHostname` | ``pkg/agent/run.go` · `waitForAPIServerAddresses` `+30`` / `:539` / `:548` |
| `setupCriCtlConfig` | ``pkg/agent/run_linux.go` · `setupCriCtlConfig` `+0`` |
| `Get` / `get` | ``pkg/agent/config/config.go` · `Get` `+0`` / `:439` |
| `KubeProxyDisabled` / `getKubeProxyDisabled` | ``pkg/agent/config/config.go` · `KubeProxyDisabled` `+0`` / `:793` |
| `WaitForAPIServers` / `GetAPIServers` | ``pkg/agent/config/config.go` · `WaitForAPIServers` `+0`` / `:781` |
| `getConfig` / `getReadyz` / `validateNetworkConfig` | ``pkg/agent/config/config.go` · `getConfig` `+0`` / `:829` / `:835` |
| `getKubeletServingCert` / `getKubeletClientCert` / `ensureNodeID` | ``pkg/agent/config/config.go` · `getKubeletServingCert` `+0`` / `:352` / `:191` |
| `applyContainerdOSSpecificConfig` | ``pkg/agent/config/config_linux.go` · `applyContainerdOSSpecificConfig` `+0`` |
| `applyContainerdQoSClassConfigFileIfPresent` / `applyCRIDockerdOSSpecificConfig` | ``pkg/agent/config/config_linux.go` · `applyContainerdQoSClassConfigFileIfPresent` `+0`` / `:79` |
| `SetupContainerdConfig` / `getContainerdArgs` | ``pkg/agent/containerd/config_linux.go` · `SetupContainerdConfig` `+0`` / `:38` |
| `OverlaySupported` / `StargzSupported` / `NixSupported` | ``pkg/agent/containerd/config_linux.go` · `OverlaySupported` `+0`` / `:134` / `:138` |
| `writeContainerdConfig` / `writeContainerdHosts` | ``pkg/agent/containerd/config.go` · `writeContainerdConfig` `+0`` / `:75` |
| `Run`（containerd 子进程） / `PreloadImages` | ``pkg/agent/containerd/containerd.go` · `Run` `+0`` / `:129` |
| `Connection` / `WaitForService` | ``pkg/agent/cri/cri.go` · `Connection` `+0`` / `:47` |
| `Run`（cri-dockerd） | ``pkg/agent/cridockerd/cridockerd.go` · `Run` `+0`` |
| `ContainerdConfigTemplate` / `ContainerdConfigTemplateV3` | ``pkg/agent/templates/templates.go` · `ContainerdConfigTemplate` `+0`` / `:180` |
| `Set` / `Get` / `Bootstrap` / `CloseIfNilErr` | ``pkg/daemons/executor/executor.go` · `Set` `+0`` / `:161` / `:165` / `:288` |
| `CRIReadyChan` / `APIServerReadyChan` / `ETCDReadyChan` | ``pkg/daemons/executor/executor.go` · `CRIReadyChan` `+0`` / `:260` / `:267` |
| `Bootstrap` / `Kubelet` / `KubeProxy` | ``pkg/executor/embed/embed.go` · `e.Bootstrap` `+0`` / `:197` / `:218` |
| `Containerd` / `Docker` / `CRI` / `CNI` | ``pkg/executor/embed/embed.go` · `e.Containerd` `+0`` / `:394` / `:398` / `:406` |
| `Agent` / `startKubelet` / `startKubeProxy` | ``pkg/daemons/agent/agent.go` · `Agent` `+0`` / `:65` / `:58` |
| `extractConfigArgs` / `writeKubeletConfig` / `defaultKubeletConfig` | ``pkg/daemons/agent/agent.go` · `extractConfigArgs` `+0`` / `:157` / `:165` |
| `kubeletArgsAndConfig` / `kubeProxyArgs` | ``pkg/daemons/agent/agent_linux.go` · `kubeletArgsAndConfig` `+0`` / `:36` |
| `Prepare` / `Run` / `createCNIConf` / `createFlannelConf` | ``pkg/agent/flannel/setup.go` · `netMode` `+1`` / `:89` / `:159` / `:186` |
| `waitForPodCIDR` / `findNetMode` / `syncAnnotations` | ``pkg/agent/flannel/setup.go` · `Run` `+44`` / `:286` / `:306` |
| `flannel` / `WriteSubnetFile` | ``pkg/agent/flannel/flannel.go` · `flannel` `+0`` / `:188` |
| `Run`（npc） | ``pkg/agent/netpol/netpol.go` · `Run` `+0`` |
| `Validate` / `CheckCgroups` | ``pkg/cgroups/cgroups_linux.go` · `Validate` `+0`` / `:76` |

**关联文档**：[00-文档规范与记法](00-文档规范与记法.md)、[01-系统骨架与生产总览](01-系统骨架与生产总览.md)、[02-示例-单节点从安装到集群就绪](02-示例-单节点从安装到集群就绪.md)、[03-主链路拆解-server启动到集群就绪](03-主链路拆解-server启动到集群就绪.md)、[04-节点加入与集群成员链路](04-节点加入与集群成员链路.md)。

---

> **本篇证据来源**：`.progress/evidence/agent-anchors-verified.md`（A–O 段，冲突以 §O 为准）、`.progress/evidence/agent-run-chain-facts.md`（§0–§18），以及本次用 `sr_tools.py offset` / 按行读源文件（`sed -n`） 对工作区当前代码的逐符号实测（§3.2）。证据表与代码不符的 6 处已按实测值修正并在 §3.2 列明。
