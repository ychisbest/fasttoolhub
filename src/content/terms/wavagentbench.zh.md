---
slug: "wavagentbench"
term: "WavAgentBench"
date: "2026-12-28T12:32+08:00"
source: "hf"
score: 0.74
url: "https://huggingface.co/datasets/li-Chronicle/WavAgentBench"
locale: "zh"
excerpt: "WavAgentBench 的解耦评测数据集，覆盖 6 条评测轨道上的 1,007 条样本。"
intro: "**WavAgentBench** 是一个语音智能体评测数据集，发布在 Hugging Face（[li-Chronicle/WavAgentBench](https://huggingface.co/datasets/li-Chronicle/WavAgentBench)）。雷达记录显示，该数据集创建于 2026 年 12 月 24 日（北京时间），并称它是配合 Chronicle-Gander 发布的语音智能体评测数据集，含 1007 条样本、6 条评测轨道。候选摘录写道：“Decoupled evaluation dataset for WavAgentBench, covering 1,007 sample entries across 6 evaluation tracks”。\n\n数据集说明写道：“WavAgentBench measures whether a voice agent keeps up when a user changes a request, asks about progress, or answers a worker’s question. Its 1,007 examples come from 15 software engineering and general task sources.”（WavAgentBench 衡量语音智能体在用户改变请求、询问进度或回答工作者的问题时，能否跟上。它的 1,007 个例子来自 15 个软件工程和通用任务来源。）"
explain: "## 评测内容\n\nWavAgentBench 关注的不是单轮问答，而是对话过程中的变化：用户改变请求、询问进度，或回答工作者提出的问题。数据集说明把样本分成两类：\n\n- **749 个单轮快照**：固定可见的历史，用来比较下一步回复和动作。\n- **258 个端到端任务**：在实时沙箱中运行，检查系统实际完成了什么。\n\n## 子集\n\nHugging Face 数据查看器列出 6 个子集：chat（100 行）、multi_e2e（58 行）、multi_single_turn（59 行）、single_e2e（200 行）、single_single_turn（500 行）和 tool（90 行）。数据集页面标注约 1.01k 行，字段包括音频和文本。样本记录中可以看到参考答案和评分清单字段，例如 required_facts。说明还提到，排行榜在 200 个单任务样本上对系统排序，但抓取内容在此处被截断。"
usage: "## 适合谁\n\n评估语音智能体在多轮任务、请求变更和进度询问中表现的研究者和开发者。\n\n## 如何使用\n\n1. 打开 [Hugging Face 数据集页](https://huggingface.co/datasets/li-Chronicle/WavAgentBench)。\n2. 在数据查看器中切换 6 个子集，查看样本结构。\n3. 用单轮快照比较下一步回复，用端到端任务检查实际完成情况。\n4. 阅读数据集页面的完整说明，了解排行榜和评分方式。"
---
