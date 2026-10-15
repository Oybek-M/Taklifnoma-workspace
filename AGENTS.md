# AGENTS.md — rules for coding agents

These rules apply to every coding agent (Claude Code, Gemini CLI, or any other) working in this workspace.
Read this file completely before starting any task, then read the task file you were given (`tasks/T-xxx-*.md`).
If a task file contradicts this file, this file wins — stop and report the conflict.

---

## 1. Workspace layout

```
Taklifnoma/                  <- PRIVATE planning workspace (never published). You start here.
├─ AGENTS.md  CLAUDE.md  GEMINI.md
├─ docs/                     <- plans and research (Uzbek). Source of truth for product decisions.
├─ tasks/                    <- task prompts (T-xxx-*.md) and your reports (tasks/reports/)
├─ tools/                    <- workspace tooling (e.g. git hooks)
└─ code/                     <- THE PRODUCT CODE: a separate git repository (private now, PUBLIC later)
```

- Start your agent session from the workspace root (so these rules load), but put all product code under `code/`.
- `code/` has its own git repository. Run git for it with `git -C code ...`.
- Treat everything inside `code/` as **public**: anyone may read it later, including its full git history.

## 2. Absolute rules (breaking any of them fails the task)

1. **No AI traces in the product.**
   - Commit messages, PR titles and bodies, code, comments and docs under `code/` must not contain any "Co-Authored-By" lines, any "Generated with …" lines, or any mention of Claude, Gemini, Anthropic, OpenAI, LLMs, AI assistants, prompts, agents or these task files.
   - Write as the project's human developer would.
   - A `commit-msg` hook (installed from `tools/hooks/`) enforces part of this. Never bypass it (`--no-verify` is forbidden).
2. **Never copy workspace material into `code/`.**
   - `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `docs/`, `tasks/`, `tools/`, `.claude/` and `.gemini/` stay outside `code/`.
   - Don't reference them from `code/`.
3. **No secrets in git.**
   - Real passwords, tokens, API keys and connection strings live only in `.env` files (git-ignored) or on the server.
   - Commit `.env.example` files with placeholder values only.
4. **No real personal data in `code/`.** The owner's family and guests (names, phones, photos, addresses) never go into the repository. Fixtures and seeds use clearly fictional data.
5. **Scope discipline.**
   - Do exactly what the task asks, nothing more.
   - If something is ambiguous, blocked or seems wrong, do not invent product decisions. Choose the most conservative option and record it under "Deviations / open questions" in your report.
6. **No servers, no deploys.**
   - Don't start long-running processes (dev servers, `docker compose up`, watchers) unless the task explicitly allows it.
   - Builds, tests, typechecks and `docker compose config` are fine.
   - **Exception — visual UI checks:** you may briefly start `pnpm dev:public`, `pnpm dev:studio` or `nuxt preview` to take screenshots (for example with Playwright). Rules:
     - take a few targeted screenshots only, with no long logs or DOM dumps;
     - stop the server as soon as you are done;
     - save the screenshots under `tasks/reports/img/T-xxx/` in the workspace, never in `code/`.
   - `docker compose up` of the **dev database** is allowed only when a task needs it, for example for API integration tests. Docker Desktop must be running.
   - Never touch the production VPS.
   - Never force-push.
   - Never rewrite published history.
7. **License policy.** Only permissive dependencies: MIT, Apache-2.0, BSD-2/3-Clause, ISC, 0BSD, Unlicense, CC0-1.0, BlueOak-1.0.0, and OFL-1.1 for fonts. Explicitly forbidden:
   - AutoMapper ≥ 15
   - MediatR ≥ 13
   - PrimeVue ≥ 5
   - GSAP
   - MinIO
   - SixLabors.ImageSharp (any SixLabors package)
   - add-to-calendar-button
   - Polotno, tldraw
   - Any GPL, LGPL-only-static, AGPL, SSPL, BSL or Elastic-licensed package

   If a needed package has an unclear license, stop and report.
8. **Language.**
   - Code, identifiers, comments, commit messages and docs inside `code/` are in **English**.
   - User-facing UI strings go into i18n files: `uz-Latn` (default), `uz-Cyrl`, `ru`, `en`.
   - Your task report is in English. The owner reads Uzbek summaries in `docs/`.

## 3. Tech stack (pinned majors — do not change without a task saying so)

| Area | Choice |
|---|---|
| Backend | ASP.NET Core on **.NET 10** (SDK pinned by `global.json`), Controllers + services + DTOs |
| Data | EF Core 10 + Npgsql, **PostgreSQL 18** (Docker image `postgres:18`) |
| Mapping | Mapperly (never AutoMapper) |
| Frontend | **Nuxt 4** (Vue 3.5, Vite), TypeScript strict |
| Studio UI | **Nuxt UI 4** (Tailwind CSS 4, Reka UI underneath) |
| Shared renderer | `packages/kit`: plain Vue 3 + own CSS (CSS variables). No UI library, no Tailwind |
| Validation | Zod 4 (TS) → exported JSON Schema → validated again in .NET |
| State | Pinia (+ immer in the editor) |
| i18n | @nuxtjs/i18n |
| Tests | xUnit + Testcontainers (.NET), Vitest (TS), Playwright (E2E) |
| Package manager | **pnpm 12** (version pinned in root `package.json` → `packageManager`) |
| Runtime | **Node 24** LTS |
| Infra | Docker Compose behind host Nginx (VPS), GitHub Actions |

Current versions (2026-10-14): nuxt 4.6.1, @nuxt/ui 4.11.3, vue 3.5.44, tailwindcss 4.3.3, zod 4.6.7, @nuxtjs/i18n 10.6.0, pnpm 12.11.2, .NET SDK 10.0.401.

**Nuxt 4 warning.** Most training data and blog posts show Nuxt 3. Nuxt 4 uses the `app/` source directory (`apps/public/app/pages/...`) and new TypeScript project references. When unsure about a Nuxt, Nuxt UI or Vue API, check the official docs (Nuxt MCP `https://nuxt.com/mcp`, Nuxt UI MCP `https://ui.nuxt.com/mcp`, or Context7) instead of guessing.

