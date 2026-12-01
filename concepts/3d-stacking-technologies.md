---
type: Concept
title: 3D Stacking Technologies
description: 3D 集成三路线对垒：TSV-based (via-middle 商业主流)、Monolithic 3D (实验性高密度)、Hybrid Bonding (Cu-Cu 是 2024 商业现实)；对 3D NoC 设计的根本含义对比
tags:
- 3d
- tsv
- monolithic
- hybrid-bonding
- interconnect
- architecture
- packaging
- chiplet
- wse
- noc
timestamp: '2026-12-01T00:00:00Z'
created: '2026-07-31'
updated: 2026-12-01
sources:
- raw/articles/3d-noc-study-01-tsv-process-tech.md
- raw/articles/3d-noc-study-02-monolithic-vs-tsv.md
- raw/articles/3d-noc-study-03-hybrid-bonding.md
- papers/batude-monolithic-3d-review-2011.md
- papers/hybrid-bonding-3d-integration-recent.md
- papers/network-design-wafer-scale-wow-hybrid-bonding.md
- papers/3dls-3d-logic-stacked-disaggregated-llm-serving.md
- papers/mozart-35d-wafer-scale-moe-training.md
- papers/thame-3d-memory-enabled-heterogeneous-moe.md
- raw/papers/Huawei_Tau_Chip_LogicFolding_Thermal_2026.pdf
- raw/papers/NORmal_3D_FeNOR_LPDDR6_Main_Memory_2026.pdf
- raw/papers/Upright_DRAM_on_Logic_Memory_Cubes_2026.pdf
- papers/normal-3d-fenor-lpddr6-main-memory.md
---

# 3D Stacking Technologies（3D 堆叠工艺路线）

3D 集成有**三条根本不同的物理路线**——TSV-based（商业主流）、Monolithic（实验高密度）、Hybrid Bonding (Cu-Cu，当代商业拐点)。每条路线对 3D NoC 设计的含义**根本不同**；本文作为路线对比的入门锚点。

## 定义

```
3D 集成 = 多层 die 通过某种互连机制垂直堆叠形成的集成电路
                          ↑ 必须先选
            TSV         Monolithic      Hybrid Bonding
           (大颗粒)      (微密)         (密度+商业现实)
            ↓              ↓                ↓
          HBM           实验/学术        Apple M-Ultra / MI300
```

## 三路线量化对比

| 维度 | TSV-based (via-middle) | Monolithic 3D | Hybrid Bonding (Cu-Cu) |
|------|------------------------|---------------|------------------------|
| **互连间距** | 5–20 μm | 0.1–1 μm | 0.5–3 μm |
| **IO/mm² 密度** | 10K–100K | 1M+ | 100K–1M+ |
| **KOZ** | 必要 (0.2–5 μm) | 实质 0 | 实质 0 |
| **层间接触高度** | 50 μm (TSV 长) | 100 nm 级 | 100–500 nm |
| **工艺温度预算** | 高 (400+ °C) | 低 (< 400 °C) | 低 (< 400 °C) |
| **堆叠层数 (典型)** | 2–8 (HBM=12-Hi) | 2–4 (实验) | 2–8 |
| **良率模型 λ** | 100–1000 ppm TSV | KGD/KGS 较复杂 | particle/warpage 主导 |
| **采用者 (2024+)** | HBM, V-Cache, HBM4 base | CEA, Imec, MIT, Stanford | TSMC SoIC, Samsung X-Cube, Intel Foveros, Apple M-Ultra |
| **3D NoC 设计核心约束** | 端口、KOZ、热 | 热、密度 | 热、KGD、功耗 |

## 路线含义详解

### 1. TSV-based（商业主流）

**优势**：工艺最成熟；via-middle 是工业标准；HBM 商业出货
**劣势**：KOZ 限制 port；TSV 良率压力；最大端口密度有限（5–7 port）
**对 3D NoC**：feero 2008 baseline 5-port 模型适用

