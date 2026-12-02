## 👥 Team Members

| # | Track | Program | Cohort | Group | Student ID | Name |
|:-:|:---:|:---:|:---:|:---:|:---:|:---|
| 11 | CLS | AI & Data Science | Microsoft Data Engineer | ONL5_AIS5_S3 | 21157782 | محمد علام عبد الحميد محمد |
| 12 | CLS | AI & Data Science | Microsoft Data Engineer | ONL5_AIS5_S3 | 21155658 | نورا ماهر محمد الأمين |
| 13 | CLS | AI & Data Science | Microsoft Data Engineer | ONL5_AIS5_S3 | 21155415 | أحمد محمد يحيى محمد |
| 14 | CLS | AI & Data Science | Microsoft Data Engineer | ONL5_AIS5_S3 | 21126652 | ندى علاء علي شعبان |
| 15 | CLS | AI & Data Science | Microsoft Data Engineer | ONL5_AIS5_S3 | 21160724 | بسنت عارف محمد صلاح الدين خربوش |

### 📌 Project
# PharmaFlow — Pharmacy Data Engineering & Analytics Platform
<p align="center">
  <img src="pharmaflow-project-overview.png" alt="PharmaFlow Project Overview" width="100%">
</p>

<p align="center">
  <strong>Microsoft Data Engineer Initiative · AI & Data Science Track · Group ONL5_AIS5_S3</strong>
</p>

End-to-end data project: raw pharmacy sales (CSV) → **Apache Airflow** ingestion → **SQL Server** staging, cleaning and validation → **star-schema Data Warehouse** → **ML forecasting + Flask dashboard**.

> Microsoft Data Engineer initiative · AI & Data Science track · Group ONL5_AIS5_S3

**Dataset:** `Pharmacy_OLTP_SLStyle_18Months.csv` — 50,000 transactions, Jan 2022 – Jun 2023, 7 branches, 148 medicines, 15 categories (LKR). The data looks synthetic and very stable month to month.

## Architecture
```mermaid
flowchart LR
    CSV[(Pharmacy OLTP CSV)] --> A1
    subgraph AF[Airflow - Dags/]
        A1[pharmacy_csv_to_sql_server]
        A2[pharmacy_dwh_pipeline]
    end
    subgraph SQL[SQL Server - PharmacyDB]
        S[(stg.pharmacy_raw)] --> V[clean views] --> P[3 validation gates] --> DW[(dw star schema)]
    end
    A1 --> S
    A2 --> P
    CSV --> ML
    subgraph ML[Pharmacy_ML/]
        M[features + models] --> APP[Flask dashboard]
    end
```
Details, DAG order and the star-schema ER diagram: [`docs/architecture.md`](docs/architecture.md). Project plan: [`docs/PharmaFlow_Project_Plan.html`](docs/PharmaFlow_Project_Plan.html).

## Repository structure
```
PharmaFlow/
├── Dags/                 Astro project: dags/ (pharmacy.py, DWH.py), include/sql/, tests/, .env.example
├── sql_transformation/   01..06 SQL scripts (clean schema, views, 3 validation procedures)
├── Pharmacy_ML/          src/ pipeline, app/ Flask dashboard, models/, data/, reports/, notebooks/
├── docs/                 architecture.md, project plan
├── CHANGES.md            what was fixed in this version
└── README.md
```

## Team and ownership
| Area | Owner |
|---|---|
| Dags (Airflow, ingestion into SQL Server) | Ahmed Mohamed Yehia |
| sql_transformation (cleaning, business rules, validation) | Nada Alaa Ali Shaaban |
| Pharmacy_ML (analysis, forecasting, demand model, app) | Noura Maher Elamin |

## Quick start
1. **Ingest + warehouse** (`Dags/`): copy `.env.example` to `.env` and fill in the SQL Server login, copy the CSV into `Dags/include/`, run `astro dev start`, trigger `pharmacy_csv_to_sql_server` then `pharmacy_dwh_pipeline`. See [`Dags/README.md`](Dags/README.md).
2. **SQL layer** (`sql_transformation/`): deployed automatically by the DWH DAG; see its README for the rules.
3. **ML dashboard** (`Pharmacy_ML/`):
   ```bash
   cd Pharmacy_ML && pip install -r requirements.txt
   python run_pipeline.py && python -m app.app      # http://localhost:5000
   ```

## ML results (train to 2023-03, test Apr–Jun 2023)
| Model | MAE (LKR) | R² | WAPE |
|---|---|---|---|
| Baseline: 3-month mean | 30,244 | 0.818 | 21.0% |
| **Ridge (selected)** | **28,899** | **0.832** | **20.1%** |
| RandomForest | 29,761 | 0.824 | 20.7% |
| GradientBoosting | 30,476 | 0.816 | 21.2% |

The gain over a simple average is ~4% and within CV noise; the medicine-unit model ties with the average (R² ≈ 0). Full limitations: [`Pharmacy_ML/README.md`](Pharmacy_ML/README.md).

## Security
No credentials in code: secrets live in `Dags/.env` (git-ignored) or Airflow Connections. A password used to be hardcoded in an earlier `DWH.py` — **change it and treat it as exposed** (it is in git history). Do not publish personal data (student IDs) in this repo.

