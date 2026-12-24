---
slug: "kestriq-unity"
term: "Kestriq-Unity"
date: "2026-12-24T20:32+08:00"
source: "hf"
score: 0.72
url: "https://huggingface.co/KestriqAi/Kestriq-Unity-12G-GGUF"
locale: "zh"
excerpt: "Kestriq-Unity 是 Kestriq AI 基于 Qwen3-8B 微调的开源（Apache 2.0）Unity 工程助手，支持工具调用，以 GGUF 量化版本发布，面向 10–16 GB 显存的 GPU，可配合 Kestriq AI 在本地运行。"
intro: "**Kestriq-Unity** 是 Kestriq AI 推出的 Unity 工程助手模型系列。Hugging Face 上的 [KestriqAi/Kestriq-Unity-12G-GGUF](https://huggingface.co/KestriqAi/Kestriq-Unity-12G-GGUF) 模型卡写道：“**Kestriq-Unity-12G** is an open **Apache 2.0** Unity engineering assistant fine-tuned from `Qwen/Qwen3-8B` for **Kestriq AI**.”（Kestriq-Unity-12G 是为 Kestriq AI 从 Qwen3-8B 微调的开源 Apache 2.0 Unity 工程助手。）\n\n同一时间还发布了更小的 [KestriqAi/Kestriq-Unity-Lite-GGUF](https://huggingface.co/KestriqAi/Kestriq-Unity-Lite-GGUF)。12G 版本提供 Q5_K_M 和 Q6_K 两种量化，模型卡称两者都被设计为在 16k `q8_0` 上下文下占用不到 8.5 GB 显存，为 Unity 编辑器和打开的 3D 场景留出空间。"
explain: "## 版本与显存\n\n| Ollama 标签 | 量化 | 大小 | 显存（16k q8_0） | 基准 | 推荐 GPU |\n|---|---|---:|---:|---|---|\n| `kestriqai/unity-12g`（默认） | Q5_K_M | 5.45 GB | 6,846 MB | 96.9%（31/32） | 10–14 GB 显存 |\n| `kestriqai/unity-12g:q6_k` | Q6_K | 6.26 GB | 7,600 MB | 100.0%（32/32） | 15–16 GB 以上显存 |\n\n模型卡称，在 NVIDIA L4 上 Q5_K_M 约 31.5 tok/s，Q6_K 约 28.4 tok/s。模型支持英语和俄语，界面和工具约定为英语。\n\n## 基准\n\n模型卡报告了其自建的 “Kestriq Benchmark v1”（32 个任务）成绩：\n\n- Q6_K：100.0%（32/32），比未微调的 `qwen3:8b` 高 59.4 个百分点。\n- 默认 Q5_K_M：96.9%（31/32），并在真实的 Unity 6000.5.10f1 端到端测试中 11/11 通过，用时 167.4 秒。\n- 对照：未微调的 `qwen3:14b` 为 53.1%，`qwen3:8b` 为 40.6%，`qwen3:4b` 为 28.1%；Kestriq-Unity-Lite（Q4_K_M）为 84.4%。\n\n这些数字来自项目自己的基准，并非第三方评测。标签包括 unity-6、unity-2022.3、tool-calling、gguf 和 ollama。"
usage: "## 适合谁\n\n使用 Unity 开发游戏、并希望在 10–16 GB 显存 GPU 上本地运行编码助手的开发者。\n\n## 如何开始\n\n1. 通过 Ollama 获取：`ollama pull kestriqai/unity-12g`（默认 Q5_K_M），或 `ollama pull kestriqai/unity-12g:q6_k`。\n2. 在 LM Studio 或 llama.cpp 中，从 [Hugging Face 仓库](https://huggingface.co/KestriqAi/Kestriq-Unity-12G-GGUF) 下载 GGUF 文件，设置 `num_ctx = 16384`，并把 Kestriq AI 指向 `http://127.0.0.1:1234/v1`。\n3. 模型卡提醒，在 Ollama 0.40.x 上建议使用 Kestriq AI 内置的 Ollama 适配器，以避免多操作批处理 schema 上的 GBNF 键排序问题。"
---
