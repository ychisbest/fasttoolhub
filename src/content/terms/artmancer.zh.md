---
slug: "artmancer"
term: "Artmancer"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.7
url: "https://github.com/0velia/artmancer"
locale: "zh"
excerpt: "Artmancer 是一个 Windows 原生的本地 AI 图像生成与编辑应用，用 Rust 编写，无需 Python、ComfyUI、节点或 CUDA 工具包，解压即用，模型下载后可离线运行。"
intro: "**Artmancer** 是 GitHub 用户 0velia 发布的本地图像生成应用，仓库 [0velia/artmancer](https://github.com/0velia/artmancer) 创建于 2026 年 12 月 24 日 05:18 UTC（北京时间 13:18），描述为 “A simple Windows app that makes and edits images on your own PC. No Python, no nodes.”。README 标语是：“Unzip, start, type a prompt, get an image. No Python. No setup.”（解压、启动、输入提示词、得到图片。无需 Python，无需配置。）"
explain: "## 特点\n\nREADME 介绍：“Artmancer makes and edits images on your own Windows PC. It's a native program written in Rust, down to the code that runs the models: no Python, no ComfyUI running behind it, no nodes, no terminal, no CUDA toolkit to install. Everything it needs is in the zip, and the models are a click away inside the app. No account, no cloud: once you have your models it works offline, and nothing you type or make leaves your PC.”（Artmancer 在你自己的 Windows 电脑上生成和编辑图片。它是用 Rust 编写的原生程序，连运行模型的代码也是 Rust：不需要 Python，背后没有 ComfyUI，没有节点，不需要终端，也不用安装 CUDA 工具包。所需的一切都在压缩包里，模型可在应用内一键下载。无需账号、不用云端：模型下载后可离线工作，你输入和生成的内容都不会离开电脑。）\n\n- **零配置**：解压即用，首次启动选择模型后自动下载。\n- **基于 Rust**：模型推理、放大和窗口界面是同一个程序，基于 candle 和 egui，部分使用 CUDA 加速。\n- **适合普通显卡**：大模型可在 12 GB 显存上运行，部分参数在需要前暂存在主内存中。\n- **不自动更新**：程序不会自行更新，所有依赖都在自己的文件夹中，避免环境损坏。\n\nREADME 示例图使用 MOSS-Image 模型、8 步生成并放大到两倍。除普通 NVIDIA 驱动外不需要其他软件。"
usage: "## 适合谁\n\n想在本地生成或编辑 AI 图片、但不想配置 Python 环境或 ComfyUI 的 Windows 用户。\n\n## 如何开始\n\n1. 从 [0velia/artmancer](https://github.com/0velia/artmancer) 的发布页下载 Windows 压缩包。\n2. 解压并启动程序，首次运行时选择一个模型并等待下载。\n3. 输入提示词生成图片，或使用编辑功能修改已有图片；需要时开启放大。\n4. 需要 NVIDIA 显卡和正常安装的驱动；显存较小的显卡可选择较小的模型。"
---
