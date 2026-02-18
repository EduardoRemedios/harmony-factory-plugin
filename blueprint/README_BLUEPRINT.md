# Blueprint — Factory Agent Architecture

This folder contains the **Factory Multi-Agent Hardening Blueprint** (stage-to-agent map, model routing, gate enforcement, metrics, phased rollout, and stage dispatch prompts). It is included in this plugin repo so that **users do not need access to any private repository**.

## How to use

Copy this entire folder into your repo as:

```
your-repo/docs/Factory/AgentArchitecture/
```

So that the files here (e.g. `STAGE_AGENT_MAP.md`, `GATE_ENFORCEMENT_CONTRACT.md`, `STAGE_A_DISPATCH_PROMPT.md`) end up at `your-repo/docs/Factory/AgentArchitecture/...`.

## Base Factory layout

For the rest of the Factory layout (orchestration, spec, templates, runs directory, `scripts/knowledge_lint.sh`), use the public **[Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit)**. Run its export script from a repo that has it, or copy the structure manually. Then add this blueprint folder as `docs/Factory/AgentArchitecture/` as above.

## Relationship

- **Factory Starter Kit** (public) — Earlier version of the Factory: pipeline structure, orchestration, templates, example run. No Cursor plugin.
- **This plugin** (public) — Cursor rules and skills for the blueprint-driven workflow (knowledge lint gate, Stage A dispatch, planning-only and execution-enabled runs), plus this blueprint bundle. The plugin approach is the recommended way to run the Factory with Cursor.
