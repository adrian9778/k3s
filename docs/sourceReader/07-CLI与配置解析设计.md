# 07 CLI 与配置解析设计：多调用分发、三级取值、data-dir 与 flag→config 映射

> 代码基准：`adrian@e579555133`（Go 代码与锚点基线 `adrian@9058477d1ca155b1f5ea113dab2b08d30e7c6184` 完全一致，该 HEAD 仅新增文档）；核实日期：2026-12-09；范围：`pkg/cli` 子命令注册、`configfilearg` 三级取值（环境变量/配置文件/命令行）、`data-dir` 解析、多调用二进制（multicall）分发。本篇不展开 server/agent 启动后的集群装配，那在 `03` 篇。
>
> 记法：源码引用一律「符号+偏移」（符号名与 `+偏移` 同在一对反引号内，落点 = 该符号声明行 + 偏移；全角括号内的数是落点的真实源码行），每行自带文件路径；锚点用 `docs/sourceReader/.progress/sr_tools.py verify` 校验。

## 0. 结论速览

### 0.1 这套东西解决什么

k3s 把「CLI 入口」拆成四件互相咬合的事：

1. **多调用分发**：一个 `k3s` 二进制按 `argv[0]`（符号链接别名）和「子命令名」两种方式把自己变成 `k3s-server` / `kubectl` / `crictl` / `ctr` / `containerd` 等多个进程形态，且第一次运行时还要先把自己解包到 data-dir。
2. **三级取值**：同一个配置项可以从环境变量、配置文件（含 drop-in 目录）、命令行三个来源取值，k3s 用 `pkg/configfilearg` 在 urfave/cli 解析**之前**把配置文件展开成合成的命令行 flag。
3. **data-dir 解析**：分发与解包都依赖 data-dir，但 data-dir 本身也要走三级取值，于是形成一个「鸡生蛋」问题，由 `cmd/k3s/main.go` 里的三个 `find*` 轻量探测函数解决。
4. **flag→config 映射**：所有 flag 通过 urfave/cli 的 `Destination` 直接写进包级单例 `cmds.ServerConfig` / `cmds.AgentConfig`，后续启动链直接读单例，不再传递 `cli.Context`。

### 0.2 关键结论表

| # | 关键结论 | 证据 |
|---|---|---|
| 1 | 发布产物 `k3s`（`cmd/k3s` 编译）与运行时 `data-dir/data/*/bin/k3s`（`cmd/server` 编译）是**两个不同的 main**；前者是解包器+多调用路由，后者是真正带 reexec 注册表的实现体 | `scripts/build:185`；`scripts/package-cli:75` |
| 2 | `bin/` 里的 `k3s-server`、`k3s-agent`、`containerd`、`kubectl`、`crictl`、`ctr` 等都是指向 `k3s` 本体的符号链接；`containerd` 由 cmd/server 的 `reexec.Register("containerd", containerd.Main)` 接管 | `scripts/package-cli:10-13`；`cmd/server/main.go` 的 `init+0`（32） |
| 3 | `cmd/k3s` 的子命令 Action 全部换成「以 `k3s-<子命令>` 为名 `exec` 数据目录里的符号链接」，Linux 下 `syscall.Exec(cmd, args, ...)` 且 `args` 是**完整原始 `os.Args`** | `cmd/k3s/main.go` 的 `internalCLIAction+6`（201）；`cmd/k3s/main_linux.go` 的 `runExec+1`（15） |
| 4 | 只有 3 个外部 CLI 别名（`crictl`/`ctr`/`kubectl`）走「`argv[0]` 直接分发」：`runCLIs` 命中即直接执行并返回 | `cmd/k3s/main.go` 的 `runCLIs+2`（167） |
| 5 | 配置文件展开（`MustParse`）只发生在**真实二进制入口** `cmd/server/main.go:99` 与 `cmd/agent/main.go:22`；`cmd/k3s` 包装层不做展开 | `cmd/server/main.go` 的 `main+49`（99）；`cmd/k3s/main.go` 的 `main+61`（95） |
| 6 | 配置文件值被展开成 `--key=value` 形式插在子命令后；优先级：命令行 > 配置文件 > 环境变量（环境变量在 flag 注册时写入 `f.Value`，任何命令行 argv 出现均会覆盖它；第三方包机制，行号不锚定） | `pkg/configfilearg/parser.go` 的 `Parse+20`（58） |
| 7 | 配置文件与 drop-in 的合成仅在「`findStart` 找到子命令」时发生；`etcd-snapshot:1` 表示命中后吃掉 1 个子参数 | `pkg/configfilearg/defaultparser.go` 的 `DefaultParser+1`（14）；`pkg/configfilearg/parser.go` 的 `findStart+25`（213） |
| 8 | 配置文件未知键仅在 `server` 与 `etcd-snapshot` 命令下触发 `stripInvalidFlags` 白名单过滤；`k3s agent` 展开配置文件**不过滤**未知键，直接报 urfave/cli「flag provided but not defined」 | `pkg/configfilearg/defaultparser.go` 的 `DefaultParser+5`（18）；`pkg/configfilearg/parser.go` 的 `stripInvalidFlags+8`（72） |
| 9 | 包装层的 data-dir 探测（env→CLI→config）顺序与真实入口映射 flag 时不同；包装层仅 config 分支走 `datadir.Resolve` | `cmd/k3s/main.go` 的 `findDataDir+1`（122）；`pkg/cli/cmds/server.go` 的 `DataDirFlag+5`（129 `EnvVars`） |
| 10 | data-dir 空值兜底：root 走 `/var/lib/rancher/k3s`，非 root/rootless 走 `${HOME}/.rancher/k3s` | `pkg/datadir/datadir.go` 的 `LocalHome+2`（25）；`pkg/util/permissions/permissions_others.go` 的 `IsPrivileged+1`（13） |
| 11 | agent 的 `--data-dir` flag 绑定 `AgentConfig.DataDir` 且内置默认值；server 绑定 `ServerConfig.DataDir` | `pkg/cli/cmds/agent.go` 的 `NewAgentCommand+33`（302）；`pkg/cli/cmds/server.go` 的 `NewServerCommand`（flag 定义位于 `ServerFlags`） |
| 12 | 解包目标：`<data-dir>/data/<资产名>/`，带 `current`/`previous` 轮转与 `flock` 防并发，判据为 `<目录>/bin/k3s` 存在 | `cmd/k3s/main.go` 的 `extract+3`（262）；`getAssetAndDir+2`（253） |

## 1. 生产视角

### 1.1 本节小结

从一个运维动作说起：`k3s server --token=xxx`。本节按真实执行顺序拆出 8 个生产步骤（S1~S8），回答三件事——这个进程**是谁**（多调用分发）、**听谁的**（三级取值）、**在哪落盘**（data-dir）。

### 1.2 生产步骤表

| # | 生产环节 | 触发条件 | 用户可见结果 | 失败后的表现 |
|---|---|---|---|---|
| S1 | 探测 debug 开关与 data-dir（env→CLI→config） | `k3s` 进程启动 | 决定运行目录；config 值解析失败仅告警 | 不中断，继续解析 `[待运行验证]` |
| S2 | `argv[0]` 别名分发（Crictl/Ctr/Kubectl） | 二进制被软链为上述别名 | 直接执行并结束本进程 | 别名不匹配则返回 false，走子命令路由 |
| S3 | 子命令 Action = `internalCLIAction` 闭包 | 普通子命令（`server` 等） | 闭包捕获**完整原始 `os.Args`** | — |
| S4 | 解包 `extract(dataDir)` | S3 闭包触发 | 首次运行打 `Acquiring lock file`；复用静默返回 | 解包失败终止 `stageAndRun` |
| S5 | `LookPath` 与 `syscall.Exec` 换身 | S4 成功后 | 本进程被 `bin/k3s-server` 替换 | `LookPath` 失败报 `executable file not found` |
| S6 | 真实入口判定：reexec + `MustParse` | cmd/server 入口 | 配置文件展开，覆盖环境变量值 | 未知配置键引发 urfave 解析报错 |
| S7 | flag→config 单例映射 | S6 解析完成后 | flag 经 `Destination` 写入单例配置 | — |
| S8 | 目录布局（agent/server/data）落地 | S7 完成后进入 run 链 | 如 `LocalHome` 确定 rootless 路径 | 解析失败终止启动 |

