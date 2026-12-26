# 第 1 章 概念与原理

## 1.1 结构注释产出什么

在已组装的基因组序列上，结构注释负责定位基因，将各元件坐标写成 GFF3 文件，并给出预测蛋白序列（见主页“概述”）。基因模型本身呈层级结构。一个基因包含一个或多个转录本（mRNA），每条转录本由外显子、编码区（CDS）和非翻译区（UTR）共同组成。这些结构部件的命名出自 Sequence Ontology，它是专门描述基因组注释各组成部分的受控词表，从而让数据交换与自动推理得以实现（[doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44)）。功能层（GO、KEGG 与名称）由姊妹仓库 gene-function-annotation 负责处理（见主页“概述”）。

![Gene model and GFF3 rows](../../docs/figures/guide/structure_gene_model_gff3_v2.png)

*图：基因模型是一个层级结构：一个基因，含一个或多个转录本（mRNA），外显子由 UTR 和 CDS 片段组成。下方表格把同一个模型写成 GFF3 行，用 `ID` 与 `Parent` 相连，并标出 CDS 的 phase。坐标为演示用，不是真实位点；示意图，为本仓库绘制。*

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![Open reading frame](../../figures/external/SCH_GSA_03_open_reading_frame_orf.png)

*图：开放阅读框从起始到终止，图中分别画出 DNA 上和转录、剪接后 RNA 上的位置。图片：[DNA ORF.png](https://commons.wikimedia.org/wiki/File:DNA_ORF.png)，National Human Genome Research Institute，公有领域，来自 Wikimedia Commons。*

## 1.2 植物基因组为什么难

植物基因组通常规模庞大、转座子富集且常为多倍体，但现有注释软件大多在模式生物上开发，缺乏广泛评测（[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)）。结构注释中的错误会不断扩散。一项针对 30 个新近注释基因组的调查确认了 605 个嵌合基因模型，即相邻基因被错误合并为单一基因，且多数案例出现在无脊椎动物与植物中（[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)）。不同注释来源同样会改变下游分析结论。对同一批基因组分别采用四种注释来源时，所得的直系同源推断结果呈现出明显差异（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)）。

![Chimeric mis-annotation distribution](../../figures/external/chimeric2025_fig1_distribution.png)

*图：RefSeq 参考注释中嵌合错误注释基因的分布，按无脊椎动物、植物和脊椎动物分组。引自 Bachler et al. 2025，《BMC Genomics》，图 1，[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)，CC BY 4.0，未作修改。*

![Read-through chimeric RNA](../../figures/external/SCH_GSA_06_readthrough_chimeric_rna.png)

