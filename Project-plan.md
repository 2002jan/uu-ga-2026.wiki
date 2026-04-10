# Project Plan

## Project aim

The aim of this project is to reproduce and validate the key findings of the "RNA-seq and Tn-seq reveal fitness
determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" paper by Zhang et al. (2017,
*BMC Genomics*) by re-analysing sequencing data from *Enterococcus faecium* strain E745. Specifically, I aim to:

- Assemble and annotate the complete genome of *E. faecium* E745 using short- and long-read sequencing data.
- Identify genes that are differentially expressed during growth in human serum versus rich medium (BHI) using RNA-seq.
- Identify genes conditionally essential for growth in human serum using Tn-seq.
- Confirm whether nucleotide biosynthesis and carbohydrate metabolism genes are key fitness determinants in serum, as
  reported in the original paper.

---

## Research questions

- Which genes are differentially expressed in *E. faecium* E745 during growth in human serum compared to BHI?
- Which genes are conditionally essential (fitness determinants) for growth in serum, as identified by Tn-seq?
- Do our results support the original paper's conclusion that nucleotide biosynthesis (e.g. *purD*, *purH*, *pyrF*,
  *pyrK_2*) and carbohydrate uptake (*manY_2*) are critical for survival in blood?

---

## 2. Data Overview

| Data type         | Platform                   |
|-------------------|----------------------------|
| Short reads (WGS) | Illumina HiSeq (100 bp PE) |
| Long reads (WGS)  | PacBio RS II SMRT          |
| Long reads (WGS)  | Oxford Nanopore MinION     |
| RNA-seq           | Illumina HiSeq (100 bp PE) |
| Tn-seq            | Illumina HiSeq (50 bp SE)  |

---

## Analysis workflow

### Pipeline overview

```mermaid
flowchart TD
    A[Download raw data] --> QC

    subgraph QC["Quality Control"]
        direction LR
        B[Raw read QC\nFastQC - 10 min]
        B --> C[Adapter & quality trimming\nTrimmomatic - 50min per file]
        C --> D[Post-trim QC\nFastQC - 10min]
    end

    subgraph ASSEMBLY["Genome Assembly"]
        E[Assemble PacBio reads\nCanu - 2.5h]
    end

    QC --> ASSEMBLY

    subgraph ASSEMBLY_EVALUATION[Assembly evaluation]
        direction LR
        AE1[Newly generated genome assembly evaluation\nQuast - 15min]
        AE1 --> AE2[Generate dot-plot vs reference genome\nMUMmerplot - 5min]
        AE2 --> AE3[SNP calling / variant detection\nBCFtools - 90min]
    end
    ASSEMBLY --> ASSEMBLY_EVALUATION

    subgraph ANNOTATION[Annotation]
        direction LR
        A1[Annotation\nProkka - 5min]
        A1 --> A2[Functional annotation\neggNOGmapper - 13h]
    end
    ASSEMBLY_EVALUATION --> ANNOTATION

    subgraph RNASEQ ["RNA-seq Analysis"]
        RNA1[RNA-Seq reads alignment against the assembled genome\nBWA - 45min]
    end
    ANNOTATION --> RNASEQ

    subgraph TNSEQ[Tn-seq Analysis]
        direction LR
        TN1[Reads count\nHtseq - 7h]
        TN1 --> TN2[Expression analyses\nDeseq2 - 10min]
    end
    ANNOTATION --> TNSEQ

    subgraph EXTRA[Extra analysis]
        direction LR
        E1[Evaluate antibiotic resistance potential]
        E2[Identify essential genes for growth in human serum based on the Tn-Seq data analysis]
    end
    ANNOTATION --> EXTRA
    TNSEQ --> EXTRA
```

---

## Checkpoints

| Date (finished by dates) | Checkpoint                                  |
|--------------------------|---------------------------------------------|
| 10 April                 | Project plan complete                       |
| 16 April                 | Genome assembly                             |
| 18 April                 | Quast evaluation                            |
| 19 April                 | MUMmerplot                                  |
| 21 April                 | BCFtools                                    |
| 5 May                    | Annotation complete (Prokka + eggNOGmapper) |
| 11 May                   | RNA mapping complete (BWA)                  |
| 13 May                   | Read counting complete (HTSeq)              |
| 19 May                   | Differential expression complete (DESeq2)   |
| 22 May                   | Wiki finalized                              |
| 26 May                   | Presentation                                |

---

## Data organisation

I will store data on the allocated 32GB on UPPMAX and also have backup of each result on my personal computer or cloud

---

## Project Directory Structure

```
project_root/
├── analyses/
│   ├── 01_preprocessing/
│   │   ├── fastqc_raw/
│   │   ├── trimmomatic/
│   │   └── fastqc_trimmed/
│   ├── 02_genome_assembly/
│   │   └── canu_pacbio/
│   ├── 03_assembly_evaluation/
│   │   ├── quast/
│   │   ├── mummerplot/
│   │   └── bcftools/
│   ├── 04_annotation/
│   │   ├── prokka/
│   │   └── eggnog/
│   ├── 05_rnaseq/
│   │   └── bwa_mapping/
│   └── 06_tnseq/
│       ├── htseq_counts/
│       └── deseq2/
├── code/ #Folder with scripts
├── data/
│   ├── metadata/
│   │   └── sample_information.csv
│   └── raw_data/ #Link to folder with data on UPPMAX 
└── results/ #Folder with all results including calculation results and figures
```

## Metadata Plan

The metadata file `data/metadata/sample_information.csv` will contain the following columns:

| Column              | Example                              |
|---------------------|--------------------------------------|
| id                  | SRR5398536                           |
| sample_name         | BHI_rep1                             |
| data_type           | RNA-seq / WGS / Tn-seq               |
| sequencing_platform | Illumina / PacBio / Nanopore         |
| read_type           | paired-end / single-end              |
| condition           | BHI / serum / heat-inactivated-serum |
| notes               | additioanl information if needed     |
