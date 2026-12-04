
# SWYNEX – Clean Transaction Records

## 1. Project Overview
This project focuses on cleaning and validating a simulated retail transaction dataset using Python. The objective is to improve data quality, handle inconsistencies, remove duplicate records, and prepare a reliable dataset for further business analysis.

**Note:** This is a fictional retail practice project, not a real client engagement.

## 2. Project Objectives
- Identify and remove exact duplicate records.
- Handle missing values and invalid dates.
- Standardize category labels.
- Separate invalid records for review.
- Calculate sales amount.
- Perform data validation and reconciliation.

## 3. Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook
- Microsoft Excel
- CSV Data Handling

## 4. Dataset Information
The original dataset contains 525 transaction records and 8 fields.

Key fields include:
- order_id
- date
- region
- category
- quantity
- unit_price
- unit_cost
- returned

## 5. Data Cleaning Process
1. Inspected missing values and duplicate records.
2. Removed exact full-row duplicates.
3. Parsed dates using YYYY-MM-DD format.
4. Standardized category names.
5. Quarantined records with invalid dates or missing unit prices.
6. Calculated sales_amount using quantity × unit_price.
7. Assigned zero sales amount to returned transactions.
8. Validated and reconciled the final records.

## 6. Project Results

| Metric | Records |
|---|---:|
| Original Records | 525 |
| Exact Duplicates Removed | 25 |
| Clean Records Retained | 483 |
| Quarantined Records | 17 |

**Data Reconciliation:**

483 + 17 + 25 = 525

## 7. Project Files
- `clean_transactions.py` – Python data cleaning script
- `data_cleaning.ipynb` – Jupyter Notebook
- `retail-sales-raw.csv` – Original dataset
- `retail-sales-cleaned.csv` – Cleaned dataset
- `quarantined-records.csv` – Excluded records with reasons
- `data-quality-log.csv` – Data quality report
- `validation-results.csv` – Validation results
- `data-dictionary.xlsx` – Dataset field definitions

## 8. How to Run the Project

Install the required libraries:

```bash
pip install pandas numpy
```

Run the Python script:

```bash
python clean_transactions.py retail-sales-raw.csv
```

## 9. Key Learning Outcomes
- Practical data cleaning using Python.
- Handling missing and invalid data.
- Data quality assessment.
- Data validation and reconciliation.
- Preparing structured datasets for analysis.

## 10. Conclusion
This project demonstrates a practical approach to cleaning and validating retail transaction data using Python. It strengthened my understanding of data preprocessing, data quality management, and analytical workflows.
