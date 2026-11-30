---
type: Concept
title: Numeric Formats for AI Hardware
description: IEEE 754 浮点与 AI 数据格式（FP32/FP16/BF16/FP8/INT8）的精度、动态范围与硬件面积权衡
tags:
- architecture
- quantization
- gpu
- accelerator
- training
timestamp: '2026-11-30T00:00:00Z'
updated: 2026-11-30
created: 2026-06-24
sources:
- raw/articles/arch-study-30d-day-05.md
- raw/papers/PagedMoE_Cross_Precision_Expert_Cache_2026.pdf
- raw/papers/Coffee_Elastic_Precision_Mixed_Precision_LLM_2026.pdf
- raw/papers/Gossamer_Constant_Budget_KV_Compression_2026.pdf
- raw/papers/ISTS_Bit_Slice_Steiner_LLM_Accelerator_2026.pdf
- raw/papers/MixMoMo_Mobile_GPU_NPU_MoE_2026.pdf
- raw/papers/RISC-V_QBS_AKV_Block_Quant_KV_2026.pdf
- raw/papers/PipeAxes_Pipeline_Compute_Comm_Granularity_2026.pdf
---

# Numeric Formats for AI Hardware（AI 硬件数值格式）

加速器性能/精度/能效取决于**用什么格式表示数字**。格式选择是精度、动态范围、硬件面积之间的量化权衡。

## IEEE 754 通用形式

```
Value = (-1)^sign × 1.mantissa × 2^(exponent - bias)
```

| 格式 | 指数 | 尾数 | 特点 |
|------|------|------|------|
| FP64 | 11 | 52 | 双精度训练/科学计算 |
| FP32 | 8 | 23 | 通用 GPU 基准 |
| FP16 | 5 | 10 | 高精度低范围；最大精确整数 **2048** |
| **BF16** | 8 | 7 | FP32 截断尾数；**与 FP32 同动态范围** |
| FP8 E4M3 / E5M2 | 4/5 | 3/2 | H100/Blackwell Tensor Core |

- **尾数位** → 精度（有效数字）
- **指数位** → 动态范围

## AI 训练为何偏好 BF16

训练需要 **FP32 级动态范围**（梯度量级变化大），但不需要 FP32 精度 → BF16 是甜点。推理可进一步降至 FP8/INT8/INT4（见 [FP4 Quantization-Aware Training](/concepts/fp4-qat.md)）。

## 量化基础

对称量化：`x_quant = round(x / scale)`，`x ≈ x_quant × scale`

- INT8/INT4 减存储与带宽，引入量化误差
- **Stochastic rounding** 等新兴方向降低训练 bias

## 与 AI 基础设施的关联

| 系统 | 格式策略 |
|------|----------|
| NVIDIA Tensor Core | FP8/FP16/BF16 混合 |
| TPU | 历史上 INT8 为主 |
| WSE | 多精度灵活，编译器/数据流选择 |
| Groq LP35 | NVFP4 引入（GTC 2026 路线） |

## 相关页面

- [FP4 Quantization-Aware Training](/concepts/fp4-qat.md) — FP4 QAT 与 NVFP4
- [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md) — 精度与带宽协同
- [Quantitative Architecture Fundamentals](/concepts/quantitative-architecture-fundamentals.md) — 面积/功耗量化思维

## 2026-10-19 补充：低比特让激活成为瓶颈

[Multi-Threshold 非单调激活](/papers/multi-threshold-non-monotonic-activations-finn.md)：权重/MAC 压到极低比特后，激活与浮点 scale 可精确折叠为阈值比较，SiLU 等非单调函数也可表示；LeNet 上可降到 4 级（约 2.32 bit）。总览见 [核内非线性运算加速](/concepts/in-core-nonlinear-operator-acceleration.md)。

## 2026-10-21 补充：MX/NVFP4 缩放格式的硅代价
[MX-like Tensor Core](/papers/mx-like-tensor-core-npu-codesign.md)：6 bit 以上 UE8M0 缩放即 Pareto 最优；FP4 下缩放格式决定精度，UE5M3 比 NVFP4-like 的 UE4M3 少 **25.3%** 困惑度劣化，面积 +0.06%、功耗 +0.49%。累加器占 MAC 面积 39–66%。

## 2026-10-26 补充：整数权重比特数怎么换成算力
[FIGFLEX](/papers/figflex-mixed-precision-fp-int-gemm.md)：FP16 激活 × 低比特整数权重，radix-4 移位加让部分积约减半，PE 吞吐随 INT4→INT1 上升；INT3 配对融合高位回收半车道。3-bit 混合精度下单位面积吞吐比 AxCore **1.56×**、比 FIGLUT **1.42×**，LLaMA-2-7B PPL **5.85**。

## 2026-10-28 补充：三值权重之后 KV 成墙

[SPARTA](/papers/sparta-sparse-ternary-edge-llm-accelerator.md)：{−1,0,+1} ≈1.58-bit 权重把边缘侧权重存压到 8-bit 模型约 1/5 后，长上下文每 token 流量被 KV 主导。芯片用统一 PE 吃三值 SpMM/SpMV + bit-serial attention，再加 ρk=1/4 / p=0.90 自适应稀疏；28 nm **13.9 mm²**，KV 流量相对满注意力 **4.1–4.8×**。


## SSD MoE 跨精度前缀（2026-11-04）

[PagedMoE](/papers/pagedmoe-cross-precision-expert-cache.md) 把精度定义为共享专家状态的 refinement depth（树码本+bitplane）；Avg **2.5 bit** 质量接近 GPTQ-INT4/MXFP4，24 GiB 缓存 **8.89 tok/s**。

