# Datathon Project


This project was developed for the `Datathon` phase, the third and final track following the Designathon and Hackathon phases of the `Rootcode Tech-Triathlon`. This focuses on predicting appointment durations (Task 1) and staffing requirements (Task 2) using machine learning.

## Folder Structure

```
datathon/
├── .venv/                    # Python virtual environment
├── data/                     # Training and test datasets
│   ├── bookings_train.csv    # Appointment booking data
│   ├── staffing_train.csv    # Daily staffing data
│   ├── tasks.csv             # Task-to-section mapping
│   ├── task1_test_inputs.csv # Task 1 test data
│   └── task2_test_inputs.csv # Task 2 test data
├── models/                   # Saved model artifacts
│   ├── task1_lgb.pkl         # Task 1 LightGBM model
│   ├── task2_lgb.pkl         # Task 2 LightGBM model
│   ├── task1_bias_by_task.pkl # Per-task bias corrections
│   └── *.pkl                 # Other model artifacts
├── notebooks/                # Jupyter notebooks
│   └── AlgoRhythm_FinalNoteBook.ipynb           # Main analysis notebook
├── submissions/              # Generated predictions
│   ├── task1_predictions.csv # Task 1 predictions
│   └── task2_predictions.csv # Task 2 predictions
└── README.md                 # This file
```

## Getting Started

### 1. Activate Virtual Environment

```bash
cd datathon
source .venv/bin/activate
```

### 2. Install Dependencies (if needed)

```bash
pip install jupyter pandas numpy scikit-learn lightgbm matplotlib seaborn joblib
```

### 3. Run the Notebook

```bash
jupyter notebook notebooks/AlgoRhythm_FinalNoteBook.ipynb
```

## Main Files

- **notebooks/AlgoRhythm_FinalNoteBook.ipynb**: Complete analysis and model pipeline
- **data/**: Raw training and test data
- **models/**: Trained models and artifacts for inference
- **submissions/**: Submission files with diagrams

## Model Overview

- **Task 1**: Predicts appointment duration using time features, task info, and staffing levels
- **Task 2**: Predicts required employees using workload history and Task 1 predictions
- Both models use LightGBM with custom calibration and cross-task features

Run all cells in `notebooks/AlgoRhythm_FinalNoteBook.ipynb` to reproduce the complete pipeline from data loading to final predictions.


