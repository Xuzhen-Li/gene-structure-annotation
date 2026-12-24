# Chapter 10. Non-coding RNA and pseudogene loci

*This chapter reproduces [README section 9](../../README.md#section-9): the section notes, the full tool table with paper, lab, tier and evaluation, and the benchmark notes. Links point back into the repository.*

Loci that are not the protein-coding draft: tRNA, rRNA, miRNA, lncRNA and pseudogenes.

**Needs:** the genome plus, for many ncRNA tools, a covariance-model or reference RNA set; keep protein-coding draft and ncRNA loci as separate products unless a documented merge rule exists. [Data needs by scenario](../../README.md#data-needs)

**Clusters:**
- *Structured ncRNA* (complementary): Infernal 1.1, tRNAscan-SE 2.0, ARAGORN, barrnap, RNAmmer. Infernal with Rfam covers most families; use tRNAscan-SE for tRNA and barrnap for rRNA.
- *Small-RNA loci* (alternatives): ShortStack 4, miRDeep-P2. Require small-RNA-seq; evaluate miRNAs against the plant criteria in section 14.
- *Coding potential (vote)* (complementary): CPC2, CPAT, LncFinder, FEELnc, PlantLncBoost, RNAsamba, PLEKv2. Use two or three and keep agreements; PlantLncBoost is trained on plants.
- *Pseudogenes* (alternatives): PseudoPipe, P-GRe, Shiu lab PseudogenePipeline. Run after the protein-coding set is frozen.

![tRNAscan-SE score distributions](../../figures/external/trnascanse2_fig2_score_distributions.jpg)

*Figure. Score distributions of tRNA predictions from tRNAscan-SE 2.0 compared with version 1.3. From Chan et al. 2021, Nucleic Acids Research, Fig. 2, [doi:10.1093/nar/gkab688](https://doi.org/10.1093/nar/gkab688), CC BY 4.0, unchanged.*

![tRNA cloverleaf structure](../../figures/external/GSA_10_S08_trna_cloverleaf_openstax.png)

*Figure. The cloverleaf secondary structure of a tRNA charged with an amino acid, and its three-dimensional fold. Image: “Scheme of transfer RNA (tRNA) charged with an amino acid.png” by OpenStax, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Scheme_of_transfer_RNA_(tRNA)_charged_with_an_amino_acid.png).*

![Rfam taxonomic distribution](../../figures/external/rfam15_fig1_taxonomic_distribution.jpg)

*Figure. Taxonomic distribution of cellular organisms in Rfamseq 15. From Ontiveros-Palacios et al. 2025, Nucleic Acids Research, Fig. 1, [doi:10.1093/nar/gkae1023](https://doi.org/10.1093/nar/gkae1023), CC BY 4.0, unchanged.*

![Types of long non-coding RNA](../../figures/external/SCH_GSA_07_lncrna_types.jpg)

*Figure. Types of long non-coding RNA by position: intergenic, intronic, sense, antisense and bidirectional. Image: “Types of long-noncoding.jpg” by Juliane C. R. Fernandes et al., 2019, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Types_of_long-noncoding.jpg).*

![microRNA biogenesis](../../figures/external/SCH_GFA_01_mirna_biogenesis.png)

*Figure. How microRNAs are made and how they act on target mRNAs. Image: “MiRNA.svg” by Kelvinsong, CC BY 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:MiRNA.svg).*

![DNA to protein or ncRNA](../../figures/external/SCH_GSA_08_dna_to_protein_or_ncrna.png)

*Figure. DNA is transcribed to mRNA and translated to protein, or transcribed to a non-coding RNA; both routes give a functional product. Image: “DNA to protein or ncRNA.svg” by Thomas Shafee, CC BY 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DNA_to_protein_or_ncRNA.svg).*

![Pseudogene formation](../../figures/external/GSA_10_S07_pseudogene_formation_ijms2016_fig1.jpg)

