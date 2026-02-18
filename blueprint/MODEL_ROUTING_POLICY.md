# Factory Model Routing Policy (Multi-Agent Hardening Blueprint)

## Version
v1.1

## Change Log
- v1.1 (2026-02-18): Added tier-to-model mapping: High-reasoning = GPT 5.3 Codex, Medium = Sonnet 4.6, Cost-optimized (J) = Composer 1.5.
- v1 (2026-02-18): Initial stage-based model tiers and non-silent switching rules per Factory Multi-Agent Hardening Blueprint.

## Purpose
Define which model tier (high-reasoning, medium/default, cost-optimized) is used for each Factory stage agent, and enforce that the tier is stage-bound and declared in handoff metadata with no silent model changes mid-stage.

## Policy Summary
- **High-reasoning tier**: adversarial and adjudication stages (B, D, I, I2).
- **Medium/default tier**: synthesis, contract, and planning stages (A, C, E, F, G, H).
- **Cost-optimized tier**: deterministic/mechanical stages (J, and mechanical validation tasks).
- **Hard rule**: model tier is fixed per stage; handoff MUST record the tier used; no silent switch mid-stage.

---

## Stage-to-Tier Map (Authoritative)

| Tier | Stages | Rationale |
|------|--------|-----------|
| **High-reasoning** | B, D, I, I2 | Adversarial attack (B, I) and adjudication (D, I2) benefit from stronger reasoning; gate quality and drift prevention are critical. |
| **Medium/default** | A, C, E, F, G, H, POST_GATE | Contract authoring, synthesis, risk analysis, verification design, sequencing, and execution-prompt authoring; balanced quality and cost. |
| **Cost-optimized** | J | Mechanical packaging: manifest and checklist population, path and non-empty validation; no content judgment. |

## Per-Stage Tier Assignment

| Stage | Agent ID | Model Tier |
|-------|----------|------------|
| A | IntentContractor | Medium |
| B | RedTeam | High-reasoning |
| C | BlueSynthesis | Medium |
| D | PurpleGate | High-reasoning |
| E | RiskAnalyst | Medium |
| F | VerificationSpecialist | Medium |
| G | SprintPlanner | Medium |
| H | EnvelopeAuthor | Medium |
| I | RedBlueEnvelope | High-reasoning |
| J | PackConsolidator | Cost-optimized |
| I2 | PurpleAudit | High-reasoning |
| POST_GATE | ExecutionPromptAuthor | Medium |

---

## Tier-to-Model Mapping (Specified)

The following concrete models are assigned to each tier. The Root Planner and Cursor/API configuration MUST use these when dispatching stage agents.

| Tier | Model | Stages using this tier |
|------|-------|------------------------|
| **High-reasoning** | GPT 5.3 Codex | B, D, I, I2 |
| **Medium** | Sonnet 4.6 | A, C, E, F, G, H, POST_GATE |
| **Cost-optimized** | Composer 1.5 | J |

**Implementation note**: Map these names to the actual Cursor or API model identifiers (e.g. provider-specific IDs) when configuring agents. If a model name is unavailable in your environment, document the fallback in the run and in RETRO; the handoff must still record the tier (High-reasoning / Medium / Cost-optimized) used.

---

## Non-Silent Switching Rules (HARD)

1. **Stage-bound tier**: The model tier assigned to a stage is fixed for that run. The Root Planner MUST pass the tier to the stage agent in the dispatch prompt; the agent MUST use that tier.
2. **Handoff declaration**: Every handoff file MUST include a **Model tier used** line (e.g. `Model tier used: High-reasoning`) so that audit and telemetry can verify no silent switch occurred.
3. **No mid-stage switch**: An agent MUST NOT switch to a different model tier during execution of a single stage. If a re-run is needed, the same tier applies.
4. **Override**: Only an explicit, documented decision by Eduardo (e.g. in run RETRO or a run-root override file) may change the tier for a given stage in a given run; the handoff must still record the actual tier used.

---

## Implementation Notes (Blueprint-Level)
- Concrete models are specified above (GPT 5.3 Codex, Sonnet 4.6, Composer 1.5). Map these to Cursor/API identifiers when configuring; document any fallback in the run and in RETRO.
- Telemetry and metrics (see [METRICS_BASELINE.md](METRICS_BASELINE.md)) should record tier-per-stage and run-level cost/latency by tier for tuning.
