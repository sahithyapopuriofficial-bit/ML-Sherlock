# 📜 ML SHERLOCK – THE ANOMALY HUNT
## Competition Rules & Regulations

### 1. General Rules
1. All participants must follow the instructions provided by the event organisers.
2. Participants must complete the competition within the allotted four-hour duration.
3. Teams must submit their work before the official deadline.
4. Each team must work independently.
5. Participants are responsible for maintaining their own code, notebooks and submission files.

### 2. Dataset Usage Rules
1. Participants must use the datasets provided by the organisers.
2. The training dataset must be used to learn normal transaction patterns.
3. The validation dataset may be used only for model evaluation and anomaly threshold selection.
4. Participants must not train supervised classifiers using validation labels.
5. The test dataset must be used only for generating final predictions.
6. The `record_id` column must not be used as a model input or predictive feature.
7. Participants must not attempt to access, obtain or infer the hidden test labels.
8. The dataset must not be shared with individuals outside the competition without permission from the organisers.

### 3. Model Development Rules
1. Participants may use suitable unsupervised and anomaly detection algorithms.
2. Standard Python libraries, including Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn, are permitted.
3. Data cleaning, preprocessing, feature engineering and hyperparameter tuning are allowed.
4. Participants may use online documentation for technical reference.
5. All model development and predictions must be based on permitted competition data.
6. Participants must not manipulate the evaluation process or exploit the hidden test data.

### 4. Fair Play and Integrity
1. Teams must develop their solutions independently.
2. Sharing code, trained models or prediction files between competing teams is prohibited.
3. Copying another team's complete solution and submitting it as original work is prohibited.
4. Any attempt to access confidential organiser files or hidden labels will be treated as a violation.
5. Deliberate manipulation of submissions or evaluation results is strictly prohibited.
6. The organisers reserve the right to investigate suspicious activity and disqualify teams involved in unfair practices.

### 5. Submission Rules
1. Each team must submit one final prediction file named `submission.csv`, unless the organisers announce otherwise.
2. The prediction file must follow the prescribed format.
3. Predictions must contain only binary values (`0` or `1`).
4. Every test record must have exactly one prediction.
5. The submitted file must not contain missing values or duplicate record IDs.
6. Teams must submit their executable notebook or Python script and methodology report as requested.
7. Submissions received after the deadline may be rejected.
8. Once the submission deadline has passed, modifications will not be accepted unless explicitly permitted by the organisers.

### 6. Evaluation Rules
1. Final rankings will be determined using the hidden test labels maintained by the organisers.
2. F1-score will be the primary ranking metric.
3. Precision, Recall and Accuracy will be considered supporting evaluation metrics.
4. All valid submissions will be evaluated using the same evaluation procedure.
5. In case of a tie, higher Recall, followed by higher Precision, will be considered. If the tie remains, the earlier valid submission time will be considered.
6. The organisers' verified evaluation results will be final.

### 7. Disqualification
A team may be disqualified for:

- Accessing or attempting to access hidden test labels.
- Sharing solutions or collaborating with other competing teams in violation of the rules.
- Submitting another team's work as its own.
- Tampering with datasets or evaluation files.
- Providing misleading or manipulated submission results.
- Engaging in any activity that compromises competition fairness.

### 8. Organiser's Authority
1. The organisers reserve the right to clarify or modify rules when necessary.
2. Any disputes or technical issues must be reported to the event coordinators.
3. Decisions regarding rule violations, submission validity and disqualification will be made by the organisers.
4. The organisers' final decisions regarding competition conduct and results will be binding.

---

**By participating in ML SHERLOCK – The Anomaly Hunt, all teams agree to follow these rules and maintain fair competition practices.**

**Tech Society – ML Community**  
**Saveetha Engineering College**

*Compete Fairly. Investigate Smartly. Detect the Anomalies.*