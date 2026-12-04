# Student Academic Performance Risk Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting students' academic performance risk using Machine Learning techniques. It analyzes various student-related factors such as age, gender, study hours, attendance, previous scores, assignment completion, and classroom participation to classify students into three performance risk categories: **High, Medium, and Low**.

The objective is to identify students who may be at academic risk and provide insights that can help support early academic intervention.

## 🎯 Objectives

- Analyze student academic and behavioral data.
- Identify important factors influencing academic performance.
- Predict student performance risk using Machine Learning algorithms.
- Compare multiple classification models.
- Evaluate model performance using standard evaluation metrics.
- Identify the most influential features affecting predictions.

## 🚀 Features

- Exploratory data analysis and data understanding.
- Missing value and duplicate record analysis.
- Numerical and categorical data preprocessing.
- Feature encoding and standardization.
- Training and evaluation of multiple ML models.
- Model comparison and selection.
- Confusion matrix and classification report.
- Five-fold stratified cross-validation.
- Prediction of academic risk for new student records.
- Prediction probability analysis.
- Feature importance visualization for supported tree-based models.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🤖 Machine Learning Algorithms

The following classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Gradient Boosting Classifier

The models are compared using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

The best-performing model is selected based on the weighted F1-score.

## 📊 Dataset Features

The project uses the following input features:

| Feature | Description |
|---|---|
| Age | Student's age |
| Gender | Student's gender |
| Study_Hours | Hours spent studying |
| Attendance | Attendance percentage |
| Previous_Score | Previous academic score |
| Assignments_Completed | Number of completed assignments |
| Participation | Classroom participation level |

**Target Variable:** `Performance_Risk`

Classes:
- High
- Medium
- Low

## 📂 Project Structure

```text
Student-Academic-Performance-Risk-Prediction/
│
├── EDA.ipynb
├── student_performance_dataset.csv
└── README.md
