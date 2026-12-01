---
type: Paper
title: "Upright DRAM on Logic: 直立 DRAM 立方体服务带宽受限的 LLM 推理"
description: "复旦 / Trace Intelligence / 爱丁堡 — MPU 把液冷直立 DRAM 立方体立在光刻尺寸逻辑裸片上，通道就近映射；已演示凸点间距下达 2.6 TB/s（旁置 HBM 为 8.9 TB/s），投影间距下达 45.2 TB/s（旁置 HBM 为 14.9 TB/s，受供电压降限制）；8B–70B 在 12 ms TPOT 目标下 decode 吞吐为旁置 HBM 的 2.1–2.4×（主机步进按 H100 拟合）"
tags:
- 3d
- packaging
- dram
- hbm
- microbump
- memory-bandwidth
- memory
- inference
- decode
- llm
- architecture
- design-space-exploration
- accelerator
created: 2026-12-01
updated: 2026-12-01
timestamp: '2026-12-01T00:00:00Z'
paper_author: [Yichen Long, Xiaoyu Hao, Hongyang Pan, Jianyi Cheng, Chen Bai, Keren Zhu]
year: 2026
venue: preprint
arxiv: '2611.35524'
sources:
  - raw/papers/Upright_DRAM_on_Logic_Memory_Cubes_2026.pdf
  - raw/papers/upright-dram-on-logic-memory-cubes.md
---

# Upright DRAM on Logic：把 DRAM 立在逻辑裸片上，用边缘键合立方体补带宽

## 一句话结论
复旦大学、上海 Trace Intelligence 与爱丁堡大学提出 MPU：在 22×30 mm 的光刻尺寸逻辑裸片上放置十二个液冷、边缘微凸点键合的直立 DRAM 立方体，并把每个计算核的数据映射到正上方通道。带宽与吞吐数字来自同时考虑冷却、供电、布线、组装与推理时延的设计空间探索；主机步进时间用 11 次 H100 实测拟合。已演示的粗凸点间距下，MPU 为 **2.6 TB/s**，旁置 HBM 为 **8.9 TB/s**。投影间距下 MPU 达到 **45.2 TB/s**（受供电压降限制；链路本身可到 64.3 TB/s），旁置 HBM 为 **14.9 TB/s**。Llama 3.1 8B / Qwen3 32B / Llama 3.1 70B 在交互式 **12 ms TPOT** 目标下，MPU 的 decode 吞吐是旁置 HBM 的 **2.3× / 2.1× / 2.4×**（去掉主机时间仍为 2.1–2.4×；按 4 ms 主机时间为 2.6× / 2.2× / 3.4×），首 token 时延接近，计算量相同。

## 动机
decode 每一步都要读权重和全部序列的 KV，TPOT 随内存带宽反向变化。旁置 HBM 的链路要穿过单光刻逻辑裸片的岸线（文中按 26×33 mm 光刻场、最多约 33 mm），带宽主要靠提高链路速率。把 HBM 叠在逻辑之上，带宽随面积扩展，但逻辑热量要穿过全部 DRAM。Z-Angle Memory、MOSAIC、V-die 等把 DRAM 立起来，用面积级连接和间隙散热；同一条边缘同时走电源、命令和数据，热量与压降会限制带宽，大量窄通道也可能堵塞片上 mesh。此前热分析把直立 DRAM 放在 GPU 上并按有源晶粒数线性外推带宽，把边缘链路、压降、晶粒间冷却剂和组装留在范围外。

## 方案
MPU 采用与微凸点 MOSAIC 类似的底部边缘键合：每个 DRAM 晶粒经底边八个通道接到下方控制器。逻辑裸片规划 107 个计算核加 1 个备用。若在 864 条通道上均匀交错地址，会把约 **22.6 TB/s** 送到只有 **16.9 TB/s** 对剖带宽的 mesh，解析上界会把 MPU 限制在 33.7 TB/s、相对优势限制在 1.7–2.1×。因此采用通道就近映射：每个核主要读正上方晶粒，中线穿越低于 **0.2 TB/s**，各核字节负载差在 1% 以内。探索用 NSGA-II 最大化可达带宽与容量，并最小化每比特能量和面积；快速热模型相对 21 次无缓冲晶粒的有限元，逻辑峰值温度最多差 8.3 K（平均 2.9 K），细化后分别降到 1.4 K 与 1.1 K。推理用解析仿真器把可达带宽翻成 prefill / decode 步进时间，计算与读取重叠，kernel 后设屏障；默认主机时间为拟合后的 **1.95 ms**（11 次 8B、batch 1 的 H100 上，省略主机时间会把 TPOT 低估 60%–12%，4 ms 又会高估其中 10 次）。

