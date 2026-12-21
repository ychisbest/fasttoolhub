---
slug: "groundinstruct"
term: "GroundInstruct"
date: "2026-12-22T00:32+08:00"
source: "hf"
score: 0.85
url: "https://huggingface.co/datasets/TinyNX/GroundInstruct"
locale: "zh"
excerpt: "Hugging Face 新上线数据集 TinyNX/GroundInstruct（12 月 20 日发布，CC-BY-SA-4.0）：包含横跨 20 个主题的 17,451 条训练样本，专门训练小语言模型（SLM）学会调用网页搜索与计算器工具以输出有据可依的回答。"
intro: "**GroundInstruct**（`TinyNX/GroundInstruct`）是 2026 年 12 月 20 日在 Hugging Face 上线的开源指令微调数据集（CC-BY-SA-4.0 协议），共包含 **17,451 条**横跨 20 个主题的训练样本。\n\n该数据集专门用于训练小参数语言模型（SLM）主动调用 **Web Search（网页搜索）** 与 **Calculator（计算器）** 工具，从而生成有事实依据（grounded）的完整回答。"
explain: "## 解决什么问题\n\n小语言模型（SLM）受限于参数记忆容量，在需要最新事实或精确数值计算的问答中极易产生幻觉。通过高质量工具调用轨迹微调，小模型也能在回答前先查证或计算，显著提升可靠性。\n\n## 核心特性\n\n- **17,451 条结构化轨迹**：覆盖 20 个主题，每条样本都包含“用户提问 → 搜索 / 计算 / 二者结合 → 完整有据回答”的完整链路。\n- **专为 SLM 优化**：聚焦最通用的两类 grounding 工具（搜索 + 计算器），减少小模型学习负担。\n- **标准开源格式**：支持 Hugging Face `datasets`、Pandas、Polars 与 Croissant 直接加载。"
usage: "## 适合谁\n\n端侧小模型（SLM）微调开发者、工具调用（Tool Use）与防幻觉研究团队。\n\n## 如何上手\n\n1. 查看数据集卡片与字段格式：[huggingface.co/datasets/TinyNX/GroundInstruct](https://huggingface.co/datasets/TinyNX/GroundInstruct)。\n2. 使用 `load_dataset(\"TinyNX/GroundInstruct\")` 直接载入到 SFT 训练管线。"
---
