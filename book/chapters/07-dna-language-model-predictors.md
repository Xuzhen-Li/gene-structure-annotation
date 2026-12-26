# Chapter 7. DNA language-model predictors

*This chapter reproduces [README section 6](../../README.md#section-6): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

DNA language-model gene predictors, used here as an S13 compare track unless a documented exception applies.

**Needs:** the soft-masked genome and a GPU for the usual S13 compare. Treat the output as a compare track unless a documented exception applies. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Gene callers built on language models* (alternatives): Carbon-A + Carbon Annotation Database (CADB), GENATATORs. Use as comparison tracks only; check against BUSCO and PSAURON before trusting.
- *Nucleotide-level segmenters* (alternatives): SegmentNT, Nucleotide Transformer v3 (NTv3), GENA-LM. Output per-base exon, intron and splice-site probabilities; useful as hints, not as final models.
- *Foundation models (features only)* (complementary): AgroNT, PlantCaduceus, Evo 2. Plant-trained AgroNT and PlantCaduceus, plus cross-domain Evo 2: provide embeddings and variant effects, not gene models.

![Helixer prediction process](../../figures/external/helixer2026_fig3_prediction_process.png)

*Figure. How Helixer predicts gene models: per-base class and phase probabilities from convolutional and bidirectional LSTM layers are turned into gene models by an HMM. From Holst et al. 2026, Nature Methods, Fig. 3, [doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1), CC BY 4.0, unchanged.*

![Tiberius CNN-LSTM architecture](../../figures/external/tiberius2024_fig1_cnn_lstm_architecture.jpg)

*Figure. The CNN-LSTM architecture of Tiberius, ending in an HMM layer that outputs complete gene structures. From Gabriel et al. 2024, Bioinformatics, Fig. 1, [doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685), CC BY 4.0, unchanged.*

![SegmentNT position bias](../../figures/external/segmentnt2026_fig2_position_bias_apoe.jpg)

*Figure. SegmentNT exon probabilities across APOE depend on where a nucleotide sits in the input sequence. From Ebbert et al. 2026, Nucleic Acids Research, Fig. 2, [doi:10.1093/nar/gkag704](https://doi.org/10.1093/nar/gkag704), CC BY 4.0, unchanged.*

![Helixer precision and recall](../../figures/external/helixer2026_fig2_pr_vertebrate_mammals.png)

*Figure. Exon, gene and intron precision and recall of the HelixerPost vertebrate and mammal models and of Tiberius (with and without soft-masked input) in human, cattle and beluga whale. From Holst et al. 2026, Nature Methods, Fig. 2, [doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1), CC BY 4.0, unchanged.*

![Tiberius accuracy and divergence](../../figures/external/tiberius2024_fig4_accuracy_vs_divergence.jpg)

*Figure. Exon- and gene-level F1 of Tiberius for test species against their divergence time from mouse. From Gabriel et al. 2024, Bioinformatics, Fig. 4, [doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685), CC BY 4.0, unchanged.*


![PlantGFM gene generation and evaluation](../../figures/external/GSA_07_S06_plantgfm2026_fig2_gene_prediction_benchmark.jpg)

*Figure. The plant DNA language model PlantGFM used to generate new gene sequences: the generation workflow, the share of natural genes, generated sequences and negative-control sequences in which Helixer and AUGUSTUS predict a gene, screening of candidate generated genes, language embeddings of natural and generated sequences, and AlphaFold2 models of two generated proteins. From Li et al. 2026, Advanced Science, Fig. 2, [doi:10.1002/advs.75772](https://doi.org/10.1002/advs.75772), CC BY 4.0, unchanged.*

| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [Carbon-A + Carbon Annotation Database (CADB)](https://huggingface.co/HuggingFaceBio/Carbon-A-1.2B) | alternative | 1.2B-parameter encoder predicting protein-coding genes from DNA across eukaryotes with per-gene confidence; CADB applies it to GenBank assemblies (566M loci). | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.10.20.760448) | Qiuyi Li (Beijing Academy of Artificial Intelligence) | newer · 0 | Authors: “Across 42 benchmark genomes, Carbon-A achieves the highest overall nucleotide-, exon-, and gene-level F1 scores among the evaluated models.” |
| [Nucleotide Transformer v3 (NTv3)](https://github.com/instadeepai/nucleotide-transformer) | alternative | Long-context cross-kingdom DNA foundation model; reports gene-annotation performance above ab initio predictors in mammals, plants, insects. | [bioRxiv (Cold Spring Harbor Laboratory) 2025](https://doi.org/10.64898/2025.12.22.695963) | Thomas Pierrot | newer · 48 | Authors: “Leveraging these learned functional representations, NTv3 outperforms leading ab initio gene predictors across mammals, plants and insects, with fewer spurious gene models and improved recovery and reduced fragmentation of long genes.”; GitHub last push 2026-11 |
| GENATATORs | alternative | Ab initio gene annotation with DNA language models (preprint 2026). | [Lecture notes in computer science 2026](https://doi.org/10.64898/2026.06.17.732686) | Aleksei Shmelev (National Research University Higher School of Economics) | newer · 1 | no abstract or repo text available; see paper |
| [AgroNT](https://huggingface.co/InstaDeepAI/agro-nucleotide-transformer-1b) | alternative | DNA language model trained on 48 edible-plant genomes; downstream tasks include regulatory and splice-site style predictions. | [Communications Biology 2024](https://doi.org/10.1038/s42003-024-06465-2) | Thomas Pierrot +1 | established · 148 | Paper: “We present AgroNT, a foundational large language model trained on genomes from 48 plant species with a predominant focus on crop species.” |
| [PlantCaduceus](https://github.com/kuleshov-group/PlantCaduceus) | alternative | Cross-species plant DNA language model at single-nucleotide resolution (splice/TIS/TTS annotation tasks). | [Proceedings of the National Academy of Sciences 2025](https://doi.org/10.1073/pnas.2421738122) | Jingjing Zhai (Cornell University) +3 | established · 114 | Paper: “We introduce PlantCaduceus, a plant DNA LM that learns evolutionary conservation patterns in 16 angiosperm genomes by modeling both DNA strands simultaneously.”; GitHub last push 2026-11 |
| [Evo 2](https://github.com/ArcInstitute/evo2) | alternative | Genome language model across domains of life; zero-shot features for exon/intron and variant effect. | [Nature 2026](https://doi.org/10.1101/2025.02.18.638918) | Patrick D. Hsu (Arc Research Institute) +1 | standard · 722 | Authors: “Evo 2 learns to accurately predict the functional impacts of genetic variation—from noncoding pathogenic mutations to clinically significant BRCA1 variants—without task-specific fine-tuning.”; GitHub last push 2026-06 |
| [SegmentNT](https://github.com/instadeepai/nucleotide-transformer) | alternative | Segments DNA at single-base resolution into exons, introns, splice sites and regulatory elements on a Nucleotide Transformer backbone. | [Nature Methods 2025](https://doi.org/10.1038/s41592-025-02881-2) | Thomas Pierrot | newer · 47 | Paper: “Here we frame the genome annotation problem as multilabel semantic segmentation and introduce a methodology for fine-tuning pretrained DNA foundation models to segment 14 different genic and regulatory elements at single-nucleotide resolution.”; GitHub last push 2026-11 |
| [GENA-LM](https://github.com/AIRI-Institute/GENA_LM) | alternative | Open DNA language models for long inputs with fine-tuned splice-site and annotation tasks; a research comparison track rather than a gene caller. | [Nucleic Acids Research 2025](https://doi.org/10.1093/nar/gkae1310) | Veniamin Fishman (Institute of Cytology and Genetics) +2 | established · 196 | Paper: “To address this need, we introduce GENA language model (GENA-LM), a suite of transformer-based foundational DNA language models capable of handling input lengths up to 36 000 base pairs.”; GitHub last push 2026-11 |
| [DNABERT](https://github.com/jerryji1993/DNABERT) | alternative | Early BERT-style DNA language model; a base model that must be fine-tuned per task, not a gene caller. | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btab083) | Han Liu (Northwestern University) +1 | standard · 1789 | Authors: “We compared DNABERT to the most widely used programs for genome-wide regulatory elements prediction and demonstrate its ease of use, accuracy and efficiency.”; GitHub last push 2026-01 |
| [Nucleotide Transformer](https://github.com/instadeepai/nucleotide-transformer) | alternative | Multi-species DNA foundation models (the v1/v2 line before NTv3); fine-tune or probe for splice sites and similar tasks. | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02523-z) | M. Lopez +1 | standard · 1083 | Authors: “Here, we present an extensive study of foundation models pre-trained on DNA sequences, named Nucleotide Transformer, ranging from 50 million up to 2.5 billion parameters and integrating information from 3,202 human genomes and 850 genomes from diverse species.”; GitHub last push 2026-11 |
| [HyenaDNA](https://github.com/HazyResearch/hyena-dna) | alternative | Long-context DNA model at single-nucleotide resolution (preprint); research use. | [arXiv 2023](https://doi.org/10.48550/arxiv.2306.15794) | Chris Ré | established · 385 | Authors: “HyenaDNA scales sub-quadratically in sequence length (training up to 160x faster than Transformer), uses single nucleotide tokens, and has full global context at each layer.”; GitHub last push 2025-04 |
