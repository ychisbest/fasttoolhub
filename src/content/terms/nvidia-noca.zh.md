---
slug: "nvidia-noca"
term: "NVIDIA NOCA"
date: "2026-12-22T16:32+08:00"
source: "x+gh"
score: 0.94
url: "https://github.com/NVIDIA/NOCA"
locale: "zh"
excerpt: "NVIDIA 开源计算机操作智能体 NVIDIA NOCA（NVIDIA Open Computer Agent）：面向隔离目标主机的 Computer-Use Agent 与 CLI，可执行桌面应用、浏览器及终端工作流。"
intro: "**NVIDIA NOCA**（全称 **NVIDIA Open Computer Agent**，仓库 `NVIDIA/NOCA`）是英伟达开源的 **Computer-Use Agent** 与命令行工具。\n\n它专为在**隔离目标主机**上运行自动化任务而设计，能够统一操作**桌面 GUI 应用、网页浏览器与系统终端**，将多模态感知与命令行执行整合到一套开源框架中。"
explain: "## 解决什么问题\n\n真实的企业与个人工作流往往跨越网页、本地桌面软件和终端命令，单一 API 或纯浏览器自动化工具难以打通全链路；同时直接让 Agent 操作宿主机又存在显著安全风险。NOCA 通过“隔离目标机 + 统一桌面/浏览器/终端执行层”兼顾通用性与安全边界。\n\n## 核心特性\n\n- **全栈 Computer-Use**：覆盖网页浏览、桌面应用点击输入与终端命令执行。\n- **CLI 优先架构**：便于集成进 CI/CD、自动化评测流水线与远程运维脚本。\n- **隔离执行模型**：面向受控隔离的目标机器运行，降低误操作对主工作环境的影响。"
usage: "## 适合谁\n\n构建桌面/浏览器自动化 Agent、企业 RPA 替代方案以及 Computer-Use 基准评测的开发者与研究团队。\n\n## 如何开始\n\n1. 访问 GitHub 仓库：[github.com/NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)。\n2. 按仓库说明准备隔离目标环境并配置 NOCA CLI 与模型后端即可开始运行任务。"
---
