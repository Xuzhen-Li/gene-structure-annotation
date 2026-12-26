# Appendix A. Glossary

This appendix collects core structural annotation terms used throughout the book. The entries cover gene-structure components, annotation file standards, assembly redundancy and repeat handling, gene prediction and evidence integration, and quality-assessment metrics. Each entry cites its source in the primary literature or companion repository documents for quick reference across chapters.

| Term | Meaning | Source |
|---|---|---|
| AED | Annotation edit distance, a 0 to 1 score used by MAKER to quantify how closely a gene model agrees with its evidence. | `README.md (MAKER2 entry and the AED idea entry in section 15)` |
| Ab initio prediction | Gene prediction directly from the genome sequence using a statistical model, without aligned evidence. | [doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9) |
| BUSCO | Benchmarking Universal Single-Copy Orthologs, which reports complete (C), duplicated (D), fragmented (F), and missing (M) conserved genes for a given lineage. | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| CDS | Coding sequence, the portion of a transcript translated into protein. | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| Chimeric gene model | A single gene model produced when two or more adjacent genes are erroneously fused. | [doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w) |
| EVM | EVidenceModeler, which builds a weighted consensus gene set from several evidence sources. | [doi:10.1186/gb-2008-9-1-r7](https://doi.org/10.1186/gb-2008-9-1-r7) |
| GFF3 | A tab-separated file format for genomic features whose feature types follow the Sequence Ontology. | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| Haplotig | A contig representing a duplicate copy of a region from the other haplotype. | [doi:10.1093/bioinformatics/btaa025](https://doi.org/10.1093/bioinformatics/btaa025) |
| Isoform | One of several transcripts produced from the same gene that differ in their exons or ends. | [doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714) |
| Lift-over | Mapping gene models from one annotated assembly onto another assembly. | [doi:10.1093/bioinformatics/btaa1016](https://doi.org/10.1093/bioinformatics/btaa1016) |
| Soft-masking | Representing repeat bases in lowercase so predictors can down-weight them without deleting sequence. | `examples/plant_sim/01_vitis_s1_s7/plan.md` |
| Sequence Ontology (SO) | A controlled vocabulary for the component parts of a genomic annotation. | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |
| TE | Transposable element. Assemblies of large plant genomes now span TEs, which make up much of their repetitive sequence. | [doi:10.1186/s13059-019-1905-y](https://doi.org/10.1186/s13059-019-1905-y) |
| UTR | Untranslated region located at the 5' or 3' end of an mRNA. | [doi:10.1186/gb-2005-6-5-r44](https://doi.org/10.1186/gb-2005-6-5-r44) |

The structural terms in the table can be read alongside the diagram below. It lays out the main components of a eukaryotic gene, showing the promoter, enhancers, 5' and 3' UTRs, exons, and introns, together with alternative splicing into distinct isoforms and the protein domains they encode. Seeing these elements in context clarifies how GFF3 records follow the Sequence Ontology (SO) to define CDS and UTR features.

![Eukaryotic gene structure](../../figures/external/SCH_GSA_01_eukaryotic_gene_structure_annotated.png)

*Figure. Parts of a eukaryotic gene: promoter, enhancers, 5' and 3' UTRs, exons, introns, alternative splicing and the protein domains they encode. Image: “Gene structure eukaryote 2 annotated.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gene_structure_eukaryote_2_annotated.svg).*