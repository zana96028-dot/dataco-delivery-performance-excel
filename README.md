# Delivery Performance Analysis — DataCo Supply Chain (Excel Dashboard)

An end-to-end business analysis of late deliveries in a global e-commerce supply chain, built entirely in **Excel for Mac** with **Power Query**, PivotTables, PivotCharts and slicers.

![Dashboard](images/dashboard.png)

![Slicer demo](images/slicer_demo.gif)

---

## Business questions

1. **Where do delays happen?** Which service levels, markets, regions and product categories are most likely to arrive late?
2. **How much is at stake?** How much revenue and profit is tied to late orders?
3. **Do delays hurt the business?** Are customers whose first order arrived late less likely to buy again?

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Service level drives delays.** | First Class is late **100%** of the time; Second Class **79.9%**; Same Day 47.8%; Standard 39.9%. |
| 2 | **The promises, not single orders, are the problem.** | First Class promises 1 day but always takes 2. Second Class promises 2 days but takes **4, the same as Standard Class**. |
| 3 | **Delays are systemic, not local.** | The late rate stays near **57%** across all 33 months, all 5 markets (56.5%–57.5%), all 6 departments (57.2%–58.0%) and the top 8 categories (56.9%–57.4%). |
| 4 | **$16.8M (57.2%) of sales are exposed to delays.** | Late orders also carry $1.98M (56.0%) of profit, so late and on-time orders have similar value. |
| 5 | **No measurable impact on repeat purchases.** | Within each service level, customers whose first order was late repeat at the same rate as on-time customers (gap below 1 percentage point). |

## Recommendations

- **Reset the First Class promise to 2 days**, or fix the fulfillment process behind it. Today every First Class order breaks its promise.
- **Review Second Class pricing and positioning.** Customers pay for a faster service but receive Standard Class speed.
- **Focus on service-level processes, not regions.** Geography and product mix do not explain the delays.
- **Start tracking NPS and complaints.** The data shows no repeat-purchase impact, but it has no satisfaction metrics, so the customer cost of delays cannot be measured yet.

---

## Dataset

