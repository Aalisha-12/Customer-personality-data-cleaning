# Customer-personality-data-cleaning
Customer Personality Data Cleaning

Project Overview

This project focuses on cleaning and preprocessing the Customer Personality Analysis dataset using Python and Pandas.

The main objective is to identify and fix data quality issues such as missing values, duplicate records, inconsistent text formats, and incorrect data types to make the dataset clean and ready for further analysis.

Objectives

- Identify and handle missing values.
- Remove duplicate records.
- Standardize inconsistent text values.
- Convert date columns into proper datetime format.
- Rename column headers for better readability.
- Check and correct data types.
- Prepare a structured and clean dataset.

Dataset Information

- Dataset: Customer Personality Analysis
- Total Columns: 29
- Tool Used: Python (Pandas)
- Environment: Google Colab

Data Cleaning Steps

1. Handling Missing Values

Identified missing values using "isnull()" and handled missing Income values using the median.

2. Removing Duplicates

Checked and removed duplicate records using "drop_duplicates()".

3. Standardizing Text Values

Removed unnecessary spaces and standardized text values in columns such as Education and Marital Status.

4. Date Format Conversion

Converted the Dt_Customer column from object format into datetime format using Pandas.

5. Renaming Column Headers

Cleaned column names by removing unnecessary spaces, converting them into lowercase, and replacing spaces with underscores.

6. Checking Data Types

Used "df.info()" to verify column data types and ensure consistency.

Tools & Technologies

- Python
- Pandas
- Google Colab
- Kaggle Dataset

Final Deliverables

- Task1.ipynb – Jupyter Notebook containing the data cleaning process.
- cleaned_customer_personality.csv – Cleaned dataset.

Conclusion

Successfully performed data cleaning and preprocessing using Python and Pandas. The dataset is now structured, consistent, and ready for further data analysis.
