---
slug: "nomodem"
term: "NoModem"
date: "2026-12-21T20:32+08:00"
source: "gh"
score: 0.94
url: "https://github.com/jonathanmuller/NoModem"
locale: "zh"
excerpt: "GitHub 爆火硬件/无线电开源项目 jonathanmuller/NoModem（4 天 8,639 Stars）：在 5 美元的 ESP32-S3 芯片上无需蜂窝基带芯片、无需实体 SIM 卡，直接利用 Wi-Fi 射频以软件定义无线电与 SoftSIM 接入真实 LTE 移动网络并传输数据（基于 ESP-IDF 6.1.1，AGPL-3.0）。"
intro: "**NoModem** 是开发者 `jonathanmuller` 开源的硬核嵌入式无线电项目（AGPL-3.0 协议），上线 4 天便在 GitHub 斩获超过 8,600 颗星。\n\n它实现了在仅售约 5 美元的普通 **ESP32-S3** 开发板上直接接入真实 LTE 移动网络并传输数据——全程**无需独立蜂窝基带芯片，也无需实体 SIM 卡**，直接将板载 Wi-Fi 射频改造成软件定义 LTE 终端并配合 SoftSIM 运行。"
explain: "## 解决什么问题\n\n传统物联网设备若想接入 4G/LTE 蜂窝网络，必须额外采购蜂窝通信模块（如 SIM7600、EC20 等）并插卡，不仅硬件成本和功耗显著上升，还增加 PCB 体积。NoModem 探索了用极低成本通用 Wi-Fi MCU 通过软件定义方式直连蜂窝网络的极限可能。\n\n## 核心特性\n\n- **零基带芯片、零实体 SIM 卡**：复用任何标准 ESP32-S3 芯片的无线射频与 SoftSIM 实现 LTE 协议栈。\n- **基于 ESP-IDF 6.1.1**：完整开源固件工程，支持任意常见 ESP32-S3 开发板（如官方 ESP32-S3-DevKitC-1）。\n- **带宽支持**：当前 10 MHz 带宽已稳定可用（working），20 MHz 带宽处于实验支持阶段（experimental）。\n- **真实网络与数据通信**：并非模拟演示，可在合规测试环境下接入真实 LTE 网络收发数据。"
usage: "## 适合谁\n\n嵌入式开发者、软件定义无线电（SDR）爱好者、物联网硬件工程师以及对蜂窝协议底层实现感兴趣的通信研究者。\n\n## 如何上手\n\n1. 准备一块任意 **ESP32-S3** 开发板（如 ESP32-S3-DevKitC-1）并安装 **ESP-IDF 6.1.1** 开发环境。\n2. 克隆仓库并查阅硬件连接与测试基站说明：[github.com/jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)。\n3. 按文档配置 SoftSIM 参数与 10 MHz 频段，编译烧录固件进行实验（请注意遵守当地无线电频谱法规）。"
---
