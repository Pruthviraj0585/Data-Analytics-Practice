# Healthcare Data Cleaning Project

## 1. Project Overview
This project focuses on cleaning and standardising a healthcare dataset containing 55,505 patient records and 15 columns using Microsoft Excel.

## 2. Problem Statement
The raw healthcare dataset contains data quality issues such as missing values, duplicate records, inconsistent text formatting, extra spaces, mixed date formats and billing amounts stored in different formats.

These issues can affect the accuracy and reliability of data analysis.

## 3. Project Objectives
- Identify missing values and duplicate records.
- Standardise text and categorical values.
- Remove unwanted spaces and correct inconsistent formatting.
- Standardise date formats.
- Convert billing amounts into numeric format.
- Check data consistency and quality.

## 4. Dataset Description
- **Dataset:** Healthcare / Hospital Patient Records
- **Total Records:** 55,505
- **Total Columns:** 15

The dataset contains:
- Patient Name, Age and Gender
- Blood Type and Medical Condition
- Date of Admission and Discharge Date
- Doctor and Hospital
- Insurance Provider
- Billing Amount and Room Number
- Admission Type, Medication and Test Results

## 5. Tools Used
- Microsoft Excel

## 6. Excel Features Used
- Sort and Filter
- Remove Duplicates
- Find and Replace
- TRIM and PROPER
- Text to Columns
- Conditional Formatting
- Data Validation

## 7. Data Cleaning Process
1. Inspected the raw dataset and checked individual columns.
2. Identified missing values and duplicate records.
3. Standardised gender and test result categories.
4. Removed unwanted spaces and corrected text formatting.
5. Standardised date formats.
6. Converted billing amounts into numeric format.
7. Checked data for inconsistencies.

### Special Data Handling
- **Missing Billing Amounts:** Kept missing values blank instead of replacing them with zero or average values.
- **Negative Billing Amounts:** Preserved the original negative values for further investigation rather than modifying them without knowing their meaning.

## 8. Project Files
- `Raw_Data.csv` – Original dataset before cleaning.
- `Cleaned_Data.xlsx` – Dataset after cleaning.

## 9. Conclusion
This project provided hands-on experience in identifying data quality issues and performing data cleaning using Microsoft Excel. It demonstrates the importance of preparing accurate and consistent data before performing further analysis.
