# Android 发布产物

> **2026-12-27 用户硬性新规**：APK 构建用 GitHub 的构建（GitHub Actions）；APK 只放 GitHub Release，**禁止**再上传 / 同步 / 镜像到 sheren.0xii.com 或 shawn 服务器。下面旧的国内镜像 / 服务器同步步骤作废。

当前版本：舍人 Android `0.7.29`（versionCode 44）；舍人 DSH Go `0.7.34-dshgo`（versionCode 49）。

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
  "versionCode": 44,
  "versionName": "0.7.29",
  "apkUrl": "https://github.com/sheren-ai/releases/releases/download/v0.7.29/sheren-0.7.29.apk",
  "mirrorUrl": "https://github.com/sheren-ai/releases/releases/download/v0.7.29/sheren-0.7.29.apk",
  "sizeBytes": 35704423,
  "sha256": "e40d0a2a6ebf560c48f2c425b85613aecd4675403268586bb702dac31163019c",
  "notes": "更新说明"
}
```

App 读 `releases/latest/download/latest.json`；不再回退 `sheren.0xii.com`。

2026-12-27 新规：清单的 `apkUrl` / `mirrorUrl` 只写 GitHub Release 资产；不再写 `sheren.0xii.com` 国内镜像。

## 发版检查

1. release APK 签名验证通过，`aapt2 dump badging` 的 versionCode/versionName 与清单一致；
2. 计算 APK sizeBytes / sha256 写入清单；
3. 创建 GitHub Release 并上传 APK + latest.json（`apkUrl` / `mirrorUrl` 只指向 GitHub Release 资产）；
4. 更新本目录 `android/latest.json`；
5. **禁止**同步 sheren.0xii.com / shawn 服务器；APK 只留在 GitHub Release。
