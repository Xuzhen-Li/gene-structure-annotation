# 第 6 章 从头基因预测

在基因组完成重复序列屏蔽之后，注释流程进入 A2 阶段，即在屏蔽后的序列上借助从头算法或证据引导流程预测蛋白编码基因模型。本章对应仓库[主页第 5 节](../../README.zh.md#section-5)，整合了该节对各类工具的技术说明、包含原始论文、实验室、权威度与评价的完整工具表，以及跨物种评测要点。文中相对链接均指回仓库主页。

运行本阶段算法的首要输入是一份已完成 soft-mask 的基因组组装。小写软屏蔽会标记转座子与简单重复区域，既防止转座元件内部的开放阅读框触发假阳性预测，又完整保留原始碱基供剪接位点和编码潜力模型读取。如果选用的流程支持引入外部证据提示（例如 BRAKER），则应同步附上 RNA 测序数据、同源蛋白序列或两者的组合，具体场景的输入搭配可对照[按场景列出的数据需求](../../README.zh.md#data-needs)。输入条件直接约束了算法选型。Helixer 与 Tiberius 虽可仅凭基因组序列运行，但在已有 RNA 数据时，不应悄悄替代基于证据生成的 S1 草案。

现有工具按训练机制与流程定位可分为四组。第一组是依赖外部证据自动完成物种训练的完整流程，包括 BRAKER4 与 GALBA2，两者按数据条件互为替代。在同时具备 RNA-seq 和同源蛋白数据的 S1 场景下，默认运行实现 BRAKER3 方法的 BRAKER4；如果缺乏转录组而只有蛋白序列，BRAKER4 会转入 BRAKER2 模式。当目标基因组拥有高质量近缘物种蛋白时，S2 场景可改用 GALBA2，以 miniprot 的蛋白比对结果直接训练 AUGUSTUS。具体选型完全取决于手头的证据组合。

第二组是嵌套在自动化流程内部的预测引擎，即 GeneMark-ETP 与 AUGUSTUS，两者在功能上彼此互补。在 BRAKER4 内部，GeneMark-ETP 承袭了无证据自训练的 GeneMark-ES 与 RNA 引导的 GeneMark-ET 脉络，率先利用转录本和蛋白证据完成自训练并输出初始基因集；AUGUSTUS 随后以这些预测结果为训练集估算物种参数，再结合外部证据提示给出结构预测，最后由 TSEBRA 合并结果。单独运行它们只用于调试或对照。

第三组是无需针对新物种重新训练的深度学习预测器，涵盖 Helixer、Tiberius 与 ANNEVO，三者互为替代，主要承担 S13 对照轨道。这些模型在大规模多物种基因组上完成预训练，推理阶段直接读取原始 DNA 序列，省去了逐基因组构建训练集的步骤。在具体适用性上，Helixer 自带预训练植物模型，适合直接部署到植物基因组中；Tiberius 在目标物种与训练类群相符时精度最强；ANNEVO 则通过显式建模演化上下文应对跨类群注释任务。在早期的逐碱基预测版本中，Helixer 已能在木薯位点上仅凭 DNA 序列识别植物多外显子基因。下图给出了该木薯位点的预测示例。

![Helixer cassava locus](../../docs/figures/catalog/05_helixer_cassava_locus.jpg)

*Helixer 在木薯某一位点预测的基因模型（图 3）。 Stiehler 等 2021，《Bioinformatics》图 3，doi:10.1093/bioinformatics/btaa1044，PMC8016489，CC BY。*

早期的逐碱基神经网络输出往往难以守住基因语法，仅凭概率阈值截取时，预测结果容易出现非典型剪接边界、缺失起止密码子或跨外显子移码。为此，Tiberius 与新版 Helixer 均采用深度学习与隐马尔可夫模型（HMM）耦合的架构。神经网络负责捕捉长程序列特征。HMM 解码层则强制约束外显子与内含子的合法拼接。从精确率与召回率评测来看，Tiberius 在哺乳动物基因组上明显超越传统从头工具，人类基因层面 F1 为 62%，次优从头工具只有 21%，从头精度已可与 BRAKER3 相当。在 Helixer 2026 方法论文中，研究者进一步在多个类群上评估了外显子级别的精确率与召回率。下面两幅图分别呈现了这两组基准对比。

![Tiberius precision-recall](../../docs/figures/catalog/12_tiberius_pr_vs_peers.jpg)

*Tiberius 与同类基因预测工具的精确率-召回率对比（图 3）。 Gabriel、Becker、Hoff 与 Stanke 2024，《Bioinformatics》图 3，doi:10.1093/bioinformatics/btae685，PMC11645249，CC BY。*

![Helixer 2026 exon precision-recall](../../docs/figures/catalog/06_helixer_2026_exon_pr.jpg)

*Helixer 2026 方法论文中的外显子级别精确率-召回率（图 1）。 Holst 等 2026，《Nature Methods》图 1，doi:10.1038/s41592-025-02939-1，PMC13076211，CC BY。*

不论底层采用经典概率图模型还是深度神经网络，基因预测算法都必须从 DNA 序列中识别几类保守特征，包括翻译起始位点（ATG）、剪接位点（GT/AG）、编码潜力曲线与下游 polyA 信号。第四组传统 HMM 预测器正是直接基于这些统计信号构建的，代表工具为 SNAP 与 GlimmerHMM，两者处于互补位置。其中 SNAP 采用可在新基因组上重新训练的半隐马尔可夫模型（semi-HMM），GlimmerHMM 则借助广义隐马尔可夫模型（GHMM）刻画真核外显子与内含子的长度分布。这类传统模型如今很少单独运行。它们通常仅在 MAKER2 或 EVM 的对比和整合流程中作为补充输入。下图示意了计算机基因预测用到的几类主要信号。

![Signals used in gene prediction](../../figures/external/SCH_GSA_02_in_silico_gene_prediction.png)

*图：计算机基因预测用到的信号：polyA 信号、编码潜力曲线，以及起始位点（ATG）和剪接位点（GT/AG）。图片：[In-silico gene prediction.svg](https://commons.wikimedia.org/wiki/File:In-silico_gene_prediction.svg)，HumanAlligator，CC BY 4.0，来自 Wikimedia Commons。*

将局部序列信号组装为合法基因模型时，状态转移拓扑起决定作用。真核生物的内含子可以在密码子的任意相位插入外显子，因此结构预测所用的 HMM 必须按阅读框划分编码状态，只允许相位匹配的剪接转移通过。这套约束能防止拼接后的编码区发生移码。Tiberius 的解码层沿用了这一按阅读框划分的状态机设计。阅读基因注释与同源分析文献时，还常遇到另一类名为 profile 隐马尔可夫模型的工具，它以匹配、插入和删除三类状态描述多序列比对中的位点保守性，主要服务于蛋白结构域搜索与远缘同源检索。把基因结构 HMM 与 profile HMM 区分开来，有助于避免混淆结构解码与序列比对两类底层模型。下面两幅图依次展示了 Tiberius 的状态转移结构与 profile 隐马尔可夫模型的基本状态。

![Tiberius HMM states](../../figures/external/tiberius2024_fig2_hmm_states.jpg)

*图：Tiberius 所用 HMM 的状态及转移，编码状态按阅读框划分。引自 Gabriel et al. 2024，《Bioinformatics》，图 2，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*

![Profile hidden Markov model](../../figures/external/SCH_GFA_04_profile_hmm.png)

*图：profile 隐马尔可夫模型的状态：匹配、插入和删除。图片：[Profile Hidden Markov Model.png](https://commons.wikimedia.org/wiki/File:Profile_Hidden_Markov_Model.png)，Accelrys，CC BY 4.0，来自 Wikimedia Commons。*

对于免训练的深度学习预测器，测试物种与训练集的亲缘关系直接制约预测表现。在人、牛和白鲸三个哺乳动物基因组上，将 HelixerPost 的脊椎动物模型、哺乳动物模型与输入 soft-mask 序列的 Tiberius 并行比较可以看到，当训练类群更贴近目标物种且重复区域完成软屏蔽时，外显子、内含子和全基因层面的精确率与召回率整体更高。即便在同一演化大类内部，模型精度也会随着物种分化时间拉长而逐步回落。以小鼠为参照，Tiberius 在不同测试物种上的外显子与基因水平 F1 随分化时间增加呈下降趋势。这一衰减规律划定了模型迁移的边界。若将 Tiberius 用于植物基因组注释，必须加载专门在植物数据上训练的模型权重，不能直接套用哺乳动物模型。下面两幅图分别呈现了多物种精确率与召回率对照，以及物种分化时间对 Tiberius 预测精度的影响。

![Helixer precision and recall](../../figures/external/helixer2026_fig2_pr_vertebrate_mammals.png)

*图：HelixerPost 脊椎动物模型、哺乳动物模型与 Tiberius（含 soft-mask 输入）在人、牛和白鲸上的外显子、基因和内含子精确率与召回率。引自 Holst et al. 2026，《Nature Methods》，图 2，[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)，CC BY 4.0，未作修改。*

![Tiberius accuracy and divergence](../../figures/external/tiberius2024_fig4_accuracy_vs_divergence.jpg)

*图：Tiberius 在各测试物种上的外显子和基因水平 F1，横轴为该物种与小鼠的分化时间。引自 Gabriel et al. 2024，《Bioinformatics》，图 4，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*

以下表格汇总了十二款常用基因预测工具。表格列明了各软件在 A2 阶段的角色定位、适用场景、原始论文、通讯作者与所属机构、文献权威度分档，以及仓库维护时间与评测出处，便于按实际数据条件对照选型。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [AUGUSTUS](https://github.com/Gaius-Augustus/Augustus) | 备选 | 结合 RNA 与蛋白证据提示（hints）的 HMM 基因预测工具。 | [Bioinformatics 2008](https://doi.org/10.1093/bioinformatics/btn013) | Mario Stanke (University of California, Santa Cruz) | 标准 · 2763 次 | GitHub 最后提交 2026-11 |
| [BRAKER4](https://github.com/Gaius-Augustus/BRAKER4) | 默认（S1） | BRAKER4 是 BRAKER3 的 Snakemake 重构版：结合 RNA-seq 和蛋白证据运行 GeneMark-ETP 与 AUGUSTUS，并由 TSEBRA 合并结果。方法论文仍引 BRAKER3（见下）；无法使用容器时回退至基于 braker.pl 的 BRAKER3。仅输入蛋白时，运行的是最早作为 BRAKER2 发表的模式（GeneMark-EP+，doi:10.1093/nargab/lqaa108）。 | [Genome Research 2024](https://doi.org/10.1101/gr.278090.123) | Katharina J. Hoff (Universität Greifswald) | 标准 · 1004 次 | 所引 BRAKER3 论文：在 11 个基因组上优于 BRAKER1、BRAKER2、MAKER2、Funannotate 和 FINDER，转录本 F1 比 BRAKER1/2 平均高约 20 个百分点（doi:10.1101/gr.278090.123）。；GitHub 最后提交 2026-11 |
| [GALBA2](https://github.com/Gaius-Augustus/GALBA2) | 分支 S2 | GALBA2 是 GALBA 的 Snakemake 移植版，利用近缘物种蛋白的 miniprot 比对结果训练 AUGUSTUS（S2）。方法论文仍引 GALBA（见下）；原版 GALBA 作为回退方案。 | [BMC Bioinformatics 2023](https://doi.org/10.1186/s12859-023-05449-z) | Katharina J. Hoff (Universität Greifswald) | 成熟 · 127 次 | GitHub 最后提交 2026-11 |
| [SNAP](https://github.com/KorfLab/SNAP) | 备选 | 可在新基因组上重新训练的半隐马尔可夫（semi-HMM）从头基因预测工具。 | [BMC Bioinformatics 2004](https://doi.org/10.1186/1471-2105-5-59) | Ian F. Korf (Wellcome Sanger Institute) | 标准 · 3585 次 | GitHub 最后提交 2022-10 |
| [GlimmerHMM](https://ccb.jhu.edu/software/glimmerhmm/) | 备选 | 基于广义隐马尔可夫模型（GHMM）的真核从头基因预测工具。 | [Bioinformatics 2004](https://doi.org/10.1093/bioinformatics/bth315) | William H. Majoros | 标准 · 2180 次 | 无摘要或仓库说明可引；见原文 |
| [Tiberius](https://github.com/Gaius-Augustus/Tiberius) | 分支 S13 | 结合端到端深度学习与 HMM 的从头基因预测工具。 | [Bioinformatics 2024](https://doi.org/10.1093/bioinformatics/btae685) | Lars Gabriel (Universität Greifswald) +1 | 较新 · 69 次 | 作者：在哺乳动物基因组上训练和测试；人类基因层面 F1 为 62%，次优从头工具为 21%，从头精度可与 BRAKER3 相当（doi:10.1093/bioinformatics/btae685）。用于植物需有植物训练的模型。；作者摘要原句：“It significantly outperforms existing ab initio methods, achieving F1 scores of 62% at gene level for the human genome, compared to 21% for the next best ab initio method.”；GitHub 最后提交 2026-11 |
| [GeneMark-ETP](https://github.com/gatech-genemark/GeneMark-ETP) | 备选 | 整合转录本与蛋白证据并支持自训练的基因预测工具（BRAKER3 的核心组件）。 | [Genome Research 2024](https://doi.org/10.1101/gr.278373.123) | Mark Yu. Borodovsky (Georgia Institute of Technology) | 成熟 · 276 次 | 作者摘要原句：“GeneMark-ETP outperforms gene finders using a single type of extrinsic evidence.”；GitHub 最后提交 2025-04 |
| [ANNEVO](https://github.com/xjtu-omics/ANNEVO) | 分支 S13 | 对演化上下文建模的深度学习从头基因注释工具。 [preprint] | [Nature Methods 2026](https://doi.org/10.21203/rs.3.rs-6402260/v1) | Kai Ye (First Affiliated Hospital of Xi'an Jiaotong University) | 较新 · 56 次 | 作者摘要原句：“Through extensive benchmarking on 566 species, we demonstrate that ANNEVO significantly outperforms existing ab initio methods and achieves performance comparable to state-of-the-art annotation pipelines.”；GitHub 最后提交 2026-08 |
| [Helixer](https://github.com/weberlab-hhu/Helixer) | 分支 S13 | 结合深度学习与 HMM 的从头基因预测工具，仅凭基因组序列即可运行，自带预训练植物模型；作为 S13 对照轨道。2020 年论文（doi:10.1093/bioinformatics/btaa1044）描述的是早期逐碱基预测版本。 | [Nature Methods 2025](https://doi.org/10.1038/s41592-025-02939-1) | Marie Bolger (Forschungszentrum Jülich) | 成熟 · 239 次 | 作者摘要原句：“The accurate identification of genes is vital for understanding biological function, yet this remains challenging across many newly sequenced or less-studied species.”；GitHub 最后提交 2026-11 |
| [GeneMark-ES](https://github.com/gatech-genemark/GeneMark-E-Docs) | 备选 | 无需外部证据的自训练从头基因预测；GeneMark-ET/EP+/ETP 的基础。 | [Nucleic Acids Research 2005](https://doi.org/10.1093/nar/gki937) | Alexandre Lomsadze (Georgia Institute of Technology) | 标准 · 1098 次 | GitHub 最后提交 2020-10 |
| [GeneMark-ET](https://github.com/gatech-genemark/GeneMark-E-Docs) | 备选 | 以 RNA-seq 内含子提示引导的 GeneMark 自训练；BRAKER1 内部使用。 | [Nucleic Acids Research 2014](https://doi.org/10.1093/nar/gku557) | Mark Yu. Borodovsky (Georgia Institute of Technology) | 标准 · 607 次 | 作者摘要原句：“We demonstrated in computational experiments that the proposed method of incorporation of 'unassembled' RNA-Seq reads improves the accuracy of gene prediction; particularly, for the 1.3 GB genome of Aedes aegypti the mean value of prediction Sensitivity and …”；GitHub 最后提交 2020-10 |
| [BRAKER2](https://github.com/Gaius-Augustus/BRAKER) | 备选 | 缺少 RNA-seq 时用蛋白提示训练的 BRAKER 模式（GeneMark-EP+ 与 AUGUSTUS）。 | [NAR Genomics and Bioinformatics 2021](https://doi.org/10.1093/nargab/lqaa108) | Mark Yu. Borodovsky (Georgia Institute of Technology) | 标准 · 1815 次 | GitHub 最后提交 2026-11 |

独立跨物种评测表明，从头预测的实际效果高度依赖组装连续性与外部证据配置。G3PO 基准研究基于 147 个物种的人工核对基因，对常用从头预测工具开展了系统评测，结论指出在草图组装上仅凭序列从头预测基因结构非常困难（doi:10.1186/s12864-020-6707-9）。碎片化组装会直接打断外显子链条。组装缺口与局部碱基错误也会导致阅读框截断和剪接误判。在植物基因组方面，一项覆盖五个植物基因组、系统比较 BRAKER 与 MAKER 的研究明确建议，将证据预测与从头预测结合使用（doi:10.1002/aps3.11533）。在拥有转录组或近缘蛋白数据时，注释实践仍应以证据引导的 S1 或 S2 流程为主线，并以深度学习预测器作为 S13 独立对照轨道排查遗漏位点与边界差异。
