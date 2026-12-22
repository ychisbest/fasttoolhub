---
slug: "sculta"
term: "Sculta"
date: "2026-12-23T04:32+08:00"
source: "x+gh"
score: 0.92
url: "https://github.com/wrong-nebula/sculta"
locale: "zh"
excerpt: "X 与 GitHub 热门开源项目 Sculta（wrong-nebula/sculta，35.9k stars）：专为 AI Agent 打造的纯 Rust 轻量级无头 3D 建模引擎（约 1.7 MB 原生 / 0.8 MB WASM），提供 CLI、WASM 与 MCP Server，替代笨重的无头 Blender。"
intro: "**Sculta**（`wrong-nebula/sculta`）是一款专为 AI Agent 设计的**纯 Rust 无头 3D 多面体与 B-rep 建模引擎**，原生二进制仅约 1.7 MB（WASM 版约 0.8 MB），提供 CLI、WASM 与 MCP Server 三种接入方式。\n\n它旨在取代 AI Agent 调用 953 MB 无头 Blender 与脆弱 `bpy` 脚本的传统方案，用紧凑的声明式管道语言 **Sculta-Pipe** 完成网格建模、布尔运算与零 GPU 棚拍级预览渲染。"
explain: "## 核心特性\n\n- **极致轻量无头替代**：单个纯 Rust 可执行文件替代整套 Blender 桌面依赖，启动与迭代速度极快。\n- **AI 友好的声明式语言**：通过 `Sculta-Pipe`、语义化边/面选择器、默认严格流形（Manifold）CSG 布尔运算与事务快照，显著降低大模型生成 3D 脚本的出错率。\n- **内置零 GPU 渲染与 MCP 支持**：自带无 GPU 棚拍预览渲染器，并通过 MCP Server 直接向各类 AI 编程或设计 Agent 暴露 3D 建模能力。"
usage: "## 适合谁\n\n构建 3D 生成智能体、工业/游戏资产自动化管线、以及需要在无头服务器或浏览器 WASM 环境中进行程序化建模的开发者。\n\n## 如何开始\n\n1. 访问 GitHub 仓库：[github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)。\n2. 安装原生 CLI 或将 Sculta MCP Server 接入你的 AI Agent，使用 `Sculta-Pipe` 生成并预览 3D 模型。"
---
