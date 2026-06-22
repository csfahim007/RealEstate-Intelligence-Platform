# 🏠 Real Estate ML Platform

A production-style ML system for house price prediction — built to demonstrate the full ML engineering lifecycle, not just a model behind an endpoint.

This isn't `React → FastAPI → model.pkl`. It's data ingestion, validation, versioned feature pipelines, experiment tracking, model registry with lifecycle management, async training, drift detection, and observability — wired together the way a real platform team would build it.

---

## Table of Contents

- [Overview](#overview)
- [Why This Exists](#why-this-exists)
- [Roles & Capabilities](#roles--capabilities)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Backend Services](#backend-services)
- [Data & Storage Layout](#data--storage-layout)
- [Training Pipeline](#training-pipeline)
- [Prediction Service Behavior](#prediction-service-behavior)
- [Monitoring & Drift](#monitoring--drift)
- [Frontend Structure](#frontend-structure)
- [Getting Started](#getting-started)
- [Roadmap](#roadmap)
- [Known Scope Choices](#known-scope-choices)
- [What This Demonstrates](#what-this-demonstrates)
- [License](#license)

---

## Overview

Users can predict house prices and get a **prediction interval** (not a fabricated confidence score), view their prediction history, compare properties, and browse market analytics. Analysts upload and validate datasets and trigger training. Admins manage the model lifecycle — promoting, rolling back, and monitoring for drift.

## Why This Exists

Most "ML engineer" portfolio projects stop at training a model and exposing `/predict`. This project instead treats the price prediction as the *business problem* and builds the surrounding system an ML engineer is actually responsible for: data validation, versioning, experiment tracking, deployment, monitoring, and retraining.

---

## Roles & Capabilities

| Role | Can do |
|---|---|
| **User** | Predict prices, view history, compare properties, browse market analytics |
| **Analyst** | Upload datasets, explore data, trigger training jobs |
| **Admin** | Promote/rollback/archive models, monitor drift and system health, view audit logs |

---

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind, Shadcn/UI, TanStack Query, React Router, Recharts |
| Backend | FastAPI, SQLAlchemy, Alembic, JWT auth |
| Database | PostgreSQL (metadata only) |
| Object Storage | MinIO / S3 (raw data, processed data, features, MLflow artifacts) |
| ML | scikit-learn, XGBoost, LightGBM, CatBoost |
| Data Validation | Great Expectations |
| Experiment Tracking | MLflow (Postgres backend, MinIO artifact store) |
| Async Processing | Celery + Redis |
| Monitoring | Prometheus, Grafana, Evidently AI |
| Infra | Docker Compose, GitHub Actions (CI/CD), AWS (EC2 → ECS → EKS) |

---

## Architecture

```text
                          Users
                            │
                            ▼
                   React Frontend (TS + Vite)
                            │
                            ▼
                 FastAPI API Gateway (JWT auth on every route)
                            │
        ┌───────────┬───────────────┬───────────────┬────────────────┐
        ▼           ▼               ▼               ▼                ▼
      Auth      Prediction      Training         Dataset       Model Mgmt
      Svc          Svc            Svc             Svc             Svc
        │            │              │               │                │
        │            │              ▼               ▼                ▼
        │            │         Redis Queue ──► Celery Workers ──► Training
        │            │              │                                Pipeline
        │            ▼              │                                  │
        │     Production Model      │                                  │
        │     (cached in memory,    │                                  │
        │      reloaded via Redis   │                                  │
        │      pub/sub on promote)  │                                  │
        │            │              │                                  │
        └────────────┴──────────────┴───────────► PostgreSQL ◄──────────┘
                                                  (metadata only:
                                                   users, predictions,
                                                   datasets, jobs,
                                                   model registry rows)

──────────────────────────── MLOps Layer ─────────────────────────────

Dataset Upload ──► MinIO/S3 (raw/ processed/ features/)
                        │
                        ▼
              Great Expectations Validation
              (fail ⇒ job marked Failed, pipeline stops here)
                        │
                        ▼
              Feature Pipeline (single fitted object,
              shared by train + serve — no train/serve skew)
                        │
                        ▼
                  Train Candidate Models
        (Linear Regression, RF, XGBoost, LightGBM, CatBoost)
                        │
                        ▼
              MLflow Tracking Server
              (backend: Postgres · artifacts: MinIO)
                        │
                        ▼
              Model Registry: Dev → Staging → Production → Archived
              (promotion is a manual, human-gated action —
               no auto-promotion on metric improvement, by design)
                        │
                        ▼
              Production Model (bundled: preprocessing + estimator
              as one serialized artifact, so a loaded model always
              matches the exact transform it was trained with)

────────────────────────── Monitoring Layer ──────────────────────────

        Prometheus  (pulls metrics)
         ╱     │      ╲
        ╱      │       ╲
   Gateway  Prediction  Training
              Service    Service
                │
                ▼
            Grafana  (visualizes Prometheus)

   Prediction Logs (features, prediction, timestamp, model version)
                │
                ▼
            Evidently  (training data vs production data:
                         data drift / feature drift / target drift)

────────────────────────────── Async Layer ───────────────────────────

   FastAPI ──► Redis (Celery broker + token blacklist on logout
                       + optional cache for hot/recent predictions)
                  │
                  ▼
            Celery Workers ──► long-running jobs (training, batch eval)
```

**Design notes:**
- Model reload on promotion is event-driven (Redis pub/sub), not polling.
- Feature pipeline is serialized **with** the model as one artifact — no train/serve skew.
- Validation failures stop the pipeline and mark the job `Failed`, with a stored report.
- Promotion is a manual, human-gated action by design.
- Redis serves three concrete purposes: Celery broker, token blacklist, optional prediction cache.
- Monitoring is pull-based (Prometheus scrapes), fanning out to Grafana.

---

## Backend Services

| Service | Responsibility |
|---|---|
| **Auth Service** | Register, login, JWT issuance/refresh, role-based access, logout via Redis blacklist |
| **Prediction Service** | Loads Production model once at startup, caches in memory, reloads on promotion event, serves `/predict`, logs every prediction |
| **Training Service** | Accepts `POST /training/start`, enqueues job to Celery, returns `job_id` immediately, exposes job status |
| **Dataset Service** | Handles upload, stores raw files in MinIO/S3, runs Great Expectations validation, writes metadata to Postgres, basic upload safety checks |
| **Model Management Service** | Exposes registry state, handles promote/rollback/archive, fires promotion events to Redis |

---

## Data & Storage Layout

**PostgreSQL — metadata only:**
- Users, roles
- Predictions (input, output, interval, timestamp, model version, user)
- Datasets (version ID, hash, timestamp, status — not the files)
- Training jobs (status, params, metrics)
- Model registry rows (version, stage, metrics)
- Audit log (logins, predictions, training jobs, promotions)

**MinIO/S3 — actual files:**
- `raw/` — uploaded datasets as-is
- `processed/` — validated/cleaned data
- `features/` — feature-engineered datasets
- MLflow artifacts (models, plots, feature importance)

---

## Training Pipeline

```text
Dataset Upload
      ↓
Great Expectations Validation ──(fail)──► Job marked Failed, report stored, stop
      ↓ (pass)
Feature Pipeline.fit_transform()
      ↓
Train candidate models (Linear Reg, RF, XGBoost, LightGBM, CatBoost)
      ↓
Evaluate (RMSE, MAE, R², inference latency)
      ↓
Log params/metrics/artifacts to MLflow
      ↓
Register best model (bundled with fitted feature pipeline) → stage: Development
      ↓
Manual review → Staging → manual promotion → Production → (eventually) Archived
```

Runs asynchronously via Celery — the API returns a `job_id` immediately and never blocks on training.

---

## Prediction Service Behavior

- **Startup:** load current Production model (preprocessing + estimator bundle) into memory once
- **Request:** `MODEL.predict(...)` directly — no per-request model loading
- **Promotion event:** subscribed to Redis pub/sub; reloads the new Production model without restarting
- **Output:** predicted price + prediction interval + model version (no fabricated confidence score)
- **Logging:** every request's input features, output, timestamp, and model version persisted for drift monitoring

---

## Monitoring & Drift

- **Prometheus** scrapes API Gateway, Prediction Service, Training Service (latency, error rate, requests/sec, CPU/mem)
- **Grafana** visualizes Prometheus metrics
- **Evidently** compares training data distribution against logged production inputs to flag data, feature, and target drift
- Drift beyond threshold → triggers a new training job through the same async pipeline

---

## Frontend Structure

```text
src/
├── pages/
│   ├── Login
│   ├── Dashboard
│   ├── Prediction
│   ├── History
│   ├── Datasets       (Analyst/Admin)
│   ├── TrainingJobs   (Analyst/Admin)
│   └── Models         (Admin)
├── components/
├── hooks/
├── services/
├── store/
└── routes/
```

---

## Getting Started

> 🚧 Setup instructions will be filled in as the project is built. Suggested target for v1:

```bash
git clone https://github.com/<your-username>/real-estate-ml-platform.git
cd real-estate-ml-platform

# copy and fill in environment variables
cp .env.example .env

# spin up the full stack: FastAPI, Postgres, MinIO, Redis, MLflow
docker-compose up --build
```

| Service | URL |
|---|---|
| Frontend | `http://localhost:5173` |
| API Docs (Swagger) | `http://localhost:8000/docs` |
| MLflow UI | `http://localhost:5000` |
| MinIO Console | `http://localhost:9001` |
| Grafana | `http://localhost:3000` |

---

## Roadmap

- [ ] Phase 1 — Auth API (FastAPI, Postgres, JWT)
- [ ] Phase 2 — Basic training/prediction scripts (`train.py`, `predict.py`)
- [ ] Phase 3 — Prediction API
- [ ] Phase 4 — MLflow experiment tracking
- [ ] Phase 5 — Dataset versioning (MinIO)
- [ ] Phase 6 — Model registry & lifecycle
- [ ] Phase 7 — Dockerization
- [ ] Phase 8 — CI/CD (GitHub Actions)
- [ ] Phase 9 — Monitoring (Prometheus/Grafana)
- [ ] Phase 10 — ML monitoring (Evidently)
- [ ] Phase 11 — Cloud deployment (EC2 → ECS → EKS)

---

## Known Scope Choices

- **Forgot Password** requires an email/SMTP provider — stubbed/skipped for v1.
- **Promotion is manual**, not threshold-automated — a deliberate human-in-the-loop choice.
- **File upload security** (size limits, Excel formula/macro scanning) is required before exposing this beyond local dev.

---

## What This Demonstrates

| Domain | Demonstrated |
|---|---|
| Backend Engineering | FastAPI, PostgreSQL, SQLAlchemy, JWT auth, role-based access |
| ML | Feature engineering, multi-model training, evaluation |
| MLOps | MLflow, model registry with lifecycle + manual gating, train/serve parity, dataset versioning |
| Async/Infra | Celery + Redis for non-blocking training, event-driven model reload |
| Observability | Prometheus + Grafana, Evidently AI |
| DevOps | Docker Compose, CI/CD, cloud deployment path |
| Frontend | React + TypeScript dashboard for three distinct roles |

---

## License

MIT
