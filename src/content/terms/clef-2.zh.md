---
slug: "clef-2"
term: "Clef 2"
date: "2026-12-21T12:32+08:00"
source: "x+web"
score: 0.89
url: "https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/"
locale: "zh"
excerpt: "Cloudflare 发布第二代开源权重决策模型 Clef 2（@cf/cloudflare/clef-2，Apache 2.0 权重同步上线 Hugging Face）：基于 Qwen4 MoE 底座，单次推理可读取文本、JSON 与最多 32 张图片并一次性回答多项判断问题，典型延迟约 100ms、长输入提速达 2.7 倍，在 X 上引发对其 HLE 60.1 分与托管成本的深度讨论。"
intro: "**Clef 2**（Workers AI 模型 ID `@cf/cloudflare/clef-2`）是 **Cloudflare** 发布的第二代 **开源权重多模态决策模型（decision model）**，权重以 **Apache 2.0** 协议公开在 Hugging Face，并同步上线 Cloudflare Workers AI。\n\n与通用对话模型不同，Clef 2 专为「分类、路由、风控审核、结构化判断与工具选择」等高并发决策任务设计：它基于全新的 **Qwen4 MoE** 底座，在单次前向推理中即可读取文本、JSON 和最多 **32 张图片**，典型请求响应时间约 **100ms**。"
explain: "## 解决什么问题\n\n线上业务中的内容审核、意图路由、表单核验、多条件打标通常需要低延迟、高一致性和低成本的结构化判断，直接调用大型对话模型既慢又贵。Clef 2 把多模态理解与单次多问决策合二为一。\n\n## 核心特性\n\n- **更快更准**：基于 Qwen4 MoE 架构，在分类、推理与工具调用上较初代 Clef 显著提升；典型请求约 100ms，长输入速度最高提升 2.7 倍。\n- **多模态单次批处理**：单次请求可同时传入文本、JSON 与最多 32 张图片，一次性输出多个判断结果。\n- **Apache 2.0 开源权重 + Workers AI 托管**：既可直接通过 Cloudflare Workers AI 按需调用，也可从 Hugging Face 下载权重自托管。\n- **选型注意点**：社区实测指出其在不同评测维度存在分化，且大参数 MoE 自托管需评估显存与成本，建议结合自身业务集实测后再切换线上路由。"
usage: "## 适合谁\n\n需要低延迟内容审核、工单/意图分类、多模态风控、Agent 路由与结构化抽取的后端及 AI 平台团队。\n\n## 如何上手\n\n1. 阅读 [Cloudflare 官方更新日志](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/) 了解接口格式与限制。\n2. 在 Cloudflare Workers AI 中直接调用 `@cf/cloudflare/clef-2` 进行小流量对比测试。\n3. 若需私有化部署，可前往 Hugging Face 获取 Apache 2.0 权重并评估推理吞吐与显存成本。"
---
