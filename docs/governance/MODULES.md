# 领域模块目录（MODULES）

> 文档定位：设计视图 · 回答「有哪些领域、各自代码住哪儿」；现状见 `SNAPSHOT.md`。
> 本仓初始化时尚无代码，领域按已定需求的能力边界划分；落点出现后以 git 跟踪文件为准校正本表。

## 领域模块

| 领域 | 落点 | 职责 | 验证命令 | 依赖 |
|---|---|---|---|---|
| `packaging` | `.claude-plugin/marketplace.json`（Claude 市场目录）、`.agents/plugins/marketplace.json`（Codex 市场目录） | 插件条目与来源（npm 已发布包）、两宿主目录一一对应、安装说明与验收 | 无（没有测试文件）；改了市场目录时按硬规则 4 跑 `claude plugin validate .` | 无 |

全量验证：没有测试，全量即 `claude plugin validate .`，1 秒内完成，不连库。

无横向（调度）领域。
