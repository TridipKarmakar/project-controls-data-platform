# project-controls-data-platform

> **Synthetic Data Notice:** This repository is a clean rebuild of real-world construction project controls workflows using **100% synthetic data** generated with a fixed seed. No employer, client, or proprietary data, code, or screenshots are used.

## 1. Business Problem

Construction site teams submit monthly progress and procurement updates in inconsistent Excel MIS files (duplicates, mixed date formats, trailing spaces, negative quantities, missing project IDs), while site issues and RFIs arrive through a ticket API. Head Office needs one trustworthy, repeatable view of portfolio progress, delays, procurement status, and open SLA issues along with visibility into which bad records were caught and why.

## 2. Project Scope

### In Scope
* **Sources (synthetic):** 25 projects, 200 activities per project, 18 months of monthly progress Excel files, ~600 procurement PO lines, and a local mock REST API for paginated issues and RFIs (with simulated `429`/`500` errors).
* **Ingestion:** Python loaders that land incoming data untouched into a `raw` schema with audit columns (`_source_file`, `_loaded_at`, `_row_hash`) for idempotent reloads and API retries with a high-water mark.
* **Data Quality & Quarantine:** 6 automated check types (not null, unique, accepted values, range, referential integrity, row-count reconciliation) that route failing rows into a `quarantine` table with the exact failed rule name instead of silently dropping them.
* **Data Model:** Kimball star schema (`fact_progress`, `fact_issue`, `fact_procurement`, `dim_project`, `dim_activity`, `dim_contractor`, `dim_date`) with explicit fact grain and measured SQL query tuning.
* **Delivery & Automation:** GitHub Actions CI (`pytest` + data checks), local Docker Compose support, and a free publicly hosted dashboard.

### Out of Scope
* No custom web frontend or authentication layer.
* No streaming or Airflow orchestration (covered in a separate follow-up project).
* No Spark/lakehouse cloud compute (covered in a separate follow-up project).

## 3. Architecture & Free Hosting Stack


## 3. Architecture & Free Hosting Stack

```text
[Excel MIS Files] ──┐
                    ├──> [Python Ingestion] ──> [raw schema] (untouched + _row_hash **audit information)
[Mock Issues API] ──┘                                 │
                                                      ▼
                                             [6 DQ Check Rules]
                                              ├── Fail ──> [quarantine table + rule name]
                                              └── Pass ──> [marts schema (Star Schema)]
                                                                 │
                                                                 ▼
                                                  [Streamlit Community Cloud]
                                        (Progress | Issues & SLA | Procurement | DQ Health)
```

| Layer | Technology | Cost / Hosting |
| :--- | :--- | :--- |
| **Cloud Warehouse** | Neon Postgres | Free tier (scales to zero when idle) |
| **Public Dashboard** | Streamlit Community Cloud | Free for public GitHub repos |
| **CI/CD** | GitHub Actions | Free for public GitHub repos |
| **Local Dev** | Docker Compose (Postgres + Python) | Local only |

## 4. Planned Repository Structure

```text
project-controls-data-platform/
├─ README.md            # Problem statement, scope, architecture, and run guide
├─ docs/
│  ├─ data_spec.md      # Schemas, tables, and star-schema grain
│  ├─ defects.md        # Seeded defects (D01-D12) and DQ checks
│  ├─ adr/              # Architecture Decision Records
│  └─ diagrams/         # Architecture and ERD diagrams
├─ src/                 # Generator, ingestion, DQ, and dashboard code
├─ sql/                 # DDL, star-schema models, and tuning queries
├─ tests/               # pytest unit and reproducibility tests
├─ .github/workflows/   # CI pipeline
├─ docker-compose.yml   # Local Postgres + ingestion setup
├─ METRICS.md           # Measured results (defect catch rate, runtime, tuning)
├─ RUNBOOK.md           # Operational guide for failures and quarantine
└─ AI_LOG.md            # Log of AI-assisted work and manual changes
```

## 5. How Users Interact With the Platform

* **Site Teams:** Drop monthly Excel MIS files into an incoming folder (simulated locally).
* **Leadership / Head Office:** Open the live Streamlit dashboard URL to view Portfolio Progress, Issues & SLA, Procurement, and the Data Quality Scorecard.
* **Data Engineering / Ops:** Run pipelines via CLI or Docker Compose, inspect structured logs, review `quarantine_rows` and `dq_run_summary`, and follow `RUNBOOK.md` when checks fail.

## 6. Results & Metrics (To Be Filled After Build)

| Metric | Result |
| :--- | :--- |
| Seeded defects caught | TBD |
| Idempotent reload test | TBD |
| Slowest query before / after tuning | TBD |
| Automated test count / CI runtime | TBD |

## 7. Quickstart (Coming Next)

Setup and one-command execution instructions will be added once the data generator and ingestion scripts are implemented.