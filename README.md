# Customer History Preparation – Customer Churn Analysis

## Project Overview

This project is part of Task 01 of the SWYNEX Technologies Data Science Internship.

The objective is to prepare a simulated customer churn dataset for further analysis by inspecting data quality, handling categorical variables, validating inputs, and preparing a train-test split.

The dataset is fictional and provided for practice purposes. It does not represent a real client engagement.

## Dataset Information

The supplied dataset contains 160 records and 6 columns.

| Column | Description |
|---|---|
| `customer_id` | Synthetic customer identifier |
| `tenure_months` | Customer tenure in months |
| `monthly_charge` | Monthly customer charge |
| `tickets` | Number of support tickets |
| `contract` | Contract type |
| `churn` | Churn indicator (0 or 1) |

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Workflow

### 1. Data Inspection

- Loaded the supplied practice dataset and data dictionary.
- Examined dataset dimensions, column names, and data types.
- Inspected missing values and duplicate records.
- Investigated repeated customer identifiers.

### 2. Data Preparation

- Preserved `customer_id` as a string because it is an identifier rather than a numerical measurement.
- Checked the categorical values in the `contract` column.
- Prepared the dataset for categorical encoding.
- Used OneHotEncoder to encode contract types.

### 3. Train-Test Split

- Prepared training and testing datasets using GroupShuffleSplit.
- Used `customer_id` as the grouping variable to prevent the same identifier from appearing in both datasets.
- Checked the resulting row counts and customer ID overlap.

### 4. Validation

Implemented validation checks to test different input conditions:

- Normal dataset.
- Empty dataset.
- Dataset containing missing values.
- Dataset containing an invalid contract category.

Expected and observed results were recorded to verify the validation process.

## Assumptions and Limitations

- The supplied dataset is synthetic and intended for practice.
- The data dictionary describes `customer_id` as a synthetic identifier but does not clarify the meaning of repeated IDs.
- For the current split plan, records sharing the same identifier are kept together to avoid potential overlap between training and testing datasets.
- This grouping decision is a working assumption, not confirmation that repeated records belong to the same real-world customer.
- The project focuses on data preparation and validation, not churn prediction or model development.

## Project Files

| File | Description |
|---|---|
| `practice-data.csv` | Original supplied dataset |
| `data-dictionary.csv` | Dataset field descriptions |
| `validation-template.csv` | Supplied validation template |
| `customer_history_preparation.ipynb` | Jupyter Notebook containing the preparation workflow |
| `practice-data-working-copy.csv` | Working copy of the original dataset |
| `customer-history-clean.csv` | Prepared dataset |
| `customer-history-train.csv` | Training dataset |
| `customer-history-test.csv` | Testing dataset |

*Adjust the output filenames in this section if your notebook uses different names.*

## Expected Outcome

A cleaned and validated dataset, separate training and testing files, a documented split plan, and evidence of validation tests.
