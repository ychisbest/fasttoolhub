---
slug: "alderson"
term: "Alderson"
date: "2026-12-24T04:32+08:00"
source: "x+hf"
score: 0.74
url: "https://x.com/nickvernij/status/2135815978491531651"
locale: "zh"
excerpt: "Alderson 是 Divergent Labs 以研究预览形式开源的攻击检测模型，在 CPU 上运行，可打包进约 70 MB 的容器，实时分析 HTTP 流量、CloudTrail 和主机日志。"
intro: "**Alderson** 是一个攻击检测模型。发布帖写道：“We built an attack detection model that runs on a CPU and ships in a 70 MB container.”并说明它实时观察 HTTP 流量、CloudTrail 和主机日志，寻找人类和 AI 攻击者，包括 ARTEX 等工具。帖子称权重和 Rust sidecar 以开源研究预览形式发布。\n\nGitHub 仓库 divergentlabsxyz/alderson 的 README 说明，Alderson 是一个自托管的流式遥测分类器，以及用 Rust 编写的 Envoy 授权 sidecar。它通过 ONNX Runtime 在 CPU 上运行，因此不需要 GPU 或安装 PyTorch。"
explain: "## 公开指标\n\nREADME 和模型卡给出的数据：\n\n- 在 SOCBench Detection 基准上，平衡准确率为 99.6%，定义为 (TPR + TNR) / 2，且没有标记任何良性样本\n- 在多来源实时流量上，平衡准确率为 91.4%\n- 单个请求在 CPU 上的 p50 延迟为 1.61 ms\n- 多 worker 的 CPU 执行下，`aldersond` 可持续处理每秒 2,189 个事件\n- 去除符号后的 Rust 二进制为 5.5 MB，每个被跟踪实体占用 2 KB 内存\n- 模型有 454 万个活跃的非嵌入参数\n\nElliot 的博客补充说，在一次未参与训练的 HTTP 流量测试中，Alderson 识别出 84% 的恶意客户端，且没有标记任何合法客户端。\n\n## 工作方式\n\n- 通过 v3 gRPC 或 HTTP 外部授权与 Envoy 连接\n- 输出 OCSF v1.x 检测结果和 Prometheus 指标\n- 在评分或输出告警前，会脱敏 Bearer token、JWT、API key、SSN 和支付卡号\n- 模型文件为 ONNX 和 SafeTensors 格式，不含 pickle，启动时校验 SHA-256\n\n## 注意事项\n\nREADME 标注为研究预览，建议在对生产流量启用内联拦截之前先以影子模式运行，并与现有安全控制一起部署。许可证为 Apache-2.0。"
usage: "## 适合谁\n\n需要在自有基础设施中检测 Web 攻击、云账户异常或主机异常的安全和运维团队。\n\n## 如何开始\n\n1. 打开仓库 [divergentlabsxyz/alderson](https://github.com/divergentlabsxyz/alderson) 或 [Hugging Face 模型卡](https://huggingface.co/divergentlabs/alderson)。\n2. 用 `hf download divergentlabs/alderson --include \"onnx/*\" --local-dir ./models/alderson` 下载模型权重。\n3. 用 `cargo build --release --manifest-path rust/aldersond/Cargo.toml` 构建 Rust sidecar，并用 `--bundle ./models/alderson/onnx` 启动。\n4. 向 `/v1/score` 发送事件进行评分，或通过 `docker compose -f deploy/docker-compose.yml up --build` 与 Envoy 一起运行。\n5. 先在监控模式下运行，检查它会拦截哪些请求，再考虑启用拦截。"
---
