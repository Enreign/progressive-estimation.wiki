# PERT Statistics

## What Is PERT?

PERT (Program Evaluation and Review Technique) is a three-point estimation method that produces a weighted expected value and standard deviation from optimistic, most likely, and pessimistic estimates.

## The Formulas

```
Expected = (Optimistic + 4 × Most_Likely + Pessimistic) / 6
SD = (Pessimistic - Optimistic) / 6
```

The "4×" weighting of the most likely value reflects that outcomes cluster around the middle more than the extremes.

## How the Skill Uses It

The skill computes min and max from the formulas, then derives PERT:

```
midpoint = (total_min + total_max) / 2
pert_expected = (total_min + 4 × midpoint + total_max) / 6
pert_sd = (total_max - total_min) / 6
```

## Confidence Bands

From the standard deviation, we get confidence intervals:

| Band | Formula | Meaning |
|------|---------|---------|
| **68%** | Expected ± 1 SD | The actual will fall in this range about 2/3 of the time |
| **95%** | Expected ± 2 SD | The actual will fall in this range about 19/20 of the time |
| **99.7%** | Expected ± 3 SD | Almost certainly within this range |

## Example

For a task estimated at min=2 hrs, max=8 hrs:

```
Midpoint = (2 + 8) / 2 = 5
Expected = (2 + 4×5 + 8) / 6 = 30/6 = 5.0 hrs
SD = (8 - 2) / 6 = 1.0 hr

68% band: 4.0 - 6.0 hrs
95% band: 3.0 - 7.0 hrs
```

## Why PERT Over Raw Ranges?

| Raw Range | PERT |
|-----------|------|
| "2-8 hours" | "Expected ~5 hrs (68%: 4-6 hrs)" |
| Which number do I plan with? | Plan with 5, budget for 6-7 |
| Wide range feels unhelpful | Single number with explicit uncertainty |

PERT gives stakeholders a **single number to plan with** plus transparent uncertainty, rather than forcing them to guess which end of the range to use.

## Asymmetric Reality

In practice, software estimates follow an asymmetric distribution — there's a hard floor (can't finish in zero time) but no ceiling. The skill uses a symmetric PERT as a practical simplification. For more accuracy, weight the most-likely value closer to the minimum.

## In the Output

Every estimate includes:

```
PERT Expected: 5.0 hrs (most likely outcome)
Standard Deviation: ±1.0 hr
68% Confidence: 4.0 - 6.0 hrs
95% Confidence: 3.0 - 7.0 hrs
Committed (80%): 7.0 hrs
```
