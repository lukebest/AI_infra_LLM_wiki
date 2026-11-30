---
type: Paper
title: "在 RISC-V 向量处理器上做原生块量化矩阵乘与显式 K/V 驻留"
description: "中科院自动化所 / 国科大 — TSMC 28 nm HPC+ 周期精确 RTL；QBS 在 projection 的 Compute / Matmul 几何均值 35.68× / 51.34×，AKV 相对 Tiled RVV 的 Decode Attention 几何均值 1.45×；完整设计面积 +12.65%，所评投影负载上单位面积吞吐 46.63×、能效 19.78×"
tags:
- risc-v
- vector-processor
- quantization
- kv-cache
- inference
- decode
- prefill
- architecture
- llm
- numeric-format
created: 2026-11-30
updated: 2026-11-30
timestamp: '2026-11-30T00:00:00Z'
paper_author: [Weiying Wang, Yuanyang Xiang, Zhiwei Zhang]
year: 2026
venue: preprint
arxiv: '2611.31937'
sources:
  - raw/papers/RISC-V_QBS_AKV_Block_Quant_KV_2026.pdf
  - raw/papers/riscv-qbs-akv-block-quant-kv.md
---

# QBS / AKV：按跨指令数据寿命划分专用边界，同时保留 RVV 可编程性

## 一句话结论
中国科学院自动化研究所与中国科学院大学提出 Quantized Block Streams（QBS）与 Attention/KV Context（AKV）。QBS 把原生块格式处理、块遍历、整数计算与有序 FP32 累加收成一次执行；AKV 在本地维持 K/V 驻留，并按计算方向提供操作数视图，Attention 算术仍走 RVV。评估以功能验证过的 Ara 为基线，做周期精确 RTL 仿真，工艺为 TSMC 28 nm HPC+。QBS 在投影的 Compute / Matmul 上几何均值分别为 **35.68× / 51.34×**；AKV 相对已做 GQA tiling 与跨 query 复用的 Tiled RVV，Decode Attention 几何均值为 **1.45×**。完整设计面积从 3.195 mm² 到 3.599 mm²（**+12.65%**）；在所评投影负载上，单位面积吞吐为 **46.63×**，能效为 **19.78×**。

## 动机
块量化权重要在软件里完成解析、整数计算、校正、浮点更新与块遍历，输出累加状态要跨越多个 K 块才能结束。Attention 里的 K/V 在运行时生成、被后续 query 反复使用，还要按计算方向形成列视图或行视图。这些状态寿命超出单条 RVV 指令能够表达的范围，需要在保留向量可编程性的前提下，把专用边界划在数据寿命上。

## 方案
QBS 提供从原生量化块到完成结果 tile 的软件可见接口，一次命令覆盖格式处理、沿 K 的块遍历和有序 FP32 累加；当前实现提供 128 个命令局部 FP32 累加状态，使整个 M×N 结果 tile 在沿 K 归约期间留在 QBS 内。AKV 按 token 下标把驻留 K/V tile 分到八个单端口 bank（bank = t mod 8），K 与 V 占用不同逻辑区域；列访问固定一个特征维，八个 bank 一轮读出当前 8-token 组，Panel4 还能在同一轮抽出四个相邻特征维。填入、行读与列视图生成共享这组单端口 bank。格式、布局或形状超出接口时，运行时回退到标准 RVV。

## 量化结果
基线是功能验证过、并修正了已知实现问题的 Ara：四 lane，VLEN=1024，ELEN=64，128-bit AXI。算子级测试为周期精确 RTL 仿真，张量来自真实模型执行。投影基线是在 Ara 上按格式优化的多输出 RVV kernel。**Compute 包含动态激活量化与矩阵计算，Matmul 只统计矩阵计算阶段**；静态权重预打包在模型加载时完成。Attention 对照 Direct RVV、GQA-aware Tiled RVV 与 AKV；与 Tiled RVV 相比，度量的是本地驻留与视图供给的增量。

投影（Fig. 4a）：M=1、N=256；Q3_K–Q6_K 的 K=1536，Q8_0 的 K=896。Compute / Matmul 相对 RVV 的几何均值为 **35.68× / 51.34×**。评测格式为 Q3_K、Q5_K、Q6_K、Q8_0（引言用 Q4_K 说明块格式，未进入该几何均值）。各格式的 AXI 读字节都少于 RVV 基线，退役向量指令降到基线的 **0.42%–0.56%**。三次相同投影复用量化激活，总周期降低 **47.6%**；Wide-M 把同等工作的输入载荷降低 **33.2%**。

Decode Attention（Fig. 4b）：头维 D=128，GQA6，两个 K/V 头。相对 Tiled RVV 的几何均值为 **1.45×**；KV 长度 16 / 128 / 256 时分别为 **1.22× / 1.57× / 1.60×**。两 query 共享加 Panel4 后，列视图命令降低 **81.7%**，本地 replay 降低 **30.4%**，执行周期降低 **14.5%**；四个相邻列视图的 bank 轮次从 32 降到 8。QK、Softmax 与 PV 仍在已有 RVV 数据通路上执行。

PPA（Table III）与基线使用同一套约束：TSMC 28 nm HPC+（TT / 0.9 V / 25°C），1 GHz，四 lane，VLEN=1024，DLEN=256。面积 **3.195 → 3.599 mm²**（+12.65%）；性能 **0.615 → 32.29 GOPS**（51.34×，与投影 Matmul 几何均值同一数字）；单位面积吞吐 **0.192 → 8.97 GOPS/mm²**（**46.63×**）；平均功耗 **177.0 → 471.7 mW**（基线的 **2.67×**）；能效 **3.55 → 70.18 GOPS/W**（**19.78×**）。摘要把后两项限定在所评投影负载上。

主评估之外，Refact D64/MQA32 与 Gemma 3 D256/GQA4 相对 Direct RVV 为 **2.04× / 2.55×**。模型级功能运行覆盖 Qwen2.5、Qwen3、Refact 与 Gemma 3，均通过 QBS 命令与 AKV 调度/回退检查。

## 局限与解读
- 这是周期精确 RTL 仿真与同一工艺下的 PPA 估计。
- 投影几何均值来自 M=1 的 decode 形状，以及 Q3_K、Q5_K、Q6_K、Q8_0；单位面积吞吐与能效用的是这些投影负载。
- Attention 主数字来自 D=128 / GQA6；更多模型配置走的是功能运行与相对 Direct RVV 的补充测试。

## 与 wiki 的关系
- [Restructuring FlashAttention for Long-Vector Processors](/papers/flashattention-long-vector-riscv.md) — 在长向量 RISC-V 上改写 FlashAttention 的数据编排；本文把专用边界划在块量化投影与 K/V 驻留，Attention 算术仍留给 RVV
- [Cruella](/papers/cruella-mxfp4-bf16-dot-product-fpga.md) — 在 FPGA 上讨论混合格式点积；本文讨论块量化格式在向量核上的原生执行
- [Numeric Formats in AI Hardware](/concepts/numeric-formats-ai-hardware.md) — 记录 Q3_K 到 Q8_0 的原生块流与有序 FP32 累加
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — 投影评测以单 token decode（M=1）为主，AKV 则按 KV 长度观察驻留收益如何随上下文增长

# Citations
- [arXiv:2611.31937](https://arxiv.org/abs/2611.31937) — Wang、Xiang、Zhang（中国科学院自动化研究所 / 中国科学院大学）
- [raw stub](/raw/papers/riscv-qbs-akv-block-quant-kv.md)
- [PDF](/raw/papers/RISC-V_QBS_AKV_Block_Quant_KV_2026.pdf)
