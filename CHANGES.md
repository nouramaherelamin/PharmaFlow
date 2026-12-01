# What changed in this version

## Dags
- `DWH.py`: removed the hardcoded `sa` password and all credential defaults (env vars only); only `pymssql` is used.
- `DWH.py`: SQL strings were treated as file paths first (long SQL → "file name too long"); now only items ending in `.sql` are files.
- `DWH.py`: result sets are drained (`nextset`) so a `THROW` after a `SELECT` fails the Airflow task.
- `DWH.py`: creates the `dw` schema (was missing); explicit column lists in every `INSERT`; retries = 2 and tags (the example test requires them).
- `DWH.py`: `Fact_Sales` now has `Customer_ID` (joined to `Dim_Customer`) and `Payment_Method`, plus foreign keys; dimensions gained `Pack_Size` and `Supplier_Name`.
- `pharmacy.py`: defaults aligned with the SQL layer (`PharmacyDB`, `stg.pharmacy_raw`); CSV path points to `include/`.
- Both DAGs use the same variable names (`MSSQL_HOST`, `MSSQL_USERNAME`, `MSSQL_PASSWORD`, `MSSQL_DATABASE`).

## sql_transformation
- Files renamed `01_…` to `06_…` to match what the DAG loads; copied to `Dags/include/sql/`.
- Procedures throw before returning a result set, with counts in the message.
- Business rules: Yes/No and payment-method domains, one name per `Branch_ID` and per `Medicine_ID` (protects the dimension primary keys).
- `Pack_Size` converted to `INT` in the clean view and checked in the technical validation.

## Pharmacy_ML
- `app.py`: all forecasts computed once at startup instead of on every request; response notes explain that the price what-if does not change demand and the medicine range matters more than the point estimate.
- `eda.py`: the seasonality chart now averages per calendar month (the old sum double-counted Jan–Jun and looked like seasonality).
- `preprocess.py`: no absolute path in the report; logs ages outside 18–80. `evaluate.py`: no `groupby.apply` deprecation.
- `requirements.txt` pinned to the tested versions; `src/` and `app/` are packages; models, metrics and figures regenerated (revenue and medicine metrics match the originals).

## Repo
- Root README with Mermaid architecture, `docs/architecture.md` (DAG order + star-schema ER), `.gitignore`, `Dags/.env.example`; `.pyc` files, duplicate CSV/README copies and student IDs removed.

## Not changed (known limitations)
Model selection still uses test MAE (Ridge); intervals are one fixed band; `Dim_Customer` is a profile dimension because the data has no customer id; the ML part is not yet fed from the warehouse. The SQL scripts and DAG were not run against a live SQL Server here.
