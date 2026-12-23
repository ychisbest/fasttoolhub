---
slug: "qulight"
term: "Qulight"
date: "2026-12-23T20:32+08:00"
source: "x"
score: 0.66
url: "https://x.com/qualiloop/status/2135678742492225590"
locale: "zh"
excerpt: "Qulight 是一个开源的 AI 可观测性工具，用单个 Rust 二进制收集 LLM、智能体步骤和工具调用的追踪。"
intro: "**Qulight** 是新开源的 AI 可观测性工具。发布帖写道：We just open-sourced Qulight: AI observability in one Rust binary. 15 MiB of RAM. 22,000 spans/s. 43 ms median search over 10M traces. 它记录每一次 LLM 调用、智能体步骤和工具调用，并带上 token 和成本。启动方式写为 `npx @qulight/cli serve`。\n\n发布帖时间是北京时间 2026 年 12 月 23 日 18:07。互动不多，但名称具体，是当天新出现的工具名。"
explain: "## 公开指标\n\n- 单个 Rust 二进制\n- 内存约 15 MiB\n- 约 22,000 spans/s\n- 在 1,000 万条 trace 上中位搜索约 43 ms\n- 覆盖 LLM 调用、智能体步骤和工具调用，并记录 token 与成本"
usage: "## 适合谁\n\n需要给 AI 应用加追踪、查看 token 和成本的开发者。\n\n## 如何开始\n\n1. 阅读发布帖 [open-sourced Qulight](https://x.com/qualiloop/status/2135678742492225590)。\n2. 按帖中命令 `npx @qulight/cli serve` 在本地启动。\n3. 把 LLM 调用、智能体步骤和工具调用接入后，查看追踪、token 和成本。"
---
