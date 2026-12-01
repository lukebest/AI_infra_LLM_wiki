---
type: Raw Source
title: "Upright DRAM on Logic: Edge-Connected Memory Cubes for Bandwidth-Bound LLM Inference"
source_url: https://arxiv.org/abs/2611.35524
pdf: Upright_DRAM_on_Logic_Memory_Cubes_2026.pdf
retrieved: 2026-12-01
ingested: 2026-12-01
org: Fudan University / Shanghai Trace Intelligence / University of Edinburgh
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.35524)

Token generation in large language models is often limited by memory bandwidth, because every step fetches model weights and the key-value history. High-bandwidth memory (HBM) stacks dynamic random-access memory (DRAM) dies to meet this demand, yet HBM beside a single-reticle logic die is bounded by the die perimeter, and HBM above the logic faces coupled cooling and power-feed constraints. Upright packages such as Z-Angle Memory and massive orthogonal stacking assembly (MOSAIC) turn DRAM dies on edge to gain area-wide links and cooling gaps. However, one shared edge then carries power, commands and data, so heat and voltage drop govern bandwidth, and the many narrow channels may congest the on-chip mesh. The proposed processor therefore places liquid-cooled cubes of edge-bonded DRAM dies on a reticle-scale logic die and maps the data of each core to the channels above it. We size this design with a design space exploration that joins cooling, power distribution, wiring, assembly and inference latency. With demonstrated bump pitches, the coarse edge contacts hold the processor at 2.6 TB/s against 8.9 TB/s for HBM beside the logic. With projected pitches, it reaches 45.2 TB/s, capped by supply voltage drop, against 14.9 TB/s. For three models of 8 to 70 billion parameters targeting 12 ms per token, it delivers 2.1–2.4× the decode throughput of HBM beside the logic with host step time calibrated to H100 runs (2.0–3.4× over 0–4 ms), at similar first-token latency and equal compute.

# Excerpts / key facts

- Authors: Yichen Long、Xiaoyu Hao、Hongyang Pan、Jianyi Cheng、Chen Bai、Keren Zhu。复旦大学（集成电路与微纳电子学院、先进计算系统研究所）、上海 Trace Intelligence、爱丁堡大学。arXiv:2611.35524，cs.AR，v1 2026-11-26，preprint。
- MPU：22×30 mm 逻辑裸片上十二个液冷直立 DRAM 立方体，边缘微凸点键合，通道就近映射；均匀交错会向 16.9 TB/s 对剖送 22.6 TB/s。
- 当前技术：MPU 2.6 TB/s，旁置 HBM 8.9 TB/s。投影技术：MPU 45.2 TB/s（压降限制；链路可到 64.3 TB/s），旁置 HBM 14.9 TB/s。
- 12 ms TPOT、投影、90 W/cm²、256 GiB：8B/32B/70B 相对旁置 HBM 为 2.3×/2.1×/2.4×（无主机时间 2.1–2.4×；4 ms 主机时间 2.6×/2.2×/3.4×）。TTFT 相差在 3.2% 以内。
- 主机默认 1.95 ms，拟合自 11 次 Llama 3.1 8B batch 1 的 H100 运行。数字来自设计空间探索与解析仿真。
