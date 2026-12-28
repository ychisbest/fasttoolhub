---
slug: "lingoboard"
term: "Lingoboard"
date: "2026-12-28T12:32+08:00"
source: "hf"
score: 0.68
url: "https://huggingface.co/carneasado/lingoboard-26m"
locale: "en"
excerpt: "Lingoboard is a 100% offline, privacy-first (RequestsOpenAccess = false) iOS custom keyboard"
intro: "**Lingoboard** is a fully offline iOS custom keyboard that uses an on-device language model to autocorrect and autocomplete several Latin-script languages. The model page is [huggingface.co/carneasado/lingoboard-26m](https://huggingface.co/carneasado/lingoboard-26m). The radar record shows the model was created on December 24, 2026 (Beijing time).\n\nThe model page says: \"Lingoboard is a 100% offline, privacy-first (RequestsOpenAccess = false) iOS custom keyboard that autocorrects and autocompletes natural texting across 8 Latin-script languages with equal priority: English, Spanish, French, Portuguese, Italian, Roman Urdu, Hinglish, and Arabizi (Gulf, Egyptian, Levantine, Maghrebi).\" Source code and the iOS app are at [github.com/Archdiner/lingoboard](https://github.com/Archdiner/lingoboard)."
explain: "## Model\n\nThe model page is titled \"Lingoboard 26.5M (8-Language On-Device Texting Causal LM)\". The architecture is a decoder-only Transformer with RoPE, SwiGLU, RMSNorm and tied embeddings, with 26,485,248 parameters. The tokenizer is a 3,072-vocab byte-level BPE. The training objective is plain next-token cross-entropy, with no RLHF or GRPO.\n\n## On-device files\n\nThe repository includes a 6-bit grouped-channel palettized Core ML model as the shipping default for iOS 18 and later, and an INT8 Core ML model for iOS 17 and later. The vocabulary uses a memory-mapped trie with 107,949 words.\n\n## Privacy\n\nThe page specifically notes `RequestsOpenAccess = false` and calls the keyboard 100% offline. That means the keyboard does not request full access, and input handling stays on the device."
usage: "## Who it is for\n\nPeople who want offline typing on iPhone in English, Spanish, French, Portuguese, Italian, Roman Urdu, Hinglish or Arabizi, and developers studying on-device keyboard models.\n\n## How to start\n\n1. See the [model page](https://huggingface.co/carneasado/lingoboard-26m) and the [GitHub repository](https://github.com/Archdiner/lingoboard).\n2. Install the iOS keyboard as the repository describes.\n3. Enable Lingoboard in the system keyboard settings, and confirm that it does not need full access."
---
