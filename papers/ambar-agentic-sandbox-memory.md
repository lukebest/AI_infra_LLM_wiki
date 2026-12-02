---
type: Paper
title: "Ambar: 大规模智能体沙箱的分级内存管理"
description: "UT Austin / Meta — 按空闲原因把沙箱在本机 DRAM、CXL 与 SSD 之间分层并压缩；96 核 Turin 整机实测（LLM 轨迹回放，IAA 按 Intel 剖析模拟）；相对常规预留，并发 5.9×（965 vs 163），SWE-agent / DABStep 有用 CPU 为 4.9× / 6.6×，P50 任务时间 +5.5% / +3.3%"
tags:
- agentic-ai
- sandbox
- cxl
- memory
- storage
- ssd
- cpu
- meta
- workload-characterization
- serving
- inference
- llm
created: 2026-12-02
updated: 2026-12-02
timestamp: '2026-12-02T00:00:00Z'
paper_author: [Yigit Kemal Can, Pratyush Patel, Neha Gholkar, Hasan Maruf, Apostolos Kokolis, Jovan Stojkovic]
year: 2026
venue: preprint
arxiv: '2611.35212'
sources:
  - raw/papers/Ambar_Agentic_Sandbox_Memory_2026.pdf
  - raw/papers/ambar-agentic-sandbox-memory.md
---

# Ambar：按智能体在等什么，来决定沙箱内存放哪一层

## 一句话结论
UT Austin 与 Meta 提出 Ambar：面向工具交错的智能体沙箱，在内存压力下共同决定把哪个沙箱压缩、迁到 CXL 或 SSD，并按预测的空闲时间赶在下一工具前恢复热页。评测在 96 核 AMD Turin、128 GB 本机 DRAM、128 GB CXL 与 2.7 TB NVMe 上完成；工具在 Docker 或 Cloud Hypervisor microVM 里实跑，LLM 用 8×A100-80GB 上 vLLM 服务的 Qwen3-235B-A22B-Instruct 轨迹回放。相对整段生命周期预留本机内存的 Baseline（163 个智能体），Ambar 在 SWE-agent 与 DABStep 上都收到 **965** 个，为 **5.9×**。有用 CPU 利用率在 SWE-agent 从 4.7% 到 **22.8%**（**4.9×**），在 DABStep 从 0.5% 到 **3.3%**（**6.6×**）。P50 任务时间增加 **5.5% / 3.3%**，P99 在 SWE-agent 增加 **6.3%**，在 DABStep 不增加。摘要把利用率写作 **5.0×**，时延增加上限写作 **5.6% / 6.3%**。

## 动机
智能体工具在 CPU 沙箱里短促执行，随后等待模型回复或用户输入，内存却一直占着。作者在开源基准和八类内部沙箱负载里看到：典型一分钟内，中位沙箱只用掉 CPU 配额的 **0.9–4.6%**，内存配额用掉 **32–108%**。最密的主机上，沙箱申请了 **93%** 和 **96%** 的主机内存，CPU 申请为 41% 和 48%，实际只用 **5.6%** 和 **9.1%**。把空闲沙箱压缩或迁到 CXL / SSD 可以提高密度，但回收与恢复会占 CPU，并拖慢下一次工具。

## 方案
Ambar 预测每个沙箱的空闲时长，比较能腾出的本机内存与在下一次工具前完成回收、恢复所需的时间，再决定压缩、下沉或两者一起做。等用户的沙箱走到 SSD，等 LLM 的沙箱留在更快层。三个优化是：高效快照、热页跟踪并只抢先恢复下一工具需要的页、以及把搬移和压缩卸到硬件加速器。对照包括：Baseline；1.2×/1.5×/2× 超订；单一机制的 Offload disk / Offload CXL / Compress zstd-1 / Compress IAA；Linux 的 TMO+TPP（TMO 式主动回收、TPP 降级到 CXL、zswap 挡在 SSD 交换前）；以及拥有全部机制、但只按空闲时长放置、到点才恢复的 Ambar-unaware。

## 量化结果
到达间隔与用户空闲取自 Azure GitHub Copilot 轨迹，共 965 个智能体，实验 2 小时，每代理预留 800 MB。Turin 没有片上压缩，IAA 按 Intel Xeon Gold 6550C 上测得的压缩比与时延模拟，并计入 6 个 IAA（每加速器 8 引擎）的排队与提交周期。Oversub. 2× 在 SWE-agent 最多收到 327 个，在 DABStep 会 OOM。TMO+TPP 与 Ambar-unaware 在 SWE-agent 收到 703 和 844 个；Ambar 相对 Ambar-unaware 多 **14%**，相对最强单机制 Compress IAA 多 **22%**。单机制把恢复放在下一工具的关键路径上：Offload disk 使 P50 在 SWE-agent / DABStep 增加 **95% / 41%**，压缩增加 **18–43%**，TMO+TPP 增加 **24% / 18%**，Ambar-unaware 增加 **16% / 13%**。SWE-agent 上回收与恢复的中位时延为 **0.17 s** 和 **0.19 s**。预测器精度降到 50% 时，任务时间与准入数仍落在精确预测的 **1%** 以内，但 SWE-agent 上内存操作次数增加 **81.0%**。

# Related

- [CXL Tiered Memory](/concepts/cxl-tiered-memory.md)
- [DSec Sandbox Platform](/concepts/dsec-sandbox.md)
- [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)
- [SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md)
- [Understanding KV Residency in Agentic LLM Workloads](/papers/agentic-kv-residency-m365-production.md)
- [TokenSimV3](/papers/tokensimv3-agentic-serving-simulator.md)

# Citations

[1] [raw/papers/Ambar_Agentic_Sandbox_Memory_2026.pdf](raw/papers/Ambar_Agentic_Sandbox_Memory_2026.pdf) — Can, Patel, Gholkar, Maruf, Kokolis, Stojkovic, arXiv:2611.35212 (2026)
[2] [arXiv:2611.35212](https://arxiv.org/abs/2611.35212)
