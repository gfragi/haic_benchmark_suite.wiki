# HAIC Evaluation Workflow

The HAIC Evaluation is the central feature of the platform. It covers the full cycle from configuring an experiment and ingesting interaction logs, through automatically computing collaboration metrics, to exporting structured results.

---

## Workflow Overview

```
┌──────────────────────────────────────────────────────────┐
│  1. Create Config → 2. Ingest Logs → 3. Trigger Eval    │
│          → 4. View Results → 5. Export / Report          │
└──────────────────────────────────────────────────────────┘
```

| Step | Action | Status Change |
|---|---|---|
| 1 | Create Evaluation Configuration | — |
| 2 | Ingest Interaction Logs | `pending` |
| 3 | Trigger Evaluation | `pending` → `running` → `completed` |
| 4 | View & Analyse Results | — |
| 5 | Generate Reports & Export Data | — |

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The Configuration list view showing multiple configurations with their status badges (pending, running, completed).

---

## Step 1 — Create an Evaluation Configuration

An Evaluation Configuration defines the context of your experiment. Every log and evaluation result is tied to one configuration.

### Using the Web Interface

1. Open the application at `http://localhost:8080`.
2. Navigate to **Configurations** in the sidebar → click **New Configuration**.
3. The **Configuration Wizard** guides you through the form fields:

| Field | Required | Description |
|---|---|---|
| Application Name | ✅ | Human-readable name for the HAIC application (e.g., *CT Scan Diagnosis*, *Smart Energy*). |
| AI Model Name | ✅ | Name or identifier of the AI model being evaluated. |
| AI Model Type | ✅ | Classification, Regression, Decision Support, etc. |
| Config Type | — | Optional tag to differentiate experiment types within the same application. |
| Description | — | Free-text description of the evaluation context or objective. |
| Metrics | — | JSON field for custom metric configuration (defaults apply if omitted). |

4. Click **Save**. The configuration is created with status `pending`.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The New Configuration wizard form, fields filled in with an example (e.g., "CT Scan Diagnosis").

> **Tip:** After saving, the wizard automatically prompts you to upload a log file — you can proceed directly to Step 2 without leaving the page.

### Using the REST API

```http
POST /evaluation/config
Content-Type: application/json

{
  "application_name": "CT Scan Diagnosis",
  "ai_model_name": "ResNet-50",
  "ai_model_type": "classification",
  "description": "Pilot evaluation — radiology department, Q1 2026",
  "config_type": "full"
}
```

The response contains the `id` field, which is required for all subsequent steps.

---

## Step 2 — Ingest Interaction Logs

Logs represent recorded interaction sessions between human users and the AI system. Each session captures AI predictions, human reviews, feedback, and timing data.

Two ingestion methods are supported.

### Method A — File Upload (Web UI)

1. Go to **Log Ingestion** in the sidebar.
2. Select the target Evaluation Configuration from the dropdown.
3. Click **Upload Log File** and select a `.json` file from your computer.
4. The system validates the file, stores it in MinIO, and links it to the configuration.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The Log Ingestion page showing the configuration dropdown and file upload button, with a successfully uploaded file listed below.

### Method B — Register via API (Live / Streaming Integration)

External applications can push individual session logs in real-time. Each call appends the session to the aggregated log file for the configuration.

```http
POST /logs/register?configuration_id=42
Content-Type: application/json

{
  "session_id": "sess_001",
  "user_id": "user_anon_7f3a",
  "app_version": "v2.1.0",
  "ai_model_version": "resnet50-v3",
  "start_time": "2026-03-10T09:00:00Z",
  "end_time": "2026-03-10T09:22:14Z",
  "interaction_data": {
    "validation_data": {
      "ai_detection_results": "positive",
      "confidence_level": 0.91,
      "processing_time_seconds": 3
    },
    "review_data": {
      "review_time_seconds": 45,
      "detections_confirmed": 3,
      "false_positives_identified": 1,
      "operator_decision": "approved"
    }
  },
  "retrain_events": [],
  "performance_logs": {
    "resource_utilization": { "cpu": 42, "memory": 68 }
  }
}
```

### Log Structure Reference

