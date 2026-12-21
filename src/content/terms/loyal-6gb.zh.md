---
slug: "loyal-6gb"
term: "Loyal 6GB"
date: "2026-12-21T16:32+08:00"
source: "hf"
score: 0.91
url: "https://huggingface.co/LoyalAI/loyal-6gb"
locale: "zh"
excerpt: "Loyal AI 在 Hugging Face 开源 27B 三值权重（-1/0/+1）本地大模型 Loyal 6GB（基于 Qwen3.8-27B，Apache-2.0），将完整模型、分词器与对话模板压缩至单个 6.16 GB GGUF 文件，支持 262K 上下文、思考推理与工具调用，登上 HF 趋势榜第 2（658 likes、26.5 万+ 下载）。"
intro: "**Loyal 6GB** 是 **Loyal AI** 开源的一款面向个人电脑与本地个人助手场景的 **27B 参数三值权重（Ternary Weights）大语言模型**，以 Apache-2.0 协议发布在 Hugging Face（`LoyalAI/loyal-6gb`）。\n\n该模型基于 `Qwen3.8-27B`，将几乎全部权重存储为 `-1`、`0`、`+1` 三值表示，把原本庞大的 26.9B 模型连同分词器与对话模板压缩成单个仅 **6.16 GB** 的 GGUF 文件（体积缩小约 8.7 倍），同时保留 **262K 超长上下文**、思考链推理与工具调用能力。"
explain: "## 解决什么问题\n\n27B 级别模型通常需要 16–54 GB 显存/内存，普通笔记本电脑难以流畅运行。Loyal 6GB 通过三值量化架构，把 27B 模型的知识容量与工具调用能力塞进 6 GB 级内存预算，让消费级设备也能本地运行强个人 AI 助手。\n\n## 核心特性\n\n- **极致三值压缩**：26.90B 总参数以 `-1 / 0 / +1` 三值权重封装为单个 `6.16 GB` GGUF 文件，开箱即用。\n- **262K 超长上下文**：支持长文档阅读、本地代码库问答与长时间个人助理对话。\n- **思考与工具调用（Thinking & Tool Calls）**：支持链式推理与结构化函数调用，可直接接入本地 Agent 工作流。\n- **极高社区热度**：发布数日即突破 26.5 万次下载与 658+ likes，位居 Hugging Face 趋势榜前列。"
usage: "## 适合谁\n\n希望在 8GB–16GB 内存的笔记本、Mac 或消费级显卡上离线运行高质量 27B 级个人 AI 助手的开发者与极客用户。\n\n## 如何上手\n\n1. 前往 [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) 或 [loyal.ai/6gb](https://loyal.ai/6gb) 下载 `loyal-6gb.gguf` 文件。\n2. 使用支持该 GGUF 格式的本地推理引擎（如 llama.cpp 及其生态前端）加载运行。\n3. 结合本地工具调用与长上下文知识库，搭建完全离线、隐私可控的个人助理。"
---
