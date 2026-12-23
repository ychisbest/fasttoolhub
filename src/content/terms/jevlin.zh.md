---
slug: "jevlin"
term: "Jevlin"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.78
url: "https://x.com/jevlinai/status/2135803239904031075"
locale: "zh"
excerpt: "Jevlin 是面向强化学习和智能体评测的历史搜索服务，可以把搜索和网页读取固定在同一个时间截止点，并为每次 rollout 设置预算。"
intro: "**Jevlin** 推出了面向强化学习和智能体评测的历史搜索服务。Jevlin 在 X 上写道：“Your search cutoff is Monday. Your agent reads Tuesday’s update and gets full reward.”并宣布推出 Jevlin for RL & Agent Evals，历史搜索处于早期访问阶段，可以“Pin searches and page reads to one cutoff. Set a budget per rollout.”\n\nJevlin 的产品页面标题为“Give your agents the past. Not the answers.”，说明可以把搜索和网页读取固定到同一个截止点，为每次 rollout 设置预算，然后比较智能体找到了什么、花费多少，以及评估器给出的奖励。"
explain: "## 要解决的问题\n\n在评测或训练中，如果智能体能读到截止时间之后的网页，它可能获得本不应知道的答案，从而得到不应得的奖励。Jevlin 的做法是把搜索和页面读取都限定在一个截止点。\n\n## 页面示例\n\n- 一个关于 2026 年 11 月美国选举的示例：在 2026 年 11 月 4 日 04:30 UTC 时，AP 尚未宣布加州第 13 选区结果；在 8 次使用带日期搜索的运行中，Claude Sonnet 5.5 找到了 AP 在 2024 年对该席位的判断，并正确回答“not called”；不使用搜索时，Claude 有 5 次回答“unknown”\n- 一个 Python 版本问题：截止时间为 2026-04-06，归档的发布计划已经列出 3.14.4，但它在 4 月 7 日才发布；选择“提到的最高版本”的规则把计划中的版本误当成已发布版本，而先检查发布日期的规则没有\n\n## 访问方式\n\n- 历史搜索处于早期访问阶段\n- 页面称新账户可获得 25 美元 API 额度\n- 提供 Python 示例，无需登录即可运行本地评分部分"
usage: "## 适合谁\n\n训练或评测带搜索能力的智能体、需要避免时间泄漏的强化学习和评测团队。\n\n## 如何开始\n\n1. 打开 [jevlin.ai/rl](https://jevlin.ai/rl/) 了解历史搜索的工作方式。\n2. 按页面说明下载 rollouts.py 并先阅读脚本；页面称它在 Python 3.12 下对两个规则和一个手写的小样本评分，不需要 API key、额外软件包、模型或网络。\n3. 如需调用历史检索，在 Jevlin 控制台创建带搜索权限的项目密钥，并在 shell 中私下设置为 `JEVLIN_API_KEY`。\n4. 需要由服务器强制执行截止点时，按页面的 walkthrough 使用 run key 复现两次尝试。"
---
