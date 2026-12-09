# BnSeedDB v0.2

**在线访问**：<https://peiyufeng695.github.io/BnSeedDB-atlas/>

**甘蓝型油菜（Brassica napus, cv. ZS11）种子发育共表达图谱 · 14–64 DAF**

一个可离线打开的静态数据库：不需要服务器、不需要联网，双击 `index.html` 即可使用。

---

## 功能

| 功能 | 说明 |
|---|---|
| 基因查询 | 输入 ZS11 基因 ID（前缀匹配），返回模块、kME、GS；也可直接输入 Darmor ID 反查 |
| 家族查询 | 输入 `WRI1`、`OLE1`、`DGAT1` 等，列出该家族全部 A/C 拷贝 |
| 模块查询 | 输入 `brown`、`blue` 等，显示模块规模、r 值、特征值曲线与前 30 个 hub |
| 发育轨迹 | 油基因显示 26 个时间点的实测曲线；其他基因显示所属模块的特征值曲线 |
| 导出 | 任意结果表一键导出 TSV |
| 方法说明 | 页面上直接写明参数与已知边界 |

## 数据层

| 文件 | 内容 | 规模 |
|---|---|---|
| `data/genes_kme_gs.tsv` | 基因、模块、kME、p、GS、p | 66,682 行 |
| `data/genes.json` | 同上，JSON 格式，供程序调用 | 2.7 MB |
| `data/module_genes.tsv` | 三组织 × 基因 × 模块（含 kME/GS） | 200,046 行 |
| `data/oil_genes.tsv` | 18 家族 82 拷贝 | 82 行 |
| `data/modules.tsv` | 三组织模块汇总与 r | 57 行 |
| `data/motif_enrichment.tsv` | 启动子元件富集（8 模块 × 6 motif） | 48 行 |
| `data/homoeolog_oil_summary.tsv` | 17 个油基因家族的同源协同 | 17 行 |
| `data/ST8_homoeolog_pairs.tsv` | 1:1 同源对（Tan et al. 2022） | 27,689 行 |
| `data/family_corr_rcs.tsv` | 家族层面去趋势后相关 | 153 对 |
| `data/zs11_darmor_gene_map.tsv` | ZS11 ↔ Darmor 基因对照（RBH） | 61,293 对 |

> `module_genes.tsv`（约 8 MB）默认不放进 GitHub Pages 包，需要时从本目录取，或上传到 Zenodo。
>
> **Darmor 映射说明**：`zs11_darmor_gene_map.tsv` 由 diamond 双向最优比对（reciprocal best hits）生成，覆盖 66,682 个种子网络基因中的 45,640 个（68.4%），中位一致度 100%。**这是序列最优匹配，未经共线性验证**，一对多与缺失均属正常，不能当作官方 1:1 直系同源表使用。

## 程序化访问

```python
import json, csv

db = json.load(open("data/genes.json"))
db["BnaA07G0188000ZS"]      # -> ["brown", 0.895, -0.82]

rows = list(csv.DictReader(open("data/genes_kme_gs.tsv"), delimiter="\t"))
```

```r
kme <- read.delim("data/genes_kme_gs.tsv")
subset(kme, module == "black" & abs(kME) > 0.8)
```

## 部署（已完成）

本站已部署于 GitHub Pages：<https://peiyufeng695.github.io/BnSeedDB-atlas/>

如需重新部署或迁移：建 Public 仓库 → 上传本目录内容（`index.html` 必须在根目录）→ Settings → Pages → 选 `main` / `(root)` → 等 1–3 分钟。

## 数据来源与边界

- 表达矩阵：BnTIR ZS11 发育转录组（Song et al. 2023），66,682 基因 × 91 样本；
- eQTL / TWAS / 同源对：Tan et al., *Genome Biology* 2022, 23:233 补充材料；
- 单细胞：拟南芥角果图谱（GSE226097），仅用于一致性旁证，**未纳入本库的定量层**。

**已知边界（必须向使用者说明）**：
1. 单品种（ZS11），无群体层，不能用于品种间比较；
2. 每个时间点仅 1 个样本，无生物学重复；
3. 模块基于 power = 4 的软阈值，模块划分对参数敏感（turquoise 占 42% 基因）；
4. 旧版"亚基因组平均"偏倚已被配对分析取代，库中不提供旧值。

## 许可与引用

- 数据：CC BY 4.0；代码：MIT
- 引用：见 `CITATION.cff`，或引用随附论文
