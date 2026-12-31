# Enzyme Feature Matrix, PCA & AlphaFold Structure Parsing

## Overview
This project analyzes 150 enzyme protein sequences from `enzymes.fasta`. It extracts 25 sequence-derived physicochemical and amino-acid composition features using Biopython, evaluates feature collinearity with Pearson correlation, performs standardized 2D PCA with scikit-learn, and parses an AlphaFold predicted structure using `Bio.PDB` to inspect Cα coordinates and pLDDT confidence.

## Files
- `enzymes.fasta` — input protein FASTA (150 reviewed enzyme sequences)
- `enzyme_feature_pca_alphafold.ipynb` — complete Jupyter notebook
- `results_enzyme_family/pca_enzyme_features.png` — 2D PCA projection of enzyme feature matrix
- `results_enzyme_family/alphafold_plddt.png` — AlphaFold pLDDT confidence profile (P99999)
- `results_enzyme_family/AF_P99999.pdb` — AlphaFold predicted structure

## Method
1. Parsed FASTA records with `Bio.SeqIO`.
2. Computed molecular weight, theoretical pI, instability index, GRAVY, aromaticity, and 20 amino acid percentage frequencies (`ProteinAnalysis`).
3. Calculated pairwise Pearson correlation coefficients across all 25 features.
4. Standardized features (`StandardScaler`) and projected into 2D with `PCA`.
5. Parsed AlphaFold PDB via `Bio.PDB` (`PDBParser`) to extract per-residue Cα coordinates and B-factor (pLDDT).

## Requirements
```bash
pip install biopython pandas numpy matplotlib scikit-learn
