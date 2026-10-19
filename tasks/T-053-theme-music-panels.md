# T-053 — Theme and music panels

> **O'zbekcha mazmuni:**
> - **"Uslub" paneli:** preset tanlash, ranglarni sozlash (kontrast tekshiruvi bilan), shrift juftligi, ornament, animatsiya darajasi va o'lchamlar.
> - **"Musiqa" paneli:** audio yuklash (T-024 API), boshlanish nuqtasi va ovoz balandligini sozlash, oldindan eshitish, o'chirish.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Worktree:** `code/`.
- **Depends on:** T-051 (merged). It can run in parallel with T-052 only if you rebase carefully, because both touch the editor layout. Prefer running it after T-052.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §9.3 (theme) and §12.7 (music);
   - `tasks/reports/T-012.md`, `T-024.md`, `T-051.md` and `T-052.md`;
   - `packages/kit/src/theme/*` (presets, fonts, ornaments, `contrastRatio`, `themeToCssVars`);
   - `packages/kit/src/schema/theme.ts` (`Theme`, `Music`).
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-053-theme-music`.

## 1. "Uslub" panel (mobile tab "Uslub"; on desktop, a third inspector tab "Uslub")

1. **Presets:**
   - a grid of the 4 presets, each card showing a mini preview (color swatches plus the display font name rendered in that font);
   - clicking one applies `createThemeFromPreset(id)` **but keeps** any font or color the user changed by hand? **No.** For simplicity, applying a preset replaces the whole theme, as **one** undo step labelled "Uslub: <preset>". Document this.
2. **Colors.** Six pickers: bg, surface, text, muted, primary, onPrimary.
   - Use a native `<input type="color">` plus a hex text input. Validate `#RRGGBB`.
   - **Live contrast badges** with `contrastRatio`:
     - text/bg and text/surface: ✅ at ≥ 7, ⚠️ at 4.5–7, ❌ below 4.5;
     - muted/bg: ✅ at ≥ 4.5;
     - onPrimary/primary: ✅ at ≥ 4.5.
   - **Do not block** bad contrast; just warn. A ❌ shows the text "Matnni oʻqish qiyin boʻlishi mumkin".
   - Color drags coalesce into one undo step through a `coalesceKey`.
3. **Fonts.** Three selects (display, body, script, where script is optional "Yoʻq"), filtered by `roles` from `FONT_REGISTRY`.
   - Each option is rendered in its own font. Load it through `fontFaceCss` from the studio's copied fonts; add a `prepare:fonts` script to the studio like the public app has.
   - Show a warning icon if the font's `coverage` lacks something a `doc.locales` entry needs (e.g. `uzCyrl`).
4. **Ornament:** a select of `ORNAMENTS` plus "Yoʻq", with an inline SVG preview in `currentColor` = primary.
5. **Scale:** segmented controls for type (sm/md/lg), space and radius (none/sm/md/lg).
6. **Motion:** off / gentle / lively, plus the note "Telefonda 'kamroq harakat' yoqilgan boʻlsa, animatsiya oʻchadi".
7. **Cover style** (if the schema has it, e.g. `doc.cover.style`: envelope/curtain/simple): a segmented control with a small preview. If it does not exist in the schema, skip it and report.

The theme panel writes only `doc.theme` (and `doc.cover`, if present), always through `store.apply`.

## 2. "Musiqa" panel

**States:**
- **No music:**
  - an "Audio yuklash" button that opens a file picker (`accept="audio/mpeg,audio/mp4,audio/aac,audio/ogg,.mp3,.m4a,.aac,.ogg"`);
  - a required checkbox "Ushbu audio’ga huquqim bor (yoki ruxsat olinganman)", which is sent as `rightsConfirmed`.
- **Uploading:**
  - use `XMLHttpRequest`, or `fetch` with a stream fallback, to show **upload progress**;
  - then a "Qayta ishlanmoqda…" state while the server transcodes;
  - a cancel button (abort).
- **Errors:** map the codes from T-024 to Uzbek:
  - `MEDIA_UNSUPPORTED` → "Bu format qoʻllab-quvvatlanmaydi (mp3, m4a, aac, ogg)";
  - `MEDIA_TOO_LONG` → "6 daqiqadan uzun";
  - 413 → "10 MB dan katta";
  - `MEDIA_QUOTA` → "Joy tugadi";
  - `MEDIA_RIGHTS_REQUIRED` → "Huquq belgisini qoʻying";
  - a network error.
- **Success:** set `doc.music = { source: 'upload', assetId, startAt: 0, volume: 0.8, loop: true }` through `apply`.

**With music:**
- the file name and duration (mm:ss);
- an inline `<audio controls preload="none">` preview, using the URL from the upload response (or `GET /api/media`);
- a `startAt` slider: 0 … min(duration, 600) s, step 1, with a "Shu joydan tinglash" button that seeks there and plays;
- a `volume` slider from 0 to 1;
- a `loop` switch;
- "Musiqani olib tashlash", which clears `doc.music` and asks whether to also delete the file → `DELETE /api/media/{id}`;
- "Mening fayllarim": a list of the user's previous uploads (`GET /api/media?kind=audio`), to reuse one without uploading again.

**Renderer support.** The renderer must honour `startAt`, `volume` and `loop`. Check `useInvitationAudio` and fix it if it does not: set `currentTime = startAt` **before** `play()`, but keep `play()` synchronous inside the click handler.

## 3. Tests

- applying a preset is one undo step and replaces the theme;
- the contrast badge thresholds (table test);
- the hex input rejects `#FFF` and `red`;
- the font select hides fonts without the needed role;
- music upload with mocked XHR: progress events update the bar; each error code maps to its message; success sets `doc.music` correctly; removing it clears `doc.music` and optionally calls DELETE;
- `useInvitationAudio` applies `startAt` and `volume` before playing (unit test with a fake `HTMLAudioElement`).

**Screenshots** (mocked API, the guard on). Save to `tasks/reports/img/T-053/`:
- the theme panel with a contrast warning;
- the font select open;
- the music panel in the upload-progress state;
- the music panel with music loaded;
- mobile 390 for both panels.

## 4. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(studio): add theme and music panels`.

## 5. Report

Write `tasks/reports/T-053.md` with:
- the decisions (preset replace, cover style);
- the renderer audio fixes;
- the screenshots.

Commit it in the workspace (`docs: add T-053 report`). Run `git pull --rebase` first, then push.
