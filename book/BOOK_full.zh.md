# 《植物基因结构注释学习笔记：以葡萄为例》

# 前言

本书是植物基因组结构注释的学习笔记，与 gene-structure-annotation 仓库配套使用。正文沿着注释流程展开，逐一说明每一步要解决什么问题、为什么这样安排、有哪些常用工具，以及如何判断结果是否可靠。可运行的流程、阶段编号和验收等级仍以仓库文档为准，具体见 [`README.zh.md`](../README.zh.md)、[`docs/ROADMAP.md`](../docs/ROADMAP.md) 与 [`docs/EVALUATION.md`](../docs/EVALUATION.md)。本书不改变仓库的默认路线。

![Structural annotation route](../docs/figures/guide/structure_route_map_v2.png)

*图：本仓库的结构注释路线。从组装质控到交给 gene-function-annotation 的发布共六个阶段，标出每个阶段的默认工具和六条主分支（S1、S11、S2、S3、S13、S14）。按手头数据只选一条主分支。示意图，据 README（使用方法、分支路线、默认路线）为本仓库绘制；可编辑 SVG：[`structure_route_map_v2.svg`](../docs/figures/guide/structure_route_map_v2.svg)。*

## 怎么读

第 1 章先交代基本概念。这一章说明什么是基因模型、证据分为哪几类、为什么要做 soft-mask，以及如何衡量注释质量。第 2 至 16 章对应主页目录的 15 个类型小节，每节独立成章。各章先给出主页对应小节的说明，再依次列出每个工具的论文、实验室、权威度与一句评价，最后附上这一步的评测证据。

第 17 至 20 章转向综合实践。第 17 章介绍结果可视化，第 18 章讨论如何按数据情况选择工具，第 19 章汇总常见问题和质控要点。第 20 章则借助 `examples/plant_sim/01_vitis_s1_s7/` 的葡萄教学实例，把完整流程演练一遍。书末的附录 A 为术语表，方便随时查阅。

