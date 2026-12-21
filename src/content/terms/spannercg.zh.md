---
slug: "spannercg"
term: "SpannerCG"
date: "2026-12-21T12:32+08:00"
source: "x+web"
score: 0.88
url: "https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner"
locale: "zh"
excerpt: "Google Cloud 于 2026 年 12 月 18 日开源 Spanner code graph（SpannerCG）：基于 Cloud Spanner 构建代码仓库的符号、调用与依赖图谱，并通过 Model Context Protocol（MCP）原生接入 AI 编程 Agent。官方大型多文件仓库基准显示可减少最高 50% token 消耗与 65% 工具调用。"
intro: "**SpannerCG**（Spanner code graph）是 **Google Cloud** 于 **2026 年 12 月 18 日** 开源的 **代码图谱索引器与 MCP 工具**。\n\n它把大型代码仓库中的符号、函数调用关系和跨文件依赖持久化构建到 **Cloud Spanner Graph** 中，并通过原生 **Model Context Protocol（MCP）** 暴露给 AI 编程 Agent，用确定性的图遍历替代低效的多轮 grep 与全文件扫描。"
explain: "## 解决什么问题\n\n当企业把 AI 编程 Agent 推广到大型多文件仓库时，Agent 往往把大量 Token 浪费在反复搜索文件、定位调用链和猜测影响范围上。SpannerCG 把代码结构预先索引为共享图谱，让 Agent 直接查询精准上下文。\n\n## 核心特性\n\n- **显著降本提速**：Google Cloud 在大型多文件仓库上的基准测试显示，SpannerCG 可使 AI 编程 Agent **减少高达 50% 的 Token 消耗**，并**减少高达 65% 的工具调用次数**。\n- **确定性代码导航与影响分析**：基于 Spanner Graph 执行符号查找、调用链追踪与变更影响面分析。\n- **原生 MCP 协议接入**：可直接与支持 MCP 的主流 AI 编程工具和 Agent 框架集成。\n- **团队共享索引**：一次构建、全团队 Agent 共享，避免每个开发者会话重复解析大型代码库。"
usage: "## 适合谁\n\n在大型 Monorepo 或多服务企业代码库中规模化使用 AI 编程 Agent、希望降低 Token 账单并提升定位准确度的研发团队。\n\n## 如何上手\n\n1. 阅读 Google Cloud 官方博客 [Cut AI coding agent token costs with code graphs on Spanner](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)。\n2. 在 Cloud Spanner 上部署 SpannerCG 索引器，对目标代码仓库建立代码图谱。\n3. 将 SpannerCG 的 MCP Server 配置到你的 AI 编程客户端，对比接入前后的 Token 消耗与任务成功率。"
---
