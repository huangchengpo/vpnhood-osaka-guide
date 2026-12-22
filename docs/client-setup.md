# 全平台 VpnHood 客户端配置与排查指南

> 适用平台：**Windows / macOS / Android / iOS**  
> 官网获取 Access Key：[https://vpn.huangchengpo.com/](https://vpn.huangchengpo.com/) · 公告频道：[https://t.me/vpnhood_osaka](https://t.me/vpnhood_osaka)

---

## 准备事项

在开始配置前，请确认你已经：
1. 从 VpnHood 官方渠道安装了对应系统的客户端（[GitHub Releases](https://github.com/vpnhood/VpnHood/releases) / Google Play / App Store）。
2. 在 [https://vpn.huangchengpo.com/](https://vpn.huangchengpo.com/) 完成下单，并完整复制了系统下发的 **Access Key**。
3. 关闭本机同时运行的其他代理/VPN 软件，避免虚拟网卡（TUN）或系统代理路由冲突。

---

## 一、Windows 配置步骤

1. 从 [VpnHood GitHub Releases](https://github.com/vpnhood/VpnHood/releases) 下载最新版 Windows 安装包并完成安装。
2. 启动 **VpnHood Client**（首次运行若弹出防火墙或虚拟网卡驱动授权，请选择「允许」）。
3. 点击主界面的 **Manage Server / 添加服务器** → **Add Access Key**。
4. 将完整 Access Key 粘贴到输入框并保存。
5. 返回主界面，选中刚导入的日本大阪节点，点击 **Connect** 即可建立连接。

---

## 二、macOS 配置步骤

1. 通过 App Store 搜索 **VpnHood! Client** 或从官方 GitHub Releases 安装 macOS 版本。
2. 打开客户端，点击 **Add Access Key**（或菜单栏中的管理服务器入口）。
3. 粘贴你获取的 Access Key 并确认导入。
4. 首次点击 **Connect** 时，macOS 会弹出「添加 VPN 配置」系统授权窗口，输入开机密码或使用触控 ID 允许即可。

---

## 三、Android 配置步骤

1. 在 Google Play 安装 **VpnHood! Client**，或从 [VpnHood GitHub Releases](https://github.com/vpnhood/VpnHood/releases) 下载官方 `.apk` 文件安装。
2. 打开 App，点击右上角或主界面的 **添加 Access Key** 按钮。
3. 粘贴 Access Key 并保存为新配置文件。
4. 点击 **Connect**，首次连接时在系统弹窗中点击「确定」授予 VPN 连接权限。
5. **可选优化**：在客户端设置中可按需开启「分应用代理（App Filter）」，让国内常用软件直连，减少不必要的流量消耗。

---

## 四、iOS / iPadOS 配置步骤

1. 使用非中国大陆区 Apple ID 登录 App Store，搜索并安装 **VpnHood! Client**。
2. 打开 App，点击 **Add Access Key**，粘贴完整的 Access Key 并保存。
3. 点击 **Connect**，在 iOS 系统弹窗中点击「允许」并验证面容 ID / 密码完成 VPN 配置写入。

---

## 五、常见连接排查（Troubleshooting）

### 1. 提示 Access Key 无效或无法导入
- 检查复制时是否多带了前后的空格、换行符，或漏掉了末尾字符。
- 确认使用的是 **VpnHood 官方最新版客户端**，旧版客户端可能无法兼容新版密钥格式。

### 2. 点击 Connect 后一直转圈或连接超时
- **检查冲突软件**：先彻底退出其他正在运行的 VPN、代理工具或系统全局代理。
- **切换网络测试**：在 Wi-Fi 与手机蜂窝网络之间切换一次，排除本地路由器或公司/校园网防火墙拦截。
- **校对系统时间**：确保电脑或手机系统时间已开启「自动设置时间」，时间偏差过大会导致 TLS 握手失败。

### 3. 连接成功但网页打不开
- 检查浏览器是否开启了第三方代理插件（如 SwitchyOmega 等），建议设为「系统代理」或直连模式。
- 尝试重启客户端重新连接，或在客户端设置中检查 DNS 配置是否为默认。

### 4. 提示超出设备数限制（Device Limit Reached）
- 7 天体验档限 **1 台设备**，30 天月卡档与 90 天季卡档限 **2 台设备**。
- 请确认是否在其他设备同时登录了同一条 Access Key。如需更换设备，请参考 [docs/faq.md](./docs/faq.md)。

### 5. 查看节点状态与公告
- 若排查本地网络后仍异常，可先查看 Telegram 公开公告频道 [https://t.me/vpnhood_osaka](https://t.me/vpnhood_osaka) 是否有节点维护通知，或通过官网 [https://vpn.huangchengpo.com/](https://vpn.huangchengpo.com/) 的意见反馈表单留言。