代表产品：HBM3/HBM4/HBM5、AMD 3D V-Cache、部分 TSMC SoIC-L

详见 [TSV Physical Layer](/concepts/tsv-3d-physical-layer.md)。

### 2. Monolithic 3D（实验性高密度）

**优势**：IO 密度 +10–100× vs TSV；无 KOZ；接近晶体管层间密度
**劣势**：低温工艺对上层器件迁移率有损失（20–40%）；工艺非标化；KGD/KGS 复杂
**对 3D NoC**：port 约束打破（7→10 不牺牲面积），但商业不可得

代表研究：CEA-Leti、Imec、IBM Research、MIT、Stanford（多年 IEEE/IEDM）

详见 [Monolithic 3D 综述 papers/batude-monolithic-3d-review-2011.md](/papers/batude-monolithic-3d-review-2011.md)。

### 3. Hybrid Bonding（当代商业拐点）

**优势**：IO 密度高（接近 monolithic）；工艺温度低；pitch 已缩到 1 μm；**商业可得**
**劣势**：对准精度要求高（±200 nm）；particle / wafer warpage 影响良率
**对 3D NoC**：port 数可扩展到 8+ 不牺牲面积；热密度变成新主导约束

代表产品：**Apple M-Ultra, AMD Instinct MI300, Intel Meteor/Lunar Lake, TSMC SoIC-X, Samsung X-Cube, SK hynix HBM4 base die**

详见 [Hybrid Bonding papers/hybrid-bonding-3d-integration-recent.md](/papers/hybrid-bonding-3d-integration-recent.md)。

2026 新用法：TSMC SoIC-**WoW** 把 Cu-Cu 键合从 die 堆叠推到**整晶圆面对面**——同晶圆 reticle 不能直连，拓扑由重叠决定，见 [Network-on-Wafer](/concepts/network-on-wafer.md) 与 [Iff et al.](/papers/network-design-wafer-scale-wow-hybrid-bonding.md)。[Mozart](/papers/mozart-35d-wafer-scale-moe-training.md) 用 hybrid bonding 做 per-chiplet logic-on-SRAM；[3DLS](/papers/3dls-3d-logic-stacked-disaggregated-llm-serving.md) 用垂直维隔离 PD 解耦的 KVT 与 decode AllReduce。[ThAME](/papers/thame-3d-memory-enabled-heterogeneous-moe.md) 用 CMOS Directly Bonded to Array（CBA）+ Cu-Cu HB 把 FeFET-NAND 阵列接到 PNM 基座，文称数据 I/O 不占逻辑有源区。[DASH](/papers/dash-dual-path-hbf-moe-inference.md) 的 HBF 仍是 **TSV 堆 NAND**（不是 HB logic-on-logic）；封装侧用 UCIe 把 HBM 基座和 HBF 基座接到 GPU。[FLINT](/papers/flint-hbf-llm-inference.md) 同一条 TSV-HBF 物理路线，封装改成 HBM→HBF D2D 级联。

Hot Chips 2026 封装侧：[SK hynix](/papers/hc2026-skhynix-hbm-advanced-packaging.md) 把 HBM4 写成 **12Hi 量产 / 16Hi Qual**（MR-MUF / Adv. MR-MUF），**HyB 才是 ≥20Hi** 的研究档——室温 SiO₂–SiO₂ + **>200 °C** Cu–Cu，pitch **<18 μm**，相对热阻约 **0.40×**。[Samsung](/papers/hc2026-samsung-hbm-base-die.md) 的 **zHBM** 用 **WoW + HCB** 把 xPU 垂直叠到 C-die 上，取消 2.5D interposer（不是晶圆级 NoW）。[d-Matrix Raptor](/papers/hc2026-dmatrix-raptor-3d-dram.md) 今天是 **36 μm F2F、1-Hi logic-on-top**，路线图 HB **<2 μm / 8-high**。

