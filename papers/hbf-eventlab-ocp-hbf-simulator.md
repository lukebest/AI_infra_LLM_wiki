---
type: Paper
title: "HBF-EventLab: 用事务级离散事件仿真研究高带宽闪存的主机–设备协同"
description: "上海交大 / 华中科大 / 中国地质大学 — OCP HBF v0.7.0 事务级离散事件仿真，时序参数尚未对照硬件校准；与 RTX 5070 上 Qwen3-0.6B F16 真实执行拼接，TTFT 从零等待基线 6.392 ms 到覆盖 28 层 FFN 的 20.166 ms"
tags:
- hbf
- flash
- ssd
- simulator
- inference
- kv-cache
- memory
- gpu
- architecture
- llm
created: 2026-11-30
updated: 2026-11-30
timestamp: '2026-11-30T00:00:00Z'
paper_author: [Ziqing Mei, Yiwei Huang, Zhiyi Zeng, Yuhao Xiao, Pu Pang, Quan Chen, Deze Zeng, Minyi Guo]
year: 2026
venue: preprint
arxiv: '2611.19861'
sources:
  - raw/papers/HBF-EventLab_OCP_HBF_Simulator_2026.pdf
  - raw/papers/hbf-eventlab-ocp-hbf-simulator.md
---

# HBF-EventLab：把 OCP HBF 的请求循环做成可配置的仿真底座

## 一句话结论
上海交通大学、华中科技大学与中国地质大学提出 HBF-EventLab：开源的事务级离散事件仿真器，按 OCP HBF v0.7.0 把主机请求分发、命令准入、分片写装配、读分发、NAND 执行与完成反馈放在同一事件循环里，用于观察资源上限、地址交织、分片到达与调度策略如何共同决定写完成和请求延迟。时序参数可配置，尚未对照硬件测量校准。作者还把仿真器与 RTX 5070 上 Qwen3-0.6B（F16）的真实 GPU 执行拼接，用 CUPTI 冻结的 GPU 活动时长加上在线的权重访问延迟，估计 TTFT 与平均 TPOT；选中的 FFN 覆盖从 18 MiB 扩到全部 28 层共 504 MiB 时，TTFT 从零等待基线的 **6.392 ms** 升到 **20.166 ms**，平均 TPOT 从 **4.872 ms** 升到 **18.647 ms**。logits 与输出 token 与原生 GPU 执行逐位相同。

## 动机
HBF 把堆叠 NAND 放到加速器近旁，经 UCIe 提供高读带宽，用来补 HBM 容量。商用器件还少，已有 DRAM / NAND / SSD 仿真器也很难直接表达 HBF 的接口、NAND 组织与控制器行为。请求调度、数据放置和主机–设备协同仍有很大设计空间，需要一个可配置、且把主机行为与设备资源约束放在同一闭环里的仿真底座。

## 方案
仿真器按规范把通道、die、Bank、块与页、以及每 Bank 两个 4-KiB Cache 槽等资源寿命显式建模；一个 Device Logical Unit（DLU）为 4 KiB，即 64 个连续的 64 B fragment。主机写是非 posted，设备先把分片装配成完整 DLU 再编程；读以 64 B 为粒度，突发最长 4 KiB 且不跨页。调度策略（主机发送、NAND 仲裁、读窗口释放、响应仲裁）与排序/资源约束分开配置。代码公开于 https://github.com/sjtu-epcc/HBF-EventLab。

与真实执行的拼接改的是 llama.cpp/ggml 的 CUDA 执行器：GPU 负责模型计算，仿真后端跟踪选中权重的符号内容与资源状态。先跑一遍原生推理，用 CUPTI 记录 kernel / memcpy / memset 窗口（重叠只计一次，去掉空闲间隙），各对照配置共用这份冻结的活动时长表。计算消耗某块选中权重之前，适配器经 TensorAccessBridge 提交读请求；父访问顺序执行，子请求可以并行。实际权重字节仍留在 GPU；适配器按矩阵级同步访问建模，选中读与消费计算不重叠。

