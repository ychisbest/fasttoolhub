---
slug: "backofficebench"
term: "BackOfficeBench"
date: "2026-12-21T20:32+08:00"
source: "hf"
score: 0.86
url: "https://huggingface.co/datasets/llamaindex/BackOfficeBench"
locale: "zh"
excerpt: "LlamaIndex 在 Hugging Face 发布的企业后台长程代理评测基准与 Harbor RL 环境 BackOfficeBench（backofficebench.ai）：构建 20 家仿真公司及其真实运营历史、制度与记录，检验 AI Agent 能否在单次连续会话中胜任 3 至 6 个工作日的真实后台岗位工作。"
intro: "**BackOfficeBench** 是 **LlamaIndex** 推出的长程 AI 代理评测基准与强化学习环境（项目站 `backofficebench.ai`，Hugging Face 数据集 `llamaindex/BackOfficeBench`）。\n\n它直面一个极具商业价值的问题：**AI Agent 能否真正接管一份企业后台（back-office）岗位？** 为此它搭建了 20 家各有独立历史与规章制度的仿真公司，对代理进行跨多日的连续实战考核。"
explain: "## 解决什么问题\n\n现有的 Agent 基准大多聚焦于孤立的单步问答或短时编码任务，很难反映企业日常财务、行政、运营等后台岗位中“跨多天、读文档、守制度、操作业务系统”的真实复杂度。BackOfficeBench 填补了长程企业文档与业务流评测的空白。\n\n## 核心特性\n\n- **20 家高仿真企业环境**：每家公司都有独立的运营历史、内部政策文件与业务系统记录（`companies.jsonl`）。\n- **3–6 个连续工作日考核**：Agent 扮演具体后台角色，在单次连续会话中完成长达 3 到 6 个工作日的日常工作并在公司记录系统中执行真实操作。\n- **支持 Harbor RL 环境**：不仅用于模型打分与排行榜对比，还原生适配 Harbor 强化学习环境，便于训练文档理解与长程办公代理。"
usage: "## 适合谁\n\n企业级 AI Agent 研发团队、模型评测研究者，以及正在训练长程办公/文档自动化强化学习代理的算法工程师。\n\n## 如何上手\n\n1. 访问项目官网查看任务样例、评测方法与排行榜：[backofficebench.ai](https://backofficebench.ai/)。\n2. 在 Hugging Face 获取基准数据集与配置：[llamaindex/BackOfficeBench](https://huggingface.co/datasets/llamaindex/BackOfficeBench)。\n3. 通过 Harbor 环境接入你的 Agent，在 20 家仿真公司任务上评估长程一致性与政策合规率。"
---
