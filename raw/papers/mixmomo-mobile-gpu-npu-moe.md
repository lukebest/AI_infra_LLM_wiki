---
type: Raw Source
title: "MixMoMo: Accelerating Extra–Large MoE Inference with Mixed–Precision GPU–NPU Execution on Mobile Devices"
source_url: https://arxiv.org/abs/2611.33981
pdf: MixMoMo_Mobile_GPU_NPU_MoE_2026.pdf
retrieved: 2026-11-30
ingested: 2026-11-30
org: Peking University / Tianjin University
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.33981)

Mobile agents and on-device intelligence increasingly demand more capable models on smartphones. Through sparse expert activation, Mixture-of-Experts (MoE) scales model capacity, yet growing numbers of fine-grained experts complicate loading and computation. Mixed-precision quantization assigns lower expert bitwidths, but existing offline metrics and routing scores fail to reflect expert quantization sensitivity, and diverse bitwidths complicate balanced expert allocation across GPUs and NPUs. We present MixMoMo, an efficient mixed-precision inference runtime for extra-large MoE models on heterogeneous mobile SoCs. MixMoMo combines offline quantization-impact profiles with activation-based runtime risk estimates for quality-constrained expert bitwidth assignment. It further adopts precision-structured execution for balanced GPU–NPU expert allocation and HVX-parallel dequantization for efficient NPU vector utilization. Across three MoE models and five benchmarks on two mobile platforms, MixMoMo achieves average decoding speedups of 3.72× over uniform Q4_0 and 1.53× over the strongest mixed-precision MoE baseline.

# Excerpts / key facts

- Authors: Hailong Zou、Maoliang Li、Taohong Han、Haoze Chi、Zihao Zheng、Jiayu Chen、Xiang Chen（通讯）。前两位同等贡献。北京大学计算机学院 / 电子工程与计算机科学学院，天津大学人工智能学院。arXiv:2611.33981，cs.AR，v1 2026-11-25，preprint。
- 实现：扩展 llama.cpp，约 8,000 行 C/C++（OpenCL + Hexagon HTP）。按需按位宽加载。离线画像约 18 MiB DRAM。
- 板测：OnePlus 15（Snapdragon 8 Elite Gen 5，16 GB DRAM，256 GB UFS 4.1）与 OnePlus 13（Snapdragon 8 Elite，24 GB DRAM，1 TB UFS 4.0）。图题作 Snapdragon 8 Gen 5 / Gen 4。
- 模型：Qwen3-Next-80B-A3B（48 层、512 专家、Top-10）、Kimi-Linear-48B-A3B（26 层、256 专家、Sigmoid Top-8）、Qwen3.6-35B-A3B（40 层、256 专家、Top-8）。基准：GSM8K、HumanEval、CNN/DailyMail、MMLU-Pro、ShareGPT；最大生成 256 token。
- 性能对照：均匀 Q4_0、EdgeMoE、MoE-APEX、DyMoE；混合精度方法平均专家位宽 4 bit。比较的是整体推理（含专家加载与计算），消融明确提到 loading and computation costs。
- 相对均匀 Q4_0 的平均 decode 加速为 3.61× / 4.06× / 3.49×，三模型再平均 3.72×；相对最强已有基线为 1.50× / 1.61× / 1.48×，再平均 1.53×。端到端延迟相对各模型最强基线分别降 32.52% / 36.55% / 30.49%。
- 质量（Qwen3-Next-80B-A3B）：MixMoMo 在 GSM8K / HumanEval / MMLU-Pro 上为 84.48% / 92.00% / 75.87%，FP16 为 84.53% / 92.12% / 76.35%。
