Sprint velocity tracking adapts to your [[Cooperation Modes|cooperation mode]].

## Mode-Specific Velocity

| Mode | Track velocity in | Plan sprints by |
|------|------------------|----------------|
| Human-only | Story points/sprint | Points capacity |
| Hybrid | Points AND hours (dual-track) | Hours capacity |
| Agent-first | Human review hours/sprint | Review capacity |

## Logging Sprint Data

Track sprint data matching your mode:

**Human-only:**
```yaml
- sprint: "2026-S1"
  completed_points: 34
  planned_points: 40
  team_size: 4
```

**Hybrid:**
```yaml
- sprint: "2026-S1"
  completed_points: 34
  completed_hours: 38
  planned_hours: 40
  team_size: 4
  agents: 2
```

**Agent-first:**
```yaml
- sprint: "2026-S1"
  completed_hours: 34
  review_hours: 22
  agent_rounds: 340
  planned_hours: 40
  team_size: 2
  agents: 4
```

## Capacity Planning

```
Human-only:   available = rolling_velocity_pts × (1 - buffer%)
Hybrid:       available = rolling_velocity_hrs × (1 - buffer%)
Agent-first:  available = rolling_review_hrs × (1 - buffer%)
```

Default buffer: **20%**. Use 10% for stable teams, 30% for high-interrupt environments.

## Sprint Fit Check

| Fit Ratio | Status | Action |
|-----------|--------|--------|
| < 0.8 | Under-planned | Room for more work |
| 0.8 - 1.0 | Good fit | Proceed |
| 1.0 - 1.2 | Tight | Flag risk, identify deferrable work |
| > 1.2 | Overflow | Must cut scope or split sprints |

## Divergence Detection (Hybrid Only)

In hybrid teams, track whether points and hours velocity move together:

| Divergence | Meaning | Action |
|-----------|---------|--------|
| < 0.1 | Aligned | Healthy — points and hours moving together |
| 0.1 - 0.2 | Mild | Agents taking on more, monitor review load |
| > 0.2 | Review bottleneck | Points outpacing hours — humans can't keep up. Add reviewers or reduce agent parallelism |

## Velocity Trend

Compare last 3 sprints to previous 3:

| Trend Ratio | Label | Interpretation |
|-------------|-------|----------------|
| > 1.10 | Improving | Team accelerating |
| 0.90 - 1.10 | Stable | Predictable |
| < 0.90 | Declining | Investigate: burnout, tech debt, team changes? |

See [[Calibration]] for how velocity data feeds back into estimation accuracy.
