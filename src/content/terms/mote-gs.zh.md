---
slug: "mote-gs"
term: "mote.gs"
date: "2026-12-21T16:32+08:00"
source: "gh"
score: 0.85
url: "https://github.com/3merillon/mote"
locale: "zh"
excerpt: "GitHub 爆火图形引擎 3merillon/mote（mote.gs，2 天 299 Stars）：纯 TypeScript 与手写 WGSL 实现的 WebGPU 高斯溅射（Gaussian Splatting）世界引擎，无需神经网络训练、无需地形三角形网格、无需排序，直接从密度场实时渲染从行星轨道到地面鹅卵石的完整世界。"
intro: "**mote.gs**（`github.com/3merillon/mote`）是一款在 GitHub 与 X 上迅速引起图形学社区关注的 **WebGPU 高斯溅射（Gaussian Splatting）程序化世界引擎**。\n\n它完全使用 TypeScript 与手写 WGSL 着色器打造，不依赖任何第三方 3D 游戏引擎框架、不需要神经网络训练、地表不使用传统三角形网格也不做常规深度排序，直接由数学密度场实时生成并渲染从太空轨道无缝缩放到一颗鹅卵石的完整 3D 世界。"
explain: "## 解决什么问题\n\n传统 3D 开放世界通常面临海量三角形 LOD 切换撕裂、网格内存爆炸等问题，而常规 3D Gaussian Splatting 又依赖耗时的多视角离线训练和昂贵的逐帧全局排序。mote.gs 探索了一条“零训练 + 程序化密度场 + 无排序高斯溅射”的浏览器端实时渲染新路线。\n\n## 核心特性\n\n- **从轨道到鹅卵石无缝尺度**：直接从连续密度场采样生成高斯点，支持跨越数个数量级的连续缩放细节。\n- **零训练、零三角形、无排序**：彻底摆脱传统 3DGS 的训练流程与地表多边形网格，全部在浏览器 WebGPU 管线中实时计算。\n- **纯 TypeScript + 手写 WGSL**：零外部渲染引擎依赖，代码精炼透明，极具图形学学习与二次开发价值。\n- **即开即玩在线 Demo**：访问 `mote.gs`（需支持 WebGPU 的桌面 Chrome/Edge）即可直接体验。"
usage: "## 适合谁\n\nWebGPU 开发者、实时计算机图形学研究者、程序化星球/开放世界生成爱好者以及前沿 Web 3D 交互创作者。\n\n## 如何上手\n\n1. 在支持 WebGPU 的桌面版 Chrome 或 Edge 浏览器直接打开在线演示：[mote.gs](https://mote.gs)。\n2. 访问开源仓库 [3merillon/mote](https://github.com/3merillon/mote) 阅读其 TypeScript 架构与手写 WGSL 着色器实现。\n3. 克隆仓库在本地运行，修改密度场函数以定制自己的程序化地形与世界尺度。"
---
