# 酷码机原生版更新源

- `latest.json`：更新清单（versionCode / versionName / apkUrl / sha256 / sizeBytes）
- `KumaNative-vX.Y.Z.apk`：对应版本安装包

原生 App 启动时读取：
https://gitee.com/kuma2014/kuma-native-updates/raw/master/latest.json

下载 APK 后必须校验 sha256，再拉起系统安装器；不要静默安装。
每次发版：递增 versionCode、上传新 APK、更新 latest.json 的 apkUrl/sha256/sizeBytes/notes。
