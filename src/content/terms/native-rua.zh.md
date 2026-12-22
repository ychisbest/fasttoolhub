---
slug: "native-rua"
term: "Native-RUA"
date: "2026-12-22T08:32+08:00"
source: "hf"
score: 0.87
url: "https://huggingface.co/papers/2612.28879"
locale: "zh"
excerpt: "Hugging Face Daily Papers 热门论文 Native-RUA（arXiv:2612.28879，21 赞）：提出原生机器人使用智能体范式，在视觉语言模型基础上统一精细操作、多轮规划与场景变化后的实时纠错。"
intro: "**Native-RUA**（论文 *Native-RUA: Learning to Use Robots Beyond Action Policies*，`arXiv:2612.28879`）是今日 Hugging Face Daily Papers 热门论文（21 upvotes）。\n\n该研究直击具身智能领域的核心矛盾：传统 VLA（视觉-语言-动作）和 WAM 模型擅长短时动作输出，但在环境变化或抓取失败时缺乏多轮反思与计划修订能力；而基于外部模块拼接的 VLM 控制方案又难以做到精细控制。Native-RUA 探索原生化的“机器人使用智能体（Robot-Use Agent）”路线。"
explain: "## 解决什么问题\n\n真实机器人操作不仅需要精确的底层运动控制，还需要在物体滑落、遮挡或场景变化时动态修改计划。Native-RUA 将高层多轮推理与底层机器人控制能力原生融合，减少对脆弱外部感知/抓取模块的依赖。\n\n## 核心价值\n\n- **超越短时动作策略**：从一次性动作映射升级为具备失败恢复能力的闭环 Agent。\n- **原生具身控制**：提升 VLM 直接驱动真实机器人执行复杂长程任务的上限。"
usage: "## 适合谁\n\n具身智能（Embodied AI）、机器人操作策略（VLA）与多模态 Agent 研究人员。\n\n## 如何了解\n\n1. 访问 Hugging Face 论文页：[huggingface.co/papers/2612.28879](https://huggingface.co/papers/2612.28879)。\n2. 阅读 arXiv `2612.28879` 了解 Native-RUA 的训练框架与真机/仿真操作评测。"
---
