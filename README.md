# Sheren releases

安装包发布页，只放构建产物。源码在 `sheren-ai/sheren`。

> **2026-12-27 用户硬性新规**：APK 构建用 GitHub 的构建（GitHub Actions）；打包后的 APK 只放 GitHub Release，**禁止**再上传 / 同步 / 镜像 APK 到 sheren.0xii.com 或 shawn 服务器。下面旧的服务器同步步骤全部作废。

App 启动时会读本仓库 Release 里的 `latest.json` 资产检查更新；APK 只从 GitHub Release 下载，不再回退 `sheren.0xii.com`。

**两个独立 App，两条更新通道**：

| App | 包名 | 更新清单 | APK |
|---|---|---|---|
| 舍人 Android | `com.sheren.app` | `releases/latest/download/latest.json` | GitHub Release 资产 `sheren-<version>.apk` |
| 舍人 DSH Go | `com.sheren.app.dshgo` | `releases/download/dshgo-latest/latest.json` | GitHub Release 资产 `sheren-dshgo-<version>.apk` |

两个 App 的包名、签名证书、更新清单、APK 链接都不同，可以同时安装、各自更新。

## 发版

1. 由 **GitHub Actions** 构建 release-signed APK，不再在本机或服务器手动构建；
2. 在 GitHub Release 上传 APK + `latest.json`（舍人 Android 用 `v<version>`；舍人 DSH Go 用固定滚动 tag `dshgo-latest`，创建时 `--latest=false`，不能顶掉舍人 Android 的 `releases/latest`）；
3. 把同一份清单写入 `android/latest.json` / `dshgo/latest.json` 并提交；
4. **禁止**再同步 APK / `latest.json` 到 `sheren.0xii.com` 或 shawn 服务器任何目录。

清单字段：`versionCode` / `versionName` / `apkUrl` / `mirrorUrl` / `sizeBytes` / `sha256` / `notes`。`apkUrl` / `mirrorUrl` 只指向 GitHub Release 资产；旧的 `sheren.0xii.com` 国内镜像写法作废。

### 舍人 DSH Go（独立 App，2026-12-25 起）

1. 源码 flavor `dshgo`，包名 `com.sheren.app.dshgo`，独立签名证书（CN=Sheren DSH Go）；
2. Release 用**固定滚动 tag `dshgo-latest`**；资产 `sheren-dshgo-<version>.apk` + `latest.json`；
3. 同一份清单写入 `dshgo/latest.json` 并提交；
4. **不往 sheren.0xii.com / shawn 服务器同步任何 APK / 清单。**

## 渠道

| 渠道 | 产物 | 状态 |
|---|---|---|
| Android | APK | ✅ 已启用（2026-12-27 新规：GitHub Actions 构建 + 只发 GitHub Release；旧本机构建 / 国内镜像待迁移） |
| 舍人 DSH Go | APK | ✅ 已启用（独立包名 `com.sheren.app.dshgo`，独立签名；tag `dshgo-latest`；不占 Latest；2026-12-27 新规同上） |
| Windows | exe | 预留 |
| 手表 | APK | 预留 |
| iOS | ipa | 预留 |
| 小程序 | — | 预留 |

> 预留渠道先不启用、不发版；哪条要上，就在源码仓 workflow 里加对应构建任务，产物仍发本仓 Release。

Android 产物约定见 [android/README.md](android/README.md)。

## 插件包

plugins/ 放插件包与索引（index.json），由项目管理仓打包后复制过来。格式、版本规则、发布与回滚见 [plugins/README.md](plugins/README.md)。

## 配置

config/app.json 是 App 配置中心读的公开副本（首页 / 我的 / 插件清单），源文件在项目管理仓，改完同步过来即可。
