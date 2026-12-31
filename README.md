# 🚀 Brazilian E-Commerce End-to-End Data Pipeline

> An end-to-end ELT pipeline and Power BI dashboard built on the Olist Brazilian E-Commerce dataset (~100k orders): CSV → MinIO → PostgreSQL → dbt → Power BI, orchestrated by Apache Airflow and running in Docker.

---

## 📊 Power BI Dashboard

**Scope:** delivered orders only, January 2017 to July 2018.

### Overview
![Overview](dashboard/image/overview_ecommerce_dashboard.png.png)

### Revenue
![Revenue](dashboard/image/revenue_ecommerce_dashboard.png)

### Delivery Performance
![Delivery Performance](dashboard/image/delivery_ecommerce_dashboard.png)

### Credit Card Installments
![Credit Card Installments](dashboard/image/credit_card_ecommerce_dashboard.png)

### Metric definitions

| Metric | Definition |
|---|---|
| Revenue | Sum of item price |
| GMV | Revenue + freight |
| Orders | Count of delivered orders |
| AOV | Revenue / Orders |
| On-Time Delivery Rate | Share of orders delivered by the estimated date |

### Key findings

| Revenue | GMV | Orders | AOV | On-time rate |
|---|---|---|---|---|
| 12.34M | 14.39M | 89,860 | 137.35 | 93.2% |

**Revenue**
- Growth in 2017 came from more orders, while AOV stayed roughly flat.
- The small increase from Q1 2018 to Q2 2018 came from a higher AOV offsetting fewer orders.
- Three states lead revenue: SP (37.8%), RJ (13.4%), MG (11.8%).
- Only about 3% of customers ordered more than once.

**Delivery**
- On-time rate dropped in Nov 2017 (~88%), Feb 2018 (~86%) and Mar 2018 (~81%).
- Late orders account for 933K in revenue (~7.6%); 47% of it comes from orders 8 or more days late.
- RJ is the priority: a ~12.5% late rate on 11,587 orders, about a quarter of all late orders. MA has a higher rate (~18%) but only 684 orders.
- Same-state orders (seller and customer) take 8.1 days on average, cross-state orders 15.4 days; late rates are ~4% and ~8%. Orders with sellers in both groups are excluded.

**Payments**
- Credit card is 78% of payment value.
- 67% of card orders use installments, 37% use 4 or more, and the average is 3.5.
- AOV rises with installments: 83 (1), 114 (2-3), 156 (4-6), 301 (7+).
- The share of 7+ installments grows from ~1% for orders under 50 to ~63% for orders of 500 and above.
- 4+ installments are most common in `watches_gifts` (~54%) and `bed_bath_table` (~51%).

---

## 🏗️ System Architecture

The pipeline follows the **Medallion Architecture**, containerized with **Docker Compose**, orchestrated by **Apache Airflow** and transformed with **dbt Core** in a PostgreSQL data warehouse.

| Layer | Location |
|---|---|
| Bronze | `raw` schema, loaded from MinIO |
| Silver | dbt staging and intermediate models |
| Gold | dbt marts (star schema), read by Power BI |

![Architecture Diagram](docs/architecture_diagram.png)

---

## 🛠️ Tech Stack

| Area | Tool |
|---|---|
| Orchestration | Apache Airflow |
| Object storage (raw files) | MinIO |
| Data warehouse | PostgreSQL |
| Transformation and testing | dbt Core |
| Business intelligence | Microsoft Power BI |
| Environment | Docker, Docker Compose |
| Language | Python, SQL |

---

## 📐 Data Modeling

Dimensional modeling (Kimball) across three dbt layers, 17 models in total:

1. **Staging (`stg_*`)**: type casting, column standardization and basic null filtering on the raw tables.
2. **Intermediate (`int_*`)**: payments aggregated to one row per order, product categories translated to English.
3. **Marts (`dim_*`, `fact_*`)**: star schema.
   - Dimensions: `dim_customers`, `dim_products`, `dim_sellers`, `dim_date`
   - `fact_orders`: one row per order (delivery timestamps, payment values, installments)
   - `fact_order_items`: one row per order item (price, freight)

**Data quality:** dbt schema tests, singular tests and two custom Jinja test macros (row-count reconciliation and business rules).

**Loading strategy:** truncate and reload (not incremental), using `COPY FROM STDIN`.

---

## 🖥️ Pipeline Execution

### Apache Airflow
An 8-task DAG covering ingestion, loading, dbt transformations and data quality tests. UI: `http://localhost:8080`

![Airflow DAG Success](docs/airflow_dag_success.png)

### dbt Lineage
UI: `http://localhost:8081` (`dbt docs serve`)

![dbt Lineage Graph](docs/dbt_lineage.png)

---

## 📁 Project Structure

```text
├── config/                 # Connection settings and logging
├── dags/                   # Airflow DAG
├── dashboard/              # Power BI file
├── data/raw/               # Olist CSV files from Kaggle
├── dbt_olist_project/      # dbt models, macros and tests
│   ├── models/01_staging/
│   ├── models/02_intermediate/
│   ├── models/03_marts/
│   ├── macros/
│   └── tests/
├── docs/                   # Diagrams and screenshots
├── images/                 # Custom Dockerfiles (Airflow, Jupyter)
├── notebooks/
├── scripts/ingestion/      # Upload to MinIO, load into PostgreSQL
├── .env.example
├── docker-compose.yml
├── Makefile
└── requirements.txt
```

---

## ⚙️ Getting Started

**1. Configure environment variables**
```bash
cp .env.example .env
```
Update the PostgreSQL, MinIO and Airflow credentials. Make sure `dbt_olist_project/.dbt/profiles.yml` matches them.

**2. Set up a local Python environment**
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**3. Build and start the services**
```bash
docker compose build --no-cache
docker compose up -d
```

**4. Run the pipeline**
Open `http://localhost:8080`, enable the `brazilian_ecommerce_pipeline` DAG and trigger it.

**5. Generate dbt documentation**
```bash
docker compose exec airflow-webserver dbt deps --project-dir /opt/airflow/dbt_olist_project --profiles-dir /opt/airflow/dbt_olist_project/.dbt
docker compose exec airflow-webserver dbt docs generate --project-dir /opt/airflow/dbt_olist_project --profiles-dir /opt/airflow/dbt_olist_project/.dbt
docker compose exec airflow-webserver dbt docs serve --project-dir /opt/airflow/dbt_olist_project --profiles-dir /opt/airflow/dbt_olist_project/.dbt --port 8081 --host 0.0.0.0
```

**6. Open the dashboard**
Open the `.pbix` file in `dashboard/` with Power BI Desktop. To refresh, connect to PostgreSQL on `localhost:5432` (marts schema `gold_mart`) with the credentials from `.env`.

---

## 📦 Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, CC BY-NC-SA 4.0).

## 🤝 Connect

👤 Author: [Hoang Vo Ba Huy](https://www.linkedin.com/in/huy-ho%C3%A0ng-v%C3%B5-b%C3%A1-6bab671a6/) | [GitHub](https://github.com/Huyhvb2505)
