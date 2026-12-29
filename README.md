# Sorghum Grain Metabolome–Genome Analysis

This repository consolidates four analysis code collections associated with the sorghum grain metabolome–genome study. The original analysis scripts are retained in separate folders to preserve their provenance and make the workflows easy to locate.

## Repository contents

| Folder | Code | Purpose | Main files |
|---|---|---|---|
| `Code_S1_FilterVCF_Multilocus/` | Code S1 | Extract specified chromosome/position intervals from VCF or VCF.GZ files. | `FilterVCF_Multilocus.py` |
| `Code_S2_MetReg_plot/` | Code S2 | Generate regional association plots for seven metabolite GWAS datasets. | `Multiple_metabolites_Regional_Plots.R` |
| `Code_S3_Kernel_Color_ML/` | Code S3 | Preprocess metabolomics data and perform machine-learning analysis for sorghum kernel-color classification; includes ROC/AUC analysis. | `preprocess_train.py`, `roc_analysis.R`, `requirements.txt` |
| `Code_S4_Metabolome_Diversity/` | Code S4 | Calculate and examine CV, Shannon, Simpson, candidate MDI metrics, and feature-level correlations. | `scripts/01_MDI_diversity_analysis_with_CV.R`, `scripts/02_supplementary_CV_Shannon_Simpson_MDI_correlation.R` |

Each code folder contains its original README where provided. See those files for workflow-specific input descriptions and instructions.

## General requirements

- Python 3 for Code S1 and Code S3.
- R for Code S2 and Code S4.
- Additional R and Python packages are listed in the corresponding code folder README or `requirements.txt`.
- Input datasets are workflow-specific. Place the required input files in the working directory or update the input paths in the scripts before running them.

## Reproducibility and data availability

The repository contains analysis scripts and limited example/test files supplied with Code S3. It does not include all original study input data or all intermediate/final analysis outputs. Users must obtain the required study data separately where applicable.

Before public release, confirm that all included example/test data may be redistributed. Do not add unpublished, confidential, or restricted datasets without authorization.

## Important pre-publication checks

1. **Code S1:** The supplied Python script calls `os.path.exists()` but does not import `os`. It also needs review of the multi-region input-reading logic before relying on multiple output regions. These are issues in the supplied original script; they have not been silently changed in this consolidation.
2. **Code S2:** Confirm that the seven required GWAS CSV input files and their P-value column names match the script. Review the region coordinates and output behavior against the final analysis.
3. **Code S3:** The included metabolomics and label CSV files are named as test data. Confirm their redistribution status and verify that the preprocessing/model workflow uses the final manuscript inputs and settings.
4. **Code S4:** The supplied README explicitly cautions that the candidate MDI calculation should not be assumed to reproduce the original manuscript values until the preprocessing, CV definition, and MDI formula are verified. Use final, verified feature-level values for the supplementary correlation analysis.
5. Add a repository license only after confirming the authors' rights and selecting the intended license. The supplied Code S1 README mentions MIT, but no corresponding LICENSE file was included in the archive.

## Suggested citation

If this consolidated repository is used for the manuscript, cite the single repository URL and, once a stable release is created, its version or DOI if available.
