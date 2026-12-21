---
slug: "obviousqa"
term: "ObviousQA"
date: "2026-12-22T00:32+08:00"
source: "hf"
score: 0.84
url: "https://huggingface.co/datasets/Heronetic/ObviousQA"
locale: "zh"
excerpt: "Hugging Face 新上线评测基准 Heronetic/ObviousQA（12 月 19 日发布，Apache-2.0）：包含 800 道测试题与 2,476 道训练题，覆盖 8 个子集与 15 个主题，专测那些对人类显而易见却频频难倒小语言模型的常识题。"
intro: "**ObviousQA**（`Heronetic/ObviousQA`）是由 Heronetic LLC（Marissa Tanner）于 2026 年 12 月 19 日在 Hugging Face 开源的评测与训练数据集（Apache-2.0 协议）。\n\n它专门收集“客观上显而易见、却经常把小语言模型（SLM）难住”的问题，包含 **800 道测试题**与 **2,476 道训练题**，覆盖 8 个子集与 15 个主题。"
explain: "## 解决什么问题\n\n许多小模型在主流学术榜单上刷分很高，但在面对人类一眼就能答对的常识推理或直觉问题时却频频翻车。ObviousQA 提供了一个轻量、透明且直击盲区的评测与诊断基准。\n\n## 核心特性\n\n- **800 测试 + 2,476 训练题**：横跨 8 个子集与 15 个主题，兼顾评测与针对性微调。\n- **Apache-2.0 宽松许可**：支持商业与学术自由使用，并配套排行榜、在线样题与评估脚本。\n- **多任务格式支持**：涵盖问答与多项选择，可直接通过 `datasets` / Polars / Pandas 读取。"
usage: "## 适合谁\n\n模型评测工程师、端侧小模型开发者以及希望快速检验模型常识盲区的研究人员。\n\n## 如何上手\n\n1. 查看基准介绍、榜单与样本：[huggingface.co/datasets/Heronetic/ObviousQA](https://huggingface.co/datasets/Heronetic/ObviousQA)。\n2. 使用 `load_dataset(\"Heronetic/ObviousQA\")` 接入现有评测流水线。"
---
