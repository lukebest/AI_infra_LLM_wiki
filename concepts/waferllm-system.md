---
type: Concept
title: WaferLLM System
description: Edinburgh/MSR 晶圆级 LLM 推理：PLMR 设备模型、MeshGEMM/MeshGEMV、KV shift、prefill/decode 百万 core parallelism；WSE-2 上 10–20× SGLang/A100 集群
tags:
- cerebras
- wse
- llm
- inference
- gemm
- gemv
- mesh
- noc
- plmr
- kv-cache
timestamp: '2026-11-10T00:00:00Z'
created: 2026-07-07
updated: 2026-11-17
sources:
- raw/papers/WaferLLM_LLM_Inference_at_Wafer_Scale_2025.pdf
- raw/papers/MOCAP_Wafer_Scale_Chunked_Pipelining_Prefill_2026.pdf
- raw/articles/22580 From GPT2 to Kimi3, Explained.md
- raw/papers/MeshRT_Wafer_Scale_Runtime_2026.pdf
- raw/papers/WaferTetris_Freeform_Wafer_Mapping_2026.pdf
---

# WaferLLM System

**WaferLLM**（He et al., arXiv 2502.04563, 2025）是首个面向 **晶圆级 mesh NoC 加速器**（实证平台 [Cerebras WSE-2](/entities/cerebras-wse.md)）的 **端到端 LLM 推理系统**。相对 GPU shared-memory 栈（SGLang/vLLM、Ladder 编译器）与 IPU 分布式栈（T10），它用 **PLMR 设备模型**统一约束 parallelism、通信与内存，并实现 **MeshGEMM / MeshGEMV** 与 **KV cache shift**。

**Authors:** Congjie He, Yeqi Huang, Pei Mu (Edinburgh); Ziming Miao, Jilong Xue, Lingxiao Ma, Fan Yang (MSR) | **Code:** https://github.com/MeshInfra/WaferLLM

## 为何 GPU 栈不够用

| 架构 | 内存抽象 | LLM 痛点 |
|------|----------|----------|
| GPU / TPU pod | Shared / NUMA 层次 | AllGather GEMM、PagedAttention concat KV |
| GraphCore IPU (T10) | 片上 crossbar，**常延迟** | 仅千级 core，忽略 mesh **L** |
| **WSE-2 mesh** | 百万 local SRAM + 2-D NoC | 远端延迟 **~1000×**、每 core **48 KB**、**≤25 路由路径** |

LLM 推理两阶段（见 [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md)）：**prefill → GEMM**；**decode → GEMV + 反复读权重/KV**，在 mesh 上若沿用 AllGather/SUMMA 或 concat KV，会违反 PLMR 的 **L/M/R/P**。

## PLMR 设备模型

| 属性 | 含义 | 系统设计含义 |
|------|------|--------------|
| **P** Parallelism | 百万 core | 双维 partition（prefill）/ replicate（decode） |
| **L** Latency | α·hops + β·routing stages | 最小化关键路径 hop；two-hop GEMM；K-tree reduce |
| **M** Memory | tens of KB / core | O(1/N²) 分块；KV **shift** 非 concat |
| **R** Routing | 有限路径数（WSE-2 ≤25） | 避免 AllGather 的 O(N) paths；K-tree 可调 K |

延迟模型：mesh Nw×Nh 上最坏 **α(Nw+Nh)+βr**；WSE 上 **α < β** → 软件 relay 极贵。**R** 与 [Deterministic Routing and DOR](/concepts/deterministic-routing-dor.md) / [Cerebras Color Mechanism](/concepts/cerebras-color-mechanism.md) 的静态路径预算一致。

## Wafer-scale LLM parallelism

### Prefill（Figure 3）

- 激活 **BLyEx**：L 沿 Y、E 沿 X partition → **百万 core** dist-GEMM
- **dist-GEMM-T**：Q@K^T 无 mesh 对角 **transpose**（L 违反）
- 自注意力/FFN 权重 W 双维分布

### Decode（Figure 4）

- **BEyLx**：E 沿 Y partition、L（=1）沿 X **replicate**
- 权重预优化布局 → decode dist-GEMV **无 transpose**
- Prefill↔decode：**NoC reshuffle** KV/权重（片上 PB/s 级，免 off-chip）

### KV cache shift（Figure 5）

GPU **concat** 新 token KV → 仅末行 core 膨胀 → **M/P 违反**。WaferLLM **向上 shift** 最老 KV 到邻行，并行 NoC 链路，保持各行均衡；相对 GPU PagedAttention 可扩展性最高 **~400×** token capacity。

## MeshGEMM（Section 5）

分布式 GEMM 对比（Figure 6）：

