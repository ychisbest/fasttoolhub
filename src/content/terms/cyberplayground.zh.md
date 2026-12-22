---
slug: "cyberplayground"
term: "CyberPlayground"
date: "2026-12-22T12:33+08:00"
source: "hf"
score: 0.9
url: "https://huggingface.co/papers/2612.18102"
locale: "zh"
excerpt: "Hugging Face 热门论文与数据集 CyberPlayground：面向仓库级 Agent 漏洞发现的可控基准测试，避免历史 CVE 预训练污染，并能诊断安全审计 Agent 为何发现或漏报漏洞。"
intro: "**CyberPlayground** 是发布在 Hugging Face 的仓库级 **AI 安全审计 Agent** 基准测试与配套数据集（论文 *CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery*，数据集 `cyberplayground-bench/cyberplayground`）。\n\n它旨在系统评测大语言模型 Agent 在真实软件代码库中发现安全漏洞的能力，同时克服传统安全基准易受预训练数据污染、缺乏可控诊断维度的问题。"
explain: "## 解决什么问题\n\n用已知公开 CVE 评测代码审计 Agent 容易出现预训练记忆污染，而简单合成语料又往往脱离真实工程复杂度；更关键的是，仅看最终命中率的“结果型榜单”很难解释 Agent 为什么能找到某些漏洞却漏掉另一些。CyberPlayground 通过可控构造与细粒度评估给出更清晰的诊断信号。\n\n## 核心价值\n\n- **仓库级真实语境**：聚焦完整代码库中的跨文件审计而非孤立代码片段。\n- **降低 CVE 污染风险**：避免模型仅靠背诵历史漏洞编号拿高分。\n- **可解释的诊断评测**：帮助研究团队定位 Agent 在检索、推理或验证环节的短板。"
usage: "## 适合谁\n\n安全大模型研究者、AppSec 自动化团队，以及构建代码审计 / 红队 Agent 的工程师。\n\n## 如何获取\n\n1. 查看论文详情：[huggingface.co/papers/2612.18102](https://huggingface.co/papers/2612.18102)。\n2. 浏览与下载数据集：[huggingface.co/datasets/cyberplayground-bench/cyberplayground](https://huggingface.co/datasets/cyberplayground-bench/cyberplayground)。"
---
