# rnca-literature

视网膜血管断裂修复（rNCA 方向）的文献库。目标：**读文献 → 找 gap → 提出自己的方法**。

## 目录

```
rnca-literature/
├── README.md        本文件：怎么用、怎么填
├── papers.csv       主表，所有论文都在这里（用 Excel 打开也行）
└── gaps.md          idea / 疑问记录本，随手记，不要求完整
```

## papers.csv 每一列填什么

| 列 | 填什么 | 例子 |
|---|---|---|
| 分类 | 见下方 A~F | B-NCA家族 |
| 标题 | 论文全名 | Med-NCA: Robust and Lightweight Segmentation with NCA |
| 年份 | 发表年 | 2023 |
| venue | 会议/期刊简称 | IPMI |
| 论文链接 | arXiv 或 DOI 链接 | https://arxiv.org/abs/2302.03473 |
| 代码链接 | 官方 GitHub；没有就写「无」，没查到写「待查」 | https://github.com/... |
| 数据集 | 用的什么数据 | hippocampus, prostate |
| 指标 | 论文报的主要指标 | Dice |
| 一句话 | **用自己的话**说清它干了什么、跟我有什么关系（别抄摘要） | 先把全局信息在低分辨率上传一遍再分块分割，正好补 rNCA 只看得见 3×3 的短板 |
| 相关性 | 高 / 中 / 低 | 高 |
| 状态 | 未读 / 在读 / 已读 | 未读 |

## 分类

- **A-rNCA基准**：rNCA 本体，你的对照基准
- **B-NCA家族**：所有 NCA 变体（老师重点要的表）
- **C-精修与拓扑**：分割后处理、refinement、拓扑损失
- **D-图像生成I2I**：图像到图像翻译、扩散模型
- **E-血管分割基线**：这个任务上别人能到的水平
- **F-其他**：只被 rNCA 引用、关系不大的（数据/基础工具/无关领域）

## 怎么开 GitHub 仓库（第一次，10 分钟）

### 1. 网页上建
1. 打开 https://github.com 并登录
2. 右上角 `+` → **New repository**
3. Repository name 填 `rnca-literature`
4. 选 **Public**（私有也行，但老师看不了）
5. 勾选 **Add a README file**
6. 点 **Create repository**

### 2. 本地把文件推上去
先装 Git（https://git-scm.com/download/win），然后 PowerShell：

```powershell
git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"

cd C:\Users\zx\Documents\Trae-CN\temp_20261127_01
git clone https://github.com/你的用户名/rnca-literature.git
```

把本文件夹里的 `README.md`、`papers.csv`、`gaps.md` 复制进 `rnca-literature`，然后：

```powershell
cd rnca-literature
git add .
git commit -m "init: 文献表 v0"
git push
```

### 3. 以后每次读完论文
```powershell
git pull
# 改 papers.csv（加一行 / 把状态改成已读 / 填一句话）
git add papers.csv
git commit -m "add: Med-NCA"
git push
```

> 不想用命令行就装 **GitHub Desktop**，操作就是「打开文件夹 → 填 summary → Commit → Push」。

## 三条纪律

1. **不放 PDF**。仓库只放链接，PDF 放本地「论文」文件夹。仓库过大会很痛苦，也有版权问题。
2. **「一句话」必须自己写**。抄摘要等于没读；写不出来说明没读懂，标「在读」。
3. **读之前先填行，读之后补内容**。不然永远开始不了。

## 每周节奏（建议）

| 时间 | 做什么 |
|---|---|
| 周一 | 从 papers.csv 里挑 3 篇「未读 + 相关性高」，状态改「在读」 |
| 周三 | 读完补「一句话」「数据集」「指标」，状态改「已读」 |
| 周五 | 看 gaps.md，把本周想到的 idea 整理成 1 条，写清「依据哪篇 + 怎么验证」 |
| 汇报前 | 从 papers.csv 筛「已读」，按 B 类排成年份表，就是老师要的 NCA 演进表 |

## 汇报固定三段式（老师要求）

1. 完整讲一篇论文：动机 → idea → 具体方法 → 实验分析
2. 自己的实验情况
3. 接下来要做的几个 idea 点
