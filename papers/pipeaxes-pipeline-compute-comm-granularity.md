---
type: Paper
title: "PipeAxes: 在流水线并行服务里拆开计算切片与激活传输粒度"
description: "浙江大学 — 实现于 vLLM v0.23.0；97 次回放、5016 请求，A800 / RTX 4090 / RTX 3090 实测；四阶段 MoE 上 SLO 合格率相对校准 Revisit-PP 为 23.3×、相对 Fixed-4096+Express 为 4.44×；混合 64K 下短请求 p95 TTFT 从原生 vLLM 的 129.8 s 到 512 ms"
tags:
- serving
- pipeline
- pcie
- inference
- prefill
- decode
- moe
- latency
- throughput
- kv-cache
- quantization
- batching
- llm
created: 2026-11-30
updated: 2026-11-30
timestamp: '2026-11-30T00:00:00Z'
paper_author: [Xiaoqiang Guo, Yifan Lin, Yang Liu, Jianan Zhang, Yingqi Peng, Jiamei Lv, Yi Gao, Wei Dong]
year: 2026
venue: preprint
arxiv: '2611.34615'
sources:
  - raw/papers/PipeAxes_Pipeline_Compute_Comm_Granularity_2026.pdf
  - raw/papers/pipeaxes-pipeline-compute-comm-granularity.md
---

# PipeAxes：宽 prefill 按层切片，激活用独立行组在链路上走

## 一句话结论
浙江大学提出 PipeAxes：在流水线并行（PP）服务里，让计算切片与激活传输使用不同粒度。宽 prefill batch 每次只跑若干层，decode 可以插在切片之间；边界激活用融合的 Triton Hadamard-INT4 编解码压缩，再按独立大小的行组经并行 TCP 套接字发送。实现于 vLLM v0.23.0（commit 0fc695fc）。在 A800、RTX 4090 与 RTX 3090 上共 **97** 组配对回放、覆盖 **5,016** 请求：四阶段 MoE 流水线上，SLO 合格率相对按 GPU 校准的 Revisit-PP 为 **23.3×**，相对 Fixed-4096+Express 为 **4.44×**；混合 64K 上下文负载里，短请求 p95 TTFT 从原生 vLLM 的 **129.8 s** 降到 **512 ms**。INT4 传输相对 BF16，MMLU 升高 **0.06** 个百分点，GSM8K 降低 **0.46** 个百分点。

## 动机
PCIe 服务器和异构 GPU 集群常用 PP 来服务长上下文，各 stage 本地保留 KV，只传边界激活。现有引擎用 token chunk 限制 prefill 对 decode 的阻塞，但同一 chunk 大小同时决定 GPU batch 宽、到下一次 decode 的间隔、以及跨 stage 传输体积。小 chunk 会反复加载权重：在 A800 上跑 Qwen3-30B-A3B 第一 stage 时，把 chunk 从 4096 降到 512 token，stage 计算时间增加 **133.6%**，降到 128 token 时增加 **591.7%**（173.9 ms 到 1,202.6 ms）。大 chunk 又会长时间占用 GPU 与链路，短请求等待可到一百多秒。

## 方案
Prefill 保持较宽 batch，按层切片执行，每层权重要在该 batch 上只加载一次，并在切片间隙插入 decode。KV 槽位映射在切片之间复用，decode 走独立 CUDA Graph，最后一个 prefill 切片结束即可采样首 token。融合 Triton 编解码把残差与隐状态做 Walsh–Hadamard 旋转后打成 INT4，小 batch 上耗时 **0.10 ms**，载荷降到原来的 **1/7.53**。调度器按延迟余量和链路容量估计选择 batch 宽、切片深度与行组大小；链路可用并行套接字、express 通道与按 ACK 限速。评估关闭 prefix caching，以计入全部 prefill 计算。

## 量化结果
数据中心测试床是两张 80 GB A800，PCIe Gen4，无 NVLink 或 P2P，Ubuntu 22.04、CUDA 12.8、PyTorch 2.11。跨节点测试床把两张 24 GB RTX 4090 的主机连到两张 24 GB RTX 3090 的主机，走 1 GbE；一层在 3090 上大约慢 **2.1×**。用 tc netem 把链路设到 100–1000 Mbps，RTT 30 ms、抖动 5 ms，相应测试里丢包 0.3%–0.5%。模型权重一律 BF16：Qwen3-8B 按 PP2 切成 20+16 层或按 PP4 切成 10/10/8/8；Qwen3-30B-A3B 在 A800 与混合 PP2×TP2 上每 stage 24 层，PP4 每 stage 12 层；Qwen3-32B 两 stage 各 32 层，并用 YaRN 服务到 64K。

