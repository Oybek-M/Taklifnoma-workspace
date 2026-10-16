# T-022 — Invitations API: create, slug, draft autosave, publish, public snapshot

> **O'zbekcha mazmuni:**
> - Taklifnomalar API'si: yaratish, ro'yxat, slug (tasodifiy yoki vanity), draftni `If-Match` bilan avtomatik saqlash, publish/unpublish va o'chirish.
> - Public endpoint: `/api/public/invitations/{slug}` publish qilingan snapshot'ni qaytaradi. `?g=` guruh filtri bilan, ETag va kesh sarlavhalari bilan.
> - IDOR'dan himoya va testlar.

- **Executor:** Sonnet 5.5 (High). Opus review is mandatory.
- **Phase:** H1, backend track.
- **Worktree:** `code-api/`.
- **Depends on:** T-021 (merged).

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root.
2. **Read:**
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §3 (flows), §11.1, §12.4 and §12.5;
   - `tasks/reports/T-020.md` and `T-021.md`;
   - `apps/api` as it is now.
3. **Prepare the worktree:** `git -C code-api fetch origin && git -C code-api switch -c task/T-022-invitations origin/main`. Then run `pnpm -C code-api install` and check that `verify` passes. Docker must be running.

## 1. Slugs (`SlugService`)

- **Random slug:**
  - 8 characters from the alphabet `23456789abcdefghjkmnpqrstuvwxyz`;
  - generated with `RandomNumberGenerator`;
  - retried until it is unique and not reserved.
- **Vanity slug:**
  - regex `^[a-z0-9](?:[a-z0-9-]{1,30}[a-z0-9])$` (3–32 characters), with no `--`;
  - lower-cased and trimmed;
  - not in `reserved_slugs`;
  - not used by another non-deleted invitation;
  - not in `slug_history` with `reserved_until > now`, unless it belongs to the same invitation.
  - **Only `Admin` or `SuperAdmin` may set a vanity slug** in this MVP. Entitlements come later.
- **Changing a slug or deleting an invitation** moves the old slug to `slug_history`, with `reserved_until = now + 90 days`.

## 2. Owner endpoints (`/api/invitations`, cookie auth, CSRF per T-021)

**Access:** the owner, or `Admin`/`SuperAdmin`. Everyone else gets **404**, not 403, so that ids do not leak.

