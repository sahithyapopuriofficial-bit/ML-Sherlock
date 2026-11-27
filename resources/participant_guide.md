# 🔍 ML SHERLOCK – THE ANOMALY HUNT

### A Hands-on Machine Learning Competition | Participant Guide

<p align="center">
  <strong>Organised by Tech Society – ML Community</strong><br>
  Saveetha Engineering College
</p>

---

## 📌 About the Competition

Welcome to **ML SHERLOCK – The Anomaly Hunt**, a practical machine learning competition where participants investigate transaction data, uncover suspicious patterns and identify potentially fraudulent transactions.

This competition challenges participants to apply their knowledge of data exploration, data cleaning, preprocessing, feature engineering, machine learning algorithms and model evaluation to solve a real-world-inspired financial fraud detection problem.

Participants will work with an imbalanced credit card transaction dataset and develop anomaly detection models to distinguish legitimate transactions from fraudulent ones.

The objective is not simply to build a model, but to understand the data, identify meaningful patterns and make accurate predictions under a time constraint.

> **Investigate the Data. Detect the Anomalies. Identify the Fraud.**

---

## 🎯 Competition Objectives

By participating in this competition, you will:

- Understand and analyse a real-world-inspired financial dataset.
- Perform data cleaning and preprocessing.
- Identify unusual transaction patterns.
- Apply anomaly detection algorithms.
- Experiment with feature scaling and model parameters.
- Evaluate models using Precision, Recall and F1-score.
- Optimise model performance using validation data.
- Generate predictions for previously unseen transactions.

---

## 🕵️ Problem Statement

Financial institutions process thousands of transactions every day. While most transactions are legitimate, a small percentage may involve fraudulent activities.

Detecting fraudulent transactions is challenging because fraudulent records are extremely rare compared to legitimate transactions. Traditional classification approaches may fail to identify these rare cases, even when they achieve high overall accuracy.

Your mission is to develop an effective **Anomaly Detection Model** that identifies suspicious transactions from the provided credit card transaction dataset.

You will receive:

1. A training dataset containing only legitimate transactions.
2. A validation dataset containing both legitimate and fraudulent transactions with labels.
3. A test dataset containing unseen transactions without labels.

Your task is to learn normal transaction behaviour from the training dataset, evaluate your approach using the validation dataset and generate predictions for the unseen test dataset.

---

## 📂 Dataset Information

**Dataset:** Credit Card Fraud Detection Dataset

The dataset contains anonymised credit card transaction information.

### Dataset Features

| Feature | Description |
|---|---|
| `Time` | Time elapsed between the first transaction and the given transaction |
| `Amount` | Transaction amount |
| `V1` – `V28` | Numerical features obtained through Principal Component Analysis (PCA) |
| `Class` | Transaction label: 0 for legitimate and 1 for fraudulent |

### Class Labels

| Class | Meaning |
|---|---|
| `0` | Legitimate Transaction |
| `1` | Fraudulent Transaction / Anomaly |

### Dataset Characteristics

- Highly imbalanced dataset.
- Fraudulent transactions form a very small percentage of the records.
- Most numerical features are already anonymised and transformed.
- The dataset is suitable for experimenting with anomaly detection techniques.

---

## 📥 Dataset Download

Download the participant datasets using the link below.

### [⬇️ Download Competition Dataset](INSERT_GOOGLE_DRIVE_PARTICIPANT_LINK_HERE)

The participant package contains the following files:

| File Name | Description |
|---|---|
| `train.csv` | Training data containing only legitimate transactions |
| `validation.csv` | Validation data containing both legitimate and fraudulent transactions |
| `test.csv` | Unlabelled transactions for final prediction |
| `sample_submission.csv` | Sample format for submitting predictions |

### Dataset Split Details

| Dataset | Number of Records | Labels Available |
|---|---:|---|
| Training | 198,276 | No |
| Validation | 28,373 | Yes |
| Testing | 56,746 | No |

### Important Dataset Instructions

**Training Dataset**
- Contains only legitimate transactions.
- Does not include the `Class` column.
- Must be used to learn normal transaction patterns.

**Validation Dataset**
- Contains legitimate and fraudulent transactions.
- Includes the `Class` column.
- Must be used for model evaluation and threshold selection.

**Testing Dataset**
- Contains unseen transactions.
- Does not include the `Class` column.
- Must be used to generate final predictions.

> ⚠️ **Important:** The `record_id` column is provided only to identify transactions and match predictions with the corresponding test records. Do not use it as a machine learning feature.

---

## ⚙️ Technical Requirements

Participants can use the following tools and technologies:

