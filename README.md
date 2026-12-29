# Production-ready ML pipeline

Simple yet complete ML service.

<p>
<img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=Apache%20Airflow&logoColor=white"/>
<img src="https://img.shields.io/badge/MLFlow-d9ead3?style=flat&logo=MLFlow&logoColor=blue"/>
<img src="https://img.shields.io/badge/Docker-404D59?style=flat&logo=docker"/>
<img src="https://img.shields.io/badge/FastAPI-109989?style=flat&logo=FASTAPI&logoColor=white"/>
</p>

<!--
<img src="https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white"/>
<img src="https://img.shields.io/badge/XGBoost-FFFFFF?style=flat&color=2887D7"/>
-->


## Overview

From the [Instacart market basket analysis dataset](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis), trains and deploys a XGBoost model to predict the reorder probability for a (user, product) pair. Uses industry-standard best practices such as orchestration, ELT, containerization, and API serving.


## Architecture

### System container architecture

<!--C4 Container Level View-->
```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#eef2ff"
    primaryTextColor: "#1e293b"
    primaryBorderColor: "#6366f1"
    lineColor: "#64748b"
    secondaryColor: "#f8fafc"
    tertiaryColor: "#f1f5f9"
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "14px"
  flowchart:
    curve: monotoneY
    nodeSpacing: 45
    rankSpacing: 55
---
flowchart TB
    Kaggle[(Raw CSV Files<br/>data/raw/)]
    User([Client / Admin User])

    subgraph Docker["Docker Compose Network"]
        Airflow["Apache Airflow<br/>(Scheduler & Webserver)"]
        dbt["dbt Core<br/>(ELT Transformations)"]
        Postgres[("PostgreSQL<br/>(raw, dbt_dev, mlflow)")]
        ML["ML Training Job<br/>(XGBoost)"]
        MLflow["MLflow Server<br/>(Experiment & Model Registry)"]
        FastAPI["FastAPI Service<br/>(/predict & UI)"]
    end

    Kaggle -->|1. Ingest| Airflow
    Airflow -->|2. Load raw tables| Postgres
    Airflow -->|3. Trigger models| dbt
    dbt <-->|4. Transform: staging → marts| Postgres
    Airflow -->|5. Trigger training| ML
    Postgres -->|6. Read fct_user_product_features| ML
    ML -->|7. Log metrics & artifacts| MLflow
    MLflow <-->|Metadata & artifacts| Postgres
    MLflow -->|8. Load production model| FastAPI
    Postgres -->|9. Lookup online features| FastAPI
    User -->|POST /predict| FastAPI
```

### Orchestration and data lineage

<!--Sequence / Pipeline View-->
```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#eef2ff"
    primaryTextColor: "#1e293b"
    primaryBorderColor: "#6366f1"
    lineColor: "#64748b"
    secondaryColor: "#f8fafc"
    tertiaryColor: "#f1f5f9"
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "14px"
  flowchart:
    curve: monotoneY
    nodeSpacing: 45
    rankSpacing: 55
---
sequenceDiagram
    autonumber
    participant AF as Airflow
    participant PG as PostgreSQL
    participant DBT as dbt (staging → marts)
    participant TR as ml/train.py (XGBoost)
    participant MLF as MLflow
    participant API as FastAPI (/predict)

    AF->>PG: dag_ingest_raw: Load 6 Kaggle CSVs into raw schema
    AF->>DBT: dag_run_dbt: Execute dbt run & dbt test
    DBT->>PG: Materialize dbt_dev.fct_user_product_features
    AF->>TR: dag_train_model: Start model training
    TR->>PG: Query feature mart table
    TR->>MLF: Log AUC, LogLoss, Accuracy & XGBoost model
    API->>MLF: Fetch registered model
    API->>PG: Read user/product features (api_reader_role)
    API-->>API: Return reorder probability JSON
```


## Installation

Clone the repository and run `uv sync`.


## Usage

- Manually download the [Kaggle dataset](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis) (six csv files) into the `data/raw/` folder.