| Method | Path | Behaviour |
|---|---|---|
| GET | `/` | the caller's invitations; with `?all=true`, every invitation for Admin+. Item: `{ id, slug, title, status, updatedAt, publishedAt? }` |
| POST | `/` | Body `{ title, slug?, doc }`. Validates `doc` with `DocumentValidator`; errors → **422** `{ issues }`. Creates the invitation with `draft_revision = 1`, `slug_kind` and status `Draft`. Returns 201 + the detail DTO |
| GET | `/{id}` | Detail DTO `{ id, slug, slugKind, title, status, draftDoc, draftRevision, publishedVersionId?, publishedAt?, updatedAt, publicUrl }`, with the header `ETag: "<draftRevision>"` |
| PUT | `/{id}/draft` | **Requires** `If-Match: "<revision>"` (missing → **428**). A mismatch → **409** with `{ draftDoc, draftRevision }` from the server. Validates: errors → 422 `{ issues }`; warnings are allowed and returned. On success: `revision + 1`, derive `title` (the event title in `defaultLocale`) and `event_date` (the Tashkent date of the first part's start), return `{ draftRevision, issues }` + `ETag`. **Autosave versions:** insert an `InvitationVersion(kind=Autosave)` when the newest autosave is older than 5 minutes; keep only the 20 newest autosaves per invitation |
| PATCH | `/{id}` | `{ slug? }` → slug change through `SlugService` |
| POST | `/{id}/publish` | Body `{ expectedRevision }`. A mismatch → 409. Validates the draft; any error → 422. Creates an **immutable** `InvitationVersion(kind=Publish, doc = draft copy, schema_version)`, sets `published_version_id` and `status = Published`, writes an audit event (`invitation.publish`). Returns `{ versionId, publicUrl }` |
| POST | `/{id}/unpublish` | `status = Unpublished`, audit |
| DELETE | `/{id}` | soft delete; the slug goes to history; audit |

**Notes:**
- `publicUrl` = `{Public:BaseUrl}/{slug}`. `Public:BaseUrl` comes from configuration; in Development it is `http://localhost:3000`.
- Use DTO records and a small hand-written or Mapperly mapping. Keep controllers thin and put the logic in `InvitationService`.
- **Registry is mandatory:** if the embedded `registry.v1.json` is missing, the app must fail at startup outside tests, instead of silently turning the id checks off. Add a test that the context loads with the 4 preset ids.
- **Concurrency:** the draft update is a single SQL `UPDATE … WHERE id = @id AND draft_revision = @expected`; zero rows affected → 409. Do not read and then write.

## 2a. Review follow-ups from T-021 (small; do them first, with their own commit `fix(api): harden auth review follow-ups`)

1. **Origin check:** `CsrfProtectionMiddleware` compares only the host. Compare scheme + host + port with the request (`Request.Scheme`, `Request.Host`). This happens after `UseForwardedHeaders`, so the scheme is correct behind Nginx. Add tests for a different port and for `http` vs `https`.
2. **Timing:** login with an unknown email returns without hashing, so response time reveals whether an account exists. On the unknown-email path, run one dummy `PasswordHasher.VerifyHashedPassword` against a static hash, so both paths cost about the same.
3. **Banned users:** a user with `Status = Banned` cannot log in. Return the same 401 as for wrong credentials and audit it with outcome `banned`. Also add a cookie `OnValidatePrincipal` check that signs out a banned user. Test both.

## 3. Public endpoint (`/api/public/invitations/{slug}`, anonymous)

- **Lookup by slug:**
  - not found, but present in `slug_history` and still in quarantine → **301** to the new slug's API path;
  - otherwise → 404.
- **Status:** only `Published` is served; anything else → 404. `expires_at < now` → **410**.
- **Group filter:**
  1. `?g=<token>` matches an `InvitationGroup` of this invitation → that group's `part_ids`.
  2. Otherwise, the `is_default` group if one exists.
  3. Otherwise, all parts.
  4. Apply `AudienceFilter.Apply`. An empty audience → 404.
- **Response:**

  ```json
  {
    "slug": "...",
    "versionId": "...",
    "doc": { },
    "audience": { "greeting": { }, "maxParty": 0 }
  }
  ```

  `audience` comes from the group, if any. The group **name** is never included.
- **Caching:**
  - `ETag: "<versionId>-<groupToken or 'all'>"`; `If-None-Match` → 304.
  - `Cache-Control: public, max-age=60, stale-while-revalidate=600`.
- **Rate limit:** 120 per minute per IP → 429.

## 4. Tests (`Category=Db`)

- Create:
  - a valid document → 201;
  - an invalid one → 422 with codes;
  - a vanity slug as a `User` → 403 or 422 (choose one and document it);
  - a vanity slug as an admin → OK;
  - a reserved slug → 422.
- Random slugs match the alphabet and are unique across 200 creates.
- Draft:
  - with the correct `If-Match` → revision +1;
  - stale → 409 with the server copy;
  - missing → 428.
  - Two parallel PUTs with the same revision: exactly one succeeds.
- Autosave versions are capped at 20.
- **IDOR:** user B gets 404 on every endpoint for user A's invitation; an admin can access it.
- Publish:
  - creates a version;
  - editing the draft afterwards does **not** change the public response;
  - publishing again creates a new version.
- Public:
  - 404 before publish and 200 after;
  - `?g=` filters the parts (create two groups directly in the DB for the test; there is no API for them yet);
  - an unknown token → the default group or all parts;
  - ETag/304;
  - 410 when expired;
  - a slug change → the old slug gets 301;
  - after deletion, the slug is reserved for 90 days.
- CSRF header required (one smoke test).

## 5. Process

1. Use small commits with no attribution.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(api): add invitations api with draft, publish and public snapshot`.

## 6. Report

Write `tasks/reports/T-022.md`. Include:
- the endpoint list with status codes;
- the decisions you took where the spec allowed a choice;
- the test counts.

Commit it in the workspace (`docs: add T-022 report`). Run `git pull --rebase` first, then push.
