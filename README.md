# E-Commerce Performance Analysis

Sales and order analysis of an online fashion retailer, using SQL in Google BigQuery and dashboards in Power BI.

![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811)
![DAX](https://img.shields.io/badge/DAX-0B5394)

> **Practice project** based on `thelook_ecommerce`, a synthetic public dataset in BigQuery. The results do not describe a real company.

**Prepared by:** Emeka Victor Agbo (Senior Data Analyst) · **Audience:** Leadership, Operations and Marketing

## Key results

| Item sales | Profit | Margin | Orders | Item records |
|:---:|:---:|:---:|:---:|:---:|
| $11M | $6M | 52% | 125K | 181,184 |

Period: 2019–2026. Sales and profit include all order statuses, including cancelled and returned items.

- **Sales grew strongly through 2025**, from about $2.2M in 2024 to about $3.6M.
- **China and the USA bring in about 56% of sales.**
- **About one in four item records is cancelled or returned.**

## Contents

- [Business questions](#business-questions)
- [Data and method](#data-and-method)
- [Sales trend](#sales-trend)
- [Markets and departments](#markets-and-departments)
- [Order status](#order-status)
- [Recommendations](#recommendations)
- [Data quality and limitations](#data-quality-and-limitations)
- [Dashboards](#dashboards)
- [Repository structure](#repository-structure)
- [Author](#author)

## Business questions

| Team | Questions |
|---|---|
| Leadership | How are sales and profit changing? Which markets and departments drive them? |
| Operations | What happens to orders? How do products and distribution centers perform? |
| Marketing | Which traffic sources and customer groups matter most? |

The operations and marketing questions are only partly answered. See [Data quality and limitations](#data-quality-and-limitations).

## Data and method

**Source:** `bigquery-public-data.thelook_ecommerce`



## Project Workflow

The following workflow illustrates the end-to-end analytical process, from raw e-commerce data preparation to business intelligence reporting and performance insights.

![E-Commerce Data Analysis Workflow](images/flow%20charts.png)



```mermaid
flowchart LR
    A[BigQuery tables] --> B[SQL join and cleaning]
    B --> C[Power Query transformation]
    C --> D[DAX measures]
    D --> E[Power BI dashboards]
```

Order items are the fact table, joined to products and distribution centers:

```sql
SELECT
  oi.order_id, oi.product_id, oi.sale_price, oi.status, oi.created_at,
  p.cost, p.category, p.department, p.distribution_center_id,
  dc.name AS distribution_center_name
FROM `bigquery-public-data.thelook_ecommerce.order_items` AS oi
LEFT JOIN `bigquery-public-data.thelook_ecommerce.products` AS p
  ON oi.product_id = p.id
LEFT JOIN `bigquery-public-data.thelook_ecommerce.distribution_centers` AS dc
  ON p.distribution_center_id = dc.id;
```

The documented checks cover missing values, invalid prices, duplicates, status values and total reconciliation.

[SQL cleaning notes](docs/bigquery-data-cleaning.pdf) · [Power BI transformations](docs/power-bi-transformation.pdf) · [Table structures](docs/table-structures.pdf)

<details>
<summary>Power BI data model</summary>

![Data model linking the main table to the dimension and date tables](images/data-model.png)

</details>

## Sales trend

<p align="center">
  <img src="images/annual-revenue.png" alt="Annual revenue and previous year revenue from 2019 to 2026" width="600">
</p>

The darker line shows each year's sales and the lighter line the previous year's. Sales rose every year from 2019 to 2025. The 2026 figure appears to cover only part of the year, so it should not be compared with a full year.

## Markets and departments

<p align="center">
  <img src="images/revenue-by-country.png" alt="Revenue for the top five countries" width="420">
  <img src="images/revenue-by-continent.png" alt="Revenue by continent" width="420">
</p>

| Market | Sales | Share of $10.8M |
|---|---:|---:|
| China | $3.8M | 35% |
| USA | $2.2M | 20% |
| Brazil | $1.4M | 13% |
| Spain | $0.7M | 6% |
| South Korea | $0.6M | 6% |

Men's products account for $5.8M (54%) and women's for $5.0M (46%).

<p align="center">
  <img src="images/revenue-by-department.png" alt="Revenue for the men's and women's departments" width="420">
</p>

## Order status

| Status | Item records | Share |
|---|---:|---:|
| Shipped | 54,158 | 30% |
| Complete | 45,268 | 25% |
| Processing* | 36,281 | 20% |
| Cancelled | 27,413 | 15% |
| Returned | 17,842 | 10% |

Shares use the 180,962 records listed. *The dashboard text calls 36,281 monthly order volume; it appears to be the processing count.

## Recommendations

| Priority | Action | Measure of success |
|:---:|---|---|
| 1 | Report net sales that exclude cancelled and returned items | Gross and net sales shown together |
| 2 | Find the main reasons for cancellations and returns | Lower cancellation and return rates |
| 3 | Compare profit and growth in Brazil, Spain and South Korea before expanding | Smaller share from China and the USA |
| 4 | Fix the data model before deciding on marketing spend or warehouse workload | Dashboard totals match BigQuery |

## Data quality and limitations

A review found problems in the current dashboards. These results are **not used** above.

| Issue | Effect | Fix |
|---|---|---|
| The dimension table was de-duplicated by `state`, leaving 222 rows | Traffic, browser, event, gender, product count and item results are unreliable | Join users and events by `user_id`, and products by `product_id` |
| `Total User` sums user IDs | Shows 9bn users | Use `DISTINCTCOUNT` |
| Month charts combine or reorder periods | Rolling and month-on-month results are unclear | Use a continuous year-month axis |
| Year-on-year cards show 0% while sales changed | Growth cards are wrong | Compare complete, matching periods |
| The documented create-table query selects columns missing from its base query | It will not run as written | Add the columns and remove the repeated one |

Country figures should also be rechecked after the model is fixed.

## Dashboards

These screenshots show the current version, including the issues listed above.

<details>
<summary>Executive dashboard</summary>

![Executive sales dashboard](images/dashboard-executive.png)

</details>

<details>
<summary>Operations dashboard</summary>

![Operations dashboard](images/dashboard-operations.png)

</details>

<details>
<summary>Marketing dashboard</summary>

![Marketing dashboard](images/dashboard-marketing.png)

</details>

## Repository structure

```text
├── docs/     SQL, Power BI and table documentation
├── images/   Dashboards, charts and data previews
└── README.md
```

## Author

**Emeka Victor Agbo** · [GitHub](https://github.com/bryan405)
