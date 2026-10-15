# T-013 — Section registry, InvitationRenderer, cover, music player and static sections

> **O'zbekcha mazmuni:**
> - Yagona renderer yoziladi. U editor canvas'ida ham, public sahifada ham ishlaydi.
> - `defineSection` registri: har bir bo'lim uchun inspector maydonlari ta'riflanadi, editor formalari shulardan avtomatik yasaladi.
> - Ishga tushirish oynasi (cover); unga bosilganda musiqa boshlanadi.
> - Musiqa pleyeri.
> - 10 ta statik bo'lim. RSVP, tilaklar va galereya hozircha "placeholder" bo'ladi (T-014).
> - Public ilovada faqat dev rejimida ishlaydigan `/__preview` sahifasi bo'ladi. 4 ta preset skrinshoti olinadi, Oybek ulardan dizaynni tanlaydi.

- **Executor:** Sonnet 5.5 (High), or Gemini 3.8 Flash.
- **Phase:** H1, frontend track.
- **Worktree:** `code/`.
- **Depends on:** T-012 (merged).
- **Allowed:**
  - code in `packages/kit` and `apps/public`;
  - runtime dependency `qrcode` (MIT) in the kit, lazy-imported;
  - dev dependencies `@vitejs/plugin-vue`, `playwright-core` (Apache-2.0);
  - a short-lived dev server for screenshots (`AGENTS.md` §2.6).
- **Not allowed:**
  - Tailwind or any UI library in the kit;
  - `v-html` with user content (static ornament SVG constants from the kit are fine);
  - API calls;
  - real personal data.

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root.
2. **Read:**
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §9.2, §10 and §11 (cover, music, maps, calendar), §15 and §17 (performance);
   - the kit sources: `schema/sections/*`, `document/*`, `bindings/resolve.ts`, `links/*`, `datetime/*`, `theme/*`.
3. **Prepare.**
   - `git -C code switch main && git -C code pull --ff-only`.
   - Check that `pnpm -C code verify` passes.
   - Create the branch: `git -C code switch -c task/T-013-renderer`.

**Windows:** run POSIX commands through Git Bash and quote paths.

## 1. Registry (`packages/kit/src/registry/`)

```ts
type FieldType =
  | 'text' | 'textarea' | 'localized-text' | 'localized-textarea'
  | 'switch' | 'select' | 'multiselect' | 'number'
  | 'part-picker' | 'part-multiselect' | 'image' | 'image-list'

interface FieldDef {
  key: string                 // a key of the section's props
  type: FieldType
  label: LocalizedText        // all 4 locales
  help?: LocalizedText
  options?: { value: string; label: LocalizedText }[]   // select / multiselect
  min?: number; max?: number                            // number
  bindingsHint?: boolean      // the inspector shows the list of available {bindings}
}

interface SectionDefinition<T extends SectionType> {
  type: T
  label: LocalizedText
  icon: string                // lucide icon name, e.g. 'i-lucide-map-pin' (used by the studio only)
  category: 'intro' | 'event' | 'interactive' | 'closing'
  limit: number               // = SECTION_LIMITS[type]
  variants: readonly string[] // = the schema variants
  fields: FieldDef[]
  styleOptions: ('bg' | 'pad' | 'align' | 'anim' | 'divider')[]
  createDefault(doc: InvitationDocument): Extract<Section, { type: T }>  // a complete, valid section with a new id
  component: () => Promise<Component>
}
```

- `defineSection(def)` returns `def` unchanged; it exists for typing.
- `SECTION_REGISTRY` is `Record<SectionType, SectionDefinition>` and covers **all 13 types**.
- `rsvp`, `wishes` and `gallery` use `SectionPlaceholder.vue` for now. T-014 replaces them.
- `createSectionId(doc)` returns the first free `s1`, `s2`, …

**Default texts** come from the matching locale tables in the kit. Example `invitation-text` body (uz-Latn): `"Assalomu alaykum, {guest}! Sizni {people.groom}ning to'yi munosabati bilan {date} kuni beriladigan marosimga taklif etamiz. Tashrifingiz biz uchun katta sharafdir."`. The signature is `"Hurmat bilan, {hosts.groom}"`.

**Registry tests:**
- Every `SECTION_TYPES` entry is registered.
- Every field `key` exists in that type's props schema shape.
- `createDefault(golden)` passes the props schema.
- Adding the default section to the golden document still passes `validateDocument`, unless the type is at its limit.

## 2. Renderer (`packages/kit/src/render/`)

**`InvitationRenderer.vue`**

Props:

