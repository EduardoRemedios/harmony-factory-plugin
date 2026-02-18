# Publishing Harmony Factory to the Cursor Marketplace

The plugin **must live in its own public repository**, separate from any private project (e.g. Harmony). That way users and the Cursor team can access it without needing access to private repos. Follow these steps to publish so colleagues can install it from the Marketplace.

## 1. Create the standalone plugin repo

Create a **new public repository** (e.g. `harmony-factory-plugin` or `cursor-plugin-harmony-factory`) under your account or org. Copy the **entire contents** of this folder (`cursor-plugin-factory/`) to the **root** of that new repo:

- `.cursor-plugin/plugin.json`
- `rules/`
- `skills/`
- `assets/`
- `blueprint/` (so users can copy the Agent Architecture without any other repo)
- `README.md`, `SETUP.md`, `PUBLISHING.md`, `CHANGELOG.md`

This matches Cursor’s [single-plugin layout](https://github.com/cursor/plugin-template): one plugin per repo, no `marketplace.json`.

Update in **`plugin.json`** in the new repo:

- **`homepage`**: Your new plugin repo URL (e.g. `https://github.com/EduardoRemedios/harmony-factory-plugin`).
- **`repository`**: Same URL.

Ensure:

- `name` is lowercase kebab-case and unique.
- `logo`: `assets/logo.svg` exists and is committed.
- All skill and rule files have the required frontmatter (`name`, `description` for skills; `description` for rules).

## 2. Validate (if using Cursor’s template)

If you merged with the [Cursor plugin template](https://github.com/cursor/plugin-template):

```bash
node scripts/validate-template.mjs
```

Fix any reported errors (manifest, paths, frontmatter, logo).

## 3. Submission checklist

- [ ] Plugin repo is **public** and **standalone** (not inside a private repo).
- [ ] `.cursor-plugin/plugin.json` is valid and includes: `name`, `displayName`, `description`, `author`, `license`, `version`, `logo`, `keywords`, and component paths (`skills`, `rules`).
- [ ] `homepage` and `repository` point to the new plugin repo.
- [ ] All skills have `name` and `description` in frontmatter; rules have valid frontmatter.
- [ ] Logo is committed and referenced with a relative path in `plugin.json`.
- [ ] README explains that the plugin is standalone and that users get the blueprint from this repo and the base layout from [Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit) (no private repo access).
- [ ] `blueprint/` folder is included so users can copy `docs/Factory/AgentArchitecture/` without accessing Harmony or any other private repo.

## 4. Submit to Cursor

Send the plugin to the Cursor team for Marketplace listing:

- **Slack**: Use the Cursor community or partner channel if you have access.
- **Email**: `kniparko@anysphere.com` (as per the [plugin template](https://github.com/cursor/plugin-template)).

Include:

- **Repository URL** of the **standalone public plugin repo** (e.g. `https://github.com/EduardoRemedios/harmony-factory-plugin`).
- Short one-line description (e.g. “Multi-agent Factory pipeline for Cursor: knowledge lint, Stage A, planning-only and execution-enabled runs. Use with the public Factory Starter Kit; no private repo access required.”).
- That the plugin is intended for colleagues to use in their own projects/repos via the Marketplace, with no dependency on any private repository.

## 5. After approval

- Colleagues install **Harmony Factory** from the Cursor Marketplace.
- They use [Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit) for the base layout and copy the **blueprint/** folder from the plugin repo to their repo as `docs/Factory/AgentArchitecture/`. No access to Harmony or any private repo is required.

## Reference

- [Cursor plugin template](https://github.com/cursor/plugin-template)
- [Factory Starter Kit](https://github.com/EduardoRemedios/factory-starter-kit) (public base layout)
- This plugin repo (public): plugin + blueprint bundle
