# Project wiki
> This page contains the project progress, for [Project plan click here](Project-plan)

## Quality control

The first step was to check the quality of the data used. For this purpose I used `FastQC` which I ran against reads obtained using PacBio ([Job script](../blob/master/code/01_raw_qc.job)). It is not an ideal software for this task as Pacbio provides long-reads while this software suite was designed for Iluminna which produces short-reads, which might lead to false negative results of some of the tests. Finally I used `MultiQc` to aggregate all the results into one comprehensive report, which can be viewed [here](https://2002jan.github.io/uu-ga-2026/results/raw_qc_aggregated/pacbio_fastqc_summary.html).

![FastQc statue checks](assets/fastqc-status-check.png)

The results do not look the best at the first sight, but when we take the drawbacks mentioned above into consideration the results do not look that bad and also I do not have other data so I will proceed with the PacBio reads.

## Genome assembly 

The next step was to assembly whole genome using the PacBio reads. For the assembly I used `Canu` ([Job script](../blob/master/code/02_asm.job)), and for the `genomeSize` parameter I used value of `4.5mBp`, which I estimated by looking at the `Enterococcus faecium` genomes on NCBI and choose a value little bit higher as some people recommended it online.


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


| Feature | Value |
|---|---|
| Contigs | 11 |
| Bases | 3,168,420 |
| CDS | 3,135 |
| Genes | 3,241 |
| rRNA | 20 |
| tRNA | 85 |
| tmRNA | 1 |


