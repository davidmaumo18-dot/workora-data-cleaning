# Customer Data Cleaning and Validation

Task 1 of my Workora Data Analytics internship. I cleaned a made-up
telecom customer dataset (ZephyrLink) using Python and Pandas.

## Result
- Raw data: 4,038 rows, 18 columns
- Clean data: 4,000 rows, 18 columns, one row per customer

## What I fixed
- Standardized column headers and removed extra spaces
- Unified spellings for contract, payment, gender, city, state and Yes/No columns
- Converted charges from text (with "Rs." and "INR") to numbers
- Converted four signup date formats into one
- Removed 30 exact duplicates and 8 repeated customer IDs
- Corrected 4 monthly charges that were 100 times too high
- Rebuilt 5 impossible tenure values from the dates
- Removed 3 placeholder data usage values (9999)
- Handled missing values

## Assumptions
- For repeated IDs with different details, I kept the first record.
- For active customers, tenure is counted up to 30 November 2026.

## Gaps left on purpose
- 12 total charges are unknown
- 3 data usage values are blank
- Churn date is blank for active customers, and for 2 churned customers

## Files
- `Task1_Data_Cleaning.ipynb`: the cleaning code
- `zephyrlink_customers_raw.csv`: original data
- `zephyrlink_customers_clean.csv`: cleaned data
- `3-cleaning-log.docx`: record of each decision

**Maumo David**