## 路线 → 3D NoC 设计的根本含义

| 路线 | port 数 | 路由器主约束 | 拓扑倾向 |
|------|---------|-------------|---------|
| TSV-based | 5–7 | KOZ + pitch | partial connected mesh |
| Monolithic | 7–10 | thermal + 上层器件 | full 3-D Mesh |
| Hybrid Bonding | 8+ (实际) | 热密度 + 功耗 | dense / heterogeneous |

**关键结论**：**2024 之前 3D NoC 论文多在 TSV-based 假设** → 5-port 优化；**2024+ 商业现实 = hybrid bonding** → 8+ port 富余。


## LogicFolding / 产品侧 HB 功耗证词（2026-09）

[Huawei τ Chip](/papers/huawei-tau-chip-logicfolding-thermal.md)（Kirin）：把 hybrid bonding 当 **晶圆级跨层器件步骤** 而非封装；2026 代约 **1.5 µm** pitch / ~5e7 垂直互连，密度 **+55%**，iso-performance 下 NPU/GPU/CPU 功耗 **−66%/−58%/−41%**（厂商自测）。核心论点：动态功耗由 **线电容通勤** 主导，折叠缩短线长则「更密可以更凉」。与「叠层必热熔」直觉对冲；独立复现边界仍开放。


## 3D NMP 上的 MoE 部署（2026-09）

[HDA-MoE](/papers/hda-moe-3d-nmp-hybrid-parallel.md)（北大/阿里 DAMO）把 **hybrid bonding 垂直叠 DRAM+compute** 的 NMP bank 阵列当推理目标：离线 hybrid TP–EP 放置 + 在线 pre-broadcast / hardware-aware gating。仿真 vs TP **1.1×–3.4×**、vs HD-MoE **1.1×–1.3×**。与 LogicFolding 的「缩短线长」证词正交：这里用的是近存算带宽，旋钮在专家映射与 NoC 链路平衡。

## 隐含碳视角：3D 扩展 vs 2.5D 扩展（2026-10-27）
imec 用 MI300X 式 chiplet GPU 建模（[Embodied Emissions 2.5D vs 3D](/papers/embodied-emissions-2p5d-3d-chiplet-gpu.md)）：算力与 HBM 容量翻倍，2.5D 摊大封装隐含碳 +141%，3D（hybrid bonding 叠 XCD + 16-Hi HBM）+89%。2.5D 需要两倍 IOD、中介层大 60%，组装良率 78.6% 对 85.1%；性能上 2.5D 仅快 6.8–13.5%。未计翘曲、光罩拼接与热管理。

## 与 wiki 既有页面的关联

- [Through-Silicon Via (TSV) Physical Layer](/concepts/tsv-3d-physical-layer.md) — TSV 工艺单元
- [3D-Stacked AI Chip](/concepts/3d-stacked-ai-chip.md) — Voxel / 3D AI chip 上跑 LLM 工作负载
- [Post-Moore Architecture Frontiers](/concepts/post-moore-architecture-frontiers.md) — Packaging (3D/2.5D/Chiplet) 路线
- [WSE](/entities/cerebras-wse.md) — **反例**：Cerebras 不靠 3D 堆叠，靠整晶圆制造（field stitching，不是 WoW）
- [Network-on-Wafer](/concepts/network-on-wafer.md) — SoIC-WoW 把 hybrid bonding 变成晶圆级网络约束
- [DRAM Memory System](/concepts/dram-memory-system.md) — HBM 即 TSV-based 商业现实
- [Memory Hierarchy and Cache](/concepts/memory-hierarchy-cache.md) — 3D V-Cache 即 TSV-based
- [SK hynix HBM packaging](/papers/hc2026-skhynix-hbm-advanced-packaging.md) — HyB vs HBM4E
- [Samsung HBM Base Die](/papers/hc2026-samsung-hbm-base-die.md) — zHBM / HCB
- [d-Matrix Raptor](/papers/hc2026-dmatrix-raptor-3d-dram.md) — 1-Hi 3D DRAM
- [晶圆级光互连](/papers/wafer-scale-optical-interconnect-moe-thermal.md) — GPU/EIC/PIC W2W HB，再 D2W 到 300 mm 光 interposer
- [FLINT](/papers/flint-hbf-llm-inference.md) — TSV-HBF 级联 + 基座控制器
- [Huawei τ Chip](/papers/huawei-tau-chip-logicfolding-thermal.md) — LogicFolding + W2W HB 功耗证词
- [HDA-MoE](/papers/hda-moe-3d-nmp-hybrid-parallel.md) — 3D NMP bank 上 MoE hybrid 并行

