# T-021 — Auth MVP: email + password, cookie session, seeded super-admin

> **O'zbekcha mazmuni:**
> - Studio uchun kirish tizimi: ASP.NET Identity va cookie sessiya.
> - Ro'yxatdan o'tish hozircha yopiq (faqat taklif bo'yicha). Super-admin env'dan seed qilinadi.
> - Himoya: lockout, login rate limit, CSRF header tekshiruvi, audit yozuvi.
> - Google va Telegram orqali kirish keyinroq qo'shiladi.

- **Executor:** Sonnet 5.5 (High). Security-sensitive, so Opus review is mandatory.
- **Phase:** H1, backend track.
- **Worktree:** `code-api/`.
- **Depends on:** T-020 (merged).
- **Allowed:** code in `apps/api`, and the Docker dev database and Testcontainers.
- **Not allowed:**
  - JWT;
  - storing secrets in the repo;
  - opening signup by default;
  - CORS (the studio and the API share one origin through Nginx).

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root.
2. **Read:**
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §6 (hosts), §12.1 and §16;
   - `tasks/reports/T-020.md`.
3. **Prepare the worktree:** `git -C code-api fetch origin && git -C code-api switch -c task/T-021-auth origin/main`. Then run `pnpm -C code-api install` and check that `pnpm -C code-api verify` passes. Docker must be running; start Docker Desktop if needed.

## 1. Requirements

**Identity:**
- `AddIdentityCore<AppUser>` + roles + EF stores + `SignInManager`.
- **Password policy:** minimum 10 characters, at least 1 letter and 1 digit. Other character classes are not required.
- **Lockout:** 5 failed attempts → 15 minutes, also enabled for new users.
- **User:** a unique email is required for this MVP.

**Roles:** `SuperAdmin`, `Admin`, `User`. They are created at startup if missing.

**Super-admin seed:**
- At startup, if **no user exists**, read `Seed:AdminEmail` and `Seed:AdminPassword` from configuration (env: `Seed__AdminEmail`, `Seed__AdminPassword`). Create that user with `SuperAdmin` and `EmailConfirmed = true`.
- If the values are missing, log a warning and create no one.
- **Never** log the password.
- For local development, document `dotnet user-secrets` in `apps/api/README.md`.

**Cookie authentication:**
- **Cookie name:**
  - `__Host-tk` in non-Development environments, with `Secure` always on;
  - `tk_auth` in Development, with `SameAsRequest`.
- `HttpOnly`, `SameSite=Lax`, `Path=/`, no Domain.
- Sliding expiration, 14 days.
- **No redirects:** override the login, access-denied and logout redirect events so they return 401/403 with a JSON `ProblemDetails` body.

**CSRF:**
- A middleware requires the header `X-Taklifnoma-Csrf: 1` on every `POST`, `PUT`, `PATCH` and `DELETE` to `/api/*`, except `/api/public/*`. A missing header returns 403 ProblemDetails.
- Also reject the request if an `Origin` header is present and does not match the request host.
- Document why in a code comment: a custom header cannot be sent cross-site without CORS, and CORS is disabled.

**Endpoints** (`AuthController`, `/api/auth`):

| Method | Path | Auth | Behaviour |
|---|---|---|---|
| POST | `/login` | anonymous | Body `{ email, password, remember }`. Success: 200 + `MeDto`, and sets `LastLoginAt`. Wrong credentials: 401 with **the same message** for an unknown email and a wrong password. Locked out: 423 with `Retry-After` |
| POST | `/logout` | user | 204 |
| GET | `/me` | user | `MeDto { id, email, displayName, locale, roles[] }` |
| POST | `/change-password` | user | `{ currentPassword, newPassword }` → 204, or 400 ProblemDetails with Identity errors |
| POST | `/signup` | anonymous | Returns **404** unless `Auth:AllowSignup=true` (default false). When enabled: creates a `User` role account and logs in |

**Rate limiting** (built-in `RateLimiter`):
- `/api/auth/login`: 5 per minute per IP, fixed window → 429 with `Retry-After`;
- `/api/auth/signup`: 3 per hour per IP.

**Forwarded headers:** use `UseForwardedHeaders` with `XForwardedFor | XForwardedProto` and trust only `127.0.0.1` and `::1`. The client IP comes from `HttpContext.Connection.RemoteIpAddress` **after** that middleware.

**Audit:** write an `AuditEvent` for:
- `auth.login.success` and `auth.login.failure` (the attempted email goes into `Data` as a SHA-256 hash, never in plain text);
- `auth.logout`;
- `auth.password.change`;
- `auth.signup`.

Each event records the IP and the User-Agent (truncated).

**Authorization policies:** `RequireSuperAdmin` and `RequireAdmin` (Admin or SuperAdmin), ready for later endpoints.

**OpenAPI:** the endpoints appear in `/openapi/v1.json` in Development.

## 2. Tests (WebApplicationFactory + Testcontainers, `Category=Db`)

- The seed creates the admin exactly once. A second startup creates no duplicate.
- **Login:**
  - correct credentials → 200 and a cookie with the expected attributes;
  - wrong password → 401;
  - unknown email → 401 with the same body.
- After 5 wrong attempts → 423.
- The rate limit: the 6th request within a minute → 429. Use a separate factory with its own IP, or a configurable limit.
- `/me` without a cookie → 401 JSON, not a redirect.
- `POST /logout` without the CSRF header → 403. With the header → 204.
- A request with `Origin: https://evil.example` → 403.
- `/signup` → 404 by default.
- A change-password round trip.
- Login success and failure each write an `AuditEvent`.

## 3. Process

1. Use small commits with no attribution.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 from `code-api/` with the message `feat(api): add cookie auth with seeded super-admin`.
4. Afterwards, detach `code-api/` at `origin/main`.

## 4. Report

Write `tasks/reports/T-021.md`. Include:
- the cookie attributes in Development and in Production;
- how the seed is configured;
- the test list;
- every interpretation of this spec.

Commit the report in the workspace (`docs: add T-021 report`). Run `git pull --rebase` first, then push.
