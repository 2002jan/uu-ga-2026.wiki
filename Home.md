# Project wiki
> This page contains the project progress, for [Project plan click here](Project-plan)

## Quality control

The first step was to check the quality of the data used. For this purpose I used `FastQC` which I ran against reads obtained using PacBio ([Job script](../blob/master/code/01_raw_qc.job)). It is not an ideal software for this task as Pacbio provides long-reads while this software suite was designed for Iluminna which produces short-reads, which might lead to false negative results of some of the tests. Finally I used `MultiQc` to aggregate all the results into one comperhensive report, which can be viewd [here](https://2002jan.github.io/uu-ga-2026/results/raw_qc_aggregated/pacbio_fastqc_summary.html)

![FastQc statue checks](assets/fastqc-status-check-heatmap.png)


