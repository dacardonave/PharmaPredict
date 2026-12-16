# PharmaPredict — Perpetual Pharmacy Inventory Management

**Mercy University · CISC 520 · Fall 2026 · Team project**

PharmaPredict is a Python desktop application backed by **MySQL** for tracking pharmacy inventory at the batch/lot level. The prototype covers inventory transactions, purchasing and receiving, FEFO guidance, stock alerts, inventory valuation and audit queries.

> **Project status:** Academic prototype with a read-only forecasting extension. The original work breakdown records the planning phase.

## Team responsibilities

| Contributor | Contribution |
| --- | --- |
| Daniel Cardona | Database & Data Engineering Lead |
| Dare Akinpelu | Backend, Desktop Application & Integration Lead |
| Gerald Akorli | Demand forecasting, model evaluation and inventory recommendations |

## Demand forecasting

After importing the synthetic workbook, open **Analytics > Advanced demand forecasting** and select **Train / refresh forecasts**. Compare 7-, 14- and 30-day estimates, review held-out errors and export the results to CSV. The app suggests whole packages without placing orders or changing stock.

See the [forecasting guide](docs/ADVANCED_FORECASTING.md) and [Phase III slides](docs/report/PharmaPredict_Phase_III_Presentation.pptx).

## Technology plan

- MySQL 8+ database, keys, constraints, stored routines, views and transactions
- Python 3, SQLAlchemy 2, Alembic and pandas for the backend and import pipeline
- PySide6 (Qt) desktop interface; matplotlib for dashboard charts
- pytest and a reproducible local installation

## Important business invariants

- Batch on-hand balance is the **sum of signed inventory transactions** for that batch.
- Opening stock batches may lack purchase-order receipt lineage. Do not require a receipt link for those lots.
- FEFO applies only to eligible, unexpired lots with positive available stock.
- Package quantities and medication inventory units must not be mixed.
- Purchases or adjustments proposed by an assistant require explicit human approval.
- Synthetic records do **not** establish production pharmacy regulatory compliance.

## Roadmap and issue tracking

- [Work breakdown (CSV)](docs/WORK_BREAKDOWN.csv): 54 implementation and academic tasks.
- [Architecture](docs/ARCHITECTURE.md): proposed module boundaries and business rules.
- [Team charter](docs/TEAM_CHARTER.md): working agreements and peer-review expectations.
- [Academic deliverables](docs/COURSE_DELIVERABLES.md): instructor's three-phase checklist.

A GitHub Projects board is created and linked to this repository by the accompanying setup script. Its views can be configured in GitHub as a Board grouped by **Status**, a Table grouped by **Team Member**, and a Roadmap by planned dates.

## Local development

The application runs: after installing the database (`docs/LOCAL_SETUP.md`) start it with `python -m app` (step by step in `docs/USER_GUIDE.md`). Keep your MySQL credentials in `.env` (never commit them). Synthetic dataset workbooks belong in the `data/` directory and should be reviewed before publication.
