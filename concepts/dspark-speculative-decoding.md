---
type: Concept
title: DSpark Speculative Decoding
description: DeepSeek 半自回归 speculative decoding：并行 DFlash backbone + Markov sequential head、confidence-scheduled 负载感知 verify，V4 生产 +60–85% 单用户速度
tags:
- inference
- decode
- serving
- deepseek
- scheduling
timestamp: '2026-12-02T00:00:00Z'
created: 2026-06-24
updated: 2026-12-02
sources:
- raw/papers/Adaptive_DHiSparse_Speculative_Hierarchical_KV_2026.pdf
- raw/papers/DSpark_Confidence-Scheduled_Speculative_Decoding_2026.pdf
- raw/papers/SPECTRA_Speculative_Decoding_Reconfigurable_Tiled_2026.pdf
- raw/papers/HeteroReason_FPGA_GPU_Speculative_Reasoning_2026.pdf
- raw/papers/Tree_Speculative_Decoding_Static_Graph_NPU_2026.pdf
- raw/papers/SpecStream_Resource_Efficient_Speculative_Decoding_2026.pdf
---

# DSpark Speculative Decoding

**DSpark** 是 DeepSeek 的 lossless speculative decoding 框架：draft 模型提议 token 块，target 模型单 forward 验证；接受最长一致前缀 + bonus token。Per-token 延迟 L = (T_draft + T_verify)/τ——DSpark 同时提高 τ 并降低有效 T_verify。

## 两类瓶颈

| 瓶颈 | 原因 | DSpark 对策 |
|------|------|-------------|
| **Draft 质量** | 并行 drafter 块内独立预测 → multi-modal collision、suffix decay | Semi-autoregressive：并行 backbone + 轻量 sequential head |
| **系统效率** | 固定 verify 长度在高并发下 verify 高拒绝率 tail token，占满 batch | Confidence-scheduled verification |

## Semi-Autoregressive Generation

```
Parallel stage (DFlash backbone): 单 forward → h_1..h_γ, base logits U_k
Sequential stage (Markov/RNN head): 采样 x_k ~ p_k(·|x_0, x_<k)
  p_k(v) ∝ exp(U_k(v) + B_k(x_<k, v))
```

- **Markov head（默认）**：B(x_{k−1}, ·) = W1[x_{k−1}]W2，低秩 r=256
- **RNN head**：块内 recurrent state，长块边际收益小
- Position 1 受益于**更深并行 backbone**（vs 浅层 Eagle3）；后续位置靠 sequential head 避免 DFlash 式 decay

离线（γ=7，无 scheduler）：相对 Eagle3 accepted length **+27–31%**；相对 DFlash **+16–18%**（Qwen3 4B/8B/14B）。2-layer DSpark > 5-layer DFlash。

## Confidence-Scheduled Verification

**Confidence head**：c_k ≈ P(位置 k 被 target 接受 | 前缀已接受)；监督标签 c*_k = 1 − ½‖p_d − p_t‖₁。**STS** 逐位校准 cumulative product。

**Hardware-Aware Prefix Scheduler**（Algorithm 1）：最大化 Θ = τ·SPS(B)，SPS(B) 为 engine 预 profile 的 steps/s；按 prefix survival a_{r,j} = ∏_{i≤j} c_{r,i} 贪心扩展 verify 长度。

生产适配：
- **异步**：用两步前 confidence 预测 batch 容量 K，兼容 ZOS + CUDA graph
- **变长 verify**：flatten token + marker tensor 稀疏 attention（V4 index-attention/compress kernel）

## 与 MTP-1 / 并行 drafter 对比

| | MTP-1（V4 旧 baseline） | DFlash | DSpark |
|--|-------------------------|--------|--------|
| Draft | 单 token / 浅 MTP | 全并行块 | 并行 + 块内 sequential |
| Verify | 固定短 | 固定长块 | **负载感知动态截断** |
| 高并发 | 安全但慢 | 吞吐下降 | 维持 Pareto 前沿 |

静态 MTP-3/5 在高并发下 verify 浪费导致吞吐劣化；DSpark 使**大块 draft 在生产环境可部署**。

## DeepSeek-V4 生产结果（live traffic）

| 引擎 | 匹配吞吐时 tok/s/user | 中等 SLA 吞吐提升 |
|------|----------------------|-------------------|
| V4-Flash | **+60–85%** vs MTP-1 | +51% @ 80 tok/s/user |
| V4-Pro | **+57–78%** | +52% @ 35 tok/s/user |

低并发：verify budget ~4–6 tokens（MTP-1 固定 ~2）；高并发：scheduler 自动缩短 verify，保护 batch 容量（与 [Inference Capacity Trap](/concepts/inference-capacity-trap.md) 中 KV/batch 争用同构）。

部署配置 **DSpark-5**：γ=5，3-layer MoE draft + mHC + SWA 128；开源 **DeepSpec** 训练框架与 checkpoints。

## 相关页面

