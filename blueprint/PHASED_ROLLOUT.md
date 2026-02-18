# Factory Multi-Agent Phased Rollout (Multi-Agent Hardening Blueprint)

## Version
v1.1

## Change Log
- v1.1 (2026-02-18): Added mandatory knowledge lint step to Phase 2 and Phase 4 (same fashion as ORCHESTRATION).
- v1 (2026-02-18): Initial phased rollout sequence from planning-only to execution-enabled runs per Factory Multi-Agent Hardening Blueprint.

## Purpose
Define the ordered sequence for rolling out the multi-agent hardening (stage-to-agent map, model routing, gate enforcement, metrics) so that risk is contained and results are evaluated before expanding to execution-enabled runs.

---

## Phase 1 — Document and Lock
**Status:** Complete.  
**Objective**: Publish the blueprint artifacts and lock the stage-to-model routing table and prompt contract schema.

**Deliverables**:
- [STAGE_AGENT_MAP.md](STAGE_AGENT_MAP.md) — definitive stage-to-agent mapping.
- [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md) — stage-based model tiers and non-silent switching rules.
- [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md) — root-planner gate checks and policy-violation halt conditions.
- [METRICS_BASELINE.md](METRICS_BASELINE.md) — measurable quality/cost/drift KPIs.
- Handoff template updated to require Model tier used, Contradiction status, Applicable hard rules.

**Exit criterion**: All documents reviewed and accepted; handoff template changes merged. No run is required in Phase 1.

---

## Phase 2 — Planning-Only Dry-Runs
**Objective**: Run 1–2 full Factory planning-only runs with explicit stage agent assignments and model routing. No execution-enabled runs.

**Checklist**: Use [PHASE_2_RUN_CHECKLIST.md](PHASE_2_RUN_CHECKLIST.md) for step-by-step execution of each dry-run.

**Actions**:
1. **Knowledge lint (mandatory before Stage A):** Run `bash scripts/knowledge_lint.sh` and write output to `docs/Factory/runs/<RUN_ID>/KNOWLEDGE_LINT.txt`. Do not start Stage A until the script passes and the artifact is in run root. Same contract as [ORCHESTRATION.md](../ORCHESTRATION.md) §2.3.
2. Root Planner (or equivalent) orchestrates a full run A → I2 using the stage-to-agent map and model-routing policy.
3. Every stage agent receives the prompt preamble contract from [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md).
4. Root Planner enforces entry/exit gates and policy-violation halt conditions per GATE_ENFORCEMENT_CONTRACT.
5. Every handoff is populated with Model tier used, Contradiction status, Applicable hard rules.
6. After each run, record metrics from [METRICS_BASELINE.md](METRICS_BASELINE.md): gate quality (GQ-01, GQ-04), drift (DI-01, DI-02), efficiency (EF-01, EF-02), reliability (RL-01, RL-03).

**Exit criteria**:
- At least one planning-only run completes A through I2 with all handoffs compliant. **Met:** RUN_20260218_0715_factory (SIM-IMPL-02) completed A→I2 with PASS; handoffs compliant (Model tier, Contradiction status, Applicable hard rules).
- No policy violations (PV-01 through PV-07) observed, or any violation documented and process updated.
- Baseline metrics captured; no regression on gate pass rate vs pre-blueprint baseline (if available). **Met:** RUN_METRICS.md in run root; Phase 3 can evaluate/tune.

**Constraint**: `EXECUTION_MODE.txt` must remain `PLANNING_ONLY`; POST_GATE is skipped.

---

## Current state (post-Phase 4)
**All four phases are complete.** The blueprint is operational: stage-to-agent map, model routing, gate enforcement, and handoff contract are in use. First planning-only run (RUN_20260218_0715_factory) and first execution-enabled run (RUN_20260218_0930_factory) are done. A **Cursor plugin** scaffold is available in repo root at `cursor-plugin-factory/` (rules + skills for knowledge lint, Stage A, planning-only and execution-enabled runs); see [CURSOR_PLUGIN.md](CURSOR_PLUGIN.md). **Next step:** use `EXECUTION_PROMPT.md` in RUN_20260218_0930_factory to run the implementation agent for SIM-IMPL-02 (HB-005), or start further execution-enabled runs (e.g. main-track P2-08) when approved. Continue to collect metrics (GQ, DI, EF, RL) and RL-02 on execution runs.

