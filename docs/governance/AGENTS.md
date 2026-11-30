# 治理文件维护规则

> 只在改本目录下的文件时适用。

- 需求条目：`backlog/<6位base36>-<slug>.md`，frontmatter 有 `id`、`title`、`modules`、`created`、`parent`；`modules` 取自 `MODULES.md` 的领域名。
- 批次：`schedule/<6位base36>-<slug>/`，里面是 `PROGRESS.md` 和条目文件；`PROGRESS.md` 的 frontmatter 有 `id`、`title`、`modules`、`created`、`source`、`after`。
- 判不做的条目 `git mv` 到 `dropped/`，写上 `dropped: <理由>` 和 `dropped_at: <日期>`；做完的条目删除；做完的批次整目录 `git mv` 到 `archive/`，只留 `PROGRESS.md`。
- `BACKLOG.md`、`SCHEDULE.md`、`ARCHIVE-DONE.md`、`DROPPED.md`、`ISSUE.md` 是生成的清单，[MUST NOT] 手改。改了条目或批次后，同一次提交里运行 `dc-harness lists --dir <本目录>` 重新生成，并运行 `dc-harness check --dir <本目录>`。
- 快照只写当前事实，覆盖更新，不留历史。

## 本仓约定

- 触及 `.claude-plugin/` 的批次，在 `PROGRESS.md` 写明由本批独占。
- 插件清单落地后，批次收尾另加一项：`claude plugin validate .` 退出码为 0。
- `issue/` 条目只要 `id`、`title`、`created`、`from`，`modules` 由分诊方补。分诊由用户触发：读全部正文、实测定位根因，当轮 `git mv` 到 `schedule/`、`backlog/` 或 `dropped/` 并重新生成清单；[MUST NOT] 建回执或通知。
- 插件内容来自已发布的包，本仓 [MUST NOT] 手改；发现问题记在本仓并告诉用户，是否向上游提、提给谁由用户定。
- 改全局体系（如移除全局已装的同名 skill）不在本仓批次内做；记在本仓并告诉用户，由用户定。
