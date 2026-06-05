# End To End SageMaker Project

A complete end-to-end machine learning project using AWS SageMaker to train and deploy a Random Forest classifier for mobile price classification.

## Overview

This project trains a model to classify mobile phones into 4 price ranges (0-3) based on hardware specifications using a custom scikit-learn training script on AWS SageMaker.

## Project Structure

```
├── research.ipynb                      # Main notebook (data prep, training, deployment)
├── script.py                           # SageMaker training script
├── mob_price_classification_train.csv  # Raw dataset
├── train-V-1.csv                       # Training split (85%)
├── test-V-1.csv                        # Test split (15%)
└── requirements.txt                    # Python dependencies
```

## What's Covered

1. **S3 Buckets** — uploading training/test data using boto3
2. **IAM Roles** — configuring SageMaker execution roles
3. **Training** — running a custom sklearn Random Forest on a SageMaker managed instance
4. **Endpoints** — deploying the trained model and running predictions

## Dataset

Mobile price classification dataset with 2000 rows and 20 features including `battery_power`, `ram`, `clock_speed`, `px_height`, etc. Target column is `price_range` (0 = low, 3 = high).

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Register the kernel for Jupyter:

```bash
python -m ipykernel install --user --name=.venv --display-name "Python (.venv)"
```

## Model Results

| Metric | Value |
|--------|-------|
| Accuracy | 88.3% |
| Training data | 1700 rows |
| Test data | 300 rows |
| Algorithm | Random Forest (100 estimators) |
| SageMaker instance | ml.m5.large |

## AWS Services Used

- **Amazon S3** — storing training data and model artifacts
- **Amazon SageMaker** — managed training and endpoint deployment
- **AWS IAM** — role-based access for SageMaker
