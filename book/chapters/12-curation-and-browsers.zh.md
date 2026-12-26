# 第 12 章 人工校对与浏览器

自动化注释流程难免遗留局部误差。在最终发布前的 last-mile 校对阶段（LM03–LM04），研究者需要借助证据包、基因组浏览器与编辑器，对可疑基因位点开展可视化核查与人工修订。本章对应仓库中的[主页第 11 节](../../README.zh.md#section-11)，汇总了该节说明、评测要点，以及包含原始论文、实验室、权威度与评价的完整工具表，相关链接均指回原仓库。

人工校对必须依托完整证据。在打开 GSAman 或任意基因组浏览器之前，需先备好草案 GFF、基因组序列及证据包，后者包含 BAM 比对文件、蛋白比对和 RNA 覆盖度数据。将这些实证轨道与预测模型叠加在同一坐标下，研究者才能直接判断外显子边界、剪接位点以及基因拆分或合并问题。不同注释环节对应的输入文件要求，可对照查阅[按场景列出的数据需求](../../README.zh.md#data-needs)。

按校对规模与协作方式划分，本章工具分为协作式网页校对与桌面人工校对两组。协作式网页校对由 Apollo 3 与 JBrowse 2 互补组成，前者是 JBrowse 2 上的插件。两者在团队校对时配合使用。JBrowse 2 采用现代网页技术从底层重构，既能挂载多类证据轨道支持人工核查，也提供共线性与结构变异视图。在比较近缘物种或核验复杂区段时，全基因组点图与局部放大同线性视图能直接标明大尺度同源对应关系，帮助判断局部模型是否受基因组重排影响。

![JBrowse 2 grape versus peach dot plot](../../figures/external/jbrowse2_fig3_grape_peach_dotplot.jpg)

*图：JBrowse 2 中葡萄与桃全基因组比对的点图，以及放大的同线性视图。引自 Diesh et al. 2023，《Genome Biology》，图 3，[doi:10.1186/s13059-023-02914-z](https://doi.org/10.1186/s13059-023-02914-z)，CC BY 4.0，未作修改。*

真核生物基因常存在可变剪接。回到单个位点尺度，浏览器需要将同一区间的多条重叠转录本按坐标排布清楚。在 Ensembl 展示人类 HK1 基因的位置视图中，界面并列显示了该位点的多条转录本结构，并标出 MANE Select、MANE Plus Clinical 和 GENCODE Primary 转录本。核验自动注释结果时，研究者同样要在多轨道位置视图下比较不同转录本的外显子组合与比对覆盖度，据此筛选或修订有充分实证支持的代表性模型。

![Ensembl location view](../../figures/external/ensembl2025_fig2_hk1_location_view.jpg)

*图：Ensembl 人类 HK1 基因的位置视图，标出 MANE Select、MANE Plus Clinical 和 GENCODE Primary 转录本。引自 Dyer et al. 2025，《Nucleic Acids Research》，图 2，[doi:10.1093/nar/gkae1071](https://doi.org/10.1093/nar/gkae1071)，CC BY 4.0，未作修改。*

发现偏差后，就需要编辑基因模型。多人协作注释时，编辑器通常将导航区、编辑区、证据区和信息面板排布在同一界面，方便注释人员直接对照底层证据轨道调整基因结构，下图所示的 Apollo 编辑器便采用这一布局。Apollo 3 延续了 Apollo、Artemis 与 Otter 等人工注释工具的编辑功能，改用更具扩展性的现代架构构建于 JBrowse 2 之上，同时支持本地和服务端部署。旧版服务端程序 Apollo 2（2019 年论文，doi:10.1371/journal.pcbi.1006790）如今仅在社区门户仍运行该版本时沿用。若社区倾向于通过维基式网页平台协作校对基因模型，还可选用 ORCAE。

![Apollo genome editor](../../figures/external/GSA_12_S03_apollo_genome_editor_pcbi2019_fig1.jpg)

*图：Apollo 基因组编辑器：导航区、编辑区、证据区以及信息面板。引自 Dunn et al. 2019，《PLoS Computational Biology》，图 1，[doi:10.1371/journal.pcbi.1006790](https://doi.org/10.1371/journal.pcbi.1006790)，CC BY 4.0，未作修改。*

日常核查往往无需架设服务器。在本地检查少量位点时，桌面与人工校对工具组提供了彼此可替代的方案，包括 IGV、Artemis / ACT、GSAman 与 TBtools-II。IGV 是成熟的桌面端基因组浏览器，用于查看序列比对与基因注释；若需分享特定位点的审查结果，配套的 igv.js 可嵌入网页，igv-reports 则能把指定位点与证据轨道打包为独立的 HTML 页面。Artemis / ACT 兼有基因组浏览、注释编辑与序列比较功能，便于对照参考基因组及注释信息可视化并分析各类高通量测序数据。面向植物研究时，TBtools-II 提供查看 GFF、提取序列和绘制基因结构图的桌面工具集，适合快速抽查目标位点。

对于 LM04 阶段的基因模型编辑，本流程选用 GSAman。这类编辑更看重本地响应速度。相较于 Apollo 2 等通常需要服务端部署且缺乏完整离线功能的网页平台，GSAman 提供完全本地化的响应式桌面界面，便于结合比对证据对基因结构模型做实时修订。下表汇总了本章全部工具的角色、用途与适用时机、原始论文、实验室、权威度与评价出处。

| 工具 | 角色 | 用途 / 何时用 | 原始论文 | 实验室（通讯作者，机构） | 权威度（档位 · 被引） | 评价（出处） |
|---|---|---|---|---|---|---|
| [IGV](https://github.com/igvteam/igv) | 备选，通用工具 | 用于查看序列比对与基因注释的桌面端基因组浏览器。 | [Nature Biotechnology 2011](https://doi.org/10.1038/nbt.1754) | James T Robinson (Broad Institute) +1 | 标准 · 16992 次 | GitHub 最后提交 2026-11 |
| [igv.js / igv-reports](https://github.com/igvteam/igv-reports) | 备选，通用工具 | 可嵌入网页的 IGV 组件；igv-reports 可将指定位点及其证据轨道打包为独立的 HTML 页面。 | [Bioinformatics 2022](https://doi.org/10.1093/bioinformatics/btac830) | James T Robinson (University of California San Diego) | 标准 · 648 次 | GitHub 最后提交 2026-11 |
| [Artemis / ACT](https://github.com/sanger-pathogens/Artemis) | 备选，通用工具 | 基因组浏览器、注释编辑器与序列比较工具。 | [Bioinformatics 2011](https://doi.org/10.1093/bioinformatics/btr703) | Tim J. Carver (Wellcome Sanger Institute) | 标准 · 1410 次 | 论文摘要：“We present Artemis as a tool for integrated visualization and computational analysis of different types of HTS datasets in the context of a reference genome and its corresponding annotation.”；GitHub 最后提交 2025-12 |
| [Apollo 3](https://github.com/GMOD/Apollo3) | 备选 | 基于 JBrowse 2 的多人协作基因模型编辑器（支持本地或服务端部署）。Apollo 2（2019 年论文，doi:10.1371/journal.pcbi.1006790）为旧版服务端程序，仅在社区门户仍运行该版本时沿用。 | [bioRxiv (Cold Spring Harbor Laboratory) 2026](https://doi.org/10.64898/2026.06.08.730970) | Ian H Holmes (University of California, Berkeley) | 较新 · 1 次 | 作者摘要原句：“Its functionality is inspired by existing manual genome annotation tools such as Apollo, Artemis, and Otter, combining features from those tools with an updated and more scalable architecture and technology stack.”；GitHub 最后提交 2026-11 |
| [JBrowse 2](https://github.com/GMOD/jbrowse-components) | 备选，通用工具 | 支持共线性与结构变异视图的基因组浏览器，可挂载各类证据轨道供人工校对使用。 | [Genome biology 2023](https://doi.org/10.1186/s13059-023-02914-z) | Ian H Holmes (University of California, Berkeley) | 标准 · 907 次 | 作者摘要原句：“These improvements are enabled by a ground-up redesign using modern web technology.”；GitHub 最后提交 2026-11 |
| GSAman | 备选 | 结合比对证据人工编辑基因结构模型的桌面工具；对应 LM04 人工校对步骤。 | [The Innovation 2026](https://doi.org/10.1016/j.xinn.2026.101471) | Chengjie Chen (South China Agricultural University) +2 | 较新 · 5 次 | 作者摘要原句：“In contrast to web-based platforms such as Apollo2, which generally require server deployment and do not provide full offline functionality, GSAman delivers a fully local, responsive interface for real-time annotation refinement, thereby improving …” |
| [TBtools-II](https://github.com/CJ-Chen/TBtools-II) | 备选，通用工具 | 面向植物研究的桌面工具集，支持查看 GFF、提取序列与绘制基因结构图；便于快速抽查少量位点。 | [Molecular Plant 2023](https://doi.org/10.1016/j.molp.2023.09.010) | Chengjie Chen (South China Agricultural University) +1 | 标准 · 4462 次 | GitHub 最后提交 2026-10 |
| ORCAE | 备选 | 维基式网页平台，供社区人工校对基因模型。 | [Nature Methods 2012](https://doi.org/10.1038/nmeth.2242) | Lieven Sterck (Ghent University) | 成熟 · 226 次 | 无摘要或仓库说明可引；见原文 |