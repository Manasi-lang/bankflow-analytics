# bankflow-analytics
End-to-end banking data engineering pipeline using PySpark, SQL and Medallion Architecture.

# BankFlow Analytics

### End-to-End Banking Data Engineering & Analytics Pipeline

**Author:** Mansi Shimpi  
**MSc Data Science | University of Bristol**

## Project Overview

BankFlow Analytics is an end-to-end data engineering
project that simulates banking transaction processing,
data quality management and financial analytics using
PySpark, SQL and Medallion Architecture.

The project transforms synthetic raw banking data into
validated, business-ready analytical datasets.

## Key Results

| Performance Metric | Result |
|---|---:|
| Raw transactions processed | 100,500 |
| Clean transactions | 98,900 |
| Invalid records quarantined | 1,100 |
| Duplicate records removed | 500 |
| Data quality pass rate | 98.41% |
| Automated tests passed | 12/12 |

## Technology Stack

- Python
- Apache PySpark 3.5.5
- Spark SQL
- Pandas and NumPy
- Apache Parquet
- SQLite
- Plotly
- Google Colab
- Git and GitHub

## System Architecture

```mermaid
flowchart TD
    A[Synthetic Banking Data] --> B[Bronze - Raw CSV]
    B --> C[PySpark ETL Pipeline]
    C --> D[Silver - Clean Parquet]
    C --> E[Quarantine - Invalid Records]
    D --> F[Gold - Business Analytics]
    F --> G[SQLite Warehouse]
    F --> H[Financial Visualisations]
    G --> I[Automated Reconciliation]
```

## Data Engineering Implementation

- Generated 100,500 synthetic banking records.
- Implemented explicit schema enforcement.
- Validated transaction amounts and customer IDs.
- Handled missing values and duplicate transactions.
- Stored validated records in Apache Parquet format.
- Quarantined invalid transactions.
- Developed analytical SQL queries.
- Implemented database indexing.
- Automated data quality and financial reconciliation.

## Financial Analytics

The project analyses:

- Monthly transaction volumes
- Transaction category performance
- Geographical banking activity
- Customer transaction rankings
- Banking channel failure rates
- Operational banking KPIs

## SQL Concepts Demonstrated

- Aggregate functions
- GROUP BY
- CASE WHEN
- Common Table Expressions (CTEs)
- DENSE_RANK window functions
- Database indexing
- Financial reconciliation

## Automated Testing

All 12 automated validation checks passed,
including:

- Record count validation
- Transaction ID uniqueness
- Missing value validation
- Positive transaction amounts
- Duplicate removal
- SQL warehouse reconciliation
- Financial amount reconciliation

## How to Run

1. Download the Jupyter notebook.
2. Open the notebook in Google Colab.
3. Connect to a Python runtime.
4. Execute the PySpark installation cell.
5. Run all remaining cells sequentially.
6. Review the generated analytics and test reports.

## Project Limitations

This project uses synthetic banking data for
educational and portfolio purposes.

PySpark runs in local mode within Google Colab,
rather than a production distributed cluster.

## Future Enhancements

- AWS S3 and Glue integration
- Apache Airflow orchestration
- Apache Kafka streaming
- Incremental data processing
- CI/CD automation
- Streamlit dashboard deployment

## Author

**Mansi Shimpi**

MSc Data Science, University of Bristol

- [LinkedIn](https://www.linkedin.com/in/mansi-shimpi87)
- [GitHub](https://github.com/Manasi-lang)
