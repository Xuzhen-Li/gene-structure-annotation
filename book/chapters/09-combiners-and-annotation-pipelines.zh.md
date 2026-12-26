# 第 9 章 合并器与注释流程

真核基因组结构注释进入 A4 阶段后，工作流往往需要在两类工具之间取舍：一类是负责合并多套草案基因集的合并器，另一类是封装整套预测与整合步骤的端到端注释流程。本章对应[主页第 8 节](../../README.zh.md#section-8)，将两类工具的适用边界、附带原始论文与维护信息的完整工具表以及跨流程评测要点汇总在一起，文中相对链接均指回仓库。两类工具分工明确。

运行合并器的前提，是上游已产出两套及以上的草案基因集或转录本组装结果（亦可两者兼有），并备齐用于打分的 RNA、蛋白与剪接位点证据；各场景对应的输入清单可查阅[按场景列出的数据需求](../../README.zh.md#data-needs)。落到单个基因位点时，来自转录本、蛋白、从头预测、深度学习和注释转移的证据经常互有分歧，例如某一来源多划出一个外显子，或者把相邻基因错误并入同一模型。EVidenceModeler (EVM)、TSEBRA、Mikado 以及 PASA 更新环节的任务，就是在这些冲突中保留受多数证据支持的结构。实际项目里，EVM 无需每例必跑。它只用于 S14 分支或真正的双轨合并。

![Evidence combination at one locus](../../docs/figures/guide/structure_evidence_combination_v2.png)

*图：合并器在一个位点上做什么。转录本、蛋白、从头预测、深度学习和注释转移的证据常常不一致（例如只有一个来源多出一个外显子，或把相邻基因并了进来）。EVidenceModeler、TSEBRA、Mikado 或 PASA 更新保留多数证据支持的结构。演示位点；示意图，为本仓库绘制，不是对已发表图的重画。*

按功能划分，本章工具分为按输入形态选择的合并器与整套封装的端到端流程两大类，同组内部彼此可替代。合并器主要包括 TSEBRA、Mikado 和 EVidenceModeler (EVM)，三者各自对应清晰的上游输入：多套 BRAKER 预测输出交给 TSEBRA，多套转录本组装交给 Mikado，跨来源加权合并则交给用于 S14 分支的 EVM。其中，TSEBRA 是面向多套 BRAKER 结果设计的转录本选择器，依据外部证据对候选转录本重新筛选并合并。在覆盖 11 个物种基因组的计算评测中，TSEBRA 的准确度高于单独运行 BRAKER1 或 BRAKER2，整体表现也不逊于 EVidenceModeler（Gabriel 等 2021，doi:10.1186/s12859-021-04482-0）。下图给出它在拟南芥上的评测结果。

![TSEBRA Arabidopsis](../../docs/figures/catalog/09_tsebra_sn_sp_arabidopsis.jpg)

*TSEBRA 在拟南芥上的敏感度与特异度表现（图 3）。 Gabriel 等 2021，《BMC Bioinformatics》图 3，doi:10.1186/s12859-021-04482-0，PMC8620231，CC BY。*

若上游主要输入为多套转录本组装或预测结果，应优先选用 Mikado。它按位点逐一筛选最优转录本模型。结合多种重建方法将多套 RNA-seq 组装整合为一致的转录本注释，可提高转录本重建的准确度（Venturini 等 2018，doi:10.1093/gigascience/giy093）。拟南芥某一位点的转录本筛选过程见下图。

![Mikado Arabidopsis locus](../../docs/figures/catalog/10_mikado_arabidopsis_locus.jpg)

*Mikado 在拟南芥某一位点的转录本筛选过程（图 1）。 Venturini 等 2018，《GigaScience》图 1，doi:10.1093/gigascience/giy093，PMC6105091，CC BY。*

面对异质来源的多套基因预测与序列比对证据，EVidenceModeler (EVM) 提供了经典的加权整合方案（Haas 等 2008，doi:10.1186/gb-2008-9-1-r7）。该工具对应分支 S14（A4），通过为多套基因预测与序列比对结果分配权重，综合生成共识基因模型。它至今仍是该领域的标准合并器。水稻某一位点的共识模型示例见下图。

![EVidenceModeler rice locus](../../docs/figures/catalog/13_evm_rice_locus.jpg)

*EVidenceModeler 在水稻某一位点生成的共识基因模型（图 5）。 Haas 等 2008，《Genome Biology》图 5，doi:10.1186/gb-2008-9-1-r7，PMC2395244，CC BY。*

另一大类工具是端到端注释流程，涵盖 MAKER2、funannotate、EGAPx、GETA、REAT、EASEL、Sylvan、Ensembl automatic annotation pipeline (ensembl-anno) 和 EviAnn 等工具。选型时必须先理清它们与主干流程的关系。在常规工作流里，只有两款工具适合与主干并行使用：一款是 NCBI 真核基因组注释流程（EGAP）的公开版本 EGAPx，用于 S8 场景下的平行运行；另一款是 EviAnn（Nature Methods 2026，doi:10.1038/s41592-026-03156-0），它跳过从头训练，直接凭借 RNA 与蛋白证据快速构建基因模型，适合与 BRAKER4 结果开展纯证据交叉核对。其余端到端流程均作为 BRAKER3 主干的替代方案使用，实际部署时直接择一即可，无须将其当作附加步骤叠加在 BRAKER3 之后。

![BRAKER3 automated evidence integration pipeline](../../figures/external/GSA_09_S06_braker3_evidence_integration_pipeline.png)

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