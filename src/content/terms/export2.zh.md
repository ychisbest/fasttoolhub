---
slug: "export2"
term: "Export²"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.74
url: "https://github.com/wrong-nebula/export2"
locale: "zh"
excerpt: "Export²（export2）是一个用纯 Rust 编写的创意文件转换工具，提供命令行、WebAssembly 引擎和桌面应用，可在 90 种图像、矢量、动画、3D、音频、字体和调色板格式之间转换，并把结构化编辑与格式转换合并为一步。"
intro: "**Export²**（仓库名 export2）是 GitHub 用户 wrong-nebula 发布的开源文件转换工具，仓库 [wrong-nebula/export2](https://github.com/wrong-nebula/export2) 创建于 2026 年 12 月 24 日 03:21 UTC（北京时间 11:21），描述为 “IFTTT for creative files: deterministic conversion & pipelines across 90 formats (Rust CLI, WASM, Tauri v2)”。README 开头写道：“Convert and edit creative files in one step. Export² is a pure-Rust CLI, WebAssembly engine, and desktop app for transforming 90 image, vector, animation, 3D, audio, font, and palette formats.”（一步完成创意文件的转换与编辑。Export² 是纯 Rust 的命令行工具、WebAssembly 引擎和桌面应用，可处理 90 种图像、矢量、动画、3D、音频、字体和调色板格式。）项目采用 MIT 许可证。上一轮扫描时它尚未进入 GitHub 候选池，本轮已被收录进候选并获得约 28 star。"
explain: "## 核心能力\n\n- **多格式转换**：覆盖图像、矢量、动画、3D、音频、字体和调色板等 90 种格式。\n- **转换与编辑合一**：README 说明可以把结构化编辑（去除图层、重新着色、调整尺寸、简化网格、归一化）与格式转换串联起来，也可以对整个文件夹运行 YAML 配方（recipe）。\n- **确定性流水线**：仓库描述强调 deterministic conversion & pipelines，即相同输入和配置得到相同结果，便于自动化。\n- **多种形态**：命令行工具、WASM 引擎和基于 Tauri v2 的桌面应用。\n\n## 命令示例\n\nREADME 给出的例子包括：\n\n- `export2 inspect logo.svg`：查看图层、颜色、尺寸或 3D 材质。\n- `export2 convert logo.svg -o logo.png --strip-layers hidden --recolor red:#1d4ed8 --width 512`：去掉隐藏图层、把红色改为蓝色、调整宽度并导出 PNG。\n- `export2 run examples/design-pipeline.yaml .`：对文件夹运行配方，或监听新文件。"
usage: "## 适合谁\n\n设计师、前端和创意工具开发者，以及需要批量、可重复地转换素材的团队。\n\n## 如何安装\n\n1. 从 [GitHub Releases](https://github.com/wrong-nebula/export2/releases/latest) 下载预编译的命令行压缩包或桌面安装包（.dmg、.deb、.AppImage、.msi、.exe），支持 macOS、Linux 和 Windows。\n2. 或从源码安装：`cargo install --git https://github.com/wrong-nebula/export2 export2-cli`。\n3. 先用 `export2 inspect` 查看文件结构，再用 `export2 convert` 做单文件转换，批量处理时编写 YAML 配方并用 `export2 run` 执行。"
---