```ts
doc: InvitationDocument
locale: Locale
mode: 'public' | 'editor'
guestName?: string
selectedId?: string                  // editor highlight
assetUrl?: (assetId: string) => string
musicSrc?: string                    // resolved by the app
calendarUrl?: (partId: string) => string   // the .ics route of the public app
services?: InvitationServices        // the interface is defined here; T-014 uses it
now?: number                         // fixed clock for tests and screenshots
```

Emits: `select(sectionId)` (editor mode only).

**Behaviour:**
- **Root:** `<div class="tk-root" :lang="locale">`.
  - Inline style from `cssVarsToStyle(themeToCssVars(doc.theme))`.
  - `container-type: inline-size`.
  - Background `--tk-color-bg`, text color, body font.
  - It must **not** depend on any page-level CSS reset. Inside the studio it renders unchanged.
- **Sections:**
  - Render in document order through `defineAsyncComponent` from the registry.
  - Sections with `visible: false` are skipped in `public` mode. In `editor` mode they are rendered dimmed (opacity 0.4) with a "hidden" badge.
- **Editor mode:**
  - Each section is wrapped in a focusable box. Clicking it, or pressing Enter, emits `select`.
  - The selected section gets an outline in `--tk-color-primary`.
  - Links inside sections do not navigate in editor mode: call `preventDefault` on clicks inside the canvas.
- **Text:** every text goes through `resolveText(..., { doc, locale, guestName })`. Never use `v-html` for text. Newlines become `<br>` through CSS `white-space: pre-line`.
- **Common section shell (`SectionShell.vue`):**
  - Applies `style.bg`:
    - `token` → var;
    - `color`;
    - `image` → `assetUrl` plus the overlay;
    - `pattern` → ornament as a CSS mask using `currentColor`.
  - Applies `pad` (space multiples), `align`, the `divider` (`line` or the theme ornament SVG), and `anim`.
- **Animation:**
  - Use IntersectionObserver and add `tk-in` when a section is visible.
  - Content is **visible without JS**: only add the hidden starting state after mount, through a `tk-js` class on the root.
  - With `motion: off` or `prefers-reduced-motion`, there is no transform animation.
  - Animate only `opacity` and `transform`.

## 3. Cover and music (`packages/kit/src/render/cover/`, `render/music/`)

- **`CoverGate.vue`**, shown only in `public` mode:
  - a full-viewport overlay above the content;
  - shows the guest greeting (`{guest}`; hidden if `cover.showGuestName` is false), the names (`people` groom/bride or celebrant) and the date of the first part;
  - the button shows `cover.buttonText`, or "Taklifnomani ochish" by default.
  - **Styles:**
    - `envelope`: a CSS envelope with a flap that opens;
    - `curtain`: two panels slide apart;
    - `simple`: fade.
  - Duration 1.5–2.5 s. Tapping again skips it. Reduced motion → fade only.
  - The page behind does not scroll while the cover is shown.
- **Music:**
  - One `<audio preload="none" loop>` element, owned by `useInvitationAudio()` (provide/inject).
  - **The cover button's click handler calls `audio.play()` synchronously**, before any `await` or timer. If `play()` rejects, show the floating "▶" button.
  - **Floating toggle (`MusicToggle.vue`):**
    - fixed bottom-right, at least 44 px;
    - accessible label in all 4 locales;
    - pause/resume state.
  - On `visibilitychange` → hidden: pause. When the page is visible again, do not auto-resume; the toggle shows "▶".
  - Without `musicSrc` there is no audio element and no toggle.
- **Editor mode:** no cover overlay and no autoplay. A small "cover preview" strip at the top shows the cover content statically.

## 4. Static sections (`packages/kit/src/sections/<type>/`)

Implement every variant in the schema with scoped CSS that uses the `--tk-*` tokens. Use container queries for the layout: one column under 480 cqw-px, wider layouts above.

