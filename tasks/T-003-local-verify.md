# T-003 — Local verification gate (`pnpm verify`) and T-002 review fixes

> **O'zbekcha mazmuni:**
> - GitHub Actions hozir o'chiq, lekin bu loyiha uchun majburiy emas.
> - CI'dagi barcha tekshiruvlar endi bitta lokal buyruq bilan bajariladi: `pnpm verify`. Har bir vazifa `main` ga faqat shu buyruq `PASSED` bersa qo'shiladi.
> - T-002 review'idan ikki kichik tuzatish ham shu vazifaga kiradi.
> - GitHub'dagi CI qismi Actions yoqilgach T-004 da qilinadi.

- **Executor:** Gemini 3.8 Flash (Gemini CLI), or Sonnet 5.5 (Medium).
- **Phase:** H0.
- **Depends on:** T-002 (merged).
- **Allowed:**
  - adding scripts and dev-tool config in `code/`;
  - a local squash-merge into `main` and a push (No-Actions mode, `AGENTS.md` §6.7).
- **Not allowed:** product code changes, editing `.github/workflows/ci.yml`, starting servers, installing tools globally.

## 0. Start here (exact order)

1. **Working directory.** Check that your current directory is the workspace root `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma`. If it is anything else, stop and tell the owner.
2. **Read:**
   - `AGENTS.md` §2 and §6. Note §6.7, the merge gate in No-Actions mode.
   - This file.
   - `code/.github/workflows/ci.yml`, because the script mirrors it.
   - `tasks/reports/T-002.md`.
3. **Prepare.**
   - `git -C code switch main && git -C code pull`, then `git -C code status -sb`. It must be clean and in sync.
   - Create the branch: `git -C code switch -c task/T-003-local-verify`.

**Shell notes (Windows):**
- Run bash through `"C:\Program Files\Git\bin\bash.exe" -lc "<command>"`.
- Quote paths, because the workspace path contains a space.
- Use `git -C code ...` for the product repo.

## 1. Changes

### 1.1 `code/scripts/verify.sh` and the root script `"verify": "bash scripts/verify.sh"`

A bash script that runs the same checks as `.github/workflows/ci.yml`, locally and in one command.

**Behaviour:**
- `set -uo pipefail`, then `cd` to the repo root based on the script's own location, so it works from any directory.
- It must work in Git Bash on Windows and in bash on Linux. Quote every path.
- Each step prints a clear header.
- **All steps run even if one fails.** At the end, print a summary table (`step | PASS / FAIL / SKIP | seconds`) and one final line: `verify: PASSED` (with `(N skipped)` if any were skipped) or `verify: FAILED`. The exit code is non-zero if anything failed.

**Steps, in order:**

| # | Step | Command |
|---|---|---|
| 1 | install | `pnpm install --frozen-lockfile` |
| 2 | lint | `pnpm lint` |
| 3 | typecheck | `pnpm typecheck` |
| 4 | test (web) | `pnpm test` |
| 5 | build (web) | `pnpm build` |
| 6 | licenses (npm) | `node scripts/check-licenses.mjs` |
| 7 | restore (api) | `dotnet restore apps/api/Taklifnoma.slnx` |
| 8 | build (api) | `dotnet build apps/api/Taklifnoma.slnx -c Release --no-restore -warnaserror` |
| 9 | test (api) | `dotnet test apps/api/Taklifnoma.slnx -c Release --no-build` |
| 10 | format (api) | `dotnet format apps/api/Taklifnoma.slnx --verify-no-changes --no-restore` |
| 11 | licenses (nuget) | Same `nuget-license` command as in `ci.yml`. If the tool is not on `PATH`: **SKIP**, and print `dotnet tool install -g nuget-license` |
| 12 | compose | `docker compose -f deploy/docker-compose.dev.yml --env-file deploy/.env.example config --quiet` (works without the Docker daemon) |
| 13 | secrets | If `gitleaks` is on `PATH`, scan the **full git history** with redaction (check `gitleaks --help` for the current subcommand, e.g. `gitleaks git . --redact --no-banner`). Otherwise **SKIP**, and print the install hint `winget install Gitleaks.Gitleaks` |
| 14 | hygiene | Both checks must pass: `git log --format=%B \| grep -Eic 'co-authored\|claude\|gemini\|anthropic\|openai\|copilot\|generated (with\|by)'` prints `0`, and `git ls-files \| grep -Ei '(^\|/)(AGENTS\|CLAUDE\|GEMINI)\.md$\|\.claude/\|\.gemini/'` prints nothing |

Only steps 11 and 13 may SKIP, and only because the tool is missing. A tool that is present but fails is a **FAIL**.

### 1.2 Dependabot reads the compose file (`.github/dependabot.yml`)

The `docker` ecosystem only reads Dockerfiles, and `/deploy` has none. Replace that entry with `package-ecosystem: "docker-compose"` for directory `/deploy`. Keep the schedule, commit prefix and groups.

### 1.3 SPDX tokenizer (`scripts/check-licenses.mjs`)

Replace `/\(|\)|AND|OR|[^\s()]+/g` with `/\(|\)|\bAND\b|\bOR\b|[^\s()]+/g`, so identifiers that start with `AND` or `OR` are not split. Make no other behaviour change.

### 1.4 `code/README.md`

Replace the "Checks" command list with `pnpm verify` and one sentence saying what it runs. Keep the CI badge.

## 2. Process (No-Actions mode)

1. Make two commits on the branch, with no attribution:
   - `build: add local verify script`
   - `ci: fix dependabot compose ecosystem and spdx tokenizer`
2. `pnpm -C code verify` must print `verify: PASSED`. Any SKIP must be only one of the allowed ones.
3. **Prove that the gate can fail:**
   - Temporarily break one thing on the branch, for example add an unused variable to `packages/kit/src/utils/clamp.ts` so that lint fails.
   - Run `pnpm -C code verify` and confirm it prints `verify: FAILED` with a non-zero exit code.
   - Revert the change and confirm `git -C code status` is clean again. Never commit the broken state.
4. Squash-merge locally, per `AGENTS.md` §6.7:
   ```
   git -C code switch main
   git -C code merge --squash task/T-003-local-verify
   git -C code commit -m "build: add local verify gate and review fixes"
   git -C code push origin main
   git -C code branch -D task/T-003-local-verify
   ```
5. Run `pnpm -C code verify` once more on `main`.
6. **Cleanup from T-002:** the branch `task/T-002-ci` still exists, both locally and on `origin`. Run `git -C code diff main origin/task/T-002-ci --stat`. If it shows only differences that are already on `main` through the squash merge, delete the branch locally and remotely: `git -C code branch -D task/T-002-ci` and `git -C code push origin --delete task/T-002-ci`. If the diff shows anything that is not on `main`, keep the branch and report it.

## 3. Report

Write `tasks/reports/T-003.md` using the template. Include:

- the final summary table from `verify` on `main`, with timings;
- which steps were skipped and why;
- the result of the "gate can fail" proof.

Commit the report in the workspace repo (`docs: add T-003 report`) and push.
