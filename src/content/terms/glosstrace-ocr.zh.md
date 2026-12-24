---
slug: "glosstrace-ocr"
term: "GlossTrace-OCR"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.66
url: "https://github.com/qikasnowman/GlossTrace-OCR"
locale: "zh"
excerpt: "注溯（GlossTrace-OCR）是一个面向古籍整理与数字人文研究的轻量级竖排古籍 OCR 引擎，参数量 0.96B，可在 4GB 以上显存的消费级显卡或 Apple Silicon、纯 CPU 上本地运行。"
intro: "**GlossTrace-OCR**（中文名“注溯”）是 GitHub 用户 qikasnowman 发布的开源 OCR 引擎，仓库 [qikasnowman/GlossTrace-OCR](https://github.com/qikasnowman/GlossTrace-OCR) 创建于 2026 年 12 月 24 日 03:52 UTC（北京时间 11:52），描述为 “Consumer-GPU & Cross-Platform 0.96B Ancient Chinese Vertical OCR (Win/Mac/Linux, ~2GB VRAM, Native Transformers)”。README 介绍：“注溯（GlossTrace-OCR）是一款面向古籍整理、文献校勘与数字人文研究的轻量化、纯单模型端侧古籍竖排 OCR 引擎（参数量 0.96B，BF16 权重 1.81 GB）。”项目采用 Apache 2.0 许可证。"
explain: "## 主要特点\n\n根据 README：\n\n- **消费级硬件友好**：本地加载仅需 1.70 GB 显存，整页推理峰值约 2.04 GB 显存，4GB/6GB/8GB 笔记本显卡即可流畅运行。\n- **跨平台**：自动适配 Windows / Linux（NVIDIA CUDA BF16，老卡自动回退 FP16）、macOS Apple Silicon（M1–M4 MPS 加速）与纯 CPU；使用原生 PyTorch + HuggingFace transformers 格式，无需安装 PaddlePaddle。\n- **古籍场景鲁棒**：自动处理手机竖拍 EXIF 旋转、16 位博物馆 TIFF、CMYK/透明 PNG、暗角透印与超大密排页；保留生僻的 CJK Ext-A/B 异体字与 `○` 版式符号。\n- **批量处理**：支持单图、整个文件夹和大体积古籍 PDF，一行命令批量识别，单次前向输出逐字置信度与 Top-3 备选字。\n\n## 后续计划\n\nREADME 预告：配套的可视化“古籍乌丝栏与三层版面精校工作台”将在下一版本（v1.1）开源并合入本仓库。"
usage: "## 适合谁\n\n古籍整理、文献校勘、历史文献数字化的研究者，以及数字人文方向的开发者。\n\n## 如何开始\n\n1. 克隆仓库 [qikasnowman/GlossTrace-OCR](https://github.com/qikasnowman/GlossTrace-OCR)，按 README 的“快速开始”安装依赖（Python 3.10+）。\n2. 准备古籍图片或 PDF，可以是手机竖拍照片或博物馆 TIFF。\n3. 用一行命令识别单张图片、整个文件夹或 PDF，查看输出文字以及逐字置信度和备选字。\n4. 对识别结果进行人工校对，尤其是异体字和版式符号。"
---
