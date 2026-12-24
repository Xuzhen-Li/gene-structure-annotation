# 第 10 章 非编码 RNA 与假基因位点

*本章收录[主页第 9 节](../../README.zh.md#section-9)：该节说明、含论文、实验室、权威度和评价的完整工具表，以及评测要点。链接指回仓库。*

蛋白编码草案之外的位点：tRNA、rRNA、miRNA、lncRNA 与假基因。

**需要：** 基因组序列；许多 ncRNA 工具还需协方差模型或参考 RNA 集。除非另有书面的合并规则，蛋白编码草案与 ncRNA 位点应作为独立产物分别保存。[按场景列出的数据需求](../../README.zh.md#data-needs)

**分组：**
- *结构型 ncRNA*（互补）：Infernal 1.1、tRNAscan-SE 2.0、ARAGORN、barrnap、RNAmmer。Infernal 配合 Rfam 可覆盖大多数家族；tRNA 用 tRNAscan-SE，rRNA 用 barrnap。
- *小 RNA 位点*（可替代）：ShortStack 4、miRDeep-P2。需要小 RNA 测序数据；按第 14 节的植物标准判定 miRNA。
- *编码潜力（投票）*（互补）：CPC2、CPAT、LncFinder、FEELnc、PlantLncBoost、RNAsamba、PLEKv2。选两到三个，取一致的结果；PlantLncBoost 是用植物数据训练的。
- *假基因*（可替代）：PseudoPipe、P-GRe、Shiu lab PseudogenePipeline。在蛋白编码基因集定稿后运行。

![tRNAscan-SE score distributions](../../figures/external/trnascanse2_fig2_score_distributions.jpg)

*图：tRNAscan-SE 2.0 与 1.3 预测的 tRNA 得分分布对比。引自 Chan et al. 2021，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkab688](https://doi.org/10.1093/nar/gkab688)，CC BY 4.0，未作修改。*

![tRNA cloverleaf structure](../../figures/external/GSA_10_S08_trna_cloverleaf_openstax.png)

*图：携带氨基酸的 tRNA 三叶草二级结构及其三维折叠。图片：[Scheme of transfer RNA (tRNA) charged with an amino acid.png](https://commons.wikimedia.org/wiki/File:Scheme_of_transfer_RNA_(tRNA)_charged_with_an_amino_acid.png)，OpenStax，CC BY 4.0，来自 Wikimedia Commons。*

![Rfam taxonomic distribution](../../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*图：Rfam 15 序列库中细胞生物的分类分布。引自 Ontiveros-Palacios et al. 2025，《Nucleic Acids Research》，图 1，[doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023)，CC BY 4.0，未作修改。*

![Types of long non-coding RNA](../../figures/external/SCH_GSA_07_lncrna_types.jpg)

*图：长链非编码 RNA 按位置分类：基因间、内含子、正义、反义和双向。图片：[Types of long-noncoding.jpg](https://commons.wikimedia.org/wiki/File:Types_of_long-noncoding.jpg)，Juliane C. R. Fernandes et al., 2019，CC BY 4.0，来自 Wikimedia Commons。*

![microRNA biogenesis](../../figures/external/SCH_GFA_01_mirna_biogenesis.png)

*图：microRNA 的生成过程及其作用于靶 mRNA 的方式。图片：[MiRNA.svg](https://commons.wikimedia.org/wiki/File:MiRNA.svg)，Kelvinsong，CC BY 3.0，来自 Wikimedia Commons。*

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*图：DNA 转录为 mRNA 再翻译成蛋白，或转录为非编码 RNA；两条路径都产生有功能的产物。图片：[DNA to protein or ncRNA.svg](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg)，Thomas Shafee，CC BY 4.0，来自 Wikimedia Commons。*

![Pseudogene formation](../../figures/external/GSA_10_S07_pseudogene_formation_ijms2016_fig1.jpg)

*图：功能基因如何形成加工型、复制型和反转录转座型假基因。引自 Xiao et al. 2016，《International Journal of Molecular Sciences》，图 1，[doi:10.3390/ijms17121991](https://doi.org/10.3390/ijms17121991)，CC BY 4.0，未作修改。*

![Alex Bateman](../../figures/external/P_alexbateman_ismb2013.jpg)

*图：亚历克斯·贝特曼（Alex Bateman），EMBL-EBI 的 Pfam 和 Rfam 负责人。图片：[Alex Bateman ISMBECCB 2013.jpg](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg)，ismb，CC BY 2.0，来自 Wikimedia Commons。*


| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| ARAGORN | 备选 | 检测 tRNA 与 tmRNA 基因。 | [Nucleic Acids Research 2004](https://doi.org/10.1093/nar/gkh152) | Dean Laslett (Murdoch University) | 标准 · 3084 次 | 作者摘要原句：“ARAGORN achieves a detection sensitivity of 99% from a set of 1290 eubacterial, eukaryotic and archaeal tRNA genes and detects all complete tmRNA sequences in the tmRNA database, improving on the performance of the BRUCE program.” |
| [RNAmmer](https://services.healthtech.dtu.dk/services/RNAmmer-1.2/) | 备选 | 基于 HMM 预测 rRNA 基因。 | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm160) | Karin Lagesen (University of Oslo) | 标准 · 6678 次 | 作者摘要原句：“from running RNAmmer on a large set of genomes indicate that the location of rRNAs can be predicted with a very high level of accuracy.” |
| [CPAT](https://github.com/liguowang/cpat) | 备选 | 无需序列比对的转录本编码潜能评估工具。 | [Nucleic Acids Research 2013](https://doi.org/10.1093/nar/gkt006) | Jean‐Pierre Kocher (Mayo Clinic) +1 | 标准 · 2278 次 | 作者摘要原句：“CPAT software outperformed (sensitivity: 0.96, specificity: 0.97) other state-of-the-art alignment-based software such as Coding-Potential Calculator (sensitivity: 0.99, specificity: 0.74) and Phylo Codon Substitution Frequencies (sensitivity: 0.90, …”；GitHub 最后提交 2024-02 |
| LncFinder | 备选 | 结合多源序列特征与机器学习方法识别 lncRNA 的 R 包。 | [Briefings in Bioinformatics 2018](https://doi.org/10.1093/bib/bby065) | Ying Li (Jilin University) | 成熟 · 184 次 | 作者摘要原句：“Experimental results show that our method outperforms several state-of-the-art tools on multiple species with more robust and satisfactory results.” |
| PseudoPipe | 备选 | 基于同源比对的假基因识别流程。 | [Bioinformatics 2006](https://doi.org/10.1093/bioinformatics/btl116) | Mark Gerstein (Yale University) | 成熟 · 217 次 | 无摘要或仓库说明可引；见原文 |
| [Infernal 1.1](https://github.com/EddyRivasLab/infernal) | 备选 | 基于协方差模型（covariance-model）的 RNA 同源搜索工具（Rfam 的底层引擎）。 | [Bioinformatics 2013](https://doi.org/10.1093/bioinformatics/btt509) | Eric P. Nawrocki (Howard Hughes Medical Institute) | 标准 · 4145 次 | GitHub 最后提交 2026-11 |
| [tRNAscan-SE 2.0](https://github.com/UCSC-LoweLab/tRNAscan-SE) | 备选 | 检测 tRNA 基因，给出反密码子分型（isotype）并标记假 tRNA。 | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab688) | Todd M. Lowe (University of California, Santa Cruz) | 标准 · 2252 次 | 作者摘要原句：“Utilizing a vastly larger training set, we created nearly one hundred specialized isotype- and clade-specific models, greatly improving tRNAscan-SE’s ability to identify and classify both typical and atypical tRNAs.”；GitHub 最后提交 2026-07 |
| [barrnap](https://github.com/tseemann/barrnap) | 备选 | 快速预测 rRNA 位点的工具（内置真核模型）。 | 无文章 | — | 无论文 | 仓库简介：“:microscope: :leo: Microbial RNA annotation”；GitHub 最后提交 2026-04 |
| [ShortStack 4](https://github.com/MikeAxtell/ShortStack) | 备选 | 利用 sRNA-seq 数据注释小 RNA 位点并识别 MIRNA。 | [RNA 2013](https://doi.org/10.1261/rna.035279.112) | Michael J. Axtell (Pennsylvania State University) | 标准 · 579 次 | 作者摘要原句：“In this study, ShortStack is demonstrated to perform accurate annotations and useful descriptions of diverse small RNA genes from four plants (Arabidopsis, tomato, rice, and maize) and three animals (Drosophila, mice, and humans).”；GitHub 最后提交 2025-10 |
| [PlantLncBoost](https://github.com/xuechantian/PlantLncBoost) | 备选 | 基于序列特征与梯度提升算法识别植物 lncRNA。 | [New Phytologist 2025](https://doi.org/10.1111/nph.70211) | Libo Jiang (Shandong University of Technology) +1 | 较新 · 18 次 | 作者摘要原句：“Here, we present PlantLncBoost, a novel computational tool designed to improve the generalization in plant lncRNA identification.”；GitHub 最后提交 2025-03 |
| [FEELnc](https://github.com/tderrien/FEELnc) | 备选 | 从转录本组装结果中注释 lncRNA（含过滤、编码潜能计算与分类模块）。 | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkw1306) | Thomas Derrien (Centre National de la Recherche Scientifique) | 标准 · 544 次 | 作者摘要原句：“Here, we present FEELnc (FlExible Extraction of LncRNAs), an alignment-free program that accurately annotates lncRNAs based on a Random Forest model trained with general features such as multi k-mer frequencies and relaxed open reading frames.”；GitHub 最后提交 2025-07 |
| [CPC2](https://cpc2.gao-lab.org/) | 备选 | 快速计算转录本编码潜能的工具。 | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkx428) | Yu-Jian Kang (Peking University) +2 | 标准 · 1931 次 | 作者摘要原句：“CPC2 runs ∼1000 times faster than CPC1 and exhibits superior accuracy compared with CPC1, especially for long non-coding transcripts.” |
| P-GRe | 备选 | 假基因预测工具：根据母本蛋白定位基因组位点、重建假 CDS、报告移码与提前终止密码子并输出 GFF。 | [Genomics 2026](https://doi.org/10.1016/j.ygeno.2026.111216) | Christophe Dunand (Centre National de la Recherche Scientifique) +1 | 较新 · 3 次 | 作者摘要原句：“The aligner miniprot has been integrated in our pipeline, because of its high speed and sensitivity.” |
| [Shiu lab PseudogenePipeline](https://github.com/ShiuLab/PseudogenePipeline) | 备选 | 经典的植物假基因识别流程，包含重复序列过滤与 GFF 输出。 | 无文章 | — | 无论文 | GitHub 最后提交 2023-06 |
| miRDeep-P2 | 备选 | 采用更新版植物注释标准、从 sRNA-seq 数据中快速发现植物 miRNA 位点。 | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty972) | Xiaozeng Yang (Beijing Academy of Agriculture and Forestry Sciences) | 成熟 · 153 次 | 作者摘要原句：“Taken together, our results demonstrate miRDP2 as a fast and accurate tool for analyzing the miRNA transcriptome in plants.” |
| [RNAsamba](https://github.com/apcamargo/RNAsamba) | 备选 | 利用神经网络根据完整转录本及其 ORF 评估蛋白编码潜力；可作为 lncRNA 与 mRNA 判定的补充投票项。 | [NAR Genomics and Bioinformatics 2020](https://doi.org/10.1093/nargab/lqz024) | Marcelo Falsarella Carazzolle (Universidade Estadual de Campinas (UNICAMP)) | 成熟 · 142 次 | 作者摘要原句：“We evaluated RNAsamba's classification performance using transcripts coming from humans and several other model organisms and show that it recurrently outperforms other state-of-the-art methods.”；GitHub 最后提交 2022-10 |
| [PLEKv2](https://sourceforge.net/projects/plek/) | 备选 | 基于序列特征和 coding-net 模型的无比对 lncRNA/mRNA 分类器；v2 取代了 2014 年基于 k-mer 的 PLEK（doi:10.1186/1471-2105-15-311）。缺乏近缘蛋白库时很实用。 | [BMC Genomics 2024](https://doi.org/10.1186/s12864-024-10662-y) | Aimin Li (Xi'an University of Technology) +1 | 较新 · 18 次 | 作者摘要原句：“To distinguish between lncRNA and mRNA transcripts quickly and accurately, we upgraded the PLEK alignment-free tool to its next version, PLEKv2, and constructed models tailored for both animals and plants.” |
