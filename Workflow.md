# Analysis Workflow

## Overview

This document outlines the complete workflow for signal peptide prediction analysis, following the methodology described in the project README. The workflow consists of three main phases: Data Collection, Data Preparation, and Data Visualization.

## Phase 1: Data Collection

### Objective
Retrieve relevant datasets from UniProtKB using specific selection criteria to create positive and negative datasets for signal peptide prediction.

### 1.1 Positive Dataset Collection

**Selection Criteria:**
- No fragments: `fragment:false`
- Eukaryotic proteins only: `taxonomy_id:2759`
- Sequence length ≥40 residues: `length:[40 TO *]`
- Reviewed proteins only: `reviewed:true`
- Experimental protein evidence: `existence:1`
- Experimental signal peptide evidence: `ft_signal_exp:*`

**UniProtKB Query:**
```
(existence:1) AND (length:[40 TO *]) AND (reviewed:true) AND (fragment:false) AND (taxonomy_id:2759) AND (ft_signal_exp:*)
```

**Expected Results:** ~2,949 sequences (as of 22/09/2025)

```bash
# Execute positive dataset collection
python src/data_collection/collect_positive_dataset.py \
    --query "(existence:1) AND (length:[40 TO *]) AND (reviewed:true) AND (fragment:false) AND (taxonomy_id:2759) AND (ft_signal_exp:*)" \
    --output data/raw/positive_raw.fasta \
    --format fasta \
    --batch-size 1000
```

### 1.2 Negative Dataset Collection

**Selection Criteria:**
- No fragments: `fragment:false`
- Reviewed proteins only: `reviewed:true`
- Experimental protein evidence: `existence:1`
- Eukaryotic proteins only: `taxonomy_id:2759`
- Sequence length ≥40 residues: `length:[40 TO *]`
- NO signal peptides: `NOT (ft_signal:*)`
- Specific subcellular localizations: cytosol, nucleus, mitochondrion, plastid, peroxisome, cell membrane

**UniProtKB Query:**
```
(existence:1) AND (length:[40 TO *]) AND (reviewed:true) AND (fragment:false) AND (taxonomy_id:2759) NOT (ft_signal:*) AND ((cc_scl_term_exp:SL-0091) OR (cc_scl_term_exp:SL-0191) OR (cc_scl_term_exp:SL-0173) OR (cc_scl_term_exp:SL-0204) OR (cc_scl_term_exp:SL-0209) OR (cc_scl_term_exp:SL-0039))
```

**Expected Results:** ~20,615 sequences (as of 22/09/2025)

```bash
# Execute negative dataset collection
python src/data_collection/collect_negative_dataset.py \
    --query "..." \
    --output data/raw/negative_raw.fasta \
    --format fasta \
    --batch-size 1000
```

### 1.3 API Integration and Batch Processing

**Generate TSV and FASTA files:**
```bash
# Convert to TSV format for metadata analysis
python src/data_collection/uniprot_to_tsv.py \
    --input data/raw/positive_raw.fasta \
    --output data/raw/positive_metadata.tsv

python src/data_collection/uniprot_to_tsv.py \
    --input data/raw/negative_raw.fasta \
    --output data/raw/negative_metadata.tsv
```

## Phase 2: Data Preparation

### Objective
Preprocess datasets for cross-validation and benchmarking through filtering, randomization, and train-test splitting.

### 2.1 Filter Positive Dataset

Remove sequences with signal peptides shorter than 14 residues:

```python
# Filter signal peptides by length
python src/preprocessing/filter_signal_peptides.py \
    --input data/raw/positive_raw.fasta \
    --output data/processed/positive_filtered.fasta \
    --min-sp-length 14 \
    --metadata data/raw/positive_metadata.tsv
```

**Expected Result:** ~2,932 sequences (filtered from 2,949)

### 2.2 Dataset Randomization

Randomize both datasets to prevent distribution bias:

```bash
# Randomize positive dataset
python src/preprocessing/randomize_sequences.py \
    --input data/processed/positive_filtered.fasta \
    --output data/processed/positive_randomized.fasta \
    --seed 42

# Randomize negative dataset  
python src/preprocessing/randomize_sequences.py \
    --input data/raw/negative_raw.fasta \
    --output data/processed/negative_randomized.fasta \
    --seed 42
```

