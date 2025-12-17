# PROPHECG-LVEF
**Deep Ensemble AI-ECG for LVEF Prediction with Uncertainty Quantification**

This repository contains the code for predicting Left Ventricular Ejection Fraction (LVEF) from 12-lead ECG using a deep ensemble model with uncertainty quantification.

## Overview

ECG-derived Ejection Fraction (ECG-EF) provides accurate, continuous LVEF estimation from standard 12-lead ECG data. The model incorporates uncertainty quantification to identify unreliable predictions and enhance clinical decision-making.

## ECG Data Processing

- **Sampling rate**: 500Hz
- **Duration**: 10 seconds
- **Input shape**: (5000, 8)
- **Leads used**: 8 leads (I, II, V1-V6)
  - Other 4 leads (III, aVR, aVL, aVF) are computed from these 8 leads

## Model Architecture

1D CNN with Residual blocks, based on:

> Lima, E.M., Ribeiro, A.H., Paixão, G.M.M. et al. Deep neural network-estimated electrocardiographic age as a mortality predictor. *Nat Commun* 12, 5117 (2021). https://doi.org/10.1038/s41467-021-25351-7

The model uses a **deep ensemble** of 5 networks with Gaussian negative log-likelihood loss for uncertainty estimation.

## Repository Structure
```
├── train.py          # Training script
├── evaluate.py       # Evaluation script
├── resnet.py         # Model architecture definition
├── CustomDataset.py  # Dataset class for DataLoader
├── script.yaml       # Training/validation parameters
└── model.pth         # Pre-trained model weights
```


## Contact
- Jung Heui Kim, M.S. - bigdaheta@yuhs.ac
- Seng Chan You, MD, PhD - chandryou@yuhs.ac
