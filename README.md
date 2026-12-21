# PharmaStock AI

A pharmacy inventory and purchasing decision-support platform built around batch-level stock, demand forecasting, expiry monitoring, and explainable reorder recommendations.

> **Demo environment:** the bundled data is synthetic. It is clearly labelled in the application and reports. This project is not validated on real pharmacy operations and does not provide medical advice. Purchasing decisions remain under human control.

## Why this project

Pharmacies need to balance availability, expiry waste, supplier lead times, and purchasing costs. PharmaStock AI brings these operational signals into one workflow so that stock risks and proposed actions can be inspected before anyone acts.

## Core capabilities

| Area | What is included |
|---|---|
| Inventory | Medicine catalogue, batch-level stock, movement ledger, receipts, dispensing, returns, write-offs and adjustments |
| FEFO | First-expiry-first-out dispensing and batch-aware expiry monitoring |
| Forecasting | 7-, 30- and 60-day demand forecasts; baseline and machine-learning models; rolling-origin evaluation |
| Shortage risk | Lead time, open orders, safety stock and demand variability combined into an explainable risk assessment |
| Replenishment | Reorder-point and order-up-to calculations, minimum order quantities, scenario comparison and draft purchase orders |
| Suppliers | Delivery tracking, lead-time measurements, fill rate, on-time rate and price comparisons |
| Analytics | Operational KPIs, charts, filters, reports and notification history |
| Data import | Validated CSV imports with row-level feedback and all-or-nothing processing |
| Assistant | Rules-based, tenant-scoped inventory assistant that declines clinical questions |
| Security | Authentication, role-based access, tenant isolation, rate limiting and audit logging |

## Forecasting and evaluation

The forecasting module compares moving-average baselines with ETS, SARIMA, Random Forest and LightGBM approaches. Evaluation uses rolling-origin validation and reports MAE, RMSE and WAPE.

On the included synthetic evaluation runs, ETS consistently improved on the moving-average baseline. More complex models were competitive but did not consistently outperform ETS. The nominal 80% forecast interval covered approximately 73–76% of held-out days, so its uncertainty range is somewhat optimistic.

These results are software-development evidence on generated data, not evidence of real-world pharmacy forecasting performance. See [docs/MODEL_EVALUATION.md](docs/MODEL_EVALUATION.md).

## Architecture and stack

- **Backend:** Python, FastAPI, SQLAlchemy, Alembic
- **Frontend:** React, TypeScript
- **Database:** SQLite for the verified local test setup; PostgreSQL support is provided through Docker configuration
- **Analytics:** pandas and scikit-learn, with statistical forecasting methods
- **Testing:** pytest
- **Deployment tooling:** Docker Compose

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for design and operational notes.

## Run locally

### Windows setup scripts

Requirements: Python 3.12 and Node.js LTS.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1
powershell -ExecutionPolicy Bypass -File scripts\start.ps1
```

The PowerShell scripts are provided but have not been verified by the author on Windows. If they fail, use the manual setup below.

### Docker

```bash
cp .env.example .env
# Set POSTGRES_PASSWORD and a strong SECRET_KEY in .env
docker compose up --build
```

The intended local addresses are the frontend at http://localhost:3000 and API documentation at http://localhost:8000/docs.

### Manual setup

```bash
cd backend
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
echo DATABASE_URL=sqlite:///dev.db > .env
alembic upgrade head
uvicorn app.main:app --reload
```

In a second terminal:

```bash
cd frontend
copy .env.example .env.local
npm install
npm run dev
```

Then register a pharmacy, load the synthetic demo data from Settings, and run forecasts from Demand Forecasting.

## Verification

The repository documents **81 passing backend tests** on SQLite, frontend type-check/build verification, migration checks, and HTTP-level checks of selected authentication and CSV-import behaviour.

Not verified: Docker/PostgreSQL operation, real concurrent row locking, the Celery worker, PowerShell setup scripts, full browser click-through, and forecast accuracy on real pharmacy data.

## Important limitations

- Demo data is synthetic; no real pharmacy dataset is included.
- The forecast interval is under-covering in the current synthetic evaluation.
- Shortage calibration and expiry-outcome performance need labelled operational data.
- The current design supports one pharmacy location; inter-location transfers are not implemented.
- Experimental Q-learning did not demonstrate an advantage over a cost-tuned classical policy.
- This is a portfolio / learning project, not a production-ready clinical or purchasing system.

## Further documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Model evaluation](docs/MODEL_EVALUATION.md)
- [RL experiment](docs/RL_EXPERIMENT.md)
- [CSV import guide](docs/IMPORTING_DATA.md)
