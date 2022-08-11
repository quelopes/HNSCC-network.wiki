---
title: "Multi-omic data integration"
subtitle: "approaches in head-neck cancers from TCGA "
header-includes:
  - \usepackage{titling}
  - \pretitle{\begin{center}
    \includegraphics[width=2in,height=2in]{d_figures/logo.jpg}\LARGE\\}
  - \posttitle{\end{center}}
  - \usepackage{pdflscape}
  - \newcommand{\blandscape}{\begin{landscape}}
  - \newcommand{\elandscape}{\end{landscape}}
output:
  pdf_document:
    toc: yes
    toc_depth: '4'
    fig_caption: yes
  html_document:
    toc: yes
    toc_depth: 4
---

\newpage

<!-- 
====================
*** INTRODUCTION ***
====================
---> 
# --- Data integration, introduction ---





<!-- 
=====================
*** DATA ANALYSIS ***
=====================
--->
# --- Data analysis from TCGA ---


# Clinical data

| name                | input                 | output                 | library    |
|---------------------|-----------------------|------------------------|------------|
| gather_clinical_data.R  | varios arquivos sao inseridos na tentativa de separar as amostras que serao analisadas| um unico arquivo `.csv` com o nome das amostras que serao analisadas| |


# RNA-Seq

| name                | input                 | output                 | library    |
|---------------------|-----------------------|------------------------|------------|
| rna_seq_expr_matrix_calc_mean.R  | calcula a expressao media em cada estagiamento do cancer (I-IV) | - | |
| SelecExpresGenes.R  | | - | |



# Methylation



# Mutation



<!-- 
======================
*** GRAPH DATABASE ***
======================
--->
# --- Graph database ---




| name                | input                 | output                 | library    |
|---------------------|-----------------------|------------------------|------------|
| gather_clinical_data.R  | varios arquivos sao inseridos na tentativa de separar as amostras que serao analisadas| um unico arquivo `.csv` com o nome das amostras que serao analisadas| |
| rna_seq_expr_matrix_calc_mean.R  | calcula a expressao media em cada estagiamento do cancer (I-IV) | - | |
| SelecExpresGenes.R  | | - | |
| MykME.R  | | - | |
| AMD_WGCNA.R  | | - | |
| ExpressAllWGCNA.R  | | - | |
| Methylation.R  | | - | |
| TSSMatrix.R  | | - | |
| DiffMethy.R  | | - | |
| SelectingGenesMeth.R  | | - | |
| MethyAllWGCNA.R  | | - | |
| Mutation.R  | | - | |
| Enrich.R  | | - | |

Validation.R


Em dados clinicos, recuperar o barcoding do paciente com os aquivos:
`HNSC_BAM_freeze.csv`
`patientDataFreezer.csv`
`patientData.csv`
`hpvSummary.csv`


*Dependences*

* [maftools]()
* [minfi]()
* [ChAMP]()
* [reshape2]()
* [ggplot2]()
* [clusterProfiler]()
* [org.Hs.eg.db]()
* [Biobase]()
* [limma]()
* [survival]()
* [ggfortify]()
* [survminer]()
* [WGCNA]()
* [RTCGA.clinical]()