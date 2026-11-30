# Big Data and Machine Learning Project

This repository contains two practical projects completed as part of the Big Data and Machine Learning module. Both projects use **Apache Spark and PySpark** to demonstrate the application of big data processing, data analysis, visualisation and machine learning techniques.

## Project Overview

The repository is divided into two main tasks:

### 1. Crime Data Processing and Analysis

This task focuses on processing and analysing monthly UK police-recorded crime datasets using PySpark.

The analysis covers three police force areas:
- West Midlands
- West Yorkshire
- Merseyside

Key activities include:
- Collecting and combining multiple monthly CSV files using Python's `glob` module.
- Processing and cleaning crime data using PySpark.
- Performing exploratory data analysis and aggregations using Spark DataFrames and Spark SQL.
- Identifying monthly crime trends and comparing crime counts across geographical areas.
- Analysing crime distributions across Lower Layer Super Output Areas (LSOAs).
- Visualising findings using charts to identify patterns and communicate insights.

### 2. Loan Approval Prediction

This task applies machine learning techniques to a loan prediction dataset to predict whether loan applications will be approved or rejected.

Key activities include:
- Exploring and preprocessing the loan dataset.
- Handling missing values and preparing categorical and numerical features.
- Building machine learning pipelines using Spark ML.
- Implementing and comparing three classification algorithms:
  - Naïve Bayes
  - Logistic Regression
  - Decision Tree
- Evaluating model performance using accuracy, precision, recall, F1-score and confusion matrices.
- Comparing results and recommending the best-performing model.

## Technologies and Tools

The following technologies and tools were used throughout the projects:

- **Python** – Data processing and analysis.
- **Apache Spark / PySpark** – Distributed data processing and analysis.
- **Spark SQL** – Querying and aggregating structured datasets.
- **Spark ML** – Machine learning pipelines and classification models.
- **Pandas** – Supporting data handling and processing.
- **Matplotlib** – Data visualisation.
- **Kaggle Notebooks** – Development and execution environment.

## Repository Structure

```text
big-data-machine-learning-project/
│
├── README.md
│
├── crime-data-analysis/
│   ├── README.md
│   └── crime_analysis.ipynb
│
├── loan-approval-prediction/
│   ├── README.md
│   └── loan_prediction.ipynb
│
└── requirements.txt
```

Each task has its own README containing further details about the dataset, setup instructions, implementation and results.

## Getting Started

The notebooks were developed using Kaggle Notebooks with PySpark.

To run either project:

1. Download the relevant Jupyter Notebook (`.ipynb`) file from this repository.
2. Open [Kaggle](https://www.kaggle.com/code) and create a new notebook.
3. Import the downloaded notebook into Kaggle.
4. Attach the required dataset using Kaggle's **Add Input** feature.
5. Review the dataset paths and ensure they match the paths used in the notebook.
6. Run the notebook cells in order.

Refer to the individual task README files for dataset sources, detailed setup instructions and any additional requirements.

## Purpose

These projects demonstrate the practical application of big data technologies and machine learning techniques, covering the process of collecting, processing, analysing and visualising large datasets, as well as developing and evaluating predictive models.
