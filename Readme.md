# Lacoste Variant Impact Analysis

Reproduction and exploratory extension of the Cell Painting rare disease variant analysis workflow described by Lacoste et al., using image-based profiling to assess the functional impact of coding variants through protein mislocalization phenotypes.

## Project Overview

This project reproduces the core workflow for quantifying variant-induced protein mislocalization from Cell Painting profiles and explores how image-derived phenotypes can be used to characterize variant impact.

The analysis includes:

* Quality control and feature filtering
* Variant impact score calculation
* Morphological feature importance analysis
* Machine learning models for variant impact prediction
* Model validation through cross-validation and overfitting assessment
* Exploratory pathway enrichment analysis of high-impact variants

## Key Results

* Retained **1,428 wells**, **445 morphological features**, and **33 genes** after quality control.
* Identified **DNA–mitochondrial relationships**, **radial distribution features**, and **cell morphology** as major contributors to variant impact.
* Improved model generalization by reducing the predictor set from 10 features to 5 key features.
* Final model achieved:

  * Cross-validated AUC = **0.908**
  * Cross-validated Accuracy = **0.867**
* Exploratory enrichment analysis identified significant Gene Ontology Biological Process and Molecular Function terms associated with high-impact variants.

## Repository Contents

* Jupyter notebooks containing the complete analysis workflow
* QC, feature selection, and machine learning analyses
* Figures generated during the study
* Supporting output files and summary results

## Complete Analysis Report

A complete report containing the full methodology, code, results, figures, validation analyses, and discussion is provided as:

**`Lacoste_variant_impact_analysis.pdf`**

This PDF serves as the primary project report and includes all analyses presented in this repository.
References

1. Lacoste AMB, Ruderfer DM, Singh S, et al. Systematic image-based profiling of coding variants using Cell Painting. GitHub repository and associated study materials. Available at: https://github.com/broadinstitute

2. Bray MA, Singh S, Han H, et al. Cell Painting, a high-content image-based assay for morphological profiling using multiplexed fluorescent dyes. Nat Protoc. 2016;11(9):1757–1774. doi:10.1038/nprot.2016.105

3. Cimini BA, Chandrasekaran SN, Kost-Alimova M, et al. Optimizing the Cell Painting assay for image-based profiling. Nat Protoc. 2023;18(7):1981–2013. doi:10.1038/s41596-023-00840-9
   
4. Caicedo JC, Singh S, Carpenter AE. Applications in image-based profiling of perturbations. Curr Opin Biotechnol. 2016;39:134–142. doi:10.1016/j.copbio.2016.04.003

5. Seal S, Carreras-Puigvert J, Singh S, et al. From pixels to phenotypes: Integrating image-based profiling with cell health data as BioMorph features improves interpretability. Mol Biol Cell. 2024;35(3). doi:10.1091/mbc.E23-08-0298
Ewald JD, Titterton KL, Bäuerle A, et al. Cell Painting for cytotoxicity and mode-of-action analysis in primary human hepatocytes. Cell Syst. 2026;17(5):101566. doi:10.1016/j.cels.2026.101566
Carpenter AE, Jones TR, Lamprecht MR, et al. CellProfiler: image analysis software for identifying and quantifying cell phenotypes. Genome Biol. 2006;7(10). doi:10.1186/gb-2006-7-10-r100
