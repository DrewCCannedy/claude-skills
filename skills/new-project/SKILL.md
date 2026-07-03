---
name: new-project
description: Bootstrap a fresh project in any stack from its latest official installer, scaffold official AI tooling, and wire up dev tooling (formatting, linting, pre-commit hooks, GitHub Actions, Dependabot), git, and a GitHub remote. Use when the user wants to start, create, scaffold, or bootstrap a new project or set up a new codebase in any language or framework.
---

# New Project

Bootstrap a new project end-to-end: latest official installer → official AI tooling → dev tooling → git + GitHub remote → verified working. Research the stack **at runtime** — never hardcode versions. Always present a checklist for approval **before** running anything.

## Workflow

### 1. Clarify the target
- Get the **stack** and **project name**. Note anything already specified (sub-choices, public/private, starter kit).
- The project is created in the **current directory**. Confirm the user has `cd`'d where they want it.

### 2. Research (do this live — do not rely on memory)
Web-search official docs to find, for this stack:
- Current **stable version** and the **official installer / CLI** command.
- Available **official starter kits** — prefer the richest official one (e.g. Laravel React kit, `create-t3-app`), not a bare framework.
- The **non-interactive flags** for the installer (headless, no prompts).
- Whether the stack has **official AI tooling** (e.g. Laravel Boost).
- The stack's official **formatter, linter, test runner, and package manager**.

Cite what you found. If the stack matches a recipe in [REFERENCE.md](REFERENCE.md), use it to save research.

### 3. Assemble the checklist — STOP and get approval
Present one approval block, with recommended defaults, covering:
- Installer command + chosen starter kit.
- **Sub-choices** (frontend, auth, DB, TypeScript, package manager) — surfaced here for the user to tweak.
- The 4 standard tooling groups (below).
- AI tooling plan (installer + `CLAUDE.md`).
- Git + GitHub remote — **ask public or private**.

**Do not run anything until the user approves.** Invite edits.

**Standard tooling checklist (all four are default):**
1. Official **formatter + linter** + `.editorconfig` + `.gitattributes`.
2. **Stack-native pre-commit** hooks running format + lint on staged files (Husky + lint-staged when JS is present; else the idiomatic tool — see [REFERENCE.md](REFERENCE.md)).
3. **Two GitHub Actions** — a `tests` workflow and a check-mode `lint` workflow (format/lint/types, no auto-fix).
4. **Dependabot** for automated dependency updates.

### 4. Execute on approval, in order
1. Run the official installer **non-interactively** → project in cwd.
2. **`git init`** now (no remote yet). Do this *before* pre-commit — hook managers like Husky need a git repo to wire into.
3. **Inspect what the starter kit already ships** and only add what's missing (modern kits often include the formatter, linter, `.editorconfig`, `.gitattributes`, CI workflows, and Dependabot already — don't duplicate them).
4. Run any official **AI installer**. If it writes its own `CLAUDE.md`/`AGENTS.md` (e.g. Boost), **complement** it — prepend a short project header (stack + versions + setup/run/test commands + gotchas), don't regenerate. Otherwise write `CLAUDE.md` yourself — see [REFERENCE.md](REFERENCE.md).
5. Add any missing formatter + linter config, `.editorconfig`, `.gitattributes` (from `templates/`).
6. Wire **stack-native pre-commit** (format + lint on staged files).
7. Add any missing `.github/workflows/tests.yml`, `.github/workflows/lint.yml`, `.github/dependabot.yml` (from `templates/`, filled per ecosystem).
8. Initial commit (let the pre-commit hook run), then — if a remote was approved — `gh repo create <name> --public|--private --source=. --remote=origin --push`.

### 5. Full smoke test
Install deps → run formatter → run linter → run test suite → briefly boot the dev server → validate the workflow YAML. Capture pass/fail for each.

### 6. Report
Give a pass/fail checklist of every item, the **repo URL**, and any **manual follow-ups** (interactive steps with no headless path, secrets/env vars to set).

## Notes
- **Non-interactive first.** Only hand the user a command to run themselves when an installer has no headless path — then continue afterward.
- **Never pin versions in this skill** — always research the latest at step 2.
- Detailed per-concern guidance and a Laravel worked example live in [REFERENCE.md](REFERENCE.md).
