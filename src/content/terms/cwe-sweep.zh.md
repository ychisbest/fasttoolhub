---
slug: "cwe-sweep"
term: "CWE-sweep"
date: "2026-12-23T08:32+08:00"
source: "x"
score: 0.91
url: "https://x.com/CollinearAI/status/2135477100132131061"
locale: "zh"
excerpt: "Collinear AI 在 X 上发布的网络安全智能体评测基准 CWE-sweep v0：在零提示条件下向 AI Agent 提供真实开源代码库，考察其在单次运行中自主发现并修复已知安全漏洞的能力。"
intro: "**CWE-sweep**（首版为 **CWE-sweep v0**）是 **Collinear AI** 发布的自动化网络安全智能体评测基准，聚焦真实开源代码库中的端到端漏洞挖掘与修复。\n\n与给出文件定位或漏洞线索的传统测试不同，CWE-sweep 在**零提示（zero hints）**条件下把完整真实代码库交给 AI Agent，要求其在单次运行中自主定位安全漏洞并提交有效补丁。官方首轮评测显示，当前最强模型约能发现一半已知漏洞，但仅能成功修复约三分之一。"
explain: "## 核心特点\n\n- **零提示真实场景**：直接面对真实开源仓库，不提前告知漏洞类型或所在文件，更贴近实际安全审计。\n- **发现 + 修复双指标**：同时衡量模型“找得到（detection）”和“修得对（remediation）”的闭环能力，暴露前沿模型的真实短板。\n- **单次自治运行**：考验 Agent 在大代码库中自主规划检索、验证漏洞与编写补丁的长程执行力。"
usage: "## 适合谁\n\nAI 安全评测团队、AppSec / 代码审计工程师，以及研发自动化漏洞修复（Auto-Remediation）Agent 的团队。\n\n## 如何开始\n\n1. 查看 Collinear AI 的发布帖与首轮评测结论：[x.com/CollinearAI/status/2135477100132131061](https://x.com/CollinearAI/status/2135477100132131061)。\n2. 关注 Collinear AI 后续公布的具体任务集、评测脚本与模型排行榜。"
---
