---
slug: "validation-bench"
term: "Validation Bench"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.8
url: "https://x.com/dakshgup/status/2135828435364933912"
locale: "zh"
excerpt: "Validation Bench 是 Greptile 随 Greptile v6 一起开源的 AI 代码审查基准（v0.1），用 36 个开源仓库中的 168 个已合并拉取请求衡量审查工具发现引入缺陷的能力。"
intro: "**Validation Bench** 是 Greptile 开源的基准，用于评估 AI 代码审查。发布帖写道：“We're launching Greptile v6.”并接着说：“We're also open-sourcing the benchmark behind those results, Validation Bench v0.1. We built it to set the standard for evaluating AI code review”。\n\nGitHub 仓库 greptileai/validation-bench 的 README 说明：Validation Bench 衡量 AI 代码审查工具发现拉取请求引入的缺陷的能力。它包含来自 36 个开源仓库的 168 个已合并拉取请求，每个都标注了引入的缺陷，并附带用于给任意审查工具打分的任务、评分器和评判器。结果发布在 validationbench.com。"
explain: "## 数据构成（v0.1）\n\n- 168 个拉取请求，合并于 2026 年 7 月 1 日至 10 月 22 日，每个至少有一个 P0 或 P1 缺陷\n- 来自 36 个仓库，每个仓库最多 16 个 PR，包括 Airflow、Kafka、Kubernetes、VS Code、vLLM、Next.js 等\n- 共 1,046 个缺陷：3 个 P0、224 个 P1、819 个 P2\n- PR 改动文件数的中位数为 5\n\n## 运行方式\n\nValidation Bench 运行在 Harbor 0.30 上。每个任务的镜像会从 GitHub 按精确提交重建 PR。审查过程中，审查工具只能访问其模型的 API，不能访问 GitHub，因此无法读取 PR 之后的讨论或修复。\n\n## 数据污染\n\nREADME 指出，168 个 PR 都在 2026 年 10 月 22 日前合并，其中 80% 在 10 月前合并，因此单独报告了 Claude Sonnet 5.6 和 Opus 5.6 的结果，并表示会持续用新合并的 PR 更新基准。每个数据文件都带有 canary 字符串。\n\n## 许可\n\n- 代码：Apache License 2.0\n- 基准数据：CC BY 4.0\n- PR 代码仍遵循各项目自身的许可证"
usage: "## 适合谁\n\n开发或评估 AI 代码审查工具的团队，以及研究代码审查基准的研究者。\n\n## 如何开始\n\n1. 打开仓库 [greptileai/validation-bench](https://github.com/greptileai/validation-bench) 阅读 README。\n2. 准备 Python 3.12 或更新版本、带容器环境的 Harbor，以及评分器所需的 `ANTHROPIC_API_KEY`；审查工具需要各自的密钥。\n3. 按 README 创建虚拟环境并安装 `./harness` 和 `./judge`。\n4. 先用 `harbor run` 在单个 PR 上试跑，再运行完整基准，最后用 `validation-bench-judge` 输出召回率、经评判的精确率和 F1。\n5. 如需接入自己的审查工具，让它把审查结果写入 `/logs/artifacts/review.json`。"
---
