# iOS 与 Android 移动端排错速查清单

## 1. iOS（TestFlight 安装与授权）

- **准备工作**：先在 App Store 安装 Apple 官方 `TestFlight` 应用。
- **打开方式**：务必使用系统自带 **Safari** 访问 [官网下载页](https://www.pangolinnexvia.com/download.html#ios)，避免微信/第三方 App 内置浏览器拦截跳转。
- **首次授权**：点击连接后，在系统弹窗点击“允许”添加 VPN 配置，并通过 Face ID / Touch ID 确认。
- **名额暂满处理**：Apple 对单条 TestFlight 公开链接设有 10,000 人上限，如遇暂满可稍后刷新官网下载页重新获取分流链接。

详细步骤请查看：[iOS 用 TestFlight 安装 VPN 客户端完整教程](https://www.pangolinnexvia.com/blog/ios-testflight-vpn-guide.html)

---

## 2. Android（锁屏防断线与后台保活）

安卓手机息屏后断连，绝大多数是因为厂商省电机制杀掉了后台进程：

| 品牌 / 系统 | 关键设置项 |
|---|---|
| 小米 / 红米（HyperOS / MIUI） | 省电策略设为“无限制” + 开启“自启动” + 多任务加锁 |
| 华为 / 荣耀（HarmonyOS / MagicOS） | 应用启动管理关闭“自动管理”，手动开启自启动与后台活动 |
| OPPO / 一加（ColorOS） | 耗电管理开启“允许完全后台行为” + 允许自启动 |
| vivo / iQOO（OriginOS） | 电池 → 后台耗电管理 → 允许后台高耗电 |
| 三星（One UI） | 应用电池设为“不受限制”，取消深度休眠 |

完整分步排查请查看：[安卓手机 VPN 锁屏断线怎么办？主流机型后台保活设置指南](https://www.pangolinnexvia.com/blog/android-vpn-background-disconnect-fix.html)
