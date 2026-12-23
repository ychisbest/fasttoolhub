---
slug: "ptp-gateway-scan"
term: "ptp-gateway-scan"
date: "2026-12-23T12:32+08:00"
source: "x+gh"
score: 0.85
url: "https://github.com/pwntheprompt/ptp-gateway-scan"
locale: "zh"
excerpt: "PwnThePrompt 开源的首款 AI 基础设施安全审计工具 ptp-gateway-scan，只读、零依赖，用于快速发现自有资产中未设鉴权的自托管 AI 模型网关与接口。"
intro: "**ptp-gateway-scan** 是安全团队 **PwnThePrompt** 发布的首款开源安全工具，专注于在授权资产范围内检测**未配置身份鉴权的自托管 AI 推理端点与网关**。\n\n团队在发布背景中引用 CSA（云安全联盟）报告指出，2026 年 9 月曾监测到 36,769 个暴露在公网的自托管 AI 端点，其中仅 2.02% 返回了 HTTP 认证质询。ptp-gateway-scan 旨在以极简方式帮助运维与安全团队快速盘点内部暴露面。"
explain: "## 核心特点\n\n- **只读无害检测（Read-Only）**：仅做可见性盘点与鉴权状态探测，不对目标发起破坏性利用（官方强调“可达不等于可利用，只扫描自有授权资产”）。\n- **零外部依赖**：轻量化实现，无需复杂运行时环境即可集成到 CI/CD 或定期资产巡检脚本中。\n- **直击自托管 AI 暴露痛点**：精准覆盖企业与开发者自建的大模型网关、本地推理服务与 API 代理接口。"
usage: "## 适合谁\n\n企业安全运维（SecOps）、云安全审计人员以及部署了 Ollama、vLLM、LiteLLM 等自托管 AI 网关的 DevOps 团队。\n\n## 如何开始\n\n1. 获取源码与使用说明：[github.com/pwntheprompt/ptp-gateway-scan](https://github.com/pwntheprompt/ptp-gateway-scan)。\n2. 仅在明确获得授权的自有网段或测试环境中运行扫描，及时为未鉴权的 AI 端点补齐 API Key、mTLS 或内网访问控制。"
---
