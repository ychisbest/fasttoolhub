---
slug: "weight-xray"
term: "weight-xray"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.88
url: "https://github.com/aktor-lab/weight-xray"
locale: "zh"
excerpt: "GitHub 2026-12-22 爆发新仓 weight-xray（aktor-lab/weight-xray，首日 33 stars，MIT 协议）：无需下载完整模型分片、无需 GPU 或 PyTorch，即可对开源权重 LLM 执行 7 项确定性健康扫描、定位并无损裁剪死神经元的诊断工具。"
intro: "**weight-xray**（`aktor-lab/weight-xray`，MIT 协议）是由 **Aktor Lab** 于 2026 年 12 月 22 日发布的**开源大模型权重诊断与死神经元无损裁剪工具**（首日 33 stars）。\n\n它的最大亮点是**无需下载动辄数十上百 GB 的完整模型分片，也不需要 GPU、PyTorch 或 Hugging Face 登录**，仅凭 Python 3.10+ 和 `numpy` 即可对开源权重 LLM 做确定性体检并安全移除死神经元。"
explain: "## 核心能力\n\n- **7 项确定性权重法医扫描（7-scan forensic health suite）**：对开源模型权重做可复现的健康分析，所有数值均附可核验证据。\n- **死神经元检测与无损裁剪（Dead-Weight Scanner & Lossless Pruner）**：识别并安全删除开源 LLM 中的死神经元（dead neurons），减少无效参数负担。\n- **极低硬件与依赖门槛**：无需 GPU、无需安装 `torch`、无需下载完整模型分片，跨 macOS / Linux / Windows 均可运行。"
usage: "## 适合谁\n\n开源模型微调/合并研究者、推理优化工程师，以及想快速体检 Hugging Face 公开模型权重质量的开发者。\n\n## 如何开始\n\n1. 访问仓库：[github.com/aktor-lab/weight-xray](https://github.com/aktor-lab/weight-xray)\n2. 通过 `uvx` 一行命令零安装运行（需 Python 3.10+）：\n```bash\nuvx --with pillow --from git+https://github.com/aktor-lab/weight-xray weight-xray --help\n```"
---
