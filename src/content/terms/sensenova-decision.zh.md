---
slug: "sensenova-decision"
term: "SenseNova Decision"
date: "2026-12-24T00:32+08:00"
source: "x+sitemap"
score: 0.86
url: "https://huggingface.co/sensenova/SenseNova-Decision-4B"
locale: "zh"
excerpt: "SenseNova Decision 是商汤开源的 4B 多模态决策模型，输入文本、图像或视频，直接输出结构化判断，而不是生成长文。"
intro: "**SenseNova Decision** 是商汤（SenseTime）开源的轻量多模态决策模型，模型卡名称为 SenseNova-Decision-4B。X 帖子写道：「商汤悄悄开源了 4B 决策模型 SenseNova Decision：不写长作文，直接毫秒出判断——文本 41ms、视觉 125ms。」\n\n竞品站点 sitemap 新增了 RuntimeWire 文章「SenseTime releases a 4B model that returns decisions, not prose」，文中说商汤发布了 SenseNova-Decision-4B 的权重和推理代码。模型卡 News 写明 2026-12-23 发布。"
explain: "## 它是什么\n\n模型卡介绍：SenseNova Decision 4B 是轻量多模态决策模型，统一了结构化预测、空间定位和时间定位。支持文本、图像和视频输入，上下文最长 256K token，基于 Qwen/Qwen3.5-4B，许可证为 Apache-2.0。\n\n## 支持的任务\n\n- `choice`：文本、图像或视频的多选，输出所选选项及 1 到 255 个候选项的概率分布\n- `noul`：判断陈述真假，输出为真的概率\n- `score`：1 到 10 级有序评分的概率和期望分\n- `bbox`：根据描述在图像中定位物体，输出归一化框坐标\n- `temporal_grounding`：找出视频中事件的开始和结束时间\n\n可用于意图分类、工具路由、证据选择和内容核验。\n\n## 其他公开信息\n\n- 模型卡称 Decision Index 在 Vision Public 上为 79.02，在 4B 量级模型中排名第一\n- GGUF Q8 版本预计占用略高于 6 GB 显存，可在 RTX 3060 8GB 等消费级显卡上本地运行\n- 代码仓库：[OpenSenseNova/SenseNova-Decision](https://github.com/OpenSenseNova/SenseNova-Decision)"
usage: "## 适合谁\n\n需要让智能体快速做选择、打分、审核动作或定位图像和视频内容的开发者。\n\n## 如何开始\n\n1. 打开 [SenseNova-Decision-4B 模型卡](https://huggingface.co/sensenova/SenseNova-Decision-4B)。\n2. 克隆 [OpenSenseNova/SenseNova-Decision](https://github.com/OpenSenseNova/SenseNova-Decision)，使用其中的推理入口或 GGUF 运行时。\n3. 按任务类型（choice、noul、score、bbox、temporal_grounding）组织输入，读取返回的 JSON。\n4. 显存有限时可用量化版本；如果显存不足，缩短输入或缩小图像尺寸。"
---
