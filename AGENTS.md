# AGENTS.md — Sheren 协作规则

本仓是 Sheren 项目（sheren-ai）四仓之一：`sheren`（App）、`project-manage`（pm）、`releases`、`backend`，四个仓平级放在同一个父目录；以后新增的仓也放那里。

- 每次对话 / 任务开始前：四个仓都先拉取远端并快进（`project-manage/tools/git/pull-all.ps1`）
- 每次对话 / 任务结束后：四个仓有改动就提交并推送，不用等确认（`project-manage/tools/git/commit-all.ps1 -Message "…"`）
- Sheren 项目的所有资源只放这四个仓里（代码、文档、配置、截图、素材、构建产物、部署配置），不散落到仓外其它目录
- 发版仓只放构建产物 / 配置 / 插件包；需求与协作细节以 `project-manage` 仓的 `AGENTS.md` 为准
