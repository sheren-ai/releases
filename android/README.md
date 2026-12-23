# Android 发布产物

当前版本：`0.7.15`（versionCode 30）。

## 资产

- `sheren-<version>.apk`：release-signed APK。
- `latest.json`：App 的更新清单（同时上传到 Release，并在本目录留一份）。

## 清单

```json
{
  "versionCode": 30,
  "versionName": "0.7.15",
  "apkUrl": "https://sheren.0xii.com/download/sheren-native.apk",
  "mirrorUrl": "https://github.com/sheren-ai/releases/releases/download/v0.7.15/sheren-0.7.15.apk",
  "sizeBytes": 66778575,
  "sha256": "7f67b0ce0e31f4a151ff39e95fbecfdedd47653b944e1f3ae1ced8a5e2adf194",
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
