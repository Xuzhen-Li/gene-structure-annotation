# Chapter 14. Reference databases

*This chapter reproduces [README section 13](../../README.md#section-13): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Reference genomes and annotations used as evidence or as a close GFF.

**Needs:** no extra sequencing — these are reference genomes and annotations used as evidence or as a close GFF. Check that the version matches the one named in METHODS. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Protein evidence sets* (complementary): OrthoDB v12, UniProt 2025. OrthoDB Viridiplantae is the standard protein set for BRAKER3/BRAKER4; GALBA2 needs one or a few close-species proteomes instead; add Swiss-Prot for a small clean set.
- *Comparison gene sets* (complementary): Phytozome, Ensembl Plants (Ensembl Genomes 2022), PLAZA 5.0, NCBI RefSeq, Araport11, PN40024 reference annotation (PN_T2T / v5). Compare gene counts and structures against related species and the grape reference.
- *ncRNA references* (complementary): Rfam 15, RNAcentral. Use Rfam models with Infernal, and RNAcentral to assign names to hits.

![Rfam taxonomic distribution](../../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*Figure. Taxonomic distribution of cellular organisms in Rfamseq 15. From Ontiveros-Palacios et al. 2025, Nucleic Acids Research, Fig. 1, [doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023), CC BY 4.0, unchanged.*

![Ensembl location view](../../figures/external/ensembl2025_fig2_hk1_location_view.jpg)

*Figure. Ensembl location view of the human HK1 gene showing MANE Select, MANE Plus Clinical and GENCODE Primary transcripts. From Dyer et al. 2025, Nucleic Acids Research, Fig. 2, [doi:10.1093/nar/gkae1071](https://doi.org/10.1093/nar/gkae1071), CC BY 4.0, unchanged.*

![Alex Bateman](../../figures/external/P_alexbateman_ismb2013.jpg)

*Figure. Alex Bateman, who leads Pfam and Rfam at EMBL-EBI. Image: “Alex Bateman ISMBECCB 2013.jpg” by ismb, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg).*


| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [RNAcentral](https://rnacentral.org/) | resource | Integrated non-coding RNA sequence database. | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa921) | Zasha Weinberg | established · 441 | no abstract or repo text available; see paper |
| [Phytozome](https://phytozome-next.jgi.doe.gov/) | resource | Plant genome and annotation portal (JGI). | [Nucleic Acids Research 2011](https://doi.org/10.1093/nar/gkr944) | David M. Goodstein (Joint Genome Institute) | standard · 6177 | no abstract or repo text available; see paper |
| [Ensembl Plants (Ensembl Genomes 2022)](https://plants.ensembl.org/) | resource | Plant genomes, gene models and comparative data. | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1007) | Andrew D. Yates (European Bioinformatics Institute) | established · 498 | Authors: “Here, we present our largest increase in plant, metazoan and fungal genomes since the project's inception creating one of the world's most comprehensive genomic resources and describe our efforts to reduce genome redundancy in our Bacteria portal.” |
| [Araport11](https://www.arabidopsis.org/) | resource | Re-annotation of the Arabidopsis Col-0 genome. | [The Plant Journal 2017](https://doi.org/10.1111/tpj.13415) | Christopher D. Town (J. Craig Venter Institute) | standard · 1521 | no abstract or repo text available; see paper |
| [Rfam 15](https://rfam.org) | resource | RNA family covariance models; scan with Infernal cmscan for rRNA, snoRNA, riboswitch-like loci. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1023) | Blake Sweeney (European Bioinformatics Institute) | established · 279 | Authors: “This paper introduces major improvements, including the expansion of Rfamseq to 26 106 genomes, a 76% increase, incorporating the latest UniProt reference proteomes and additional viral genomes.” |
| [OrthoDB v12](https://www.orthodb.org/) | resource | Ortholog catalog whose Viridiplantae protein partition is the standard protein evidence for BRAKER3/BRAKER4 (GALBA/GALBA2 should use one or a few close-species proteomes instead); the same update also refreshes BUSCO lineages. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae987) | Evgeny M. Zdobnov (University of Geneva) +1 | standard · 592 | no abstract or repo text available; see paper |
| [UniProt 2025](https://www.uniprot.org/) | resource | Curated Swiss-Prot plant proteins provide a compact, clean evidence set for protein hints and GeneValidator checks. | [Nucleic Acids Research 2024](https://doi.org/10.1093/nar/gkae1010) | Jian Zhang | standard · 3617 | Paper: “In this publication, we describe ongoing changes to our production pipeline to limit the sequences available in UniProtKB to high-quality, non-redundant reference proteomes.” |
| [PLAZA 5.0](https://bioinformatics.psb.ugent.be/plaza/) | resource | Plant comparative genomics platform with gene families and synteny; useful for checking gene counts and split or merged models across species. | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab1024) | Klaas Vandepoele (Ghent University) | established · 281 | Authors: “This latest release also comes with a set of new and updated features: a new BED import functionality for the workbench, improved interactive visualizations for functional enrichments and genome-wide mapping of gene sets, and a fully redesigned and extended …” |
| [NCBI RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) | resource | Curated and Gnomon-predicted transcripts and proteins; serves as the comparison set when running the S8 EGAPx path. | [Nucleic Acids Research 2015](https://doi.org/10.1093/nar/gkv1189) | Kim D. Pruitt (National Institutes of Health) | standard · 7254 | Authors: “This paper summarizes the current status of the viral, prokaryotic, and eukaryotic branches of the RefSeq project, reports on improvements to data access and details efforts to further expand the taxonomic representation of the collection.” |
| [PN40024 reference annotation (PN_T2T / v5)](https://grapedia.org/) | resource | Current grape reference gene sets on PN_T2T (v5), alongside earlier v4 (doi:10.1093/g3journal/jkad067) and VCost.v3 on 12X.v2 (doi:10.1016/j.gdata.2017.09.002); the comparison set for any new Vitis annotation. | [Horticulture Research 2023](https://doi.org/10.1093/hr/uhad061) | Camille Rustenholz (Institut National de Recherche pour l'Agriculture, l'Alimentation et l'Environnement) +3 | established · 294 | Authors: “Even though PN40024 derives from nine generations of selfing, we still found nine genomic hotspots of heterozygous sites associated with biological processes, such as the oxidation-reduction process and protein phosphorylation.” |
| [Gramene 2021](https://www.gramene.org/) | alternative | Plant comparative genomics and pathway portal integrated with Ensembl Plants. | [Nucleic Acids Research 2020](https://doi.org/10.1093/nar/gkaa979) | Doreen Ware (Agricultural Research Service) | established · 136 | no abstract or repo text available; see paper |
