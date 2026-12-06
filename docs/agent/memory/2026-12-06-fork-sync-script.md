# 2026-12-06 fork 同步脚本（scripts/sync.sh）

## 结论

- 为 fork `adrian9778/k3s` 写了一个可移植的 `scripts/sync.sh`：把 `main` 严格对齐上游 `k3s-io/k3s`（`reset --hard`），再把工作分支 `adrian` 对齐到最新 `main`、保留其独有提交（`SYNC_MODE=merge` 默认 / `rebase` 可切），完成后停在 `adrian`。
- 上游是 **`k3s-io/k3s`**，不是 `kubernetes/k3s`（目录名 `12_GO/src/github.com/kubernetes/k3s` 有误导性）。依据：GitHub API `repos/adrian9778/k3s` 的 `parent.full_name == k3s-io/k3s`；`git ls-remote git@github.adrian9778:k3s-io/k3s.git` 可读。
- 对齐方式默认 **merge**：工作分支原提交 SHA 不变、历史不重写、普通推送；切 rebase 才强推（`--force-with-lease`）。两种都不丢独有提交，绝不用 squash。
- 脚本 dry-run 已验证零副作用（HEAD / refs / remote 列表 / stash 数 / 当前分支前后一致），且从子目录 `scripts/` 运行可自动定位 git 根。

## 依据（每条都有实测）

| 项 | 值 | 怎么验证的 |
|---|---|---|
| 上游 URL | `git@github.adrian9778:k3s-io/k3s.git` | `git ls-remote --heads git@github.adrian9778:k3s-io/k3s.git` 列出分支；`git ls-remote ... k3s-io/k3s.git refs/heads/main` → `85fd92559c6de1717820da2401e64131f3d6b188` |
| fork 父仓库 | `k3s-io/k3s` | `curl https://api.github.com/repos/adrian9778/k3s` → `parent.full_name == k3s-io/k3s`, `fork == True` |
| 反证 | `kubernetes/k3s` 两个 host 都 `Repository not found` | `git ls-remote --heads git@github.adrian9778:kubernetes/k3s.git` 与 `git@github.com:kubernetes/k3s.git` 均报错 |
| SSH host | `github.adrian9778` → User adrian9778, IdentityFile `~/.ssh/adrian` | `~/.ssh/config`；`ssh -T git@github.adrian9778` → `Hi adrian9778!` |
| fork main 现状 | 等于上游 main | fork `origin/main` == `k3s-io/k3s` main 均 `85fd9255...` |
| 工作分支 | `adrian`（本地/远端均不存在） | `git branch -a` 仅 main；`git ls-remote --heads origin adrian` 无 |
| 模式 | merge（用户拍板） | 询问用户 |

关键实测输出（2026-12-06）：

```
$ git ls-remote --heads git@github.adrian9778:k3s-io/k3s.git
1dd8d5ca...  refs/heads/copilot/check-axios-dependencies
...
$ git ls-remote git@github.adrian9778:k3s-io/k3s.git refs/heads/main
85fd92559c6de1717820da2401e64131f3d6b188  refs/heads/main
```

dry-run 结果（零副作用 PASS）：

```
[sync] (dry-run) git remote add upstream git@github.adrian9778:k3s-io/k3s.git
[sync] (dry-run) git stash push --include-untracked ...
[sync] (dry-run) git fetch --no-tags upstream --prune
[sync] (dry-run) git push --force-with-lease origin main
[sync] (dry-run) git checkout -b adrian
[sync] (dry-run) git push -u origin adrian
[sync] 同步完成, 结束停在 adrian
ZERO-SIDE-EFFECT: PASS
```

## 影响 / 遗留

- 脚本落在 `scripts/sync.sh`（仓库自有脚本惯例目录），未提交（git 提交由用户手动，铁律 #8）。
- 尚未真跑同步：`main` 的 `push --force-with-lease` 与 `adrian` 的 `push` 涉及远端写，按铁律 #8 由用户明确要求后再执行。
- 首次真跑会把 `upstream` remote 加上、`main` 硬重置（当前 fork main 已等于上游，实际不会丢提交）、新建 `adrian` 并对齐。
- 真跑前可 `scripts/sync.sh --dry-run` 复看；要线性历史用 `SYNC_MODE=rebase ./scripts/sync.sh`。
- 若用户后续在别处有同名 `adrian` 工作分支且与本地分叉，脚本会 die 提示先手动处理，不会覆盖。
