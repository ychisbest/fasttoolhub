---
slug: "bloodshot"
term: "Bloodshot"
date: "2026-12-28T12:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/anomalyco/bloodshot"
locale: "zh"
excerpt: "一个用 Blood 语言编写的代码优先影片工作室。"
intro: "**Bloodshot** 是 anomalyco 发布的代码优先影片制作工具，README 称它是 “A code-first film studio written in Blood”，即用 [Blood](https://github.com/anomalyco/blood) 语言编写。仓库为 [github.com/anomalyco/bloodshot](https://github.com/anomalyco/bloodshot)。仓库创建于 2026 年 12 月 25 日。\n\nREADME 的理念是用代码写一部影片，而不是在五个不同的应用里点来点去：“Write a film in code instead of clicking through five different apps.”它把 3D 建模、路径追踪、模拟、2D 动态图形、合成、剪辑和声音混音放在同一个代码库中。README 同时警告：Bloodshot 处于早期（`0.1.0`），变化会很大，在 `1.0` 之前不保证向后兼容；它面向 Blood `0.0.23`。"
explain: "## 主要能力\n\n- **3D 建模与纹理**：用代码通过车削、扫掠、放样、样条、细分以及稀疏 SDF 雕刻和布尔运算构建网格；可在 Blood 中烘焙程序化 PBR 纹理和 HDR 环境，也可导入导出 glTF/GLB。\n- **路径追踪与着色**：在 Apple Silicon 上使用硬件加速的 MetalRT，并支持无头 Linux CPU/WGSL；包含 OpenPBR 材质、色散、次表面散射、毛发、物理相机、AgX/OCIO 胶片风格调色和可选的 Open Image Denoise。\n- **模拟与特效**：流体、飞溅、浅水、火焰和烟雾、破碎、毛发梳理、程序化树木、粒子、电弧，以及带口型同步的角色绑定。\n- **2D 动态与合成**：动态字体排版、独立图层、遮罩、平面与点跟踪、自定义 GPU 着色器和线性 EXR 素材。\n- **剪辑与交付**：多轨时间线和 `project` 命令行，支持剪切、变速、LUT，以及 H.264、HEVC、ProRes 和 EXR 导出。\n- **声音与母带**：让画面和声音保持在同一节拍网格上，可合成拟音和音乐、触发采样套件、在对白下压低音乐，并按 BS.1770-4 响度目标做母带。\n\n## 面向迭代与智能体\n\nREADME 称，每部影片会编译成一个约 5 MB 的原生二进制文件，每一帧独立渲染且输出确定，因此可以按任意顺序在多台机器上预览、验证或拆分帧，得到相同的像素和音频。它还能在渲染前于 CPU 上快速检查穿插、重叠和爆音，用 `--pick` 查看任意像素，用 `catalog` 搜索 API，并用 `--set` 调整参数而无需重新编译。"
usage: "## 适合谁\n\n希望用代码而不是图形界面制作影片、动画或动态图形的开发者，以及让编程智能体生成影片的用户。\n\n## 如何开始\n\n1. 在 macOS arm64 或 Linux x86_64 上安装：可用安装脚本 `curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh`，或 Homebrew `brew install anomalyco/tap/bloodshot`，Arch Linux 可用 AUR 包 `bloodshot-bin`。\n2. 安装脚本会校验签名，并把 `bloodshot` 安装到 `~/.local/bin`。\n3. 也可以从源码构建；Windows x64 为实验性支持。\n4. 参考仓库中的示例影片和 “Make a film” 文档开始制作。由于仍是 0.1.0 早期版本，接口可能变化。"
---