## 4. Code layout inside `code/`

```
code/
├─ apps/
│  ├─ api/          # .NET 10 solution: src/Taklifnoma.{Api,Application,Domain,Infrastructure}, tests/
│  ├─ public/       # Nuxt 4, SSR: landing + /<slug> invitation pages (guests)
│  └─ studio/       # Nuxt 4, ssr:false: editor, creator dashboard, super-admin
├─ packages/
│  ├─ kit/          # invitation renderer: section components, themes, schema, pure utils
│  ├─ api-client/   # generated from OpenAPI — never edit by hand (added in a later task)
│  └─ templates/    # template JSON + fictional demo content (added in a later task)
├─ deploy/          # docker-compose files, nginx samples, .env.example
└─ .github/workflows/
```

## 5. Conventions

### Frontend
- Vue SFCs use `<script setup lang="ts">` and the Composition API only. No Options API.
- TypeScript is `strict`. No `any` without a comment explaining why.
- `packages/kit` must be SSR-safe: no `window`/`document` at module scope. Guard browser-only code with `onMounted` or `import.meta.client`.
- `packages/kit` never imports Nuxt UI, Tailwind or Nuxt-specific APIs. It must render the same in `public` and inside `studio`.
- Styling in `kit`: scoped CSS plus CSS custom properties (design tokens) on the invitation root. Use container queries (`container-type: inline-size`, `cqw`) rather than viewport media queries.
- Accessibility basics: semantic HTML, `alt` text, focus states, `prefers-reduced-motion`.

### Backend
- Thin controllers. Logic lives in `Application` services. EF Core and external IO live in `Infrastructure`. Entities and rules live in `Domain`.
- Time: UTC everywhere (`DateTimeOffset`, `timestamptz`). Event local times are stored with their offset or time zone (`Asia/Tashkent`).
- IDs: UUIDv7 (`Guid.CreateVersion7()`).
- Nullable reference types enabled. Warnings are errors.
- Configuration comes from `appsettings.json` placeholders plus environment variables (e.g. `ConnectionStrings__Default`). Never put real values in the repo.

### Git
- Conventional Commits, for example: `feat(kit): add countdown section`, `fix(api): reject reserved slugs`, `chore: ...`, `docs: ...`, `test: ...`, `ci: ...`.
- Keep commits small and focused. The commit author is the repository's configured git user — don't change git config.
- Branches: `task/T-xxx-short-name`, unless the task says to commit to `main`.

### Ports (local development)

| Service | Address |
|---|---|
| API | http://localhost:5300 |
| public | http://localhost:3000 |
| studio | http://localhost:3001 |
| PostgreSQL (Docker) | 127.0.0.1:5433 (5432 is taken by another local project) |

## 6. Task protocol

1. Read `AGENTS.md`, then the task file, then every doc section the task references.
2. Implement the scope.
3. Run all verification commands listed in the task. All of them must pass. If one cannot pass, explain why in the report.
4. Write the report to `tasks/reports/T-xxx.md` using the template in `tasks/README.md`.
5. Commit the code in `code/` (no attribution, see §2.1).
6. Commit and push the workspace only if the task says so.
7. **Merge gate.** Nothing reaches `main` until the checks have passed:
   - **With GitHub Actions:** open a PR and merge only when every CI job is green.
   - **No-Actions mode** (current since 2026-10-15; Actions is disabled on the account):
     1. Work on a `task/T-xxx-...` branch, in the worktree the task names (`code/` for the frontend track, `code-api/` for the backend track).
     2. When the work is done, integrate it from inside that worktree (`<wt>` = `code` or `code-api`):
        ```
        git -C <wt> fetch origin
        git -C <wt> rebase origin/main            # resolve conflicts if any
        pnpm -C <wt> verify                       # must end with PASSED
        git -C <wt> reset --soft origin/main
        git -C <wt> commit -m "<conventional message>"
        git -C <wt> push origin HEAD:main          # if rejected: start again from fetch
        ```
     3. Delete the task branch.
        - In `code/`: `git switch main && git pull --ff-only`.
        - In `code-api/`: `git switch --detach origin/main`.
     4. Paste the verify summary into the report.
     - **Never check out `main` in two worktrees at once.** Never force-push.
   - Never merge only "because it works" without one of these gates.
8. Finish with a short summary: what was done, what was not, and anything the owner must do by hand.
