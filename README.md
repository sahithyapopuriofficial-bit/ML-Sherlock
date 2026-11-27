# 🕵️ ML SHERLOCK – The Anomaly Hunt
### Every Transaction Has a Story. Find the Suspicious Ones.

**ML SHERLOCK** is a four-hour, hands-on Machine Learning competition where participants take on the role of data investigators to uncover suspicious patterns hidden within financial transaction data.

Unlike conventional classification competitions, this challenge focuses on **Unsupervised Anomaly Detection**. Participants must explore the dataset, clean and preprocess the data, identify unusual transaction patterns, develop anomaly detection models, and optimise their predictions to detect potentially fraudulent transactions.

The challenge tests not just model-building skills but also analytical thinking, data investigation, feature understanding, and the ability to make meaningful decisions under time constraints.

---

## 🎯 Problem Statement

Financial institutions process thousands of transactions every day. Among these transactions, a very small proportion may involve fraudulent activity.

The challenge is to identify these suspicious transactions using machine learning techniques.

Participants will receive a transaction dataset containing numerical features derived from real-world credit card transactions.

Their task is to:

1. Explore and understand the given dataset.
2. Identify missing values, duplicates, inconsistencies, and unusual patterns.
3. Perform appropriate data cleaning and preprocessing.
4. Analyse transaction behaviour and identify potential anomalies.
5. Implement suitable unsupervised anomaly detection algorithms.
6. Experiment with different parameters and optimisation techniques.
7. Generate predictions for previously unseen transactions.
8. Submit predictions for evaluation against hidden ground-truth labels.

**The objective is to identify fraudulent transactions while maintaining a strong F1-score.**

---

### Dataset Features

- **Time:** Seconds elapsed between each transaction and the first transaction in the dataset.
- **Amount:** Transaction amount.
- **V1–V28:** Anonymised numerical features obtained through PCA transformation.
- **Class:** Transaction label (0 = Legitimate, 1 = Fraudulent).

### Competition Dataset Distribution

After duplicate removal, the competition dataset will be distributed into three separate files:

| Dataset | Records | Labels |
|---|---:|---|
| Training Dataset | 198,276 | Normal-only training data |
| Validation Dataset | 28,373 | Available |
| Test Dataset | 56,746 | Hidden |

**Important:** The test dataset will not contain ground-truth labels. Participants must generate predictions without accessing the actual test labels.

The dataset files will be distributed by the organisers.

---

## 🧠 Machine Learning Approach

This competition specifically emphasises **Unsupervised Anomaly Detection**.

Participants are expected to identify unusual transaction patterns without relying on labelled fraudulent examples during model training.

### Suggested Algorithms

The following algorithms may be explored:

| Algorithm | Purpose |
|---|---|
| Isolation Forest | Identifies anomalies by isolating unusual observations. |
| Local Outlier Factor (LOF) | Detects observations that differ from their local neighbourhood. |
| One-Class SVM | Learns the boundary of normal observations. |
| DBSCAN | Identifies density-based clusters and noise points. |

Participants are free to experiment with suitable unsupervised anomaly detection techniques.

### Recommended Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🔍 Competition Workflow

The challenge is divided into five major stages.

### Stage 1 – Data Investigation
- Load and inspect the dataset.
- Understand the features and their distributions.
- Identify missing values and duplicate records.
- Perform exploratory data analysis (EDA).

### Stage 2 – Data Cleaning and Preprocessing
- Handle missing or inconsistent values.
- Remove duplicate records where necessary.
- Analyse outliers.
- Apply suitable scaling and transformations.
- Prepare the data for anomaly detection.

### Stage 3 – Model Development
- Select appropriate unsupervised anomaly detection algorithms.
- Train models using the provided normal-only training dataset.
- Experiment with different algorithms.
- Tune model parameters.

### Stage 4 – Model Evaluation and Optimisation
- Evaluate predictions using the labelled validation dataset.
- Calculate Precision, Recall, F1-score, and Accuracy.
- Compare different models.
- Optimise the model to improve anomaly detection performance.

### Stage 5 – Final Submission
- Generate predictions for the unseen test dataset.
- Prepare the required submission CSV.
- Submit the executable notebook and methodology.
- Ensure all files follow the submission guidelines.

---

## 📈 Evaluation Metrics

