# 附录 A 术语表

本附录汇总全书常用的结构注释术语。词条涵盖基因结构要素、注释格式规范、组装与重复序列处理、基因预测与整合，以及注释质量评估等常见概念。每项定义均标明出处，对应原始文献或配套文档，便于阅读各章时随时查检。

| 术语 | 含义 | 出处 |
|---|---|---|
| AED | 注释编辑距离，取值 0 到 1，用于衡量基因模型与证据的吻合程度，由 MAKER 采用。 | `README.md (MAKER2 entry and the AED idea entry in section 15)` |
| Ab initio prediction | 不依赖比对证据，仅利用统计模型从基因组序列预测基因。 | [doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9) |
| BUSCO | 通用单拷贝直系同源基因评估，用于报告特定谱系保守基因的完整（C）、重复（D）、片段（F）和缺失（M）情况。 | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| CDS | 编码区，指转录本中被翻译为蛋白的区段。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| Chimeric gene model | 两个或多个相邻基因被错误合并而成的单一基因模型。 | [doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w) |
| EVM | EVidenceModeler，将多种证据加权整合为一套共识基因。 | [doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7) |
| GFF3 | 用于描述基因组特征的制表符分隔格式，其特征类型遵循 Sequence Ontology。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| Haplotig | 来自另一单倍型且与已有区域重复的 contig。 | [doi:10.1093/bioinformatics/btaa025](https://doi.org/10.1093/bioinformatics/btaa025) |
| Isoform | 同一基因因外显子或末端差异而产生的多个转录本之一。 | [doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714) |
| Lift-over | 将已注释组装上的基因模型映射至另一组装。 | [doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016) |
| Soft-masking | 将重复碱基转为小写，使预测软件降低其权重而不删除序列。 | `examples/plant_sim/01_vitis_s1_s7/plan.md` |
| Sequence Ontology (SO) | 用于描述基因组注释各组成部分的受控词表。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| TE | 转座元件。大型植物基因组组装如今已能跨越转座子，它们构成重复序列的主体。 | [doi:10.1186/s13059-019-1905-y](https://doi.org/10.1186/s13059-019-1905-y) |
| UTR | 位于 mRNA 5' 端或 3' 端的非翻译区。 | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |

下图可与上表中的基因结构术语对照阅读。图中标出真核基因的启动子、增强子、5' 与 3' UTR、外显子及内含子，并呈现可变剪接产生的不同转录本（Isoform）及其编码的蛋白结构域。参照该图，可直观理解 GFF3 文件如何依据 Sequence Ontology (SO) 界定 CDS 与 UTR 等注释特征。

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*