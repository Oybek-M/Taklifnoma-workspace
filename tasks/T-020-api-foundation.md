# T-020 — API foundation: EF Core, database schema, document validation and audience filter in .NET

> **O'zbekcha mazmuni:**
> - Backend poydevori:
>   - EF Core 10 + PostgreSQL 18;
>   - MVP jadvallari va birinchi migratsiya;
>   - taklifnoma hujjatini .NET'da tekshirish (JSON Schema + semantik qoidalar, kit bilan bir xil xato kodlari);
>   - auditoriya filtri.
> - Ikkalasi ham kit'dagi o'sha test fayllari bilan tekshiriladi.
> - Endpointlar hali yo'q (T-021/T-022).
> - Backend treki alohida worktree'da (`code-api/`) ishlaydi.

- **Executor:** Sonnet 5.5 (High), or Gemini 3.8 Flash.
- **Phase:** H1, backend track.
- **Worktree:** `code-api/`.
- **Depends on:** T-010 (merged).
- **Allowed:**
  - code in `apps/api`;
  - NuGet packages from the list in §2;
  - starting Docker Desktop and the dev database container;
  - integration per `AGENTS.md` §6.7.
- **Not allowed:** changing `packages/kit` (it is read-only input), controllers or endpoints beyond health, auth logic (T-021).

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma`.
2. **Read:**
   - `AGENTS.md` (§2, §5 Backend, §6.7);
   - this file;
   - `docs/02-REJA.md` §7 (DB tables);
   - in `code/`, read-only: `packages/kit/src/document/validate.ts`, `audience.ts` and `bindings.ts`, `test/invalid.test.ts` (note its `testCtx`), `test/audience.test.ts`, and the fixtures folders.
3. **Create the backend worktree** if it does not exist:
   ```
   git -C code fetch origin
   git -C code worktree add ../code-api -b task/T-020-api-foundation origin/main
   ```
   If `code-api/` already exists, switch it to a fresh branch from `origin/main` instead. From now on, work only in `code-api/`. Never `cd` into `code/` and never change files there.
4. **Docker.** If `docker info` fails, start Docker Desktop (`"C:\Program Files\Docker\Docker\Docker Desktop.exe"`) and wait until `docker info` works, polling for up to 3 minutes. If it never starts, write all the code, mark the DB tests as blocked in the report and stop before integrating.
5. Run `pnpm -C code-api install`. The verify script needs it in this worktree.

**Windows:** run POSIX commands through `"C:\Program Files\Git\bin\bash.exe" -lc "..."` and quote paths.

## 1. Domain and database (`Taklifnoma.Domain`, `Taklifnoma.Infrastructure`)

**Conventions:**
- Ids are `Guid`, created with `Guid.CreateVersion7()`.
- Table and column names are snake_case, via `EFCore.NamingConventions`.
- Timestamps are `DateTimeOffset` in UTC.
- `created_at` and `updated_at` are set by a `SaveChangesInterceptor`.
- Soft delete uses `deleted_at` plus a global query filter on the entities marked below.

**DbContext:** `AppDbContext : IdentityDbContext<AppUser, IdentityRole<Guid>, Guid>`.
- `AppUser` adds:
  - `DisplayName` (≤100);
  - `Locale` (`uz-Latn` by default);
  - `Status` (enum `Active` | `Banned`);
  - `CreatedAt`;
  - `LastLoginAt?`.
- Identity is **only** wired into the model here. Configuring auth is T-021.

**Entities:** `*` = soft delete.

| Entity | Columns |
|---|---|
| `Invitation`* | `Id`, `OwnerId` (→ AppUser), `Slug` (citext, unique among non-deleted rows), `SlugKind` (`Random`/`Vanity`), `Title` (≤200), `Kind` (string ≤32), `EventDate` (DateOnly?), `Status` (`Draft`/`Published`/`Unpublished`/`Blocked`), `DraftDoc` (jsonb), `DraftRevision` (int, starts at 1), `PublishedVersionId?` (→ InvitationVersion), `ExpiresAt?`, `CreatedAt`, `UpdatedAt`, `DeletedAt?` |
| `InvitationVersion` | `Id`, `InvitationId`, `Doc` (jsonb), `SchemaVersion` (int), `Kind` (`Autosave`/`Publish`), `CreatedBy` (→ AppUser), `CreatedAt`. Index on (`InvitationId`, `CreatedAt` desc) |
| `InvitationGroup`* | `Id`, `InvitationId`, `Token` (char 8, unique), `Name` (≤100), `PartIds` (text[]), `Greeting` (jsonb?), `MaxParty?` (int), `IsDefault` (bool), `Sort` (int) |
| `Rsvp` | `Id`, `InvitationId`, `GroupId?`, `Name` (≤100), `Attending` (`Yes`/`No`/`Maybe`), `PartySize` (int 1–20), `Parts` (jsonb?), `Phone?` (≤20), `Note?` (≤1000), `IpHash` (≤64), `CreatedAt`, `UpdatedAt` |
| `Wish`* | `Id`, `InvitationId`, `Name` (≤100), `Message` (≤1000), `Status` (`Pending`/`Approved`/`Hidden`), `IsPrivate` (bool), `IpHash`, `CreatedAt`, `UpdatedAt`, `DeletedAt?` |
| `MediaAsset`* | `Id`, `OwnerId`, `Kind` (`Image`/`Audio`), `Mime` (≤100), `Bytes` (long), `Sha256` (char 64), `Width?`, `Height?`, `DurationMs?`, `StoragePath` (≤400), `OriginalName?` (≤200), `CreatedAt`, `DeletedAt?` |
| `ReservedSlug` | `Slug` (citext, PK), `Reason` (≤200) |
| `SlugHistory` | `Id`, `Slug` (citext), `InvitationId`, `RetiredAt`, `ReservedUntil` |
| `AuditEvent` | `Id`, `ActorId?`, `Action` (≤100), `ResourceType` (≤50), `ResourceId?` (≤100), `Outcome` (≤20), `Ip?` (≤64), `UserAgent?` (≤300), `Data` (jsonb?), `CreatedAt`. **Append-only:** the interceptor throws if an `AuditEvent` is modified or deleted |

**Enums** are stored as strings, through a value converter.

**Migration:**
- Create the first migration, `Initial`, with `dotnet ef`. Add `dotnet-ef` as a **local tool manifest** in `apps/api/.config/dotnet-tools.json`.
- The migration enables the `citext` extension.
- Seed `ReservedSlug` rows: `admin api app www static media assets login logout signup register settings dashboard studio help support about privacy terms health status _nuxt favicon.ico robots.txt sitemap.xml`.

**Configuration:**
- The connection string is `ConnectionStrings:Default`. Set it in `appsettings.Development.json` for the dev compose DB: `Host=127.0.0.1;Port=5433;Database=taklifnoma;Username=taklifnoma;Password=change-me`. These are the same values as `deploy/.env.example`, so they are not a secret.
- **Never** put a production value in the repo.

**Health:** add `/health/ready`, which checks the DB with the EF Core health check. `/health/live` stays dependency-free.

## 2. Packages (Central Package Management)

Use the current stable versions:
- `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions`;
- `Microsoft.EntityFrameworkCore.Design` (private assets);
- `Microsoft.AspNetCore.Identity.EntityFrameworkCore`, `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore`;
- `JsonSchema.Net` (MIT);
- tests: `Testcontainers.PostgreSql` (MIT).

After adding the packages, run the NuGet license check (`verify` step 11). It must pass.

## 3. Document validation (`Taklifnoma.Application/Documents/`)

**Input files.** Put the kit's `packages/kit/schema/invitation-document.v1.schema.json` and `registry.v1.json` (the second one exists after T-012; if it does not exist yet, skip it and use the empty set) into the Application project as **embedded resources** through `<EmbeddedResource Include="../../../../packages/kit/schema/*.json" LinkBase="Schema" />`. Do not copy the files: the kit is the single source.

**`DocumentValidator.Validate(JsonNode doc, ValidateContext? ctx) → ValidationResult { Ok, Issues }`** works in the same order as the TS version:
1. Size (UTF-8 bytes > 262144 → `DOC_TOO_LARGE`).
2. JSON Schema, with JsonSchema.Net, draft 2020-12, with **format assertion turned on**. Every failure → `DOC_SCHEMA`; keep the instance path.
3. The semantic rules: port **each** rule from `validate.ts` and `bindings.ts`, with **identical codes, severities and conditions**.

**`Issue`:** `{ Code, Severity ("error"|"warning"), Path (string[]), Message }`.

**Tests** (`Taklifnoma.Api.Tests` or a new `Taklifnoma.Application.Tests`, without Docker):
- Read the kit fixtures directly from `../../../../packages/kit/test/...`, resolved from the test assembly location.
- Both golden documents → `Ok == true`, no errors.
- Every file in `test/invalid/`:
  - the result must have exactly the codes in `expect`;
  - use the **same `testCtx` sets** as `invalid.test.ts`.
- These tests are the cross-language contract. If the TS and .NET results differ, fix the .NET side. Never edit the fixtures.

## 4. Audience filter (`Taklifnoma.Application/Documents/AudienceFilter.cs`)

- `AudienceFilter.Apply(JsonNode doc, IReadOnlyCollection<string> visiblePartIds) → JsonNode` is a C# port of `audience.ts` with the same rules. It does not mutate its input.
- It throws `AudienceEmptyException` when no part stays visible.
- **Tests:** for each fixture in `packages/kit/test/fixtures/audience/`, the output equals `expected`. Use `JsonNode.DeepEquals`, so key order is ignored. Also check:
  - the input is not mutated;
  - the empty-audience case;
  - the output passes `DocumentValidator`.

## 5. DB integration tests (Testcontainers)

- One fixture starts a `postgres:18` container and applies the migrations.
- **Tests:**
  - an `Invitation` can be inserted and read back, with `DraftDoc` round-tripping as JSON;
  - slug uniqueness is case-insensitive (citext);
  - the soft-delete filter hides a deleted invitation;
  - modifying an `AuditEvent` throws;
  - `/health/ready` returns 200 through `WebApplicationFactory`, with the connection string overridden to the container.
- Mark these tests with `[Trait("Category","Db")]`. They run in `dotnet test` normally. `verify` runs them, so Docker must be up.

## 6. Process

1. Use small commits with no attribution, for example `feat(api): add domain model and initial migration`, `feat(api): add document validator`, `feat(api): add audience filter`, `test(api): add db integration tests`.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7, from `code-api/`, with the message `feat(api): add database foundation and document validation`.
4. Afterwards, detach `code-api/` at `origin/main` and keep the worktree for the next backend task.

## 7. Report

Write `tasks/reports/T-020.md` using the template. Include:
- package versions;
- the migration name;
- the test counts (unit / Db);
- every semantic rule that needed interpretation;
- whether Docker had to be started.

Commit the report in the workspace repo (`docs: add T-020 report`) and push. Run `git pull --rebase` first, because the frontend track pushes too.
