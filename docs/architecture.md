# PharmaFlow architecture

## End-to-end flow
```mermaid
flowchart LR
    CSV[(Pharmacy_OLTP CSV<br/>50,000 rows)] --> E

    subgraph AF[Airflow - Dags/]
        E[pharmacy_csv_to_sql_server<br/>extract -> prepare -> load]
        W[pharmacy_dwh_pipeline<br/>deploy -> validate -> load]
    end

    subgraph SQL[SQL Server - PharmacyDB]
        S[(stg.pharmacy_raw)]
        V1[clean.vw_pharmacy_sales]
        V2[clean.vw_pharmacy_sales_enriched]
        P[3 validation procedures]
        DW[(dw: 4 dimensions + Fact_Sales)]
    end

    E --> S --> V1 --> V2
    W --> P
    S --> P
    P -->|pass| DW
    V2 --> DW

    CSV --> ML
    subgraph ML[Pharmacy_ML/]
        PRE[preprocess + EDA] --> FEAT[features: lags, rolling, calendar]
        FEAT --> M1[Revenue model<br/>Branch x Category]
        FEAT --> M2[Demand model<br/>Medicine x Branch]
        M1 --> APP[Flask dashboard]
        M2 --> APP
    end
```
The ML component reads the CSV directly; it is not yet fed from the warehouse.

## Airflow DAG order
```mermaid
flowchart LR
    D[deploy_clean_objects] --> T[run_technical_validation] --> B[run_business_validation] --> F[run_final_validation]
    F --> DM[load_dim_medicine]
    F --> DB[load_dim_branch]
    F --> DD[load_dim_date]
    F --> DC[load_dim_customer]
    DM --> FS[load_fact_sales]
    DB --> FS
    DD --> FS
    DC --> FS
```

## Star schema (schema `dw`)
```mermaid
erDiagram
    Fact_Sales }o--|| Dim_Medicine : Medicine_ID
    Fact_Sales }o--|| Dim_Branch : Branch_ID
    Fact_Sales }o--|| Dim_Date : Transaction_Date
    Fact_Sales }o--o| Dim_Customer : Customer_ID
    Fact_Sales {
        int Transaction_ID PK
        date Transaction_Date FK
        int Branch_ID FK
        int Medicine_ID FK
        int Customer_ID FK
        string Payment_Method
        int Quantity
        decimal Unit_Price_LKR
        decimal Discount_Rate
        decimal Line_Total_LKR
        decimal Gross_Sales_LKR
        decimal Discount_Amount_LKR
        decimal Calculated_Net_Sales_LKR
        int Days_To_Expiry
    }
    Dim_Medicine { int Medicine_ID PK }
    Dim_Branch { int Branch_ID PK }
    Dim_Date { date Transaction_Date PK }
    Dim_Customer { int Customer_ID PK }
```
`Dim_Medicine`: name, generic, category, dosage form, strength, pack size, supplier, prescription flag. `Dim_Branch`: name, district, province. `Dim_Date`: year, month. `Dim_Customer`: gender, age, city (the source has no customer id, so a customer is a profile).

## Design decisions
- **ELT:** raw text lands in staging untouched; typing, cleaning and rules live in SQL views, so every rule is auditable and re-runnable.
- **Fail fast:** three validation gates sit between staging and the warehouse; a failed gate stops the DAG.
- **Idempotent loads:** dimensions and the fact table insert only missing keys (`NOT EXISTS`); staging is truncated on each load.
- **Honest ML:** time-based split, lag features that use only past months, baselines reported next to models, ranges instead of false precision.
