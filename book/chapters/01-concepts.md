# Chapter 1. Concepts and principles

## 1.1 What structural annotation produces

Structural annotation locates genes on an assembled genome, records their coordinates in GFF3 format, and generates the corresponding predicted proteins (README, Overview). Each gene model follows a nested hierarchy. A single gene contains one or more transcripts (mRNA), and each transcript consists of exons, coding sequence (CDS), and untranslated regions (UTR). The terms defining these components come from the Sequence Ontology, a controlled vocabulary for genomic annotation features that enables data exchange and automated reasoning ([doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44)). Function (GO, KEGG, and names) occupies a separate layer handled in the sibling repository gene-function-annotation (README, Overview).

![Gene model and GFF3 rows](../../docs/figures/guide/structure_gene_model_gff3_v2.png)

*Figure. A gene model is a hierarchy: one gene, one or more transcripts (mRNA), and exons made of UTR and CDS parts. The table shows the same model as GFF3 rows linked by `ID` and `Parent`, with the CDS phase. Toy coordinates, not a real locus; schematic drawn for this repository.*

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*Figure. Parts of a eukaryotic gene: promoter, enhancers, 5' and 3' UTRs, exons, introns, alternative splicing and the protein domains they encode. Image: “Gene structure eukaryote 2 annotated.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg).*

![Open reading frame](../../figures/external/SCH_GSA_03_open_reading_frame_orf.png)

*Figure. An open reading frame runs from a start to a stop, shown for DNA and for the RNA after transcription and splicing. Image: “DNA ORF.png” by National Human Genome Research Institute, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DNA_ORF.png).*

## 1.2 Why plant genomes are hard

Plant genomes are typically large, dense with transposable elements, and frequently polyploid, yet most annotation tools were developed on model organisms without broad benchmarks ([doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)). Annotation errors propagate downstream. A survey of 30 recently annotated genomes confirmed 605 chimeric gene models in which adjacent genes had been fused into one, with most instances occurring in invertebrates and plants ([doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)). Choices made during annotation also shift later analyses. Comparing four annotation sources on the same genomes yielded markedly different orthology inferences ([doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)).

![Chimeric mis-annotation distribution](../../figures/external/chimeric2025_fig1_distribution.png)

*Figure. Distribution of chimeric mis-annotated genes in RefSeq reference annotations, grouped into invertebrates, plants and vertebrates. From Bachler et al. 2025, BMC Genomics, Fig. 1, [doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w), CC BY 4.0, unchanged.*

![Read-through chimeric RNA](../../figures/external/SCH_GSA_06_readthrough_chimeric_rna.png)

*Figure. RNA polymerase reads through the end of one gene into the next, producing a chimeric read-through transcript. Image: “Read-through chimeric RNA formation.svg” by KaterynaVa, CC0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Read-through_chimeric_RNA_formation.svg).*

![Frederick Sanger](../../figures/external/P_sanger_nlm.jpg)

*Figure. Frederick Sanger, who developed protein and DNA sequencing. Image: “Frederick Sanger2.jpg” by Unknown author, U.S. National Library of Medicine, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg).*

![Christiane Nüsslein-Volhard](../../figures/external/P_nussleinvolhard_2018.jpg)

*Figure. Christiane Nüsslein-Volhard, whose genetic screens in a model organism shaped how genes are studied. Image: “Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg” by OIST, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg).*

## 1.3 Kinds of evidence

