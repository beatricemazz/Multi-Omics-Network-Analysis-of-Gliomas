# Multi-Omics Network Analysis of Gliomas

## Project Overview

This project investigates the molecular differences between Glioblastoma (GBM) and Lower-Grade Glioma (LGG) through an integrative analysis of transcriptomic and somatic mutation data from The Cancer Genome Atlas (TCGA).

By combining bioinformatics, statistical analysis and network science, the study explores molecular rewiring, identifies candidate hub genes associated with tumor malignancy, and investigates patient stratification based on molecular and prognostic profiles.

## Methodology

- RNA-seq data preprocessing and quality control
- Differential Gene Expression Analysis (DESeq2)
- Gene Ontology Enrichment Analysis
- Gene Co-expression and Differential Network Analysis
- Network Topology and Hub Gene Identification
- Patient Similarity Networks and Louvain Community Detection
- Multi-Omics Integration via Similarity Network Fusion (SNF)
- Kaplan–Meier Survival Analysis

## Key Results

- Analysis of 373 patients and 14,852 genes.
- Identification of 715 differentially expressed genes.
- Identification of candidate molecular hubs associated with extracellular matrix remodeling and metabolic alterations.
- Identification of seven multi-omics patient communities with distinct survival profiles.

### Functional Enrichment Analysis

<p align="center">
  <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/go_enrichment.png" alt="Gene Ontology biological process enrichment" width="480">
</p>

### Gene Co-expression and Network Rewiring

| GBM hub network | LGG hub network |
| :---: | :---: |
| <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/gbm_hub_network.png" alt="GBM hub network" width="340"> | <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/lgg_hub_network.png" alt="LGG hub network" width="340"> |

### Multi-Omics Patient Stratification

<p align="center"><strong>RNA-only Patient Similarity Network</strong></p>

<p align="center">
  <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/psn_rna.png" alt="RNA-only PSN communities" width="600">
</p>

<p align="center"><strong>Similarity Network Fusion (RNA + Mutation)</strong></p>

<p align="center">
  <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/snf_multiomics.png" alt="Multi-omics SNF communities" width="600">
</p>

<p align="center"><strong>Patient Community Reorganization</strong></p>

<p align="center">
  <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/psn_snf_sankey.png" alt="Patient community reorganization after network fusion" width="500">
</p>

### Mutational and Survival Analysis

<p align="center">
  <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/oncoplot.png" alt="Top-ten mutated genes oncoplot" width="600">
</p>

<p align="center">
  <img src="Glioma_MultiOmics_GitHub_v2%20%281%29/figures/kaplan_meier.png" alt="Kaplan–Meier survival by SNF community" width="550">
</p>

## Technologies

**Language:** R

**Libraries:** TCGAbiolinks, DESeq2, clusterProfiler, igraph, SNFtool, maftools, survival, ggplot2.

## Project Report

[Read the full scientific report](Glioma_MultiOmics_GitHub_v2%20%281%29/Glioma-MultiOmics-Network-Analysis%20Report.pdf)

[Explore the computational analysis](Glioma_MultiOmics_GitHub_v2%20%281%29/DEPM-1_proj_group-16.html)

## Authors

Beatrice Mazzocchi · Leonardo Rocci · Serena Simonetti

MSc in Data Science  
Sapienza University of Rome — 2025
