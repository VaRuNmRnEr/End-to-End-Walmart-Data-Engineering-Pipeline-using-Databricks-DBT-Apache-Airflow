# End-to-End Walmart Data Engineering Pipeline

**Author:** Varun MRN

An end-to-end retail data engineering project built around a Walmart dataset. The pipeline uses Databricks and Delta Lake for data ingestion, DBT for SQL transformations and dimensional modelling, and Apache Airflow for workflow orchestration.

## Architecture

The project follows a Medallion-style data flow:

1. **Bronze:** Source tables are made available in the `walmart.bronze` schema in Databricks. The Airflow DAG triggers a Databricks job for the ingestion step and monitors its run status.
2. **Silver:** DBT models transform the source tables into technical and business-level datasets. The project includes separate technical (`silver_t`) and business (`silver_b`) model layers.
3. **Gold:** DBT builds ephemeral intermediate models, snapshots dimension data to retain historical changes, and creates a fact table for downstream analytics.

## Technologies

- **Data processing:** Databricks, Delta Lake, SQL
- **Transformation and modelling:** DBT, Jinja, DBT snapshots, dimensional modelling
- **Orchestration:** Apache Airflow, Python, BashOperator, Databricks SDK
- **Local environment:** Docker, Docker Compose

## Repository structure

```text
.
├── walmart_dataset/
│   ├── data/                 # Retail CSV source data
│   ├── ddl/                  # Source database schema
│   └── load_data.py          # Dataset loading utility
├── airflow_dbt_project/
│   ├── dags/
│   │   └── orchestrate.py    # Airflow DAG and task dependencies
│   ├── walmart_project/
│   │   ├── models/
│   │   │   ├── source/       # DBT source declarations
│   │   │   ├── silver_t/     # Technical transformation models
│   │   │   ├── silver_b/     # Business transformation models
│   │   │   └── gold/         # Fact and intermediate models
│   │   ├── snapshots/        # SCD Type 2 dimension snapshots
│   │   └── tests/            # DBT data quality tests
│   ├── Dockerfile
│   └── docker-compose.yaml
└── README.md
```

## Workflow orchestration

The `orchestrate` DAG coordinates the pipeline in this order:

1. Trigger the Databricks ingestion job and poll until it completes.
2. Clean previous DBT target and log artifacts.
3. Check source freshness.
4. Run and test the technical Silver models.
5. Run and test the business Silver models.
6. Build Gold ephemeral models.
7. Run DBT snapshots for dimension history tracking.
8. Build the Gold fact model.

## Data modelling and quality

- Uses Jinja-driven SQL to construct a business-level one-big-table model from orders, customers, order items, products, employees, and stores.
- Uses DBT snapshots for customer, employee, store, product, and order dimensions to track historical changes (SCD Type 2).
- Includes DBT tests for key uniqueness, non-null constraints, and business-model key validation.

## Setup notes

The repository contains a Docker-based Airflow environment and a DBT project. To run the complete workflow, configure your Databricks workspace credentials and job ID in the Airflow DAG using a secure mechanism such as Airflow Connections or environment variables. Configure the DBT Databricks profile for your workspace and catalog/schema, and ensure the referenced Bronze source tables exist before running the DAG.

Do not commit access tokens, passwords, workspace credentials, or local environment files. The repository intentionally excludes local runtime logs and environment-specific configuration.

## Author

**Varun MRN**
