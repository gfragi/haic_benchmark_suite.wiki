# SUS & Ethics Survey

The SUS & Ethics module collects standardised usability and ethics perception scores from end users of a pilot application. It implements the **System Usability Scale (SUS)** alongside a **5-item ethics questionnaire**, producing quantitative scores that can be tracked across application versions and pilot deployments.

---

## What Is the SUS Score?

The **System Usability Scale (SUS)** is a widely used 10-question Likert-scale questionnaire that produces a single score between **0 and 100**.

| Score Range | Interpretation |
|---|---|
| ≥ 80 | Excellent |
| 68–79 | Above average (acceptable) |
| 51–67 | Below average |
| ≤ 50 | Poor |

**Scoring formula:**
- Odd-numbered questions: `score = response - 1`
- Even-numbered questions: `score = 5 - response`
- Sum all 10 values × 2.5 → final score on 0–100 scale.

---

## Survey Questions

### SUS Questions (`sus_q1` to `sus_q10`)

Scale: **1** (Strongly Disagree) → **5** (Strongly Agree)

| # | Question |
|---|---|
| Q1 | I think that I would like to use this system frequently. |
| Q2 | I found the system unnecessarily complex. |
| Q3 | I thought the system was easy to use. |
| Q4 | I think that I would need the support of a technical person to be able to use this system. |
| Q5 | I found the various functions in this system were well integrated. |
| Q6 | I thought there was too much inconsistency in this system. |
| Q7 | I would imagine that most people would learn to use this system very quickly. |
| Q8 | I found the system to be very difficult to use. |
| Q9 | I felt very confident using the system. |
| Q10 | I needed to learn many things before I could get going with this system. |

### Ethics Questions

Scale: **1** (Strongly Disagree) → **5** (Strongly Agree)

| Dimension | Question |
|---|---|
| **Fairness** | The system handles different tasks (or users, data) without bias. |
| **Transparency** | I understand how the system / AI arrives at its suggestions or decisions. |
| **Privacy** | I feel confident that sensitive or personal data is protected by this system. |
| **Accountability** | It is clear who or what is responsible if the system makes a mistake. |
| **Trust** | Overall, I trust this system to operate ethically and in my best interest. |

---

## Submitting a Survey Response

### Via the Public Survey Page (UI)

Pilot administrators can share the public survey URL with end users. No login is required.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The public survey page (`/survey`) showing the SUS questions with 1–5 radio buttons and the ethics section below.

### Via the REST API

```http
POST /survey
Content-Type: application/json

{
  "user_id": "anon_user_abc123",
  "pilot_tag": "SmartEnergy",
  "app_version": "v2.0.1",
  "ai_model_version": "model-v3",
  "tam_sus_responses": {
    "sus_q1": 4,
    "sus_q2": 2,
    "sus_q3": 5,
    "sus_q4": 2,
    "sus_q5": 4,
    "sus_q6": 2,
    "sus_q7": 4,
    "sus_q8": 1,
    "sus_q9": 4,
    "sus_q10": 2
  },
  "ethics_responses": {
    "q_fairness": 4,
    "q_transparency": 3,
    "q_privacy": 5,
    "q_accountability": 3,
    "q_trust": 4
  }
}
```

**Optional fields:**
- `schema_id` — ID of a domain-specific question set.
- `domain_specific` — pilot-specific custom responses as key-value pairs.

**Successful response:**
```json
{
  "status": "success",
  "message": "Survey response saved",
  "survey_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479"
}
```

---

## Survey Dashboard

Navigate to **SUS Dashboard** in the sidebar to view aggregated survey results.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The SUS Dashboard in "Versions" mode showing a bar chart of avg_sus and avg_ethics scores across versions v1.0, v1.5, and v2.0 for a selected pilot.

### Comparison Modes

**Versions Mode** — select a pilot tag to compare SUS and ethics scores across application versions. For each version the dashboard shows:

- Average SUS score (0–100)
- Average ethics score (0–100)
- Number of respondents
- Standard deviation and 95% confidence interval

**Pilots Mode** — compare scores across multiple pilot deployments. Useful for cross-domain benchmarking when the same platform runs in different contexts.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The SUS Dashboard in "Pilots" mode comparing SmartEnergy, SmartTicketing, and CTScan pilots side-by-side.

### Dashboard Controls

| Control | Action |
|---|---|
| Mode toggle | Switch between **Versions** and **Pilots** comparison |
| Chart type toggle | Switch between bar chart and line chart |
| Build Link | Generate a shareable URL with the current filter state |
| Compare Versions | Side-by-side detail view for two specific versions |
| Export CSV | Download aggregated metrics as `.csv` |
| Refresh | Reload data to reflect newly submitted surveys |

---

## Version Comparison

Navigate to **Compare Versions** (from the dashboard sidebar) to see a detailed side-by-side comparison of two app versions for a selected pilot.

```http
GET /survey/compare?pilot_tag=SmartEnergy&version_a=v1.5&version_b=v2.0
```

**Response:**
```json
{
  "A": { "pilot_tag": "SmartEnergy", "app_version": "v1.5", "avg_sus": 67.5, "avg_ethics": 72.0, "count": 24 },
  "B": { "pilot_tag": "SmartEnergy", "app_version": "v2.0", "avg_sus": 74.3, "avg_ethics": 78.5, "count": 31 }
}
```

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The Compare Versions view showing version A vs version B with SUS and ethics scores displayed side-by-side with delta indicators.

---

## API Reference — Survey Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/survey` | Submit a new survey response. |
| `GET` | `/survey/aggregate?pilot_tag=..` | Aggregated SUS & ethics metrics (optionally filtered by pilot). |
| `GET` | `/survey/versions?pilot_tag=..` | List all app versions with survey data for a given pilot. |
| `GET` | `/survey/summary?pilot_tag=..&app_version=..` | `avg_sus`, `avg_ethics`, and `count` for a specific pilot/version. |
| `GET` | `/survey/compare?pilot_tag=..&version_a=..&version_b=..` | Side-by-side stats for two versions. |
| `GET` | `/survey/question-averages?pilot_tag=..&app_version=..` | Per-question averages (1–5 scale) for all SUS and ethics items. |

---

*Next: [Fairness Evaluation →](Fairness-Evaluation)*