- Add these to your `.env`:
  ```bash
  POSTGRES_USER=some_name
  POSTGRES_PASSWORD=some_password
  POSTGRES_DB=some_dbname
  POSTGRES_HOST=postgres
  POSTGRES_PORT=5432
  AIRFLOW_ADMIN_USER=some_name
  AIRFLOW_ADMIN_PASSWORD=some_password
  ```

  Hint: quickly generate strong passwords with the `secrets` module, e.g. on the terminal: `uv run python -c "import secrets; print(secrets.token_urlsafe(32))"`.

- Open Docker Desktop to start the engine.

- Set up the containers:
  ```bash
  # build all images from scratch, it could take a few minutes
  docker compose build --no-cache

  # start everything
  docker compose up -d

  # one-time dbt package install
  docker compose exec airflow-scheduler bash -c "cd /opt/airflow/dbt && dbt deps"

  # kick off the whole chain
  docker compose exec airflow-scheduler airflow dags trigger dag_ingest_raw

  # optionally, check the status of the project
  docker compose ps -a
  ```

- Check/trigger DAGs at the Airflow UI: `http://localhost:8080/home` > `dag_ingest_raw`.
  - Login with `AIRFLOW_ADMIN_USER`, `AIRFLOW_ADMIN_PASSWORD` set above.
  - The `docker compose exec airflow-scheduler airflow dags trigger dag_ingest_raw` command above is equivalent to the Trigger DAG (▶ button at the top right) in `http://localhost:8080/dags/dag_ingest_raw/grid`.

<!-- grab a valid pair from the feature table: -->
- _Optionally_, query from dbt views, e.g.:
  ```bash
  docker compose exec postgres psql -U airflow_user -d instacart -c "SELECT user_id, product_id FROM dbt_dev.fct_user_product_features LIMIT 1;"
  ```
  This step would be useful to obtain a valid pair from the feature table.

<!-- http://localhost:8000/docs -->
<!-- http://localhost:8000/redoc -->
- Make an API request:
  ```bash
  Invoke-WebRequest -UseBasicParsing -Uri http://localhost:8000/predict `
    -Method POST `
    -ContentType "application/json" `
    -Body '{"user_id": 175009, "product_id": 40706}'
  ```


## Evaluation

Metrics on test set: AUC, LogLoss, and accuracy.


## Project structure

```bash
├───airflow/
│   ├───dags/
│   │   ├───dag_ingest_raw.py
│   │   ├───dag_run_dbt.py
│   │   └───dag_train_model.py
│   ├───Dockerfile
│   └───requirements.txt
├───api/
│   ├───static/
│   │   ├───admin.html
│   │   └───index.html
│   ├───Dockerfile
│   ├───requirements.txt
│   ├───main.py
│   └───schemas.py
├───data/
│   └───raw/
├───dbt/
│   ├───logs/
│   ├───models/
│   │   ├───intermediate
│   │   ├───marts
│   │   └───staging
│   ├───dbt_project.yml
│   ├───package-lock.yml
│   ├───packages.yml
│   └───profiles.yml
├───ml/
│   ├───models/  # artifacts
│   └───train.py
├───mlflow/
│   └───Dockerfile
├───postgres/
│   └───init/
│       ├───01_create_schemas.sql
│       ├───02_create_api_reader_role.sh
│       └───03_create_mlflow_db.sh
└───docker-compose.yml
```


## Roadmap

- Download using Kaggle API token.
- Data versioning.

<!--
- Pydantic

DONE
- Scheduling (cron).
- Simple frontend to select user and product.
-->


## Tech stack

- `Postgres`: Raw data SQL database.
- `Airflow`: Orchestration (ingestion DAG, parallel tasks).
- `dbt`: ELT (staging → intermediate → marts, with tests + version-controllable models).
- `Docker`: Containerization with compose.
- `XGBoost`: ML model trained on dbt's marts output.
- `FastAPI`: Serving live predictions from the trained model.
