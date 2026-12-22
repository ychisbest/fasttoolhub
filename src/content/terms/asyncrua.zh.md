---
slug: "asyncrua"
term: "AsyncRUA"
date: "2026-12-23T00:32+08:00"
source: "hf+gh"
score: 0.9
url: "https://huggingface.co/papers/2612.35234"
locale: "zh"
excerpt: "Hugging Face Daily Papers 热门论文 AsyncRUA（《Keep Moving, Robot》，36 upvotes，GitHub SuhZhang/AsyncRUA）：面向原生 VLM 机器人智能体（RUA）的异步执行框架，结合推测预测、指令修正与动作融合，消除机器人停顿并提升运动流畅度。"
intro: "**AsyncRUA** 是来自论文《Keep Moving, Robot》（arXiv `2612.35234`，作者 Shihua Zhang、Zhenxiong Tan、Shizun Wang、Qiuhong Shen、Xinchao Wang）的**异步机器人控制框架**，于 2026 年 12 月 22 日登上 Hugging Face Daily Papers（36 upvotes）并开源至 `SuhZhang/AsyncRUA`。\n\n它专门针对基于视觉语言模型（VLM）的原生机器人使用智能体（Native Robot-Use Agents, RUAs），解决同步推理循环导致机械臂走走停停的瓶颈。"
explain: "## 解决什么问题\n\n在传统的同步控制循环中，VLM 机器人智能体每执行完一步末端执行器（EEF）动作，都必须等待观察结果并重新解码下一条指令，导致动作频繁停顿、轨迹生硬。AsyncRUA 将同步循环改造为流畅的异步流水线。\n\n## 三大核心机制\n\n1. **推测预测（Speculative Forecasting）**：在机器人执行当前动作的同时，VLM 预先草拟下一条动作指令，显著压缩甚至消除动作间的等待空窗。\n2. **指令修正（Command Correction）**：收到最新观测后检查预测指令是否偏差，并把预测结果复用为推测解码（Speculative Decoding）的草稿以加速修正。\n3. **动作融合（Motion Blending）**：利用预测目标提前切换轨迹，在方向接近的连续动作间实现丝滑过渡。\n\n实验在 LIBERO、LIBERO-Plus 和 LIBERO-PRO 基准上证明，AsyncRUA 在保持相当成功率的同时显著提升了执行速度与运动平滑度。"
usage: "## 适合谁\n\n具身智能（Embodied AI）研究者、VLA/VLM 机器人策略工程师以及关注低延迟机械臂控制的团队。\n\n## 相关资源\n\n- Hugging Face 论文页：[huggingface.co/papers/2612.35234](https://huggingface.co/papers/2612.35234)\n- 项目主页：[suhzhang.github.io/AsyncRUA](https://suhzhang.github.io/AsyncRUA/)\n- GitHub 仓库：[github.com/SuhZhang/AsyncRUA](https://github.com/SuhZhang/AsyncRUA)"
---
