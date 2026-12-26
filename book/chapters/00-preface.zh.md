# 前言

本书是植物基因组结构注释的学习笔记，与 gene-structure-annotation 仓库配套使用。正文沿着注释流程展开，逐一说明每一步要解决什么问题、为什么这样安排、有哪些常用工具，以及如何判断结果是否可靠。可运行的流程、阶段编号和验收等级仍以仓库文档为准，具体见 [`README.zh.md`](../../README.zh.md)、[`docs/ROADMAP.md`](../../docs/ROADMAP.md) 与 [`docs/EVALUATION.md`](../../docs/EVALUATION.md)。本书不改变仓库的默认路线。

![Structural annotation route](../../docs/figures/guide/structure_route_map_v2.png)

*图：本仓库的结构注释路线。从组装质控到交给 gene-function-annotation 的发布共六个阶段，标出每个阶段的默认工具和六条主分支（S1、S11、S2、S3、S13、S14）。按手头数据只选一条主分支。示意图，据 README（使用方法、分支路线、默认路线）为本仓库绘制；可编辑 SVG：[`structure_route_map_v2.svg`](../../docs/figures/guide/structure_route_map_v2.svg)。*

## 怎么读

第 1 章先交代基本概念。这一章说明什么是基因模型、证据分为哪几类、为什么要做 soft-mask，以及如何衡量注释质量。第 2 至 16 章对应主页目录的 15 个类型小节，每节独立成章。各章先给出主页对应小节的说明，再依次列出每个工具的论文、实验室、权威度与一句评价，最后附上这一步的评测证据。

第 17 至 20 章转向综合实践。第 17 章介绍结果可视化，第 18 章讨论如何按数据情况选择工具，第 19 章汇总常见问题和质控要点。第 20 章则借助 `examples/plant_sim/01_vitis_s1_s7/` 的葡萄教学实例，把完整流程演练一遍。书末的附录 A 为术语表，方便随时查阅。

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 出处与标注

书中每项表述均注明出处，对应带 DOI 的论文或本仓库中的文件。阅读时需区分两类来源。凡标为“作者摘要原句”的引文，仅代表工具作者在原论文摘要中的说法，不能视作独立结果；独立结果来自 G3PO（[doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)）、RGASP（[doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)）和 LRGASP（[doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)）这类评测论文。各工具的权威度和被引次数取自 OpenAlex（2026-11-25 取数）。高被引说明用的人多，不等于最准确。更细致的仓库流程中文讲解，可查阅 [`docs/zh/`](../../docs/zh/README.md)。