| 算法 | 路径/core | 关键路径延迟 | 内存/core |
|------|-----------|--------------|-----------|
| AllGather | O(N) | O[(α+β)N] | O(1/N) 膨胀 |
| SUMMA (Cerebras 默认) | O(N) | O[(α+β)N] | O(1/N²) |
| Cannon | O(1) | O(αN) | O(1/N²) |
| **MeshGEMM** | O(1) | **O(α)** 2-hop | O(1/N²) |

**机制：** (1) **Cyclic shift** 保证正确性 + 邻接通信；(2) **INTERLEAVE**（Algorithm 1）把逻辑环映射为物理 **two-hop** 邻接；(3) 支持 **dist-GEMM-T**（B 沿 Y shift + ReduceAdd）。

## MeshGEMV（Section 6）

Decode 瓶颈在 **局部 GEMV + 全局聚合**：

| Allreduce 风格 | 关键路径 | R |
|----------------|----------|---|
| Pipeline | O(2N) hops, N stages | O(1) paths |
| Ring | O[(2α+β)N] | O(1) |
| **K-tree (K=2)** | O(√N) 分组 + 有限 pass-through | O(K) at root |

**MeshGEMV**：partition B 为 N×N tiles；A 向量分片 + replicate；**K-tree allreduce** 拼接各 root 的 Csub。相对 Cerebras demo GEMV **4–8×**；相对 **单 A100 606×**（带宽 bound decode 主战场）。

## 实现与 autotune

- **~7k CSL** + **~2k Python**；支持 MHA/MQA/GQA
- 离线 autotune：按模型/seq len 选 prefill vs decode **core grid**（LLaMA3-8B：660×660 / 360×360）
- 全模型：**LLaMA3-8B、LLaMA2-13B**；34B/72B 子层（超 40 GB 片上容量）

## 作者承认的未解瓶颈（compiler 视角的机会）

论文 §7.5、§8 明确承认以下瓶颈**未解**，是 Direction 2（compiler-aware decode on mesh-NoC）的入口：

1. **48KB SRAM 限制** → pipeline parallelism 替代 tensor parallel → **5× underutilization**
2. **edge cores underutilization** → mesh 几何 + 算子 partition 假设未考虑
3. **K=2 K-tree allreduce 硬编码** → 没做 cost-model 驱动的 K 搜索

**完整 6 个 gap**（含作者没提的 3 个）见 [WaferLLM Compiler Research Gaps](/analyses/waferllm-compiler-research-gaps.md)。

## 评测要点（WSE-2 vs A100 7nm）

- **TPR** = 1/TPOT；vs **T10 ~160×**、**Ladder ~625×**（同 WSE-2）
- **E2E**：vs SGLang **2×8 A100**（NVLink+IB）**10–20×**、**2.5×** 能效；vs 单卡 **30–40×**
- **MeshGEMM** vs SUMMA/Cannon **2–3×** prefill throughput

## 与 Kimi K3 的同构关系（2026-07 新增）

WaferLLM 在**硬件层（mesh-NoC）**解决"固定容量必须有淘汰策略"，Kimi K3 在**模型层（attention 状态）**解决同一个问题。两者是数学同构的：

| 层级 | 容量瓶颈 | 淘汰策略 |
|------|----------|---------|
| **WSE mesh-NoC** | 48 KB SRAM/core 不够装 LLaMA-7B 一个分片 | weight streaming + 24-color 路由 + K-tree reduce |
| **Kimi K3 attention** | D×D 状态矩阵不够装 1M token 所有关联 | KDA delta rule + per-channel α + MLA 周期 reset + AttnRes |

**两边都在和同一个幽灵打仗：固定容量。** 详见 [Linear Attention Evolution](/concepts/linear-attention-evolution.md) §"数学下界"和 [Moonshot AI Kimi K3](/entities/moonshot-ai-kimi-k3.md) §"在推理栈中的位置"。

**方向上的信号**：如果 KDA 类模型成为主流，WSE 路线（必须跑 O(N) softmax attention）也要重写——因为 KDA 的 O(1) 状态天然适合 mesh 上的 distributed recurrent compute。这把 Direction 2（compiler-aware decode on mesh-NoC）的目标从"让 softmax attention 跑得快"扩展为"让任意 attention 状态结构都能映射到 mesh"。

## 与 SpaDA / TileLoom 区分

| | WaferLLM | [SpaDA](/concepts/spada-programming-language.md) | [TileLoom](/concepts/tileloom-compiler.md) |
|--|----------|-------------------|-------------------------------------------|
| **层次** | LLM 推理系统 + CSL 算子 | 通用 spatial DSL → CSL | Triton → Tenstorrent dataflow |
| **Target** | WSE LLM serving | WSE stencil/collective/GEMV | Tenstorrent 2-D mesh |
| **核心** | PLMR + MeshGEMM/V | place/dataflow/compute | spatiotemporal tile mapping |

SpaDA 报告 WSE-2 **82× GEMV vs A100**（HPDC'24 手写 CSL baseline）；WaferLLM 在 **全模型 E2E** 与 **KV 管理** 上进一步系统化为 PLMR-compliant 栈。

