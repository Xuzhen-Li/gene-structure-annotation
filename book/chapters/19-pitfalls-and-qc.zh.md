# 第 19 章 常见问题与质控

基因组结构注释的错误往往非常隐蔽。它们很少中断流程运行，却会在下游比较分析和直系同源推断中持续放大。本章依次梳理本仓库界定的边界与易错点、文献报道的典型注释缺陷，以及交付前应当逐项核查的质控清单。

## 19.1 仓库已列出的问题

动手注释之前，须先划清流程边界。本节汇总的问题均来自主页“基因组之外还需要的数据”一节与 `docs/EVALUATION.md`。就重复序列屏蔽而言，TE 库构建属于 TE-Lib 的任务，本仓库只用可信库执行 soft-mask。到了下游功能环节，功能标签（GO、KEGG、结构域、名称、NLR 和转录因子分类）均归属 gene-function-annotation。阅读蛋白分析工具的文档时，也要留心术语歧义：其中提到的 structure 通常指蛋白质三维结构，与这里讨论的基因模型概念不同。

区分字段定义与参考集门槛，能从源头减少误判。在结果分级与状态记录中，`grade=` 和 `status=` 是两个独立字段，不能混用。任何临时版本都不能视作 L1。选取近缘参考时，适用对象限定在同种、同品种或几乎相同的单倍型，并且须配有可信赖的人工 GFF。同科里随便选用的其他 GFF 不符合这一前提，不宜直接充当近缘参考。

判读质控指标时，切忌脱离背景机械删改。运行 BUSCO 评估前，保守谱系必须与目标物种的分类类群相匹配，并如实记录所用数据库版本为 odb10 还是 odb12，具体谱系信息见 `docs/LINEAGES.md`。compleasm 能提供有价值的对照，但不能自动替代 BUSCO。如果 BUSCO 报告的重复率偏高，背后原因很可能是组装保留了真实单倍型（S9），切忌仅为了压低重复率就去掉单倍型。运行 TSEBRA 后若发现基因数骤降，应当先完成 A5d 阶段的单外显子与多外显子比例检查，确认结构分布正常后再接受合并结果。

![Read-through chimeric RNA](../../figures/external/SCH_GSA_06_readthrough_chimeric_rna.png)