## BEOL 3D FeNOR 主存（2026-11-04）

[NORmal](/papers/normal-3d-fenor-lpddr6-main-memory.md) 用共制 BEOL 3D FeNOR（MLC+SLC，感知 **sub-7.5 ns**）经 under-array 桥接到未改 LPDDR6 rank，服务手机多代理 200B 级；相对 UFS **8.9×–28.0×**，>256K 相对 HBF **2.8×–6.3×**。与 TSV-HBF 路线对照：NORmal 强调**进标准 DRAM 总线**，无需为闪存重做 SoC 内存控制器。

## 开放问题

1. **Hybrid Bonding 时代的 3D NoC 拓扑**：full vs partial connected mesh 的现代边界？需仿真验证
2. **3D NoC 与 LLM 商业产品**：HBM4 + SoIC + Apple M-Ultra 的 LLM serving 工作负载多 deal 适用
3. **Monolithic 长期**：学术实验能否走入产品线？observation：3 年内不可能
4. **3D NoC 设计与编译器协同**：3D 集成下 GEMV / GEMM 调度应改进哪部分？

## 2026-11-10：3D-IMC 权重映射与层间互斥

[CAMP](/papers/camp-3d-imc-mapping-placement.md)（IBM Research）指出 3D AIMC 垂直层不能同时访问，权重放置决定单次 MVM 的 TP 与跨 MVM 的 BP/EP。冲突矩阵 + profiling + 剪枝束搜索把 3D-IMC 利用率从 **42.4%** 提到 **60.3%**，相对 Greedy-Util 等 SOTA mapping 最高 **2.0×** 3D-IMC 吞吐、摘要所称最高 **1.74×** E2E 吞吐。评测假定 **512×512、320 层** AIMC tile，70B/Mixtral-8×7B 需 **1,024** tile。


## 2026-11-12：异质三层混合键合把 PHY 从先进节点计算 die 上搬走

[Tri-Stack-PIM](/papers/tri-stack-pim-heterogeneous-3d-llm.md)（ICCAD’26）把 3D PIM 拆成顶层 DRAM、中层 45 nm buffer die（PHY / DMA / 非线性 / UBAR）和底层 7 nm SIMD MAC，避开混合键合 keep-out 对计算 floorplan 的切割。相对边缘 GPU / AttAcc / H2-LLM 几何均值 **4.95× / 2.57× / 1.68×**；仅 PHY 一项单位晶圆成本降 **4.7×**（7 nm 晶圆 $9,346 对 45 nm $2,000）。



## 2026-11-24：HBF、RRAM 与 HBM 三树封装

[FOREST](/papers/forest-hbf-rram-hbm-speculative.md) 把投机解码拆到三棵存储–计算树上：HBF 做目标校验，3D 堆叠 RRAM 做草稿起草，HBM 做 KV 注意力。22 nm 综合加存储器模型给出的三树封装投影约 424.92 mm²、系统功率 101.35 W。

## 2026-12-01：把 DRAM 立在逻辑裸片上的边缘键合立方体

