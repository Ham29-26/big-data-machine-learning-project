# Crime Data Processing and Analysis

## Overview

This project focuses on processing, analysing and visualising UK police-recorded crime data using **Apache Spark and PySpark**.

The analysis covers three police force areas: West Midlands, West Yorkshire and Merseyside. Monthly crime datasets from January 2024 to December 2025 were collected and processed to identify geographical patterns, monthly trends and crime outcomes.

## Dataset

The project uses monthly street-level crime CSV files obtained from the [Police.uk data portal](https://data.police.uk/data/).

The dataset contains **72 CSV files**, organised into monthly folders, with three police force area files per month.

The analysis covers:
- West Midlands
- West Yorkshire
- Merseyside

### Dataset Setup

The raw dataset is not included in this repository due to its size. To obtain and use the data:

1. Visit the [Police.uk data portal](https://data.police.uk/data/).
2. Download the relevant monthly street-level crime data for the three police force areas.
3. Extract the downloaded files while preserving their monthly folder structure.
4. Upload the main crime dataset folder to Kaggle as a separate dataset.
5. Open the notebook in Kaggle and attach the uploaded dataset using **Add Input**.
6. Update the dataset root directory in the notebook to match the location of the uploaded files.

The notebook uses recursive file retrieval to locate the monthly CSV files, so the monthly folder structure should be preserved.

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
