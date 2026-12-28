---
slug: "openpe"
term: "OpenPE"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.8
url: "https://x.com/azeships/status/2136218358353899539"
locale: "zh"
excerpt: "它叫 OpenPE（由 TU Eindhoven、西湖大学、UC Berkeley、UCLA、MIT 和格拉斯哥大学共同开发）。"
intro: "**OpenPE** 是一个开源的电路板 AI 桌面工作台，面向电力电子，例如电源、变换器和电机驱动。仓库为 [github.com/Open-Power-Electronics/OpenPE](https://github.com/Open-Power-Electronics/OpenPE)。2026 年 12 月 25 日（北京时间），X 用户 @azeships 发帖：“Researchers from MIT, UC Berkeley, and four other universities open-sourced an AI workbench for circuit boards.”（来自 MIT、UC Berkeley 和其他四所大学的研究者开源了一个电路板 AI 工作台。）帖子说明它由 TU Eindhoven、西湖大学、UC Berkeley、UCLA、MIT 和格拉斯哥大学共同开发。\n\nREADME 写道：“OpenPE is an open-source, AI-native desktop workbench for power electronics. Schematic, Layout, Assembly and Source share a local native KiCad 10 project and a single undo history.”（OpenPE 是一个面向电力电子的开源、AI 原生桌面工作台。原理图、布局、装配和源码共用一个本地原生 KiCad 10 项目和同一份撤销历史。）"
explain: "## 与智能体协作\n\n帖子称，连接 Claude Code、Codex、Antigravity、DeepSeek Harness 或 Pi 后，智能体可以读取当前打开的项目，对原理图、电路板布局和 3D 装配提出修改建议，并运行电路仿真。在 Review（审阅）模式下，由你决定应用哪些建议的修改。README 说明，OpenPE 会检测本地的 Codex、Claude Code、DeepSeek Harness、Pi 和 Antigravity 命令行工具，可在 Settings → Agents 中检查路径。\n\n## 不使用 AI 也能做的事\n\n- 直接编辑 KiCad 10 项目；\n- 在不安装 KiCad 的情况下运行设计规则检查并导出 Gerber；\n- 估算电路板温度和电压降；\n- 审查布局中的 EMC 风险。\n\n## 使用前须知\n\n帖子提醒：它是早期的 v0.3.0 预发布版本，没有自动布线器；内置检查与 KiCad 并非一一对应，EMC 工具用于设计审查而不是合规认证；在用户的一块 115 个元件、4 层的电路板上，它发现了一个真实的电源短路，但完整设计检查和内置 AI 遇到了规模限制；订板之前应自行检查输出文件。它免费提供 Windows、Linux 和 Apple Silicon Mac 版本，采用 Apache-2.0 许可证。"
usage: "## 适合谁\n\n设计电源、变换器和电机驱动等电力电子电路板的工程师、研究者和学生，以及希望让编程智能体协助检查电路板的用户。\n\n## 如何开始\n\n1. 从 [GitHub 仓库](https://github.com/Open-Power-Electronics/OpenPE) 下载适合你系统的版本。\n2. 打开 KiCad 10 项目，在原理图、布局和装配视图之间切换。\n3. 如需 AI 协助，在设置中连接受信任的智能体命令行工具，并使用 Review 模式逐项确认修改。\n4. 导出 Gerber 前，自行核对设计规则检查结果。"
---
