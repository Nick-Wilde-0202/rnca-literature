# 两个 work 的文献梳理（lab/02 骨架召回损失 · lab/03 长程支路）

> 用途：① 写汇报的「讲论文」段 ② 导师要的「深度文献追溯」 ③ 开题/投稿的 related work 底稿
> 原则：每篇只写「它解决什么」+「对我们有什么用」，不抄摘要。

---

## 0. 一页看懂定位

| | lab/02 骨架召回损失 | lab/03 长程支路 |
|---|---|---|
| 改什么 | **评什么**（目标函数） | **怎么连**（网络结构） |
| 一句话 | rNCA 只用 MSE，只管像素像不像，不管血管连不连；换个"看骨架"的损失 | rNCA 每个细胞只看 3×3，断口一宽就走不过去；给它一条直达远端的路 |
| 对应 rNCA 的哪句 | `loss_fun` 里只有 `mse` | `perceive` 固定 3×3 核 + 64 步 rollout |
| 改动量级 | 换 loss（小件） | 加支路（大件） |
| 判据 | clDice / 断口召回，不是 Dice | 断口宽度曲线，不是 Dice |
| 主要风险 | v2 天花板高，涨幅小 | 与 64 步迭代功能冗余 |

两个合起来是一条主线：**02 让它"想连对"，03 让它"连得上"**。

---

## 1. lab/02：骨架召回损失

### 1.1 问题从哪来

rNCA 的训练目标是 `mse(state[..., -1:], Y)`，本质是逐像素回归。

- 逐像素损失关心"每个像素对不对"，不关心"这根血管是否还连通"。
- 后果：细血管（1~2 px）断一小段，Dice 几乎不动，但临床上等于"眼睛那块没供血"。
- 这不是 rNCA 独有的问题：整个管状结构分割领域都在打这个仗。

### 1.2 文献脉络（前驱 → 本体 → 后继）

| 论文 | 年份 / venue | 一句话 | 对我们的用处 |
|---|---|---|---|
| **Dice loss**（Milletari et al., V-Net） | 2016, 3DV | 区域重叠损失，取代逐像素 CE | 现在 rNCA 用的 MSE 就是同一类"体积型"目标，是我们要换掉的东西 |
| **TopNet**（Gupta et al.） | 2019, MICCAI | 用持久同调算拓扑损失，第一次把"连通"写进 loss | 证明拓扑可学，但算得极慢（要算 persistence diagram） |
| **clDice**（Shit et al.） | 2020, CVPR | 软骨架 + 拓扑精确率/召回率，第一个实用的拓扑损失 | **直接祖先**。软骨架的腐蚀/膨胀实现我们照抄（`soft_erode/soft_dilate`） |
| **Betti Matching**（Stucki et al.） | 2023, ICML (oral) | 按持久条码做"诱导匹配"，比 clDice 更严格的拓扑约束 | 说明这条线在顶会持续升级；可作为我们"为什么选更实用的那个"的对比 |
| **Skeleton Recall Loss**（Kirchhoff et al.） | 2024, ECCV | 只算 GT 骨架被预测覆盖了多少（单向召回），比已有拓扑损失省 90%+ 算力，首个支持多类 | **lab/02 直接采用的主件**。我们换掉 rNCA 的 MSE |
| **Topology-Preserving RVS via Sparse Persistent Homology + MoE** | 2026, Pattern Recognition 179:113612 | 稀疏持续同调损失 + 小波 MoE 卷积，6 个数据集验证 | 备选升级路线：如果骨架召回不够，这条路是"更硬"的拓扑先验 |

**一句话串起来**：TopNet 证明"拓扑可学但太贵" → clDice 用软骨架把成本打下来 → Skeleton Recall 再把成本砍一个量级并支持多类 → 2026 年仍在往"更严格 + 更便宜"走。**这条链清楚、顶会密集，写 related work 很好写。**

### 1.3 为什么适合 rNCA（我们的论证点）

1. rNCA 的输出是"随时间演化的掩膜"，天生是二值/软二值，做软骨架不需要额外结构，插在 `loss_fun` 里就行。
2. rNCA 的失败模式**恰好是拓扑失败**：断口 = 连通性缺失，不是"灰度不准"。用 Dice/MSE 去优化，优化方向和失败模式错位。
3. 单向召回（只算 GT 骨架被覆盖多少）天然适合"修复"任务：我们不担心预测长出多余骨架（那会被 MSE 罚），只怕漏掉 GT 的骨架。

### 1.4 需要提前想好的质疑

- **"涨幅太小怎么办"**：v2 基线 Dice 0.9345 / clDice 0.9248，天花板很高。
  应对：主战场放 `data_drive_v2_strong`（0.8957 / 0.8811），并且报「断口召回」这种机制指标，而不是只报总 Dice。
