# Phase 4 Run Checklist — Execution-Enabled Run

## Version
v1.0

## Purpose
Checklist for one execution-enabled Factory run (A → I2 → POST_GATE) per [PHASED_ROLLOUT.md](PHASED_ROLLOUT.md) Phase 4. Use only when Eduardo has approved an execution-enabled run.

## Preconditions
- Phase 2 and Phase 3 complete.
- raw_brief includes required execution-enable fields (ORCHESTRATION §0.3):
  - `Execution Mode: EXECUTION_ENABLED`
  - `Execution Authorization: <human-approved reference>`
  - Optional: `Downstream Fan-Out: APPROVED` or `NOT_APPROVED`

---

## Pre-run (Root Planner)

| Step | Action | Evidence |
|------|--------|----------|
| 1 | Create run directory `docs/Factory/runs/<RUN_ID>/`. | Run root exists. |
| 2 | Create or copy `raw_brief.md` with execution authorization. | raw_brief contains Execution Mode: EXECUTION_ENABLED and Execution Authorization. |
| 3 | Write `EXECUTION_MODE.txt` with content `EXECUTION_ENABLED`. | File in run root. |
| 4 | Run `bash scripts/knowledge_lint.sh` from repo root. | Script exits 0. |
| 5 | Persist output to `docs/Factory/runs/<RUN_ID>/KNOWLEDGE_LINT.txt`. | File contains knowledge_lint: PASS. |
| 6 | If knowledge lint does not PASS: HALT. Do not start Stage A. | — |

---

## Pipeline A → I2
Same as [PHASE_2_RUN_CHECKLIST.md](PHASE_2_RUN_CHECKLIST.md): run stages A through I2 with stage agents, model routing, gate enforcement, and handoff contract (Model tier, Contradiction status, Applicable hard rules). Use dispatch prompts for A, B, C, D as needed; E–I2 per STAGE_CONTRACTS.

---

## After I2 PASS: Human Go
| Step | Action | Evidence |
|------|--------|----------|
| 1 | Confirm STAGE_I2 verdict is PASS or CONDITIONAL PASS. | HANDOFF_STAGE_I2.md, PACK_AUDIT_REPORT.md. |
| 2 | Record human Go for execution prompt generation. | e.g. HUMAN_GO.txt in run root or signed-off in RETRO/run log: "Human Go: <date> — <approver>". |
| 3 | If no human Go: do not run POST_GATE; terminate run at planning pack. | — |

---

## POST_GATE — Execution Prompt Author
| Step | Action | Evidence |
|------|--------|----------|
| 1 | Confirm EXECUTION_MODE.txt = EXECUTION_ENABLED, I2 PASS, human Go recorded. | Run root files. |
| 2 | Dispatch Execution Prompt Author (Medium tier, Sonnet 4.6). | — |
| 3 | Inputs: LOAD envelope, micro_sprints, verification_plan, traceability_matrix; DISK intent, risk_register, PACK_AUDIT_REPORT, SCRATCHPAD. | STAGE_CONTRACTS POST_GATE. |
| 4 | Output: `EXECUTION_PROMPT.md` at run root, instantiated from [EXECUTION_PROMPT_TEMPLATE.md](../templates/EXECUTION_PROMPT_TEMPLATE.md). | No placeholders; includes read order, micro-sprints, guardrails, skill routing, exit checklist. |
| 5 | Update PACK_MANIFEST if needed (execution prompt is run-root, not pack). | — |

---

## Post-run (metrics)
- Record metrics (GQ, DI, EF, RL) in run root (e.g. RUN_METRICS.md). Add RL-02 (post-I2 rollback) monitoring for execution runs.
- Any rollback or critical defect → review process/prompt gaps per PHASED_ROLLOUT.

---

## References
- [ORCHESTRATION.md](../ORCHESTRATION.md) §0.3 (Execution Enablement Contract)
- [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md) (POST_GATE)
- [PHASE_2_RUN_CHECKLIST.md](PHASE_2_RUN_CHECKLIST.md) (A→I2)
