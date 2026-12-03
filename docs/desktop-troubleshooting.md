# macOS 与 Windows 桌面端排错速查清单

## 1. macOS（DMG 安装与“无法验证开发者”放行）

1. 从 [macOS 官方下载入口](https://www.pangolinnexvia.com/download.html#mac) 获取 DMG 安装包。
2. 双击挂载后，**务必将图标拖拽进“应用程序”文件夹**，不要直接在 DMG 内运行。
3. 首次启动被 Gatekeeper 拦截时：点弹窗“好” → 打开 **系统设置 → 隐私与安全性** → 底部点击 **“仍要打开”** → 输入开机密码确认。
4. 首次连接时点击“允许”添加系统 VPN 配置/网络扩展。

完整图文说明：[Mac 安装 DMG 客户端提示“无法验证开发者”怎么解决？](https://www.pangolinnexvia.com/blog/mac-vpn-install-unidentified-developer.html)

---

## 2. Windows（已连接却打不开网页 5 步排查）

1. **Windows 防火墙**：在“允许应用通过防火墙”中确认已放行专用与公用网络。
2. **排查多软件冲突**：不要同时运行两款代理或游戏加速器，检查右下角托盘是否残留旧工具。
3. **检查浏览器代理插件**：暂时关闭 SwitchyOmega 等代理扩展，并在系统“设置 → 网络和 Internet → 代理”关闭手动代理残留。
4. **校准系统时间**：在“日期和时间”点击一次“立即同步”，避免时间偏差导致握手失败。
5. **管理员重装**：从 [Windows 下载入口](https://www.pangolinnexvia.com/download.html#windows) 获取最新 EXE，右键“以管理员身份运行”安装。

完整排查手册：[Windows 电脑 VPN 连上却无法上网？防火墙与网络排查清单](https://www.pangolinnexvia.com/blog/windows-vpn-firewall-tray-guide.html)
