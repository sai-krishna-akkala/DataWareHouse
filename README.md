# 🏗️ End-to-End SQL Data Warehouse (Medallion Architecture)

> **T-SQL & SQL Server Data Engineering Project** integrating **116,294 raw CRM & ERP records** across **Bronze → Silver → Gold** layers into an analytics-ready Star Schema for Power BI & Tableau reporting.

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-ETL_Pipeline-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Medallion_(Bronze--Silver--Gold)-f59e0b?style=for-the-badge)

---

## 🖼️ Architecture & Star Schema Previews

### Medallion Architecture (Bronze → Silver → Gold)
![Data Warehouse Architecture](docs/architecture.png)

### Gold Layer Star Schema
![Star Schema Diagram](docs/star_schema.png)

### End-to-End Data Flow
![Data Flow Diagram](docs/data_flow%20.png)

### Silver Layer Transformations
![Silver Layer Transformations](docs/transformations_done_silver.png)

---

## 🎯 Key Business Impact & Technical Highlights

- **Unified 6 Disparate Sources (116,294 Raw Rows):** Consolidated CRM (`18,494` customers, `397` products, `60,398` sales orders) and ERP (`18,484` customer records, `18,484` locations, `37` product categories) into a single trusted reporting layer.
- **Automated Stored-Procedure ETL (`silver.silver_transform_load`):** Implemented repeatable truncation/loading with execution-duration logging, `ROW_NUMBER()` deduplication on customer IDs, null handling, and standardized categorical mappings (`S/M` → `Single/Married`, `F/M` → `Female/Male`).
- **Star Schema Gold Layer for BI:** Built conformed analytical views (`gold.dim_customers`, `gold.dim_products`, `gold.fact_sales`) filtering out historical/retired products and joining surrogate keys for fast Power BI/Tableau consumption.
- **Automated Data Quality Checks:** Dedicated SQL validation scripts verifying Bronze ingestion integrity and Gold referential/metric consistency before reporting.

---

## ⚙️ Layer-by-Layer Engineering Design

| Layer | Purpose | Key Operations |
|---|---|---|
| **Bronze (`bronze.*`)** | Raw landing zone | `BULK INSERT` ingestion from 6 CRM & ERP CSVs (`crm_cust_info`, `crm_prd_info`, `crm_sales_details`, `erp_cust_az12`, `erp_loc_a101`, `erp_px_cat_g1v2`) |
| **Silver (`silver.*`)** | Cleansed & conformed data | `silver.silver_transform_load` stored procedure: `TRIM()`, `CASE` normalization, `ROW_NUMBER()` deduplication (`flag_last = 1`), date parsing, and quality validation |
| **Gold (`gold.*`)** | Analytics-ready Star Schema | Views `gold.dim_customers`, `gold.dim_products` (active SKUs via `prd_end_dt IS NULL`), and `gold.fact_sales` with surrogate keys (`customer_key`, `product_key`) |

---

## 📂 Repository Structure

```text
DataWareHouse/
├── Datasets/
│   ├── crm/                     # cust_info.csv, prd_info.csv, sales_details.csv
│   └── erp/                     # CUST_AZ12.csv, LOC_A101.csv, PX_CAT_G1V2.csv
├── Scripts/
│   ├── 01_create_db&schemas.sql # Creates DataWarehouse DB + bronze/silver/gold schemas
│   ├── 02_create_tables_bronze.sql
│   ├── 03_load_bronze.sql
│   ├── 04_build_silver.sql      # Stored procedure: silver.silver_transform_load
│   └── 05_build_gold.sql        # Gold views: dim_customers, dim_products, fact_sales
├── tests/
│   ├── qulaity_check_bronze.sql # Bronze validation queries
│   └── quality_check_gold.sql   # Gold integrity checks
├── docs/
│   ├── architecture.png
│   ├── star_schema.png
│   ├── data_flow .png
│   └── transformations_done_silver.png
└── README.md
```

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sai-krishna-akkala/DataWareHouse.git
   ```
2. **Execute scripts in SQL Server Management Studio (SSMS) in order:**
   - Run `Scripts/01_create_db&schemas.sql`
   - Run `Scripts/02_create_tables_bronze.sql`
   - Update local CSV paths in `Scripts/03_load_bronze.sql` and execute
   - Run `Scripts/04_build_silver.sql` and execute `EXEC silver.silver_transform_load;`
   - Run `Scripts/05_build_gold.sql` to create Gold reporting views
3. **Validate Data Quality:** Run scripts inside `tests/` to verify zero duplicate keys or broken joins.

---

**Author:** Akkala Venkata Sai Krishna · [Portfolio](https://sai-krishna-akkala.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/venkata-krishna03)
