# Pandas Case Study: Multi-Format Sales Analysis

End-to-end data analysis in **Python + pandas** on a retailer's sales data (one sale per day, Jan 2023 – May 2024), delivered as **five exports in five formats** plus a **broken partial export**. I validated the files against each other, repaired the broken one without guessing, analysed revenue drivers, and wrote a short brief for a manager.

![Monthly revenue](outputs/monthly_revenue.png)

## Key findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | The business is growing | Jan–Apr 2024 revenue up **8.7%** on Jan–Apr 2023 ($5.45M vs $5.02M); Q1 up 6.6% |
| 2 | Discounts don't buy volume | ~50 units per order in every discount band, correlation −0.005; average revenue per order falls 25% from the 0–10% band to the 20–30% band; $3.92M (15.2% of gross) given away |
| 3 | West is the weakest region | Fewest orders (113) and lowest average order ($41,667); West + Headphones is the lowest region–product pair ($0.70M) |
| 4 | Two columns aren't trustworthy | Every product appears in every category; every product's price spans ~$50 to $2,000 |

**Recommendations:** cap routine discounts at 10% and test deeper ones in a controlled way; focus next quarter's sales effort on the West region.

## What the project covers

| Level | Skill | pandas used |
|---|---|---|
| 1 | Loading CSV, pipe-delimited TXT, JSON, Excel and HTML | `read_csv(sep=)`, `read_json`, `read_excel`, `read_html` |
| 2 | **Validating exports against each other** | `.equals`, `isna`, `np.isclose` (float noise: `0.30000000000000004`) |
| 3 | Profiling | `info`, `describe`, `nunique`, `.dt` accessor |
| 4 | Reverse-engineering a derived column | vectorised arithmetic: `Revenue = Units × Price × (1 − Discount)` |
| 5 | **Repairing a broken file** | `to_datetime(format="%d/%m/%Y")`, algebraic imputation, `merge(how="left")` |
| 6 | Filtering | boolean masks, `&`, `nlargest` |
| 7 | Aggregation | `groupby` + named `agg` |
| 8 | Time analysis | `dt.to_period("M")`, the month-without-year trap, partial-period handling |
| 9 | Two-way summaries | `pivot_table`, `crosstab` |
| 10 | Business question: do discounts work? | `pd.cut`, `corr` |
| 11 | Data-quality audit | `crosstab` to expose an unreliable column |

### Highlights
- **Data validation:** the Excel export had 13 rows with blanks (3 missing `Units_Sold`, 10 missing `Unit_Price`), and the JSON export stored 0.3 as `0.30000000000000004`.
- **Data repair:** `Sales_50.csv` (268 rows, dd/mm/yyyy dates) had 21 missing prices and 13 missing discounts. Using the Revenue formula I rebuilt **19 prices and 11 discounts exactly**; a left join filled the last 2 rows. Every repaired value was verified against the master file.
- **Avoiding a common trap:** grouping by the `Month` column reports January as $2.70M because it adds two Januaries together; the real January 2023 figure is $1.48M.

![Revenue by region](outputs/revenue_by_region.png)

## Repository structure
```
├── data/                          raw files (csv, txt, json, xlsx, html, Sales_50.csv)
├── outputs/                       cleaned files and charts
│   ├── Sales_50_clean.csv
│   ├── sales_clean.xlsx
│   ├── monthly_revenue.png
│   └── revenue_by_region.png
├── sales_case_study.ipynb         full solution with outputs
├── practice_blank.ipynb           blank exercise version
└── Pandas Sales Case Study.docx   case study brief and exercises
```

## Run it
```bash
pip install pandas numpy openpyxl lxml matplotlib
jupyter notebook sales_case_study.ipynb
```

**Note:** the dataset is synthetic practice data; the data-quality audit (Level 11) documents why.

---
**Md Sojol Hossain** · Data Analyst · Sydney
[GitHub](https://github.com/sojol-hossain-data) · [All pandas projects](https://github.com/sojol-hossain-data/pandas)
