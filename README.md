# State Engine Releases

国家模拟器 / State Engine 的安装包与 Web 单文件版。二进制走本仓库 Release，Supabase 只存版本元数据。

## v0.3.1 下载

| 文件 | 说明 |
|---|---|
| [StateEngine.Setup.msi](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/StateEngine.Setup.msi) | Windows 0.3.1 安装包（开始菜单快捷方式） |
| [StateEngine.Desktop-P4.zip](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/StateEngine.Desktop-P4.zip) | Windows 便携包 |
| [StateEngine-Android-release.apk](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/StateEngine-Android-release.apk) | Android 1.1.1 已签名 release APK |
| [StateEngine-Android-debug.apk](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/StateEngine-Android-debug.apk) | Android debug APK |
| [StateEngine-Android-release.aab](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/StateEngine-Android-release.aab) | Android AAB |
| [state-engine-bundle.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/state-engine-bundle.html) | 四向合集单文件版 |
| [state-engine-single.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/state-engine-single.html) | 单国实验单文件版 |
| [state-engine-challenge.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/state-engine-challenge.html) | Seed 挑战单文件版 |
| [state-engine-world.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/state-engine-world.html) | 世界层单文件版 |
| [state-engine-observer.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/state-engine-observer.html) | 观测台单文件版 |
| [state-engine-promo.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/state-engine-promo.html) | 宣传页 |
| [state-engine-cloud.html](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/state-engine-cloud.html) | 云同步页 |
| [RELEASE_MANIFEST.json](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/RELEASE_MANIFEST.json) | 大小与 SHA256 |
| [RELEASE_NOTES.md](https://github.com/2652208076/state-engine-releases/releases/download/v0.3.1/RELEASE_NOTES.md) | 发布说明 |

## 本次变化

- 崩溃后下次打开自动弹窗询问是否匿名上报；可查看堆栈、可选“以后自动上报”。
- 桌面 0.3.1 / Android 1.1.1（versionCode 3）/ Web 1.1.1。
- 桌面与 Android 均支持检查更新、下载、SHA256 校验后拉起安装器。

## 边界

- 免费 Supabase 7 天无活动会暂停；本仓库 keepalive 每 3 天 ping 一次。
- Windows perMachine MSI 仍会弹 UAC；Android 仍要求确认安装未知应用。