---
slug: "amazon-far-ora"
term: "Amazon-FAR Ora"
date: "2026-12-21T20:32+08:00"
source: "hf"
score: 0.92
url: "https://huggingface.co/Amazon-FAR/Ora-BF16"
locale: "zh"
excerpt: "Amazon FAR 在 Hugging Face 开源 9B 视觉-语言-动作（VLA）具身智能模型 Ora（Apache-2.0，基于 Qwen3.5-9B 微调）：支持自然语言推理并以 30 Hz 频率协同控制双机械臂，同步发布 BF16/FP8/NVFP4/DFlash2 权重与在线演示 Space。"
intro: "**Amazon-FAR Ora** 是 **Amazon FAR（Frontier AI & Robotics）** 开源的 90 亿参数视觉-语言-动作（VLA, Vision-Language-Action）具身智能策略模型，采用宽松的 **Apache-2.0** 协议。\n\nOra 基于 `Qwen/Qwen3.5-9B` 微调构建，能够用自然语言进行任务规划与推理，并以 **30 Hz** 高频实时控制双机械臂完成精细操作，同期已在 Hugging Face Spaces 上线交互演示。"
explain: "## 解决什么问题\n\n双臂机器人在开放环境下执行多步操作时，既需要高层语义理解与长程推理，又要求底层的低延迟高频动作输出。Ora 将大语言模型的文本推理能力与双臂实时动作控制统一到 9B 规模的开源策略模型中。\n\n## 核心特性\n\n- **9B 开源 VLA 架构**：基于 `Qwen3.5-9B`，内置相机图像处理器、文本分词器与动作分词器。\n- **30 Hz 双臂协同控制**：支持以 30 Hz 频率输出双机械臂连续控制动作，同时保留自然语言推理能力。\n- **多精度权重齐发**：提供 `Ora-BF16` 参考权重以及针对推理加速优化的 `FP8`、`NVFP4` 和 `DFlash2` 版本。\n- **开放生态**：模型权重、GitHub 使用文档与 Hugging Face Spaces 演示全部公开，方便二次微调与部署。"
usage: "## 适合谁\n\n具身智能研究人员、机器人操作算法工程师，以及希望在双臂平台上部署开源 VLA 策略的实验室与企业团队。\n\n## 如何上手\n\n1. 在 Hugging Face Spaces 体验在线演示：[Amazon-FAR/Ora Space](https://huggingface.co/spaces/Amazon-FAR/Ora)。\n2. 根据显卡算力选择对应精度权重下载：[Amazon-FAR/Ora-BF16](https://huggingface.co/Amazon-FAR/Ora-BF16)（或 FP8/NVFP4/DFlash2 集合）。\n3. 查阅项目主页 [ora-omni.github.io](https://ora-omni.github.io) 与 [github.com/amazon-far/Ora](https://github.com/amazon-far/Ora#usage) 获取环境配置与双臂推理代码。"
---
