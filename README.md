# Lakeview Sales Dashboard

## Overview

This project implements a complete end-to-end analytics pipeline using **Medallion Architecture** (Bronze, Silver, Gold) on **Databricks**, transforming raw sales data into an interactive executive dashboard built with **Databricks Lakeview**.

The goal was to move beyond static reporting and deliver a real decision-support tool — going from raw transactional data all the way to curated KPIs, ready for business consumption.

## Dashboard

![Lakeview Sales Dashboard](3%20-%20Lakeview_sales_Dashboard.png)

🔗 **[Open the live interactive dashboard](https://dbc-fd1128cb-32cb.cloud.databricks.com/sql/dashboardsv3/01f1596e18e61059877870e628875a44/pages/3c73048f?o=7474647746387537)**

## Architecture — Medallion (Bronze / Silver / Gold)

The pipeline follows the medallion architecture pattern to ensure data quality and traceability at every stage:

```
Raw Sales Data
      │
      ▼
┌─────────────┐
│   BRONZE    │  vendas_raw       — Raw ingestion, no transformation
└─────────────┘
      │
      ▼
┌─────────────┐
│   SILVER    │  vendas_silver    — Cleansed, standardized, validated
└─────────────┘
      │
      ▼
┌─────────────┐
│    GOLD     │  vendas_gold_kpi  — Aggregated business-ready KPIs
└─────────────┘
      │
      ▼
  Lakeview Dashboard
```

### Bronze — Raw Ingestion
Raw sales transaction data is ingested as-is, preserving the original source structure for full traceability and reprocessing capability if needed.

### Silver — Cleansing & Standardization
Data is cleaned, deduplicated, and standardized — resolving typos, normalizing text fields, and enforcing consistent data types across the dataset.

### Gold — Business KPIs
Aggregated metrics ready for direct consumption by BI tools, powering the KPIs shown on the dashboard: total revenue, average ticket, transaction volume, revenue by payment type, and monthly revenue trends.

## Dashboard Features

- **Total Revenue** — aggregated across the full period
- **Average Ticket** — per-transaction average value
- **Total Transactions** — overall transaction count
- **Yearly Revenue** — year-over-year comparison
- **Revenue by Payment Type** — breakdown across payment methods (Cartão, Dinheiro, Pix, Prazo, Brinde, Degustação, Boleto, Perda, AppiFood)
- **Monthly Revenue Trend** — seasonality and trend analysis across all 12 months
- **Detailed Sales Data** — searchable, drill-down transaction table

## Technical Stack

- **Language:** Python, SQL
- **Data Processing:** PySpark
- **Storage Format:** Delta Lake
- **Compute:** Databricks Serverless
- **Visualization:** Databricks Lakeview
- **Version Control:** GitHub

## Project Structure

```
Lakeview_Sales_Dashboard/
├── 1 - Arquitetura_Medalhao.ipynb          # Main pipeline notebook (Bronze → Silver → Gold)
├── 2 - Lakeview Sales Dashboard.lvdash.json # Dashboard definition (Lakeview export)
├── 3 - Lakeview_sales_Dashboard.png        # Dashboard preview image
└── README.md
```

## Data Model

**Schema:** `workspace.lakeview_sales`

| Table | Layer | Description |
|-------|-------|--------------|
| `vendas_raw` | Bronze | Raw sales transactions, unprocessed |
| `vendas_silver` | Silver | Cleansed and standardized sales data |
| `vendas_gold_kpi` | Gold | Aggregated KPIs for dashboard consumption |

## Key Takeaways

This project demonstrates:
- End-to-end pipeline design following industry-standard medallion architecture
- Practical application of data quality principles at each transformation layer
- Translation of raw operational data into actionable business KPIs
- Real-world use case: this dashboard is actively used to support decision-making at EG Alimentos, reducing time spent on manual reporting and freeing up time for continuous technical upskilling

## References

- [Databricks Lakeview Documentation](https://docs.databricks.com/en/dashboards/index.html)
- [Delta Lake Documentation](https://docs.delta.io/latest/index.html)
- [Medallion Architecture — Databricks](https://www.databricks.com/glossary/medallion-architecture)

---

**Author:** Heuler Ferreira Silva
**Repository:** https://github.com/HeulerSilva/Lakeview_Sales_Dashboard
