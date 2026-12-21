---
slug: "chipcell"
term: "ChipCell"
date: "2026-12-22T00:32+08:00"
source: "gh"
score: 0.93
url: "https://github.com/whstudio123/ChipCell"
locale: "zh"
excerpt: "GitHub 首日爆火嵌入式无线电项目 whstudio123/ChipCell（发布当天 384 Stars）：在单颗 ESP32-S31 微控制器上塞进整套 LTE 基站，一颗芯片即可发射 LTE 信号、认证测试 SIM 卡并让真实手机加载网页。"
intro: "**ChipCell** 是开发者 `whstudio123` 在 GitHub 开源的超微型 LTE 基站项目（发布首日即突破 380 Stars），围绕一个极客问题展开：如果只想让一台手机加载一个网页，LTE 基站到底能做多小？\n\n答案是——**单颗 ESP32-S31 微控制器**。同一颗芯片同时完成 LTE 射频发射、测试 SIM 卡鉴权以及向接入手机提供网页服务。"
explain: "## 解决什么问题\n\n传统 LTE 基站实验通常依赖昂贵的 SDR 硬件（如 USRP、BladeRF）加上高算力主机运行 srsRAN 或 OpenAirInterface。ChipCell 将最小可用 LTE 基站压缩到了单颗低成本 MCU 上，成为继 NoModem 之后又一个引爆嵌入式圈的“单片机蜂窝通信”里程碑。\n\n## 核心特性\n\n- **单芯片全栈 LTE 基站**：单颗 ESP32-S31 同时承担 LTE 信号发射、测试 SIM 认证和 HTTP 网页服务。\n- **极简实验架构**：无需外接基带处理主机，即可在受控实验室环境下让普通手机附着并加载页面。\n- **严格合规与射频安全提示**：项目明确警告仅限获得授权且配备射频屏蔽箱的受控实验室使用，通电或复位即可能发射射频信号，必须遵守当地无线电频谱法规。"
usage: "## 适合谁\n\n通信工程研究者、嵌入式与射频工程师、蜂窝协议学习者以及拥有射频屏蔽实验条件的硬件极客。\n\n## 如何上手\n\n1. 阅读项目文档与安全规范：[github.com/whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)（含简体中文 README）。\n2. 准备 ESP32-S31 开发板、测试用 SIM 卡以及**合规射频屏蔽箱**，严禁在无屏蔽或未授权环境下对外发射。\n3. 按照仓库内 `docs/getting-started.md` 完成固件烧录与受控测试。"
---
