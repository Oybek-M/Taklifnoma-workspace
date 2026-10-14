# T-001 — Bootstrap the code repository (monorepo skeleton)

> **O'zbekcha mazmuni:**
> - `code/` papkasida mahsulot kodi uchun alohida git repo yaratiladi. Ichida: ikkita Nuxt 4 ilova (public SSR, studio SPA + Nuxt UI 4), umumiy `kit` paketi, .NET 10 solution, PostgreSQL 18 uchun dev docker-compose, lint/typecheck/test sozlamalari va AI izlarini to'sadigan git hook'lar.
> - Hammasi build bo'lishi, test'lardan o'tishi va private GitHub repo'ga push qilinishi kerak.
> - Oxirida workspace'ning o'zi ham alohida private repo sifatida GitHub'ga joylanadi.

- **Executor:** Sonnet 5.5, effort **High**.
- **Phase:** H0.
- **Depends on:** nothing.
- **Allowed:** installing pnpm globally if missing, `npm`/`pnpm`/`dotnet` package installs, creating two private GitHub repos with `gh`.
- **Not allowed:** starting dev servers or containers (`docker compose up`), touching the VPS.

## 0. Read first

1. `AGENTS.md`, all of it. Especially §2 (absolute rules), §3 (stack and versions) and §5 (conventions and ports).
2. `docs/02-REJA.md`: §3 Arxitektura, §4 Texnologiyalar, §5 Repo tuzilmasi, §6 Domenlar. They are in Uzbek; the diagrams, tables and code blocks are enough.

## 1. Goal

Create `code/` as a new git repository with a minimal but **working** monorepo skeleton:

- two Nuxt 4 apps;
- one shared Vue package;
- one .NET 10 solution;
- a dev Docker Compose file for PostgreSQL 18;
- lint, typecheck and test tooling.

Every verification command in §4 passes. The repository is pushed to a new private GitHub repo `Oybek-M/Taklifnoma`. Finally, the workspace itself (everything except `code/`) becomes the private repo `Oybek-M/Taklifnoma-workspace`.

No product features yet. Placeholders only, but the wiring must be real: the shared `kit` component must actually render in both apps.

## 2. Pre-flight checks (stop and report if any fails)

- `node --version` returns v24.x.
- `dotnet --version` returns 10.0.x.
- `docker --version` works.
- `gh auth status` shows that the account is logged in.
- `pnpm --version`: if pnpm is missing, run `npm install -g pnpm@12.11.2`, then re-check.
- `gh repo view Oybek-M/Taklifnoma` and `gh repo view Oybek-M/Taklifnoma-workspace` must both report **not found**. If either already exists, stop and report.
- `code/` must not exist yet. If it does, stop and report.

## 3. Requirements

### 3.1 Repository basics (`code/`)

- Initialize with `git init -b main`.
- **Install the workspace hooks:** copy `tools/hooks/commit-msg` and `tools/hooks/pre-commit` into `code/.git/hooks/`. Then prove they work **before** your first real commit:
  - `git -C code commit --allow-empty -m "test" -m "Co-Authored-By: x"` must **fail**.
  - `git -C code log` must still show no commits.
- Append these lines to `code/.git/info/exclude`. This is a local-only ignore list — **do not** put these names in `.gitignore`:
  ```
  .claude/
  .gemini/
  AGENTS.md
  CLAUDE.md
  GEMINI.md
  ```
- `.gitignore` covers:
  - Node: `node_modules`, `.pnpm-store`
  - Nuxt: `.nuxt`, `.output`, `.data`, `dist`
  - .NET: `bin`, `obj`, `*.user`, `.vs`, `TestResults`
  - coverage, `*.log`, `.DS_Store`, `Thumbs.db`, `.idea`, `.vscode`
  - `.env` and `.env.*` but **not** `.env.example`
  - a local media folder `/storage/`
- `.gitattributes`: `* text=auto eol=lf`, plus binary markers for images, fonts and audio.
- `.editorconfig`: utf-8, lf, final newline, trim trailing whitespace except `*.md`. 2-space indent by default, 4 for `*.cs` and `*.csproj`-family files.
- `.nvmrc` containing `24`.
- `README.md` (English, short, neutral). Contents:
  - one-line description ("Taklifnoma — an invitation builder for weddings and celebrations");
  - repo layout;
  - prerequisites (Node 24, pnpm 12, .NET 10 SDK, Docker);
  - quick-start commands;
  - "License: to be decided".
  - **No** mention of tools, agents or AI.
- **No** LICENSE file yet.

### 3.2 JS workspace (pnpm)

- Root `package.json`:
  - `"name": "taklifnoma"`, `"private": true`
  - `"packageManager": "pnpm@12.11.2"`
  - `"engines": { "node": ">=24" }`
  - scripts:
    - `dev:public` → `pnpm --filter @taklifnoma/public dev`
    - `dev:studio` → `pnpm --filter @taklifnoma/studio dev`
    - `build` → `pnpm -r --if-present build`
    - `lint` → `pnpm -r --if-present lint`
    - `typecheck` → `pnpm -r --if-present typecheck`
    - `test` → `pnpm -r --if-present test`
