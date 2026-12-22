---
slug: "chiplesslrs"
term: "ChiplessLRS"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.84
url: "https://github.com/HoarderSam/ChiplessLRS"
locale: "zh"
excerpt: "GitHub 2026-12-22 爆发新仓 ChiplessLRS（HoarderSam/ChiplessLRS，首日 27 stars）：无需专用射频芯片的 ExpressLRS 接收机，直接用 Seeed Studio XIAO ESP32-S3 自带 Wi-Fi 射频接收 ELRS 2.4 GHz 数据包并驱动 6 路 PWM 舵机输出。"
intro: "**ChiplessLRS**（`HoarderSam/ChiplessLRS`）是 2026 年 12 月 22 日在 GitHub 发布的一款硬核开源无线电项目（首日 27 stars）：**无需外接 LoRa/射频芯片的 ExpressLRS（ELRS）接收机**。\n\n它仅靠一块常见的 **Seeed Studio XIAO ESP32-S3** 开发板，直接复用芯片自带的 2.4 GHz Wi-Fi 射频前端接收 ExpressLRS 3.x 数据包，并输出 6 路 PWM 舵机控制信号。"
explain: "## 技术亮点\n\n- **零外置射频芯片**：传统 ELRS 接收机依赖 SX1280/SX1281 等专用射频收发芯片；ChiplessLRS 直接利用 ESP32-S3 内置 2.4 GHz Wi-Fi 射频硬件完成 ELRS 数据包接收。\n- **兼容 ELRS 3.x 协议**：可直接对接现有的 ExpressLRS 3.x 2.4 GHz 遥控生态。\n- **6 路 PWM 舵机输出**：开箱驱动多路航模/固定翼/车模舵机，极简 BOM 成本。"
usage: "## 适合谁\n\nFPV 无人机与固定翼航模玩家、ExpressLRS 爱好者，以及热衷于软件定义无线电与 ESP32 底层射频黑客技术的硬件极客。\n\n## 如何开始\n\n1. 访问 GitHub 仓库：[github.com/HoarderSam/ChiplessLRS](https://github.com/HoarderSam/ChiplessLRS)。\n2. 准备一块 Seeed Studio XIAO ESP32-S3，按仓库文档编译烧录并与你的 ELRS 3.x 遥控器对频测试。"
---