[Upright DRAM on Logic](/papers/upright-dram-on-logic-memory-cubes.md) 把液冷直立 DRAM 立方体立在光刻尺寸逻辑裸片上，用底部边缘微凸点键合，并让每个核主要访问正上方通道。投影凸点间距下设计空间探索给出 45.2 TB/s（受供电压降限制），旁置 HBM 为 14.9 TB/s；已演示的粗间距下 MPU 为 2.6 TB/s，旁置 HBM 为 8.9 TB/s。同一轮的 [NoP Generator](/papers/nop-generator-chiplet-package-codesign.md) 在 2.5D 互连与 3D 堆叠的组合里搜索芯粒边界和封装成本。

# Citations

[1] [raw/articles/3d-noc-study-02-monolithic-vs-tsv.md](raw/articles/3d-noc-study-02-monolithic-vs-tsv.md) — Monolithic vs TSV 学记
[2] [raw/articles/3d-noc-study-03-hybrid-bonding.md](raw/articles/3d-noc-study-03-hybrid-bonding.md) — Hybrid Bonding 学记
[3] [papers/batude-monolithic-3d-review-2011.md](papers/batude-monolithic-3d-review-2011.md) — Monolithic 综述
[4] [papers/hybrid-bonding-3d-integration-recent.md](papers/hybrid-bonding-3d-integration-recent.md) — Hybrid Bonding 综述
[5] [papers/network-design-wafer-scale-wow-hybrid-bonding.md](papers/network-design-wafer-scale-wow-hybrid-bonding.md) — WoW 放置即拓扑（2026）
[6] [papers/thame-3d-memory-enabled-heterogeneous-moe.md](papers/thame-3d-memory-enabled-heterogeneous-moe.md) — FeFET-NAND CBA + HB PNM（2026）
[7] [papers/dash-dual-path-hbf-moe-inference.md](papers/dash-dual-path-hbf-moe-inference.md) — TSV-HBF + UCIe 双路径（2026）
[8] [papers/hc2026-skhynix-hbm-advanced-packaging.md](papers/hc2026-skhynix-hbm-advanced-packaging.md) — HyB vs MR-MUF / HBM4E（Hot Chips 2026）
[9] [papers/hc2026-samsung-hbm-base-die.md](papers/hc2026-samsung-hbm-base-die.md) — zHBM WoW+HCB（Hot Chips 2026）
[10] [papers/wafer-scale-optical-interconnect-moe-thermal.md](papers/wafer-scale-optical-interconnect-moe-thermal.md) — 光 interposer 3D 堆（2026）
[11] [papers/flint-hbf-llm-inference.md](papers/flint-hbf-llm-inference.md) — TSV-HBF 级联控制器（2026）
[12] [raw/papers/Huawei_Tau_Chip_LogicFolding_Thermal_2026.pdf](raw/papers/Huawei_Tau_Chip_LogicFolding_Thermal_2026.pdf) — He, arXiv:2609.04287；Kirin LogicFolding
[13] [raw/papers/HDA_MoE_3D_NMP_Hybrid_Parallel_2026.pdf](raw/papers/HDA_MoE_3D_NMP_Hybrid_Parallel_2026.pdf) — Huang et al., arXiv:2609.08682；3D NMP MoE
[14] [arXiv:2610.40000](https://arxiv.org/abs/2610.40000) — NORmal（BEOL 3D FeNOR × LPDDR6）
- [arXiv:2611.07707](https://arxiv.org/abs/2611.07707) — CAMP（3D-IMC mapping）
- [arXiv:2611.13644](https://arxiv.org/abs/2611.13644) — Tri-Stack-PIM（ICCAD’26）
- [arXiv:2611.27701](https://arxiv.org/abs/2611.27701) — FOREST
- [arXiv:2611.35524](https://arxiv.org/abs/2611.35524) — Upright DRAM on Logic
- [arXiv:2611.37169](https://arxiv.org/abs/2611.37169) — NoP Generator
