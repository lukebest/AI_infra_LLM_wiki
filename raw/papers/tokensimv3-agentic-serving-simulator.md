---
type: Raw Source
title: "TokenSimV3: Full-Stack Simulation for Agentic LLM Serving and Hardware-Software Co-Design"
source_url: https://arxiv.org/abs/2611.35704
pdf: TokenSimV3_Agentic_Serving_Simulator_2026.pdf
retrieved: 2026-12-01
ingested: 2026-12-01
org: Peking University / Beijing Tongming Lake Information Technology Application Innovation Center
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.35704)

Evaluating large language model (LLM) serving policies and emerging hardware architectures directly on physical multi-node clusters is slow and prohibitively expensive. Simulation provides a fast alternative, yet existing simulators largely target single-node execution with flat memory and independent requests, offering little help in real deployments governed by distributed communication, multi-tier KV Cache management, and stateful agentic workflows. We present TokenSimV3, a fast, extensible full-stack simulator for multi-node agentic and disaggregated LLM serving. First, TokenSimV3 reproduces the distributed agent serving environment across heterogeneous attention models and a three-tier KV Cache hierarchy spanning GPU memory, host DRAM, and shared cluster storage. Second, to avoid exhaustive profiling, TokenSimV3 unifies sparse local measurements with physical scaling laws to extrapolate across million-token contexts and multi-node collectives. Validated on production GB200/GB300 clusters, TokenSimV3 predicts multi-node agent throughput within 7.1%–9.9% error and single-node time-to-first-token within 0.20%–7.47% error up to 1M context, while running up to 57× faster than existing serving simulators and 553× faster than packet-level network simulators. We further use TokenSimV3 to uncover system design insights across programmable KV Cache policies, Prefill-Decode and Attention-FFN disaggregation, Groq LPX accelerators, and High-Bandwidth Flash (HBF) storage. TokenSimV3 is publicly available at https://github.com/pku-lemonade/TokenSim.

# Excerpts / key facts

- Authors: Zhuohang Bian、Songhan Huang、Zhuoran Li、Feiyang Wu、Chengkai Sheng、Teng Ma、Yun Liang、Youwei Zhuo。北京大学、北京通明湖信息技术应用创新中心；Teng Ma 为独立研究者。arXiv:2611.35704，cs.DC，v1 2026-11-26，preprint。
- 多层验证：生产 GB200/GB300、32×H20、多节点云织物、256 芯片 Groq LP30。188,580 条多节点请求，32–256 GB200 道与 384 GB300 道吞吐误差 7.1%–9.9%（七配置 MAPE 13.1%）。
- 分层条件 TTFT p50：B200 为 0.20%–7.47%，B300 为 2.77%–11.44%（分箱到 1M，并按智能体队列分层）。摘要把 B200 这段写成 “single-node TTFT up to 1M”。32×H20 上 Qwen3-235B 用 128K 锚点外推 256K/512K/1M TTFT（32.68/114.33/420.91 s），MAPE 0.40%。
- 4×H100 Llama-3.1-70B 上相对 LLMServingSim 2.0 为 7.9×–57.3×；集体通信相对 ASTRA-sim 平坦 Ring 为 553×。
- 单节点 8×B200/B300 吞吐 3,302 vs 3,599 tok/s（8.26%）与 5,408 vs 6,360（14.97%）。HBF 探索：相对 SSD-24 吞吐 3.05×–3.69×；I/O 调度把 HBF-1 JCT p50 从 230.6 s 降到 107.0 s（−53.6%）。
