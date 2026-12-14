# Loan Portfolio & Repayment Risk Analytics

An end-to-end data engineering project on **Databricks** that ingests raw banking data (customers, loans, repayments, collections), processes it through a **Bronze → Silver → Gold medallion architecture** with built-in data quality validation, and serves repayment-risk insights through an **AI/BI dashboard**.

---

## Business Problem

Banks need to know which loans are at risk of default, how repayments are trending, and how effective collection efforts are. This project builds a reliable, automated pipeline that turns raw transactional files into analytics-ready tables so risk and portfolio teams can monitor:

- Overall loan portfolio size and composition
- Repayment performance and delinquency trends
- Customer segments with higher default risk
- Collections effectiveness and recovery

---

## Tech Stack

| Layer | Tools |
|---|---|
| Platform | Databricks |
| Processing | PySpark, Spark SQL |
| Storage | Delta Lake |
| Pipeline | Lakeflow Spark Declarative Pipelines (SDP) |
| Orchestration | Databricks Workflows |
| Visualization | Databricks AI/BI Dashboard |

---

## architecture

### Pipeline Overview

![Pipeline](pipeline.png)

### Pipeline Dependency Graph

Lakeflow SDP resolves the dependencies between tables automatically. Each source file flows through its own Bronze, Silver-validated and Silver valid/rejected tables before feeding the Gold layer.

![architecture](architecture.png)

| Layer | Tables | Purpose |
|---|---|---|
| **Source** | `customers.csv`, `loans.csv`, `repayments.csv`, `collections.csv` | Raw input files |
| **Bronze** | `bronze_customers`, `bronze_loans`, `bronze_repayments`, `bronze_collections` | Raw ingestion of the CSV files as-is |
| **Silver (validated)** | `silver_*_validated` | Cleaned and type-cast data with data quality rules applied |
| **Silver (valid / rejected)** | `silver_customers`, `silver_loans`, `silver_repayments`, `silver_collections` and `silver_*_rejected` | Records passing validation go to the valid tables, failing records are quarantined in the rejected tables for review |
| **Gold** | 4 Gold tables | Business-level aggregates and KPIs feeding the dashboard |

**Data quality approach:** instead of dropping bad records silently, every entity is split into a *valid* and a *rejected* table. This keeps the Silver layer clean while preserving rejected rows for auditing and debugging.

---

## Workflow Orchestration

The pipeline is orchestrated by the Databricks Workflow `banking_analytics_workflow`.

![Workflow](work_flow.png)

| Step | Type | Description |
|---|---|---|
| **Trigger** | Manual / Scheduled | Run manually first, then schedule after testing |
| **Task 1** | Pipeline task | Runs the Lakeflow SDP pipeline (Bronze, Silver, Gold) |
| **Task 2** | Notebook task (optional) | `banking_validation` checks row counts of all tables |
| **Task 3** | Confirmation | Confirms successful execution |

Each task runs only if the previous one succeeds.

---

## Dataset

| File | Description |
|---|---|
| `customers.csv` | Customer demographic and profile details |
| `loans.csv` | Loan accounts: amount, terms, status |
| `repayments.csv` | Repayment transactions against loans |
| `collections.csv` | Collection activity on overdue accounts |

---

## Dashboard

Built with Databricks AI/BI on top of the Gold tables.

![Dashboard 1](dashboard1.png)
![Dashboard 2](dashboard%202.png)
![Dashboard 3](dashboard%203.png)

---

## Repository Structure

```
loan-portfolio-and-Repayment/
├── README.md
├── customers.csv
├── loans.csv
├── repayments.csv
├── collections.csv
├── pipeline.png
├── architecture.png
├── work_flow.png
├── dashboard1.png
├── dashboard 2.png
└── dashboard 3.png
```

---

## How to Run

1. Upload the four CSV files to a Databricks **Volume** (Unity Catalog).
2. Create the Lakeflow Spark Declarative Pipeline with the Bronze, Silver and Gold definitions.
3. Run the pipeline and verify the Delta tables in each layer, including the `*_rejected` tables.
4. Create the `banking_analytics_workflow` job with the pipeline task, the `banking_validation` notebook task and the confirmation step.
5. Run the workflow manually, then add a schedule once it passes.
6. Build the AI/BI dashboard on top of the Gold tables.

---

## Key Learnings

- Designing a medallion architecture with Delta Lake
- Building declarative pipelines with Lakeflow SDP and automatic dependency resolution
- Implementing data quality with valid/rejected record splitting
- Orchestrating multi-task pipelines with Databricks Workflows
- Turning Gold-layer tables into business dashboards

---

## Author

**Kopuri Poojitha**
Data Analytics | Python · SQL · Power BI · Databricks

[GitHub](https://github.com/Kopuripoojitha)
