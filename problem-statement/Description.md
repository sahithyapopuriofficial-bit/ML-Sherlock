# 🔍 ML SHERLOCK – THE ANOMALY HUNT
## Official Problem Statement

### 🕵️ Mission: Uncover the Hidden Fraud

**Domain:** Financial Technology | Machine Learning | Anomaly Detection

---

## 1. Background

Financial institutions process millions of credit card transactions every day. While the majority of these transactions are legitimate, a small percentage may involve fraudulent activities.

Detecting fraudulent transactions is a major challenge because:

- Fraudulent transactions represent only a tiny fraction of all transactions.
- Fraud patterns are often complex and difficult to identify.
- Legitimate transactions significantly outnumber fraudulent ones.
- Traditional classification approaches may fail to identify rare fraudulent activities.

An effective fraud detection system must learn normal transaction behaviour and identify transactions that significantly deviate from established patterns.

---

## 2. Problem Description

Your task is to develop a **Machine Learning-based Anomaly Detection Model** capable of identifying potentially fraudulent credit card transactions.

You will be provided with a credit card transaction dataset divided into three parts:

| Dataset | Description |
|---|---|
| `train.csv` | Contains only legitimate transactions |
| `validation.csv` | Contains legitimate and fraudulent transactions with known labels |
| `test.csv` | Contains unseen transactions without labels |

The training dataset intentionally contains only legitimate transactions. Your model must learn the characteristics of normal transactions and identify unusual patterns that may indicate fraud.

You must evaluate your approach using the validation dataset, optimise its anomaly detection threshold and generate final predictions for the unseen test dataset.

---

## 3. Your Mission

As an investigator, your objective is to:

1. Explore and understand the provided transaction dataset.
2. Identify relevant patterns and unusual observations.
3. Perform appropriate data cleaning and preprocessing.
4. Develop an anomaly detection model using the training dataset.
5. Experiment with suitable algorithms and model parameters.
6. Evaluate model performance using the validation dataset.
7. Optimise the decision threshold to improve F1-score.
8. Predict fraudulent transactions in the unseen test dataset.

---

## 4. Technical Challenge

Participants are encouraged to experiment with different anomaly detection approaches.

Possible algorithms include:

| Algorithm | Approach |
|---|---|
| Isolation Forest | Isolates unusual observations using random partitioning |
| Local Outlier Factor (LOF) | Detects observations with unusual local density |
| One-Class SVM | Learns the boundary of normal observations |
| DBSCAN | Identifies dense clusters and treats noise as outliers |
| Statistical Anomaly Detection | Identifies observations using statistical deviations |

Participants are not restricted to these algorithms and may explore other suitable anomaly detection techniques within the competition rules.

---

## 5. Dataset Understanding

The dataset contains the following features:

| Feature | Description |
|---|---|
| `Time` | Time elapsed between the first transaction and the given transaction |
| `Amount` | Transaction amount |
| `V1` – `V28` | Anonymised numerical features obtained through PCA |
| `Class` | Transaction label |

### Target Labels

| Value | Meaning |
|---|---|
| `0` | Legitimate Transaction |
| `1` | Fraudulent Transaction / Anomaly |

**Important:** The `Class` column is available only in the validation dataset. It is not provided in the training or test datasets.

The `record_id` column is provided only for record identification and must not be used as a predictive feature.

---

## 6. Evaluation Objective

The primary objective is to identify fraudulent transactions while maintaining a reasonable balance between false positives and false negatives.

Your model will be evaluated using:

- **F1-score – Primary Metric**
- Precision
- Recall
- Accuracy

The F1-score will determine the final competition ranking.

Since the dataset is highly imbalanced, achieving high accuracy alone will not be sufficient.

---

## 7. Expected Deliverables

Each team must submit:

### 1. Prediction File

`submission.csv`

Must contain:

- `record_id`
- `Class`

The `Class` column must contain binary predictions:

- `0` – Legitimate Transaction
- `1` – Fraudulent Transaction

### 2. Executable Notebook / Python Script

Must demonstrate:

- Data exploration
- Preprocessing
- Model development
- Model evaluation
- Threshold selection
- Final predictions

### 3. Methodology Report

A brief explanation of:

- Data preparation techniques.
- Algorithm selected.
- Model parameters.
- Validation performance.
- Threshold selection strategy.

---

## 8. Challenge Constraints

- Training must be based on the provided normal-only training dataset.
- Validation labels may be used for evaluation and threshold selection only.
- Supervised training using validation labels is not permitted.
- Hidden test labels must not be accessed.
- `record_id` must not be used as a model feature.
- All final predictions must be generated for the complete test dataset.
- All submissions must follow the official competition rules.

---

## 🎯 Mission Objective

Build an anomaly detection model that can distinguish suspicious transactions from legitimate ones by learning normal transaction behaviour.

Your success depends on how effectively you explore the data, identify unusual patterns and optimise your model.

> **The clues are hidden in the data. Can your model uncover the fraud?**

---

### 🔍 ML SHERLOCK – THE ANOMALY HUNT

**Tech Society – ML Community**  
**Saveetha Engineering College**

*Investigate. Analyse. Detect.*