### 1.3 时序与映射流程

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant W as cmd/k3s
  participant R as cmd/server
  participant CF as pkg/configfilearg
  participant UC as urfave/cli

  U->>W: execve(k3s, [server, --token=xxx])
  W->>W: S1 findDataDir (env->CLI->config)
  W->>W: S2 crictl/ctr/kubectl 直接 exec
  W->>W: S3 internalCLIAction 捕获完整 os.Args
  W->>W: S4 extract 解包 data.tar.zst
  W->>W: S5 syscall.Exec 换身至 cmd/server 编译产物
  R->>R: S6 reexec.Init() 截获 containerd 等注册表
  R->>CF: S6 MustParse(os.Args) 展开配置文件
  CF->>CF: (drop-in + 主配置) 合成 --key=value
  CF->>CF: (server 命令下) stripInvalidFlags 白名单过滤
  R->>UC: S7 app.Run(展开后 argv)
  UC->>R: 写入 cmds.ServerConfig 单例
  R->>R: S8 LocalHome(DataDir, Rootless) 定位运行目录
```

### 1.4 日志与判读

| 输出（源码字面量） | 出处 | 判读 |
|---|---|---|
| `Acquiring lock file %s` | `cmd/k3s/main.go:279` | 正在给 `.lock` 上文件锁 |
| `Preparing data dir %s` | `cmd/k3s/main.go:291` | 即将解包 data tarball |
| `Unknown flag %s found in config.yaml, skipping` | `pkg/configfilearg/parser.go:95` | 未知键不匹配命令白名单，丢弃 |
| `Failed to resolve user home directory: %s` | `cmd/k3s/main.go` 的 `findDataDir+17`（138） | data-dir 路径含 home 占位符且无法定位 |

---

## 2 开发视角

### 2.1 本节小结

1. **`pkg/cli` 不解析配置，它只声明 flag 表**。每个子命令由 `New*Command()` 造出一个 urfave/cli 的 `cli.Command`，里面只有名字、用法文本、`Flags` 列表和一个 `Action` 函数；真正的 flag 解析发生在 `app.Run()` 内部（第三方库 `urfave/cli v2.27.7`）。
2. **同一棵命令树被注册两次，`Action` 完全不同**。发布版 `cmd/k3s` 的每个 `Action` 都是「解包 data tarball 再 `exec` 另一个二进制」（`cmd/k3s/main.go` 的 `internalCLIAction+6`（201）/`externalCLIAction+2`（179））；完整版 `cmd/server` 的每个 `Action` 都是真正的 Go 函数（`cmd/server/main.go` 的 `main+11`（61）、`main+12`（62））。这是双二进制唯一的行为差异点，也是「为什么改 CLI 行为要同时看两处」的原因。
3. **配置文件的优先级是命令行 > 环境变量 > 配置文件 > flag 内置默认值**，但它不是一次比较出来的：环境变量在 urfave 的 `Flag.Apply` 阶段先写进 flag 值、命令行解析在其后覆盖；配置文件则更早，在 `app.Run` 之前被 `configfilearg.MustParse` 注入成 argv 参数（`cmd/server/main.go` 的 `main+49`（99）），所以它排在环境变量之后。详见 §2.3 优先级表与流程图。
4. **配置文件不是 YAML→结构体的映射，而是 YAML→argv 字符串的转换**。`readConfigFile` 把每个键拼成 `--key=value` 再交给 urfave（`pkg/configfilearg/parser.go` 的 `readConfigFile+51`（296）~`+65`（310）），因此配置文件能表达的取值范围 = 该子命令 flag 表能接受的 argv 范围，没有额外的「隐藏配置项」。
5. **data-dir 有两处独立解析**，且绑到不同单例：`cmd/k3s` 的引导层用 pflag + `MustFindString` 只为找到解包目录（`cmd/k3s/main.go` 的 `findDataDir+8`（129）、`findDataDir+13`（134）），运行层由 urfave 把 `--data-dir` 写进 `cmds.ServerConfig.DataDir` 或 `cmds.AgentConfig.DataDir`（`pkg/cli/cmds/server.go` 的 `DataDirFlag+4`（128）、`pkg/cli/cmds/agent.go` 的 `NewAgentCommand+33`（302））；最后由 `pkg/datadir` 的 `LocalHome` 统一把空值/`~` 占位符落成绝对路径。

### 2.2 实现地图

| 组件 | 文件 | 规模 | 职责一句话 |
|---|---|---|---|
| multicall 引导 | `cmd/k3s/main.go` | 407 行 | 找 data-dir/debug → argv[0] 判定 → 解包 data → `exec` 真正的二进制 |
| 引导层 OS 分支 | `cmd/k3s/main_linux.go` 19 行 / `cmd/k3s/main_windows.go` 23 行 | 42 行 | Linux `syscall.Exec` 换身；Windows `exec.Command` 子进程 |
| 完整版入口 | `cmd/server/main.go` 102 行、`cmd/agent/main.go` 25 行 | 127 行 | 真 Go 函数当 Action；`reexec` 截获 containerd 等 |
| 命令树声明 | `pkg/cli/cmds/root.go` 48 行 + 各 `New*Command()` | — | 只声明 Name/Usage/Flags/Action |
| flag 表 | `pkg/cli/cmds/server.go` 682 行（`ServerFlags` 192~672）、`pkg/cli/cmds/agent.go` 351 行 | — | flag → `ServerConfig`/`AgentConfig` 单例字段 |
| 三级取值 | `pkg/configfilearg/parser.go` 350 行、`defaultparser.go` 56 行、`convert.go` 43 行 | 449 行 | 找配置路径、读文件（本地或 http）、合成 argv、白名单过滤 |
| data-dir 归一 | `pkg/datadir/datadir.go` 38 行、`pkg/util/home/home.go` 26 行、`pkg/util/permissions/` | — | 空值 → 特权 `/var/lib/rancher/k3s`，非特权 `${HOME}/.rancher/k3s` |
| 解包与校验 | `pkg/data/data.go` 17 行、`pkg/daemons/agent`/`untar`、`pkg/dataverify`、`pkg/flock` | — | `go:embed` 资产 → sha256 目录 → 符号链接轮转 |

### 2.3 子命令注册：同一棵树的两次注册

`cmd/k3s` 侧（发布 multicall，`main+22`（56）~`+59`（93））：

```
cmd/k3s/main.go main()
  ├ NewApp()                        cmds.NewApp  → pkg/cli/cmds/root.go NewApp+2（35）app.Name = appName = filepath.Base(os.Args[0])
  ├ app.EnableBashCompletion  main+19（53）
  ├ app.DisableSliceFlagSeparator main+20（54）   ← 逗号不再拆 slice flag，见 §2.6
  └ app.Commands（Action 全是「exec 出去」）
      server      → internalCLIAction("k3s-server"+programPostfix, dataDir, os.Args)   main+22（56）
      agent       → internalCLIAction("k3s-agent"+programPostfix,  dataDir, os.Args)   main+23（57）
      kubectl     → externalCLIAction("kubectl", dataDir)                              main+24（58）
      crictl      → externalCLIAction("crictl", dataDir)                               main+25（59）
      ctr         → externalCLIAction("ctr", dataDir)                                  main+26（60）
      check-config→ externalCLIAction("check-config", dataDir)                         main+27（61）
      token ×5    → internalCLIAction("k3s-token")                                     main+28（62）~+33（67）
      etcd-snapshot ×4 → internalCLIAction("k3s-etcd-snapshot")                        main+34（68）~+38（72）
      secrets-encrypt ×7 → internalCLIAction("k3s-secrets-encrypt")                    main+39（73）~+46（80）
      certificate ×3   → internalCLIAction("k3s-certificate")                          main+47（81）~+50（84）
      completion ×2    → internalCLIAction("k3s-completion")                           main+51（85）~+53（87）
