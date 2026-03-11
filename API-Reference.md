# API Reference

The full interactive API documentation is available at **http://localhost:8000/docs** (Swagger UI) when the backend is running.

---

## Evaluation Configuration

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/evaluation/config` | List all evaluation configurations. |
| `POST` | `/evaluation/config` | Create a new evaluation configuration. |
| `GET` | `/evaluation/config/{id}` | Get a configuration by ID. |

---

## Log Ingestion

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/logs/upload?configuration_id={id}` | Upload a JSON log file for a configuration. |
| `POST` | `/logs/register?configuration_id={id}` | Register a single session log via API (streaming). |
| `GET` | `/logs/{config_id}` | List all log files stored for a configuration. |
| `GET` | `/logs/download/{config_id}?object_key=..` | Get a pre-signed MinIO download URL for a log file. |
| `DELETE` | `/logs/{config_id}/{log_name}` | Delete a specific log file. |

---

## Evaluation

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/evaluate/{configuration_id}` | Trigger evaluation (runs as background task). |
| `GET` | `/evaluate/metrics` | List all available metrics grouped by category with descriptions. |

---

## Results

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/results/list` | List all evaluation results. |
| `GET` | `/results/{result_id}` | Get a specific evaluation result by ID. |

---

## Reporting

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/reporting/aggregate-by-date` | Evaluation results aggregated by date. |
| `GET` | `/reporting/time-series-data` | Time-series data for trend analysis. |
| `GET` | `/reporting/generate-report` | Generate and download a PDF summary report. |

---

## SUS & Ethics Survey

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/survey` | Submit a new survey response. |
| `GET` | `/survey/aggregate?pilot_tag=..` | Aggregated SUS & ethics metrics (optionally filtered by pilot). |
| `GET` | `/survey/versions?pilot_tag=..` | List app versions with survey data for a given pilot. |
| `GET` | `/survey/summary?pilot_tag=..&app_version=..` | avg_sus, avg_ethics, and count for a specific pilot/version. |
| `GET` | `/survey/compare?pilot_tag=..&version_a=..&version_b=..` | Side-by-side stats for two app versions. |
| `GET` | `/survey/question-averages?pilot_tag=..&app_version=..` | Per-question averages (1–5 scale) for all SUS and ethics items. |

---

## Fairness Evaluation

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/fairness/evaluate/?feature={name}` | Run fairness evaluation. `feature` must match a key in `sensitive_features`. |

---

## Environment Builder & Simulator

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/env/generate_config` | Generate a YAML environment config from a Task/Agent/Profile definition. |
| `GET` | `/simulator/simulate?name=..` | Execute a predefined YAML environment and return metrics and logs. |

---

## Common Request Headers

```http
Content-Type: application/json
# If Keycloak authentication is enabled:
Authorization: Bearer <token>
```

---

## Error Codes

| Code | Meaning |
|---|---|
| `400` | Bad request — invalid JSON, length mismatch, missing required field. |
| `404` | Resource not found — configuration, result, or log not found. |
| `500` | Server error — check that MinIO and PostgreSQL are reachable, and that `MINIO_BUCKET` is set. |

---

*Next: [Troubleshooting →](Troubleshooting)*
