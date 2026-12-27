# Titanic Survival Prediction using Logistic Regression

**CSC4101 Artificial Intelligence Assignment**
SZABIST University Larkana, Department of Computer Science
Instructor: Abdul Muqtadar
Student: Rafia Shaikh

## About

This project predicts whether a Titanic passenger survived. Logistic regression is implemented twice, from scratch with NumPy and again with PyTorch, and the results are compared.

## Dataset

[Kaggle: Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data) (`train.csv`)

## Contents

- **Part A:** Pandas practice, visualizations and data preprocessing
- **Part B:** Check of the manual logistic regression calculation
- **Part C:** Logistic regression from scratch using NumPy
- **Part D:** Logistic regression using PyTorch and tensor operations

## Method

- Features: Sex, Pclass, Fare, Embarked_C, Age
- Split: 100 training and 10 testing records (`random_state=42`)
- Training: 10 epochs of gradient descent, learning rate 0.1

## Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| NumPy | 0.90 | 1.00 | 0.75 | 0.857 |
| PyTorch | 0.90 | 1.00 | 0.75 | 0.857 |

The test set has only 10 records, so these scores should be read with caution.

## How to Run

1. Open the notebook on Kaggle and attach the Titanic competition data.
2. Click **Run All**.

Libraries used: pandas, NumPy, Matplotlib, Seaborn, PyTorch and openpyxl.
