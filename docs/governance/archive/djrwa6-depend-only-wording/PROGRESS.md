---
id: djrwa6
title: 规则与现行文档只认依赖：不再要求会话去别的仓提 issue
modules: [packaging]
created: 2026-11-29
source: 用户 2026-11-29 定：各仓只认依赖，不感知本机其他仓；历史记录不处理，现行内容要处理
after: ""
---

# 规则与现行文档只认依赖：不再要求会话去别的仓提 issue

本仓最要紧的是两条规则：它们要求会话「回所属包的仓库提 issue」。用户 2026-11-29 定：给别的仓提 issue 必须由用户明确要求并指名目标仓，会话不得自行决定。

## 目标及为什么

本仓的现行内容只认依赖：可以写包名、版本、公开地址；不点名本机上的其他仓，不引用只存在于本机的决定编号或文档，不写本机目录路径。

为什么：用户 2026-11-29 定，各仓只认依赖，不需要知道本机还有哪些仓。现行文档会被以后的会话读到并照着做，所以要清；历史记录只是记当时的事，不清。

## 判定口径

算问题的：

- 点名本机其他仓的目录名（`done-coding-*`、`done-creating-*`、`business-*`），或用「总协调」「blueprint」及其决定编号、端口段表作依据。
- 本机路径：`~/Documents/code/…`、`../<别的仓>` 这类写法，包括代码里的缺省值。
- 规则里要求本仓会话去别的仓做事（提 issue、改文件、要回执）。

不算问题的：

- 写进本仓依赖清单的包名与版本。
- 公开可访问的地址（公开的代码仓、站点、包页）。
- 本身就是查这类泄漏的检查代码里出现的匹配串。

拿不准的：留着，在本单「进度」里列出来并写一句理由，由用户定。

## 不处理

- `docs/governance/archive/`、`docs/governance/dropped/` 与对应的两份清单：历史记录。
- 更新日志（`CHANGELOG.md`）：已发布的历史。

## 做法口径

- 现行文档里的点名：能改成「需要什么能力 / 依赖哪个包哪个版本」就改；整篇靠别的仓的事才成立、要大改才能用的，按本仓规则走出口或删除，不逐句修。
- 需求池条目（`backlog/`）不能直接删：正文里的来源改写成需求本身（在什么情况下需要什么），整条已不成立的移 `dropped/` 并写理由。
- 代码里缺省的本机路径：改成只认环境变量或参数，没给时报错并说明要给什么；不换成另一个写死的路径。
- 只做这一件事。清理中发现的其他问题记进本单「进度」，不顺手改。

## 验收

- 下面的命令在排除「不处理」的目录后，剩下的每一处命中都在本单「进度」里有一句理由：

  ```bash
  git grep -InE 'blueprint|总协调|Documents/code|\.\./done-(coding|creating)-|done-creating-[a-z]|business-[a-z]+-(studio|steward|patrol)|done-coding-(cli|forge|request|schema|x|config-ui|showcase|template-hub)'
  ```

- `claude plugin validate .` 通过（本批不改市场目录，这一项只是确认没被碰坏）。
- 本仓规则要求的治理检查与所涉部分自身的检查通过；跑了哪些、没跑哪些及原因写进「进度」。

## 边界

- 不 push、不发版，每次由用户单独确认。
- 只改本仓。本批不改 `.claude-plugin/` 与 `.agents/plugins/`。
- 不升级任何依赖的版本。

## 任务

| 项 | 状态 | 交付 sha |
| --- | --- | --- |
| 仓根 `AGENTS.md` 硬规则第 1 条、`docs/governance/AGENTS.md`「本仓专属」第 1 条：改为「插件内容来自已发布的包，本仓不手改；发现问题记在本仓并告诉用户，是否向上游提、提给谁由用户定」 | 已做 | 0937b1a |
| 现行文档：`docs/TECH_SNAPSHOT.md`、`docs/governance/SNAPSHOT.md` 里把来源写成仓名的地方，改成写包名与版本 | 已做 | 0937b1a |
| 刷新所涉快照；归档本批并过治理检查 | 已做 | 快照随 0937b1a；归档为本单所在的归档提交 |

## 进度

- 2026-11-29：立单。下面「已核对到的位置」是立单时用上面那条命令扫出来的，只是起点，不保证全；开工时请重扫。

### 已核对到的位置

- 规则：`AGENTS.md` 约第 38 行、`docs/governance/AGENTS.md`「本仓专属」。
- 现行文档：`docs/TECH_SNAPSHOT.md` 约第 19 行、`docs/governance/SNAPSHOT.md` 约第 17 行。

立单时判为不算问题的：`.claude-plugin/marketplace.json` 里的 `homepage` 是公开地址。

### 2026-11-29 实施

开工重扫（排除 `archive/`、`dropped/`、`ARCHIVE-DONE.md`、`DROPPED.md`；本仓无 `CHANGELOG.md`），命中与立单一致。另用 `提 issue|~/|本机|/Users/|\.\./` 补扫了一遍，多找出几处正则漏掉的。

改了的：

