---
type: Raw Source
title: "PipeAxes: Decoupling Compute and Communication Granularities for Pipeline-Parallel LLM Serving"
source_url: https://arxiv.org/abs/2611.34615
pdf: PipeAxes_Pipeline_Compute_Comm_Granularity_2026.pdf
retrieved: 2026-11-30
ingested: 2026-11-30
org: Zhejiang University
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.34615)

Pipeline parallelism can serve long-context language models on PCIe servers and across heterogeneous GPU clusters. Existing engines split prefill into token chunks to limit decode stalls. The chunk size also sets the GPU batch width and the size of activation transfers between stages. PIPEAXES runs wide prefill batches a few layers at a time so decodes can run between slices. A fused Triton Hadamard-INT4 codec compresses activations, which travel in independently sized row groups over parallel TCP sockets. The scheduler uses latency slack to choose batch width, slice depth, and row-group size. We evaluated PIPEAXES in 97 replays covering 5,016 requests on A800, RTX 4090, and RTX 3090 GPUs. All 74 requests met their latency targets during a tenfold bandwidth swing. In a four-stage mixture-of-experts pipeline, PIPEAXES served requests within their latency targets at 23.3× the rate of calibrated Revisit-PP and 4.44× the rate of Fixed-4096 with Express. In a mixed 64K-context workload, p95 time to first token for short requests fell from 129.8 s with native vLLM to 512 ms. With INT4 transport, MMLU accuracy rose by 0.06 percentage points and GSM8K accuracy fell by 0.46 percentage points relative to BF16.

# Excerpts / key facts

- Authors: Xiaoqiang Guo、Yifan Lin、Yang Liu、Jianan Zhang、Yingqi Peng、Jiamei Lv、Yi Gao、Wei Dong。浙江大学。arXiv:2611.34615，cs.DC，v1 2026-11-25，preprint。
- 实现于 vLLM v0.23.0（commit 0fc695fc）；改引擎/worker 2,334 行，另加 1,789 行 Python/Triton。评估关闭 prefix caching。权重 BF16。
- 平台：两张 80 GB A800，PCIe Gen4，无 NVLink/P2P；以及 2×24 GB RTX 4090 主机连 2×24 GB RTX 3090 主机（1 GbE，tc netem 100–1000 Mbps，RTT 30 ms）。模型为 Qwen3-8B / 30B-A3B / 32B（后者 YaRN 到 64K）。
- 97 组配对回放、5,016 请求。SLO：短请求 TTFT 2 s、长请求 12 s（多轮编码智能体加倍），TPOT 100 ms，每请求 p95 ITL 200 ms。Revisit-PP 从 SGLang 移植并按 GPU 校准。
- 四阶段 MoE（WAN PP4，Qwen3-30B-A3B，32K，250 Mbps）：16/21 达标，0.28 req/s，相对校准 Revisit-PP 为 23.3×，相对 Fixed-4096+Express 为 4.44×。
- 混合 64K（2×A800，Qwen3-32B YaRN）：短请求 p95 TTFT 512 ms；Fixed-4096 / Fixed-512 / native vLLM V2 的短请求 p95 TTFT 为 129.8–183.4 s，摘要把 129.8 s 记在 native vLLM 上。
- 十倍带宽摆动：74/74 达标。H-INT4 相对 BF16：MMLU +0.06 个百分点、GSM8K −0.46 个百分点（Qwen3-8B）。
