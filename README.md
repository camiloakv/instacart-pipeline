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
- `FastAPI`: serving live predictions from the trained model.