- `AGENTS.md` 硬规则 1：去掉「回所属包的仓库（如 done-coding-cli）提 issue」，改为发现问题记在本仓并告诉用户，是否提、提给谁由用户定。
- `AGENTS.md` 硬规则 3：原文「向其（`~/.dotfiles`）issue 收件箱提」，也是要求会话去别处提 issue，并且写了本机路径。按同一口径改为记在本仓、告诉用户、由用户定，不再写路径。
- `docs/governance/AGENTS.md`「本仓专属」第 1 条按任务表改写。原文里的 `skills/` 目录早已不存在（同步方案已移 `dropped/0fmk8c`），这次一起改掉。第 2 条原文是「按全局规则另走 `~/.claude` 的 specs + Gate」，带本机路径，还要求会话去别处做事，改为记在本仓并告诉用户。
- `docs/TECH_SNAPSHOT.md` 第 19 行：「done-coding-cli 已改为…下一次发版后生效」改为包名加版本。2026-11-29 用 `npm pack @done-coding/cli-skills@0.10.1` 核对过，`latest` 0.10.1 已经带 `.claude-plugin/plugin.json` 和 `.codex-plugin/plugin.json`（版本 0.10.1）。两个宿主装 0.10.1 后的实际效果没有重测，快照里写明了。
- `docs/governance/SNAPSHOT.md`「外部依赖」：改为 npm 包 `@done-coding/cli-skills`（取 `latest`，当日是 0.10.1），不再写仓名，也不再写「回 done-coding-cli」。
- `docs/BUSINESS_SNAPSHOT.md` 第 18、22 行：原来点名了本机的 dotfiles 仓，改为泛指「其他使用方」或「目前不经本市场分发」。

剩下的命中及理由：

- `.claude-plugin/marketplace.json:10` 的 `homepage`：公开的 GitHub 地址，不算问题，本批也不碰市场目录。
- 本单 `PROGRESS.md` 里的判定口径和验收命令：这是检查规则本身的匹配串，不算问题，归档后落在排除目录里。
- `README.md:33` 的 `~/.claude/skills`、`~/.agents/skills`：这是两个宿主写给所有用户的通用 skill 安装目录，不是个人路径，不算问题。

拿不准的（后已补做，见下面「2026-11-29 补做」）：

- `docs/governance/backlog/hd8ue4-migrate-workspace-search.md` 和 `docs/governance/MODULES.md` 的 `method` 行：整条需求就是把本机全局 `~/.claude/` 下的两个 skill 搬进本仓 `skills/`，正文里有 `~/.claude/` 路径。它还和硬规则 1「本仓不拷贝 skill」以及仓根「本仓不放 skill 内容」冲突。三条快照早就写着「待用户裁决」。照做法口径，这类条目要么改写、要么移 `dropped/`，选哪个会决定结果，所以不由本批定。

清理时看到的其他问题，只记下，没改：

- `@done-coding/cli-skills` 0.10.1 里有 5 个 skill，比之前多了 `done-coding-catalog`。`README.md` 第 7 行、`docs/BUSINESS_SNAPSHOT.md` 第 13 行、`docs/TECH_SNAPSHOT.md` 第 20 行还写着 4 个。要更新得先在两个宿主上重新实测安装，不属于本批。
- 包里 0.10.1 的 Claude `plugin.json` 已经自带版本号。TECH_SNAPSHOT 里「`claude plugin list` 显示 `Version: unknown`」是 0.3.0 时测的，同样等重测后再改。

检查：

- `claude plugin validate .`：退 0（Validation passed）。
- `dc-harness check`：退 0（元闸 / 并行闸 / 收口形态 / 清单都过）。归属闸、引用闸、缺口表闸三项提示「未启用」：本仓 MODULES 没有 paths 列，SNAPSHOT 也没有缺口表，这不是本批引起的。
- 两个宿主的本地安装实测没跑：本批没改市场目录和插件来源，跟安装行为无关。
- 收口：没有未完成条目需要退回 `backlog/`。快照已随 0937b1a 刷新。批次目录已 `git mv` 进 `archive/`，之后跑了 `dc-harness lists`，再跑一次 `dc-harness check` 和 `claude plugin validate .`，结果都写在归档提交的说明里。按用户要求不 push、不发版。

### 2026-11-29 补做

用户追问为什么要二次确认。复核下来，单子本身并不缺什么：「做法口径」已经规定，需求池里整条不成立的条目移 `dropped/` 并写理由；而 `hd8ue4` 与硬规则 1 的冲突是能推出来的，不算真歧义。之前把它列成「拿不准、由用户定」是判断偏保守，现补做：

- `hd8ue4` 移进 `dropped/`，写明 `dropped:` 理由与 `dropped_at`。
- `method` 领域只为这一条存在，它的落点（本仓 `skills/`）本身也违反硬规则 1，所以从 `MODULES.md`、仓根 `AGENTS.md` 的领域说明、`docs/governance/SNAPSHOT.md` 一并去掉。
- `docs/BUSINESS_SNAPSHOT.md` 的「待定」保留真正要用户裁决的那个问题：方法类 skill 要不要分发。补一句：若分发，须先发成 npm 包。
- 检查：`dc-harness lists` 已重生成 BACKLOG、DROPPED；`dc-harness check` 退 0；`claude plugin validate .` 退 0。重扫后，排除目录以外只剩 `homepage` 公开地址一处命中。
- 「其他问题」里的 skill 数量和 `Version: unknown` 两条，已按用户要求另行处理：在隔离的 `CLAUDE_CONFIG_DIR` / `CODEX_HOME` 中装了 0.10.1（Claude Code 2.1.332、Codex 0.167.1），两宿主都显示版本 `0.10.1`，插件缓存里各有 5 个 skill。据此更新了 `README.md`、`docs/BUSINESS_SNAPSHOT.md`、`docs/TECH_SNAPSHOT.md`。没有跑 `codex exec` 让模型列出 skill。