- **"为什么不用 clDice、不用 Betti Matching"**：算力 + 多类支持 + ECCV 2024 更新。这句话要有，审稿必问。

---

## 2. lab/03：长程支路（简化 Mamba）

### 2.1 问题从哪来

rNCA 的传播机制：

```
state → 3×3 固定 Sobel 感知 → MLP → state + Δstate（重复 64 次）
```

三个结构性限制，都不是调参能解决的：

1. **视野 = 1 像素**。每个细胞只感知紧邻 8 个邻居。
2. **通信距离 = 步数**。信息一步走一格，断口宽 20 px 就要 20 步才可能接上，而训练只 rollout 64 步。
3. **权重全共享 + 无全局信息**。没有任何一个细胞知道"全图还有一根血管在那边"。

这正是 NCA 家族的公认短板，也是后续工作都在补的地方。

### 2.2 NCA 家族这一侧（补"长程"的先例）

| 论文 | 年份 / venue | 它怎么补长程 | 对我们的用处 |
|---|---|---|---|
| **rNCA** | 2026, MIDL（arXiv 2512.13397） | 用 64 步迭代 + dropout 模拟"逐步修复"，靠步数换通信距离 | 我们的基座 |
| **MED-NCA**（期刊扩展版） | 2025, Medical Image Analysis 103:103601 | 分块 + 全局池化广播，承认局部性必须靠全局通信补 | **最直接的先例**：说明"给 NCA 加全局通信"是被认可的动机 |
| **MedSegDiffNCA** | 2025, arXiv 2501.02447 | NCA 当扩散骨干，参数少 60–110 倍 | 说明 NCA 也能当强骨干，不是只能做小花样 |
| **OctreeNCA** | 2025, arXiv 2508.06993 | 单次前向做 184MP 分割 | 效率对照；和分块训练有冲突，仅作引用 |
| **Measuring Prediction Uncertainty in NCA** | 2026, arXiv（MICCAI 投稿） | 扰动-恢复测不确定性 | 可当"修完自检"的质量门控，后续可接 |

**关键判断**：MED-NCA 用的是"一次性全局池化"，我们用的是"**沿血管方向的长程 + 门控**"，比它更细、更定向。这是我们能讲出差异的地方。

### 2.3 Mamba / 状态空间这一侧（补"长程"的主流方案）

| 论文 | 年份 / venue | 一句话 | 对我们的用处 |
|---|---|---|---|
| **Mamba**（Gu & Dao） | 2024, COLM（arXiv 2312.00752） | 选择性状态空间，线性复杂度做长序列 | 长程的源头；我们"正式版"要换成的模块 |
| **Vision Mamba (Vim)** | 2024, ICML | 双向 SSM 做视觉主干 | 2D 上怎么用 Mamba 的范本 |
| **VMamba** | 2024, NeurIPS | 四向扫描，解决方向依赖 | 扫描顺序设计思路 |
| **Serp-Mamba** | 2025, IEEE TMI 44(12):4811-4825 | **蛇形扫描**的选择性 SSM，专治超广角视网膜血管的连续性；代码开源 | **lab/03 的正统出处**，也是"沿血管方向看远"这个 idea 的学术依据 |
| **TA-Mamba** | 2025, Multimedia Systems | 管状感知 + Mamba，主打拓扑连通 | 证明"管状先验 + 长程"是有效组合 |
| **HM-Mamba** | 2025, Entropy 27(8):862 | 分层多尺度 Mamba + 管状感知卷积；DRIVE 等 5 个数据集 | 现成基线数字，可直接对比 |
| **Multi-scale Vision Mamba-UNet** | 2025, Biomed. Signal Process. Control | 多尺度 VSS 编解码 + 跨层交互 | 最新的视网膜 Mamba 基线 |
| **VesselMamba** | 2025, Biomed. Signal Process. Control | 并行 Mamba 块抓 3D 血管连续性 | 机制可借，非视网膜 |
| **MambaVesselNet** | 2025, IEEE JBHI | 纹理细节模块 + 长序列特征选择 | 管状结构代表作 |

**一句话串起来**：Mamba 把"长程"从 O(n²) 降到 O(n)，2025 年血管分割的顶刊/顶会几乎全在这条线上，而且**都在强调"沿管方向"**——因为血管是细长结构，扫描顺序决定信息能不能连起来。这和我们的动机完全同构。

### 2.4 我们为什么不直接塞一个 Mamba

三个硬约束，必须讲清楚（这是"简化版"的合法性来源）：

1. **NCA 是逐细胞、权重共享、64 步 rollout**，没有序列顺序；Mamba 需要"把 2D 摊成 1D 序列再扫"。直接塞会破坏 NCA 的平移等变性和局部更新范式。
2. **JAX 里没有现成的选择性扫描**，自己写 forward + backward 有踩坑风险，一周不一定稳。
3. **先回答科学问题，再上工程**：我们要先证明"长程到底有没有用"，而不是先证明"我实现了 Mamba"。

