# 第 17 章 可视化工具

基因组结构注释的结果通常以 GFF3 坐标文件和几组汇总统计交付，但 BUSCO 完整度、外显子长度分布或注释编辑距离（AED）只能反映全局概况。数字往往掩盖局部错误。邻近基因的错误融合、单个基因被拆成多段、非翻译区边界偏移，以及尚未注释的可变剪接异构体，只有将预测模型与 RNA-seq 比对读段、同源蛋白比对及重复序列注释放到同一参考坐标轴上核对，才能及时发现。质控完成之后，可视化软件还承担论文作图与比较分析的任务，把密集的坐标记录转化为清晰的基因结构图、多轨道图、染色体分布图与共线性图。

本章对应仓库的[主页“可视化工具”一节](../../README.zh.md#visualization)，将用于查看基因模型和作图的软件分为基因组浏览器与编辑器、基因结构与异构体图、轨道图与染色体图以及共线性图与点图四类，并保留各工具的原始论文、通讯实验室、权威度与评价信息及评测要点。阅读表格时需留意两项约定。角色栏标为“通用工具”的条目不专属于注释，也可直接用于转录组、表观遗传或比较基因组作图；已在前文小节（如第 7 节和第 11 节）出现过的工具会在此再次列出并注明原属小节，方便集中查阅，在全书工具总数中不重复计数。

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

![Apollo genome editor](../../figures/external/GSA_12_S03_apollo_genome_editor_pcbi2019_fig1.jpg)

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

![ggsashimi versus IGV](../../figures/external/ggsashimi2018_fig1_vs_igv.jpg)

*图：ggsashimi 与 IGV 画出的 sashimi 图，12 个 ENCODE 样本分为三种细胞类型。引自 Garrido-Martín et al. 2018，《PLoS Computational Biology》，图 1，[doi:10.1371/journal.pcbi.1006360](https://doi.org/10.1371/journal.pcbi.1006360)，CC BY 4.0，未作修改。*

真核生物的单个基因位点常通过可变剪接以不同方式连接外显子，生成多种转录本异构体和蛋白产物。对齐的外显子视图便于核对异构体差异。下方先展示了用 ggtranscript 绘制的转录本异构体结构，随后给出可变剪接产生不同异构体与蛋白的原理示意。将多个转录本沿外显子、编码区与内含子坐标上下排布后，外显子跳跃、可变剪接位点偏移及内含子滞留等变化会清晰显现，有助于判断新预测转录本相对参考注释的增删情况。

![ggtranscript isoform plot](../../figures/external/GSA_17_S04_ggtranscript_isoform_visualization_bioinf2022_fig1.jpg)

*图：用 ggtranscript 绘制的转录本异构体结构。引自 Gustavsson et al. 2022，《Bioinformatics》，图 1，[doi:10.1093/bioinformatics/btac409](https://doi.org/10.1093/bioinformatics/btac409)，CC BY 4.0，未作修改。*

![Alternative splicing isoforms](../../figures/external/SCH_GSA_04_alternative_splicing_isoforms.png)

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

![JBrowse 2 grape versus peach dot plot](../../figures/external/jbrowse2_fig3_grape_peach_dotplot.jpg)

*图：JBrowse 2 中葡萄与桃全基因组比对的点图，以及放大的同线性视图。引自 Diesh et al. 2023，《Genome Biology》，图 3，[doi:10.1186/s13059-023-02914-z](https://doi.org/10.1186/s13059-023-02914-z)，CC BY 4.0，未作修改。*