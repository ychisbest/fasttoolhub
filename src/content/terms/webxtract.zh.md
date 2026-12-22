---
slug: "webxtract"
term: "webxtract"
date: "2026-12-23T04:32+08:00"
source: "gh"
score: 0.9
url: "https://github.com/taehnkim/webxtract"
locale: "zh"
excerpt: "GitHub 2026-12-21 爆发新仓 webxtract（taehnkim/webxtract，383 stars）：仅 98KB 的零依赖纯 JavaScript 机器学习 HTML 正文提取器，4.6 毫秒内从原始 HTML 提取标题、作者、发布时间与干净正文，无需 jsdom 或 LLM。"
intro: "**webxtract**（`taehnkim/webxtract`）是一款体积极致精简（仅 **98KB**）的开源机器学习网页正文提取库，采用 MIT 协议发布。\n\n它无需 `jsdom`、无运行时依赖，也不调用昂贵的 LLM，可在约 **4.6 毫秒**内直接从原始 HTML 中提取文章标题、作者、发布日期与干净正文，同时兼容 Node.js、Edge Workers 与浏览器环境。"
explain: "## 技术亮点\n\n- **98KB 轻量 ML 模型**：把训练好的轻量级提取模型直接打包进纯 JS 库，免去重型 DOM 模拟器开销。\n- **毫秒级延迟与全平台运行**：平均 4.6 ms 完成解析，天然适合 Cloudflare Workers、Vercel Edge 等受限边缘计算环境与前端浏览器。\n- **结构化元数据输出**：一次性输出标题、作者、发布时间与清洗后的正文内容，适合 RAG、爬虫与阅读器管线。"
usage: "## 适合谁\n\n需要高速、低成本网页清洗与正文抽取的 AI Agent、RAG 数据管线、边缘计算服务及资讯聚合工具开发者。\n\n## 如何开始\n\n1. 在线体验演示：[webxtract.taekim.dev](https://webxtract.taekim.dev)。\n2. 访问 GitHub 仓库查看安装与 API 文档：[github.com/taehnkim/webxtract](https://github.com/taehnkim/webxtract)。"
---
