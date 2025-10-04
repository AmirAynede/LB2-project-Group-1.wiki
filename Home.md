# Welcome to the LB2 Project Wiki

## Prediction of the Secretory Signal Peptide

**Laboratory of Bioinformatics 2 2025/2026 - Alma Mater Studiorum Università di Bologna**

### Abstract

Signal peptides are typically short peptides located in the N-terminal of proteins that carry information for protein secretion and are cleaved upon localization. In-silico prediction of signal peptides is crucial for functional annotation and localization.

### Project Overview

This project focuses on developing computational methods to predict secretory signal peptides in eukaryotic proteins using machine learning approaches. The work involves:

- **Data Collection**: Retrieving relevant datasets from UniProtKB
- **Data Preparation**: Preprocessing datasets for cross-validation and benchmarking
- **Model Development**: Building and training prediction models
- **Validation**: Cross-validation and performance evaluation

### Quick Navigation

- **[Setup Instructions](Setup.md)** - Environment setup and data preparation
- **[Analysis Workflow](Workflow.md)** - Step-by-step analysis procedures

### Dataset Summary

| Dataset  | No. entries |
|----------|-------------|
| Positive | 2,932       |
| Negative | 20,615      |

*Data collected on 22/09/2025 from UniProtKB*

### Key Features

- **Positive Dataset**: Eukaryotic proteins with experimentally verified signal peptides (≥14 residues)
- **Negative Dataset**: Proteins experimentally verified to lack signal peptides
- **Quality Control**: Only reviewed, non-fragment sequences ≥40 residues
- **Cross-validation**: 5-fold cross-validation with 80/20 train-test split

### Project Structure

```
LB2-project/
├── data/
│   ├── raw/           # Original UniProtKB datasets
│   ├── processed/     # Filtered and prepared datasets
│   └── visualization/ # Data analysis plots
├── src/
│   ├── data_collection/   # UniProtKB API scripts
│   ├── preprocessing/     # Data filtering and preparation
│   ├── models/           # ML model implementations
│   └── visualization/    # Plotting and analysis scripts
├── results/          # Model outputs and evaluations
└── notebooks/        # Jupyter notebooks for analysis
```

### Getting Started

1. Follow the [Setup Instructions](Setup.md) to configure your environment
2. Review the [Analysis Workflow](Workflow.md) for detailed procedures
3. Explore the data visualization results in the `data/visualization/` directory