- `pnpm-workspace.yaml` lists `apps/public`, `apps/studio`, `packages/*`.
- Commit the lockfile (`pnpm-lock.yaml`).

### 3.3 `packages/kit` — shared renderer package (placeholder)

- `package.json`:
  - `"name": "@taklifnoma/kit"`, `"private": true`, `"type": "module"`
  - `"exports": { ".": "./src/index.ts" }`, so it is consumed from source with no build step
  - `vue` as a **peerDependency** (and devDependency)
  - `zod` as a dependency
  - scripts: `lint`, `typecheck` (`vue-tsc --noEmit`), `test` (`vitest run`)
- `src/components/KitHello.vue`:
  - a tiny SSR-safe component that renders a box with a heading and the prop `name`;
  - styled with **scoped CSS** and CSS custom properties (`--tk-color-primary`, etc.) declared on its root element;
  - no Tailwind, no Nuxt UI.
- `src/utils/clamp.ts`: a pure function `clamp(value, min, max)`, plus `src/utils/clamp.test.ts` (Vitest) covering the normal case, both bounds and `min > max` (throw a `RangeError`).
- `src/index.ts` exports `KitHello`, `clamp`, and `KIT_VERSION = '0.0.0'`.
- `tsconfig.json`: strict, `moduleResolution: "bundler"`, `jsx: "preserve"`, includes `src`.
- ESLint flat config. Use `@nuxt/eslint-config` (`createConfigForNuxt`) so the style matches the apps, with stylistic rules enabled.

### 3.4 `apps/public` — Nuxt 4, SSR (guest-facing)

- Package name `@taklifnoma/public`, dev port **3000**.
- Scaffold with the official Nuxt starter (minimal template) **non-interactively**. Pass flags for the package manager and no git init; check `--help`. If the CLI insists on prompts, hand-write the minimal starter files instead, matching the current official Nuxt 4 minimal template (`nuxt.config.ts`, `app/app.vue`, `tsconfig.json` with Nuxt 4 project references, scripts `dev/build/generate/preview/postinstall: nuxt prepare`).
- `nuxt.config.ts`:
  - `compatibilityDate` set to today;
  - `build.transpile: ['@taklifnoma/kit']`;
  - modules: `@nuxt/eslint` (with stylistic enabled).
- Pages:
  - `app/pages/index.vue`: a plain landing placeholder ("Taklifnoma"). Use plain HTML and CSS, no UI library.
  - `app/pages/[slug].vue`:
    - reads `route.params.slug`;
    - calls `useSeoMeta({ title, ogTitle, ogDescription })` with placeholder values that include the slug;
    - renders `<KitHello :name="slug" />` imported from `@taklifnoma/kit`.
- Scripts: `lint` (eslint), `typecheck` (`nuxi typecheck`, with `vue-tsc` and `typescript` devDependencies), and `build` (`nuxt build`, i.e. SSR output in `.output/`).

### 3.5 `apps/studio` — Nuxt 4, SPA with Nuxt UI 4

- Package name `@taklifnoma/studio`, dev port **3001**.
- Scaffold the same way as `public`.
- `nuxt.config.ts`:
  - `ssr: false`, `compatibilityDate` set to today;
  - `build.transpile: ['@taklifnoma/kit']`;
  - modules: `@nuxt/ui` and `@nuxt/eslint`;
  - `css: ['~/assets/css/main.css']`.
- `app/assets/css/main.css`: `@import "tailwindcss";` and `@import "@nuxt/ui";`. Follow the current Nuxt UI 4 installation docs exactly.
- `app/app.vue` wraps the app in `<UApp>`.
- `app/pages/index.vue`:
  - a simple placeholder using Nuxt UI components (e.g. a `UCard` with a `UButton`);
  - a ~390px-wide "phone frame" `div` that renders `<KitHello name="studio" />`, to prove the kit renders inside the studio unaffected by Tailwind's base styles.
  - If Tailwind's preflight visibly breaks the kit component, note it in the report — do not hack around it yet.
- Scripts: `lint`, `typecheck`, and **`build` → `nuxt generate`** (static SPA output in `.output/public`).

### 3.6 `apps/api` — .NET 10 solution

Layout:

```
apps/api/
├─ global.json                 # { "sdk": { "version": "10.0.401", "rollForward": "latestFeature" } }
├─ Directory.Build.props       # net10.0, Nullable enable, ImplicitUsings enable, LangVersion latest, TreatWarningsAsErrors true
├─ Directory.Packages.props    # Central Package Management (ManagePackageVersionsCentrally = true)
├─ Taklifnoma.slnx             # or .sln if the SDK creates that — use whichever exists in all commands
├─ src/
│  ├─ Taklifnoma.Api/            # dotnet new webapi with controllers
│  ├─ Taklifnoma.Application/    # classlib
│  ├─ Taklifnoma.Domain/         # classlib
│  └─ Taklifnoma.Infrastructure/ # classlib
└─ tests/
   └─ Taklifnoma.Api.Tests/      # xUnit + Microsoft.AspNetCore.Mvc.Testing
```

