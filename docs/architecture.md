# Architecture Reference

> For the high-level system topology and Docker Compose container layout, see the [System Container Diagram](../README.md#architecture).


## 1. Static Component Decomposition (C4 Level 3)


### Transformation Layer (`dbt/`)

Component diagram showing staging -> intermediate -> marts + dbt test.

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
    Airflow["Apache Airflow<br/>(dag_run_dbt.py)"]
    RawPG[("PostgreSQL: raw schema<br/>(orders, order_products, products, aisles, departments)")]

    subgraph dbtProject["dbt Transformation Layer (dbt/)"]
        Config["Project & Connection Config<br/>(dbt_project.yml, profiles.yml, packages.yml)"]
        Staging["Staging Models<br/>(models/staging/: stg_*)<br/>Type casting & column renaming"]
        Intermediate["Intermediate Models<br/>(models/intermediate/: int_*)<br/>User & product aggregations"]
        Marts["Mart Models<br/>(models/marts/: fct_user_product_features)<br/>Final ML feature matrix"]
        Tests["Data Quality & Schema Tests<br/>(dbt test: unique, not_null, relationships)"]
    end

    DevPG[("PostgreSQL: dbt_dev schema<br/>(Materialized Views & Tables)")]

    Airflow -->|1. Trigger dbt run & dbt test| Config
    RawPG -->|2. Read source tables| Staging
    Staging -->|3. Clean views| Intermediate
    Intermediate -->|4. Join & engineer features| Marts
    Marts -->|5. Materialize feature table| DevPG
    Marts -.->|6. Validate constraints| Tests
    Tests -.->|Verify integrity| DevPG
```


### Serving Layer (`api/`)

Component diagram showing router, schemas, feature lookup, and model loader.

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
    User([Client / Admin User])

    subgraph FastAPI["FastAPI Service Container (api/)"]
        StaticUI["Static Frontend<br/>(static/index.html & admin.html)"]
        Router["API Router & Endpoints<br/>(main.py: /predict, /health)"]
        Schemas["Request/Response Validation<br/>(schemas.py: Pydantic Models)"]
        FeatureStore["Feature Lookup Client<br/>(SQLAlchemy / psycopg)"]
        ModelLoader["Model Registry Loader<br/>(MLflow Client & Cache)"]
        Predictor["Inference Engine<br/>(XGBoost Predictor)"]
    end

    Postgres[("PostgreSQL<br/>(dbt_dev.fct_user_product_features)")]
    MLflow["MLflow Registry<br/>(Registered XGBoost Artifact)"]

    User -->|GET / or /admin| StaticUI
    User -->|POST /predict JSON| Router
    Router -->|1. Validate user_id, product_id| Schemas
    Router -->|2. Query feature vector| FeatureStore
    FeatureStore -->|SELECT via api_reader_role| Postgres
    ModelLoader -->|Fetch production model on startup| MLflow
    Router -->|3. Run inference| Predictor
    ModelLoader -.->|Provides loaded model| Predictor
    Predictor -->|4. Return reorder probability| Router
```


## 2. Runtime Execution Flows


### Orchestration and Data Lineage

Sequence/Pipeline view showing how data flows chronologically from raw ingestion to live inference.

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


### Batch Training & Model Promotion (`dag_train_model`)

UML State/Activity diagram showing evaluation metrics and AUC promotion gate.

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
stateDiagram-v2
    [*] --> LoadFeatures : dag_train_model triggered
    LoadFeatures --> SplitData : Query dbt_dev.fct_user_product_features
    SplitData --> TrainXGBoost : Train/Test split

    state Evaluate <<fork>>
    TrainXGBoost --> Evaluate
    Evaluate --> CalcAUC
    Evaluate --> CalcLogLoss
    Evaluate --> CalcAccuracy

    state JoinMetrics <<join>>
    CalcAUC --> JoinMetrics
    CalcLogLoss --> JoinMetrics
    CalcAccuracy --> JoinMetrics

    JoinMetrics --> LogMLflow : Log params, metrics & artifact

    state QualityGate <<choice>>
    LogMLflow --> QualityGate : Check AUC threshold
    QualityGate --> RegisterProd : AUC >= threshold (Promote model)
    QualityGate --> RejectRun : AUC < threshold (Keep previous model)

    RegisterProd --> [*]
    RejectRun --> [*]
```


### Online Inference Lifecycle (`POST /predict`)

UML Sequence diagram showing validation, DB lookup, cache hit/miss, and 404/200 branches.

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
    actor Client
    participant Router as FastAPI (/predict)
    participant Schema as PredictionRequest
    participant Repo as FeatureRepository
    participant PG as PostgreSQL (dbt_dev)
    participant Model as ModelService (XGBoost)

    Client->>+Router: POST /predict {"user_id": 175009, "product_id": 40706}
    Router->>+Schema: validate payload
    Schema-->>-Router: validated object

    Router->>+Repo: get_user_product_features(175009, 40706)
    Repo->>+PG: SELECT * FROM fct_user_product_features WHERE ...
    PG-->>-Repo: row result (or empty)
    Repo-->>-Router: DataFrame | None

    alt Features found
        Router->>+Model: predict(features_df)
        Model-->>-Router: probability (0.78)
        Router-->>Client: 200 OK {"reorder_probability": 0.78, "will_reorder": true}
    else User/Product pair not found
        Router-->>-Client: 404 Not Found {"detail": "Features not found"}
    end
```

