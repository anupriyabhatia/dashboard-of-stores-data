# dashboard-of-stores-data
# # City Sales & Store Performance Dashboard

A pandas-based notebook that combines store, employee, and sales data to build a summary dashboard of total square footage, employee counts, and revenue **by city**.

> Originally built as a Google Colab notebook (`simple-dashboardpython.ipynb`).

## Overview

The notebook loads three raw datasets, joins them on `Store`, aggregates each to the city level, and merges the results into a single summary table. Cities with only one store are then filtered out, leaving a dashboard focused on multi-store cities.

## Data Requirements

The notebook expects three CSV files in the working directory:

| File | Key columns (as seen in the notebook) |
|---|---|
| `tSales.csv` | `salesID`, `Store`, `Brand`, `SalesQuantity`, `SalesPrice`, `SalesDate`, `ExciseTax` |
| `tStores.csv` | `Store`, `City`, `County`, `SqFt` |
| `tEmployees.csv` | `emplID`, `FirstName`, `LastName`, `Store`, `Title` |

**Notes / things to verify before relying on this data:**
- I'm not fully certain what the `ExciseTax` column represents — the values shown (e.g. `0.`, `1.`) look like they could be a flag or a tax amount, but the notebook doesn't define it, so you may want to check the data dictionary.
- At least one store (`Store 81`) has missing `City`/`County` values (`NaN`) in `tStores.csv`. Rows joined on this store will have a missing `City` and get dropped from the city-level aggregations.
- Some employees have `Store = 0`. The notebook doesn't clarify what this represents (e.g. corporate/HQ staff vs. a data issue) — worth confirming before drawing conclusions from employee counts per city.

## Requirements

```
pandas
numpy
```

Install with:
```bash
pip install pandas numpy
```

## What the Notebook Does

1. **Load data** — reads `tEmployees.csv`, `tSales.csv`, `tStores.csv` into DataFrames.
2. **Store-level aggregation by city** — groups `tStores` by `City` to compute:
   - `totalSqFt` — sum of store square footage
   - `numStores` — count of stores
3. **Employee counts by city** — merges `tEmployees` with `tStores` (on `Store`) to attach each employee's city, then groups by `City` to compute `totalEmployees`.
4. **Revenue by city** — merges `tSales` with `tStores` (on `Store`) to attach each sale's city, computes `revenue = SalesPrice * SalesQuantity`, then groups by `City` to compute `totalRevenue`.
5. **Combine into a dashboard** — left-merges the three city-level summaries (`cityStores`, `cityEmployees`, `cityRevenue`) into one `dashboard` DataFrame.
6. **Filter** — keeps only cities where `numStores > 1`.

## Output

A single DataFrame, `dashboard`, indexed by `City`, with columns:

| Column | Description |
|---|---|
| `totalSqFt` | Total retail square footage across all stores in the city |
| `numStores` | Number of stores in the city |
| `totalEmployees` | Number of employees across all stores in the city |
| `totalRevenue` | Sum of `SalesPrice × SalesQuantity` across all sales in the city |

The notebook only **displays** this final table — it isn't currently written out to a file. If you want a persisted output, you'd need to add something like `dashboard.to_csv('dashboard.csv')` at the end.

## Usage

1. Place `tEmployees.csv`, `tSales.csv`, and `tStores.csv` in the same directory as the notebook (or update the file paths).
2. Run the notebook top to bottom in Jupyter, Google Colab, or a local Python environment.
3. The final cell displays the filtered `dashboard` table.