![Grapevine](../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 出处与标注

书中每项表述均注明出处，对应带 DOI 的论文或本仓库中的文件。阅读时需区分两类来源。凡标为“作者摘要原句”的引文，仅代表工具作者在原论文摘要中的说法，不能视作独立结果；独立结果来自 G3PO（[doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)）、RGASP（[doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)）和 LRGASP（[doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)）这类评测论文。各工具的权威度和被引次数取自 OpenAlex（2026-11-25 取数）。高被引说明用的人多，不等于最准确。更细致的仓库流程中文讲解，可查阅 [`docs/zh/`](../docs/zh/README.md)。


# 第 1 章 概念与原理

## 1.1 结构注释产出什么

在已组装的基因组序列上，结构注释负责定位基因，将各元件坐标写成 GFF3 文件，并给出预测蛋白序列（见主页“概述”）。基因模型本身呈层级结构。一个基因包含一个或多个转录本（mRNA），每条转录本由外显子、编码区（CDS）和非翻译区（UTR）共同组成。这些结构部件的命名出自 Sequence Ontology，它是专门描述基因组注释各组成部分的受控词表，从而让数据交换与自动推理得以实现（[doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44)）。功能层（GO、KEGG 与名称）由姊妹仓库 gene-function-annotation 负责处理（见主页“概述”）。

![Gene model and GFF3 rows](../docs/figures/guide/structure_gene_model_gff3_v2.png)

*图：基因模型是一个层级结构：一个基因，含一个或多个转录本（mRNA），外显子由 UTR 和 CDS 片段组成。下方表格把同一个模型写成 GFF3 行，用 `ID` 与 `Parent` 相连，并标出 CDS 的 phase。坐标为演示用，不是真实位点；示意图，为本仓库绘制。*

![Eukaryotic gene structure](../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![Open reading frame](../figures/external/SCH_GSA_03_open_reading_frame_orf.png)

*图：开放阅读框从起始到终止，图中分别画出 DNA 上和转录、剪接后 RNA 上的位置。图片：[DNA ORF.png](https://commons.wikimedia.org/wiki/File:DNA_ORF.png)，National Human Genome Research Institute，公有领域，来自 Wikimedia Commons。*

## 1.2 植物基因组为什么难

植物基因组通常规模庞大、转座子富集且常为多倍体，但现有注释软件大多在模式生物上开发，缺乏广泛评测（[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)）。结构注释中的错误会不断扩散。一项针对 30 个新近注释基因组的调查确认了 605 个嵌合基因模型，即相邻基因被错误合并为单一基因，且多数案例出现在无脊椎动物与植物中（[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)）。不同注释来源同样会改变下游分析结论。对同一批基因组分别采用四种注释来源时，所得的直系同源推断结果呈现出明显差异（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)）。

![Chimeric mis-annotation distribution](../figures/external/chimeric2025_fig1_distribution.png)

*图：RefSeq 参考注释中嵌合错误注释基因的分布，按无脊椎动物、植物和脊椎动物分组。引自 Bachler et al. 2025，《BMC Genomics》，图 1，[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)，CC BY 4.0，未作修改。*

![Read-through chimeric RNA](../figures/external/SCH_GSA_06_readthrough_chimeric_rna.png)

*图：RNA 聚合酶越过一个基因的末端继续转录到下一个基因，形成嵌合的通读转录本。图片：[Read-through chimeric RNA formation.svg](https://commons.wikimedia.org/wiki/File:Read-through_chimeric_RNA_formation.svg)，KaterynaVa，CC0，来自 Wikimedia Commons。*

![Frederick Sanger](../figures/external/P_sanger_nlm.jpg)

*图：弗雷德里克·桑格（Frederick Sanger），蛋白质和 DNA 测序方法的开创者。图片：[Frederick Sanger2.jpg](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg)，Unknown author, U.S. National Library of Medicine，公有领域，来自 Wikimedia Commons。*

![Christiane Nüsslein-Volhard](../figures/external/P_nussleinvolhard_2018.jpg)

*图：克里斯蒂安娜·纽斯林-沃尔哈德（Christiane Nüsslein-Volhard），她在模式生物中的遗传筛选影响了基因研究的方式。图片：[Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg)，OIST，CC BY 2.0，来自 Wikimedia Commons。*

## 1.3 证据的种类

外部比对证据分为转录本与蛋白两类。在转录本层面，短读长 RNA-seq 需先比对到基因组再组装成转录本，长读长则可直接给出全长异构体；RGASP 评测表明，多数工具能找准外显子，但组装完整异构体仍是主要难点（[doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)）。蛋白证据通过剪接比对把近缘物种的蛋白映射到基因组上，miniprot 作者称其运行速度比旧工具快数十倍且准确度相当（[doi:10.1093/bioinformatics/btad014](https://doi.org/10.1093/bioinformatics/btad014)）。

以 AUGUSTUS 和 GeneMark 系列为代表的从头预测工具依靠统计模型从基因组自身学习基因结构，但独立的 G3PO 评测发现，在草图组装上从头预测基因结构非常困难（[doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)）。深度学习提供了另一条序列预测路径。Helixer 和 Tiberius 将神经网络与隐马尔可夫模型结合，其中 Helixer 提供真菌、植物、脊椎和无脊椎动物的预训练模型，不需要 RNA-seq（[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)）；Tiberius 则在哺乳动物上训练和测试（[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)）。

Liftoff 在同种或近缘物种的组装之间映射基因（[doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016)），LiftOn 则加入蛋白比对，可将注释映射到亲缘更远的物种（[doi:10.1101/gr.279620.124](https://doi.org/10.1101/gr.279620.124)）。这类方法统称为近缘注释转移。

![DNA to protein or ncRNA](../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![Five evidence classes for gene structure annotation](../figures/external/GSA_01_S07_five_evidence_classes_gene_locus.png)

*图：真核生物基因结构注释的五类主要证据（转录本剪接比对、同源蛋白编码区比对、从头隐马尔可夫模型预测、DNA 语言模型与深度学习剪接评分、参考注释迁移）在同一三外显子位点上的坐标对应关系。示意图，为本仓库绘制。*

## 1.4 重复序列的 soft-mask

在运行基因预测前，若不标记重复序列和转座子，注释结果便会产生假基因。屏蔽环节采用 soft-mask 方式。该方法将重复区段的碱基写成小写，使预测软件得以降低其权重而不删除原有序列。本仓库使用 TE-Lib 构建的可信 TE 库实施屏蔽，整个预处理阶段仅做 soft-mask，在运行 BRAKER 和 GALBA 前绝不做 hard-mask。统计所得的 soft-mask 比例只衡量基因组与该库的相似程度，不能等同于基因组的 TE 百分比（见 `examples/plant_sim/01_vitis_s1_s7/plan.md` 与 `env.snippet`）。

![Unmasked versus masked genome](../figures/external/GSA_03_softmask_effect_aps2023_fig5_unmasked_vs_masked.jpg)

*图：鹅掌楸未屏蔽与屏蔽基因组的转录本数对比，附 RNA reads、两种基因组上的预测和 LTR 元件轨道。引自 Vuruputoor et al. 2023，《Applications in Plant Sciences》，图 5，[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)，CC BY 4.0，未作修改。*

![Soft-masking versus hard-masking in gene prediction](../figures/external/GSA_01_S08_soft_vs_hard_masking_gene_prediction.png)

*图：重复序列硬屏蔽（NNNN）与软屏蔽（小写 acgt）对基因结构预测的影响对比。硬屏蔽会遮蔽外显子边缘与剪接位点导致模型截断；软屏蔽在降低转座子区域预测权重的同时保留序列信息，维持基因边界完整。示意图，为本仓库绘制。*

## 1.5 合并证据

单一证据难以支撑高质量注释。一项在五个植物基因组上比较 BRAKER 与 MAKER 的研究发现，仅靠 RNA 比对得到的转录本并不足够，建议把证据预测与从头预测结合起来（[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)）。在多源整合策略中，EVidenceModeler 对全部证据做加权共识，作者称其结果在水稻和人类基因组上接近人工校对的质量（[doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7)）。BRAKER3 同时利用 RNA-seq 和蛋白库，在 11 个基因组上的表现优于 BRAKER1、BRAKER2、MAKER2、Funannotate 和 FINDER（[doi:10.1101/gr.278090.123](https://doi.org/10.1101/gr.278090.123)）。

## 1.6 质量怎么衡量

评估完整度时，BUSCO 和 compleasm 通过统计保守单拷贝基因衡量覆盖情况，compleasm 称在人类组装上比 BUSCO 快 14 倍（[doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595)）。在此基础上，OMArk 还会检查基因集与近缘物种的一致性并报告污染（[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)），PSAURON 则为每个蛋白打分，判断其作为真实编码序列的可能性（[doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189)）。本仓库的验收等级（L0、L1、L2）见 [`docs/EVALUATION.md`](../docs/EVALUATION.md)。

![Sensitivity and specificity at base, exon and gene levels](../figures/external/GSA_01_S09_sensitivity_specificity_base_exon_gene.png)

*图：基因结构注释评估在碱基、外显子与基因三个层级上的灵敏度（Sn）与特异度（Sp）定义对比。碱基层级允许部分重叠，外显子层级要求 5' 与 3' 边界完全精确，基因层级要求整条转录本的全部外显子与剪接位点完全一致。示意图，为本仓库绘制。*

## 1.7 命名

基因编号与名称遵循社区规则。就葡萄而言，国际葡萄基因组计划已经建立了统一的命名体系（[doi:10.1186/1471-2164-15-1077](https://doi.org/10.1186/1471-2164-15-1077)）。


# 第 2 章 组装与组装质控

本章对应仓库[主页第 1 节](../README.zh.md#section-1)，整合了该节说明、评测要点以及附有论文、实验室、权威度与评价信息的完整工具表，文中链接均指回主仓库。工作内容落在流程的 Asm0 与 Asm1 阶段，涵盖直接生成单倍型 FASTA 的组装软件，以及用于判断组装能否进入注释的质控工具。开展质控的基础输入是组装 FASTA。若需核查 k-mer 分布或碱基准确度，还应附上组装所用的测序读长。使用 BUSCO 时须选用与类群匹配的 lineage（见 `docs/LINEAGES.md`），各类分析情景的输入要求详见[按场景列出的数据需求](../README.zh.md#data-needs)。

组装前或组装刚完成时，先分析读长 k-mer 概况有助于掌握基因组的基本特征。这一组工具彼此互补。GenomeScope 2.0 / Smudgeplot 基于读长 k-mer 分布拟合多倍体感知混合模型，估算基因组大小、杂合度与倍性。KAT (K-mer Analysis Toolkit) 将测序读长与组装结果的 k-mer 频谱作对照，结合 GC 组成绘制拷贝数分布图，用于无参考条件下的 WGS 读长与从头组装质控。

进入序列拼接后，组装与挂载工具按数据类型和连续性目标相互替代，包括 hifiasm、Verkko、YaHS 与 RagTag。在常规 PacBio HiFi（含搭配 Hi-C、trio 或超长读长分型模式）条件下，默认使用 hifiasm 完成单倍型分型的从头组装。当具备超长 ONT 读长且目标是端粒到端粒（T2T）二倍体组装时，选用 Verkko 在组装图中结合 HiFi 与超长 ONT 读长。对于杂合基因组的主组装，进入注释前可先运行 purge_dups，按读段深度去除单倍型重复和重叠片段，在保持主组装完整性的同时降低杂合重复并提升连续性；作为其早期替代工具，Purge Haplotigs 同样利用覆盖度将等位 contig 移出二倍体主组装。挂载阶段同样按数据类型取舍。有 Hi-C 数据时用 YaHS 将 contig 挂载为染色体级别 scaffold；仅有近缘参考基因组时，才用 RagTag 完成基于参考的纠错、挂载（scaffolding）与补洞（patching）。

得到初步组装后，需联合一组互补工具评估准确度与完整性，涉及 Merqury、CRAQ、Inspector、GCI、compleasm、LTR Assembly Index (LAI)、QUAST 与 gfastats。单一指标无法反映全部组装缺陷。在碱基准确度与分型层面，Merqury 将组装中的 k-mer 与未组装的高准确度读长作比较，无需参考基因组即可计算碱基质量值（QV）、完整性与分型质量。基因空间完整性由 compleasm 负责评估，该工具基于 miniprot 重新实现了 BUSCO 并沿用同一套谱系数据集，在大型植物组装上速度更快且结果往往更准；在人类 T2T-CHM13 组装测试中，其运行速度为 BUSCO 的 14 倍，报告完整性为 99.6%（BUSCO 为 95.7%），接近 99.5% 的注释完整性。重复序列区的连续性则由 LTR Assembly Index (LAI) 补充衡量，该指标由 LTR_retriever 过滤出的高可信 LTR 反转录转座子集合计算，按组装中保留的完整 LTR 比例打分，在注释前与 BUSCO 互补使用。

![Assembly contiguity and gene structure completeness](../figures/external/GSA_02_S03_assembly_contiguity_gene_completeness.png)

*图：基因组组装连续性（Contig N50、Scaffold 缺口与断点）对基因完整度与 BUSCO 评估结果的影响。高连续性组装保留完整的四外显子基因；碎片化组装中的 NNNN 缺口、contig 断点与序列缺失会分别导致外显子截断、单基因拆分及基因缺失。示意图，为本仓库绘制。*

定位组装错误还需借助读长回贴信号。CRAQ 根据软剪切（clipped）读长比对结果做无参考评估，以单碱基分辨率检测局部与结构组装错误。Inspector 依靠长读长识别大尺度与小尺度组装错误，同时支持无参考碱基纠错。GCI（Genome Continuity Inspector）基于读长回贴在单碱基分辨率计算近完整组装的连续性得分，衡量组装接近 T2T 水平的程度。基础统计与汇总表则交由 gfastats 和 QUAST 生成。其中 gfastats 面向 FASTA/GFA 格式组装文件做快速统计与处理，QUAST 统计组装连续性与错误组装指标，并可选用参考基因组作比对。

组装在提交或注释前，还需配合运行污染与染色体末端核验工具，包括 NCBI FCS-GX、BlobToolKit、Tiara、tidk 与 quarTeT，五者彼此互补。提交 NCBI 前必须运行 FCS-GX，用以检测并剔除外源物种污染。被标记的 contig 仍需判定来源。BlobToolKit 通过交互式的 GC 含量、覆盖度与物种分类图识别并分离非目标序列，Tiara 利用深度学习将 contig 划分为核基因组、细胞器基因组或原核生物来源。确认 T2T 染色体两端的端粒则依靠 tidk 与 quarTeT。前者在组装序列上检索端粒重复序列并绘图，也能发现新的端粒重复单元；后者是涵盖基于参考的组装、补洞以及端粒与着丝粒识别的 T2T 分析工具包。下表汇集了本章全部工具，各条目的单句简介译自英文目录，英文原句见英文版 README。

![compleasm versus BUSCO](../docs/figures/catalog/08_compleasm_vs_busco.jpg)

*同一批组装上 compleasm 与 BUSCO 的表现对比（图 1）。 Huang 与 Li 2023，《Bioinformatics》图 1，doi:10.1093/bioinformatics/btad595，PMC10558035，CC BY。*

![Gene Myers](../figures/external/P_genemyers_ismb2014.jpg)

*图：吉恩·迈尔斯（Gene Myers），序列比对和基因组组装算法的研究者。图片：[Gene Myers ISMB 2014.jpg](https://commons.wikimedia.org/wiki/File:Gene_Myers_ISMB_2014.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*


![Merqury copy-number spectra](../figures/external/GSA_02_S04_merqury2020_fig1_spectra_cn_arabidopsis.jpg)

*图：拟南芥（Arabidopsis thaliana）各组装的 Merqury 拷贝数谱（spectra-cn）：仅由读段得到的 k-mer 谱（标出 1 拷贝和 2 拷贝峰），以及按每个 k-mer 在组装中出现次数着色的谱。引自 Rhie et al. 2020，《Genome Biology》，图 1，[doi:10.1186/s13059-020-02134-9](https://doi.org/10.1186/s13059-020-02134-9)，CC BY 4.0，未作修改。*

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [hifiasm](https://github.com/chhylp123/hifiasm) | 默认（HiFi） | 面向 PacBio HiFi 读长的单倍型分型从头组装工具（支持 trio、Hi-C 或超长读长分型模式）。 | [Nature Methods 2021](https://doi.org/10.1038/s41592-020-01056-5) | Heng Li (Harvard University) | 标准 · 6724 次 | GitHub 最后提交 2026-05 |
| [Verkko](https://github.com/marbl/verkko) | 备选 | 在组装图中结合 HiFi 与超长 ONT 读长的端粒到端粒（T2T）二倍体组装工具。 | [Nature Biotechnology 2023](https://doi.org/10.1038/s41587-023-01662-6) | Adam M. Phillippy (National Institutes of Health) +1 | 成熟 · 464 次 | GitHub 最后提交 2026-11 |
| [YaHS](https://github.com/c-zhou/yahs) | 备选 | 利用 Hi-C 数据将 contig 挂载为染色体级别 scaffold 的组装工具。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac808) | Richard Michael Durbin (University of Cambridge) | 标准 · 2689 次 | 作者摘要原句：“It can be run with a single-line command, requires minimal input from users (an assembly file and an alignment file) which is compatible with similar tools and provides assembly results in multiple formats, thereby enabling rapid, robust and scalable …”；GitHub 最后提交 2024-11 |
| [RagTag](https://github.com/malonge/RagTag) | 备选 | 基于参考基因组对草案组装做纠错、挂载（scaffolding）与补洞（patching）的工具。 | [Genome biology 2022](https://doi.org/10.1186/s13059-022-02823-7) | Michael C. Schatz (Johns Hopkins University) +1 | 标准 · 1166 次 | 论文摘要：“Here, we introduce RagTag, a toolset for automating assembly scaffolding and patching, and we establish chromosome-scale reference genomes for the widely used tomato genotype M82 along with Sweet-100, a new rapid-cycling genotype that we developed to …”；GitHub 最后提交 2026-10 |
| [GenomeScope 2.0 / Smudgeplot](https://github.com/tbenavi1/genomescope2.0) | 备选 | 根据测序读长的 k-mer 分布估算基因组大小、杂合度与倍性。 | [Nature Communications 2020](https://doi.org/10.1038/s41467-020-14998-3) | T. Rhyker Ranallo-Benavidez (Johns Hopkins University) | 标准 · 3192 次 | 作者摘要原句：“We describe and evaluate a practical implementation of the polyploid-aware mixture model that quickly and accurately infers genome properties across thousands of simulated and several real datasets spanning a broad range of complexity.”；GitHub 最后提交 2025-10 |
| [Merqury](https://github.com/marbl/merqury) | 备选 | 无需参考基因组，基于 k-mer 评估组装的碱基质量值（QV）、完整性与分型质量。 | [Genome biology 2020](https://doi.org/10.1186/s13059-020-02134-9) | Arang Rhie (National Institutes of Health) | 标准 · 4080 次 | 作者摘要原句：“By comparing k-mers in a de novo assembly to those found in unassembled high-accuracy reads, Merqury estimates base-level accuracy and completeness.”；GitHub 最后提交 2026-07 |
| [QUAST](https://github.com/ablab/quast) | 备选 | 统计组装连续性与错误组装指标，可选用参考基因组作比对。 | [Bioinformatics 2013](https://doi.org/10.1093/bioinformatics/btt086) | Glenn Tesler (Saint Petersburg Academic University) | 标准 · 12516 次 | 作者摘要原句：“This tool improves on leading assembly comparison software with new ideas and quality metrics.”；GitHub 最后提交 2026-11 |
| [Inspector](https://github.com/Maggi-Chen/Inspector) | 备选 | 利用长读长数据做无参考组装评估与碱基纠错。 | [Genome biology 2021](https://doi.org/10.1186/s13059-021-02527-4) | Zechen Chong (University of Alabama at Birmingham) | 成熟 · 249 次 | 作者摘要原句：“Based on in silico and long-read assembly results from multiple long-read data and assemblers, we demonstrate that in addition to providing generic metrics, Inspector can accurately identify both large-scale and small-scale assembly errors.”；GitHub 最后提交 2024-08 |
| [KAT (K-mer Analysis Toolkit)](https://github.com/EarlhamInst/KAT) | 备选 | 比较测序读长与组装结果的 k-mer 频谱（绘制拷贝数分布图）。 | [Bioinformatics 2016](https://doi.org/10.1093/bioinformatics/btw663) | Bernardo Clavijo (Earlham Institute) | 标准 · 630 次 | 论文摘要：“We present the K-mer Analysis Toolkit (KAT): a multi-purpose software toolkit for reference-free quality control (QC) of WGS reads and de novo genome assemblies, primarily via their k-mer frequencies and GC composition.”；GitHub 最后提交 2022-11 |
| [BlobToolKit](https://github.com/genomehubs/blobtoolkit) | 备选 | 通过交互式 GC 含量、覆盖度与物种分类图识别污染 contig。 | [G3 Genes Genomes Genetics 2020](https://doi.org/10.1534/g3.119.400908) | RICHARD J. CHALLIS (Wellcome Sanger Institute) | 标准 · 2759 次 | 论文摘要：“We present BlobToolKit, a software suite to aid researchers in identifying and isolating non-target data in draft and publicly available genome assemblies.”；GitHub 最后提交 2026-11 |
| [Tiara](https://github.com/ibe-uw/tiara) | 备选 | 利用深度学习将 contig 划分为核基因组、细胞器基因组或原核生物来源。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab672) | Anna Karnkowska (University of Warsaw) | 成熟 · 185 次 | 作者摘要原句：“Using the test dataset, we have shown that Tiara performed similarly to EukRep for prokaryotes classification and outperformed it for eukaryotes classification with lower calculation time.”；GitHub 最后提交 2024-03 |
| [tidk](https://github.com/tolkit/telomeric-identifier) | 备选 | 在组装序列上检索端粒重复序列并绘图。 | [Bioinformatics 2025](https://doi.org/10.1093/bioinformatics/btaf049) | Max R. Brown (Anglia Ruskin University) | 成熟 · 204 次 | 作者摘要原句：“Our algorithm is shown to be accurate in genomes for which the telomeric repeat unit is known and is tested across a wide variety of newly assembled genomes to uncover new telomeric repeat units.”；GitHub 最后提交 2026-11 |
| [quarTeT](https://github.com/aaranyue/quarTeT) | 备选 | 端粒到端粒（T2T）分析工具包：涵盖基于参考的组装、补洞以及端粒与着丝粒识别。 | [Horticulture Research 2023](https://doi.org/10.1093/hr/uhad127) | Yi Yue (Anhui Agricultural University) +2 | 成熟 · 426 次 | 作者摘要原句：“As a case study, by adopting the entire modular functions of quarTeT, we have achieved the Actinidia chinensis genome assembly that is of a quality comparable to the reported genome Hongyang v4.0, which was assembled with the addition of manual handling.”；GitHub 最后提交 2026-06 |
| [GCI](https://github.com/yeeus/GCI) | 备选 | Genome Continuity Inspector：基于读长回贴计算近完整组装的连续性得分。 | [Bioinformatics 2024](https://doi.org/10.1093/bioinformatics/btae633) | Guojie Zhang (Women's Hospital, School of Medicine, Zhejiang University) +1 | 较新 · 46 次 | 论文摘要：“Here, we present a tool called Genome Continuity Inspector (GCI), designed to assess genome assembly continuity at single-base resolution, and evaluate how close an assembly is to the T2T level.”；GitHub 最后提交 2026-11 |
| [gfastats](https://github.com/vgl-hub/gfastats) | 备选 | 对 FASTA/GFA 格式组装文件做快速统计与处理的工具。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac460) | Giulio Formenti (Rockefeller University) | 标准 · 1400 次 | GitHub 最后提交 2026-11 |
| [CRAQ](https://github.com/JiaoLaboratory/CRAQ) | 备选 | 根据软剪切（clipped）读长比对结果做无参考组装评估，检测局部与结构组装错误。 | 无文章 | — | 无论文 | 仓库简介：“Identification of errors in draft genome assemblies with single-base pair resolution for quality assessment and improvement”；GitHub 最后提交 2025-12 |
| [NCBI FCS-GX](https://github.com/ncbi/fcs) | 备选 | 在提交或注释前检测并剔除组装中的外源物种污染。 | [Genome biology 2024](https://doi.org/10.1186/s13059-024-03198-7) | Terence D. Murphy (National Institutes of Health) | 标准 · 605 次 | 作者摘要原句：“Testing FCS-GX on artificially fragmented genomes demonstrates high sensitivity and specificity for diverse contaminant species.”；GitHub 最后提交 2025-03 |
| [compleasm](https://github.com/huangnengCSU/compleasm) | 备选 | 基于 miniprot 重新实现 BUSCO，沿用同一套谱系数据集；在大型植物组装上评估基因空间完整性速度更快，结果往往也更准。 | [Bioinformatics 2023](https://doi.org/10.1093/bioinformatics/btad595) | Heng Li (Harvard University) | 成熟 · 423 次 | 作者摘要原句：“It is 14 times faster than BUSCO for human assemblies and reports a more accurate completeness of 99.6% than BUSCO’s 95.7%, which is in close agreement with the annotation completeness of 99.5% for T2T-CHM13.”；GitHub 最后提交 2026-10 |
| [LTR Assembly Index (LAI)](https://github.com/oushujun/LTR_retriever) | 备选 | 根据组装中保留的完整 LTR 反转录转座子比例打分；用于在注释前检查重复序列区连续性，与 BUSCO 互补。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky730) | Shujun Ou (Michigan State University) | 标准 · 947 次 | 作者摘要原句：“Moreover, LAI can facilitate iterative assembly improvement with assembler selection and identify low-quality genomic regions.”；GitHub 最后提交 2026-11 |
| [purge_dups](https://github.com/dfguan/purge_dups) | 备选 | 按读段深度去除主组装中的单倍型重复和重叠片段；杂合基因组注释前先跑。 | [Bioinformatics 2020](https://doi.org/10.1093/bioinformatics/btaa025) | Yadong Wang (Harbin Institute of Technology) +1 | 标准 · 2887 次 | 作者摘要原句：“In comparison with current tools, we demonstrate that purge_dups can reduce heterozygous duplication and increase assembly continuity while maintaining completeness of the primary assembly.”；GitHub 最后提交 2025-10 |
| [Purge Haplotigs](https://bitbucket.org/mroachawri/purge_haplotigs) | 备选 | 用覆盖度把等位 contig 移出二倍体主组装；purge_dups 之前的替代工具。 | [BMC Bioinformatics 2018](https://doi.org/10.1186/s12859-018-2485-7) | Michael J. Roach (Australian Wine Research Institute) | 标准 · 1263 次 | 作者摘要原句：“Purge Haplotigs improves the haploid and diploid representations of third-gen sequencing based genome assemblies by identifying and reassigning allelic contigs.” |
| [LTR_retriever](https://github.com/oushujun/LTR_retriever) | 备选 | 把 LTR 反转录转座子候选过滤成高可信集合；LAI 由它计算。 | [PLANT PHYSIOLOGY 2017](https://doi.org/10.1104/pp.17.01310) | Ning Jiang (Michigan State University) | 标准 · 1703 次 | 作者摘要原句：“LTR_retriever demonstrated significant improvements by achieving high levels of sensitivity (91%), specificity (97%), accuracy (96%), and precision (90%) in rice (Oryza sativa).”；GitHub 最后提交 2026-11 |


# 第 3 章 用可信库做 soft-mask

基因结构注释前，需要利用可信的 TE 库屏蔽重复序列，或对低复杂度序列做屏蔽处理。本章对应仓库[主页第 2 节](../README.zh.md#section-2)，整合了该节的方法说明、评测要点，以及包含原始论文、实验室、权威度与评价出处的完整工具表，文内链接均指回仓库。本库不负责构建 TE 库，本节只做 soft-mask。运行前必须备好一份可信的 TE 库（来自 TE-Lib 或其他审定库），不同分析场景下的输入要求见[按场景列出的数据需求](../README.zh.md#data-needs)。

常规屏蔽由两组互补工具协同完成。第一组为库与屏蔽程序，由 Dfam 和 RepeatMasker 互补配合。默认路径 A0 使用 RepeatMasker 运行 TE-Lib 提供的可信库，并由 Dfam 补充已知 TE 家族的隐马尔可夫模型（profile HMM），借助 `-xsmall` 参数输出 soft-masking 结果。当基因组存在着丝粒或长卫星重复时，还需叠加第二组互补工具，即负责串联与卫星重复的 Tandem Repeats Finder (TRF)、ULTRA 与 TRASH。这些工具检出的区间应并入最终屏蔽结果，其中 TRASH 还能对着丝粒阵列进行分类，适合在基因预测前屏蔽或标记 T2T 组装的着丝粒。若已有整理好的重复注释，也可借助通用工具 BEDTools (maskfasta) 的 `maskfasta -soft` 将 BED/GFF 区间直接转换为 soft-mask 的 FASTA 文件。

![Soft-masking workflow with a trusted TE library](../figures/external/GSA_03_S02_trusted_te_library_soft_masking_workflow.png)

*图：基于可信转座子（TE）库的基因组软屏蔽工作流。从头重复序列发现（EDTA / RepeatModeler2）与同源库（Dfam / Repbase）经宿主蛋白编码基因过滤与聚类整理后，输入 RepeatMasker（-xsmall）生成小写标记重复区域的软屏蔽基因组。示意图，为本仓库绘制。*

第三组为无库屏蔽与建库工具，包含 WindowMasker、Red 和 Earl Grey，在对照场景下彼此可替代。WindowMasker 基于高频 k-mer 直接屏蔽，Red 不依赖重复库从头检测转座子与简单重复。Earl Grey 则封装 RepeatModeler2 与 RepeatMasker，会先自建库再执行屏蔽。三者都只用作对照，用来与 A0 的屏蔽结果比较。在默认路径上，它们不能替代 TE-Lib 的库。文末表格还收录了 RepeatModeler2 和 EDTA 两款上游建库工具。前者为新基因组从头构建重复序列库，后者整合 LTR、TIR、Helitron 等检测器并过滤去冗余，是植物基因组 soft-mask 常用的库来源；将其列出只为交代上游库出处，建库工作本身仍归属 TE-Lib 模块。

屏蔽质量首先取决于 TE 库的准确性。屏蔽程序按输入库执行比对，库中残留的误分类会直接传递到基因组的屏蔽区间中。比较自动化建库结果与人工整理库在不同物种里的分类误差，是检验重复库可靠性的常用方式。下图引自 Ou et al. (2019) 的基准评测，对比了水稻、玉米和果蝇中人工整理库与 EDTA 生成库的 TE 错误分类率。

![EDTA library benchmark](../figures/external/edta2019_fig6_benchmark_misclassification.jpg)

*图：EDTA 流程的基准评测：水稻、玉米和果蝇中人工整理库与 EDTA 生成库的 TE 错误分类率。引自 Ou et al. 2019，《Genome Biology》，图 6，[doi:10.1186/s13059-019-1905-y](https://doi.org/10.1186/s13059-019-1905-y)，CC BY 4.0，未作修改。*

基因位点上的 TE 边界同样需要核查。全基因组层面的分类统计难以反映局部坐标偏差，而短小重复元件常插入基因的 UTR 内部，不同工具给出的起止范围往往存在分歧。借助 IGV 抽查典型基因位点，能直观比对各工具对重复边界的界定情况。下图引自 Hu et al. (2024)，展示了水稻 *Ghd2* 基因 UTR 内一个小 MITE 插入位点在不同工具下的 TE 边界比较。

![Repeat annotation at a gene locus](../figures/external/GSA_03_S03_hite2024_fig7_smite_gene_locus_igv.jpg)

*图：IGV 中一个小 MITE 插入水稻 Ghd2 基因 UTR 的位点，比较不同工具给出的 TE 边界。引自 Hu et al. 2024，《Nature Communications》，图 7，[doi:10.1038/s41467-024-49912-8](https://doi.org/10.1038/s41467-024-49912-8)，CC BY 4.0，未作修改。*

下表列出本节收录的 11 项工具与资源。内容覆盖默认屏蔽程序、公开重复库、串联与卫星重复检测器、对照工具、常见上游建库流程及区间转换工具。各条目均附有角色定位、适用场景、原始论文、通讯作者实验室、权威度档位与被引次数，并保留了来自论文摘要或代码仓库的评价出处。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [RepeatMasker](https://github.com/Dfam-consortium/RepeatMasker) | 默认（A0） | 利用给定的重复序列库（Dfam 或经审定的物种专有库）屏蔽重复序列；`-xsmall` 参数输出 soft-masking 结果。 | 无文章 | — | 无论文 | 仓库简介：“RepeatMasker is a program that screens DNA sequences for interspersed repeats and low complexity DNA sequences.”；GitHub 最后提交 2026-10 |
| [Dfam](https://www.dfam.org/) | 资源 | RepeatMasker 所用的转座子（TE）家族与隐马尔可夫模型（profile HMM）公开数据库。 | [Mobile DNA 2021](https://doi.org/10.1186/s13100-020-00230-y) | Jessica M. Storer (Institute for Systems Biology) +2 | 标准 · 838 次 | 作者摘要原句：“This expansion demonstrates the utility of many of Dfam's new features and provides insight into the long term challenges ahead for improving de novo generated transposable element datasets.” |
| [Tandem Repeats Finder (TRF)](https://github.com/Benson-Genomics-Lab/TRF) | 备选 | 检测串联重复序列。 | [Nucleic Acids Research 1999](https://doi.org/10.1093/nar/27.2.573) | Gary Benson (Icahn School of Medicine at Mount Sinai) | 标准 · 10371 次 | 论文摘要：“In this paper, we present a new algorithm for finding tandem repeats which works without the need to specify either the pattern or pattern size.”；GitHub 最后提交 2023-01 |
| [WindowMasker](https://www.ncbi.nlm.nih.gov/IEB/ToolBox/CPP_DOC/lxr/source/src/app/winmasker/) | 备选 | 无需重复序列库，直接基于高频 k-mer 做序列屏蔽的工具（NCBI）。 | [Bioinformatics 2005](https://doi.org/10.1093/bioinformatics/bti774) | Richa Agarwala (National Institutes of Health) | 成熟 · 354 次 | 无摘要或仓库说明可引；见原文 |
| [ULTRA](https://github.com/TravisWheelerLab/ULTRA) | 备选 | 对串联重复与低复杂度重复做概率标注；输出结果可配合可信 TE 库用于 soft-masking。 | [Bioinformatics Advances 2024](https://doi.org/10.1093/bioadv/vbae149) | Daniel R. Olson (University of Montana) | 较新 · 20 次 | 作者摘要原句：“Tools that annotate repetitive sequence are now more important than ever, so that we can better understand newly uncovered repetitive sequences, and also so that we can mitigate errors in bioinformatic software caused by those repetitive sequences.”；GitHub 最后提交 2026-11 |
| Red | 备选 | 不依赖重复库的从头重复序列检测工具，尚无可信 TE 库时可快速生成 soft-mask。仅作为对照轨道与 TE-Lib 库比较。 | [BMC Bioinformatics 2015](https://doi.org/10.1186/s12859-015-0654-5) | Hani Z. Girgis (National Institutes of Health) | 成熟 · 275 次 | 作者摘要原句：“It is sensitive to both transposons and simple repeats; in contrast, available tools such as RepeatScout and ReCon are sensitive to transposons, and WindowMasker to simple repeats.” |
| [TRASH](https://github.com/vlothec/TRASH) | 备选 | 识别并分类串联重复与卫星重复阵列（如着丝粒重复）；可在基因预测前用来屏蔽或标记 T2T 组装的着丝粒。 | [Bioinformatics 2023](https://doi.org/10.1093/bioinformatics/btad308) | Ian R. Henderson (University of Cambridge) | 成熟 · 115 次 | 作者摘要原句：“TRASH analyses a fasta assembly file, identifies regions occupied by repeats and then precisely maps them and their higher order structures.”；GitHub 最后提交 2025-03 |
| [Earl Grey](https://github.com/TobyBaril/EarlGrey) | 备选 | 封装 RepeatModeler2 和 RepeatMasker 的自动化 TE 注释流程。建库工作归属 TE-Lib，此处收录仅用于对比屏蔽结果。 | [Molecular Biology and Evolution 2024](https://doi.org/10.1093/molbev/msae068) | Tobias Baril (University of Exeter) +1 | 成熟 · 292 次 | 作者摘要原句：“Using nine simulated genomes and an annotation of Drosophila melanogaster, we show that Earl Grey outperforms current widely used TE annotation methodologies in ameliorating the issues mentioned above while scoring highly in benchmarking for TE annotation and …”；GitHub 最后提交 2026-11 |
| [RepeatModeler2](https://github.com/Dfam-consortium/RepeatModeler) | 备选 | 为新基因组从头构建重复序列库；RepeatMasker 所用的库通常来自它。 | [Proceedings of the National Academy of Sciences 2020](https://doi.org/10.1073/pnas.1921046117) | Arian F. A. Smit (Institute for Systems Biology) | 标准 · 4333 次 | 作者摘要原句：“This program brings substantial improvements over the original version of RepeatModeler, one of the most widely used tools for TE discovery.”；GitHub 最后提交 2026-11 |
| [EDTA](https://github.com/oushujun/EDTA) | 备选 | 整合 LTR、TIR、Helitron 等检测器并过滤去冗余，得到 TE 库；植物基因组 soft-mask 常用的库来源。 | [Genome biology 2019](https://doi.org/10.1186/s13059-019-1905-y) | Ning Jiang (Michigan State University) +2 | 标准 · 1683 次 | GitHub 最后提交 2026-11 |
| [BEDTools (maskfasta)](https://github.com/arq5x/bedtools2) | 备选，通用工具 | 通用区间工具集；maskfasta -soft 可把重复 BED/GFF 转成 soft-mask 的 FASTA。 | [Bioinformatics 2010](https://doi.org/10.1093/bioinformatics/btq033) | Aaron R. Quinlan (University of Virginia) +1 | 标准 · 30267 次 | GitHub 最后提交 2026-06 |


# 第 4 章 RNA 与 Iso-Seq 证据

在真核生物基因注释流程的 A1b 阶段，短读长与长读长 RNA 比对、转录本组装及 ORF 预测共同提供基因模型的直接实验依据。仅凭基因组序列统计特征做从头预测，往往难以定位真实的外显子边界、非翻译区（UTR）和可变剪接异构体，而转录组测序直接记录细胞内的转录与加工产物，能够逐一标定这些结构。本章整理自仓库[主页第 3 节](../README.zh.md#section-3)，收纳了该节的方法说明、包含原始论文、实验室、权威度与评价信息的完整工具表以及跨平台评测要点。文中链接均指回仓库。

基因结构注释的复杂性源于真核转录本的剪接加工过程。DNA 转录生成前体 mRNA 后，剪接体依据内含子上的 5' 剪接位点、分支位点与 3' 剪接位点切除内含子，并将外显子连接为成熟 mRNA，最终进入翻译环节生成蛋白。除识别绝大多数内含子的主流 U2 剪接体外，细胞内还存在识别特定位点的次要 U12 剪接体。非经典剪接位点更容易遗漏。当同一基因座的外显子按不同方式组合连接时，一个基因便能产生多种异构体与蛋白产物，因此单靠静态基因组序列远不足以还原真实的转录本结构。

![Splicing from DNA to protein](../figures/external/SCH_GSA_05_alternative_splicing_dna_mrna_protein_converted.png)

*图：从 DNA 到前体 mRNA，剪接后成为成熟 mRNA，再翻译成蛋白。图片：[DNA alternative splicing.gif](https://commons.wikimedia.org/wiki/File:DNA_alternative_splicing.gif)，National Human Genome Research Institute，公有领域，来自 Wikimedia Commons。*

![Alternative splicing isoforms](../figures/external/SCH_GSA_04_alternative_splicing_isoforms.png)

*图：可变剪接以不同方式连接外显子，使同一个基因产生不同的异构体和蛋白。图片：[Alternative splicing.png](https://commons.wikimedia.org/wiki/File:Alternative_splicing.png)，Conidiobolus，CC0，来自 Wikimedia Commons。*

![Splice sites and spliceosomes](../figures/external/GSA_04_S11_splice_sites_major_minor_spliceosome.jpg)

*图：剪接位点序列（5' 剪接位点、分支位点、3' 剪接位点），以及主流（U2）和次要（U12）剪接体如何识别它们。图片：[Minor spliceosome.jpg](https://commons.wikimedia.org/wiki/File:Minor_spliceosome.jpg)，Sangak，公有领域，来自 Wikimedia Commons。*

开展常规注释时，输入数据应尽可能采用与目标参考基因组同一基因型的短读长 RNA-seq，既可以直接提供原始 FASTQ 文件，也可以使用已经完成比对的 `RNA_BAM` 文件。同一基因型能压低比对噪音。相比跨品系或跨群体混用的样本，同源样本的序列多态性与结构差异更少，跨剪接位点的读长更不容易出现软剪切或错配。若注释方案进入 S3 分支，则需在短读长基础上补充高深度 Iso-Seq 或其他平台的长读长转录组数据，各场景对应的测序配置详见[按场景列出的数据需求](../README.zh.md#data-needs)。

处理短读长数据时，流程按质控修剪、剪接比对、剪接位点过滤、转录本组装与编码区预测的顺序衔接。原始读长先经 fastp 切除接头并过滤低质量碱基，随后使用 HISAT2 或 STAR 比对到参考基因组；前者以图索引见长，后者则支持超高速比对与两轮（two-pass）剪接位点发现。组装前必须先过滤剪接位点。利用 Portcullis 剔除比对中混入的假剪接位点，能减少错误内含子进入基因预测器，这一清洗步骤也用于 REAT 和 Mikado 流程。随后即可进入转录本组装环节：默认采用 StringTie (v3 line)；如果样本数量多但单个文库测序较浅，可改用支持双端和多端短读长、能在 S1 证据步骤中替代 StringTie 的 Scallop2，或采用跨多样本联合组装的 Aletsch。组装出转录本后，可调用 TransDecoder 并结合同源比对或 Pfam 支持识别候选 ORF。在排查复杂基因座的剪接支持度时，常借助 ggsashimi 或 IGV 绘制 sashimi 图，对照查看多样本的外显子覆盖与剪接连接。

![StringTie2 plant RNA-seq](../docs/figures/catalog/03_stringtie2_plant_rnaseq.jpg)

*StringTie2 在植物 RNA-seq 数据上的转录本组装效果（图 2）。 Kovaka 等 2019，《Genome Biology》图 2，doi:10.1186/s13059-019-1910-1，PMC6912988，CC BY。*

![ggsashimi versus IGV](../figures/external/ggsashimi2018_fig1_vs_igv.jpg)

*图：ggsashimi 与 IGV 画出的 sashimi 图，12 个 ENCODE 样本分为三种细胞类型。引自 Garrido-Martín et al. 2018，《PLoS Computational Biology》，图 1，[doi:10.1371/journal.pcbi.1006360](https://doi.org/10.1371/journal.pcbi.1006360)，CC BY 4.0，未作修改。*

当参考基因组存在局部组装缺口，或者项目需要不依赖基因组的转录本组装结果作为补充时，应启用按顺序衔接的 Trinity、PASA 与 TransDecoder 路线。先由 Trinity 直接基于 RNA-seq 数据完成从头或基因组引导的转录本组装，再交由分支 S14 对应的 PASA 将转录本比对回基因组并归并成基因结构，同时利用这些证据更新基因模型的 UTR 边界与可变剪接异构体，最后再用 TransDecoder 在转录本上识别 ORF。该路线只在确有需要时启用。

单分子长读长能直接跨越完整转录本，大幅减少外显子组合拼接带来的歧义，早期高粱全长转录组研究（Sorghum Iso-Seq transcriptome survey）及其开发的 TAPIS 流程便已演示了这类数据在修正基因模型与检出遗漏异构体上的作用。若测序数据来自 PacBio 平台，需先运行官方流程 IsoSeq (PacBio) 完成 refine、cluster 与 collapse 等步骤。该预处理只用于 PacBio 读长。跨多个 PacBio Iso-Seq 样本联合识别已知与新异构体时，也可用 Isocall 替代 isoseq cluster/collapse。将长 RNA 读长比对到基因组时，minimap2、uLTRA 与 deSALT 互为可替代方案：默认使用 minimap2 的 `-ax splice` 剪接模式；当目标基因组已有注释时，uLTRA 借助注释引导能把小外显子比对得更准，调用时须注意与第 2 节的重复序列标注工具 ULTRA 区分；面对错误率较高的长 RNA 读长，则可选用基于 de Bruijn 图索引的 deSALT。

长读长转录本构建工具选一个即可。在完成前期处理与比对后，S3 分支及常规分析默认使用基于内含子图的 IsoQuant，它在有参考注释和无参考注释两种条件下都能准确重构并定量转录本。如果数据来自 ONT 纳米孔平台，FLAIR 能结合参考基因组完成校正、归并与定量，匹配度更好；若读长属于 PacBio Iso-Seq 或 R2C2 这类高准确度全长数据，则适合选用 Mandalorion 提取高可信度转录本。其余工具按分析场景作为备选：Bambu 提供结合上下文信息的 R/Bioconductor 流程；ESPRESSO 综合比对至同一基因的全部长读长及单条读长的错误特征，提高剪接位点与异构体发现精度；TAMA 侧重归并冗余长读长模型并提供 Iso-Seq 注释辅助；FLIC (Full-length isoform constructor) 结合生物学重复一致性与 TSS/polyA 峰信号，在缺乏参考注释时也能构建全长异构体；TAGET 则整合基于 CNN 的剪接位点校正、异构体分类与表达定量。

![IsoQuant real reads](../docs/figures/catalog/07_isoquant_real_reads.jpg)

*IsoQuant 在真实长读长 RNA 数据上的表现（图 2）。原图尺寸较扁（719×189）。 Prjibelski 等 2023，《Nature Biotechnology》图 2，doi:10.1038/s41587-022-01565-y，PMC10344776，CC BY。*

![FLAIR transcript categories](../figures/external/flair2019_fig6_transcript_structural_categories.jpg)

*图：FLAIR 从 Nanopore 数据识别的转录本的结构类别、外显子数和长度，并与 Illumina 数据的 StringTie 结果比较。引自 Soneson et al. 2019，《Nature Communications》，图 6，[doi:10.1038/s41467-019-11272-z](https://doi.org/10.1038/s41467-019-11272-z)，CC BY 4.0，未作修改。*

长读长转录本虽然保留了全长外显子链结构，但建库与测序环节仍会引入逆转录假象和截断片段，因此在送入基因注释流程作为证据之前，必须先经过分支 S3 对应的 SQANTI3 质控。SQANTI3 对照参考注释及其他辅助证据，将候选异构体归入 FSM、ISM、NIC、NNC 及其子类别，并据此过滤低可信度模型，直接压缩证据冗余度。从长读长证据驱动注释的评测结果来看，不同结构类别的筛选比例会左右基因预测器的训练精度，而随着 PacBio 读数抽样比例变化，从头预测、基于证据和证据驱动三种注释策略的性能表现也会拉开差距。这一质控关口不能省去。

![SQANTI3 structural categories](../figures/external/sqanti3_2024_fig1_structural_categories.png)

*图：SQANTI3 概览：流程、主要结构类别 FSM、ISM、NIC、NNC 及其子类别，以及质控用到的其他证据。引自 Pardo-Palacios et al. 2024，《Nature Methods》，图 1，[doi:10.1038/s41592-024-02229-2](https://doi.org/10.1038/s41592-024-02229-2)，CC BY 4.0，未作修改。*

![Long-read annotation SQANTI3 categories](../figures/external/longread_annot2025_fig2_sqanti_categories.jpg)

*图：长读长数据用于证据驱动注释：SQANTI3 结构类别分布、冗余度，以及不同证据训练出的基因预测准确度。引自 Paniagua et al. 2025，《Genome Research》，图 2，[doi:10.1101/gr.279864.124](https://doi.org/10.1101/gr.279864.124)，CC BY 4.0，未作修改。*

![Annotation performance versus reads](../figures/external/longread_annot2025_fig3_performance_vs_reads.jpg)

*图：基因预测性能随 PacBio 读数抽样比例的变化，比较从头预测、基于证据和证据驱动三种策略。引自 Paniagua et al. 2025，《Genome Research》，图 3，[doi:10.1101/gr.279864.124](https://doi.org/10.1101/gr.279864.124)，CC BY 4.0，未作修改。*

对于小 ORF、uORF 或翻译起始位点存疑的基因座，单凭常规 RNA 序列很难界定真实编码边界，此时需要引入 Ribo-seq 核糖体印迹数据或跨物种保守性轨道。这类证据属于互补环节。在翻译组工具中，RiboCode 依据核糖体印迹信号识别活跃翻译的 ORF；Ribo-TISH 利用常规 Ribo-seq 或 QTI-seq 数据定位翻译起始位点与新 ORF；RiboBA 则通过概率模型兼容多种 Ribo-seq 实验方案并校正偏好性，改善核苷酸和密码子水平的 P-site 判定。若缺少翻译组测序数据，PhyloCSF++ 可依据多物种比对的密码子替换模式评估蛋白编码潜能。同属互补工具集合的 KuPID 面向长读长上游环节，基于 k-mer 策略对长 RNA 读长做预处理，以辅助下游新转录本异构体发现。等到基因注释全部定稿后，若研究继续比较不同实验条件间的剪接变化，可借助 rMATS 在带生物学重复的样本间检测差异可变剪接事件。

本章涉及的工具汇总如下。表中依次列出各工具在流程中的角色、适用场景、原始论文、通讯作者实验室、基于被引次数的权威度档位，以及出处评价与仓库更新状态。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [HISAT2](https://github.com/DaehwanKimLab/hisat2) | 默认路线（HISAT2 或 STAR） | 面向短读长 RNA-seq 的剪接比对工具（基于图索引）。 | [Nature Biotechnology 2019](https://doi.org/10.1038/s41587-019-0201-4) | Daehwan Kim (The University of Texas Southwestern Medical Center) | 标准 · 17059 次 | GitHub 最后提交 2026-07 |
| [STAR](https://github.com/alexdobin/STAR) | 默认路线（HISAT2 或 STAR） | 超快速短读长剪接比对工具，支持两轮（two-pass）剪接位点发现。 | [Bioinformatics 2012](https://doi.org/10.1093/bioinformatics/bts635) | Alexander Dobin (Cold Spring Harbor Laboratory) | 标准 · 56248 次 | 作者摘要原句：“STAR outperforms other aligners by a factor of >50 in mapping speed, aligning to the human genome 550 million 2 × 76 bp paired-end reads per hour on a modest 12-core server, while at the same time improving alignment sensitivity and precision.”；GitHub 最后提交 2025-03 |
| [minimap2](https://github.com/lh3/minimap2) | 默认（长读长比对） | 面向长读长及 cDNA/Iso-Seq 数据的剪接比对工具（`-ax splice`）。 | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty191) | Heng Li (Broad Institute) | 标准 · 17121 次 | 作者摘要原句：“It works with accurate short reads of ≥100 bp in length, ≥1 kb genomic reads at error rate ∼15%, full-length noisy Direct RNA or cDNA reads and assembly contigs or closely related full chromosomes of hundreds of megabases in length.”；GitHub 最后提交 2026-05 |
| [fastp](https://github.com/OpenGene/fastp) | 备选 | 一体化 FASTQ 质控与接头切除工具。 | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty560) | Shifu Chen (Chinese Academy of Sciences) | 标准 · 33355 次 | 作者摘要原句：“Based on our evaluation, fastp is 2–5 times faster than other FASTQ preprocessing tools such as Trimmomatic or Cutadapt despite performing far more operations than similar tools.”；GitHub 最后提交 2026-10 |
| [Trinity](https://github.com/trinityrnaseq/trinityrnaseq) | 备选 | 利用 RNA-seq 数据做从头或基因组引导的转录本组装。 | [Nature Biotechnology 2011](https://doi.org/10.1038/nbt.1883) | Nir Friedman (Hebrew University of Jerusalem) +1 | 标准 · 23513 次 | GitHub 最后提交 2026-11 |
| [PASA](https://github.com/PASApipeline/PASApipeline) | 分支 S14 | 将转录本比对并组装为基因结构，同时利用此信息更新基因模型的 UTR 与可变剪接异构体。 | [Nucleic Acids Research 2003](https://doi.org/10.1093/nar/gkg770) | Brian J. Haas | 标准 · 2576 次 | 作者摘要原句：“Complete and partial gene structures identified by this method were used to improve The Institute for Genomic Research Arabidopsis genome annotation (TIGR release v.4.0).”；GitHub 最后提交 2026-11 |
| [TransDecoder](https://github.com/TransDecoder/TransDecoder) | 备选 | 在转录本中识别候选编码区（结合同源比对或 Pfam 支持的 ORF）。 | 无文章 | — | 无论文 | 仓库简介：“TransDecoder source”；GitHub 最后提交 2026-11 |
| [IsoQuant](https://github.com/ablab/IsoQuant) | 默认（长读长，S3） | 基于参考基因组做长读长转录本发现与定量。 | [Nature Biotechnology 2023](https://doi.org/10.1038/s41587-022-01565-y) | Andrey D. Prjibelski (University of Helsinki) +1 | 成熟 · 349 次 | 作者摘要原句：“Here we present IsoQuant-a computational tool using intron graphs that accurately reconstructs transcripts both with and without reference genome annotation.”；GitHub 最后提交 2026-11 |
| [Bambu](https://github.com/GoekeLab/bambu) | 备选 | 结合上下文信息的长读长转录本发现与定量工具（R/Bioconductor 包）。 | [Nature Methods 2023](https://doi.org/10.1038/s41592-023-01908-w) | Jonathan Göke (Agency for Science, Technology and Research) | 成熟 · 236 次 | GitHub 最后提交 2026-10 |
| [SQANTI3](https://github.com/ConesaLab/SQANTI3) | 分支 S3 | 对照参考注释对长读长转录本异构体做分类与过滤。 | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02229-2) | Ana Conesa (Consejo Superior de Investigaciones Científicas) | 成熟 · 267 次 | GitHub 最后提交 2026-11 |
| [TAMA](https://github.com/GenomeRIK/tama) | 备选 | 归并冗余的长读长转录本模型并提供 Iso-Seq 注释辅助功能。 | [BMC Genomics 2020](https://doi.org/10.1186/s12864-020-07123-7) | Richard I Kuo (Roslin Institute) | 成熟 · 191 次 | 作者摘要原句：“TAMA achieved high sensitivity and precision for gene and transcript model predictions in both reference guided and unguided approaches in our benchmark tests using simulated Pacific Biosciences (PacBio) and Nanopore sequencing data and real PacBio datasets.”；GitHub 最后提交 2023-04 |
| [IsoSeq (PacBio)](https://github.com/PacificBiosciences/IsoSeq) | 备选 | PacBio 官方 Iso-Seq 数据处理流程（含 refine、cluster、collapse 步骤）。 | 无文章 | — | 无论文 | 仓库简介：“Iso-Seq - Scalable De Novo Isoform Discovery from Single-Molecule PacBio Reads”；GitHub 最后提交 2026-06 |
| [StringTie (v3 line)](https://github.com/gpertea/stringtie) | 默认 | 利用短读长与长读长 RNA 数据做参考引导或从头转录本组装；在本库中用作转录本证据与对照轨道。 | [Genome biology 2019](https://doi.org/10.1186/s13059-019-1910-1) | Mihaela Pertea (Johns Hopkins University) | 标准 · 2287 次 | 作者摘要原句：“The ability to assemble these long reads can greatly improve the sensitivity of long-read analyses.”；GitHub 最后提交 2026-11 |
| [FLIC (Full-length isoform constructor)](https://github.com/albidgy/FLIC) | 备选 | 综合生物学重复一致性及 TSS/polyA 峰识别结果，由长读长数据构建全长转录本异构体。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btaf551) | Aleksey A. Penin (Russian Academy of Sciences) | 小众 · 1 次 | 作者摘要原句：“demonstrate that FLIC accurately reconstructs known and novel isoforms, outperforming existing tools, especially in the absence of reference annotations.”；GitHub 最后提交 2026-09 |
| [Isocall](https://github.com/PacificBiosciences/isocall) | 备选 | 跨多个 PacBio Iso-Seq 样本联合识别已知与新转录本异构体（可替代 isoseq cluster/collapse）。 | 无文章 | — | 无论文 | 仓库简介：“A method to joint-call RNA isoforms across many IsoSeq samples”；GitHub 最后提交 2026-08 |
| [ESPRESSO](https://github.com/Xinglab/espresso) | 备选 | 从含测序错误的长读长 RNA-seq 数据中发现并定量转录本异构体。 | [Science Advances 2023](https://doi.org/10.1126/sciadv.abq5072) | Yuan Gao (Children's Hospital of Philadelphia) +3 | 成熟 · 106 次 | 作者摘要原句：“ESPRESSO jointly considers alignments of all long reads aligned to a gene and uses error profiles of individual reads to improve the identification of splice junctions and the discovery of their corresponding transcript isoforms.”；GitHub 最后提交 2026-03 |
| TAGET | 备选 | Iso-Seq 分析工具包：涵盖基于 CNN 剪接位点校正的比对、异构体分类与表达定量。 | [Nature Communications 2023](https://doi.org/10.1038/s41467-023-41649-0) | Susheng Miao (Harbin Medical University) +1 | 较新 · 16 次 | 作者摘要原句：“TAGET gives significantly more precise novel splice site prediction and enables more accurate novel isoform and gene fusion discoveries, as validated by experimental validations and comparisons with RNA-seq data.” |
| [RiboCode](https://github.com/xryanglab/RiboCode) | 备选 | 根据核糖体印迹（Ribo-seq）数据识别处于活跃翻译状态的 ORF。 | [Nucleic Acids Research 2018](https://doi.org/10.1093/nar/gky179) | Xuerui Yang (Tsinghua University) | 成熟 · 193 次 | 作者摘要原句：“Being tested with simulated and real ribosome profiling data, and validated with cell type-specific QTI-seq and mass spectrometry data, RiboCode exhibits superior efficiency, sensitivity, and accuracy for de novo annotation of the translatome, which covers …”；GitHub 最后提交 2022-07 |
| [Ribo-TISH](https://github.com/zhpn1024/ribotish) | 备选 | 利用常规 Ribo-seq 或 QTI-seq 数据识别翻译起始位点与 ORF。 | [Nature Communications 2017](https://doi.org/10.1038/s41467-017-01981-8) | Yiwen Chen (The University of Texas MD Anderson Cancer Center) | 成熟 · 172 次 | 作者摘要原句：“Ribo-TISH can also predict novel open reading frames (ORFs) from regular ribosome profiling (rRibo-seq) data and outperform several established methods in both computational efficiency and prediction accuracy.”；GitHub 最后提交 2025-10 |
| [PhyloCSF++](https://github.com/cpockrandt/PhyloCSFpp) | 备选 | PhyloCSF 加速版：基于多物种序列比对的密码子替换模式评估蛋白编码潜能。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab756) | Christopher Pockrandt (Johns Hopkins University) +1 | 小众 · 18 次 | GitHub 最后提交 2022-01 |
| KuPID | 备选 | 基于 k-mer 的长读长上游预处理工具，用于辅助下游转录本异构体发现（预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2025](https://doi.org/10.64898/2025.12.05.692400) | Molly Borowiak (Carnegie Mellon University) | 较新 · 0 次 | 作者摘要原句：“This manuscript introduces KuPID, a method for preprocessing long RNAseq reads with the goal of better identifying novel isoform transcripts.” |
| RiboBA | 备选 | 兼容多种 Ribo-seq 实验方案、可校正偏好性的概率型 ORF 识别工具（预印本）。 | [Nucleic Acids Research 2026](https://doi.org/10.64898/2026.03.17.712439) | Ruolin Yang (Northwest A&F University) | 较新 · 2 次 | 作者摘要原句：“In simulations with known P-site positions, RiboBA improved exact nucleotide- and codon-level P-site assignment relative to a conventional fixed-offset approach.” |
| [FLAIR](https://github.com/BrooksLabUCSC/flair) | 备选 | 结合参考基因组对 nanopore 或 PacBio 全长读长做校正、归并和定量，构建全长转录本。该工具首次发表于所引用的 CLL 研究。 | [Nature Communications 2020](https://doi.org/10.1038/s41467-020-15171-6) | Angela Norie Brooks (University of California, Santa Cruz) | 标准 · 568 次 | 论文摘要：“We report nanopore sequencing of full-length cDNA from CLL samples with and without SF3B1 mutation, as well as normal B cell samples, giving a total of 149 million pass reads.”；GitHub 最后提交 2026-11 |
| [Mandalorion](https://github.com/christopher-vollmers/Mandalorion) | 备选 | 从高准确度全长读长（PacBio Iso-Seq 或 R2C2）中识别并定量高可信度转录本。 | [Genome biology 2023](https://doi.org/10.1186/s13059-023-02999-6) | Christopher Vollmers (University of California, Santa Cruz) | 较新 · 48 次 | 作者摘要原句：“It further improves upon the already strong performance of Mandalorion v3.6 used in the LRGASP consortium challenge.”；GitHub 最后提交 2026-11 |
| [uLTRA](https://github.com/ksahlin/ultra) | 备选 | 利用已有注释引导长 RNA 读长比对到基因组，在小外显子上的表现优于普通 minimap2 剪接模式。注意与第 2 节的重复序列标注工具 ULTRA 区分。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab540) | Kristoffer Sahlin (Stockholm University) | 小众 · 54 次 | 作者摘要原句：“We show that uLTRA produces higher accuracy over state-of-the-art aligners with substantially higher accuracy for small exons on simulated and synthetic data.”；GitHub 最后提交 2026-10 |
| [deSALT](https://github.com/ydLiu-HIT/deSALT) | 备选 | 基于 de Bruijn 图索引的快速剪接比对工具，适用于高错误率的长 RNA 读长。 | [Genome biology 2019](https://doi.org/10.1186/s13059-019-1895-9) | Yadong Wang (Harbin Institute of Technology) | 小众 · 72 次 | GitHub 最后提交 2022-09 |
| [Scallop2](https://github.com/Shao-Group/scallop2) | 备选 | 基于参考基因组的转录本组装工具，支持双端和多端短读长；可在 S1 证据步骤中替代 StringTie。 | [Nature Computational Science 2022](https://doi.org/10.1038/s43588-022-00216-1) | Mingfu Shao (Pennsylvania State University) | 小众 · 39 次 | GitHub 最后提交 2026-10 |
| [Aletsch](https://github.com/Shao-Group/aletsch) | 备选 | 跨多个 RNA-seq 样本联合组装转录本，适合单个组织文库测序较浅的场景。 | [Bioinformatics 2024](https://doi.org/10.1093/bioinformatics/btae215) | Mingfu Shao (Pennsylvania State University) | 较新 · 3 次 | 作者摘要原句：“Our experiments, conducted on RNA-seq data from several protocols, firmly demonstrate Aletsch's significant outperformance over existing meta-assemblers.”；GitHub 最后提交 2025-04 |
| [Portcullis](https://github.com/EI-CoreBioinformatics/portcullis) | 备选 | 在输入基因预测器前过滤 RNA-seq 比对中的假剪接位点；用于 REAT 和 Mikado 流程。 [preprint] | [GigaScience 2018](https://doi.org/10.1101/217620) | Daniel Mapleson (Norwich Research Park) +1 | 成熟 · 154 次 | 作者摘要原句：“Key to this is the accurate identification of exon-exon junctions from RNA sequenced (RNA-seq) reads.”；GitHub 最后提交 2022-03 |
| Sorghum Iso-Seq transcriptome survey | 备选 | 早期植物全长转录组研究，展示了单分子全长读长如何修正基因模型并检出遗漏的异构体。 | [Nature Communications 2016](https://doi.org/10.1038/ncomms11706) | Anireddy S. N. Reddy (Colorado State University) | 标准 · 744 次 | 论文摘要：“Here we sequenced the sorghum transcriptome using Pacific Biosciences single-molecule real-time long-read isoform sequencing and developed a pipeline called TAPIS (Transcriptome Analysis Pipeline for Isoform Sequencing) to identify full-length splice isoforms …” |
| [rMATS](https://github.com/Xinglab/rmats-turbo) | 备选 | 在有重复的条件间检测差异可变剪接事件；在注释完成之后使用。 | [Proceedings of the National Academy of Sciences 2014](https://doi.org/10.1073/pnas.1419161111) | Yi Xing | 标准 · 3063 次 | 作者摘要原句：“The performance of rMATS is evaluated by the analysis of simulated and real RNA-Seq data. rMATS outperformed two existing methods for replicate RNA-Seq data in all simulation settings, and RT-PCR yielded a high validation rate (94%) in an RNA-Seq dataset of …”；GitHub 最后提交 2026-08 |

基准评测印证了这些路线取舍。RGASP 评测（doi:10.1038/nmeth.2714）表明，多数短读长工具能够找准外显子和剪接位点，但组装完整异构体仍是主要难点。LRGASP 评测（doi:10.1038/s41592-024-02298-3）则指出，读长更长、更准的数据比增加深度更能提高转录本准确度；在注释完善的基因组中，基于参考的工具表现最好。


# 第 5 章 蛋白证据

在真核生物基因组注释中，将外部蛋白序列比对到基因组，可以为基因模型提供提示（hint）或同源草案（A2 输入）。受纯化选择约束，氨基酸序列的保守程度高于核苷酸序列，即使缺少转录组数据或目标基因处于低表达状态，跨物种蛋白依然能有效定位编码区。这类证据常用于补足转录组缺口。本章整理自[主页第 4 节](../README.zh.md#section-4)，围绕蛋白证据的数据准备、工具分工与评测表现展开说明，文末保留含原始论文、实验室信息、权威度与评价出处的完整工具表，所有索引链接均指回仓库主页。

蛋白比对的前提是准备好参考蛋白集（`PROTEIN_DB`）。实际分析中，研究者通常汇总近缘物种的已注释蛋白组或经过审定的公共蛋白数据库，将其作为输入交给 miniprot、GeneMark-EP 以及 GALBA / GeMoMa 等工具比对到目标基因组。参考集的规模需要有所取舍。近缘物种能提供更准确的剪接边界信息，审定数据库有助于减少低质量注释引入的噪声，过度冗余的序列则会拖慢全基因组比对进度。不同测序条件与注释方案下所需的具体数据配置，可参见[按场景列出的数据需求](../README.zh.md#data-needs)。

按适用规模与输出形式，蛋白比对工具可分为全基因组蛋白提示与单位点精确比对两组。负责全基因组蛋白提示的工具彼此可替代，包括 miniprot、ProtHint、MetaEuk、Spaln 和 GenomeThreader。现行流程默认采用 miniprot，GALBA 与 GALBA2 均直接调用它完成蛋白到基因组的剪接比对。ProtHint 则是 BRAKER（GeneMark-EP+/ETP 模式）中处理蛋白证据的专用步骤，用来把跨物种蛋白比对转化为内含子与起始、终止位点提示。Spaln 和 GenomeThreader 均支持蛋白与 cDNA 剪接比对，其中 Spaln 带物种特异剪接参数，适合作为特定类群的备选工具。MetaEuk 的输出形式有所不同。它基于 MMseqs2 直接识别真核基因模型，不生成下游训练用的提示文件，因此在常规注释中只作为纯蛋白证据下的快速旁证。

![Protein-to-genome spliced alignment and reading-frame diagnostics](../figures/external/GSA_05_S05_protein_genome_spliced_alignment_frameshift_ptc.png)

*图：同源蛋白到基因组的剪接比对及读码框诊断示意。比对器将同源蛋白跨 GT-AG 内含子映射至编码外显子，并自动识别由单碱基插入缺失引起的移码（frameshift）以及外显子内部的提前终止密码子（PTC），辅助区分组装错误与假基因。示意图，为本仓库绘制。*

在植物基因组中，高比例重复序列与多拷贝基因家族容易导致跨物种蛋白出现多点比对或局部覆盖。面对这类复杂背景，Brůna 等（2023）在植物数据上评测了 GALBA 基于蛋白比对的基因预测表现，并以 F1 指标衡量了预测精度。下图展示了这组植物评测结果。

![GALBA plant F1](../docs/figures/catalog/04_galba_f1_plants.jpg)

*GALBA 在植物数据上的蛋白比对基因预测表现（图 5）。 Brůna 等 2023，《BMC Bioinformatics》图 5，doi:10.1186/s12859-023-05449-z，PMC10472564，CC BY。*

在具体实现上，GALBA 先调用 miniprot 将外部蛋白集比对到目标基因组，接着由 miniprothint 为候选比对打分并筛出可靠证据，再输入 AUGUSTUS 完成参数训练与全基因组预测。这种串联兼顾了速度与完整度。miniprot 解决了大规模剪接比对的速度瓶颈，AUGUSTUS 则借助这些蛋白提示补齐非保守外显子及缺失边界。

![GALBA pipeline](../figures/external/galba2023_fig1_pipeline.png)

*图：GALBA 流程：miniprot 把蛋白比对到基因组，miniprothint 给比对打分，AUGUSTUS 用这些蛋白证据训练并预测。引自 Brůna et al. 2023，《BMC Bioinformatics》，图 1，[doi:10.1186/s12859-023-05449-z](https://doi.org/10.1186/s12859-023-05449-z)，CC BY 4.0，未作修改。*

在 7 个小于 500 Mb 的基因组评测中，Brůna 等（2023）对比了 miniprot 原始比对、GALBA、BRAKER2 与 GeneMark 系列在基因水平上的灵敏度和特异度。单靠原始比对往往不够。尽管 miniprot 直接映射的速度极快，但结果受限于参考蛋白数据库的覆盖度，容易在末端外显子界定和孤儿基因识别上出现漏检；将蛋白提示接入 GALBA、BRAKER2 或 GeneMark 系列后，预测器结合基因组自身的剪接位点特征与编码偏倚进行整体推断，在灵敏度与特异度之间取得了更稳妥的平衡。

![GALBA sensitivity and specificity](../figures/external/galba2023_fig3_sn_sp_small_genomes.png)

*图：7 个小于 500 Mb 的基因组上，miniprot 比对、GALBA、BRAKER2 和 GeneMark 系列的基因水平灵敏度与特异度。引自 Brůna et al. 2023，《BMC Bioinformatics》，图 3，[doi:10.1186/s12859-023-05449-z](https://doi.org/10.1186/s12859-023-05449-z)，CC BY 4.0，未作修改。*

除了将蛋白比对转化为从头预测的提示外，GeMoMa 这类同源预测工具还会利用参考基因组中已知的基因结构与外显子相位信息，直接向目标基因组投射同源草案。Keilwagen 等（2018）以黑腹果蝇为测试对象，检验了选用不同单一近缘果蝇或联合多个果蝇近缘种作参考时的基因灵敏度与特异度。参考物种的亲缘距离会直接影响结果。适度引入多个近缘参考种能够弥补单一参考基因组中的基因缺失，不过流程也需要做好冗余比对过滤，避免假阳性随之上升。

![GeMoMa reference species](../figures/external/gemoma2018_fig3_sn_sp_reference_species.jpg)

*图：以不同或多种果蝇近缘种作参考时，GeMoMa 在黑腹果蝇上的基因灵敏度与特异度。引自 Keilwagen et al. 2018，《BMC Bioinformatics》，图 3，[doi:10.1186/s12859-018-2203-5](https://doi.org/10.1186/s12859-018-2203-5)，CC BY 4.0，未作修改。*

与全基因组批量提示不同，另一类可替代工具面向单位点精确比对，包括 Exonerate、Scipio 和 GeneWise。这类工具运行速度较慢。它们不用于全基因组扫描，仅在人工校对时针对少数位点或特定基因家族成员使用。其中，Exonerate 支持 protein2genome 剪接比对模式，便于开展灵活的局部比对；Scipio 擅长将已知蛋白映射回基因组，还原极短外显子与精确的内含子剪接位点；GeneWise 则是经典的容忍移码蛋白-基因组比对工具，遇到移码或疑难位点时，仍常用来核对 miniprot 和 Spaln 的比对结果。下表汇总了这八款工具的定位、适用场景、原始论文、研发实验室、权威度与评价出处。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [miniprot](https://github.com/lh3/miniprot) | 默认（蛋白提示） | 快速的蛋白到基因组剪接比对工具。 | [Bioinformatics 2023](https://doi.org/10.1093/bioinformatics/btad014) | Heng Li (Harvard University) | 标准 · 627 次 | 作者摘要原句：“It is tens of times faster than existing tools while achieving comparable accuracy on real data.”；GitHub 最后提交 2026-01 |
| [GenomeThreader](https://genomethreader.org/) | 备选 | 将蛋白或 cDNA 序列剪接比对到基因组的工具。 | [Information and Software Technology 2005](https://doi.org/10.1016/j.infsof.2005.09.005) | Stefan Kurtz (Universität Hamburg) | 成熟 · 416 次 | 无摘要或仓库说明可引；见原文 |
| Exonerate | 备选 | 通用序列比对工具，支持 protein2genome 剪接比对模式。 | [BMC Bioinformatics 2005](https://doi.org/10.1186/1471-2105-6-31) | Guy Slater (European Bioinformatics Institute) | 标准 · 3332 次 | 作者摘要原句：“The speed and accuracy of this approach compares favourably with existing methods.” |
| [Spaln](https://github.com/ogotoh/spaln) | 备选 | 带物种特异参数的 cDNA/蛋白到基因组剪接比对工具。 | [Bioinformatics 2008](https://doi.org/10.1093/bioinformatics/btn460) | Osamu Gotoh (Kyoto University) | 小众 · 63 次 | 作者摘要原句：“When the query and the target sequences are reasonably similar, e.g. between mammalian orthologs, Spaln runs one to two orders of magnitude faster than conventional approaches that rely on Blast search followed by dynamic-programming-based spliced alignment.”；GitHub 最后提交 2026-07 |
| [ProtHint](https://github.com/gatech-genemark/ProtHint) | 备选 | 把跨物种蛋白的剪接比对转成内含子和起始/终止位点提示；是 BRAKER2/BRAKER3（GeneMark-EP+/ETP 模式）中处理蛋白证据的步骤。GALBA 用的是 miniprot。 | [NAR Genomics and Bioinformatics 2021](https://doi.org/10.1093/nargab/lqaa108) | Mark Yu. Borodovsky (Georgia Institute of Technology) | 标准 · 1815 次 | GitHub 最后提交 2023-10 |
| [MetaEuk](https://github.com/soedinglab/metaeuk) | 备选 | 基于 MMseqs2，利用蛋白引导快速识别真核基因模型；可作为仅依赖蛋白证据的快速旁证。 | [Microbiome 2020](https://doi.org/10.1186/s40168-020-00808-x) | Eli Levy Karin (Max Planck Institute for Biophysical Chemistry) +1 | 成熟 · 360 次 | 作者摘要原句：“We used a benchmark of seven diverse, annotated genomes to show that MetaEuk is highly sensitive even under conditions of low sequence similarity to the reference database.”；GitHub 最后提交 2026-09 |
| [Scipio](https://www.webscipio.org/) | 备选 | 将已知蛋白映射回基因组以还原精确的外显子-内含子结构；适合人工校对少量基因家族成员。 | [BMC Research Notes 2011](https://doi.org/10.1186/1756-0500-4-265) | Martin Kollmar (Max Planck Institute for Biophysical Chemistry) | 小众 · 57 次 | 作者摘要原句：“Scipio and WebScipio have fundamentally been extended to better reconstruct very short exons and intron splice sites and to be better suited for cross-species gene structure predictions.” |
| GeneWise | 备选 | 经典的容忍移码蛋白-基因组比对工具；在疑难位点上仍可作为核对 miniprot 和 Spaln 结果的参照。 | [Genome Research 2004](https://doi.org/10.1101/gr.1865504) | Ewan Birney (European Bioinformatics Institute) | 标准 · 3142 次 | 论文摘要：“We present two algorithms in this paper: GeneWise, which predicts gene structure using similar protein sequences, and Genomewise, which provides a gene structure final parse across cDNA- and EST-defined spliced structure.” |


# 第 6 章 从头基因预测

在基因组完成重复序列屏蔽之后，注释流程进入 A2 阶段，即在屏蔽后的序列上借助从头算法或证据引导流程预测蛋白编码基因模型。本章对应仓库[主页第 5 节](../README.zh.md#section-5)，整合了该节对各类工具的技术说明、包含原始论文、实验室、权威度与评价的完整工具表，以及跨物种评测要点。文中相对链接均指回仓库主页。

运行本阶段算法的首要输入是一份已完成 soft-mask 的基因组组装。小写软屏蔽会标记转座子与简单重复区域，既防止转座元件内部的开放阅读框触发假阳性预测，又完整保留原始碱基供剪接位点和编码潜力模型读取。如果选用的流程支持引入外部证据提示（例如 BRAKER），则应同步附上 RNA 测序数据、同源蛋白序列或两者的组合，具体场景的输入搭配可对照[按场景列出的数据需求](../README.zh.md#data-needs)。输入条件直接约束了算法选型。Helixer 与 Tiberius 虽可仅凭基因组序列运行，但在已有 RNA 数据时，不应悄悄替代基于证据生成的 S1 草案。

现有工具按训练机制与流程定位可分为四组。第一组是依赖外部证据自动完成物种训练的完整流程，包括 BRAKER4 与 GALBA2，两者按数据条件互为替代。在同时具备 RNA-seq 和同源蛋白数据的 S1 场景下，默认运行实现 BRAKER3 方法的 BRAKER4；如果缺乏转录组而只有蛋白序列，BRAKER4 会转入 BRAKER2 模式。当目标基因组拥有高质量近缘物种蛋白时，S2 场景可改用 GALBA2，以 miniprot 的蛋白比对结果直接训练 AUGUSTUS。具体选型完全取决于手头的证据组合。

第二组是嵌套在自动化流程内部的预测引擎，即 GeneMark-ETP 与 AUGUSTUS，两者在功能上彼此互补。在 BRAKER4 内部，GeneMark-ETP 承袭了无证据自训练的 GeneMark-ES 与 RNA 引导的 GeneMark-ET 脉络，率先利用转录本和蛋白证据完成自训练并输出初始基因集；AUGUSTUS 随后以这些预测结果为训练集估算物种参数，再结合外部证据提示给出结构预测，最后由 TSEBRA 合并结果。单独运行它们只用于调试或对照。

第三组是无需针对新物种重新训练的深度学习预测器，涵盖 Helixer、Tiberius 与 ANNEVO，三者互为替代，主要承担 S13 对照轨道。这些模型在大规模多物种基因组上完成预训练，推理阶段直接读取原始 DNA 序列，省去了逐基因组构建训练集的步骤。在具体适用性上，Helixer 自带预训练植物模型，适合直接部署到植物基因组中；Tiberius 在目标物种与训练类群相符时精度最强；ANNEVO 则通过显式建模演化上下文应对跨类群注释任务。在早期的逐碱基预测版本中，Helixer 已能在木薯位点上仅凭 DNA 序列识别植物多外显子基因。下图给出了该木薯位点的预测示例。

![Helixer cassava locus](../docs/figures/catalog/05_helixer_cassava_locus.jpg)

*Helixer 在木薯某一位点预测的基因模型（图 3）。 Stiehler 等 2021，《Bioinformatics》图 3，doi:10.1093/bioinformatics/btaa1044，PMC8016489，CC BY。*

早期的逐碱基神经网络输出往往难以守住基因语法，仅凭概率阈值截取时，预测结果容易出现非典型剪接边界、缺失起止密码子或跨外显子移码。为此，Tiberius 与新版 Helixer 均采用深度学习与隐马尔可夫模型（HMM）耦合的架构。神经网络负责捕捉长程序列特征。HMM 解码层则强制约束外显子与内含子的合法拼接。从精确率与召回率评测来看，Tiberius 在哺乳动物基因组上明显超越传统从头工具，人类基因层面 F1 为 62%，次优从头工具只有 21%，从头精度已可与 BRAKER3 相当。在 Helixer 2026 方法论文中，研究者进一步在多个类群上评估了外显子级别的精确率与召回率。下面两幅图分别呈现了这两组基准对比。

![Tiberius precision-recall](../docs/figures/catalog/12_tiberius_pr_vs_peers.jpg)

*Tiberius 与同类基因预测工具的精确率-召回率对比（图 3）。 Gabriel、Becker、Hoff 与 Stanke 2024，《Bioinformatics》图 3，doi:10.1093/bioinformatics/btae685，PMC11645249，CC BY。*

![Helixer 2026 exon precision-recall](../docs/figures/catalog/06_helixer_2026_exon_pr.jpg)

*Helixer 2026 方法论文中的外显子级别精确率-召回率（图 1）。 Holst 等 2026，《Nature Methods》图 1，doi:10.1038/s41592-025-02939-1，PMC13076211，CC BY。*

不论底层采用经典概率图模型还是深度神经网络，基因预测算法都必须从 DNA 序列中识别几类保守特征，包括翻译起始位点（ATG）、剪接位点（GT/AG）、编码潜力曲线与下游 polyA 信号。第四组传统 HMM 预测器正是直接基于这些统计信号构建的，代表工具为 SNAP 与 GlimmerHMM，两者处于互补位置。其中 SNAP 采用可在新基因组上重新训练的半隐马尔可夫模型（semi-HMM），GlimmerHMM 则借助广义隐马尔可夫模型（GHMM）刻画真核外显子与内含子的长度分布。这类传统模型如今很少单独运行。它们通常仅在 MAKER2 或 EVM 的对比和整合流程中作为补充输入。下图示意了计算机基因预测用到的几类主要信号。

![Signals used in gene prediction](../figures/external/SCH_GSA_02_in_silico_gene_prediction.png)

*图：计算机基因预测用到的信号：polyA 信号、编码潜力曲线，以及起始位点（ATG）和剪接位点（GT/AG）。图片：[In-silico gene prediction.svg](https://commons.wikimedia.org/wiki/File:In-silico_gene_prediction.svg)，HumanAlligator，CC BY 4.0，来自 Wikimedia Commons。*

将局部序列信号组装为合法基因模型时，状态转移拓扑起决定作用。真核生物的内含子可以在密码子的任意相位插入外显子，因此结构预测所用的 HMM 必须按阅读框划分编码状态，只允许相位匹配的剪接转移通过。这套约束能防止拼接后的编码区发生移码。Tiberius 的解码层沿用了这一按阅读框划分的状态机设计。阅读基因注释与同源分析文献时，还常遇到另一类名为 profile 隐马尔可夫模型的工具，它以匹配、插入和删除三类状态描述多序列比对中的位点保守性，主要服务于蛋白结构域搜索与远缘同源检索。把基因结构 HMM 与 profile HMM 区分开来，有助于避免混淆结构解码与序列比对两类底层模型。下面两幅图依次展示了 Tiberius 的状态转移结构与 profile 隐马尔可夫模型的基本状态。

![Tiberius HMM states](../figures/external/tiberius2024_fig2_hmm_states.jpg)

*图：Tiberius 所用 HMM 的状态及转移，编码状态按阅读框划分。引自 Gabriel et al. 2024，《Bioinformatics》，图 2，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*

![Profile hidden Markov model](../figures/external/SCH_GFA_04_profile_hmm.png)

*图：profile 隐马尔可夫模型的状态：匹配、插入和删除。图片：[Profile Hidden Markov Model.png](https://commons.wikimedia.org/wiki/File:Profile_Hidden_Markov_Model.png)，Accelrys，CC BY 4.0，来自 Wikimedia Commons。*

对于免训练的深度学习预测器，测试物种与训练集的亲缘关系直接制约预测表现。在人、牛和白鲸三个哺乳动物基因组上，将 HelixerPost 的脊椎动物模型、哺乳动物模型与输入 soft-mask 序列的 Tiberius 并行比较可以看到，当训练类群更贴近目标物种且重复区域完成软屏蔽时，外显子、内含子和全基因层面的精确率与召回率整体更高。即便在同一演化大类内部，模型精度也会随着物种分化时间拉长而逐步回落。以小鼠为参照，Tiberius 在不同测试物种上的外显子与基因水平 F1 随分化时间增加呈下降趋势。这一衰减规律划定了模型迁移的边界。若将 Tiberius 用于植物基因组注释，必须加载专门在植物数据上训练的模型权重，不能直接套用哺乳动物模型。下面两幅图分别呈现了多物种精确率与召回率对照，以及物种分化时间对 Tiberius 预测精度的影响。

![Helixer precision and recall](../figures/external/helixer2026_fig2_pr_vertebrate_mammals.png)

*图：HelixerPost 脊椎动物模型、哺乳动物模型与 Tiberius（含 soft-mask 输入）在人、牛和白鲸上的外显子、基因和内含子精确率与召回率。引自 Holst et al. 2026，《Nature Methods》，图 2，[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)，CC BY 4.0，未作修改。*

![Tiberius accuracy and divergence](../figures/external/tiberius2024_fig4_accuracy_vs_divergence.jpg)

*图：Tiberius 在各测试物种上的外显子和基因水平 F1，横轴为该物种与小鼠的分化时间。引自 Gabriel et al. 2024，《Bioinformatics》，图 4，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*

以下表格汇总了十二款常用基因预测工具。表格列明了各软件在 A2 阶段的角色定位、适用场景、原始论文、通讯作者与所属机构、文献权威度分档，以及仓库维护时间与评测出处，便于按实际数据条件对照选型。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [AUGUSTUS](https://github.com/Gaius-Augustus/Augustus) | 备选 | 结合 RNA 与蛋白证据提示（hints）的 HMM 基因预测工具。 | [Bioinformatics 2008](https://doi.org/10.1093/bioinformatics/btn013) | Mario Stanke (University of California, Santa Cruz) | 标准 · 2763 次 | GitHub 最后提交 2026-11 |
| [BRAKER4](https://github.com/Gaius-Augustus/BRAKER4) | 默认（S1） | BRAKER4 是 BRAKER3 的 Snakemake 重构版：结合 RNA-seq 和蛋白证据运行 GeneMark-ETP 与 AUGUSTUS，并由 TSEBRA 合并结果。方法论文仍引 BRAKER3（见下）；无法使用容器时回退至基于 braker.pl 的 BRAKER3。仅输入蛋白时，运行的是最早作为 BRAKER2 发表的模式（GeneMark-EP+，doi:10.1093/nargab/lqaa108）。 | [Genome Research 2024](https://doi.org/10.1101/gr.278090.123) | Katharina J. Hoff (Universität Greifswald) | 标准 · 1004 次 | 所引 BRAKER3 论文：在 11 个基因组上优于 BRAKER1、BRAKER2、MAKER2、Funannotate 和 FINDER，转录本 F1 比 BRAKER1/2 平均高约 20 个百分点（doi:10.1101/gr.278090.123）。；GitHub 最后提交 2026-11 |
| [GALBA2](https://github.com/Gaius-Augustus/GALBA2) | 分支 S2 | GALBA2 是 GALBA 的 Snakemake 移植版，利用近缘物种蛋白的 miniprot 比对结果训练 AUGUSTUS（S2）。方法论文仍引 GALBA（见下）；原版 GALBA 作为回退方案。 | [BMC Bioinformatics 2023](https://doi.org/10.1186/s12859-023-05449-z) | Katharina J. Hoff (Universität Greifswald) | 成熟 · 127 次 | GitHub 最后提交 2026-11 |
| [SNAP](https://github.com/KorfLab/SNAP) | 备选 | 可在新基因组上重新训练的半隐马尔可夫（semi-HMM）从头基因预测工具。 | [BMC Bioinformatics 2004](https://doi.org/10.1186/1471-2105-5-59) | Ian F. Korf (Wellcome Sanger Institute) | 标准 · 3585 次 | GitHub 最后提交 2022-10 |
| [GlimmerHMM](https://ccb.jhu.edu/software/glimmerhmm/) | 备选 | 基于广义隐马尔可夫模型（GHMM）的真核从头基因预测工具。 | [Bioinformatics 2004](https://doi.org/10.1093/bioinformatics/bth315) | William H. Majoros | 标准 · 2180 次 | 无摘要或仓库说明可引；见原文 |
| [Tiberius](https://github.com/Gaius-Augustus/Tiberius) | 分支 S13 | 结合端到端深度学习与 HMM 的从头基因预测工具。 | [Bioinformatics 2024](https://doi.org/10.1093/bioinformatics/btae685) | Lars Gabriel (Universität Greifswald) +1 | 较新 · 69 次 | 作者：在哺乳动物基因组上训练和测试；人类基因层面 F1 为 62%，次优从头工具为 21%，从头精度可与 BRAKER3 相当（doi:10.1093/bioinformatics/btae685）。用于植物需有植物训练的模型。；作者摘要原句：“It significantly outperforms existing ab initio methods, achieving F1 scores of 62% at gene level for the human genome, compared to 21% for the next best ab initio method.”；GitHub 最后提交 2026-11 |
| [GeneMark-ETP](https://github.com/gatech-genemark/GeneMark-ETP) | 备选 | 整合转录本与蛋白证据并支持自训练的基因预测工具（BRAKER3 的核心组件）。 | [Genome Research 2024](https://doi.org/10.1101/gr.278373.123) | Mark Yu. Borodovsky (Georgia Institute of Technology) | 成熟 · 276 次 | 作者摘要原句：“GeneMark-ETP outperforms gene finders using a single type of extrinsic evidence.”；GitHub 最后提交 2025-04 |
| [ANNEVO](https://github.com/xjtu-omics/ANNEVO) | 分支 S13 | 对演化上下文建模的深度学习从头基因注释工具。 [preprint] | [Nature Methods 2026](https://doi.org/10.21203/rs.3.rs-6402260/v1) | Kai Ye (First Affiliated Hospital of Xi'an Jiaotong University) | 较新 · 56 次 | 作者摘要原句：“Through extensive benchmarking on 566 species, we demonstrate that ANNEVO significantly outperforms existing ab initio methods and achieves performance comparable to state-of-the-art annotation pipelines.”；GitHub 最后提交 2026-08 |
| [Helixer](https://github.com/weberlab-hhu/Helixer) | 分支 S13 | 结合深度学习与 HMM 的从头基因预测工具，仅凭基因组序列即可运行，自带预训练植物模型；作为 S13 对照轨道。2020 年论文（doi:10.1093/bioinformatics/btaa1044）描述的是早期逐碱基预测版本。 | [Nature Methods 2025](https://doi.org/10.1038/s41592-025-02939-1) | Marie Bolger (Forschungszentrum Jülich) | 成熟 · 239 次 | 作者摘要原句：“The accurate identification of genes is vital for understanding biological function, yet this remains challenging across many newly sequenced or less-studied species.”；GitHub 最后提交 2026-11 |
| [GeneMark-ES](https://github.com/gatech-genemark/GeneMark-E-Docs) | 备选 | 无需外部证据的自训练从头基因预测；GeneMark-ET/EP+/ETP 的基础。 | [Nucleic Acids Research 2005](https://doi.org/10.1093/nar/gki937) | Alexandre Lomsadze (Georgia Institute of Technology) | 标准 · 1098 次 | GitHub 最后提交 2020-10 |
| [GeneMark-ET](https://github.com/gatech-genemark/GeneMark-E-Docs) | 备选 | 以 RNA-seq 内含子提示引导的 GeneMark 自训练；BRAKER1 内部使用。 | [Nucleic Acids Research 2014](https://doi.org/10.1093/nar/gku557) | Mark Yu. Borodovsky (Georgia Institute of Technology) | 标准 · 607 次 | 作者摘要原句：“We demonstrated in computational experiments that the proposed method of incorporation of 'unassembled' RNA-Seq reads improves the accuracy of gene prediction; particularly, for the 1.3 GB genome of Aedes aegypti the mean value of prediction Sensitivity and …”；GitHub 最后提交 2020-10 |
| [BRAKER2](https://github.com/Gaius-Augustus/BRAKER) | 备选 | 缺少 RNA-seq 时用蛋白提示训练的 BRAKER 模式（GeneMark-EP+ 与 AUGUSTUS）。 | [NAR Genomics and Bioinformatics 2021](https://doi.org/10.1093/nargab/lqaa108) | Mark Yu. Borodovsky (Georgia Institute of Technology) | 标准 · 1815 次 | GitHub 最后提交 2026-11 |

独立跨物种评测表明，从头预测的实际效果高度依赖组装连续性与外部证据配置。G3PO 基准研究基于 147 个物种的人工核对基因，对常用从头预测工具开展了系统评测，结论指出在草图组装上仅凭序列从头预测基因结构非常困难（doi:10.1186/s12864-020-6707-9）。碎片化组装会直接打断外显子链条。组装缺口与局部碱基错误也会导致阅读框截断和剪接误判。在植物基因组方面，一项覆盖五个植物基因组、系统比较 BRAKER 与 MAKER 的研究明确建议，将证据预测与从头预测结合使用（doi:10.1002/aps3.11533）。在拥有转录组或近缘蛋白数据时，注释实践仍应以证据引导的 S1 或 S2 流程为主线，并以深度学习预测器作为 S13 独立对照轨道排查遗漏位点与边界差异。


# 第 7 章 DNA 语言模型预测

深度学习进入真核基因组注释领域后，基于 DNA 语言模型的基因预测逐渐发展为一条独立的技术路线。本章内容对应仓库[主页第 6 节](../README.zh.md#section-6)，收录该节的工具说明、评测要点，以及附带原始论文、实验室、权威度与评价出处的完整工具表，文中相对链接均指回主仓库。这类工具在本库中的定位相当克制。除非另有书面说明，基于 DNA 语言模型的基因预测工具仅作为 S13 对照轨道运行，输出结果也只用于对照参考，不直接充当主流程的最终注释模型。部署常规 S13 对照轨道需要两项基础条件：一份已完成 soft-mask 的基因组，以及足以支撑模型推理的 GPU 算力；不同应用场景的具体输入规范可参阅[按场景列出的数据需求](../README.zh.md#data-needs)。

按输出形态与下游衔接方式划分，现有工具可分为三个功能层级，不同模型在注释链条中的落点差异明显。第一类为基于语言模型的基因预测工具，内部各方案彼此可替代，代表方案包括 Carbon-A + Carbon Annotation Database (CADB) 与 GENATATORs；这类工具能够直接从序列输出基因模型，但在本库中仅作对照轨道，结果在采信前必须先用 BUSCO 和 PSAURON 核对。第二类为碱基级切分模型，内部方案同样彼此可替代，包括 SegmentNT、Nucleotide Transformer v3 (NTv3) 与 GENA-LM；它们以单碱基分辨率逐位点输出外显子、内含子和剪接位点的概率分布，适合作为注释提示。这类输出不能直接用作最终模型。

第三类模型与前两类构成互补关系。这类只提供特征的基础模型本身不输出基因结构，其中基于植物基因组训练的 AgroNT 与 PlantCaduceus 以及跨物种的 Evo 2，主要对外提供序列嵌入与变异效应等表征。除上述三组工具外，本章表格还收录了 DNABERT、早期版本的 Nucleotide Transformer（NTv3 之前的 v1/v2）以及长上下文模型 HyenaDNA，它们属于早期需按任务微调的预训练底座或研究向长序列模型，均不直接充当基因预测器。

要看清 DNA 语言模型在基因结构预测中的长短板，可以先对照成熟的端到端神经网络预测框架。单靠逐碱基打分很难保证基因结构自洽。在 Helixer 与 Tiberius 的设计中，前端均以卷积层和 LSTM 模块从序列中逐碱基推断状态概率（Helixer 进一步借助双向 LSTM 同时输出类别与相位概率），末端再由 HMM 层将逐碱基概率整理为完整的基因结构。下方两幅架构图分别展示了 Helixer 的预测过程与 Tiberius 的 CNN-LSTM 结构。

![Helixer prediction process](../figures/external/helixer2026_fig3_prediction_process.png)

*图：Helixer 的预测过程：卷积层和双向 LSTM 逐碱基给出类别和相位概率，再由 HMM 整理成基因模型。引自 Holst et al. 2026，《Nature Methods》，图 3，[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)，CC BY 4.0，未作修改。*

![Tiberius CNN-LSTM architecture](../figures/external/tiberius2024_fig1_cnn_lstm_architecture.jpg)

*图：Tiberius 的 CNN-LSTM 结构，最后由 HMM 层给出完整的基因结构。引自 Gabriel et al. 2024，《Bioinformatics》，图 1，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*

与带显式 HMM 解码层的基因预测器相比，直接执行碱基级切分的 DNA 语言模型更容易受到输入窗口位置的影响。在 Ebbert 等人对 APOE 的评测中，随着目标核苷酸在输入序列中所处位置的变化，SegmentNT 给出的外显子概率随之偏移。受这种位置偏差制约，碱基级切分模型的原始概率难以独立稳定成模。原始概率只适合作为下游注释提示。

![SegmentNT position bias](../figures/external/segmentnt2026_fig2_position_bias_apoe.jpg)

*图：SegmentNT 对 APOE 给出的外显子概率，随核苷酸在输入序列中的位置而变化。引自 Ebbert et al. 2026，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkag704](https://doi.org/10.1093/nar/gkag704)，CC BY 4.0，未作修改。*

评估神经网络或 DNA 语言模型基因预测器时，不能只看单一物种或单一碱基指标。外显子准确不代表完整基因准确。Holst 等人在人、牛和白鲸基因组上对比了 HelixerPost 脊椎动物模型、哺乳动物模型以及含 soft-mask 输入的 Tiberius，从外显子、内含子和基因三个层级呈现了精确率与召回率的差异，表明训练类群范围与 soft-mask 输入处理都会影响实际表现。Gabriel 等人进一步以测试物种与小鼠的分化时间为横轴，绘制了 Tiberius 的外显子和基因水平 F1，反映出跨物种预测精度受进化距离制约。面对缺少近缘训练数据的非模式物种时，将语言模型结果限定为 S13 对照轨道并在采信前用 BUSCO 和 PSAURON 复核，是控制注释误差的稳妥做法。

![Helixer precision and recall](../figures/external/helixer2026_fig2_pr_vertebrate_mammals.png)

*图：HelixerPost 脊椎动物模型、哺乳动物模型与 Tiberius（含 soft-mask 输入）在人、牛和白鲸上的外显子、基因和内含子精确率与召回率。引自 Holst et al. 2026，《Nature Methods》，图 2，[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)，CC BY 4.0，未作修改。*

![Tiberius accuracy and divergence](../figures/external/tiberius2024_fig4_accuracy_vs_divergence.jpg)

*图：Tiberius 在各测试物种上的外显子和基因水平 F1，横轴为该物种与小鼠的分化时间。引自 Gabriel et al. 2024，《Bioinformatics》，图 4，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*


![PlantGFM gene generation and evaluation](../figures/external/GSA_07_S06_plantgfm2026_fig2_gene_prediction_benchmark.jpg)

*图：植物 DNA 语言模型 PlantGFM 用于生成新的基因序列：生成流程；Helixer 和 AUGUSTUS 在天然基因、生成序列和阴性对照序列中预测到基因的比例；候选生成基因的筛选；天然基因与生成序列的语言模型嵌入；以及两个生成蛋白的 AlphaFold2 预测结构。引自 Li et al. 2026，《Advanced Science》，图 2，[doi:10.1002/advs.75772](https://doi.org/10.1002/advs.75772)，CC BY 4.0，未作修改。*

下表汇总了本章收录的全部 11 个工具。表格完整列出各工具的原始论文、通讯作者实验室、权威度档位、被引次数与评价出处，读表时需同时留意方法成熟度与证据来源。DNABERT、早期版本的 Nucleotide Transformer 与 Evo 2 已积累较高引用量，属于本领域的标准基线；AgroNT、PlantCaduceus、GENA-LM 与 HyenaDNA 也已具备较成熟的社区验证；SegmentNT 虽已发表于期刊，引用仍在积累期。直接面向基因预测的 Carbon-A、NTv3 与 GENATATORs 仍处于预印本或早期发布阶段，表中评价多引自作者摘要原句（GENATATORs 无摘要或仓库说明可引，须查阅原文），独立第三方基准尚不充分，纳入实际流程前应结合目标物种的实测表现独立核验。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Carbon-A + Carbon Annotation Database (CADB)](https://huggingface.co/HuggingFaceBio/Carbon-A-1.2B) | 备选 | 含 1.2B 参数的编码器模型，直接从真核生物 DNA 预测蛋白编码基因并给出单基因置信度；配套 CADB 库已将其用于注释 GenBank 组装（共 566M 个位点）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.10.20.760448) | Qiuyi Li (Beijing Academy of Artificial Intelligence) | 较新 · 0 次 | 作者摘要原句：“Across 42 benchmark genomes, Carbon-A achieves the highest overall nucleotide-, exon-, and gene-level F1 scores among the evaluated models.” |
| [Nucleotide Transformer v3 (NTv3)](https://github.com/instadeepai/nucleotide-transformer) | 备选 | 长上下文跨界 DNA 基础模型；文中报告其在哺乳动物、植物与昆虫上的基因注释表现优于传统从头预测工具。 | [bioRxiv (Cold Spring Harbor Laboratory) 2025](https://doi.org/10.64898/2025.12.22.695963) | Thomas Pierrot | 较新 · 48 次 | 作者摘要原句：“Leveraging these learned functional representations, NTv3 outperforms leading ab initio gene predictors across mammals, plants and insects, with fewer spurious gene models and improved recovery and reduced fragmentation of long genes.”；GitHub 最后提交 2026-11 |
| GENATATORs | 备选 | 基于 DNA 语言模型的从头基因注释工具（2026 预印本）。 | [Lecture notes in computer science 2026](https://doi.org/10.64898/2026.06.17.732686) | Aleksei Shmelev (National Research University Higher School of Economics) | 较新 · 1 次 | 无摘要或仓库说明可引；见原文 |
| [AgroNT](https://huggingface.co/InstaDeepAI/agro-nucleotide-transformer-1b) | 备选 | 在 48 个食用植物基因组上训练的 DNA 语言模型，下游可用于调控元件与剪接位点等预测任务。 | [Communications Biology 2024](https://doi.org/10.1038/s42003-024-06465-2) | Thomas Pierrot +1 | 成熟 · 148 次 | 论文摘要：“We present AgroNT, a foundational large language model trained on genomes from 48 plant species with a predominant focus on crop species.” |
| [PlantCaduceus](https://github.com/kuleshov-group/PlantCaduceus) | 备选 | 单碱基分辨率的跨物种植物 DNA 语言模型，支持剪接位点、TIS 与 TTS 等注释任务。 | [Proceedings of the National Academy of Sciences 2025](https://doi.org/10.1073/pnas.2421738122) | Jingjing Zhai (Cornell University) +3 | 成熟 · 114 次 | 论文摘要：“We introduce PlantCaduceus, a plant DNA LM that learns evolutionary conservation patterns in 16 angiosperm genomes by modeling both DNA strands simultaneously.”；GitHub 最后提交 2026-11 |
| [Evo 2](https://github.com/ArcInstitute/evo2) | 备选 | 跨生命域的基因组语言模型，提供外显子/内含子边界识别与变异效应预测的零样本（zero-shot）特征。 | [Nature 2026](https://doi.org/10.1101/2025.02.18.638918) | Patrick D. Hsu (Arc Research Institute) +1 | 标准 · 722 次 | 作者摘要原句：“Evo 2 learns to accurately predict the functional impacts of genetic variation—from noncoding pathogenic mutations to clinically significant BRCA1 variants—without task-specific fine-tuning.”；GitHub 最后提交 2026-06 |
| [SegmentNT](https://github.com/instadeepai/nucleotide-transformer) | 备选 | 以 Nucleotide Transformer 为主干，在单碱基分辨率上将 DNA 切分为外显子、内含子、剪接位点和调控元件。 | [Nature Methods 2025](https://doi.org/10.1038/s41592-025-02881-2) | Thomas Pierrot | 较新 · 47 次 | 论文摘要：“Here we frame the genome annotation problem as multilabel semantic segmentation and introduce a methodology for fine-tuning pretrained DNA foundation models to segment 14 different genic and regulatory elements at single-nucleotide resolution.”；GitHub 最后提交 2026-11 |
| [GENA-LM](https://github.com/AIRI-Institute/GENA_LM) | 备选 | 面向长序列输入的开源 DNA 语言模型，含剪接位点和注释微调任务；仅作研究对照轨道，并非基因预测器。 | [Nucleic Acids Research 2025](https://doi.org/10.1093/nar/gkae1310) | Veniamin Fishman (Institute of Cytology and Genetics) +2 | 成熟 · 196 次 | 论文摘要：“To address this need, we introduce GENA language model (GENA-LM), a suite of transformer-based foundational DNA language models capable of handling input lengths up to 36 000 base pairs.”；GitHub 最后提交 2026-11 |
| [DNABERT](https://github.com/jerryji1993/DNABERT) | 备选 | 较早的 BERT 式 DNA 语言模型；需按任务微调的基础模型，不是基因预测器。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab083) | Han Liu (Northwestern University) +1 | 标准 · 1789 次 | 作者摘要原句：“We compared DNABERT to the most widely used programs for genome-wide regulatory elements prediction and demonstrate its ease of use, accuracy and efficiency.”；GitHub 最后提交 2026-01 |
| [Nucleotide Transformer](https://github.com/instadeepai/nucleotide-transformer) | 备选 | 多物种 DNA 基础模型（NTv3 之前的 v1/v2）；可微调或探针用于剪接位点等任务。 | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02523-z) | M. Lopez +1 | 标准 · 1083 次 | 作者摘要原句：“Here, we present an extensive study of foundation models pre-trained on DNA sequences, named Nucleotide Transformer, ranging from 50 million up to 2.5 billion parameters and integrating information from 3,202 human genomes and 850 genomes from diverse species.”；GitHub 最后提交 2026-11 |
| [HyenaDNA](https://github.com/HazyResearch/hyena-dna) | 备选 | 单碱基分辨率的长上下文 DNA 模型（预印本）；研究用途。 | [arXiv 2023](https://doi.org/10.48550/arxiv.2306.15794) | Chris Ré | 成熟 · 385 次 | 作者摘要原句：“HyenaDNA scales sub-quadratically in sequence length (training up to 160x faster than Transformer), uses single nucleotide tokens, and has full global context at each layer.”；GitHub 最后提交 2025-04 |


# 第 8 章 注释转移（lift-over）

当目标物种或近缘单倍型已有经过人工审定的参考注释时，将既有基因模型直接投射到新组装上，往往比从头预测更稳妥。这一流程对应整体注释体系中的 A2b / S11 / S4 阶段，相关说明、评测要点与完整工具表汇总自仓库[主页第 7 节](../README.zh.md#section-7)。注释转移高度依赖参考质量。开展转移前，需要备齐近缘且已审定的参考 GFF（同种或可信单倍型）以及目标基因组。若计划申报完整 S11，还需在基础序列之外准备补缺（gap-fill）证据；仅申报 S11-lite 时则无此要求。各场景对应的详细输入清单，可回查仓库中的[按场景列出的数据需求](../README.zh.md#data-needs)。

实际分析中，注释转移工具按技术路径分为三组：坐标转移、基于同源的预测，以及转移后的检查与打磨。同种单倍型或极近缘物种之间序列高度保守，通常优先采用坐标转移。这一组包含 Liftoff、LiftOn、Comparative Annotation Toolkit (CAT) 与 GrAnnoT。这四款工具互为可替代方案。Liftoff 将参考注释投射到同种或近缘目标组装上，在两版人类参考基因组间可准确映射 99.9% 的基因，平均序列一致性超过 99.9%。当手头已有近缘且经人工审校的参考（S11）时，兼顾蛋白信息的 LiftOn 比单独使用 Liftoff 更稳妥；它在 Liftoff 的 DNA 比对基础上整合 miniprot 蛋白比对，能提高基因组尺度的注释精度，也适用于亲缘稍远的物种。

若已通过 Cactus 构建多基因组全序列比对并得到 HAL 文件，应选用 Comparative Annotation Toolkit (CAT)；它将全基因组比对投射与从头预测结果加以整合，并在多基因组比对上借助 AUGUSTUS 的比较模式 AugustusCGP 同步预测基因。泛基因组图谱则对应另一套表示方式。当多份组装已整合为泛基因组图（GFA），可由 GrAnnoT 将 GFF3 注释转移至图内嵌合的各个基因组，同步输出图注释（GAF）与单基因组 GFF3。完成坐标投射后，可利用 LiftoffTools 绘制基因顺序点图，直接核验 GRCh38 与 CHM13 等组装间的基因排布与序列一致性。

![LiftoffTools gene order dot plot](../figures/external/liftofftools_fig1_grch38_chm13_gene_order_dotplot.jpg)

*图：LiftoffTools 点图：注释转移后 GRCh38 与 CHM13 上的基因顺序，颜色表示序列一致性。引自 Shumate 和 Salzberg，《LiftoffTools》，F1000Research，图 1，[doi:10.12688/f1000research.124059.2](https://doi.org/10.12688/f1000research.124059.2)，CC BY 4.0，未作修改。*

亲缘越远，纯坐标映射越容易失真。当参考基因组与目标组装之间的分歧超出坐标直接投射的适用边界，应转入基于同源的预测策略。这一类别包括 GeMoMa 与 TOGA2，两者互为可替代方案，面对较远参考时都比坐标转移更适用。GeMoMa 对应分支 S2，它依据参考蛋白序列、保守内含子位置及可选的 RNA-seq 数据在目标基因组上预测新基因模型；正如黑腹果蝇基准评测所示，选用不同近缘果蝇物种或联合多个参考种，会直接左右基因层面的灵敏度与特异度。TOGA2 是 TOGA 的快速升级版，方法论文仍引用 2023 年发表的 TOGA 研究；它经由全基因组比对链投射基因，并同步完成直系同源推断，适合演化跨度更大的物种比较。

![GeMoMa reference species](../figures/external/gemoma2018_fig3_sn_sp_reference_species.jpg)

*图：以不同或多种果蝇近缘种作参考时，GeMoMa 在黑腹果蝇上的基因灵敏度与特异度。引自 Keilwagen et al. 2018，《BMC Bioinformatics》，图 3，[doi:10.1186/s12859-018-2203-5](https://doi.org/10.1186/s12859-018-2203-5)，CC BY 4.0，未作修改。*

无论是坐标投射还是同源预测，首轮产出的注释都难免混入结构异常或遗漏位点。因此还需要检查与打磨。LiftoffTools、GENESPACE 与 SynGAP 构成互补组合，按先诊断后修正的顺序衔接。LiftoffTools 负责比较不同组装间的转移注释，自动检出基因序列变异、共线性变动和拷贝数变化，先筛出发生改变的基因。GENESPACE 整合保守基因顺序与直系同源分析，界定多套基因组中全部基因的预期物理位置，从而揭示共线性缺口并定位缺失或新增基因；在八个禾本科基因组的比较中，这一框架能直观呈现玉米基因模型在各基因组里缺少同线性直系同源基因的比例。完成诊断检查后，再由 SynGAP 借助近缘已注释基因组的共线性关系，检出并修正缺失、拆分或错误合并的基因模型，这一步骤对应跨单倍型的 LM05 打磨流程。

![GENESPACE synteny map](../figures/external/genespace2022_fig3_grass_riparian_synteny.jpg)

*图：GENESPACE 在八个禾本科基因组间的同线性图，并给出玉米基因模型在各基因组中缺少同线性直系同源基因的比例。引自 Lovell et al. 2022，《eLife》，图 3，[doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526)，CC BY 4.0，未作修改。*

![Lift-over annotation transfer and structural variant validation](../figures/external/GSA_08_S04_liftover_transfer_structural_variant_validation.png)

*图：参考基因注释迁移（Lift-over）及结构变异位点校验流程。共线性基因实现 1:1 坐标映射，串联重复区域需检出额外拷贝并复核读码框，缺失或倒位位点则标记开放阅读框破坏或基因丢失。示意图，为本仓库绘制。*

下表汇总了本章涉及的十款工具，依次给出流程角色（分支 S2、分支 S11 或备选）、适用场景、原始论文、通讯作者与所属机构、权威度档位及被引次数，以及相应的出处评价与代码库提交记录。选型时可按表逐项核查。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [GeMoMa](https://www.jstacs.de/index.php/GeMoMa) | 分支 S2 | 利用内含子位置保守性及可选 RNA-seq 数据的同源基因预测工具。 | [Methods in molecular biology 2019](https://doi.org/10.1007/978-1-4939-9173-0_9) | Jens Keilwagen (Julius Kühn-Institut) | 标准 · 617 次 | 无摘要或仓库说明可引；见原文 |
| [Liftoff](https://github.com/agshumate/Liftoff) | 分支 S11 | 将参考基因组注释投射到同种或近缘物种目标组装上的工具。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btaa1016) | Alaina Shumate (Johns Hopkins University) | 标准 · 1144 次 | 作者摘要原句：“We show that Liftoff can accurately map 99.9% of genes between two versions of the human reference genome with an average sequence identity >99.9%.”；GitHub 最后提交 2023-08 |
| [LiftOn](https://github.com/Kuanhao-Chao/LiftOn) | 分支 S11 | 结合 DNA（Liftoff）与蛋白（miniprot）比对结果以改进注释转移质量。 | [Genome Research 2024](https://doi.org/10.1101/gr.279620.124) | Kuan-Hao Chao (Johns Hopkins University) | 较新 · 51 次 | 作者摘要原句：“Here we introduce LiftOn, a homology-based software tool that integrates DNA and protein alignments to enhance the accuracy of genome-scale annotation and to allow mapping between relatively distant species.”；GitHub 最后提交 2026-10 |
| [Comparative Annotation Toolkit (CAT)](https://github.com/ComparativeGenomicsToolkit/Comparative-Annotation-Toolkit) | 分支 S11 | 通过 Cactus 全基因组比对投射基因注释，并与从头预测结果合并。 | [Genome Research 2018](https://doi.org/10.1101/gr.233460.117) | Benedict Paten (Howard Hughes Medical Institute) | 成熟 · 141 次 | 作者摘要原句：“We show that CAT can be used to improve annotations on the rat genome, annotate the great apes, annotate a diverse set of mammals, and annotate personal, diploid human genomes.”；GitHub 最后提交 2025-05 |
| [GrAnnoT](https://forge.ird.fr/diade/dynadiv/grannot) | 备选 | 通过泛基因组图（GFA）将 GFF3 注释转移至图内嵌合的各个基因组，输出图注释（GAF）与单基因组 GFF3。 | [Peer Community Journal 2025](https://doi.org/10.24072/pcjournal.651) | François Sabot (Institut de Recherche pour le Développement) | 较新 · 10 次 | 论文摘要：“We introduce here GrAnnoT, a tool designed for an efficient and reliable integration of annotation information in such variation graphs.” |
| [TOGA2](https://github.com/hillerlab/TOGA2) | 备选 | TOGA2 是 TOGA 的快速升级版，基于全基因组比对将注释投射与直系同源推断整合在一起。方法论文仍引 TOGA（见下）。 | [Science 2023](https://doi.org/10.1126/science.abn3107) | Michael Hiller (Goethe University Frankfurt) +1 | 成熟 · 237 次 | GitHub 最后提交 2026-11 |
| [LiftoffTools](https://github.com/agshumate/LiftoffTools) | 备选 | 比较不同组装间的转移注释结果，分析基因序列变异、共线性与拷贝数变化。 | [F1000Research 2022](https://doi.org/10.12688/f1000research.124059.2) | Alaina Shumate (Johns Hopkins University) | 小众 · 22 次 | 论文摘要：“Here we present LiftoffTools, a toolkit to automate the detection and analysis of gene sequence variants, synteny, and gene copy number changes.”；GitHub 最后提交 2023-08 |
| [GENESPACE](https://github.com/jtlovell/GENESPACE) | 备选 | 基于共线性约束做跨基因组直系同源分析，并在共线性背景下定位缺失或新增基因。 | [eLife 2022](https://doi.org/10.7554/eLife.78526) | John T. Lovell (Lawrence Berkeley National Laboratory) | 成熟 · 439 次 | 论文摘要：“Here, we present GENESPACE, which addresses these challenges by integrating conserved gene order and orthology to define the expected physical position of all genes across multiple genomes.”；GitHub 最后提交 2025-01 |
| [SynGAP](https://github.com/yanyew/SynGAP) | 备选 | 利用与近缘已注释基因组的共线性关系，检出并修正缺失、拆分或错误合并的基因模型；对应跨单倍型的 LM05 打磨步骤。 | [Genome biology 2024](https://doi.org/10.1186/s13059-024-03359-8) | Chengjie Chen (South China Agricultural University) +1 | 较新 · 18 次 | 作者摘要原句：“SynGAP offers exceptional capabilities in the improvement of gene structure annotation quality and the profiling of integrative gene synteny between species.”；GitHub 最后提交 2025-12 |
| [AugustusCGP](https://github.com/Gaius-Augustus/Augustus) | 备选 | AUGUSTUS 的比较模式，在多基因组比对上同时预测基因；CAT 使用它。 | [Bioinformatics 2016](https://doi.org/10.1093/bioinformatics/btw494) | Stefanie König (Universität Greifswald) +1 | 小众 · 70 次 | GitHub 最后提交 2026-11 |


# 第 9 章 合并器与注释流程

真核基因组结构注释进入 A4 阶段后，工作流往往需要在两类工具之间取舍：一类是负责合并多套草案基因集的合并器，另一类是封装整套预测与整合步骤的端到端注释流程。本章对应[主页第 8 节](../README.zh.md#section-8)，将两类工具的适用边界、附带原始论文与维护信息的完整工具表以及跨流程评测要点汇总在一起，文中相对链接均指回仓库。两类工具分工明确。

运行合并器的前提，是上游已产出两套及以上的草案基因集或转录本组装结果（亦可两者兼有），并备齐用于打分的 RNA、蛋白与剪接位点证据；各场景对应的输入清单可查阅[按场景列出的数据需求](../README.zh.md#data-needs)。落到单个基因位点时，来自转录本、蛋白、从头预测、深度学习和注释转移的证据经常互有分歧，例如某一来源多划出一个外显子，或者把相邻基因错误并入同一模型。EVidenceModeler (EVM)、TSEBRA、Mikado 以及 PASA 更新环节的任务，就是在这些冲突中保留受多数证据支持的结构。实际项目里，EVM 无需每例必跑。它只用于 S14 分支或真正的双轨合并。

![Evidence combination at one locus](../docs/figures/guide/structure_evidence_combination_v2.png)

*图：合并器在一个位点上做什么。转录本、蛋白、从头预测、深度学习和注释转移的证据常常不一致（例如只有一个来源多出一个外显子，或把相邻基因并了进来）。EVidenceModeler、TSEBRA、Mikado 或 PASA 更新保留多数证据支持的结构。演示位点；示意图，为本仓库绘制，不是对已发表图的重画。*

按功能划分，本章工具分为按输入形态选择的合并器与整套封装的端到端流程两大类，同组内部彼此可替代。合并器主要包括 TSEBRA、Mikado 和 EVidenceModeler (EVM)，三者各自对应清晰的上游输入：多套 BRAKER 预测输出交给 TSEBRA，多套转录本组装交给 Mikado，跨来源加权合并则交给用于 S14 分支的 EVM。其中，TSEBRA 是面向多套 BRAKER 结果设计的转录本选择器，依据外部证据对候选转录本重新筛选并合并。在覆盖 11 个物种基因组的计算评测中，TSEBRA 的准确度高于单独运行 BRAKER1 或 BRAKER2，整体表现也不逊于 EVidenceModeler（Gabriel 等 2021，doi:10.1186/s12859-021-04482-0）。下图给出它在拟南芥上的评测结果。

![TSEBRA Arabidopsis](../docs/figures/catalog/09_tsebra_sn_sp_arabidopsis.jpg)

*TSEBRA 在拟南芥上的敏感度与特异度表现（图 3）。 Gabriel 等 2021，《BMC Bioinformatics》图 3，doi:10.1186/s12859-021-04482-0，PMC8620231，CC BY。*

若上游主要输入为多套转录本组装或预测结果，应优先选用 Mikado。它按位点逐一筛选最优转录本模型。结合多种重建方法将多套 RNA-seq 组装整合为一致的转录本注释，可提高转录本重建的准确度（Venturini 等 2018，doi:10.1093/gigascience/giy093）。拟南芥某一位点的转录本筛选过程见下图。

![Mikado Arabidopsis locus](../docs/figures/catalog/10_mikado_arabidopsis_locus.jpg)

*Mikado 在拟南芥某一位点的转录本筛选过程（图 1）。 Venturini 等 2018，《GigaScience》图 1，doi:10.1093/gigascience/giy093，PMC6105091，CC BY。*

面对异质来源的多套基因预测与序列比对证据，EVidenceModeler (EVM) 提供了经典的加权整合方案（Haas 等 2008，doi:10.1186/gb-2008-9-1-r7）。该工具对应分支 S14（A4），通过为多套基因预测与序列比对结果分配权重，综合生成共识基因模型。它至今仍是该领域的标准合并器。水稻某一位点的共识模型示例见下图。

![EVidenceModeler rice locus](../docs/figures/catalog/13_evm_rice_locus.jpg)

*EVidenceModeler 在水稻某一位点生成的共识基因模型（图 5）。 Haas 等 2008，《Genome Biology》图 5，doi:10.1186/gb-2008-9-1-r7，PMC2395244，CC BY。*

另一大类工具是端到端注释流程，涵盖 MAKER2、funannotate、EGAPx、GETA、REAT、EASEL、Sylvan、Ensembl automatic annotation pipeline (ensembl-anno) 和 EviAnn 等工具。选型时必须先理清它们与主干流程的关系。在常规工作流里，只有两款工具适合与主干并行使用：一款是 NCBI 真核基因组注释流程（EGAP）的公开版本 EGAPx，用于 S8 场景下的平行运行；另一款是 EviAnn（Nature Methods 2026，doi:10.1038/s41592-026-03156-0），它跳过从头训练，直接凭借 RNA 与蛋白证据快速构建基因模型，适合与 BRAKER4 结果开展纯证据交叉核对。其余端到端流程均作为 BRAKER3 主干的替代方案使用，实际部署时直接择一即可，无须将其当作附加步骤叠加在 BRAKER3 之后。

![BRAKER3 automated evidence integration pipeline](../figures/external/GSA_09_S06_braker3_evidence_integration_pipeline.png)

*图：BRAKER3 自动化证据整合流程。软屏蔽基因组、RNA-seq 比对结果与同源蛋白证据先进入 GeneMark-ETP 生成高置信训练集与预测模型，再驱动 AUGUSTUS 训练与外源线索预测，最后由 TSEBRA 按转录本和蛋白支持度整合输出高置信基因集。示意图，为本仓库绘制。*

早期流程的思路各有侧重。MAKER2 将序列比对证据与从头预测工具整合在一起，并给出 AED 质量评分，即便面对训练数据有限、质量偏低甚至缺失的新基因组，仍能生成准确注释（BMC Bioinformatics 2011，doi:10.1186/1471-2105-12-491）。面向大型植物基因组的调整版本 MAKER-P 在此基础上加入了重复序列和非编码 RNA 处理（Plant Physiology 2013，doi:10.1104/pp.113.230144）。基于 EVM/PASA 构建的 funannotate 设有 predict、update 和 annotate 三个模块（Zenodo 2018，doi:10.5281/zenodo.1134477），而 FINDER 则利用 RNA-seq 数据与相关蛋白序列完成真核自动注释（BMC Bioinformatics 2021，doi:10.1186/s12859-021-04120-9）。网页平台 GenSAS 省去了本地安装步骤，在线即可执行重复屏蔽、基因预测与证据合并（Methods in Molecular Biology 2019，doi:10.1007/978-1-4939-9173-0_3）。

大型数据库机构与开源社区还公开了一批尚未发表独立论文、但仍在仓库中持续更新的流程。除了 NCBI 的 EGAPx，Ensembl 也开放了自动基因注释代码库 Ensembl automatic annotation pipeline (ensembl-anno)。社区流程中，GETA 串联转录本、同源比对与 AUGUSTUS 预测，完成全基因组电子转录本注释；REAT 基于 Mikado 整合转录组、同源证据与基因预测工作流。部分新近流程还引入了机器学习过滤。基于 Nextflow 的 EASEL 串联 StringTie2/PsiCLASS 转录本组装、TransDecoder，以及依托转录本与 OrthoDB 蛋白提示训练的 AUGUSTUS，随后利用 RNA 二级结构等特征执行随机森林过滤；基于 Snakemake 的 Sylvan 面向植物基因组，整合 EVM/PASA、GETA、Helixer、Liftoff 与 miniprot 证据，再经半监督随机森林过滤与边界校正产出基因模型。下表汇总了本章全部 15 款工具的角色、用途、原始论文、通讯作者实验室、权威度与评价信息。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [EVidenceModeler (EVM)](https://github.com/EVidenceModeler/EVidenceModeler) | 分支 S14（A4） | 对多套基因预测与序列比对结果做加权整合，生成共识基因模型。 | [Genome biology 2008](https://doi.org/10.1186/gb-2008-9-1-r7) | Brian J. Haas (Broad Institute) | 标准 · 4661 次 | GitHub 最后提交 2026-09 |
| [TSEBRA](https://github.com/Gaius-Augustus/TSEBRA) | 备选 | 利用外部证据对多套 BRAKER 预测结果做筛选合并的转录本选择器。 | [BMC Bioinformatics 2021](https://doi.org/10.1186/s12859-021-04482-0) | Mario Stanke (Universität Greifswald) | 成熟 · 426 次 | 作者摘要原句：“We show in computational experiments on genomes of 11 species that TSEBRA achieves higher accuracy than either BRAKER1 or BRAKER2 running alone and that TSEBRA compares favorably with the combiner tool EVidenceModeler.”；GitHub 最后提交 2026-11 |
| [Mikado](https://github.com/EI-CoreBioinformatics/mikado) | 备选 | 在每个基因位点上从多套转录本组装或预测结果中筛选最优转录本模型。 | [GigaScience 2018](https://doi.org/10.1093/gigascience/giy093) | David Swarbreck (Norwich Research Park) | 成熟 · 231 次 | 作者摘要原句：“Here, we show that the accuracy of transcript reconstruction can be boosted by combining multiple methods, and we present a novel algorithm to integrate multiple RNA-seq assemblies into a coherent transcript annotation.”；GitHub 最后提交 2026-01 |
| MAKER2 | 备选 | 整合序列比对证据与从头预测工具、并给出 AED 质量评分的注释流程。 | [BMC Bioinformatics 2011](https://doi.org/10.1186/1471-2105-12-491) | Mark D. Yandell (University of Utah) | 标准 · 2370 次 | 在 BRAKER3 的 11 个基因组评测中得分低于 BRAKER3（doi:10.1101/gr.278090.123）。；作者摘要原句：“We show that MAKER2 can produce accurate annotations for novel genomes where training-data are limited, of low quality or even non-existent.” |
| [funannotate](https://github.com/nextgenusfs/funannotate) | 备选 | 基于 EVM/PASA 构建的真核基因组注释流程（含 predict、update、annotate 模块）。 | [Zenodo (CERN European Organization for Nuclear Research) 2018](https://doi.org/10.5281/zenodo.1134477) | Winter, David | 成熟 · 407 次 | 在 BRAKER3 的 11 个基因组评测中得分低于 BRAKER3（doi:10.1101/gr.278090.123）。；GitHub 最后提交 2026-11 |
| [EGAPx](https://github.com/ncbi/egapx) | 备选 | NCBI 真核基因组注释流程（EGAP）的公开版本。 | 无文章 | — | 无论文 | 仓库简介：“Eukaryotic Genome Annotation Pipeline-External caller scripts and documentation”；GitHub 最后提交 2026-09 |
| [GETA](https://github.com/chenlianfu/geta) | 备选 | 全基因组电子转录本注释流程，串联转录本、同源比对与 AUGUSTUS 预测。 | 无文章 | — | 无论文 | GitHub 最后提交 2026-10 |
| [REAT](https://github.com/EI-CoreBioinformatics/reat) | 备选 | 基于 Mikado 整合转录组、同源证据与基因预测工作流的真核注释工具包。 | 无文章 | — | 无论文 | 仓库简介：“Robust Eukaryotic Annotation Toolkit”；GitHub 最后提交 2025-02 |
| [EASEL](https://gitlab.com/PlantGenomicsLab/easel) | 备选 | Nextflow 注释流程：串联 StringTie2/PsiCLASS 转录本组装、TransDecoder、基于转录本与 OrthoDB 蛋白提示训练的 AUGUSTUS，并利用 RNA 二级结构等特征做随机森林过滤。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [Sylvan](https://github.com/plantgenomicslab/Sylvan) | 备选 | Snakemake 注释流程：整合 EVM/PASA、GETA、Helixer、Liftoff 与 miniprot 证据，再经半监督随机森林过滤与边界校正。 | 无文章 | — | 无论文 | 仓库简介：“Comprehensive genome annotation pipeline for plant combining EVM/PASA, GETA, AUGUSTUS and Helixer with semi-supervised filtering for high-quality gene models.”；GitHub 最后提交 2026-11 |
| [Ensembl automatic annotation pipeline (ensembl-anno)](https://github.com/Ensembl/ensembl-anno) | 备选 | Ensembl 自动基因注释流程的公开代码库。 | 无文章 | — | 无论文 | 仓库简介：“Ensembl Automatic annotation pipeline”；GitHub 最后提交 2026-11 |
| [EviAnn](https://github.com/alekseyzimin/EviAnn_release) | 备选 | 不经从头训练，直接用 RNA 和蛋白证据构建基因模型；速度快，可用来和 BRAKER4 结果互相核对。 | [Nature Methods 2026](https://doi.org/10.1038/s41592-026-03156-0) | Aleksey V. Zimin (Johns Hopkins University) | 较新 · 36 次 | GitHub 最后提交 2026-11 |
| [MAKER-P](https://github.com/Yandell-Lab/maker) | 备选 | 面向大型植物基因组调整过的 MAKER，含重复和非编码 RNA 处理。 | [PLANT PHYSIOLOGY 2013](https://doi.org/10.1104/pp.113.230144) | Mark D. Yandell | 成熟 · 451 次 | 作者摘要原句：“We have optimized and extended the widely used annotation engine MAKER in order to better support plant genome annotation efforts.”；GitHub 最后提交 2024-08 |
| [FINDER](https://github.com/sagnikbanerjee15/Finder) | 备选 | 利用 RNA-seq 数据及相关蛋白序列做自动真核基因注释。 | [BMC Bioinformatics 2021](https://doi.org/10.1186/s12859-021-04120-9) | Carson M. Andorf (Agricultural Research Service) | 小众 · 47 次 | 在 BRAKER3 的 11 个基因组评测中得分低于 BRAKER3（doi:10.1101/gr.278090.123）。；作者摘要原句：“This hinders the creation of an accurate and holistic representation of the transcriptomic landscape across multiple tissue types and experimental conditions.”；GitHub 最后提交 2023-07 |
| [GenSAS](https://www.gensas.org/) | 备选 | 网页平台，免本地安装即可做重复屏蔽、基因预测与证据合并。 | [Methods in molecular biology 2019](https://doi.org/10.1007/978-1-4939-9173-0_3) | Jodi L. Humann (Washington State University) | 成熟 · 173 次 | 无摘要或仓库说明可引；见原文 |

跨流程评测结果为工具选型提供了直接依据。针对植物基因组比较 BRAKER 与 MAKER 流程的评测表明，仅靠 RNA 比对得到的转录本不够；将证据预测与从头预测结合起来，并同时整合短读长与长读长数据，能够提高注释质量（doi:10.1002/aps3.11533）。在 BRAKER3 覆盖 11 个基因组的跨物种对比中，MAKER2、funannotate 与 FINDER 的得分均低于 BRAKER3（doi:10.1101/gr.278090.123）。多套评测指向同一结论。常规基因组注释可先以 BRAKER3 主干完成主体预测，再按实际需要决定是否引入 TSEBRA、Mikado 或 S14 分支的 EVM 做证据合并，或在 S8 与核对场景下并行运行 EGAPx 与 EviAnn。


# 第 10 章 非编码 RNA 与假基因位点

基因组转录产物远不止编码蛋白质的信使 RNA。在蛋白编码基因草案之外，基因组结构注释还需系统识别转运 RNA（tRNA）、核糖体 RNA（rRNA）、微小 RNA（miRNA）、长链非编码 RNA（lncRNA）以及假基因等位点。本章内容对应仓库的[主页第 9 节](../README.zh.md#section-9)，收录该节的说明文字、评测要点以及附带论文、实验室、权威度与评价出处的完整工具表，文中与表内的相对链接均指回仓库。开展这类注释至少需要目标基因组序列，许多非编码 RNA（ncRNA）工具还依赖协方差模型或参考 RNA 序列集，不同任务组合的具体输入清单见[按场景列出的数据需求](../README.zh.md#data-needs)。两类注释产物默认分开存放。除非另有书面的合并规则，蛋白编码草案与 ncRNA 位点应作为独立产物分别保存，以免坐标重叠干扰蛋白编码基因集。

![DNA to protein or ncRNA](../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

按分子类型与计算原理，本章工具可分为结构型 ncRNA、小 RNA 位点、编码潜力评估和假基因四个功能组。结构型 ncRNA 组包含 Infernal 1.1、tRNAscan-SE 2.0、ARAGORN、barrnap 与 RNAmmer，组内工具呈互补关系，实战中常按家族分别调用。单靠序列相似性很难识别这类位点。以 tRNA 为例，分子依靠碱基配对折叠出稳定的三叶草二级结构与三维构象，同源检索必须兼顾序列与二级结构特征。常规流程用 tRNAscan-SE 2.0 注释 tRNA，它在扩充训练集的基础上构建了近百个分型与类群特异性模型，较 1.3 版本提升了典型与非典型 tRNA 的识别和分类能力，可输出反密码子分型（isotype）并标记假 tRNA。若任务还需检测 tmRNA 基因，或需要另一套 tRNA 预测方案，可选用 ARAGORN。

![tRNA cloverleaf structure](../figures/external/GSA_10_S08_trna_cloverleaf_openstax.png)

*图：携带氨基酸的 tRNA 三叶草二级结构及其三维折叠。图片：[Scheme of transfer RNA (tRNA) charged with an amino acid.png](https://commons.wikimedia.org/wiki/File:Scheme_of_transfer_RNA_(tRNA)_charged_with_an_amino_acid.png)，OpenStax，CC BY 4.0，来自 Wikimedia Commons。*

![tRNAscan-SE score distributions](../figures/external/trnascanse2_fig2_score_distributions.jpg)

*图：tRNAscan-SE 2.0 与 1.3 预测的 tRNA 得分分布对比。引自 Chan et al. 2021，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkab688](https://doi.org/10.1093/nar/gkab688)，CC BY 4.0，未作修改。*

对于 tRNA 之外的大多数结构型 ncRNA 家族，常规做法是用 Infernal 1.1 配合 Rfam 数据库扫描基因组。Infernal 1.1 是 Rfam 的底层引擎，利用协方差模型同时刻画序列保守性与碱基配对结构。Rfam 与 Pfam 均由 EMBL-EBI 的亚历克斯·贝特曼（Alex Bateman）负责，Rfam 15 序列库收录了跨细胞生物类群的非编码 RNA 家族。核糖体 RNA 位点常交由专用工具处理。barrnap 内置真核模型且运算迅速，常规流程多用它定位 rRNA；RNAmmer 基于隐马尔可夫模型（HMM）预测 rRNA 基因，可作经典备选。

![Rfam taxonomic distribution](../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*图：Rfam 15 序列库中细胞生物的分类分布。引自 Ontiveros-Palacios et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023)，CC BY 4.0，未作修改。*

![Alex Bateman](../figures/external/P_alexbateman_ismb2013.jpg)

*图：亚历克斯·贝特曼（Alex Bateman），EMBL-EBI 的 Pfam 和 Rfam 负责人。图片：[Alex Bateman ISMBECCB 2013.jpg](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

小 RNA 位点不能仅靠基因组序列判定。这类注释必须输入小 RNA 测序数据（sRNA-seq），结合读段比对信号与前体加工特征来定位各类小 RNA 基因座，其中包括调控靶 mRNA 的 miRNA。组内的 ShortStack 4 与 miRDeep-P2 为可替代工具，项目按需择一即可。ShortStack 4 借助 sRNA-seq 数据注释多种小 RNA 基因座并识别 MIRNA，已在拟南芥、番茄、水稻、玉米四种植物及果蝇、小鼠、人类三种动物中得到验证；miRDeep-P2 则专攻植物 miRNA 转录组，内置更新版植物注释标准以快速发现植物 miRNA 位点。无论选用哪套流程，植物 miRNA 的最终判定都须遵循第 14 节的植物标准。

![microRNA biogenesis](../figures/external/SCH_GFA_01_mirna_biogenesis.png)

*图：microRNA 的生成过程及其作用于靶 mRNA 的方式。图片：[MiRNA.svg](https://commons.wikimedia.org/wiki/File:MiRNA.svg)，Kelvinsong，CC BY 3.0，来自 Wikimedia Commons。*

长链非编码 RNA 按基因组相对位置分为基因间、内含子、正义、反义和双向五类，注释难点是将其与蛋白编码转录本准确区分。单一分类器往往带有训练集偏倚。编码潜力评估组因此采取互补投票机制，纳入 CPC2、CPAT、LncFinder、FEELnc、PlantLncBoost、RNAsamba 和 PLEKv2 七款工具，常规做法是挑选两到三个并行评估，取一致判定作为结果。具体组合可按数据形态与物种来源搭配。CPAT 无需序列比对即可评估编码潜能，CPC2 则以极快的速度完成计算，运行效率较 CPC1 提高约 1000 倍，对长链非编码转录本的准确度也更高；LncFinder 以 R 包形式融合多源序列特征与机器学习方法；FEELnc 直接处理转录本组装结果，内置过滤、基于随机森林的编码潜能计算与分类模块；RNAsamba 借助神经网络联合完整转录本与开放阅读框（ORF）信息判断编码潜力，常作补充投票项。针对植物基因组，PlantLncBoost 用植物数据训练并结合梯度提升算法，能够提升植物 lncRNA 识别的泛化能力；PLEKv2 以序列特征和 coding-net 模型取代了 2014 年基于 k-mer 的 PLEK（doi:10.1186/1471-2105-15-311），并为动物和植物分别构建了专用模型，在缺乏近缘蛋白库时很实用。

![Types of long non-coding RNA](../figures/external/SCH_GSA_07_lncrna_types.jpg)

*图：长链非编码 RNA 按位置分类：基因间、内含子、正义、反义和双向。图片：[Types of long-noncoding.jpg](https://commons.wikimedia.org/wiki/File:Types_of_long-noncoding.jpg)，Juliane C. R. Fernandes et al., 2019，CC BY 4.0，来自 Wikimedia Commons。*

假基因起源于丧失编码完整性的功能基因，常见形成路径涵盖加工型、复制型和反转录转座型三类。这类位点的注释顺序不能颠倒。由于识别流程普遍以已知蛋白序列比对基因间区残留同源片段，假基因注释必须在蛋白编码基因集定稿后运行，以免真实基因模型尚未稳定时产生误判。假基因组的 PseudoPipe、P-GRe 与 Shiu lab PseudogenePipeline 属于可替代方案，按物种和流程需求选用一套即可。PseudoPipe 是经典的同源比对识别流程；P-GRe 集成高速高灵敏度的 miniprot 比对器，依据母本蛋白定位基因组位点、重建假 CDS，并报告移码与提前终止密码子后输出 GFF；Shiu lab PseudogenePipeline 面向植物基因组，内置重复序列过滤并直接输出 GFF。

![Pseudogene formation](../figures/external/GSA_10_S07_pseudogene_formation_ijms2016_fig1.jpg)

*图：功能基因如何形成加工型、复制型和反转录转座型假基因。引自 Xiao et al. 2016，《International Journal of Molecular Sciences》，图 1，[doi:10.3390/ijms17121991](https://doi.org/10.3390/ijms17121991)，CC BY 4.0，未作修改。*

下表汇总了本章涉及的十七款工具。表中按角色、适用场景、原始论文、通讯作者实验室、权威度档位与被引次数，以及文献摘要或代码仓库中的评价出处逐项列出，便于搭建非编码 RNA 与假基因注释流程时直接对照检索。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| ARAGORN | 备选 | 检测 tRNA 与 tmRNA 基因。 | [Nucleic Acids Research 2004](https://doi.org/10.1093/nar/gkh152) | Dean Laslett (Murdoch University) | 标准 · 3084 次 | 作者摘要原句：“ARAGORN achieves a detection sensitivity of 99% from a set of 1290 eubacterial, eukaryotic and archaeal tRNA genes and detects all complete tmRNA sequences in the tmRNA database, improving on the performance of the BRUCE program.” |
| [RNAmmer](https://services.healthtech.dtu.dk/services/RNAmmer-1.2/) | 备选 | 基于 HMM 预测 rRNA 基因。 | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm160) | Karin Lagesen (University of Oslo) | 标准 · 6678 次 | 作者摘要原句：“from running RNAmmer on a large set of genomes indicate that the location of rRNAs can be predicted with a very high level of accuracy.” |
| [CPAT](https://github.com/liguowang/cpat) | 备选 | 无需序列比对的转录本编码潜能评估工具。 | [Nucleic Acids Research 2013](https://doi.org/10.1093/nar/gkt006) | Jean‐Pierre Kocher (Mayo Clinic) +1 | 标准 · 2278 次 | 作者摘要原句：“CPAT software outperformed (sensitivity: 0.96, specificity: 0.97) other state-of-the-art alignment-based software such as Coding-Potential Calculator (sensitivity: 0.99, specificity: 0.74) and Phylo Codon Substitution Frequencies (sensitivity: 0.90, …”；GitHub 最后提交 2024-02 |
| LncFinder | 备选 | 结合多源序列特征与机器学习方法识别 lncRNA 的 R 包。 | [Briefings in Bioinformatics 2018](https://doi.org/10.1093/bib/bby065) | Ying Li (Jilin University) | 成熟 · 184 次 | 作者摘要原句：“Experimental results show that our method outperforms several state-of-the-art tools on multiple species with more robust and satisfactory results.” |
| PseudoPipe | 备选 | 基于同源比对的假基因识别流程。 | [Bioinformatics 2006](https://doi.org/10.1093/bioinformatics/btl116) | Mark Gerstein (Yale University) | 成熟 · 217 次 | 无摘要或仓库说明可引；见原文 |
| [Infernal 1.1](https://github.com/EddyRivasLab/infernal) | 备选 | 基于协方差模型（covariance-model）的 RNA 同源搜索工具（Rfam 的底层引擎）。 | [Bioinformatics 2013](https://doi.org/10.1093/bioinformatics/btt509) | Eric P. Nawrocki (Howard Hughes Medical Institute) | 标准 · 4145 次 | GitHub 最后提交 2026-11 |
| [tRNAscan-SE 2.0](https://github.com/UCSC-LoweLab/tRNAscan-SE) | 备选 | 检测 tRNA 基因，给出反密码子分型（isotype）并标记假 tRNA。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab688) | Todd M. Lowe (University of California, Santa Cruz) | 标准 · 2252 次 | 作者摘要原句：“Utilizing a vastly larger training set, we created nearly one hundred specialized isotype- and clade-specific models, greatly improving tRNAscan-SE’s ability to identify and classify both typical and atypical tRNAs.”；GitHub 最后提交 2026-07 |
| [barrnap](https://github.com/tseemann/barrnap) | 备选 | 快速预测 rRNA 位点的工具（内置真核模型）。 | 无文章 | — | 无论文 | 仓库简介：“:microscope: :leo: Microbial RNA annotation”；GitHub 最后提交 2026-04 |
| [ShortStack 4](https://github.com/MikeAxtell/ShortStack) | 备选 | 利用 sRNA-seq 数据注释小 RNA 位点并识别 MIRNA。 | [RNA 2013](https://doi.org/10.1261/rna.035279.112) | Michael J. Axtell (Pennsylvania State University) | 标准 · 579 次 | 作者摘要原句：“In this study, ShortStack is demonstrated to perform accurate annotations and useful descriptions of diverse small RNA genes from four plants (Arabidopsis, tomato, rice, and maize) and three animals (Drosophila, mice, and humans).”；GitHub 最后提交 2025-10 |
| [PlantLncBoost](https://github.com/xuechantian/PlantLncBoost) | 备选 | 基于序列特征与梯度提升算法识别植物 lncRNA。 | [New Phytologist 2025](https://doi.org/10.1111/nph.70211) | Libo Jiang (Shandong University of Technology) +1 | 较新 · 18 次 | 作者摘要原句：“Here, we present PlantLncBoost, a novel computational tool designed to improve the generalization in plant lncRNA identification.”；GitHub 最后提交 2025-03 |
| [FEELnc](https://github.com/tderrien/FEELnc) | 备选 | 从转录本组装结果中注释 lncRNA（含过滤、编码潜能计算与分类模块）。 | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkw1306) | Thomas Derrien (Centre National de la Recherche Scientifique) | 标准 · 544 次 | 作者摘要原句：“Here, we present FEELnc (FlExible Extraction of LncRNAs), an alignment-free program that accurately annotates lncRNAs based on a Random Forest model trained with general features such as multi k-mer frequencies and relaxed open reading frames.”；GitHub 最后提交 2025-07 |
| [CPC2](https://cpc2.gao-lab.org/) | 备选 | 快速计算转录本编码潜能的工具。 | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkx428) | Yu-Jian Kang (Peking University) +2 | 标准 · 1931 次 | 作者摘要原句：“CPC2 runs ∼1000 times faster than CPC1 and exhibits superior accuracy compared with CPC1, especially for long non-coding transcripts.” |
| P-GRe | 备选 | 假基因预测工具：根据母本蛋白定位基因组位点、重建假 CDS、报告移码与提前终止密码子并输出 GFF。 | [Genomics 2026](https://doi.org/10.1016/j.ygeno.2026.111216) | Christophe Dunand (Centre National de la Recherche Scientifique) +1 | 较新 · 3 次 | 作者摘要原句：“The aligner miniprot has been integrated in our pipeline, because of its high speed and sensitivity.” |
| [Shiu lab PseudogenePipeline](https://github.com/ShiuLab/PseudogenePipeline) | 备选 | 经典的植物假基因识别流程，包含重复序列过滤与 GFF 输出。 | 无文章 | — | 无论文 | GitHub 最后提交 2023-06 |
| miRDeep-P2 | 备选 | 采用更新版植物注释标准、从 sRNA-seq 数据中快速发现植物 miRNA 位点。 | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty972) | Xiaozeng Yang (Beijing Academy of Agriculture and Forestry Sciences) | 成熟 · 153 次 | 作者摘要原句：“Taken together, our results demonstrate miRDP2 as a fast and accurate tool for analyzing the miRNA transcriptome in plants.” |
| [RNAsamba](https://github.com/apcamargo/RNAsamba) | 备选 | 利用神经网络根据完整转录本及其 ORF 评估蛋白编码潜力；可作为 lncRNA 与 mRNA 判定的补充投票项。 | [NAR Genomics and Bioinformatics 2020](https://doi.org/10.1093/nargab/lqz024) | Marcelo Falsarella Carazzolle (Universidade Estadual de Campinas (UNICAMP)) | 成熟 · 142 次 | 作者摘要原句：“We evaluated RNAsamba's classification performance using transcripts coming from humans and several other model organisms and show that it recurrently outperforms other state-of-the-art methods.”；GitHub 最后提交 2022-10 |
| [PLEKv2](https://sourceforge.net/projects/plek/) | 备选 | 基于序列特征和 coding-net 模型的无比对 lncRNA/mRNA 分类器；v2 取代了 2014 年基于 k-mer 的 PLEK（doi:10.1186/1471-2105-15-311）。缺乏近缘蛋白库时很实用。 | [BMC Genomics 2024](https://doi.org/10.1186/s12864-024-10662-y) | Aimin Li (Xi'an University of Technology) +1 | 较新 · 18 次 | 作者摘要原句：“To distinguish between lncRNA and mRNA transcripts quickly and accurately, we upgraded the PLEK alignment-free tool to its next version, PLEKv2, and constructed models tailored for both animals and plants.” |


# 第 11 章 基因模型质控

基因注释完成后，不能直接交付下游分析。在流程的 A3、A5 及 last-mile 01–02 阶段，必须对基因模型及其翻译所得蛋白序列做系统检查，本章内容对应仓库[主页第 10 节](../README.zh.md#section-10)的整理范围。质控所需的基础输入包括由 GFF 翻译得到的蛋白序列（`PROTEINS_FA`）与匹配的 BUSCO lineage，其中 PSAURON 和 OMArk 均复用同一套蛋白序列。RNA BAM 虽非必需文件，但结合比对结果有助于核查基因模型的证据支持率，不同任务场景的输入要求可查阅[按场景列出的数据需求](../README.zh.md#data-needs)。

基因模型质控通常沿三个互补维度展开：格式整理与版本比较、蛋白组级完整性与一致性评估，以及逐模型质量打分。实际操作往往先从格式清理入手。AGAT 承担 GFF/GTF 的基础统计、结构修复、最长转录本提取、ID 管理与格式转换功能（doi:10.5281/zenodo.3552717），用于保证注释文件结构合规。序列提取与版本比较则由 gffread 和 gffcompare 配合完成，前者负责从 GFF 提取 CDS 或蛋白序列，后者在碱基、外显子与位点水平比对新旧两套注释，并依据转录本分类代码区分内含子链完全一致、部分剪接一致与基因间预测等结构差异（Pertea 与 Pertea 2020，doi:10.12688/f1000research.23297.2）。

![GffCompare transcript class codes](../docs/figures/guide/published/gffcompare_2020_fig1.jpg)

*图：用 GffCompare 将预测或组装的转录本与参考注释比较时给出的分类代码（例如 `=` 内含子链完全一致，`j` 至少一个剪接点一致，`u` 位于基因间）。原图未修改，引自 Pertea G、Pertea M（2020），GFF Utilities: GffRead and GffCompare，F1000Research 9:304，Fig. 1，doi:10.12688/f1000research.23297.2，PMC7222033，许可 CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)。*

完整度是最先关注的全局指标。获得规范的蛋白序列集后，BUSCO 在蛋白模式下依托谱系单拷贝直系同源基因集衡量基因集覆盖程度，是注释评估中的标准工具（Manni 等 2021，doi:10.1093/molbev/msab199）。BUSCO 2021 年版本在引入软件功能改进的同时，同步 OrthoDB v10 更新并扩展了底层数据集；当前谱系数据集由 2024 年更新的 OrthoDB v12 提供（doi:10.1093/nar/gkae987）。若需缩短批量评估耗时，可选用第 1 节介绍的 compleasm：两者共用同一套谱系数据集，但在人类组装评测中，compleasm 比 BUSCO 快 14 倍，在 T2T-CHM13 上检出 99.6% 的完整度，对比 BUSCO 为 95.7%（doi:10.1093/bioinformatics/btad595）。

![BUSCO v5 eukaryote workflows](../docs/figures/catalog/01_busco_v5_eukaryote_workflows.jpg)

*BUSCO v5 的真核基因组评估流程（图 2）。 Manni 等 2021，《Molecular Biology and Evolution》图 2，doi:10.1093/molbev/msab199，PMC8476166，CC BY。*

高完整度并不能证明整套注释质量过关。BUSCO 只检验保守单拷贝直系同源基因是否齐全，难以分辨注释中混入的片段化基因、融合基因、虚假模型或外源污染。OMArk 正好补齐这一维度：它依托快速的免比对算法，将待检蛋白组与覆盖生命之树的预计算 OMA 基因家族对比，同时检查完整性、谱系一致性与污染情况，并标出 BUSCO 发现不了的片段化基因和可疑虚假模型（Nevers 等 2025，线上发表于 2024 年，doi:10.1038/s41587-024-02147-w）。无论在 UniProt 参考蛋白组，还是人为构造的不完整、错误序列、片段化与融合模拟蛋白组上，OMArk 都能区分不同类别的注释缺陷，并与 BUSCO 的完整度指标形成直接对照。

![OMArk UniProt proteomes](../docs/figures/catalog/02_omark_uniprot_proteomes.jpg)

*OMArk 在 UniProt 参考蛋白组上的一致性评估（图 4）。 Nevers 等 2025，《Nature Biotechnology》43(1):124-133，图 4，doi:10.1038/s41587-024-02147-w（线上发表于 2024-02-21），PMC11738984，CC BY。*

![OMArk on simulated proteomes](../figures/external/omark2024_fig3_simulated_proteomes.jpg)

*图：在模拟了不完整、错误序列、片段化和融合的蛋白组上，OMArk 的评估结果，完整度部分与 BUSCO 对照。引自 Nevers et al. 2025，《Nature Biotechnology》，图 3，[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)，CC BY 4.0，未作修改。*

排查单个错误需要逐模型打分。全局指标只能呈现蛋白组的整体状态，无法指明具体哪条基因模型存在问题；人工复核时，通常按得分排序并优先检查得分最低的模型。约翰斯·霍普金斯大学史蒂文·萨尔茨伯格（Steven Salzberg）团队开发的 PSAURON 利用机器学习模型为每个预测蛋白编码基因评分，用于判断其是否接近真实编码序列；既有基准验证表明，该打分有效且与公认蛋白质量指标相关，适合评估基因注释精确度并筛选低分假阳性项（Sommer、Zimin 与 Salzberg 2025，doi:10.1093/nargab/lqae189）。GeneValidator（GV）采用同源比对策略，将预测蛋白与数据库同源序列比对，核查长度、覆盖度、重复与融合基因问题，自动标记存疑预测以辅助人工校订（doi:10.1093/bioinformatics/btw015）。ABAQS（Accuracy-Based Annotation Quality Score）综合完整性、基因模型合法性与蛋白结构域特征给出注释质量评分，与前两类工具形成互补。

![PSAURON TAIR10 CDS](../docs/figures/catalog/11_psauron_tair10_cds.jpg)

*PSAURON 在 TAIR10 CDS 上的打分分布（图 5）。 Sommer、Zimin 与 Salzberg 2025，《NAR Genomics and Bioinformatics》图 5，doi:10.1093/nargab/lqae189，PMC11704789，CC BY。*

![Steven Salzberg](../figures/external/P_salzberg_nhgri.jpg)

*图：史蒂文·萨尔茨伯格（Steven Salzberg），基因预测以及注释质控和注释转移工具的研究者。图片：[Steven Salzberg.jpg](https://commons.wikimedia.org/wiki/File:Steven_Salzberg.jpg)，Maggie Bartlett, National Human Genome Research Institute，公有领域，来自 Wikimedia Commons。*

下表汇总了上述工具的核心信息。表中依次列出各工具的角色定位、适用场景、原始论文、实验室归属、权威度与被引次数，以及公开评测与维护记录，便于在注释流程中对照选用。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [gffread / gffcompare](https://github.com/gpertea/gffread) | 备选 | 从 GFF 提取 CDS 或蛋白序列（gffread），并在碱基、外显子与位点水平比对两套注释（gffcompare）。 | [F1000Research 2020](https://doi.org/10.12688/f1000research.23297.2) | Mihaela Pertea (Johns Hopkins University) | 标准 · 2151 次 | GitHub 最后提交 2026-11 |
| [AGAT](https://github.com/NBISweden/AGAT) | 备选 | GFF/GTF 处理工具包：提供统计、结构修复、最长转录本提取、ID 管理与格式转换功能。 | [Zenodo (CERN European Organization for Nuclear Research) 2019](https://doi.org/10.5281/zenodo.3552717) | tayyrov | 成熟 · 409 次 | GitHub 最后提交 2026-09 |
| BUSCO | 备选 | 基于谱系单拷贝直系同源基因集评估基因集完整性（蛋白模式）。谱系数据集现由 OrthoDB v12 提供（2024 年更新，doi:10.1093/nar/gkae987）；compleasm（第 1 节）使用同一套谱系但运行更快。 | [Molecular Biology and Evolution 2021](https://doi.org/10.1093/molbev/msab199) | Evgeny M. Zdobnov (University of Geneva) | 标准 · 6853 次 | compleasm 论文：在人类组装上比 BUSCO 快 14 倍，T2T-CHM13 完整度 99.6% 对 BUSCO 的 95.7%（doi:10.1093/bioinformatics/btad595）。；作者摘要原句：“Here, we present new functionalities and major improvements of the BUSCO software, as well as the renewal and expansion of the underlying data sets in sync with the OrthoDB v10 release.” |
| [ABAQS](https://github.com/mycocosm-lbl/abaqs) | 备选 | 综合完整性、基因模型合法性与蛋白结构域特征检查的注释质量评分工具（ABAQS）。 | 无文章 | — | 无论文 | 仓库简介：“Accuracy-Based Annotation Quality Score (ABAQS)”；GitHub 最后提交 2026-11 |
| [GeneValidator](https://github.com/wurmlab/genevalidator) | 备选 | 将每个预测蛋白与数据库同源序列做比对（检查长度、覆盖度、重复与融合基因），标记存疑基因模型。 | [Bioinformatics 2016](https://doi.org/10.1093/bioinformatics/btw015) | Yannick Wurm (Queen Mary University of London) | 小众 · 39 次 | 论文摘要：“We developed GeneValidator (GV) to automatically identify problematic gene predictions and to aid manual curation.”；GitHub 最后提交 2024-03 |
| [OMArk](https://github.com/DessimozLab/OMArk) | 备选 | 对照 OMA 基因家族，检查预测蛋白组的完整性、谱系一致性和污染；能标出 BUSCO 发现不了的片段化基因和可疑（虚假）基因模型。 | [Nature Biotechnology 2024](https://doi.org/10.1038/s41587-024-02147-w) | Yannis Nevers (SIB Swiss Institute of Bioinformatics) | 成熟 · 228 次 | 作者：还检查一致性与污染，这是 BUSCO 这类完整度指标看不到的（doi:10.1038/s41587-024-02147-w）。；论文摘要：“We introduce OMArk, a software package that relies on fast, alignment-free sequence comparisons between a query proteome and precomputed gene families across the tree of life.”；GitHub 最后提交 2026-10 |
| [PSAURON](https://github.com/salzberg-lab/PSAURON) | 备选 | 利用机器学习模型为每个预测的蛋白编码基因打分；低分项提示可能为假阳性基因，需重点复查。 | [NAR Genomics and Bioinformatics 2025](https://doi.org/10.1093/nargab/lqae189) | Markus J. Sommer (Johns Hopkins University) | 较新 · 40 次 | 作者摘要原句：“Validation against established benchmarks demonstrates PSAURON's effectiveness and correlation with recognized measures of protein quality, highlighting its potential use as a widely applicable method to evaluate precision in gene annotation.”；GitHub 最后提交 2026-05 |

仅靠单一质控数字远远不够。在常规基因模型评测中，BUSCO/compleasm 负责衡量保守基因的完整度，OMArk 补充蛋白组层面的谱系一致性与污染检查（doi:10.1038/s41587-024-02147-w），PSAURON 则逐条为蛋白打分，判断其是否符合真实编码序列的特征（doi:10.1093/nargab/lqae189）。只有把这三类指标与前期的格式清理、版本比对结合起来，才能同时识别漏注、污染和假阳性预测。


# 第 12 章 人工校对与浏览器

自动化注释流程难免遗留局部误差。在最终发布前的 last-mile 校对阶段（LM03–LM04），研究者需要借助证据包、基因组浏览器与编辑器，对可疑基因位点开展可视化核查与人工修订。本章对应仓库中的[主页第 11 节](../README.zh.md#section-11)，汇总了该节说明、评测要点，以及包含原始论文、实验室、权威度与评价的完整工具表，相关链接均指回原仓库。

人工校对必须依托完整证据。在打开 GSAman 或任意基因组浏览器之前，需先备好草案 GFF、基因组序列及证据包，后者包含 BAM 比对文件、蛋白比对和 RNA 覆盖度数据。将这些实证轨道与预测模型叠加在同一坐标下，研究者才能直接判断外显子边界、剪接位点以及基因拆分或合并问题。不同注释环节对应的输入文件要求，可对照查阅[按场景列出的数据需求](../README.zh.md#data-needs)。

按校对规模与协作方式划分，本章工具分为协作式网页校对与桌面人工校对两组。协作式网页校对由 Apollo 3 与 JBrowse 2 互补组成，前者是 JBrowse 2 上的插件。两者在团队校对时配合使用。JBrowse 2 采用现代网页技术从底层重构，既能挂载多类证据轨道支持人工核查，也提供共线性与结构变异视图。在比较近缘物种或核验复杂区段时，全基因组点图与局部放大同线性视图能直接标明大尺度同源对应关系，帮助判断局部模型是否受基因组重排影响。

![JBrowse 2 grape versus peach dot plot](../figures/external/jbrowse2_fig3_grape_peach_dotplot.jpg)

*图：JBrowse 2 中葡萄与桃全基因组比对的点图，以及放大的同线性视图。引自 Diesh et al. 2023，《Genome Biology》，图 3，[doi:10.1186/s13059-023-02914-z](https://doi.org/10.1186/s13059-023-02914-z)，CC BY 4.0，未作修改。*

真核生物基因常存在可变剪接。回到单个位点尺度，浏览器需要将同一区间的多条重叠转录本按坐标排布清楚。在 Ensembl 展示人类 HK1 基因的位置视图中，界面并列显示了该位点的多条转录本结构，并标出 MANE Select、MANE Plus Clinical 和 GENCODE Primary 转录本。核验自动注释结果时，研究者同样要在多轨道位置视图下比较不同转录本的外显子组合与比对覆盖度，据此筛选或修订有充分实证支持的代表性模型。

![Ensembl location view](../figures/external/ensembl2025_fig2_hk1_location_view.jpg)

*图：Ensembl 人类 HK1 基因的位置视图，标出 MANE Select、MANE Plus Clinical 和 GENCODE Primary 转录本。引自 Dyer et al. 2025，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkae1071](https://doi.org/10.1093/nar/gkae1071)，CC BY 4.0，未作修改。*

发现偏差后，就需要编辑基因模型。多人协作注释时，编辑器通常将导航区、编辑区、证据区和信息面板排布在同一界面，方便注释人员直接对照底层证据轨道调整基因结构，下图所示的 Apollo 编辑器便采用这一布局。Apollo 3 延续了 Apollo、Artemis 与 Otter 等人工注释工具的编辑功能，改用更具扩展性的现代架构构建于 JBrowse 2 之上，同时支持本地和服务端部署。旧版服务端程序 Apollo 2（2019 年论文，doi:10.1371/journal.pcbi.1006790）如今仅在社区门户仍运行该版本时沿用。若社区倾向于通过维基式网页平台协作校对基因模型，还可选用 ORCAE。

![Apollo genome editor](../figures/external/GSA_12_S03_apollo_genome_editor_pcbi2019_fig1.jpg)

*图：Apollo 基因组编辑器：导航区、编辑区、证据区以及信息面板。引自 Dunn et al. 2019，《PLoS Computational Biology》，图 1，[doi:10.1371/journal.pcbi.1006790](https://doi.org/10.1371/journal.pcbi.1006790)，CC BY 4.0，未作修改。*

日常核查往往无需架设服务器。在本地检查少量位点时，桌面与人工校对工具组提供了彼此可替代的方案，包括 IGV、Artemis / ACT、GSAman 与 TBtools-II。IGV 是成熟的桌面端基因组浏览器，用于查看序列比对与基因注释；若需分享特定位点的审查结果，配套的 igv.js 可嵌入网页，igv-reports 则能把指定位点与证据轨道打包为独立的 HTML 页面。Artemis / ACT 兼有基因组浏览、注释编辑与序列比较功能，便于对照参考基因组及注释信息可视化并分析各类高通量测序数据。面向植物研究时，TBtools-II 提供查看 GFF、提取序列和绘制基因结构图的桌面工具集，适合快速抽查目标位点。

对于 LM04 阶段的基因模型编辑，本流程选用 GSAman。这类编辑更看重本地响应速度。相较于 Apollo 2 等通常需要服务端部署且缺乏完整离线功能的网页平台，GSAman 提供完全本地化的响应式桌面界面，便于结合比对证据对基因结构模型做实时修订。下表汇总了本章全部工具的角色、用途与适用时机、原始论文、实验室、权威度与评价出处。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [IGV](https://github.com/igvteam/igv) | 备选，通用工具 | 用于查看序列比对与基因注释的桌面端基因组浏览器。 | [Nature Biotechnology 2011](https://doi.org/10.1038/nbt.1754) | James T Robinson (Broad Institute) +1 | 标准 · 16992 次 | GitHub 最后提交 2026-11 |
| [igv.js / igv-reports](https://github.com/igvteam/igv-reports) | 备选，通用工具 | 可嵌入网页的 IGV 组件；igv-reports 可将指定位点及其证据轨道打包为独立的 HTML 页面。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac830) | James T Robinson (University of California San Diego) | 标准 · 648 次 | GitHub 最后提交 2026-11 |
| [Artemis / ACT](https://github.com/sanger-pathogens/Artemis) | 备选，通用工具 | 基因组浏览器、注释编辑器与序列比较工具。 | [Bioinformatics 2011](https://doi.org/10.1093/bioinformatics/btr703) | Tim J. Carver (Wellcome Sanger Institute) | 标准 · 1410 次 | 论文摘要：“We present Artemis as a tool for integrated visualization and computational analysis of different types of HTS datasets in the context of a reference genome and its corresponding annotation.”；GitHub 最后提交 2025-12 |
| [Apollo 3](https://github.com/GMOD/Apollo3) | 备选 | 基于 JBrowse 2 的多人协作基因模型编辑器（支持本地或服务端部署）。Apollo 2（2019 年论文，doi:10.1371/journal.pcbi.1006790）为旧版服务端程序，仅在社区门户仍运行该版本时沿用。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.06.08.730970) | Ian H Holmes (University of California, Berkeley) | 较新 · 1 次 | 作者摘要原句：“Its functionality is inspired by existing manual genome annotation tools such as Apollo, Artemis, and Otter, combining features from those tools with an updated and more scalable architecture and technology stack.”；GitHub 最后提交 2026-11 |
| [JBrowse 2](https://github.com/GMOD/jbrowse-components) | 备选，通用工具 | 支持共线性与结构变异视图的基因组浏览器，可挂载各类证据轨道供人工校对使用。 | [Genome biology 2023](https://doi.org/10.1186/s13059-023-02914-z) | Ian H Holmes (University of California, Berkeley) | 标准 · 907 次 | 作者摘要原句：“These improvements are enabled by a ground-up redesign using modern web technology.”；GitHub 最后提交 2026-11 |
| GSAman | 备选 | 结合比对证据人工编辑基因结构模型的桌面工具；对应 LM04 人工校对步骤。 | [The Innovation 2026](https://doi.org/10.1016/j.xinn.2026.101471) | Chengjie Chen (South China Agricultural University) +2 | 较新 · 5 次 | 作者摘要原句：“In contrast to web-based platforms such as Apollo2, which generally require server deployment and do not provide full offline functionality, GSAman delivers a fully local, responsive interface for real-time annotation refinement, thereby improving …” |
| [TBtools-II](https://github.com/CJ-Chen/TBtools-II) | 备选，通用工具 | 面向植物研究的桌面工具集，支持查看 GFF、提取序列与绘制基因结构图；便于快速抽查少量位点。 | [Molecular Plant 2023](https://doi.org/10.1016/j.molp.2023.09.010) | Chengjie Chen (South China Agricultural University) +1 | 标准 · 4462 次 | GitHub 最后提交 2026-10 |
| ORCAE | 备选 | 维基式网页平台，供社区人工校对基因模型。 | [Nature Methods 2012](https://doi.org/10.1038/nmeth.2242) | Lieven Sterck (Ghent University) | 成熟 · 226 次 | 无摘要或仓库说明可引；见原文 |


# 第 13 章 GFF3 清理与发布

原始注释文件通常不能直接发布。上游基因预测器与合并流程生成的 GFF3 文件，常会残留编号冲突、父子层级断裂、坐标超出序列边界或编码区相位失准等隐患，这类缺陷会在基因组浏览器索引、序列提取或公共数据库审核时集中暴露。本章依托[主页第 12 节](../README.zh.md#section-12)的工具目录、文献背景与评测要点，讨论基因组注释收尾阶段的 GFF3 清理、格式校验与提交流程（last-mile 06、A6）。

进入清理与发布环节时，手头需要备齐审定后的 GFF 与基因组，并对照 `docs/PLAYBOOK.md` 补齐方法记录中的 `METHODS` 与核对表字段；不同项目的前置输入差异，可查阅[按场景列出的数据需求](../README.zh.md#data-needs)逐项核验。厘清 GFF3 的层级语义是排错的前提。一个基因位点向下关联一个或多个 mRNA 转录本，再细分为外显子、UTR 与 CDS 片段，相邻层级依靠 `ID` 与 `Parent` 属性维持拓扑连接，每段 CDS 则借助 phase 标记保证跨外显子的阅读框连续性，如下图所示。

![Gene model and GFF3 rows](../docs/figures/guide/structure_gene_model_gff3_v2.png)

*图：基因模型是一个层级结构：一个基因，含一个或多个转录本（mRNA），外显子由 UTR 和 CDS 片段组成。下方表格把同一个模型写成 GFF3 行，用 `ID` 与 `Parent` 相连，并标出 CDS 的 phase。坐标为演示用，不是真实位点；示意图，为本仓库绘制。*

在正式导出或入库前，需要对注释文件运行系统校验，这一环节的几款工具彼此互补，覆盖规范审查、结构修复与底层解析等不同任务。GenomeTools (gt gff3validator) 依据 GFF3 规范逐行核查特征类型、坐标嵌套与属性合法性，同时支持排序与规范化整理；由 i5k Workspace@NAL 开发的 GFF3toolkit 侧重质控、常见结构缺陷修复以及多套注释的合并整理。面对大规模基因组或高频批处理需求，基于 Rust 编写的 gxfkit 能在力求输出格式兼容 AGAT 的前提下大幅提高 GFF3 与 GTF 之间的转换速度，而同为 Rust 实现的 noodles 则以底层 I/O 库的形式提供 GFF3/GTF 读写模块，便于嵌入定制化质控流水线。每次发布前都必须运行校验。

![GFF3 pre-release cleanup before and after standardization](../figures/external/GSA_13_S03_gff3_prerelease_cleanup_before_after.png)

*图：GFF3 注释文件发布前清理前后对比。经 AGAT 等工具校验与标准化后，原始输出中缺失 Parent 关系、坐标倒置、冗余重复转录本及杂乱工具编号被规范为严格的 gene -> mRNA -> UTR/exon/CDS 层级与统一位点命名。示意图，为本仓库绘制。*

通过本地校验的 GFF3 仍无法直接提交至公共库，因为不同数据库要求的归档格式各不相同。这一步的常用工具呈可替代关系。提交 NCBI 时应使用官方工具 table2asn，它可将 GFF3 与 FASTA 转换为提交用的 ASN.1 格式并生成校验报告；在部分实验室本地审定流程中，Genome Annotation Generator (GAG) 也能由 GFF3 生成并校正 NCBI 提交所需的 `.tbl` 注释表。提交 ENA 时则应选用 EMBLmyGFF3，将 GFF3 与 FASTA 转换为符合欧洲核苷酸档案馆要求的 EMBL 平面文件格式。

除格式校验与入库转换外，注释发布前往往还要处理序列导出、汇总统计、坐标迁移与浏览器排序等配套任务，所涉工具彼此互补。SeqKit 2 作为通用的 FASTA/Q 序列处理工具包，负责执行序列统计、检索、翻译与去冗余；GTFtools 基于 GTF 计算基因长度、独立内含子、UTR 集合与异构体统计等特征，用于生成发布汇总表。当参考基因组发生版本迭代时，CrossMap 可通过 chain 文件在不同组装版本间转换 GFF、BED、VCF 和 BAM 坐标，例如将坐标从 PN40024 v4 转换至 T2T。需要部署基因组浏览器时，还应先用 GFF3sort 重新排序，确保父特征位于子特征之前，以满足 tabix 索引的前置要求。这一套工具可按需组合使用。

格式校验最终服务于生物学准确性。真核基因由启动子、增强子、5' 和 3' UTR、外显子与内含子共同构成，并经由可变剪接产生不同的蛋白结构域组合，清理与统计阶段核查特征边界和相位，目的在于保证文本坐标准确对应这些生物学元件，下图概括了真核基因的基本结构。

![Eukaryotic gene structure](../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

实际项目中，待发布的终版注释常由多套预测或审定结果整合而成，当两套注释在同一基因组区间出现重叠模型时，必须在终版校验前先明确合并规则，避免父子层级错乱或编号重复。AGAT 为这类场景提供了两种常见策略。使用 `agat_sp_complement_annotations.pl` 仅会在主注释空白处补充新位点，而 `agat_sp_merge_annotations.pl` 会把重叠区间的两套基因模型整合到同一位点下，两种策略在同一区域的输出差异如下图所示。

![AGAT annotation-merging output](../figures/external/GSA_13_S04_agat_docs_aggregate_two_annotations.png)

*图：AGAT 注释合并的输出示例：同一区域的两套注释（橙色和绿色基因模型），以及分别用 agat_sp_complement_annotations.pl 和 agat_sp_merge_annotations.pl 合并后的结果。图片：来自 [AGAT 官方文档](https://github.com/NBISweden/AGAT/blob/master/docs/howto/how_to_aggregate_annotation.md)（NBISweden/AGAT）的“aggregate_annotations.png”，GPL-3.0，未作修改。*

为了方便按目标数据库与数据规模快速选型，下表整理了本章涉及的 11 款工具，逐项列出它们的角色、适用场景、原始论文、研发实验室、权威度及出处评价。读者可据此对照实际流程取舍。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [SeqKit 2](https://github.com/shenwei356/seqkit) | 备选 | FASTA/Q 序列处理工具包（统计、检索、翻译、去冗余等）。 | [iMeta 2024](https://doi.org/10.1002/imt2.191) | Wei Shen (Second Affiliated Hospital of Chongqing Medical University) | 标准 · 667 次 | 作者摘要原句：“SeqKit2 consistently outperforms its predecessor, albeit with marginally higher memory usage, while maintaining competitive runtimes against other tools.”；GitHub 最后提交 2026-11 |
| [Genome Annotation Generator (GAG)](https://github.com/genomeannotation/GAG) | 备选 | 由 GFF3 生成并校正 NCBI 提交所需的 `.tbl` 注释表。 | [GigaScience 2018](https://doi.org/10.1093/gigascience/giy018) | Scott M. Geib (Daniel K. Inouye U.S. Pacific Basin Agricultural Research Center) | 小众 · 73 次 | 作者摘要原句：“With WGS becoming commonplace, genome sequencing projects are moving away from the genome centers and into the ecology or biology lab, where fewer resources are present to support the process of genome assembly curation.”；GitHub 最后提交 2018-03 |
| [GenomeTools (gt gff3validator)](https://github.com/genometools/genometools) | 备选 | GFF3 格式校验、排序与规范化整理工具。 | [IEEE Transactions on Computational Biology and Bioinformatics 2013](https://doi.org/10.1109/TCBB.2013.68) | Stefan Kurtz (Universität Hamburg) | 标准 · 547 次 | 论文摘要：“In this paper, we present the GenomeTools, a convenient and efficient software library and associated software tools for developing bioinformatics software intended to create, process or convert annotation graphs.”；GitHub 最后提交 2026-11 |
| [EMBLmyGFF3](https://github.com/NBISweden/EMBLmyGFF3) | 备选 | 将 GFF3 与 FASTA 转换为用于 ENA 提交的 EMBL 平面文件格式。 | [BMC Research Notes 2018](https://doi.org/10.1186/s13104-018-3686-x) | Jacques Dainat (Uppsala University) | 小众 · 49 次 | 论文摘要：“Here we present EMBLmyGFF3, a robust universal converter from GFF3 format to EMBL format compatible with genome annotation submission to the European Nucleotide Archive.”；GitHub 最后提交 2025-07 |
| [table2asn](https://www.ncbi.nlm.nih.gov/genbank/table2asn/) | 备选 | NCBI 官方工具，将 GFF3/FASTA 转换为提交用的 ASN.1 格式并生成校验报告。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| [GFF3toolkit](https://github.com/NAL-i5K/GFF3toolkit) | 备选 | i5k Workspace@NAL 开发的 GFF3 质控、修复与合并工具集。 | 无文章 | — | 无论文 | 仓库简介：“Python programs for processing GFF3 files”；GitHub 最后提交 2026-11 |
| [noodles](https://github.com/zaeleus/noodles) | 备选 | Rust 编写的生物信息学格式 I/O 库，包含 GFF3/GTF 读写模块。 | 无文章 | — | 无论文 | 仓库简介：“Bioinformatics I/O libraries in Rust”；GitHub 最后提交 2026-11 |
| [gxfkit](https://github.com/benngaihk/gxfkit) | 备选 | Rust 编写的 GFF3/GTF 转换工具，力求输出格式兼容 AGAT 且运行速度大幅提升。 | 无文章 | — | 无论文 | GitHub 最后提交 2026-07 |
| GTFtools | 备选 | 基于 GTF 计算基因模型特征（长度、内含子与 UTR 集合、异构体统计），用于生成发布汇总表。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac561) | Hong‐Dong Li (Central South University) | 小众 · 33 次 | 论文摘要：“We introduce GTFtools, a stand-alone command-line software that provides a set of functions to calculate various gene features, including splice sites, independent introns, transcription start sites (TSS)-flanking regions, UTRs, isoform coordination and …” |
| [CrossMap](https://github.com/liguowang/CrossMap) | 备选 | 通过 chain 文件在不同组装版本间转换 GFF、BED、VCF 和 BAM 坐标，例如将坐标从 PN40024 v4 转换至 T2T。 | [Bioinformatics 2013](https://doi.org/10.1093/bioinformatics/btt730) | Jean‐Pierre Kocher (Mayo Clinic) +1 | 标准 · 829 次 | 论文摘要：“Here we developed CrossMap, a versatile and efficient tool for converting genome coordinates between assemblies.”；GitHub 最后提交 2026-07 |
| [GFF3sort](https://github.com/billzt/gff3sort) | 备选 | 对 GFF3 排序使父特征在子特征之前，便于 tabix 索引后上浏览器。 | [BMC Bioinformatics 2017](https://doi.org/10.1186/s12859-017-1930-3) | Sandui Guo (Chinese Academy of Agricultural Sciences) +1 | 小众 · 12 次 | 作者摘要原句：“Based on our test datasets from seven species, GFF3sort produced accurate sorting results with acceptable efficiency compared with currently available tools.”；GitHub 最后提交 2020-06 |


# 第 14 章 参考数据库

基因组结构注释依赖外部参考基因组与注释库，这些资源既可作为预测流程的同源证据，也可用作近缘 GFF 注释对照。本章对应仓库[主页第 13 节](../README.zh.md#section-13)，汇总该节收录的参考资源说明、评测要点，以及涵盖原始论文、实验室、权威度与评价的完整工具表，相关链接均指回仓库。使用这些公开数据库无需额外测序。不同注释场景对应的输入清单可查阅[按场景列出的数据需求](../README.zh.md#data-needs)。由于公共库持续更新，运行流程前须核对实际使用的数据库版本，确保与 METHODS 中的记录保持一致。

在蛋白编码基因的同源证据构建中，OrthoDB v12 与 UniProt 2025 构成一组互补的蛋白证据集。OrthoDB v12 是一套直系同源目录，其绿色植物分区是 BRAKER3/BRAKER4 的标准蛋白证据，同一次更新也刷新了 BUSCO 谱系。不同工具对蛋白集的选取各有要求。相较于 BRAKER3/BRAKER4，GALBA/GALBA2 应使用一到数个近缘物种的蛋白组。若流程需要小而干净的蛋白集合，可加入 UniProt 2025 中经人工审校的 Swiss-Prot 植物蛋白集，为蛋白提示和 GeneValidator 质控提供精简证据。UniProt 2025 的生产流程也在持续调整，将 UniProtKB 收录序列限定在高质量、非冗余的参考蛋白组范围内。

非编码 RNA 注释采用互补的 ncRNA 参考资源，常用组合为 Rfam 15 与 RNAcentral。二者分工明确。Rfam 15 维护着 RNA 家族协方差模型，运行 Infernal 的 cmscan 搜索时，可直接调用这些模型扫描 rRNA、snoRNA 与核糖体开关（riboswitch）等保守位点。在 Rfam 15 版本中，底层序列库 Rfamseq 扩增了 76%，规模达到 26 106 个基因组，纳入了最新的 UniProt 参考蛋白组与更多病毒基因组，其细胞生物的分类覆盖情况见下图。搜索所得的命中结果随后借助 RNAcentral 完成命名，该库汇集了综合性的非编码 RNA 序列记录。

![Rfam taxonomic distribution](../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*图：Rfam 15 序列库中细胞生物的分类分布。引自 Ontiveros-Palacios et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023)，CC BY 4.0，未作修改。*

完成初步基因预测后，还需借助一组互补的比较用基因集，同近缘物种及葡萄参考基因组对比基因数量与结构。跨物种核查常从综合门户起步。Phytozome 由 JGI 维护，是植物基因组与注释的常用入口。Ensembl Plants (Ensembl Genomes 2022) 汇集植物基因组、基因模型与比较基因组学数据，该版本实现了自项目启动以来最大幅度的植物、后生动物与真菌基因组扩充，并与备选的植物比较基因组与通路门户 Gramene 2021 整合。若要跨物种核对基因数量，或排查错误拆分与合并的基因模型，PLAZA 5.0 提供的基因家族与共线性信息可直接提供判据，其新版工作台还加入了 BED 导入以及功能富集和全基因组映射的交互可视化功能。运行 S8 EGAPx 路线时，NCBI RefSeq 提供的经审校转录本、蛋白集以及 Gnomon 预测结果则可充当对照数据集。综合基因组浏览器通常会在位置视图中标明主转录本与多套注释轨道，下图以 Ensembl 人类 HK1 基因的位置视图为例展示了这一呈现方式。

![Ensembl location view](../figures/external/ensembl2025_fig2_hk1_location_view.jpg)

*图：Ensembl 人类 HK1 基因的位置视图，标出 MANE Select、MANE Plus Clinical 和 GENCODE Primary 转录本。引自 Dyer et al. 2025，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkae1071](https://doi.org/10.1093/nar/gkae1071)，CC BY 4.0，未作修改。*

除跨物种门户外，模式植物与目标类群的单物种参考基因集也是结构比对的常用基线。拟南芥方面，Araport11 是 Col-0 基因组的重注释参考版本，常用于跨物种核对基因数量与结构。葡萄注释则有专门的参考基线。PN40024 reference annotation (PN_T2T / v5) 是所有新葡萄属注释的对照集，涵盖现行葡萄 PN_T2T（v5）参考基因集以及早期 v4（doi:10.1093/g3journal/jkad067）和 12X.v2 上的 VCost.v3（doi:10.1016/j.gdata.2017.09.002）。即便 PN40024 源自九代自交，研究者仍在其基因组中发现九个杂合位点热点，涉及氧化还原过程与蛋白磷酸化等生物学过程。从底层蛋白与 RNA 模型到单物种基因组注释，这些公开参考库的持续更新依赖专业机构的长期维护，例如由亚历克斯·贝特曼（Alex Bateman）在 EMBL-EBI 负责的 Pfam 和 Rfam 项目。

![Alex Bateman](../figures/external/P_alexbateman_ismb2013.jpg)

*图：亚历克斯·贝特曼（Alex Bateman），EMBL-EBI 的 Pfam 和 Rfam 负责人。图片：[Alex Bateman ISMBECCB 2013.jpg](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*

下表汇总了本章收录的十一项参考数据库，依次列出其角色定位、适用场景、原始论文、通讯作者与所属机构、权威度档位及被引次数，以及原文出处评价。实际选库时可按项目需求对照检索。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [RNAcentral](https://rnacentral.org/) | 资源 | 综合性的非编码 RNA 序列数据库。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa921) | Zasha Weinberg | 成熟 · 441 次 | 无摘要或仓库说明可引；见原文 |
| [Phytozome](https://phytozome-next.jgi.doe.gov/) | 资源 | JGI 维护的植物基因组与注释门户数据库。 | [Nucleic Acids Research 2011](https://doi.org/10.1093/nar/gkr944) | David M. Goodstein (Joint Genome Institute) | 标准 · 6177 次 | 无摘要或仓库说明可引；见原文 |
| [Ensembl Plants (Ensembl Genomes 2022)](https://plants.ensembl.org/) | 资源 | 收录植物基因组、基因模型与比较基因组学数据的综合数据库。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1007) | Andrew D. Yates (European Bioinformatics Institute) | 成熟 · 498 次 | 作者摘要原句：“Here, we present our largest increase in plant, metazoan and fungal genomes since the project's inception creating one of the world's most comprehensive genomic resources and describe our efforts to reduce genome redundancy in our Bacteria portal.” |
| [Araport11](https://www.arabidopsis.org/) | 资源 | 拟南芥 Col-0 基因组的重注释参考版本。 | [The Plant Journal 2017](https://doi.org/10.1111/tpj.13415) | Christopher D. Town (J. Craig Venter Institute) | 标准 · 1521 次 | 无摘要或仓库说明可引；见原文 |
| [Rfam 15](https://rfam.org) | 资源 | RNA 家族协方差模型数据库；可配合 Infernal cmscan 扫描 rRNA、snoRNA 与核糖体开关（riboswitch）等位点。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1023) | Blake Sweeney (European Bioinformatics Institute) | 成熟 · 279 次 | 作者摘要原句：“This paper introduces major improvements, including the expansion of Rfamseq to 26 106 genomes, a 76% increase, incorporating the latest UniProt reference proteomes and additional viral genomes.” |
| [OrthoDB v12](https://www.orthodb.org/) | 资源 | 直系同源目录，其绿色植物蛋白分区是 BRAKER3/BRAKER4 的标准蛋白证据（GALBA/GALBA2 则应使用一到数个近缘物种的蛋白组）；同一次更新也刷新了 BUSCO 谱系。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae987) | Evgeny M. Zdobnov (University of Geneva) +1 | 标准 · 592 次 | 无摘要或仓库说明可引；见原文 |
| [UniProt 2025](https://www.uniprot.org/) | 资源 | 经人工审校的 Swiss-Prot 植物蛋白集，可为蛋白提示和 GeneValidator 质控提供精简干净的证据。 | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1010) | Jian Zhang | 标准 · 3617 次 | 论文摘要：“In this publication, we describe ongoing changes to our production pipeline to limit the sequences available in UniProtKB to high-quality, non-redundant reference proteomes.” |
| [PLAZA 5.0](https://bioinformatics.psb.ugent.be/plaza/) | 资源 | 植物比较基因组学平台，提供基因家族与共线性信息；适合跨物种核对基因数量及错误拆分或合并的模型。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1024) | Klaas Vandepoele (Ghent University) | 成熟 · 281 次 | 作者摘要原句：“This latest release also comes with a set of new and updated features: a new BED import functionality for the workbench, improved interactive visualizations for functional enrichments and genome-wide mapping of gene sets, and a fully redesigned and extended …” |
| [NCBI RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) | 资源 | 经审校的转录本与蛋白集及 Gnomon 预测结果；运行 S8 EGAPx 路线时作为对照数据集。 | [Nucleic Acids Research 2015](https://doi.org/10.1093/nar/gkv1189) | Kim D. Pruitt (National Institutes of Health) | 标准 · 7254 次 | 作者摘要原句：“This paper summarizes the current status of the viral, prokaryotic, and eukaryotic branches of the RefSeq project, reports on improvements to data access and details efforts to further expand the taxonomic representation of the collection.” |
| [PN40024 reference annotation (PN_T2T / v5)](https://grapedia.org/) | 资源 | 葡萄 PN_T2T（v5）现行参考基因集，并含早期 v4（doi:10.1093/g3journal/jkad067）及 12X.v2 上的 VCost.v3（doi:10.1016/j.gdata.2017.09.002）；是所有新葡萄属注释的对照集。 | [Horticulture Research 2023](https://doi.org/10.1093/hr/uhad061) | Camille Rustenholz (Institut National de Recherche pour l'Agriculture, l'Alimentation et l'Environnement) +3 | 成熟 · 294 次 | 作者摘要原句：“Even though PN40024 derives from nine generations of selfing, we still found nine genomic hotspots of heterozygous sites associated with biological processes, such as the oxidation-reduction process and protein phosphorylation.” |
| [Gramene 2021](https://www.gramene.org/) | 备选 | 与 Ensembl Plants 整合的植物比较基因组与通路门户。 | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa979) | Doreen Ware (Agricultural Research Service) | 成熟 · 136 次 | 无摘要或仓库说明可引；见原文 |


# 第 15 章 标准与综述

基因组结构注释涉及多类证据整合与多步软件串联，仅凭流程跑通还不足以保证结果在社区内互通复用。本章不提供具体的数据配方。全章对应仓库[主页第 14 节](../README.zh.md#section-14)，完整收录了该节的文字说明、附带论文和实验室出处的工具表、权威度评级与评价记录，以及核心评测要点，文中链接均指回原仓库。这里收录的全部条目属于标准规范、文件格式、操作指南与基准综述，适合在搭建流程前确立准则，也在注释发布前用于核验合规性；若需要按具体场景查阅输入数据组合，可直接转至[按场景列出的数据需求](../README.zh.md#data-needs)。

![Genome annotation workflow](../figures/external/GSA_15_S05_genome_annotation_workflow_biology2020_fig1.jpg)

*图：计算基因组注释流程总览：从基因组序列到预测、可视化、功能注释和质控。引自 Ejigu 和 Jung 2020，《Biology》，图 1，[doi:10.3390/biology9090295](https://doi.org/10.3390/biology9090295)，CC BY 4.0，未作修改。*

围绕计算注释流程的结果交付与社区复现，本章条目分为两组互补体系，首先是从文件底层约束输出表达的格式与命名规范。真核基因包含启动子、增强子、5' 和 3' UTR、外显子、内含子及可变剪接等层级结构，计算工具要准确记录这些实体，必须依赖统一的词表与语法。Sequence Ontology 定义了 GFF3 第三列特征类型（feature type）的标准本体，确保不同注释程序在标记基因、转录本与编码区时语义一致；GFF3 specification 是 GFF3 文件格式的正式规范文档，规定了特征坐标、层级父子关系和属性字段的编码规则。在物种层面，The grapevine gene nomenclature system 针对葡萄基因与基因组位点提出了协调命名规则，为多团队共享测序物种的基因命名提供了可参照的范例。这三项规范互为补充。每次发布注释集都须严格遵循。

![Eukaryotic gene structure](../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![Michael Ashburner](../figures/external/P_ashburner_plos.jpg)

*图：迈克尔·阿什伯纳（Michael Ashburner），基因本体（GO）的奠基人之一，也是序列本体（Sequence Ontology）论文的作者。图片：[Plos ashburner.jpg](https://commons.wikimedia.org/wiki/File:Plos_ashburner.jpg)，PLoS，CC BY 3.0，来自 Wikimedia Commons。*

第二组互补文献涵盖实操指南与社区基准。开展植物项目时，建议先读植物最佳实践论文 Welcome to the big leaves (plant annotation best practice)。该文评测了主流植物注释流程，并针对非模式植物给出证据准备、重复序列屏蔽和 BUSCO 评估的实操建议。若要建立真核基因组注释的整体框架，A beginner's guide to eukaryotic genome annotation 是一篇经典入门综述，涵盖证据类型、常用流程以及 AED 等质量评估指标。进入流程搭建阶段后，Ten steps to get started in genome assembly and annotation 提供了从基因组组装到注释的十步路径；Twelve quick steps for genome assembly and annotation 则以教学体量演练组装、屏蔽、注释与质控，可作为前述入门指南的简短补充。待初版注释完成后，可对照 Tips for improving genome annotation quality 中的实操核对清单逐项复查，检查证据选择、重复序列屏蔽强度、人工校对与评估指标，并留意 MAKER 和 EvidenceModeler 等主流工具中容易引入误差的细节。

除实操指南外，大型国际联盟与细分研究领域还制定了明确的质量规范。EBP annotation standards report 给出了地球生物基因组计划（EBP）关于注释最低标准与元数据的规范报告；Plant microRNA annotation criteria 规定了基于小 RNA 数据认定植物 miRNA 位点的社区标准，是发布集中所有 miRNA 注释的准入门槛。这些规则划定了结果发布的底线。与之配套的各项基准测试则指出了不同工具的常见失效场景。Ab initio gene predictor benchmark 在多种真核生物上评测了从头基因预测工具，解释了为什么在长且内含子多的基因上外显子水平准确率会下降。在转录本重建方向，RGASP transcript reconstruction assessment 评估了 RNA-seq 转录本重建方法，指出高等真核基因组的复杂性会限制转录本召回率与剪接产物区分，适合在挑选组装工具时参考；LRGASP benchmark 则面向长读长 RNA-seq 的转录本识别与定量开展社区评测，展示了测序深度、读长与准确度之间的权衡关系。

现行注释规范有清晰的学科渊源。现代基因组注释依托数十年的实验积累：蛋白质与 DNA 测序方法的创立使大规模获取序列成为可能，模式生物中的遗传筛选则奠定了系统解析基因功能的研究方式。下面两位学者分别代表了这两条方法学源头。

![Frederick Sanger](../figures/external/P_sanger_nlm.jpg)

*图：弗雷德里克·桑格（Frederick Sanger），蛋白质和 DNA 测序方法的开创者。图片：[Frederick Sanger2.jpg](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg)，Unknown author, U.S. National Library of Medicine，公有领域，来自 Wikimedia Commons。*

![Christiane Nüsslein-Volhard](../figures/external/P_nussleinvolhard_2018.jpg)

*图：克里斯蒂安娜·纽斯林-沃尔哈德（Christiane Nüsslein-Volhard），她在模式生物中的遗传筛选影响了基因研究的方式。图片：[Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg)，OIST，CC BY 2.0，来自 Wikimedia Commons。*

下表汇总了本章涉及的十三项标准、格式文档与综述文献，逐一列明角色定位、适用场景、原始论文、通讯作者所属实验室、权威度档位与被引次数，以及仓库维护时间或摘要出处。查阅时可结合具体任务直接定位条目。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Sequence Ontology](https://github.com/The-Sequence-Ontology/SO-Ontologies) | 参考 | 定义 GFF3 第三列特征类型（feature type）的标准本体。 | [Genome biology 2005](https://doi.org/10.1186/gb-2005-6-5-r44) | Michael Ashburner (University of Cambridge) | 标准 · 929 次 | GitHub 最后提交 2026-08 |
| [GFF3 specification](https://github.com/The-Sequence-Ontology/Specifications) | 参考 | GFF3 文件格式的正式规范文档。 | 无文章 | — | 无论文 | 仓库简介：“GFF and GVF specification documents”；GitHub 最后提交 2024-06 |
| The grapevine gene nomenclature system | 参考 | 葡萄基因与基因组位点的命名规则建议。 | [BMC Genomics 2014](https://doi.org/10.1186/1471-2164-15-1077) | Jérôme Grimplet (Consejo Superior de Investigaciones Científicas) | 成熟 · 124 次 | 作者摘要原句：“To better exploit the results obtained by the international community, we think that a coordinated nomenclature for gene naming in species with sequenced genomes is essential.” |
| A beginner's guide to eukaryotic genome annotation | 参考 | 真核基因组注释入门综述，涵盖证据类型、常用流程与质量评估指标（如 AED）。 | [Nat Rev Genet 2012](https://doi.org/10.1038/nrg3174) | Mark D. Yandell (University of Utah) | 标准 · 797 次 | 无摘要或仓库说明可引；见原文 |
| Ten steps to get started in genome assembly and annotation | 参考 | 从基因组组装到注释的十步实操指南。 | [F1000Research 2018](https://doi.org/10.12688/f1000research.13598.1) | Henrik Lantz (Uppsala University) | 成熟 · 157 次 | 论文摘要：“As a part of the ELIXIR-EXCELERATE efforts in capacity building, we present here 10 steps to facilitate researchers getting started in genome assembly and genome annotation.” |
| [LRGASP benchmark](https://github.com/LRGASP/lrgasp-submissions) | 参考 | 长读长 RNA-seq 转录本识别与定量方法的社区基准评测，展示了测序深度、读长与准确度之间的权衡关系。 | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02298-3) | Christopher Vollmers (University of California, Santa Cruz) +6 | 成熟 · 312 次 | GitHub 最后提交 2023-12 |
| Tips for improving genome annotation quality | 参考 | 提升基因组注释质量的实操核对清单，涵盖证据选择、重复序列屏蔽强度、人工校对与评估指标。 | [Genomics Communications 2025](https://doi.org/10.48130/gcomm-0025-0006) | Lan Lan (Murdoch University) | 较新 · 21 次 | 作者摘要原句：“To reduce the annotation errors, we briefly list six tips during the annotation process, and the noteworthy details in different widely used annotation tools/pipelines such as MAKER and EvidenceModeler, to improve annotation quality.” |
| [EBP annotation standards report](https://www.earthbiogenome.org/report-on-annotation-standards) | 参考 | 地球生物基因组计划（EBP）关于注释最低标准与元数据的规范报告。 | 无文章 | — | 无论文 | 无摘要或仓库说明可引；见原文 |
| Welcome to the big leaves (plant annotation best practice) | 参考 | 评测植物注释流程，并针对非模式植物的证据准备、重复序列屏蔽和 BUSCO 评估给出实操建议。 | [Applications in Plant Sciences 2023](https://doi.org/10.1002/aps3.11533) | Jill Wegrzyn (University of Connecticut) | 较新 · 67 次 | 无摘要或仓库说明可引；见原文 |
| Ab initio gene predictor benchmark | 参考 | 在多种真核生物上对从头基因预测工具做基准测试；解释了为什么在长且内含子多的基因上外显子水平准确率会下降。 | [BMC Genomics 2020](https://doi.org/10.1186/s12864-020-6707-9) | Julie Thompson (Centre National de la Recherche Scientifique) | 成熟 · 122 次 | 作者摘要原句：“New benchmark methods are needed to evaluate the accuracy of gene prediction methods in the face of incomplete genome assemblies, low genome coverage and quality, complex gene structures, or a lack of suitable sequences for evidence-based annotations.” |
| Twelve quick steps for genome assembly and annotation | 参考 | 面向教学体量的组装、屏蔽、注释与质控简明演练；可作为前述入门指南的简短补充。 | [PLoS Computational Biology 2020](https://doi.org/10.1371/journal.pcbi.1008325) | Hyungtaek Jung (Queensland University of Technology) +1 | 小众 · 94 次 | 作者摘要原句：“In genomics, generating a high-quality genome assembly/annotation has become an indispensable tool for better understanding the biology of any species.” |
| Plant microRNA annotation criteria | 参考 | 基于小 RNA 数据认定植物 miRNA 位点的社区标准；是发布集中所有 miRNA 注释的准入门槛。 | [The Plant Cell 2018](https://doi.org/10.1105/tpc.17.00851) | Blake C. Meyers (Donald Danforth Plant Science Center) | 成熟 · 486 次 | 作者摘要原句：“We argue that improved annotation systems are needed for miRNAs and all other classes of plant small RNAs.” |
| RGASP transcript reconstruction assessment | 参考 | RNA-seq 转录本重建方法基准评测；选组装工具时参考。 | [Nature Methods 2013](https://doi.org/10.1038/nmeth.2714) | Paul Bertone (European Bioinformatics Institute) | 标准 · 827 次 | 作者摘要原句：“Consequently, the complexity of higher eukaryotic genomes imposes severe limitations on transcript recall and splice product discrimination that are likely to remain limiting factors for the analysis of current-generation RNA-seq data.” |


# 第 16 章 尚未落到单一工具的想法

本章整理了 2026-11 调研期间记录的若干基因组注释改进思路，内容对应仓库[主页第 15 节](../README.zh.md#section-15)的文字说明、评测要点，以及包含论文、实验室、权威度与评价的完整工具表，文内链接均指回仓库。这些想法尚未落到单一工具。它们大多属于跨环节衔接规范、系统性误差梳理或人机协作设想，在完成实测前均不改变现有默认路径。各条思路所需的输入数据视具体方案而定，详细前置条件可查阅[按场景列出的数据需求](../README.zh.md#data-needs)。按照在注释体系中的定位，这八项思路可分为流程规则、已知错误类型和 AI 辅助校对三组。

第一组由四项彼此互补的流程规则构成。经测试验证后，这些规则将纳入本仓库流程。在重复序列屏蔽的下游交接环节，Soft-mask hand-off rule (idea) 规定结构注释直接消费外部产出的审定版 TE 库，在 METHODS 中记录库名称、版本与 sha256 校验值，并参照现有的 ProtExcluder 说明确认库中已剔除 NLR 等基因家族序列。在结构与功能的联动检查中，Family-window check using function results (idea) 将功能注释结果反馈给上游检查流程，让场景 S7 读取 gene-function-annotation 产出的 NLR/TF 基因家族窗口列表并回头复核窗口内的基因模型，家族分类器本身仍保留在功能注释目录中。为了量化每个模型与证据的一致程度，Track annotation edit distance (AED) per model 沿用 Eilbeck 等 2009 年提出并由 MAKER2 输出的注释编辑距离（AED），将其保存为发布结果中的独立一列，方便校对人员先查证据薄弱的模型。面向泛基因组分析的 Harmonise models across haplotypes before pangenome PAV 则主张在把蛋白序列交由 vitis-pangenome 分析前，先借鉴 SynGAP 的共线性方式让两套单倍型互相对照打磨，使基因 PAV 反映真实生物学差异，减少注释噪声干扰。

第二组聚焦已知错误类型，所含两项文献调研彼此互补，具体说明了基因模型错误如何传导至直系同源推断与功能分析。结构注释误差会向下游扩散。在 Chimeric mis-annotation survey（Bachler 等，2025）中，作者指出将相邻基因合并为单个模型的融合（嵌合）注释错误在非模式真核生物中依然普遍存在，并给出了相应的检测启发式规则。如下图所示，结合图中的 RNA-seq 覆盖信号可以看到，RefSeq 将两个相邻基因合成了一个模型，Helixer 则将其分别预测为两个基因。Annotation affects orthology (idea)（Prieto-Baños 等，2025）进一步证实，基因结构注释策略的选择会影响下游直系同源推断，在各基因组直系同源基因比例、层级直系同源群（Hierarchical Orthologous Groups）完整度，以及标准直系同源基准测试的准确率与召回率上均存在显著差异。因此，在得出跨物种结论之前，应先比对各物种所采用的注释方案。

![Chimeric mis-annotation example](../figures/external/GSA_16_S01_chimeric_misannotation_example_bmcgenomics2025_fig4.jpg)

*图：嵌合错误注释示例：RefSeq 把两个基因合成一个模型，Helixer 预测为两个基因；图中附 RNA-seq 覆盖和预测结构。引自 Bachler et al. 2025，《BMC Genomics》，图 4，[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)，CC BY 4.0，未作修改。*

第三组探讨可替代的 AI 辅助校对思路。这类路线目前仅停留在方案阶段。其中，GeneWhisperer（Xiaomei Li 等，2025 年预印本）尝试以配备专用任务工具的大语言模型助手来辅助人工基因功能注释。Human-AI collaborative annotation framework（Xiaomei Li 等，2025）则提出概念框架，在 AI 工具与人工校对员之间划分基因组注释任务，通过结合人工专业经验与 AI 能力来提升注释的准确性与效率。在完成实测评估前，这类辅助路径暂不进入默认流程；即便未来采用，也必须保留人工签字确认。下表汇总了上述八项思路的适用场景、原始文献、通讯作者机构、权威度档位及出处记录，供后续实测筛选时对照查阅。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Soft-mask hand-off rule (idea)](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/BOUNDARY.md) | 思路 | 结构注释直接消费外部产出的审定版 TE 库；需在 METHODS 中记录库名称、版本与 sha256 校验值，并确保库中已剔除 NLR 等基因家族序列（见现有的 ProtExcluder 说明）。 | 无文章 | — | 无论文 | 仓库简介：“Pipelines for structural genome annotation, providing gene models and GFF3 outputs from FASTA and evidence.”；GitHub 最后提交 2026-11 |
| Chimeric mis-annotation survey | 思路 | 指出融合（嵌合）基因模型在非模式真核生物注释中依然普遍存在，并给出相应的检测启发式规则。 | [BMC Genomics 2025](https://doi.org/10.1186/s12864-025-11765-w) | Andreas Bachler (Commonwealth Scientific and Industrial Research Organisation) | 较新 · 7 次 | 作者摘要原句：“By addressing these annotation errors, we improve genomic data reliability and facilitate a deeper understanding of non-model organisms.” |
| Annotation affects orthology (idea) | 思路 | 基因结构注释策略的选择会影响下游直系同源推断；在得出跨物种结论前应先比对注释方案。 | [Bioinformatics 2025](https://doi.org/10.1093/bioinformatics/btaf365) | Silvia Prieto-Baños (SIB Swiss Institute of Bioinformatics) +1 | 较新 · 26 次 | 作者摘要原句：“We observe significant discrepancies between sources, namely in the proportion of orthologous genes per genome, the completeness of Hierarchical Orthologous Groups, and the accuracy and recall of the predicted orthologs on a standard orthology benchmark.” |
| GeneWhisperer | 思路 | 配备专用任务工具、辅助人工基因注释的大语言模型助手（预印本）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2025](https://doi.org/10.1101/2025.03.30.646211) | Xiaomei Li (Commonwealth Scientific and Industrial Research Organisation) | 较新 · 5 次 | 论文摘要：“In response to these challenges, we present GeneWhisperer, an innovative assistant system designed to facilitate the manual gene functional annotation process.” |
| Human-AI collaborative annotation framework | 思路 | 在 AI 工具与人工校对员之间划分基因组注释任务的概念框架。 | [Briefings in Bioinformatics 2025](https://doi.org/10.1093/bib/bbaf377) | Xiaomei Li (Commonwealth Scientific and Industrial Research Organisation) +1 | 较新 · 8 次 | 作者摘要原句：“These combined outcomes from automated tools and manual curation highlight the importance of integrating human expertise with artificial intelligence (AI) capabilities to improve both the accuracy and efficiency of genome annotation.” |
| [Family-window check using function results (idea)](https://github.com/Xuzhen-Li/gene-function-annotation) | 思路 | 场景 S7 可读取 gene-function-annotation 产出的 NLR/TF 基因家族窗口列表，并回头复核这些窗口内的基因模型；家族分类器本身仍保留在功能注释目录中。 | 无文章 | — | 无论文 | 仓库简介：“Assigns functional labels like GO, KEGG, and domains to protein sequences after structure annotation.”；GitHub 最后提交 2026-11 |
| Track annotation edit distance (AED) per model | 思路 | 把每个模型与证据的一致程度（AED，由 Eilbeck 等 2009 年提出，MAKER2 会输出）作为发布中的一列保存，方便校对人员先看证据弱的模型。 | [BMC Bioinformatics 2009](https://doi.org/10.1186/1471-2105-10-67) | Mark D. Yandell (University of Utah) | 成熟 · 171 次 | 无摘要或仓库说明可引；见原文 |
| [Harmonise models across haplotypes before pangenome PAV](https://github.com/Xuzhen-Li/vitis-pangenome) | 思路 | 将蛋白序列交由 vitis-pangenome 分析前，先利用共线性（SynGAP 方式）让两套单倍型互相对照打磨，确保基因 PAV 反映真实生物学差异而非注释噪声。 | [Genome biology 2024](https://doi.org/10.1186/s13059-024-03359-8) | Chengjie Chen (South China Agricultural University) +1 | 较新 · 18 次 | GitHub 最后提交 2026-11 |


# 第 17 章 可视化工具

基因组结构注释的结果通常以 GFF3 坐标文件和几组汇总统计交付，但 BUSCO 完整度、外显子长度分布或注释编辑距离（AED）只能反映全局概况。数字往往掩盖局部错误。邻近基因的错误融合、单个基因被拆成多段、非翻译区边界偏移，以及尚未注释的可变剪接异构体，只有将预测模型与 RNA-seq 比对读段、同源蛋白比对及重复序列注释放到同一参考坐标轴上核对，才能及时发现。质控完成之后，可视化软件还承担论文作图与比较分析的任务，把密集的坐标记录转化为清晰的基因结构图、多轨道图、染色体分布图与共线性图。

本章对应仓库的[主页“可视化工具”一节](../README.zh.md#visualization)，将用于查看基因模型和作图的软件分为基因组浏览器与编辑器、基因结构与异构体图、轨道图与染色体图以及共线性图与点图四类，并保留各工具的原始论文、通讯实验室、权威度与评价信息及评测要点。阅读表格时需留意两项约定。角色栏标为“通用工具”的条目不专属于注释，也可直接用于转录组、表观遗传或比较基因组作图；已在前文小节（如第 7 节和第 11 节）出现过的工具会在此再次列出并注明原属小节，方便集中查阅，在全书工具总数中不重复计数。

<a id="viz-1"></a>
## 基因组浏览器与编辑器

交互式基因组浏览器是人工抽查自动注释结果的首选环境。与需要预先指定坐标区间的静态脚本不同，浏览器支持在整条染色体与单碱基、六框翻译视图之间实时缩放。把预测的 GFF3 基因模型与 RNA-seq 比对读段、剪接位点弧线、全长转录本、同源蛋白比对及转座子注释沿同一坐标轴垂直叠放，移码突变、非经典剪接供受体、末端外显子缺失以及内含子中的重复序列插入都会一目了然。这类问题靠脚本往往难以筛清。

本节五款工具均在第 11 节出现过，但在部署规模与读写方式上分工明确。单机本地核查多首选 IGV。这款桌面浏览器启动快、索引加载稳定，适合直接查看本地 BAM 比对与 GFF3 注释。当需要把少量关键位点及证据分享给合作者或审稿人查看时，传输完整的原始比对文件往往不现实，此时可借助网页组件 igv.js 嵌入站点，或用 igv-reports 将目标位点与证据轨道打包为独立的 HTML 页面。JBrowse 2 基于现代网页技术栈重构，在常规线性轨道之外原生支持结构变异与跨基因组共线性视图，便于挂载多源证据开展人工校对。若需要多人协作修改基因模型，Apollo 3 在 JBrowse 2 之上提供了支持本地或服务端部署的编辑环境；旧版服务端程序 Apollo 2（2019 年论文，doi:10.1371/journal.pcbi.1006790）仅在社区门户仍运行该版本时沿用。Artemis 及其配套的 ACT 则将浏览、手工编辑与序列比较整合在单一桌面程序中，在微生物与紧凑型真核基因组注释中仍有稳定用户群。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [IGV](https://github.com/igvteam/igv) | 备选，通用工具 | 用于查看序列比对与基因注释的桌面端基因组浏览器。（见第 11 节） | [Nature Biotechnology 2011](https://doi.org/10.1038/nbt.1754) | James T Robinson (Broad Institute) +1 | 标准 · 16992 次 | GitHub 最后提交 2026-11 |
| [igv.js / igv-reports](https://github.com/igvteam/igv-reports) | 备选，通用工具 | 可嵌入网页的 IGV 组件；igv-reports 可将指定位点及其证据轨道打包为独立的 HTML 页面。（见第 11 节） | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac830) | James T Robinson (University of California San Diego) | 标准 · 648 次 | GitHub 最后提交 2026-11 |
| [JBrowse 2](https://github.com/GMOD/jbrowse-components) | 备选，通用工具 | 支持共线性与结构变异视图的基因组浏览器，可挂载各类证据轨道供人工校对使用。（见第 11 节） | [Genome biology 2023](https://doi.org/10.1186/s13059-023-02914-z) | Ian H Holmes (University of California, Berkeley) | 标准 · 907 次 | 作者摘要原句：“These improvements are enabled by a ground-up redesign using modern web technology.”；GitHub 最后提交 2026-11 |
| [Apollo 3](https://github.com/GMOD/Apollo3) | 备选 | 基于 JBrowse 2 的多人协作基因模型编辑器（支持本地或服务端部署）。Apollo 2（2019 年论文，doi:10.1371/journal.pcbi.1006790）为旧版服务端程序，仅在社区门户仍运行该版本时沿用。（见第 11 节） | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.06.08.730970) | Ian H Holmes (University of California, Berkeley) | 较新 · 1 次 | 作者摘要原句：“Its functionality is inspired by existing manual genome annotation tools such as Apollo, Artemis, and Otter, combining features from those tools with an updated and more scalable architecture and technology stack.”；GitHub 最后提交 2026-11 |
| [Artemis / ACT](https://github.com/sanger-pathogens/Artemis) | 备选，通用工具 | 基因组浏览器、注释编辑器与序列比较工具。（见第 11 节） | [Bioinformatics 2011](https://doi.org/10.1093/bioinformatics/btr703) | Tim J. Carver (Wellcome Sanger Institute) | 标准 · 1410 次 | 论文摘要：“We present Artemis as a tool for integrated visualization and computational analysis of different types of HTS datasets in the context of a reference genome and its corresponding annotation.”；GitHub 最后提交 2025-12 |

人工校对必须把证据与编辑区隔开。如下方 Apollo 基因组编辑器界面所示，工作区划分为导航区、编辑区、证据区与信息面板四个部分。导航区控制染色体切换与区间缩放，证据区按统一坐标叠放转录组比对、从头预测与同源注释等只读轨道，校对人员在编辑区中修正外显子边界、剪接位点与编码框，信息面板则集中展示位点属性和注释记录。这种分区安排让每次手工改动都有迹可循，避免直接污染原始计算结果。

![Apollo genome editor](../figures/external/GSA_12_S03_apollo_genome_editor_pcbi2019_fig1.jpg)

*图：Apollo 基因组编辑器：导航区、编辑区、证据区以及信息面板。引自 Dunn et al. 2019，《PLoS Computational Biology》，图 1，[doi:10.1371/journal.pcbi.1006790](https://doi.org/10.1371/journal.pcbi.1006790)，CC BY 4.0，未作修改。*

<a id="viz-2"></a>
## 基因结构与异构体图

基因组浏览器虽然便于交互探索，但直接截屏用于论文时往往暴露出控件冗余、字号偏小以及多基因难以并排对齐的问题。正式成图仍需专用工具。绘制基因家族的外显子-内含子排布、蛋白功能域对应关系，或并列比较同一位点的多个剪接异构体时，专用绘图软件会直接解析 GFF、BED 或 BAM 文件中的坐标与覆盖信息，省去无关界面元素，输出比例精确的矢量图。

本节六款软件覆盖了在线界面、桌面工具集与代码绘图三类工作流。在基因家族研究中，网页服务 GSDS 2.0 与 IBS 2.0 分别用于根据 GFF/BED 绘制外显子-内含子结构图和示意基因及蛋白结构域，两者均带内置可视化编辑器，无需编写代码；面向植物研究的桌面工具集 TBtools-II（见第 11 节）将 GFF 查看、序列提取与基因结构出图整合在同一程序中，便于快速抽查少量位点。批量成图则更适合使用脚本化工具。基于 R 语言 ggplot2 生态的扩展包中，gggenes 用于为小片段或基因簇绘制基因箭头图，ggtranscript 专为转录本异构体结构设计，适合与参考注释对比异构体差异。若需直接展示测序读段对剪接位点的支持强度，命令行工具 ggsashimi 可由多样本 BAM 文件生成 sashimi 图。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [GSDS 2.0](https://gsds.gao-lab.org/) | 备选 | 根据 GFF/BED 画外显子-内含子结构图的网页服务；基因家族文章常用。 | [Bioinformatics 2014](https://doi.org/10.1093/bioinformatics/btu817) | Ge Gao (Peking University) | 标准 · 5152 次 | 论文摘要：“Here, we reported the upgraded GSDS 2.0 with a newly designed interface, supports for more types of annotation features and formats, as well as an integrated visual editor for editing the generated figure.” |
| [IBS 2.0](https://ibs.renlab.org/) | 备选，通用工具 | 绘制基因结构和蛋白结构域示意图。 | [Nucleic Acids Research 2022](https://doi.org/10.1093/nar/gkac373) | Jian Min Ren (Sun Yat-sen University) | 成熟 · 279 次 | 论文摘要：“Here, we present a professional tool called IBS 2.0 for illustrating the organization of both protein and nucleotide sequences.” |
| [gggenes](https://github.com/wilkox/gggenes) | 备选 | ggplot2 扩展，为小片段或基因簇画基因箭头图（无论文）。 | 无文章 | — | 无论文 | 仓库简介：“➡️️➡️️⬅️️➡️️ Draw gene arrow maps in ggplot2”；GitHub 最后提交 2026-07 |
| [ggtranscript](https://github.com/dzhang32/ggtranscript) | 备选 | ggplot2 扩展，画转录本异构体结构；适合与参考注释对比异构体。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac409) | David Zhang (Aligning Science Across Parkinson's) | 标准 · 911 次 | 论文摘要：“Here, we introduce ggtranscript, an R package that provides a fast and flexible method to visualize and compare transcripts.”；GitHub 最后提交 2024-08 |
| [ggsashimi](https://github.com/guigolab/ggsashimi) | 备选，通用工具 | 从 BAM 画剪接位点覆盖的 sashimi 图（命令行）。 | [PLoS Computational Biology 2018](https://doi.org/10.1371/journal.pcbi.1006360) | Alessandra Breschi (Universitat Pompeu Fabra) | 成熟 · 314 次 | 论文摘要：“We present ggsashimi, a command-line tool for the visualization of splicing events across multiple samples.”；GitHub 最后提交 2024-06 |
| [TBtools-II](https://github.com/CJ-Chen/TBtools-II) | 备选，通用工具 | 面向植物研究的桌面工具集，支持查看 GFF、提取序列与绘制基因结构图；便于快速抽查少量位点。（见第 11 节） | [Molecular Plant 2023](https://doi.org/10.1016/j.molp.2023.09.010) | Chengjie Chen (South China Agricultural University) +1 | 标准 · 4462 次 | GitHub 最后提交 2026-10 |

多样本剪接分析中，直接把所有样本的 BAM 轨道堆进浏览器很快就会让画面过于拥挤。按组汇总覆盖度能大幅压缩版面。如下方针对 12 个 ENCODE 样本、按三种细胞类型分组的对比图所示，IGV 需逐一展开各样本的覆盖曲线与剪接弧线，而 ggsashimi 在命令行中即可将同一细胞类型的读段深度与跨越剪接位点的计数汇总绘制，在保持版面紧凑的同时保留定量的剪接证据。

![ggsashimi versus IGV](../figures/external/ggsashimi2018_fig1_vs_igv.jpg)

*图：ggsashimi 与 IGV 画出的 sashimi 图，12 个 ENCODE 样本分为三种细胞类型。引自 Garrido-Martín et al. 2018，《PLoS Computational Biology》，图 1，[doi:10.1371/journal.pcbi.1006360](https://doi.org/10.1371/journal.pcbi.1006360)，CC BY 4.0，未作修改。*

真核生物的单个基因位点常通过可变剪接以不同方式连接外显子，生成多种转录本异构体和蛋白产物。对齐的外显子视图便于核对异构体差异。下方先展示了用 ggtranscript 绘制的转录本异构体结构，随后给出可变剪接产生不同异构体与蛋白的原理示意。将多个转录本沿外显子、编码区与内含子坐标上下排布后，外显子跳跃、可变剪接位点偏移及内含子滞留等变化会清晰显现，有助于判断新预测转录本相对参考注释的增删情况。

![ggtranscript isoform plot](../figures/external/GSA_17_S04_ggtranscript_isoform_visualization_bioinf2022_fig1.jpg)

*图：用 ggtranscript 绘制的转录本异构体结构。引自 Gustavsson et al. 2022，《Bioinformatics》，图 1，[doi:10.1093/bioinformatics/btac409](https://doi.org/10.1093/bioinformatics/btac409)，CC BY 4.0，未作修改。*

![Alternative splicing isoforms](../figures/external/SCH_GSA_04_alternative_splicing_isoforms.png)

*图：可变剪接以不同方式连接外显子，使同一个基因产生不同的异构体和蛋白。图片：[Alternative splicing.png](https://commons.wikimedia.org/wiki/File:Alternative_splicing.png)，Conidiobolus，CC0，来自 Wikimedia Commons。*

<a id="viz-3"></a>
## 轨道图与染色体图

视野从单个基因扩大到数百千碱基区段或整套染色体后，人工截屏很难维持不同图件之间坐标尺、色阶与字号的统一。这类图件必须依靠脚本生成。程序化轨道和染色体绘图包直接读取 GFF3、BED、bigWig 以及 Hi-C 互作矩阵等标准文件，由配置文件或代码控制渲染细节；当基因组组装或注释迭代更新时，重新运行原有脚本即可同步刷新全部图件，避免手工返工引入误差。

表中五款通用工具覆盖了局部轨道与全染色体两类尺度。在区域区间叠加多组学证据时，pyGenomeTracks 通过文本配置文件在命令行生成浏览器风格的静态轨道图，适合在自动化流程中同步展示基因、覆盖度与 Hi-C 信号；同属 R 生态的 Gviz 依托 Bioconductor 对象绘制区域基因模型与数据轨道，而 plotgardener 采用基于物理页面坐标的排版方式，可在同一画布上精确排布多个基因组面板，省去大量后期矢量修图工作。全染色体总览常见线性与环形两类布局。karyoploteR 沿整条线性染色体绘制基因密度等连续分布，Circos 则在紧凑圆环内整合多圈密度轨道、跨染色体连线与共线性关系。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [pyGenomeTracks](https://github.com/deeptools/pyGenomeTracks) | 备选，通用工具 | 脚本化、可复现的浏览器式轨道图（基因、覆盖度、Hi-C）。 | [Bioinformatics 2020](https://doi.org/10.1093/bioinformatics/btaa692) | Fidel Ramírez (Max Planck Institute of Immunobiology and Epigenetics) | 标准 · 575 次 | GitHub 最后提交 2026-11 |
| [Gviz](https://bioconductor.org/packages/Gviz/) | 备选，通用工具 | R/Bioconductor 区域轨道图，展示基因模型与数据。 | [Methods in molecular biology 2016](https://doi.org/10.1007/978-1-4939-3578-9_16) | Florian Hahne (Novartis (Switzerland)) | 标准 · 988 次 | 无摘要或仓库说明可引；见原文 |
| [karyoploteR](https://bioconductor.org/packages/karyoploteR/) | 备选，通用工具 | R/Bioconductor 包，沿整条染色体作图，如基因密度。 | [Bioinformatics 2017](https://doi.org/10.1093/bioinformatics/btx346) | Bernat Gel (Institut d'Investigació en Ciències de la Salut Germans Trias i Pujol) | 标准 · 845 次 | 无摘要或仓库说明可引；见原文 |
| [plotgardener](https://github.com/PhanstielLab/plotgardener) | 备选，通用工具 | R 包，精确排版多面板基因组图。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac057) | Douglas H. Phanstiel (University of North Carolina at Chapel Hill) | 成熟 · 170 次 | 论文摘要：“We present plotgardener, a coordinate-based genomic data visualization package that offers a new paradigm for multi-plot figure generation in R.”；GitHub 最后提交 2026-07 |
| Circos | 备选，通用工具 | 环形基因组图，展示密度、连线与共线性。 | [Genome Research 2009](https://doi.org/10.1101/gr.092759.109) | Martin I. Krzywinski (Canada's Michael Smith Genome Sciences Centre) | 标准 · 12544 次 | 无摘要或仓库说明可引；见原文 |

染色体尺度作图的几何布局会直接影响读者对数值分布的判断。线性核型在读取定量梯度时更准确。使用 karyoploteR 这类线性布局时，各条染色体保持统一的标尺比例，基因密度与转座子密度的空间消长可以直接目测对比；使用 Circos 环形布局时，靠内圈的轨道周长逐级压缩，一旦染色体条数较多或连线过密，画面就容易拥挤。撰写常规注释质控报告时，特征密度核查宜优先采用线性染色体图或脚本化区域轨道图，环形图则留给需要强调跨染色体连线或全基因组复制区块的宏观总览。

<a id="viz-4"></a>
## 共线性图与点图

仅凭单一基因组的内部统计，很难把真实的谱系特异基因与技术性漏注区分开。跨物种共线性提供了客观的演化参照。借助全基因组比对点图，研究者在基因注释启动之前即可排查染色体倒位、易位、装配拼接错误及全基因组复制倍性；完成结构注释之后，基于同源基因排列顺序绘制的宏共线性与微共线性图又能检验保守区段内的基因次序，帮助识别注释遗漏、基因断裂合并或坐标迁移异常。

本节三款工具分别从序列比对、基因共线性与直系同源约束三个层面切入。D-GENIES 直接处理全基因组比对结果并输出交互式点图，便于快速检查染色体级对应关系与大片段结构重排。JCVI (MCscan) 在 Python 环境下利用已注释基因集的坐标与序列开展物种间共线性分析，既能生成点图和跨物种宏共线性核型带，也能放大到局部区段绘制基因级微共线性图。已在第 7 节介绍的 GENESPACE 进一步把保守基因顺序与直系同源分析结合起来，跨多个基因组推算每个基因预期的物理位置，从而在共线性背景下准确定位缺失或新增基因。三者常按由粗到细的顺序配合使用。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [JCVI (MCscan)](https://github.com/tanghaibao/jcvi) | 备选，通用工具 | Python 工具包，做注释基因组间共线性、宏/微共线性图和点图。 | [iMeta 2024](https://doi.org/10.1002/imt2.211) | Haibao Tang (Fujian Agriculture and Forestry University) +1 | 标准 · 576 次 | GitHub 最后提交 2026-11 |
| [D-GENIES](https://github.com/genotoul-bioinfo/dgenies) | 备选，通用工具 | 全基因组比对的交互式点图。 | [PeerJ 2018](https://doi.org/10.7717/peerj.4958) | Christophe Klopp (Institut National de Recherche pour l'Agriculture, l'Alimentation et l'Environnement) | 标准 · 892 次 | GitHub 最后提交 2026-09 |
| [GENESPACE](https://github.com/jtlovell/GENESPACE) | 备选 | 基于共线性约束做跨基因组直系同源分析，并在共线性背景下定位缺失或新增基因。（见第 7 节） | [eLife 2022](https://doi.org/10.7554/eLife.78526) | John T. Lovell (Lawrence Berkeley National Laboratory) | 成熟 · 439 次 | 论文摘要：“Here, we present GENESPACE, which addresses these challenges by integrating conserved gene order and orthology to define the expected physical position of all genes across multiple genomes.”；GitHub 最后提交 2025-01 |

除独立的共线性绘图包外，现代基因组浏览器也在打通宏观总览与局部轨道之间的壁垒。视图联动能显著缩短异常排查路径。如下方 JBrowse 2 中葡萄与桃的全基因组比对所示，研究者可以先在全基因组点图中锁定同源对角线与重排断点，再直接放大进入联动的同线性视图，逐段检视局部基因块和序列对应关系。将交互式点图探索与脚本化共线性成图衔接起来，即可覆盖从注释质控到论文出图的完整流程。

![JBrowse 2 grape versus peach dot plot](../figures/external/jbrowse2_fig3_grape_peach_dotplot.jpg)

*图：JBrowse 2 中葡萄与桃全基因组比对的点图，以及放大的同线性视图。引自 Diesh et al. 2023，《Genome Biology》，图 3，[doi:10.1186/s13059-023-02914-z](https://doi.org/10.1186/s13059-023-02914-z)，CC BY 4.0，未作修改。*


# 第 18 章 怎么选工具

结构注释的工具繁多，流程选型不能凭使用习惯拍板。本仓库的原则很直接。仓库按手头掌握的数据条件，为每个基因组选定一条主路线，具体划分见主页“默认路线”和“分支”以及 `docs/SCENARIOS.md`。根据手头拥有的是 RNA-seq 与蛋白、单一蛋白证据、同种或同品种可信人工注释，还是深度长读长 RNA，项目会落入不同的主分支；GPU 从头预测对照、经典多证据组合以及第二套单倍型处理，则只在主草案旁边并行运行，用来交叉检验或补充主结果。下表对照整理了这些路线选择，并补上每个首选工具背后的发表证据与主要检查项。

| 数据情况 | 路线 | 首选工具 | 理由（出处） | 主要检查 |
|---|---|---|---|---|
| 有 RNA-seq 和蛋白，无近缘可信注释 | S1（默认） | HISAT2 或 STAR、StringTie、BRAKER3/4 | BRAKER3 在 11 个基因组上优于 BRAKER1、BRAKER2、MAKER2、Funannotate 和 FINDER（[doi:10.1101/gr.278090.123](https://doi.org/10.1101/gr.278090.123)） | TSEBRA 后检查单外显子与多外显子基因比例（主页“通用注意事项”） |
| 有同种或同品种的可信人工注释 | S11 先做转移 | Liftoff、LiftOn | Liftoff 在同种或近缘物种组装间映射基因（[doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016)）；LiftOn 加入蛋白比对，可到更远物种（[doi:10.1101/gr.279620.124](https://doi.org/10.1101/gr.279620.124)） | 只做转移的 S11-lite 不能叫 L1 发布（主页“所需数据”） |
| 只有蛋白 | S2 | GALBA、GeMoMa、miniprot | GALBA 把 miniprot 和 AUGUSTUS 结合；作者称在大型脊椎动物基因组上最强，并给出一个陆生植物用例（[doi:10.1186/s12859-023-05449-z](https://doi.org/10.1186/s12859-023-05449-z)） | 不要凭蛋白证据声称 UTR 完整（主页“所需数据”） |
| 深度长读长 RNA（Iso-Seq 或 ONT） | S3 | minimap2、IsoQuant、SQANTI3 | IsoQuant 作者称在有参考模式下 ONT 新转录本假阳性率降低五倍（[doi:10.1038/s41587-022-01565-y](https://doi.org/10.1038/s41587-022-01565-y)）；LRGASP 发现读长更长、更准比加深测序更能提高转录本准确度（[doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)） | 做 SQANTI 式过滤（[doi:10.1038/s41592-024-02229-2](https://doi.org/10.1038/s41592-024-02229-2)） |
| 有 GPU，想做从头预测对比 | S13 | Helixer、Tiberius、ANNEVO | Helixer 有植物预训练模型，不需要 RNA-seq（[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)）；Tiberius 在哺乳动物上训练（[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)） | 与证据草稿并列，不要悄悄替换 S1（主页“所需数据”） |
| 经典多证据组合 | S14 | PASA、AUGUSTUS 或 GeneMark、EVidenceModeler | EVM 加权共识在水稻和人类上接近人工校对（[doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7)） | 写明 EVM 权重；并非每个基因组都要跑 EVM（主页“所需数据”） |
| 第二套单倍型 | S4 | Liftoff、SynGAP | SynGAP 用共线性修正基因结构（[doi:10.1186/s13059-024-03359-8](https://doi.org/10.1186/s13059-024-03359-8)） | 不要只为降低 BUSCO 重复率去掉单倍型（主页“通用注意事项”） |

![Which branch to run](../docs/figures/guide/structure_branch_decision_v2.png)

*图：按手头数据选主分支，并列出每条分支的首选工具和主要检查项（与第 18 章表格及 README 分支路线一致）。S13、S14、S4 和叠加项只在主草案旁边并行运行。示意图，为本仓库绘制；可编辑 SVG：[`structure_branch_decision_v2.svg`](../docs/figures/guide/structure_branch_decision_v2.svg)。*

## 权威度怎么看

各表中的权威度按论文被引次数与发表年份分为四档：被引 500 及以上的归为标准，100 至 499 的归为成熟，不足 100 且 2023 年及以后发表的归为新近，不足 100 且更早发表的归为小众。这一指标只衡量论文被引的广度。它不代表工具在你的基因组上更准。比对器、浏览器这类通用工具会从所有领域获得引用，单看被引数无法反映某一软件在具体注释任务上的精度。

准备替换默认工具之前，不能单凭权威度分级做决定。稳妥的做法分两步。先读各步骤章末尾的评测说明，了解现有工具的评测背景，再在自己的数据上做对照比较。这也是主页“所需数据”提出的要求：未经测试的改动不改变默认路线。

![Publication year against citations](../docs/figures/guide/structure_catalog_year_citations_v2.png)

*图：184 条有论文的目录条目的发表年份与 OpenAlex 被引数；菱形为本仓库默认工具。被引数只说明论文被引用得多不多，不说明工具在你的基因组上准不准。数据：`catalog/SOFTWARE_AUTHORITY.tsv`；脚本 `docs/figures/guide/src/make_catalog_charts.py`。*

## 加新工具前要问的问题

引入新工具前，先明确它在流程中的位置：它替换还是新增哪个阶段，主页是否已为该阶段指定工具？边界清楚后，再核查证据来源。候选工具究竟经过了独立评测，还是只有作者自述？在基因结构注释的常见环节上，学界已有明确的独立评测可供参照：从头预测看 G3PO（[doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)），植物上 BRAKER 与 MAKER 的比较有专门评估（[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)），转录本环节则可对照 RGASP 和 LRGASP。

物种适用性与维护状态同样要逐一核实。许多工具发表时只在特定类群上做过验证，纳入植物注释流程前，必须确认它是否在植物上测试过。例如 Tiberius 是为哺乳动物训练的（[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)），未经植物测试就贸然采用容易偏离预期。最后还要看代码是否还在维护。查看表中的 GitHub 最后提交日期，可以快速判断项目是否仍在更新。


# 第 19 章 常见问题与质控

基因组结构注释的错误往往非常隐蔽。它们很少中断流程运行，却会在下游比较分析和直系同源推断中持续放大。本章依次梳理本仓库界定的边界与易错点、文献报道的典型注释缺陷，以及交付前应当逐项核查的质控清单。

## 19.1 仓库已列出的问题

动手注释之前，须先划清流程边界。本节汇总的问题均来自主页“基因组之外还需要的数据”一节与 `docs/EVALUATION.md`。就重复序列屏蔽而言，TE 库构建属于 TE-Lib 的任务，本仓库只用可信库执行 soft-mask。到了下游功能环节，功能标签（GO、KEGG、结构域、名称、NLR 和转录因子分类）均归属 gene-function-annotation。阅读蛋白分析工具的文档时，也要留心术语歧义：其中提到的 structure 通常指蛋白质三维结构，与这里讨论的基因模型概念不同。

区分字段定义与参考集门槛，能从源头减少误判。在结果分级与状态记录中，`grade=` 和 `status=` 是两个独立字段，不能混用。任何临时版本都不能视作 L1。选取近缘参考时，适用对象限定在同种、同品种或几乎相同的单倍型，并且须配有可信赖的人工 GFF。同科里随便选用的其他 GFF 不符合这一前提，不宜直接充当近缘参考。

判读质控指标时，切忌脱离背景机械删改。运行 BUSCO 评估前，保守谱系必须与目标物种的分类类群相匹配，并如实记录所用数据库版本为 odb10 还是 odb12，具体谱系信息见 `docs/LINEAGES.md`。compleasm 能提供有价值的对照，但不能自动替代 BUSCO。如果 BUSCO 报告的重复率偏高，背后原因很可能是组装保留了真实单倍型（S9），切忌仅为了压低重复率就去掉单倍型。运行 TSEBRA 后若发现基因数骤降，应当先完成 A5d 阶段的单外显子与多外显子比例检查，确认结构分布正常后再接受合并结果。

![Read-through chimeric RNA](../figures/external/SCH_GSA_06_readthrough_chimeric_rna.png)

*图：RNA 聚合酶越过一个基因的末端继续转录到下一个基因，形成嵌合的通读转录本。图片：[Read-through chimeric RNA formation.svg](https://commons.wikimedia.org/wiki/File:Read-through_chimeric_RNA_formation.svg)，KaterynaVa，CC0，来自 Wikimedia Commons。*

## 19.2 文献中的问题

除流程自身的操作边界外，方法学文献还总结了基因注释中多类常见难题。嵌合基因在植物注释中十分常见。当相邻基因被错误合并为单一模型后，这类缺陷往往会随着后续工作沿用旧版注释而长期留存，而引入 Helixer 等机器学习预测工具则有助于发现这类错误（[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)）。在证据层面，仅靠 RNA 比对得到的转录本远远不够，注释工作仍须把证据预测与从头预测结合起来（[doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)）。异构体注释的门槛同样很高：即便外显子本身找得很准，重建完整的转录本异构体依旧困难（[doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)）。借助长读长数据发现转录本时，读长和准确度往往比测序深度更重要（[doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)）。

![Common gene structure annotation errors versus true reference models](../figures/external/GSA_19_S04_common_gene_structure_errors_vs_reference.png)

*图：基因结构注释中四类常见结构错误与正确参考模型对比，包括相邻基因错误融合（merged）、长内含子或组装断点导致的基因拆分（split）、短外显子或重复区覆盖导致的缺失外显子，以及 UTR 缺失或过度延伸。示意图，为本仓库绘制。*

非编码区域注释和上游组装冗余同样容易引入系统误差。小 RNA 注释就是典型例子。许多植物基因组中的 miRNA 注释结果存疑，根源常在于把 siRNA 当成了 miRNA，因此新标准要求提供重复实验和小 RNA 测序证据（[doi:10.1105/tpc.17.00851](https://doi.org/10.1105/tpc.17.00851)）。上游组装遗留的冗余问题也会直接波及注释结果：杂合区域在拼接时可能被组装两次，由此形成的重复单倍型片段既会破坏序列连续性，也会干扰注释（[doi:10.1093/bioinformatics/btaa025](https://doi.org/10.1093/bioinformatics/btaa025)）。这类问题应当在组装质控阶段解决，切忌留到注释完成后靠删减基因来补救。

注释偏差不会止步于注释文件本身。已有研究表明，采用不同注释来源，得到的直系同源分析结果会出现明显差异（[doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)）。为了确保比较分析的可重复性，研究者必须在论文的 METHODS 部分写明所采纳注释的来源与版本。下方两幅插图分别展示了 RefSeq 参考注释中嵌合错误的类群分布，以及 OMArk 在模拟缺陷蛋白组上对照 BUSCO 的评估表现。

![Chimeric mis-annotation distribution](../figures/external/chimeric2025_fig1_distribution.png)

*图：RefSeq 参考注释中嵌合错误注释基因的分布，按无脊椎动物、植物和脊椎动物分组。引自 Bachler et al. 2025，《BMC Genomics》，图 1，[doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)，CC BY 4.0，未作修改。*

![OMArk on simulated proteomes](../figures/external/omark2024_fig3_simulated_proteomes.jpg)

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

完成上述核查后，放行仍须对照统一标准。各项指标对应的验收等级和门槛见 [`docs/EVALUATION.md`](../docs/EVALUATION.md) 和 [`docs/EVALUATION_CHECKLIST.md`](../docs/EVALUATION_CHECKLIST.md)。


# 第 20 章 实例：葡萄基因组走 S1 路线

本章依照 [`examples/plant_sim/01_vitis_s1_s7/plan.md`](../examples/plant_sim/01_vitis_s1_s7/plan.md) 中的教学计划，完整演练一条葡萄基因组的注释流程，该计划由 `pipeline/flow_tool/flow.py` 生成。输入基因组（Vitis_vinifera_sim）为模拟数据，不代表真实测序数字。本章重在呈现各环节的决策顺序。

## 20.1 路线选择

进入注释前，先厘清本项目的数据条件。模拟项目具备 RNA 与蛋白证据，缺乏近缘人工注释，也没有深度 Iso-Seq 数据。分析策略上，本例不做 GPU 对比，也不用 EVM 组合，研究重点放在串联抗病基因窗口。

依据上述条件，流程工具将 S1 选为主草稿路线，并附加 S7 叠加层处理串联和抗病窗口，同时将目标等级设为 L1。这一配置与第 18 章一致。当缺少近缘参考注释时，结合 RNA 与蛋白证据运行 BRAKER 便是默认方案（[doi:10.1101/gr.278090.123](https://doi.org/10.1101/gr.278090.123)）。

![Grapevine](../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 20.2 各阶段

整套计划按 1 至 14 的序号依次推进，覆盖组装接收与质控、重复序列软屏蔽、RNA 比对、S1 主草稿预测、质量筛查、S7 重点窗口校对以及发布与功能交接。每一步都明确规定了必须留存的元数据与判断依据。各阶段的配置详情见下表。

| 序号 | 阶段 | 工具 | 要记录什么 | 为什么 |
|---|---|---|---|---|
| 1 | Asm0 组装或接收现成 FASTA | hifiasm 或给定基因组 | 来源、版本、倍性、稳定的序列名 | 后续步骤依赖稳定的序列名 |
| 2 | Asm1 组装质控 | BUSCO 基因组模式、seqkit | 谱系名（viridiplantae_odb12）、ASSEMBLY_OK | 谱系须与类群匹配（`docs/LINEAGES.md`） |
| 3 | A0 soft-mask | RepeatMasker -xsmall 加可信库 | 库版本和 sha256 | 只做 soft-mask；屏蔽比例不是基因组 TE%（第 1.4 节） |
| 4 | A1b RNA 比对 | HISAT2 或 STAR；长读长用 minimap2 | 链特异 BAM | 作为 BRAKER 和 StringTie 的证据 |
| 5 | S1 草稿 | BRAKER4/3，StringTie 加 TransDecoder 作对照轨道 | DRAFT_GFF 和对照轨道 | 对照不是给 EVM 的第二套基因 |
| 6 | 跳过 A4 合并 | 无 | MERGED_GFF 设为 DRAFT_GFF | 只有一套主草稿时不需要 EVM 或 TSEBRA |
| 7 | A5 计数 | AGAT | 基因、mRNA、CDS 数 | 与近缘物种比较 |
| 8 | A3 提取蛋白 | gffread 或 AGAT | 每个基因一条代表蛋白及异构体规则 | 用于质控和功能仓库 |
| 9 | 质控 | BUSCO 蛋白模式、PSAURON；L2 时加 OMArk | C/D/F/M 与谱系；PSAURON 表 | 完整度和可疑蛋白筛查（[doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189)） |
| 10 至 12 | S7 叠加层 | families.tsv、`pipeline/02_priority_loci.py --families`、GSAman | 优先级表；人工校对窗口 | 串联 NLR 和 QTL 窗口需要人工校对（[doi:10.1016/j.xinn.2026.101471](https://doi.org/10.1016/j.xinn.2026.101471)） |
| 13 | 发布 | gffread 校验、发布目录、METHODS | 发布标签和质控快照 | 门槛见 `docs/EVALUATION.md` |
| 14 | A6 交接 | gene-function-annotation，F1 框架 | RELEASE_TAG 和蛋白 | 功能标签在姊妹仓库中添加 |

整套步骤分为自动预测与人工校对两段。前 9 步围绕单主草稿展开，在完成软屏蔽与 RNA 比对后，流程由 BRAKER4/3 生成 DRAFT_GFF，并并行输出 StringTie 与 TransDecoder 转录本轨道，供研究者核对转录本的结构类别、外显子数与长度分布（见下图）。只有一套主草稿时，流程直接跳过 A4 合并，随即执行基因计数、代表蛋白提取以及完整度与可疑蛋白筛查。第 10 至 12 步转入 S7 叠加层，依托 families.tsv、`pipeline/02_priority_loci.py --families` 与 GSAman 定位串联 NLR 和 QTL 窗口并开展人工校对。经 gffread 校验并满足 `docs/EVALUATION.md` 规定的发布门槛后，最终蛋白集按 F1 框架移交姊妹仓库 gene-function-annotation，在下游补充功能标签。

![FLAIR transcript categories](../figures/external/flair2019_fig6_transcript_structural_categories.jpg)

*图：FLAIR 从 Nanopore 数据识别的转录本的结构类别、外显子数和长度，并与 Illumina 数据的 StringTie 结果比较。引自 Soneson et al. 2019，《Nature Communications》，图 6，[doi:10.1038/s41467-019-11272-z](https://doi.org/10.1038/s41467-019-11272-z)，CC BY 4.0，未作修改。*

## 20.3 要点

注释路线始终由数据条件决定。每引入一层专项处理，都应把对应叠加层显式写在主路线旁边，保持整条分析路径清晰可溯。以本例中的 StringTie 为例，对照轨道只承担检查与比对职责，不能悄悄并入主草稿。在人力投入上，人工校对只需覆盖对项目重要的窗口；其余区域可以保持草稿状态，但必须在 METHODS 中如实写明范围。

以上演练基于模拟数据。若想了解完整测序项目的运行细节，可参阅 T2T 葡萄基因组的真实案例 [`docs/cases/vitis-t2t-s1-s5.md`](../docs/cases/vitis-t2t-s1-s5.md)。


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

![Eukaryotic gene structure](../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*