### 2.3 Cross-Validation Split

Create 5-fold cross-validation sets with 80% training and 20% benchmarking:

```bash
# Create cross-validation splits
python src/preprocessing/create_cv_splits.py \
    --positive data/processed/positive_randomized.fasta \
    --negative data/processed/negative_randomized.fasta \
    --output-dir data/processed/cv_splits \
    --folds 5 \
    --train-ratio 0.8 \
    --seed 42
```

**Output Structure:**
```
data/processed/cv_splits/
├── fold_1/
│   ├── train_combined.fasta
│   └── test_combined.fasta
├── fold_2/
│   ├── train_combined.fasta
│   └── test_combined.fasta
├── ...
└── benchmark/
    ├── positive_benchmark.fasta
    └── negative_benchmark.fasta
```

### 2.4 Dataset Merging

Merge positive and negative training sets for each fold:

```python
# Automatic merging during CV split creation
# Each training set contains both positive and negative samples
# Maintains class balance for effective model training
```

## Phase 3: Data Visualization

### Objective
Perform preliminary evaluation and visualization of data distribution using Seaborn and Matplotlib.

### 3.1 Dataset Overview Analysis

```bash
# Generate comprehensive dataset statistics
python src/visualization/dataset_overview.py \
    --positive data/processed/positive_randomized.fasta \
    --negative data/processed/negative_randomized.fasta \
    --output data/visualization/
```

**Generated Plots:**
- Sequence length distribution
- Signal peptide length distribution
- Amino acid composition analysis
- Class distribution overview

### 3.2 Signal Peptide Analysis

```python
# Analyze signal peptide characteristics
python src/visualization/signal_peptide_analysis.py \
    --input data/processed/positive_randomized.fasta \
    --output data/visualization/signal_peptides/
```

**Analysis includes:**
- Signal peptide length histogram
- N-terminal amino acid composition
- Cleavage site patterns
- Hydrophobicity profiles

### 3.3 Cross-Validation Visualization

```bash
# Visualize CV split distributions
python src/visualization/cv_analysis.py \
    --cv-dir data/processed/cv_splits \
    --output data/visualization/cross_validation/
```

### 3.4 Quality Control Plots

```python
# Generate QC visualizations
import matplotlib.pyplot as plt
import seaborn as sns
from src.visualization.qc_plots import generate_qc_report

# Run quality control analysis
generate_qc_report(
    positive_file="data/processed/positive_randomized.fasta",
    negative_file="data/processed/negative_randomized.fasta",
    output_dir="data/visualization/qc/"
)
```

## Data Quality Validation

### Validation Checkpoints

1. **Dataset Integrity Check:**
```bash
python src/validation/check_dataset_integrity.py \
    --positive data/processed/positive_randomized.fasta \
    --negative data/processed/negative_randomized.fasta
```

2. **Sequence Validation:**
```bash
python src/validation/validate_sequences.py \
    --input data/processed/ \
    --check-duplicates \
    --check-format \
    --check-length
```

3. **Cross-Validation Validation:**
```bash
python src/validation/validate_cv_splits.py \
    --cv-dir data/processed/cv_splits \
    --expected-folds 5
```

## Final Dataset Summary

| Dataset Type | Original | After Filtering | Final Count |
|-------------|----------|----------------|-------------|
| Positive    | 2,949    | 2,932          | 2,932       |
| Negative    | 20,615   | 20,615         | 20,615      |

**Training/Test Distribution per Fold:**
- Training: ~18,798 sequences (80%)
- Testing: ~4,749 sequences (20%)

## Next Steps

After completing the workflow:

1. **Model Development:** Proceed to implement machine learning models
2. **Feature Engineering:** Extract relevant features from sequences
3. **Model Training:** Train classifiers using cross-validation sets
4. **Performance Evaluation:** Assess model performance on benchmark sets
5. **Results Documentation:** Document findings and model performance

## Quality Assurance

### Reproducibility Checklist
- [ ] All random seeds are set consistently
- [ ] Dataset versions are documented
- [ ] API query timestamps are recorded
- [ ] Processing parameters are logged
- [ ] Visualization outputs are version-controlled

### Documentation Requirements
- Document all filtering decisions and rationale
- Record dataset statistics at each processing step
- Maintain provenance information for all sequences
- Log any manual interventions or data corrections
