---
slug: "metaeda-bench"
term: "MetaEDA-Bench"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.7
url: "https://huggingface.co/papers/2612.35130"
locale: "zh"
excerpt: "MetaEDA-Bench：AI 智能体能构建设计芯片的工具吗？"
intro: "**MetaEDA-Bench** 是一个评估 AI 智能体能否为给定电路构建电子设计自动化（EDA）工具的基准。论文题为 “MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?”，出现在 Hugging Face 每日论文（[huggingface.co/papers/2612.35130](https://huggingface.co/papers/2612.35130)），页面显示 2026 年 12 月 22 日发布、12 月 25 日提交。\n\n摘要写道：“Designers use existing electronic design automation (EDA) tools to turn specifications into layouts. Can an AI agent build such tools for a given circuit? We call this task MetaEDA.”（设计者使用现有的电子设计自动化工具，把规格转化为布局。AI 智能体能否为给定电路构建这样的工具？我们把这项任务称为 MetaEDA。）"
explain: "## 任务设置\n\n摘要介绍：“We introduce MetaEDA-Bench, which evaluates agents on the same 15 open-source circuits in 90 standalone tasks and 15 end-to-end tasks.”独立任务覆盖寄存器传输级（RTL）设计、门级网表构建、布局、时钟树综合、详细布线，以及设计规则违例修复。端到端任务则从规格一直做到布局。MetaEDA Score 根据固定参照，衡量交付结果和资源使用。\n\n## 结果\n\n摘要称，GPT-6.3 Astra 和 DeepSeek-V4.1-Flash-1214 编写的工具，分别交付了 15 个和 7 个电路的可接受布局。GPT 和 DeepSeek 都交付了 RV32IM 布局，尽管它们未能对同一规格的固定实现完成布线。两者都没有用自己导出的 RTL 来选择门电路。在两个智能体都有对应商业结果的全部五个电路上，商业工具从 GPT 的门级网表出发时，所用单元面积小于从它的 RTL 综合时的面积。\n\n摘要认为，这些结果表明 AI 智能体能够开发针对特定电路的 EDA 工具，并联合优化电路及其实现工具，从而探索常规设计流程之外的设计方案。详细结果和设计文件在论文给出的链接中。"
usage: "## 适合谁\n\n研究 AI 智能体与芯片设计自动化的研究者，以及关注 EDA 工具生成的工程师。\n\n## 如何了解\n\n1. 阅读 [Hugging Face 论文页](https://huggingface.co/papers/2612.35130)。\n2. 区分 90 个独立任务和 15 个端到端任务。\n3. 查看论文提供的详细结果和设计文件。"
---