所以第一步用**膨胀阶梯（d=1,2,4,8,16,32，视野 127 px）+ 全局均值兜底 + 门控**，三者都是"能看远"的最小实现；证明有用之后，再把这条支路换成真选择性扫描。**同一套接口，换内核，结论可复用。**

### 2.5 三个必答的审稿问题

| 质疑 | 我们的答案 |
|---|---|
| 「64 步迭代不已经是长程了吗？」 | 步数换距离是有代价的：缺口宽度 vs 步数近似线性，而步数被训练 rollout 卡在 64。我们报**断口宽度曲线**，看宽口上谁先崩 |
| 「增益是不是只来自多了参数？」 | 长程头末层零初始化 → 起点与原版**逐位等价**；再补一个"同参数量但无长程"的对照组 |
| 「为什么不直接用 Mamba？」 | 见 2.4；并且简化版证明了「沿方向看远」有效之后，真 Mamba 是它的加强版，不是替代品 |

---

## 3. 两个 work 的共同叙事（汇报直接用）

1. **讲论文**：rNCA 用 64 步迭代做"自修复"，思路漂亮，但有两个结构性弱点——**只看像素不看拓扑**（02 的靶子）、**只能看 3×3**（03 的靶子）。
2. **自己实验**：02 用 ECCV'24 的骨架召回损失替换 MSE（改"评什么"）；03 加沿血管方向的长程支路（改"怎么连"）。两个都用同一套「断口宽度 / 断口召回」协议评，不靠总 Dice 讲故事。
3. **下一个 idea**：长程支路换成真选择性扫描（Serp-Mamba 式蛇形扫描），把"沿血管方向"从手工膨胀阶梯变成**可学的扫描顺序**；再往上一层，用 NCA 的不确定性做修复质量自检。

---

## 4. 还缺的文献动作（导师那条线）

- **往前追 rNCA 的参考文献**：NCA（Mordvintsev 2020 Distill）、Growing NCA（2021）、Med-NCA（2024/2025）、Diffusion 系。→ 画"NCA 家族按年份演进表"。
- **往后追 rNCA 的引用**：2026 年谁引了它、拿它做了什么。→ 找 `Semantic Scholar` 的 citations 列表，看有没有人已经在做长程/拓扑。
- **约 10 个 vessel 基线**：U-Net、Attention U-Net、FR-UNet、Swin-Unet、TransUNet、clDice 版 U-Net、Serp-Mamba、HM-Mamba、Multi-scale Vision Mamba-UNet、RetSAM。→ 凑够 10 个，且要能跑或至少有公开数字。
- **顶刊/顶会筛选**：本表里 TMI / JBHI / MIA / ECCV / ICML / NeurIPS / PR / MIDL 都合规；Entropy、Multimedia Systems、BSPC 属"良好但非顶"，引用可以，**不能当主对比**。

---

## 5. 引用速查（可直接进 bib）

```
Kirchhoff et al. Skeleton Recall Loss for Connectivity Conserving and Resource Efficient
  Segmentation of Thin Tubular Structures. ECCV 2024. arXiv:2404.03010
Shit et al. clDice - a Novel Topology-Preserving Loss Function for Tubular Structure
  Segmentation. CVPR 2020.
Gupta et al. TopNet: Topology Preserving Metric Learning for Vessel Tree Segmentation
  and Reconstruction. MICCAI 2019.
Stucki et al. Topologically Faithful Image Segmentation via Induced Matching of
  Persistence Barcodes. ICML 2023.
Gu & Dao. Mamba: Linear-Time Sequence Modeling with Selective State Spaces. COLM 2024.
  arXiv:2312.00752
Zhu et al. Vision Mamba: Efficient Visual Representation Learning with Bidirectional
  State Space Model. ICML 2024.
Liu et al. VMamba: Visual State Space Model. NeurIPS 2024.
Serp-Mamba. IEEE TMI 2025, 44(12):4811-4825. doi:10.1109/TMI.2025.3584468
MED-NCA. Medical Image Analysis 2025, 103:103601.
MedSegDiffNCA. arXiv:2501.02447, 2025.
Ma et al. Topology-Preserving Retinal Vascular Segmentation via Sparse Persistent
  Homology and MoE Convolution. Pattern Recognition 2026, 179:113612.
MambaVesselNet. IEEE JBHI 2025. doi:10.1109/JBHI.2024.3517642
TA-Mamba. Multimedia Systems 2025, 31:182. doi:10.1007/s00530-025-01671-2
HM-Mamba. Entropy 2025, 27(8):862. doi:10.3390/e27080862
```