- **Project references:**
  - Api → Application, Infrastructure
  - Infrastructure → Application, Domain
  - Application → Domain
  - Tests → Api
- **Clean the templates:**
  - Remove the WeatherForecast sample and the template `Class1.cs` files; keep empty folders out.
  - Package versions live only in `Directory.Packages.props`.
- **Api:**
  - `builder.Services.AddControllers()`, `AddHealthChecks()`.
  - `app.MapHealthChecks("/health/live")`.
  - Keep the template's OpenAPI document mapping (`MapOpenApi()`) in Development only.
  - `launchSettings.json` http profile on **http://localhost:5300**.
  - `appsettings.json` contains only logging defaults. No connection strings yet.
  - If needed for tests, expose `public partial class Program;`.
- **Tests:** one integration test using `WebApplicationFactory<Program>`: `GET /health/live` returns 200 with body `Healthy`.
- No EF Core, DB, auth or business code yet (later tasks).

### 3.7 `deploy/` — local database only

`deploy/docker-compose.dev.yml` defines one service, `db`:

- `image: postgres:18`
- `container_name: taklifnoma-db-dev`
- environment `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` from the env file
- `ports: ["127.0.0.1:5433:5432"]`. Always bind to 127.0.0.1, never 0.0.0.0.
- volume `taklifnoma_pgdata` mounted at **`/var/lib/postgresql`**. The postgres:18 image moved its data directory; mounting at `/var/lib/postgresql/data` is wrong for 18.
- healthcheck `pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}`
- label `com.centurylinklabs.watchtower.enable: "false"`
- `restart: unless-stopped`

`deploy/.env.example` holds placeholder values (`POSTGRES_DB=taklifnoma`, `POSTGRES_USER=taklifnoma`, `POSTGRES_PASSWORD=change-me`) and a comment: `copy to deploy/.env and change the password`.

**Do not run `docker compose up`.** Validate only with `docker compose ... config`.

### 3.8 Commits and GitHub

- Make a few logical commits (Conventional Commits, English), for example:
  - `chore: initialize repository`
  - `feat(kit): add placeholder kit package`
  - `feat(public): scaffold public app`
  - `feat(studio): scaffold studio app`
  - `feat(api): scaffold .NET solution`
  - `chore(deploy): add local database compose file`
- The hooks must stay active, and none of the messages may contain attribution.
- Create and push the product repo:
  `gh repo create Oybek-M/Taklifnoma --private --source code --remote origin --description "Invitation builder for weddings and celebrations" --push`

### 3.9 Workspace repository (last step)

- In the workspace root: run `git init -b main`, then copy `tools/hooks/commit-msg` into `.git/hooks/` (not the pre-commit hook: the workspace is *supposed* to contain AGENTS.md).
- Workspace `.gitignore`: `/code/`, `.claude/settings.local.json`, `Thumbs.db`, `.DS_Store`.
- Write your report (§5) **before** this commit so that it is included.
- Commit everything else with message `docs: add planning workspace`.
- Run `gh repo create Oybek-M/Taklifnoma-workspace --private --source . --remote origin --push`.

## 4. Verification (run from the workspace root; all must pass)

```bash
pnpm -C code install
pnpm -C code lint
pnpm -C code typecheck
pnpm -C code test
pnpm -C code build
dotnet build code/apps/api/Taklifnoma.slnx -warnaserror
dotnet test code/apps/api/Taklifnoma.slnx
dotnet format code/apps/api/Taklifnoma.slnx --verify-no-changes
docker compose -f code/deploy/docker-compose.dev.yml --env-file code/deploy/.env.example config
git -C code status --porcelain                       # must print nothing
git -C code log --format='%B' | grep -Eic 'co-authored|claude|gemini|anthropic|generated (with|by)'   # must print 0
git -C code ls-files | grep -Ei '(^|/)(AGENTS|CLAUDE|GEMINI)\.md$|\.claude/|\.gemini/'                  # must print nothing
gh repo view Oybek-M/Taklifnoma --json visibility,url            # visibility PRIVATE
gh repo view Oybek-M/Taklifnoma-workspace --json visibility,url  # visibility PRIVATE
```

Also confirm in the build output that:

- `code/apps/public/.output/server` exists;
- `code/apps/studio/.output/public/index.html` exists.

## 5. Report

Write `tasks/reports/T-001.md` using the template in `tasks/README.md`. Include:

- the exact versions that ended up installed (nuxt, @nuxt/ui, vue, tailwindcss, typescript, vue-tsc, eslint, vitest, the .NET SDK used, xunit and test packages);
- how each Nuxt app was scaffolded (CLI command, or hand-written and why);
- any warnings you had to fix and how;
- whether Tailwind's preflight affected `KitHello` inside studio.

## 6. Definition of done

- [ ] All §4 commands pass.
- [ ] Hooks are installed and proven to reject attribution.
- [ ] Two private repos exist and are pushed. `code/` is not inside the workspace repo.
- [ ] No forbidden files or strings in `code/` or its history.
- [ ] The report is written and committed in the workspace repo.
