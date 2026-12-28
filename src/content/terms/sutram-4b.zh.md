---
slug: "sutram-4b"
term: "Sutram-4B"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.64
url: "https://huggingface.co/HariGovind777/Sutram-4B"
locale: "zh"
excerpt: "是一个在……之上训练的 4-bit QLoRA 适配器"
intro: "**Sutram-4B** 是一个 LoRA 适配器，用来把喀拉拉地区口语化的罗马字马拉雅拉姆语（Manglish）翻译成英语。模型页为 [huggingface.co/HariGovind777/Sutram-4B](https://huggingface.co/HariGovind777/Sutram-4B)。雷达记录显示，该模型创建于 2026 年 12 月 25 日（北京时间）。\n\n模型页说明：“Sutram-4B targets Malayalam-English (ml-Latn Manglish) — colloquial Romanized Malayalam mixed with English as spoken and texted across Kerala. It is not Malaysian English.”并写道，Sutram-4B（v2，125 MB LoRA safetensors）是在 `sarvamai/sarvam-translate`（4B，Gemma-3 架构）之上训练的 4-bit QLoRA 适配器。"
explain: "## 翻译对象\n\n适配器针对真实的喀拉拉 WhatsApp 和口语 Manglish，包括元音省略、喀拉拉俚语、讽刺、习语，以及句子中间切换到英语的情况。它也处理较长的混合文字马拉雅拉姆语和 Manglish 文档，目标是译成自然英语，并做到 0.00% 的重复循环。页面建议把适配器与 MIT 许可的防循环分块和重试封装一起使用，该封装位于 Harigovind777/sutram。\n\n## 评测\n\n页面称，评测在 Kaggle 的 NVIDIA T4 16 GB 上进行，使用严格无泄漏的 50 句黄金 Manglish 基准，以及 5 段较长的混合文字压力段落。原始 sarvam-translate 在黄金集上的 chrF++ 为 21.39、BLEU 为 3.42。Sutram-4B v2 加上封装后，黄金集 chrF++ 为 37.33，提高 15.94；BLEU 为 19.77。长文本压力测试中，原始模型的重复循环为 20.00%，加上封装后为 0.00%。"
usage: "## 适合谁\n\n需要把喀拉拉 Manglish 或混合文字马拉雅拉姆语译成英语的用户，以及研究低资源翻译适配器的开发者。\n\n## 如何开始\n\n1. 打开 [模型页](https://huggingface.co/HariGovind777/Sutram-4B)。\n2. 加载基础模型 sarvam-translate 和 Sutram-4B 适配器。\n3. 对长文本使用页面推荐的防循环封装。\n4. 抽查译文，确认俚语和语码转换是否处理正确。"
---
