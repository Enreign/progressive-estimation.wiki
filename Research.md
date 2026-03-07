# Research

The estimation model is informed by academic research and industry studies.

## Agent Effectiveness

### METR — AI Developer Productivity Study (July 2025)
- Randomized controlled trial: 16 experienced developers, 246 real issues
- **Result:** Developers using AI tools took **19% longer** on complex codebases
- Developers *believed* they were 20% faster (perception gap)
- [Source](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

### METR — Time Horizon Analysis (March 2025, updated Jan 2026)
- Agents achieve ~100% success on tasks taking humans <4 minutes
- Success drops to <10% on tasks taking humans >4 hours
- Agent capability "time horizon" doubles every ~7 months
- [Source](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/)

**How we use it:** Agent effectiveness decay table (S=0.9, M=0.7, L=0.5, XL=0.3) is derived from these findings.

## Estimation Methods

### PERT Three-Point Estimation
- Weighted average: `(O + 4M + P) / 6`
- Standard deviation: `(P - O) / 6`
- Produces confidence intervals at 68%, 95%, 99.7%
- [Wikipedia](https://en.wikipedia.org/wiki/Three-point_estimation)

**How we use it:** Every estimate produces a PERT expected value and SD.

### James Shore — Risk Management for Commitments (2008)
- Risk multipliers by confidence level: 50% = 1.0×, 90% = 1.8× (rigorous process)
- Separate "expected" from "committed" estimates
- Three-tier stakeholder communication (commitment / stretch / low priority)
- [Source](http://www.jamesshore.com/v2/blog/2008/use-risk-management-to-make-solid-commitments)

**How we use it:** Confidence level multipliers (50/80/90%) for committed estimates.

## Calibration

### Jorgensen & Grimstad — Expert Estimation Review (2004)
- Most expert estimates fall within 20-30% of actuals
- Calibration feedback improves accuracy from 64% to 81%
- Feedback loops are the most effective accuracy improvement
- [Source](https://www.sciencedirect.com/science/article/abs/pii/S0164121202001565)

**How we use it:** PRED(25) target (75%), calibration feedback loop, incremental adjustment rules.

## Uncertainty

### Construx — Cone of Uncertainty
- At project start, estimates can be off by 4× in either direction (0.25× to 4×)
- Narrows only when decisions eliminate variability, not by time passing
- Requirements complete → 1.5× spread; Design complete → 1.1× spread
- [Source](https://www.construx.com/books/the-cone-of-uncertainty/)

**How we use it:** Definition phase spread multipliers (concept=2.0×, requirements=1.5×, design=1.2×, ready=1.0×).

## Project Outcomes

### Standish CHAOS Reports
- Original 1994 report claimed 16.2% on-time/on-budget, 189% average cost overrun
- Subsequent academic review found severe sampling bias toward failure projects
- Real-world overruns are significant but likely less dramatic than CHAOS suggests
- [Analysis](https://www.umsl.edu/~sauterv/7892/Standish/standish-IST.pdf)

**How we use it:** Context for why estimation matters, but with caveats about the data.

## Industry Data

### AI Adoption (2025-2026)
- 84% of organizations have integrated AI into pipelines (Digital.ai)
- Teams with high AI adoption: +21% tasks completed, +98% PRs merged, +91% review time
- 51-92% of developers use AI tools daily (varies by survey)

### Estimation Accuracy
- PRED(25) is the standard academic metric
- ML-based estimation models achieve accuracy close to acceptable levels
- AI tools can improve estimate accuracy by 20%+ while cutting estimation time in half
