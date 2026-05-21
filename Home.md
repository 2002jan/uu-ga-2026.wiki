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

Alignment plot reveals a dominant reverse diagonal across the largest contig (tig00000002), indicating the chromosome was assembled in reverse relative to the reference. Two forward diagonal segments aligning to opposite termini of the reference confirm the prokaryotic circular chromosome, as the assembly and reference are linearized at different positions. Small contigs show no coherent alignment to the reference, consistent with plasmids.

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

## BWA Alignment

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