对照都跑同一套 vLLM v0.23.0 V2。原生 vLLM V2 用 4096-token chunk、CUDA Graphs 与 NCCL over TCP。Revisit-PP 把预测分块与延迟调度从 SGLang 移植过来，并按每张 GPU 校准，在 128–4096 token 中选择 chunk；WAN 上与 PipeAxes 共用 H-INT4 优先传输。静态网格在 256/512/1024/4096 上加 H-INT4 与独立 express 套接字，WAN 扫描取每个到达率上最好的一次。Goodput 只计同时满足三条 SLO 的请求：短请求 TTFT **2 s**、长请求 TTFT **12 s**（多轮编码智能体两项都加倍），TPOT **100 ms**，每个请求的 p95 ITL **200 ms**。§7.1 未单独给出短请求的 token 阈值；64K YaRN 负载含 15 个短请求与 8 个 56K–63K 提示。

四阶段 MoE（WAN PP4，Qwen3-30B-A3B，32K，250 Mbps）：PipeAxes 达到 **16/21**、**0.28 req/s**，是 Fixed-4096+Express（4/21、0.06 req/s）的 **4.44×**，是校准 Revisit-PP（1/21、0.01 req/s）的 **23.3×**；p95 TTFT 为 **509 ms**，Revisit-PP 为 53,932 ms。

混合 64K（本地 PP2，两张 A800，Qwen3-32B YaRN）：PipeAxes 为 **15/23**，短请求 p95 TTFT **512 ms**、tail ITL **128.4 ms**、**14.6 tok/s**，保留 Fixed-4096 输出的 **93.6%**。Fixed-4096、Fixed-512 与原生 vLLM V2 的 23 条 SLO 均未达标，短请求 p95 TTFT 落在 **129.8–183.4 s**；摘要与结论把其中的 **129.8 s** 记在原生 vLLM 上。Revisit-PP 只达 1/23，p95 TTFT 为 264,134 ms。

十倍带宽摆动（WAN 4090→3090，Qwen3-8B）：PipeAxes **74/74** 达标，goodput **1.75 req/s**，是校准 Revisit-PP（46/74、0.94 req/s）的 **1.86×**，是预先知道带宽变化的 Oracle 静态（3/74、0.07 req/s）的 **24.6×**。

本地两张 RTX 4090、Qwen3-8B、6.45 req/s：PipeAxes 为 135/188、2.65 req/s、472.3 tok/s，短请求 p95 TTFT 2,323 ms；goodput 是原生 vLLM（14/188、0.29 req/s、495.6 tok/s）的 **9.19×**，是 Revisit-PP 的 **2.08×**，保留原生输出的 **95.3%**。本地两张 A800、32K MoE：9/9 达标，0.30 req/s，是 Revisit-PP 的 **9.61×**、Fixed-4096 的 **2.18×**，保留其输出的 **96.9%**。

质量在 Qwen3-8B 上测。H-INT4 相对 BF16：MMLU（14,042 题）从 75.02% 到 **75.08%**（+0.06 个百分点，98.1% 预测一致）；GSM8K（1,319 题）从 90.30% 到 **89.84%**（−0.46 个百分点，94.99% 一致）；WikiText-2 PPL 为 8.686 对 8.688；32K SCBench 为 16/24 对 15/24。

## 局限与解读
- 这是物理测试床上的回放实测，关闭了 prefix caching。
- 100 Mbps、3.73 req/s 时，宽 prefill batch 产生激活的速度可能超过链路；按 ACK 限速与把 batch 收窄到 256 token 以下这两条策略，还没有在 100 Mbps 以下合并使用。
- 两张 GPU 上，60K 提示的 prefill 已超过 14 s，高于 12 s 的长请求 TTFT 目标。原型覆盖 dense 与 MoE 的 Qwen3。

## 与 wiki 的关系
- [PipeSwift](/papers/pipeswift-pipeline-parallel-agentic-serving.md) — 同样把流水线并行用于智能体服务；PipeAxes 把计算切片与激活传输粒度拆开，并在 PCIe / WAN 上回放
- [SubGPU](/papers/subgpu-pipelining-intra-gpu-spatial.md) — 讨论卡内空间流水；PipeAxes 处理的是跨 GPU stage 的 prefill 切片与链路行组
- [Prefill-Decode Resource Divergence](/concepts/prefill-decode-divergence.md) — 记录宽 prefill 按层让路、让 decode 插入切片间隙
- [Disaggregated Inference](/concepts/disaggregated-inference.md) — 记录 PP 把 KV 留在各 stage 本地、只传送压缩激活这一条路径

# Citations
- [arXiv:2611.34615](https://arxiv.org/abs/2611.34615) — Guo、Lin、Liu、Zhang、Peng、Lv、Gao、Dong（浙江大学）
- [raw stub](/raw/papers/pipeaxes-pipeline-compute-comm-granularity.md)
- [PDF](/raw/papers/PipeAxes_Pipeline_Compute_Comm_Granularity_2026.pdf)
