## Expected vs Committed

Every estimate produces two numbers:

| | Expected | Committed |
|---|----------|-----------|
| **What it means** | Most likely outcome | Risk-adjusted promise |
| **Probability** | 50% chance of finishing sooner | 80% or 90% chance of finishing sooner |
| **Audience** | Internal planning | External stakeholders, deadlines |
| **Based on** | PERT weighted average | Expected × confidence multiplier |

## Size-Dependent Multipliers

Derived from 84k estimate-actual pairs ([CESAW, SiP, Renzo, Project-22](https://github.com/Derek-Jones/Software-estimation-datasets)) with bootstrap 95% confidence intervals. Small tasks need larger buffers because their actual/estimate ratio has the widest spread.

| Confidence Level | S | M | L | XL | When to Use |
|-----------------|---|---|---|----|----|
| **50%** | 1.0× | 1.0× | 1.0× | 0.75× | Stretch goal. Internal planning only. |
| **80%** | 1.8× | 1.4× | 1.4× | 1.5× | Likely delivery. **Default for quick path.** |
| **90%** | 2.9× | 2.1× | 2.0× | 2.2× | Safe commitment. External deadlines. |

> **v0.5.0 change:** Multipliers are now size-dependent. Previously they were flat (1.0×/1.4×/1.8×) across all sizes. The old 90% multiplier (1.8×) only captured 80-88% of tasks — not 90%. See [deep validation findings](https://github.com/Enreign/progressive-estimation/blob/main/docs/deep-validation-findings.md).

## Example

For an M task with Expected = 4 hours:

| Level | Committed | Interpretation |
|-------|-----------|---------------|
| 50% | 4.0 hrs | "We think it'll take about 4 hours" |
| 80% | 5.6 hrs | "We're fairly confident it'll be done within 5.5 hours" |
| 90% | 8.4 hrs | "We're very confident it'll be done within 8.5 hours" |

For an S task with Expected = 1 hour:

| Level | Committed | Interpretation |
|-------|-----------|---------------|
| 50% | 1.0 hrs | "We think it'll take about 1 hour" |
| 80% | 1.8 hrs | "We're fairly confident it'll be done within 2 hours" |
| 90% | 2.9 hrs | "We're very confident it'll be done within 3 hours" |

## How to Choose

**Use 50% when:**
- Internal team planning
- Sprint capacity calculations
- "How much work is this?" conversations

**Use 80% when (default):**
- Sprint commitments
- Roadmap planning
- Stakeholder updates

**Use 90% when:**
- External client deadlines
- Launch date commitments
- Contractual obligations
- Anything where missing the deadline has serious consequences

## In Detailed Mode

The skill asks: *"What confidence level do you need for this commitment?"*

The answer directly sets the multiplier applied to the expected estimate, using the size-dependent lookup table.

## Why Not 100%?

100% confidence would require an infinite buffer. Software has a hard floor (you can't finish in zero time) but no hard ceiling (things can always go worse than expected). The distribution is asymmetric — overruns can be dramatic while underruns are bounded.

90% is the practical maximum for planning purposes.
