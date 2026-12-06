# 2026-12-06 扩充 .gitignore（fork 本地条目）

## 结论

- 在现有 `.gitignore` 第 40 行（`.DS_Store`）之后追加一个「fork 本地工具与开发产物」段，共 7 条：`.codegraph/`、`*.test`、`coverage.out`、`*.cover`、`coverage.html`、`*.pem`、`*.key`。
- **上游 40 行逐字节保留**：`diff <(git show HEAD:.gitignore) <(head -40 .gitignore)` 无输出。
- `.codegraph/` 现已在根级被忽略（`git check-ignore -v` 命中 `.gitignore:43`），`git status` 不再出现 `?? .codegraph/`。
- `scripts/sync.sh`、`docs/agent/memory/*` **不忽略**，属交付物，由用户手动 `git add`（铁律 #8，我不提交）。

## 依据（每条都有实测）

| 项 | 结果 | 命令 |
|---|---|---|
| 上游行是否被改 | 完全一致 | `diff <(git show HEAD:.gitignore) <(head -40 .gitignore)` → 空 |
| 是否误伤已跟踪文件 | 0 个 | `git ls-files -z \| xargs -0 -n1 git check-ignore --stdin \| wc -l` → 0 |
| 新条目是否命中已跟踪文件 | 全部 0 | 对 `*.test`/`coverage.out`/`*.cover`/`coverage.html`/`*.pem`/`*.key`/`/vendor/` 逐个 `git ls-files \| grep` → 均 0 |
| `.codegraph/` 忽略来源 | 根级第 43 行 | `git check-ignore -v .codegraph .codegraph/somefile` → 均命中 `.gitignore:43:.codegraph/` |
| 候选产物是否真存在 | `.codegraph/` 存在；无 `vendor/` | `ls -d vendor` → 不存在，故**未**加 `/vendor/`（否则会遮蔽将来合法的 vendor 目录） |

**关键发现**：`.codegraph/` 在被根级忽略**之前**已经自带一份 `.codegraph/.gitignore`（内容为 `*` + `!.gitignore`），即 CodeGraph 的设计是「忽略整个目录但保留其自身的 ignore 文件以便提交」。改用根级 `.codegraph/` 后，这个嵌套的 `.gitignore` 也一起被忽略了（`git status` 不再显示 `?? .codegraph/.gitignore`）。对本 fork 无副作用——`.codegraph/` 仍是纯本地缓存；但若以后想让别的克隆也自动忽略该目录，需 `git add -f .codegraph/.gitignore` 把嵌套 ignore 文件提交进去。

**为何不写 `.codegraph/` 加 `!.codegraph/.gitignore` 的例外**：git 规定「父目录被排除后，无法用负向规则重新包含其中文件」，`.codegraph/`（带尾斜杠）会屏蔽该例外。要保留例外必须写成 `.codegraph/*` + `!.codegraph/.gitignore`，但本项目无需把嵌套文件提交，故取最简形式。

## 影响 / 遗留

- 改动未提交（铁律 #8）：当前 `git status` 为 ` M .gitignore` + `?? docs/agent/` + `?? scripts/sync.sh`。
- **漂移风险**：本段是 fork 自有条目，`scripts/sync.sh` 对 `main` 执行 `reset --hard upstream/main` 会清掉这一段。该段只在 `adrian`（工作分支）上有意义；若要在 main 上长期保留，须把它连同提交一起留在 fork 的 main 上——但那样会让 fork main 永久偏离上游，与同步脚本「main 严格等于上游」的设计冲突。**当前状态 = 未决，等用户决定这段留在哪条分支。**
- 未在 `.gitignore` 内写实现理由（铁律 #2），仅留一行段标记作分界提示。
