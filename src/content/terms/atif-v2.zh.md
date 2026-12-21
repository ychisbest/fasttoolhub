---
slug: "atif-v2"
term: "ATIF v2.0"
date: "2026-12-21T16:32+08:00"
source: "x+web"
score: 0.89
url: "https://opensource.googleblog.com/2026/12/one-open-format-for-ai-agent-trajectories-why-were-building-atif-v2-0-with-harbor.html"
locale: "zh"
excerpt: "Google 与 Harbor 联合发布开源 AI Agent 轨迹交换格式标准 ATIF v2.0（Agent Trajectory Interchange Format），统一各 Agent 框架对提示词、工具调用、缓存 token 与错误的日志记录结构，已在 Google Agents CLI 2.0、Agent Command Center、Raindrop SDK 及 30+ Harbor 框架中落地。"
intro: "**ATIF v2.0**（Agent Trajectory Interchange Format v2.0）是由 **Harbor** 与 **Google** 工程师联合起草发布的开源 **AI Agent 运行轨迹交换标准**。\n\nGoogle 在其开源博客宣布放弃自研私有轨迹格式、转而与 Harbor 共建 ATIF v2.0，旨在为不同框架下的 AI Agent 提供统一的“黑匣子”日志结构，消除跨框架评测、回放与排障时的格式碎片化问题。"
explain: "## 解决什么问题\n\n此前 Google 与 Harbor 对 30 个现有 Agent 转换器做过调研，发现仅“缓存写入 token”就有 5 种不同字段名、“工具调用报错”有 6 种写法。每个框架各写各的日志，导致跨 Agent 基准对比、失败复盘和训练数据复用成本极高。\n\n## 核心特性\n\n- **统一轨迹规范**：标准化的 JSON/结构化 schema 覆盖多轮提示词、思维链、工具调用入参/出参、token 统计与错误状态。\n- **大厂与生态共建**：Google 已将其接入开源的 `Agents CLI 2.0` 与 `Agent Command Center`，Harbor 生态下超过 30 个 Agent 框架以及可观测性平台 Raindrop SDK 也已支持 ATIF 2.0。\n- **面向评测与强化学习**：统一的轨迹文件可直接喂给离线评测器、可视化回放面板或后续 SFT/RL 训练管线，无需再为每个框架写定制解析器。"
usage: "## 适合谁\n\n开发多 Agent 编排平台、Agent 评测基准、可观测性工具以及利用 Agent 轨迹做微调/强化学习的工程与研究团队。\n\n## 如何上手\n\n1. 阅读官方解读：[Google Open Source Blog](https://opensource.googleblog.com/2026/12/one-open-format-for-ai-agent-trajectories-why-were-building-atif-v2-0-with-harbor.html) 与规范站点 [atif.harborframework.com](https://atif.harborframework.com/)。\n2. 在自研 Agent 框架的日志导出层接入 ATIF v2.0 schema，或直接使用已内置支持的 Agents CLI 2.0 / Raindrop SDK。\n3. 使用统一脚本对多个不同 Agent 的 ATIF 轨迹进行成功率、工具报错与 token 成本横向对比。"
---
