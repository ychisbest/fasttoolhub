---
slug: "gemini-helium"
term: "Gemini Helium"
date: "2026-12-21T16:32+08:00"
source: "x+web"
score: 0.95
url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
locale: "zh"
excerpt: "Google DeepMind 发布高效模型 Gemini Helium（取消版本号命名，直接替代 Gemini 4 Hydrogen），面向高吞吐任务与并行子代理，支持可配置思考深度，定价维持每百万输入 $1.50 / 输出 $7.50，在 Terminal-Bench 4.1 达到 60.0%，在 Bug Hunt Bench 上以不到 1/5 成本超越 Claude Opus 5.5。"
intro: "**Gemini Helium** 是 **Google DeepMind** 推出的新一代高效率、低成本 Gemini 模型，正式取消传统数字版本号，直接替代此前发布仅一个月的 Gemini 4 Hydrogen。\n\n该模型主打高吞吐生产负载、并行子代理（parallel subagents）编排与日常复杂任务执行：在维持每百万 token 输入 `$1.50` / 输出 `$7.50` 定价的同时，提供可配置的思考深度（configurable thinking levels），以更少输出 token 实现了显著更高的编码与排错性价比。"
explain: "## 解决什么问题\n\n在多 Agent 并行协作、大规模自动化编码和高并发 API 调用场景中，旗舰模型虽然能力强但单位任务成本与延迟居高不下。Gemini Helium 旨在把接近旗舰级的代理式编码与推理能力压缩到轻量级定价区间。\n\n## 核心特性\n\n- **替代 Gemini 4 Hydrogen**：基于 Gemini 4 Hydrogen 演进而来，但全面超越前代，同时降低冗余输出 token 消耗。\n- **高性价比编码与排错**：社区实测显示，其在 Terminal-Bench 4.1 取得 `60.0%` 成绩；在 Bug Hunt Bench 上（xhigh 模式）以 `$10.76` 找出 45 个 bug，成本不到 Claude Opus 5.5（`$58.53` / 41.7 个 bug）的五分之一。\n- **可配置思考深度**：支持按任务复杂度灵活调节推理预算，适配高并发后台流水线与交互式助手。\n- **全平台同步上线**：覆盖开发者 API、Google Cloud 企业平台及消费级产品入口。"
usage: "## 适合谁\n\n需要大规模运行并行 AI 子代理、自动化代码审查/Bug 修复流水线、或希望在控制预算前提下获得强推理能力的开发者与企业团队。\n\n## 如何上手\n\n1. 阅读官方发布说明：[Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) 与 [Google DeepMind Model Card](https://deepmind.google/models/model-cards/gemini-helium/)。\n2. 在 Gemini API 或 Vertex AI 中将原 Gemini 4 Hydrogen 模型调用切换为 Gemini Helium，并按任务场景配置对应的思考级别。\n3. 结合多 Agent 并发任务或 CI 代码巡检工作流对比吞吐、延迟与单位任务成本。"
---
