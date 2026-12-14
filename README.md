# 💳 Credit Card Fraud Detection Using Ensemble Learning

## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning and Ensemble Learning techniques.

The main objective is to classify transactions as **Genuine or Fraudulent** by analyzing transaction patterns and comparing multiple ensemble algorithms.

Since fraudulent transactions are rare compared to genuine transactions, this project also focuses on handling imbalanced datasets and evaluating models using appropriate performance metrics.

## 🎯 Project Objectives

- Detect fraudulent credit card transactions.
- Understand and handle imbalanced datasets.
- Apply different Ensemble Learning algorithms.
- Compare model performance.
- Improve fraud detection using precision and recall.
- Identify important features influencing predictions.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- Jupyter Notebook

## 📂 Dataset

**Credit Card Fraud Detection Dataset**

- Contains genuine and fraudulent transaction records.
- Target column: `Class`
- `0` – Genuine transaction
- `1` – Fraudulent transaction

Dataset source: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## 🔍 Machine Learning Algorithms

### 1. Random Forest
Combines multiple decision trees to improve prediction performance and reduce overfitting.

### 2. XGBoost
Uses gradient boosting to build powerful predictive models by correcting previous errors.

### 3. LightGBM
An efficient gradient boosting algorithm designed for fast training and high-performance predictions.

## ⚙️ Project Workflow

1. Import required libraries.
2. Load the credit card transaction dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Analyze fraudulent and genuine transactions.
5. Handle class imbalance using class weights.
6. Split data into training, validation, and testing sets.
7. Train Random Forest, XGBoost, and LightGBM models.
8. Compare model performance.
9. Optimize the prediction threshold using validation data.
10. Evaluate the final model using test data.
11. Visualize confusion matrix and feature importance.

## 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

## 📈 Key Learning Outcomes

- Understanding Ensemble Learning.
- Learning how Random Forest works.
- Understanding Gradient Boosting.
- Working with imbalanced datasets.
- Comparing multiple Machine Learning algorithms.
- Evaluating classification models.
- Understanding precision, recall, and F1-score.
- Identifying important features using feature importance.

## 🚀 Conclusion

This project demonstrates how Ensemble Learning techniques can be applied to credit card fraud detection.

By comparing Random Forest, XGBoost, and LightGBM, the project explores different approaches to identifying fraudulent transactions and understanding model performance on imbalanced data.

**Project Domain:** Machine Learning | Ensemble Learning | Financial Fraud Detection

**Project Type:** Supervised Machine Learning
