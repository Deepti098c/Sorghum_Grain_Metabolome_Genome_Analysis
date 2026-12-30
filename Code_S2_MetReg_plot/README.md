# Code S2. Regional Association Plots for Multiple Metabolites

## Overview

This R script generates a combined regional association plot for seven metabolite datasets. It visualizes SNP–metabolite associations across a specified genomic region on chromosome 1 using the corresponding association P-values.

Different colors represent individual metabolites, while point shapes indicate categories of association significance.

## Requirements

R and the following packages are required:

- `ggplot2`
- `dplyr`

Install the required packages using:

```r
install.packages(c("ggplot2", "dplyr"))
```

## Input files

The script requires the following seven CSV files:

- `Kaempferol.csv`
- `Methoxycoumarin.csv`
- `Genistein.csv`
- `Hydroxycinnamicacid.csv`
- `Isorhamnetin-3-O-glucoside.csv`
- `Isorhamnetin-3-O-rutinoside.csv`
- `Quercetin-Glucoside.csv`

Each file should contain SNP association results, including a `P_Value` column. The script standardizes the P-value column names before combining the datasets.

Place all input CSV files in the working directory or update their paths in the script.

## Analysis and plotting

The script combines the seven metabolite association datasets and filters SNPs within the specified chromosome 1 region (24,432,343–24,452,343 bp).

The regional association plot displays:

- **X-axis:** SNP genomic positions (bp) on chromosome 1.
- **Y-axis:** Association significance, expressed as −log10(P-value).
- **Color:** Individual metabolites.
- **Point shape:** Categories of association significance (−log10(P-value)): 0–2, 2–4, 4–6, 6–8, and greater than 8.

## Usage

Ensure that all seven input CSV files are available in the working directory.

Run the script in R:

```r
source("Multiple_metabolites_Regional_Plots.R")
```

## Output

The script generates the regional association plot in two formats:

- `Regional_Association_Plot_All_Metabolites.tiff`
- `Regional_Association_Plot_All_Metabolites.svg`

Both files are saved in the current working directory.

## Citation

If you use this script in your research, please cite the associated sorghum grain metabolome-genome study and acknowledge the source repository.
