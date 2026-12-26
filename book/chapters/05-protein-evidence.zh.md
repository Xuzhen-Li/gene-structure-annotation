# 第 5 章 蛋白证据

在真核生物基因组注释中，将外部蛋白序列比对到基因组，可以为基因模型提供提示（hint）或同源草案（A2 输入）。受纯化选择约束，氨基酸序列的保守程度高于核苷酸序列，即使缺少转录组数据或目标基因处于低表达状态，跨物种蛋白依然能有效定位编码区。这类证据常用于补足转录组缺口。本章整理自[主页第 4 节](../../README.zh.md#section-4)，围绕蛋白证据的数据准备、工具分工与评测表现展开说明，文末保留含原始论文、实验室信息、权威度与评价出处的完整工具表，所有索引链接均指回仓库主页。

蛋白比对的前提是准备好参考蛋白集（`PROTEIN_DB`）。实际分析中，研究者通常汇总近缘物种的已注释蛋白组或经过审定的公共蛋白数据库，将其作为输入交给 miniprot、GeneMark-EP 以及 GALBA / GeMoMa 等工具比对到目标基因组。参考集的规模需要有所取舍。近缘物种能提供更准确的剪接边界信息，审定数据库有助于减少低质量注释引入的噪声，过度冗余的序列则会拖慢全基因组比对进度。不同测序条件与注释方案下所需的具体数据配置，可参见[按场景列出的数据需求](../../README.zh.md#data-needs)。

按适用规模与输出形式，蛋白比对工具可分为全基因组蛋白提示与单位点精确比对两组。负责全基因组蛋白提示的工具彼此可替代，包括 miniprot、ProtHint、MetaEuk、Spaln 和 GenomeThreader。现行流程默认采用 miniprot，GALBA 与 GALBA2 均直接调用它完成蛋白到基因组的剪接比对。ProtHint 则是 BRAKER（GeneMark-EP+/ETP 模式）中处理蛋白证据的专用步骤，用来把跨物种蛋白比对转化为内含子与起始、终止位点提示。Spaln 和 GenomeThreader 均支持蛋白与 cDNA 剪接比对，其中 Spaln 带物种特异剪接参数，适合作为特定类群的备选工具。MetaEuk 的输出形式有所不同。它基于 MMseqs2 直接识别真核基因模型，不生成下游训练用的提示文件，因此在常规注释中只作为纯蛋白证据下的快速旁证。

![Protein-to-genome spliced alignment and reading-frame diagnostics](../../figures/external/GSA_05_S05_protein_genome_spliced_alignment_frameshift_ptc.png)

*图：同源蛋白到基因组的剪接比对及读码框诊断示意。比对器将同源蛋白跨 GT-AG 内含子映射至编码外显子，并自动识别由单碱基插入缺失引起的移码（frameshift）以及外显子内部的提前终止密码子（PTC），辅助区分组装错误与假基因。示意图，为本仓库绘制。*

在植物基因组中，高比例重复序列与多拷贝基因家族容易导致跨物种蛋白出现多点比对或局部覆盖。面对这类复杂背景，Brůna 等（2023）在植物数据上评测了 GALBA 基于蛋白比对的基因预测表现，并以 F1 指标衡量了预测精度。下图展示了这组植物评测结果。

![GALBA plant F1](../../docs/figures/catalog/04_galba_f1_plants.jpg)

*GALBA 在植物数据上的蛋白比对基因预测表现（图 5）。 Brůna 等 2023，《BMC Bioinformatics》图 5，doi:10.1186/s12859-023-05449-z，PMC10472564，CC BY。*

在具体实现上，GALBA 先调用 miniprot 将外部蛋白集比对到目标基因组，接着由 miniprothint 为候选比对打分并筛出可靠证据，再输入 AUGUSTUS 完成参数训练与全基因组预测。这种串联兼顾了速度与完整度。miniprot 解决了大规模剪接比对的速度瓶颈，AUGUSTUS 则借助这些蛋白提示补齐非保守外显子及缺失边界。

![GALBA pipeline](../../figures/external/galba2023_fig1_pipeline.png)

*图：GALBA 流程：miniprot 把蛋白比对到基因组，miniprothint 给比对打分，AUGUSTUS 用这些蛋白证据训练并预测。引自 Brůna et al. 2023，《BMC Bioinformatics》，图 1，[doi:10.1186/s12859-023-05449-z](https://doi.org/10.1186/s12859-023-05449-z)，CC BY 4.0，未作修改。*

在 7 个小于 500 Mb 的基因组评测中，Brůna 等（2023）对比了 miniprot 原始比对、GALBA、BRAKER2 与 GeneMark 系列在基因水平上的灵敏度和特异度。单靠原始比对往往不够。尽管 miniprot 直接映射的速度极快，但结果受限于参考蛋白数据库的覆盖度，容易在末端外显子界定和孤儿基因识别上出现漏检；将蛋白提示接入 GALBA、BRAKER2 或 GeneMark 系列后，预测器结合基因组自身的剪接位点特征与编码偏倚进行整体推断，在灵敏度与特异度之间取得了更稳妥的平衡。

![GALBA sensitivity and specificity](../../figures/external/galba2023_fig3_sn_sp_small_genomes.png)

*图：7 个小于 500 Mb 的基因组上，miniprot 比对、GALBA、BRAKER2 和 GeneMark 系列的基因水平灵敏度与特异度。引自 Brůna et al. 2023，《BMC Bioinformatics》，图 3，[doi:10.1186/s12859-023-05449-z](https://doi.org/10.1186/s12859-023-05449-z)，CC BY 4.0，未作修改。*

除了将蛋白比对转化为从头预测的提示外，GeMoMa 这类同源预测工具还会利用参考基因组中已知的基因结构与外显子相位信息，直接向目标基因组投射同源草案。Keilwagen 等（2018）以黑腹果蝇为测试对象，检验了选用不同单一近缘果蝇或联合多个果蝇近缘种作参考时的基因灵敏度与特异度。参考物种的亲缘距离会直接影响结果。适度引入多个近缘参考种能够弥补单一参考基因组中的基因缺失，不过流程也需要做好冗余比对过滤，避免假阳性随之上升。

![GeMoMa reference species](../../figures/external/gemoma2018_fig3_sn_sp_reference_species.jpg)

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
