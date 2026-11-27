# 📊 ML SHERLOCK – THE ANOMALY HUNT
## Dataset Description & Attribute Explanation

### 1. Dataset Overview

The ML SHERLOCK competition uses the **Credit Card Fraud Detection Dataset**, a real-world transaction dataset originally published for research into fraudulent credit card transaction detection.

The dataset contains anonymised credit card transactions made by European cardholders over a period of two days.

Each row represents an individual credit card transaction. The objective is to analyse transaction characteristics and identify potentially fraudulent activities.

### Dataset Statistics

| Attribute | Value |
|---|---:|
| Original Dataset Records | 284,807 |
| Original Dataset Features | 31 |
| Legitimate Transactions | 284,315 |
| Fraudulent Transactions | 492 |
| Fraud Percentage | Approximately 0.1727% |
| Legitimate Percentage | Approximately 99.8273% |
| Numerical Input Features | 30 |
| Target Variable | Class |

**Note:** The competition dataset was prepared from the original dataset by removing duplicate transactions and creating separate training, validation and testing files.

---

## 2. Understanding the Dataset Attributes

The original dataset contains the following attributes:

| Attribute | Description | Data Type |
|---|---|---|
| `Time` | Time elapsed between the first transaction and the current transaction | Numerical |
| `V1` | First anonymised PCA component | Numerical |
| `V2` | Second anonymised PCA component | Numerical |
| `V3` | Third anonymised PCA component | Numerical |
| `V4` | Fourth anonymised PCA component | Numerical |
| `V5` | Fifth anonymised PCA component | Numerical |
| `V6` | Sixth anonymised PCA component | Numerical |
| `V7` | Seventh anonymised PCA component | Numerical |
| `V8` | Eighth anonymised PCA component | Numerical |
| `V9` | Ninth anonymised PCA component | Numerical |
| `V10` | Tenth anonymised PCA component | Numerical |
| `V11` | Eleventh anonymised PCA component | Numerical |
| `V12` | Twelfth anonymised PCA component | Numerical |
| `V13` | Thirteenth anonymised PCA component | Numerical |
| `V14` | Fourteenth anonymised PCA component | Numerical |
| `V15` | Fifteenth anonymised PCA component | Numerical |
| `V16` | Sixteenth anonymised PCA component | Numerical |
| `V17` | Seventeenth anonymised PCA component | Numerical |
| `V18` | Eighteenth anonymised PCA component | Numerical |
| `V19` | Nineteenth anonymised PCA component | Numerical |
| `V20` | Twentieth anonymised PCA component | Numerical |
| `V21` | Twenty-first anonymised PCA component | Numerical |
| `V22` | Twenty-second anonymised PCA component | Numerical |
| `V23` | Twenty-third anonymised PCA component | Numerical |
| `V24` | Twenty-fourth anonymised PCA component | Numerical |
| `V25` | Twenty-fifth anonymised PCA component | Numerical |
| `V26` | Twenty-sixth anonymised PCA component | Numerical |
| `V27` | Twenty-seventh anonymised PCA component | Numerical |
| `V28` | Twenty-eighth anonymised PCA component | Numerical |
| `Amount` | Monetary value of the credit card transaction | Numerical |
| `Class` | Indicates whether the transaction is legitimate or fraudulent | Binary |

---

## 3. Detailed Explanation of Each Attribute

### A. Time

**Attribute Name:** `Time`

**Description:**

The `Time` attribute represents the number of seconds elapsed between the first transaction recorded in the dataset and the current transaction.

**Example:**

| Time | Interpretation |
|---:|---|
| 0 | First recorded transaction |
| 100 | 100 seconds after the first transaction |
| 3600 | One hour after the first transaction |
| 86400 | One day after the first transaction |

**Purpose:**

- Helps identify when a transaction occurred relative to the beginning of the dataset.
- Can help investigate unusual transaction timing patterns.
- Can be useful for identifying temporal behaviour.

**Important:** This attribute does not represent the actual date or clock time of the transaction.

### B. V1 to V28 – PCA Components

**Attributes:** `V1`, `V2`, `V3`, ..., `V28`

**Description:**

These 28 attributes represent numerical components obtained through **Principal Component Analysis (PCA)**.

The original dataset contains sensitive transaction information. To protect confidentiality, most original transaction features were transformed using PCA before being released.

PCA is a dimensionality reduction technique that transforms original numerical features into a new set of components.