*图：RNA 聚合酶越过一个基因的末端继续转录到下一个基因，形成嵌合的通读转录本。图片：[Read-through chimeric RNA formation.svg](https://commons.wikimedia.org/wiki/File:Read-through_chimeric_RNA_formation.svg)，KaterynaVa，CC0，来自 Wikimedia Commons。*

![Frederick Sanger](../../figures/external/P_sanger_nlm.jpg)

*图：弗雷德里克·桑格（Frederick Sanger），蛋白质和 DNA 测序方法的开创者。图片：[Frederick Sanger2.jpg](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg)，Unknown author, U.S. National Library of Medicine，公有领域，来自 Wikimedia Commons。*

![Christiane Nüsslein-Volhard](../../figures/external/P_nussleinvolhard_2018.jpg)

*图：克里斯蒂安娜·纽斯林-沃尔哈德（Christiane Nüsslein-Volhard），她在模式生物中的遗传筛选影响了基因研究的方式。图片：[Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg)，OIST，CC BY 2.0，来自 Wikimedia Commons。*

## 1.3 证据的种类

外部比对证据分为转录本与蛋白两类。在转录本层面，短读长 RNA-seq 需先比对到基因组再组装成转录本，长读长则可直接给出全长异构体；RGASP 评测表明，多数工具能找准外显子，但组装完整异构体仍是主要难点（[doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)）。蛋白证据通过剪接比对把近缘物种的蛋白映射到基因组上，miniprot 作者称其运行速度比旧工具快数十倍且准确度相当（[doi:10.1093/bioinformatics/btad014](https://doi.org/10.1093/bioinformatics/btad014)）。

以 AUGUSTUS 和 GeneMark 系列为代表的从头预测工具依靠统计模型从基因组自身学习基因结构，但独立的 G3PO 评测发现，在草图组装上从头预测基因结构非常困难（[doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)）。深度学习提供了另一条序列预测路径。Helixer 和 Tiberius 将神经网络与隐马尔可夫模型结合，其中 Helixer 提供真菌、植物、脊椎和无脊椎动物的预训练模型，不需要 RNA-seq（[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)）；Tiberius 则在哺乳动物上训练和测试（[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)）。

Liftoff 在同种或近缘物种的组装之间映射基因（[doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016)），LiftOn 则加入蛋白比对，可将注释映射到亲缘更远的物种（[doi:10.1101/gr.279620.124](https://doi.org/10.1101/gr.279620.124)）。这类方法统称为近缘注释转移。

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![Five evidence classes for gene structure annotation](../../figures/external/GSA_01_S07_five_evidence_classes_gene_locus.png)

*图：真核生物基因结构注释的五类主要证据（转录本剪接比对、同源蛋白编码区比对、从头隐马尔可夫模型预测、DNA 语言模型与深度学习剪接评分、参考注释迁移）在同一三外显子位点上的坐标对应关系。示意图，为本仓库绘制。*

## 1.4 重复序列的 soft-mask

在运行基因预测前，若不标记重复序列和转座子，注释结果便会产生假基因。屏蔽环节采用 soft-mask 方式。该方法将重复区段的碱基写成小写，使预测软件得以降低其权重而不删除原有序列。本仓库使用 TE-Lib 构建的可信 TE 库实施屏蔽，整个预处理阶段仅做 soft-mask，在运行 BRAKER 和 GALBA 前绝不做 hard-mask。统计所得的 soft-mask 比例只衡量基因组与该库的相似程度，不能等同于基因组的 TE 百分比（见 `examples/plant_sim/01_vitis_s1_s7/plan.md` 与 `env.snippet`）。

![Unmasked versus masked genome](../../figures/external/GSA_03_softmask_effect_aps2023_fig5_unmasked_vs_masked.jpg)

*图：鹅掌楸未屏蔽与屏蔽基因组的转录本数对比，附 RNA reads、两种基因组上的预测和 LTR 元件轨道。引自 Vuruputoor et al. 2023，《Applications in Plant Sciences》，图 5，[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)，CC BY 4.0，未作修改。*

![Soft-masking versus hard-masking in gene prediction](../../figures/external/GSA_01_S08_soft_vs_hard_masking_gene_prediction.png)

*图：重复序列硬屏蔽（NNNN）与软屏蔽（小写 acgt）对基因结构预测的影响对比。硬屏蔽会遮蔽外显子边缘与剪接位点导致模型截断；软屏蔽在降低转座子区域预测权重的同时保留序列信息，维持基因边界完整。示意图，为本仓库绘制。*

## 1.5 合并证据

单一证据难以支撑高质量注释。一项在五个植物基因组上比较 BRAKER 与 MAKER 的研究发现，仅靠 RNA 比对得到的转录本并不足够，建议把证据预测与从头预测结合起来（[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)）。在多源整合策略中，EVidenceModeler 对全部证据做加权共识，作者称其结果在水稻和人类基因组上接近人工校对的质量（[doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7)）。BRAKER3 同时利用 RNA-seq 和蛋白库，在 11 个基因组上的表现优于 BRAKER1、BRAKER2、MAKER2、Funannotate 和 FINDER（[doi:10.1101/gr.278090.123](https://doi.org/10.1101/gr.278090.123)）。

## 1.6 质量怎么衡量

评估完整度时，BUSCO 和 compleasm 通过统计保守单拷贝基因衡量覆盖情况，compleasm 称在人类组装上比 BUSCO 快 14 倍（[doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595)）。在此基础上，OMArk 还会检查基因集与近缘物种的一致性并报告污染（[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)），PSAURON 则为每个蛋白打分，判断其作为真实编码序列的可能性（[doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189)）。本仓库的验收等级（L0、L1、L2）见 [`docs/EVALUATION.md`](../../docs/EVALUATION.md)。

![Sensitivity and specificity at base, exon and gene levels](../../figures/external/GSA_01_S09_sensitivity_specificity_base_exon_gene.png)

*图：基因结构注释评估在碱基、外显子与基因三个层级上的灵敏度（Sn）与特异度（Sp）定义对比。碱基层级允许部分重叠，外显子层级要求 5' 与 3' 边界完全精确，基因层级要求整条转录本的全部外显子与剪接位点完全一致。示意图，为本仓库绘制。*

## 1.7 命名

基因编号与名称遵循社区规则。就葡萄而言，国际葡萄基因组计划已经建立了统一的命名体系（[doi:10.1186/1471-2164-15-1077](https://doi.org/10.1186/1471-2164-15-1077)）。
