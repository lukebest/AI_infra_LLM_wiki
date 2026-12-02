---
type: Paper
title: "Glimpse: 用草稿注意力在端侧投机验证里节省带宽"
description: "KU Leuven MICAS / vivo — HPCA 2027；两遍验证把草稿注意力当作前缀重要性，配合端侧 NPU 上的 Importance Selection Unit；H100 上算法评测、16 nm 综合与周期级仿真（RTX 3090 校准）；相对 EAGLE-3，2K–64K 平均 TPOT 1.33–1.74×、能效 1.40–1.76×，面积 +2.7%"
tags:
- npu
- edge
- speculative-decoding
- kv-cache
- inference
- decode
- attention
- accelerator
- energy
- llm
- agentic-ai
- architecture
created: 2026-12-02
updated: 2026-12-02
timestamp: '2026-12-02T00:00:00Z'
paper_author: [Chao Fang, Xiaodong Liu, Robin Geens, Xiaoling Yi, Arne Symons, Yuqi Jiang, Marian Verhelst]
year: 2026
venue: HPCA 2027
arxiv: '2611.39994'
sources:
  - raw/papers/Glimpse_Edge_Speculative_Decoding_2026.pdf
  - raw/papers/glimpse-edge-speculative-decoding.md
---

# Glimpse：把草稿注意力变成端侧验证的选块信号

## 一句话结论
KU Leuven MICAS 与 vivo 的 Glimpse（HPCA 2027）面向端侧树形投机解码：验证阶段反复装入整段前缀 KV，草稿模型的注意力分数可以当作免费的重要性估计。算法上交替「按分数只装重要块的有损遍」和「合并已接受链、做一次全注意力复验的无损遍」，以恢复目标模型的 greedy 输出。硬件上在常规端侧 NPU 里加 Importance Selection Unit（ISU），片上累加分数并做 top-K 块选择。算法评测在单卡 H100 上；系统数字来自周期级 NPU 仿真，并在 RTX 3090 上校准，相对误差在 Jetson Thor 与 H200 上处于 **8%** 以内。相对 EAGLE-3，2K–64K 平均 TPOT 为 **1.33–1.74×**（Qwen3-8B@64K 最高 **2.03×**），能效 **1.40–1.76×**。TSMC 16 nm、500 MHz 综合后，ISU 使面积增加 **2.7%**、功耗增加 **2.0%**。

## 动机
端侧 DRAM 带宽多在 **51–120 GB/s**。即便在 RTX 3090（936 GB/s）上，32K 上下文时验证注意力仍占每步时延的 **71–77%**；HASS、EAGLE-3、GTO、DDTree 四条树形流水里，验证至少占步进时间的 **78%**。树形投机把瓶颈从自回归解码挪到了验证：每一步仍要装入完整前缀 KV。作者观察到，多数前缀位置对验证贡献很小，却付同样的装入代价；把草稿注意力在多步展开上累加，可以得到与 SpecPV 相当、排序量更少的重要性轮廓。

## 方案
有损遍按累加草稿分数对前缀分块做 top-K，默认压缩比 **Cr=8**（每步只装 1/8 前缀 KV），块大小 **Cs=8** 对齐突发访问。无损遍周期到来时，把有损接受的链与缩减后的草稿树合并，做一次全注意力复验：要么整链接受并扩展树，要么提前拒绝，输出与目标模型 greedy 对齐。ISU 挂在 Output SRAM 写出路径上，把打分和选择留在片内，并藏进采样与验证线性窗口。基线 NPU 为 64×64 MXU、**4 MB** 片上 SRAM、片外 **51.2 GB/s**（四通道 LPDDR5，效率因子 0.7）；线性层 W4A16，注意力与非线性为 BF16。

## 量化结果
六模型（DeepSeek-R1-Distill-Llama-8B、Llama-3.1-8B-Instruct、Qwen3-1.7B/4B/8B/14B）与三个基准（GSM8K、MATH500、MBPP）。Glimpse-lossless、EAGLE-3、SpecAttn 与自回归的精度在 GPU 数值噪声内对齐；Glimpse-lossy 会掉点（如 Llama-3.1-8B GSM8K 从 85.7% 到 80.6%，Qwen3-4B GSM8K 从 84.6% 到 17.4%）。无损方案的 τstep 比 EAGLE-3 大约低 **20–50%**（两遍会拒绝部分有损链），τbw 大约高 **2×**，在无损方法里最高。综合后 NPU **6.70 mm² / 1.49 W**，ISU **0.18 mm² / 30.6 mW**。相对无 ISU、同一无损算法，Qwen3-8B 在 MATH500 上 TPOT 在 2K / 64K 降 **3% / 21%**，EPOT 降 **4% / 26%**。默认片外能量按 **6 pJ/bit** 建模。

# Related

- [DSpark Speculative Decoding](/concepts/dspark-speculative-decoding.md)
- [Tree Speculative Decoding on ATOM+](/papers/tree-speculative-decoding-static-graph-npu.md)
- [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md)
- [FOREST](/papers/forest-hbf-rram-hbm-speculative.md)
- [MixMoMo](/papers/mixmomo-mobile-gpu-npu-moe.md)

# Citations

[1] [raw/papers/Glimpse_Edge_Speculative_Decoding_2026.pdf](raw/papers/Glimpse_Edge_Speculative_Decoding_2026.pdf) — Fang, Liu, Geens, Yi, Symons, Jiang, Verhelst, arXiv:2611.39994, HPCA 2027 (2026)
[2] [arXiv:2611.39994](https://arxiv.org/abs/2611.39994)
