# Factory Gate Enforcement Contract (Multi-Agent Hardening Blueprint)

## Version
v1.1

## Change Log
- v1.1 (2026-02-18): Added mandatory knowledge-lint pre-run gate (same fashion as ORCHESTRATION and STAGE_CONTRACTS).
- v1 (2026-02-18): Initial root-planner gate checks and policy-violation halt conditions per Factory Multi-Agent Hardening Blueprint.

## Purpose
Define the gate checks the Root Planner MUST run between stages, the policy-violation conditions that require immediate HALT, and the prompt-preamble contract each stage agent must receive. This document does not replace [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md) or [ORCHESTRATION.md](../ORCHESTRATION.md); it adds an explicit enforcement layer for multi-agent runs.

---

## Root Planner Gate Checks (Between Stages)

The Root Planner MUST perform the following checks. No stage agent may be dispatched until the prior stage is accepted.

### Before run (pre-Stage A, mandatory)
1. **Knowledge lint**: Run `bash scripts/knowledge_lint.sh` and persist the full output to `docs/Factory/runs/<RUN_ID>/KNOWLEDGE_LINT.txt`.
2. **Knowledge lint PASS**: The script must exit successfully and the output must record a PASS (e.g. `knowledge_lint: PASS`). If the script fails or output does not record PASS, HALT and report to Eduardo; do not start Stage A.
3. **Evidence in run root**: `KNOWLEDGE_LINT.txt` must exist in the run root before any stage agent is dispatched. This is the same contract as [ORCHESTRATION.md](../ORCHESTRATION.md) §2.3 and [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md) global rules.

### Before any stage (entry gate)
1. **Entry criteria satisfied**: All inputs required by [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md) for this stage exist on disk and (if LOAD) have been validated as non-empty and readable. For **Stage A only**: `KNOWLEDGE_LINT.txt` must exist in run root and record a successful knowledge-lint preflight (see "Before run" above).
2. **Previous handoff accepted**: The previous stage's handoff file exists, reports **Exit criteria PASS**, and does not list any BLOCKING open issue that would prevent progression.
3. **Iteration cap (B, C, I only)**: If this is a cycle stage (B, C, or I), the current iteration count is within the cap (max 2). If at cap, proceed to the next stage in sequence (D after C, J after I) with current state; do not retry.
4. **Execution mode (POST_GATE only)**: If the next step is POST_GATE (execution prompt generation), confirm `EXECUTION_MODE.txt` is `EXECUTION_ENABLED`, STAGE_I2 verdict is PASS, and human Go is recorded. If not, skip POST_GATE and terminate run.

### After each stage (exit gate)
1. **Handoff present**: `pack/HANDOFF/HANDOFF_STAGE_<CODE>.md` exists and is non-empty.
2. **Exit criteria PASS**: Handoff states **Exit criteria Status: PASS**. If FAIL, Root Planner handles retry per [ORCHESTRATION.md](../ORCHESTRATION.md) §7 (within iteration cap) or HALT and report to Eduardo.
3. **Model tier declared**: Handoff includes **Model tier used** per [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md); no silent model switch.
4. **Required outputs on disk**: All outputs listed in STAGE_CONTRACTS for this stage exist at the specified paths and are non-empty (except where template allows optional sections).
5. **Contradiction check**: If the stage output contradicts locked intent (e.g. new requirement that bypasses intent lock), do not accept handoff; invoke Intent Unlock Protocol (STAGE_CONTRACTS) and HALT until resolved.

### After STAGE_D (intent lock)
- If verdict is FAIL: HALT pipeline; report to Eduardo with reasons and required changes. Do not proceed to E.
- If CONDITIONAL PASS: ensure bounded deferrals have micro-sprint hooks; then allow progression.

### After STAGE_I2 (pack audit)
- If verdict is FAIL: HALT pipeline; report to Eduardo. Do not generate EXECUTION_PROMPT.md.
- If PASS or CONDITIONAL PASS: run is complete for planning pack; proceed to human review. If execution-enabled, proceed to POST_GATE only when human Go is given.

