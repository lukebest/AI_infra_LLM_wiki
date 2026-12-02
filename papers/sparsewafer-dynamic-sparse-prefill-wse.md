---
type: Paper
title: "SparseWafer: 在晶圆级加速器上做动态稀疏 Prefill"
description: "康涅狄格大学 — 针对静态路由、流控组播的 WSE-3，用单位循环放置与按头起始偏移消除共享 KV 流上的反压停顿；Cerebras SDK 模拟器及校准模型上，XAttention mask 下相对条带稀疏放置 1.31–1.49×，稀疏相对稠密从 1.13–1.35× 提到 1.47–1.90×；RULER 最多低 1.8 分"
tags:
- wse
- cerebras
- prefill
- sparse
- attention
- inference
- noc
- network-on-wafer
- architecture
- llm
- simulator
- moe
created: 2026-12-02
updated: 2026-12-02
timestamp: '2026-12-02T00:00:00Z'
paper_author: [Jianchang Su, Yifan Zhang, Wei Zhang]
year: 2026
venue: preprint
arxiv: '2611.39931'
sources:
  - raw/papers/SparseWafer_Dynamic_Sparse_Prefill_WSE_2026.pdf
  - raw/papers/sparsewafer-dynamic-sparse-prefill-wse.md
---

# SparseWafer：让稀疏 Prefill 在晶圆组播上把省下的计算变成时间

## 一句话结论
康涅狄格大学提出 SparseWafer：在 Cerebras WSE-3 这类静态路由、流控组播的晶圆网上，动态块稀疏注意力的收益会被共享 KV 流上的反压吞掉。它把同一选择单元的查询行循环铺到一条流的各个 PE 上，并给每个查询头一个只依赖张量形状的起始偏移。实现于 Cerebras SDK 2.10.1，评测在 WSE-3 模拟器及校准模型上（含选择与数据搬移）。XAttention mask 下，在各模型最长上下文上相对常规条带放置的稀疏 prefill 为 **1.31–1.49×**，从而使稀疏相对稠密从 **1.13–1.35×** 提到 **1.47–1.90×**。这些 mask 在 RULER 上最多低 **1.8** 分；RULER 提示更密的 mask 下，128K 时相对稠密仍为 **1.28–1.54×**。注意力时间落在理想零开销均衡器的 **5–10%** 以内。时钟未公布，结果以周期和倍率给出。

## 动机
长提示的 prefill 里，注意力随上下文平方增长：Llama-3.1-8B 一层在 128K 上要评估 **2.7×10¹¹** 对 query-key。动态稀疏注意力先估计哪些 key 块带走大部分 softmax 概率，再只算这些块。XAttention 的 mask 在 128K 上只选 **11–26%** 的因果块，但条带放置下稀疏注意力阶段仍要花稠密注意力时间的 **53–85%**，端到端只到 **1.02–1.35×**。原因是组播反压：路由只有在每个目的地都有空接收缓冲时才前进，共享同一 KV 流的 PE 若在流上的工作落点不同，就会互相卡住。只按总工作量做 LPT 均衡，共享流上的停顿反而比条带放置长 **1.8–2.3×**，整体比单位循环放置慢 **1.29–1.32×**。

## 方案
单位循环放置让同一选择单元的各行均匀落在一组消费者上，使组内每个 PE 在每一块上的工作相同；作者用 max-plus 模型证明，任意缓冲深度下该组可以跑得和单个 PE 一样快。按头的起始偏移把这种均衡扩到共享同一列 KV 流的多条组播路由，规划只看张量形状，在提示到达前固定。运行时只有块位图随提示变化。离线规划器还选择交错度数、头维拆分 F（4 或 8），并在盈亏平衡长度以下改走稠密注意力。MoE 上按校准窗口的负载放置冗余专家。选择阶段跑在注意力 PE 上；融合打分把 XAttention 的盈亏平衡长度缩短 **8–14%**。

## 量化结果
实现约 17,000 行 CSL。128K 一层占满晶圆、放不进模拟器，因此用在模拟器上测得的每行/每块与链路代价校准解析模型，再乘注意力相位校准因子 **1.08–1.125**（报告低端，两端倍率差最多 0.03）。持出模拟上各组件平均误差 **1.2–4.9%**，单次最大 **10.9%**；8K 整层注意力预测误差在 **1.3%** 以内。模型为 Llama-3.1-8B、Qwen3-14B（32K 以上 YaRN×4）和 Qwen3-30B-A3B（最多 256K）。Mask 在 RTX A6000 或 CPU 上捕获，全部时间来自模拟器或模型。

128K 时 SparseWafer 的注意力阶段只需稠密时间的 **27–48%**（条带放置为 53–85%）。Llama-3.1-8B 密度 11%，相对稠密 **1.85×**；Qwen3-14B 密度 26%，为 **1.47×**。另三条 WikiText-2 提示上这些倍率最多变 **1.4%**。带实测、持出的专家负载时，Qwen3-30B-A3B 相对稠密在 128K / 256K 为 **1.41× / 1.90×**（相对均值负载假设下调 7–10%）。相对稠密的盈亏平衡上下文缩短为条带放置的 **1.4–2.7×** 分之一。即便对照峰值乘加率的稠密核，不含专家路由时仍为 **1.24–1.78×**。RULER 上 XAttention stride 8 任一长度最多低 **1.8** 分，128K 最多低 **0.6** 分；RULER 更密 mask 下 128K 相对稠密为 **1.54×**（Llama-3.1-8B）和 **1.28×**（Qwen3-14B），相对条带放置为 **1.39×** 和 **1.27×**。

# Related

- [WaferLLM System](/concepts/waferllm-system.md)
- [Network-on-Wafer](/concepts/network-on-wafer.md)
- [WaferLLM](/papers/waferllm-wafer-scale-llm-inference.md)
- [WaferTetris](/papers/wafertetris-freeform-wafer-mapping.md)
- [MeshRT](/papers/meshrt-wafer-scale-runtime.md)
- [MOCAP](/papers/mocap-wafer-scale-chunked-pipelining.md)
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md)
- [Cerebras WSE](/entities/cerebras-wse.md)

# Citations

[1] [raw/papers/SparseWafer_Dynamic_Sparse_Prefill_WSE_2026.pdf](raw/papers/SparseWafer_Dynamic_Sparse_Prefill_WSE_2026.pdf) — Su, Zhang, Zhang, arXiv:2611.39931 (2026)
[2] [arXiv:2611.39931](https://arxiv.org/abs/2611.39931)
