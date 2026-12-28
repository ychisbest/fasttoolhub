---
slug: "lingoboard"
term: "Lingoboard"
date: "2026-12-28T12:32+08:00"
source: "hf"
score: 0.68
url: "https://huggingface.co/carneasado/lingoboard-26m"
locale: "zh"
excerpt: "Lingoboard 是一款 100% 离线、注重隐私的 iOS 自定义键盘。"
intro: "**Lingoboard** 是一款完全离线的 iOS 自定义键盘，用端侧语言模型为多种拉丁字母语言做自动纠错和补全。模型页为 [huggingface.co/carneasado/lingoboard-26m](https://huggingface.co/carneasado/lingoboard-26m)。雷达记录显示，该模型创建于 2026 年 12 月 24 日（北京时间）。\n\n模型页写道：“Lingoboard is a 100% offline, privacy-first (RequestsOpenAccess = false) iOS custom keyboard that autocorrects and autocompletes natural texting across 8 Latin-script languages with equal priority: English, Spanish, French, Portuguese, Italian, Roman Urdu, Hinglish, and Arabizi (Gulf, Egyptian, Levantine, Maghrebi).”（Lingoboard 是一款 100% 离线、注重隐私的 iOS 自定义键盘，对 8 种拉丁字母语言以同等优先级进行自然输入的自动纠错和补全。）源码和 iOS 应用在 [github.com/Archdiner/lingoboard](https://github.com/Archdiner/lingoboard)。"
explain: "## 模型\n\n模型页标题为 “Lingoboard 26.5M (8-Language On-Device Texting Causal LM)”。架构是仅解码器 Transformer，使用 RoPE、SwiGLU、RMSNorm 和共享嵌入，参数量为 26,485,248。分词器是 3,072 词表的字节级 BPE。训练目标是普通的下一个 token 交叉熵，没有使用 RLHF 或 GRPO。\n\n## 端侧文件\n\n仓库包含 6 位分组通道调色板化的 Core ML 模型，作为默认发布版本，适用于 iOS 18 及以上；另有 INT8 的 Core ML 模型，适用于 iOS 17 及以上。词表使用内存映射的 trie，包含 107,949 个词。\n\n## 隐私\n\n页面特别注明 `RequestsOpenAccess = false`，并称键盘 100% 离线。这意味着键盘不请求完全访问权限，输入处理留在设备上。"
usage: "## 适合谁\n\n希望在 iPhone 上离线输入英语、西班牙语、法语、葡萄牙语、意大利语、罗马乌尔都语、Hinglish 或 Arabizi 的用户，以及研究端侧键盘模型的开发者。\n\n## 如何开始\n\n1. 查看 [模型页](https://huggingface.co/carneasado/lingoboard-26m) 和 [GitHub 仓库](https://github.com/Archdiner/lingoboard)。\n2. 按仓库说明安装 iOS 键盘。\n3. 在系统键盘设置中启用 Lingoboard，并确认它不需要完全访问权限。"
---
