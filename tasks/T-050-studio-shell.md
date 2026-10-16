# T-050 — Studio shell: login, invitation list, create invitation

> **O'zbekcha mazmuni:**
> - Studio (`app.taklif.2007.uz`) uchun asos: login sahifasi, taklifnomalar ro'yxati va yangi taklifnoma yaratish.
> - API bilan cookie va CSRF header orqali ishlaydigan klient yoziladi.
> - Editor'ning o'zi T-051 da.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Phase:** H1, frontend track.
- **Worktree:** `code/`.
- **Depends on:** T-021 and T-022 (merged; the API contract is in `tasks/reports/T-021.md` and `T-022.md`).
- **Allowed:** `apps/studio`; small pure helpers in `packages/kit`. Short-lived dev servers for the screenshots only.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §6 (hosts) and §9.3;
   - `tasks/T-021-auth-mvp.md` and `tasks/T-022-invitations-api.md` §2, the endpoint tables;
   - `apps/studio` as it is now.
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-050-studio-shell`.

## 1. Same-origin API in development

- In production, Nginx serves the studio SPA and `/api` from **one origin**. In development, emulate that with a Nuxt dev proxy: `nitro.devProxy['/api'] = { target: 'http://127.0.0.1:5199/api', changeOrigin: false }`.
- **`changeOrigin` must stay false.** The API's CSRF check compares `Origin` with the request's scheme, host and port. With `changeOrigin: true` the Host becomes `127.0.0.1:5199`, so every write would fail with 403. Write a comment explaining this.
- **No CORS anywhere.**

## 2. API client (`apps/studio/app/composables/useApi.ts`)

- Use `$fetch.create`:
  - `credentials: 'same-origin'`;
  - send `X-Taklifnoma-Csrf: 1` on POST, PUT, PATCH and DELETE;
  - send `Accept: application/json`.
- **Errors:** map them to a typed `ApiError { status, code?, title?, issues? }`, reading the ProblemDetails body.
  - **401 anywhere** (except `/api/auth/login`) → clear the auth state and navigate to `/login?next=<current path>`.
  - Validate that `next` is a **relative** path that starts with `/` and not with `//`. Otherwise use `/`.
- Write typed wrappers for:
  - `auth.login`, `logout`, `me`, `changePassword`;
  - `invitations.list`, `create`, `get`, `updateDraft(id, rev, doc)` (sends `If-Match: "<rev>"`), `changeSlug`, `publish(id, expectedRevision)`, `unpublish` and `remove`.

## 3. Auth state (`useAuth`)

- `useState('me')`, loaded once on app start with `GET /api/auth/me`; a 401 is not an error here, it just means `null`.
- Route middleware `auth.global.ts`: every page except `/login` requires `me`.
- `/login`:
  - email + password + "Eslab qolish" (remember);
  - shows 401 as "Email yoki parol noto'g'ri";
  - 423 as "Juda ko'p urinish. N daqiqadan so'ng qayta urinib ko'ring" (from `Retry-After`);
  - 429 as "Juda tez-tez. Birozdan so'ng urinib ko'ring".
- The submit button is disabled while the request is in flight. After success, go to `next`.
- Header: the user's display name or email, a menu with "Parolni o'zgartirish" (a modal calling change-password, which shows the Identity errors) and "Chiqish".

## 4. Pages

**`/` — invitation list.**
- Nuxt UI table or cards:
  - title;
  - slug (a link to `NUXT_PUBLIC_SITE_URL/<slug>` when published);
  - a status badge (Draft / Published / Unpublished);
  - updated time, relative, in Uzbek.
- Empty state with a big "Yangi taklifnoma" button.
- Admins also see an "Hammasi" toggle (`?all=true`).

**"Yangi taklifnoma" modal:**
- title (required);
- a template choice: the four presets as cards, with color swatches from the preset theme;
- an optional custom slug, shown **only for Admin/SuperAdmin**. Validate it live with the same regex as the API, and show the API's 422 issues inline.
- **On create:**
  - build the doc from the kit's sample: `SAMPLE_NAHOR`, with the chosen preset's theme applied;
  - replace the fake names with empty placeholders the validator still accepts. If it cannot, keep the sample values and set the title;
  - POST it, then navigate to `/i/<id>`.

**`/i/[id]` — placeholder editor page for T-051:**
- loads the invitation;
- shows the title, the status and the draft revision;
- renders `InvitationRenderer` (`mode="editor"`) of the draft in a phone-width frame (390px);
- buttons: "Publish" (calls publish with the current revision and shows the public URL with a copy button), "Unpublish", "O'chirish" (confirm dialog).
- **409:** show "Boshqa oynada o'zgartirilgan. Yangilash" and reload.

**Language.** The studio UI language is `uz-Latn` only for now. Put the strings in `apps/studio/app/i18n/uz-Latn.ts`, as plain objects with no i18n library yet, and use `ʻ`/`ʼ` correctly.

**Look and feel:**
- Nuxt UI 4 defaults, with the primary color set to the oltin-islimi primary `#8C6A2B`;
- clean, mobile-friendly: on narrow screens the list is cards and there is a bottom action bar.

## 5. Tests

**Vitest + `@nuxt/test-utils` (or `@vue/test-utils`), with mocked `$fetch`:**
- the CSRF header is sent only on unsafe methods;
- 401 redirects to `/login?next=…`;
- `next` sanitizing rejects `//evil.com` and `https://evil.com`;
- `updateDraft` sends `If-Match` with quotes;
- the login error mapping (401, 423 with Retry-After, 429);
- the create modal hides the slug field for a plain `User`.

**Screenshots** (use the T-013a guard approach; fail on blank). Use a mocked API: a tiny Nitro or Node mock on 5199 that returns fixture JSON. Do **not** run `code-api`. Save to `tasks/reports/img/T-050/`:
- login at 390 and 1280;
- the list (empty and with 3 items);
- the create modal;
- `/i/<id>` at 1280.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(studio): add login, invitation list and create flow`.

## 7. Report

Write `tasks/reports/T-050.md` with:
- the screenshots;
- the API client contract;
- every interpretation of this spec.

Commit it in the workspace (`docs: add T-050 report`). Run `git pull --rebase` first, then push.
