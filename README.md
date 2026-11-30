# rnca-literature

视网膜血管断裂修复（rNCA 方向）的文献库。目标：**读文献 → 找 gap → 提出自己的方法**。

## 目录

```
rnca-literature/
├── README.md        本文件：怎么用、怎么读、怎么填
├── papers.csv       主表，所有论文（Excel / VS Code 都能开）
├── nca_family.csv   NCA 家族演进表（按年份，汇报时直接用）
├── vessel_baselines.csv  血管分割 baseline 对照表
└── gaps.md          idea 与疑问记录本
```

## papers.csv 每一列

| 列 | 谁来填 | 填什么 |
|---|---|---|
| 分类 | 已填 | A-rNCA基准 / B-NCA家族 / C-精修与拓扑 / D-图像生成I2I / E-血管分割基线 / F-基础模型 / G-长程与Mamba |
| 标题 | 已填 | 论文全名 |
| 年份 | 已填 | 发表年 |
| venue | 已填 | 会议/期刊简称（TMI、MICCAI、CVPR…） |
| **等级** | 已填 | 顶刊 / 顶会 / 良好 / 一般 / 存疑（老师要求：只看好的） |
| **建议** | 已填 | 必读 / 已读（以后新增的再标选读 / 不读） |
| 论文链接 | 已填 | arXiv 或 DOI |
| **代码链接** | 部分「待查」 | 官方 GitHub；没有写「无」 |
| 数据集 | 已填 | 用的什么数据 |
| 指标 | 已填 | 论文报的主要指标 |
| **一句话** | **你填** | 自己写：它干了什么 + 跟我有什么关系 |
| 相关性 | 已填 | 高 / 中 / 低 |
| **状态** | **你填** | 未读 / 在读 / 已读 |

**你现在只需要动三个东西**：`一句话`、`代码链接(待查的)`、`状态`。其余都填好了。

当前统计：25 篇 —— 必读 24 ｜ 可选 1 ｜ 状态已读 8（rNCA、Growing NCA、Med-NCA、clDice、Skeleton Recall、U-Net、Serp-Mamba、Dilated Conv 2016）。
分类：A-rNCA基准 1 ｜ B-NCA家族 6 ｜ C-精修与拓扑 6 ｜ D-图像生成I2I 4 ｜ E-血管分割基线 4 ｜ F-基础模型 1 ｜ G-长程与Mamba 3。
NCA 家族演进表见 `nca_family.csv`：23 条（含 μNCA、DyNCA、M3D-NCA、NoiseNCA、NCA-Morph、NCAdapt）。

### 文献来源（老师问起时用这个）

| 来源 | 篇数 | 说明 |
|---|---|---|
| rNCA 参考文献 | 6 | Growing NCA、GoalNCA、Med-NCA、M3D-NCA、NCAdapt、Diff-NCA（从 46 条参考文献里逐条追出） |
| 按任务补的 | 19 | 精修/拓扑 6、I2I 生成 4、血管 baseline 4、长程 3、rNCA 本体 1、基础模型 1（DINOv2，Work 2 部件） |

已从主表移除、只在 `nca_family.csv` 里保留的：NCA 综述、μNCA、DyNCA、NoiseNCA、CAX、NCA-Morph、VNCA、MedSegDiffNCA、OctreeNCA、预测不确定性、MED-NCA 期刊扩展版。
另移除：CRF 类、2019-2021 旧精修方法、LDM/DDIM/ControlNet/CycleGAN/MedSegDiff、CE-Net、Spline refinement、VesselMamba、MambaVesselNet、TA-Mamba、Multi-scale Vision Mamba-UNet、RetSAM。需要时按名字找回来。
（上述只是从 `papers.csv` 主表里撤掉，**家族演进信息仍完整保留在 `nca_family.csv`**，那里按年份排。）

### 等级规则（老师的要求）

- **顶刊**：TMI、MIA、TPAMI、TIP、Nature Methods、npj 系列、Distill
- **顶会**：CVPR、ICCV、ECCV、NeurIPS、ICLR、MICCAI、IPMI、MIDL、WACV
- **良好**：BMVC、ALIFE、ICPR、ECCVW、ShapeMI、Plant Phenomics
- **一般**：只有 arXiv 没有正式发表
- **存疑**：SSRN、预印本平台 → **不读**

判断方法：论文页面上看 `Published in:` 或 `Journal:`；只有 arXiv 编号就是预印本，先放「一般」。

---

## 怎么读（三遍法）

### 第一遍：5 分钟，决定要不要读
只看 4 个地方：**标题 → 摘要 → 图 1 → 结论最后一段**。
问自己一句：*它和"修断裂/保持连通"有关系吗？* 没关系就标「不读」，别浪费时间。

### 第二遍：20 分钟，回答 6 个问题
1. **动机**：它认为现有方法哪里不行？（通常在 Intro 倒数第二段）
2. **做法**：核心结构是什么？用 3 句话讲给自己听，讲不出来就是没懂。
3. **怎么训练**：损失函数是什么？输入输出是什么？
4. **怎么证明有效**：什么数据集、什么指标、比谁高了多少？（直接看主表）
5. **局限**：作者自己承认什么做不了？（经常在 Discussion / Limitation）
6. **和我有什么关系**：能替换我哪个模块？能当我哪个对照？能给我什么 idea？

第 6 问的答案，就是 `papers.csv` 的「一句话」；写到 `gaps.md` 里就是 idea 草稿。

### 第三遍：30 分钟，只对"要用"的论文
只有当你**要复现它、或要把它的模块搬进自己方法**时才做：对着代码读方法部分，把关键公式抄到笔记里。

### 记不住就记这 5 行（复制到 gaps.md）

```
标题：
动机（它认为谁不行）：
做法（3 句话）：
结果（数据集 + 指标 + 涨多少）：
我能用它做什么：
```

---

## 每周节奏

| 时间 | 做什么 |
|---|---|
| 周一 | 筛 `建议=必读` 且 `状态=未读`，挑 3 篇，改「在读」 |
| 周二~周四 | 每天 1 篇：第一遍→第二遍，补「一句话」，改「已读」 |
| 周五 | 整理 `gaps.md`，留 1 条最想做的 idea，写清「依据 + 怎么验证」 |
| 汇报前 | 筛 `分类=B-NCA家族` + `状态=已读`，按年份排，就是老师要的 NCA 演进表 |

## 提交（Push）三步

```powershell
cd C:\Users\zx\Documents\Trae-CN\temp_20261127_01\rnca-literature
git add .
git commit -m "add: 读完 Med-NCA"
git push
```

## 三条纪律

1. **不放 PDF**，只放链接。
2. **「一句话」必须自己写**，抄摘要等于没读。
3. **没读懂就标「在读」**，别硬写「已读」。

## 汇报固定三段式（老师要求）

1. 完整讲一篇论文：动机 → idea → 方法 → 实验
2. 自己的实验情况
3. 接下来要做的几个 idea 点
