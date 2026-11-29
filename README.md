# Surge 美国金融、通信与电商分流规则集 (`surge-rules`)

面向 **Surge**（及所有兼容标准 `RULE-SET` 格式的分流客户端）深度整理的**美国全量金融服务**、移动通信运营商、主流电商购物及 Oracle Cloud 官方域名规则集。

- **全维金融覆盖**：涵盖全美全国大行、华人美资银行、Top 100 地区银行、信用社、美司商业银行（Mercury / Relay / Brex / Ramp 等）、BaaS 底层持牌清算行、美股与期权期货券商、底层清算商（Apex / Pershing 等）、员工股权（RSU / ESPP / 过户代理）、401(k) 退休金与 HSA 医疗储蓄、信用卡与积分门户、支付汇款、房贷助学贷、四大征信与报税缴款、保险、合规加密平台，以及国税局/国债强制实名网关（`id.me` / `login.gov`）。
- **防 IP 分裂风控**：同步收录各大银行与券商的专属静态资源域、App 交易 API 域名（如 `aexp-static.com`、`bac-assets.com`、`chasecdn.com`、`thinkorswim.com`、`netbenefits.com`、`mymerrill.com`、`webullfintech.com` 等）及内嵌反欺诈设备指纹与开户 KYC 核验组件（ThreatMetrix `online-metrix.net`、iovation、Socure、Persona 等），避免登录/开户时出现主站与风控探针出口不一致。
- **高精防误伤 & 零隐私掺杂**：纯公开官方域名后缀（`DOMAIN-SUFFIX`），严格剔除 `amazonaws.com`、`shopify.com` 等全球公共云/SaaS 泛域名、非美区分站后缀以及过期的 Cloudflare / Akamai / Fastly 共享 CDN IP 快照，杜绝跨区误伤与家宽流量偷跑。

---

## 规则集清单与一键订阅地址

| 规则文件 | 规则数 | 用途说明 | Raw 订阅地址 |
| :--- | :---: | :--- | :--- |
| [`us-financial.list`](./us-financial.list) | **748** | **美国金融服务全量版**（银行 + 信用社 + 企业行 + 证券期货 + 清算/RSU + 信用卡 + 支付 + 征信报税 + 保险 + 监管认证 + 反欺诈风控） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-financial.list` |
| [`us-financial-no-apple.list`](./us-financial-no-apple.list) | **746** | 美国金融服务全量版（严格排除 `*.apple.com`，适合 Apple 独立策略组） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-financial-no-apple.list` |
| [`us-all.list`](./us-all.list) | **825** | **全量合并去重版**（完整美国金融 + 美国移动通信 + 美国电商零售 + Oracle OCI） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-all.list` |
| [`us-all-no-apple.list`](./us-all-no-apple.list) | **823** | 全量合并去重版（严格排除 `*.apple.com` 苹果系域名） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-all-no-apple.list` |
| [`us-mobile-financial.list`](./us-mobile-financial.list) | **780** | 美国移动通信 + 全量美国金融综合规则集（不含电商与 OCI） | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-mobile-financial.list` |
| [`us-banks-checking.list`](./us-banks-checking.list) | **260** | 美国商业银行、华人银行、地区银行、数字银行、企业银行、信用社及开户风控 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-banks-checking.list` |
| [`us-brokers-investing.list`](./us-brokers-investing.list) | **195** | 美股零售与专业券商、期货外汇、底层清算商、RSU 员工股权、过户代理、401(k)/HSA | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-brokers-investing.list` |
| [`us-credit-cards.list`](./us-credit-cards.list) | **75** | 四大卡组织、信用卡发卡行、联名卡后台、虚拟卡与积分兑换门户 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-credit-cards.list` |
| [`us-payments-wallets.list`](./us-payments-wallets.list) | **71** | 数字钱包、跨境汇款、收单网关、先买后付 (BNPL) 与开放银行直连 (Plaid 等) | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-payments-wallets.list` |
| [`tmobile-tello.list`](./tmobile-tello.list) | **32** | T-Mobile、Tello、Verizon、AT&T 及主流美国 MVNO 运营商门户 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/tmobile-tello.list` |
| [`us-shopping.list`](./us-shopping.list) | **37** | 美国主流电商、零售百货、药房与生活服务平台 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-shopping.list` |
| [`oracle-oci.list`](./oracle-oci.list) | **9** | Oracle Cloud (OCI) 控制台与官方云服务域名 | `https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/oracle-oci.list` |

---

## Surge 配置示例

推荐为高风控敏感业务（如美区银行、美股券商、信用卡、税务认证及移动运营商）绑定固定纯净的美国原生住宅出口策略（可配合 [`JoelYang-Y/netcheck`](https://github.com/JoelYang-Y/netcheck) 检测出口纯净度）：

```ini
[Rule]
# 方案 A（推荐精细分流）：金融与运营商走纯净美国住宅 IP，购物与云服务走普通美区高速节点
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-financial-no-apple.list,US-Residential
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/tmobile-tello.list,US-Residential
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-shopping.list,US-Proxy
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/oracle-oci.list,US-Proxy

# 方案 B：一键引入美国金融 + 通信 + 电商 + OCI 全量合并规则（不含 Apple）
RULE-SET,https://raw.githubusercontent.com/JoelYang-Y/surge-rules/main/us-all-no-apple.list,US-Residential
```
