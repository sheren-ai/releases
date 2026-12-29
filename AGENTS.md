# AGENTS.md — Sheren 协作规则

本仓是 Sheren 项目（sheren-ai）的仓之一：`sheren`（App）、`releases`、`backend`，几个仓平级放在同一个父目录；以后新增的仓也放那里。`project-manage`（pm）已废止，本机已删（2026-12-15），远端仓保留但不维护。

- 每次对话 / 任务开始前：所有舍人仓都先拉取远端并快进（`backend/deploy/scripts/pull-all.ps1`）
- 每次对话 / 任务结束后：所有舍人仓有改动就提交并推送，不用等确认（`backend/deploy/scripts/commit-all.ps1 -Message "…"`）
- **舍人经验统一回写 sheren-skills（2026-12-29 用户要求）**：凡是关于舍人的经验 / 踩坑 / 操作流程，写进 `../sheren-skills` 对应 skill 的 `SKILL.md` / `references/`，不要只留在个人 notes 或对话；改完 commit + push。
- **Git 死规矩（2026-12-27 用户要求，硬性）**：每一次改动代码都要按「改动前先拉 → 改 → 改完再拉一遍 → 再提交并推送」执行，不是每个对话只拉一次；不用等确认。详见主仓 `AGENTS.md`。
- Sheren 项目的所有资源只放这些仓里（代码、文档、配置、截图、素材、构建产物、部署配置），不散落到仓外其它目录
- 发版仓只放构建产物 / 配置 / 插件包；项目管理数据在 Sheren 共享区；MCP 唯一实现在 Sheren Web `/mcp`（AgentOS 作为 MCP 客户端；backend 不再有 sheren-mcp）
- **APK 发版（2026-12-27 用户明确要求，硬性）**：APK 构建用 GitHub 的构建（GitHub Actions），打包后的 APK **只放 GitHub Release**（本仓对应 tag）；**禁止**再上传 / 同步 / 镜像 APK 到 sheren.0xii.com 或 shawn 服务器任何目录。下载 / 更新也以 GitHub 为准，**不要因为手机网络慢 / 下载失败就加回 sheren.0xii.com 镜像或回退**（用户「没事儿，这个直接用就好」）。与旧 README / 历史发布记录冲突时以本条为准（详见主仓 `AGENTS.md` 的「舍人 APK 发版」节）。
- **本期本机打包后上传 GitHub（2026-12-28 用户要求，硬性，仅本机 TXZ）**：本期 backend、web、APP、小程序都在本机（TXZ，Windows，`D:\tianxuezhi`）打包，完成后上传 GitHub；不用 GitHub Actions 等云端构建打包。只限本机 TXZ，其他机子不受影响（仍按原规则）；只上传 GitHub，不上传服务器。与上条 APK 的 GitHub Actions 规则冲突时，本期本机以本条为准（原话「不要用 GitHub」按「不要用 GitHub 的构建」理解）。
- **本机自动部署（2026-12-28 用户要求，硬性，仅本机 TXZ；2026-12-29 改为 Harness 自动化）**：Harness（DSH）自动化任务「Sheren 本机自动打包部署」每 30 分钟触发 `watch.py`；app 用 `app-v<version>`（对应 `sheren-dshgo-<version>.apk`）；本机 Docker 构建后直接上传 GitHub Release `dshgo-latest`，不经过服务器。本机只打包 backend / web / app / 搭子；**小程序和 iOS 不打包**。Windows 计划任务已删除。其他机子不受影响。
- **上线后回写 Sheren（2026-12-28 用户要求，硬性）**：每次上线成功后用 Sheren MCP 回写共享区「任务库」+ 当日「线上更新历史」页（同日页复用追加，写清用户价值 / 交互 / 键盘 / 数据范围 / 测试证据 / 发布回滚 / 任务回写），并回写部署台账；详见主仓 `AGENTS.md`「上线后回写 Sheren」节。
- **原型优先 · 原型与开发 1:1（2026-12-23 用户要求；2026-12-24 再次强调）**：Sheren 前端 / 后台严格按原型（sheren 仓 `web/public/prototype/`，`/prototype` 与 `/prototype/admin`）；**原型 ↔ 开发必须 1:1 联动**——逐屏、逐组件、逐文案、逐交互、逐状态一致；改原型要同步改开发，改开发也要同步复刻原型，不允许只改一边；原型 mock 数据必须齐全，不能因缺数据导致页面进不去 / 看不了。详见 `external/sheren/AGENTS.md` 的「原型优先」节