*图：RNA 聚合酶越过一个基因的末端继续转录到下一个基因，形成嵌合的通读转录本。图片：[Read-through chimeric RNA formation.svg](https://commons.wikimedia.org/wiki/File:Read-through_chimeric_RNA_formation.svg)，KaterynaVa，CC0，来自 Wikimedia Commons。*

## 19.2 文献中的问题

除流程自身的操作边界外，方法学文献还总结了基因注释中多类常见难题。嵌合基因在植物注释中十分常见。当相邻基因被错误合并为单一模型后，这类缺陷往往会随着后续工作沿用旧版注释而长期留存，而引入 Helixer 等机器学习预测工具则有助于发现这类错误（[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)）。在证据层面，仅靠 RNA 比对得到的转录本远远不够，注释工作仍须把证据预测与从头预测结合起来（[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)）。异构体注释的门槛同样很高：即便外显子本身找得很准，重建完整的转录本异构体依旧困难（[doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)）。借助长读长数据发现转录本时，读长和准确度往往比测序深度更重要（[doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)）。

![Common gene structure annotation errors versus true reference models](../../figures/external/GSA_19_S04_common_gene_structure_errors_vs_reference.png)

*图：基因结构注释中四类常见结构错误与正确参考模型对比，包括相邻基因错误融合（merged）、长内含子或组装断点导致的基因拆分（split）、短外显子或重复区覆盖导致的缺失外显子，以及 UTR 缺失或过度延伸。示意图，为本仓库绘制。*

非编码区域注释和上游组装冗余同样容易引入系统误差。小 RNA 注释就是典型例子。许多植物基因组中的 miRNA 注释结果存疑，根源常在于把 siRNA 当成了 miRNA，因此新标准要求提供重复实验和小 RNA 测序证据（[doi:10.1105/tpc.17.00851](https://doi.org/10.1105/tpc.17.00851)）。上游组装遗留的冗余问题也会直接波及注释结果：杂合区域在拼接时可能被组装两次，由此形成的重复单倍型片段既会破坏序列连续性，也会干扰注释（[doi:10.1093/bioinformatics/btaa025](https://doi.org/10.1093/bioinformatics/btaa025)）。这类问题应当在组装质控阶段解决，切忌留到注释完成后靠删减基因来补救。

注释偏差不会止步于注释文件本身。已有研究表明，采用不同注释来源，得到的直系同源分析结果会出现明显差异（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)）。为了确保比较分析的可重复性，研究者必须在论文的 METHODS 部分写明所采纳注释的来源与版本。下方两幅插图分别展示了 RefSeq 参考注释中嵌合错误的类群分布，以及 OMArk 在模拟缺陷蛋白组上对照 BUSCO 的评估表现。

![Chimeric mis-annotation distribution](../../figures/external/chimeric2025_fig1_distribution.png)

*图：RefSeq 参考注释中嵌合错误注释基因的分布，按无脊椎动物、植物和脊椎动物分组。引自 Bachler et al. 2025，《BMC Genomics》，图 1，[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)，CC BY 4.0，未作修改。*

![OMArk on simulated proteomes](../../figures/external/omark2024_fig3_simulated_proteomes.jpg)

*图：在模拟了不完整、错误序列、片段化和融合的蛋白组上，OMArk 的评估结果，完整度部分与 BUSCO 对照。引自 Nevers et al. 2025，《Nature Biotechnology》，图 3，[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)，CC BY 4.0，未作修改。*

## 19.3 质控清单

针对上述常见隐患，注释交付前需要建立覆盖组装、蛋白组、结构特征与目视核查的综合质控体系。单一指标很难捕获所有缺陷。完整的核查应当从注释前的基因组完整度起步，随后将蛋白组完整度与基因组结果交叉比对，再结合谱系一致性、污染筛查、单个蛋白可信度打分以及结构计数和外显子比例统计，最后对难点位点对照 RNA 和蛋白轨道做人工目视检查。下表汇总了各环节对应的检查工具、异常表现及文献出处。

| 检查 | 工具 | 出问题的表现 | 出处 |
|---|---|---|---|
| 注释前的基因组完整度 | BUSCO 基因组模式、compleasm | 缺失多：先修组装 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199)、[doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595) |
| 蛋白组完整度 | BUSCO 蛋白模式 | 低于基因组模式：有基因漏掉 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| 一致性与污染 | OMArk | 大量蛋白与谱系不一致，或出现污染物种 | [doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w) |
| 单个蛋白可信度 | PSAURON | 低分提示可疑蛋白 | [doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189) |
| 结构计数 | AGAT、gffread | 基因、mRNA、CDS 数与近缘物种差距大；GFF3 不合法 | [doi:10.12688/f1000research.23297.2](https://doi.org/10.12688/f1000research.23297.2)；AGAT [doi:10.5281/zenodo.3552717](https://doi.org/10.5281/zenodo.3552717) |
| 单外显子与多外显子比例 | A5d 阶段计数 | 合并后突变 | [doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)；`docs/TOOLS.md` |
| 难点位点目视检查 | JBrowse 2、GSAman、Apollo 3 | 对照 RNA 和蛋白轨道发现合并或拆分错误 | [doi:10.1186/s13059-023-02914-z](https://doi.org/10.1186/s13059-023-02914-z)、[doi:10.1016/j.xinn.2026.101471](https://doi.org/10.1016/j.xinn.2026.101471) |

完成上述核查后，放行仍须对照统一标准。各项指标对应的验收等级和门槛见 [`docs/EVALUATION.md`](../../docs/EVALUATION.md) 和 [`docs/EVALUATION_CHECKLIST.md`](../../docs/EVALUATION_CHECKLIST.md)。