# Surge 美国通信、金融与电商分流规则集 (`surge-rules`)

面向 **Surge**（兼容支持标准 `RULE-SET` 格式的分流客户端）整理的美国移动运营商、银行、信用卡、券商、支付钱包、电商购物及云服务官方域名规则集。

- **零隐私掺杂**：纯公开官方域名与公共业务网段规则，不含任何个人账号、凭据、节点配置或私有主机 IP。
- **高精防误伤**：以官方根域名 (`DOMAIN-SUFFIX`) 为主，未混入大范围公共 CDN 网段（如 Cloudflare / Akamai / Fastly / AWS 全量段），避免无关站点误分流。

---

## 规则集清单与一键订阅地址

| 规则文件 | 用途说明 | Raw 订阅地址 |
| :--- | :--- | :--- |
| [`us-all.list`](./us-all.list) | **全量合并去重版**（通信 + 金融 + 购物 + Oracle OCI） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-all.list` |
| [`us-all-no-apple.list`](./us-all-no-apple.list) | 全量合并版（排除 Apple Pay 等苹果系域名，适合 Apple 独立策略组） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-all-no-apple.list` |
| [`us-mobile-financial.list`](./us-mobile-financial.list) | 美国移动通信 + 金融支付综合规则集 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-mobile-financial.list` |
| [`us-financial.list`](./us-financial.list) | 美国金融服务合集（银行 + 信用卡 + 券商 + 支付钱包） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-financial.list` |
| [`us-banks-checking.list`](./us-banks-checking.list) | 美国主流商业银行与支票账户机构 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-banks-checking.list` |
| [`us-credit-cards.list`](./us-credit-cards.list) | 信用卡发卡行与账户管理门户 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-credit-cards.list` |
| [`us-brokers-investing.list`](./us-brokers-investing.list) | 美股券商、投资理财与退休账户 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-brokers-investing.list` |
| [`us-payments-wallets.list`](./us-payments-wallets.list) | 跨境转账、数字支付与电子钱包 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-payments-wallets.list` |
| [`tmobile-tello.list`](./tmobile-tello.list) | T-Mobile、Tello 及常见美国移动通信 / Wi-Fi Calling 域名 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/tmobile-tello.list` |
| [`us-shopping.list`](./us-shopping.list) | 美国主流电商、零售百货、药房与生活服务平台 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-shopping.list` |
| [`oracle-oci.list`](./oracle-oci.list) | Oracle Cloud (OCI) 控制台与官方云服务域名 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/oracle-oci.list` |

---

## Surge 配置示例

推荐为高风控敏感业务（如美区银行、通信、PayPal 等）绑定纯净的美国原生住宅出口策略（可配合 [`JoelYang-Y/netcheck`](https://github.com/JoelYang-Y/netcheck) 检测出口纯净度）：

```ini
[Rule]
# 方案 A：一键引入美国通信+金融+电商合并规则（不含 Apple）
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-all-no-apple.list,US-Residential,no-resolve

# 方案 B：按业务模块拆分精细分流
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/tmobile-tello.list,US-Carrier,no-resolve
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-financial.list,US-Residential,no-resolve
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-shopping.list,US-Proxy,no-resolve
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/oracle-oci.list,US-Proxy,no-resolve
```
