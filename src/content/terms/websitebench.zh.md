---
slug: "websitebench"
term: "WebsiteBench"
date: "2026-12-24T20:32+08:00"
source: "hf"
score: 0.8
url: "https://huggingface.co/papers/2612.39766"
locale: "zh"
excerpt: "WebsiteBench 是一个包含 70 个由专家构建并审核的全栈网站的基准：智能体有 16 小时，只能通过浏览器探索参考网站、无法访问源码，并要构建外观和行为都一致的离线副本，最终用 46,916 个隐藏测试评分。"
intro: "**WebsiteBench** 是一个评估 AI 智能体能否通过浏览器探索重建网站的基准，论文题为 “WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?”，于 2026 年 12 月 23 日提交到 arXiv（[arXiv:2612.39766](https://arxiv.org/abs/2612.39766)），并于 12 月 24 日出现在 [Hugging Face Daily Papers](https://huggingface.co/papers/2612.39766)。项目页为 [website-bench.com](https://website-bench.com/)，代码在 [TIGER-AI-Lab/WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench)。\n\n摘要开篇提出问题：“Can AI agents rebuild a website simply by interacting with it?”（AI 智能体能否仅仅通过与网站交互来重建它？）"
explain: "## 任务设置\n\n摘要介绍：“We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts.”（我们提出 WebsiteBench，一个包含 70 个由专家构建并审核的全栈网站的基准。）每个任务中，智能体有 16 小时通过浏览器探索参考网站，并构建外观和行为与之匹配的离线副本；开发过程中可以反复访问参考网站，但无法访问其源码。\n\n重建结果用 **46,916 个隐藏测试**评估，覆盖页面响应、视觉还原度、多步交互以及重启后的状态持久性。\n\n## 结果\n\n- 在 8 个前沿模型上，总体测试通过率从 **7.3%** 到 **26.1%** 不等。\n- 表现最好的 Claude Opus 5.5 在单个页面响应测试上通过 **71.2%**，但在交互式工作流测试上只有 **21.8%**。\n\n## 失败模式\n\n轨迹分析发现三类失败模式：\n\n1. 探索不足；\n2. 未能实现已经观察到的行为；\n3. 在仍有大量剩余时间的情况下提前停止。\n\n智能体在参考网站上探索过的有状态工作流中，有 **89.7%** 未能复现。在另一个针对 18 个网站的实验中，向 Grok 4.6 提供人工探索轨迹后，其平均每站得分从 **2.8%** 提升到 **9.8%**。\n\n摘要总结：这些发现表明，弄清网站如何运作，以及把这种理解转化为可运行的代码，对当前 AI 智能体来说都仍是重大挑战。"
usage: "## 适合谁\n\n研究智能体编程、浏览器智能体和长时程软件工程评测的研究者与开发者。\n\n## 如何了解\n\n1. 阅读论文：[arXiv:2612.39766](https://arxiv.org/abs/2612.39766)。\n2. 查看项目页 [website-bench.com](https://website-bench.com/) 和排行榜。\n3. 从 [GitHub 仓库](https://github.com/TIGER-AI-Lab/WebsiteBench) 或 [Hugging Face 数据集 TIGER-Lab/WebsiteBench](https://huggingface.co/datasets/TIGER-Lab/WebsiteBench) 获取代码和数据。"
---
