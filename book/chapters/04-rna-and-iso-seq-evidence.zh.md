# 第 4 章 RNA 与 Iso-Seq 证据

在真核生物基因注释流程的 A1b 阶段，短读长与长读长 RNA 比对、转录本组装及 ORF 预测共同提供基因模型的直接实验依据。仅凭基因组序列统计特征做从头预测，往往难以定位真实的外显子边界、非翻译区（UTR）和可变剪接异构体，而转录组测序直接记录细胞内的转录与加工产物，能够逐一标定这些结构。本章整理自仓库[主页第 3 节](../../README.zh.md#section-3)，收纳了该节的方法说明、包含原始论文、实验室、权威度与评价信息的完整工具表以及跨平台评测要点。文中链接均指回仓库。

基因结构注释的复杂性源于真核转录本的剪接加工过程。DNA 转录生成前体 mRNA 后，剪接体依据内含子上的 5' 剪接位点、分支位点与 3' 剪接位点切除内含子，并将外显子连接为成熟 mRNA，最终进入翻译环节生成蛋白。除识别绝大多数内含子的主流 U2 剪接体外，细胞内还存在识别特定位点的次要 U12 剪接体。非经典剪接位点更容易遗漏。当同一基因座的外显子按不同方式组合连接时，一个基因便能产生多种异构体与蛋白产物，因此单靠静态基因组序列远不足以还原真实的转录本结构。

![Splicing from DNA to protein](../../figures/external/SCH_GSA_05_alternative_splicing_dna_mrna_protein_converted.png)

*图：从 DNA 到前体 mRNA，剪接后成为成熟 mRNA，再翻译成蛋白。图片：[DNA alternative splicing.gif](https://commons.wikimedia.org/wiki/File:DNA_alternative_splicing.gif)，National Human Genome Research Institute，公有领域，来自 Wikimedia Commons。*

![Alternative splicing isoforms](../../figures/external/SCH_GSA_04_alternative_splicing_isoforms.png)

*图：可变剪接以不同方式连接外显子，使同一个基因产生不同的异构体和蛋白。图片：[Alternative splicing.png](https://commons.wikimedia.org/wiki/File:Alternative_splicing.png)，Conidiobolus，CC0，来自 Wikimedia Commons。*

![Splice sites and spliceosomes](../../figures/external/GSA_04_S11_splice_sites_major_minor_spliceosome.jpg)

*图：剪接位点序列（5' 剪接位点、分支位点、3' 剪接位点），以及主流（U2）和次要（U12）剪接体如何识别它们。图片：[Minor spliceosome.jpg](https://commons.wikimedia.org/wiki/File:Minor_spliceosome.jpg)，Sangak，公有领域，来自 Wikimedia Commons。*

开展常规注释时，输入数据应尽可能采用与目标参考基因组同一基因型的短读长 RNA-seq，既可以直接提供原始 FASTQ 文件，也可以使用已经完成比对的 `RNA_BAM` 文件。同一基因型能压低比对噪音。相比跨品系或跨群体混用的样本，同源样本的序列多态性与结构差异更少，跨剪接位点的读长更不容易出现软剪切或错配。若注释方案进入 S3 分支，则需在短读长基础上补充高深度 Iso-Seq 或其他平台的长读长转录组数据，各场景对应的测序配置详见[按场景列出的数据需求](../../README.zh.md#data-needs)。

处理短读长数据时，流程按质控修剪、剪接比对、剪接位点过滤、转录本组装与编码区预测的顺序衔接。原始读长先经 fastp 切除接头并过滤低质量碱基，随后使用 HISAT2 或 STAR 比对到参考基因组；前者以图索引见长，后者则支持超高速比对与两轮（two-pass）剪接位点发现。组装前必须先过滤剪接位点。利用 Portcullis 剔除比对中混入的假剪接位点，能减少错误内含子进入基因预测器，这一清洗步骤也用于 REAT 和 Mikado 流程。随后即可进入转录本组装环节：默认采用 StringTie (v3 line)；如果样本数量多但单个文库测序较浅，可改用支持双端和多端短读长、能在 S1 证据步骤中替代 StringTie 的 Scallop2，或采用跨多样本联合组装的 Aletsch。组装出转录本后，可调用 TransDecoder 并结合同源比对或 Pfam 支持识别候选 ORF。在排查复杂基因座的剪接支持度时，常借助 ggsashimi 或 IGV 绘制 sashimi 图，对照查看多样本的外显子覆盖与剪接连接。

![StringTie2 plant RNA-seq](../../docs/figures/catalog/03_stringtie2_plant_rnaseq.jpg)

*StringTie2 在植物 RNA-seq 数据上的转录本组装效果（图 2）。 Kovaka 等 2019，《Genome Biology》图 2，doi:10.1186/s13059-019-1910-1，PMC6912988，CC BY。*

![ggsashimi versus IGV](../../figures/external/ggsashimi2018_fig1_vs_igv.jpg)

*图：ggsashimi 与 IGV 画出的 sashimi 图，12 个 ENCODE 样本分为三种细胞类型。引自 Garrido-Martín et al. 2018，《PLoS Computational Biology》，图 1，[doi:10.1371/journal.pcbi.1006360](https://doi.org/10.1371/journal.pcbi.1006360)，CC BY 4.0，未作修改。*

当参考基因组存在局部组装缺口，或者项目需要不依赖基因组的转录本组装结果作为补充时，应启用按顺序衔接的 Trinity、PASA 与 TransDecoder 路线。先由 Trinity 直接基于 RNA-seq 数据完成从头或基因组引导的转录本组装，再交由分支 S14 对应的 PASA 将转录本比对回基因组并归并成基因结构，同时利用这些证据更新基因模型的 UTR 边界与可变剪接异构体，最后再用 TransDecoder 在转录本上识别 ORF。该路线只在确有需要时启用。

单分子长读长能直接跨越完整转录本，大幅减少外显子组合拼接带来的歧义，早期高粱全长转录组研究（Sorghum Iso-Seq transcriptome survey）及其开发的 TAPIS 流程便已演示了这类数据在修正基因模型与检出遗漏异构体上的作用。若测序数据来自 PacBio 平台，需先运行官方流程 IsoSeq (PacBio) 完成 refine、cluster 与 collapse 等步骤。该预处理只用于 PacBio 读长。跨多个 PacBio Iso-Seq 样本联合识别已知与新异构体时，也可用 Isocall 替代 isoseq cluster/collapse。将长 RNA 读长比对到基因组时，minimap2、uLTRA 与 deSALT 互为可替代方案：默认使用 minimap2 的 `-ax splice` 剪接模式；当目标基因组已有注释时，uLTRA 借助注释引导能把小外显子比对得更准，调用时须注意与第 2 节的重复序列标注工具 ULTRA 区分；面对错误率较高的长 RNA 读长，则可选用基于 de Bruijn 图索引的 deSALT。

长读长转录本构建工具选一个即可。在完成前期处理与比对后，S3 分支及常规分析默认使用基于内含子图的 IsoQuant，它在有参考注释和无参考注释两种条件下都能准确重构并定量转录本。如果数据来自 ONT 纳米孔平台，FLAIR 能结合参考基因组完成校正、归并与定量，匹配度更好；若读长属于 PacBio Iso-Seq 或 R2C2 这类高准确度全长数据，则适合选用 Mandalorion 提取高可信度转录本。其余工具按分析场景作为备选：Bambu 提供结合上下文信息的 R/Bioconductor 流程；ESPRESSO 综合比对至同一基因的全部长读长及单条读长的错误特征，提高剪接位点与异构体发现精度；TAMA 侧重归并冗余长读长模型并提供 Iso-Seq 注释辅助；FLIC (Full-length isoform constructor) 结合生物学重复一致性与 TSS/polyA 峰信号，在缺乏参考注释时也能构建全长异构体；TAGET 则整合基于 CNN 的剪接位点校正、异构体分类与表达定量。

![IsoQuant real reads](../../docs/figures/catalog/07_isoquant_real_reads.jpg)

*IsoQuant 在真实长读长 RNA 数据上的表现（图 2）。原图尺寸较扁（719×189）。 Prjibelski 等 2023，《Nature Biotechnology》图 2，doi:10.1038/s41587-022-01565-y，PMC10344776，CC BY。*

![FLAIR transcript categories](../../figures/external/flair2019_fig6_transcript_structural_categories.jpg)

*图：FLAIR 从 Nanopore 数据识别的转录本的结构类别、外显子数和长度，并与 Illumina 数据的 StringTie 结果比较。引自 Soneson et al. 2019，《Nature Communications》，图 6，[doi:10.1038/s41467-019-11272-z](https://doi.org/10.1038/s41467-019-11272-z)，CC BY 4.0，未作修改。*

长读长转录本虽然保留了全长外显子链结构，但建库与测序环节仍会引入逆转录假象和截断片段，因此在送入基因注释流程作为证据之前，必须先经过分支 S3 对应的 SQANTI3 质控。SQANTI3 对照参考注释及其他辅助证据，将候选异构体归入 FSM、ISM、NIC、NNC 及其子类别，并据此过滤低可信度模型，直接压缩证据冗余度。从长读长证据驱动注释的评测结果来看，不同结构类别的筛选比例会左右基因预测器的训练精度，而随着 PacBio 读数抽样比例变化，从头预测、基于证据和证据驱动三种注释策略的性能表现也会拉开差距。这一质控关口不能省去。

![SQANTI3 structural categories](../../figures/external/sqanti3_2024_fig1_structural_categories.png)

*图：SQANTI3 概览：流程、主要结构类别 FSM、ISM、NIC、NNC 及其子类别，以及质控用到的其他证据。引自 Pardo-Palacios et al. 2024，《Nature Methods》，图 1，[doi:10.1038/s41592-024-02229-2](https://doi.org/10.1038/s41592-024-02229-2)，CC BY 4.0，未作修改。*

![Long-read annotation SQANTI3 categories](../../figures/external/longread_annot2025_fig2_sqanti_categories.jpg)

*图：长读长数据用于证据驱动注释：SQANTI3 结构类别分布、冗余度，以及不同证据训练出的基因预测准确度。引自 Paniagua et al. 2025，《Genome Research》，图 2，[doi:10.1101/gr.279864.124](https://doi.org/10.1101/gr.279864.124)，CC BY 4.0，未作修改。*

![Annotation performance versus reads](../../figures/external/longread_annot2025_fig3_performance_vs_reads.jpg)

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
