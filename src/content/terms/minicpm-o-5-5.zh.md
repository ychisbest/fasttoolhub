---
slug: "minicpm-o-5-5"
term: "MiniCPM-o 5.5"
date: "2026-12-24T00:32+08:00"
source: "x"
score: 0.92
url: "https://x.com/xiaoheidoucom/status/2135727491289411585"
locale: "zh"
excerpt: "MiniCPM-o 5.5 是面壁智能、THUNLP 与 OpenBMB 在 2026 年 12 月 23 日发布的 35B-A3B 全双工全模态模型，能边听边看边说，并在说话过程中调用工具。"
intro: "**MiniCPM-o 5.5** 是面壁智能（ModelBest）联合 THUNLP、OpenBMB 在 2026 年 12 月 23 日于北京发布的全模态模型。中文帖子写道：「面壁智能今天发布 MiniCPM-o 5.5，官方称它是全球首个原生全双工全模态智能体模型，能边听、边看、边说，同时思考和调用工具。」它采用 35B-A3B 的混合专家架构，也就是总参数约 350 亿、每次激活约 30 亿。\n\n发布当天先开放 API，可在官方体验平台试用。HOL Blog 在 12 月 23 日的文章中说，GitHub README 和文档都把权重写成「待发布」，当时 Hugging Face 和 ModelScope 上还没有权重。"
explain: "## 它是什么\n\nMiniCPM-o 5.5 面向实时交互：模型不必等用户说完才回应，而是可以一边听音频、看视频，一边思考、说话和调用工具。\n\n## 公开信息\n\n- 架构：混合专家，35B-A3B（总参数约 35B，激活约 3B）\n- 发布方：面壁智能 ModelBest、THUNLP、OpenBMB\n- 发布时间：2026 年 12 月 23 日，先开放 API 与体验平台，权重尚未放出\n- 机制：HOL Blog 介绍，它通过 OmniAgent-Flow（Omni-Flow 的扩展）把语音放在最高优先级，推理和工具调用在其下切片执行；工具返回后作为事件加入实时流，模型可以不停顿地继续说\n- 开发者可以用 DuFlex 指定模型在摄像头或屏幕画面里关注什么、何时调用工具，以及结果是说出来还是以高亮和卡片显示\n- 另有开源组件 CPM-o Desktop，可在后台运行 Codex、Claude Code 等编程智能体\n\n## 帖子里的评测说法\n\n中文帖子转述官方说法：它在全双工视听评测 Omni-StreamingEval 和全双工语音评测 FDB v1.5 上刷新了开源模型的最好成绩，超过豆包 Doubao-Seed-Realtime-1.0 和 GPT-Live-1；经过端侧优化，内存占用从 42.4 GiB 降到 7.58 GiB，整帧判定的 P95 延迟从 2.28 秒降到 0.88 秒。这些是发布方口径，使用前宜自行复核。"
usage: "## 适合谁\n\n做实时语音、视频交互或全双工智能体的开发者，以及关注端侧多模态模型的人。\n\n## 如何开始\n\n1. 阅读发布相关帖子：[MiniCPM-o 5.5 发布介绍](https://x.com/xiaoheidoucom/status/2135727491289411585)。\n2. 通过官方 API 或体验平台试用，观察它在边听边看时如何回答和调用工具。\n3. 查看 [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) 仓库，确认权重是否已经发布。\n4. 权重放出前，不要假设可以本地部署。"
---
