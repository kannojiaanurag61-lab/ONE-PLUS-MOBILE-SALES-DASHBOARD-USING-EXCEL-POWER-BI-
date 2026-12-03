# Mobile Sales Analytics (Oct 2021 – Oct 2024)

A Power BI project analysing 3,835 mobile handset sales transactions across Apple, Samsung, OnePlus, Vivo and Xiaomi in India. It includes the raw dataset, an interactive dashboard, and a static PDF summary report.

## Project Contents

| File | Description |
|---|---|
| `Mobile_Sales_Data.xlsx` | Source dataset (`Sheet1`: 3,835 rows × 14 columns; `Sheet2`: a short city list) |
| `ONE_PLUS_DASHBOARD.pbix` | Power BI report and data model (open with Power BI Desktop) |
| `Mobile_Sales_Report.pdf` | 11-page static report generated from the data model, with linked table of contents and bookmarks |

## Data Dictionary (`Sheet1`)

| Column | Type | Description |
|---|---|---|
| Transaction ID | Integer | Unique transaction identifier |
| Day / Month / Year | Integer | Date components of the sale |
| Day Name | Text | Day of the week |
| Brand | Text | Apple, Samsung, OnePlus, Vivo, Xiaomi |
| Units Sold | Integer | Handsets sold in the transaction |
| Price Per Unit | Decimal | Unit price in ₹ |
| Customer Name | Text | Buyer name |
| Customer Age | Integer | Buyer age |
| City | Text | City of sale |
| Payment Method | Text | UPI, Cash, Credit Card, Debit Card |
| Customer Ratings | Integer | Rating from 1 to 5 |
| Mobile Model | Text | Handset model (e.g. iPhone SE, OnePlus Nord, Galaxy S21) |

## Measures (DAX)

| Measure | Definition |
|---|---|
| Total Sales | `SUMX(Sheet1, Units Sold × Price Per Unit)` |
| Total Quantity | `SUM(Units Sold)` |
| Transactions | `COUNTROWS(Sheet1)` |
| Average | `AVERAGE(Units Sold)` |

The dashboard includes a **Date (Month)** slicer.

## Headline Results

- **Total sales:** ₹76.92 Cr (₹769,204,988)
- **Units sold:** 19,150 across 3,835 transactions (about 4.99 units per order)
- **Average customer rating:** 3.69 / 5
- **Brands:** Apple (₹16.2 Cr) and Samsung (₹16.0 Cr) lead, with OnePlus, Vivo and Xiaomi close behind
- **Geography:** Delhi (₹20.4 Cr) and Mumbai (₹12.7 Cr) dominate; the remaining cities are each around ₹2.3–3.1 Cr
- **Payments:** Evenly split, with UPI slightly ahead at about 26%
- **Ratings:** 5-star is the most common (1,488 transactions)

The PDF report covers these areas in sections: Executive Summary, Sales Trend, Geographic Performance, Brand & Model Performance, Payment & Ratings, Top Customers, and Appendix.

## How to Use

1. **Dashboard:** Open `ONE_PLUS_DASHBOARD.pbix` in Power BI Desktop (Windows). Use the month slicer to filter the visuals.
2. **Report:** Open `Mobile_Sales_Report.pdf` in any PDF viewer. Use the contents page or bookmark panel to jump between sections.
3. **Raw data:** Open `Mobile_Sales_Data.xlsx` in Excel, or load it with pandas:
   ```python
   import pandas as pd
   df = pd.read_excel("Mobile_Sales_Data.xlsx", sheet_name="Sheet1")
   df["Total Sales"] = df["Units Sold"] * df["Price Per Unit"]
   ```

## Data Notes and Caveats

- **Inconsistent `Day Name` values:** the column mixes abbreviated and full names (e.g. `Sat` and `Saturday`). Standardise these before grouping by weekday.
- **Partial final month:** October 2024 contains far fewer transactions than other months, so the sharp drop at the end of the monthly trend chart reflects incomplete data, not a real decline.
- **Currency:** all values are in Indian Rupees (₹); the report shows large figures in Crore (1 Cr = 10 million).
- **Single-table model:** the data model is one flat table (`Sheet1`), so there are no separate dimension tables.
- **Static PDF:** the PDF cannot reproduce Power BI's live cross-filtering or drill-through; use the `.pbix` file for interactive exploration.

## Possible Next Steps

- Add a date table and time-intelligence measures (YoY, MoM growth)
- Analyse revenue by customer age group
- Investigate why Delhi and Mumbai account for over 40% of sales
- Compare average selling price and ratings per model
- 
