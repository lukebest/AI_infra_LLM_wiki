---
type: Raw Source
title: "SparseWafer: Fast Dynamic Sparse Prefill on a Wafer-Scale Accelerator"
source_url: https://arxiv.org/abs/2611.39931
pdf: SparseWafer_Dynamic_Sparse_Prefill_WSE_2026.pdf
retrieved: 2026-12-02
ingested: 2026-12-02
org: University of Connecticut
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.39931)

Dynamic block-sparse attention skips most of the attention work of a long prompt. On accelerators whose multicast is statically routed and flow-controlled, such as wafer-scale engines, the pruning gains far less than the skipped work suggests: with the conventional placement, sparse attention that skips most of the blocks still takes most of the dense attention time. The cause is multicast backpressure: a route advances only when every destination has a free buffer, so processing elements (PEs) that receive the same key-value stream stall each other when their work falls at different points of it. We present SparseWafer, which reduces this stall by placing query rows. The rows that share one selection decision select the same key blocks, so spreading them cyclically over the PEs of a stream gives every PE the same work on every block, and we prove that such PEs run as fast as one PE alone, for any buffer depth. A per-head start offset, which starts each query head at a different set of PEs, extends this balance across the multicast routes that share one key-value stream; it depends only on tensor shapes and is fixed before run time. We evaluate SparseWafer on the Cerebras SDK's WSE-3 simulator and a model calibrated on it, with selection and data movement included. With the masks of a published selection method (XAttention), SparseWafer is 1.31–1.49× faster than sparse prefill with the conventional placement at each model's longest context. This raises the speedup of sparse prefill over dense prefill from 1.13–1.35× to 1.47–1.90×. With these masks, sparse prefill loses at most 1.8 points of accuracy on the RULER long-context benchmark, and on the denser masks of RULER prompts SparseWafer is still 1.28–1.54× faster than dense prefill at 128K. It is also faster than mask-aware load balancers and within 5–10% in attention time of an idealized, zero-cost one: on such networks, the shape of the computation decides almost all of where each row belongs.

# Excerpts / key facts

- Authors: Jianchang Su、Yifan Zhang、Wei Zhang。University of Connecticut。arXiv:2611.39931，cs.AR，v1 2026-12-01，preprint。
- 实现于 Cerebras SDK 2.10.1，约 17,000 行 CSL；评测在 WSE-3 模拟器上，128K 层用在模拟器上校准的解析模型估计（校准因子 1.08–1.125，报告低端）。持出模拟上各组件平均误差 1.2–4.9%，单次最大 10.9%。WSE-3 时钟未公布，结果以周期和倍率给出。
- 模型：Llama-3.1-8B、Qwen3-14B、Qwen3-30B-A3B。默认 XAttention mask；最长上下文上相对条带稀疏放置 1.31–1.49×，稀疏相对稠密从 1.13–1.35× 提到 1.47–1.90×。带实测专家负载时，Qwen3-30B-A3B 相对稠密在 128K / 256K 为 1.41× / 1.90×。
- XAttention stride 8 在 RULER 上任一长度最多低 1.8 分；RULER 更密 mask 下 128K 相对稠密 1.54×（Llama-3.1-8B）和 1.28×（Qwen3-14B）。
