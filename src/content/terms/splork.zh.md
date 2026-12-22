---
slug: "splork"
term: "Splork"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.85
url: "https://github.com/huami1314/splork"
locale: "zh"
excerpt: "GitHub 2026-12-22 爆发新仓 Splork（huami1314/splork，上线不足 4 小时 77 stars，GPL-3.0）：基于 hotd0g 二次开发的实验性 iOS 沙盒 PoC，可在 iOS 27.0.1 与 27.3+ 上仅凭普通签名 App Group 实现统一 MobileGestalt 缓存读写路径。"
intro: "**Splork**（`huami1314/splork`，GPL-3.0 协议）是 2026 年 12 月 22 日在 GitHub 新发布并迅速走红的**实验性 iOS 沙盒安全研究概念验证（PoC）项目**，上线不足 4 小时即达到 77 stars。\n\n该项目基于上游 `lostfnm/hotd0g` 进行二次开发，面向自有设备上的 iOS 沙盒机制与 MobileGestalt 缓存路径安全研究。"
explain: "## 技术要点\n\n- **基于 hotd0g 扩展**：保留上游 `hotd0g` 的沙盒可达性演示，并参照 `blobswap` 的衍生 PoC 模式独立命名与开源（GPL-3.0）。\n- **统一 MobileGestalt 缓存读写路径**：针对 **iOS 27.0.1 与 iOS 27.3+** 新增统一的 MobileGestalt 缓存读写路径演示。\n- **仅需普通签名 App Group**：无需 `system-groups` 或其他私有权限（private entitlements）。\n- **安全提示**：仓库明确提示仅限自有设备的安全研究与测试，且**不要在 LiveContainer 中运行**。"
usage: "## 适合谁\n\niOS 安全研究员、苹果系统沙盒机制研究者以及关注 iOS 27 安全边界的逆向工程人员。\n\n## 参考链接\n\n- GitHub 仓库：[github.com/huami1314/splork](https://github.com/huami1314/splork)（请务必先阅读 README 中的风险警告与 GPL-3.0 许可条款，仅在个人测试设备上使用）。"
---
