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

Verified end-to-end with Laravel Installer 5.14 / React starter kit (July 2026). Verify current versions/flags at research time.

**The kit already ships most tooling — inspect before adding.** As of 2026 the React starter kit includes: Pint (`pint.json`), Prettier (`.prettierrc` + `prettier-plugin-tailwindcss`), ESLint 9 flat config, `.editorconfig`, `.gitattributes`, **both** CI workflows (`tests.yml`, `lint.yml`), `.github/dependabot.yml`, and **Larastan** (static analysis). It does **not** ship Husky/lint-staged, Boost, or git. So the skill's real additive work is: **git + pre-commit + Boost/CLAUDE.md**.

1. **Installer** — `laravel new <name> --react --pest --database=sqlite --npm --no-interaction` (React kit: Fortify auth + Inertia + React 19 + TS + Tailwind v4 + shadcn + Wayfinder + Pest). Don't use `--git`/`--github` here — create the remote at the end so the first commit includes all tooling. Confirm flags via `laravel new --help`.
2. **`git init -b main`** — **before** Husky (Husky's `init`/`prepare` needs a git repo; without it you get "`.git can't be found`").
3. **AI tooling** — `composer require laravel/boost --dev`, then `php artisan boost:install --guidelines --skills --mcp --no-interaction`. Boost writes its **own** `CLAUDE.md` + `AGENTS.md` (guidelines block), `.mcp.json`, `boost.json`, and curated skills under `.claude/skills`. **Complement, don't regenerate**: prepend a short project header to `CLAUDE.md` (project name, stack + versions, `composer setup`/`dev`/`ci:check` commands, pre-commit/CI notes).
4. **Pre-commit** — `npm i -D husky lint-staged`, `npx husky init`, then `npm run prepare` (wires `core.hooksPath`). Write `.husky/pre-commit` = merge-state guard + `npx lint-staged`. Add lint-staged to `package.json`: `*.php → vendor/bin/pint`, `*.{js,ts,jsx,tsx} → eslint --fix + prettier --write`, `*.{css,json,yml,yaml} → prettier --write`.
5. **CI / format / lint / Dependabot** — already present from the kit; only add/normalize if missing.
6. **Commit + remote** — `git add -A && git commit` (pre-commit hook runs), then if approved `gh repo create <name> --public|--private --source=. --remote=origin --push`.
7. **Smoke test** — `composer ci:check` (`npm run lint:check` + `format:check` + `types:check` + Pest) all green; `./vendor/bin/pest` (39 tests pass on a fresh kit); briefly boot `php artisan serve` / `composer dev` and curl `/` for a 200.
