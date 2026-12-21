---
slug: "bob-3d"
term: "Bob"
date: "2026-12-21T16:32+08:00"
source: "gh"
score: 0.9
url: "https://github.com/Bndrwe/bob"
locale: "zh"
excerpt: "GitHub 爆火新项目 Bndrwe/bob（3 天 2,581 Stars）：专为 AI Agent 打造的 3D 建模、灯光与路径追踪渲染引擎，整个程序仅为一个 1.15 MB 无依赖静态二进制文件，支持 Agent 写简短脚本、读取引擎自检反馈并自动纠错输出 3D 模型、图片或视频。"
intro: "**Bob**（`github.com/Bndrwe/bob`）是一款专为 **AI Agent** 设计的超轻量级 **3D 建模、灯光布置与路径追踪渲染引擎**，在 GitHub 发布 3 天内即斩获 2,580+ Stars。\n\n整个引擎被编译为单个仅 **1.15 MB**、零外部依赖的静态二进制文件：你只需告诉 AI Agent 想要什么，Agent 编写简短的 Bob 脚本并运行，根据 Bob 返回的自动校验结果不断自我修正，最终交付可用的 3D 模型、静帧图片或视频。"
explain: "## 解决什么问题\n\n传统 3D 软件（如 Blender）体量庞大、API 复杂且依赖 GUI 交互，AI Agent 很难快速编写无错脚本并验证视觉结果。Bob 把 3D 建模与路径追踪收敛为极简 CLI 工具和结构化反馈闭环，专为 LLM 编程调用优化。\n\n## 核心特性\n\n- **极致轻量单文件**：仅 `1,150,624` 字节静态二进制，零依赖，一行命令即可安装，秒级启动。\n- **AI Agent 闭环自检**：内置场景与几何检查机制，能向 Agent 反馈错误或构图问题，方便 Agent 自动迭代修复。\n- **完整渲染管线**：原生支持 3D 建模、布光与路径追踪渲染，可直接输出模型文件、图像与视频。\n- **兼容传统 3D 工具**：生成的文件可在 Blender 或其他主流 3D 工具中继续手动精修。"
usage: "## 适合谁\n\n正在构建能自主生成 3D 资产、产品渲染图或短视频的 AI Agent 开发者、独立游戏制作者与自动化内容团队。\n\n## 如何上手\n\n1. 前往 [Bndrwe/bob](https://github.com/Bndrwe/bob) 下载对应平台的最新静态二进制包或使用 README 中的一键安装命令。\n2. 将 Bob CLI 作为工具暴露给你的编码 Agent（如 Claude Code、Codex 等），让它根据自然语言需求编写并执行 Bob 脚本。\n3. 如需人工细调，将导出的 3D 文件直接导入 Blender 进行二次编辑。"
---
