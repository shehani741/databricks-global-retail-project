# Global Retail Data Pipeline on Databricks (Medallion Architecture)

An end-to-end batch data pipeline built on Databricks with PySpark, Spark SQL and Delta Lake. Raw retail data (customers, products and transactions) is loaded into a **Bronze** layer, cleaned and loaded incrementally into a **Silver** layer, and aggregated into **Gold** tables that feed a **Power BI** sales report.

I built this project while completing a Databricks course, to practise data engineering on a lakehouse platform.

## Architecture

```
Raw files (Unity Catalog Volume)
   customer.csv | products.json | transaction.snappy.parquet
            │
            ▼
BRONZE  (globalretail_bronze)   raw data + ingestion timestamp, Delta tables
   bronze_customer | bronze_products | bronze_transactions
            │   incremental load (only new records) + cleaning + MERGE
            ▼
SILVER  (globalretail_silver)   cleaned, validated, business-ready data
   silver_customers | silver_products | silver_orders
            │   aggregation
            ▼
GOLD    (globalretail_gold)     reporting tables
   gold_daily_sales | gold_category_sales
            │
            ▼
POWER BI                        sales reporting on the Gold tables
```

## Tech stack

- Databricks (Free Edition), Unity Catalog Volumes
- PySpark and Spark SQL
- Delta Lake (Delta tables, `MERGE INTO` upserts)
- Python (`dbutils` for file handling)
- Power BI (connected to the Databricks SQL Warehouse)

## What each layer does

### Bronze: raw ingestion
- Reads three source formats from a Unity Catalog Volume: **CSV** (customers), **JSON** (products) and **Parquet** (transactions).
- Adds an `ingestion_timestamp` column to every record, so later layers can load only new data.
- Converts `transaction_date` to a timestamp for transactions.
- Appends the data to Delta tables in the `globalretail_bronze` database.
- Moves each processed source file into an `archive/` folder with a timestamp in its name, so the same file is not loaded twice.

### Silver: cleaning and incremental load
- **Incremental processing:** each run reads the latest `last_updated` value from the Silver table and loads only Bronze records ingested after it (on the first run, it loads everything).
- **Customers:**
  - keeps only customers aged 18–100 with an email address;
  - removes junk records with negative total purchases;
  - new `customer_segment` column: High Value (over 10,000) / Medium Value (over 5,000) / Low Value;
  - calculates days since the customer registered.
- **Products:**
  - negative prices and stock quantities set to 0;
  - ratings kept between 0 and 5;
  - new `price_category` column: Premium / Standard / Budget;
  - new `stock_status` column: Out of Stock / Low / Moderate / Sufficient;
  - records with a missing name or category are removed.
- **Orders:**
  - negative quantities and amounts set to 0;
  - transaction date cast to `DATE`;
  - `order_status` derived (Cancelled when quantity or amount is 0, otherwise Completed);
  - records with a missing transaction date, customer ID or product ID are removed.
- Upserts into Silver tables with **`MERGE INTO`**: existing records are updated and new ones inserted, so the tables have no duplicates.

### Gold: reporting tables
- `gold_daily_sales`: total sales per day.
- `gold_category_sales`: total sales per product category (orders joined with products).

### Power BI: reporting
- Connected Power BI to the Gold tables through the Databricks SQL Warehouse (server hostname, HTTP path and a personal access token).
- Built a report on daily sales and sales by product category.

## Notebooks

| Layer | Notebook | Purpose |
|---|---|---|
| Bronze | `Bronze_layer_DB_creation` | Create the `globalretail_bronze` database |
| Bronze | `Bronze_layer_Customer_load` | Load customers (CSV) and archive the file |
| Bronze | `Bronze_layer_Product_load` | Load products (JSON) and archive the file |
| Bronze | `Bronze_layer_transaction_load` | Load transactions (Parquet) and archive the file |
| Silver | `Silverlayer_DB` | Create the `globalretail_silver` database |
| Silver | `Silverlayer_customer_load` | Clean customers and load them incrementally with MERGE |
| Silver | `Silverlayer_product_load` | Clean products and load them incrementally with MERGE |
| Silver | `Silverlayer_transactions_load` | Clean orders and load them incrementally with MERGE |
| Gold | `Goldlayer_DB` | Create the `globalretail_gold` database |
| Gold | `Goldlayer_DailySales` | Build the daily sales table |
| Gold | `Goldlayer_dailysalesby category` | Build the sales by category table |

## How to run

1. Create a Unity Catalog Volume, for example `workspace.default.globalretail`, with these folders:
   - `bronze_layer/customer_data/`
   - `bronze_layer/product_catalog/`
   - `bronze_layer/transactions/`
2. Upload the source files (`customer.csv`, `products.json`, `transaction.snappy.parquet`) to those folders.
3. Run the notebooks in this order: Bronze → Silver → Gold, starting with the `*_DB` notebook in each layer.
4. In Power BI Desktop, choose **Get Data → Azure Databricks**, enter the SQL Warehouse server hostname and HTTP path, sign in with a personal access token, and load the `globalretail_gold` tables.

## What I learned

- Designing a medallion (Bronze/Silver/Gold) lakehouse pipeline.
- Reading different file formats with PySpark and storing them as Delta tables.
- Incremental loading with a watermark timestamp, and upserts with `MERGE INTO`.
- Writing data quality rules in Spark SQL: handling nulls, negative values and out-of-range values.
- Building aggregated tables and connecting them to Power BI for reporting.

## Author

Shehani Athalage · [GitHub](https://github.com/shehani741)
