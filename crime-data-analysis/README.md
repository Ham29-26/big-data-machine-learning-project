# Crime Data Processing and Analysis

## Overview

This project focuses on processing, analysing and visualising UK police-recorded crime data using **Apache Spark and PySpark**.

The analysis covers three police force areas: West Midlands, West Yorkshire and Merseyside. Monthly crime datasets from January 2024 to December 2025 were collected and processed to identify geographical patterns, monthly trends and crime outcomes.

## Dataset

The project uses monthly street-level crime CSV files published by [Police.uk](https://data.police.uk/data/).

The dataset covers January 2024 to December 2025 and includes three police force areas:
- West Midlands
- West Yorkshire
- Merseyside

This produces 72 CSV files in total, with three files per month.

### Dataset Setup

The raw dataset is not included in this repository. To obtain the data:

1. Visit the [Police.uk data download page](https://data.police.uk/data/).
2. Select crime data for the period January 2024 to December 2025.
3. Select West Midlands, West Yorkshire and Merseyside as the police forces.
4. Generate and download the CSV files.
5. Extract the downloaded files, preserving their monthly folder structure.
6. Upload the extracted dataset folder to Kaggle as a separate dataset.
7. Attach the dataset to the notebook using Kaggle's **Add Input** feature.
8. Update the dataset root directory in the notebook to match the location of the uploaded files.

**Important:** The notebook expects 72 monthly CSV files, with three police force area files for each month. The original data is published under the Open Government Licence v3.0.

## Implementation

The project uses PySpark to process and analyse the crime datasets.

Key activities include:

- **Data Collection:** Using Python's `glob` module to recursively retrieve the monthly CSV files.
- **Data Processing:** Combining the CSV files into a Spark DataFrame and standardising column names.
- **Data Cleaning:** Removing unnecessary columns, handling redundant fields and preparing the dataset for analysis.
- **Spark SQL:** Performing queries and aggregations to examine crime distributions and trends.
- **Exploratory Data Analysis:** Comparing total crime counts across police force areas and identifying monthly crime patterns.
- **Geographical Analysis:** Examining crime distributions across Lower Layer Super Output Areas (LSOAs).
- **Outcome Analysis:** Investigating the most common recorded crime outcomes across the three areas.
- **Data Visualisation:** Creating charts to communicate findings and compare crime patterns.

## Key Findings

Some of the main findings from the analysis include:

- West Midlands recorded the highest overall crime count, followed by West Yorkshire and Merseyside.
- West Midlands and West Yorkshire both recorded their highest monthly crime counts in July 2024, while Merseyside peaked in May 2024.
- Violence and sexual offences were the most common crime category in 14 of the 15 highest-crime LSOAs examined.
- "Unable to prosecute suspect" was the most common recorded outcome across all three police force areas.

## Technologies and Tools

- **Python**
- **Apache Spark / PySpark**
- **Spark SQL**
- **Pandas**
- **Matplotlib**
- **Kaggle Notebooks**

## Running the Notebook

The notebook was developed and executed using Kaggle Notebooks with PySpark.

To run the project:

1. Download `crime_analysis.ipynb` from this repository.
2. Open [Kaggle Notebooks](https://www.kaggle.com/code).
3. Create a new notebook and import the downloaded `.ipynb` file.
4. Upload the crime dataset separately to Kaggle and attach it using **Add Input**.
5. Update the dataset root directory in the notebook to match the attached dataset's location.
6. Run the notebook cells in order.

**Note:** Ensure that the dataset contains the required monthly CSV files and that the notebook's file paths match the uploaded dataset structure.
