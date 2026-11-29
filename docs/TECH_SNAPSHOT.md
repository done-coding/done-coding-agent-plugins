# TECH_SNAPSHOT — done-coding-agent-plugins

> 文档定位：快照型 · 覆盖更新、只写当前状态。

## 结构

```
.claude-plugin/marketplace.json     Claude Code 市场目录（name: done-coding）
.agents/plugins/marketplace.json    Codex 市场目录（name: done-coding）
```

无代码、无依赖、无构建，不发布 npm。两份目录的插件条目一一对应：插件 `done-coding`，`source = { "source": "npm", "package": "@done-coding/cli-skills" }`，不钉版本（取 `latest`）。

展示字段对齐 superpowers：Claude 条目 `category: development`；Codex 目录带 `interface.displayName`，条目带 `category: Developer Tools` 与 `policy`（`installation: AVAILABLE` / `authentication: ON_INSTALL`，取值以 Codex 0.162.1 程序内枚举为准）。版本号不写在市场条目里，由包内清单提供。

## 关键事实（2026-11-29 实测：Claude Code 2.1.332、Codex 0.167.1，`@done-coding/cli-skills` 0.10.1）

- 两宿主均支持 npm 插件来源：安装时拉取 npm 包、不执行 install 脚本（此点为 2026-10-23 所测，本次未复核），插件根下 `skills/` 即 skill。
- 包内插件清单：0.10.1 随包带 `.claude-plugin/plugin.json`、`.codex-plugin/plugin.json`（版本随 package.json）；`claude plugin list` 与 `codex plugin list` 均显示 `0.10.1`。
- 两宿主隔离安装后插件缓存均含 5 个 skill：`create-done-coding`、`cli-generator`、`module-generate`、`cli-harness`、`done-coding-catalog`。未用 `codex exec` 让模型列出 skill（本机 Codex 模型可用性受限）。
- 插件名 `done-coding` 即 skill 命名空间前缀；市场名 `done-coding`，安装 id `done-coding@done-coding`。

## 验收方式

`claude plugin validate .`；以本地目录作市场，在临时 `CLAUDE_CONFIG_DIR` / `CODEX_HOME` 中 marketplace add + 安装，Codex 用 `codex exec` 列出 `done-coding:` 前缀 skill。