External alignment evidence comes in two main forms: transcripts and proteins. For transcript evidence, short RNA-seq reads are aligned to the genome and assembled into candidate transcripts, whereas long reads can capture full-length isoforms directly. Even so, the RGASP benchmark showed that while most tools identify individual exons reliably, reconstructing complete isoforms remains a major challenge ([doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)). Protein evidence aligns proteins from related species to the genome through spliced alignment, and the authors of miniprot report that it runs tens of times faster than older aligners with comparable accuracy ([doi:10.1093/bioinformatics/btad014](https://doi.org/10.1093/bioinformatics/btad014)).

Other methods infer gene boundaries directly from the genomic sequence. Classical ab initio gene finders, including AUGUSTUS and the GeneMark family, fit statistical models to learn gene structure from the genome itself, though the independent G3PO benchmark found ab initio structure prediction very challenging on draft assemblies ([doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)). Deep learning extends this sequence-based route by pairing neural networks with a hidden Markov model, as implemented in Helixer and Tiberius. Helixer supplies pretrained models for fungi, plants, vertebrates, and invertebrates without requiring RNA-seq ([doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)), while Tiberius was trained and tested on mammals ([doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)).

Gene models can also be transferred directly from a related annotation. Liftoff maps genes across assemblies of the same or closely related species ([doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016)). Building on that approach, LiftOn incorporates protein alignments so that annotations can be projected onto more distant species ([doi:10.1101/gr.279620.124](https://doi.org/10.1101/gr.279620.124)).

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*Figure. DNA is transcribed to mRNA and translated to protein, or transcribed to a non-coding RNA; both routes give a functional product. Image: “DNA to protein or ncRNA.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg).*

![Five evidence classes for gene structure annotation](../../figures/external/GSA_01_S07_five_evidence_classes_gene_locus.png)

*Figure: Alignment of the five primary classes of eukaryotic gene structure annotation evidence (transcript reads and full-length cDNAs, homologous protein CDS matches, ab initio HMM state paths, DNA language model splice and coding scores, and syntenic lift-over transfer) across a single three-exon genomic locus. Schematic drawn for this book.*

## 1.4 Soft-masking repeats

Unmarked repeats and transposable elements generate false gene calls during prediction. Soft-masking addresses this problem by writing repetitive bases in lowercase, allowing gene finders to down-weight repeat intervals without deleting underlying sequence. In this repository, masking relies on a trusted TE library built in TE-Lib. The pipeline applies soft-masking exclusively and never hard-masks assemblies before BRAKER or GALBA. The resulting soft-masked fraction reflects sequence similarity to that specific library, and it should not be interpreted as the TE percentage of the genome (`examples/plant_sim/01_vitis_s1_s7/plan.md` and `env.snippet`).

![Unmasked versus masked genome](../../figures/external/GSA_03_softmask_effect_aps2023_fig5_unmasked_vs_masked.jpg)

*Figure. Transcript counts for the unmasked and masked Liriodendron genome, with tracks of RNA reads, predictions on both genomes and LTR elements. From Vuruputoor et al. 2023, Applications in Plant Sciences, Fig. 5, [doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533), CC BY 4.0, unchanged.*

![Soft-masking versus hard-masking in gene prediction](../../figures/external/GSA_01_S08_soft_vs_hard_masking_gene_prediction.png)

*Figure: Comparison of hard-masking (NNNN) and soft-masking (lowercase acgt) during gene prediction. Hard-masking obscures exon edges and splice junctions, causing truncated models, while soft-masking downweights transposable element initiation without breaking real exon boundaries. Schematic drawn for this book.*

## 1.5 Combining evidence

No single line of evidence suffices on its own. A benchmark comparing BRAKER and MAKER across five plant genomes found that transcripts derived from RNA alignments alone are insufficient and recommends combining evidence-based and ab initio prediction ([doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)). In weighted consensus frameworks, EVidenceModeler combines all available evidence, and its authors report quality approaching manual curation in rice and human ([doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7)). Using RNA-seq together with a protein database, BRAKER3 likewise outperformed BRAKER1, BRAKER2, MAKER2, Funannotate, and FINDER across 11 genomes ([doi:10.1101/gr.278090.123](https://doi.org/10.1101/gr.278090.123)).

## 1.6 Measuring quality

Annotation quality is assessed along complementary axes. Completeness tools such as BUSCO and compleasm count conserved single-copy genes, and compleasm reports a 14-fold speed-up over BUSCO on human assemblies ([doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595)). Going beyond completeness, OMArk checks consistency with related species and reports contamination ([doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)). At the level of individual sequences, PSAURON scores each protein according to how likely it is to be a real coding sequence ([doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189)). The acceptance levels used in this repository (L0, L1, L2) are defined in [`docs/EVALUATION.md`](../../docs/EVALUATION.md).

![Sensitivity and specificity at base, exon and gene levels](../../figures/external/GSA_01_S09_sensitivity_specificity_base_exon_gene.png)

*Figure: Sensitivity (Sn) and specificity (Sp) of gene annotation evaluated at base, exon, and gene levels. Base-level scoring counts partial overlaps, exon-level scoring requires exact 5' and 3' boundaries, and gene-level scoring requires every exon and splice junction of the transcript to match. Schematic drawn for this book.*

## 1.7 Names

Gene identifiers and names follow community rules. For grapevine, the International Grapevine Genome Project established a nomenclature system ([doi:10.1186/1471-2164-15-1077](https://doi.org/10.1186/1471-2164-15-1077)).
