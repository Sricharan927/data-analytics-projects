# Data Analytics Projects

Two end-to-end data analytics projects built on synthetic data. Each has its own pipeline, tests, screenshots and detailed README.

| Folder | Project | Stack |
|--------|---------|-------|
| [DA-04](DA-04/) | Financial Analytics and Risk Reporting System | Python, SQL (SQLite), scikit-learn, Excel, Power Pivot |
| [DA-03](DA-03/) | Retail and Supply Chain Control Tower | Python, SQL (SQLite), Prophet, Streamlit, Airflow DAG |

## DA-04: Financial Analytics and Risk Reporting System

**Architecture**

```
generate_data -> load_db -> run_queries -> credit_risk -> build_board_pack
  (CSV files)    (SQLite)   (SQL -> CSV)   (scikit-learn)  (Excel workbook)
```

**Features**
- Monthly P&L and budget vs actual variance in SQL, with favorable/unfavorable flags
- Logistic regression credit risk model: ROC AUC 0.712, risk bands with default rates of 5.6%, 16.0% and 40.2%
- Excel board pack (summary, P&L chart, red/green variance sheet, credit risk) and a Power Pivot model with DAX measures
- One-command pipeline with dated copies and optional email, and 6 passing tests

**Run**

```
cd DA-04
pip install -r requirements.txt
python src/run_pipeline.py
python -m pytest tests -v
```

Full details: [DA-04/README.md](DA-04/README.md)

## DA-03: Retail and Supply Chain Control Tower

**Architecture**

```
generate_data -> load_db -> run_queries -> forecast -> alerts
  (CSV files)    (SQLite)   (SQL -> CSV)   (Prophet)   (email/Slack)
                                 |
                      dashboard/app.py (Streamlit)
```

**Features**
- Stock-out risk scoring: 22 Critical and 7 Reorder-now lines out of 120
- Supplier on-time performance, flagging suppliers below 80%
- Prophet demand forecast for 14 days, with 7.7% average MAPE on a held-out test
- Streamlit dashboard with store and category filters, email and Slack alerts, an Airflow DAG file, and 8 passing tests

**Run**

```
cd DA-03
pip install -r requirements.txt
python src/run_pipeline.py
streamlit run dashboard/app.py
python -m pytest tests -v
```

Full details: [DA-03/README.md](DA-03/README.md)

## Tool substitutions

Streamlit replaces Superset, SQLite replaces PostgreSQL, and the Airflow DAG is provided as a definition (not executed on Windows). Power Automate is replaced by a Python pipeline script. Details are in each project README.