*Figure. How processed, duplicated and retrotransposed pseudogenes arise from a functional gene. From Xiao et al. 2016, International Journal of Molecular Sciences, Fig. 1, [doi:10.3390/ijms17121991](https://doi.org/10.3390/ijms17121991), CC BY 4.0, unchanged.*

![Alex Bateman](../../figures/external/P_alexbateman_ismb2013.jpg)

*Figure. Alex Bateman, who leads Pfam and Rfam at EMBL-EBI. Image: “Alex Bateman ISMBECCB 2013.jpg” by ismb, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Alex_Bateman_ISMBECCB_2013.jpg).*


| Tool | Role | What it does / when to use | Paper | Lab (corresponding author, institution) | Tier · citations | Evaluation (source) |
|---|---|---|---|---|---|---|
| ARAGORN | alternative | Detects tRNA and tmRNA genes. | [Nucleic Acids Research 2004](https://doi.org/10.1093/nar/gkh152) | Dean Laslett (Murdoch University) | standard · 3084 | Authors: “ARAGORN achieves a detection sensitivity of 99% from a set of 1290 eubacterial, eukaryotic and archaeal tRNA genes and detects all complete tmRNA sequences in the tmRNA database, improving on the performance of the BRUCE program.” |
| [RNAmmer](https://services.healthtech.dtu.dk/services/RNAmmer-1.2/) | alternative | HMM-based rRNA gene prediction. | [Nucleic Acids Research 2007](https://doi.org/10.1093/nar/gkm160) | Karin Lagesen (University of Oslo) | standard · 6678 | Authors: “from running RNAmmer on a large set of genomes indicate that the location of rRNAs can be predicted with a very high level of accuracy.” |
| [CPAT](https://github.com/liguowang/cpat) | alternative | Alignment-free coding-potential assessment of transcripts. | [Nucleic Acids Research 2013](https://doi.org/10.1093/nar/gkt006) | Jean‐Pierre Kocher (Mayo Clinic) +1 | standard · 2278 | Authors: “CPAT software outperformed (sensitivity: 0.96, specificity: 0.97) other state-of-the-art alignment-based software such as Coding-Potential Calculator (sensitivity: 0.99, specificity: 0.74) and Phylo Codon Substitution Frequencies (sensitivity: 0.90, …”; GitHub last push 2024-02 |
| LncFinder | alternative | lncRNA identification with heterologous features and machine learning (R package). | [Briefings in Bioinformatics 2018](https://doi.org/10.1093/bib/bby065) | Ying Li (Jilin University) | established · 184 | Authors: “Experimental results show that our method outperforms several state-of-the-art tools on multiple species with more robust and satisfactory results.” |
| PseudoPipe | alternative | Homology-based pseudogene identification pipeline. | [Bioinformatics 2006](https://doi.org/10.1093/bioinformatics/btl116) | Mark Gerstein (Yale University) | established · 217 | no abstract or repo text available; see paper |
| [Infernal 1.1](https://github.com/EddyRivasLab/infernal) | alternative | Covariance-model RNA homology search (engine for Rfam). | [Bioinformatics 2013](https://doi.org/10.1093/bioinformatics/btt509) | Eric P. Nawrocki (Howard Hughes Medical Institute) | standard · 4145 | GitHub last push 2026-11 |
| [tRNAscan-SE 2.0](https://github.com/UCSC-LoweLab/tRNAscan-SE) | alternative | tRNA gene detection with isotype classification and pseudo-tRNA flags. | [Nucleic Acids Research 2021](https://doi.org/10.1093/nar/gkab688) | Todd M. Lowe (University of California, Santa Cruz) | standard · 2252 | Authors: “Utilizing a vastly larger training set, we created nearly one hundred specialized isotype- and clade-specific models, greatly improving tRNAscan-SE’s ability to identify and classify both typical and atypical tRNAs.”; GitHub last push 2026-07 |
| [barrnap](https://github.com/tseemann/barrnap) | alternative | Fast rRNA locus prediction (includes eukaryotic models). | no paper | — | no paper | Repo description: “:microscope: :leo: Microbial RNA annotation”; GitHub last push 2026-04 |
| [ShortStack 4](https://github.com/MikeAxtell/ShortStack) | alternative | Small-RNA locus annotation and MIRNA calling from sRNA-seq. | [RNA 2013](https://doi.org/10.1261/rna.035279.112) | Michael J. Axtell (Pennsylvania State University) | standard · 579 | Authors: “In this study, ShortStack is demonstrated to perform accurate annotations and useful descriptions of diverse small RNA genes from four plants (Arabidopsis, tomato, rice, and maize) and three animals (Drosophila, mice, and humans).”; GitHub last push 2025-10 |
| [PlantLncBoost](https://github.com/xuechantian/PlantLncBoost) | alternative | Gradient-boosting plant lncRNA identification from sequence features. | [New Phytologist 2025](https://doi.org/10.1111/nph.70211) | Libo Jiang (Shandong University of Technology) +1 | newer · 18 | Authors: “Here, we present PlantLncBoost, a novel computational tool designed to improve the generalization in plant lncRNA identification.”; GitHub last push 2025-03 |
| [FEELnc](https://github.com/tderrien/FEELnc) | alternative | lncRNA annotation from transcript assemblies (filter, coding potential, classifier). | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkw1306) | Thomas Derrien (Centre National de la Recherche Scientifique) | standard · 544 | Authors: “Here, we present FEELnc (FlExible Extraction of LncRNAs), an alignment-free program that accurately annotates lncRNAs based on a Random Forest model trained with general features such as multi k-mer frequencies and relaxed open reading frames.”; GitHub last push 2025-07 |
| [CPC2](https://cpc2.gao-lab.org/) | alternative | Fast coding-potential calculator for transcripts. | [Nucleic Acids Research 2017](https://doi.org/10.1093/nar/gkx428) | Yu-Jian Kang (Peking University) +2 | standard · 1931 | Authors: “CPC2 runs ∼1000 times faster than CPC1 and exhibits superior accuracy compared with CPC1, especially for long non-coding transcripts.” |
| P-GRe | alternative | Pseudogene prediction: finds loci from parent proteins, rebuilds pseudo-CDS, reports frameshifts/stops, outputs GFF. | [Genomics 2026](https://doi.org/10.1016/j.ygeno.2026.111216) | Christophe Dunand (Centre National de la Recherche Scientifique) +1 | newer · 3 | Authors: “The aligner miniprot has been integrated in our pipeline, because of its high speed and sensitivity.” |
| [Shiu lab PseudogenePipeline](https://github.com/ShiuLab/PseudogenePipeline) | alternative | Classic plant pseudogene pipeline with repeat filtering and GFF output. | no paper | — | no paper | GitHub last push 2023-06 |
| miRDeep-P2 | alternative | Fast plant miRNA locus discovery from sRNA-seq with updated plant criteria. | [Bioinformatics 2018](https://doi.org/10.1093/bioinformatics/bty972) | Xiaozeng Yang (Beijing Academy of Agriculture and Forestry Sciences) | established · 153 | Authors: “Taken together, our results demonstrate miRDP2 as a fast and accurate tool for analyzing the miRNA transcriptome in plants.” |
| [RNAsamba](https://github.com/apcamargo/RNAsamba) | alternative | Neural network that scores protein-coding potential from the full transcript and its ORF; serves as an additional vote for lncRNA versus mRNA classification. | [NAR Genomics and Bioinformatics 2020](https://doi.org/10.1093/nargab/lqz024) | Marcelo Falsarella Carazzolle (Universidade Estadual de Campinas (UNICAMP)) | established · 142 | Authors: “We evaluated RNAsamba's classification performance using transcripts coming from humans and several other model organisms and show that it recurrently outperforms other state-of-the-art methods.”; GitHub last push 2022-10 |
| [PLEKv2](https://sourceforge.net/projects/plek/) | alternative | Alignment-free lncRNA versus mRNA classifier based on sequence features and a coding-net model; v2 replaces the 2014 k-mer PLEK (doi:10.1186/1471-2105-15-311). Useful when no close protein database is available. | [BMC Genomics 2024](https://doi.org/10.1186/s12864-024-10662-y) | Aimin Li (Xi'an University of Technology) +1 | newer · 18 | Authors: “To distinguish between lncRNA and mRNA transcripts quickly and accurately, we upgraded the PLEK alignment-free tool to its next version, PLEKv2, and constructed models tailored for both animals and plants.” |
