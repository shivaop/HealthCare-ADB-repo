# CareSync | How raw healthcare data becomes useful

**Personal data engineering project · Azure Databricks · PySpark · Delta Lake**

This repo turns data collected from PostgreSQL and CSV files into organized tables and reporting summaries. The [ADF companion repo](https://github.com/shivaop/adf-health-cere-project) controls when each notebook runs.

```mermaid
flowchart LR
    PG["PostgreSQL"] --> ADF["Azure Data Factory"]
    CSV["CSV files"] --> ADF
    ADF --> L["Landing: collect each batch"]
    L --> B["Bronze: keep raw data"]
    B --> S["Silver: organize records"]
    S --> G["Gold: prepare reporting tables"]
    ADF -. "Log runs" .-> LOG["Azure SQL"]
    classDef source fill:#eaf2ff,stroke:#527db8,color:#102548;
    classDef stage fill:#e0f6f3,stroke:#267d74,color:#0d3834;
    classDef gold fill:#fff0d6,stroke:#aa701b,color:#452903;
    class PG,CSV source;
    class ADF,L,B,S,LOG stage;
    class G gold;
```

## What I built

| Stage | What it does in plain English | Where to look |
| --- | --- | --- |
| **Bronze** | Keeps a raw copy of the batch that arrived. If there is no new file, the notebook can exit without treating it as a failure. | [Landing to Bronze](./Landing%20To%20Bronze.ipynb) |
| **Silver** | Organizes the data. When a record already exists, the incremental merge can update it; when it is new, the merge can add it. | [Bronze to Silver](./bronze%20to%20silver.ipynb) |
| **Gold** | Creates reporting tables for patient profiles, daily hospital activity, and lab trends. | [Patient 360](./NB_patient_360.py) · [Hospital summary](./NB_hospital_daily_summary.py) · [Lab trends](./NB_lab_test_trends.py) |

The [calendar notebook](./Prepare%20calendar%20table.ipynb) prepares dates for reporting. Keep notebook paths stable because ADF uses them.

## What I verified

A published ADF run reached Gold successfully after both source branches finished. The zero-row patient run did not prove a new insert or update. Email notifications are outside the current scope.

Use sample data if you reproduce the project. Do not commit secrets or real patient records.