## 2026-11-09 补充：运行时双侧混合精度（Coffee）
[Coffee / Elastic Precision](/papers/coffee-elastic-precision-mixed-precision-llm.md) 在固定平均 bit 预算下，用当前 GEMM **两侧输入**在线分配宽度（最大 INT5）；Llama-3-8B Avg4 WikiText-2 PPL **6.58** vs PLENA **6.95**，Avg zero-shot **72.23** vs **69.63**。


## 2026-11-23：随 flow step 上升的权重位宽，以及运行时选定的激活尾数

[Rising-Precision VLA Accelerator](/papers/rising-precision-vla-accelerator.md) 用普通逐通道取整，让动作头权重从 2-bit 升到 4-bit；[2,3,3,4] 相对逐步 4-bit 少传 25% 比特，并在八套闭环仿真里的五套上保持成功率。[Kameleo](/papers/kameleo-bit-serial-activation-precision.md) 把 LLM 激活尾数留到加速器上按当前数据选择，1% PPL 预算内 prefill MXU 周期为 2.11–2.34×；离线校准换数据后，42 次迁移里有 18 次越界。


## 2026-11-24：去掉位置载波后再量化 Key

[CarrierKV](/papers/carrierkv-positional-carrier-kv.md) 指出 NVFP4 的共享缩放会被 RoPE 转出来的位置载波定住，内容残差大约损失 5 dB。在 RoPE 之前去掉每头一个常向量后，Qwen3-4B 的 32K RULER 从 79.4 升到 91.1，22 nm 下相对 NVFP4 加速器面积 +2.9%。

## 2026-11-25：FPGA 上用同一套 DSP 阵列跑 MXFP4×BF16 与 BF16×BF16

[Cruella](/papers/cruella-mxfp4-bf16-dot-product-fpga.md) 指出，MXFP4 检查点在 MLP / 专家上走 MXFP4×BF16，在注意力、BF16 层与 BF16 KV 上走 BF16×BF16；后者可占数据通路时间的 56%–77%。统一点积单元把两种乘积放在一组 DSP 阵列和一条归约流水线上，预对齐使 PPL 变化至多 0.7%。Alveo U55C 板上，相对同板 BF16 权重，decode 为 1.15×–1.87×；相对等吞吐的分离单元少 23% DSP、36% LUT。同机 A40 读相同 MXFP4 字节时 decode 更快，每 token 能量为板卡的 0.92×–2.01×。


## 2026-11-27：恒定预算下的混合精度 KV，以及密集低位切片上的 Steiner 复用

[Gossamer](/papers/gossamer-constant-budget-kv-compression.md) 在恒定 KV 预算里并存全精度条目与量化条目（画图默认 75%/25%），并把量化当作与合并、驱逐并列的硬件动作。[ISTS](/papers/ists-bit-slice-steiner-llm-accelerator.md) 指出低比特 LLM 里低位切片可占处理功耗的 50.5%–70.2%，于是用 Hamming 近邻上的 Steiner 点复用部分和，把低位切片里仍然密集的计算也纳入复用。

## 2026-11-30：质量约束的专家混合精度，原生块量化流，以及 INT4 激活传输

[MixMoMo](/papers/mixmomo-mobile-gpu-npu-moe.md) 在平均 4-bit 专家预算下为不同专家分配位宽，Qwen3-Next-80B-A3B 上 GSM8K / HumanEval / MMLU-Pro 为 84.48% / 92.00% / 75.87%，接近 FP16 的 84.53% / 92.12% / 76.35%。[RISC-V QBS / AKV](/papers/riscv-qbs-akv-block-quant-kv.md) 在 TSMC 28 nm 的 Ara 上把 Q3_K、Q5_K、Q6_K、Q8_0 的格式解析、整数计算与有序 FP32 累加收成原生块流，投影 Compute / Matmul 几何均值为 35.68× / 51.34×。[PipeAxes](/papers/pipeaxes-pipeline-compute-comm-granularity.md) 用融合 Triton Hadamard-INT4 压缩流水线边界激活，相对 BF16，Qwen3-8B 上 MMLU +0.06 个百分点、GSM8K −0.46 个百分点。

# Citations

[1] [raw/articles/arch-study-30d-day-05.md](raw/articles/arch-study-30d-day-05.md) — H&P Appendix J + AI 格式（Day 5）
[2] [arXiv:2610.21825](https://arxiv.org/abs/2610.21825) — Multi-threshold activations
- [arXiv:2610.26083](https://arxiv.org/abs/2610.26083) — MX-like Tensor Core
- [arXiv:2610.30480](https://arxiv.org/abs/2610.30480) — FIGFLEX
- [arXiv:2610.34824](https://arxiv.org/abs/2610.34824) — SPARTA
- [arXiv:2611.24234](https://arxiv.org/abs/2611.24234) — Rising-Precision VLA Accelerator
- [arXiv:2611.25971](https://arxiv.org/abs/2611.25971) — Kameleo
- [arXiv:2611.26857](https://arxiv.org/abs/2611.26857) — CarrierKV
- [arXiv:2611.27323](https://arxiv.org/abs/2611.27323) — Cruella
- [arXiv:2611.29497](https://arxiv.org/abs/2611.29497) — Gossamer
- [arXiv:2611.34630](https://arxiv.org/abs/2611.34630) — ISTS
- [arXiv:2611.33981](https://arxiv.org/abs/2611.33981) — MixMoMo
- [arXiv:2611.31937](https://arxiv.org/abs/2611.31937) — RISC-V QBS / AKV
- [arXiv:2611.34615](https://arxiv.org/abs/2611.34615) — PipeAxes
