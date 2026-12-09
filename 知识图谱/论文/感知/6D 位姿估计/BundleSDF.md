---
title: 'BundleSDF: Neural 6-DoF Tracking and 3D Reconstruction of Unknown Objects'
type: 论文笔记
year: 2023
venue: CVPR
authors:
- Bowen Wen
- Jonathan Tremblay
- Valts Blukis
- Stephen Tyree
- Thomas Müller
- Alex Evans
- Dieter Fox
- Jan Kautz
- Stan Birchfield
tags:
- 论文
- 6D位姿
paper_url: https://openaccess.thecvf.com/content/CVPR2023/papers/Wen_BundleSDF_Neural_6-DoF_Tracking_and_3D_Reconstruction_of_Unknown_Objects_CVPR_2023_paper.pdf
arxiv: '2303.14158'
project_url: https://bundlesdf.github.io/
code_url: https://github.com/NVlabs/BundleSDF
---

# BundleSDF

*BundleSDF: Neural 6-DoF Tracking and 3D Reconstruction of Unknown Objects*

CVPR 2023

## 原文、项目与代码

- [论文原文](<https://openaccess.thecvf.com/content/CVPR2023/papers/Wen_BundleSDF_Neural_6-DoF_Tracking_and_3D_Reconstruction_of_Unknown_Objects_CVPR_2023_paper.pdf>)
- [项目主页](<https://bundlesdf.github.io/>)
- [官方代码](<https://github.com/NVlabs/BundleSDF>)

## 中英译稿

- `BundleSDF_CVPR2023_中英同步翻译.pdf`

## 这篇论文解决什么问题

给定单个 RGB-D 相机的视频与首帧目标掩码，同步估计未知刚体的逐帧 6D 位姿，并重建其几何与外观。

## 阅读要点

- 两条线程通过带位姿的动态记忆帧交互。一条做在线位姿图优化，一条学习物体中心的神经场。
- 几何表示采用混合 SDF，应对手部遮挡和分割噪声带来的自由空间不确定性。
- 对照图 2 与实验设置，区分在线因果输出和最终重建网格。论文在 HO3D、YCBInEOAT、BEHAVE 上报告位姿和重建评估。

## 输入条件与局限

- 方法假定目标近似刚体，启动需要 RGB-D 序列首帧的物体掩码。
- 重建几何受可见视角和可靠深度限制，未覆盖的部位缺少观测约束。

## 相关笔记

- [[BundleTrack]]
- [[FoundationPose]]
- [[Any6D]]
