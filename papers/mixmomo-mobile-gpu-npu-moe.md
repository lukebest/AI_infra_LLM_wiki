---
type: Paper
title: "MixMoMo: 在移动 SoC 上用 GPU–NPU 混合精度跑超大 MoE 推理"
description: "北京大学 / 天津大学 — OnePlus 15（Snapdragon 8 Elite Gen 5）与 OnePlus 13（Snapdragon 8 Elite）板测；三模型五基准平均 decode 相对均匀 Q4_0 为 3.72×、相对最强混合精度基线 1.53×（TPOT，含专家加载与计算）"
tags:
- moe
- mixed-precision
- quantization
- npu
- gpu
- soc
- edge
- inference
- decode
- llm
created: 2026-11-30
updated: 2026-11-30
timestamp: '2026-11-30T00:00:00Z'
paper_author: [Hailong Zou, Maoliang Li, Taohong Han, Haoze Chi, Zihao Zheng, Jiayu Chen, Xiang Chen]
year: 2026
venue: preprint
arxiv: '2611.33981'
sources:
  - raw/papers/MixMoMo_Mobile_GPU_NPU_MoE_2026.pdf
  - raw/papers/mixmomo-mobile-gpu-npu-moe.md
---

# MixMoMo：按量化敏感度分位宽，再按精度组把专家分给 GPU 与 NPU

## 一句话结论
北京大学与天津大学提出 MixMoMo：面向异构移动 SoC 的超大 MoE 混合精度推理运行时。它把离线量化影响画像与当前 token 的激活风险估计合在一起，在质量约束下为专家分配位宽；再按精度组做 GPU–NPU 协同分配，并用 HVX 跨 tile 并行反量化。实现扩展 llama.cpp，约 8,000 行 C/C++。在 OnePlus 15（Snapdragon 8 Elite Gen 5）与 OnePlus 13（Snapdragon 8 Elite）上，对 Qwen3-Next-80B-A3B、Kimi-Linear-48B-A3B、Qwen3.6-35B-A3B 与五个基准板测，平均 decode 相对均匀 Q4_0 为 **3.72×**，相对最强混合精度 MoE 基线为 **1.53×**（均为 TPOT，对比的是包含专家加载与计算的整体推理）。

## 动机
端侧智能体把更大规模的 MoE 放到手机上，细粒度专家既要加载又要计算。混合精度可以按专家降位宽，但常用的离线频率指标和在线路由分数与真正的量化敏感度对不齐；不同位宽又让 GPU 与 NPU 难以均衡；NPU 上按 tile 反复做解包与 FP16 重建，还会浪费 HVX 向量宽度。

## 方案
质量约束的精度分配结合离线量化影响画像与当前激活，在预算内为专家选位宽。精度结构化执行按精度组切分专家，用预先采集的 GPU / NPU 执行时间（覆盖权重加载、格式准备、计算与数据搬运，画像约 0.24 KiB DRAM）决定每组的设备切分。NPU 侧把多个权重 tile 放进一次 HVX kernel 做并行反量化，再把 Gate/Up 与 Down 跨精度组合并成两张执行图。权重用 Matryoshka 风格共享表示，按需按所需位宽加载；离线敏感度画像约占 18 MiB DRAM。跨 tile 批并行度设为 6。

## 量化结果
两款手机：OnePlus 15 为 Snapdragon 8 Elite Gen 5、16 GB DRAM、256 GB UFS 4.1；OnePlus 13 为 Snapdragon 8 Elite、24 GB DRAM、1 TB UFS 4.0（图题写作 Snapdragon 8 Gen 5 / Gen 4）。模型配置见表 I：Qwen3-Next-80B-A3B（48 层、512 专家、Top-10）、Kimi-Linear-48B-A3B（26 层、256 专家、Sigmoid Top-8）、Qwen3.6-35B-A3B（40 层、256 专家、Top-8）。五个基准为 GSM8K、HumanEval、CNN/DailyMail、MMLU-Pro、ShareGPT，最大生成 token 数一律 **256**。混合精度方法的平均专家位宽都取 **4 bit**。性能对照是均匀 Q4_0，以及同样带预加载或预取的 EdgeMoE、MoE-APEX、DyMoE；文中写明比较的是整体推理性能。消融也写明动态位宽会改变平均专家精度及相应的加载与计算开销，因此这里的 TPOT 含专家加载。

Fig. 5 在两平台、三模型、五基准上，相对均匀 Q4_0 的平均加速分别为 **3.61× / 4.06× / 3.49×**，三模型再平均即摘要中的 **3.72×**；相对各设定下最强已有基线再提升 decode 吞吐 **1.50× / 1.61× / 1.48×**，再平均即 **1.53×**。Fig. 6 的端到端延迟相对各模型最强基线，平均分别降低 **32.52% / 36.55% / 30.49%**。

质量在 Qwen3-Next-80B-A3B 上报告。平均专家位宽 4.0 时，最终 logit KL：频率离线 0.653、路由在线 0.095、MixMoMo **0.033**。Table III：GSM8K Acc / HumanEval Pass@1 / MMLU-Pro Acc，MixMoMo 为 **84.48% / 92.00% / 75.87%**，FP16 为 84.53% / 92.12% / 76.35%，均匀 Q4_0 为 80.46% / 87.94% / 71.48%。MxMoE 只进入质量对照（83.19% / 91.06% / 74.92%）。

Table IV 在 Qwen3-Next-80B-A3B 上按 GSM8K / HumanEval / CNN/DM 的 TPOT（ms）做增量消融：均匀 Q4_0 为 1111.11 / 1136.36 / 1075.27（1.00×）；加上质量约束精度分配后为 1123.59 / 1062.73 / 1091.35（1.01×）；再加上精度结构化分配，降到 498.26 / 452.96 / 482.11（2.32×，相对仅精度分配再降 TPOT **56.27%**）；再加上跨 tile 并行反量化，降到 327.87 / 284.90 / 308.64（**3.61×**，再降 **35.72%**）。

## 局限与解读
- 这是两款高通移动 SoC 上的整机板测，后端走 OpenCL 与 Hexagon HTP。
- 生成长度上限为 256 token；性能对比把平均专家位宽锁在 4 bit。
- 3.72× / 1.53× 是三模型、五基准、两平台上每模型平均后再平均的结果；各模型分别为 3.61× / 4.06× / 3.49× 与 1.50× / 1.61× / 1.48×。

## 与 wiki 的关系
- [Cruella](/papers/cruella-mxfp4-bf16-dot-product-fpga.md) — 在 FPGA 上用同一套点积阵列跑混合格式；MixMoMo 解决的是手机 GPU–NPU 上按专家混合精度与加载
- [EdgeALM](/papers/edgealm-fpga-audio-language-model.md) — 同样面向端侧推理，走的是 FPGA 上的音频语言模型
- [Heterogeneous Inference](/concepts/heterogeneous-inference.md) — 记录移动 SoC 上 GPU 与 NPU 按精度组协同执行 MoE
- [Numeric Formats in AI Hardware](/concepts/numeric-formats-ai-hardware.md) — 记录质量约束下的专家位宽分配及其对加载与计算的影响

# Citations
- [arXiv:2611.33981](https://arxiv.org/abs/2611.33981) — Zou、Li、Han、Chi、Zheng、Chen、Chen（北京大学 / 天津大学）
- [raw stub](/raw/papers/mixmomo-mobile-gpu-npu-moe.md)
- [PDF](/raw/papers/MixMoMo_Mobile_GPU_NPU_MoE_2026.pdf)
