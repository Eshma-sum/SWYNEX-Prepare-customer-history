# Task 01: Prepare Customer History

## Project Overview

This project focuses on inspecting, validating, and preparing a synthetic customer dataset for further analysis.

The dataset contains customer information, including tenure, monthly charges, support tickets, contract types, and churn status.

The main objective was to examine the customer records, validate data quality, split the dataset into training and testing groups, and encode categorical contract data without data leakage.

## Input Files

- `practice-data.csv`: Original synthetic customer dataset used for this task.
- `data-dictionary.csv`: Provides descriptions of the dataset columns and their meanings.

## Tools and Libraries

- Python
- Pandas: Data inspection, manipulation, and preparation.
- NumPy: Handling missing values.
- Scikit-learn: Group-based train-test splitting and one-hot encoding.
- Matplotlib and Seaborn: Data visualization libraries imported during initial exploration.

## Data Inspection and Validation

The original dataset contained 160 records and 6 columns.

The following checks were performed:

- Inspected dataset dimensions, column names, and data types.
- Checked for missing values and duplicate records.
- Examined customer ID distribution and repeated customer records.
- Inspected numerical columns and contract categories.
- Checked the distribution of churn values.
- Created a validation function to detect missing values, invalid contract types, and invalid churn values.

The dataset contained no missing values or exact duplicate records during the initial inspection.

## Customer Grouping and Train-Test Split

The dataset contained 8 unique customer IDs, with 20 records for each customer.

A GroupShuffleSplit method from scikit-learn was used to divide the data into training and testing sets.

- Grouping column: `customer_id`
- Test size: 25%
- Random state: 42
- Training records: 120
- Testing records: 40
- Training customers: 6
- Testing customers: 2

The split was performed by customer ID to ensure that records belonging to the same customer did not appear in both datasets.

The overlap check confirmed that no customer IDs were shared between the training and testing sets.

Since the dataset does not contain timestamps, the chronological order of customer records could not be established.

## Categorical Encoding

The `contract` column contained three categories:

- Monthly
- Annual
- Quarterly

One-hot encoding was applied using scikit-learn's OneHotEncoder.

The encoder was fitted only on the training dataset and then used to transform the testing dataset to prevent data leakage.

The original `contract` column was replaced with three binary columns:

- `contract_Annual`
- `contract_Monthly`
- `contract_Quarterly`

The `customer_id` column was retained for customer grouping and identification, while `churn` was retained as the target variable.

## Output Files

The following prepared datasets were generated:

- `customer-history-train.csv`: Prepared training dataset containing 120 records.
- `customer-history-test.csv`: Prepared testing dataset containing 40 records.

Both datasets contain the encoded contract columns and retain the original customer and churn information.

## Assumptions and Limitations

- The provided dataset was treated as synthetic practice data.
- Each customer ID was treated as a group when splitting the dataset.
- No chronological order was assumed because the dataset does not contain timestamps.
- The dataset contains only 8 unique customers, so the training and testing groups are limited in size.
- The prepared datasets are intended for further analysis and modeling. No predictive model was trained as part of this task.