| type | Content |
|---|---|
| `hero` | the title (default `{people.groom} & {people.bride}`, or only the celebrant), subtitle, date of `partId` or the first part (`formatDate`), ornament. `photo-*` variants use `assetUrl` with `focal` as `object-position`; without a photo they fall back to `text-only` |
| `bismillah` | the fixed Arabic line `بِسْمِ ٱللَّٰهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ` in `dir="rtl" lang="ar"`, plus an optional translation (4 locales) |
| `invitation-text` | greeting, body, signature (resolved) |
| `families` | `event.hosts`: label plus members (if `showMembers`), in two columns or stacked |
| `countdown` | days/hours/minutes/seconds to `partId` or the first part (`getCountdown`). SSR shows the value from `now ?? Date.now()`. On the client it ticks every second **only while visible**, and stops at `done` with a localized "Marosim boshlandi" message |
| `program` | the selected parts: label, `formatDateTime`, venue name (if `showVenue`), note |
| `venue` | per selected part: name, address, landmark, phone (tel: link), map buttons from `getMapLinks` (only the links that exist), and a calendar button (`calendarUrl` if given, otherwise `googleCalendarUrl`) |
| `contacts` | `event.contacts`: tel: and https://t.me/<username> buttons |
| `share` | the channels: Telegram `https://t.me/share/url?url=&text=`, WhatsApp `https://wa.me/?text=`, copy (`navigator.clipboard`, with a "Nusxalandi" toast), QR (lazy `import('qrcode')` → canvas in a small dialog). The URL is `services.shareUrl ?? location.href` without `?g=` |
| `footer` | the text, plus "Taklifnoma bilan yaratildi" if `showBranding` |

- **Localized UI strings** (button labels and similar) live in `src/render/ui-strings.ts` for all 4 locales. Never hard-code them in components.
- **Accessibility:** a correct heading order (one `h1`, in the hero), real `<a>` and `<button>` elements, visible focus styles, contrast taken from the theme.

## 5. Samples (`packages/kit/src/samples/`)

- `SAMPLE_NAHOR`: a valid document with **fake data**:
  - `kind: wedding`, locale `uz-Latn`;
  - one part, `kind: nahor_oshi`, at a fictional address;
  - sections: hero (`text-only`), invitation-text, countdown, venue, rsvp, wishes, contacts, share, footer;
  - `rsvp.maxParty: 5`.
- `samplesForPreset(presetId)` returns `SAMPLE_NAHOR` with that preset's theme.
- Test that it passes `validateDocument` with `getValidateContext()`.

## 6. Tests (Vitest, in the kit)

- Configure Vitest with `@vitejs/plugin-vue`.
- **SSR smoke test:** `renderToString` from `vue/server-renderer` on `InvitationRenderer` for the golden full document and for `SAMPLE_NAHOR`, in every one of their locales. Assert that:
  - there is no error;
  - a hidden section is absent in public mode;
  - `{guest}` is resolved;
  - no raw `{` binding text remains.
- **Countdown:** with a fixed `now`, the expected numbers appear.
- **Map buttons:** only the existing links render.

## 7. Public app wiring and preview (`apps/public`)

- **Fonts:**
  - Add a `prepare:fonts` script that runs the kit's `fonts:copy` into `apps/public/public/fonts`, and run it before `dev`, `build` and `generate`.
  - Add `public/fonts/` to `.gitignore`.
  - In pages that render an invitation, inject `fontFaceCss([display, body, script], { baseUrl: '/fonts' })` through `useHead({ style })`, with only the theme's fonts.
- **Preview page:** `app/pages/__preview.vue` is **dev only**. In production it throws a 404 via `createError` when `!import.meta.dev`.
  - Query parameters: `?preset=<id>&mode=public|editor&locale=`.
  - It renders `samplesForPreset(preset)` with a fixed `now` = 7 days before the event.
  - It has a small preset switcher that is outside the renderer and unstyled.
- **Screenshots:**
  - Write `code/scripts/screenshot.mjs`, using `playwright-core` with `channel: 'msedge'` (the installed Edge; download no browsers).
  - Start `pnpm dev:public`, wait for port 3000, take screenshots, then **stop the server**.
  - Take for each of the 4 presets:
    - a full-page shot at 390×844 in `mode=public`, after clicking the cover button and waiting 3 s;
    - one shot of the cover itself at 390×844 before the click.
  - Also take `oltin-islimi` at 1280×800.
  - Save them to the **workspace**: `tasks/reports/img/T-013/<preset>-<what>.png`. Never save them in `code/`.
  - Look at the screenshots yourself. If something is visibly broken (overflow, unreadable text, missing fonts), fix it and take them again.
- Run `pnpm build` for public; the build must still pass.

## 8. Process

1. Use small commits with no attribution, for example `feat(kit): add section registry`, `feat(kit): add invitation renderer and cover`, `feat(kit): add static sections`, `feat(public): add dev preview page`.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(kit): add invitation renderer and static sections`.

## 9. Report

Write `tasks/reports/T-013.md` using the template. Include:
- the list of screenshots;
- the gzip size of the public client JS and CSS for `/__preview` (from the build output);
- known visual issues;
- every interpretation of this spec.

Commit the report **and the screenshots** in the workspace repo (`docs: add T-013 report`) and push. Run `git pull --rebase` first.
