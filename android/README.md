# Android 发布产物

当前版本：`0.7.28`（versionCode 43）。

## 两个 App（2026-12-25 起）

舍人 Android 与舍人 DSH Go 是两个独立 App，可以同时安装：

| App | 包名 | 签名 | 更新清单 | APK |
|---|---|---|---|---|
| 舍人 Android | `com.sheren.app` | CN=Sheren | `android/latest.json`（`releases/latest`） | `/download/sheren-native.apk` |
| 舍人 DSH Go | `com.sheren.app.dshgo` | CN=Sheren DSH Go | `dshgo/latest.json`（`releases/download/dshgo-latest`） | `/download/sheren-dshgo.apk` |

DSH Go 的 Release tag 固定用滚动 tag `dshgo-latest`，创建时 `--latest=false`，不要把它设成 Latest（舍人 Android 的更新源是 `releases/latest`）。

## 资产

- `sheren-<version>.apk`：舍人 Android 的 release-signed APK。
- `latest.json`：舍人 Android 的更新清单（同时上传到 Release，并在本目录留一份）。
- `dshgo/latest.json`：舍人 DSH Go 的更新清单；Release 资产 `sheren-dshgo-<version>.apk` + `latest.json`（tag `dshgo-latest`）。

## 清单

```json
{
  "versionCode": 43,
  "versionName": "0.7.28",
  "apkUrl": "https://sheren.0xii.com/download/sheren-native.apk",
  "mirrorUrl": "https://github.com/sheren-ai/releases/releases/download/v0.7.28/sheren-0.7.28.apk",
  "sizeBytes": 35700575,
  "sha256": "9c84cb1e933228421899ac0d1f9cecec1e85cae147f10a829166189047729c92",
  "notes": "更新说明"
}
```

App 读 `releases/latest/download/latest.json`；失败回退 `https://sheren.0xii.com/download/android/latest.json`。

0.7.10 起清单的 `apkUrl` 优先写国内镜像 `https://sheren.0xii.com/download/sheren-native.apk`，`mirrorUrl` 写 GitHub Release 资产作为回退（`UpdateManager` 先下 `apkUrl`，失败再下 `mirrorUrl`）。GitHub 资产在手机网络下会超时，不要再把 `apkUrl` 写成 `release-assets.githubusercontent.com`。

## 发版检查

1. release APK 签名验证通过，`aapt2 dump badging` 的 versionCode/versionName 与清单一致；
2. 计算 APK sizeBytes / sha256 写入清单；
3. 创建 GitHub Release 并上传 APK + latest.json（manifest 的 `apkUrl` 写 sheren 镜像、`mirrorUrl` 写 GitHub 资产）；
4. 更新本目录 `android/latest.json`；
5. 同步 sheren.0xii.com 的 latest.json / APK 作为回退。
