---
slug: "night-heron"
term: "Night Heron"
date: "2026-12-24T04:32+08:00"
source: "sitemap"
score: 0.62
url: "https://www.rime.ai/labs/night-heron"
locale: "zh"
excerpt: "Night Heron 是 Rime 开源的英语神经符号文本规范化系统，结合有限状态语法、约束规则和一个紧凑的神经模型，根据句子上下文把数字、缩写和代码转换成正确的读法。"
intro: "**Night Heron** 是 Rime 的文本规范化系统。Rime Labs 的文章介绍：“Night Heron is Rime's neurosymbolic text normalization system, designed to resolve ambiguous numerical expressions, abbreviations, and codes from sentence context while ensuring that every output is a valid reading of the written text.”\n\n文章解释，文本转语音（TTS）需要先把数字、缩写等改写成口语形式，这一过程称为文本规范化。例如 “400m” 在 “She won the 400m freestyle.” 中读作“四百米”，在 “The merger is valued at 400m.” 中则读作“四亿”。文章称，Rime 正在开源英语系统。"
explain: "## 工作流程\n\n规范化一个片段分为四个阶段，其中三个是符号阶段，一个是神经阶段：\n\n- 带权有限状态语法枚举片段可能的读法，并传递权重最高的若干个\n- 规则移除不可能成立或误读书写形式的读法，例如 2023 年没有 2 月 29 日\n- 当剩下多个读法时，一个 6,800 万参数的编码器阅读整个句子并选出一个\n- 语法按语言惯例把选定的读法拼写成文字\n\n文章指出，神经模型选择的是“读法”（带类型的含义），而不是直接生成文字，因此不会引入错误的数字或单位。大多数片段在约束之后只剩一个读法，会跳过评分模型。\n\n## 基准结果\n\n文章称，在三个公开英语基准上，Night Heron 完全读对的句子比三个广泛使用的开源规范化系统中最强的一个多 9 到 35 个百分点，每句中位耗时 3.7 ms。三个基准为 Google text normalization data、PolyNorm-Bench 和 Yomiwake。\n\n## 开源内容\n\n- night-heron：Rust 运行时，包括解析器、带类型的结构、约束程序、评分模型集成、命令行工具以及英语语法\n- openfst-rs：OpenFst 的安全 Rust 绑定，采用 Apache-2.0 许可证\n- 英语片段评分模型：导出为 ONNX，与发布的语法配套"
usage: "## 适合谁\n\n开发文本转语音系统的工程师，以及处理数字、缩写规范化的 NLP 开发者。\n\n## 如何开始\n\n1. 阅读 [Rime Labs 的 Night Heron 文章](https://www.rime.ai/labs/night-heron)，了解系统设计和基准结果。\n2. 通过文章中的链接找到 night-heron 仓库、openfst-rs 和评分模型。\n3. 按仓库 README 完成安装，使用命令行工具，并复现文章中的基准。文章提到，可以单独使用语法（在 CPU 上运行，无需神经推理），也可以使用完整系统。"
---
