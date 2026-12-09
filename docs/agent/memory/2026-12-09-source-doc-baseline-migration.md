# 2026-12-09 源码文档基准迁移（f1cb0a3728 → 9058477d1c）与校验工具合并回写

## 一句话结论

`docs/sourceReader/` 六篇文档的源码锚点全部从旧基准 `adrian@f1cb0a3728`（2026-12-06/07）迁移到新基准 `adrian@9058477d1c`（2026-12-09，merge: 同步 main 到 adrian，drift 10 commits / 22 files）；最终 `sr_tools.py verify` 全库 **总数 994 | ✗ 0 | ? 0 | ✓ 994**。同时把文档里对已删除旧脚本（`verify_anchors.py` / `verify_diagrams.py` / `decl_probe.py` / `check_lines.py` / `patch_anchors.py`）的全部引用回写成合并后的 `sr_tools.py`，并**纠正了一条实测为假的规范说法**（"verify 不校验围栏块"——实际会校验）。

## 环境

- 仓库 `/Users/vincent/workspace/12_GO/src/github.com/kubernetes/k3s`，分支 `adrian`，HEAD `9058477d1ca155b1f5ea113dab2b08d30e7c6184`。
- 工作区：`docs/sourceReader/` 未跟踪（commit_policy: write-only，不提交，由用户手动提交）。
- 校验工具：`docs/sourceReader/.progress/sr_tools.py`（907 行）+ `go_anchor.py`（89 行）+ `prefixes.txt`（29 项）。

## 操作前状态

- 六篇头部 blockquote 基准仍是 `f1cb0a3728`、日期 2026-12-06/07。
- 92 处全角括号 sigline 断言（`SYM`（N））落在旧行号；另有一批符号偏移随 drift 漂移（`run.go` 顶部 +1、`createProxyAndValidateToken` 内 +6，`setup.go` 顶部 +9）。
- `tasks.json.baseline.head` 旧值、`units.L3-agent`/`units.style` 仍 pending。
- 文档共 45 处引用旧脚本名（00 篇 45 处 + 05 篇 §3.2 命令与证据表 14 处）。
- 00 篇 §2.4/§4.2 断言「verify 不校验围栏块」——**未经实测即沿用旧工具行为**，合并后的工具并非如此。

## 前置条件与确认

- 旧脚本已确认不存在：`ls docs/sourceReader/.progress/` 只有 `sr_tools.py`、`go_anchor.py`、`prefixes.txt`、`tasks.json`、`state.json`、`verify-2026-12-09.txt`。
- 新特性 5 项与 go.mod 版本以 HEAD 真实内容核对（`git log f1cb0a3728..HEAD`、`grep etcd go.mod`）。

## 执行明细（按主题）

1. **锚点迁移**：按 verify 输出的 MIS 明细逐篇重钉（92 处 sigline + 符号偏移批），迁移脚本按 `newN = decl + off` 计算，全部命中零 NO MATCH。过程中修掉的歧义：`run`（run.go vs cli/server/server.go，`00:102`/`00:215` 补 `pkg/agent/run.go` 上下文）、`serveBootstrap`（04 篇调用点误当声明行 → 声明 440 调用 99）、`e.Test`（vendored → 改 `e.Test+14`（212）并说明）、`templateGenerations`→containerd/config.go、`ContainerdConfigTemplateV3`→templates.go。
2. **头部基准与日期**：六篇 `adrian@f1cb0a3728…` → `adrian@9058477d1c…`；`核实日期` 全部 → 2026-12-09。注意：日期替换第一版正则 `(核实日期[：·] )` 要求冒号后有空格，漏掉了 `核实日期：2026-12-07`（无空格）的 5 篇写法，第二版 `[：·]\s?` 才补齐——凡正则批改都要用残留 grep 复核，不能只看替换计数。
3. **etcd 版本**：`go.mod` 现锁 `v3.7.4-k3s1`（旧文档写 `v3.7.1-k3s3`）；本机模块缓存仍是 `v3.6.14-k3s1`，故 etcd 侧「行号」继续标 `[待验证]`、「默认值 1」结论不变（00:252、04:266、04:402）。
4. **sr_tools.py 一处实现修正**：`EXTS` 去掉 `py`（本仓库无被索引的 .py 源文件；`py` 在 EXTS 导致 `ANY_PATH_IN_BT` 把文档里 `sr_tools.py verify` 这类 CLI 用法字样判成文件引用，报 13 条假 `NO SUCH FILE: sr_tools.py`）。去 `py` 后假阳性归零。
5. **围栏校验说法纠错（实测推翻旧说法）**：用三个最小用例实测 `sr_tools.py verify`：
   - ``` 围栏内写合法形状（`` `pkg/agent/run.go` · `run+0` ``、`pkg/agent/run.go:56`）→ **计数、判绿**；
   - mermaid 节点标签 `A["pkg/agent/run.go run+114 ..."]` → 不匹配任何正则、计数 0；
   - 双反引号包起的 `` `sym+N` `` 示例 → 照样计数（旧说法「一对反引号内的范围不被匹配」只对 `run+58~+63` 这种带 `~+M` 尾巴的形状成立）。
   结论：新工具**没有围栏状态机**，「在不在围栏里」不影响校验，「写成哪种形状」才影响。据此重写 00 篇 §2.4 开头、§4.2 全节、§2.3 对照围栏引言、§2.4 落点条目，及 05 篇 §3.2 命令示例（`decl_probe.py` → `sr_tools.py offset`；`check_lines.py` → `sed -n` 按行读）。
6. **00 篇 §6 规则来源表整体重写**：13 行「规则 → 旧脚本行号」全部换成 `sr_tools.py` 真实行号（正则 79/84/88/93/107；`PROD_EXCL_DIR` 113；`go_paths` 118；`narrow_by_prefix` 156；`PREFIX_DIR` 153；`body_end` 232；`in_body` 336；`cmd_offset` 343；`verify_doc` 368；`cmd_verify` 635（`return 0` 673，无退出码）；`cmd_locate` 677；`cmd_convert` 704；`cmd_selftest` 849；main `sys.exit` 904；声明形状 = `go_anchor.py` 17~19 + `sr_tools.py` 30/33/35（`_BLOCK_RE`/`_MEMBER_RE`/`_SH_FUNC_RE`，装配 `build2` 37）。旧脚本曾有、合并后没有机器判据的条目（§2.3c 落点品质、§2.3f 索引表对位、§2.4 围栏 owner/memo/PUNCT 约定）明确标「**无机器判据**」，不冒充被校验。
7. **05 篇 §2.2 实现地图补两行**：`pkg/agent/loadbalancer/`（`New`、`Policy`、`getDialOrder`）与 `pkg/agent/proxy/apiproxy.go`（`NewSupervisorProxy`、`SetAPIServerLBPolicy` 170、`setSupervisorPort` 117）；策略合法性校验锚点为 ``pkg/agent/run.go` · `createProxyAndValidateToken+14`（339）``（曾误写 `run+62`（108），被 nearest_path 消歧到 servers.go 判 MISS，已改）。
8. **状态文件**：`tasks.json.baseline.head`→9058477d1c、`verified_on`→2026-12-09；`units.style`、`units.L3-agent`→completed；`state.json.baseline.verified_on`→2026-12-09、`cross_doc_checks` 刷新；00 篇 1.2 篇目清单表 00/05 状态→completed。

