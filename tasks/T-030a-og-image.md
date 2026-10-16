# T-030a — Per-invitation OG image (replace the static sample images)

> **O'zbekcha mazmuni:**
> - T-030 dagi statik OG rasmlarga namunadagi soxta ismlar ("Jasur va Dilnoza", "Mumtoz toʻyxonasi") yozilib qolgan. Natijada shu presetdagi **har bir** taklifnoma Telegram'da shu soxta ismlar bilan ko'rinadi.
> - Har bir taklifnoma uchun OG rasm uning o'z hujjatidan server tomonda chizilishi kerak.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Phase:** H1, frontend track.
- **Worktree:** `code/`.
- **Depends on:** T-030 (merged, `3546fd2`).

## 0. Start here

1. Read `AGENTS.md`, this file and `tasks/reports/T-030.md`, especially the "OG Image Result" section.
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-030a-og-image`.

## 1. Dynamic route

**Route:** `apps/public/server/routes/og/[slug].jpg.get.ts`, called as `GET /og/<slug>.jpg?v=<versionId>&g=<token>`.

1. **Fetch the snapshot** server-side, the same way the page does: honour `g`, and **ignore `to`**.
2. **Render with `@napi-rs/canvas`** (MIT, already used by `scripts/generate-og-images.mjs`), at 1200×630, using the invitation's own data:
   - the theme colors: `bg`, `surface`, `text`, `muted`, `primary`;
   - the event-type label from the hero, if present (e.g. "NAHORGI OSH");
   - **the couple or host names** from the doc;
   - the ornament SVG of the theme. Render it with the primary color; if canvas cannot draw SVG, draw a simple primary-colored line divider instead;
   - the formatted date of the first visible part (T-011 utilities, `doc.defaultLocale`);
   - the venue name of the first visible part.
3. **Never** draw the guest name (`to`) or the group name.
4. **Fonts.** The canvas needs TTF/OTF, or woff2 if `GlobalFonts.register` accepts it in the installed version; test both.
   - Preferred: register the theme's display and body fonts from the copied font files.
   - If woff2 is not accepted, add `@fontsource` TTF sources or convert once at build time with a dev script that writes TTF to `apps/public/server/assets/og-fonts/`. OFL allows this; keep the licence file next to them.
   - **Glyph test:** a unit test renders the strings "Toʻy", "Gʻayrat", "Ўғил" and "Ёшлар" and asserts that no `.notdef` tofu appears. Compare the glyph advance against a known-missing code point, or measure the text width against the fallback font. Document the method.
5. **Output:** JPEG, quality ~82, at most 200 KB (assert it in a test).
   - Headers: `Cache-Control: public, max-age=86400` plus `immutable` when `v` is present, and `X-Content-Type-Options: nosniff`.
   - On a 404 from the API → return the generic image (§2) with a 404 status. Never return the sample-data images.
6. **Memory cache.** Keep an in-memory LRU of 50 entries, keyed by `slug + v + g`, so repeated crawler hits do not re-render.

## 2. Static images

- **Delete** `apps/public/public/og/<preset>.jpg`, which contain the sample names.
- Regenerate **one generic** image, `apps/public/public/og/default.jpg`: the brand text "Taklifnoma" and an ornament, with no names. Use it only for `/` and the error pages.
- Update `scripts/generate-og-images.mjs` to produce only that one image, or remove the script if the dynamic route can render the generic one.

## 3. Page meta

`og:image` = `${siteUrl}/og/${slug}.jpg?v=${versionId}`, plus `&g=` if a group token is present. Add `og:image:width=1200`, `og:image:height=630` and `og:image:type=image/jpeg`.

## 4. Tests and screenshots

**Tests:**
- route tests with the mocked API: 200 `image/jpeg` under 200 KB;
- 404 → the generic image;
- the `to` parameter does not change the bytes (render twice and compare hashes);
- the glyph test from §1.

**Screenshots.** Save to `tasks/reports/img/T-030a/`:
- the OG JPEG for the sample doc in each of the 4 presets;
- one doc with Uzbek Cyrillic names.

## 5. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(public): render per-invitation og images`.

## 6. Report

Write `tasks/reports/T-030a.md` with:
- the font approach;
- the glyph-test method;
- the image sizes;
- the screenshots.

Commit it in the workspace (`docs: add T-030a report`). Run `git pull --rebase` first, then push.
