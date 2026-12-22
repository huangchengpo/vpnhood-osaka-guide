# 手机端配置指南 / Mobile Setup (iOS & Android)

> 适用于开源 VpnHood 官方客户端 · Applies to the open-source VpnHood! Client.

## iOS / iPadOS
1. 在 App Store 搜索 **VpnHood! Client** 并安装（需非中国大陆区 Apple ID）。/ Install **VpnHood! Client** from the App Store.
2. 在 [官网](https://vpn.huangchengpo.com/) 下单后复制你的专属 Access Key。/ Copy your personal Access Key after checkout.
3. 打开客户端 → 添加 / Add Key → 粘贴 → 保存。/ Open the app → Add → paste → save.
4. 首次连接时系统会提示「添加 VPN 配置」，点「允许」并验证面容/密码。/ Allow the VPN configuration prompt.
5. 点击 **Connect**，状态显示已连接即可。

## Android
1. 从 [Google Play](https://play.google.com/store/apps/details?id=com.vpnhood.client.android) 或 [GitHub Releases](https://github.com/vpnhood/VpnHood/releases) 安装官方客户端。
2. 添加 Access Key 的步骤同上；首次连接请在系统弹窗中允许创建 VPN 连接。

## 分流建议 / Split Tunneling
- 客户端设置中可选择 **按应用分流（App Filter）**：仅让浏览器、AI 工具、开发工具走节点，银行/本地应用直连，省流量也更稳定。
- 可开启 **局域网直连**，避免影响投屏、打印机等本地设备。
- Use per-app filtering to route only the apps you need; keep local/banking apps direct.

## 省电与稳定性 / Battery & Stability
- Android：在系统「电池优化」中把 VpnHood 设为 **不优化 / 无限制**，防止后台被杀导致断线。
- iOS：保持客户端版本最新；切换 Wi‑Fi/蜂窝后如无流量，断开重连一次即可。
- 不使用时断开连接，可节省电量与流量配额（7 天体验档 5 GB）。
- Exclude the app from battery optimization on Android; reconnect once after switching networks.

## 安全提示 / Security
- Access Key 等同于账号凭证，**请勿截图公开或转发**。/ Treat your Access Key like a password.
- 仅从官方渠道下载客户端。

更多问题见 [troubleshooting.md](./troubleshooting.md)。
