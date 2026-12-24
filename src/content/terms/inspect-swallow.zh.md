---
slug: "inspect-swallow"
term: "Inspect Swallow"
date: "2026-12-24T20:32+08:00"
source: "x"
score: 0.7
url: "https://x.com/chokkanorg/status/2136061062361583958"
locale: "zh"
excerpt: "Inspect Swallow 是 Swallow 项目基于评测框架 Inspect AI 开发的扩展包，提供该项目自行实现或修改的智能体任务基准，覆盖日英共 9 类基准，并用于 Swallow LLM Leaderboard v2 的智能体任务评测。"
intro: "**Inspect Swallow** 是 Swallow 项目发布的评测扩展包，GitHub 仓库为 [swallow-llm/inspect-swallow](https://github.com/swallow-llm/inspect-swallow)。项目相关账号 @chokkanorg 于 2026 年 12 月 24 日 11:26 UTC（北京时间 19:26）在 X 上发帖：“Swallow LLM Leaderboard v2のエージェント評価に用いている「Inspect Swallow」を公開しました！🔍”（我们公开了用于 Swallow LLM Leaderboard v2 智能体评测的“Inspect Swallow”！）\n\nREADME 写道：“Inspect Swallow は，評価フレームワーク Inspect AI の拡張パッケージです。Swallowプロジェクト が実装または改変した，エージェント型タスクのベンチマークを提供します。”（Inspect Swallow 是评测框架 Inspect AI 的扩展包，提供 Swallow 项目实现或修改的智能体任务基准。）"
explain: "## 工作方式\n\nREADME 说明，Inspect AI 负责模型调用、工具和沙箱执行、评分和日志记录；安装本包后，可用 `inspect eval` 命令评测的基准中会增加 `inspect_swallow/*`。\n\n## 包含的基准\n\n| 分类 | 基准 | 任务 ID |\n|---|---|---|\n| 软件开发 | SWE-Bench Pro | `inspect_swallow/cais_swebenchpro` |\n| 软件开发 | DeepSWE v1.1 | `inspect_swallow/deepswe_v1_1` |\n| 信息检索 | BrowseComp | `inspect_swallow/browse_comp` |\n| 问答 | SimpleQA Verified | `inspect_swallow/simpleqa_verified` |\n| 问答（日语） | Japanese SimpleQA | `inspect_swallow/japanese_simpleqa` |\n| 客服应答 | tau2-bench | `inspect_swallow/tau2_{airline,retail,telecom}` |\n| 客服应答（日语） | J-tau | `inspect_swallow/j_tau_{airline,retail,telecom}` |\n| 后台办公业务 | EnterpriseOps-Gym v1.1 | `inspect_swallow/enterpriseops_gym_v1_1` |\n| 多轮指令遵循（日语） | J-MultiChallenge | `inspect_swallow/j_multichallenge` |\n\nX 帖子称其对应包括日语问答和客服应答在内的日英 9 种基准。\n\n## 外部服务与补丁\n\nSwallow 项目在 Web 搜索上使用 Tavily，在沙箱上使用 Daytona，但两者都不是必需的：沙箱可通过 `--sandbox` 指定 Docker、E2B、Modal 等，支持的任务可通过 `search_providers` 参数改用 Exa、Google 或模型提供方的搜索功能。仓库还提供可选的 `inspect-ai-patches`，用于修正 vLLM 或 OpenRouter 评测时 Inspect AI 的行为。\n\n## 背景与许可\n\nREADME 的致谢部分说明，该成果是在经济产业省和 NEDO 推进的 FRONTia 项目下，由产业技术综合研究所（AIST）和东京科学大学实施的。包以 MIT License 发布。"
usage: "## 适合谁\n\n开发和评测 LLM 智能体的研究者与工程师，尤其是关注日语智能体任务的团队。\n\n## 如何开始\n\n1. 克隆仓库：`git clone https://github.com/swallow-llm/inspect-swallow.git`，进入目录后执行 `uv sync --locked` 并激活虚拟环境。\n2. 设置 API 密钥，例如 `OPENAI_API_KEY`。\n3. 运行评测，例如 `inspect eval inspect_swallow/japanese_simpleqa --model openai/gpt-5.5 --limit 5`。\n4. 评测 vLLM 托管的模型时，用 `VLLM_BASE_URL` 指定地址；项目内部的基准设置位于 `task_settings/benchmarks`，可用 `--run-config` 指定。"
---
