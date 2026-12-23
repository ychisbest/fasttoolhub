---
slug: "intact-zero"
term: "INTACT-Zero"
date: "2026-12-24T04:32+08:00"
source: "gh"
score: 0.84
url: "https://github.com/Roboparty/INTACT-Zero"
locale: "zh"
excerpt: "INTACT-Zero 是 RoboParty 发布的零样本仿真到真机机器人操作项目，用约 1800 万参数的策略，仅在仿真中为每个任务训练 500 到 1,000 条轨迹，然后直接部署到实体机器人上。"
intro: "**INTACT-Zero** 是 RoboParty 发布的机器人操作项目。项目网站标题为“INTACT-zero · Zero-Shot Sim-to-Real Robot Demonstrations”，并写道：“Zero-shot sim-to-real manipulation with a ~18M policy.”\n\n网站说明，该策略使用一个紧凑的约 1800 万参数模型，仅在仿真中为每个任务训练 500 到 1,000 条轨迹，并以零样本方式部署到实体机器人上。GitHub 仓库 Roboparty/INTACT-Zero 主要作为项目网站的入口，采用 Apache-2.0 许可证。"
explain: "## 公开指标\n\n项目网站列出：\n\n- 约 1800 万模型参数，紧凑策略直接部署在实体机器人硬件上\n- 零样本仿真到真机迁移：完全在仿真中训练，没有真实世界微调\n- 每个任务 500 到 1,000 条纯仿真轨迹，不使用真实世界数据\n- 在消费级 RTX 5060 GPU 上策略推理延迟约 5 ms\n\n## 演示任务\n\n网站展示了多个接触密集任务的真机演示，所有录像都以 1 倍实时速度播放：\n\n- JEPA 字母积木排列：双臂 Piper\n- 双臂魔方转面：双臂 Piper\n- 直立白板笔插入：双臂 Piper\n- AirPods 充电盒精细插入：Luna V3\n\n## 多任务与纠错\n\n- 一个约 1800 万参数的策略经过联合训练，在一段连续录像中依次完成魔方转面、白板笔插入和 JEPA 字母排列\n- 网站还展示了魔方自主重新抓取与重试、人为扰动下的 JEPA 积木跟踪，以及魔方多轮自主纠错"
usage: "## 适合谁\n\n研究机器人操作、仿真到真机迁移和小模型策略的研究者与工程师。\n\n## 如何开始\n\n1. 打开项目网站 [INTACT-Zero](https://roboparty.github.io/INTACT-Zero/)，观看各项真机演示和完整录像。\n2. 查看 [GitHub 仓库](https://github.com/Roboparty/INTACT-Zero)，了解公开的材料和许可证。\n3. 仓库 README 目前主要链接到项目网站，训练或部署细节请以项目网站和仓库后续更新为准。"
---
