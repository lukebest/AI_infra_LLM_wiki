---
type: Raw Source
title: "Glimpse: Exploiting Draft Attention for Bandwidth-Efficient Verification in Mobile Edge Speculative Decoding"
source_url: https://arxiv.org/abs/2611.39994
pdf: Glimpse_Edge_Speculative_Decoding_2026.pdf
retrieved: 2026-12-02
ingested: 2026-12-02
org: KU Leuven MICAS / vivo
venue: HPCA 2027
---

# Abstract (verbatim gist, arXiv:2611.39994)

Large language models (LLMs) deployed on edge devices face a severe memory-bandwidth bottleneck during autoregressive decoding, which is further exacerbated by the ever-growing KV cache of emerging agentic workloads. Tree-based speculative decoding (SD) only shifts this bottleneck to verification, where the full prefix KV cache must be reloaded at every step. We observe that most prefix tokens contribute negligibly to verification yet cost the same to load, while the draft model's attention scores offer a free importance proxy for selective KV loading. Building on this insight, we present Glimpse, an algorithm-hardware co-design that turns draft attention into verification bandwidth savings for mobile edge speculative decoding. At the algorithm level, Glimpse introduces a two-pass verification scheme. A lossy pass loads only the top-ranked prefix chunks guided by accumulated draft scores, while a periodic lossless pass merges the lossy-accepted chain with a reduced draft tree into one full-attention re-verification, restoring the target model's greedy output and amortizing its bandwidth cost over many accepted tokens. At the hardware level, Glimpse extends a conventional edge NPU with a lightweight Importance Selection Unit that performs on-chip score accumulation and top-K chunk selection at negligible overhead. Evaluated on six target LLMs and three benchmarks against the state-of-the-art (SotA) EAGLE-3, Glimpse delivers 1.33–1.74× speedup and 1.40–1.76× energy efficiency across 2K–64K contexts, with only 2.7% area overhead over the baseline edge NPU.

# Excerpts / key facts

- Authors: Chao Fang、Robin Geens、Xiaoling Yi、Arne Symons、Marian Verhelst（KU Leuven ESAT-MICAS）；Xiaodong Liu、Yuqi Jiang（vivo）。arXiv:2611.39994，标注 To appear in HPCA 2027。
- 算法评测在单卡 H100、BF16、greedy；系统级用周期精确 NPU 仿真，并在 RTX 3090 上校准，相对预测误差在 Jetson Thor 与 H200 上处于 8% 以内。默认片外带宽按四通道 LPDDR5 的 51.2 GB/s、效率因子 0.7。
- 六模型 1.7B–14B，基准 GSM8K / MATH500 / MBPP。Glimpse-lossless 与自回归在数值噪声内对齐；相对 EAGLE-3，平均 TPOT 从 2K 的 1.33× 到 64K 的 1.74×，Qwen3-8B@64K 最高 2.03×；能效 1.40–1.76×。τbw 约高 2×。Cr=8，每步有损通道只载入 1/8 前缀 KV。
- TSMC 16 nm FinFET、500 MHz 综合：NPU 6.70 mm² / 1.49 W，ISU 0.18 mm² / 30.6 mW，面积 +2.7%、功耗 +2.0%。相对无 ISU 的同一算法，Qwen3-8B 在 64K 上 TPOT 降 21%、EPOT 降 26%。
