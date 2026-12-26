# Credit Card Fraud Detection

A machine-learning project exploring the detection of fraudulent credit-card transactions using data preprocessing, exploratory data analysis, class-imbalance handling, and classification models.

## Dataset

The project references the [Credit Card Fraud Detection dataset on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).

## Workflow

1. **Inspect and clean the data** — examine the DataFrame, check missing values, and identify duplicate records.
2. **Explore the data** — review descriptive statistics, transaction-time and amount distributions, and feature correlations.
3. **Study class imbalance** — inspect the distribution of legitimate and fraudulent transactions.
4. **Prepare the data** — explore resampling approaches for the minority class.
5. **Train classifiers** — compare multiple supervised learning algorithms.
6. **Evaluate models** — consider precision, recall, F1 score, ROC-AUC, and precision-recall AUC in addition to accuracy.

## Models Listed in the Project

- Logistic Regression
- Random Forest
- XGBoost
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Naïve Bayes

## Class-Imbalance Approaches

The project discusses SMOTE, random undersampling, and class weighting. These methods should be applied only to the training data after the train/test split. Resampling before splitting can leak information into the evaluation set and produce overly optimistic results.

## Accuracy Values Recorded in the Existing README

| Model | Accuracy |
|---|---:|
| Logistic Regression | 0.9793 |
| Random Forest | 0.9999 |
| XGBoost | 0.9998 |
| SVM | 0.9966 |
| K-Nearest Neighbors | 0.9992 |
| Naïve Bayes | 0.9239 |

These are values recorded in the earlier README, not independently verified results. Accuracy alone is especially misleading for highly imbalanced fraud datasets: a useful evaluation should report fraud-class precision and recall, F1 score, PR-AUC, and the confusion matrix. The repository's current notes do not establish whether resampling was restricted to the training split, so the figures should be treated as provisional until that is checked in the notebook.

## Technology

- Python
- Pandas and NumPy
- Data visualization with Seaborn
- Scikit-learn
- XGBoost
- Imbalanced-learn (for SMOTE, if used in the implementation)

## Project Focus

This project is an exploration of an end-to-end fraud-detection workflow, with particular attention to class imbalance and choosing evaluation metrics that reflect the cost of missed fraud.