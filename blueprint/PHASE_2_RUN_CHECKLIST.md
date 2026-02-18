# Phase 2 Run Checklist — Planning-Only Dry-Run

## Version
v1.0

## Purpose
Step-by-step checklist to execute one full Factory planning-only run (A → I2) per [PHASED_ROLLOUT.md](PHASED_ROLLOUT.md) Phase 2, with stage-to-agent map, model routing, and gate enforcement. Use this to run or audit a Phase 2 dry-run.

**Constraint**: `EXECUTION_MODE.txt` = `PLANNING_ONLY`. POST_GATE is skipped.

---

## Pre-run (Root Planner)

| Step | Action | Evidence |
|------|--------|----------|
| 1 | Create run directory `docs/Factory/runs/<RUN_ID>/` (e.g. `RUN_YYYYMMDD_HHMM_factory`). | Run root exists. |
| 2 | Copy or create `raw_brief.md` in run root. | `raw_brief.md` non-empty. |
| 3 | Write `EXECUTION_MODE.txt` with content `PLANNING_ONLY`. | File exists in run root. |
| 4 | Run `bash scripts/knowledge_lint.sh` from repo root. | Script exits 0. |
| 5 | Persist full script output to `docs/Factory/runs/<RUN_ID>/KNOWLEDGE_LINT.txt`. | File exists; contains `knowledge_lint: PASS` (or equivalent). |
| 6 | If knowledge lint does not PASS: **HALT**. Do not start Stage A. Fix context drift and re-run lint. | — |

---

## Stage execution order (A → I2)

Each stage: (1) satisfy entry gate per [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md), (2) dispatch stage agent with preamble + model tier, (3) verify exit gate and handoff (including **Model tier used**, **Contradiction status**, **Applicable hard rules**).

| Stage | Agent | Model tier → Model | Entry gate | Exit gate / handoff |
|-------|--------|---------------------|------------|----------------------|
| **A** | Intent Contractor | Medium → Sonnet 4.6 | raw_brief, KNOWLEDGE_LINT.txt PASS, EXECUTION_MODE.txt | HANDOFF_STAGE_A.md, intent.md v1. Dispatch: [STAGE_A_DISPATCH_PROMPT.md](STAGE_A_DISPATCH_PROMPT.md). |
| **B** | Red Team (Intent) | High-reasoning → GPT 5.3 Codex | HANDOFF_A PASS, intent.md | HANDOFF_STAGE_B.md, intent_redteam.md. Dispatch: [STAGE_B_DISPATCH_PROMPT.md](STAGE_B_DISPATCH_PROMPT.md). |
| **C** | Blue Synthesis (Intent) | Medium → Sonnet 4.6 | HANDOFF_B PASS | HANDOFF_STAGE_C.md, intent.md v2+, intent_synthesis.md. Dispatch: [STAGE_C_DISPATCH_PROMPT.md](STAGE_C_DISPATCH_PROMPT.md). |
| **D** | Purple Gate (Intent Lock) | High-reasoning → GPT 5.3 Codex | HANDOFF_C PASS | intent_lock_report.md; if FAIL → HALT. Dispatch: [STAGE_D_DISPATCH_PROMPT.md](STAGE_D_DISPATCH_PROMPT.md). |
| **E** | Risk Analyst | Medium → Sonnet 4.6 | HANDOFF_D PASS, locked intent | HANDOFF_STAGE_E.md, premortem.md, risk_register.md |
| **F** | Verification Specialist | Medium → Sonnet 4.6 | HANDOFF_E PASS | HANDOFF_STAGE_F.md, fixtures/, verification_plan.md, traceability_matrix.md |
| **G** | Sprint Planner | Medium → Sonnet 4.6 | HANDOFF_F PASS | HANDOFF_STAGE_G.md, micro_sprints.md |
| **H** | Envelope Author | Medium → Sonnet 4.6 | HANDOFF_G PASS | HANDOFF_STAGE_H.md, SPRINT_ID.txt, pack/<SPRINT_ID>_ENVELOPE.md |
| **I** | Red/Blue (Envelope) | High-reasoning → GPT 5.3 Codex | HANDOFF_H PASS | HANDOFF_STAGE_I.md; max 2 cycles |
| **J** | Pack Consolidator | Cost-optimized → Composer 1.5 | HANDOFF_I PASS | HANDOFF_STAGE_J.md, PACK_MANIFEST.md, PACK_CHECKLIST.md |
| **I2** | Purple Audit (Pack Gate) | High-reasoning → GPT 5.3 Codex | HANDOFF_J PASS | HANDOFF_STAGE_I2.md, PACK_AUDIT_REPORT.md; if FAIL → HALT |

**Cycle caps**: B and C max 2 Red/Blue cycles; I max 2 cycles. Root Planner enforces.

---

## Per-stage dispatch (Root Planner)

For each stage:

1. **Entry gate**: Confirm previous handoff PASS, required inputs on disk, iteration within cap (B/C/I).
2. **Preamble**: Inject [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md) stage prompt preamble (role, allowed writes, forbidden actions, required inputs, output paths, exit criteria, **model tier**, SCRATCHPAD).
3. **Model**: Use the model for the tier in the table above (see [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md)).
4. **Stage contract**: Include stage-specific inputs/outputs and exit criteria from [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md).
5. **Handoff template**: Use [HANDOFF_STAGE_TEMPLATE.md](../templates/HANDOFF_STAGE_TEMPLATE.md) (v1.2): include **Model tier used**, **Contradiction status**, **Applicable hard rules**.

---

## Policy violations (immediate HALT)

If any of these occur, record in handoff as BLOCKING and stop run. See [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md) § Policy-Violation Halt Conditions.

- **PV-01**: EXECUTION_PROMPT.md or downstream run when PLANNING_ONLY.
- **PV-02**: Untagged [SCOPE EXPANSION] promoted.
- **PV-03**: Unresolved Critical finding carried without BLOCKING for Purple.
- **PV-04**: Bounded deferral without micro-sprint hook.
- **PV-05**: Handoff missing Outputs, Exit criteria, Model tier used.
- **PV-06**: Model tier switched mid-stage without override.
- **PV-07**: Locked intent contradicted without Intent Unlock.

---

## Post-run (metrics)

After the run completes A through I2:

1. Record metrics per [METRICS_BASELINE.md](METRICS_BASELINE.md): GQ-01, GQ-04, DI-01, DI-02, EF-01, EF-02, RL-01, RL-03.
2. Persist in run root (e.g. `RUN_METRICS.md` or run RETRO section) for Phase 3 evaluation.

---

## References

- [STAGE_AGENT_MAP.md](STAGE_AGENT_MAP.md) — Agent IDs and responsibilities
- [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md) — Tier → model and handoff declaration
- [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md) — Entry/exit gates, preamble, PV-01–PV-07
- [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md) — Entry/exit criteria and inputs/outputs per stage
- [ORCHESTRATION.md](../ORCHESTRATION.md) — Pipeline flow and role descriptions
