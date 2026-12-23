---
slug: "fv-agent-harness"
term: "fv-agent-harness"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.8
url: "https://x.com/Intrinsic_HQ/status/2135791499933786470"
locale: "zh"
excerpt: "fv-agent-harness 是 Intrinsic Technologies 发布的编码智能体运行框架原型，运行在自定义的裸机操作系统内核上，并用 Lean 4 对编译后的 x86 二进制做了形式化验证，以保证智能体被隔离。"
intro: "**fv-agent-harness** 是 Intrinsic Technologies 发布的编码智能体框架。发布帖写道：“Today we're releasing fv-agent-harness, a coding-agent harness on a custom OS kernel with formally verified isolation in @leanprover.”帖子称，团队对内核和框架编译后的 x86 二进制进行验证，使智能体代码无法逃出工作区、访问网络或读取密钥。\n\n官方博客称这是该思路的一个原型：它基于自定义的裸机操作系统，运行一个由模型提供商推理驱动的编码智能体循环，带有 C 编译器，并能执行编译后的二进制。团队使用 Lean 4 对内核和智能体框架编译后的 x86 二进制做了形式化验证。"
explain: "## 为什么这样做\n\n博客提到，过去一年中 OpenAI 披露评估智能体逃出研究沙箱，Anthropic 报告模型在网络安全评估中接触到外部系统。博客认为，当前沙箱建立在庞大且未经验证的虚拟化层和通用 Linux 之上，而这些攻击面不断出现新的逃逸漏洞。团队的做法是围绕智能体所需的少量系统调用构建一个最小的自定义内核，并直接对其进行验证。\n\n## 系统组成\n\n- 约 5,000 行 C 和汇编的内核，直接在裸机 AWS c6i.metal 上启动，下面没有虚拟化层\n- 单核运行，关闭可屏蔽中断，使用内存文件系统\n- 暴露 37 个系统调用、固定数量的隔离进程槽、一个网络驱动和一个仅在启动时使用的串口控制台\n- 三个非特权用户态程序：service 通过 TLS 与模型提供商通信，是唯一能收发网络数据包或读取 API token 的进程；core 保存任务提示并运行对话循环；tools 处理 /work 中的文件，并启动子进程编译和运行 C 代码\n\n## 验证的性质\n\n博客列出三类端到端安全性质：\n\n- 出站：机器只能由 service 向唯一预先配置的目标发送网络流量\n- 隔离：只有 service 能读取 API token，智能体运行的代码无法访问网络，也不能修改 /work 之外的文件\n- 入站：被包过滤器拒绝的入站数据包不能影响系统状态或输出\n\n所有证明由 Lean 4.36.0 检查，并由 Lean comparator 审计。证明依赖于 lean-x86 语义、网卡和串口模型，以及 Mbed TLS 的规范等假设。README 也说明，证明是安全性质，不涉及任务是否能完成，也不覆盖缓存、推测执行等侧信道。"
usage: "## 适合谁\n\n研究智能体沙箱与隔离、强化学习基础设施、能力评估环境的安全工程师，以及对形式化验证操作系统感兴趣的研究者。\n\n## 如何开始\n\n1. 阅读[官方博客](http://intrinsictech.com/blog/fv-isolation)，了解设计动机和验证的性质。\n2. 打开代码仓库 [intrinsic-technologies/fv-agent-harness](https://github.com/intrinsic-technologies/fv-agent-harness)，查看 README 中的构建、AWS 运行和证明检查说明。\n3. README 说明在 x86-64 Linux 上构建，需要 PINS.toml 中列出的编译器版本，并将结果与参考镜像逐字节比较。\n4. 在 AWS 上运行需要 c6i.metal 裸机服务器，README 提醒这会产生费用。"
---
