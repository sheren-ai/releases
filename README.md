# Sheren releases

安装包发布页，只放构建产物。源码在 `sheren-ai/sheren`。

App 启动时会读本仓库**最新 Release 的 `latest.json` 资产**检查更新（`releases/latest/download/latest.json`）；GitHub 不通时回退 `https://sheren.0xii.com/download/android/latest.json`。

## 发版

当前没有自动构建 workflow（源码仓私有、release 签名 keystore 不进 GitHub）。发版时在本地/服务器构建 release-signed APK，然后：

1. 在本仓创建 Release（tag `v<version>`）；
2. 上传 `sheren-<version>.apk` 和 `latest.json` 两个资产；
3. 把同一份清单写入 `android/latest.json` 并提交；
4. 把 APK / `latest.json` 同步到 `sheren.0xii.com` 的 `/download/` 作为回退（并更新 sheren 仓 `web/public/download/android/latest.json`）。

清单字段：`versionCode` / `versionName` / `apkUrl` / `mirrorUrl` / `sizeBytes` / `sha256` / `notes`。0.7.10 起 `apkUrl` 指向 `sheren.0xii.com` 国内镜像，`mirrorUrl` 指向 GitHub Release APK 资产（先下 `apkUrl`，失败回退 `mirrorUrl`）；`latest.json` 仍由 releases 仓最新 Release 提供。

## 渠道

| 渠道 | 产物 | 状态 |
|---|---|---|
| Android | APK | ✅ 已启用（release-signed APK 手动发；0.7.8 起 App 读本仓最新 Release 的 latest.json；0.7.10 起 APK 优先国内镜像） |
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
