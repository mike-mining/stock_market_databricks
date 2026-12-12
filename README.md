# Stock Market Medallion Pipeline in Databricks

Bronze → Silver → Gold pipeline for daily stock market data,
built on Databricks (Unity Catalog + Delta Lake) orchestrated by Apache Airflow.

---

## Project Structure

```
elt_pipeline/
├── bronze_ingestion.py  # YFinance API → Bronze Delta table
├── silver_transformation.py  # Cleanse, dedup, DQ checks → Silver Delta table
└── gold_aggregation.py  # Daily OHLCV aggregations → Gold Delta table
```

---
