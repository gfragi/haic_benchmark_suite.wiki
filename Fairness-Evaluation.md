# Fairness Evaluation

The Fairness Evaluation module measures whether an AI model produces equitable outcomes across demographic or other sensitive groups. It is powered by the **Microsoft Fairlearn** library and computes industry-standard fairness metrics.

---

## When to Use

Run a fairness evaluation when you want to check whether your model's accuracy or decision-making differs significantly across subgroups defined by attributes such as gender, age group, race, or any other sensitive feature present in your dataset.

> **Important:** Fairness evaluation operates on existing model predictions and ground-truth labels — it does not retrain the model. It provides diagnostic measurements to surface potential bias, supporting informed decisions about model deployment or retraining.

---

## Input Format

Prepare a `.json` file with three components:

| Field | Type | Description |
|---|---|---|
| `predictions` | `int[]` | Binary model predictions (0 or 1) for each sample. |
| `labels` | `int[]` | Ground-truth labels (0 or 1). Must be the same length as `predictions`. |
| `sensitive_features` | `object` | Dictionary mapping feature name → array of group labels. All arrays must match the length of `predictions`. |

### Example Input File

```json
{
  "predictions": [0, 1, 0, 0, 1],
  "labels":      [0, 1, 1, 0, 1],
  "sensitive_features": {
    "sex":  ["Male", "Female", "Female", "Male", "Female"],
    "race": ["White", "Black", "Black", "White", "Black"]
  }
}
```

You can include **multiple sensitive features** in a single file. The UI lets you choose which one to evaluate against at runtime.

---

## Running an Evaluation — Web UI

1. Navigate to **Fairness Evaluation** in the sidebar.
2. Click **Upload Model A JSON** and select your prepared input file.
3. Optionally click **+ Add Model** (up to 3 models) to upload additional models for side-by-side comparison.
4. Once a file is loaded, the **Select Sensitive Feature** dropdown is populated automatically from the `sensitive_features` keys in your file. Choose the feature to evaluate (e.g., `sex` or `race`).
5. Click **Run Fairness Evaluation**.
6. Results are displayed immediately in the results panel below.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The Fairness Evaluation page showing three model upload slots, the sensitive feature dropdown set to "sex", and the "Run Fairness Evaluation" button.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The FairnessResults component displaying per-group accuracy and selection rate tables, alongside the demographic parity difference and equalized odds difference values for Model A vs Model B.

---

## Running an Evaluation — REST API

```http
POST /fairness/evaluate/?feature=sex
Content-Type: application/json

{
  "predictions": [0, 1, 0, 0, 1],
  "labels":      [0, 1, 1, 0, 1],
  "sensitive_features": {
    "sex":  ["Male", "Female", "Female", "Male", "Female"],
    "race": ["White", "Black", "Black", "White", "Black"]
  }
}
```

The `feature` query parameter must match one of the keys in `sensitive_features`.

---

## Understanding the Output

### `by_group`

Per-group breakdown of **accuracy** and **selection rate** for each value of the chosen sensitive feature.

### `overall`

Aggregate accuracy and selection rate across all samples.

### `demographic_parity_difference`

The difference in positive prediction rates (selection rates) between the most and least favoured groups.

- **Value of 0** → perfect demographic parity.
- **Closer to 0** → less disparity.

### `equalized_odds_difference`

The maximum absolute difference in **true positive rate** and **false positive rate** between groups.

- **Value of 0** → equal odds across groups.
- Accounts for both the benefit (TPR) and burden (FPR) dimensions of fairness.

### Example Output

```json
{
  "by_group": {
    "accuracy":       { "Female": 1.0, "Male": 1.0 },
    "selection_rate": { "Female": 0.667, "Male": 0.0 }
  },
  "overall": {
    "accuracy": 0.8,
    "selection_rate": 0.4
  },
  "demographic_parity_difference": 0.667,
  "equalized_odds_difference": 0.0
}
```

---

## Interpreting Results

| Metric | Ideal Value | Action if Significant |
|---|---|---|
| Demographic Parity Difference | 0.0 | Review training data distribution; consider re-weighting or re-sampling by sensitive group. |
| Equalized Odds Difference | 0.0 | Investigate false positive/negative rates per group; consider post-processing calibration. |
| Accuracy by Group | Equal across groups | If large disparities exist, check for under-representation of specific groups in training data. |

---

## Multi-Model Comparison

When multiple model JSON files are uploaded, the platform runs the fairness evaluation independently for each and displays results side-by-side, allowing you to compare fairness trade-offs between model versions or architectures.

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** Multi-model comparison view showing Model A, Model B, and Model C fairness results side-by-side with demographic parity difference highlighted for each.

---

*Next: [API Reference →](API-Reference)*
