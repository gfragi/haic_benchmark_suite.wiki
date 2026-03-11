# HAIC Benchmark Suite — User Guide

> **Human-AI Collaboration Evaluation Platform**
> An open-source web platform to evaluate, measure, and monitor Human-AI Collaboration (HAIC).

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** Home page / dashboard overview showing the main navigation sidebar and landing screen.

---

## What Is the HAIC Benchmark Suite?

The HAIC Benchmark Suite provides researchers, developers, and pilot partners with a structured environment to:

- Ingest Human-AI interaction logs
- Compute collaboration metrics automatically
- Collect usability and ethics feedback from end users
- Assess algorithmic fairness across sensitive groups

The platform is built on **FastAPI** (backend), **Vue 3 / Vuetify** (frontend), **PostgreSQL** (structured data), and **MinIO** (object storage for logs and results).

---

## Three Core Features

| Feature | Description |
|---|---|
| **[HAIC Evaluation Workflow](HAIC-Evaluation-Workflow)** | End-to-end workflow: create a configuration, ingest interaction logs, automatically compute collaboration metrics, and export results. |
| **[SUS & Ethics Survey](SUS-and-Ethics-Survey)** | Collect and aggregate System Usability Scale (SUS) and ethics perception responses. Compare scores across versions and pilot deployments. |
| **[Fairness Evaluation](Fairness-Evaluation)** | Upload model predictions with sensitive feature labels to measure demographic parity, equalized odds, and accuracy disparities across groups. |

---

## Quick Navigation

- 🚀 [Installation & Setup](Installation-and-Setup)
- 🔄 [HAIC Evaluation Workflow](HAIC-Evaluation-Workflow)
- 📋 [SUS & Ethics Survey](SUS-and-Ethics-Survey)
- ⚖️ [Fairness Evaluation](Fairness-Evaluation)
- 📡 [API Reference](API-Reference)
- 🔧 [Troubleshooting](Troubleshooting)

---

## Architecture Overview

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** `haic_mvp_architecture.png` — the architecture diagram already in the repository root. Embed it here.

The backend runs on `http://localhost:8000` and exposes a REST API (Swagger UI at `/docs`).
The frontend runs on `http://localhost:8080`.
