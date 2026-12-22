---
slug: "gramcore"
term: "GramCore"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.83
url: "https://github.com/next-wong/gramcore"
locale: "zh"
excerpt: "GitHub 2026-12-22 爆发新仓 GramCore（next-wong/gramcore，首日 39 stars）：基于 CH32V103 的开源应变片电子秤固件，从零实现称重采样、中值+自适应滤波、双时间常数蠕变补偿、自动零点跟踪、OLED 界面与 PC 通信。"
intro: "**GramCore**（`next-wong/gramcore`）是 2026 年 12 月 22 日在 GitHub 发布的**基于 CH32V103C8T6 微控制器的开源应变片电子秤固件**（首日 39 stars）。\n\n该项目从零构建了一套完整的工业级精密称重软件栈，代码按 10 个功能目录清晰组织，覆盖从底层 ADC 采样、信号处理到 OLED 人机界面与 PC 数据通信的全流程。"
explain: "## 核心算法与功能\n\n- **数字滤波**：采用 3 点中值滤波（3-point median filter）结合自适应指数平滑，兼顾阶跃响应速度与静态读数稳定度。\n- **蠕变补偿（Creep Compensation）**：内置双时间常数滞后模型，实时估算并补偿应变片长期受载产生的蠕变漂移。\n- **去皮与自动零点跟踪**：支持 `CLR` 一键清零/去皮，以及空载稳定时的自动零点漂移修正。\n- **完整外设与交互**：集成 OLED 显示界面、按键交互、Flash 参数掉电保存与上位机数据链路。"
usage: "## 适合谁\n\n嵌入式开发者、RISC-V（CH32V 系列）玩家、自制高精度电子秤/称重传感器的硬件创客与自动化工程师。\n\n## 如何开始\n\n1. 访问 GitHub 仓库：[github.com/next-wong/gramcore](https://github.com/next-wong/gramcore)。\n2. 参考项目 10 大功能模块目录，在 CH32V103C8T6 开发板与应变片采集硬件上编译烧录。"
---