```

- `internalCLIAction`（`cmd/k3s/main.go` 的 `internalCLIAction+0`（195）~`+6`（201））返回的闭包捕获的是**调用时的完整 `os.Args`**（不是 `ctx.Args()`）——所以 `k3s server --data-dir=/x` 的 `--data-dir=/x` 会原样带到下游二进制；`k3s-completion` 额外把日志级别压到 `ErrorLevel`（`internalCLIAction+4`（199）），避免自动补全脚本里混进 `Preparing data dir` 这类 Info 行。
- `externalCLIAction`（`+2`（179））→ `externalCLI`（`+6`（191））：crictl 先补 `CRI_CONFIG_FILE` 环境变量（`externalCLI+2`（187）~`+3`（188），取值来自 `findCriConfig`），再 `stageAndRun(dataDir, cli, append([]string{cli}, args...), false)`——这里把 `argv[0]` 修正成外部程序本名，crictl/ctr/kubectl 看到的是自己的名字而不是 `k3s`。
- 命令名常量与 exec 目标名不一定同名：`CertCommand = "certificate"`（`pkg/cli/cmds/certs.go` 的 `const CertCommand`（8）），但被 exec 的二进制叫 `k3s-certificate`（`version.Program+"-"+CertCommand`，`cmd/k3s/main.go` 的 `main+15`（49））。同理 `TokenCommand = "token"`（`pkg/cli/cmds/token.go` 的 `const TokenCommand`（10））、`EtcdSnapshotCommand = "etcd-snapshot"`（`pkg/cli/cmds/etcd_snapshot.go` 的 `const EtcdSnapshotCommand`（10））、`SecretsEncryptCommand = "secrets-encrypt"`（`pkg/cli/cmds/secrets_encrypt.go` 的 `const SecretsEncryptCommand`（8））。
- `check-config` 是特殊节点：`NewCheckConfigCommand` 设了 `SkipFlagParsing: true`（`pkg/cli/cmds/check-config.go` 的 `NewCheckConfigCommand+4`（11）），k3s 不做任何 flag 解析、把整串 argv 直接交给 `bin/check-config`（`scripts/package-cli` 第 38 行 `cp contrib/util/check-config.sh bin/check-config`）。

`cmd/server` 侧（完整版，`cmd/server/main.go` 的 `main+11`（61）~`+50`（100））：命令树形状与上面完全一致（同样调用 `cmds.NewServerCommand` / `NewAgentCommand` / `NewTokenCommands` …），但 `Action` 换成本包真函数：`server.Run`、`agent.Run`、`kubectl.Run`、`crictl.Run`、`ctr.Run`、`token.Create/Delete/Generate/List/Rotate`、`etcdsnapshot.Delete/List/Prune/Save`、`secretsencrypt.Status/Enable/Disable/Prepare/Rotate/Reencrypt/RotateKeys`、`cert.Check/Rotate/RotateCA`、`completion.Bash/Zsh`。

`cmd/agent/main.go` 的 `main`（15~25 行）是第三棵、也是最小的树：只注册 `cmds.NewAgentCommand(agent.Run)` 一个子命令（`cmd/agent/main.go` 的 `main+4`（19）），因此 `k3s-agent` 独立二进制只认 `agent` 这一条路径。

三棵树共同依赖的 App 级配置在 `pkg/cli/cmds/root.go` 的 `NewApp+0`（33）~`+14`（47）：`app.Name = appName`（`+2`（35）），而 `appName = filepath.Base(os.Args[0])`——**`k3s --help` 与 `k3s-server --help` 的标题不同**，因为名字来自调用名；`app.Version = fmt.Sprintf("%s (%s)", version.Version, version.GitCommit)`（`+4`（37）），两个值由构建期 `-X pkg/version.Version` / `-X pkg/version.GitCommit` 注入（`scripts/package-cli` 第 69~70 行）；App 级 flag 只有 `DebugFlag` 与 `DataDirFlag`（`+10`（43）~`+11`（44））。

### 2.4 multicall 分发：`argv[0]` → 动作对照表

分发的唯一判据是**进程自己的名字**，取值一次（`cmd/k3s/main.go` 的 `runCLIs+1`（166）：`progName := filepath.Base(os.Args[0])`），然后与白名单比对（`runCLIs+2`（167）：`slices.Contains(externalCLIActions, progName)`，白名单字面量 `{"crictl", "ctr", "kubectl"}` 在 `externalCLIActions`（31））。注意用的是 `filepath.Base`，所以 `/usr/local/bin/crictl` 与 `./crictl` 等价。

| `argv[0]`（basename） | 命中的分支 | 代码路径（发布 multicall） | 最终运行的东西 |
|---|---|---|---|
| `k3s` | 走完整个 `main`：命令树 → `app.Run(os.Args)` | `cmd/k3s/main.go` 的 `main+8`（42）判 `runCLIs` 不命中 → `main+13`（47）~`+55`（89）建树 | 由子命令决定，见下表「子命令 → exec 目标」 |
| `crictl` | `runCLIs` 命中 → `externalCLI("crictl", dataDir, os.Args[1:])` | `runCLIs+3`（168）→ `externalCLI+1`（186）补 `CRI_CONFIG_FILE` → `externalCLI+6`（191） | `bin/crictl`（符号链接）→ 完整版二进制 → `reexec` 跑 `crictl2.Main` |
| `ctr` | 同上，`externalCLI("ctr", …)` | `runCLIs+3`（168）→ `externalCLI+6`（191） | `bin/ctr` → `reexec` 跑 `pkg/ctr.Main` |
| `kubectl` | 同上，`externalCLI("kubectl", …)` | `runCLIs+3`（168）→ `externalCLI+6`（191） | `bin/kubectl` → `reexec` 跑 `pkg/kubectl.Main` |
| `containerd` | **不**命中外部别名白名单 `externalCLIActions`（31），落到 urfave 命令树，而命令树里没有叫 `containerd` 的子命令 | `cmd/k3s/main.go` 的 `runCLIs+8`（173）返回 false | 发布 multicall 直接报 urfave「command not found」；真正的处理点见下一行 |
| `containerd`（完整版二进制内部） | `reexec` 注册表命中 | `cmd/server/main.go` 的 `init+1`（33）注册 `containerd.Main`，`main+3`（53） `reexec.Init()` 命中即 `return`（`main+4`（54）） | `containerd` 由同一个 k3s 二进制换身执行，不走 urfave |
| `k3s-server` / `k3s-agent` / `k3s-token` / `k3s-etcd-snapshot` / `k3s-secrets-encrypt` / `k3s-certificate` / `k3s-completion` | 不命中 `externalCLIActions`；basename 也不是任何 urfave 子命令名 | `cmd/k3s/main.go` 的 `runCLIs+8`（173）返回 false | 这些名字是**解包目录内部的符号链接**（构建脚本 `scripts/package-cli` 第 10~13 行、`scripts/build` 第 188 行 `ln -s k3s ...`），它们是 `internalCLIAction` 的 **exec 目标**，不是给人直接用的入口 |
| `check-config` | 不命中 `externalCLIActions`，但命令树里有 `check-config` 子命令且 `SkipFlagParsing: true` | `cmd/k3s/main.go` 的 `main+27`（61）→ `externalCLIAction+2`（179） | `bin/check-config`（`scripts/package-cli` 第 38 行从 `contrib/util/check-config.sh` 复制） |

子命令 → exec 目标（由 `internalCLIAction` 的 `cmd` 实参决定，全部在 `cmd/k3s/main.go` 的 `main+13`（47）~`+55`（89））：

| 用户输入 | exec 的 `cmd` 字面量 | 构造处 |
|---|---|---|
| `k3s server` | `k3s-server` + `programPostfix` | `cmd/k3s/main.go` 的 `main+22`（56）；`programPostfix` 由构建标签决定：Linux 空串见 `cmd/k3s/main_linux.go` 的 `const programPostfix`（12），Windows `.exe` 见 `cmd/k3s/main_windows.go` 的 `const programPostfix`（10） |
| `k3s agent` | `k3s-agent` | `main+23`（57） |
| `k3s token create/list/…` | `k3s-token` | `main+13`（47） |
| `k3s etcd-snapshot save/prune/…` | `k3s-etcd-snapshot` | `main+14`（48） |
| `k3s secrets-encrypt …` | `k3s-secrets-encrypt` | `main+15`（49） |
| `k3s certificate check/rotate/…` | `k3s-certificate` | `main+16`（50） |
| `k3s completion bash/zsh` | `k3s-completion` | `main+57`（91） |
| `k3s kubectl …` | `kubectl` | `main+24`（58） |
| `k3s crictl …` | `crictl` | `main+25`（59） |
| `k3s ctr …` | `ctr` | `main+26`（60） |

两条容易被忽略的分发细节：

1. **Linux 换身、Windows 起子进程**。`stageAndRun` 用 `exec.LookPath(cmd)` 解析出绝对路径（`cmd/k3s/main.go` 的 `stageAndRun+28`（239）），再调 OS 相关的 `runExec`：Linux 侧 `syscall.Exec(cmd, args, os.Environ())`（`cmd/k3s/main_linux.go` 的 `runExec+1`（15））——**进程被替换，不返回**，所以 `k3s server` 之后的一切日志、信号、退出码都属于下游二进制；Windows 侧改用 `exec.Command`（`cmd/k3s/main_windows.go` 的 `runExec+5`（17）），并且当 `calledAsInternal` 为真时先 `args = args[1:]`（`runExec+3`（15））——因为 Windows 的 `exec.Command` 自己会填 `argv[0]`，而 internal 路径传进来的 `args` 首元素是完整的 `os.Args`（含引导层的 `k3s` 这个名字），必须丢掉一位。这也意味着 **Windows 上 `k3s server` 的下游看不到引导层 argv 的第一项，Linux 上看得到**。
2. **`externalCLI` 修 `argv[0]` 不是为了好看，是为了让 `reexec` 命中**。`externalCLI` 把参数拼成 `append([]string{cli}, args...)`（`cmd/k3s/main.go` 的 `externalCLI+6`（191）），于是 `syscall.Exec` 的 `argv[0]` 是 `crictl`；下游完整版二进制把 `os.Args[0]` 归一成 basename（`cmd/server/main.go` 的 `main+2`（52））后交给 `reexec.Init()`，注册表键正是 `containerd`/`kubectl`/`crictl`/`ctr` 四个裸名（`init+1`（33）~`+4`（36））；命中即执行对应 `Main` 并在 `main+4`（54） 返回，命令树（`main+8`（58） 之后）根本不构造。未命中才恢复原始 `os.Args[0]`（`main+6`（56））继续走 urfave。

### 2.5 三级取值：`configfilearg` 的完整机制

#### 2.5.1 优先级表（同一个配置项，最终谁说了算）

| 优先级 | 来源 | 何时生效（机制） | 关键代码 | 反例/边界 |
|---|---|---|---|---|
| 1（最高） | **命令行** `--key=value` | urfave 解析 argv，同名 flag 后出现的覆盖先出现的 | `pkg/configfilearg/parser.go` 的 `Parse+20`（58）：合成值插在 `prefix` 与 `suffix` 之间，用户真实参数在 `suffix` 里 | `--config=/x` 本身改的是「读哪个文件」，不是业务值（`pkg/cli/cmds/config.go` 的 `ConfigFlag`（11）无 `Destination`） |
| 2 | **配置文件** `/etc/rancher/k3s/config.yaml` + `config.yaml.d/*.yaml` | `app.Run` **之前**被展开成 argv token，于是参与上面那轮解析 | `cmd/server/main.go` 的 `main+49`（99）；`pkg/configfilearg/parser.go` 的 `readConfigFile+51`（296）~`+65`（310） | 主配置不存在但有 drop-in 也合法（`readConfigFile+9`（254）~`+10`（255）） |
| 3 | **环境变量** `K3S_<FLAG>` | urfave 的 `Flag.Apply` 在**注册阶段**（构造 `flag.FlagSet` 时）就把 env 值写进 `f.Value` 并同步到 `Destination`；argv 解析（`set.Parse`）发生在 set 构造完成之后，所以任何命令行 token 都会覆盖 env | 第三方 `urfave/cli v2.27.7`（[已确认] 模块缓存源码：`StringFlag.Apply` 先存 `f.defaultValue = f.Value`，再 `flagFromEnvOrFile` 覆写 `f.Value`/`HasBeenSet`，最后 `set.StringVar(f.Destination, name, f.Value, …)`；`flagSet` 对每个 flag 先 `Apply`，`parseFlags` 先 `newFlagSet` 后 `parseIter`。第三方包不在本仓库 verify 索引内，行号不锚定） | env 变量名逐个 flag 自己声明，例如 `K3S_DATA_DIR`（`pkg/cli/cmds/server.go` 的 `DataDirFlag+5`（129））、`K3S_TOKEN`（`pkg/cli/cmds/agent.go` 的 `AgentTokenFlag+4`（74）） |
| 4（最低） | flag 内置 `Value` | 前三者都没给值时用声明里的字面量 | 例：`pkg/cli/cmds/agent.go` 的 `NewAgentCommand+34`（303） 写死 `/var/lib/rancher/k3s`；`pkg/cli/cmds/config.go` 的 `ConfigFlag+4`（15） 写死配置文件路径 | `DataDirFlag` **没有**内置 `Value`，空值留给 `datadir.LocalHome` 判 root（见 §2.6） |

一句可操作的判据：**配置文件与命令行在同一层（argv）竞争，谁在 argv 里靠后谁赢**；环境变量比它们都低，因为它只是 flag 的「初值」。

#### 2.5.2 `Parse` 的四步与「配置文件什么时候被读」

`pkg/configfilearg` 的入口配置是包级单例 `DefaultParser`（`pkg/configfilearg/defaultparser.go` 的 `DefaultParser+0`（13）~`+5`（18））：

| 字段 | 字面量 | 含义 |
|---|---|---|
| `After`（`+1`（14）） | `{"server", "agent", "etcd-snapshot:1"}` | 只有 argv 里出现这三个词之一才开始读配置文件；`etcd-snapshot:1` 的 `:1` 表示「命中后再吃掉 1 个参数」（因为 `k3s etcd-snapshot save` 的 `save` 是子子命令，配置文件要插在它之后） |
| `ConfigFlags`（`+2`（15）） | `{"--config", "-c"}` | 允许命令行改配置文件路径的两个名字 |
| `EnvName`（`+3`（16）） | `K3S_CONFIG_FILE`（`version.ProgramUpper + "_CONFIG_FILE"`） | 环境变量改配置文件路径 |
| `DefaultConfig`（`+4`（17）） | `/etc/rancher/k3s/config.yaml` | 兜底路径 |
| `ValidFlags`（`+5`（18）） | `{"server": cmds.ServerFlags, "etcd-snapshot": cmds.EtcdSnapshotFlags}` | 未知键过滤白名单，**只覆盖这两个命令** |

执行顺序（`pkg/configfilearg/parser.go` 的 `Parse+0`（38）~`+24`（62））：

1. `findStart(args)`（`Parse+1`（39））把 argv 切成 `prefix`（含子命令名）与 `suffix`；没找到 `After` 里的词就**原样返回 argv**（`+3`（41））——这就是「`k3s --version` 不会去读配置文件」的原因。
2. `findConfigFileFlag(args)`（`Parse+6`（44））确定读哪个文件：`EnvName` 有值即用它（`findConfigFileFlag+1`（167）），否则扫 argv 找 `--config`/`-c`（`+5`（171）~`+15`（181），支持 `--config=x` 与 `--config x` 两种写法，`+12`（178） 处理「`--config` 是最后一个参数」→ 返回空串，配置文件不读），都没有则用 `DefaultConfig`（`+18`（184））。
3. `readConfigFile(configFile)`（`Parse+7`（45））读文件并合成 `--key=value` 列表；`os.IsNotExist` 时**原样返回 argv**（`+9`（47）~`+11`（49））——配置文件缺失不是错误。
4. `len(args) > 1` 时调 `stripInvalidFlags(args[1], values)`（`Parse+15`（53））按命令名查白名单；最后 `append(prefix, append(values, suffix...)...)`（`Parse+20`（58））——**合成值夹在子命令名与用户真实参数之间**，所以 urfave 从前往后解析时用户参数最后写入。

`stripInvalidFlags`（`+0`（64）~`+35`（99））的细节：白名单为空直接放行（`+8`（72）~`+10`（74）），所以 `k3s agent` 的配置文件**不过滤**；命中过滤时只匹配 `^-+([^=]*)=` 提取的键名（`+19`（83）），即「只过滤带 `=` 的 token，且只比键名不比值」；未命中打 `Unknown flag %s found in config.yaml, skipping`（`+31`（95））并**丢弃该键继续运行**，不报错。

#### 2.5.3 多文件合成：主配置 + drop-in，后文件覆盖/追加

`readConfigFile`（`pkg/configfilearg/parser.go` 的 `+0`（245）~`+70`（315））：

- 先 `dotDFiles(file)`（`+1`（246））列出 `<配置文件>.d/` 下的 `.yaml`/`.yml`（`dotDFiles+8`（234） 跳过目录与非 YAML 后缀；目录不存在返回 `nil, nil`，`+2`（228）~`+4`（230））。
- 主配置存在则 `files = append([]string{file}, files...)`（`+14`（259））——**主配置排在 drop-in 之前**；不存在但有 drop-in 时跳过主配置（`+9`（254）~`+11`（256））。
- 逐文件解析成 `yaml.MapSlice`（`+29`（273）~`+31`（275），`MapSlice` 保留 YAML 里的键顺序，这是「输出顺序稳定」的前提）。
- 合并语义（`+33`（278）~`+48`（293））：`keyOrder` 记录键首次出现的顺序（`+39`（284）~`+41`（286））；后一个文件的同名键**覆盖**前一个（`+46`（291）），除非键名以 `+` 结尾（`+35`（280）：`isAppend := strings.HasSuffix(k, "+")`），此时两值拼成切片（`+44`（289）：`values[k] = append(toSlice(oldValue), toSlice(v)...)`）。
- 输出（`+51`（296）~`+67`（312））：单字符键用单横线 `-x=v`（`+55`（300）~`+57`（302））；切片值**每个元素输出一条** `--key=elem`（`+59`（304）~`+62`（307）），这正是「配置文件里写列表型 flag」的落地方式。

带 `+` 追加的例子（配置文件语义）：

```yaml
# /etc/rancher/k3s/config.yaml
kubelet-arg: "foo=1"
# /etc/rancher/k3s/config.yaml.d/30-extra.yaml
kubelet-arg+: "bar=2"
```
→ 合成 `--kubelet-arg=foo=1` 与 `--kubelet-arg=bar=2` 两条 argv token（键名 `kubelet-arg+` 的 `+` 在 `+36`（281） 被 `TrimSuffix` 去掉）。

#### 2.5.4 `FindString`：只取值、不展开（引导层专用）

引导层不能改 argv（它要把 argv 原样交给下游），只需要「读一个值」，于是走 `FindString`（`pkg/configfilearg/parser.go` 的 `+0`（105）~`+45`（150））：

1. `findOverrideFlag(args)`（`+2`（107））——`--help/-h/--version/-v` 命中就直接返回，**不读配置文件**（避免 `k3s --help` 因坏配置而失败）。这些 override 名单由调用方传入：`MustFindString`（`pkg/configfilearg/defaultparser.go` 的 `MustFindString+1`（30））默认 `{"--help","-h","--version","-v"}`，但对 `ctr`/`crictl`/`kubectl` 这类「连 help 都要先解包才能给出」的命令清空为 `nil`（`+10`（39）），于是配置读取失败从 `logrus.Fatal` 降级成 `logrus.Warn`（`+20`（49）~`+23`（52））。
2. `findConfigFileFlag`（`+9`（114））拿路径；只有 `os.Stat` 成功才把主配置加入文件列表（`+10`（115）~`+12`（117）），drop-in 无条件追加（`+14`（119）~`+18`（123））。
3. 逐文件 `readConfigFileData`（`+22`（127））+ `yaml.MapSlice`（`+27`（132）），只挑 `k == target` 的键（`+35`（140））；`isAppend` 时把值用逗号串接（`+37`（142）：`lastVal = lastVal + "," + v`），否则直接覆盖（`+39`（144））——**后出现的文件赢**，与 `readConfigFile` 一致。
4. 返回 `lastVal`（`+44`（149））；没有任何命中返回空串且不报错。

`readConfigFileData`（`+0`（333）~`+17`（350））是唯一决定「配置文件能不能是远程 URL」的地方：`url.Parse` 后按 scheme 分支，`http`/`https` 走 `http.Get` + `io.ReadAll`（`+7`（340）~`+13`（346）），其它（含裸路径、`file://`）走 `os.ReadFile`（`+15`（348））。**没有超时、没有重试、没有证书校验**——远程配置拉不通会直接以 `failed to read http config %s: %w`（`+10`（343））失败。

#### 2.5.5 取值流程图

```mermaid
flowchart TD
  A["进程启动，argv 已知"] --> B{"是引导层 cmd/k3s 吗？"}
  B -- 是 --> C["findDataDir / findDebug / findPreferBundledBin<br/>pflag 试探 + MustFindString"]
  C --> C1{"env K3S_DATA_DIR/K3S_DEBUG 有值？"}
  C1 -- 是 --> C2["env 直接返回：cmd/k3s/main.go 的 findDataDir+1（122）"]
  C1 -- 否 --> C3["pflag 扫 argv（未知 flag 白名单跳过）<br/>findDataDir+6（127）~+10（131）"]
  C3 --> C4{"命令行命中？"}
  C4 -- 是 --> D["用命令行值"]
  C4 -- 否 --> C5["FindString 读配置文件<br/>findDataDir+13（134）"]
  C5 --> C6["datadir.Resolve → 空则 Warn（138）"]
  B -- 否，真实二进制 cmd/server --> E["findStart 在 argv 里找 server/agent/etcd-snapshot:1<br/>parser.go findStart+0（188）"]
  E --> E1{"命中？"}
  E1 -- 否 --> F["原样返回 argv，配置文件完全不读<br/>Parse+3（41）"]
  E1 -- 是 --> G["findConfigFileFlag：EnvName → --config/-c → DefaultConfig<br/>findConfigFileFlag+1（167）/+5（171）/+18（184）"]
  G --> H["dotDFiles 列 config.yaml.d/*.yaml（226）"]
  H --> I["readConfigFileData：本地 os.ReadFile（348）或 http/https（340）"]
  I --> J["按 keyOrder 合成 --key=value；键名带 + 则追加（280）"]
  J --> K{"命令在 ValidFlags 白名单里？<br/>server / etcd-snapshot"}
  K -- 是 --> L["stripInvalidFlags 丢弃未知键 + Warn（95）"]
  K -- 否 --> M["不过滤，未知键直达 urfave → 解析报错"]
  L --> N["prefix + 合成值 + 用户 argv（58）"]
  M --> N
  N --> O["urfave app.Run：先 Apply(env) 再 Parse(argv)<br/>命令行靠后者赢"]
  O --> P["Destination 写入 cmds.ServerConfig / cmds.AgentConfig 单例"]
```

### 2.6 data-dir 解析：两处独立解析 + 一处归一

#### 2.6.1 引导层的「鸡生蛋」解法

`cmd/k3s` 必须知道 data-dir 才能解包，但 data-dir 本身可能写在配置文件或 drop-in 里，而读配置文件又要先知道 data-dir——引导层用**轻量 pflag 试探 + 只取值不展开的 `FindString`** 打破循环，三段短路（`cmd/k3s/main.go` 的 `findDataDir+0`（121）~`+19`（140））：

| 顺序 | 手段 | 代码 | 命中即 |
|---|---|---|---|
| 1 | 环境变量 `K3S_DATA_DIR` | `+1`（122）~`+3`（124） | 直接返回，**不碰命令行也不碰配置文件** |
| 2 | pflag 扫 argv（只注册 `--data-dir`/`-d`，`ParseErrorsWhitelist.UnknownFlags = true`（`+6`（127））且输出丢弃（`+7`（128））） | `+8`（129）~`+10`（131） | 返回命令行值 |
| 3 | `configfilearg.MustFindString(args, "data-dir", externalCLIActions...)` | `+13`（134） | 读配置文件后再归一 |

只有第 3 段之后才调 `datadir.Resolve`（`+14`（135））；失败仅 `logrus.Warnf("Failed to resolve user home directory: %s", err)`（`+17`（138））并**沿用未归一的原始字符串**——这意味着「env 或命令行给了一个含 `~` 的 data-dir」时引导层不会展开它，展开留给运行层。同样的三段式用在 `findDebug`（`+0`（101）~`+15`（116）：`K3S_DEBUG`（`+1`（102））→ pflag（`+5`（106）~`+10`（111））→ `MustFindString`（`+13`（114）））与 `findPreferBundledBin`（`+0`（145）~`+14`（159））；后者顺序刻意反过来：**先读配置文件（`+8`（152））再 `fs.Parse`（`+13`（157））**，让命令行成为最后写入者，从而保证 `--prefer-bundled-bin` 能盖住配置文件里的 `prefer-bundled-bin: true`。

#### 2.6.2 归一函数 `LocalHome`：root 与 rootless 的分叉

`pkg/datadir` 的四个默认值（`var` 块（13）~`16)）：`DefaultDataDir = /var/lib/rancher/k3s`、`DefaultHomeDataDir = ${HOME}/.rancher/k3s`、`HomeConfig = ${HOME}/.kube/k3s.yaml`、`GlobalConfig = /etc/rancher/k3s/k3s.yaml`。

`LocalHome(dataDir, forceLocal)`（`pkg/datadir/datadir.go` 的 `+0`（23）~`+15`（38））：

| 条件 | 结果 | 代码 |
|---|---|---|
| `dataDir == ""` 且 `permissions.IsPrivileged() == nil` 且 `!forceLocal` | `/var/lib/rancher/k3s` | `+2`（25）~`+4`（27） |
| `dataDir == ""` 且（非 root 或 `forceLocal`） | `${HOME}/.rancher/k3s` | `+5`（28） |
| 之后无条件执行 | 展开 `$HOME`/`${HOME}`/`~`，再 `filepath.Abs` 成绝对路径 | `+10`（32）、`+15`（37） |

`forceLocal` 就是 rootless 语义：`--rootless` 时即使 UID 为 0 也必须落到用户目录（`pkg/cli/server/server.go` 的 `run+49`（110）：`datadir.LocalHome(cfg.DataDir, true)`，随后 `run+53`（114） 写回 `cfg.DataDir`，再 `run+59`（120） 进 `rootless.Rootless(dataDir, dualNode)`）。
`IsPrivileged` 的判据按构建标签分两份：非 Windows 看 `os.Getuid() != 0`（`pkg/util/permissions/permissions_others.go` 的 `IsPrivileged+1`（13））；Windows 看是否属于 `BUILTIN\Administrators`（`pkg/util/permissions/permissions_windows.go` 的 `IsPrivileged+7`（19）~`+24`（36）），失败文案 `not running as member of BUILTIN\Administrators group`（`+28`（40））。
占位符替换在 `pkg/util/home/home.go` 的 `Resolve`（`+0`（14）~`+12`（26））：候选表 `homes = []string{"$HOME", "${HOME}", "~"}`（11），命中任一就调 `os.UserHomeDir()`（`+4`（17））并 `strings.Replace(..., -1)`（`+8`（21））；拿不到 home 时报 `determining current user`（`+6`（19）），上层包成 `resolving %s`（`pkg/datadir/datadir.go` 的 `LocalHome+11`（34））。

#### 2.6.3 运行层：flag → 单例 → 子目录

| 场景 | data-dir 从哪来 | 代码 |
|---|---|---|
| server flag | `--data-dir`/`-d`，`Destination: &ServerConfig.DataDir`，**无内置 `Value`**（空值交给 `LocalHome` 判 root） | `pkg/cli/cmds/server.go` 的 `DataDirFlag+1`（125）~`+5`（129）；它在 `ServerFlags` 里的挂载位置 `+56`（248） |
| agent flag | 独立定义的第二份 `--data-dir`，`Destination: &AgentConfig.DataDir`，内置 `Value: "/var/lib/rancher/" + version.Program` | `pkg/cli/cmds/agent.go` 的 `NewAgentCommand+30`（299）~`+36`（305）；注释（296~297）明说「与别处的 `DataDirFlag` 不同，因为绑的是 `AgentConfig` 而不是 `ServerConfig`」 |
| server 运行 | `run` 把 `cfg.DataDir` 交给 `ControlConfig.DataDir`，再由 `ResolveDataDir` 归一并追加一层 `server` 子目录 | `pkg/cli/server/server.go` 的 `run+97`（158）；`pkg/server/server.go` 的 `ResolveDataDir+1`（47）~`+2`（48），在 `PrepareServer` 链上于 `+432`（478） 调用 |
| server 内 storage | `DefaultLocalStoragePath` 为空时 `datadir.LocalHome(cfg.DataDir, false)` + `/storage` | `pkg/cli/server/server.go` 的 `run+347`（408）~`+352`（413） |
| server 内嵌 agent | `agentConfig.DataDir = filepath.Dir(ControlConfig.DataDir)`（剥掉 `server` 那一层） | `pkg/cli/server/server.go` 的 `run+542`（603） |
| agent 运行 | `datadir.LocalHome(cmds.AgentConfig.DataDir, cmds.AgentConfig.Rootless)`；证书直接拼 `agent` 子目录 | `pkg/cli/agent/agent.go` 的 `Run+69`（100）~`+76`（107）；`Run+47`（78）~`+48`（79） |
| cluster-reset | 重新 `LocalHome` 后清 `<dataDir>/agent` 的两条负载均衡状态 | `pkg/cli/server/server.go` 的 `run+456`（517）~`+462`（523） |
| 引导层解包 | `<dataDir>/data/<sha256 串>/`；锁 `<dataDir>/data/.lock`；轮转符号链接 `current`→`previous`；稳定 CNI 目录 `<dataDir>/data/cni` | `cmd/k3s/main.go` 的 `getAssetAndDir+2`（253）；`extract+19`（278）、`extract+20`（279）；`extract+53`（312）~`+66`（325）；`extract+72`（331） |

### 2.7 flag → config 映射：`Destination` 写单例，不传 Context

`pkg/cli/cmds` 的两个配置单例：`ServerConfig Server`（`pkg/cli/cmds/server.go` 的 `var` 块（123），结构体 `Server`（26）~`120)）与 `AgentConfig Agent`（`pkg/cli/cmds/agent.go` 的 `var` 块（69），结构体 `Agent`（11）~`60)）。flag 声明时就把指针绑到字段上：

| flag 类型 | 结构体字段类型 | 例子（声明 → 字段） |
|---|---|---|
| `cli.StringFlag` | `string` | `pkg/cli/cmds/server.go` 的 `DataDirFlag+4`（128） → `Server+18`（44）；`pkg/cli/cmds/agent.go` 的 `FlannelIfaceFlag+3`（174） → `Agent+27`（38） |
| `cli.BoolFlag` | `bool` | `pkg/cli/cmds/server.go` 的 `ServerFlags+448`（640）（`--rootless`）→ `Server+33`（59）；`pkg/cli/cmds/root.go` 的 `DebugFlag+3`（17） → 包级 `Debug bool`（13） |
| `cli.IntFlag` | `int` | `pkg/cli/cmds/server.go` 的 `ServerFlags+9`（201）（`https-listen-port`）→ `Server+40`（66） |
| `cli.StringSliceFlag` | `cli.StringSlice`（urfave 的切片类型，不是 `[]string`） | `pkg/cli/cmds/agent.go` 的 `ExtraKubeletArgs+3`（207） → `Agent.ExtraKubeletArgs`；`Agent+14`（25） 同理，读值时要用 `.Value()`（如 `pkg/cli/server/server.go` 的 `run+55`（116）、`+261`（322）） |
| 无 `Destination` | —— | `pkg/cli/cmds/config.go` 的 `ConfigFlag`（11）~`17)（注释 9~10 明说「这里只是给用户看，真正处理由 configfileargs 在调 urfave 之前完成」）；`pkg/cli/cmds/root.go` 的 `PreferBundledBin`（20）~`23) —— 引导层靠 `findPreferBundledBin`（`cmd/k3s/main.go` 的 `+0`（145））自己读 |

三个必须记住的后果：

1. **单例是进程全局的**，所以 `cmd/server` 里 `server.Run` 与 `agent.Run` 读的是两份不同单例（`ServerConfig`/`AgentConfig`），而 `pkg/cli/server/server.go` 的 `run+540`（601） 又显式 `agentConfig := cmds.AgentConfig` 复制一份再改字段——**直接改 `cmds.AgentConfig` 会污染同一进程后续所有读取**，这是改 server 内嵌 agent 参数时最容易踩的点。
2. **`--help` 里看到的默认值不等于运行时默认值**。有 `Value` 的 flag（如 `pkg/cli/cmds/agent.go` 的 `NewAgentCommand+34`（303））显示即所得；没有 `Value` 的（`DataDirFlag`）显示为空，真实默认由 `datadir.LocalHome` 按 UID 决定（§2.6.2）。
3. **flag 表就是配置文件合法键的全集**。`stripInvalidFlags` 白名单直接遍历 `cmds.ServerFlags`/`cmds.EtcdSnapshotFlags` 的 `f.Names()`（`pkg/configfilearg/parser.go` 的 `stripInvalidFlags+12`（76）~`+17`（81））——加一个新 flag 就自动多一个可用配置键；反之把 flag 从表里摘掉，配置文件里的旧键立刻变成 `Unknown flag ... skipping`（`+31`（95））。

命令树挂载点（哪个 flag 表属于哪个命令）：`NewServerCommand` 的 `Flags: ServerFlags`（`pkg/cli/cmds/server.go` 的 `+5`（679），命令声明 `+1`（675）~`+4`（678））；`NewAgentCommand` 的 `Flags` 内联在函数里（`pkg/cli/cmds/agent.go` 的 `+7`（276）~`+80`（349），首项 `ConfigFlag`（agent.go 第 276 行）、`PreferBundledBin`（agent.go 第 343 行），`DockerFlag`/`VPNAuth`/`DisableAgentLBFlag` 归入「Deprecated/hidden」（344~348)）；App 级只有 `DebugFlag`+`DataDirFlag`（`pkg/cli/cmds/root.go` 的 `NewApp+10`（43）~`+11`（44））。`--debug` 的实际生效点在日志初始化：`pkg/cli/cmds/log.go` 的 `setupLogging+2`（78）~`+3`（79） 读包级 `Debug`。

### 2.8 逐跳调用链（编号对齐 §1.2 的 S1~S8）

| 跳 | 调用点 | 传入 | 返回 / 副作用 |
|---|---|---|---|
| S1a | `cmd/k3s/main.go` 的 `main+1`（35）调 `findDebug` | `os.Args` | true → `main+2`（36） `logrus.SetLevel(DebugLevel)` |
| S1b | `cmd/k3s/main.go` 的 `main+5`（39）调 `findDataDir` | `os.Args` | 得到**未展开的** data-dir 字符串，后续每个闭包都捕获它 |
| S2 | `main+8`（42）调 `runCLIs` | data-dir | `runCLIs+1`（166） 取 `filepath.Base(os.Args[0])`；`runCLIs+2`（167） `slices.Contains(externalCLIActions, progName)`；命中 → `runCLIs+3`（168） 执行 `externalCLI` 后 `runCLIs+6`（171） return true，`main` 直接 return；否则 `runCLIs+8`（173） return false |
| S3a | `main+12`（46）~`main+15`（49） | — | 四个「无子命令名」的内部命令先做成闭包：token / etcd-snapshot / secrets-encrypt / certificate，各自 `internalCLIAction("k3s-<名>", dataDir, os.Args)` |
| S3b | `main+18`（52）~`main+21`（55） | — | `cmds.NewApp()` + `EnableBashCompletion`（`+19`（53））+ `DisableSliceFlagSeparator = true`（`+20`（54））——后者决定 `--node-label=a,b,c` 不被 urfave 先切一刀，配置文件里的逗号值才能完整传下去 |
| S3c | `main+22`（56）~`main+27`（61） | 闭包 | `server`/`agent` 走 `internalCLIAction`，`kubectl`/`crictl`/`ctr`/`check-config` 走 `externalCLIAction`——**同一棵命令树里两类不同的转发动作并存** |
| S3d | `main+28`（62）~`main+55`（89） | 同一个闭包复制 N 份 | `NewTokenCommands`（`+28`（62） 5 份）、`NewEtcdSnapshotCommands`（`+35`（69） 4 份）、`NewSecretsEncryptCommands`（`+41`（75） 7 份）、`NewCertCommands`（`+50`（84） 3 份）、`NewCompletionCommand`（`+55`（89） 2 份）——一个父命令的每个子命令共享同一个 Action |
| S3e | `cmd/k3s/main.go` 的 `main+61`（95） | — | `app.Run(os.Args)`：注意传的是**原始** `os.Args`，`cmd/k3s` 自己**不做配置文件展开**（对比 `cmd/server/main.go` 的 `main+49`（99） 传 `configfilearg.MustParse(os.Args)`） |
| S4 | `internalCLIAction+6`（201） → `stageAndRunCLI+1`（207） → `stageAndRun+1`（212） | `cmd="k3s-server"+programPostfix`、**原始 args** | `extract(dataDir)`（`cmd/k3s/main.go` 的 `extract+0`（259））返回资产目录；失败被 `stageAndRun+3`（214） 包成 `extracting data` |
| S4b | `stageAndRun+7`（218）~`+23`（235） | — | 组装 PATH（cni、bin 在前，aux 按 `findPreferBundledBin` 决定前后） |
| S5 | `cmd/k3s/main.go` 的 `stageAndRun+28`（239） `exec.LookPath(cmd)` → `cmd/k3s/main.go` 的 `stageAndRun+35`（246） `runExec` | cmd + args | Linux 走 `cmd/k3s/main_linux.go` 的 `runExec+1`（15） `syscall.Exec`，进程被替换；Windows 走 `cmd/k3s/main_windows.go` 的 `runExec+3`（15） `exec.Command` + `+5`（17） 转发退出码 |
| S6a | `cmd/server/main.go` 的 `main+1`（51）~`+6`（56） | — | 先把 `os.Args[0]` 临时改成 basename 给 `main+3`（53） `reexec.Init()` 判定「我是不是被 reexec 拉起来的」，判完在 `main+6`（56） 改回去——**改回去是必须的**，否则后续 `proctitle` 与日志里的命令名被截短 |
| S6b | `cmd/server/main.go` 的 `init+1`（33） | — | `reexec.Register` 注册 `k3s-server`/`k3s-agent`/kubectl/crictl/ctr 的自举闭包（containerd 与 kubectl 内部会 reexec 自己） |
| S7 | `cmd/server/main.go` 的 `main+11`（61）~`+12`（62） | — | 第二棵命令树在这里注册，Action 是 `initExecutor(server.Run)` / `initExecutor(agent.Run)`（不再 exec，直接进程内调用）；`main+49`（99） `app.Run(configfilearg.MustParse(os.Args))` —— **配置文件在这一行才被展开** |
| S8 | `pkg/cli/server/server.go` 的 `run+49`（110）/`+97`（158）；`pkg/server/server.go` 的 `ResolveDataDir+1`（47） | `cmds.ServerConfig` | 目录归一并追加 `server` 层，之后交给 03 篇的启动链 |

**为什么 S3e 传原始 args、S7 传展开后的 args**：`internalCLIAction` 捕获的是 `os.Args`，exec 出的 `bin/k3s-server` 会在自己的 `main` 里重新 `MustParse`。配置文件因此被**读两次**：第一次在 `cmd/k3s`（只取 `debug`/`data-dir`/`prefer-bundled-bin` 三个引导键，走 `FindString`），第二次在 `cmd/server`（展开全部键，走 `Parse`）。这条设计保证了「配置文件里的任意 flag」只由真正拥有该 flag 的二进制解释，`cmd/k3s` 不需要知道 server 的全部 flag 表。

**`After` 里的 `etcd-snapshot:1` 是干什么的**（`pkg/configfilearg/defaultparser.go` 的 `DefaultParser+1`（14））：`findStart`（`pkg/configfilearg/parser.go` 的 `findStart+0`（188））用正则 `(.+):(\d+)`（`+7`（195））把 `etcd-snapshot:1` 拆成关键字 `etcd-snapshot` 与「再多吞 1 个参数」（`+14`（202）~`+16`（204）），命中时返回 `args[0:i+skip+1]`（`+29`（217））。于是 `k3s etcd-snapshot save --s3` 的切点是 `[k3s, etcd-snapshot, save]` + 配置文件展开值 + `[--s3]`——**子命令名 `save` 留在前缀里**，urfave 才知道当前命令是 `save`；而 `stripInvalidFlags` 用 `args[1]`（`Parse+15`（53））即 `etcd-snapshot` 去 `ValidFlags` 查白名单。若写成 `After: {"etcd-snapshot"}`，`save` 会被划进 suffix 之前的位置错一格，配置文件值会被插到 `save` 后面，urfave 解析失败。

### 2.9 解包与资产身份：`cmd/k3s` 的隐性契约

| 步骤 | 事实 | 锚点 |
|---|---|---|
| 资产名 | `data.AssetNames()[0]` 取嵌入 FS 的唯一资产；FS 由 `//go:embed embed/*` 生成 | `cmd/k3s/main.go` 的 `getAssetAndDir+1`（252）；`pkg/data/data.go` 的 `//go:embed`（9）~`var embedFS`（10） |
| 目录名 = 资产 hash | 资产文件本身叫 `<sha256>.tar.zst`（`scripts/package-cli` 第 61~63 行算 hash 再 `cp` 到 `build/data/${HASH}.tar.zst`，第 74 行 `cp -av build/data/* pkg/data/embed/`），解包目录取「第一个点之前的部分」 | `cmd/k3s/main.go` 的 `getAssetAndDir+2`（253） |
| 已解包判据 | `os.Stat(<dir>/bin/k3s<postfix>)` 存在即复用；`programPostfix` 决定 Windows 是 `k3s.exe` | `extract+2`（261）~`+4`（264） |
| 跨目录复用 | data-dir 非默认时先探测默认 data-dir 是否已有资产，有则**用默认目录**，避免往用户 home 重复解包 | `extract+10`（269）~`+14`（274） |
| 并发保护 | `flock.Acquire(<dataDir>/data/.lock)` + `defer Release`；拿到锁后再 `Stat` 一次（双检） | `extract+20`（279）~`+24`（284）；`extract+28`（287）~`+29`（289） |
| 原子落位 | 解到 `<dir>-tmp` → `dataverify.Verify(<tmp>/bin)` 校验 sha → 先轮转符号链接再 `os.Rename(tmp, dir)` | `extract+40`（299）~`+44`（303）；`+47`（306）；`+54`（312）~`+67`（325）（注释 310~311、323~324 就是这个设计的理由） |
| PATH 组装 | `<dataDir>/data/cni` 与 `<dir>/bin` 永远在前；`bin/aux`（containerd 等的辅助二进制）按 `prefer-bundled-bin` 决定放在宿主 PATH 前还是后 | `stageAndRun+7`（218）~`+23`（235） |
| CNI 目录策略 | 只克隆「指向 `cni` 多调用本体」的符号链接；用户自己放进 `cni` 目录的真文件**不覆盖** | `extract+72`（331）~`+80`（340）；`+95`（354）~`+111`（371），不覆盖的日志 `Not replacing non-symlink CNI plugin %s with mode %O`（`+104`（362）） |





