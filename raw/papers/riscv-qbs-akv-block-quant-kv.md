---
type: Raw Source
title: "Native Block-Quantized Matrix Multiplication and Explicit K/V Residency with Dual-View Access for LLM Inference on RISC-V Vector Processors"
source_url: https://arxiv.org/abs/2611.31937
pdf: RISC-V_QBS_AKV_Block_Quant_KV_2026.pdf
retrieved: 2026-11-30
ingested: 2026-11-30
org: Institute of Automation, Chinese Academy of Sciences / University of Chinese Academy of Sciences
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.31937)

Some key execution states in large language model inference persist across multiple instructions and are difficult to express and exploit within RVV semantics centered on individual operations. We define specialization boundaries according to data-state lifetimes and propose Quantized Block Streams (QBS) and Attention/KV Context (AKV) while preserving RVV programmability. QBS organizes native-block format processing, block traversal, integer computation, and ordered FP32 accumulation into a unified execution process, whereas AKV maintains local K/V residency and supplies operand views aligned with the computation direction while leaving Attention arithmetic on RVV. Cycle-accurate RTL evaluation shows that QBS achieves geometric-mean speedups of 35.68× and 51.34× for projection Compute and Matmul, respectively, while AKV achieves a 1.45× geometric-mean speedup over Tiled RVV for Decode Attention. Compared with the baseline, the complete design increases total area by 12.65%; on the evaluated projection workloads, throughput per area and energy efficiency improve by 46.63× and 19.78×, respectively.

# Excerpts / key facts

- Authors: Weiying Wang、Yuanyang Xiang、Zhiwei Zhang。中国科学院自动化研究所 / 中国科学院大学人工智能学院。arXiv:2611.31937，cs.AR，v1 2026-11-24，preprint。
- 基线：功能验证过的 Ara（修正已知实现问题），四 lane，VLEN=1024，ELEN=64，128-bit AXI。算子级为周期精确 RTL，张量来自真实模型执行。
- Compute 包含动态激活量化与矩阵计算；Matmul 只统计矩阵计算阶段；静态权重预打包在模型加载时完成。Attention 对照 Direct RVV 与已做 GQA tiling / 跨 query 复用的 Tiled RVV。
- 工艺：TSMC 28 nm HPC+（TT/0.9 V/25°C），1 GHz。面积 3.195→3.599 mm²（+12.65%）；性能 0.615→32.29 GOPS（51.34×）；单位面积吞吐 0.192→8.97 GOPS/mm²（46.63×）；功耗 177.0→471.7 mW（2.67×）；能效 3.55→70.18 GOPS/W（19.78×）。后两项明确写在所评投影负载上。
- 投影（M=1，N=256；Q3_K–Q6_K 的 K=1536，Q8_0 的 K=896）：Compute / Matmul 几何均值 35.68× / 51.34×。格式为 Q3_K、Q5_K、Q6_K、Q8_0。
- Decode Attention（D=128，GQA6，两个 K/V 头）：相对 Tiled RVV 几何均值 1.45×；KV=16/128/256 时为 1.22× / 1.57× / 1.60×。
- 模型级功能运行覆盖 Qwen2.5、Qwen3、Refact、Gemma 3。
