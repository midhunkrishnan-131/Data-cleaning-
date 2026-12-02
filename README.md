# Data Cleaning Project

An end-to-end tabular data cleaning, outlier analysis, and reshaping pipeline built with **pandas** and **NumPy** on a raw sales dataset (`messy_sales.csv`).

## Pipeline Overview

[`data-cleaning-project/cleaning.py`](data-cleaning-project/cleaning.py) executes a 10-step cleaning workflow:

1. **Load Raw Data:** Reads `messy_sales.csv` (16 rows, 8 columns).
2. **Standardize Missing Placeholders:** Converts `"unknown"`, `"not available"`, and empty strings to `pd.NA`, and adds an `age_was_missing` indicator column before imputation.
3. **Missingness Profile:** Prints missing value counts and percentages per column.
4. **Deduplication:** Identifies repeated `order_id`s and drops exact duplicate rows (reducing 16 rows to 15).
5. **Type Coercion & Parsing:** Converts `age` to numeric, strips currency symbols (`₹`, commas, whitespace) from `amount`, and parses `order_date` with `errors="coerce"` (flagging invalid dates like `2026-02-30` as `NaT`).
6. **Categorical Normalization:** Applies `.str.strip().str.title()` on `city`, consolidating 6 inconsistent variants down to 4 clean city names.
7. **Outlier Detection:** Compares **IQR** (`1.5 * IQR`) and **Z-score** (`|z| > 3`) methods on `age` and `amount`.
8. **Domain Validation & Imputation:** Marks implausible ages (`> 120`, such as `150`) as missing and applies median imputation to `age` and `amount` while preserving legitimate high-value sales (`50000`, `200000`).
9. **Pivot Summary:** Generates a city × category sales summary using `pivot_table()`.
10. **Reshape & Export:** Melts `age` and `amount` into long format and exports `cleaned_sales.csv` and `sales_long.csv` without mutating the source CSV.

## Repository Structure

```text
data-cleaning-project/
├── cleaning.py         # End-to-end pandas cleaning & reshaping script
├── messy_sales.csv     # Raw input dataset (16 rows × 8 columns)
├── cleaned_sales.csv   # Cleaned output dataset (15 rows × 9 columns)
├── sales_long.csv      # Melted long-format output
└── CLEANING_LOG.md     # Detailed decision log & missing-data methodology
```

## How to Run

```bash
pip install pandas numpy
cd data-cleaning-project
python cleaning.py
```

See [`data-cleaning-project/CLEANING_LOG.md`](data-cleaning-project/CLEANING_LOG.md) for the full audit trail and outlier/imputation rationale.
