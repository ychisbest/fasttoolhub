---
slug: "wenfeng"
term: "WenFeng"
date: "2026-12-23T08:32+08:00"
source: "gh"
score: 0.87
url: "https://github.com/ZackO2o/WenFeng"
locale: "zh"
excerpt: "GitHub 新晋热门仓库 ZackO2o/WenFeng（★60）：面向 4× NVIDIA DGX Spark（GB10 / Blackwell sm_121a）的非量化、零第三方 Crate 依赖纯 Rust 大模型推理引擎，支持 FP64 审计的无损模式与超 20K tok/s 加速模式。"
intro: "**WenFeng（v1.0.0）** 是一个专为 **4× NVIDIA DGX Spark（GB10）** 打造的**纯 Rust + Blackwell `sm_121a`** 大模型推理引擎，主打非量化、零近似（Zero-Approximation）与零第三方 Crate 依赖。\n\n该项目在默认 `--mode lossless` 模式下提供经 `/v1/nll` FP64 精确审计的无损推理（128K 冷启动 13,495 tok/s、真 1M 上下文 11,214 tok/s），并可选开启 `--mode turbo` 将 1M 吞吐进一步提升至 20,736 tok/s。"
explain: "## 核心技术亮点\n\n- **纯 Rust 零外部 Crate 依赖**：彻底摆脱臃肿运行时与依赖链，直接面向底层硬件编译执行。\n- **Blackwell `sm_121a` 原生优化**：专为 4× NVIDIA DGX Spark（GB10）桌面级超算集群深度定制。\n- **无损精度与高吞吐兼得**：提供经过 FP64 负对数似然（`/v1/nll`）审计的 100% 原生无损模式，并支持超长 1M 上下文高并发推理。"
usage: "## 适合谁\n\n拥有 NVIDIA DGX Spark（GB10）集群的本地大模型部署者、底层推理引擎开发者以及对非量化无损精度有严格要求的科研与工程团队。\n\n## 如何开始\n\n1. 前往 GitHub 仓库查看架构说明、基准数据与编译方法：[github.com/ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng)。\n2. 按 README 说明在 Blackwell `sm_121a` 环境下编译并选择 `--mode lossless` 或 `--mode turbo` 启动服务。"
---
