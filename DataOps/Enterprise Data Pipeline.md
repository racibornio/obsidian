

                ┌────────────────────┐
                │   Źródła danych    │
                │(API, DB, pliki, IoT)│
                └────────┬───────────┘
                         │
                         ▼
           ┌─────────────────────────────┐
           │    Apache Airflow (DAGi)    │   ⟵ planowanie i orkiestracja
           └──────┬─────────────┬────────┘
                  │             │
          (1) Extract     (2) Transform/Load
                  │             │
                  ▼             ▼
       ┌────────────────┐ ┌────────────────────┐
       │  Spark/DBT/SQL │ │ Data Validation QA │
       └────────────────┘ └────────────────────┘
                  │
                  ▼
         ┌────────────────────┐
         │   Data Lake / DWH  │   ⟵ np. Amazon S3, Snowflake, BigQuery
         └──────┬─────────────┘
                │
                ▼
     ┌────────────────────────────┐
     │   Semantic Layer / API     │   ⟵ opcjonalnie dbt metrics / GraphQL
     └────────────┬──────────────┘
                  │
                  ▼
       ┌─────────────────────────┐
       │  Power BI / Streamlit   │   ⟵ raporty, dashboardy, ad-hoc analizy
       └─────────────────────────┘