The primary evaluation metric for this competition is the **F1-score**.

Participants should understand the following evaluation metrics:

| Metric | Description |
|---|---|
| Accuracy | Measures the proportion of correctly classified transactions. |
| Precision | Measures how many predicted fraudulent transactions are actually fraudulent. |
| Recall | Measures how many actual fraudulent transactions are successfully detected. |
| F1-score | Harmonic mean of Precision and Recall. |

### F1-score Formula

F1-score balances Precision and Recall.

**Why F1-score?**

Fraudulent transactions represent a very small proportion of the complete dataset. Therefore, a model that predicts every transaction as legitimate could achieve high accuracy while completely failing to detect fraud.

F1-score provides a more meaningful evaluation of fraud detection performance.

---

## 📦 Submission Requirements

Each participating team must submit the following:

### 1. Prediction File (`submission.csv`)

The CSV file must contain the following columns:

| record_id | Class |
|---|---|
| 0 | 0 |
| 1 | 1 |
| 2 | 0 |

- `record_id`: Unique identifier corresponding to each test transaction.
- `Class`: Predicted transaction label (0 or 1).

The prediction file must contain exactly one prediction for every test record.

### 2. Executable Notebook 

The notebook must include:

- Data loading and inspection.
- Exploratory data analysis.
- Data cleaning and preprocessing.
- Feature engineering, if applicable.
- Model implementation.
- Model evaluation.
- Final prediction generation.

### 3. Methodology Explanation

Teams must briefly explain:

- Which anomaly detection algorithm they selected.
- Why they selected that algorithm.
- What preprocessing techniques they implemented.
- How they optimised their model.
- What evaluation results they obtained on the validation dataset.

---

## 📋 Competition Rules

1. The competition duration is strictly four hours.
2. Participants must work within their registered teams.
3. Only the datasets provided by the organisers should be used for the competition.
4. The training dataset must be used for unsupervised model training.
5. The labelled validation dataset may be used for model evaluation and optimisation.
6. Participants must not attempt to access or recover hidden test labels.
7. Predictions must be generated using the participants' own implemented models.
8. External pre-trained fraud detection models and previously generated predictions are not permitted.
9. All submissions must be original and developed during the competition.
10. Teams must submit all required files before the deadline.
11. Organisers reserve the right to disqualify submissions involving data manipulation, cheating, or violations of competition rules.

---

## 🛠️ Tools and Technologies

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab / Jupyter Notebook |
| Data Manipulation | Pandas, NumPy |
| Data Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Evaluation | Scikit-learn Metrics |
| Submission Format | CSV, IPYNB |

---

## 🏆 Judging Criteria

The competition focuses on both model performance and the participants' understanding of their approach.

| Evaluation Component | Focus |
|---|---|
| F1-score | Primary model performance |
| Precision and Recall | Fraud detection effectiveness |
| Data Preprocessing | Quality of data cleaning and preparation |
| Methodology | Understanding and justification of the selected approach |
| Model Implementation | Correctness and reproducibility |
| Feature Analysis | Ability to understand and investigate transaction patterns |

The final ranking will primarily be determined by performance on the hidden test dataset, with the remaining criteria used to assess the quality and validity of the submitted solution.

---

## ⏱️ Competition Duration

**Total Duration: 4 Hours**

Participants are expected to complete the entire process within the allotted time, from initial data investigation to final submission.

Time management, analytical thinking, and efficient implementation are essential.

---

## 💡 What Makes ML SHERLOCK Different?

- Focuses on real-world inspired financial fraud detection.
- Encourages genuine unsupervised machine learning.
- Requires participants to investigate data rather than simply train a classifier.
- Tests practical data cleaning and preprocessing skills.
- Uses hidden test labels to ensure independent evaluation.
- Encourages experimentation with multiple anomaly detection algorithms.
- Evaluates both technical implementation and analytical reasoning.

---

## 🕵️ Final Mission

A dataset full of transactions. Thousands of legitimate activities. A handful of hidden anomalies.

Your mission is to investigate the patterns, uncover suspicious behaviour, and prove that your model can distinguish the unusual from the ordinary.

**Think like a Data Scientist. Investigate like Sherlock. Detect the anomalies.**

# ML SHERLOCK – THE ANOMALY HUNT

*Every Transaction Has a Story. Find the Suspicious Ones.*