---
slug: "muse-glimmer-1-5"
term: "Muse Glimmer 1.5"
date: "2026-12-21T12:32+08:00"
source: "x+hf"
score: 0.94
url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B"
locale: "zh"
excerpt: "Meta Superintelligence Labs 于 2026 年 12 月 18 日以 Apache 2.0 协议开源 Muse Glimmer 1.5（meta-models/Muse-Glimmer-1.5-30B）：约 29.6B 稠密多模态模型（含视觉编码器），支持文本+图像+视频输入与 1M+ 上下文，同时提供 BF16/INT4/NVFP4 权重，在 HF 趋势榜与 X 上引发广泛本地部署讨论。"
intro: "**Muse Glimmer 1.5** 是 **Meta Superintelligence Labs** 于 **2026 年 12 月 18 日** 以 **Apache 2.0** 协议开源的约 **30B 稠密多模态大模型**（Hugging Face 仓库 `meta-models/Muse-Glimmer-1.5-30B`）。\n\n该模型原生支持文本、图像与视频输入，提供超过 **100 万 token** 的上下文窗口，并同步放出 BF16、INT4、NVFP4 等多精度权重与 GGUF 版本，迅速成为本地部署与单卡多模态推理社区的热门模型。"
explain: "## 解决什么问题\n\n长期以来，同时具备视频理解、1M 级超长上下文、宽松商用协议（Apache 2.0）且能在单张消费级或专业卡本地运行的开源稠密模型非常稀缺。Muse Glimmer 1.5 将这几项关键能力压缩到了 ~30B 参数量级。\n\n## 核心特性\n\n- **Apache 2.0 宽松开源协议**：支持商业化集成、微调与二次分发，无额外使用条款限制。\n- **全模态输入**：支持文本、图像与视频理解，内置约 1.8B 视觉编码器。\n- **1M+ 上下文窗口**：适用于长视频理解、长文档问答与复杂本地 Agent 任务。\n- **多精度权重开箱即用**：官方与社区同步提供 BF16、INT4、NVFP4 以及 GGUF 量化权重，24GB 显存显卡即可通过量化运行本地推理。"
usage: "## 适合谁\n\n希望在本地工作站或私有云上运行可商用、支持图像与视频理解的 30B 级多模态模型的开发者与企业。\n\n## 如何上手\n\n1. 访问 Hugging Face 模型集合 [Muse Glimmer 1.5 Collection](https://huggingface.co/collections/meta-models/muse-glimmer-15) 与主权重库 [Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)。\n2. 参考仓库内的 `GETTING_STARTED.md` 配置推理引擎，或直接拉取官方/Unsloth 提供的 GGUF / INT4 / NVFP4 权重。\n3. 针对本地显存大小合理设置上下文长度与 KV Cache 预算。"
---
