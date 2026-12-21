---
slug: "nemotron-cascade-3"
term: "Nemotron Cascade 3"
date: "2026-12-21T12:32+08:00"
source: "x+hf"
score: 0.92
url: "https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B"
locale: "zh"
excerpt: "NVIDIA 于 2026 年 12 月 18 日开源 Nemotron-Labs-Cascade-3-30B-A3B：30B 混合专家模型，每 token 仅激活 3B 参数，支持 1M 上下文窗口，面向本地与云端 Agentic 编程任务，在 SWE-bench Verified 达到 75.7、Terminal Bench 2.1 达到 85.3。"
intro: "**Nemotron Cascade 3**（官方权重 `nvidia/Nemotron-Labs-Cascade-3-30B-A3B`）是 **NVIDIA** 于 **2026 年 12 月 18 日** 发布的开源 **30B 混合专家（MoE）Agentic 编程模型**。\n\n模型每次推理仅激活 **3B 参数**，却具备 **100 万 token 上下文窗口**，在 **SWE-bench Verified** 取得 **75.7** 分、在 **Terminal Bench 2.1** 取得 **85.3** 分，主打高效、低延迟的本地与终端代码智能体场景。"
explain: "## 解决什么问题\n\n终端与 IDE 中的代码 Agent 需要频繁执行多轮工具调用、长文件阅读和迭代调试，如果模型单步延迟高或算力需求过大，体验会明显受限。Nemotron Cascade 3 通过 30B 总参 / 3B 激活的轻量 MoE 设计，大幅提升本地与私有集群上的编程智能体速度。\n\n## 核心特性\n\n- **极致推理效率**：30B 总参数、每 token 仅激活 3B 参数，适合本地工作站和低延迟 Agent 循环。\n- **强悍编程与终端基准**：SWE-bench Verified 75.7、Terminal Bench 2.1 85.3，在多项 Agentic Coding 评测中表现突出。\n- **1M 上下文支持**：可直接吞吐大型仓库上下文与长会话日志。\n- **完整开放研究资料**：配套 NVIDIA Nemotron Labs 博客与 Hugging Face 权重，社区已迅速推出 GGUF 量化版本。"
usage: "## 适合谁\n\n需要高响应速度、可本地或内网部署的 AI 编程助手、自动化修 Bug Agent 与终端自动化团队。\n\n## 如何上手\n\n1. 查看 [Hugging Face 模型页](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) 与 [NVIDIA 研究博客](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)。\n2. 使用 vLLM、SGLang 或 llama.cpp（社区 GGUF）在本地 GPU 上部署。\n3. 接入 Claude Code 兼容端点、OpenCode 或自定义终端 Agent 框架进行实测。"
---
