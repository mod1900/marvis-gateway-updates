# marvis-gateway-updates

[Marvis 反代](https://github.com/mod1900/marvis-gateway) 的 Android 应用内更新清单与安装包镜像。

- `update.json`：版本清单（versionCode / versionName / apkUrls / sha256 / sizeBytes / notes）
- `apk/`：当前发布版本的 APK 及其 `.b64` 文本镜像
- App 内按 raw.githubusercontent.com → cdn.jsdelivr.net → fastly.jsdelivr.net 顺序回退读取
