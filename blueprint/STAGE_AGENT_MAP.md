# Factory Stage-to-Agent Map (Multi-Agent Hardening Blueprint)

## Version
v1.1

## Change Log
- v1.1 (2026-02-18): Added run-initialization note: knowledge lint must run before Stage A (same as ORCHESTRATION).
- v1 (2026-02-18): Initial definitive mapping of Factory stages to dedicated agents and responsibilities per Factory Multi-Agent Hardening Blueprint.

## Purpose
This document is the authoritative mapping of each Factory pipeline stage to a dedicated agent (or sub-agent), with explicit responsibilities, inputs, outputs, and handoff obligations. It anchors the multi-agent orchestration model and is referenced by the model-routing policy and gate-enforcement contract.

## Authority
- Source of truth for stage-to-agent assignment: this document.
- Stage entry/exit criteria and artifact contracts remain in [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md).
- Orchestration flow and role descriptions remain in [ORCHESTRATION.md](../ORCHESTRATION.md).

---

## Orchestrator (Not a Stage Agent)

| Agent ID | Name | Responsibility | Scope |
|----------|------|----------------|-------|
| RootPlanner | Root Planner | Orchestrates the pipeline. Before any stage: runs `bash scripts/knowledge_lint.sh` and persists output to run-root `KNOWLEDGE_LINT.txt` (must PASS before Stage A). Dispatches to stage agents in order. Enforces entry criteria before launch and exit criteria before accepting handoffs. Manages iteration caps for B/C/I. Does NOT generate artifact content. Invokes Intent Unlock Protocol on contradiction. | All stages |

---

## Stage Agents (Definitive Map)

| Stage | Agent ID | Agent Name | Responsibility | Primary Outputs | Handoff |
|-------|----------|------------|-----------------|-----------------|---------|
| A | IntentContractor | Intent Contractor | Convert raw brief into contract-grade intent. Source every requirement (`[SOURCE:RAW]` or `[INFERRED]`). Define scope, non-goals, acceptance criteria, Go/No-Go rule. Tag open questions BLOCKING/NON-BLOCKING. | `pack/intent.md` (v1) | `pack/HANDOFF/HANDOFF_STAGE_A.md` |
| B | RedTeam | Red Team (Intent) | Attack intent for gaps, contradictions, ambiguity, agent failure modes, verification holes. Findings only; no solutions. Include severity, why it matters, fix recommendation. | `pack/intent_redteam.md` | `pack/HANDOFF/HANDOFF_STAGE_B.md` |
| C | BlueSynthesis | Blue Team / Synthesis (Intent) | Harden intent from Red Team findings. No scope expansion; any net-new requirement tagged `[SCOPE EXPANSION]` + BLOCKING. Produce synthesis summary. Resolve or escalate Critical findings. | Updated `pack/intent.md` (v2+), `pack/intent_synthesis.md` | `pack/HANDOFF/HANDOFF_STAGE_C.md` |
| D | PurpleGate | Purple Gate (Intent Lock) | Evaluate intent against Purple Gate Checklist. Issue PASS / CONDITIONAL PASS / FAIL. Record bounded deferrals with micro-sprint hooks. No PASS if unapproved `[SCOPE EXPANSION]`. | `pack/intent_lock_report.md` | `pack/HANDOFF/HANDOFF_STAGE_D.md` |
| E | RiskAnalyst | Risk Analyst | Produce premortem and risk register from locked intent. List top failure scenarios, mitigations, severity, verification hooks. | `pack/premortem.md`, `pack/risk_register.md` | `pack/HANDOFF/HANDOFF_STAGE_E.md` |
| F | VerificationSpecialist | Verification Specialist | Create fixtures, verification plan, traceability matrix. Ensure every Critical/High constraint has at least one fixture/test/check. Fixtures follow naming conventions; domain areas only if in intent scope. | `pack/fixtures/`, `pack/verification_plan.md`, `pack/traceability_matrix.md` | `pack/HANDOFF/HANDOFF_STAGE_F.md` |
| G | SprintPlanner | Sprint Planner | Sequence micro-sprints with objective, inputs, outputs, entry/exit criteria, stop/go gates. Reference bounded deferral hooks. | `pack/micro_sprints.md` | `pack/HANDOFF/HANDOFF_STAGE_G.md` |
| H | EnvelopeAuthor | Envelope Author | Produce sprint envelope with file-touch budgets (per micro-sprint and total), verification steps, rollback criteria. Assign SPRINT_ID and write `SPRINT_ID.txt` in run root. | `SPRINT_ID.txt` (run root), `pack/<SPRINT_ID>_ENVELOPE.md` | `pack/HANDOFF/HANDOFF_STAGE_H.md` |
| I | RedBlueEnvelope | Red/Blue (Envelope) | Red Team attacks envelope + verification assets; Blue Team hardens. No Purple adjudication here. Max 2 cycles. Carry `[SCOPE EXPANSION]` to Purple. | `pack/<SPRINT_ID>_ENVELOPE_REDTEAM.md`, updated envelope and verification assets if needed | `pack/HANDOFF/HANDOFF_STAGE_I.md` |
| J | PackConsolidator | Pack Consolidator | Mechanical packaging only: produce PACK_MANIFEST.md and PACK_CHECKLIST.md. List all required files; confirm non-empty. No adjudication. PACK_AUDIT_REPORT.md listed as pending I2. | `pack/PACK_MANIFEST.md`, `pack/PACK_CHECKLIST.md` | `pack/HANDOFF/HANDOFF_STAGE_J.md` |
| I2 | PurpleAudit | Purple Audit (Pack Gate) | Evaluate full pack via PACK_CHECKLIST. Issue PASS / CONDITIONAL PASS / FAIL. Update PACK_MANIFEST to confirm PACK_AUDIT_REPORT.md present. No PASS if unapproved `[SCOPE EXPANSION]`. | `pack/PACK_AUDIT_REPORT.md`, updated `pack/PACK_MANIFEST.md` | `pack/HANDOFF/HANDOFF_STAGE_I2.md` |
| POST_GATE | ExecutionPromptAuthor | Execution Prompt Author | Only when EXECUTION_MODE.txt = EXECUTION_ENABLED and STAGE_I2 PASS and human Go. Instantiate EXECUTION_PROMPT.md from template; no placeholders. Include read order, micro-sprints, guardrails, skill routing, exit checklist. | `EXECUTION_PROMPT.md` (run root) | N/A (run terminal) |

---

## Cycle Stages (Iteration Caps)
- **STAGE_B** and **STAGE_C**: max 2 Red/Blue cycles; Root Planner enforces cap.
- **STAGE_I**: max 2 Red/Blue cycles; Root Planner enforces cap.

## Critical Gate Stages (Skill Invocation)
Per [STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md) and [ORCHESTRATION.md](../ORCHESTRATION.md), stage prompts for **STAGE_D**, **STAGE_J**, and **STAGE_I2** MUST include deterministic skill invocation when a relevant skill exists: `Use the <skill name> skill.` Otherwise: `No dedicated skill applies; execute via stage contract only.`

## Dependency Order (No Parallelization)
Stages run in strict order: A → B → C → D → E → F → G → H → I → J → I2 → [POST_GATE if execution-enabled]. No stage may start until its entry criteria are satisfied and the previous stage handoff reports exit criteria PASS.
