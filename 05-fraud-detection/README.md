# Fraud detection on real credit card transactions

A learning project in Python (pandas, scikit-learn). It asks: **can we spot the rare fraudulent transactions among hundreds of thousands of normal ones, and how many alerts can a fraud team realistically review?**

## Data
The public *Credit Card Fraud Detection* dataset: two days of transactions by European cardholders, collected by the ULB Machine Learning Group and published on Kaggle. It is real but anonymised: columns `V1` to `V28` are scrambled versions of the original details, plus `Time`, `Amount` and `Class` (1 = fraud). The notebook loads TensorFlow's public copy of the file, so nothing needs to be downloaded by hand.

- Dataset page: Kaggle, "Credit Card Fraud Detection" (ULB Machine Learning Group). Please check the licence there before reusing the data.
- Citation: Andrea Dal Pozzolo, Olivier Caelen, Reid A. Johnson and Gianluca Bontempi, "Calibrating Probability with Undersampling for Unbalanced Classification", IEEE Symposium on Computational Intelligence and Data Mining, 2015.

## What the notebook does
1. Loads the data and checks it: no missing values, 1,081 exact duplicate rows removed (283,726 rows left, 473 fraud, 0.167%).
2. Looks for patterns. Fraud has a lower median amount (9.82 vs 22.00) but a higher mean (123.87 vs 88.41).
3. Splits the data 75/25 (stratified, so both sets keep the same fraud share).
4. Trains two models: an **Isolation Forest** (finds unusual transactions without labels) and a **Random Forest** (learns from labelled fraud).
5. Compares them with measures that suit rare events (average precision and the precision-recall curve), not plain accuracy.
6. Turns the result into a review-capacity decision for a fraud team.

## Results (test set: 70,932 transactions, 118 fraud)
| Model | Average precision | ROC-AUC |
|---|---|---|
| Isolation Forest | 0.120 | 0.948 |
| Random Forest | 0.766 | 0.973 |

A model guessing at random would score about 0.0017 on average precision.

If investigators can review only the **top 0.25% of transactions (177 alerts)**:
- Random Forest catches **98 of 118 fraud cases (83%)** with 79 false alarms, covering about 78% of the fraud value.
- Isolation Forest catches 33 (28%).
- Reviewing four times as many alerts (1%) raises the Random Forest only from 98 to 102 cases.

Most important features for the Random Forest: `V14`, `V10`, `V12`, `V4`, `V17` (anonymised, so they show *which* columns matter, not *why*).

## How to run
Open `fraud_detection.ipynb` in Google Colab or Jupyter and run all cells. It needs `numpy`, `pandas`, `matplotlib` and `scikit-learn`. A fixed random seed (42) makes results repeatable, though small differences between library versions are possible.

## Limits
- Only two days of data, and the features are anonymised, so patterns may not hold elsewhere.
- One random train/test split, not a time-based one, so scores are probably optimistic. A real system is tested on later transactions than it learned from.
- The 80%-precision threshold was chosen on the test set, which makes that one result optimistic.
- The review cost is an assumption (10 per review), not a real figure.
- Next steps: time-based split and cross-validation, gradient boosting (XGBoost), threshold tuning with the business team, and SHAP explanations.

## AI assistance
Learning project built with AI assistance (Claude, from Anthropic). The AI helped write the code and the first draft of the notes. I ran the notebook myself and reviewed the results.