| Field | Type | Description |
|---|---|---|
| `session_id` | string | Unique identifier for the session. |
| `user_id` | string | Anonymised identifier for the human operator. |
| `app_version` | string | Version of the pilot application. |
| `ai_model_version` | string | Version of the AI model used in this session. |
| `start_time` / `end_time` | ISO 8601 | Session start and end timestamps. |
| `interaction_data` | object | Core interaction payload: `validation_data`, `review_data`, `alert_data`, etc. |
| `retrain_events` | array | List of model retraining events with before/after metrics. |
| `performance_infrastructure` | object | Hardware specs and network conditions. |
| `performance_logs` | object | Processing times and resource utilisation. |
| `ai_model_data` | object | Model metadata: name, training data, inference time. |
| `decisions` | array | Sequence of timestamped human/AI decision events (used for core metrics). |

### Log Generation Tool (Synthetic Data)

For testing or demos, use the built-in **Log Generator** (sidebar → *Log Generator*):

- **Application Type** — select a predefined domain (e.g., `smart_cities`).
- **Date Range** — start and end dates for generated entries.
- **Number of Logs** — how many session entries to produce.
- **Model Version Range** — simulate different AI model version behaviours.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The Log Generator form with the application type dropdown, date pickers, and number of logs field.

Generated logs match the platform's JSON schema and can be directly uploaded via the Log Ingestion interface.

---

## Step 3 — Trigger Evaluation

Once at least one log file is ingested, you can trigger evaluation. The platform processes all logs for the configuration, **groups sessions by `ai_model_version`**, computes metrics for each group, and stores results in MinIO.

### Via the Web Interface

1. Navigate to **Configurations** and open the relevant configuration.
2. Click the **Evaluate** button. Status changes to `running`.
3. Evaluation runs as a background task. Navigate to **Results** to monitor completion.
4. When complete, status changes to `completed`.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** Configuration detail page showing the "Evaluate" button and the status badge transitioning from "pending" to "running".

### Via the REST API

```http
POST /evaluate/{configuration_id}
```

The process runs asynchronously. Poll the configuration or results list to detect completion.

> **How it works internally:** For each `ai_model_version` group — compute per-session KPIs → mean-aggregate across sessions → organise into 6 metric categories → save JSON result to MinIO → record reference in PostgreSQL.

---

## Step 4 — View & Analyse Results

Navigate to **Evaluation Results** in the sidebar. Click any result to open a detailed breakdown.

### Metric Categories

Results are organised into six categories covering the full spectrum of HAIC quality:

| Category | Metrics |
|---|---|
| **Effectiveness** | Prediction Accuracy, Precision, Recall, Overall System Accuracy, Model Improvement Rate |
| **Efficiency** | Response Time, Task Completion Time, Error Reduction Rate, Resource Utilisation, Teaching Efficiency, Correction Efficiency, Knowledge Retention |
| **Adaptability & Learning** | Feedback Impact, Adaptability Score, Impact of Corrections, Learning Efficiency, Objective Fulfillment Rate |
| **Collaboration & Interaction** | AI Assistance Rate, Human-AI Agreement Rate, Decision Effectiveness, Time to Resolution, Human Effort Saved |
| **Trust & Safety** | Trust Score, Confidence, Safety Incidents, System Reliability |
| **Robustness & Generalisation** | Adversarial Robustness, Domain Generalisation |

### Available Views

- **Grouped Metrics** — bar charts comparing metric categories across AI model versions.
- **Core Metrics Summary** — aggregated pillar scores computed from the decisions event stream.
- **Core Metrics by Agent** — breakdown by agent type (human vs. AI).
- **Visualisation Page** — time-series and trend charts across evaluation dates.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** Evaluation result detail page showing grouped metric bar charts across two AI model versions.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** Core Metrics Summary panel showing pillar scores (effectiveness, efficiency, collaboration, trust).

---

## Step 5 — Generate Reports & Export Data

### PDF Report

```http
GET /reporting/generate-report
```

Or navigate to **Reports** in the sidebar → click **Generate Report**. A PDF summarising all evaluation results is produced and downloaded.

### Aggregated Data

```http
GET /reporting/aggregate-by-date
GET /reporting/time-series-data
```

### Download Raw Files

```http
GET /logs/{config_id}                         # list all log files for a config
GET /logs/download/{config_id}?object_key=..  # get a pre-signed download URL
```

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The Reports page showing the "Generate Report" button and a list of previously generated reports.

---

*Next: [SUS & Ethics Survey →](SUS-and-Ethics-Survey)*
