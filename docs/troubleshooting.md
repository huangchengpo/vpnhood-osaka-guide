# 连接排障与订单自助查询 / Troubleshooting & Order Self-Check

## 一、连接排障 / Connection
按顺序检查 / Check in order:
1. **Key 是否完整**：确认复制了完整 Access Key，没有多余空格或换行。
2. **套餐是否有效**：检查有效期与流量配额（7 天 5 GB / 30 天 60 GB / 90 天每 30 天 60 GB）。
3. **设备数**：体验档 1 台、月卡/季卡 2 台；超出时请在旧设备断开。
4. **冲突软件**：关闭其他 VPN、代理、加速器后重试。
5. **网络环境**：换 Wi‑Fi/手机热点测试；部分公司/校园网限制出站连接。
6. **客户端版本**：更新至官方最新版本。
7. **时间同步**：系统时间不准可能导致 TLS 握手失败，开启自动校时。

参考实测（新加坡→大阪，非固定 SLA 承诺）/ Reference test (Singapore → Osaka, not an SLA)：平均延迟 **76.2 ms**、丢包 **0%**、TCP 443 握手 **88 ms**。实际体验因网络与线路而异。

## 二、USDT 链上确认时间 / On-chain Confirmation
| 链 / Chain | 典型确认时间 / Typical time | 说明 |
| :--- | :--- | :--- |
| Arbitrum | 通常数秒至 1 分钟 | 手续费低，推荐 |
| Polygon | 通常 1–3 分钟 | 手续费低，推荐 |
| Tron (TRC-20) | 通常 1–3 分钟 | 交易所提现可能另需审核时间 |

> 以上为常见情况参考，网络拥堵或交易所提币审核时会更久。

## 三、自助查单 / Self-Check Your Order
1. **核对金额**：实际到账金额须与订单页显示的**唯一小数金额**完全一致（交易所从到账额扣手续费会导致不符）。
2. **核对链**：转账所用链须与订单所选链一致。
3. **查交易哈希（TxID）**：[Arbiscan](https://arbiscan.io/)、[PolygonScan](https://polygonscan.com/)、[Tronscan](https://tronscan.org/)，显示成功后回订单页刷新。
4. **保存凭证**：保留订单页链接与 TxID。
5. 仍未发码：通过官网 [https://vpn.huangchengpo.com/](https://vpn.huangchengpo.com/) 反馈表单提交订单信息与 TxID（**切勿公开发送 Access Key**）。

更多：[usdt-checkout.md](./usdt-checkout.md) · [faq.md](./faq.md)
