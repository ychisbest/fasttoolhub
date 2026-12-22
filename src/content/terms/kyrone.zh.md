---
slug: "kyrone"
term: "Kyrone"
date: "2026-12-22T08:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/kyronelabs/kyrone"
locale: "zh"
excerpt: "GitHub 新晋热门仓库 kyronelabs/kyrone（52 stars）：号称 AI 模型的“试金石（touchstone）”，用来验证你调用的 AI API 背后是否真的运行着你所付费的目标模型，防止中转站偷梁换柱或量化降级。"
intro: "**Kyrone**（`kyronelabs/kyrone`）是一个定位为“**AI 模型试金石（The touchstone for AI models）**”的开源 JavaScript 检测工具（发布首日即获 52 stars）。\n\n它的核心职责非常直接：验证某个第三方或中转 AI API 接口背后，是否真的在运行你所付费声明的那个模型，而不是被暗中替换成更廉价的小模型或过度量化版本。"
explain: "## 解决什么问题\n\n随着大模型 API 聚合商、代理中转站和推理云厂商越来越多，开发者经常怀疑接口被“偷换模型”或静默降级，但单靠肉眼聊天很难给出可靠结论。Kyrone 通过自动化探针与判定逻辑提供可复现的模型验真能力。\n\n## 核心价值\n\n- **API 防掺假验真**：帮助开发者与企业核验第三方模型接口的真实性。\n- **轻量易集成**：纯 JavaScript 实现，可轻松纳入 CI 监控或路由网关的健康检查流程。"
usage: "## 适合谁\n\n使用多云/中转大模型 API 的开发者、AI 应用运维团队，以及关注模型路由透明度的评测人员。\n\n## 如何使用\n\n1. 访问仓库：[github.com/kyronelabs/kyrone](https://github.com/kyronelabs/kyrone)。\n2. 配置待测 API Endpoint 与密钥，运行 Kyrone 检测任务即可获取模型真伪判定结果。"
---
