# VirtualWorks Task 1 — Data Cleaning & Structural Validation

Dataset source: VirtualWorks practice dataset `retail_orders_raw.csv`, supplied in the Task 1 project ZIP. The source README states the data is synthetic.

## Deliverables
- `VirtualWorks_Task1_Cleaning_Submission.xlsx`: Raw Data, Clean Data, Cleaning Log, Raw Profile, Data Dictionary and Validation tabs.
- `Data_Cleaning_Structural_Validation.ipynb`: notebook for the workflow.
- `retail_orders_raw.csv`: original source copy.
- `retail_orders_cleaned.csv`: cleaned dataset.
- `cleaning_log.csv`: transformation log with row counts.
- `raw_data_profile.csv`: initial profiling summary.

## Key decisions
- Removed exact duplicate rows only.
- Kept conflicting order records and disambiguated reused order IDs with a DUP suffix.
- Parsed slash dates as day/month/year per the data dictionary.
- Standardized known city aliases, category labels, payment methods and delivery statuses.
- Converted prices to numeric INR and discounts to decimal fractions.
- Did not invent missing prices or discounts; impossible quantities and invalid ratings were flagged as missing.
- Filled state only where a canonical city unambiguously identified it.

Open the workbook for the complete log and validation results. The raw data tab preserves original values for comparison.
