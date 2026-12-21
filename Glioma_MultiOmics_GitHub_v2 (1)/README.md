# Network-Based Multi-Omics Analysis of Gliomas

A network science project investigating molecular differences between glioblastoma (GBM) and mixed lower-grade glioma (LGG), using TCGA RNA-seq, somatic mutation and clinical data.

**Methods:** DESeq2 · Gene Ontology enrichment · Differential Co-expression Networks · Louvain community detection · Similarity Network Fusion · Kaplan–Meier analysis.

## Functional Enrichment Analysis

Differential expression analysis identified 715 significant genes. Gene Ontology enrichment highlights extracellular matrix organization in GBM-upregulated genes and synaptic processes in downregulated genes.

![GO biological process enrichment](figures/go_enrichment.png)

## Gene Co-expression and Network Rewiring

Condition-specific co-expression networks and a differential co-expression network (DCN) were used to identify candidate hubs and changes in gene connectivity. The pink nodes in the GBM network represent hubs also found in the DCN, as defined in the report.

| GBM hub network | LGG hub network |
| :---: | :---: |
| ![GBM hub network](figures/gbm_hub_network.png) | ![LGG hub network](figures/lgg_hub_network.png) |

## Multi-Omics Patient Stratification

The RNA-only Patient Similarity Network (PSN) identified three communities. Similarity Network Fusion (SNF), integrating RNA expression with mutation data, identified seven communities.

| RNA-only PSN | RNA + mutation SNF |
| :---: | :---: |
| ![RNA-only PSN communities](figures/psn_rna.png) | ![Multi-omics SNF communities](figures/snf_multiomics.png) |

The alluvial plot shows patient rearrangement after integration (adjusted Rand index = 0.494).

![Patient community reorganization after network fusion](figures/psn_snf_sankey.png)

## Mutational and Survival Analysis

The oncoplot summarizes the ten most frequently altered genes in the report. Kaplan–Meier curves show distinct survival patterns across SNF communities; these exploratory associations do not establish independent prognostic value.

![Top-ten mutation oncoplot](figures/oncoplot.png)

![Kaplan–Meier survival by SNF community](figures/kaplan_meier.png)

## Project information

**Authors:** Beatrice Mazzocchi · Leonardo Rocci · Serena Simonetti  
MSc in Data Science — Sapienza University of Rome, December 2025.

**Data:** [TCGA — GDC Data Portal](https://portal.gdc.cancer.gov/)

**Tools:** R, TCGAbiolinks, DESeq2, clusterProfiler, igraph, SNFtool, maftools, survival.

---

*Figure provenance:* the panels above match the report (Figs. 1c, 1e–f, 2a–c, 3a–b). The PSN, SNF, alluvial and survival PNGs are extracted unmodified from the original HTML. The GO, hub network and top-ten oncoplot panels are extracted at native resolution from the report. The HTML contains different [GO enrichment](figures/html_variants/go_enrichment_full.png) and [top-20 oncoplot](figures/html_variants/oncoplot_top20.png) versions, retained separately without harmonizing their results.
