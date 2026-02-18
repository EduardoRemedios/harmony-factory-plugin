# Factory Agent Architecture (Multi-Agent Hardening Blueprint)

## Version
v1.1

## Change Log
- v1.1 (2026-02-18): Added pre-run knowledge lint requirement (same fashion as ORCHESTRATION).
- v1 (2026-02-18): Initial index for multi-agent hardening blueprint artifacts.

## Purpose
This directory holds the **Factory Multi-Agent Hardening Blueprint**: role-to-agent mapping, model routing, gate enforcement, metrics baseline, and phased rollout. Use these when running the Factory with dedicated agents/sub-agents and explicit model tiers.

## Documents (Read Order for Implementers)

| Document | Purpose |
|----------|---------|
| [STAGE_AGENT_MAP.md](STAGE_AGENT_MAP.md) | Definitive mapping of each Factory stage to a dedicated agent and responsibilities. |
| [MODEL_ROUTING_POLICY.md](MODEL_ROUTING_POLICY.md) | Stage-based model tiers (High-reasoning, Medium, Cost-optimized) and non-silent switching rules. |
| [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md) | Root-planner gate checks, policy-violation halt conditions, and stage prompt preamble contract. |
| [METRICS_BASELINE.md](METRICS_BASELINE.md) | Measurable quality/cost/drift KPIs for pilot dry-runs and tuning. |
| [PHASED_ROLLOUT.md](PHASED_ROLLOUT.md) | Phased rollout sequence from planning-only to execution-enabled runs. |

For the Cursor plugin that uses this blueprint, install **Harmony Factory** from the Cursor Marketplace (see the plugin repository README).

## Pre-run requirement (same as Factory)
- **Knowledge lint**: Before any stage runs, execute `bash scripts/knowledge_lint.sh` and persist output to `docs/Factory/runs/<RUN_ID>/KNOWLEDGE_LINT.txt`. Stage A may not start until the script passes and the artifact exists in run root. See [ORCHESTRATION.md](../ORCHESTRATION.md) §2.3 and [GATE_ENFORCEMENT_CONTRACT.md](GATE_ENFORCEMENT_CONTRACT.md) "Before run (pre-Stage A, mandatory)".

## Relationship to Factory Specs
- Stage entry/exit criteria and artifact contracts remain in [Spec/STAGE_CONTRACTS.md](../Spec/STAGE_CONTRACTS.md).
- Orchestration flow and role descriptions remain in [ORCHESTRATION.md](../ORCHESTRATION.md).
- Handoff template (with blueprint-driven fields) is in [templates/HANDOFF_STAGE_TEMPLATE.md](../templates/HANDOFF_STAGE_TEMPLATE.md).

The blueprint adds an enforcement and telemetry layer on top of the existing process; it does not replace it.
