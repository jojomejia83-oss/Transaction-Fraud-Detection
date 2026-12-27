This folder contains the source code for the transaction-fraud-detection project
# Transaction Fraud Detection Using Machine Learning

## Project Overview
The goal is to build an offline prototype for transaction-time fraud-risk scoring system that accurately identifies suspicious transactions while keeping false alarms to a minimum.


## Problem Statement
Financial institutions face significant direct monetary losses, chargeback fees, and reputational damage from fraudulent transactions. However, overly aggressive rule-based blocking frustrates legitimate customers and causes churn ("false-positive friction").

## Dataset
Source: Public Kaggle dataset — https://www.kaggle.com/datasets/prajwaldongre/loan-application-and-transaction-fraud-detection?select=transactions.csv (transactions.csv), published under CC0: Public Domain.


Target variable:
- 0 = Legitimate transaction
- 1 = Fraudulent transaction

## Tools and Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Jupyter Notebook.

## Machine Learning Model
Logistic Regression

## Model Results
Fraud-class test results:
- Precision: 3.36%
- Recall: 6.58%
- F2-score: 0.0552

Confusion matrix:
- True Positives: 5
- True Negatives: 7,282
- False Positives: 144
- False Negatives: 71

## Bias and Fairness Audit
The dataset does not appear to contain explicit demographic attributes such as age, gender, ethnicity, or socioeconomic status.
Consequently, demographic fairness cannot be directly assessed using the available data.
An operational subgroup performance assessment is conducted across the following available transaction characteristics:
•	Transaction type
•	Merchant category
•	Device used
•	International transaction status
Fraud detection recall, precision, false-positive rate, and positive prediction rate are compared across subgroups.
Subgroup support counts are reported to identify limitations associated with small sample sizes.
This assessment does not establish demographic fairness or the absence of discriminatory outcomes.


## Research Limitation
The following limitations were identified:
1.	Severe Class Imbalance Fraudulent transactions constitute approximately 1% of the dataset, limiting the available minority-class evidence.
2.	Limited Predictive Performance The selected model achieved a test Average Precision of 0.0304 and a ROC-AUC of 0.5519, indicating weak discrimination.
3.	Limited Fraud Detection Capability Only 5 of 76 fraudulent test transactions were correctly detected using the selected decision threshold.
4.	Feature Dependency Explainability analysis identified substantial reliance on transaction amount, while most remaining features exhibited limited individual permutation importance.
5.	Potential Feature Redundancy Multiple representations of transaction amount may contain overlapping information and influence model interpretation.
6.	Dataset Provenance and Label Reliability The authenticity, representativeness, and reliability of fraud labels require further verification.
7.	Fairness Assessment Limitations Demographic fairness cannot be established without suitable demographic information and sufficient subgroup observations.
8.	Test Evaluation Independence The test partition was previously inspected during earlier experiments, limiting its independence as confirmatory evidence.
9.	Probability Calibration The model's prediction scores have not been independently validated as calibrated fraud probabilities.
10.	Operational and Financial Validation Actual fraud losses, investigation costs, processing latency, and operational risk tolerance were not established.
Therefore, business viability and real-time deployment readiness cannot be concluded from the current experiments.


## Conclusion and Recommendation
This study investigated an offline machine learning prototype for transaction-time fraud-risk scoring using historical transaction data.
Seven model configurations were evaluated, incorporating Logistic Regression, Random Forest, Extra Trees, random oversampling, balanced sampling, and model regularization.
The original class-weighted Logistic Regression achieved the highest validation Average Precision and the smallest observed training-validation AP gap.
Regularization substantially mitigated overfitting in Balanced Random Forest but did not outperform Logistic Regression.
.

## Project Files
- PDF report
- Python Jupyter Notebook



