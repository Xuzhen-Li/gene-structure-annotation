# 第 7 章 DNA 语言模型预测

*本章收录[主页第 6 节](../../README.zh.md#section-6)：该节说明、含论文、实验室、权威度和评价的完整工具表，以及评测要点。链接指回仓库。*

基于 DNA 语言模型的基因预测工具；除非另有书面说明，在本库中仅作 S13 对照轨道。

**需要：** 已做 soft-mask 的基因组，以及运行常规 S13 对照所需的 GPU。除非另有书面说明，输出结果仅作对照轨道。[按场景列出的数据需求](../../README.zh.md#data-needs)

**分组：**
- *基于语言模型的基因预测*（可替代）：Carbon-A + Carbon Annotation Database (CADB)、GENATATORs。仅作对照轨道；采信前先用 BUSCO 和 PSAURON 核对。
- *碱基级切分模型*（可替代）：SegmentNT、Nucleotide Transformer v3 (NTv3)、GENA-LM。逐碱基输出外显子/内含子/剪接位点概率；适合作为提示，不能直接用作最终模型。
- *基础模型（只提供特征）*（互补）：AgroNT、PlantCaduceus、Evo 2。基于植物训练的 AgroNT、PlantCaduceus 以及跨物种的 Evo 2：提供序列嵌入与变异效应，不直接输出基因模型。

![Helixer prediction process](../../figures/external/helixer2026_fig3_prediction_process.png)

*图：Helixer 的预测过程：卷积层和双向 LSTM 逐碱基给出类别和相位概率，再由 HMM 整理成基因模型。引自 Holst et al. 2026，《Nature Methods》，图 3，[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)，CC BY 4.0，未作修改。*

![Tiberius CNN-LSTM architecture](../../figures/external/tiberius2024_fig1_cnn_lstm_architecture.jpg)

*图：Tiberius 的 CNN-LSTM 结构，最后由 HMM 层给出完整的基因结构。引自 Gabriel et al. 2024，《Bioinformatics》，图 1，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*

![SegmentNT position bias](../../figures/external/segmentnt2026_fig2_position_bias_apoe.jpg)

*图：SegmentNT 对 APOE 给出的外显子概率，随核苷酸在输入序列中的位置而变化。引自 Ebbert et al. 2026，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkag704](https://doi.org/10.1093/nar/gkag704)，CC BY 4.0，未作修改。*

![Helixer precision and recall](../../figures/external/helixer2026_fig2_pr_vertebrate_mammals.png)

*图：HelixerPost 脊椎动物模型、哺乳动物模型与 Tiberius（含 soft-mask 输入）在人、牛和白鲸上的外显子、基因和内含子精确率与召回率。引自 Holst et al. 2026，《Nature Methods》，图 2，[doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)，CC BY 4.0，未作修改。*

![Tiberius accuracy and divergence](../../figures/external/tiberius2024_fig4_accuracy_vs_divergence.jpg)

*图：Tiberius 在各测试物种上的外显子和基因水平 F1，横轴为该物种与小鼠的分化时间。引自 Gabriel et al. 2024，《Bioinformatics》，图 4，[doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)，CC BY 4.0，未作修改。*


![PlantGFM gene generation and evaluation](../../figures/external/GSA_07_S06_plantgfm2026_fig2_gene_prediction_benchmark.jpg)

*图：植物 DNA 语言模型 PlantGFM 用于生成新的基因序列：生成流程；Helixer 和 AUGUSTUS 在天然基因、生成序列和阴性对照序列中预测到基因的比例；候选生成基因的筛选；天然基因与生成序列的语言模型嵌入；以及两个生成蛋白的 AlphaFold2 预测结构。引自 Li et al. 2026，《Advanced Science》，图 2，[doi:10.1002/advs.75772](https://doi.org/10.1002/advs.75772)，CC BY 4.0，未作修改。*

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [Carbon-A + Carbon Annotation Database (CADB)](https://huggingface.co/HuggingFaceBio/Carbon-A-1.2B) | 备选 | 含 1.2B 参数的编码器模型，直接从真核生物 DNA 预测蛋白编码基因并给出单基因置信度；配套 CADB 库已将其用于注释 GenBank 组装（共 566M 个位点）。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.10.20.760448) | Qiuyi Li (Beijing Academy of Artificial Intelligence) | 较新 · 0 次 | 作者摘要原句：“Across 42 benchmark genomes, Carbon-A achieves the highest overall nucleotide-, exon-, and gene-level F1 scores among the evaluated models.” |
| [Nucleotide Transformer v3 (NTv3)](https://github.com/instadeepai/nucleotide-transformer) | 备选 | 长上下文跨界 DNA 基础模型；文中报告其在哺乳动物、植物与昆虫上的基因注释表现优于传统从头预测工具。 | [bioRxiv (Cold Spring Harbor Laboratory) 2025](https://doi.org/10.64898/2025.12.22.695963) | Thomas Pierrot | 较新 · 48 次 | 作者摘要原句：“Leveraging these learned functional representations, NTv3 outperforms leading ab initio gene predictors across mammals, plants and insects, with fewer spurious gene models and improved recovery and reduced fragmentation of long genes.”；GitHub 最后提交 2026-11 |
| GENATATORs | 备选 | 基于 DNA 语言模型的从头基因注释工具（2026 预印本）。 | [Lecture notes in computer science 2026](https://doi.org/10.64898/2026.06.17.732686) | Aleksei Shmelev (National Research University Higher School of Economics) | 较新 · 1 次 | 无摘要或仓库说明可引；见原文 |
| [AgroNT](https://huggingface.co/InstaDeepAI/agro-nucleotide-transformer-1b) | 备选 | 在 48 个食用植物基因组上训练的 DNA 语言模型，下游可用于调控元件与剪接位点等预测任务。 | [Communications Biology 2024](https://doi.org/10.1038/s42003-024-06465-2) | Thomas Pierrot +1 | 成熟 · 148 次 | 论文摘要：“We present AgroNT, a foundational large language model trained on genomes from 48 plant species with a predominant focus on crop species.” |
| [PlantCaduceus](https://github.com/kuleshov-group/PlantCaduceus) | 备选 | 单碱基分辨率的跨物种植物 DNA 语言模型，支持剪接位点、TIS 与 TTS 等注释任务。 | [Proceedings of the National Academy of Sciences 2025](https://doi.org/10.1073/pnas.2421738122) | Jingjing Zhai (Cornell University) +3 | 成熟 · 114 次 | 论文摘要：“We introduce PlantCaduceus, a plant DNA LM that learns evolutionary conservation patterns in 16 angiosperm genomes by modeling both DNA strands simultaneously.”；GitHub 最后提交 2026-11 |
| [Evo 2](https://github.com/ArcInstitute/evo2) | 备选 | 跨生命域的基因组语言模型，提供外显子/内含子边界识别与变异效应预测的零样本（zero-shot）特征。 | [Nature 2026](https://doi.org/10.1101/2025.02.18.638918) | Patrick D. Hsu (Arc Research Institute) +1 | 标准 · 722 次 | 作者摘要原句：“Evo 2 learns to accurately predict the functional impacts of genetic variation—from noncoding pathogenic mutations to clinically significant BRCA1 variants—without task-specific fine-tuning.”；GitHub 最后提交 2026-06 |
| [SegmentNT](https://github.com/instadeepai/nucleotide-transformer) | 备选 | 以 Nucleotide Transformer 为主干，在单碱基分辨率上将 DNA 切分为外显子、内含子、剪接位点和调控元件。 | [Nature Methods 2025](https://doi.org/10.1038/s41592-025-02881-2) | Thomas Pierrot | 较新 · 47 次 | 论文摘要：“Here we frame the genome annotation problem as multilabel semantic segmentation and introduce a methodology for fine-tuning pretrained DNA foundation models to segment 14 different genic and regulatory elements at single-nucleotide resolution.”；GitHub 最后提交 2026-11 |
| [GENA-LM](https://github.com/AIRI-Institute/GENA_LM) | 备选 | 面向长序列输入的开源 DNA 语言模型，含剪接位点和注释微调任务；仅作研究对照轨道，并非基因预测器。 | [Nucleic Acids Research 2025](https://doi.org/10.1093/nar/gkae1310) | Veniamin Fishman (Institute of Cytology and Genetics) +2 | 成熟 · 196 次 | 论文摘要：“To address this need, we introduce GENA language model (GENA-LM), a suite of transformer-based foundational DNA language models capable of handling input lengths up to 36 000 base pairs.”；GitHub 最后提交 2026-11 |
| [DNABERT](https://github.com/jerryji1993/DNABERT) | 备选 | 较早的 BERT 式 DNA 语言模型；需按任务微调的基础模型，不是基因预测器。 | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab083) | Han Liu (Northwestern University) +1 | 标准 · 1789 次 | 作者摘要原句：“We compared DNABERT to the most widely used programs for genome-wide regulatory elements prediction and demonstrate its ease of use, accuracy and efficiency.”；GitHub 最后提交 2026-01 |
| [Nucleotide Transformer](https://github.com/instadeepai/nucleotide-transformer) | 备选 | 多物种 DNA 基础模型（NTv3 之前的 v1/v2）；可微调或探针用于剪接位点等任务。 | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02523-z) | M. Lopez +1 | 标准 · 1083 次 | 作者摘要原句：“Here, we present an extensive study of foundation models pre-trained on DNA sequences, named Nucleotide Transformer, ranging from 50 million up to 2.5 billion parameters and integrating information from 3,202 human genomes and 850 genomes from diverse species.”；GitHub 最后提交 2026-11 |
| [HyenaDNA](https://github.com/HazyResearch/hyena-dna) | 备选 | 单碱基分辨率的长上下文 DNA 模型（预印本）；研究用途。 | [arXiv 2023](https://doi.org/10.48550/arxiv.2306.15794) | Chris Ré | 成熟 · 385 次 | 作者摘要原句：“HyenaDNA scales sub-quadratically in sequence length (training up to 160x faster than Transformer), uses single nucleotide tokens, and has full global context at each layer.”；GitHub 最后提交 2025-04 |