## 量化结果
§4 的机制实验全部来自仿真时间戳，不含 HBF 初始化。写完成扫描覆盖 **648** 种配置（FCFS 主机调度，64 个 4 KiB DLU 写到单通道单 Bank 的 64 个不同块的 page 0，装配超时 10 µs）。超过 120 s 墙钟的 60 次记为 N/A。fragment round-robin 输入下，能保持全部完成的最大 host open-DLU 限制在 MOCS=256 / 512 / 1024 时分别为 **4 / 8 / 16**。比较 FCFS 与 fill-open 时，平均 fragment 延迟从 **2.039 µs** 降到 **1.564 µs**（降低 **23.3%**），两边工作都在约 **4.575 µs** 完成。读写争用里，读窗口等待 0 或 50 ns 时，read-priority 相对 FCFS 把读延迟降低 **0.5 µs**，写编程完成推迟 **0.1 µs**。

GPU 拼接实验在 Windows x64 与 NVIDIA GeForce RTX 5070 上跑 Qwen3-0.6B F16：固定 44-token 提示，greedy 生成 8 个 token，单请求单序列，KV 仍以原生 GPU F16 驻留。F1 / F2 / F3 分别覆盖第 10 层、第 0/10/20/27 层、全部 28 层的 FFN gate/up/down，登记 **18 / 72 / 504 MiB**；注意力、embedding 与输出层不在选区。参考配置 H0-512MiB.ini 提供 512 MiB（1 通道、1 die、2 Banks，每 Bank 两个 4-KiB Cache 槽），UCIe Grade 1 每向 **48 GB/s**，Sense / Program / Erase 为 **0.1 / 0.5 / 1 µs**，这些是功能、未校准的时序设置。

Fig. 12：TTFT 从零等待基线 **6.392 ms** 到 F1 **6.884 ms**、F2 **8.360 ms**、F3 **20.166 ms**；平均 TPOT（7 个后续间隔的均值）为 **4.872 / 5.364 / 6.840 / 18.647 ms**。八个 token 累计 HBF 等待为 **3.936 / 15.742 / 110.197 ms**。F3 完成 **4,032 MiB** 读取，经 1,032,192 个 Global 请求、66,060,288 个 fragment。每个 token 上，集成时间戳减零等待基线等于累计 HBF 等待，审计残差 **0 ps**。F1–F3 的完整 logits 与输出 token 与原生 GPU 逐位相同。

## 局限与解读
- 这是事务级离散事件仿真，时序参数尚未对照硬件测量校准；固定操作时长与符号内容支撑调度实验，并不刻画热、单元误码或耐久。
- 与 GPU 的拼接是矩阵级同步访问模型，张量字节仍留在 GPU，选中读与消费计算不重叠；KV 不走 HBF，也只有单请求、8 个生成 token。
- 当前集成隔离的是选中权重访问如何进入 token 时间；服务调度、请求到达与 KV 流量还没有进入这条增量后端。

## 与 wiki 的关系
- [HBF-Sim](/papers/hbfsim-extensible-hbf-simulator.md) — 可扩展的 GPU–HBF 全路径仿真；HBF-EventLab 更靠近 OCP 规范里的主机–设备请求循环，并可与真实 GPU 执行拼接估 token 时间
- [Mayfly](/papers/mayfly-lifecycle-aware-hbf-rsi.md) — 用离散事件仿真管理 HBF 上的生命周期放置
- [Synapse](/papers/synapse-hbm-hbf-nmc-agentic.md) — 在 H100 上测 GPU 时间，HBF 按 OCP 参数仿真近存计算
- [LaFlash](/papers/laflash-qlc-hbf-coding-agents.md)、[FOREST](/papers/forest-hbf-rram-hbm-speculative.md)、[Hot–Cold HBM/HBF](/papers/hotcold-hbm-hbf-agentic-llm.md)、[TripleKV](/papers/triplekv-predict-prefetch-protect-agent-kv.md) — 从不同角度使用或假设 HBF / 闪存层
- [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md) — 记录 HBF 请求循环与权重访问延迟如何进入 TTFT / TPOT
- [SSD and NVMe Storage System](/concepts/ssd-nvme-storage-system.md) — 把 OCP HBF 的分片装配、Bank 与读窗口放进闪存系统讨论

# Citations
- [arXiv:2611.19861](https://arxiv.org/abs/2611.19861) — Mei、Huang、Zeng、Xiao、Pang、Chen、Zeng、Guo（上海交通大学 / 华中科技大学 / 中国地质大学）
- [raw stub](/raw/papers/hbf-eventlab-ocp-hbf-simulator.md)
- [PDF](/raw/papers/HBF-EventLab_OCP_HBF_Simulator_2026.pdf)
