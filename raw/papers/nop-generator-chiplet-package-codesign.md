---
type: Raw Source
title: "NoP Generator: Package-Aware Co-Design of Chiplet Systems"
source_url: https://arxiv.org/abs/2611.37169
pdf: NoP_Generator_Chiplet_Package_Codesign_2026.pdf
retrieved: 2026-12-01
ingested: 2026-12-01
org: Fudan University
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.37169)

Chiplet integration enables systems beyond a single die's area limit and creates opportunities for design reuse and cost reduction. Realizing these benefits requires exploring chiplet boundaries, fabrication processes, inter-chiplet networks, and packaging technologies together. We present NoP Generator, a Network-on-Package (NoP) co-design framework. Architects specify a system's functional blocks, the communication requirements between them, and the available technologies. From these inputs, the framework synthesizes a feasible package design by jointly determining chiplet boundaries, process assignments, inter-chiplet topology and routing, and the floorplan. Using the same communication requirements at each stage, the framework explores combinations of 2.5D interconnects and 3D stacking to minimize package cost or, under a cost ceiling, the total bandwidth provisioned between chiplets (installed capacity). Our seven benchmarks model chiplet-based designs used in commercial processors and accelerators. At a production volume of one million units, cost-oriented search lowers geometric mean package cost by 26.9% relative to the manual references. With each reference's package cost as the ceiling, capacity-oriented search meets the same communication requirements while reducing the geometric means of installed capacity and package cost by 16.8% and 2.1%, respectively. These results demonstrate the value of automated exploration with packaging as an active design variable. The source code and benchmarks are publicly available.

# Excerpts / key facts

- Authors: Yishan Zhang、Lei Shen。复旦大学。arXiv:2611.37169，cs.AR，v1 2026-11-27，preprint（投稿 IEEE）。代码 https://github.com/12zys/NoP-Generator。
- 七个基准：Intel Sapphire Rapids、AMD EPYC 7452、AMD MI300X、AMD MI300A、NVIDIA GA100、GH100、GB200 GPU。
- Q=10^6，成本导向几何均值成本比 0.731（−26.9%）；容量导向成本 0.979、已安装容量 0.832（−2.1% / −16.8%）。
- 纯 2.5D、Q→∞：NoPG-C 相对 ChipletPart 在双方均可行的五个基准上成本几何均值 0.811。
- 未报告争用下的端到端延迟，死锁自由度留到芯粒内 NoC 与片间流控指定之后。