---

## Phase 3 — Evaluate and Tune
**Objective**: Evaluate run telemetry against the metrics baseline and tune model routing or prompt contracts if needed.

**Status:** Complete. See [PHASE_3_SUMMARY.md](PHASE_3_SUMMARY.md) (2026-02-18).

**Actions**:
1. Review Phase 2 run metrics: gate quality by stage and tier, drift indicators, efficiency (cycles, latency, cost if available), reliability (checklist/audit alignment, handoff completeness).
2. If a stage shows low pass rate or high drift, consider moving that stage to a higher model tier (see MODEL_ROUTING_POLICY) or tightening the stage prompt preamble.
3. Update METRICS_BASELINE targets if needed; document any change in this file or in a short Phase 3 summary.
4. Optionally run a second planning-only dry-run with tuned routing to confirm improvement.

**Exit criteria**:
- Metrics reviewed and any tuning decisions documented. **Met** — PHASE_3_SUMMARY.md.
- Decision to proceed to Phase 4 (execution-enabled runs) is explicit and recorded. **Met** — Proceed when Eduardo approves; no execution-enabled run without approval.

---

## Phase 4 — Execution-Enabled Runs (Conditional)
**Objective**: Apply the same orchestration profile (stage agents, model routing, gate enforcement) to execution-enabled runs, including POST_GATE execution prompt generation.

**Preconditions**:
- Phase 2 and Phase 3 complete.
- Planning-only runs show stable gate quality and no unresolved policy violations.
- Eduardo approves expansion to execution-enabled runs.

**Actions**:
1. **Knowledge lint (mandatory before Stage A):** Run `bash scripts/knowledge_lint.sh` and write output to `docs/Factory/runs/<RUN_ID>/KNOWLEDGE_LINT.txt`. Do not start Stage A until the script passes and the artifact is in run root. Same contract as ORCHESTRATION §2.3.
2. Run initialization may set `EXECUTION_MODE.txt` to `EXECUTION_ENABLED` only when raw brief includes the required execution-enable fields (see ORCHESTRATION §0.3).
3. Full pipeline A → I2 unchanged; after I2 PASS and human Go, dispatch Execution Prompt Author (POST_GATE) with Medium tier per MODEL_ROUTING_POLICY.
4. Continue to collect metrics (GQ, DI, EF, RL); add RL-02 (post-I2 rollback) monitoring.
5. Any execution-enabled run that triggers a rollback or critical defect should be reviewed for process or prompt gaps.

**Exit criteria**:
- At least one execution-enabled run completes A → I2 → POST_GATE successfully. **Met:** RUN_20260218_0930_factory completed A→I2→POST_GATE; EXECUTION_PROMPT.md and HUMAN_GO.txt in run root; RUN_METRICS.md recorded.
- No increase in drift or reliability incidents attributable to the multi-agent setup; any incident is documented and mitigated.

---

## Rollback and Halt
- If Phase 2 or Phase 4 reveals repeated policy violations or gate failures that cannot be resolved by tuning, halt rollout and escalate to Eduardo. Option: revert to single-agent orchestration until blueprint is revised.
- If Phase 3 tuning does not improve metrics, do not proceed to Phase 4 until root cause is addressed (e.g. prompt contract, model capability, or scope of stage).

---

## Reference
- Blueprint sources: [STAGE_AGENT_MAP.md](STAGE_AGENT_MAP.md), [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md), [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md), [METRICS_BASELINE.md](METRICS_BASELINE.md).
- Factory process: [ORCHESTRATION.md](../ORCHESTRATION.md), [Spec/STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md).
