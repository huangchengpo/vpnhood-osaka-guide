# 桌面端配置指南 / Desktop Setup (Windows · macOS · Linux)

## Windows
1. 从 [VpnHood GitHub Releases](https://github.com/vpnhood/VpnHood/releases) 或 [vpnhood.com](https://www.vpnhood.com/) 下载 Windows 安装包并安装。
2. 打开客户端 → Add Key → 粘贴官网下发的 Access Key → Connect。
3. 如首次连接被防火墙/杀毒软件拦截，请允许 VpnHood 访问网络。/ Allow VpnHood through firewall/antivirus if prompted.

## macOS
1. App Store 搜索 **VpnHood! Client**，或从 GitHub Releases 获取。
2. 首次连接时在系统提示中允许添加 VPN 配置（系统设置 → 网络 / VPN）。
3. 添加 Key 与连接步骤同 Windows。

## Linux
- VpnHood 提供 CLI 客户端（见官方 [GitHub Releases](https://github.com/vpnhood/VpnHood/releases) 与官方 README）。按官方说明以 Access Key 启动连接，通常需要 root/sudo 权限创建 TUN 设备。
- The official CLI client runs with your Access Key; creating the TUN interface usually needs sudo. Follow the upstream README for the exact command of your version.

## 常见问题 / Desktop FAQ
| 现象 / Symptom | 处理 / Fix |
| :--- | :--- |
| 已连接但网页打不开 / Connected but no browsing | 关闭其他 VPN/代理软件避免冲突；刷新 DNS（Windows：ipconfig /flushdns） |
| 浏览器仍走旧代理 / Browser uses old proxy | 关闭浏览器代理扩展或系统代理设置 |
| 公司网络无法连接 / Corporate network blocks | 可能限制出站端口，换手机热点测试 |
| 速度波动 / Speed fluctuation | 高峰期正常现象；可断开重连或改用有线网络 |

更多见 [troubleshooting.md](./troubleshooting.md)。