| Category | Recommended Tools |
|---|---|
| Programming Language | Python 3 |
| Development Environment | Google Colab / Jupyter Notebook / VS Code |
| Data Manipulation | Pandas, NumPy |
| Data Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Evaluation | Scikit-learn Metrics |

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Import Libraries

```python
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import IsolationForest

from sklearn.metrics import (
    accuracy_score,
    precision_score,
    recall_score,
    f1_score,
    confusion_matrix,
    classification_report
)
```

---

## 🚀 Competition Workflow

Participants are expected to complete the following stages.

### Stage 1: Data Exploration

Understand the structure and characteristics of the dataset.

Suggested activities:

- Load the CSV files using Pandas.
- Inspect the dataset dimensions.
- Examine column names and data types.
- Identify missing values.
- Analyse numerical feature distributions.
- Explore the validation labels.
- Understand the imbalance between legitimate and fraudulent transactions.

### Stage 2: Data Cleaning and Preprocessing

Prepare the data for machine learning.

Suggested activities:

- Handle missing values, if any.
- Identify unusual feature distributions.
- Examine potential outliers.
- Apply feature scaling where necessary.
- Perform feature selection if appropriate.
- Exclude identifier columns from model training.

### Stage 3: Model Development

Develop an anomaly detection model using the training dataset.

You may experiment with the following algorithms:

| Algorithm | Description |
|---|---|
| Isolation Forest | Detects anomalies by isolating unusual observations |
| Local Outlier Factor (LOF) | Identifies observations with unusual local density |
| One-Class SVM | Learns the boundary of normal observations |
| DBSCAN | Identifies dense clusters and noise points |
| Statistical Methods | Uses statistical properties to identify unusual observations |

Participants are free to experiment with suitable anomaly detection approaches.

### Stage 4: Model Evaluation

Evaluate your model using the labelled validation dataset.

Focus on:

- Precision
- Recall
- F1-score
- Accuracy
- Confusion Matrix

Experiment with different anomaly score thresholds to improve your validation performance.

### Stage 5: Final Prediction

Once you have selected your model and threshold:

1. Apply your final model to `test.csv`.
2. Generate predictions for every test record.
3. Ensure predictions contain only binary values (`0` or `1`).
4. Preserve the original `record_id` values.
5. Export the predictions as `submission.csv`.
6. Verify the file before submitting.

---

## 📊 Evaluation Metrics

The primary evaluation metric for this competition is **F1-score**.

Since the dataset is highly imbalanced, accuracy alone is not sufficient to determine model performance.

### 1. Precision

Measures how many transactions predicted as fraudulent are actually fraudulent.

\[
Precision = \frac{TP}{TP+FP}
\]

### 2. Recall

Measures how many actual fraudulent transactions are correctly identified.

\[
Recall = \frac{TP}{TP+FN}
\]

### 3. F1-score

The harmonic mean of Precision and Recall.

\[
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
\]

### 4. Accuracy

Measures the proportion of correctly classified transactions.

\[
Accuracy = \frac{TP+TN}{TP+TN+FP+FN}
\]

### Evaluation Priority

| Metric | Priority |
|---|---|
| F1-score | Primary |
| Recall | Secondary |
| Precision | Secondary |
| Accuracy | Additional |

**Where:**

- TP = True Positives
- TN = True Negatives
- FP = False Positives
- FN = False Negatives

The organisers will evaluate all valid submissions using the same hidden test labels and evaluation procedure.

---

## 📜 Competition Rules and Guidelines

To ensure fairness and maintain the integrity of the competition, all participants must follow these rules.

### Permitted Activities

- Using Python and standard machine learning libraries.
- Performing data cleaning and preprocessing.
- Applying feature engineering techniques.
- Experimenting with multiple anomaly detection algorithms.
- Tuning model parameters.
- Using validation labels for model evaluation and threshold selection.
- Referring to official documentation for understanding libraries and algorithms.

### Restricted Activities

- Accessing or attempting to obtain hidden test labels.
- Using organiser-only files.
- Training supervised classifiers using validation labels.
- Using `record_id` as a predictive feature.
- Sharing model predictions or results between competing teams.
- Using external data containing the hidden test labels.
- Manipulating test records to gain an unfair advantage.

> **Fairness Rule:** The training dataset is intentionally normal-only. Participants must learn normal transaction behaviour using this dataset. Validation labels are provided only for evaluation and threshold selection, not for supervised model training.

---

## 📤 Submission Guidelines

Each team must submit the following deliverables.

### 1. Prediction File

**Required file name:** `submission.csv`

The submission file must contain exactly two columns:

| record_id | Class |
|---|---|
| 12345 | 0 |
| 12346 | 1 |
| 12347 | 0 |

Requirements:

- Include every record from `test.csv`.
- Preserve the corresponding `record_id` values.
- Use only `0` and `1` as predictions.
- Do not include missing predictions.
- Do not change the column names.
- Do not include additional columns.

