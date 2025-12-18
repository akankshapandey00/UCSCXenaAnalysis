# UCSC Xena analysis (Python notebook)

## Overview
`UCSCXenaAnalysis.ipynb` connects to UCSC Xena and pulls:
- expression values for a gene panel
- phenotype fields needed to label tumor vs normal
- survival fields for overall survival analysis

It then:
- compares tumor vs normal expression per gene (Mann–Whitney U)
- fits a Cox proportional hazards model per gene
- generates tumor vs normal plots
- generates Kaplan–Meier curves using a median split (high vs low expression) on tumor samples

## Data source (as used in the notebook)
Xena hub:
- `https://toil.xenahubs.net`

Cohort:
- `TCGA TARGET GTEx`

Expression dataset:
- `TcgaTargetGtex_RSEM_Hugo_norm_count`

Phenotype dataset:
- selected from the hub’s clinicalMatrix list (the notebook assigns `phen_ds = clin_ds[2]["name"]`)

Survival dataset:
- `TCGA_survival_data`

## Gene panel input
The notebook reads genes from:
- `my_gene_panel.txt`

Rules applied in the notebook:
- empty lines and lines starting with `#` are skipped
- duplicate gene symbols are removed while preserving order

## Python dependencies (imported in the notebook)
- xenaPython
- pandas
- numpy
- scipy (mannwhitneyu)
- lifelines (CoxPHFitter, KaplanMeierFitter)
- matplotlib
- seaborn

## Outputs
The notebook produces tables/prints and plots inline (no output files are written by the notebook code).
