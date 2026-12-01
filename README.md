# Task 1: Data Cleaning & Preprocessing (Titanic Dataset)

## Problem Statement
Raw real-world datasets often contain missing values, duplicate entries, inconsistent column names, and incorrect data types. The goal of this task is to clean and preprocess the Titanic dataset so it is ready for analysis and modeling.

## Dataset Details
- **Source:** Titanic Dataset
- **Original Shape:** 891 rows, 12 columns
- **Cleaned Output:** `titanic_cleaned.csv`

## Approach
1. **Duplicate Check:** Verified that there were 0 duplicate rows.
2. **Handling Missing Values:**
   - Filled missing `Age` values (177) using the median.
   - Filled missing `Embarked` values (2) using the mode.
   - Dropped the `Cabin` column (687 missing values).
3. **Data Types & Column Renaming:** Converted `Age` to integer, converted `Survived` and `Pclass` to categorical, and renamed columns into clean snake_case.

## Results
- All missing values were handled cleanly and the cleaned dataset was exported as `titanic_cleaned.csv`.
