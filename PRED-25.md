# PRED(25)

## What It Is

**PRED(25)** is the percentage of estimates where the actual effort falls within 25% of the PERT expected value.

```
PRED(25) = count(|actual - expected| / expected <= 0.25) / total_tasks
```

It answers: "How often are we roughly right?"

## Target

| Score | Rating | Action |
|-------|--------|--------|
| < 50% | Poor | Calibrate weekly, review all formula inputs |
| 50-65% | Developing | Calibrate bi-weekly, focus on worst task types |
| 65-75% | Good | Calibrate monthly, fine-tune specific multipliers |
| **> 75%** | **Excellent (target)** | Calibrate quarterly, maintain reference stories |

Most teams reach 65% within 3-5 calibration cycles and 75% within 8-12 cycles.

## Example

If you estimated 20 tasks and 16 of them had actuals within 25% of the expected value:

```
PRED(25) = 16 / 20 = 80% ✓ Excellent
```

## Why 25%?

- It's the standard academic metric for estimation accuracy (PRED(25) is widely used in software estimation research)
- It's tight enough to be meaningful but loose enough to be achievable
- A 4-hour estimate that takes 3-5 hours is "right enough" for planning
- Tighter targets (PRED(10)) are unrealistic for knowledge work

## Tracking It

Log actuals in your [[Calibration]] feedback loop. After each batch of completed work:

```
| Metric | Value |
|--------|-------|
| Tasks completed | 36 |
| Within 25% of expected | 28 |
| PRED(25) | 78% |
| Over committed | 2 |
| Largest overrun | +65% (Task #14) |
```

## Bias Detection

Alongside PRED(25), track bias direction:

```
avg_deviation = mean(actual - expected) / expected
```

| Bias | Meaning | Fix |
|------|---------|-----|
| > +0.15 | Systematically under-estimating | Increase base rounds or risk |
| < -0.15 | Systematically over-estimating | Decrease base rounds or risk |
| High variance, low bias | Inconsistent | Improve reference stories |
| Low variance, high bias | Consistent but wrong | Single multiplier fix |
