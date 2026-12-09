---
title: 'BundleTrack: 6D Pose Tracking for Novel Objects without Instance or Category-Level 3D Models'
type: 论文笔记
year: 2021
venue: IROS
authors:
- Bowen Wen
- Kostas E. Bekris
tags:
- 论文
- 6D位姿
paper_url: https://arxiv.org/abs/2108.00516
arxiv: '2108.00516'
doi: 10.1109/IROS51168.2021.9635991
code_url: https://github.com/wenbowen123/BundleTrack
---

# BundleTrack

*BundleTrack: 6D Pose Tracking for Novel Objects without Instance or Category-Level 3D Models*

IROS 2021

## 原文、项目与代码

- [论文原文](<https://arxiv.org/abs/2108.00516>)
- [官方代码](<https://github.com/wenbowen123/BundleTrack>)

## 中英译稿

- `BundleTrack_IROS2021_中英同步翻译.pdf`

## 这篇论文解决什么问题

用连续 RGB-D 观测跟踪新刚体的 6D 位姿。给定首帧目标掩码，传播分割，利用关键点和深度估计局部运动，再通过带关键帧记忆的位姿图降低漂移。

## 阅读要点

- 输入是带相机参数的 RGB-D 序列、目标起始掩码；序列位姿可相对首帧建立，也可继承给定的初始对象坐标系。
- 关键帧作为历史观测保留。特征关联和几何约束可以跨多个时间帧建立，降低仅用相邻帧积累的误差。
- 论文在 NOCS 和 YCBInEOAT 上评估。读图 2 对照分割、相邻帧配准、关键帧选取、位姿图四个环节。

## 输入条件与局限

- 输出着重于序列跟踪，依赖首帧目标和跨帧观测。
- 位姿图的约束质量取决于分割、特征和可见深度，长时间遮挡或关联不足时需要单独验证恢复能力。

## 相关笔记

- [[BundleSDF]]
- [[FoundationPose]]
