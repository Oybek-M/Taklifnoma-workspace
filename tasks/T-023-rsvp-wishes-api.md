# T-023 — RSVP and wishes API, with moderation

> **O'zbekcha mazmuni:**
> - Mehmonlar uchun ochiq endpointlar: RSVP yuborish va tilak qoldirish.
> - Egasi uchun: RSVP ro'yxati, CSV eksport va tilaklarni moderatsiya qilish (tasdiqlash yoki yashirish).
> - Spamdan himoya: honeypot, rate limit va IP xesh.

- **Executor:** Sonnet 5.5 (High). Opus review is mandatory.
- **Phase:** H1, backend track.
- **Worktree:** `code-api/`.
- **Depends on:** T-022 (merged).

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root.
2. **Read:**
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` (the RSVP and wishes sections);
   - `tasks/reports/T-020.md` … `T-022.md`;
   - the kit's `rsvp` and `wishes` section schema in `code-api/packages/kit/src/schema/` (field names, `maxParty`, `deadline`, `askPhone`, `moderation`).
3. **Prepare the worktree:** `git -C code-api fetch origin && git -C code-api switch -c task/T-023-rsvp-wishes origin/main`. Then run `pnpm -C code-api install` and `verify`.

## 1. Shared rules

**The document drives behaviour.** Read the **published** version's doc, after the audience filter for `?g=`, never the draft:
- no `rsvp` section → RSVP endpoints return 404;
- no `wishes` section → wishes endpoints return 404.

**IP hash:**
- `IpHash = hex(HMAC-SHA256(key = Security:IpHashKey, ip + ":" + invitationId))`.
- The key comes from configuration. In Development, a fixed dev value in `appsettings.Development.json` is fine. In Production, a missing key → startup fails.
- **Never store raw IPs** in `rsvps` or `wishes`.

**Honeypot:**
- The request body has an optional `website` field.
- If it is non-empty, return 202 with the normal response shape, but store nothing.

**Rate limits** (per IP, partitioned by slug as well):
- RSVP: 5 per 10 minutes;
- wishes: 3 per 10 minutes.
- Over the limit → 429 + `Retry-After`.

**CSRF:** `/api/public/*` is exempt from the CSRF header, as in T-021. The public origin is a different host, so require `Content-Type: application/json` (otherwise 415). This blocks simple-form CSRF.

## 2. Public endpoints (anonymous)

| Method | Path | Behaviour |
|---|---|---|
| POST | `/api/public/invitations/{slug}/rsvp?g=` | Body `{ name, attending: yes\|no\|maybe, partySize, parts?: string[], phone?, note?, website? }`. See the rules below. Returns **201** `{ id, editToken }` |
| PUT | `/api/public/rsvp/{id}` | Header `X-Rsvp-Token: <editToken>`. The same validation as POST; updates the answer. A wrong token → 404. Not allowed after the deadline (410) |
| POST | `/api/public/invitations/{slug}/wishes?g=` | Body `{ name, message, isPrivate?, website? }`. `name` is trimmed, 1–100; `message` is trimmed, 1–1000. Store `Status = Pending` when the section's moderation is on, otherwise `Approved`. Returns 201 `{ id, status }` |
| GET | `/api/public/invitations/{slug}/wishes?cursor=&limit=` | Only `Approved` and non-private wishes, newest first. `limit` is at most 50 (default 20); paging uses a keyset cursor (`createdAt`, `id`). Item: `{ id, name, message, createdAt }`. Send `Cache-Control: public, max-age=30` |

**Validation rules for the RSVP body:**
- `name` is trimmed, 1–100 characters.
- `partySize` is from 1 to `audience.maxParty ?? section.maxParty ?? 10`. Above that → 422 `RSVP_PARTY_TOO_LARGE`.
- `parts` must be visible part ids for this audience.
- `phone` is accepted only if the section asks for it; otherwise it is ignored.
- `note` is at most 1000 characters.
- After `deadline` (end of that day, Tashkent time) → **410** `RSVP_CLOSED`.

**Edit token:**
- 32 random bytes, sent to the client as base64url; only its SHA-256 is stored, in a new column `edit_token_hash` (add a migration).
- The client keeps the token in `localStorage`. This happens in the frontend (T-014).

**Error bodies** are `ProblemDetails` with `code` and `issues`. The codes are listed in the report.

## 3. Owner endpoints (cookie + CSRF; owner or Admin, otherwise 404)

| Method | Path | Behaviour |
|---|---|---|
| GET | `/api/invitations/{id}/rsvps?attending=&q=` | List: `{ items, totals: { yes, no, maybe, guests } }`. `guests` = the sum of `partySize` where `attending = yes` |
| GET | `/api/invitations/{id}/rsvps.csv` | CSV, UTF-8 **with BOM** (for Excel), separated by `;`. Columns: name, attending, partySize, parts, phone, note, createdAt (Tashkent time). Formula injection: prefix cells that start with `= + - @` with `'` |
| DELETE | `/api/invitations/{id}/rsvps/{rsvpId}` | hard delete + audit |
| GET | `/api/invitations/{id}/wishes?status=` | every wish, private ones included |
| PATCH | `/api/invitations/{id}/wishes/{wishId}` | `{ status: Approved\|Hidden }` + audit |
| DELETE | `/api/invitations/{id}/wishes/{wishId}` | soft delete + audit |

## 4. Tests (`Category=Db`)

**RSVP:**
- happy path → 201 and stored with `IpHash` (no raw IP anywhere in the row);
- `partySize` above the limit → 422;
- `maxParty` from the group overrides the section's;
- after the deadline → 410 (inject `TimeProvider`; do not sleep);
- edit with the right token works; a wrong token → 404;
- the honeypot → 202 and nothing stored;
- the rate limit → 429;
- `text/plain` → 415;
- no `rsvp` section → 404;
- not published → 404.

**Wishes:**
- moderation on → Pending and not in the public list; approve → visible;
- private → never public;
- paging returns no duplicates across pages;
- hide → removed from the public list.

**Owner:**
- totals;
- CSV has the BOM and `;`;
- formula injection is escaped;
- IDOR: another user → 404.

## 5. Process

1. Use small commits with no attribution.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(api): add rsvp and wishes endpoints with moderation`.

## 6. Report

Write `tasks/reports/T-023.md`. Include:
- the endpoints;
- the error codes;
- the rate limits;
- every interpretation of this spec.

Commit it in the workspace (`docs: add T-023 report`). Run `git pull --rebase` first, then push.
