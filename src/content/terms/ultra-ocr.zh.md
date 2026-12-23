---
slug: "ultra-ocr"
term: "Ultra OCR"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.74
url: "https://x.com/sid_mnk/status/2135803815790313638"
locale: "zh"
excerpt: "Ultra OCR 是 Pulse Labs 发布的旗舰文档 OCR 模型，按阅读顺序返回页面上的每个词，并附带置信度分数和在页面上的位置。"
intro: "**Ultra OCR** 是 Pulse AI Labs 发布的旗舰 OCR 模型。发布帖写道：“Today we're releasing Ultra OCR, the flagship OCR model from @Pulse__AI Labs, and with it our new word-level bounding boxes across the Pulse API.”\n\nPulse Labs 的工程页面介绍，这个旗舰 OCR 模型按阅读顺序返回检测到的每个词，并附带它在页面上的位置和置信度分数。博客补充说，Ultra OCR 为页面上的每个词返回三样东西：文本、置信度分数，以及原图中的四个角点。"
explain: "## 为什么需要词级位置\n\n博客解释，审核人员点击抽取出的值时，应该能定位到它来自的那处墨迹；生成答案中的引用应当高亮它所引用的词；涂黑应当只覆盖名字本身。这些都依赖于贴合单词的框。\n\n## 基准结果\n\nPulse Labs 在四组基准上比较了 Ultra OCR 与来自 Reducto、Extend 和 LlamaParse 的七种配置：\n\n- 四组平均分 89.64，在八种配置中排名第一，第二名 Reducto R1 (Citations) 为 88.07\n- 多语言 PDF（406 页）：定位词召回率 90.29%\n- CORD v2 小票（100 张）：94.06%\n- GNHK 手写（172 页）：79.10%\n- ParseBench-1（506 份文档）：所需文本覆盖率 95.10%\n- 当一个词只有在文本完全正确且框与参考框重叠至少 0.75 时才算正确，Ultra OCR 找回了 67.76% 的词，下一名为 53.99%\n\n## 使用方式\n\n博客称，词级边界框是 V2 API 中 Parse 请求的一个简单参数。"
usage: "## 适合谁\n\n需要从文档、小票或手写材料中抽取文字，并要求结果能定位回原页面的企业和开发者。\n\n## 如何开始\n\n1. 查看 [Ultra OCR 工程页面](https://engineering.runpulse.com/ultra-ocr)，了解基准结果和示例。\n2. 阅读 [介绍博客](https://www.runpulse.com/blog/introducing-ultra-ocr)，了解词级位置的用途。\n3. 通过 Pulse API 使用：博客说明词级边界框是 V2 API 中 Parse 请求的一个参数，具体参数请查阅 Pulse 文档。"
---
