# Minimal setup to use Harmony Factory in your repo

Use this checklist so the **Harmony Factory** Cursor plugin can run in your own project. **You do not need access to any private repository.**

## 1. Base Factory layout (public)

Use the **[Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit)** to get the pipeline structure:

- `docs/Factory/` — ORCHESTRATION.md, SCRATCHPAD.md, Spec/, templates/, runs/
- `scripts/knowledge_lint.sh` — Pre-run validation (adapt the `required_files` list to your project)
- Project docs — e.g. docs/PROJECT_STATE.md, docs/ROADMAP.md, docs/CHANGELOG.md (create stubs as in the starter kit README)

From a repo that has the starter kit, you can run:

```bash
bash scripts/export_factory_starter_kit.sh /path/to/your-repo
```

Or copy the structure manually from [factory-starter-kit](https://github.com/EduardoRemedios/factory-starter-kit).

## 2. Blueprint (Agent Architecture)

Copy the **`blueprint/`** folder from **this plugin repository** into your repo as:

```
your-repo/docs/Factory/AgentArchitecture/
```

So that your repo has e.g. `docs/Factory/AgentArchitecture/STAGE_AGENT_MAP.md`, `GATE_ENFORCEMENT_CONTRACT.md`, `STAGE_A_DISPATCH_PROMPT.md`, etc. This folder is included in the plugin repo so you do not need access to any other (e.g. private) repo. See [blueprint/README_BLUEPRINT.md](blueprint/README_BLUEPRINT.md) in this repo.

## 3. Adapt to your project

- **AGENTS.md** (if you use it) — Update read order and canonical commands to match your project.
- **scripts/knowledge_lint.sh** — Set the `required_files` array to the files your project must have before a run (e.g. your state/roadmap docs). Make it executable: `chmod +x scripts/knowledge_lint.sh`.
- **docs/PROJECT_STATE.md**, **docs/ROADMAP.md** — Create and maintain as described in the Factory Starter Kit.

## 4. Verify

```bash
bash scripts/knowledge_lint.sh
```

If it passes, create a run folder under `docs/Factory/runs/` (e.g. `RUN_YYYYMMDD_HHMM_myproject/`) with `raw_brief.md` and `EXECUTION_MODE.txt`, then install the **Harmony Factory** plugin from the Cursor Marketplace and use the skills as needed.

## After setup

Install the **Harmony Factory** plugin from the Cursor Marketplace (or link locally). Use the skills **run-knowledge-lint**, **run-factory-stage-a**, **run-factory-planning-run**, and **run-factory-execution-run** as needed. The rule will apply when you work under `docs/Factory/`.
