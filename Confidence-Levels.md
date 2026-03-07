# Confidence Levels

## Expected vs Committed

Every estimate produces two numbers:

| | Expected | Committed |
|---|----------|-----------|
| **What it means** | Most likely outcome | Risk-adjusted promise |
| **Probability** | 50% chance of finishing sooner | 80% or 90% chance of finishing sooner |
| **Audience** | Internal planning | External stakeholders, deadlines |
| **Based on** | PERT weighted average | Expected × confidence multiplier |

## Multipliers

Based on [James Shore's risk management framework](http://www.jamesshore.com/v2/blog/2008/use-risk-management-to-make-solid-commitments):

| Confidence Level | Multiplier | When to Use |
|-----------------|-----------|-------------|
| **50%** | 1.0× | Stretch goal. Equal chance of over/under. Internal planning only. |
| **80%** | 1.4× | Likely delivery. Reasonable buffer. **Default for quick path.** |
| **90%** | 1.8× | Safe commitment. External deadlines, client promises, launch dates. |

## Example

For a task with Expected = 4 hours:

| Level | Committed | Interpretation |
|-------|-----------|---------------|
| 50% | 4.0 hrs | "We think it'll take about 4 hours" |
| 80% | 5.6 hrs | "We're fairly confident it'll be done within 5.5 hours" |
| 90% | 7.2 hrs | "We're very confident it'll be done within 7 hours" |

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

The answer directly sets the multiplier applied to the expected estimate.

## Why Not 100%?

100% confidence would require an infinite buffer. Software has a hard floor (you can't finish in zero time) but no hard ceiling (things can always go worse than expected). The distribution is asymmetric — overruns can be dramatic while underruns are bounded.

90% is the practical maximum for planning purposes.
