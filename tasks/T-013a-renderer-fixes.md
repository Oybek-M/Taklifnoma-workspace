# T-013a — Renderer review fixes (blank page bug, screenshot guard, polish)

> **O'zbekcha mazmuni:** T-013 review'ida topilgan xatolarni tuzatish.
> - **Asosiy xato:** JS yuklangach butun taklifnoma ko'rinmay qoladi (`.tk-root` `opacity: 0` bo'lib qoladi). Shu sababli T-013 skrinshotlarining hammasi oq chiqqan.
> - Skrinshot skripti bo'sh sahifani aniqlay olishi kerak.
> - Namuna matndagi xatolar, emoji ikonkalar va konvert qopqog'ini tuzatish.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Phase:** H1, frontend track.
- **Worktree:** `code/`.
- **Depends on:** T-013 (merged, `63a8990`).
- **Allowed:** `packages/kit`, `apps/public` (the preview page only), `scripts/screenshot.mjs`. Running the dev server is allowed only for the screenshots; stop it afterwards.

## 0. Start here

1. Read `AGENTS.md`, this file and `tasks/reports/T-013.md`.
2. Run `git -C code switch main && git -C code pull --ff-only`. Check that `verify` passes. Then `git -C code switch -c task/T-013a-renderer-fixes`.

## 1. BLOCKER — the whole invitation is invisible after hydration

**What happens.** `packages/kit/src/render/SectionShell.vue` (around line 288) has, inside `<style scoped>`:

```css
:global(.tk-root.tk-js) .tk-anim-fade:not(.tk-in) { opacity: 0; }
```

In Vue SFC scoped CSS, `:global(X) Y` compiles to just `X`. The rest of the selector is dropped. The compiled CSS in the browser is literally `.tk-root.tk-js { opacity: 0; }`, three times (fade, fade-up, zoom). So as soon as the renderer mounts, the root of the invitation becomes fully transparent. The Opus review confirmed this in the browser through `document.styleSheets`.

**Fix.**
- Move the three "hidden before reveal" rules, and the reduced-motion override, into a **non-scoped** `<style>` block in the same SFC, written as plain global selectors:

  ```css
  .tk-root.tk-js .tk-anim-fade:not(.tk-in) { … }
  ```

  Alternatively, write each one as a single `:global(.tk-root.tk-js .tk-anim-fade:not(.tk-in))`.
- Search the whole repo for any other `:global(...) <something>` pattern in scoped styles and fix those the same way: `grep -rn ":global(" packages apps`.

**Regression test (Vitest).** Compile `SectionShell.vue` with `@vue/compiler-sfc` (`compileStyle` with `scoped: true` for each style block) and assert:
- no output rule has the selector exactly `.tk-root.tk-js`;
- the hidden rule's selector contains `.tk-anim-fade:not(.tk-in)`.

## 2. Screenshot script must fail on a blank page

Gemini's T-013 run reported 9 good screenshots, but all were blank. Make `scripts/screenshot.mjs` verify each page **before** saving it, and throw an error (non-zero exit) if any check fails:

1. `getComputedStyle(document.querySelector('.tk-root')).opacity === '1'`.
2. **Cover shot:** the cover button is visible and `document.elementFromPoint(centerX, centerY)` is inside the cover card.
3. **Full shot, after opening:**
   - scroll through the page in steps so every IntersectionObserver fires;
   - wait for the transitions to finish;
   - then assert that every `.tk-section` has a computed opacity of `1` and a height greater than 0.
4. After saving each PNG, sample it with the page itself rather than a new dependency:
   - load the file as a data URL in a page, draw it to a canvas, and count distinct colors in a 32×32 grid;
   - fewer than 3 distinct colors means the image is blank → throw.

Print one line per screenshot: `ok <file> <width>x<height> colors=<n>`.

## 3. Sample data and text quality

1. **Duplicated landmark label.** The venue shows "Mo'ljal: Mo'ljal: Grand Mir…". The label comes from `ui.landmark`, so remove the "Mo'ljal:" prefix from the sample value in `packages/kit/src/samples/nahor.ts`.
2. **Proper Uzbek apostrophes.**
   - In `SAMPLE_NAHOR`, every sample and `ui-strings.ts` (uz-Latn), use `ʻ` (U+02BB) after o/g ("toʻy", "boʻyicha", "bagʻishlaydi") and `ʼ` (U+02BC) for the tutuq belgisi ("maʼlumot").
   - Use the T-011 normalizer if one exists; otherwise fix the strings by hand.
   - Add a test that uz-Latn UI strings contain no ASCII `'` or `‘` `’`.
3. **Sample text.** The invitation text reads "…quvonchimizga quvonch bagʻishlaydi". Rewrite it to: "Tashrifingiz bizga katta quvonch bagʻishlaydi."

## 4. Replace emoji icons with inline SVG

The venue, contacts and share sections use emoji (📞 🗓 ✈ 💬 📋 📱). They render differently on each OS, and ✈ is not the Telegram logo.

- Create `packages/kit/src/render/icons.ts` with small **original** inline SVG icons: `phone`, `calendar`, `map-pin`, `telegram`, `whatsapp`, `link`, `copy`, `qr`.
  - `viewBox="0 0 24 24"`, `fill` or `stroke` set to `currentColor`, each icon at most ~600 bytes.
  - Simple geometric shapes. For Telegram and WhatsApp, a recognisable but simplified glyph (paper plane in a circle; speech bubble with a handset). Do not copy brand SVG files.
- Render the icons with a tiny `<TkIcon name="…" />` component. It must not use `v-html` on user data. `v-html` on the static icon strings from `icons.ts` is fine; add a code comment saying so.
- Icon size is `1.1em`, `aria-hidden="true"`; the button text stays as the accessible name.
- Add a test that every icon passes the same safety regex as the ornaments.

## 5. Envelope cover polish (small)

**Today:** the envelope flap is a flat white triangle with no edge, so it reads as a rendering glitch.

**Change it to:**
- the flap and the envelope body use `--tk-color-surface`, with a 1px border in `color-mix(in srgb, var(--tk-color-primary) 35%, transparent)`;
- a soft shadow under the flap;
- a small round **seal** in `--tk-color-primary` at the flap tip, with the ornament or a monogram (the first letters of the two names) in `--tk-color-on-primary`;
- above the names, the preset's ornament (if any) at 60% width.

Keep the existing open animation and the reduced-motion behaviour.

## 6. Screenshots (Opus will look at them)

Regenerate everything into `tasks/reports/img/T-013/`, overwriting the old blank files:
- cover and full page for each of the 4 presets at 390×844;
- `oltin-islimi-desktop.png` at 1280×800.

The script from §2 must print `ok … colors=…` for each file.

## 7. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `fix(kit): make renderer visible after hydration and polish sections`.

## 8. Report

Write `tasks/reports/T-013a.md` with:
- the root cause in one paragraph;
- the files changed;
- the `ok …` lines from the screenshot script;
- any interpretation of this spec.

Commit it in the workspace (`docs: add T-013a report`). Run `git pull --rebase` first, then push.
