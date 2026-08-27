# Customer Personality Analysis – Data Cleaning and Preprocessing

## Overview

This project was completed as part of a Data Analyst Internship Task on Data Cleaning and Preprocessing.

The objective was to clean and prepare the Customer Personality Analysis dataset for further analysis by identifying and handling missing values, duplicate records, inconsistent values, unrealistic values, and data-format issues.

## Dataset

**Dataset:** Customer Personality Analysis
**Source:** Kaggle
**Tool Used:** Microsoft Excel

## Data Cleaning Performed

The following data-cleaning activities were performed:

1. Checked for missing values.
2. Handled missing values in the `Income` column.
3. Identified and removed duplicate records.
4. Reviewed categorical values in `Education` and `Marital_Status`.
5. Identified unrealistic birth years and removed invalid records.
6. Identified and removed the suspicious `Income` value `666666`.
7. Checked numeric columns for valid ranges.
8. Verified binary campaign-response fields.
9. Checked the customer date field for consistency.
10. Prepared the cleaned dataset for further analysis.

## Key Issues Identified

* Missing values in `Income`
* Duplicate records
* Unrealistic `Year_Birth` values: 1893, 1899, and 1900
* Suspicious `Income` value: 666666
* Potentially unusual categorical values were reviewed without unnecessarily deleting valid records

## Files Included

* `Customer_Personality_Cleaned.xlsx` – cleaned dataset
* `Data_Cleaning_Summary.docx` – summary of cleaning activities
* `screenshots/` – screenshots showing selected cleaning steps

## Outcome

The raw dataset was cleaned and structured using Microsoft Excel. The resulting dataset is ready for further data analysis and visualization.

## Skills Demonstrated

* Data cleaning
* Missing-value handling
* Duplicate detection and removal
* Outlier and anomaly identification
* Data validation
* Excel filtering and sorting
* Data preprocessing
* Data-quality assessment
