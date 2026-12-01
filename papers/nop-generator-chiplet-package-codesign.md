---
type: Paper
title: "NoP Generator: 面向封装的 Chiplet 系统协同设计"
description: "复旦大学 — Network-on-Package 协同设计框架，同时决定芯粒边界、工艺、片间拓扑与布线以及地板规划；七个商用处理器/加速器基准、100 万颗产量下，成本导向搜索把封装成本几何均值降到人工参考的 73.1%；容量导向在成本上限内把已安装容量几何均值降 16.8%、成本降 2.1%"
tags:
- chiplet
- packaging
- 3d
- noc
- interconnect
- architecture
- design-space-exploration
- accelerator
created: 2026-12-01
updated: 2026-12-01
timestamp: '2026-12-01T00:00:00Z'
paper_author: [Yishan Zhang, Lei Shen]
year: 2026
venue: preprint
arxiv: '2611.37169'
sources:
  - raw/papers/NoP_Generator_Chiplet_Package_Codesign_2026.pdf
  - raw/papers/nop-generator-chiplet-package-codesign.md
---

# NoP Generator：把封装当作 Chiplet 划分的主动设计变量

## 一句话结论
复旦大学提出 NoP Generator（NoPG）：建筑师给出功能块、块间通信需求和可用工艺/封装库，框架同时决定芯粒边界、工艺分配、片间拓扑与布线，以及地板规划。七个基准按 Sapphire Rapids、EPYC 7452、MI300X、MI300A、GA100、GH100、GB200 GPU 的公开块清单与人工划分建模。产量 Q=10^6 时，成本导向搜索把封装成本几何均值降到人工参考的 **0.731**（降低 **26.9%**）。容量导向以人工方案的封装成本为上限，已安装容量与成本的几何均值分别降到 **0.832** 与 **0.979**（降低 **16.8%** 与 **2.1%**）。纯 2.5D、Q→∞ 且放宽地板规划约束时，NoPG-C 相对 ChipletPart 在双方都给出可行方案的五个基准上，成本几何均值为 **0.811**。代码与基准公开于 https://github.com/12zys/NoP-Generator。

## 动机
Chiplet 把系统扩到单颗光刻裸片之外，也带来工艺复用和成本优化的机会。同一组块和通信需求，在芯粒边界变化时会对接口和封装提出不同要求；2.5D 有机/硅互连与 3D 堆叠又会改变哪些划分能够物理落地。封装因此需要进入划分、工艺和 Network-on-Package（NoP）的同一搜索。

## 方案
输入是功能块、通信需求域 Ω 和工艺/封装库。流水线包括：按批次合并做考虑 NRE 的划分与工艺选择；在每条流的跳数上界下做拓扑综合与路由；再用成本引导的 2.5D/3D 实现求解地板规划，并用 CATCH 的制造、测试与良率模型评估封装成本。成本模式最小化封装成本；容量模式在成本上限下最小化已安装链路容量（满足同一通信需求所需的装机带宽）。实验设置包括 26×33 mm 光刻场、2.5D 载体至多 120×120 mm、工艺库 {3, 5, 6, 7, 12, 16, 28} nm，求解器用 Gurobi 13.0.1。对照包括给定的人工参考、用 KaHyPar 替换划分后仍走 NoPG 后续阶段的 NoPGKaHyPar，以及 ChipletPart。

## 量化结果
表 V（Q=10^6，成本单位为美元/封装，已安装容量为 TB/s）。成本导向 NoPG 的若干点：Sapphire Rapids 629.71 / 34.864（人工 986.24 / 10.240）；EPYC 7452 170.51 / 3.040（人工 291.55 / 0.512）；MI300X 3,467.95 / 86.413（人工 3,609.22 / 62.413）；MI300A 3,487.69 / 60.365（人工 3,622.84 / 54.733）；GA100 1,791.87 / 65.578（人工 2,307.60 / 1.866）；GH100 1,998.97 / 79.924（人工 3,161.90 / 4.020）；GB200 GPU 3,119.52 / 105.280（人工 4,743.83 / 18.240）。七个基准上成本几何均值比为 **0.731**。容量导向几何均值成本 0.979、容量 0.832。NoPGKaHyPar 的成本几何均值比为 0.840，说明划分与后续封装阶段需要一起搜。表 VI 把「固定人工划分、全封装库」「允许重划分但限制封装技术」「联合搜索」三者分开：GB200 GPU 上三者成本为 4,741.07 / 4,581.66 / 3,119.52，联合搜索贡献最大一截。MI300X 与 MI300A 的容量导向在 KaHyPar 分支未给出可行方案。文中未报告端到端争用下的延迟，也未在芯粒内 NoC 与片间流控指定之前验证死锁自由度。

# Related

- [3D Stacking Technologies](/concepts/3d-stacking-technologies.md)
- [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md)
- [L2C2](/papers/l2c2-chiplet-sparse-distributed-attention.md)
- [LASH-PAT](/papers/lash-pat-inter-chiplet-routing.md)
- [Fengshui](/papers/fengshui-chiplet-ecosystem-basic-codesign.md)
- [Hydra](/papers/hydra-heterogeneous-chiplet-dse-hybrid-llm.md)
- [DICE](/papers/dice-detailed-inter-chiplet-end-to-end-phy-modeling.md)
- [MCM GPU Divide and Conquer](/papers/mcm-gpu-divide-and-conquer-disaggregation.md)

# Citations

[1] [raw/papers/NoP_Generator_Chiplet_Package_Codesign_2026.pdf](raw/papers/NoP_Generator_Chiplet_Package_Codesign_2026.pdf) — Zhang, Shen, arXiv:2611.37169 (2026)
[2] [arXiv:2611.37169](https://arxiv.org/abs/2611.37169)
