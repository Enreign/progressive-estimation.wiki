# Agent Effectiveness

## The Core Insight

AI coding agents are not equally effective across all task sizes. Based on [METR research](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/):

- Agents achieve **~100% success** on tasks taking humans <4 minutes
- Success drops to **<10%** on tasks taking humans >4 hours
- The agent capability "time horizon" doubles every ~7 months

## Effectiveness by Task Size

| Complexity | Agent Effectiveness | What This Means |
|------------|-------------------|-----------------|
| **S** | 90% | Agent handles most of the work. Minimal human correction needed. |
| **M** | 70% | Agent does the heavy lifting. Moderate human intervention for edge cases. |
| **L** | 50% | Agent and human split the work. Significant steering and course correction. |
| **XL** | 30% | Human-driven with agent assist. Agent handles subtasks, human drives architecture. |

## How It Affects Estimates

Agent effectiveness adjusts the **human fix ratio** — how much of the agent's output needs manual correction:

```
adjusted_fix_ratio = base_fix_ratio + (1 - agent_effectiveness) × 0.3
```

Examples:
- **S task** (0.9 effectiveness): `0.20 + (1 - 0.9) × 0.3 = 0.23` → 23% fix rate
- **M task** (0.7 effectiveness): `0.20 + (1 - 0.7) × 0.3 = 0.29` → 29% fix rate
- **L task** (0.5 effectiveness): `0.20 + (1 - 0.5) × 0.3 = 0.35` → 35% fix rate
- **XL task** (0.3 effectiveness): `0.20 + (1 - 0.3) × 0.3 = 0.41` → 41% fix rate

This means larger tasks automatically allocate more human time, which matches real-world experience.

## The METR Productivity Paradox

A key finding from METR's 2025 randomized controlled trial:

> Developers using AI tools took **19% longer** on complex, familiar codebases — despite *believing* they were 20% faster.

This doesn't mean agents aren't useful. It means:
- Agent overhead (prompting, reviewing, correcting) can exceed time saved on complex work
- Agents excel at well-scoped, smaller tasks
- The benefit is in **throughput of small tasks**, not acceleration of large ones

## Implications for Estimation

1. **Don't assume agents make everything faster.** For XL tasks, the agent is an assistant, not a driver.
2. **Break large tasks into smaller ones.** Each S/M subtask gets high agent effectiveness.
3. **Agent effectiveness improves over time.** As models improve, these ratios should be recalibrated. See [[Calibration]].

## Future-Proofing

The METR time horizon analysis shows agent capabilities doubling every ~7 months. These effectiveness values will need periodic recalibration as models improve. Track your team's actual agent effectiveness per size in the [[Calibration]] feedback loop.
