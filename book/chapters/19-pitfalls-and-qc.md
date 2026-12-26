# Chapter 19. Pitfalls and quality control

Structural annotation errors rarely halt a pipeline. Instead, they pass silently into downstream comparative analyses and distort orthology inference. This chapter brings together the scope boundaries and operational pitfalls already documented in this repository, the recurring annotation errors established in the methods literature, and a multi-stage quality-control checklist for release verification.

## 19.1 Pitfalls the repository already names

Clear scope boundaries prevent wasted effort before any gene predictor runs. The operational caveats collected here draw from the README section Data needed alongside the genome and from `docs/EVALUATION.md`. Upstream repeat modeling sits outside this workflow: TE library construction is handled separately in TE-Lib, while this repository only applies a trusted library for soft-masking. Downstream functional assignment is likewise separate, so functional labels (GO, KEGG, domains, names, NLR and TF classes) belong in gene-function-annotation. Terminology across adjacent bioinformatics domains also calls for care. When a protein tool refers to structure, it usually means 3D structure and has nothing to do with gene models.

Careful bookkeeping and strict reference selection avert early classification errors. In release tracking, `grade=` and `status=` operate as distinct fields with separate meanings, and a provisional set never qualifies as L1. Equal discipline applies when selecting a close reference. That term strictly means the same species or cultivar (or a near-identical haplotype) backed by a curated GFF you trust; borrowing any convenient GFF from the same family does not meet the bar.

Summary metrics also require biological and workflow context before triggering edits. Any BUSCO run must pair the genome with a lineage matching its clade, and the analysis record must state whether odb10 or odb12 was used, following `docs/LINEAGES.md`. Compleasm provides a useful comparison, yet it cannot automatically replace BUSCO. Elevated BUSCO duplication likewise calls for restraint: real haplotypes can produce high duplication (S9), so haplotypes should never be purged solely to lower that metric. In the merging stage, a sharp collapse in total gene counts after TSEBRA should never be accepted blindly. Run the A5d mono-exonic to multi-exonic ratio check first to verify exon structure before accepting the merge.

![Read-through chimeric RNA](../../figures/external/SCH_GSA_06_readthrough_chimeric_rna.png)

*Figure. RNA polymerase reads through the end of one gene into the next, producing a chimeric read-through transcript. Image: “Read-through chimeric RNA formation.svg” by KaterynaVa, CC0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Read-through_chimeric_RNA_formation.svg).*

## 19.2 Pitfalls from the literature

Beyond workflow-specific caveats, published studies document structural errors that recur across eukaryotic genomes. Chimeric genes are widespread in plant annotations. Adjacent genes fused into one model tend to persist across releases because later work copies earlier errors, though machine-learning predictors such as Helixer helped to uncover these fusions ([doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w)). Transcripts derived from RNA alignments alone are insufficient, so structural workflows need to combine evidence-based and ab initio prediction ([doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533)). Reconstructing full-length isoforms poses an even harder problem. Even when individual exons are identified accurately, assembling complete isoforms remains a challenge ([doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)). For long-read transcript discovery, read length and accuracy matter more than depth ([doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)).

![Common gene structure annotation errors versus true reference models](../../figures/external/GSA_19_S04_common_gene_structure_errors_vs_reference.png)

*Figure: Four frequent gene structure annotation errors compared against true reference models: merged adjacent genes caused by read-through transcripts, split genes across long introns or assembly breaks, omitted exons from short or masked regions, and missing or over-extended UTRs. Schematic drawn for this book.*

