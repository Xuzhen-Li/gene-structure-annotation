# 附录 A 术语表

| 术语 | 含义 | 出处 |
|---|---|---|
| AED | 注释编辑距离，0 到 1 的分数，表示基因模型与证据的吻合程度，MAKER 使用。 | `README.md (MAKER2 entry and the AED idea entry in section 15)` |
| Ab initio prediction | 不依赖比对证据、仅用统计模型从基因组序列预测基因。 | [doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9) |
| BUSCO | 通用单拷贝直系同源基因评估；报告某谱系保守基因的完整（C）、重复（D）、片段（F）和缺失（M）。 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| CDS | 编码区：转录本中被翻译成蛋白的部分。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| Chimeric gene model | 两个或多个相邻基因被错误合并成一个模型。 | [doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w) |
| EVM | EVidenceModeler：把多种证据加权合成一套共识基因。 | [doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7) |
| GFF3 | 描述基因组特征的制表符分隔格式；特征类型遵循 Sequence Ontology。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| Haplotig | 来自另一单倍型、与已有区域重复的 contig。 | [doi:10.1093/bioinformatics/btaa025](https://doi.org/10.1093/bioinformatics/btaa025) |
| Isoform | 同一基因因外显子或末端不同而产生的多个转录本之一。 | [doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714) |
| Lift-over | 把已注释组装上的基因模型映射到另一个组装。 | [doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016) |
| Soft-masking | 把重复碱基写成小写，使预测软件降低其权重而不删除序列。 | `examples/plant_sim/01_vitis_s1_s7/plan.md` |
| Sequence Ontology (SO) | 描述基因组注释各部分的受控词表。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| TE | 转座元件；大型植物基因组的组装如今能跨越转座子，它们构成重复序列的主体。 | [doi:10.1186/s13059-019-1905-y](https://doi.org/10.1186/s13059-019-1905-y) |
| UTR | mRNA 5 端或 3 端的非翻译区。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*
