---
title: 'Any6D: Model-free 6D Pose Estimation of Novel Objects'
type: 论文笔记
year: 2025
venue: CVPR
authors:
- Taeyeop Lee
- Bowen Wen
- Minjun Kang
- Gyuree Kang
- In So Kweon
- Kuk-Jin Yoon
tags:
- 论文
- 6D位姿
paper_url: https://openaccess.thecvf.com/content/CVPR2025/papers/Lee_Any6D_Model-free_6D_Pose_Estimation_of_Novel_Objects_CVPR_2025_paper.pdf
arxiv: '2503.18673'
project_url: https://taeyeop.com/any6d
code_url: https://github.com/taeyeopl/Any6D
---

# Any6D

*Any6D: Model-free 6D Pose Estimation of Novel Objects*

CVPR 2025

## 原文、项目与代码

- [论文原文](<https://openaccess.thecvf.com/content/CVPR2025/papers/Lee_Any6D_Model-free_6D_Pose_Estimation_of_Novel_Objects_CVPR_2025_paper.pdf>)
- [项目主页](<https://taeyeop.com/any6d>)
- [官方代码](<https://github.com/taeyeopl/Any6D>)

## 中英译稿

- `Any6D_中英逐页对照译稿.pdf`
- `Any6D_CVPR2025_中英同步翻译.pdf`

## 这篇论文解决什么问题

单张 RGB-D 锚点构造带米制尺度的物体代理模型，再估计目标在查询视角中的位姿及锚点和查询之间的相对变换。

## 阅读要点

- InstantMesh 从锚点 RGB 生成归一化网格，锚点深度与物体区域为真实尺寸、物体中心和轴向提供约束。
- 粗配准后交替细化刚体位姿与三轴尺度。论文利用 FoundationPose 的位姿细化和评分，并将尺度搜索加入渲染比较。
- 对照图 2、§3.1–3.2 和表 6，检查图像到三维、尺度搜索、轴向对齐各自解决的误差。实验覆盖 REAL275、Toyota-Light、HO3D、YCBInEOAT 和 LM-O。

## 输入条件与局限

- 三轴缩放与位姿更新无法修正初始网格的局部结构错误，背面与不可见区域的几何仍依赖生成先验。

## 相关笔记

- [[FoundationPose 与 Any6D 对照]]
- [[FoundationPose]]
- [[BundleSDF]]
