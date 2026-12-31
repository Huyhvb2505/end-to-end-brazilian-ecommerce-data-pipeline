# 🚀 Brazilian E-Commerce End-to-End ETL Pipeline 

> A robust, production-grade Data Engineering pipeline built to process, transform, and model the Olist Brazilian E-Commerce dataset (~100k orders) using modern Data Lakehouse & ELT patterns.

---

📊 Power BI Dashboard

Scope: delivered orders only, January 2017 to July 2018.

Overview

Overview

Revenue

Revenue

Delivery Performance

Delivery Performance

Credit Card Installments

Credit Card Installments

Metric definitions
Metric	Definition
Revenue	Sum of item price
GMV	Revenue + freight
Orders	Count of delivered orders
AOV	Revenue / Orders
On-Time Delivery Rate	Share of orders delivered by the estimated date
Key findings
Revenue	GMV	Orders	AOV	On-time rate
12.34M	14.39M	89,860	137.35	93.2%

Revenue

Growth in 2017 came from more orders, while AOV stayed roughly flat.
The small increase from Q1 2018 to Q2 2018 came from a higher AOV offsetting fewer orders.
Three states lead revenue: SP (37.8%), RJ (13.4%), MG (11.8%).
Only about 3% of customers ordered more than once.

Delivery

On-time rate dropped in Nov 2017 (~88%), Feb 2018 (~86%) and Mar 2018 (~81%).
Late orders account for 933K in revenue (~7.6%); 47% of it comes from orders 8 or more days late.
RJ is the priority: a ~12.5% late rate on 11,587 orders, about a quarter of all late orders. MA has a higher rate (~18%) but only 684 orders.
Same-state orders (seller and customer) take 8.1 days on average, cross-state orders 15.4 days; late rates are ~4% and ~8%. Orders with sellers in both groups are excluded.

Payments

Credit card is 78% of payment value.
67% of card orders use installments, 37% use 4 or more, and the average is 3.5.
AOV rises with installments: 83 (1), 114 (2-3), 156 (4-6), 301 (7+).
The share of 7+ installments grows from ~1% for orders under 50 to ~63% for orders of 500 and above.
4+ installments are most common in watches_gifts (~54%) and bed_bath_table (~51%).

---

## 🏗️ System Architecture


The pipeline follows the **Medallion Architecture (Bronze $\rightarrow$ Silver $\rightarrow$ Gold)**, containerized via **Docker Compose**, orchestrated by **Apache Airflow**, and transformed using **dbt Core** inside a PostgreSQL Data Warehouse.

![Architecture Diagram](docs/architecture_diagram.png)

---
## 🛠️ Tech Stack & Tools

* **Orchestration:** Apache Airflow (Task scheduling & DAG management).
* **Storage (Data Lake):** MinIO (S3-compatible Object Storage for Raw data).
* **Database (Data Warehouse):** PostgreSQL.
* **Transformation & Testing:** dbt Core (SQL-based modular transformations & data quality testing).
* **Environment:** Docker & Docker Compose (Containerized infrastructure).
* **Business Intelligence:** Microsoft Power BI.
* **Language:** Python.


---
## 🖥️ Pipeline Execution & BI Visualization

End-to-end verification of the data pipeline execution, data lineage, and business intelligence reporting:

### 1. Apache Airflow Orchestration
* **Interface:** `http://localhost:8080` — Automated daily scheduling and execution monitoring across ingestion, loading, dbt transformations, and data quality tests.

![Airflow DAG Success](docs/airflow_dag_success.png)

### 2. dbt Data Lineage & Documentation
* **Interface:** `http://localhost:8081` (`dbt docs serve`) — End-to-end dependency graph mapping raw sources through staging and intermediate layers into the final Star Schema marts.

![dbt Lineage Graph](docs/dbt_lineage.png)

### 3. Power BI Analytics Dashboard *(Coming Soon)*
* **Source:** Connected directly to PostgreSQL `gold_mart` / `03_marts` schema — Tracking revenue trends, delivery SLA performance, and customer RFM segmentation.

     UPDATING...

---

## 📁 Project Structure

