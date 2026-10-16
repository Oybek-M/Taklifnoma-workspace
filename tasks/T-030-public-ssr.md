# T-030 — Public guest page: SSR `/<slug>`, meta/OG, `.ics`, caching

> **O'zbekcha mazmuni:**
> - Mehmon ochadigan sahifa `taklif.2007.uz/<slug>`: server tomonda render qilinadi, API'dagi publish qilingan snapshot ishlatiladi.
> - Telegram'da chiroyli preview chiqishi uchun OG rasm va meta teglar.
> - Kalendarga qo'shish uchun `.ics` fayl.
> - Kesh, 404 va 410 sahifalari, `noindex`.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Phase:** H1, frontend track.
- **Worktree:** `code/`.
- **Depends on:** T-013a and T-014 (merged); T-022 and T-024 (API contract).
- **Allowed:** `apps/public`, small additions to `packages/kit` (pure helpers only). Short-lived dev servers for the screenshots; stop them afterwards.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §11 (guest page) and §17 (performance);
   - `tasks/reports/T-013a.md`, `T-014.md` and `T-022.md`;
   - `T-024.md`, if it exists.
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-030-public-ssr`.

## 0a. Review follow-ups from T-014 (do first, own commit `fix(kit): polish rsvp and wishes layout`)

See `tasks/reports/img/T-014/rsvp-form.png` and `wishes-list.png`.

1. **Ghost text.**
   - The screenshots show faint duplicate text: behind the name input, to the right of the party stepper, inside the phone input, and between the wish cards.
   - Find the cause. It is probably another section or state bleeding through a translucent background, or the preview page stacking several states.
   - Fix it in the renderer if it is a real rendering bug, or in `screenshot.mjs` or the preview page if it is a capture artefact.
   - Explain the cause in the report.
2. **Form alignment.**
   - Labels are centered for some fields ("Ismingiz") and left-aligned for others ("Tilagingiz"). Make every form label, the character counter and the hint text left-aligned and consistent.
   - The private checkbox is far from its label. Put the checkbox and the label inline, left-aligned, as one clickable `<label>`.
3. **Wish card header.**
   - The name wraps and the date overflows the card edge (third card). Stack the name above the date: the name on its own line (ellipsis after two lines), and the date below it in `--tk-color-muted`, as a short format ("18-okt").
   - The message text is left-aligned, not centered.
4. **Guard.** Extend the screenshot guard: no element inside a `.tk-section` may overflow its section horizontally. Check that `scrollWidth <= clientWidth` for each section.

Regenerate the T-014 screenshots.

## 1. Data flow

**Configuration.**
- `NUXT_API_INTERNAL_BASE` is the server-side API base. In Development it is `http://127.0.0.1:5199`; in production it is the internal Docker network URL.
- `NUXT_PUBLIC_SITE_URL` is the public origin (`https://taklif.2007.uz`).
- Use `runtimeConfig`, with no hardcoded hosts.

**Page `pages/[slug].vue`:**
1. Fetch from the server with `useFetch` (key = slug + `g`). Call `GET {apiInternal}/api/public/invitations/{slug}?g=`, forwarding only `If-None-Match` handling inside Nitro. Do **not** forward cookies.
2. Handle the API status:
   - **404** → render a localized "Taklifnoma topilmadi" page with HTTP 404;
   - **410** → an "Bu taklifnoma muddati tugagan" page with HTTP 410;
   - **301** → follow the redirect: do a 301 to `/<newSlug>` with the query kept;
   - **5xx or timeout (3 s)** → a 503 page "Vaqtincha mavjud emas, birozdan so'ng urinib ko'ring".
3. **Validate the snapshot** with the kit's `validateDocument` in dev only. In production, trust the API.
4. **Render `InvitationRenderer`** with:
   - `mode="public"`;
   - `guestName` from `?to=`: trimmed, max 40 characters, rendered as text only;
   - `locale` from `?lang=` if it is in `doc.locales`, else `doc.defaultLocale`;
   - `musicSrc` from `snapshot.assets[doc.music.assetId]?.url` when the source is `upload`;
   - `services = createFetchServices({ baseUrl: '' , slug, groupToken: g })`. These run in the browser, same origin, through Nginx `/api/public`.
   - `calendarUrl`, built per part with the route from §3.
5. **Fonts:** inject `fontFaceCss` for **only the fonts used by the theme** into `useHead` (style tag). Preload the woff2 of the display font's `latin` subset at its first weight.
6. Set `<html lang>` to the BCP-47 code of the locale. `uz-Latn` → `uz-Latn`.