- **Source:** [DataCo Smart Supply Chain for Big Data Analysis (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
- **Raw file:** `DataCoSupplyChainDataset.csv`, 180,519 rows × 53 columns, one row per **order item**
- The raw CSV (about 91 MB) is not included in this repository. Download it from Kaggle to refresh the queries.

## Tools

| Tool | Used for |
|---|---|
| Power Query (Excel for Mac) | Import, cleaning, filtering, grouping to order and customer level |
| Excel formulas | Data-quality checks and KPI definitions (`COUNTIFS`, `SUMIFS`, `UNIQUE`, `GETPIVOTDATA`) |
| PivotTables and PivotCharts | All analysis tables and dashboard charts |
| Slicers | Interactive filtering by Market and Customer Segment |

**Why Excel and Power Query instead of Python?** Business and operations teams can refresh and filter this report without a coding environment: the whole pipeline re-runs with one click on **Refresh All**.

---

## Data pipeline

```
DataCoSupplyChainDataset.csv
        │  Power Query: encoding fix, column selection, renaming, date parsing, calculated columns
        ▼
Raw table (180,519 item rows)          ← used only for data-quality checks
        │  Filter: remove canceled / suspected-fraud orders, keep Jan 2015 – Sep 2017
        ▼
Items_Clean (164,572 item rows)        ← category and department analysis
        │  Group by Order Id
        ▼
Orders_Clean (54,854 orders)           ← service level, market, monthly trend, KPIs, dashboard
        │  Group by Customer Id
        ▼
Customers (12,296 customers)           ← repeat-purchase analysis
```

### Cleaning steps

1. **Encoding:** imported with Windows-1252 so that Spanish place names (México, Perú) display correctly.
2. **Column selection:** kept 26 of 53 columns. Removed customer PII (email, name, password, street), unused fields (latitude, longitude, product image and description) and duplicate columns (for example `Benefit per order` = `Order Profit Per Order`).
3. **Renaming:** clear, short names such as `Ship Days Actual`, `Net Sales` and `Item Profit`. `Order Profit Per Order` was renamed `Item Profit` because it is stored at item level.
4. **Date parsing:** order and shipping dates are in US format (`M/D/YYYY`) and were parsed with the English (United States) locale.
5. **Calculated columns:** `Delay Days` = actual − scheduled shipping days; `Order Month` = first day of the order month; `Is Late` = 1 if `Delivery Status` is "Late delivery".

### Data-quality checks

| Check | Result | Decision |
|---|---|---|
| Duplicate rows | 180,519 rows = 180,519 unique `Order Item Id` | No duplicates |
| Row grain | 65,752 unique orders, about 2.7 items per order | Late rate is measured **per order**, not per row |
| Late flag consistency | `Late_delivery_risk` matches `Is Late` on every row | Use `Is Late` |
| Canceled orders | 7,754 rows: CANCELED (3,692) + SUSPECTED_FRAUD (4,062), all with "Shipping canceled" | Excluded from delay and sales analysis |
| Monthly volume | Stable at about 4,900–5,400 rows per month until Sep 2017, then about 2,100 | See below |

**Product catalog change in Oct 2017.** From October 2017 the main categories (Cleats, Camping & Hiking, Cardio Equipment and others) disappear and new ones (Books, CDs, Computers and others) appear. Monthly volume falls by about 60%. To keep periods comparable, the analysis window is **Jan 2015 – Sep 2017 (33 months)**.

**Working around an Excel for Mac limitation.** Excel for Mac has no Data Model, so PivotTables cannot count distinct orders. The item-level table was grouped to one row per order in Power Query (`Orders_Clean`), and a check confirmed that the order count after grouping (54,854) equals the number of distinct orders in `Items_Clean`.

---

## KPI definitions

| KPI | Definition | Value |
|---|---|---|
| Total orders | Valid orders in the analysis window | 54,854 |
| Late delivery rate | Late orders ÷ total orders (average of `Is Late`) | 57.3% |
| Avg days late | Average `Delay Days` among late orders | 1.6 |
| Total sales | Sum of `Net Sales` (after discount) | $29.5M |
| Revenue exposed | `Net Sales` of late orders | $16.8M (57.2%) |
| Profit exposed | `Profit` of late orders | $1.98M (56.0%) |
| Repeat rate | Customers with more than one order ÷ all customers | 94.7% |

---

## Analysis details

### 1. Service level

| Service level | Orders | Share | Late rate | Promised days | Actual days |
|---|---|---|---|---|---|
| First Class | 8,369 | 15.3% | **100.0%** | 1.0 | 2.0 |
| Second Class | 10,674 | 19.5% | **79.9%** | 2.0 | 4.0 |
| Same Day | 2,965 | 5.4% | 47.8% | 0.0 | 0.5 |
| Standard Class | 32,846 | 59.9% | 39.9% | 4.0 | 4.0 |

Note: `Shipping Mode` in this dataset is a **service level** (how fast delivery is promised), not a means of transport.

### 2. Market and region

| Market | Orders | Late rate | Share of sales |
|---|---|---|---|
| Europe | 15,100 | 57.5% | 28.0% |
| Pacific Asia | 11,473 | 57.5% | 20.5% |
| USCA | 8,178 | 57.5% | 14.8% |
| LATAM | 16,414 | 56.9% | 30.0% |
| Africa | 3,689 | 56.5% | 6.7% |

Across the 23 regions the late rate ranges from 52.6% (Canada) to 60.0% (Central Africa). Both extremes come from small samples (291 and 533 orders). Large regions such as Western Europe and Central America sit at 57%–58%.

### 3. Department and category

All 6 departments fall between 57.2% and 58.0%. The top 8 categories account for **91% of sales** and fall between 56.9% and 57.4%. Higher or lower rates appear only in very small categories (for example Golf Bags & Carts, 61 items).

### 4. Repeat purchases

Each customer's first order was classified as late or on time, then repeat rates were compared **within the same service level**, so that service level does not distort the comparison.

| First order service level | Repeat rate if first order on time | Repeat rate if first order late |
|---|---|---|
| Same Day | 93.1% | 93.2% |
| Second Class | 94.5% | 95.4% |
| Standard Class | 94.4% | 94.8% |
| First Class | n/a (always late) | 94.9% |

Average order count (4.4–4.6) and average customer sales (about $2,400) are also the same in both groups.

---

## Limitations

- **Simulated data.** DataCo is a synthetic dataset. The 57% late rate and 95% repeat rate are much higher than in real e-commerce, so the findings show the method rather than real-world benchmarks.
- **Repeat rate near its ceiling.** With 94.7% of customers repeating, a real effect of delays would be hard to detect.
- **No customer-experience data.** There are no ratings, complaints or returns, so "revenue exposed" means revenue on late orders, not revenue lost.
- **Odd department mapping.** Some categories sit under unexpected departments (for example Cleats under Apparel), so category-level results are more reliable than department-level ones.
- **Analysis window.** Data after Sep 2017 was excluded because of the catalog change.
- **Root cause beyond the promise gap.** The data shows that delays come from promises shorter than actual delivery times, but not why fulfillment takes 2 or 4 days. Answering that would need process timestamps (picking, dispatch, carrier hand-off, transit).
---

## Repository structure
**Download the workbook:** [DataCo_Delivery_Dashboard.xlsx](../../releases/latest)
```
├── images/
│   ├── dashboard.png                # Dashboard screenshot
│   ├── slicer_demo.gif              # Slicer interaction demo
└── README.md
```

### Workbook sheets

| Sheet | Contents |
|---|---|
| `Dashboard` | Interactive one-page dashboard |
| `KPI` | KPI definitions and values |
| `Analysis_ShipMode`, `Analysis_Market`, `Analysis_Category`, `Analysis_Repeat` | Supporting analysis |
| `Chart_Data` | PivotTables that feed the dashboard |
| `Orders_Clean`, `Items_Clean`, `Customers` | Cleaned tables from Power Query |
| `Checks`, `Check_Monthly` | Data-quality checks |

## How to refresh

1. Download `DataCoSupplyChainDataset.csv` from Kaggle.
2. Open the workbook in Excel for Microsoft 365 (Windows or Mac, version 16.69 or later on Mac).
3. Point the query to your file: **Data → Get Data (Power Query) → Data Source Settings → Change Source**.
4. Click **Data → Refresh All**. A full refresh can take several minutes.

---

*Author: Zhao Ningna · [GitHub](https://github.com/zana96028-dot)*
