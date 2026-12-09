---
title: 'FoundationStereo: Zero-Shot Stereo Matching'
type: 论文笔记
year: 2025
venue: CVPR · Oral
authors:
- Bowen Wen
- Matthew Trepte
- Joseph Aribido
- Jan Kautz
- Orazio Gallo
- Stan Birchfield
tags:
- 论文
- 6D位姿
paper_url: https://openaccess.thecvf.com/content/CVPR2025/papers/Wen_FoundationStereo_Zero-Shot_Stereo_Matching_CVPR_2025_paper.pdf
arxiv: '2501.09898'
doi: 10.1109/CVPR52734.2025.00495
project_url: https://nvlabs.github.io/FoundationStereo/
code_url: https://github.com/NVlabs/FoundationStereo
---

# FoundationStereo

*FoundationStereo: Zero-Shot Stereo Matching*

CVPR · Oral 2025

## 原文、项目与代码

- [论文原文](<https://openaccess.thecvf.com/content/CVPR2025/papers/Wen_FoundationStereo_Zero-Shot_Stereo_Matching_CVPR_2025_paper.pdf>)
- [项目主页](<https://nvlabs.github.io/FoundationStereo/>)
- [官方代码](<https://github.com/NVlabs/FoundationStereo>)

## 中英译稿

- `FoundationStereo_CVPR2025_中英同步翻译.pdf`

## 这篇论文解决什么问题

从校正后的左右图估计稠密视差。结合标定的焦距与基线，可以将视差换算成米制深度，再反投影为点云。

## 阅读要点

- 主要训练资源是约百万对合成双目图像，作者加入自动筛选环节减少具有歧义的数据。
- 侧向分支引入单目预训练特征，长程代价体过滤改善跨域匹配。
- 在位姿系统里可以把它用作上游深度来源，部署时应将视差、米制深度、对象位姿分别评估。

## 输入条件与局限

- 需要双目内外参、去畸变和极线校正。物体在两相机的重叠可见区域、遮挡和反光会影响匹配。
- 部署吞吐受分辨率、视差搜索范围与迭代配置影响。

## 相关笔记

- [[FoundationPose]]
