# Factory Metrics Baseline (Multi-Agent Hardening Blueprint)

## Version
v1

## Change Log
- v1 (2026-02-18): Initial measurable quality/cost/drift KPIs for pilot dry-runs per Factory Multi-Agent Hardening Blueprint.

## Purpose
Define the operational metrics to track during and after Factory runs (especially pilot dry-runs) so that gate quality, drift, efficiency, and reliability can be measured and tuned. This document does not prescribe tooling or storage; it defines what to measure and how to interpret it.

---

## Metric Categories

### 1. Gate quality
Measures of pass/fail and conditional pass rates by stage and by model tier.

| Metric ID | Name | Definition | Target (pilot) |
|-----------|------|-------------|----------------|
| GQ-01 | Stage pass rate by stage | For each stage (D, I2), proportion of runs where handoff reports Exit criteria PASS (or CONDITIONAL PASS where allowed). | D and I2 PASS or CONDITIONAL PASS in ≥90% of runs; no FAIL without documented cause. |
| GQ-02 | Stage pass rate by model tier | Same as GQ-01 but segmented by model tier (High-reasoning, Medium, Cost-optimized) used for that stage. | No tier shows materially lower pass rate than others without justification. |
| GQ-03 | First-time pass rate | Proportion of stages that pass on first attempt (no retry within iteration cap). | Baseline to be established in Phase 2; track trend. |
| GQ-04 | Purple verdict distribution | Count of PASS / CONDITIONAL PASS / FAIL for STAGE_D and STAGE_I2 per run. | FAIL rate <10%; CONDITIONAL PASS documented and bounded. |

### 2. Drift indicators
Measures of scope expansion, deferrals, and reopening of Critical items.

| Metric ID | Name | Definition | Target (pilot) |
|-----------|------|-------------|----------------|
| DI-01 | Scope expansion count per run | Number of items tagged [SCOPE EXPANSION] (approved or not) per run. | Zero unapproved; approved count tracked and justified. |
| DI-02 | Unbounded deferral count per run | Number of deferrals that are unbounded or missing micro-sprint hook. | Zero at gate close (D, I2). |
| DI-03 | Critical reopen rate | Number of times a Critical finding is reopened or overridden in a later stage without Intent Unlock. | Zero. |
| DI-04 | Contradiction-with-intent count | Number of handoffs that report "Contradiction detected" (BLOCKING). | Zero without Intent Unlock. |

### 3. Efficiency indicators
Measures of cycles, latency, and cost envelope.

| Metric ID | Name | Definition | Target (pilot) |
|-----------|------|-------------|----------------|
| EF-01 | Red/Blue cycles used (B/C) | For each run, number of B+C cycles (1 or 2) before progression to D. | Baseline; aim to keep ≤2. |
| EF-02 | Red/Blue cycles used (I) | For each run, number of I cycles (1 or 2) before progression to J. | Baseline; aim to keep ≤2. |
| EF-03 | Total stage latency per run | Wall-clock or elapsed time from stage A start to I2 handoff (and to POST_GATE if applicable). | Baseline; track trend. |
| EF-04 | Token/cost envelope per run | If available: total tokens or cost per run, optionally by stage or by model tier. | Baseline; use for model-routing tuning. |

### 4. Reliability indicators
Measures of checklist consistency and post-gate rollback.

| Metric ID | Name | Definition | Target (pilot) |
|-----------|------|-------------|----------------|
| RL-01 | Checklist vs audit mismatch rate | Proportion of runs where PACK_CHECKLIST.md and PACK_AUDIT_REPORT.md disagree on any Critical item (e.g. checklist YES but audit NO, or vice versa). | Zero; any mismatch is a process defect. |
| RL-02 | Post-I2 rollback incidents | Number of runs where the pack was accepted (PASS/CONDITIONAL PASS) but later had to be rolled back or corrected due to missed defect. | Zero; track if any. |
| RL-03 | Handoff completeness rate | Proportion of handoffs that include all required fields (Model tier used, Contradiction status, Applicable hard rules). | 100% after Gate Enforcement Contract adoption. |

---

## Baseline and Reporting

- **Baseline**: Establish baseline values during Phase 2 (first 1–2 planning-only dry-runs with explicit stage agent assignments). Record per-run metrics in run-root or a dedicated metrics file (e.g. `docs/Factory/runs/<RUN_ID>/RUN_METRICS.json` or `.md`).
- **Reporting**: After each run, a short summary (e.g. in RETRO.md or a one-page run summary) should state: GQ-01/GQ-04 for D and I2, DI-01/DI-02, EF-01/EF-02, RL-01/RL-03. Full metric set is optional for pilot; minimum set is gate quality + drift + handoff completeness.
- **Tuning**: Use metrics to tune model routing (e.g. move a stage to a higher tier if pass rate is low) and to tighten prompt/handoff requirements. Revisit METRICS_BASELINE after Phase 3 to add or relax targets.
- **Phase 3 first review (2026-02-18):** Documented in [PHASE_3_SUMMARY.md](PHASE_3_SUMMARY.md). Run RUN_20260218_0715_factory met all pilot targets; no tuning applied. Baseline established for GQ-03, EF-01/02, RL-03.

---

## Reference
- Stage-to-agent map: [STAGE_AGENT_MAP.md](STAGE_AGENT_MAP.md)
- Model routing: [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md)
- Gate enforcement: [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md)
- Rollout: [PHASED_ROLLOUT.md](PHASED_ROLLOUT.md)
