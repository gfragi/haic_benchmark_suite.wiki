# Troubleshooting

---

## Common Issues

### Evaluation stays in `running` state

**Cause:** The background task failed silently, usually due to a MinIO or configuration issue.

**Fix:**
- Check that `MINIO_BUCKET` is set in your `.env` file and MinIO is running and reachable.
- Check the backend terminal or container logs for errors from the evaluation background task.
- Verify the configuration has a `minio_path` set (i.e., at least one log has been ingested).

---

### Log upload returns `400 Invalid JSON`

**Cause:** The uploaded file is not valid JSON, or its top-level structure is not recognised.

**Fix:**
- Ensure the file is valid JSON (validate with a tool like [jsonlint.com](https://jsonlint.com)).
- The top-level structure must be one of:
  - A list of session objects: `[{ ... }, { ... }]`
  - A dict with a `logs`, `sessions`, or `entries` array: `{ "logs": [ ... ] }`
  - A single session object: `{ "session_id": "...", ... }`

---

### Fairness feature dropdown is empty

**Cause:** The `sensitive_features` key is missing from the uploaded JSON.

**Fix:**
- Make sure the JSON file contains a `sensitive_features` object at the top level:
  ```json
  {
    "predictions": [...],
    "labels": [...],
    "sensitive_features": {
      "sex": [...]
    }
  }
  ```
- Upload (or re-select) the file in the UI — the dropdown is populated dynamically when the file is read.

---

### SUS dashboard shows no data

**Cause:** Survey submissions were made with a `pilot_tag` or `app_version` that does not match the current filter.

**Fix:**
- Verify the `pilot_tag` and `app_version` values in your survey submissions are consistent.
- In the dashboard, check the pilot selector and ensure it matches the tag used during submission.
- Use the `/survey/versions?pilot_tag=..` endpoint to see what versions have data for a given pilot.

---

### `MINIO_BUCKET env var is missing` error

**Fix:** Add `MINIO_BUCKET=your-bucket-name` to your `.env` file and restart the backend server.

---

### `alembic upgrade head` fails

**Cause:** PostgreSQL is not running, or `DATABASE_URL` is not set or incorrect.

**Fix:**
- Ensure PostgreSQL is running (or start it via Docker Compose).
- Check `DATABASE_URL` in your `.env` file matches your PostgreSQL host, port, database name, username, and password.

---

### Frontend cannot reach the backend

**Cause:** CORS or connection configuration mismatch.

**Fix:**
- Ensure both servers are running simultaneously (backend on port 8000, frontend on port 8080).
- Check your frontend `.env` or Vue config for the API base URL — it should point to `http://localhost:8000`.

---

## Getting Help

- 📖 **API Docs:** http://localhost:8000/docs (Swagger UI with all endpoints and schemas)
- 💬 **GitHub Issues:** [github.com/gfragi/haic_benchmark_suite/issues](https://github.com/gfragi/haic_benchmark_suite/issues)
- 🤝 **Contributing:** See [Contributing & License](Contributing-and-License)

---

*See also: [Contributing & License →](Contributing-and-License)*
