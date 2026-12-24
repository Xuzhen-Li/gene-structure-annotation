# Chapter 15. Standards and overview papers

*This chapter reproduces [README section 14](../../README.md#section-14): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Standards, formats and overview papers. Not a data recipe.

**Needs:** not a data recipe. These are standards, formats and overview papers. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Formats and naming* (complementary): Sequence Ontology, GFF3 specification, The grapevine gene nomenclature system. Rules that every release must follow.
- *Guides and benchmarks* (complementary): A beginner's guide to eukaryotic genome annotation, Ten steps to get started in genome assembly and annotation, Twelve quick steps for genome assembly and annotation, Tips for improving genome annotation quality, Welcome to the big leaves (plant annotation best practice), Ab initio gene predictor benchmark, LRGASP benchmark, EBP annotation standards report, Plant microRNA annotation criteria. Read the plant best-practice paper first; the benchmarks show where each tool fails.

![Genome annotation workflow](../../figures/external/GSA_15_S05_genome_annotation_workflow_biology2020_fig1.jpg)

*Figure. Overview of a computational genome annotation workflow, from genome sequence through prediction, visualization, functional annotation and quality control. From Ejigu and Jung 2020, Biology, Fig. 1, [doi:10.3390/biology9090295](https://doi.org/10.3390/biology9090295), CC BY 4.0, unchanged.*

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*Figure. Parts of a eukaryotic gene: promoter, enhancers, 5' and 3' UTRs, exons, introns, alternative splicing and the protein domains they encode. Image: “Gene structure eukaryote 2 annotated.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg).*

![Michael Ashburner](../../figures/external/P_ashburner_plos.jpg)

*Figure. Michael Ashburner, a founder of the Gene Ontology and an author of the Sequence Ontology. Image: “Plos ashburner.jpg” by PLoS, CC BY 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Plos_ashburner.jpg).*

![Frederick Sanger](../../figures/external/P_sanger_nlm.jpg)

*Figure. Frederick Sanger, who developed protein and DNA sequencing. Image: “Frederick Sanger2.jpg” by Unknown author, U.S. National Library of Medicine, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Frederick_Sanger2.jpg).*

![Christiane Nüsslein-Volhard](../../figures/external/P_nussleinvolhard_2018.jpg)

*Figure. Christiane Nüsslein-Volhard, whose genetic screens in a model organism shaped how genes are studied. Image: “Presidential Lecture Series2- Dr. Christiane Nüsslein-Volhard (44327292594).jpg” by OIST, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Presidential_Lecture_Series2-_Dr._Christiane_Nüsslein-Volhard_(44327292594).jpg).*


| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| [Sequence Ontology](https://github.com/The-Sequence-Ontology/SO-Ontologies) | reference | Ontology of feature types used in GFF3 column 3. | [Genome biology 2005](https://doi.org/10.1186/gb-2005-6-5-r44) | Michael Ashburner (University of Cambridge) | standard · 929 | GitHub last push 2026-08 |
| [GFF3 specification](https://github.com/The-Sequence-Ontology/Specifications) | reference | Formal GFF3 format specification. | no paper | — | no paper | Repo description: “GFF and GVF specification documents”; GitHub last push 2024-06 |
| The grapevine gene nomenclature system | reference | Proposed naming rules for grapevine genes and loci. | [BMC Genomics 2014](https://doi.org/10.1186/1471-2164-15-1077) | Jérôme Grimplet (Consejo Superior de Investigaciones Científicas) | established · 124 | Authors: “To better exploit the results obtained by the international community, we think that a coordinated nomenclature for gene naming in species with sequenced genomes is essential.” |
| A beginner's guide to eukaryotic genome annotation | reference | Overview of evidence types, pipelines and quality metrics (AED). | [Nat Rev Genet 2012](https://doi.org/10.1038/nrg3174) | Mark D. Yandell (University of Utah) | standard · 797 | no abstract or repo text available; see paper |
| Ten steps to get started in genome assembly and annotation | reference | Practical guide covering assembly through annotation. | [F1000Research 2018](https://doi.org/10.12688/f1000research.13598.1) | Henrik Lantz (Uppsala University) | established · 157 | Paper: “As a part of the ELIXIR-EXCELERATE efforts in capacity building, we present here 10 steps to facilitate researchers getting started in genome assembly and genome annotation.” |
| [LRGASP benchmark](https://github.com/LRGASP/lrgasp-submissions) | reference | Community benchmark of long-read RNA-seq methods for transcript identification and quantification; shows trade-offs between read depth, length and accuracy. | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02298-3) | Christopher Vollmers (University of California, Santa Cruz) +6 | established · 312 | GitHub last push 2023-12 |
| Tips for improving genome annotation quality | reference | Practical checklist: evidence choice, masking level, manual checking, metrics. | [Genomics Communications 2025](https://doi.org/10.48130/gcomm-0025-0006) | Lan Lan (Murdoch University) | newer · 21 | Authors: “To reduce the annotation errors, we briefly list six tips during the annotation process, and the noteworthy details in different widely used annotation tools/pipelines such as MAKER and EvidenceModeler, to improve annotation quality.” |
| [EBP annotation standards report](https://www.earthbiogenome.org/report-on-annotation-standards) | reference | Earth BioGenome Project report on minimum annotation standards and metadata. | no paper | — | no paper | no abstract or repo text available; see paper |
| Welcome to the big leaves (plant annotation best practice) | reference | Benchmarks plant annotation pipelines and provides practical guidance on evidence, masking and BUSCO for non-model plants. | [Applications in Plant Sciences 2023](https://doi.org/10.1002/aps3.11533) | Jill Wegrzyn (University of Connecticut) | newer · 67 | no abstract or repo text available; see paper |
| Ab initio gene predictor benchmark | reference | Benchmarks ab initio gene finders across diverse eukaryotes and explains why exon-level accuracy drops on long, intron-rich genes. | [BMC Genomics 2020](https://doi.org/10.1186/s12864-020-6707-9) | Julie Thompson (Centre National de la Recherche Scientifique) | established · 122 | Authors: “New benchmark methods are needed to evaluate the accuracy of gene prediction methods in the face of incomplete genome assemblies, low genome coverage and quality, complex gene structures, or a lack of suitable sequences for evidence-based annotations.” |
| Twelve quick steps for genome assembly and annotation | reference | Concise walkthrough of assembly, masking, annotation and QC; a short companion to the beginner guides listed above. | [PLoS Computational Biology 2020](https://doi.org/10.1371/journal.pcbi.1008325) | Hyungtaek Jung (Queensland University of Technology) +1 | niche · 94 | Authors: “In genomics, generating a high-quality genome assembly/annotation has become an indispensable tool for better understanding the biology of any species.” |
| Plant microRNA annotation criteria | reference | Community criteria for validating plant miRNA loci from small-RNA data; sets the standard for any miRNA calls in a release. | [The Plant Cell 2018](https://doi.org/10.1105/tpc.17.00851) | Blake C. Meyers (Donald Danforth Plant Science Center) | established · 486 | Authors: “We argue that improved annotation systems are needed for miRNAs and all other classes of plant small RNAs.” |
| RGASP transcript reconstruction assessment | reference | Benchmark of RNA-seq transcript reconstruction methods; useful for choosing assemblers. | [Nature Methods 2013](https://doi.org/10.1038/nmeth.2714) | Paul Bertone (European Bioinformatics Institute) | standard · 827 | Authors: “Consequently, the complexity of higher eukaryotic genomes imposes severe limitations on transcript recall and splice product discrimination that are likely to remain limiting factors for the analysis of current-generation RNA-seq data.” |
