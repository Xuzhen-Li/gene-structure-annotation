# Preface

This book is a study guide to plant genome structural annotation, written as a companion to the gene-structure-annotation repository. Following the annotation pipeline step by step, it explains what each stage does, why it is needed, which tools exist for the task, and how to evaluate the resulting output. The runnable workflow, stage IDs, and acceptance levels remain in the repository itself, documented in [`README.md`](../../README.md), [`docs/ROADMAP.md`](../../docs/ROADMAP.md), and [`docs/EVALUATION.md`](../../docs/EVALUATION.md). This book does not alter the default route.

![Structural annotation route](../../docs/figures/guide/structure_route_map_v2.png)

*Figure. The structural annotation route of this repository: six stages from assembly QC to the release handed to gene-function-annotation, with the default tool at each stage and the six primary branches (S1, S11, S2, S3, S13, S14). Pick one primary branch from the data you have. Schematic drawn for this repository from README (Usage, Branches, Default route); editable SVG: [`structure_route_map_v2.svg`](../../docs/figures/guide/structure_route_map_v2.svg).*

## How to read it

Chapter 1 sets out the core concepts. It defines what a gene model is, describes the kinds of evidence used, explains why repeats are soft-masked, and shows how annotation quality is measured. Chapters 2 to 16 follow the fifteen type sections of the README catalog, with one chapter per section. Each chapter opens with the section notes from the README, lists every tool alongside its paper, lab, tier, and a brief evaluation, and closes with the benchmark evidence for that step.

Chapters 17 to 20 move from individual steps to practical application. Chapter 17 covers visualization, Chapter 18 explains how to choose tools for a given data situation, and Chapter 19 collects common pitfalls and quality checks. Chapter 20 then walks through the grapevine teaching example in `examples/plant_sim/01_vitis_s1_s7/`. Appendix A provides a glossary for quick reference.

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*Figure. A grapevine (Vitis vinifera ‘Airén’), the example species of this book. Image: “Airén vine.jpg” by BodegasAmbite, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg).*

## Sources and how claims are marked

Every statement in the text is backed by a paper cited with its DOI or by a file in this repository. Readers should distinguish two kinds of sources. Quotations labeled “Authors:” report claims made by the tool authors in their own abstracts and are not independent results. Independent results come from benchmark papers such as G3PO ([doi:10.1186/s12864-020-6707-9](https://doi.org/10.1186/s12864-020-6707-9)), RGASP ([doi:10.1038/nmeth.2714](https://doi.org/10.1038/nmeth.2714)), and LRGASP ([doi:10.1038/s41592-024-02298-3](https://doi.org/10.1038/s41592-024-02298-3)). Tool tiers and citation counts are taken from OpenAlex, retrieved on 2026-11-25. A high citation count indicates wide use; it does not mean a tool is the most accurate. More detailed Chinese teaching notes on the repository workflow are available in [`docs/zh/`](../../docs/zh/README.md).
