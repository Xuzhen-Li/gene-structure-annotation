# 第 15 章 标准与综述

基因组结构注释涉及多类证据整合与多步软件串联，仅凭流程跑通还不足以保证结果在社区内互通复用。本章不提供具体的数据配方。全章对应仓库[主页第 14 节](../../README.zh.md#section-14)，完整收录了该节的文字说明、附带论文和实验室出处的工具表、权威度评级与评价记录，以及核心评测要点，文中链接均指回原仓库。这里收录的全部条目属于标准规范、文件格式、操作指南与基准综述，适合在搭建流程前确立准则，也在注释发布前用于核验合规性；若需要按具体场景查阅输入数据组合，可直接转至[按场景列出的数据需求](../../README.zh.md#data-needs)。

![Genome annotation workflow](../../figures/external/GSA_15_S05_genome_annotation_workflow_biology2020_fig1.jpg)

*图：计算基因组注释流程总览：从基因组序列到预测、可视化、功能注释和质控。引自 Ejigu 和 Jung 2020，《Biology》，图 1，[doi:10.3390/biology9090295](https://doi.org/10.3390/biology9090295)，CC BY 4.0，未作修改。*

围绕计算注释流程的结果交付与社区复现，本章条目分为两组互补体系，首先是从文件底层约束输出表达的格式与命名规范。真核基因包含启动子、增强子、5' 和 3' UTR、外显子、内含子及可变剪接等层级结构，计算工具要准确记录这些实体，必须依赖统一的词表与语法。Sequence Ontology 定义了 GFF3 第三列特征类型（feature type）的标准本体，确保不同注释程序在标记基因、转录本与编码区时语义一致；GFF3 specification 是 GFF3 文件格式的正式规范文档，规定了特征坐标、层级父子关系和属性字段的编码规则。在物种层面，The grapevine gene nomenclature system 针对葡萄基因与基因组位点提出了协调命名规则，为多团队共享测序物种的基因命名提供了可参照的范例。这三项规范互为补充。每次发布注释集都须严格遵循。

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*图：真核基因的组成部分：启动子、增强子、5' 和 3' UTR、外显子、内含子、可变剪接，以及它们编码的蛋白结构域。图片：[Gene structure eukaryote 2 annotated.svg](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![Michael Ashburner](../../figures/external/P_ashburner_plos.jpg)

*图：迈克尔·阿什伯纳（Michael Ashburner），基因本体（GO）的奠基人之一，也是序列本体（Sequence Ontology）论文的作者。图片：[Plos ashburner.jpg](https://commons.wikimedia.org/wiki/File:Plos_ashburner.jpg)，PLoS，CC BY 3.0，来自 Wikimedia Commons。*

第二组互补文献涵盖实操指南与社区基准。开展植物项目时，建议先读植物最佳实践论文 Welcome to the big leaves (plant annotation best practice)。该文评测了主流植物注释流程，并针对非模式植物给出证据准备、重复序列屏蔽和 BUSCO 评估的实操建议。若要建立真核基因组注释的整体框架，A beginner's guide to eukaryotic genome annotation 是一篇经典入门综述，涵盖证据类型、常用流程以及 AED 等质量评估指标。进入流程搭建阶段后，Ten steps to get started in genome assembly and annotation 提供了从基因组组装到注释的十步路径；Twelve quick steps for genome assembly and annotation 则以教学体量演练组装、屏蔽、注释与质控，可作为前述入门指南的简短补充。待初版注释完成后，可对照 Tips for improving genome annotation quality 中的实操核对清单逐项复查，检查证据选择、重复序列屏蔽强度、人工校对与评估指标，并留意 MAKER 和 EvidenceModeler 等主流工具中容易引入误差的细节。

除实操指南外，大型国际联盟与细分研究领域还制定了明确的质量规范。EBP annotation standards report 给出了地球生物基因组计划（EBP）关于注释最低标准与元数据的规范报告；Plant microRNA annotation criteria 规定了基于小 RNA 数据认定植物 miRNA 位点的社区标准，是发布集中所有 miRNA 注释的准入门槛。这些规则划定了结果发布的底线。与之配套的各项基准测试则指出了不同工具的常见失效场景。Ab initio gene predictor benchmark 在多种真核生物上评测了从头基因预测工具，解释了为什么在长且内含子多的基因上外显子水平准确率会下降。在转录本重建方向，RGASP transcript reconstruction assessment 评估了 RNA-seq 转录本重建方法，指出高等真核基因组的复杂性会限制转录本召回率与剪接产物区分，适合在挑选组装工具时参考；LRGASP benchmark 则面向长读长 RNA-seq 的转录本识别与定量开展社区评测，展示了测序深度、读长与准确度之间的权衡关系。

现行注释规范有清晰的学科渊源。现代基因组注释依托数十年的实验积累：蛋白质与 DNA 测序方法的创立使大规模获取序列成为可能，模式生物中的遗传筛选则奠定了系统解析基因功能的研究方式。下面两位学者分别代表了这两条方法学源头。

![Frederick Sanger](../../figures/external/P_sanger_nlm.jpg)

*图：弗雷德里克·桑格（Frederick Sanger），蛋白质和 DNA 测序方法的开创者。图片：[Frederick Sanger2.jpg](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg)，Unknown author, U.S. National Library of Medicine，公有领域，来自 Wikimedia Commons。*

![Christiane Nüsslein-Volhard](../../figures/external/P_nussleinvolhard_2018.jpg)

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