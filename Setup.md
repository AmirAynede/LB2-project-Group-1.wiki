# Setup Instructions

## Prerequisites

Before setting up the signal peptide prediction project, ensure you have:

- **Python 3.8+** - Required for bioinformatics libraries
- **Git** - Version control system
- **Internet Connection** - For UniProtKB API access

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/AmirAynede/LB2-project-Group-1.git
cd LB2-project-Group-1
```

### 2. Create Virtual Environment

```bash
python -m venv signal_peptide_env
source signal_peptide_env/bin/activate  # On Windows: signal_peptide_env\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

**Required packages include:**
- `biopython` - For sequence analysis and UniProt API access
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computations
- `scikit-learn` - Machine learning algorithms
- `matplotlib` - Basic plotting
- `seaborn` - Statistical data visualization
- `requests` - HTTP library for API calls

### 4. Project Configuration

Create project directories:
```bash
mkdir -p data/{raw,processed,visualization}
mkdir -p results/{models,evaluation}
mkdir -p src/{data_collection,preprocessing,models,visualization}
```

## Data Collection Setup

### 1. UniProtKB API Configuration

The project uses UniProtKB REST API for data collection. No authentication required for public data access.

**Positive Dataset Query:**
```
(existence:1) AND (length:[40 TO *]) AND (reviewed:true) AND (fragment:false) AND (taxonomy_id:2759) AND (ft_signal_exp:*)
```

**Negative Dataset Query:**
```
(existence:1) AND (length:[40 TO *]) AND (reviewed:true) AND (fragment:false) AND (taxonomy_id:2759) NOT (ft_signal:*) AND ((cc_scl_term_exp:SL-0091) OR (cc_scl_term_exp:SL-0191) OR (cc_scl_term_exp:SL-0173) OR (cc_scl_term_exp:SL-0204) OR (cc_scl_term_exp:SL-0209) OR (cc_scl_term_exp:SL-0039))
```

### 2. Download Datasets

Run the data collection script:
```bash
python src/data_collection/download_uniprot_data.py
```

This will:
- Query UniProtKB with the specified criteria
- Download sequences in FASTA format
- Generate TSV files with metadata
- Apply filtering for signal peptide length (≥14 residues)

### 3. Expected Dataset Sizes

After filtering:
- **Positive dataset**: ~2,932 sequences
- **Negative dataset**: ~20,615 sequences

## Data Preparation

### 1. Filter Positive Dataset

Filter out sequences with signal peptides shorter than 14 residues:
```bash
python src/preprocessing/filter_signal_peptides.py --min-length 14
```

### 2. Dataset Randomization

Randomize sequences to avoid distribution bias:
```bash
python src/preprocessing/randomize_datasets.py
```

### 3. Cross-validation Split

Create 5-fold cross-validation sets (80% training, 20% testing):
```bash
python src/preprocessing/create_cv_splits.py --folds 5 --test-ratio 0.2
```

## Verification

### 1. Test Data Collection

Verify UniProtKB API access:
```bash
python -c "
import requests
response = requests.get('https://rest.uniprot.org/uniprotkb/P12345')
print('API Status:', response.status_code)
"
```

### 2. Validate Dataset Structure

Check processed datasets:
```bash
python src/preprocessing/validate_datasets.py
```

Expected output:
```
Positive dataset: 2,932 sequences
Negative dataset: 20,615 sequences
Signal peptide length range: 14-70 residues
Sequence length range: 40-4,000+ residues
```

### 3. Test Visualization

Generate sample plots:
```bash
python src/visualization/dataset_overview.py
```

## Environment Variables

Create `.env` file for configuration:
```bash
# API Configuration
UNIPROT_API_BASE=https://rest.uniprot.org
BATCH_SIZE=1000

# Data Paths
RAW_DATA_PATH=./data/raw
PROCESSED_DATA_PATH=./data/processed
RESULTS_PATH=./results

# Analysis Parameters
MIN_SIGNAL_LENGTH=14
MIN_SEQUENCE_LENGTH=40
CV_FOLDS=5
TEST_RATIO=0.2
```

## Troubleshooting

### Common Issues

**Issue**: UniProtKB API timeout or connection errors
**Solution**: 
- Check internet connection
- Implement retry logic with exponential backoff
- Use smaller batch sizes

**Issue**: Memory errors during data processing
**Solution**:
- Process datasets in chunks
- Use pandas `chunksize` parameter
- Increase system memory if possible

**Issue**: Sequence format errors
**Solution**:
- Validate FASTA format using BioPython
- Check for non-standard amino acid characters
- Remove or replace ambiguous residues

### Performance Optimization

- Use parallel processing for large datasets
- Implement caching for repeated API calls
- Consider using local UniProt database mirror for large-scale analysis

## Next Steps

After completing setup:
1. Review the [Analysis Workflow](Workflow.md)
2. Run initial data visualization: `python src/visualization/explore_data.py`
3. Start with the data collection phase of the workflow
