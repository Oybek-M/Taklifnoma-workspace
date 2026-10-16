# T-030b — OG image: Cyrillic tofu and wrong text blocks

> **O'zbekcha mazmuni:** T-030a dagi OG rasmda ikkita xato bor:
> 1. Kirill matni butunlay "NO GLYPH" qutichalari bo'lib chiqadi (`tasks/reports/img/T-030a/og-cyrillic.jpg`). Glif testi baribir o'tib ketgan, demak test noto'g'ri.
> 2. Rasmning ustidagi yorliq va asosiy matn bir xil: ikkalasida ham "Anvar va Laylo nikoh toʻyi". Ismlar emas, tadbir sarlavhasi chiqyapti.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Worktree:** `code/`.
- **Depends on:** T-030a (merged, `ee65d4d`).

## 0. Start here

1. Read `AGENTS.md`, this file and `tasks/reports/T-030a.md`.
2. Look at `tasks/reports/img/T-030a/og-cyrillic.jpg` and `og-oltin-islimi.jpg`.
3. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-030b-og-glyphs`.

## 1. Cyrillic tofu — root cause and fix

**Likely cause** (`apps/public/server/utils/og-renderer.ts:59`): every subset file (latin, latin-ext, cyrillic, cyrillic-ext) is registered under **the same family name**. Skia keeps one typeface per family, style and weight, so only one subset (usually latin) ends up being used. Confirm this first, and write the finding in the report.

**Fix:**
- Register each file under a **unique alias**, `"<Family> <subset>"`, for example `"Cormorant Garamond cyrillic"`.
- Build the CSS-style font list with every subset in order, then the generic fallback:

  ```ts
  ctx.font = `600 76px "Cormorant Garamond latin", "Cormorant Garamond latin-ext", "Cormorant Garamond cyrillic", "Cormorant Garamond cyrillic-ext", serif`
  ```

  Check that `@napi-rs/canvas` falls back per glyph across that list.
- **If it does not:** pick the subset per text run in code. Split the string by script with the subset unicode ranges from `FONT_UNICODE_RANGES` and draw each run with its own font, measuring as you go.
- Use weights that exist in the registry. The display fonts do not all have `bold`/700, so use each font's highest registered weight instead of `bold`.

## 2. A glyph test that actually fails on tofu

The current test only checks that the width is greater than 0, and tofu boxes have width too. Replace it with a real check:

1. Use `GlobalFonts` or fontkit (already a dev dependency of the kit) to open the woff2 file(s) the renderer will use for each string.
2. Assert that `font.hasGlyphForCodePoint(cp)` is true for **every** code point of "Toʻy", "Gʻayrat", "Ўғил" and "Ёшлар", in at least one of the subset files in the list.
3. **Pixel test.** Render "Ўғил" with the alias list, then render U+FFFF (guaranteed `.notdef`) at the same size. Assert that the pixel data of the first character's box differs from the `.notdef` box. Compare with a small tolerance, or hash the crop.
4. Run the test against **all 7 fonts**.

## 3. Correct text blocks

**Top label (small caps):** the event **type**, localized. Use the kit's existing event-kind label (for example "NAHORGI OSH", "NIKOH TOʻYI"); if there is none, use the first part's title. It must **not** repeat the main line.

**Main line:** the **names**:
- `doc.event.couple` → "A & B", using the same format as the hero section;
- `hosts` → the hosts text.

Fall back to the event title only if there are no names.

**Venue:** the venue name of the first visible part.

**Text normalization:** normalize the sample text through the kit's apostrophe utility before drawing, so that `'` after o/g becomes `ʻ`. Also fix the golden or sample fixtures, if they are what put ASCII `'` into the OG text.

## 4. Screenshots

Regenerate `tasks/reports/img/T-030a/`: the 4 presets and the Cyrillic doc. **Opus will reject the task if any box or tofu glyph is visible.**

## 5. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `fix(public): fix cyrillic glyphs and text in og images`.

## 6. Report

Write `tasks/reports/T-030b.md` with:
- the root cause;
- the fallback method;
- the new glyph test;
- the screenshots.

Commit it in the workspace (`docs: add T-030b report`). Run `git pull --rebase` first, then push.
