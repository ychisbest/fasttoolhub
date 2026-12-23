---
slug: "comfy-tatami"
term: "Comfy Tatami"
date: "2026-12-23T12:32+08:00"
source: "hf"
score: 0.89
url: "https://huggingface.co/Comfy-Org/Comfy-Tatami"
locale: "zh"
excerpt: "Comfy-Org 在 Hugging Face 发布的 Apache-2.0 开源 PBR 材质生成套件 Comfy Tatami，通过五组专用 LoRA 将单张纹理图直接转换为 Basecolor、Normal、Height、Roughness 与 AO 贴图。"
intro: "**Comfy Tatami** 是 **Comfy-Org** 推出的开源 **PBR 材质贴图生成模型套件**（Apache-2.0 协议），在 Hugging Face 热门榜迅速蹿升并获得近 60 万次下载。\n\n它基于 `Qwen-Image-Edit-2509` 与 `marigold-v2-0` 等基座微调出五组独立 LoRA，可将任意单张纹理图像一键分解并生成游戏与 3D 渲染管线所需的全套物理渲染（PBR）贴图。"
explain: "## 核心特点\n\n- **五合一专业 PBR 贴图输出**：针对 **Basecolor（基础色）、Normal（法线）、Height（高度）、Roughness（粗糙度）与 Ambient Occlusion（环境光遮蔽）** 分别训练独立 LoRA，各通道特征互不干扰。\n- **原生融入 ComfyUI 工作流**：以单文件扩散 LoRA 形式提供，可直接嵌入现有 ComfyUI 材质生成与批量资产生产节点。\n- **Apache-2.0 商用友好**：可无障碍集成进游戏美术、建筑可视化与 3D 内容生成管线。"
usage: "## 适合谁\n\n3D 美术师、技术美术（TA）、游戏开发团队以及使用 ComfyUI 搭建自动化材质资产管线的创作者。\n\n## 如何开始\n\n1. 前往 Hugging Face 下载五组 PBR LoRA 权重与示例工作流：[huggingface.co/Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami)。\n2. 在 ComfyUI 中加载对应基座模型与五个贴图 LoRA，输入参考纹理即可批量导出 PBR 材质球贴图。"
---
