# Changelog — Harmony Factory Cursor Plugin

## 1.0.0 (initial)

- Rule: `factory-blueprint` — Blueprint read order, knowledge lint before Stage A, handoff contract, fail-closed guardrails (applies under `docs/Factory/`).
- Skills:
  - `run-knowledge-lint` — Run knowledge lint and persist to run root; block Stage A until PASS.
  - `run-factory-stage-a` — Dispatch Intent Contractor (Stage A) with blueprint prompt and allowed writes.
  - `run-factory-planning-run` — Full A→I2 planning-only run with gate enforcement and RUN_METRICS.
  - `run-factory-execution-run` — Full A→I2→POST_GATE with EXECUTION_PROMPT and HUMAN_GO.
- Marketplace-ready manifest (plugin.json), logo (assets/logo.svg), README, SETUP.md, PUBLISHING.md.
- **Standalone**: Plugin must live in its own public repo (e.g. harmony-factory-plugin); users do not need access to Harmony or any private repo. Blueprint bundled in `blueprint/`; base layout from public [Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit).