### 2. Executable Notebook / Python Script

Submit your `.ipynb` notebook or Python script containing:

- Data loading
- Data exploration
- Preprocessing
- Model development
- Model evaluation
- Threshold selection
- Final prediction generation

### 3. Methodology Report

Provide a brief explanation of:

- Preprocessing techniques used.
- Algorithm selected.
- Reason for selecting the algorithm.
- Important model parameters.
- Validation results.
- Threshold selection approach.

### Submission Portal

**[Submit Your Work Here](INSERT_SUBMISSION_FORM_LINK_HERE)**

**Submission Deadline:** As announced by the organisers.

Late submissions may not be considered.

---

## 💡 Technical Tips and Recommendations

1. Always inspect the dataset before applying machine learning algorithms.
2. Do not rely only on accuracy because of the highly imbalanced dataset.
3. Experiment with different anomaly detection algorithms.
4. Apply feature scaling where appropriate, especially for distance-based algorithms.
5. Isolation Forest is a useful starting point for this problem.
6. Experiment with different contamination settings and anomaly score thresholds.
7. Use validation data to understand the trade-off between precision and recall.
8. Avoid unnecessarily complex models that consume excessive computation time.
9. Check your final CSV for missing values, duplicate IDs and invalid predictions.
10. Save your notebook and results regularly.

### Algorithm-Specific Tips

**Isolation Forest**
- A useful baseline for anomaly detection.
- Experiment with `n_estimators`, `max_samples` and `contamination`.
- Remember that its default prediction threshold may not give the best F1-score.

**Local Outlier Factor**
- Use `novelty=True` when you need to predict unseen test records.
- Its default training prediction workflow is not the same as predicting new observations.

**One-Class SVM**
- Can be computationally expensive on large datasets.
- Consider its training time and available computational resources.

---

## ⏱️ Competition Timeline

The competition will be conducted over four hours.

| Activity | Duration |
|---|---:|
| Welcome, briefing and problem explanation | 20 Minutes |
| Dataset exploration and preprocessing | 45 Minutes |
| Model development and experimentation | 90 Minutes |
| Model optimisation and validation | 35 Minutes |
| Final predictions and submission | 20 Minutes |
| Evaluation and closing | 30 Minutes |
| **Total** | **4 Hours** |

Participants must complete their work within the announced competition timeline.

---

## ❓ Frequently Asked Questions (FAQ)

**Q1. Can we use any machine learning algorithm?**

Yes. You may use suitable anomaly detection algorithms, provided you follow the competition rules.

**Q2. Can we use validation data for training?**

Validation data may be used to evaluate your model and select an anomaly threshold. You must not train supervised classifiers using its labels.

**Q3. Does the training dataset contain fraudulent transactions?**

No. The training dataset contains only legitimate transactions and does not include the `Class` column.

**Q4. Can we use `record_id` for model training?**

No. It is only an identifier used to match predictions with test records.

**Q5. Can we use Google Colab?**

Yes. Google Colab, Jupyter Notebook and local Python environments are permitted.

**Q6. What if our model predicts every transaction as legitimate?**

Such a model may achieve high accuracy but will fail to identify fraudulent transactions. Your goal is to balance precision and recall to achieve a strong F1-score.

**Q7. Can we submit multiple prediction files?**

Unless otherwise announced by the organisers, submit one final prediction file per team.

**Q8. What happens if our submission contains missing or invalid predictions?**

Invalid file formats, missing records or non-binary predictions may result in rejection of the submission.

---

## ✅ Final Submission Checklist

Before submitting your work, make sure you have completed all the following:

- [ ] Downloaded all participant datasets.
- [ ] Explored and understood the data.
- [ ] Completed data cleaning and preprocessing.
- [ ] Developed an anomaly detection model.
- [ ] Evaluated the model using validation data.
- [ ] Selected a suitable anomaly threshold.
- [ ] Generated predictions for the complete test dataset.
- [ ] Created `submission.csv` in the required format.
- [ ] Prepared the executable notebook or Python script.
- [ ] Prepared the methodology report.
- [ ] Verified all submission files.
- [ ] Submitted before the deadline.

---

## 🏆 The Final Challenge

Anomaly detection is not just about building a machine learning model. It is about understanding what normal behaviour looks like and identifying observations that do not fit the pattern.

Think critically. Experiment wisely. Analyse your results. Make every prediction count.

> **The Data Holds the Clues. Your Model Must Uncover the Truth.**

---

### 🔍 ML SHERLOCK – THE ANOMALY HUNT

**Tech Society – ML Community**  
**Saveetha Engineering College**

*Good Luck, Investigators!*