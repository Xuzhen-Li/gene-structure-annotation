# 第 11 章 基因模型质控

基因注释完成后，不能直接交付下游分析。在流程的 A3、A5 及 last-mile 01–02 阶段，必须对基因模型及其翻译所得蛋白序列做系统检查，本章内容对应仓库[主页第 10 节](../../README.zh.md#section-10)的整理范围。质控所需的基础输入包括由 GFF 翻译得到的蛋白序列（`PROTEINS_FA`）与匹配的 BUSCO lineage，其中 PSAURON 和 OMArk 均复用同一套蛋白序列。RNA BAM 虽非必需文件，但结合比对结果有助于核查基因模型的证据支持率，不同任务场景的输入要求可查阅[按场景列出的数据需求](../../README.zh.md#data-needs)。

基因模型质控通常沿三个互补维度展开：格式整理与版本比较、蛋白组级完整性与一致性评估，以及逐模型质量打分。实际操作往往先从格式清理入手。AGAT 承担 GFF/GTF 的基础统计、结构修复、最长转录本提取、ID 管理与格式转换功能（doi:10.5281/zenodo.3552717），用于保证注释文件结构合规。序列提取与版本比较则由 gffread 和 gffcompare 配合完成，前者负责从 GFF 提取 CDS 或蛋白序列，后者在碱基、外显子与位点水平比对新旧两套注释，并依据转录本分类代码区分内含子链完全一致、部分剪接一致与基因间预测等结构差异（Pertea 与 Pertea 2020，doi:10.12688/f1000research.23297.2）。

![GffCompare transcript class codes](../../docs/figures/guide/published/gffcompare_2020_fig1.jpg)

*图：用 GffCompare 将预测或组装的转录本与参考注释比较时给出的分类代码（例如 `=` 内含子链完全一致，`j` 至少一个剪接点一致，`u` 位于基因间）。原图未修改，引自 Pertea G、Pertea M（2020），GFF Utilities: GffRead and GffCompare，F1000Research 9:304，Fig. 1，doi:10.12688/f1000research.23297.2，PMC7222033，许可 CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)。*

完整度是最先关注的全局指标。获得规范的蛋白序列集后，BUSCO 在蛋白模式下依托谱系单拷贝直系同源基因集衡量基因集覆盖程度，是注释评估中的标准工具（Manni 等 2021，doi:10.1093/molbev/msab199）。BUSCO 2021 年版本在引入软件功能改进的同时，同步 OrthoDB v10 更新并扩展了底层数据集；当前谱系数据集由 2024 年更新的 OrthoDB v12 提供（doi:10.1093/nar/gkae987）。若需缩短批量评估耗时，可选用第 1 节介绍的 compleasm：两者共用同一套谱系数据集，但在人类组装评测中，compleasm 比 BUSCO 快 14 倍，在 T2T-CHM13 上检出 99.6% 的完整度，对比 BUSCO 为 95.7%（doi:10.1093/bioinformatics/btad595）。

![BUSCO v5 eukaryote workflows](../../docs/figures/catalog/01_busco_v5_eukaryote_workflows.jpg)

*BUSCO v5 的真核基因组评估流程（图 2）。 Manni 等 2021，《Molecular Biology and Evolution》图 2，doi:10.1093/molbev/msab199，PMC8476166，CC BY。*

高完整度并不能证明整套注释质量过关。BUSCO 只检验保守单拷贝直系同源基因是否齐全，难以分辨注释中混入的片段化基因、融合基因、虚假模型或外源污染。OMArk 正好补齐这一维度：它依托快速的免比对算法，将待检蛋白组与覆盖生命之树的预计算 OMA 基因家族对比，同时检查完整性、谱系一致性与污染情况，并标出 BUSCO 发现不了的片段化基因和可疑虚假模型（Nevers 等 2025，线上发表于 2024 年，doi:10.1038/s41587-024-02147-w）。无论在 UniProt 参考蛋白组，还是人为构造的不完整、错误序列、片段化与融合模拟蛋白组上，OMArk 都能区分不同类别的注释缺陷，并与 BUSCO 的完整度指标形成直接对照。

![OMArk UniProt proteomes](../../docs/figures/catalog/02_omark_uniprot_proteomes.jpg)

*OMArk 在 UniProt 参考蛋白组上的一致性评估（图 4）。 Nevers 等 2025，《Nature Biotechnology》43(1):124-133，图 4，doi:10.1038/s41587-024-02147-w（线上发表于 2024-02-21），PMC11738984，CC BY。*

![OMArk on simulated proteomes](../../figures/external/omark2024_fig3_simulated_proteomes.jpg)

*图：在模拟了不完整、错误序列、片段化和融合的蛋白组上，OMArk 的评估结果，完整度部分与 BUSCO 对照。引自 Nevers et al. 2025，《Nature Biotechnology》，图 3，[doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)，CC BY 4.0，未作修改。*

排查单个错误需要逐模型打分。全局指标只能呈现蛋白组的整体状态，无法指明具体哪条基因模型存在问题；人工复核时，通常按得分排序并优先检查得分最低的模型。约翰斯·霍普金斯大学史蒂文·萨尔茨伯格（Steven Salzberg）团队开发的 PSAURON 利用机器学习模型为每个预测蛋白编码基因评分，用于判断其是否接近真实编码序列；既有基准验证表明，该打分有效且与公认蛋白质量指标相关，适合评估基因注释精确度并筛选低分假阳性项（Sommer、Zimin 与 Salzberg 2025，doi:10.1093/nargab/lqae189）。GeneValidator（GV）采用同源比对策略，将预测蛋白与数据库同源序列比对，核查长度、覆盖度、重复与融合基因问题，自动标记存疑预测以辅助人工校订（doi:10.1093/bioinformatics/btw015）。ABAQS（Accuracy-Based Annotation Quality Score）综合完整性、基因模型合法性与蛋白结构域特征给出注释质量评分，与前两类工具形成互补。

![PSAURON TAIR10 CDS](../../docs/figures/catalog/11_psauron_tair10_cds.jpg)

*PSAURON 在 TAIR10 CDS 上的打分分布（图 5）。 Sommer、Zimin 与 Salzberg 2025，《NAR Genomics and Bioinformatics》图 5，doi:10.1093/nargab/lqae189，PMC11704789，CC BY。*

![Steven Salzberg](../../figures/external/P_salzberg_nhgri.jpg)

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