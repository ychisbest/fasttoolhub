---
slug: "fatedial"
term: "FateDial"
date: "2026-12-24T00:32+08:00"
source: "x+gh"
score: 0.74
url: "https://x.com/baibaikei/status/2135758295856202008"
locale: "zh"
excerpt: "FateDial 是一个开源 MCP 服务器，用本地确定性历法引擎为 AI 做八字、紫微斗数、黄历等排盘，避免大模型自己推算历法出错。"
intro: "**FateDial** 是一个开源 MCP 项目，用来帮 AI 做中国传统历法排盘。X 帖子写道：「GitHub 昨晚刚上了一个能帮 AI 算命排盘的开源 MCP 项目叫 FateDial，专门解决大模型排八字老算错的问题。」\n\nGitHub 上对应仓库的描述是：「Deterministic Chinese calendar MCP server (BaZi Four Pillars, Life K-Line, Ziwei Doushu, Chinese Almanac, Compatibility, 2027 Tai Sui) powered by tyme4ts — zero API keys, zero LLM calendar hallucinations.」仓库创建于北京时间 2026 年 12 月 22 日 19:09。"
explain: "## 它解决什么问题\n\n大模型直接推算农历、节气和八字时容易算错。FateDial 把排盘交给本地的确定性历法引擎，模型只负责解读结果。\n\n## 帖子列出的特点\n\n- 排盘使用本地确定性历法引擎：计算立春准确时刻、真太阳时校正，也能处理中国 1986 至 1991 年的夏令时；同一组出生时间总是得到同一个盘\n- 功能包括八字排盘、五行分布、十年大运、紫微斗数、黄历、八字合婚、2027 太岁与幸运色、人生 K 线（帖子称人生 K 线未来十年部分需付费）\n- 纯本地计算，不联网，不需要注册账号或填写 API key\n- 支持 Claude Desktop、Cursor、Windsurf、Cline 等 MCP 客户端"
usage: "## 适合谁\n\n想在 AI 客户端里做八字、紫微或黄历查询，并希望历法计算准确的用户和开发者。\n\n## 如何开始\n\n1. 阅读介绍帖 [FateDial 开源 MCP](https://x.com/baibaikei/status/2135758295856202008)，从帖中链接找到项目地址。\n2. 按项目说明把它作为 MCP 服务器添加到 Claude Desktop、Cursor、Windsurf 或 Cline。\n3. 在对话中提供出生时间等信息，让 MCP 先排盘，再让模型解读。\n4. 出生地经度和夏令时会影响结果，输入时注意时区和真太阳时设置。"
---
