# 第 3 章 用可信库做 soft-mask

基因结构注释前，需要利用可信的 TE 库屏蔽重复序列，或对低复杂度序列做屏蔽处理。本章对应仓库[主页第 2 节](../../README.zh.md#section-2)，整合了该节的方法说明、评测要点，以及包含原始论文、实验室、权威度与评价出处的完整工具表，文内链接均指回仓库。本库不负责构建 TE 库，本节只做 soft-mask。运行前必须备好一份可信的 TE 库（来自 TE-Lib 或其他审定库），不同分析场景下的输入要求见[按场景列出的数据需求](../../README.zh.md#data-needs)。

常规屏蔽由两组互补工具协同完成。第一组为库与屏蔽程序，由 Dfam 和 RepeatMasker 互补配合。默认路径 A0 使用 RepeatMasker 运行 TE-Lib 提供的可信库，并由 Dfam 补充已知 TE 家族的隐马尔可夫模型（profile HMM），借助 `-xsmall` 参数输出 soft-masking 结果。当基因组存在着丝粒或长卫星重复时，还需叠加第二组互补工具，即负责串联与卫星重复的 Tandem Repeats Finder (TRF)、ULTRA 与 TRASH。这些工具检出的区间应并入最终屏蔽结果，其中 TRASH 还能对着丝粒阵列进行分类，适合在基因预测前屏蔽或标记 T2T 组装的着丝粒。若已有整理好的重复注释，也可借助通用工具 BEDTools (maskfasta) 的 `maskfasta -soft` 将 BED/GFF 区间直接转换为 soft-mask 的 FASTA 文件。

![Soft-masking workflow with a trusted TE library](../../figures/external/GSA_03_S02_trusted_te_library_soft_masking_workflow.png)

*图：基于可信转座子（TE）库的基因组软屏蔽工作流。从头重复序列发现（EDTA / RepeatModeler2）与同源库（Dfam / Repbase）经宿主蛋白编码基因过滤与聚类整理后，输入 RepeatMasker（-xsmall）生成小写标记重复区域的软屏蔽基因组。示意图，为本仓库绘制。*

第三组为无库屏蔽与建库工具，包含 WindowMasker、Red 和 Earl Grey，在对照场景下彼此可替代。WindowMasker 基于高频 k-mer 直接屏蔽，Red 不依赖重复库从头检测转座子与简单重复。Earl Grey 则封装 RepeatModeler2 与 RepeatMasker，会先自建库再执行屏蔽。三者都只用作对照，用来与 A0 的屏蔽结果比较。在默认路径上，它们不能替代 TE-Lib 的库。文末表格还收录了 RepeatModeler2 和 EDTA 两款上游建库工具。前者为新基因组从头构建重复序列库，后者整合 LTR、TIR、Helitron 等检测器并过滤去冗余，是植物基因组 soft-mask 常用的库来源；将其列出只为交代上游库出处，建库工作本身仍归属 TE-Lib 模块。

屏蔽质量首先取决于 TE 库的准确性。屏蔽程序按输入库执行比对，库中残留的误分类会直接传递到基因组的屏蔽区间中。比较自动化建库结果与人工整理库在不同物种里的分类误差，是检验重复库可靠性的常用方式。下图引自 Ou et al. (2019) 的基准评测，对比了水稻、玉米和果蝇中人工整理库与 EDTA 生成库的 TE 错误分类率。

![EDTA library benchmark](../../figures/external/edta2019_fig6_benchmark_misclassification.jpg)

*图：EDTA 流程的基准评测：水稻、玉米和果蝇中人工整理库与 EDTA 生成库的 TE 错误分类率。引自 Ou et al. 2019，《Genome Biology》，图 6，[doi:10.1186/s13059-019-1905-y](https://doi.org/10.1186/s13059-019-1905-y)，CC BY 4.0，未作修改。*

基因位点上的 TE 边界同样需要核查。全基因组层面的分类统计难以反映局部坐标偏差，而短小重复元件常插入基因的 UTR 内部，不同工具给出的起止范围往往存在分歧。借助 IGV 抽查典型基因位点，能直观比对各工具对重复边界的界定情况。下图引自 Hu et al. (2024)，展示了水稻 *Ghd2* 基因 UTR 内一个小 MITE 插入位点在不同工具下的 TE 边界比较。

![Repeat annotation at a gene locus](../../figures/external/GSA_03_S03_hite2024_fig7_smite_gene_locus_igv.jpg)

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
