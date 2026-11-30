---
type: Raw Source
title: "HBF-EventLab: A Discrete-Event Simulator for Studying Host-Device Coordination in High Bandwidth Flash"
source_url: https://arxiv.org/abs/2611.19861
pdf: HBF-EventLab_OCP_HBF_Simulator_2026.pdf
retrieved: 2026-11-30
ingested: 2026-11-30
org: Shanghai Jiao Tong University / Huazhong University of Science and Technology / China University of Geosciences
venue: preprint
---

# Abstract (verbatim gist, arXiv:2611.19861)

High Bandwidth Flash (HBF) combines NAND flash density with high-bandwidth accelerator connectivity, offering additional memory capacity for large language model inference. However, limited hardware availability makes it difficult to evaluate how host behavior and device resource constraints jointly affect HBF request processing. We present HBF-EventLab, an open-source, transaction-level discrete-event simulator based on the Open Compute Project HBF specification. HBF-EventLab connects host request dispatch, command admission, fragmented write assembly, read dispatch, NAND execution, and completion feedback within a shared event loop. It explicitly models distinct resource lifetimes and separates configurable scheduling policies from ordering and resource constraints, enabling controlled exploration of host–device coordination. Experiments show how resource limits, address interleaving, fragment arrival patterns, and scheduling policies affect write completion and request latency. We also integrate HBF-EventLab with real GPU execution of Qwen3-0.6B, combining profiled GPU activity durations with simulated weight-access delays to estimate time to first token and time per output token, with logits and output tokens remaining bitwise identical to those from native GPU execution. Source: https://github.com/sjtu-epcc/HBF-EventLab.

# Excerpts / key facts

- Authors: Ziqing Mei、Yiwei Huang、Zhiyi Zeng、Yuhao Xiao、Pu Pang、Quan Chen、Deze Zeng、Minyi Guo。前四位同等贡献。单位为上海交通大学、华中科技大学、中国地质大学。arXiv:2611.19861，cs.AR，v1 2026-11-15，preprint。
- 基于 OCP HBF v0.7.0 的事务级离散事件仿真；时序参数尚未对照硬件测量校准。DLU 为 4 KiB（64×64 B）。
- 写完成扫描 648 种配置，120 s 墙钟上限下 60 次记为 N/A。Fill-open 相对 FCFS 把平均 fragment 延迟从 2.039 µs 降到 1.564 µs（−23.3%），工作完成时间同为约 4.575 µs。
- 与真实 GPU 拼接：改装 llama.cpp/ggml CUDA + CUPTI；Qwen3-0.6B F16，Windows x64 + RTX 5070；44-token 提示，greedy 生成 8 token；KV 仍驻 GPU。F1/F2/F3 覆盖 18/72/504 MiB FFN。参考配置 512 MiB、1 通道 1 die 2 Banks，UCIe Grade 1 每向 48 GB/s；Sense/Program/Erase = 0.1/0.5/1 µs（未校准）。
- TTFT：零等待基线 6.392 ms，F1 6.884，F2 8.360，F3 20.166。平均 TPOT：4.872 / 5.364 / 6.840 / 18.647 ms。F3 完成 4,032 MiB 读。logits 与输出 token 与原生 GPU 逐位相同，审计残差 0 ps。
