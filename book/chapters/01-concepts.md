# Chapter 1. Concepts and principles

## 1.1 What structural annotation produces

Structural annotation finds genes on an assembled genome and writes their coordinates as GFF3, together with the predicted proteins (README, Overview). A gene model is a hierarchy: a gene contains one or more transcripts (mRNA), and each transcript is made of exons, coding sequence (CDS) and untranslated regions (UTR). The names of these parts come from the Sequence Ontology, a controlled vocabulary for the parts of a genomic annotation that makes data exchange and automated reasoning possible ([doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44)). Function (GO, KEGG, names) is a separate layer handled in the sibling repository gene-function-annotation (README, Overview).

![Gene model and GFF3 rows](../../docs/figures/guide/structure_gene_model_gff3_v2.png)

*Figure. A gene model is a hierarchy: one gene, one or more transcripts (mRNA), and exons made of UTR and CDS parts. The table shows the same model as GFF3 rows linked by `ID` and `Parent`, with the CDS phase. Toy coordinates, not a real locus; schematic drawn for this repository.*

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*Figure. Parts of a eukaryotic gene: promoter, enhancers, 5' and 3' UTRs, exons, introns, alternative splicing and the protein domains they encode. Image: “Gene structure eukaryote 2 annotated.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg).*

![Open reading frame](../../figures/external/SCH_GSA_03_open_reading_frame_orf.png)

*Figure. An open reading frame runs from a start to a stop, shown for DNA and for the RNA after transcription and splicing. Image: “DNA ORF.png” by National Human Genome Research Institute, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DNA_ORF.png).*

## 1.2 Why plant genomes are hard

Plant genomes are large, rich in transposable elements and often polyploid, and annotation software is mostly developed on model organisms without broad benchmarks ([doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)). Errors spread: a survey of 30 recently annotated genomes found 605 confirmed chimeric gene models, where adjacent genes were fused into one, most of them in invertebrates and plants ([doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)). Annotation choices also change later analyses: four annotation sources for the same genomes gave markedly different orthology inferences ([doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)).

![Chimeric mis-annotation distribution](../../figures/external/chimeric2025_fig1_distribution.png)

*Figure. Distribution of chimeric mis-annotated genes in RefSeq reference annotations, grouped into invertebrates, plants and vertebrates. From Bachler et al. 2025, BMC Genomics, Fig. 1, [doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w), CC BY 4.0, unchanged.*

![Read-through chimeric RNA](../../figures/external/SCH_GSA_06_readthrough_chimeric_rna.png)

*Figure. RNA polymerase reads through the end of one gene into the next, producing a chimeric read-through transcript. Image: “Read-through chimeric RNA formation.svg” by KaterynaVa, CC0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Read-through_chimeric_RNA_formation.svg).*

![Frederick Sanger](../../figures/external/P_sanger_nlm.jpg)

*Figure. Frederick Sanger, who developed protein and DNA sequencing. Image: “Frederick Sanger2.jpg” by Unknown author, U.S. National Library of Medicine, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg).*

![Christiane Nüsslein-Volhard](../../figures/external/P_nussleinvolhard_2018.jpg)

*Figure. Christiane Nüsslein-Volhard, whose genetic screens in a model organism shaped how genes are studied. Image: “Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg” by OIST, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg).*

## 1.3 Kinds of evidence

- **Transcript evidence.** Short RNA-seq reads are aligned and assembled into transcripts; long reads can give full-length isoforms. The RGASP benchmark showed that most tools find exons well but assembling complete isoforms remains a major challenge ([doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)).
- **Protein evidence.** Proteins from related species are aligned to the genome with spliced alignment. The authors of miniprot report that it is tens of times faster than older aligners with comparable accuracy ([doi:10.1093/bioinformatics/btad014](https://doi.org/10.1093/bioinformatics/btad014)).
- **Ab initio prediction.** Statistical gene finders such as AUGUSTUS and the GeneMark family learn gene structure from the genome itself. The independent G3PO benchmark found ab initio structure prediction very challenging on draft assemblies ([doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)).
- **Deep learning.** Helixer and Tiberius combine neural networks with a hidden Markov model. Helixer offers pretrained models for fungi, plants, vertebrates and invertebrates that need no RNA-seq ([doi:10.1038/s41592-025-02939-1](https://doi.org/10.1038/s41592-025-02939-1)); Tiberius was trained and tested on mammals ([doi:10.1093/bioinformatics/btae685](https://doi.org/10.1093/bioinformatics/btae685)).
- **Transfer from a related annotation.** Liftoff maps genes between assemblies of the same or closely related species ([doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016)); LiftOn adds protein alignments to reach more distant species ([doi:10.1101/gr.279620.124](https://doi.org/10.1101/gr.279620.124)).

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*Figure. DNA is transcribed to mRNA and translated to protein, or transcribed to a non-coding RNA; both routes give a functional product. Image: “DNA to protein or ncRNA.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg).*

## 1.4 Soft-masking repeats

Repeats and transposable elements produce false gene calls if they are left unmarked. Soft-masking writes repeat bases in lower case so that predictors can down-weight them without removing sequence. In this repository the mask uses a trusted TE library built in TE-Lib; the step soft-masks only and never hard-masks for BRAKER or GALBA, and the soft-masked fraction measures similarity to that library, not the TE percentage of the genome (`examples/plant_sim/01_vitis_s1_s7/plan.md` and `env.snippet`).

![Unmasked versus masked genome](../../figures/external/GSA_03_softmask_effect_aps2023_fig5_unmasked_vs_masked.jpg)

*Figure. Transcript counts for the unmasked and masked Liriodendron genome, with tracks of RNA reads, predictions on both genomes and LTR elements. From Vuruputoor et al. 2023, Applications in Plant Sciences, Fig. 5, [doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533), CC BY 4.0, unchanged.*

## 1.5 Combining evidence

No single kind of evidence is enough. A plant benchmark of BRAKER and MAKER on five genomes found that transcripts from RNA alignments alone are not sufficient and recommends combining evidence-based and ab initio prediction ([doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)). EVidenceModeler builds a weighted consensus of all evidence, and its authors report quality approaching manual curation on rice and human ([doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7)). BRAKER3 uses RNA-seq and a protein database together and outperformed BRAKER1, BRAKER2, MAKER2, Funannotate and FINDER on 11 genomes ([doi:10.1101/gr.278090.123](https://doi.org/10.1101/gr.278090.123)).

## 1.6 Measuring quality

Completeness tools (BUSCO, compleasm) count conserved single-copy genes; compleasm reports a 14-fold speed-up over BUSCO on human assemblies ([doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595)). OMArk also checks consistency with related species and reports contamination ([doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w)). PSAURON scores each protein for how likely it is to be a real coding sequence ([doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189)). The repository acceptance levels (L0, L1, L2) are defined in [`docs/EVALUATION.md`](../../docs/EVALUATION.md).

## 1.7 Names

Gene identifiers and names follow community rules; for grapevine the International Grapevine Genome Project set up a nomenclature system ([doi:10.1186/1471-2164-15-1077](https://doi.org/10.1186/1471-2164-15-1077)).