Non-coding annotations and assembly artifacts introduce parallel failure modes. Small RNA calls warrant particular skepticism in plants. Many plant miRNA annotations are questionable because siRNAs were called miRNAs, which prompted updated criteria requiring replication and small RNA sequencing ([doi:10.1105/tpc.17.00851](https://doi.org/10.1105/tpc.17.00851)). Upstream assembly errors can also masquerade as gene-content anomalies. Heterozygous regions can be assembled twice as duplicated haplotigs, which breaks contiguity and confuses annotation ([doi:10.1093/bioinformatics/btaa025](https://doi.org/10.1093/bioinformatics/btaa025)). Check for duplicated haplotigs during assembly QC, and never attempt to mask them by deleting genes.

Annotation choices carry direct consequences beyond the GFF file itself. Different annotation sources yield markedly different orthology results ([doi:10.1093/bioinformatics/btaf365](https://doi.org/10.1093/bioinformatics/btaf365)). Reproducible comparative genomics therefore depends on recording the annotation source and version in METHODS. The two figures below show the taxonomic distribution of chimeric mis-annotations across RefSeq reference annotations and how OMArk evaluates simulated proteome errors alongside BUSCO completeness.

![Chimeric mis-annotation distribution](../../figures/external/chimeric2025_fig1_distribution.png)

*Figure. Distribution of chimeric mis-annotated genes in RefSeq reference annotations, grouped into invertebrates, plants and vertebrates. From Bachler et al. 2025, BMC Genomics, Fig. 1, [doi:10.1186/s12864-025-11765-w](https://doi.org/10.1186/s12864-025-11765-w), CC BY 4.0, unchanged.*

![OMArk on simulated proteomes](../../figures/external/omark2024_fig3_simulated_proteomes.jpg)

*Figure. OMArk results on proteomes with simulated incompleteness, erroneous sequences, fragmentation and fusions, compared with BUSCO for completeness. From Nevers et al. 2025, Nature Biotechnology, Fig. 3, [doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w), CC BY 4.0, unchanged.*

## 19.3 A quality-control checklist

No single summary statistic catches every annotation defect. Reliable release verification combines checks across the input assembly, predicted proteome, gene-model structure, and direct browser inspection. The sequence starts by measuring genome completeness before annotation, then compares proteome completeness against the genome baseline to expose missed genes. From there, lineage consistency and contamination screening, per-protein plausibility scoring, global structural counts, and exon-ratio audits narrow down systematic anomalies before visual inspection at hard loci against RNA and protein tracks. The checklist below maps each check to its tools, diagnostic warning signs, and primary references.

| Check | Tool | What a problem looks like | Source |
|---|---|---|---|
| Genome completeness before annotation | BUSCO genome mode, compleasm | Many missing BUSCOs: fix the assembly first | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199), [doi:10.1093/bioinformatics/btad595](https://doi.org/10.1093/bioinformatics/btad595) |
| Proteome completeness | BUSCO protein mode | Lower than genome mode: genes were missed | [doi:10.1093/molbev/msab199](https://doi.org/10.1093/molbev/msab199) |
| Consistency and contamination | OMArk | Many proteins inconsistent with the lineage, or contaminant species | [doi:10.1038/s41587-024-02147-w](https://doi.org/10.1038/s41587-024-02147-w) |
| Per-protein plausibility | PSAURON | Low scores flag spurious proteins | [doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189) |
| Structure counts | AGAT, gffread | Gene, mRNA and CDS counts far from related species; invalid GFF3 | [doi:10.12688/f1000research.23297.2](https://doi.org/10.12688/f1000research.23297.2); AGAT [doi:10.5281/zenodo.3552717](https://doi.org/10.5281/zenodo.3552717) |
| Mono-exonic to multi-exonic ratio | A5d stage counts | A jump after a merge | [doi:10.1002/aps3.11533](https://doi.org/10.1002/aps3.11533); `docs/TOOLS.md` |
| Visual check of hard loci | JBrowse 2, GSAman, Apollo 3 | Fused or split models against RNA and protein tracks | [doi:10.1186/s13059-023-02914-z](https://doi.org/10.1186/s13059-023-02914-z), [doi:10.1016/j.xinn.2026.101471](https://doi.org/10.1016/j.xinn.2026.101471) |

Running these checks establishes what needs attention, while release approval depends on formal thresholds. Concrete acceptance levels and gates are defined in [`docs/EVALUATION.md`](../../docs/EVALUATION.md) and [`docs/EVALUATION_CHECKLIST.md`](../../docs/EVALUATION_CHECKLIST.md).