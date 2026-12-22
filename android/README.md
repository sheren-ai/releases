# Android 发布产物

当前版本：`0.7.8`（versionCode 23）。

## 资产

- `sheren-<version>.apk`：release-signed APK。
- `latest.json`：App 的更新清单（同时上传到 Release，并在本目录留一份）。

## 清单

```json
{
  "versionCode": 24,
  "versionName": "0.7.9",
  "apkUrl": "https://github.com/sheren-ai/releases/releases/download/v0.7.9/sheren-0.7.9.apk",
  "sizeBytes": 64892107,
  "sha256": "543947370e9feae9555c48dc39351dbbbfc0ad805ef3703ab25cba4d63ba5e93",
  "notes": "更新说明"
}
```

App 读 `releases/latest/download/latest.json`；失败回退 `https://sheren.0xii.com/download/android/latest.json`。

## 发版检查

1. release APK 签名验证通过，`aapt2 dump badging` 的 versionCode/versionName 与清单一致；
2. 计算 APK sizeBytes / sha256 写入清单；
3. 创建 GitHub Release 并上传 APK + latest.json；
4. 更新本目录 `android/latest.json`；
5. 同步 sheren.0xii.com 的 latest.json / APK 作为回退。
