# Performalytics — Retail Client Data Analysis
### SQL-Driven Business Intelligence | Skills Challenge Submission

---

## Project Overview

End-to-end exploratory data analysis and business intelligence report for a retail client dataset provided by **Performalytics** as part of their Client Insight Analyst skills challenge.

The analysis covers **250,226 transactions** across **17 variables** from January 2022 to May 2023, focusing on seasonality patterns, product performance, customer behaviour, and actionable marketing insights.

---

## Tools & Stack

| Tool | Purpose | Why chosen |
|---|---|---|
| **Python** | Data analysis & visualisation | Pandas + Matplotlib ecosystem; transparent, reproducible audit trail |
| **Google Colab** | Development environment | Native Google Drive integration, zero setup, GPU/TPU available if needed |
| **Pandas** | Data manipulation & cleaning | Handles 250K+ rows efficiently on CPU — no GPU needed for this scale |
| **Matplotlib** | Chart generation | Fine-grained control over dual-axis seasonality chart |
| **openpyxl** | Excel file reading | Direct .xlsx ingestion without format conversion |

> **Note on GPU/TPU:** Google Colab provides access to GPU and TPU runtimes. For this analysis, the standard CPU runtime was used throughout — Pandas operations on 250K rows run in seconds on CPU, and adding GPU compute would have been over-engineering a task that didn't require it.

---

## Dataset

| Property | Value |
|---|---|
| Source | Performalytics retail client (anonymised) |
| Rows | 250,226 transactions |
| Columns | 17 |
| Date range | January 2022 – May 2023 |
| Category | Guitar instruments & accessories |

> **Data not included in this repo.** The source Excel file contains client data and is not committed. To run the notebook, place the file at:
> ```
> /content/drive/MyDrive/Performalytics Client Data - Skills Challenge.xlsx
> ```

---

## Analysis Structure

### 1. Data Quality Assessment
- Shape, dtypes, and column inventory
- Null value detection and treatment decisions
- Descriptive statistics across all numeric columns
- Outlier detection using IQR method with business-context treatment logic

**Key data quality decisions:**
- `ga:sourceMedium` (66.3% null) — **not imputed**; missing = in-store transaction with no digital tracking, not random gap
- `Delivery Net` (18.8% null) — **filled with 0**; null = no delivery charge (in-store purchase)
- `Paid Gross` / `Paid Net` outliers (10%) — **kept as-is**; high-value orders (e.g. £5,000 guitars) are real transactions, not errors

### 2. Seasonality Analysis
- Monthly revenue aggregation (Jan 2022 – May 2023)
- Average Order Value (AOV) trend over time
- Dual-axis chart with annotated key events

**Key findings:**
- December peak: £3.84m (Christmas purchases)
- January secondary peak: £3.5m (gift card redemptions)
- November bump: Black Friday effect
- AOV grew steadily from ~£280 → ~£340 throughout the period

### 3. Product Analysis
- Best-selling product by units: **Ernie Ball Regular Slinky 10-46**
- Total units sold: **3,965**
- Average cost: **£10.03**

### 4. Customer Behaviour
- Total unique customers: **96,667**
- Repeat customers: **27,331 (28.3%)**
- Single-purchase customers: **69,336 (71.7%)**
- Average days between repeat purchases: **41 days**

---

## Key Outputs

| File | Description |
|---|---|
| `Performalytics_Client_Data_Skills_Challenge.ipynb` | Full analysis notebook with EDA, cleaning, charts, and findings |
| `seasonality_anlaysis_.png` | Dual-axis seasonality chart (Revenue + AOV, Jan 2022 – May 2023) |
| `Performalytics_Skills_Challenge.docx` | Client-ready Word document with chart, written answers, and methodology |

---

## Seasonality Chart

![Monthly Revenue & AOV Seasonality Analysis](seasonality_anlaysis_.png)

---

## Further Analysis (Given More Data)

Areas that would add significant value with additional data fields or access:

1. **Return & refund rates by product** — high volume ≠ high satisfaction
2. **Complete marketing attribution** — ga:sourceMedium is 66% null (in-store gap); available online data shows email converting at 34% vs social at 7%
3. **Geographic performance** — UK Region and Postcode District columns present but unexplored
4. **Seasonal product mix** — do the same products drive December and summer revenue, or completely different baskets?
5. **Customer Lifetime Value modelling** — 28.3% repeat rate + 41-day average gap makes basic LTV segmentation viable

---

## How to Run

1. Open `Performalytics_Client_Data_Skills_Challenge.ipynb` in Google Colab
2. Mount your Google Drive when prompted
3. Place the source Excel file at the path specified in Cell 2
4. Run all cells in order

**Dependencies** (all available by default in Colab):
```
pandas
matplotlib
openpyxl
warnings
```

---

## Author

**Pratikraj Mugade**
MSc Data Science, Kingston University (Distinction, 2025)

[LinkedIn](https://www.linkedin.com/in/pratikraj-mugade/) · [GitHub](https://github.com/Patric-1613) · [Portfolio](https://patric-1613.github.io/My_portfolio/)