---

## Policy-Violation Halt Conditions (Immediate HALT)

The Root Planner and every stage agent MUST treat the following as immediate HALT. Record the violation in the current handoff as BLOCKING and do not proceed.

| ID | Condition | Who detects |
|----|-----------|-------------|
| PV-01 | Any attempt to generate `EXECUTION_PROMPT.md` or initialize downstream runs when `EXECUTION_MODE.txt` is `PLANNING_ONLY` | Root Planner, or any stage agent (must refuse and report) |
| PV-02 | Any net-new requirement or scope item that is not tagged `[SCOPE EXPANSION]` and (if approved) explicitly approved; unapproved scope expansion promoted downstream | Red/Blue/Purple agents; Root Planner on handoff review |
| PV-03 | Unresolved Critical finding from intent or envelope red team carried forward without being marked BLOCKING for Purple or resolved | Blue agent (C, I); Purple (D, I2) |
| PV-04 | Bounded deferral without a micro-sprint hook ID, or unbounded deferral presented as acceptable | Purple (D, I2); Root Planner on handoff review |
| PV-05 | Handoff missing required sections: Outputs produced, Exit criteria PASS/FAIL, Model tier used | Root Planner on exit gate |
| PV-06 | Stage agent switched model tier mid-stage without documented override | Root Planner (via handoff audit / telemetry) |
| PV-07 | Locked intent contradicted by downstream artifact (e.g. new requirement in envelope that is not in intent) without Intent Unlock | Root Planner; any stage agent that discovers the contradiction must report and HALT |

---

## Stage Prompt Preamble Contract (Required Per Stage)

Every stage agent MUST receive a prompt preamble that includes the following. The Root Planner (or equivalent orchestrator) is responsible for injecting this.

1. **Role**: Agent ID and name per [STAGE_AGENT_MAP.md](STAGE_AGENT_MAP.md) (e.g. "You are the Red Team agent for STAGE_B").
2. **Allowed writes**: Exact list of output paths and artifacts this agent may create or modify (from STAGE_CONTRACTS).
3. **Forbidden actions**: 
   - Do not generate EXECUTION_PROMPT.md or initialize downstream runs unless EXECUTION_MODE is EXECUTION_ENABLED (and only POST_GATE may generate the prompt).
   - Do not introduce untagged [SCOPE EXPANSION].
   - Do not carry unresolved Critical findings without marking BLOCKING for Purple.
   - Do not contradict locked intent; if you discover a contradiction, report and HALT.
4. **Required inputs**: LOAD (must read and summarize) and DISK (must exist) per STAGE_CONTRACTS.
5. **Output paths**: Canonical paths for all outputs and the handoff file.
6. **Exit criteria**: The exact exit criteria from STAGE_CONTRACTS for this stage; handoff must state PASS only if all are met.
7. **Model tier**: The model tier for this stage per [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md); agent must use this tier and declare it in the handoff.
8. **SCRATCHPAD**: If cross-run memory is needed, only `docs/Factory/SCRATCHPAD.md` section `## Active Pitfalls (Mandatory)` may be used.

---

## Handoff Assertions (Required in Every Handoff)

In addition to the existing [HANDOFF_STAGE_TEMPLATE.md](../templates/HANDOFF_STAGE_TEMPLATE.md) contents, each handoff MUST include:

- **Model tier used**: One of High-reasoning | Medium | Cost-optimized (per MODEL_ROUTING_POLICY).
- **Applicable hard rules**: A checklist (or reference) to the STAGE_CONTRACTS rules that apply to this stage (e.g. "Exit criteria from STAGE_CONTRACTS STAGE_B satisfied").
- **Contradiction status**: A one-line assertion: "No contradiction with locked intent detected" or "Contradiction detected: <description> — BLOCKING, escalate."

These may be embedded in the existing template sections (e.g. under Stage, or under Verification Steps) as long as they are present and auditable.
