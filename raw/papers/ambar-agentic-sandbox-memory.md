---
type: Raw Source
title: "Ambar: Memory Management for Agentic AI Sandboxes at Scale"
source_url: https://arxiv.org/abs/2611.35212
pdf: Ambar_Agentic_Sandbox_Memory_2026.pdf
retrieved: 2026-12-02
ingested: 2026-12-02
org: The University of Texas at Austin / Meta
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.35212)

Agentic AI creates growing demand for datacenter CPUs to execute tools inside sandboxes, e.g., VMs or containers. Our characterization of open-source agentic AI benchmarks and our sandbox workloads shows that memory capacity prevents servers from fully utilizing these CPUs. The cause is a mismatch between CPU and memory demand: sandboxes execute tools in short bursts, then wait for LLM responses or user input while their memory remains stranded. Servers can use these idle periods to colocate more agents and improve datacenter efficiency, but server memory capacity limits the number of agents each can support. To increase effective memory capacity, idle sandboxes can be compressed or moved to slower memory tiers, such as CXL memory or SSDs. However, these operations and subsequent memory restoration consume CPU cycles and delay tool execution. Hence, memory management must increase effective memory capacity while preserving CPU cycles for new agents and avoiding delays when idle agents resume execution. Guided by our insights, we propose Ambar, an agent-aware memory manager that jointly manages memory tiering and compression to support more concurrent agents per server while limiting execution overhead. Under memory pressure, Ambar decides which sandboxes to move to a slower memory tier, compress, or both. To do that, it predicts each sandbox's idle time and weighs the local memory it frees against the time needed to reclaim and restore its memory before tool execution resumes. To make reclamation practical even during short idle periods, Ambar introduces three optimizations. It combines (i) efficient snapshotting with (ii) hot-page tracking to reduce state-preservation work and eagerly restore only the memory that the next tool needs. To reduce the CPU overhead of these operations, (iii) Ambar offloads data movement and compression to hardware accelerators. Compared to conventional agentic sandbox frameworks, Ambar increases the number of agents per server by 5.9× and CPU utilization by 5.0×, while limiting agent P50 and P99 latency increases by up to 5.6% and 6.3%, respectively.

# Excerpts / key facts

- Authors: Yigit Kemal Can（UT Austin）；Pratyush Patel、Neha Gholkar、Hasan Maruf、Apostolos Kokolis（Meta）；Jovan Stojkovic（UT Austin and Meta）。arXiv:2611.35212，v1 约 2026-11-30，preprint。
- 评测机：96 核 AMD Turin、128 GB 本地 DRAM（DDR5 3200）、128 GB CXL（DDR4 2400）、2.7 TB NVMe。LLM 用 8×A100-80GB 上的 vLLM 跑 Qwen3-235B-A22B-Instruct，评测阶段按轨迹回放回复与推理时延；沙箱的 CPU 与内存行为来自实机。IAA 压缩在 Turin 上按 Intel Xeon Gold 6550C 的 IAA 剖析比率与时延模拟。
- 到达过程取自 Azure GitHub Copilot 轨迹，共 965 个智能体，实验 2 小时，每代理预留 800 MB。Baseline 只收 163 个；Ambar 两个负载都收到 965 个，相对 Baseline 为 5.9×。SWE-agent 上相对 Ambar-unaware 多 14%，相对最强单机制 Compress IAA 多 22%。
- 任务时间：相对 Baseline，P50 在 SWE-agent / DABStep 增加 5.5% / 3.3%；P99 在 SWE-agent 增加 6.3%，DABStep 不增加。有用 CPU：SWE-agent 22.8%（相对 Baseline 4.7% 为 4.9×），DABStep 3.3%（相对 0.5% 为 6.6×）。摘要把并发与利用率写作 5.9× 与 5.0×，时延增加上限写作 5.6% / 6.3%。
