# new-project — Reference

Deep guidance for the [SKILL.md](SKILL.md) workflow. Load the section you need; don't read it all.

## Non-interactive installer patterns

Goal: run the official installer with **zero prompts** so the whole bootstrap is unattended.

How to find the headless path:
- Check the installer's `--help` and official docs for flags like `--no-interaction`, `--yes`/`-y`, `--defaults`, `--quiet`, or a preset/template flag.
- Many `create-*` CLIs take every option as a flag; pass them all so nothing is asked. Resolve the sub-choices in the approval checklist first, then map each to a flag.
- Set `CI=true` in the environment — some tools suppress prompts when they detect CI.
- Pick a specific package manager flag (`--use-npm`/`--use-pnpm`/`--use-bun`) so the installer doesn't ask.

Fallback (rare): if an installer has **no** non-interactive path for some step, hand the user the exact command to run themselves, wait, then continue. Call this out in the final report.

Examples of headless installer shapes (verify the current flags at research time — do not trust these verbatim):
- Next.js: `npx create-next-app@latest <name> --ts --eslint --app --use-npm --no-import-alias` (+ tailwind/src-dir flags as chosen).
- Laravel: `laravel new <name> --react --pest --no-interaction` (starter kit + test runner as flags).
- Vite: `npm create vite@latest <name> -- --template react-ts`.
- T3: `npm create t3-app@latest <name> -- --CI --tailwind --trpc` (its `--CI` mode takes feature flags).

## Stack-native pre-commit matrix

Install the idiomatic hook manager for the stack; the hook runs **format + lint on staged files only**.

| Stack | Hook manager | What runs on commit |
|-------|--------------|---------------------|
| JS/TS (any Node project) | **Husky + lint-staged** | `eslint --fix` + `prettier --write` on staged `*.{js,ts,jsx,tsx}`; `prettier --write` on `*.{css,json,yml,yaml}` |
| PHP / Laravel | Husky + lint-staged (JS is present via Vite) | add `"*.php": "vendor/bin/pint"` to lint-staged |
| Python | **pre-commit** (`.pre-commit-config.yaml`) | `ruff --fix` + `ruff format` (or black + ruff) |
| Go | **lefthook** or native `.git/hooks/pre-commit` | `gofmt -w` / `goimports`, `golangci-lint run` |
| Rust | **lefthook** or native git hook | `cargo fmt`, `cargo clippy` |
| Unknown | lefthook (single binary, language-agnostic) | the stack's format + lint commands |

**JS Husky + lint-staged** — the salon-laravel shape:
- Install `husky` + `lint-staged`; add `"prepare": "husky"` to `package.json` scripts; `npx husky init`.
- `.husky/pre-commit` runs `npx lint-staged`. Guard against merge/rebase state (exit 0 if `MERGE_HEAD`/`CHERRY_PICK_HEAD`/`rebase-merge`/`rebase-apply` exist) so a stash doesn't clobber a merge.
- `lint-staged` config in `package.json` maps globs → format/lint commands.

## GitHub Actions conventions

Two lean workflows, mirroring salon-laravel. Both trigger on push/PR to the main branches.

- **`tests.yml`** — set up the language + package manager (e.g. `shivammathur/setup-php`, `actions/setup-node`), install deps, build if needed, run the test suite.
- **`lint.yml`** — **check mode only, never auto-fix**: run the formatter in `--check`/`--test` mode, the linter with no fix, and type-check (e.g. `tsc --noEmit`).

Keep them minimal. Use the stack's official `setup-*` action and cache dependencies. Fill the templates in `templates/workflow-*.yml` with the stack's real install/test/lint commands.

## CLAUDE.md authoring

Write a starter `CLAUDE.md` at the project root capturing:
- **Stack + versions** actually installed (language, framework, key deps) — read them from the lockfile/manifest after install, don't guess.
- **Commands**: how to install, run the dev server, run tests, format, lint. Prefer a one-command bootstrap if the stack supports it (Laravel: `composer setup`; document whatever exists).
- **Conventions**: formatter/linter in use, test framework, directory layout worth knowing.
- **Gotchas** discovered during setup (interactive steps, required env vars/secrets).

If the stack's ecosystem expects `AGENTS.md`, write that too (or symlink). Keep it a living starting point, not exhaustive. If an official AI installer (e.g. Laravel Boost) generates its own guidelines, run it and let `CLAUDE.md` complement — don't duplicate.

## Dependabot ecosystems

`.github/dependabot.yml` — set `package-ecosystem` to match the stack, plus `github-actions` for the workflows. Common values:

| Stack | `package-ecosystem` |
|-------|---------------------|
| JS/TS | `npm` |
| PHP | `composer` |
| Python | `pip` (or `uv`) |
| Go | `gomod` |
| Rust | `cargo` |
| GitHub Actions (always add) | `github-actions` |

Weekly schedule is a sane default. Add one `- package-ecosystem` block per manifest present in the repo.

## Worked example — Laravel (the user's most common stack)

Reproduces the `salon-laravel` fingerprint. Verify current versions/flags at research time.

1. **Installer** — `laravel new <name>` with the **React starter kit** (Fortify auth + Inertia v2 + React 19 + Tailwind v4 + shadcn + Wayfinder), Pest as the test runner, non-interactive. Confirm the exact flags via `laravel new --help`.
2. **AI tooling** — install **Laravel Boost** (`composer require laravel/boost --dev`, then its init) → registers the Boost MCP server + curated Laravel skills and Boost guidelines. Write `CLAUDE.md` documenting the project on top.
3. **Format + lint** — **Pint** (`pint.json` = `{"preset":"laravel"}`), **Prettier** (`.prettierrc` with `prettier-plugin-tailwindcss`, singleQuote, tabWidth 4), **ESLint 9 flat config** (typescript-eslint + react + react-hooks + import + prettier). `.editorconfig` + `.gitattributes` from templates.
4. **Pre-commit** — Husky + lint-staged: `*.php → vendor/bin/pint`, `*.{js,ts,jsx,tsx} → eslint --fix + prettier --write`, `*.{css,json,yml,yaml} → prettier --write`. Merge-state guard in `.husky/pre-commit`.
5. **CI** — `tests.yml` (setup-php + setup-node, composer/npm install, `npm run build`, `npm run test`, `./vendor/bin/pest`) and `lint.yml` (check-mode: `pint --test`, `prettier --check`, `eslint`, `tsc --noEmit`).
6. **Dependabot** — `composer` + `npm` + `github-actions`.
7. **Git/remote** — `git init`, commit, `gh repo create` (ask public/private), push.
8. **Smoke test** — `composer setup` (or install + migrate), `composer ci:check` (lint + format + types + tests), briefly boot `composer dev`.
