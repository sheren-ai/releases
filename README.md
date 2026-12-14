# Sheren releases

安装包发布页，只放构建产物。源码在 `sheren-ai/sheren`。

App 启动时会读本仓库的 `releases/latest` 检查更新。

## 发版

推 `v*` tag 到源码仓库会触发 workflow，构建 APK 并发布到这里。

## 渠道

| 渠道 | 产物 | 状态 |
|---|---|---|
| Android | APK | ✅ 已启用（workflow 自动发；当前为 debug 签名，正式 keystore 后切换） |
| Windows | exe | 预留 |
| 手表 | APK | 预留 |
| iOS | ipa | 预留 |
| 小程序 | — | 预留 |

> 预留渠道先不启用、不发版；哪条要上，就在源码仓 workflow 里加对应构建任务，产物仍发本仓 Release。

## 插件包

plugins/ 放插件包与索引（index.json），由项目管理仓打包后复制过来。格式、版本规则、发布与回滚见 [plugins/README.md](plugins/README.md)。

## 配置

config/app.json 是 App 配置中心读的公开副本（首页 / 我的 / 插件清单），源文件在项目管理仓，改完同步过来即可。
