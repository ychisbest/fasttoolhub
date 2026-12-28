---
slug: "g2-pico"
term: "G2-pico"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.6
url: "https://huggingface.co/AZERDSQ/G2-pico-base"
locale: "zh"
excerpt: "一个 2000 万参数的仅解码器模型，从 6000 万参数的 G2-nano-base 做 logit 蒸馏得到。"
intro: "**G2-pico** 是一个 2000 万参数的仅解码器语言模型，从 6000 万参数的 G2-nano-base 蒸馏而来。模型页为 [huggingface.co/AZERDSQ/G2-pico-base](https://huggingface.co/AZERDSQ/G2-pico-base)。雷达记录显示，该模型创建于 2026 年 12 月 25 日。\n\n模型页写道：“A 20M-parameter decoder-only model logit-distilled from the 60M G2-nano-base on a single 8GB NVIDIA Jetson. Base completion checkpoint.”并说明：“G2-pico-base is the 20M sibling of G2-nano, obtained by logit distillation from our own G2-nano-base. This is a capacity experiment: base checkpoint for text completion, not a chat model.”"
explain: "## 定位\n\n页面称这是一次容量实验，发布的是用于文本补全的基础检查点，不是聊天模型。对话用途应使用 G1-nano-instruct。另有指令微调版本 G2-pico-instruct，但页面说明在 2000 万参数下，聊天内容仍然非常有限。\n\n## 评测\n\n它是 G2-nano-base 的三分之一大小的同类模型，使用相同的分词器和 Llama 风格架构。在标准的 7 项任务套件上，这个基础模型的 mean_7 为 37.02%，6000 万参数的教师模型为 42.13%。页面还提到一个内部的基准调优检查点达到 42.20%，但它没有公开，也不是零样本比较。\n\n## 架构\n\n架构是 Llama 风格的仅解码器 Transformer，参数量为 19,995,210，共 10 层，隐藏维度 320，使用 GQA、RoPE、SwiGLU 和 RMSNorm，上下文长度为 2048 token。"
usage: "## 适合谁\n\n研究小模型蒸馏和文本补全的开发者与研究者。\n\n## 如何开始\n\n1. 打开 [模型页](https://huggingface.co/AZERDSQ/G2-pico-base)。\n2. 将它作为文本补全的基础模型使用，而不是聊天模型。\n3. 对比教师模型 G2-nano-base 的评测结果时，注意两者参数规模不同。"
---
