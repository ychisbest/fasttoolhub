---
slug: "xlaw-jp-4b"
term: "XLaw-JP-4B"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.82
url: "https://x.com/andrew_tokyo_/status/2136284152802763145"
locale: "zh"
excerpt: "我们发布了专门面向日本法律的小型模型“XLaw-JP-4B”。"
intro: "**XLaw-JP-4B** 是 X-Law Inc. 发布的面向日本法律的小型开放模型，模型页面为 [huggingface.co/X-LawJapan/xlaw-jp-4b](https://huggingface.co/X-LawJapan/xlaw-jp-4b)。2026 年 12 月 25 日（UTC），X 用户 @andrew_tokyo_ 发帖：“日本法に特化した小型モデル「XLaw-JP-4B」を公開しました。”（我们发布了专门面向日本法律的小型模型“XLaw-JP-4B”。）帖子列出：模型大小 2.8GB，可在笔记本电脑上运行，采用 Apache 2.0 许可证并支持 Ollama；结合检索后，在未用于训练的 2024–26 年司法考试短答式中，四次运行的平均分全部超过合格线；含检索的 API 每次约 3 日元。帖子注明“※法的助言ではありません”（并非法律建议）。\n\n模型卡说明，它由 [XLaw-JP-27B](https://huggingface.co/X-LawJapan/xlaw-jp-27b) 蒸馏到 [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B)，以 Q4_K_M 量化后为 2.8 GB，大小约为 27B 模型的七分之一。"
explain: "## 评测\n\n模型卡给出了司法考试短答式（满分 175 分）的结果，为四次运行的平均值，2024–2026 年的考试均未参与训练：\n\n- 使用更大检索（约 1.7 倍）时，XLaw-JP-4B 在 2024、2025、2026 年分别为 96.8、97.0、109.5 分，合格线分别为 93、81、99 分。\n- 使用标准检索时分别为 84.5、90.3、99.8 分；未调优的 Qwen3.5-4B 分别为 68.3、73.8、69.0 分。\n- Q4_K_M GGUF 版本在更大检索下分别为 85.0、95.8、99.0 分。\n\n## 文件与使用\n\n仓库根目录是合并后的 bf16 权重（约 9 GB），`release/` 目录包含清单、SHA256 校验和训练配置。模型卡说明，检查点保留了基础模型的视觉语言布局，但视觉部分未被评估，建议作为纯文本模型使用，例如在 vLLM 中加 `--language-model-only`。GGUF 版本可用于 llama.cpp 和 Ollama。另有网页服务和 OpenAI 兼容 API（模型名 `xlaw-jp-4b`），内置对现行法条、判例、指南和市町村条例的检索。"
usage: "## 适合谁\n\n研究日本法律问答、希望在本地笔记本上运行小型法律模型的开发者和研究者。输出不构成法律建议。\n\n## 如何开始\n\n1. 打开 [模型页面](https://huggingface.co/X-LawJapan/xlaw-jp-4b) 查看模型卡和许可证。\n2. 如需本地运行，可使用 GGUF 版本配合 llama.cpp 或 Ollama。\n3. 结合法条和判例检索使用，模型卡显示检索规模会影响成绩。\n4. 也可以通过 x-law.jp 的网页服务或 API 试用。"
---
