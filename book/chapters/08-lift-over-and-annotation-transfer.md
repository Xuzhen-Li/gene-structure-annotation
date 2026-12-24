# Chapter 8. Lift-over and annotation transfer

*This chapter reproduces [README section 7](../../README.md#section-7): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Transfer of a close, curated annotation onto a new assembly (A2b / S11 / S4).

**Needs:** a close, curated reference GFF (same species or a trusted haplotype) plus the target genome; gap-fill evidence if claiming full S11 rather than S11-lite. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Coordinate lift* (alternatives): Liftoff, LiftOn, Comparative Annotation Toolkit (CAT), GrAnnoT. Prefer LiftOn (protein-aware) over Liftoff for a close curated reference (S11); use CAT for multiple genomes via a HAL alignment, and GrAnnoT across a pangenome graph.
- *Homology-based prediction* (alternatives): GeMoMa, TOGA2. GeMoMa predicts new models from reference proteins and intron positions; TOGA2 projects genes through whole-genome alignment chains and infers orthology. Both suit more distant references than a coordinate lift.
- *Check and polish after transfer* (complementary): LiftoffTools, GENESPACE, SynGAP. LiftoffTools reports changed genes and GENESPACE shows synteny gaps (checks); SynGAP then fixes missing or split models.

![LiftoffTools gene order dot plot](../../figures/external/liftofftools_fig1_grch38_chm13_gene_order_dotplot.jpg)

*Figure. LiftoffTools dot plot of gene order in GRCh38 versus CHM13 after annotation liftover, coloured by sequence identity. From Shumate and Salzberg, LiftoffTools, F1000Research, Fig. 1, [doi:10.12688/f1000research.124059.2](https://doi.org/10.12688/f1000research.124059.2), CC BY 4.0, unchanged.*

![GeMoMa reference species](../../figures/external/gemoma2018_fig3_sn_sp_reference_species.jpg)

*Figure. Gene sensitivity and specificity of GeMoMa on D. melanogaster using different or multiple reference species. From Keilwagen et al. 2018, BMC Bioinformatics, Fig. 3, [doi:10.1186/s12859-018-2203-5](https://doi.org/10.1186/s12859-018-2203-5), CC BY 4.0, unchanged.*

![GENESPACE synteny map](../../figures/external/genespace2022_fig3_grass_riparian_synteny.jpg)

*Figure. GENESPACE riparian synteny map across eight grass genomes, with the share of maize gene models lacking syntenic orthologs. From Lovell et al. 2022, eLife, Fig. 3, [doi:10.7554/eLife.78526](https://doi.org/10.7554/eLife.78526), CC BY 4.0, unchanged.*


| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [GeMoMa](https://www.jstacs.de/index.php/GeMoMa) | branch S2 | Homology-based gene prediction using intron-position conservation and optional RNA-seq. | [Methods in molecular biology 2019](https://doi.org/10.1007/978-1-4939-9173-0_9) | Jens Keilwagen (Julius Kühn-Institut) | standard · 617 | no abstract or repo text available; see paper |
| [Liftoff](https://github.com/agshumate/Liftoff) | branch S11 | Maps gene annotation from a reference to a target assembly of the same/close species. | [Bioinformatics 2021](https://doi.org/10.1093/bioinformatics/btaa1016) | Alaina Shumate (Johns Hopkins University) | standard · 1144 | Authors: “We show that Liftoff can accurately map 99.9% of genes between two versions of the human reference genome with an average sequence identity >99.9%.”; GitHub last push 2023-08 |
| [LiftOn](https://github.com/Kuanhao-Chao/LiftOn) | branch S11 | Combines DNA (Liftoff) and protein (miniprot) alignments to improve lift-over. | [Genome Research 2024](https://doi.org/10.1101/gr.279620.124) | Kuan-Hao Chao (Johns Hopkins University) | newer · 51 | Authors: “Here we introduce LiftOn, a homology-based software tool that integrates DNA and protein alignments to enhance the accuracy of genome-scale annotation and to allow mapping between relatively distant species.”; GitHub last push 2026-10 |
| [Comparative Annotation Toolkit (CAT)](https://github.com/ComparativeGenomicsToolkit/Comparative-Annotation-Toolkit) | branch S11 | Projects annotation through a Cactus whole-genome alignment and merges with ab initio. | [Genome Research 2018](https://doi.org/10.1101/gr.233460.117) | Benedict Paten (Howard Hughes Medical Institute) | established · 141 | Authors: “We show that CAT can be used to improve annotations on the rat genome, annotate the great apes, annotate a diverse set of mammals, and annotate personal, diploid human genomes.”; GitHub last push 2025-05 |
| [GrAnnoT](https://forge.ird.fr/diade/dynadiv/grannot) | alternative | Transfers GFF3 annotation through a pangenome graph (GFA) to embedded genomes; outputs graph annotation (GAF) and per-genome GFF3. | [Peer Community Journal 2025](https://doi.org/10.24072/pcjournal.651) | François Sabot (Institut de Recherche pour le Développement) | newer · 10 | Paper: “We introduce here GrAnnoT, a tool designed for an efficient and reliable integration of annotation information in such variation graphs.” |
| [TOGA2](https://github.com/hillerlab/TOGA2) | alternative | TOGA2 is the faster successor to TOGA that integrates annotation projection with orthology inference from whole-genome alignments. The method paper is TOGA (below). | [Science 2023](https://doi.org/10.1126/science.abn3107) | Michael Hiller (Goethe University Frankfurt) +1 | established · 237 | GitHub last push 2026-11 |
| [LiftoffTools](https://github.com/agshumate/LiftoffTools) | alternative | Compares annotations mapped between assemblies: sequence variants in genes, synteny, copy-number changes. | [F1000Research 2022](https://doi.org/10.12688/f1000research.124059.2) | Alaina Shumate (Johns Hopkins University) | niche · 22 | Paper: “Here we present LiftoffTools, a toolkit to automate the detection and analysis of gene sequence variants, synteny, and gene copy number changes.”; GitHub last push 2023-08 |
| [GENESPACE](https://github.com/jtlovell/GENESPACE) | alternative | Synteny-constrained orthology across genomes; finds missing/extra genes in syntenic context. | [eLife 2022](https://doi.org/10.7554/eLife.78526) | John T. Lovell (Lawrence Berkeley National Laboratory) | established · 439 | Paper: “Here, we present GENESPACE, which addresses these challenges by integrating conserved gene order and orthology to define the expected physical position of all genes across multiple genomes.”; GitHub last push 2025-01 |
| [SynGAP](https://github.com/yanyew/SynGAP) | alternative | Uses synteny with a related annotated genome to identify and fix missing, split or merged gene models; serves as the LM05 polish step across haplotypes. | [Genome biology 2024](https://doi.org/10.1186/s13059-024-03359-8) | Chengjie Chen (South China Agricultural University) +1 | newer · 18 | Authors: “SynGAP offers exceptional capabilities in the improvement of gene structure annotation quality and the profiling of integrative gene synteny between species.”; GitHub last push 2025-12 |
| [AugustusCGP](https://github.com/Gaius-Augustus/Augustus) | alternative | Comparative mode of AUGUSTUS that predicts genes in several aligned genomes at once; used by CAT. | [Bioinformatics 2016](https://doi.org/10.1093/bioinformatics/btw494) | Stefanie König (Universität Greifswald) +1 | niche · 70 | GitHub last push 2026-11 |
