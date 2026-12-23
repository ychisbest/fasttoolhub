---
slug: "umi-gt"
term: "UMI-GT"
date: "2026-12-23T20:32+08:00"
source: "gh"
score: 0.93
url: "https://github.com/Xin200203/UMI-GT"
locale: "zh"
excerpt: "UMI-GT 把腕部视频和惯性测量转换成机器人学习用的公制末端执行器轨迹标签。"
intro: "**UMI-GT** 是 2026 年 12 月 23 日新建并迅速涨星的开源项目，全称指向论文题 *UMI-GT: Inertially Grounded Visual Geometry for Metric End-Effector Trajectories from Handheld Demonstrations*。它面向机器人学习：把腕部相机视频和惯性测量数据转成带公制尺度的末端执行器运动标签。\n\n仓库创建于北京时间 12 月 23 日 15:46 左右，约 45 分钟内获得一百多颗星，随后继续上涨到两百多颗。同一作者此前还建了 EmbodiedDINO 仓库。"
explain: "## 它解决什么问题\n\n手持演示（handheld demonstrations）容易采集，但视觉几何通常缺少可靠的公制尺度，末端执行器轨迹难以直接当作训练标签。\n\n## 方法要点\n\n根据项目说明，UMI-GT 结合三类信息恢复末端执行器轨迹：\n\n- 学习到的尺度先验\n- 陀螺仪积分\n- 共享尺度求解器\n\n输出是可用于机器人学习的公制运动标签，而不是只有相对尺度的视觉轨迹。"
usage: "## 适合谁\n\n做机器人操作、模仿学习和手持演示数据采集的研究者与工程师。\n\n## 如何开始\n\n1. 打开仓库 [Xin200203/UMI-GT](https://github.com/Xin200203/UMI-GT) 阅读 README 与论文说明。\n2. 准备腕部视频和同步的惯性测量，按仓库流程生成公制末端轨迹标签。\n3. 将标签用于下游视觉-语言-动作或模仿学习训练。"
---
