---
title: 'FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects'
type: 论文笔记
year: 2024
venue: CVPR · Highlight
authors:
- Bowen Wen
- Wei Yang
- Jan Kautz
- Stan Birchfield
tags:
- 论文
- 6D位姿
paper_url: https://openaccess.thecvf.com/content/CVPR2024/papers/Wen_FoundationPose_Unified_6D_Pose_Estimation_and_Tracking_of_Novel_Objects_CVPR_2024_paper.pdf
arxiv: '2312.08344'
doi: 10.1109/CVPR52733.2024.01692
project_url: https://nvlabs.github.io/FoundationPose/
code_url: https://github.com/NVlabs/FoundationPose
---

# FoundationPose

*FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects*

CVPR · Highlight 2024

## 原文、项目与代码

- [论文原文](<https://openaccess.thecvf.com/content/CVPR2024/papers/Wen_FoundationPose_Unified_6D_Pose_Estimation_and_Tracking_of_Novel_Objects_CVPR_2024_paper.pdf>)
- [项目主页](<https://nvlabs.github.io/FoundationPose/>)
- [官方代码](<https://github.com/NVlabs/FoundationPose>)

## 中英译稿

- `FoundationPose_CVPR2024_中英同步翻译.pdf`

## 这篇论文解决什么问题

将新刚体的单帧 6D 位姿估计与视频跟踪，以及有 CAD 与无 CAD 两种部署条件统一在一条 RGB-D 渲染比较流水线中。

## 阅读要点

- 有模型设定渲染输入 CAD。无模型设定以若干已知位姿的参考 RGB-D 视角建立物体中心神经场，用统一的下游模块估计位姿。
- 单帧估计先生成多个姿态假设，再用匹配观察与渲染结果的网络细化和排序。跟踪阶段使用时序初值减轻搜索。
- 训练采用大规模合成数据。阅读论文时将训练泛化策略、测试时物体参考和目标分割输入分开理解。

## 输入条件与局限

- 新物体仍需有尺度的 CAD 或一组可用于建模的多视角参考，常见实现需注册帧物体掩码与深度。

## 相关笔记

- [[FoundationPose 与 Any6D 对照]]
- [[BundleSDF]]
- [[Any6D]]
- [[BundleTrack]]
- [[FoundationStereo]]
