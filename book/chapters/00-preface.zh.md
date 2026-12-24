# 前言

本书是植物基因组结构注释的学习笔记，与 gene-structure-annotation 仓库配套，讲每一步做什么、为什么要做、有哪些工具、结果怎么判断。可运行的流程、阶段编号和验收等级仍以仓库为准（[`README.zh.md`](../../README.zh.md)、[`docs/ROADMAP.md`](../../docs/ROADMAP.md)、[`docs/EVALUATION.md`](../../docs/EVALUATION.md)）；本书不改变默认路线。

![Structural annotation route](../../docs/figures/guide/structure_route_map_v2.png)

*图：本仓库的结构注释路线。从组装质控到交给 gene-function-annotation 的发布共六个阶段，标出每个阶段的默认工具和六条主分支（S1、S11、S2、S3、S13、S14）。按手头数据只选一条主分支。示意图，据 README（使用方法、分支路线、默认路线）为本仓库绘制；可编辑 SVG：[`structure_route_map_v2.svg`](../../docs/figures/guide/structure_route_map_v2.svg)。*

## 怎么读

- 第 1 章讲概念：什么是基因模型、证据有哪几类、为什么要 soft-mask、质量怎么衡量。
- 第 2 至 16 章对应主页目录的 15 个类型小节，一节一章。每章先给出主页该节的说明，再列出每个工具的论文、实验室、权威度和一句评价，最后是这一步的评测证据。
- 第 17 章讲可视化，第 18 章讲按数据情况选工具，第 19 章汇总常见问题和质控，第 20 章用 `examples/plant_sim/01_vitis_s1_s7/` 的葡萄教学例子走一遍。
- 附录 A 是术语表。

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 出处与标注

每个说法都引用带 DOI 的论文或本仓库中的文件。标为“作者摘要原句”的引文是工具作者在自己摘要中的说法，不是独立结果；独立结果来自 G3PO（[doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)）、RGASP（[doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)）和 LRGASP（[doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)）这类评测论文。权威度和被引次数取自 OpenAlex（2026-11-25 取数）；被引多说明用的人多，不等于最准确。更细的仓库流程中文讲解见 [`docs/zh/`](../../docs/zh/README.md)。
