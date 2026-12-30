# Code S1. VCF Filtering for Multilocus Analysis

## Overview

This Python script filters genomic regions from large Variant Call Format (VCF) files based on specified chromosome and genomic position ranges. It supports both compressed (`.vcf.gz`) and uncompressed (`.vcf`) input files and allows extraction of single or multiple genomic regions.

## Features

- Extracts specific genomic regions based on chromosome and position.
- Supports single or multiple genomic regions.
- Handles compressed and uncompressed VCF files.
- Allows users to specify output file names.
- Supports optional overwriting of existing output files.

## Requirements

- Python 3.x
- Python standard-library `gzip` module (included with Python).

No additional external Python packages are required.

## Functionality

The `filter_large_vcf()` function extracts specified genomic regions and writes the corresponding variants to output VCF files.

### Parameters

- `VCFin`: Input VCF file path (`.vcf` or `.vcf.gz`).
- `VCFout`: Output VCF file path or a list of output paths.
- `Chr`: Chromosome name or list of chromosome names.
- `POS`: List of genomic position ranges, specified as `(start, end)` pairs.
- `override`: Whether existing output files can be overwritten (default: `False`).
  
### Important notes

- Chromosome names and genomic coordinates must match the reference genome used for the analysis.
- For multiple regions, chromosome names, position ranges, and output file names should be provided in corresponding order.
- Ensure that the specified genomic coordinates are valid for the input VCF file.

## Example usage

### Extract a single genomic region

```python
filter_large_vcf(
    VCFin="Ori.vcf.gz",
    VCFout="filtered.vcf.gz",
    Chr="scaffold_8",
    POS=[(19802, 24501)],
    override=True
)
```

### Extract multiple genomic regions

```python
filter_large_vcf(
    VCFin="Ori.vcf.gz",
    VCFout=["filtered1.vcf.gz", "filtered2.vcf.gz", "filtered3.vcf.gz"],
    Chr=["scaffold_8", "scaffold_8", "scaffold_7"],
    POS=[(19802, 24501), (27341, 28949), (38469, 40344)],
    override=True
)
```

## Output

The script generates one or more filtered VCF files containing variants from the specified chromosome and position ranges.

## Installation and execution

Download `FilterVCF_Multilocus.py` and ensure Python 3.x is available.

Check the Python installation:

```bash
python --version
```

Run the script using the execution instructions provided in the Python file.

## Citation

If you use this script in your research, please cite the associated sorghum grain metabolome-genome study and acknowledge the source repository.




