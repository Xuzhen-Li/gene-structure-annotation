# 第 20 章 实例：葡萄基因组走 S1 路线

本章依照 [`examples/plant_sim/01_vitis_s1_s7/plan.md`](../../examples/plant_sim/01_vitis_s1_s7/plan.md) 中的教学计划，完整演练一条葡萄基因组的注释流程，该计划由 `pipeline/flow_tool/flow.py` 生成。输入基因组（Vitis_vinifera_sim）为模拟数据，不代表真实测序数字。本章重在呈现各环节的决策顺序。

## 20.1 路线选择

进入注释前，先厘清本项目的数据条件。模拟项目具备 RNA 与蛋白证据，缺乏近缘人工注释，也没有深度 Iso-Seq 数据。分析策略上，本例不做 GPU 对比，也不用 EVM 组合，研究重点放在串联抗病基因窗口。

依据上述条件，流程工具将 S1 选为主草稿路线，并附加 S7 叠加层处理串联和抗病窗口，同时将目标等级设为 L1。这一配置与第 18 章一致。当缺少近缘参考注释时，结合 RNA 与蛋白证据运行 BRAKER 便是默认方案（[doi:10.1101/gr.278090.123](https://doi.org/10.1101/gr.278090.123)）。

![Grapevine](../../figures/external/P_vitis_airen_vine.jpg)

*图：葡萄（Vitis vinifera ‘Airén’）植株，本书的教学实例物种。图片：[Airén vine.jpg](https://commons.wikimedia.org/wiki/File:Airén_vine.jpg)，BodegasAmbite，公有领域，来自 Wikimedia Commons。*

## 20.2 各阶段

整套计划按 1 至 14 的序号依次推进，覆盖组装接收与质控、重复序列软屏蔽、RNA 比对、S1 主草稿预测、质量筛查、S7 重点窗口校对以及发布与功能交接。每一步都明确规定了必须留存的元数据与判断依据。各阶段的配置详情见下表。

| 序号 | 阶段 | 工具 | 要记录什么 | 为什么 |
|---|---|---|---|---|
| 1 | Asm0 组装或接收现成 FASTA | hifiasm 或给定基因组 | 来源、版本、倍性、稳定的序列名 | 后续步骤依赖稳定的序列名 |
| 2 | Asm1 组装质控 | BUSCO 基因组模式、seqkit | 谱系名（viridiplantae_odb12）、ASSEMBLY_OK | 谱系须与类群匹配（`docs/LINEAGES.md`） |
| 3 | A0 soft-mask | RepeatMasker -xsmall 加可信库 | 库版本和 sha256 | 只做 soft-mask；屏蔽比例不是基因组 TE%（第 1.4 节） |
| 4 | A1b RNA 比对 | HISAT2 或 STAR；长读长用 minimap2 | 链特异 BAM | 作为 BRAKER 和 StringTie 的证据 |
| 5 | S1 草稿 | BRAKER4/3，StringTie 加 TransDecoder 作对照轨道 | DRAFT_GFF 和对照轨道 | 对照不是给 EVM 的第二套基因 |
| 6 | 跳过 A4 合并 | 无 | MERGED_GFF 设为 DRAFT_GFF | 只有一套主草稿时不需要 EVM 或 TSEBRA |
| 7 | A5 计数 | AGAT | 基因、mRNA、CDS 数 | 与近缘物种比较 |
| 8 | A3 提取蛋白 | gffread 或 AGAT | 每个基因一条代表蛋白及异构体规则 | 用于质控和功能仓库 |
| 9 | 质控 | BUSCO 蛋白模式、PSAURON；L2 时加 OMArk | C/D/F/M 与谱系；PSAURON 表 | 完整度和可疑蛋白筛查（[doi:10.1093/nargab/lqae189](https://doi.org/10.1093/nargab/lqae189)） |
| 10 至 12 | S7 叠加层 | families.tsv、`pipeline/02_priority_loci.py --families`、GSAman | 优先级表；人工校对窗口 | 串联 NLR 和 QTL 窗口需要人工校对（[doi:10.1016/j.xinn.2026.101471](https://doi.org/10.1016/j.xinn.2026.101471)） |
| 13 | 发布 | gffread 校验、发布目录、METHODS | 发布标签和质控快照 | 门槛见 `docs/EVALUATION.md` |
| 14 | A6 交接 | gene-function-annotation，F1 框架 | RELEASE_TAG 和蛋白 | 功能标签在姊妹仓库中添加 |

整套步骤分为自动预测与人工校对两段。前 9 步围绕单主草稿展开，在完成软屏蔽与 RNA 比对后，流程由 BRAKER4/3 生成 DRAFT_GFF，并并行输出 StringTie 与 TransDecoder 转录本轨道，供研究者核对转录本的结构类别、外显子数与长度分布（见下图）。只有一套主草稿时，流程直接跳过 A4 合并，随即执行基因计数、代表蛋白提取以及完整度与可疑蛋白筛查。第 10 至 12 步转入 S7 叠加层，依托 families.tsv、`pipeline/02_priority_loci.py --families` 与 GSAman 定位串联 NLR 和 QTL 窗口并开展人工校对。经 gffread 校验并满足 `docs/EVALUATION.md` 规定的发布门槛后，最终蛋白集按 F1 框架移交姊妹仓库 gene-function-annotation，在下游补充功能标签。

![FLAIR transcript categories](../../figures/external/flair2019_fig6_transcript_structural_categories.jpg)

*图：FLAIR 从 Nanopore 数据识别的转录本的结构类别、外显子数和长度，并与 Illumina 数据的 StringTie 结果比较。引自 Soneson et al. 2019，《Nature Communications》，图 6，[doi:10.1038/s41467-019-11272-z](https://doi.org/10.1038/s41467-019-11272-z)，CC BY 4.0，未作修改。*

## 20.3 要点

注释路线始终由数据条件决定。每引入一层专项处理，都应把对应叠加层显式写在主路线旁边，保持整条分析路径清晰可溯。以本例中的 StringTie 为例，对照轨道只承担检查与比对职责，不能悄悄并入主草稿。在人力投入上，人工校对只需覆盖对项目重要的窗口；其余区域可以保持草稿状态，但必须在 METHODS 中如实写明范围。

以上演练基于模拟数据。若想了解完整测序项目的运行细节，可参阅 T2T 葡萄基因组的真实案例 [`docs/cases/vitis-t2t-s1-s5.md`](../../docs/cases/vitis-t2t-s1-s5.md)。