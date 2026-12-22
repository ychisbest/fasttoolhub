---
slug: "jdix"
term: "jdix"
date: "2026-12-22T12:33+08:00"
source: "gh"
score: 0.91
url: "https://github.com/jdx/jdix"
locale: "zh"
excerpt: "GitHub 热门项目 jdix（121 stars，by jdx）：用 Rust 从零净室重写的 MIT 开源 Nix 实现——包含求值器、存储层与构建器，无需守护进程、无需 /nix 目录，也不依赖现有 Nix 安装。"
intro: "**jdix**（`jdx/jdix`）是由知名开发工具作者 `jdx`（mise 等工具的作者）发起的 **Rust 净室（clean-room）开源 Nix 重新实现**，采用宽松的 **MIT 许可证**。\n\n它从零实现了 Nix 的**求值器（evaluator）、存储层（store）与构建器（builder）**，最大亮点是**无需后台守护进程（no daemon）、无需根目录下 `/nix`、也无需提前安装官方 Nix**。"
explain: "## 解决什么问题\n\nNix 的可复现构建与声明式环境能力广受推崇，但传统 Nix 在 macOS/Linux 上依赖 `/nix` 挂载点、多用户 daemon 以及 C++ 代码库，安装侵入性强、企业受限环境部署困难。jdix 尝试用现代 Rust 单体架构打破这些门槛。\n\n## 核心特性\n\n- **完全净室实现（MIT 许可）**：独立于 C++ Nix，便于嵌入其他工具链或商业环境。\n- **无 daemon、无 `/nix` 依赖**：显著降低在 CI、容器和非 root 机器上的接入成本。\n- **完整核心三件套**：覆盖求值器、store 与 builder。"
usage: "## 适合谁\n\n喜欢 Nix 可复现理念但受困于 `/nix` 与 daemon 运维成本的 DevOps、Rust 开发者与构建系统爱好者。\n\n## 如何开始\n\n1. 访问 GitHub 仓库：[github.com/jdx/jdix](https://github.com/jdx/jdix)。\n2. 查阅 README 中的编译与 CLI 用法，在隔离测试环境中试用 Nix 表达式求值与构建。"
---