## 2. Meta and Open Graph

**`useSeoMeta`:**
- `title`: "<names> — <event title>";
- `description`: the formatted date + venue city (T-011 utilities);
- `og:type=website`, `og:url` = the canonical URL **without** `to`/`g`;
- `og:image`;
- `twitter:card=summary_large_image`;
- `robots: noindex, nofollow`.

**Never** put the guest name or group token into any meta tag.

**OG image:**
- Use `nuxt-og-image` (MIT). Check its licence with the verify licence step.
- Build a custom Vue template with the theme colors, the names, the date and the ornament.
- Size 1200×630, JPEG, under 200 KB.
- The URL carries `?v=<versionId>`, so a re-publish busts Telegram's cache.
- **If `nuxt-og-image` cannot render the Uzbek glyphs** (ʻ ʼ, Cyrillic) with the self-hosted fonts, say so in the report and fall back to a static per-preset OG image. Do not ship broken glyphs.

## 3. `.ics` route

`server/routes/[slug]/calendar/[partId].ics.get.ts`:
- fetch the snapshot server-side (honouring `g`);
- find the part, or 404;
- return `text/calendar; charset=utf-8` with `Content-Disposition: attachment; filename="<slug>-<partId>.ics"`.

**The ICS itself** (RFC 5545):
- `VCALENDAR` with `PRODID:-//Taklifnoma//EN`, `VERSION:2.0`, `CALSCALE:GREGORIAN`, `METHOD:PUBLISH`;
- a `VTIMEZONE` for `Asia/Tashkent` (UTC+5, no DST);
- one `VEVENT`:
  - `UID:<invitationVersionId>-<partId>@taklif.2007.uz`, stable across re-publishes. Use the invitation id if the API exposes it; otherwise the slug;
  - `DTSTAMP` in UTC;
  - `DTSTART;TZID=Asia/Tashkent`, with `DTEND` = start + 2 h when there is no end;
  - `SUMMARY`, `LOCATION` (address), `DESCRIPTION` (landmark + page URL), `GEO` when coordinates exist.
- Escape `, ; \` and newlines.
- Fold lines at 75 octets, UTF-8 safe: never split a multi-byte character.
- End lines with CRLF.

Put the pure ICS builder in `packages/kit/src/calendar/ics.ts` with unit tests: escaping, folding with Cyrillic and `ʻ`, CRLF and the timezone block.

## 4. Caching and headers

**Nitro `routeRules` for `/**`:**
- `swr: 60`, keyed by path + `g` + `lang`. The `to` parameter must **not** create separate cache entries: `to` is applied on the client after hydration if the SSR HTML must stay shared. Simpler alternative: exclude `to` from the cache key and render `guestName` client-only inside `<ClientOnly>` with a fallback. Choose one and document it.
- **Security headers** on all pages:
  - `X-Content-Type-Options: nosniff`;
  - `Referrer-Policy: strict-origin-when-cross-origin`;
  - `Permissions-Policy: camera=(), microphone=(), geolocation=()`;
  - a CSP: `default-src 'self'; img-src 'self' data:; media-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline'; connect-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'`. Inline is needed for Nuxt payloads; tighten later.
- The `/__preview` page must stay dev-only. Assert that a production build returns 404 for it.

**Index page `/`:** a minimal page ("Taklifnoma — elektron taklifnomalar") with `noindex`. There is no landing page yet.

## 5. Tests

- **Vitest unit tests:** ICS (§3); `guestName` sanitizing; locale choice; the canonical URL strips `to` and `g`.
- **Server route tests:** use `@nuxt/test-utils` with a mocked API. Test 200, 404, 410, the 301 follow-through, 503 on a timeout, and that `.ics` has the right headers and a valid body.
- **Screenshots** (the T-013a guard script must still fail on a blank page):
  - Start the dev API (`code-api` is **not** touched; use the API from `main` built in a temp folder, or mock the API with a tiny Nitro mock server — choose and document).
  - Shoot `/<slug>` at 390×844 (cover + opened), the 404 page, and the OG image PNG.
  - Save to `tasks/reports/img/T-030/`.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(public): add ssr guest page with og image and calendar export`.

## 7. Report

Write `tasks/reports/T-030.md` with:
- the cache-key decision for `to`;
- the OG-image result (the glyph check);
- the CSP;
- the test counts;
- the screenshots list.

Commit it in the workspace (`docs: add T-030 report`). Run `git pull --rebase` first, then push.
