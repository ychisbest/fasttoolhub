---
slug: "yuzu-tts-mini"
term: "Yuzu-TTS Mini"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.62
url: "https://huggingface.co/Sxlo777/Yuzu-TTS-Mini"
locale: "en"
excerpt: "Yuzu-TTS Mini"
intro: "**Yuzu-TTS Mini** is a small English text-to-speech model whose model file is under 9 MB. The model page is [huggingface.co/Sxlo777/Yuzu-TTS-Mini](https://huggingface.co/Sxlo777/Yuzu-TTS-Mini). The radar record shows the model was created on December 26, 2026, and says the weights are about 8.21 MB.\n\nThe author writes: \"My first text-to-speech model, trained from scratch on one RTX 2070.\" and explains: \"I wanted to see what a small model could learn from one real person reading aloud, with no TTS teacher. This is the version I chose by listening.\" The page says: \"Yuzu generates 24 kHz mono English speech on a CPU. It has one fixed voice and takes written text as input. It needs no reference recording.\""
explain: "## Model traits\n\nYuzu generates 24 kHz mono English speech on a CPU. It has one fixed voice and takes written text as input, and needs no reference recording. The model file is under 9 MB; Python, PyTorch, NumPy and the dictionary take additional space. The ZIP includes the inference code, weights, pronunciation dictionary and examples. The code and weights use Apache 2.0. The dictionary has separate CC BY 4.0 attribution in NOTICE.\n\n## Listening\n\nThe page provides four samples, all model outputs. The last two use the same weights with different audio settings. The author notes that both still have a scratchy edge on higher-pitched vowels."
usage: "## Who it is for\n\nDevelopers who want to try a small English text-to-speech model on a CPU.\n\n## How to start\n\n1. Download the ZIP with code and weights from the [model page](https://huggingface.co/Sxlo777/Yuzu-TTS-Mini).\n2. Extract it and open a terminal in the folder containing `yuzu_tts.py`.\n3. In a fresh Python 3.12 environment, install the requirements and run the script with the text to speak.\n4. Listen to the page samples first to judge the audio quality."
---
