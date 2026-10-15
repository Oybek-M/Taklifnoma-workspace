# T-012 — Theme tokens, 4 presets, font registry, ornaments

> **O'zbekcha mazmuni:**
> - Tema → CSS o'zgaruvchilari.
> - 4 ta preset: "Oltin islimi", "Rishton zangori", "Anor", "Zamonaviy minimal".
> - Shrift registri: Fontsource orqali o'zimizda host qilinadi; har bir shriftda o'zbek harflari bor-yo'qligi test bilan tekshiriladi.
> - 2 ta original SVG ornament.
> - Ma'lum id'lar ro'yxati JSON fayl sifatida eksport qilinadi (.NET uchun).
> - UI yo'q.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Phase:** H1, frontend track.
- **Worktree:** `code/`.
- **Depends on:** T-011 (merged).
- **Allowed:**
  - code in `packages/kit`;
  - runtime dependencies: the `@fontsource/*` packages listed below (OFL-1.1);
  - dev dependency: `fontkit` (MIT).
- **Not allowed:** apps, API, Vue components, starting servers.

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma`.
2. **Read:**
   - `AGENTS.md` (§2, §5, §6.7);
   - this file;
   - `code/packages/kit/src/schema/theme.ts`, for the `Theme` type, which you must reuse;
   - `src/document/validate.ts` (`ValidateContext`).
3. **Prepare.**
   - `git -C code switch main && git -C code pull --ff-only`.
   - Check that `pnpm -C code verify` passes.
   - Create the branch: `git -C code switch -c task/T-012-theme-fonts`.

**Windows:** run POSIX commands through `"C:\Program Files\Git\bin\bash.exe" -lc "..."` and quote paths.

## 1. Files (under `code/packages/kit/`)

```
src/theme/tokens.ts      themeToCssVars(theme) → Record<string, string>; cssVarsToStyle(vars) → string
src/theme/contrast.ts    contrastRatio(hexA, hexB) (WCAG 2.x relative luminance; no dependency)
src/theme/presets.ts     PRESETS, getPreset(id), createThemeFromPreset(id)
src/theme/fonts.ts       FONT_REGISTRY, fontFaceCss(fontIds, { baseUrl })
src/theme/ornaments.ts   ORNAMENTS: Record<id, { label: LocalizedText; svg: string }>
src/theme/known.ts       KNOWN_FONTS, KNOWN_PRESETS, KNOWN_ORNAMENTS (ReadonlySet<string>), getValidateContext()
scripts/copy-fonts.ts    copies the registry's woff2 files into a target dir (used by the apps in T-013/T-030)
scripts/export-registry.ts  writes schema/registry.v1.json
schema/registry.v1.json  { fonts: [...ids], presets: [...ids], ornaments: [...ids] } — generated and COMMITTED
```

Export everything from `src/index.ts`. Add these scripts to `package.json`:
- `fonts:copy`: `tsx scripts/copy-fonts.ts`
- `registry:export`: `tsx scripts/export-registry.ts`

## 2. Tokens (`tokens.ts`)

`themeToCssVars(theme)` returns exactly these keys:

- **Colors:** `--tk-color-bg`, `--tk-color-surface`, `--tk-color-text`, `--tk-color-muted`, `--tk-color-primary`, `--tk-color-on-primary`.
- **Fonts:** `--tk-font-display`, `--tk-font-body`, `--tk-font-script`.
  - The value is a CSS family list: `'<Family>', <fallback>`. The fallback is `serif` or `sans-serif`, taken from the registry.
  - If no script font is set, `--tk-font-script` falls back to `--tk-font-display`.
- **Type scale:** `--tk-text-base`, the base size in `rem`: `sm` 0.9375, `md` 1, `lg` 1.0625. `--tk-text-ratio` is 1.2 for all three. `--tk-text-1` … `--tk-text-5` are the step sizes, computed as plain `rem` numbers with 3 decimals.
- **Spacing:** `--tk-space`, the base gap in `rem`: `sm` 0.75, `md` 1, `lg` 1.375.
- **Radius:** `--tk-radius`: `none` 0, `sm` 6px, `md` 12px, `lg` 20px.
- **Motion:**
  - `--tk-motion-duration`: `off` 0ms, `gentle` 600ms, `lively` 400ms;
  - `--tk-motion-distance`: `off` 0px, `gentle` 12px, `lively` 24px.

`cssVarsToStyle(vars)` returns `"--a: b; --c: d"` with the keys sorted.

## 3. Presets (`presets.ts`)

Each preset is `{ id, label: LocalizedText (uz-Latn, uz-Cyrl, ru, en), theme: Theme }`, where `theme.preset === id`.

| id | Label (uz-Latn) | bg | surface | text | muted | primary | onPrimary | fonts (display / body / script) | scale (type/space/radius) | motion | ornament |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `oltin-islimi` | Oltin islimi | #FBF7F0 | #FFFFFF | #2B2118 | #6E5E4C | #8C6A2B | #FFFFFF | cormorant-garamond / montserrat / – | md/md/sm | gentle | `islimi-1` |
| `rishton-zangori` | Rishton zangori | #F6F9FC | #FFFFFF | #14263A | #4F6275 | #1F5F8B | #FFFFFF | lora / noto-sans / – | md/md/md | gentle | `girih-1` |
| `anor` | Anor | #FFF8F0 | #FFFFFF | #2E1A1A | #6B4F4F | #8E1B2C | #FFFFFF | eb-garamond / inter / – | md/lg/md | gentle | `islimi-1` |
| `zamonaviy` | Zamonaviy minimal | #FFFFFF | #F5F5F2 | #1F2420 | #5C665D | #4F5E44 | #FFFFFF | noto-serif / inter / – | md/lg/none | off | – |

**Contrast test (must pass):**
- `text` on `bg` ≥ 7;
- `text` on `surface` ≥ 7;
- `muted` on `bg` ≥ 4.5;
- `onPrimary` on `primary` ≥ 4.5.

If a value fails, adjust that color **minimally** (keep the hue) and record the change in the report.

Every preset theme must pass `validateDocument` when placed into the golden full document, with `getValidateContext()`. Test this.

## 4. Fonts (`fonts.ts`, `copy-fonts.ts`)

**Registry:** 7 families. All are OFL; use the static `@fontsource/<pkg>` packages, not the variable ones.

| id | Family | Package | Weights | Fallback |
|---|---|---|---|---|
| `cormorant-garamond` | Cormorant Garamond | `@fontsource/cormorant-garamond` | 500, 600 | serif |
| `eb-garamond` | EB Garamond | `@fontsource/eb-garamond` | 400, 600 | serif |
| `lora` | Lora | `@fontsource/lora` | 400, 600 | serif |
| `noto-serif` | Noto Serif | `@fontsource/noto-serif` | 400, 600 | serif |
| `montserrat` | Montserrat | `@fontsource/montserrat` | 400, 500 | sans-serif |
| `noto-sans` | Noto Sans | `@fontsource/noto-sans` | 400, 500 | sans-serif |
| `inter` | Inter | `@fontsource/inter` | 400, 500 | sans-serif |

**Entry fields:** `{ id, family, pkg, weights, fallback, roles: ('display'|'body'|'script')[], coverage: { uzLatnOkina: boolean; uzCyrl: boolean; ru: boolean } }`.

- Subsets used: `latin`, `latin-ext`, `cyrillic`, `cyrillic-ext`.

**`copy-fonts.ts <targetDir>`:**
- copies `files/<pkg-name>-<subset>-<weight>-normal.woff2` from each package (check the real file names in `node_modules`) to `<targetDir>/<id>/<weight>-<subset>.woff2`;
- it is idempotent;
- it prints a one-line summary.

**`fontFaceCss(fontIds, { baseUrl })`:**
- returns `@font-face` rules, one per id × weight × subset;
- uses `font-display: swap` and the official `unicode-range` for each subset (copy the ranges from the Fontsource CSS files);
- URLs are `${baseUrl}/${id}/${weight}-${subset}.woff2`;
- unknown ids are ignored.

**Coverage test (the important one):**
- With `fontkit`, open each copied woff2 file (copy into a temp dir inside the test).
- Union the cmaps of a family's subsets and check:
  - `uzLatnOkina` = U+02BB **and** U+02BC are present;
  - `uzCyrl` = Ў ў Қ қ Ғ ғ Ҳ ҳ are present;
  - `ru` = А–я and Ёё are present.
- The test asserts that the registry's `coverage` flags **equal** the measured values.
- If a family lacks `uzCyrl` or `uzLatnOkina`, set the flag to `false` and note it in the report. Do not remove the family.

## 5. Ornaments (`ornaments.ts`)

Two **original** SVGs. Draw them yourself; never copy them from the internet.

- **`islimi-1`:** a symmetrical floral scroll (islimi-style) divider.
  - `viewBox="0 0 240 32"`, using `fill="currentColor"` only;
  - at most ~6 KB;
  - no `<script>`, `<style>`, `<image>`, `<foreignObject>` or event attributes.
- **`girih-1`:** a geometric star-and-polygon (girih-style) divider, with the same rules.

Write a test that checks the safety rules with a regex, and that both start with `<svg` and contain `viewBox`.

## 6. Known ids and registry export

- `known.ts` builds the three sets from `FONT_REGISTRY`, `PRESETS` and `ORNAMENTS`.
- `getValidateContext()` returns them as a `ValidateContext`.
- `export-registry.ts` writes `schema/registry.v1.json` with sorted ids and a trailing newline.
- Add a **drift test** like the schema one: regenerate in memory and compare to the committed file. On failure the message is `run: pnpm --filter @taklifnoma/kit registry:export`.

## 7. Process

1. Use small commits with no attribution, for example `feat(kit): add theme tokens and presets`, `feat(kit): add font registry`, `feat(kit): add ornaments`.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(kit): add theme tokens, presets, fonts and ornaments`.

## 8. Report

Write `tasks/reports/T-012.md` using the template. Include:
- measured coverage per font;
- any preset colors you adjusted;
- the size of the woff2 set per family;
- every interpretation of this spec.

Commit the report in the workspace repo (`docs: add T-012 report`) and push.