## 执行命令原文（可复核核心）

```bash
python3 docs/sourceReader/.progress/sr_tools.py verify docs/sourceReader/0*.md
python3 docs/sourceReader/.progress/sr_tools.py offset pkg/agent/run.go run
python3 docs/sourceReader/.progress/sr_tools.py locate SetAPIServerLBPolicy SetPolicy getDialOrder
python3 docs/sourceReader/.progress/sr_tools.py selftest   # 0 failure(s)
git log --oneline f1cb0a3728..HEAD                          # 10 个 drift commit
git diff --name-only f1cb0a3728..HEAD                       # 22 个文件
```

## 终态

- verify 全库：**总数 994 | ✗ 0 | ? 0 | · 0 | ✓ 994**（六篇，基准 9058477d1c）。
- 旧脚本名残留仅 1 处：00 篇 §6 引言「旧的 … 已全部删除并合并进它」——有意保留的迁移说明。
- 六篇头部基准/日期一致：`adrian@9058477d1c…`，核实日期 2026-12-09。

## 本次独有发现

1. **文档里「工具不校验 X」的说法必须对新工具重新实测**——合并后行为会变（围栏例子即证）；沿用旧结论写规范 = 假规范。
2. `EXTS` 含 `py` 会把文档里的 CLI 用法字样误判成文件引用（假 `NO SUCH FILE`），仓库无被索引 .py 时应去掉。
3. nearest_path 消歧依赖行内路径出现顺序：一行里同时出现 `servers.go` 与 `run.go` 的符号时，裸 `run+62` 会被绑到离它最近的路径上——跨文件锚必须自带完整 `` `pkg/…` · `sym` `` 前缀。
4. subagent 改写大文档会在上下文耗尽处中断并留下半成品（本次 00 篇 §6 未写完、dev note 未建），主代理必须以「旧名残留计数 + verify 计数」双指标验收，不能信「已交接」。

## 幂等性

- 全部改动为文本定点替换，重跑无累积效应；日期/基准替换幂等（已是新值则零命中）。
- `EXTS` 改动是单行常量，重放等价。

## 可复用复核语句

```bash
cd /Users/vincent/workspace/12_GO/src/github.com/kubernetes/k3s
grep -n "f1cb0a3728\|2026-12-0[67]" docs/sourceReader/0*.md        # 应为空
grep -n "decl_probe\|check_lines" docs/sourceReader/0[1-5]*.md     # 应为空
python3 docs/sourceReader/.progress/sr_tools.py verify docs/sourceReader/0*.md 2>/dev/null | grep 汇总
# 期望：总数 994 | ✗ 0 | ? 0 | · 0 | ✓ 994
```

## 遗留与后续

- `README.md`（总索引篇目，tasks.json 的 `nav` 单元）仍是 pending——六篇里唯一未写的篇目；学习路径图尚未产出。
- L4 专题篇目（06~13 + implicit 四类）全部 pending，属 source-doc-4layer 的后续深度阶段。
- etcd fork 侧行号仍 `[待验证]`（缓存 v3.6.14-k3s1 ≠ go.mod v3.7.4-k3s1）；要钉死需 `go mod download` 后对新缓存重跑 offset。
- 本次未做生产实测（05 篇 §3.3 已声明）；install/运行侧结论仍是代码级核对。
- 本仓库的 `sr_tools.py` 已于同日**收编为 skill 附属资产**（真源 `~/.dsh/skills/source-doc-refresh/assets/`，五镜像 + `202 BAK/skills/01-工程流程与文档/source-doc-refresh.assets/` 已同步，登记见该 INDEX 第四十四轮）——本仓库 `.progress/` 里的是部署副本，收尾删除安全；后续修 bug 改 assets 真源再回部署，勿只改这里。
