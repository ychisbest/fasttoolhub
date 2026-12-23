---
slug: "notestradamus"
term: "NoteStradamus"
date: "2026-12-24T04:32+08:00"
source: "sitemap"
score: 0.72
url: "https://blogs.cisco.com/ai/notestradamus-notes-to-predict-closed-llm-behavior"
locale: "zh"
excerpt: "NoteStradamus 是 Cisco 介绍的一种可解释性方法：让大模型研究目标模型的历史表现并写出“行为笔记”，用来预测闭源模型在哪些问题上容易出错。"
intro: "**NoteStradamus** 是 Cisco 博客介绍的一项研究，标题为“NoteStradamus: Notes to Predict Closed LLM Behavior”。文章开头写道：“Before relying on an LLM's answer, it helps to know whether the input is the kind that model tends to get wrong.”\n\n文章指出，大多数可解释性方法需要访问模型的权重或激活值，而最强大的模型只能通过 API 使用，两者都不开放。Cisco 的做法是让一个大模型研究目标模型的历史记录，写出一份行为笔记：用简短的自然语言总结该模型容易答错哪类问题。"
explain: "## 方法\n\n- 写作模型阅读某一学科的带标签样例：每个问题、正确答案、目标模型的回答、是否答对，以及从问题文本计算出的简单特征，例如是否包含数字或否定\n- 笔记写出目标模型的错误率、错误更可能或更不可能出现的问题类型，以及每项说法的证据强度\n- 写作模型可以一次完成，也可以作为使用工具的智能体，检查某个模式实际出现的频率，并在保留问题上测试草稿\n- 评分时，另一个模型（预测器）阅读笔记和一个新问题，预测目标模型是否会答对；预测器看不到目标模型的回答、正确答案或名称\n\n## 实验结果\n\n- 研究针对的问题是：给定模型能否正确回答一道选择题\n- 使用 GPT-5.5 为 8 个 OpenAI 和 Anthropic 模型、17 个来自 MMLU 和 MMLU-Pro 的学科撰写笔记\n- 用 Cohen's kappa 衡量预测错误与实际错误的一致程度；笔记改善了全部 8 个模型的预测，以智能体方式写出的笔记几乎把仅凭错误率得到的一致性提高了两倍\n- 团队还用强化学习（GRPO）训练了一个开源权重智能体 Gemma 4 31B 来撰写笔记\n\n## 背景\n\n文章称这项工作已被 AAAI-27 的 SPF-LLM 研讨会接收，完整方法和结果见研究论文。"
usage: "## 适合谁\n\n研究模型可解释性、AI 安全和模型评估的研究者，以及需要判断闭源模型在哪些任务上不可靠的团队。\n\n## 如何开始\n\n1. 阅读 [Cisco 博客文章](https://blogs.cisco.com/ai/notestradamus-notes-to-predict-closed-llm-behavior)，了解行为笔记的生成和评分流程。\n2. 通过文章中的链接查阅研究论文，获取完整方法和结果。\n3. 文章未提供代码或数据的下载地址，如需复现请关注论文和 Cisco 后续发布的信息。"
---
