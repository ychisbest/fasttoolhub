---
slug: "datum-4b"
term: "Datum-4B"
date: "2026-12-22T20:32+08:00"
source: "hf+gh"
score: 0.9
url: "https://huggingface.co/papers/2612.35146"
locale: "zh"
excerpt: "Hugging Face 热门论文与开源模型基线 Datum-4B（香港大学 HKU，12 upvotes）：面向原生机器人使用智能体（Native Robot-Use Agents）的简洁高效 4B 开源视觉语言模型基线。"
intro: "**Datum-4B**（论文简称 **Datum**）是香港大学（HKU）研究团队在 2026 年 12 月 22 日 Hugging Face Daily Papers 发布的开源具身智能基线（论文 `2612.35146`，GitHub `bennidict23/Datum-4B`），定位为**原生机器人使用智能体（Native Robot-Use Agents, RUAs）的轻量强基线**。\n\n该研究探索如何对 4B 参数级别的开源视觉语言模型（VLM）进行后训练，使其直接根据视觉图像、机器人状态与自然语言指令输出文本控制指令，在极小参数规模下取得出人意料的强表现。"
explain: "## 解决什么问题\n\n此前原生机器人使用智能体（如 27B 规模的 PEAR）参数量大、推理开销高，不利于端侧或低延迟机器人控制。Datum-4B 证明通过简洁有效的后训练配方，4B 级开源 VLM 也能成为极具竞争力的 RUA 基线。\n\n## 核心特性\n\n- **4B 轻量参数规模**：更易部署在边缘算力与实时机器人控制场景。\n- **原生文本动作接口**：直接从图像、机器人状态与指令生成文本动作命令，无需复杂专用动作头。\n- **完整开源复现**：开放论文、项目主页（`bennidict23.github.io/Datum-4B`）与 GitHub 代码。"
usage: "## 适合谁\n\n具身智能（Embodied AI）研究者、机器人控制工程师，以及探索轻量 VLM 后训练的开源社区开发者。\n\n## 如何开始\n\n1. 阅读论文：[huggingface.co/papers/2612.35146](https://huggingface.co/papers/2612.35146)。\n2. 访问项目主页 [bennidict23.github.io/Datum-4B](https://bennidict23.github.io/Datum-4B/) 与 GitHub [github.com/bennidict23/Datum-4B](https://github.com/bennidict23/Datum-4B)。"
---
