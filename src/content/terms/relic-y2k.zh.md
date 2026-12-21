---
slug: "relic-y2k"
term: "Relic-Y2K"
date: "2026-12-21T16:32+08:00"
source: "hf"
score: 0.88
url: "https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat"
locale: "zh"
excerpt: "General Reasoning 开源 20B 时间胶囊大语言模型 Relic-Y2K-20B-Chat（Apache-2.0，HF 338 likes）：严格仅使用 2000 年 1 月 1 日之前（知识截止 1999-12-31）的文本进行预训练，让研究者可以用 21 世纪已发生的历史事实来客观检验大模型的科学预测与时间推演能力。"
intro: "**Relic-Y2K**（`GeneralReasoning/Relic-Y2K-20B-Chat`）是 **General Reasoning** 开源的 **Relic 时间点语言模型（point-in-time LLM）系列**首款公开权重模型，参数规模 20B，采用 Apache-2.0 协议。\n\n它的独特之处在于**严格的历史知识截止点：1999 年 12 月 31 日**——全部预训练语料均来自 2000 年 1 月 1 日之前，对 21 世纪的一切科技、金融与历史事件“一无所知”，从而为 AI 预测能力评测提供了无数据泄漏的黄金实验场。"
explain: "## 解决什么问题\n\n评估大模型的科学发现、宏观预测或长期趋势判断能力一直面临“数据污染”难题：现代模型早已在训练语料中见过答案，而评估未来预测又得等上几年甚至几十年。Relic-Y2K 把模型时间线锁定在千禧年前夜，让过去 26 年的真实世界直接成为可即时验证的未来测试集。\n\n## 核心特性\n\n- **零 21 世纪数据泄漏**：严格过滤 2000-01-01 之后的文本，确保模型对 2000 年后事件完全未知。\n- **可验证预测基准**：研究者可让 Relic-Y2K 预测 2000 年后的科学突破、技术路线或经济走势，并立刻与真实历史对照打分。\n- **20B 实用规模 + Apache-2.0**：支持 `transformers` 标准加载，既具备足够推理深度，又便于科研团队在单机多卡或工作站复现实验。"
usage: "## 适合谁\n\n从事 AI 预测评测、科学发现基准设计、历史语境模拟以及研究大模型泛化与外推能力的研究者与评测机构。\n\n## 如何上手\n\n1. 访问 Hugging Face 模型卡 [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) 获取权重与训练方法说明。\n2. 使用标准 `transformers` 或 vLLM 加载模型，构建以 1999 年末为起点的科学/金融/技术预测评测集。\n3. 对比模型预测结果与 2000–2026 年的真实历史数据，量化模型在无后见之明条件下的真实外推能力。"
---
