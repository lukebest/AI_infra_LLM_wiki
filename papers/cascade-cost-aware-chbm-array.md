---
type: Paper
title: "CASCADE: 成本约束下的 cHBM 阵列 LLM Decode 加速器"
description: "SK hynix / 伊利诺伊理工 — 16 颗同构 cHBM（HBM4 8-Hi，器件 384 GB）在有机基板上跑完整 MoE decode；自研仿真中单器件相对 Rubin 吞吐最高 1.71×、能效 3.74×，八器件相对 Rubin / AMMA+Rubin 最高 2.52× / 3.51×；摘要给出最高 4.65× 吞吐、8.26× 能效；10 万套下每套 SiP 成本相对 AMMA 低 38.4%（$1,897 vs $3,081，不含 DRAM 核心裸片）"
tags:
- sk-hynix
- hbm
- chiplet
- packaging
- moe
- decode
- inference
- accelerator
- near-memory-processing
- design-space-exploration
- simulator
- 3d
- tsv
- noc
- energy
- llm
- architecture
created: 2026-12-02
updated: 2026-12-02
timestamp: '2026-12-02T00:00:00Z'
paper_author: [Daegun Yoon, Yunki Han, Jinlin Wu, Soohong Ahn, Jiwan Kim, Nameun Kang, Myunghyun Rhee, Donghyeon Yi, Mingoo Kang, Joohyung Kim, Ieryung Park, Minxuan Zhou, Youngpyo Joo, Hoshik Kim, Joonseop Sim]
year: 2026
venue: preprint
arxiv: '2611.40808'
sources:
  - raw/papers/CASCADE_Cost_Aware_cHBM_Array_2026.pdf
  - raw/papers/cascade-cost-aware-chbm-array.md
---

# CASCADE：把整段 Decode 放到成本可落地的 cHBM 阵列上

## 一句话结论
SK hynix 与伊利诺伊理工提出 CASCADE：用 16 颗低功耗、计算嵌入逻辑裸片的定制 HBM（cHBM）组成 4×4 阵列，在整段 MoE decode 上同时做吞吐、D2D 带宽、栈高、平面与封装成本的设计空间探索，从而把标准有机基板封装做进可行域。每栈为 HBM4 8-Hi、**24 GB / 2.75 TB/s**，器件合计 **384 GB**；D2D 为 UCIe-S 单向 **128 GB/s**。评测是自研命令级事件驱动仿真。正文给出：单器件相对 Rubin 吞吐最高 **1.71×**、能效 **3.74×**；八器件强扩展相对 Rubin / AMMA+Rubin 吞吐最高 **2.52× / 3.51×**。摘要把相对现有加速器的上界写作吞吐 **4.65×**、能效 **8.26×**。10 万套出货量下，每套 SiP 制造成本相对 AMMA 低 **38.4%**（**$1,897 vs $3,081**），比较不含 DRAM 核心裸片。

## 动机
小 batch 的 MoE decode 被 GQA 与专家 grouped GEMM 的低算术强度卡住，继续加 HBM 栈会撞上 GPU 岸线。把计算竖进 DRAM 可以抬聚合带宽，但过量的算力与 D2D 会抬面积、功耗和封装成本。AMMA 用 16 颗芯粒和四向 D2D，规格与成本、良率、物理可实现性的对应关系仍不够清楚；Duplex 把 xPU 与 Logic-PIM 结合，中心 xPU 仍受岸线限制。HBM4 上 4-Hi 已给满标称带宽，再加核心裸片主要换容量和成本。

## 方案
默认封装是 16 颗同构 cHBM。两颗主芯片经 PCIe 6.0 x16（双向 256 GB/s）连主机，其余只走 D2D。南侧留给主机接口后，每颗芯粒最多三向 D2D，因此不做四向异构或额外 I/O 裸片。每栈 BF16 张量峰值 **22 TFLOPS**、FP32 向量 **256 GFLOPS**，逻辑裸片上两枚 PE（RISC-V 控制 + 张量引擎 + SIMD + **2 MiB** 软件管理 SRAM），经 TSV 访问本地 HBM，芯粒间走 D2D。算力按微批后算术强度落到约 **8 FLOPs/Byte** 的脊点来定；D2D 从 1024 GB/s 降到 128 GB/s 时，GPT-OSS-120B 在 batch 1–32、100K 上下文上 decode 时延大约增加 **2.4–4.2%**，再降到 64 GB/s 大约增加 **5.1–9.0%**，因此选 128 GB/s 以配合标准封装。权重以 BF16 存放，避免运行时反量化把 SIMD 变成瓶颈。执行上按负载在 TP+PP 与 TP+CP 之间做 DSE：69 个可行配置里，TP+CP 在 32 个负载上最好，TP+PP 在 37 个上最好。

## 量化结果
对照 Rubin、AMMA+Rubin（注意力走 AMMA、其余走 Rubin）以及套用 Rubin / HBM4 规格的 Duplex。模型为 GPT-OSS-120B-BF16、Qwen3-30B-A3B、GLM-4.5-Air，权重、激活与 KV 均为 BF16。单器件上 CASCADE 的 384 GB 能装下所绘负载，Rubin 的 288 GB 在部分大 batch 或长上下文上会 OOM。Qwen3-30B-A3B 在 batch 32、12.5K 上下文上吞吐低于 Rubin，能效仍大约为 Rubin 的 **1.99×**。弱扩展下上下文每器件加 100K，CASCADE 可到 **800K** 上下文。从 4×4 扩到 6×6（九组四芯粒 TP 作为流水线级）吞吐提高 **1.60×–1.98×**，能效降到 4×4 的 **71–88%**。每颗 cHBM 功耗估为 **65.76 W**；若改先进封装、256 GB/s D2D 与 12-Hi，功耗升到 67.43 W（+2.5%）。在相同硬件上用 DSE 选并行，能效相对固定 TP+CP 最高再高 **1.68×**。内部带宽扩到与 Duplex 相同的 11 TB/s 时，该 4× 变体相对标称设计吞吐最高 **2.64×**，相对 Duplex 为 **2.00×**。成本账按 3 nm 晶圆与有机基板等输入，在 10 万套规模下比较逻辑与封装，CASCADE 为 **$1,897**，AMMA 为 **$3,081**。

# Related

- [DRAM and Memory System](/concepts/dram-memory-system.md)
- [3D Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)
- [Interconnection Network Design Space](/concepts/interconnection-network-design-space.md)
- [Upright DRAM on Logic](/papers/upright-dram-on-logic-memory-cubes.md)
- [NoP Generator](/papers/nop-generator-chiplet-package-codesign.md)
- [Hot Chips 2026 Samsung HBM Base Die](/papers/hc2026-samsung-hbm-base-die.md)
- [ANOR](/papers/anor-gpu-pnm-sparse-attention.md)
- [DuoPD](/papers/duopd-hybrid-gpu-pnm-pd-disaggregation.md)

# Citations

[1] [raw/papers/CASCADE_Cost_Aware_cHBM_Array_2026.pdf](raw/papers/CASCADE_Cost_Aware_cHBM_Array_2026.pdf) — Yoon et al., arXiv:2611.40808 (2026)
[2] [arXiv:2611.40808](https://arxiv.org/abs/2611.40808)
