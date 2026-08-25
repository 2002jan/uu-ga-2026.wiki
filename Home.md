# Project wiki
> This page contains the project progress, for [Project plan click here](Project-plan)

## Quality control

The first step was to check the quality of the data used. For this purpose I used `FastQC` which I ran against reads obtained using PacBio ([Job script](../blob/master/code/01_raw_qc.job)). It is not an ideal software for this task as Pacbio provides long-reads while this software suite was designed for Iluminna which produces short-reads, which might lead to false negative results of some of the tests. Finally I used `MultiQc` to aggregate all the results into one comprehensive report, which can be viewed [here](https://2002jan.github.io/uu-ga-2026/results/raw_qc_aggregated/pacbio_fastqc_summary.html).

![FastQc statue checks](assets/fastqc-status-check.png)

As I anticipated given the long-read nature of the data, several FastQC modules flagged warnings or failures across all six partitions. Per `Base Sequence Quality` and `Per Sequence Quality` Scores failed universally. This is expected, as PacBio subreads have a characteristic high raw error rate (~15%) and a quality score distribution that falls outside values expected for Illumina. `Sequence Length Distribution` was flagged as a warning in all samples, which also reflects the variable length nature of PacBio subreads rather than a data issue. `Per Base Sequence Content` and `Per Sequence GC Content` showed mixed results (warnings/fails), likely driven by the non-uniform base composition expected for long reads and the relatively low read counts per partition. `Basic Statistics`, `Per Base N Content`, `Sequence Duplication Levels`, and `Overrepresented Sequences` all passed, confirming no major contamination, or artifactual duplication. Overall, the results are consistent with what is expected when applying FastQC to PacBio and do not indicate underlying data quality problems.

## Genome assembly 

The next step was to assembly whole genome using the PacBio reads. For the assembly I used `Canu` ([Job script](../blob/master/code/02_asm.job)), and for the `genomeSize` parameter I used value of `4.5mBp`, which I estimated by looking at the `Enterococcus faecium` genomes on NCBI and choose a value little bit higher in order to account for potential error in my estimates


## Assembly evaluation

### Blast

Firstly to validate my assembly I blasted it against the NCBI's "Refseq prokaryote reference genomes" database. The reason why I used this much smaller database is that the assembly was too large for online blast tools and there were problems with uppmax at that time, so I needed to run it locally, for which I used docker and the `ncbi/blast` image, which allowed me to download the mentioned database as well as run the blast itself without need to install any additional software on my computer.

The two post important results from the blast are for the first and the biggest assembly. The first one is that genome has `suggestCircular=yes` which is good, as we are working with prokaryotic organisms. The second one is that the first significant alignment is with a chromosome, and to be more precised chromosome of the same species but different strain, with a very high score of `2.541e+05`. Below is the table with first 8 alignments based on the score


| Sequence ID | Species/Strain name | Score (Bits) | E-value |
|---|---|---|---|
| NZ_CP038996.1 | Enterococcus faecium strain SRR24 chromosome, complete sequence | 2.541e+05 | 0.0 |
| NZ_CP079880.1 | Enterococcus lactis strain CX 2-6_2 chromosome, complete sequence | 79809 | 0.0 |
| NZ_NBSL01000002.1 | Enterococcus avium strain FDAARGOS_182 scf7180000004944, whole genome shotgun sequence | 41076 | 0.0 |
| NZ_JBMOTK010000002.1 | Enterococcus entomosocium strain BT0165 3, whole genome shotgun sequence | 39925 | 0.0 |
| NZ_AP022822.1 | Enterococcus saigonensis strain VE80 chromosome, complete sequence | 25363 | 0.0 |
| NZ_CP022930.1 | Enterococcus durans strain BDGP3 chromosome, complete sequence | 24943 | 0.0 |
| NZ_CP068483.1 | Enterococcus hirae strain FDAARGOS_1123 chromosome | 24727 | 0.0 |
| NZ_KE136488.1 | Enterococcus villorum ATCC 700913 acOto-supercont2.1, whole genome shotgun sequence | 24456 | 0.0 |


### Quast

Another tool I used to evolute the assembly was `Quast`. This tool also works with only assembled genome, but I decided to look for a reference genome on NCBI to have a broader picture. I ended up using [Genome assembly ASM973400v2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/), which also has a `reference` tag. The only important disclaimer here is that the reference genome is from a different strain of `Enterococcus faecium`, which is why we can except some difference between assembly and reference, but nevertheless it will help to evaluate the assembly. The script I used for running this software [can be found here](../blob/master/code/03_quast.job).

The whole [Quast report can be found here](https://2002jan.github.io/uu-ga-2026/results/quast/report.html), but I will focus here on the most relevant metrics/scores. 

| Metric | Value | Comment |
|---|---|---|
| # contigs | 11 | Having only 11 contigs is very good as the whole genome is 1 contig plus plasmids. In this case one contig is 2.77 Mb which means that it is probably close to complete genome which was also confirmed by blast. |
| N50 | 2.77 Mb | This value is equal to the largest contig (which is confirmed by `L50` = 1), which means that a single contig accounts for over half of total assembly length, which indicates that the assembly worked well and the chromosome has been resolved in one piece. | 
| Genome fraction | 88.5% | This value indicates that 88.5% of the reference genome is covered by the assembly. This would be concering but becuase reference is a different strain such value can be expected. |
| GC% match | 37.77 vs 38.02 | GC content difference between reference and assembly is only 0.25 percentage points, which is very small and can be expected in strain-level variation and suggests no contamination. |

### Mummer plot

Third tool I used for evaluation was `Mummer`, using which I generated a Mummer plot of assembly alignment against the reference ([Full script can be found here](../blob/master/code/04_mummer.job)). 

![Mummer plot](assets/mummer.png)

The plot is dominated by a single contig spanning ~85–90% of the y-axis and containing all significant alignments, consistent with the `Quast` result that one 2.77 Mb contig covers essentially the whole chromosome. Reference coverage is continuous from 0 to 2.75 Mb with no large gaps. The alignments fall into three blocks: two forward diagonals against the last \~500 kb and first \~800 kb of the reference, and a long reverse diagonal covering the remaining \~1.2 Mb. The two forward blocks are really one continuous run given the chromosome is circular (`suggestCircular=yes` from `blast`), so the split just reflects assembly and reference being linearized at different origins.

The central reverse block is likely caused by a genuine large inversion from recombination between inverted repeats, though a `Canu` misassembly across a repeat, or real rearrangement between strains, cannot be excluded.

Small contigs show no coherent alignment to the reference, consistent with plasmids.

### BCFtools Variant Analysis

For variant calling I used `BCFtools` and mapped the assembled contigs against the reference genome ([For job script click here](../blob/master/code/05_snp_calling.job)). A total of ~6,280 variant sites were identified across the 86.7% of the reference covered by the assembly, with a mean mapping depth of 0.88x. The mean mapping quality of 47.8 indicates reliable alignment of the contigs to the reference.

![Substitutions plot](assets/substitutions.png)

The substitution spectrum showed a clear transition dominated pattern, with A->G, G->A, C->T, and T->C substitutions each accounting for approximately 1,200 variants, while transversions were much less frequent, with the cumulative Ts/Tv ratio of ~3.0.


| Metric | Value |
|---|---|
| Total variant sites | ~6,280 |
| Reference coverage | 86.7% |
| Mean mapping depth | 0.88x |
| Mean mapping quality | 47.8 |
| Ts/Tv ratio | ~3.0 |


## Annotation

For the annotation I used `Prokka`, which is a "rapid prokaryotic genome annotation" software ([For full script click here](../blob/master/code/06_prokka.job)).

| Feature | Prokka Assembly | Reference (NCBI) | Difference |
|---|---|---|---|
| Total genes | 3,241 | 2,902 | +339 |
| CDS | 3,135 | 2,810 | +325 |
| rRNA | 20 | 18 (6x5S, 6x16S, 6x23S) | +2 |
| tRNA | 85 | 70 | +15 |
| tmRNA | 1 | - | - |

Compared to the reference strain (annotated by NCBI PGAP), the assembly has 325 additional CDS and 339 additional genes. This excess is consistent with the extra sequence identified in the QUAST analysis and likely reflects strain specific accessory genome content such as genomic islands or plasmid-carried genes.

The RNA complement is consistent with a complete assembly. The 20 rRNA genes represent 6-7 full rRNA operons, closely matching the 6 complete operons in the reference (6x5S, 6x16S, 6x23S). The tRNA count of 85 exceeds the reference's 70, with the additional tRNAs likely residing on the strain-specific contigs absent from the reference. The presence of a single tmRNA confirms the core chromosome is intact. Overall, the annotation results look good when compared with the reference and consistent with a near-complete assembly of a divergent strain carrying additional genome content.

## RNA-Seq trimming

Before using the RNA-Seq reads I ran a QC/trimming pipeline on the raw reads for all six samples: `FastQC` on the raw reads ([Job script](https://github.com/2002jan/uu-ga-2026/blob/master/code/rna_trimming/raw_qc.job)), trimming using `Trimmomatic` ([Job script](https://github.com/2002jan/uu-ga-2026/blob/master/code/rna_trimming/trimming.job)), and finally `FastQC` on the trimmed output ([Job script](https://github.com/2002jan/uu-ga-2026/blob/master/code/rna_trimming/trimmed_qc.job)), with every QC run aggregated using `MultiQC`.

The raw reads failed two `FastQC` modules across the board: `Adapter Content` (climbing up to ~45% by the end of the read) and `Overrepresented Sequences`, both expected for untrimmed, rRNA-heavy RNA-Seq data. Full `MultiQC` report for raw RNA-Seq reads can be viewed [here](https://2002jan.github.io/uu-ga-2026/results/raw_rna_qc/multiqc/multiqc_rna_raw.html).

![FastQC raw RNA-Seq status checks](https://github.com/2002jan/uu-ga-2026/wiki/assets/fastqc-status-raw-rna.png)

For trimming I used `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`, standard values that balance removing low quality/adapter sequence against not over-trimming. Only ~4-5% of pairs were fully dropped, but a notably large fraction (38-45%) survived as forward-only (R1), with reverse-only survival negligible (~0.2%). Cross-referencing the raw `FastQC` `percent_fails`, R2 consistently failed one more module than R1 in every sample, so this looks like a real systematic quality difference. 

| Sample | Condition | Input pairs | Both surviving | Forward only | Dropped |
| --- | --- | --- | --- | --- | --- |
| ERR1797969 | Serum | 25 937 368 | 13 206 103 (50.92%) | 11 615 499 (44.78%) | 1 070 753 (4.13%) |
| ERR1797970 | Serum | 26 634 380 | 14 843 614 (55.73%) | 10 530 060 (39.54%) | 1 210 808 (4.55%) |
| ERR1797971 | Serum | 27 609 615 | 14 186 338 (51.38%) | 11 830 281 (42.85%) | 1 545 834 (5.60%) |
| ERR1797972 | BH | 27 078 884 | 13 896 690 (51.32%) | 11 776 428 (43.49%) | 1 357 207 (5.01%) |
| ERR1797973 | BH | 23 953 340 | 13 831 750 (57.74%) | 9 150 880 (38.20%) | 923 316 (3.85%) |
| ERR1797974 | BH | 23 240 177 | 12 544 127 (53.98%) | 9 574 381 (41.20%) | 1 080 073 (4.65%) |

Post-trimming, `Adapter Content` flips from fail to pass across all samples (under 5% along the whole read length), confirming the adapter clipping worked. `Overrepresented Sequences` and `Sequence Duplication Levels` remain flagged, still consistent with rRNA contamination rather than a trimming problem. `MultiQC` report for trimmed RNA-Seq reads can be viewed [here](https://2002jan.github.io/uu-ga-2026/results/trimmed_rna_qc/multiqc/multiqc_trimmed.html).

![FastQC trimmed RNA-Seq status checks](https://github.com/2002jan/uu-ga-2026/wiki/assets/fastqc-status-trimmed-rna.png)

## BWA Alignment

> Note: the alignment and expression results below were generated using the provided pre-trimmed reads, prior to the trimming step being added; the two are highly consistent (within ~1% of read counts retained).

For this step I used `BWA` to align transcriptomics data against the annotated genome. Firstly I indexed the genome and then used `bwa mem` to align both paired and single reads, merged all the outputs for each sample using `samtools merge` and finally calculated stats also using `samtools` ([For full script click here](../blob/master/code/07_bwa_align.job)).

| Sample | Total reads | % Mapped | % Properly paired | Secondary alignments | Singletons |
|---|---|---|---|---|---|
| ERR1797969 | 36 047 083 | 98.51% | 96.15% | 36 883 | 1 957 |
| ERR1797970 | 38 316 844 | 98.57% | 96.33% | 41 830 | 2 410 |
| ERR1797971 | 37 885 366 | 98.54% | 96.48% | 38 937 | 2 112 |
| ERR1797972 | 37 395 765 | 98.78% | 96.80% | 28 378 | 1 210 |
| ERR1797973 | 35 171 256 | 98.80% | 96.88% | 26 261 | 1 370 |
| ERR1797974 | 32 919 545 | 98.81% | 96.88% | 24 744 | 1 198 |

All six samples showed excellent alignment quality to the assembled genome. Mapping rates ranged between 98.51-98.81%, with properly paired reads between 96.15-96.88%. Secondary alignments were low (<0.1% of reads), singletons are negligible, and also no duplicates or supplementary alignments.

These metrics confirm high-quality libraries and a robust genome assembly for expression analysis. Also the difference between Serum (69-71) and BH (72-74) are negligible.

## HTSeq Read Counting

Read counting was performed using `HTSeq-count` against the annotated genome, across three replicates of two conditions: Serum (69–71) and BH (72–74) ([For full script click here](../blob/master/code/08_run_htseq.job)). Then all the counts were combined into one `tsv` file using a [python script](../blob/master/code/08_5_htseq_build_matrix.py).

| Sample | Condition | Total reads | `__no_feature` | `__ambiguous` | `__too_low_aQual` | `__not_aligned` | Assigned reads | Assignment rate |
|---|---|---|---|---|---|---|---|---|
| ERR1797969 | Serum | 36,047,083 | 21,838,746 | 6,956 | 555,385 | 322,015 | 13,323,981 | 37.0% |
| ERR1797970 | Serum | 38,316,844 | 22,330,423 | 11,028 | 620,830 | 320,849 | 15,033,714 | 39.2% |
| ERR1797971 | Serum | 37,885,366 | 22,546,052 | 10,209 | 641,854 | 324,769 | 14,362,482 | 37.9% |
| ERR1797972 | BH | 37,395,765 | 22,511,345 | 19,285 | 460,379 | 269,331 | 14,135,425 | 37.8% |
| ERR1797973 | BH | 35,171,256 | 20,440,089 | 19,854 | 394,619 | 242,585 | 14,074,109 | 40.0% |
| ERR1797974 | BH | 32,919,545 | 19,464,775 | 20,564 | 396,498 | 229,064 | 12,808,644 | 38.9% |

The resulting assignment rates of 37–40% were below the expected 70–85% for prokaryotic RNA-Seq, with `__no_feature` accounting for 55–60% of all reads per sample. This is most likely attributable to rRNA contamination, because reads mapped to the 20 rRNA genes annotated probbaly fall into `__no_feature` when `HTSeq` is run with `-t CDS`, since rRNA features are excluded from counting. 

Despite the low overall assignment rate, the results remain suitable for differential expression analysis. Approximately 13–15 million reads were successfully assigned for each sample. Moreover, the assignment rates are highly consistent across both conditions (BH: 38.9% mean, Serum: 38.0% mean), meaning the read loss is symmetric and does not introduce bias into comparisons. The remaining summary counters: `__ambiguous` (< 0.1%), `__not_aligned` (~0.9%, consistent with BWA flagstat), and `__alignment_not_unique` (0), all of which are within acceptable ranges.

## Deseq2 expression analysis

Differential expression analysis was performed using `DESeq2` ([For full R script click here](../blob/master/code/09_run_deseq2.R)). Genes with fewer than 10 total counts across all samples were excluded prior to analysis, and differentially expressed genes (DEGs) were defined by an adjusted p-value threshold of `padj` < 0.05 and an absolute `log2 fold change` greater than 1. The contrast was set as Serum vs BH, meaning positive `log2FC` values indicate higher expression in serum and negative values indicate higher expression in BH.

PCA of variance stabilized counts showed near-perfect separation of the two conditions along PC1, which accounted for 92% of total variance, with PC2 explaining only 3%. Replicates within each condition clustered tightly (along PC1), confirming high technical reproducibility across all six samples and indicating that the dominant source of biological variation in the dataset is the condition difference rather than technical noise.

![PCA Plot](assets/pca_plot.png)

A total of 995 DEGs were identified, with 518 upregulated in serum and 477 upregulated in BH, representing approximately 30–35% of the filtered gene set. This large, broadly balanced transcriptional response suggests that both conditions drive distinct active transcriptional programs rather than one condition globally suppressing expression. The volcano plot shows several genes with exceptionally high statistical confidence (-log10 padj > 200), reflecting the substantial sequencing depth (~32–38 million reads per sample) provided high statistical power.

![Volcano plot](assets/volcano_plot.png)

The MA plot confirmed that DESeq2 normalization was effective, with the bulk of non-significant genes centered around log2FC = 0 across all expression levels.

![Ma plot](assets/ma_plot.png)

The top 20 DEG heatmap showed clean, unambiguous separation of the two conditions, with all three replicates within each condition clustered together. Moreover, the top serum-upregulated genes included multiple purine biosynthesis genes (purM, purB, purH, purL) and nutrient acquisition genes (dppE, folT_1), while the top BH-upregulated genes were dominated by fatty acid biosynthesis genes (accA, fabH), suggesting a coherent biological signal driven by the nutrient availability difference between the two conditions.

![Top 20 heatmap](assets/top20_deg_heatmap.png)

### Top 20 DEGs

|    | GeneID         | Name   |   baseMean | `log2FoldChange` |  `lfcSE` |     stat |     `pvalue` |       `padj` | significant   |
|---:|:---------------|:-------|-----------:|-----------------:|---------:|---------:|-------------:|-------------:|:--------------|
|  1 | LBPAPNCJ_00211 | -      |   2606.65  |          6.69135 | 0.165435 |  40.447  | 0            | 0            | Up in Serum   |
|  2 | LBPAPNCJ_01534 | -      |   8208.31  |          7.61211 | 0.151214 |  50.3399 | 0            | 0            | Up in Serum   |
|  3 | LBPAPNCJ_00209 | -      |   1921.05  |          5.96118 | 0.156371 |  38.122  | 5.54385e-318 | 5.03382e-315 | Up in Serum   |
|  4 | LBPAPNCJ_01533 | dppE   |   1192.64  |          5.69854 | 0.152992 |  37.2473 | 1.17282e-303 | 7.98689e-301 | Up in Serum   |
|  5 | LBPAPNCJ_00794 | queT_2 |   1583.25  |          5.0745  | 0.149795 |  33.8764 | 1.4842e-251  | 8.08595e-249 | Up in Serum   |
|  6 | LBPAPNCJ_02582 | purM   |   1425.32  |          7.58651 | 0.230966 |  32.8468 | 1.26403e-236 | 5.73869e-234 | Up in Serum   |
|  7 | LBPAPNCJ_00870 | adhE   |   1241.7   |          4.94033 | 0.155024 |  31.8682 | 7.37117e-223 | 2.86844e-220 | Up in Serum   |
|  8 | LBPAPNCJ_01551 | folT_1 |   1055.06  |          4.12874 | 0.135933 |  30.3733 | 1.23589e-202 | 4.20821e-200 | Up in Serum   |
|  9 | LBPAPNCJ_00059 | accA   |   1094.95  |         -4.61663 | 0.153565 | -30.0631 | 1.47239e-198 | 4.45642e-196 | Up in BH      |
| 10 | LBPAPNCJ_02578 | ydhF   |    702.318 |          6.16621 | 0.21306  |  28.9412 | 3.62291e-184 | 9.86882e-182 | Up in Serum   |
| 11 | LBPAPNCJ_02584 | purL   |   1281.19  |          8.36101 | 0.293403 |  28.4966 | 1.28921e-178 | 3.19254e-176 | Up in Serum   |
| 12 | LBPAPNCJ_01549 | msmX   |    553.672 |          6.10767 | 0.222145 |  27.494  | 2.06918e-166 | 4.69703e-164 | Up in Serum   |
| 13 | LBPAPNCJ_01399 | -      |    722.855 |          3.98228 | 0.147423 |  27.0126 | 1.04993e-160 | 2.2e-158     | Up in Serum   |
| 14 | LBPAPNCJ_02589 | purB   |    535.487 |          3.75529 | 0.144695 |  25.9531 | 1.67821e-148 | 3.26531e-146 | Up in Serum   |
| 15 | LBPAPNCJ_00061 | cfiB   |    555.058 |         -4.6149  | 0.182656 | -25.2655 | 7.64635e-141 | 1.38858e-138 | Up in BH      |
| 16 | LBPAPNCJ_00068 | fabH   |    505.97  |         -4.29315 | 0.173422 | -24.7555 | 2.70375e-135 | 4.60313e-133 | Up in BH      |
| 17 | LBPAPNCJ_02967 | ohrB_2 |    331.85  |          5.12442 | 0.21543  |  23.7869 | 4.5614e-125  | 7.30898e-123 | Up in Serum   |
| 18 | LBPAPNCJ_03103 | -      |   1813.52  |          2.51376 | 0.10775  |  23.3295 | 2.2278e-120  | 3.3714e-118  | Up in Serum   |
| 19 | LBPAPNCJ_02580 | purH   |   1336.02  |          7.2919  | 0.322905 |  22.5822 | 6.48383e-113 | 9.29576e-111 | Up in Serum   |
| 20 | LBPAPNCJ_00386 | -      |    438.68  |         -3.96042 | 0.175422 | -22.5766 | 7.36533e-113 | 1.00316e-110 | Up in BH      |

## Comparison with the original paper

The original study identified 860 DEGs representing 27.8% of the genome, using a threshold of q < 0.001 and fold change > 2. My analysis identified 995 DEGs using slightly more lenient thresholds (padj < 0.05, |log2FC| > 1) and mapping to a different assembled genome, which together most likely accounted for the increase in DEG count. The scale and direction of the transcriptional response are consistent between the two.

The most important finding from Zhang et al. is the upregulation of the *de novo* purine biosynthesis pathway in serum which is strongly reproduced in our results. Multiple *pur* operon genes (purM, purB, purH, purL) appear among the most significantly differentially expressed genes in our dataset, with log2 fold changes of 4-8 and adjusted p-values approaching zero. This is consistent with the biological interpretation that serum is a purine-limited environment, forcing *E. faecium* to activate *de novo* purine synthesis for survival and replication. The upregulation of fatty acid biosynthesis genes (accA, fabH) in BH medium is also consistent with the paper's findings regarding active membrane biogenesis during growth in a nutrient-rich laboratory medium.

Top 3 DEGs in our analysis (LBPAPNCJ_00211, LBPAPNCJ_01534, LBPAPNCJ_00209) could not be assigned gene names by Prokka, yet show some of the highest fold changes in the entire dataset (log2FC 5.96-7.61, all strongly upregulated in serum). Zhang et al. reported a 58.4 kbp prophage-like gene cluster with significantly higher expression in serum, and these unnamed  genes in my assembly are strong candidates for belonging to this cluster. 

# Extra analysis

## ResFinder Resistance Analysis

Antimicrobial resistance profiling was performed using `ResFinder` hosted on [DTU servers](https://genepi.food.dtu.dk/resfinder), with default settings, against the assembled *E. faecium* genome. The analysis identified four resistance genes and 21 chromosomal point mutations spanning five antibiotic classes. The complete predicted phenotype is summarised in the species-specific phenotype table below.

| Resistance gene | Identity | Coverage | Contig | Position in contig | Phenotype |
|---|---|---|---|---|---|
| aac(6')-Ii | 99.64% | 100% | tig00000001 (chromosome) | 1,519,999–1,520,547 | Tobramycin, Gentamicin, Dibekacin, Sisomicin, Netilmicin |
| msr(C) | 98.99% | 100% | tig00000001 (chromosome) | 482,488–483,966 | Erythromycin, Telithromycin, Quinupristin, Pristinamycin IA, Virginiamycin S |
| VanHAX | 100.00% | 100% | tig00000005 (plasmid) | 4,974–7,580 | Vancomycin, Teicoplanin |
| VanHAX | 99.96% | 99.96% | tig00000005 (plasmid) | 37,396–40,001 | Vancomycin, Teicoplanin |

The most significant finding was the detection of the **VanHAX** operon on **tig00000005**, confirming this is a plasmid and directly corroborating the prediction from QUAST that the unaligned contigs carry accessory genome content. VanHAX was found in two copies on this plasmid (at positions 4,974–7,580 and 37,396–40,001) with near-perfect identity (100% and 99.96%), conferring high-level resistance to both vancomycin and teicoplanin. Plasmid-borne VanA resistance is horizontally transferable between strains and species, which is of considerable clinical and epidemiological concern. Fluoroquinolone resistance was explained by two point mutations in the quinolone resistance-determining regions: gyrA E87G and parC S80I. Ampicillin resistance was attributed to 19 point mutations in *pbp5*, the penicillin-binding protein 5 gene. Both aac(6')-Ii (aminoglycoside resistance) and msr(C) (macrolide/streptogramin resistance) were detected on the main chromosome and represent intrinsic resistance genes present in virtually all *E. faecium* strains rather than acquired resistance. Moreover, no resistance was detected for linezolid, tigecycline, or chloramphenicol, representing the remaining treatment options for this strain.

### Predicted Resistance Phenotype — *E. faecium* Specific

| Antimicrobial | Class | Phenotype | Match | Genetic background |
|---|---|---|---|---|
| Vancomycin | Glycopeptide | Resistant | 3 | VanHAX |
| Teicoplanin | Glycopeptide | Resistant | 3 | VanHAX |
| Ampicillin | Beta-lactam | Resistant | 3 | pbp5 mutations |
| Ciprofloxacin | Quinolone | Resistant | 3 | gyrA E87G, parC S80I |
| Gentamicin | Aminoglycoside | Resistant | 2 | aac(6')-Ii |
| Erythromycin | Macrolide | Resistant | 2 | msr(C) |
| Quinupristin+dalfopristin | Streptogramin | No resistance | 0 | — |
| Linezolid | Oxazolidinone | No resistance | 0 | — |
| Tetracycline | Tetracycline | No resistance | 0 | — |
| Chloramphenicol | Amphenicol | No resistance | 0 | — |
| Tigecycline | Tetracycline | No resistance | 0 | — |
| Fosfomycin | Fosfomycin | No resistance | 0 | — |

### Chromosomal Point Mutations

| Gene | Mutation | Nucleotide change | Amino acid change | Resistance | PMID |
|---|---|---|---|---|---|
| gyrA | p.E87G | GAG → GGG | E → G | Nalidixic acid, Ciprofloxacin | 12373497 |
| parC | p.S80I | AGC → ATC | S → I | Nalidixic acid, Ciprofloxacin | 12373497 |
| pbp5 | p.V24A | GTA → GCA | V → A | Ampicillin | 25182648 |
| pbp5 | p.S27G | AGT → GGT | S → G | Ampicillin | 25182648 |
| pbp5 | p.R34Q | CGG → CAG | R → Q | Ampicillin | 25182648 |
| pbp5 | p.G66E | GGA → GAA | G → E | Ampicillin | 25182648 |
| pbp5 | p.A68T | GCA → ACA | A → T | Ampicillin | 25182648 |
| pbp5 | p.E85D | GAA → GAT | E → D | Ampicillin | 25182648 |
| pbp5 | p.E100Q | GAG → CAG | E → Q | Ampicillin | 25182648 |
| pbp5 | p.K144Q | AAA → CAA | K → Q | Ampicillin | 25182648 |
| pbp5 | p.T172A | ACA → GCA | T → A | Ampicillin | 25182648 |
| pbp5 | p.L177I | TTA → ATA | L → I | Ampicillin | 25182648 |
| pbp5 | p.D204G | GAC → GGC | D → G | Ampicillin | 25182648 |
| pbp5 | p.A216S | GCA → TCC | A → S | Ampicillin | 25182648 |
| pbp5 | p.T324A | ACA → GCA | T → A | Ampicillin | 25182648 |
| pbp5 | p.M485A | ATG → GCG | M → A | Ampicillin | 25182648 |
| pbp5 | p.N496K | AAT → AAA | N → K | Ampicillin | 25182648 |
| pbp5 | p.A499T | GCA → ACA | A → T | Ampicillin | 25182648 |
| pbp5 | p.E525D | GAG → GAT | E → D | Ampicillin | 25182648 |
| pbp5 | p.E629V | GAA → GTA | E → V | Ampicillin | 25182648 |
| pbp5 | p.P667S | CCC → TCG | P → S | Ampicillin | 25182648 |
