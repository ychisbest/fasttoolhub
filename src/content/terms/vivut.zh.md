---
slug: "vivut"
term: "ViVút"
date: "2026-12-24T20:32+08:00"
source: "hf"
score: 0.76
url: "https://huggingface.co/qtoan23/ViVut-1.0"
locale: "zh"
excerpt: "ViVút 是开源（Apache 2.0）的越南语 CPU 文字转语音模型：约 90 万参数、3.8 MB，提供 4 种声音，24 kHz 输出并支持流式合成，配有 Python、JavaScript 包以及兼容 OpenAI 和 Google 语音 API 的服务器和 MCP 服务器。"
intro: "**ViVút** 是一个在 CPU 上运行的越南语文字转语音（TTS）模型，Hugging Face 模型页为 [qtoan23/ViVut-1.0](https://huggingface.co/qtoan23/ViVut-1.0)，源码在 [toantranct/vivut-tts](https://github.com/toantranct/vivut-tts)，可在 [vivut.org](https://vivut.org) 的浏览器中试听。模型卡开头写道：“Vietnamese text to speech for the CPU: 0.9 million parameters, 3.8 MB, four voices, 24 kHz, streaming.”（面向 CPU 的越南语文字转语音：90 万参数、3.8 MB、四种声音、24 kHz、流式。）\n\n作者在 X 上发帖：“I open-sourced ViVút: Vietnamese text to speech that runs on your CPU.”（我开源了 ViVút：在你的 CPU 上运行的越南语文字转语音。）模型卡的越南语介绍说，它可以在 CPU 上把越南语文本读成语音，不需要 GPU、API 密钥或网络连接。"
explain: "## 声音\n\n模型提供四种声音：\n\n| 声音 | 说明 |\n|---|---|\n| `mai-anh` | 女声，北部口音 |\n| `duc-tri` | 男声，北部口音 |\n| `kim-thanh` | 女声，南部口音 |\n| `adam` | 男声，南部口音 |\n\n`voices/` 目录中每种声音是一个 224 维向量，另有实验性的语气，以及简短的笑声、叹气和呼吸声。\n\n## 文件与接口\n\n- `vivut-1.0.onnx` 和 `vocab.json`：供 Python 和服务器使用的 32 位浮点模型。\n- `web/`：为浏览器把权重舍入到 12 位和 8 位的版本（`model.bin`，1.1 MB），以及声音和文本处理表。\n- 模型卡提到，还有一个兼容 OpenAI 和 Google 语音 API 的服务器，以及面向 AI 助手的 MCP 服务器。\n\n模型基于 [Chotu-TTS v0.3](https://huggingface.co/KingNish/Chotu-TTS-v0.3) 微调；训练数据是由 VieNeu-TTS v3 Turbo 生成的 59 小时语音。许可证为 Apache 2.0，可用于商业用途。\n\n## 测量结果\n\n模型卡给出 2026 年 12 月 24 日的测量：在 GitHub `ubuntu-latest` 机器的单个 CPU 线程上，ViVút 1.0 的速度约为实时的 190 倍，首个音频输出延迟 5.3 ms；在安静条件下 Whisper large-v3 的音节误识别率为 1.7%，噪声条件下为 7.6%。\n\n模型卡也提醒了局限：\n\n- 只支持越南语，英文单词会用最接近的越南语发音读出。\n- 声音的自然度不如大型模型；语气属于实验功能。\n- 在项目成员参与的小规模盲听中，听者更偏好 VieNeu-TTS v3 Turbo 和 ZeroTTS。\n- 不要用它模仿真实人物或进行欺骗。"
usage: "## 适合谁\n\n需要在本地、离线或低成本环境中把越南语文本转成语音的开发者，包括浏览器端和服务器端应用。\n\n## 如何使用\n\n1. 在 [vivut.org](https://vivut.org) 的浏览器中试听。\n2. Python：`pip install vivut`，然后用 `ViVut().speak(\"Xin chào!\", voice=\"mai-anh\").save(\"chao.wav\")` 生成音频。\n3. JavaScript：`npm install vivut`，加载后调用 `tts.play(...)`（浏览器中需要在用户点击之后播放）。\n4. 服务器和 MCP 服务器的用法见 [文档](https://vivut.org/en/docs/)。"
---
