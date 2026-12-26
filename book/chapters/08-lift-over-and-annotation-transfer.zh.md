# 第 8 章 注释转移（lift-over）

当目标物种或近缘单倍型已有经过人工审定的参考注释时，将既有基因模型直接投射到新组装上，往往比从头预测更稳妥。这一流程对应整体注释体系中的 A2b / S11 / S4 阶段，相关说明、评测要点与完整工具表汇总自仓库[主页第 7 节](../../README.zh.md#section-7)。注释转移高度依赖参考质量。开展转移前，需要备齐近缘且已审定的参考 GFF（同种或可信单倍型）以及目标基因组。若计划申报完整 S11，还需在基础序列之外准备补缺（gap-fill）证据；仅申报 S11-lite 时则无此要求。各场景对应的详细输入清单，可回查仓库中的[按场景列出的数据需求](../../README.zh.md#data-needs)。

实际分析中，注释转移工具按技术路径分为三组：坐标转移、基于同源的预测，以及转移后的检查与打磨。同种单倍型或极近缘物种之间序列高度保守，通常优先采用坐标转移。这一组包含 Liftoff、LiftOn、Comparative Annotation Toolkit (CAT) 与 GrAnnoT。这四款工具互为可替代方案。Liftoff 将参考注释投射到同种或近缘目标组装上，在两版人类参考基因组间可准确映射 99.9% 的基因，平均序列一致性超过 99.9%。当手头已有近缘且经人工审校的参考（S11）时，兼顾蛋白信息的 LiftOn 比单独使用 Liftoff 更稳妥；它在 Liftoff 的 DNA 比对基础上整合 miniprot 蛋白比对，能提高基因组尺度的注释精度，也适用于亲缘稍远的物种。

若已通过 Cactus 构建多基因组全序列比对并得到 HAL 文件，应选用 Comparative Annotation Toolkit (CAT)；它将全基因组比对投射与从头预测结果加以整合，并在多基因组比对上借助 AUGUSTUS 的比较模式 AugustusCGP 同步预测基因。泛基因组图谱则对应另一套表示方式。当多份组装已整合为泛基因组图（GFA），可由 GrAnnoT 将 GFF3 注释转移至图内嵌合的各个基因组，同步输出图注释（GAF）与单基因组 GFF3。完成坐标投射后，可利用 LiftoffTools 绘制基因顺序点图，直接核验 GRCh38 与 CHM13 等组装间的基因排布与序列一致性。

![LiftoffTools gene order dot plot](../../figures/external/liftofftools_fig1_grch38_chm13_gene_order_dotplot.jpg)

*图：LiftoffTools 点图：注释转移后 GRCh38 与 CHM13 上的基因顺序，颜色表示序列一致性。引自 Shumate 和 Salzberg，《LiftoffTools》，F1000Research，图 1，[doi:10.12688/f1000research.124059.2](https://doi.org/10.12688/f1000research.124059.2)，CC BY 4.0，未作修改。*

亲缘越远，纯坐标映射越容易失真。当参考基因组与目标组装之间的分歧超出坐标直接投射的适用边界，应转入基于同源的预测策略。这一类别包括 GeMoMa 与 TOGA2，两者互为可替代方案，面对较远参考时都比坐标转移更适用。GeMoMa 对应分支 S2，它依据参考蛋白序列、保守内含子位置及可选的 RNA-seq 数据在目标基因组上预测新基因模型；正如黑腹果蝇基准评测所示，选用不同近缘果蝇物种或联合多个参考种，会直接左右基因层面的灵敏度与特异度。TOGA2 是 TOGA 的快速升级版，方法论文仍引用 2023 年发表的 TOGA 研究；它经由全基因组比对链投射基因，并同步完成直系同源推断，适合演化跨度更大的物种比较。

![GeMoMa reference species](../../figures/external/gemoma2018_fig3_sn_sp_reference_species.jpg)

*图：以不同或多种果蝇近缘种作参考时，GeMoMa 在黑腹果蝇上的基因灵敏度与特异度。引自 Keilwagen et al. 2018，《BMC Bioinformatics》，图 3，[doi:10.1186/s12859-018-2203-5](https://doi.org/10.1186/s12859-018-2203-5)，CC BY 4.0，未作修改。*

无论是坐标投射还是同源预测，首轮产出的注释都难免混入结构异常或遗漏位点。因此还需要检查与打磨。LiftoffTools、GENESPACE 与 SynGAP 构成互补组合，按先诊断后修正的顺序衔接。LiftoffTools 负责比较不同组装间的转移注释，自动检出基因序列变异、共线性变动和拷贝数变化，先筛出发生改变的基因。GENESPACE 整合保守基因顺序与直系同源分析，界定多套基因组中全部基因的预期物理位置，从而揭示共线性缺口并定位缺失或新增基因；在八个禾本科基因组的比较中，这一框架能直观呈现玉米基因模型在各基因组里缺少同线性直系同源基因的比例。完成诊断检查后，再由 SynGAP 借助近缘已注释基因组的共线性关系，检出并修正缺失、拆分或错误合并的基因模型，这一步骤对应跨单倍型的 LM05 打磨流程。

![GENESPACE synteny map](../../figures/external/genespace2022_fig3_grass_riparian_synteny.jpg)

*图：GENESPACE 在八个禾本科基因组间的同线性图，并给出玉米基因模型在各基因组中缺少同线性直系同源基因的比例。引自 Lovell et al. 2022，《eLife》，图 3，[doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526)，CC BY 4.0，未作修改。*

![Lift-over annotation transfer and structural variant validation](../../figures/external/GSA_08_S04_liftover_transfer_structural_variant_validation.png)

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