Each component represents a mathematical combination of information from the original features.

#### What is PCA?

Principal Component Analysis is a statistical technique used to:

- Reduce the dimensionality of data.
- Transform correlated features into new components.
- Capture important patterns and variations in the dataset.
- Reduce the direct exposure of original feature information.

#### Understanding Individual Components

| Attribute | Explanation |
|---|---|
| `V1` | First principal component, representing a direction of variation in the transformed data |
| `V2` | Second principal component, representing another direction of variation |
| `V3` | Third principal component |
| `V4` | Fourth principal component |
| `V5` | Fifth principal component |
| `V6` | Sixth principal component |
| `V7` | Seventh principal component |
| `V8` | Eighth principal component |
| `V9` | Ninth principal component |
| `V10` | Tenth principal component |
| `V11` | Eleventh principal component |
| `V12` | Twelfth principal component |
| `V13` | Thirteenth principal component |
| `V14` | Fourteenth principal component |
| `V15` | Fifteenth principal component |
| `V16` | Sixteenth principal component |
| `V17` | Seventeenth principal component |
| `V18` | Eighteenth principal component |
| `V19` | Nineteenth principal component |
| `V20` | Twentieth principal component |
| `V21` | Twenty-first principal component |
| `V22` | Twenty-second principal component |
| `V23` | Twenty-third principal component |
| `V24` | Twenty-fourth principal component |
| `V25` | Twenty-fifth principal component |
| `V26` | Twenty-sixth principal component |
| `V27` | Twenty-seventh principal component |
| `V28` | Twenty-eighth principal component |

**Important clarification:**

The exact original meaning of `V1` to `V28` is not publicly provided in the dataset.

For example, it would be incorrect to claim that `V1` represents customer age or that `V2` represents transaction location.

These are transformed numerical components, not directly interpretable financial attributes.

**Purpose in this competition:**

- Help machine learning algorithms identify transaction patterns.
- Represent different dimensions of transaction behaviour.
- Help distinguish normal transactions from unusual transactions.
- Provide numerical information for anomaly detection algorithms.

### C. Amount

**Attribute Name:** `Amount`

**Description:**

The `Amount` attribute represents the monetary value of a credit card transaction.

It indicates how much money was involved in a particular transaction.

**Example:**

| Amount | Interpretation |
|---:|---|
| 1.00 | Transaction of 1 monetary unit |
| 25.50 | Transaction of 25.50 monetary units |
| 100.00 | Transaction of 100 monetary units |
| 500.00 | Transaction of 500 monetary units |

**Purpose:**

- Helps identify unusually large or small transactions.
- Provides information about transaction values.
- Can be useful when detecting abnormal spending patterns.
- May contribute to identifying suspicious financial activities.

**Preprocessing consideration:**

Transaction amounts can have different scales and distributions. Participants may experiment with standardisation, normalisation or logarithmic transformations where appropriate.

### D. Class

**Attribute Name:** `Class`

**Description:**

The `Class` attribute is the target variable that indicates whether a transaction is legitimate or fraudulent.

It contains two possible values.

| Class Value | Meaning |
|---|---|
| `0` | Legitimate Transaction |
| `1` | Fraudulent Transaction |

**Example:**

| Transaction | Class | Interpretation |
|---|---:|---|
| Transaction A | 0 | Legitimate |
| Transaction B | 0 | Legitimate |
| Transaction C | 1 | Fraudulent |
| Transaction D | 0 | Legitimate |
| Transaction E | 1 | Fraudulent |

**Purpose:**

- Identifies the actual transaction category.
- Helps evaluate anomaly detection performance.
- Acts as the ground-truth label for calculating Precision, Recall and F1-score.

**Important for ML SHERLOCK:**

The `Class` attribute is available only in `validation.csv`.

It is intentionally excluded from `train.csv` and `test.csv`.

Participants must not attempt to obtain the hidden test labels.

---

## 4. Additional Competition Attribute

### record_id

**Attribute Name:** `record_id`

**Description:**

The `record_id` attribute was added by the competition organisers during dataset preparation.

It serves as a unique identifier for each transaction record.

It is not an original financial transaction feature.

**Purpose:**

- Identifies individual records.
- Helps maintain correspondence between training, validation and test records.
- Allows the organisers to match participant predictions with actual test labels.
- Ensures that predictions are associated with the correct transactions.

**Example:**

