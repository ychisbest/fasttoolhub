---
slug: "diffusers-js"
term: "Diffusers.js"
date: "2026-12-21T20:32+08:00"
source: "hf"
score: 0.84
url: "https://huggingface.co/spaces/webgpu-kernels/diffusers.js"
locale: "zh"
excerpt: "Hugging Face Spaces 热门前端生成式 AI 项目 webgpu-kernels/diffusers.js：基于 WebGPU 内核直接在浏览器本地运行图像、视频与音乐生成模型，支持 1-bit/2-bit 极低比特量化模型（如 Bonsai-Image-4B、Qwen-Image-2.1-GGUF），无需云端 GPU 推理。"
intro: "**Diffusers.js**（`webgpu-kernels/diffusers.js`）是近期登上 Hugging Face Spaces 趋势榜的浏览器端多模态生成项目。\n\n它借助 **WebGPU** 底层计算内核，把原本高度依赖云端显卡的**图像、视频与音乐扩散模型生成**直接搬进普通浏览器本地运行，打开静态网页即可零服务器成本生成内容。"
explain: "## 解决什么问题\n\n生成式多媒体应用通常面临高昂的云端 GPU 推理成本和隐私顾虑。随着浏览器 WebGPU 能力普及和 1-bit/2-bit 极致量化模型成熟，Diffusers.js 展示了完全在客户端本地完成文生图、视频与音频生成的可行路径。\n\n## 核心特性\n\n- **纯前端静态部署**：以 Static Space 形态运行，无需后端推理服务器即可在本地显卡上执行计算。\n- **多模态生成支持**：统一覆盖图像、视频与音乐生成工作流。\n- **适配极致量化权重**：直接支持如 `bonsai-image-ternary-4B`（2-bit）、`bonsai-image-binary-4B`（1-bit）以及 `Qwen-Image-2.1-GGUF` 等轻量化扩散模型。"
usage: "## 适合谁\n\nWebGPU / 前端 AI 开发者、希望降低图像与音频生成推理成本的独立开发者，以及关注本地隐私生成式 AI 的用户。\n\n## 如何上手\n\n1. 使用支持 WebGPU 的现代浏览器（如最新版 Chrome / Edge）打开在线 Space：[huggingface.co/spaces/webgpu-kernels/diffusers.js](https://huggingface.co/spaces/webgpu-kernels/diffusers.js)。\n2. 选择对应的量化扩散模型等待权重缓存到本地浏览器后即可离线/本地生成。\n3. 查看 Space 静态源码与 WebGPU Kernel 配置，参考将其集成至自有 Web 工具站。"
---
