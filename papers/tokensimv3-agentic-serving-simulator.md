---
type: Paper
title: "TokenSimV3: 面向智能体 LLM 服务与硬件–软件协同设计的全栈仿真"
description: "北京大学 — 多智能体、解耦服务的全栈离散事件仿真；生产 GB200/GB300 上 188,580 条多节点请求吞吐误差 7.1%–9.9%；B200 分层条件 TTFT p50 误差 0.20%–7.47%；相对 LLMServingSim 2.0 最高 57.3×，相对 ASTRA-sim 平坦 Ring 为 553×；并用于可编程 KV、P/D 与 AF 解耦、Groq LPX 与 HBF 探索"
tags:
- simulator
- serving
- serving-system
- agentic-ai
- kv-cache
- disaggregated-inference
- inference
- hbf
- groq
- nvidia
- llm
- architecture
- design-space-exploration
created: 2026-12-01
updated: 2026-12-01
timestamp: '2026-12-01T00:00:00Z'
paper_author: [Zhuohang Bian, Songhan Huang, Zhuoran Li, Feiyang Wu, Chengkai Sheng, Teng Ma, Yun Liang, Youwei Zhuo]
year: 2026
venue: preprint
arxiv: '2611.35704'
sources:
  - raw/papers/TokenSimV3_Agentic_Serving_Simulator_2026.pdf
  - raw/papers/tokensimv3-agentic-serving-simulator.md
---

# TokenSimV3：把智能体工作流、多层 KV 和新兴硬件放进同一套服务仿真

## 一句话结论
北京大学提出 TokenSimV3：面向多节点智能体与解耦 LLM 服务的全栈离散事件仿真器，覆盖异构注意力和 L1 GPU 内存 / L2 主机 DRAM / L3 共享集群存储的三层 KV。对照生产 GB200/GB300、32×H20、多节点云织物和 256 芯片 Groq LP30。**188,580** 条多节点请求上，32–256 条 GB200 道以及 384 条 GB300 道的吞吐误差为 **7.1%–9.9%**（七配置 MAPE 13.1%）。按上下文分箱（到 1M token）和智能体队列分层后，条件 TTFT p50 在 B200 上误差 **0.20%–7.47%**，B300 为 **2.77%–11.44%**。在 4×H100、Llama-3.1-70B 上相对 LLMServingSim 2.0 为 **7.9×–57.3×**；集体通信相对 ASTRA-sim 平坦 Ring 为 **553×**。代码公开于 https://github.com/pku-lemonade/TokenSim。

## 动机
生产服务已经变成有工具暂停和父子同步的多轮智能体工作流，上下文可到百万 token，并跨多层 KV 迁移。现有仿真器多假设单池内存和相互独立的请求：对 DeepSeek-V4-Pro、1M 上下文，按全历史统一分页会把每请求 KV 估成 **49.24 GiB**，而按层分组为 **12.33 GiB**（8K chunk 时高估 **3.99×–6.64×**），80 GiB 池上可并发请求也会从 6 被压成 1。粗静态表在节点数增加时集体通信误差达 23.8%–27.2%；包级网络仿真和周期级硬件仿真速度跟不上集群扫描。

## 方案
输入包括模型与精度、集群拓扑、智能体工作流和缓存/解耦策略。运行时把多智能体依赖与按层分组的内存预算耦合，并提供可编程的 L1–L3 KV 状态机（L3 可以是 DRAM、CXL 或 HBF/NVMe）。时延引擎把稀疏本地测量（默认 25% 采样预算）和物理缩放律合在一起，用来外推百万 token 上下文和多节点集合通信。解耦执行覆盖 Prefill–Decode 与 Attention–FFN（AF）；新兴硬件通过声明式计算、内存和存储插件接入，文中示范 Groq LP30 与 HBF。对照平台还包括单节点 8×B200 / 8×B300，以及 16×B200 的 AF 集群。

## 量化结果
单节点 8×B200 / 8×B300 上，TokenSimV3 对硬件的输出吞吐为 **3,302 vs 3,599 tok/s**（误差 8.26%）和 **5,408 vs 6,360 tok/s**（14.97%），TTFT p90 为 16.98 vs 16.21 s（4.78%）和 20.52 vs 18.92 s（8.49%）。同设置下 AISimulate 把吞吐低估 97.6%–98.6%（88.0 / 87.1 tok/s），并把 TTFT p90 与 ITL p90 高估 23×–85×。多节点 P/D 在 16×GB200（8P:8D）上硬件吞吐近似线性扩到 256 道，384 道出现饱和；换到 24×GB300（8P:16D）后扩展恢复到 512 道，仿真复现了这段线性区与拐点。32×H20、PP8×TP4 上对 Qwen3-235B-A22B-FP8，用单个 128K 锚点外推 256K / 512K / 1M 的 TTFT（32.68 / 114.33 / 420.91 s），MAPE 为 **0.40%**；操作符引擎在 1M prefill 上同样给出 0.40% 误差。25% 采样预算下，12 个 B200/B300 操作符层的平均中位误差为 **14.87%**，每查询 38.6 µs，相对 Vidur 随机森林快 **200×**。

可编程 KV（8×B200）上，相对被动 LRU（APC）最高把吞吐提高 **41.1%**（8.91 vs 6.31 tok/s）。在错误的缓存边界打开写旁路会形成性能悬崖，吞吐从 41.07 降到 31.99 tok/s（−22.1%）。AF 解耦在 Qwen3-30B-A3B、8×B200（6A:2F）上，乱序就绪优先把流水线从 43.09 ms 降到 14.50 ms，智能体吞吐 +35.3%；12×B200 在 TP 抖动和 1% 织物重试下，合格 goodput 恢复 **27.1×**（8,596 tok/s）。256 芯片 Groq LP30 跑 Gemma-4-31B：未校准误差 5.20% 与 9.46%，校准后 100K 上下文留出误差 **4.66%**；AIConfigurator 在此高估 53.3%–62.1%。HBF 探索（8×B200）中，相对 NVMe SSD-24，HBF 把智能体吞吐提高到 **3.05×–3.69×**（219.0–265.3 vs 71.9 tok/s）；读优先与写限速等 I/O 调度把 HBF-1 的 JCT p50 从 230.6 s 降到 **107.0 s**（降低 **53.6%**），写入量从 15.93 TB 降到 1.87 TB，吞吐损失不到 1%。这些 HBF / 策略数字来自仿真探索。

# Related

- [Disaggregated Inference](/concepts/disaggregated-inference.md)
- [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)
- [SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md)
- [ProtoBridge](/papers/protobridge-superpod-interconnect-sim.md)
- [HBF-EventLab](/papers/hbf-eventlab-ocp-hbf-simulator.md)
- [Mayfly](/papers/mayfly-lifecycle-aware-hbf-rsi.md)
- [ScaleWire](/papers/scalewire-scale-up-ethernet-simulation.md)
- [PipeSwift](/papers/pipeswift-pipeline-parallel-agentic-serving.md)

# Citations

[1] [raw/papers/TokenSimV3_Agentic_Serving_Simulator_2026.pdf](raw/papers/TokenSimV3_Agentic_Serving_Simulator_2026.pdf) — Bian, Huang, Li, Wu, Sheng, Ma, Liang, Zhuo, arXiv:2611.35704 (2026)
[2] [arXiv:2611.35704](https://arxiv.org/abs/2611.35704)
