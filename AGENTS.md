# AI 指令 — done-coding-agent-plugins

done-coding 的 AI 编码工具**插件市场目录**（Claude Code 与 Codex 共用）：`.claude-plugin/marketplace.json` + `.agents/plugins/marketplace.json` 两份目录，插件内容来源 = npm 已发布的包（`done-coding` 插件 ← `@done-coding/cli-skills`）。本仓不放 skill 内容。生产级项目，持续迭代。

> 指令文件约定：规则正文只写 `AGENTS.md`；同级 `CLAUDE.md` 只含 `@AGENTS.md`，[MUST NOT] 往 `CLAUDE.md` 写规则。

## 命令

| 命令 | 作用 |
|---|---|
| `dc-harness lists` | 重生成治理清单 |
| `dc-harness check` | 治理闸（退 0 = 通过） |

## 开发流程

领域划分与批次用法见 `docs/governance/DEVELOPMENT.md`；开批次或改治理目录下的文件时读它。

## 硬规则

1. [MUST] 插件内容一律来自已发布的 npm 包，本仓 [MUST NOT] 拷贝或手改 skill；发现插件内容有问题，记在本仓并告诉用户，是否向上游提、提给谁由用户定。
4. [MUST] 两份市场目录（Claude / Codex）的插件条目保持一一对应（同名、同来源）；新增 / 改动时两边同改，并以 `claude plugin validate .` 及两宿主本地安装实测验收。
2. [MUST] 插件内容 [MUST NOT] 含个人 / 业务信息（本机路径、私人目录、账号）——仓库公开。
3. [MUST] 改全局体系（全局指令、skills、settings）不在本仓批次内做；有意见记在本仓并告诉用户，是否提、提到哪由用户定。
