# Code S3. Machine Learning Analysis of Sorghum Kernel Color

## Overview

This code provides a machine-learning workflow to identify polyphenolic metabolites associated with sorghum kernel color using Random Forest and XGBoost approaches.

The workflow includes data preprocessing, model training, feature evaluation, and ROC-based model performance assessment.

## Repository contents

- `preprocess_train.py` – Python script for data preprocessing and machine-learning model training.
- `roc_analysis.R` – R script for ROC analysis and visualization.
- `requirements.txt` – Required Python packages.
- `metabolomics_TEST.csv` – Example metabolomics dataset for testing the workflow.
- `kernel_color_labels_TEST.csv` – Corresponding example kernel color labels.

## Requirements

- Python 3.x
- R (for ROC analysis)
- Python packages listed in `requirements.txt`
- R packages required by `roc_analysis.R`

Install the Python dependencies using:

```bash
pip install -r requirements.txt
```

## Analysis workflow

### 1. Data preprocessing and machine-learning analysis

The Python script performs data preprocessing and machine-learning analysis using the metabolomics data and corresponding kernel color labels.

The two TEST CSV files are provided as example inputs to demonstrate the workflow.

Run the Python script from the `Code_S3_Kernel_Color_ML` directory:

```bash
python preprocess_train.py
```

### 2. ROC analysis

The R script performs ROC analysis to evaluate and visualize model classification performance.

Run the R script in R:

```r
source("roc_analysis.R")
```

## Input data

For analysis with the complete dataset, provide the corresponding metabolomics feature matrix and kernel color labels in the format expected by the preprocessing script. Update the input file paths in the script if necessary.

## Output

The analysis generates machine-learning results and ROC analysis outputs. Output locations and filenames are determined by the respective scripts.

## Citation

If you use these scripts in your research, please cite the associated sorghum grain metabolome-genome study and acknowledge the source repository.


