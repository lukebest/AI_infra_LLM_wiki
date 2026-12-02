---
type: Raw Source
title: "Cost-Aware cHBM-Array Accelerator for LLM Decoding"
source_url: https://arxiv.org/abs/2611.40808
pdf: CASCADE_Cost_Aware_cHBM_Array_2026.pdf
retrieved: 2026-12-02
ingested: 2026-12-02
org: SK hynix / Illinois Institute of Technology
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.40808)

Autoregressive decoding of mixture-of-experts (MoE) large language models is predominantly memory-bound due to low arithmetic intensity of attention and MoE layers. Conventional GPU–HBM architectures face a GPU shoreline bottleneck limiting aggregate memory bandwidth scaling with more HBM stacks. While 3D-stacked near-memory architectures can overcome this bottleneck by vertically integrating compute logic with DRAM, existing designs often incur prohibitive area, power, and packaging overheads from overprovisioning compute and die-to-die (D2D) resources. Resolving these tradeoffs requires an architecture that jointly optimizes performance, physical feasibility, and manufacturing cost. We propose CASCADE, a cost-aware memory-centric accelerator that executes the entire decode phase on an array of low-power, compute-enabled custom HBM (cHBM) chiplets. Through workload-driven design space exploration (DSE), CASCADE co-optimizes compute throughput, D2D bandwidth, and HBM stack height against physical layout and cost constraints, enabling low-cost standard organic-substrate packaging. To efficiently utilize its distributed resources, CASCADE employs two-dimensional parallelism strategies. Because the optimal strategy for CASCADE varies with workload characteristics, we identify the optimal one for each workload through DSE. CASCADE achieves up to 4.65× higher decode throughput and 8.26× higher energy efficiency than state-of-the-art accelerators, with an estimated 38.4% lower per-package manufacturing cost than a prior chiplet-array architecture.

# Excerpts / key facts

- Authors: Daegun Yoon 等（SK hynix）与 Jinlin Wu、Minxuan Zhou（Illinois Institute of Technology）。arXiv:2611.40808，cs.AR，v1 2026-12-01，preprint。
- 默认 4×4、16 颗同构 cHBM：HBM4 8-Hi，每栈 24 GB / 2.75 TB/s，器件合计 384 GB；每栈 BF16 张量峰值 22 TFLOPS、FP32 向量 256 GFLOPS；两枚 PE，各 2 MiB SRAM；UCIe-S 单向 128 GB/s；两颗主芯片经 PCIe 6.0 x16 连主机。有机基板封装。
- 自研事件驱动仿真。单器件相对 Rubin 吞吐最高 1.71×、能效 3.74×；八器件强扩展相对 Rubin / AMMA+Rubin 吞吐最高 2.52× / 3.51×。论文摘要给出相对现有加速器最高 4.65× 吞吐、8.26× 能效。6×6 封装相对 4×4 吞吐 1.60×–1.98×，能效降到 71–88%。
- 成本模型在 10 万套出货量下，每套 SiP 制造成本相对 AMMA 低 38.4%（$1,897 vs $3,081），比较不含 DRAM 核心裸片，聚焦逻辑与封装。