- [DeepSeek-V4](/entities/deepseek-v4.md) — 部署目标模型
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — decode 阶段带宽/算力瓶颈
- [Inference Capacity Trap](/concepts/inference-capacity-trap.md) — 高并发 batch 容量
- [Heterogeneous Inference](/concepts/heterogeneous-inference.md) — GPU/LPU 上 MTP 与 draft 模型
- [FlashDecoding++](/concepts/flashdecoding-plus-plus.md) — 正交：kernel 降每步 decode latency
- [Deterministic Execution](/concepts/deterministic-execution.md) — 对比：编译器调度 vs serving 层 speculative 加速
- [Multi-Branch Self-Drafting](/papers/multi-branch-self-drafting-llm-inference.md) — 训练无关多分支 in-model drafting（AAAI'25）



## 硬件侧：验证期中间 AI（2026-09-23）

算法层提高 τ / 缩短无效 verify 之外，[SPECTRA](/papers/spectra-speculative-decoding-tiled.md) 从加速器角度处理 verification 的中间算术强度：20-tile FPGA 上 tile 可重构最高 **2.09×**、系统映射再最高 **1.25×**。

## 异构器件分工：draft@FPGA（2026-09-28）

[HeteroReason](/papers/heteroreason-fpga-gpu-speculative-reasoning.md) 把 speculative **reasoning**（步级 draft–PRM–target）映射到 FPGA–GPU：回退最高 **+4.2%** 精度，系统延迟 **1.01×–1.42×**、能效 **1.25×–1.57×**。与 SPECTRA 的「验证期瓦片可重构」正交——一个拆器件，一个拆算术强度。


[SpecStream](/papers/specstream-resource-efficient-speculative-decoding.md)（西交大，SGLang@A800）把投机与 **CPU KV 卸荷** 合到同一关键路径：只卸荷 Target 已提交历史、分块流式 verification + 同 GPU Target-priority Draft（TPC）；相对卸荷基线吞吐均值 **1.41× / 1.32×**（Qwen3 / InternLM2.5），相对分卡并行投机每 GPU 吞吐均值 **+55.4%**。与 [HeteroReason](/papers/heteroreason-fpga-gpu-speculative-reasoning.md) 的异构草稿、[SPECTRA](/papers/spectra-speculative-decoding-tiled.md) 的瓦片 datapath 互补。

## 分层稀疏 KV 上的投机（2026-10-14）

[Adaptive DHiSparse](/papers/adaptive-dhisparse-speculative-hierarchical-kv.md) 把 DSpark / DFlash2 接到 HiSparse 式 host 卸荷稀疏 KV 上：验证期多个 query 共享缺失行取回，草稿 KV 用窗口环形缓冲，每会话只多 0.060 GiB 必需状态；同时让 GPU 驻留历史随负载伸缩。B300 上 GLM-5.3 100K/C128 每块 decode GPU **793 tok/s**（HiSparse **1.45×**，其中投机贡献 1.27×）；DeepSeek-V4.1-Flash 500K/C512 + DSpark 达常驻服务 **1.85×**。与 [SpecStream](/papers/specstream-resource-efficient-speculative-decoding.md) 一起说明：长上下文下投机的收益要和 KV 驻留预算一起算。

## 2026-12-01：把 DFlash 树验证接到商用静态图 NPU

[Tree Speculative Decoding on ATOM+](/papers/tree-speculative-decoding-static-graph-npu.md) 在 Rebellions ATOM+ 上用 DFlash 做草稿器，把修复行和树行塞进一次固定的 32 行调用。去掉块边界回放后，16 行线性路径从 59.3 升到 92.3 token/s；预登记的 120 道 GSM8K 上，树验证器相对最快线性基线在 Qwen3-4B / 8B 吞吐 +12.2% / +13.2%。编译查询形状本身就会改变浮点输出，4B 丢失的那一道可以用形状变化单独复现。

## 2026-12-02：端侧树形验证用草稿注意力少装前缀 KV

[Glimpse](/papers/glimpse-edge-speculative-decoding.md)（KU Leuven / vivo，HPCA 2027）观察到树形投机把带宽瓶颈挪到验证：每步仍要装入完整前缀 KV。它用草稿注意力分数做有损选块，再用周期性全注意力复验对齐 greedy 输出，并在端侧 NPU 上加 2.7% 面积的 ISU。周期级仿真相对 EAGLE-3，2K–64K 平均 TPOT 1.33–1.74×、能效 1.40–1.76×。

# Citations

[1] [raw/papers/DSpark_Confidence-Scheduled_Speculative_Decoding_2026.pdf](raw/papers/DSpark_Confidence-Scheduled_Speculative_Decoding_2026.pdf) — Cheng et al., DeepSeek-AI / PKU (2026)
[2] [arXiv:2609.28717](https://arxiv.org/pdf/2609.28717) — HeteroReason
[7] [arXiv:2609.33184](https://arxiv.org/pdf/2609.33184) — SpecStream
[8] [arXiv:2610.13708](https://arxiv.org/abs/2610.13708) — Adaptive DHiSparse
- [arXiv:2611.35587](https://arxiv.org/abs/2611.35587) — Tree Speculative Decoding on ATOM+
- [arXiv:2611.39994](https://arxiv.org/abs/2611.39994) — Glimpse