## 量化结果
三种情景：当前与投影技术在 90 W/cm²、256 GiB，以及投影技术在 120 W/cm²、128 GiB。当前技术下粗凸点间距把 MPU 限制在 **2.6 TB/s**，直立旁置为 4.3 TB/s，旁置 HBM 为 8.9 TB/s。投影技术下 MPU 为 **45.2 TB/s**、容量 393 GiB，瓶颈转到供电压降：1.1 V 供电总共 1,340 A，在 5% 压降上限处每晶粒 13.7 W、418 GB/s。旁置直立为 15.8 TB/s，八个 HBM4 堆栈刷新后为 14.9 TB/s。48 组扫描里，当前技术 24 组全部由 HBM 领先；投影技术 24 组中 MPU 领先 18 组。逻辑上的 HBM 在 120 W/cm²、128 GiB 时被热限制在 **3.1 TB/s**，MPU 仍维持 45.2 TB/s；decode 时 MPU 逻辑顶面峰值 95 °C，HBM 在逻辑之上为 116 °C。

交互式 12 ms TPOT、投影技术、90 W/cm²、256 GiB、8K/1K token：8B / 32B / 70B 的吞吐相对旁置 HBM 为 **2.3× / 2.1× / 2.4×**。把 MPU 的 393 GiB 截到与 HBM 相同的 256 GiB，4 ms 主机时间下仍为 2.23×。TTFT 与旁置 HBM 相差在 **3.2%** 以内。Qwen3 32B、batch 32、128/1K 时，每输出 token MPU 内存侧 43.9 mJ、旁置 HBM 44.7 mJ，加上逻辑运行时间更短，每 token 能量低 13%（1.95 ms 主机时间为 18%）。90 W/cm² 满带宽时 MPU 2.25 kW、旁置 HBM 1.17 kW；共同功耗上限 1.2 / 1.5 / 2.0 kW 只限制 MPU（13.6 / 24.4 / 37.3 TB/s），70B 在 4 ms 主机时间下吞吐为 0.72× / 2.4× / 3.0×。灵敏度上，供电铜到 0.05 Ω/□ 时相对优势降到 1.0×；去掉逻辑过孔与缓冲晶粒则升到 52.6 TB/s、2.2–2.5×。

## 开放问题
文中未计入瞬态 (L di/dt) 压降、缓冲晶粒去耦电容、额外晶粒铜的成本、边缘与缓冲布线、线圈串扰、凸点疲劳、晶粒弯曲、冷却剂密封、涂层热阻、间隙堵塞、已知良好立方体测试与返工。载体硅会把 90 W/cm² 设计限制到 30.9 TB/s，并让 120 W/cm² 设计过热。扣除接收器所占的 8.4% 逻辑算力后，吞吐仍为旁置 HBM 的 2.0–2.3×。数字来自设计空间探索与解析仿真，尚未流片。

# Related

- [3D Stacking Technologies](/concepts/3d-stacking-technologies.md)
- [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md)
- [DRAM and Memory System](/concepts/dram-memory-system.md)
- [End-to-End Memory Data Path](/concepts/end-to-end-memory-data-path.md)
- [Voxel 3D-Stacked AI Chip](/papers/voxel-3d-stacked-ai-chip-llm-inference.md)
- [3DLS](/papers/3dls-3d-logic-stacked-disaggregated-llm-serving.md)
- [THAME](/papers/thame-3d-memory-enabled-heterogeneous-moe.md)
- [d-Matrix Raptor 3D DRAM](/papers/hc2026-dmatrix-raptor-3d-dram.md)

# Citations

[1] [raw/papers/Upright_DRAM_on_Logic_Memory_Cubes_2026.pdf](raw/papers/Upright_DRAM_on_Logic_Memory_Cubes_2026.pdf) — Long, Hao, Pan, Cheng, Bai, Zhu, arXiv:2611.35524 (2026)
[2] [arXiv:2611.35524](https://arxiv.org/abs/2611.35524)
