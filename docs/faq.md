# 常见问题解答（FAQ）

> 官网：[https://vpn.huangchengpo.com/](https://vpn.huangchengpo.com/) · 落地页：[https://vpn.huangchengpo.com/landing/](https://vpn.huangchengpo.com/landing/) · Telegram 公告频道：[https://t.me/vpnhood_osaka](https://t.me/vpnhood_osaka)

---

### Q1：目前有哪些节点地区？
目前主力上线节点为 **日本大阪（Osaka, Japan）**。如果你对其他地区有需求，可以在官网的 **「意见反馈 / 想要的新 VPS 地区」** 表单投票（支持东京、新加坡、香港、洛杉矶、法兰克福、伦敦或自定义地区），我们会优先按投票热度评估扩充新节点。

---

### Q2：各档位的流量和设备数是怎么计算的？
- **7 天体验档（1 USDT）**：有效期 7 天，含 **5 GB** 流量，最多绑定 **1 台设备**。
- **30 天月卡档（2.5 USDT）**：有效期 30 天，含 **60 GB** 流量，最多绑定 **2 台设备**。
- **90 天季卡档（6.5 USDT）**：有效期 90 天，含 **180 GB** 总流量（**单月上限 60 GB**），最多绑定 **2 台设备**，面向已经体验过节点、希望更省心续费的老客。

---

### Q3：什么是「设备数限制」？更换手机或电脑怎么办？
VpnHood 的设备数限制用于防止单条 Access Key 被多人共享导致节点拥塞：
- 7 天体验档允许 **1 台设备**使用；
- 30 天月卡档与 90 天季卡档允许 **2 台设备**使用（例如手机 + 电脑各一台）。

如果你只是在自己的备用设备测试，建议先确保不超出当前档位的设备上限；请勿将自己的 Access Key 分享给他人或频繁在多台设备上反复导入。

---

### Q4：为什么支持 Arbitrum、Polygon、Tron (TRC-20) 三条链？
不同用户常用的钱包与交易所不同：
- **Arbitrum** 和 **Polygon** 的链上手续费极低，非常适合购买 **1 USDT 体验档** 或 **2.5 USDT 月卡档**；
- **Tron (TRC-20)** 普及度高，几乎所有主流交易所和钱包都支持。

三条链均接入全自动只读链上核账，到账后自动发码，无需人工值守。

---

### Q5：支持哪些操作系统？需要自己写配置文件吗？
支持 **Windows、macOS、Android、iOS** 全平台官方客户端。无需编写任何 JSON/YAML 配置，也不需要订阅转换，只需将 Access Key 粘贴到 VpnHood 官方客户端即可连接。具体步骤见 [docs/client-setup.md](./docs/client-setup.md)。

---

### Q6：转账后多久能拿到 Access Key？
链上确认入账后系统会自动识别并发码：
- **Arbitrum / Polygon**：通常在确认后几十秒内自动完成；
- **Tron (TRC-20)**：通常在 1 分钟内自动完成。

如果长时间未显示，请先在区块浏览器核对：**实际到账金额是否与订单唯一小数金额完全一致**，以及**网络是否选对**。详情请见 [docs/usdt-checkout.md](./docs/usdt-checkout.md)。

---

### Q7：如何获取节点更新通知或反馈建议？
- 关注 Telegram 公开公告频道：[https://t.me/vpnhood_osaka](https://t.me/vpnhood_osaka)
- 或直接通过官网 [https://vpn.huangchengpo.com/](https://vpn.huangchengpo.com/) 底部的「意见反馈 / 想要的新 VPS 地区」表单提交你的建议。
