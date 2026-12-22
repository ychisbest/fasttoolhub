---
slug: "passki"
term: "Passki"
date: "2026-12-22T08:32+08:00"
source: "x"
score: 0.89
url: "https://x.com/suiwire/status/2135156091613028618"
locale: "zh"
excerpt: "开发者 @brando_sui 的开源 Passki 技术栈在 Sui 主网完成实盘演示：通过 Sui Agent Payments beta 以 $0.058 USDC 支付 DeepSeek V4 Pro API 调用，具备 ML-DSA-65 抗量子签名与 $0.06 硬性支出上限。"
intro: "**Passki** 是开发者 `@brando_sui` 在 **Sui 主网** 上构建的开源 AI Agent 支付与安全执行技术栈。\n\n在最新实盘演示中，Passki 通过 Sui Agent Payments beta 以 **$0.058 USDC** 直接支付了一次真实的大模型（DeepSeek V4 Pro）API 调用，链上凭证验证了 **ML-DSA-65 抗量子签名**、**$0.06 硬性支出上限** 以及 **Gas 赞助机制**（Agent 隐身地址余额为 0 SUI）。"
explain: "## 解决什么问题\n\n当自主 AI Agent 需要自行购买算力或调用付费 API 时，传统的信用卡或无限制私钥钱包存在被盗刷和失控扣费的风险。Passki 将链上细粒度预算约束、免原生代币 Gas 体验与抗量子密码学结合，让 Agent 安全地为计算资源买单。\n\n## 核心价值\n\n- **硬性损失上限**：在协议层强制限制单次/周期最大支出（如 $0.06 上限），防止 Agent 死循环烧钱。\n- **抗量子签名**：采用 ML-DSA-65 签名方案提升长期密钥安全性。\n- **零原生 Gas 门槛**：通过赞助交易让 Agent 地址无需预存 SUI 即可结算 USDC。"
usage: "## 适合谁\n\nWeb3 开发者、自主 AI Agent 支付协议研究者，以及探索微支付（micropayments）按次计费 API 的基础设施团队。\n\n## 如何了解\n\n1. 查看 X 上关于本次主网实盘演示的报道：[x.com/suiwire/status/2135156091613028618](https://x.com/suiwire/status/2135156091613028618)。\n2. 关注作者 `@brando_sui` 与 Sui Agent Payments beta 的开源实现及链上验证记录。"
---
