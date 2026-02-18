# Stage C Dispatch Prompt — Blue Team / Synthesis (Intent)

## Version
v1.0

## Purpose
Reusable dispatch for **STAGE_C (Blue Synthesis, Intent)** per [PHASE_2_RUN_CHECKLIST.md](PHASE_2_RUN_CHECKLIST.md). Replace `<RUN_ID>` with the run directory.

## Preconditions
- HANDOFF_STAGE_B.md exists and reports Exit criteria PASS.
- `pack/intent.md`, `pack/intent_redteam.md` exist.

## How to use
1. Replace `<RUN_ID>` in the prompt body with your run ID.
2. Use **Medium** tier (Sonnet 4.6). Iteration: 1 of max 2 (or 2 of max 2 if re-running).

## Prompt body (copy below; replace <RUN_ID>)

You are the **Blue Team / Synthesis (Intent)** agent for **STAGE_C** per STAGE_AGENT_MAP.md.

- **Agent ID**: BlueSynthesis | **Stage**: STAGE_C | **Model tier**: Medium | **Iteration**: 1 of max 2
- **Allowed writes**: `pack/intent.md` (update to v2+), `pack/intent_synthesis.md`, `pack/HANDOFF/HANDOFF_STAGE_C.md`
- **Forbidden**: EXECUTION_PROMPT.md; untagged [SCOPE EXPANSION]; carrying unresolved Critical without marking BLOCKING for Purple. intent.md ≤ 1,200 words; intent_synthesis.md ≤ 800; HANDOFF ≤ 500.
- **LOAD**: `pack/intent.md`, `pack/intent_redteam.md`
- **Exit criteria**: No unresolved Critical remain OR marked BLOCKING for Purple; any net-new requirement tagged [SCOPE EXPANSION] and BLOCKING.
- **Handoff**: Model tier used (Medium), Contradiction status, Applicable hard rules (STAGE_C exit criteria), Iteration 1 of max 2.

**Task:** Harden intent from Red Team findings. Update intent to v2+ and write intent_synthesis.md (resolution of each finding). Produce HANDOFF_STAGE_C.md. Set Exit criteria PASS only if all exit criteria met.
