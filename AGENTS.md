# AGENTS.md — Sheren 协作规则

本仓是 Sheren 项目（sheren-ai）的仓之一：`sheren`（App）、`releases`、`backend`，几个仓平级放在同一个父目录；以后新增的仓也放那里。`project-manage`（pm）已废止，本机已删（2026-12-15），远端仓保留但不维护。

- 每次对话 / 任务开始前：所有舍人仓都先拉取远端并快进（`backend/deploy/scripts/pull-all.ps1`）
- 每次对话 / 任务结束后：所有舍人仓有改动就提交并推送，不用等确认（`backend/deploy/scripts/commit-all.ps1 -Message "…"`）
- Sheren 项目的所有资源只放这些仓里（代码、文档、配置、截图、素材、构建产物、部署配置），不散落到仓外其它目录
- 发版仓只放构建产物 / 配置 / 插件包；项目管理数据在 Sheren 共享区，MCP 实际由 backend 的 `sheren-mcp` 处理（AgentOS 后端中转），Sheren Web `/mcp` 仅兼容转发
