# Cone of Uncertainty

## What It Is

The Cone of Uncertainty describes how estimate accuracy improves as a project progresses. At the start, estimates can be off by 4× in either direction. As decisions are made, the range narrows.

Based on [Construx research by Steve McConnell](https://www.construx.com/books/the-cone-of-uncertainty/).

## Key Insight

> The cone narrows only when **decisions are made** that eliminate variability — not merely by the passage of time.

Time alone doesn't improve estimates. Defining requirements, making design decisions, and completing early work are what narrow the range.

## How the Skill Uses It

The skill asks (in detailed mode): *"How well-defined is this work right now?"*

| Phase | Spread Multiplier | What It Means |
|-------|-------------------|---------------|
| **Concept** | 2.0× | Just an idea. Minimal spec. Range is 2× wider than baseline. |
| **Requirements** | 1.5× | We know what to build, not fully how. Major decisions still open. |
| **Design** | 1.2× | Architecture decided. Most unknowns resolved. |
| **Ready to build** | 1.0× | Clear spec, acceptance criteria. Baseline accuracy. |

## How the Spread Works

The multiplier widens the min/max range **around the midpoint**, without shifting the expected value:

```
midpoint = (total_min + total_max) / 2
half_spread = (total_max - total_min) / 2 × spread_multiplier
adjusted_min = midpoint - half_spread
adjusted_max = midpoint + half_spread
```

Example for a task estimated at 4-8 hours:
- **Ready** (1.0×): 4-8 hrs (midpoint 6, spread ±2)
- **Requirements** (1.5×): 3-9 hrs (midpoint 6, spread ±3)
- **Concept** (2.0×): 2-10 hrs (midpoint 6, spread ±4)

The PERT expected value stays at ~6 hours. Only the uncertainty band changes.

## Why This Matters

**Without the cone:** A concept-phase estimate of "6 hours" looks precise and creates false expectations.

**With the cone:** A concept-phase estimate of "2-10 hours, expected ~6 hours" is honest about uncertainty and sets appropriate expectations.

## Narrowing the Cone

To narrow your estimates:
1. Define what you will **not** build (reduces scope uncertainty)
2. Complete requirements (eliminates "what" unknowns)
3. Make design decisions (eliminates "how" unknowns)
4. Build a prototype or spike (eliminates technical unknowns)
5. Use short iterations (moves quickly from high to low uncertainty)

Each step narrows the cone for remaining work.

## Quick Path Default

Quick path defaults to "ready to build" (1.0× spread), assuming well-defined tasks. For backlog items that are still concepts, use detailed mode to get honest ranges.
