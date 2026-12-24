---
slug: "paywall-expert"
term: "Paywall Expert"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.64
url: "https://github.com/ABurakk/paywall-expert"
locale: "zh"
excerpt: "Paywall Expert（Adapty Paywall Expert）是一个 Claude Code 技能：根据订阅应用的付费墙和价格 A/B 测试数据，给出上线、继续观察或回滚的建议，并以扣除商店分成后的每用户净收入作为判断依据，计算由附带脚本完成。"
intro: "**Paywall Expert** 是一个用于订阅应用付费墙和定价决策的 Claude Code 技能，GitHub 仓库为 [ABurakk/paywall-expert](https://github.com/ABurakk/paywall-expert)，仓库简介是 “Claude Code skill for paywall and pricing decisions: ship, hold or roll back, with the money behind it.”（用于付费墙和定价决策的 Claude Code 技能：上线、观望或回滚，并给出背后的金额依据。）\n\nREADME 标题为 “Adapty Paywall Expert”，副标题 “Ship it, hold it, or roll it back.”（上线、观望，或回滚。）并介绍：“A Claude Code skill that makes paywall and pricing decisions for subscription apps, and shows the money behind them.”（一个为订阅应用做付费墙和定价决策、并展示背后金额的 Claude Code 技能。）"
explain: "## 示例\n\nREADME 给出一个例子：把周订阅价格从 6.99 美元提高到 8.99 美元并随机分流，旧价格 4,000 名用户中 320 人购买，新价格 4,100 名用户中 290 人购买。技能的结论是 HOLD：转化率从 8.0% 降到 7.1%，但每用户净收入从 0.48 美元升到 0.54 美元（+13.7%），可能区间仍包含零，因此建议两组各积累到约 12,000 名用户后再按每用户净收入决定。README 指出，如果只看转化率会放弃一个可能赚得更多的价格，只看收入则会过早上线。这些数字由附带的计算器得出，已扣除 15% 商店费用。\n\n## 命令\n\n| 命令 | 作用 |\n|---|---|\n| `/paywall-expert audit` | 为付费墙截图打分，指出问题并给出替换文案 |\n| `/paywall-expert test` | 对测试给出结论，或告知还需要多少用户 |\n| `/paywall-expert price` | 计算涨价可以流失多少买家而不亏 |\n| `/paywall-expert compare` | 把你的转化率或价格与市场比较 |\n| `/paywall-expert next` | 找出最弱的漏斗环节并给出一项改进建议 |\n| `/paywall-expert apple` | 检查 App Review 被拒风险 |\n| `/paywall-expert build` | 设计新的付费墙：方案、文案和布局 |\n| `/paywall-expert log` | 查看过去的决策，避免重复测试同一想法 |\n\n## 决策原则\n\n- **每用户净收入优先**，而不是转化率。\n- **计算由脚本完成**：盈亏平衡、样本量和显著性由 `scripts/pw.py` 计算，而不是由模型估计。\n- **证据分级**：有 A/B 测试支持的建议与仅仅常见的做法分开。\n- **小样本给出 HOLD**：无论看起来多好。\n\n可以把个人规则写入 `~/.paywall-expert/rules.md`，它们会覆盖一般建议。基准数据来自 Adapty 的 State of Paywalls 2026，只覆盖 App Store；README 声明项目独立，未获 Adapty 背书。许可证为 MIT。"
usage: "## 适合谁\n\n运营订阅制应用、需要根据 A/B 测试决定付费墙和价格的产品、增长和独立开发者。\n\n## 如何安装\n\n1. 在 Claude Code 中作为插件安装：`/plugin marketplace add ABurakk/paywall-expert`，然后 `/plugin install paywall-expert@paywall-expert`。\n2. 或作为普通技能：`git clone https://github.com/ABurakk/paywall-expert ~/.claude/skills/paywall-expert`。\n3. Codex、Cursor 等其他智能体可用 `npx skills add ABurakk/paywall-expert`。\n4. 安装后开启新会话，使用 `/paywall-expert test` 等命令；计算器需要 Python 3.8+，无需额外软件包。"
---
