---
slug: "csplash"
term: "CSplash"
date: "2026-12-22T08:32+08:00"
source: "x"
score: 0.93
url: "https://x.com/Celeris_ai/status/2135156645227635180"
locale: "zh"
excerpt: "Celeris AI 正式发布面向 Kimi K3.1 Pro 的推理加速器 CSplash，在 SemiAnalysis InferenceX 基准测试中于 B200 达到 382 tok/s（单用户）、B300 达到 375 tok/s。"
intro: "**CSplash** 是 **Celeris AI**（`@Celeris_ai`）发布的推理加速器与投机解码草稿器（drafter），专门面向 **Kimi K3.1 Pro** 大模型的高吞吐、低延迟推理场景。\n\n根据官方披露的 SemiAnalysis InferenceX 基准测试数据，CSplash 在单用户场景下于 NVIDIA B200 达到 **382 tok/s**、在 B300 达到 **375 tok/s**，在同等硬件条件下创下草稿器方案的最高单流生成速度。"
explain: "## 解决什么问题\n\n前沿大模型在长文本生成和实时交互场景中受限于自回归逐 token 解码的内存带宽瓶颈。CSplash 通过专用的高效草稿器（drafter）实现更激进且高接受率的投机解码（speculative decoding），大幅缩短单 token 生成延迟。\n\n## 核心价值\n\n- **面向 Kimi K3.1 Pro 深度优化**：针对目标模型分布训练/定制的草稿加速层。\n- **实测极速输出**：在 B200（382 tok/s）与 B300（375 tok/s）上均展现出领先的单用户输出吞吐，适合低延迟 Agent 与实时编码场景。"
usage: "## 适合谁\n\n大模型推理基础设施工程师、云端 API 服务商，以及追求极低延迟体验的 AI Agent 与代码助手团队。\n\n## 如何了解\n\n1. 查看 Celeris AI 的发布原帖：[x.com/Celeris_ai/status/2135156645227635180](https://x.com/Celeris_ai/status/2135156645227635180)。\n2. 关注 SemiAnalysis InferenceX 基准中不同 GPU 平台上的吞吐与延迟对比数据。"
---
