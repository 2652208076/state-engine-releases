# State Engine Releases

国家模拟器 / State Engine 的安装包与 Web 单文件版。二进制走本仓库 Release，Supabase 只存版本元数据。

## v0.3.0 下载

| 文件 | 说明 |
|---|---|
| [StateEngine.Setup.msi](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/StateEngine.Setup.msi) | Windows 安装包（开始菜单快捷方式） |
| [StateEngine.Desktop-P4.zip](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/StateEngine.Desktop-P4.zip) | Windows 便携包 |
| [StateEngine-Android-release.apk](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/StateEngine-Android-release.apk) | Android 1.1.0 已签名 release APK |
| [StateEngine-Android-debug.apk](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/StateEngine-Android-debug.apk) | Android debug APK |
| [StateEngine-Android-release.aab](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/StateEngine-Android-release.aab) | Android AAB |
| [state-engine-bundle.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/state-engine-bundle.html) | 四向合集单文件版 |
| [state-engine-single.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/state-engine-single.html) | 单国实验单文件版 |
| [state-engine-challenge.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/state-engine-challenge.html) | Seed 挑战单文件版 |
| [state-engine-world.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/state-engine-world.html) | 世界层单文件版 |
| [state-engine-observer.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/state-engine-observer.html) | 观测台单文件版 |
| [state-engine-promo.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/state-engine-promo.html) | 宣传页 |
| [state-engine-cloud.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/state-engine-cloud.html) | 云同步页 |
| [RELEASE_MANIFEST.json](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/RELEASE_MANIFEST.json) | 大小与 SHA256 |
| [RELEASE_NOTES.md](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.0/RELEASE_NOTES.md) | 发布说明 |

## 自动更新

- 桌面版启动时读 Supabase pp_releases，下载 MSI、校验 SHA256 后以 /passive 拉起安装；Windows 可能弹 UAC。
- Android 启动器发现新版后下载 APK、校验 SHA256 并拉起系统安装器；系统仍要求确认安装未知应用。

## 边界

- 免费 Supabase 7 天无活动会暂停；本仓库的 keepalive 工作流每 3 天 ping 一次。
- 安装包未做商店签名；Windows Authenticode 证书待外部提供。