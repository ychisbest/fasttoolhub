---
slug: "yuzu-tts-mini"
term: "Yuzu-TTS Mini"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.62
url: "https://huggingface.co/Sxlo777/Yuzu-TTS-Mini"
locale: "zh"
excerpt: "Yuzu-TTS Mini"
intro: "**Yuzu-TTS Mini** 是一个小型英语语音合成模型，模型文件小于 9 MB。模型页为 [huggingface.co/Sxlo777/Yuzu-TTS-Mini](https://huggingface.co/Sxlo777/Yuzu-TTS-Mini)。雷达记录显示，该模型创建于 2026 年 12 月 26 日，并称权重约 8.21 MB。\n\n作者写道：“My first text-to-speech model, trained from scratch on one RTX 2070.”并说明：“I wanted to see what a small model could learn from one real person reading aloud, with no TTS teacher. This is the version I chose by listening.”页面称：“Yuzu generates 24 kHz mono English speech on a CPU. It has one fixed voice and takes written text as input. It needs no reference recording.”"
explain: "## 模型特点\n\nYuzu 在 CPU 上生成 24 kHz 单声道英语语音，只有一个固定声音，输入是书面文本，不需要参考录音。模型文件小于 9 MB；Python、PyTorch、NumPy 和词典会占用额外空间。ZIP 包含推理代码、权重、发音词典和示例。代码和权重采用 Apache 2.0，词典另有 CC BY 4.0 署名，见 NOTICE。\n\n## 试听\n\n页面提供四个样本，全部是模型输出。最后两个使用相同权重，但音频设置不同。作者说明，两者在较高音的元音上仍有沙哑的边缘。"
usage: "## 适合谁\n\n想在 CPU 上试用小型英语语音合成模型的开发者。\n\n## 如何开始\n\n1. 从 [模型页](https://huggingface.co/Sxlo777/Yuzu-TTS-Mini) 下载包含代码和权重的 ZIP。\n2. 解压后，在包含 `yuzu_tts.py` 的文件夹中打开终端。\n3. 在新的 Python 3.12 环境中安装依赖并运行脚本，传入要朗读的文本。\n4. 先试听页面样本，了解音质。"
---
