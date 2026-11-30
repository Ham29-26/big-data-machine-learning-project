# Loan Approval Prediction

## Overview

This project applies machine learning techniques to predict whether loan applications will be approved or rejected using **Apache Spark, PySpark and Spark ML**.

The project involves exploring and preprocessing a loan prediction dataset, developing classification models, evaluating their performance and comparing their results to identify the most suitable model.

## Dataset

The project uses the Loan Eligibility Prediction dataset published on [Kaggle](https://www.kaggle.com/competitions/loan-eligibility-prediction/data).

The dataset contains 614 records and 13 columns, including applicant information, financial details, credit history and loan status.

The target variable is `Loan_Status`, representing whether a loan application was approved or rejected.

### Dataset Setup

The original CSV file is not included in this repository. To obtain and use the dataset:

1. Visit the [Kaggle dataset page](https://www.kaggle.com/competitions/loan-eligibility-prediction/data).
2. Sign in to Kaggle and accept the competition rules if required.
3. Download the dataset file used in this project.
4. Upload the dataset to Kaggle as a separate dataset, if necessary.
5. Open the notebook and attach the dataset using **Add Input**.
6. Update the CSV file path in the notebook to match the location of the attached dataset.

**Note:** The dataset is subject to the original Kaggle competition rules. Please refer to the source page for its usage and redistribution conditions.

## Implementation

The project uses PySpark and Spark ML to develop and evaluate machine learning classification models.

Key activities include:

- **Data Exploration:** Examining the dataset's structure, features, target variable and missing values.
- **Data Preprocessing:** Handling missing values and preparing numerical and categorical features.
- **Feature Engineering:** Applying categorical indexing, one-hot encoding and feature assembly.
- **Data Splitting:** Dividing the dataset into training and testing sets using a 70/30 split.
- **Model Development:** Implementing three classification algorithms using Spark ML:
  - Naïve Bayes
  - Logistic Regression
  - Decision Tree
- **Model Evaluation:** Assessing model performance using accuracy, precision, recall, F1-score and confusion matrices.
- **Model Comparison:** Comparing the classification results and recommending the best-performing model.

## Model Performance

The three classification models were evaluated and compared using the test dataset.

| Metric | Naïve Bayes | Logistic Regression | Decision Tree |
|---|---:|---:|---:|
| Accuracy | 78.48% | 79.75% | 77.22% |
| Weighted Precision | 79.42% | 82.04% | 76.61% |
| Weighted Recall | 78.48% | 79.75% | 77.22% |
| Weighted F1-score | 75.86% | 76.97% | 75.33% |

### Recommended Model

**Logistic Regression** was recommended because it achieved the highest scores across all four evaluation metrics.

However, the results also highlighted the challenge of class imbalance, particularly when identifying rejected loan applications. Further improvements could include resampling techniques and adjusting the classification threshold.

## Technologies and Tools

- **Python**
- **Apache Spark / PySpark**
- **Spark ML**
- **Pandas**
- **Kaggle Notebooks**

## Running the Notebook

The notebook was developed and executed using Kaggle Notebooks with PySpark.

To run the project:

1. Download `loan_prediction.ipynb` from this repository.
2. Open [Kaggle Notebooks](https://www.kaggle.com/code).
3. Create a new notebook and import the downloaded `.ipynb` file.
4. Upload the loan prediction dataset separately to Kaggle and attach it using **Add Input**.
5. Update the CSV file path in the notebook to match the attached dataset's location.
6. Run the notebook cells in order.

**Note:** Ensure that the correct dataset file is attached and that the notebook's file path matches its location in Kaggle.
