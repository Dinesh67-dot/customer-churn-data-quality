# Customer Churn — Data Quality & Exploratory Analysis

This repository contains the debugged, reproducible project package for the EdVyro Data Quality and Exploratory Analysis task.

## Project files
- `customer_churn_project_debugged.zip` — complete project package, including the notebook, Python analysis script, requirements, data dictionary, README, and smoke-test record.
- The ZIP can be downloaded and extracted to run the project locally.

## Run the project
1. Extract the ZIP.
2. Install dependencies: `pip install -r requirements.txt`
3. Place the supplied EdVyro CSV at `data/customer_churn_raw.csv` if the automatic download is unavailable.
4. Run `python analysis.py`, or open `customer_churn_analysis.ipynb` and run all cells.

## Data source and verification status
Expected source: https://edvyro.in/datasets/customer_churn_sample.csv

The analysis does not silently substitute a different dataset. An optional IBM Telco sample can only be enabled explicitly and must be identified as a different source.

The Python script passed syntax compilation, the notebook passed JSON parsing, and a 5-row local fixture passed the end-to-end smoke test. **The official EdVyro dataset has not yet been processed in this environment**, because the dataset download was unavailable. Therefore this repository does not claim to contain the official cleaned CSV, task-specific statistics, or final findings yet.

## Cleaning approach
- Trim column names and text values.
- Convert total charges to numeric.
- Set missing total charges to zero only for zero-tenure records.
- Impute remaining numeric missing values with the median and categorical missing values with `Unknown`.
- Remove exact duplicates and duplicate customer IDs, retaining the first record.
- Flag IQR outliers for review rather than deleting potentially valid customers.
- Run validation checks after cleaning.

See the project notebook and `TEST_RESULTS.md` inside the ZIP for details.
