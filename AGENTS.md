# AGENTS.md — Sheren 协作规则

本仓是 Sheren 项目（sheren-ai）的仓之一：`sheren`（App）、`releases`、`backend`，几个仓平级放在同一个父目录；以后新增的仓也放那里。`project-manage`（pm）已废止，本机已删（2026-12-15），远端仓保留但不维护。

- 每次对话 / 任务开始前：所有舍人仓都先拉取远端并快进（`backend/deploy/scripts/pull-all.ps1`）
- 每次对话 / 任务结束后：所有舍人仓有改动就提交并推送，不用等确认（`backend/deploy/scripts/commit-all.ps1 -Message "…"`）
- Sheren 项目的所有资源只放这些仓里（代码、文档、配置、截图、素材、构建产物、部署配置），不散落到仓外其它目录
- 发版仓只放构建产物 / 配置 / 插件包；项目管理数据在 Sheren 共享区；MCP 唯一实现在 Sheren Web `/mcp`（AgentOS 作为 MCP 客户端；backend 不再有 sheren-mcp）
- **原型优先 · 原型与开发 1:1（2026-12-23 用户要求；2026-12-24 再次强调）**：Sheren 前端 / 后台严格按原型（sheren 仓 `web/public/prototype/`，`/prototype` 与 `/prototype/admin`）；**原型 ↔ 开发必须 1:1 联动**——逐屏、逐组件、逐文案、逐交互、逐状态一致；改原型要同步改开发，改开发也要同步复刻原型，不允许只改一边；原型 mock 数据必须齐全，不能因缺数据导致页面进不去 / 看不了。详见 `external/sheren/AGENTS.md` 的「原型优先」节
