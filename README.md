# 金属导向配位自组装分子笼与晶体海绵法（藤田诚 Makoto Fujita）

- **日期：** 2026-12-12 01:15（Asia/Shanghai）
- **学科：** 化学（Chemistry 轨道）
- **状态：** Open — formal statement, NOT proved
- **许可：** Apache-2.0

> 诚实边界：本仓所谓「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测**，也不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 不代表已完成证明。

## 1. 研究背景

超分子化学依靠可逆的非共价相互作用而非共价键来构筑结构。1990 年，藤田诚、
Jun Yazaki、小出克幸报道了大环多核配合物 `[(en)Pd(4,4'-bpy)]4(NO3)8`：四个
Pd(II) 位于正方形四角，在水中自组装，并能在空腔中识别有机客体（J. Am. Chem.
Soc. 112, 5645–5647 (1990)，DOI 10.1021/ja00170a042）。这是**金属导向（配位）
自组装**最早的范例之一：方向性金属—配体配位键驱动许多简单组分自发形成确定的、
离散的多边形或多面体，而不是统计混合物。

该原理由二维正方形扩展到三维容器：

- **M6L4 分子笼（1995）：** Fujita、Oguro、Miyazawa、Oka、Yamaguchi、Ogura 证明
  十个组分自组装为纳米级有机宿主框架（Nature 378, 469 (1995)）。{[Pd(en)]6L4}12+
  笼围出疏水空腔，可结合中性客体。
- **M24 六面体配位胶囊（1999）：** Takeda、Umemoto、Yamaguchi、Fujita 由 24 个
  组分组装出纳米级六面体配位胶囊（Nature 398, 794–796 (1999)）。
- **晶体海绵法（2013）：** Inokuma、Yoshioka、Ariyoshi、Arai、Hitora、Takada、
  Matsunaga、Rissanen、Fujita 用多孔配合物晶体吸附并有序排列难结晶客体，无需长出
  客体晶体即可在纳克—微克尺度完成 X 射线结构解析（Nature 495, 461–466 (2013)）。

藤田团队还报道了 M24L48、M30L60 等巨型阿基米德多面体，并把受限笼空间用作
「分子烧瓶」进行包封、形状选择性包结与受限反应。

**认可（非诺奖）：** 2018 年沃尔夫化学奖（与 Omar Yaghi 共享）、2019 年日本学士院
恩赐奖与日本学士院奖、2020 年科睿唯安引文桂冠奖（化学）、2023 年朝日奖、紫绶褒章。
藤田诚为东京大学与分子科学研究所（IMS）卓越教授。

## 2. 待解命题（形式化陈述）

本仓保留 Lean 4 占位 stub（`candidateStatement := True`）。研究层面的开放问题为：

1. 从金属—配体配位方向性与键强出发，建立可预测热力学自组装所得离散笼化学计量
   （M_nL_m）与拓扑（正方形、四面体、八面体、阿基米德多面体）的理论，而非经验
   试错发现。
2. 定量预测受限空腔中的主客体结合常数与选择性，包括疏水效应、溶剂化与尺寸/形状
   互补的作用。
3. 提炼功能多孔配合物（晶体海绵、受限笼反应器、药物/客体载体）的通用设计规则，
   平衡稳定性、孔隙率与客体交换。

## 3. 预期贡献

- 从配位第一性原理出发的通用、设计先行离散笼框架，减少经验试错。
- 可用于传感、分离与受限合成的主客体结合可靠计算预测。
- 功能多孔晶体与笼反应器的理性、可放大路线。

## 4. 局限与风险

- **邻近奖项已授：** 2025 化学奖（MOF，Kitagawa/Robson/Yaghi，延伸网状框架）；
  2016 化学奖（分子机器，Feringa/Stoddart/Tour）；1987 化学奖（超分子化学，
  Cram/Lehn/Pedersen）。本课题与这些传统相邻；离散有限笼与晶体海绵应用虽不同于延伸的
  MOF/COF 网络，但委员会重叠风险真实存在。
- 组装路径存在动力学捕获，热力学目标不总能达到，放大得到无缺陷大笼仍困难。
- 晶体海绵法受样品量与溶剂匹配限制，不能替代所有客体的常规晶体学。
- 本仓仅记录候选课题，不报告任何原创结果。

## 5. 关键资料（References）

1. Fujita M., Yazaki J., Ogura K. *Preparation of a macrocyclic polynuclear complex,
   [(en)Pd(4,4'-bpy)]4(NO3)8, which recognizes an organic molecule in aqueous media.*
   J. Am. Chem. Soc. **112**, 5645–5647 (1990). DOI: 10.1021/ja00170a042.
2. Fujita M., Oguro D., Miyazawa M., Oka H., Yamaguchi K., Ogura K. *Self-Assembly
   of Ten Molecules into Nanometer Sized Organic Host Framework.* Nature **378**, 469
   (1995).
3. Takeda N., Umemoto K., Yamaguchi K., Fujita M. *A Nanometre-Sized Hexahedral
   Coordination Capsule Assembled from 24 Components.* Nature **398**, 794–796 (1999).
4. Inokuma Y., Yoshioka S., Ariyoshi J., Arai T., Hitora Y., Takada K.,
   Matsunaga S., Rissanen K., Fujita M. *X-ray analysis on the nanogram to
   microgram scale using porous complexes（晶体海绵法）.* Nature **495**, 461–466 (2013).
5. 东京大学：藤田诚获 2018 年沃尔夫化学奖公告。
   https://www.u-tokyo.ac.jp/focus/en/articles/a_00591.html
6. 日本学士院：恩赐奖/学士院奖概要《晶体海绵法》。
   https://www.japan-acad.go.jp/pdf/youshi/109en/makoto_fujita.pdf
7. 分子科学研究所（IMS）藤田组年报（获奖列表）。
   https://www.ims.ac.jp/about/publication/ann_rev_2023/2023fujita.pdf
8. 藤田研究室研究页（分子多面体自组装）。
   http://fujitalab.t.u-tokyo.ac.jp/research_e/3_index_detail.php

## 6. 仓库结构

```
.
├── README.md            # 中文摘要（本文件）
├── README.en.md         # 英文摘要（章节逐条对齐）
├── Topic.lean          # Lean 4 开放命题占位 stub（sorry = 开放目标）
├── lakefile.toml       # Lake 构建配置，lean_lib = NobelDaily
├── lean-toolchain      # leanprover/lean4:v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md        # 0.1.0 中英双语初始条目
```

## 7. 许可

Apache-2.0。本仓为课题跟踪与形式化脚手架，不主张所引研究或任何奖项。
