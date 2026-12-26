# 第 13 章 GFF3 清理与发布

原始注释文件通常不能直接发布。上游基因预测器与合并流程生成的 GFF3 文件，常会残留编号冲突、父子层级断裂、坐标超出序列边界或编码区相位失准等隐患，这类缺陷会在基因组浏览器索引、序列提取或公共数据库审核时集中暴露。本章依托[主页第 12 节](../../README.zh.md#section-12)的工具目录、文献背景与评测要点，讨论基因组注释收尾阶段的 GFF3 清理、格式校验与提交流程（last-mile 06、A6）。

进入清理与发布环节时，手头需要备齐审定后的 GFF 与基因组，并对照 `docs/PLAYBOOK.md` 补齐方法记录中的 `METHODS` 与核对表字段；不同项目的前置输入差异，可查阅[按场景列出的数据需求](../../README.zh.md#data-needs)逐项核验。厘清 GFF3 的层级语义是排错的前提。一个基因位点向下关联一个或多个 mRNA 转录本，再细分为外显子、UTR 与 CDS 片段，相邻层级依靠 `ID` 与 `Parent` 属性维持拓扑连接，每段 CDS 则借助 phase 标记保证跨外显子的阅读框连续性，如下图所示。

![Gene model and GFF3 rows](../../docs/figures/guide/structure_gene_model_gff3_v2.png)

*图：基因模型是一个层级结构：一个基因，含一个或多个转录本（mRNA），外显子由 UTR 和 CDS 片段组成。下方表格把同一个模型写成 GFF3 行，用 `ID` 与 `Parent` 相连，并标出 CDS 的 phase。坐标为演示用，不是真实位点；示意图，为本仓库绘制。*

在正式导出或入库前，需要对注释文件运行系统校验，这一环节的几款工具彼此互补，覆盖规范审查、结构修复与底层解析等不同任务。GenomeTools (gt gff3validator) 依据 GFF3 规范逐行核查特征类型、坐标嵌套与属性合法性，同时支持排序与规范化整理；由 i5k Workspace@NAL 开发的 GFF3toolkit 侧重质控、常见结构缺陷修复以及多套注释的合并整理。面对大规模基因组或高频批处理需求，基于 Rust 编写的 gxfkit 能在力求输出格式兼容 AGAT 的前提下大幅提高 GFF3 与 GTF 之间的转换速度，而同为 Rust 实现的 noodles 则以底层 I/O 库的形式提供 GFF3/GTF 读写模块，便于嵌入定制化质控流水线。每次发布前都必须运行校验。

![GFF3 pre-release cleanup before and after standardization](../../figures/external/GSA_13_S03_gff3_prerelease_cleanup_before_after.png)

*图：GFF3 注释文件发布前清理前后对比。经 AGAT 等工具校验与标准化后，原始输出中缺失 Parent 关系、坐标倒置、冗余重复转录本及杂乱工具编号被规范为严格的 gene -> mRNA -> UTR/exon/CDS 层级与统一位点命名。示意图，为本仓库绘制。*

通过本地校验的 GFF3 仍无法直接提交至公共库，因为不同数据库要求的归档格式各不相同。这一步的常用工具呈可替代关系。提交 NCBI 时应使用官方工具 table2asn，它可将 GFF3 与 FASTA 转换为提交用的 ASN.1 格式并生成校验报告；在部分实验室本地审定流程中，Genome Annotation Generator (GAG) 也能由 GFF3 生成并校正 NCBI 提交所需的 `.tbl` 注释表。提交 ENA 时则应选用 EMBLmyGFF3，将 GFF3 与 FASTA 转换为符合欧洲核苷酸档案馆要求的 EMBL 平面文件格式。

除格式校验与入库转换外，注释发布前往往还要处理序列导出、汇总统计、坐标迁移与浏览器排序等配套任务，所涉工具彼此互补。SeqKit 2 作为通用的 FASTA/Q 序列处理工具包，负责执行序列统计、检索、翻译与去冗余；GTFtools 基于 GTF 计算基因长度、独立内含子、UTR 集合与异构体统计等特征，用于生成发布汇总表。当参考基因组发生版本迭代时，CrossMap 可通过 chain 文件在不同组装版本间转换 GFF、BED、VCF 和 BAM 坐标，例如将坐标从 PN40024 v4 转换至 T2T。需要部署基因组浏览器时，还应先用 GFF3sort 重新排序，确保父特征位于子特征之前，以满足 tabix 索引的前置要求。这一套工具可按需组合使用。

格式校验最终服务于生物学准确性。真核基因由启动子、增强子、5' 和 3' UTR、外显子与内含子共同构成，并经由可变剪接产生不同的蛋白结构域组合，清理与统计阶段核查特征边界和相位，目的在于保证文本坐标准确对应这些生物学元件，下图概括了真核基因的基本结构。

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

实际项目中，待发布的终版注释常由多套预测或审定结果整合而成，当两套注释在同一基因组区间出现重叠模型时，必须在终版校验前先明确合并规则，避免父子层级错乱或编号重复。AGAT 为这类场景提供了两种常见策略。使用 `agat_sp_complement_annotations.pl` 仅会在主注释空白处补充新位点，而 `agat_sp_merge_annotations.pl` 会把重叠区间的两套基因模型整合到同一位点下，两种策略在同一区域的输出差异如下图所示。

![AGAT annotation-merging output](../../figures/external/GSA_13_S04_agat_docs_aggregate_two_annotations.png)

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