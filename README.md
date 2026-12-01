# Market Data Cleaning

<!-- One sentence: what this does and why anyone should care. -->
Cleans 1M+ UK online-retail transactions (2009–2011) into a trusted sales table for revenue and product analysis.

## The problem
- Data split across two Excel sheets that overlap (22,523 duplicated rows)
- 4,275 rows with no description, all priced at £0 (inventory adjustments)
- ~23% of rows with no Customer ID
- Bad-debt accounting entries, £0 warehouse write-offs, test products and fee/postage lines mixed in with sales
- 11,802 exact duplicate row
- TODO

## Data
- Source: [Online Retail II, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- UK-based online gift retailer, transactions Dec 2009 – Dec 2011
- Rows / columns (raw): 1,067,371 / 8
- Raw data is not committed. Download `online_retail_II.xlsx` into `data/raw/`.

## What I did
| Issue | Fix | Rows affected |
|---|---|---|
| Two yearly excel sheets with overlapping data| got rid of overlapping data and combined with pd.concat| 1044848 total|
| Missing description; all priced at 0 (not sales)| Dropped | 4275
| Inconsistent column names (spaces, CamelCase) | Converted to snake_case | all 8 columns |
| Customer Id row| changed float to nullable int64 | 0 |
| Missing Customer ID (~23%, likely guest checkouts) | Kept for revenue analysis; created is_guest column | 243,007 |
| Removed 'Adjust bad debt' descriptions| Dropped | 6 (net -147.6k)|
| Removed price ==0| Dropped | 1749 |
| Cancellations (invoices that start with C)| Flagged as is_cancelled | 19165 |
| Test products and manual adjustments| Dropped | 80 |
| Non-products with revenue | Flagged as non_product | 5672
| Exact duplicate rows  | Dropped. Could be repeat scans or system duplicates; source doesn't say| 11,802 (£54.2k, 0.28% of revenue) |


## Results
- Rows 1,067,371 raw -> 1,026,935 clean
- Gross product revenue: £ 19.64M | Net of Cancellations £ 18.93M
- Cancellation rate: 1.86%
- Guest share of rows: 22.32% (Kept for revenue analysis)
- Unique products: 4896
- Unique customers: 5852
- ![Monthly Revenue](images/monthly_revenue.png)
- *December 2011 is a partial month only until Dec 9th

## How to run
```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
Then open `notebooks/01_explore.ipynb` and Run All
```

## Project layout
```
data/raw/         original download (gitignored)
data/processed/   cleaned output (gitignored)
notebooks/        exploration
src/              cleaning functions
tests/            pytest checks on the cleaned data
```

## What I'd do next
- RFM customer segmentation (recency, frequency, monetary)
- Match cancellations to their original invoices
- Roll up revenue by region
- Move cleaning steps into `src/clean.py` with pytest tests
