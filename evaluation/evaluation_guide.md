# 📊 ML SHERLOCK – THE ANOMALY HUNT
## Evaluation Guidelines

**Organised by:** Tech Society – ML Community  
**Saveetha Engineering College**

---

## 1. Evaluation Overview

The objective of ML SHERLOCK is to identify fraudulent transactions from an unseen dataset using anomaly detection techniques.

All teams must submit their final predictions in the prescribed CSV format.

The submissions will be evaluated against the hidden ground-truth labels maintained exclusively by the organisers.

**The primary evaluation metric is F1-score.**

Additional metrics such as Precision, Recall and Accuracy will be calculated to understand the overall performance of each model.

All valid submissions will be evaluated using the same test dataset and evaluation procedure to ensure fairness.

---

## 2. Evaluation Dataset

The organisers will use the following files for final evaluation:

| File | Purpose |
|---|---|
| `test.csv` | Unlabelled test transactions provided to participants |
| `test_labels_ORGANISERS_ONLY.csv` | Actual transaction labels maintained by organisers |
| `submission.csv` | Prediction file submitted by each team |

### Important

- Participants will receive `test.csv` without the `Class` column.
- The organisers will retain `test_labels_ORGANISERS_ONLY.csv` privately.
- Participants must not access or use the hidden labels.
- The organisers will compare submitted predictions against the actual labels using `record_id`.

---

## 3. Primary Evaluation Metric – F1-score

F1-score is the primary metric used to rank participants.

It is the harmonic mean of Precision and Recall.

F1-score balances the ability of a model to identify fraudulent transactions with its ability to avoid incorrectly flagging legitimate transactions.

Since the dataset is highly imbalanced, F1-score is more informative for this competition than accuracy alone.

### Supporting Metrics

**Precision**

Measures how many transactions predicted as fraudulent are actually fraudulent.


**Recall**

Measures how many actual fraudulent transactions are correctly identified.

**Accuracy**

Measures the percentage of all transactions classified correctly.

### Confusion Matrix Terms

| Term | Meaning |
|---|---|
| TP | Actual fraud correctly predicted as fraud |
| TN | Actual legitimate transaction correctly predicted as legitimate |
| FP | Legitimate transaction incorrectly predicted as fraud |
| FN | Fraudulent transaction incorrectly predicted as legitimate |

---

## 4. Evaluation Priority

| Metric | Evaluation Priority |
|---|---|
| F1-score | Primary ranking metric |
| Recall | Supporting metric |
| Precision | Supporting metric |
| Accuracy | Additional performance metric |

**Note:** Accuracy will not be used as the primary ranking metric because a model can achieve very high accuracy simply by predicting every transaction as legitimate.

---

## 5. Submission Format Requirements

Every team must submit a file named:

`submission.csv`

The file must contain exactly two columns:

| record_id | Class |
|---|---|
| 12345 | 0 |
| 12346 | 1 |
| 12347 | 0 |

### Submission Validation Rules

Before evaluation, organisers will verify the following:

1. The submission file exists and can be opened.
2. Both required columns, `record_id` and `Class`, are present.
3. The file contains all expected test records.
4. Every `record_id` matches a corresponding record in `test.csv`.
5. No duplicate record IDs are present.
6. No missing predictions are present.
7. The `Class` column contains only binary values (`0` or `1`).
8. The number of submitted predictions matches the number of test records.

Submissions that fail these checks may be rejected.

---

## 6. Evaluation Procedure

The organisers will follow these steps:

### Step 1: Collect Submissions

Collect the final `submission.csv` files from all participating teams.

### Step 2: Validate Submission Files

Check the file structure, required columns, record IDs, missing values and prediction values.

### Step 3: Load Hidden Ground Truth

Load the confidential `test_labels_ORGANISERS_ONLY.csv` file.

### Step 4: Match Predictions

Match each team's predictions with the actual labels using `record_id`.

The row order of the submission will not be relied upon for matching.

### Step 5: Calculate Performance Metrics

Calculate:

- F1-score
- Precision
- Recall
- Accuracy
- Confusion Matrix

### Step 6: Generate Rankings

Rank teams according to their F1-score.

### Step 7: Announce Results

The teams with the highest valid evaluation scores will be considered for the top positions.

---

## 7. Ranking and Tie-Breaking Rules

Teams will be ranked in descending order of their F1-score.

| Position | Ranking Criteria |
|---|---|
| 1 | Highest F1-score |
| 2 | Second-highest F1-score |
| 3 | Third-highest F1-score |

### Tie-Breaking

If two or more teams achieve the same F1-score, the following criteria will be considered in order:

1. Higher Recall.
2. Higher Precision.
3. Earlier valid submission time.

The organisers' final evaluation results will be considered authoritative.

---

## 8. Fairness and Integrity Guidelines

To maintain fair competition:

- Every team will be evaluated against the same hidden test labels.
- The same evaluation code and metric definitions will be applied to all teams.
- The hidden ground-truth file will remain confidential.
- Participants must not attempt to access the test labels.
- Participants must not share prediction files with other teams.
- Only valid submissions will be considered for ranking.
- Any attempt to manipulate the evaluation process may result in disqualification.

---

## 9. Important Notes for Participants

- Validation F1-score is not the final competition score.
- Final rankings will be based on predictions generated for the unseen test dataset.
- High accuracy does not necessarily indicate good fraud detection performance.
- A model should identify fraudulent transactions while avoiding excessive false positives.
- Participants should verify their submission files before uploading.
- The organisers' evaluation will be based on the final valid submission received before the deadline.

---

## 🏆 Final Evaluation Principle

The winner will not simply be the team with the highest accuracy.

The objective is to identify as many actual fraudulent transactions as possible while maintaining a reasonable level of precision.

**Analyse carefully. Detect intelligently. Compete fairly.**

### ML SHERLOCK – THE ANOMALY HUNT

**Tech Society – ML Community**  
**Saveetha Engineering College**