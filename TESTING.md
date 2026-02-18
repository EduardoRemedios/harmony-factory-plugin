# Testing the plugin before Marketplace

Use this guide to verify the **Harmony Factory** plugin works before submitting to the Cursor Marketplace. Have a colleague run through these steps in a test repo.

## 1. Install the plugin locally

The plugin is not on the Marketplace yet, so install it from the repo:

1. **Clone this repository** to a folder on your machine:
   ```bash
   git clone https://github.com/EduardoRemedios/harmony-factory-plugin.git
   cd harmony-factory-plugin
   ```
   You should see: `.cursor-plugin/`, `rules/`, `skills/`, `assets/`, `blueprint/`, README.md, etc.

2. **Add the plugin in Cursor** from that folder:
   - In Cursor, open **Settings** (or **Cursor Settings**).
   - Look for **Plugins** / **Extensions** or **Add plugin**.
   - Choose **Add plugin from path** (or equivalent) and select the **harmony-factory-plugin** folder (the one that contains `.cursor-plugin/plugin.json`).
   - If there is no “add from path” option, check Cursor’s documentation for “install plugin from local folder” or “development plugin”.

3. Confirm the plugin is listed (e.g. as **Harmony Factory**) and enabled.

## 2. Prepare a test repo with Factory layout

The plugin expects a repo that has the Factory structure. Two options:

**Option A — Use Factory Starter Kit (recommended)**

1. Clone or create a test repo.
2. Follow the [Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit) README to copy its layout into your test repo (e.g. run the export script, or copy `docs/Factory/`, `scripts/`, `AGENTS.md` manually).
3. Create the doc stubs the starter kit needs: `docs/PROJECT_STATE.md`, `docs/ROADMAP.md`, `docs/CHANGELOG.md`.
4. Copy the **`blueprint/`** folder from **this plugin repo** (harmony-factory-plugin) into your test repo as **`docs/Factory/AgentArchitecture/`**:
   ```bash
   cp -R /path/to/harmony-factory-plugin/blueprint /path/to/your-test-repo/docs/Factory/AgentArchitecture
   ```
5. Adapt `scripts/knowledge_lint.sh`: set the `required_files` array to files that exist in your test repo (e.g. `docs/PROJECT_STATE.md`, `docs/ROADMAP.md`). Make it executable: `chmod +x scripts/knowledge_lint.sh`.
6. Run:
   ```bash
   cd /path/to/your-test-repo && bash scripts/knowledge_lint.sh
   ```
   It should pass (exit 0).

**Option B — Minimal layout by hand**

- Create: `docs/Factory/AgentArchitecture/` (copy contents from this repo’s `blueprint/`), `docs/Factory/runs/`, `docs/Factory/ORCHESTRATION.md`, `docs/Factory/SCRATCHPAD.md`, `scripts/knowledge_lint.sh` (adapt from Factory Starter Kit). Ensure knowledge lint passes.

## 3. Open the test repo in Cursor

- Open the **test repo** (the one with the Factory layout) in Cursor.
- Ensure the **Harmony Factory** plugin is still enabled (it applies to any workspace).

## 4. What to test

**A. Rule (Factory Blueprint context)**

- Open or create a file under `docs/Factory/` (e.g. `docs/Factory/runs/RUN_20260218_1200_test/raw_brief.md` or `docs/Factory/AgentArchitecture/README.md`).
- In chat, ask the agent to “run Stage A for this run” or “what should we do before Stage A?”.
- **Success:** The agent should refer to the blueprint (read order, knowledge lint before Stage A, handoff contract) and/or run knowledge lint. It should not start Stage A without KNOWLEDGE_LINT.txt in run root.

**B. Skill: run-knowledge-lint**

- Create a run folder, e.g. `docs/Factory/runs/RUN_20260218_1200_test/`, with a short `raw_brief.md` and `EXECUTION_MODE.txt` containing `PLANNING_ONLY`.
- In chat, ask: “Run the knowledge lint for this run and persist the output to the run root.”
- **Success:** The agent runs `bash scripts/knowledge_lint.sh`, writes the output to `docs/Factory/runs/RUN_20260218_1200_test/KNOWLEDGE_LINT.txt`, and reports PASS or FAIL. It should say Stage A may proceed only if PASS.

**C. Skill: run-factory-stage-a (optional)**

- After knowledge lint has passed for a run, ask: “Run Factory Stage A for run RUN_20260218_1200_test using the blueprint dispatch prompt.”
- **Success:** The agent uses the Stage A dispatch prompt from `docs/Factory/AgentArchitecture/STAGE_A_DISPATCH_PROMPT.md`, replaces `<RUN_ID>`, and produces or updates `pack/intent.md` and `pack/HANDOFF/HANDOFF_STAGE_A.md` (or explains what it would do). Handoff should mention Model tier and Exit criteria.

## 5. Success criteria

- Plugin is discoverable and enabled in Cursor after “add from path”.
- In a repo with the Factory layout, the agent respects the blueprint (read order, knowledge lint gate, handoff contract) when working under `docs/Factory/`.
- The **run-knowledge-lint** workflow runs the script and persists to run root; the agent blocks Stage A until lint PASS.
- (Optional) **run-factory-stage-a** produces intent and handoff artifacts consistent with the blueprint.

## 6. Report back

- Note whether the plugin appeared in Cursor after adding from path.
- Note which of the tests (A, B, C) were run and whether they passed.
- If something failed: Cursor version, OS, and a short description of what the agent did instead of the expected behavior. If possible, share the exact prompt used.

Once this passes, the plugin is ready for step 2 (submit to the Cursor Marketplace).
