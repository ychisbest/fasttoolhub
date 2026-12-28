---
slug: "jjamtong-10b"
term: "JjamTong-10B"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.64
url: "https://huggingface.co/nextsideai/JjamTong-10B-v1-1225"
locale: "zh"
excerpt: "韩语军营或食堂俚语，指把完全不相关的剩菜倒进同一个桶里。"
intro: "**JjamTong-10B** 是 nextsideai 发布的实验性混合语言模型，名称来自韩语“짬통”，字面意思是剩菜桶。模型页为 [huggingface.co/nextsideai/JjamTong-10B-v1-1225](https://huggingface.co/nextsideai/JjamTong-10B-v1-1225)。雷达记录显示，该模型创建于 2026 年 12 月 26 日。\n\n模型页解释：“짬통 (JjamTong, lit. \"Slop Bucket\") — Korean barracks/cafeteria slang for the single bucket where leftovers from completely unrelated dishes get tossed together.”雷达记录将其概括为约 101 亿参数的混合模型，名称指跨模型家族拼接。"
explain: "## 结构\n\n模型页称，JjamTong-10B-v1-1225 没有从单一稠密模型纵向复制层，而是保留未经裁剪的 42 层 `google/gemma-4-E4B-it` 主干，并在全部 21 个偶数层上横向接入来自 `Qwen/Qwen4-35B-A3B` 的 672 个稀疏软件工程专家，以及来自 `thinkingmachines/Inkling-2-Mini-Base` 的 336 个稀疏推理/工程专家。页面标题还标注 Tri-Strata-10.1B-A4.4B。\n\n这些部分统一为 4-bit Walsh-Hadamard MXINT4，并在单张 8 GB AMD Radeon RX 7600 上以 5.07 GB 峰值预留显存运行，也可以在任意 NVIDIA CUDA GPU 上运行。\n\n## 实验性质\n\n页面警告，这是受硬件限制的实验版本。由于检查点是在单张 8 GB 消费级显卡的限制下构建的，需要 4-bit 压缩、把词表从 262,144 裁剪到 65,536、只采集部分捐赠专家，以及大约 100 步的对齐预算，因此尚未恢复相对于未修改的全精度上游模型的全部保真度和对齐损失。"
usage: "## 适合谁\n\n研究模型拼接、专家混合和低显存量化的开发者与研究者。\n\n## 如何了解\n\n1. 打开 [模型页](https://huggingface.co/nextsideai/JjamTong-10B-v1-1225)。\n2. 查看它如何把 Gemma、Qwen 和 Inkling 的部分组合在一起。\n3. 阅读实验版本的限制说明，再决定是否用于评估。"
---
