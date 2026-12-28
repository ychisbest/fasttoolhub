---
slug: "longtail-tts"
term: "LongTail-TTS"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.86
url: "https://x.com/MaxForAI/status/2136217934536249356"
locale: "zh"
excerpt: "日本 AI 公司 Sakana AI 发布了一款专门针对日语的语音合成模型，名为 LongTail-TTS。"
intro: "**LongTail-TTS** 是 Sakana AI 发布的日语语音合成（TTS）模型，重点解决书面日语的读音问题。项目页为 [pub.sakana.ai/j-tts](https://pub.sakana.ai/j-tts/)，标题是 “TTS Learns from Speech, So It Misreads Writing”（TTS 从口语中学习，因此会读错书面语）。2026 年 12 月 25 日（北京时间），X 用户 @MaxForAI 发帖介绍：“日本AI公司 @SakanaAILabs 刚刚发布了一款专门针对日语的语音合成模型，叫LongTail-TTS。”\n\nSakana AI 的项目页说明：它公开了擅长朗读书面语的日语 TTS 模型权重，以及按词语在口语转写中的出现频率来评估读音的基准 **SpeechFreq-Yomi**。项目页列出的作者为 Hikaru Asano（东京大学、Sakana AI）、Yotaro Kubo 和 So Kuroki（Sakana AI），发布时间为 2026 年 12 月。"
explain: "## 问题：口语与书面语的差异\n\n项目页解释，TTS 从口语中学习读音，但实际朗读的往往是新闻、书籍和网页文章等书面语。日语中同一个汉字会因组合或语境而有不同读法，缺少语音例子时很难仅凭字形推断读音。@MaxForAI 的帖子称，Sakana AI 统计了 24.7 万小时的日语播客，发现书面语中约 23 万种汉字词里有 51.1% 在这些播客转写中一次也没有出现。帖子还举了一个例子：「生ビールを片手に、生い立ちと生涯を語る、生粋の江戸っ子。」，一句话里四个「生」有四种读法。\n\n## 方法：HTR Dataset\n\n项目页说明，研究者用可以指定ルビ（注音假名）的教师模型，为包含这类词语的句子合成了 13.9 万小时的语音，构建了 HTR（HardToRead）Dataset。把这些合成语音加入真实语音，并以不带注音的文本作为输入训练 TTS 后，在用于统计频率的真实语音转写中从未出现过的词语上，正答率从 50.0% 提升到 92.0%。@MaxForAI 的帖子称，他们整理了 12.6 万组词语及读音，合成了 5930 万条语音数据；训练所用的底座是 1.7B 参数的 Qwen3-TTS。\n\n## 评测结果\n\n- 项目页称，在常用汉字读音上达到 95.6%，高于参与比较的现有 TTS。\n- @MaxForAI 的帖子称，LongTail-TTS 在 SpeechFreq-Yomi 上以 96.6% 的准确率排名第一，第二名 Gemini 3.8 Flash TTS 为 94.2%；在专门考察难词的 150 道题上，LongTail-TTS 为 92.0%，Gemini 3.8 Flash TTS 为 77.3%。\n- 项目页提供论文、模型权重、基准数据和推理与评测代码的入口。\n\n雷达记录还提到，权重已公开，但生成的语音不可商用；这一点应以模型页面的许可证为准。"
usage: "## 适合谁\n\n需要朗读日语文章、新闻或书籍的开发者和研究者，尤其关心汉字词读音准确性的用户。\n\n## 如何了解\n\n1. 打开项目页 [pub.sakana.ai/j-tts](https://pub.sakana.ai/j-tts/)，试听包含「村社」「書留」「通詞」等词的对比示例。\n2. 通过页面上的入口获取模型权重、SpeechFreq-Yomi 基准数据和推理代码。\n3. 在自己的日语文本上测试读音，尤其是书面语中常见、口语中少见的汉字词。\n4. 商用前查看模型许可证。"
---
