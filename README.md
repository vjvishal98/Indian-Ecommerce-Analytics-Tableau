# E-Commerce 360° | Indian E-Commerce Sales & Customer Intelligence Dashboard (2023–2025)

An interactive Tableau business intelligence project that explores sales, profitability, customer behavior, payment preferences and logistics performance using a synthetic Indian e-commerce dataset.

[![Tableau Public](https://img.shields.io/badge/Tableau-Public-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/views/IndianE-CommerceSalesCustomerIntelligenceDashboard20232025/CustomerOperationalIntelligence?%3AshowVizHome=no&%3Adevice=desktop&%3Aembed=yes#1)
![Dataset](https://img.shields.io/badge/Dataset-25%2C000%20Orders-blue)
![Period](https://img.shields.io/badge/Period-2023--2025-informational)

## Live dashboard

**[View the interactive dashboard on Tableau Public (desktop)](https://public.tableau.com/views/IndianE-CommerceSalesCustomerIntelligenceDashboard20232025/CustomerOperationalIntelligence?%3AshowVizHome=no&%3Adevice=desktop&%3Aembed=yes#1)**

Use the dashboard navigation buttons and select chart marks to explore the data.

## Project objectives

- Monitor net sales, profit, order volume, customer count and average order value.
- Identify revenue-generating products, categories, states and customer segments.
- Analyze monthly sales trends, seasonal demand and month-over-month growth.
- Understand payment preferences, returns and cancellations.
- Compare delivery timeliness across shipping modes.

## Tools and skills

| Tool / skill | Application |
|---|---|
| Tableau Public | Dashboard development and publication |
| CSV | Single flat-file data source |
| Calculated fields | Financial KPIs, delivery classification and order status rates |
| Table calculations | Month-over-month growth and percentage contributions |
| Data visualization | Dual-axis charts, maps, treemaps, heatmaps, donut charts and stacked bars |
| Dashboard actions | Selection-based filtering and navigation |
| Business analytics | Sales, profitability, customer segmentation and logistics |

## Dataset

- **Source:** Custom-generated synthetic Indian e-commerce dataset, not actual company records.
- **File:** `India_Ecommerce_Analytics_Dataset.csv`
- **Coverage:** 2023–2025
- **Records:** 25,000 orders
- **Currency:** Indian Rupees (INR)
- **Grain:** One order per record.
- **Dimensions:** Order date and status, customer segment, product category and name, state, payment method and shipping mode.
- **Measures:** Net sales, profit, quantity, delivery days and associated order measures.

Missing delivery dates for cancelled orders are treated as not applicable rather than zero.

## Dashboard 1 — Executive Sales Overview

Focuses on revenue, profitability, product performance and regional trends.

| Visualization | Purpose |
|---|---|
| Monthly Sales Trend | Track revenue over 36 months and examine MoM growth |
| Sales by Product Category | Compare category sales and contribution |
| Sales by State | Identify high-revenue regions through a filled map |
| Monthly Sales vs Profit | Compare sales and profit with a synchronized dual-axis chart |
| Top 10 Products by Sales | Rank products by net sales |
| Monthly Sales Heatmap | Compare seasonal and annual patterns |

## Dashboard 2 — Customer & Operational Intelligence

Focuses on customer behavior, payment preferences and order fulfillment.

| Visualization | Purpose |
|---|---|
| Payment Method Analysis | Compare the share of orders by payment method |
| Order Status Analysis | Analyze delivered, returned and cancelled orders |
| Customer Segment Analysis | Compare segment-level sales with a treemap |
| Delivery Performance Analysis | Compare on-time and delayed orders by shipping mode |

## Key performance indicators

Baseline values from the project's previously displayed unfiltered results (rounded):

| KPI | Value | Definition |
|---|---:|---|
| Total net sales | ₹4.51 Cr | Sum of net sales |
| Total profit | ₹1.09 Cr | Sum of profit |
| Total orders | 25,000 | Distinct order IDs |
| Total customers | 5,577 | Distinct customer IDs |
| Profit margin | 24.08% | Total profit / total net sales |
| Average order value | ≈ ₹1,805 | Total net sales / all distinct orders |
| On-time delivery rate | 83.82% | On-time orders / orders with applicable delivery dates |
| Return rate | 7.59% | Returned orders / all orders |
| Cancellation rate | 3.75% | Cancelled orders / all orders |

The average order value includes all order statuses in its denominator. Delivery performance includes returned orders with valid delivery dates and excludes orders without applicable delivery dates.

## Tableau calculated fields

**Total sales (crores)**

```tableau
SUM([Net_Sales_INR]) / 10000000
```

**Profit margin**

```tableau
SUM([Profit_INR]) / SUM([Net_Sales_INR])
```

**Average order value**

```tableau
SUM([Net_Sales_INR]) / COUNTD([Order_ID])
```

**Month-over-month sales growth**

```tableau
(SUM([Net_Sales_INR]) - LOOKUP(SUM([Net_Sales_INR]), -1))
/
ABS(LOOKUP(SUM([Net_Sales_INR]), -1))
```

**Sales contribution**

```tableau
SUM([Net_Sales_INR]) / TOTAL(SUM([Net_Sales_INR]))
```

**Delivery performance**

```tableau
IF ISNULL([Actual_Delivery_Date])
OR ISNULL([Expected_Delivery_Date]) THEN
    "Not Applicable"
ELSEIF [Actual_Delivery_Date] <= [Expected_Delivery_Date] THEN
    "On Time"
ELSE
    "Delayed"
END
```

**On-time delivery rate**

```tableau
COUNTD(IF [Delivery Performance] = "On Time" THEN [Order_ID] END)
/
COUNTD(IF [Delivery Performance] = "On Time"
    OR [Delivery Performance] = "Delayed" THEN [Order_ID] END)
```

**Return rate**

```tableau
COUNTD(IF [Order_Status] = "Returned" THEN [Order_ID] END)
/
COUNTD([Order_ID])
```

**Cancellation rate**

```tableau
COUNTD(IF [Order_Status] = "Cancelled" THEN [Order_ID] END)
/
COUNTD([Order_ID])
```

## Key business findings

- Electronics accounts for approximately 49% of net sales; smartphones are the highest-revenue product.
- October 2025 is the highest-sales month, at approximately ₹23.91 lakh.
- Regular customers contribute approximately 50.38% of net sales.
- UPI is the most selected payment method, accounting for approximately 47.40% of orders.
- Approximately 88.66% of orders are classified as delivered.
- Approximately 16.18% of orders with applicable delivery dates arrive late.

These observations are based on the project's displayed synthetic data results and should not be interpreted as findings about the real Indian e-commerce market.

## Business recommendations

- Review inventory and promotional planning ahead of the high-demand October–November period.
- Monitor product-level margins and reduce overdependence on high-revenue categories.
- Prioritize convenient UPI checkout while retaining alternative payment methods.
- Investigate return reasons and delayed deliveries to identify opportunities for process improvement.
- Compare customer segment profitability before designing retention campaigns.

These are proposed actions based on the analysis; no business impact has been measured.

## Suggested repository structure

```text
Indian-Ecommerce-Analytics-Tableau/
├── README.md
├── India_Ecommerce_Analytics_Dataset.csv
├── Indian E-Commerce Sales & Customer Intelligence Dashboard (2023–2025).twb
└── screenshots/
    ├── executive-sales-overview.png
    └── customer-operational-intelligence.png
```

## How to open the workbook

1. Download the Tableau workbook and the CSV dataset from the repository once uploaded.
2. Open the `.twb` file in Tableau Public Desktop or Tableau Desktop.
3. If Tableau requests a data source, reconnect it to the local CSV and refresh or recreate the extract.
4. Open the dashboard views and explore the available chart selections, tooltips and navigation.
5. Alternatively, use the Tableau Public link above.

The supplied `.twb` references a local CSV and extract rather than embedding the data. A packaged `.twbx` is an alternative for easier sharing.

## Future improvements

- Add dedicated global date, category and customer filters.
- Add repeat purchase rate, cohort retention and customer lifetime value analysis.
- Extend operational analysis to return reasons, average delivery time and shipping costs.

## Author

**Vishal Joshi** — Data Analytics & Business Intelligence Portfolio Project

[GitHub](https://github.com/vjvishal98) | [Tableau Public dashboard](https://public.tableau.com/views/IndianE-CommerceSalesCustomerIntelligenceDashboard20232025/CustomerOperationalIntelligence?%3AshowVizHome=no&%3Adevice=desktop&%3Aembed=yes#1)
