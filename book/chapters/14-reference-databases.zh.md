# 第 14 章 参考数据库

基因组结构注释依赖外部参考基因组与注释库，这些资源既可作为预测流程的同源证据，也可用作近缘 GFF 注释对照。本章对应仓库[主页第 13 节](../../README.zh.md#section-13)，汇总该节收录的参考资源说明、评测要点，以及涵盖原始论文、实验室、权威度与评价的完整工具表，相关链接均指回仓库。使用这些公开数据库无需额外测序。不同注释场景对应的输入清单可查阅[按场景列出的数据需求](../../README.zh.md#data-needs)。由于公共库持续更新，运行流程前须核对实际使用的数据库版本，确保与 METHODS 中的记录保持一致。

在蛋白编码基因的同源证据构建中，OrthoDB v12 与 UniProt 2025 构成一组互补的蛋白证据集。OrthoDB v12 是一套直系同源目录，其绿色植物分区是 BRAKER3/BRAKER4 的标准蛋白证据，同一次更新也刷新了 BUSCO 谱系。不同工具对蛋白集的选取各有要求。相较于 BRAKER3/BRAKER4，GALBA/GALBA2 应使用一到数个近缘物种的蛋白组。若流程需要小而干净的蛋白集合，可加入 UniProt 2025 中经人工审校的 Swiss-Prot 植物蛋白集，为蛋白提示和 GeneValidator 质控提供精简证据。UniProt 2025 的生产流程也在持续调整，将 UniProtKB 收录序列限定在高质量、非冗余的参考蛋白组范围内。

非编码 RNA 注释采用互补的 ncRNA 参考资源，常用组合为 Rfam 15 与 RNAcentral。二者分工明确。Rfam 15 维护着 RNA 家族协方差模型，运行 Infernal 的 cmscan 搜索时，可直接调用这些模型扫描 rRNA、snoRNA 与核糖体开关（riboswitch）等保守位点。在 Rfam 15 版本中，底层序列库 Rfamseq 扩增了 76%，规模达到 26 106 个基因组，纳入了最新的 UniProt 参考蛋白组与更多病毒基因组，其细胞生物的分类覆盖情况见下图。搜索所得的命中结果随后借助 RNAcentral 完成命名，该库汇集了综合性的非编码 RNA 序列记录。

![Rfam taxonomic distribution](../../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*图：Rfam 15 序列库中细胞生物的分类分布。引自 Ontiveros-Palacios et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023)，CC BY 4.0，未作修改。*

完成初步基因预测后，还需借助一组互补的比较用基因集，同近缘物种及葡萄参考基因组对比基因数量与结构。跨物种核查常从综合门户起步。Phytozome 由 JGI 维护，是植物基因组与注释的常用入口。Ensembl Plants (Ensembl Genomes 2022) 汇集植物基因组、基因模型与比较基因组学数据，该版本实现了自项目启动以来最大幅度的植物、后生动物与真菌基因组扩充，并与备选的植物比较基因组与通路门户 Gramene 2021 整合。若要跨物种核对基因数量，或排查错误拆分与合并的基因模型，PLAZA 5.0 提供的基因家族与共线性信息可直接提供判据，其新版工作台还加入了 BED 导入以及功能富集和全基因组映射的交互可视化功能。运行 S8 EGAPx 路线时，NCBI RefSeq 提供的经审校转录本、蛋白集以及 Gnomon 预测结果则可充当对照数据集。综合基因组浏览器通常会在位置视图中标明主转录本与多套注释轨道，下图以 Ensembl 人类 HK1 基因的位置视图为例展示了这一呈现方式。

![Ensembl location view](../../figures/external/ensembl2025_fig2_hk1_location_view.jpg)

*图：Ensembl 人类 HK1 基因的位置视图，标出 MANE Select、MANE Plus Clinical 和 GENCODE Primary 转录本。引自 Dyer et al. 2025，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkae1071](https://doi.org/10.1093/nar/gkae1071)，CC BY 4.0，未作修改。*

除跨物种门户外，模式植物与目标类群的单物种参考基因集也是结构比对的常用基线。拟南芥方面，Araport11 是 Col-0 基因组的重注释参考版本，常用于跨物种核对基因数量与结构。葡萄注释则有专门的参考基线。PN40024 reference annotation (PN_T2T / v5) 是所有新葡萄属注释的对照集，涵盖现行葡萄 PN_T2T（v5）参考基因集以及早期 v4（doi:10.1093/g3journal/jkad067）和 12X.v2 上的 VCost.v3（doi:10.1016/j.gdata.2017.09.002）。即便 PN40024 源自九代自交，研究者仍在其基因组中发现九个杂合位点热点，涉及氧化还原过程与蛋白磷酸化等生物学过程。从底层蛋白与 RNA 模型到单物种基因组注释，这些公开参考库的持续更新依赖专业机构的长期维护，例如由亚历克斯·贝特曼（Alex Bateman）在 EMBL-EBI 负责的 Pfam 和 Rfam 项目。

![Alex Bateman](../../figures/external/P_alexbateman_ismb2013.jpg)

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