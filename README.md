# Harmony Factory — Cursor Plugin

Run the Factory Multi-Agent pipeline from Cursor: knowledge lint, Stage A dispatch, planning-only (A→I2) and execution-enabled (A→I2→POST_GATE) runs. **Shareable via the Cursor Marketplace** so colleagues can use it in their own projects and repos. **Fully standalone** — users do not need access to any private repository.

## What this plugin does

- **Rule** (when working under `docs/Factory/`): Apply blueprint read order, knowledge lint before Stage A, handoff contract (Model tier, Contradiction status, Applicable hard rules), and fail-closed guardrails.
- **Skills** (invoke when you need them):
  - **run-knowledge-lint** — Run the knowledge lint script, persist to run root, block Stage A until PASS.
  - **run-factory-stage-a** — Dispatch Intent Contractor using the blueprint Stage A prompt; verify intent.md and HANDOFF_STAGE_A.
  - **run-factory-planning-run** — Full A→I2 planning-only run with gate enforcement and RUN_METRICS.
  - **run-factory-execution-run** — Full A→I2→POST_GATE with EXECUTION_PROMPT and HUMAN_GO.

## Use in your own repo

The plugin works in **any repository** that has a minimal Factory layout. You do **not** need access to a private Harmony repo.

1. **Base Factory layout** — Use the public **[Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit)** for the pipeline structure: `docs/Factory/` (ORCHESTRATION, Spec, templates, runs), `scripts/knowledge_lint.sh`, and project docs. Copy it into your repo (see the starter kit’s README for the export script or manual copy).
2. **Blueprint (Agent Architecture)** — Copy the **`blueprint/`** folder from this plugin repo to your repo as **`docs/Factory/AgentArchitecture/`**. That folder is included in this repository so you get the stage-to-agent map, model routing, gate contract, dispatch prompts, and phase checklists without needing any other private or internal repo.
3. **Install the plugin** — Install **Harmony Factory** from the Cursor Marketplace (or link locally during development).

See [SETUP.md](SETUP.md) for a step-by-step checklist.

## Installation
- ONLY possible when live in the marketplace (not yet live)
- **From Cursor Marketplace**: Search for **Harmony Factory** and install. (After the plugin is published; see [PUBLISHING.md](PUBLISHING.md) for submission.)
- **Local / development**: Install or link the plugin from this directory (per Cursor’s local plugin instructions).

## Relationship to other repos

- **This plugin repo** (public, standalone) — Contains the Cursor plugin (rules, skills, manifest) and the **blueprint** folder. Publish this repo so colleagues can install the plugin and copy the blueprint; they never need access to Harmony.
- **[Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit)** (public) — Earlier version of the Factory: pipeline structure, orchestration, templates, example run. Use it for the base layout in your repo. The plugin + blueprint is the newer, recommended approach on top of that structure.

## For maintainers

- **Publishing to the Marketplace**: See [PUBLISHING.md](PUBLISHING.md). The plugin must live in its **own public repo** (not inside a private project) so the Cursor team and users can access it.
- **Changelog**: See [CHANGELOG.md](CHANGELOG.md).

## License

MIT