## 相关概念
## 相关概念
- [Cerebras WSE](/entities/cerebras-wse.md) — WSE-2 硬件与 color 路由
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — GEMM/GEMV 阶段分工
- [Linear Attention Evolution](/concepts/linear-attention-evolution.md) — 2026-07 KDA 模型层"固定容量淘汰策略"——与本节 mesh-NoC 硬件层同构
- [Moonshot AI Kimi K3](/entities/moonshot-ai-kimi-k3.md) — K3 实体页（KDA + 周期 MLA + AttnRes）
- [Mesh and Torus Topology](/concepts/mesh-torus-topology.md) — massive mesh memory
- [Deterministic Routing and DOR](/concepts/deterministic-routing-dor.md) — 有限路由与 DOR
- [Collective-Capable NoC](/concepts/collective-capable-noc.md) — mesh 上 collective 设计空间
- [SpaDA Programming Language](/concepts/spada-programming-language.md) — WSE 编程抽象
- [DSA Processor Design Tradeoffs](/concepts/dsa-processor-design-tradeoffs.md) — 无 DRAM、编译器承担复杂性
- [paper/waferllm-wafer-scale-llm-inference.md](/papers/waferllm-wafer-scale-llm-inference.md) — 论文摘要页
- [MOCAP Prefill Pipelining](/papers/mocap-wafer-scale-chunked-pipelining.md) — prefill-only WSC chunked pipeline（MBKR/LBCP）
- [GEMM vs GEMV in LLM Inference](/concepts/gemm-vs-gemv.md) — 算子基础（AI、Roofline、Prefill/Decode）
- [WSE Quantitative Architecture Analysis](/concepts/wse-quantitative-architecture-analysis.md) — 606× GEMV 的带宽边界与 Amdahl（Day 26）
- [WaferTetris](/papers/wafertetris-freeform-wafer-mapping.md) — 自由形映射；相对 WaferLLM per-user 1.04–1.10×，LLaMA3.1-8B 上下文 80k vs 44k

## 2026-11-10：MeshRT 在同一栈上治理动态

[MeshRT](/papers/meshrt-wafer-scale-runtime.md) 是同一作者组（He / Mai / MSR）在 WaferLLM 之后的运行时：保留晶圆级低延迟，同时用编译期治理支持连续批处理与 MoE 等运行时动态。匹配映射下治理开销为每 decode token **25–40 µs**（**7.6–9.5%**），峰值系统吞吐相对静态 WaferLLM 最高 **55.8×**（摘要作约 **56×**）。

## 2026-11-17：WaferTetris 去掉矩形 island，把可服务上下文从 44k 提到 80k

[WaferTetris](/papers/wafertetris-freeform-wafer-mapping.md)（Edinburgh / Waterloo / Toronto，含 Congjie He 与 Luo Mai）在保留 WaferLLM PE-task 的前提下去掉矩形 island 约束，用复发吞吐模型和 per-color gate 把 FPGA 布局布线约束到 WSE 路由。评测在商用 WSE-3 上进行。对手工 WaferLLM，双方都能跑的配置上 per-user 吞吐 **1.04–1.10×**，LLaMA3.1-8B 最大成功上下文从 **44k** 提到 **80k**（**1.8×**，WSE-2 与 WSE-3 预算皆然）。对重实现的模板自动映射 CU.POKer，系统吞吐为 **3.24–4.42×**。

- [SparseWafer](/papers/sparsewafer-dynamic-sparse-prefill-wse.md) — 动态稀疏 prefill；相对条带放置 1.31–1.49×

## 2026-12-02：SparseWafer 把动态稀疏 Prefill 接到同一套晶圆数据流上

[SparseWafer](/papers/sparsewafer-dynamic-sparse-prefill-wse.md) 沿用 WaferLLM 的 GEMM 阶段，在 WSE-3 静态路由、流控组播上处理动态块稀疏 prefill。共享 KV 流上的反压会让条带放置下的稀疏注意力仍占稠密时间的 53–85%。单位循环放置与按头起始偏移把最长上下文上相对条带稀疏放置的速度提到 1.31–1.49×，稀疏相对稠密从 1.13–1.35× 提到 1.47–1.90×。评测在 Cerebras SDK 模拟器及校准模型上，RULER 上 XAttention stride 8 最多低 1.8 分。


# Citations

[1] [raw/papers/WaferLLM_LLM_Inference_at_Wafer_Scale_2025.pdf](raw/papers/WaferLLM_LLM_Inference_at_Wafer_Scale_2025.pdf) — He et al. (2025)
- [arXiv:2611.08508](https://arxiv.org/abs/2611.08508) — MeshRT
- [arXiv:2611.18527](https://arxiv.org/abs/2611.18527) — WaferTetris
- [arXiv:2611.39931](https://arxiv.org/abs/2611.39931) — SparseWafer
