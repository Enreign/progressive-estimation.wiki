# Quick Start

Get your first estimate in 2 minutes.

## Single Task

Just ask:

```
Estimate: "Add Stripe payment integration to our checkout flow"
```

The skill will:
1. Ask 4 quick questions (or fewer if it can infer from context)
2. Auto-assign complexity and task type
3. Return a one-line summary, PERT expected value, and full breakdown

## Batch Estimation

Paste a list:

```
Estimate these tasks:
1. Add dark mode toggle
2. Migrate database from MySQL to PostgreSQL
3. Build Slack notification service
4. Implement CSV export for reports
5. Set up end-to-end test suite
```

The skill returns a summary table with all tasks, a rollup block, and warnings.

## What You Get Back

### One-Line Summary (always first)

```
Expected: ~4 hrs | Committed (80%): ~5.5 hrs | 10-26 agent rounds + 3 hrs human | Risk: medium | Size: M
```

### PERT Block

```
PERT Expected: 4.2 hrs (most likely outcome)
Standard Deviation: ±0.8 hrs
68% Confidence: 3.4 - 5.0 hrs
95% Confidence: 2.6 - 5.8 hrs
```

### Breakdown Table

| Field | Value |
|-------|-------|
| Complexity | M |
| Task Type | coding |
| Agent Rounds | 10-26 |
| Agent Time | 20-78 min |
| Human Review | 60 min |
| Human Planning | 30-60 min |
| Human Fix/QA | 8-30 min |
| **Expected (PERT)** | **~4 hrs** |
| **Committed (80%)** | **~5.5 hrs** |

## Next Steps

- Want more control? Use [[Modes and Paths|Detailed mode]]
- Need tracker output? Ask for "Linear format" or "JIRA embedded" — see [[Tracker Integration]]
- Want to improve accuracy? See [[Calibration]]