| record_id | Amount | Class |
|---:|---:|---:|
| 125 | 20.50 | 0 |
| 126 | 150.00 | 1 |
| 127 | 75.00 | 0 |

**Important Rule:**

`record_id` must not be used as an input feature during model training or prediction.

It is strictly an identifier.

---

## 5. Dataset File Structure

The competition dataset is divided into three main files.

### 5.1 train.csv

Contains only legitimate transactions.

| Column | Available? |
|---|---|
| `record_id` | Yes |
| `Time` | Yes |
| `V1` – `V28` | Yes |
| `Amount` | Yes |
| `Class` | No |

**Number of Records:** 198,276

**Purpose:** To learn normal transaction patterns using unsupervised or one-class anomaly detection techniques.

### 5.2 validation.csv

Contains both legitimate and fraudulent transactions.

| Column | Available? |
|---|---|
| `record_id` | Yes |
| `Time` | Yes |
| `V1` – `V28` | Yes |
| `Amount` | Yes |
| `Class` | Yes |

**Number of Records:** 28,373

**Class Distribution:**

| Class | Number of Records |
|---|---:|
| Legitimate (0) | 28,326 |
| Fraudulent (1) | 47 |
| **Total** | **28,373** |

**Purpose:** To evaluate models, calculate performance metrics and select suitable anomaly detection thresholds.

### 5.3 test.csv

Contains unseen transactions without their actual labels.

| Column | Available? |
|---|---|
| `record_id` | Yes |
| `Time` | Yes |
| `V1` – `V28` | Yes |
| `Amount` | Yes |
| `Class` | No |

**Number of Records:** 56,746

**Purpose:** To generate final predictions for the competition.

The actual labels are retained privately by the organisers.

---

## 6. Overall Dataset Column Summary

| Category | Attributes | Count |
|---|---|---:|
| Temporal Feature | `Time` | 1 |
| PCA Components | `V1` – `V28` | 28 |
| Transaction Feature | `Amount` | 1 |
| Target Variable | `Class` | 1 |
| Competition Identifier | `record_id` | 1 |

### Total Attributes in Competition Files

| Dataset | Number of Columns |
|---|---:|
| `train.csv` | 31 |
| `validation.csv` | 32 |
| `test.csv` | 31 |
| `sample_submission.csv` | 2 |
| `test_labels_ORGANISERS_ONLY.csv` | 2 |

---

## 7. Understanding Class Imbalance

One of the most important characteristics of this dataset is its class imbalance.

In the original dataset:

- 284,315 transactions are legitimate.
- Only 492 transactions are fraudulent.

This means fraudulent transactions account for approximately 0.1727% of the original records.

In the competition test dataset, only 95 out of 56,746 transactions are fraudulent.

This creates a significant challenge for machine learning models.

A model that predicts every transaction as legitimate could achieve very high accuracy while failing to detect any fraudulent transactions.

Therefore, participants should focus on identifying anomalies and optimising their F1-score rather than relying only on accuracy.

---

## 8. Recommended Preprocessing Considerations

Participants may consider the following when preparing the dataset:

| Attribute | Preprocessing Consideration |
|---|---|
| `record_id` | Exclude from model input |
| `Time` | Examine its distribution and consider scaling |
| `V1` – `V28` | Inspect distributions and scale if appropriate for the chosen algorithm |
| `Amount` | Examine skewness and consider scaling or transformation |
| `Class` | Use only for validation evaluation and threshold selection |

The appropriate preprocessing approach depends on the algorithm selected.

Do not assume that every feature requires the same transformation.

---

## 9. Key Takeaways

- Each row represents one credit card transaction.
- `Time` represents elapsed time in seconds.
- `V1` to `V28` are anonymised PCA components.
- `Amount` represents the transaction monetary value.
- `Class` identifies legitimate and fraudulent transactions.
- `record_id` is an additional competition identifier.
- The training dataset contains only legitimate transactions.
- The validation dataset contains labelled transactions.
- The test dataset contains unseen, unlabelled transactions.

---

## 🔍 Final Note

Understanding the dataset is the first step towards building an effective anomaly detection model.

Before developing your model, take time to understand the meaning, distribution and characteristics of every available attribute.

**The better you understand the data, the better your investigation can be.**

### ML SHERLOCK – THE ANOMALY HUNT

**Tech Society – ML Community**  
**Saveetha Engineering College**

*Investigate. Analyse. Detect.*