```text
brazilian-ecommerce-pipeline/
├── config/
│   ├── settings.py                   # Centralized connection configs
│   └── logger.py                     # Standardized logging configuration for ETL scripts & pipeline monitoring
├── dags/                             # Apache Airflow DAG orchestrating the end-to-end workflow
│   └── airflow.py                    # Main DAG definition scheduling ingestion, loading, dbt tasks and tests
├── dashboard/                        # Power BI dashboard files & visualizations connected to `gold_mart`
├── data/
│   └── raw/                          # Raw Olist CSV files downloaded from Kaggle
├── dbt_olist_project/                # dbt Core project for modular SQL transformations & testing
│   ├── .dbt/                         # Local dbt profile connection configuration (profiles.yml)
│   ├── dbt_packages/                 # External dbt packages installed via `dbt deps` (e.g., dbt_utils)
│   ├── macros/                       # Reusable Jinja SQL functions & custom generic test definitions
│   ├── dbt_project.yml               # Project configuration, schema routing, and materialization settings
│   ├── models/
│   │   ├── 01_staging/               # Raw source definitions (_sources.yml), 1-to-1 standardized staging models & column 
|   |   |                               tests (stg_olist_*.sql / .yml)
│   │   ├── 02_intermediate/          # Pre-aggregated payments & translated product lookups (int_order_payments_aggregated, 
|   |   |                               int_products_english)
│   │   └── 03_marts/                 # Star Schema dimensions, fact tables & mart-level tests (dim_*, fact_*, schema.yml)
│   └── tests/                        # Singular SQL data quality tests
├── docs/                             # Architecture diagrams, Airflow & dbt execution screenshots for documentation
├── images/                           # Custom Dockerfiles extending base service images with project dependencies
│   ├── airflow/
│   │   └── Dockerfile                # Custom Airflow image 
│   └── jupyter/
│       └── Dockerfile                # Custom JupyterLab image 
├── notebooks/                        
├── scripts/
│   └── ingestion/
│       ├── ingest_minio.py           # Uploads csvs file to MinIO storage
│       ├── load_to_raw.py            # Read files from MinIO and loads into Postgres `raw` schema
│       └── init_postgres.sql         # Initializes raw schema & create tables
├── .env                              # Local environment variables & credentials 
├── .env.example                      # Template for required environment variables
├── docker-compose.yml                # Multi-container orchestration (PostgreSQL, MinIO, Airflow, Jupyter)
├── Makefile                          # Shortcut CLI commands for Docker setup
├── README.md                         # Comprehensive project documentation
└── requirements.txt                  # Python dependencies
```
---
## 🚀 Getting Started & Execution

Follow this step-by-step guide to install prerequisites, set up the environment, and run the end-to-end pipeline locally.

1. Environment Variables & dbt Profile
     1. Create .env from the template:
          cp .env.example .env
     Review .env and update credentials if needed (PostgreSQL user/password, MinIO root credentials, and Airflow admin credentials).

     2. Verify local dbt profiles.yml (for local dbt CLI execution):

     Ensure dbt_olist_project/.dbt/profiles.yml is configured to connect to PostgreSQL on localhost:5432 matching the credentials in your .env file.
     
2. Set Up Local Python Environment

5. Build & Start Infrastructure (Docker)
     Build the custom Docker images (images/airflow, images/jupyter) and spin up all services (PostgreSQL, MinIO, Apache Airflow, JupyterLab):
     ```text
     docker compose build --no-cache 
     docker compose up -d
     ```
7. Generate & View dbt Documentation & Lineage 
     ```text
     cd dbt_olist_project
     docker compose exec airflow-webserver dbt deps --project-dir /opt/airflow/dbt_olist_project --profiles-dir /opt/airflow/dbt_olist_project/.dbt

     docker compose exec airflow-webserver dbt docs generate --project-dir /opt/airflow/dbt_olist_project --profiles-dir /opt/airflow/dbt_olist_project/.dbt

     docker compose exec airflow-webserver dbt docs serve --project-dir /opt/airflow/dbt_olist_project --profiles-dir /opt/airflow/dbt_olist_project/.dbt --port 8081 --host 0.0.0.0
     ```
     Open http://localhost:8081 in your browser to explore model descriptions, column tests, and the full Lineage Graph.
     
6. Execute the End-to-End Pipeline
     1. Open the Apache Airflow UI at http://localhost:8080 and log in (default: admin / admin or check .env).
     2. Locate the brazilian_ecommerce_pipeline DAG, toggle it ON (Unpause), and click Trigger DAG.

7. Open the dashboard
     Open the .pbix file in dashboard/ with Power BI Desktop. To refresh, connect to PostgreSQL on localhost:5432 (marts schema gold_mart) with the credentials from .env.
--- 
## 📊 Data Modeling & Transformation Strategy

The project implements Dimensional Modeling (Kimball Methodology) inside the PostgreSQL Data Warehouse through three dbt layers:

     1. Staging (stg_*): type casting, column standardization and basic null filtering on the raw tables.

     2. Intermediate (int_*): payments aggregated to one row per order, product categories translated to English.

     3.Marts (dim_*, fact_*): star schema.
          Dimensions: dim_customers, dim_products, dim_sellers, dim_date
          fact_orders: one row per order (delivery timestamps, payment values, installments)
          fact_order_items: one row per order item (price, freight)
---

📦 Dataset
Brazilian E-Commerce Public Dataset by Olist (Kaggle, CC BY-NC-SA 4.0).

## 🤝 Connect
👤 Author: [Hoang Vo Ba Huy](https://www.linkedin.com/in/huy-ho%C3%A0ng-v%C3%B5-b%C3%A1-6bab671a6/) | [GitHub](https://github.com/Huyhvb2505) 
     