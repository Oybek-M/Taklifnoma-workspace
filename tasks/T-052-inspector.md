# T-052 — Inspector: event facts, venue/map, RSVP settings, section fields

> **O'zbekcha mazmuni:**
> - Editor'ning o'ng paneli (telefonda pastdan chiqadigan oyna).
> - **"Tadbir" paneli:** sarlavha, ismlar, mezbonlar, qismlar (sana va vaqt, joy, mo'ljal, xarita havolalari), kontaktlar va RSVP sozlamalari.
> - **"Bo'lim" paneli:** tanlangan bo'limning maydonlari registrdagi `fields` ro'yxatidan avtomatik forma sifatida chiqadi.
> - Hamma o'zgarish `store.apply` orqali o'tadi (undo ishlaydi).

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Worktree:** `code/`.
- **Depends on:** T-051 (merged).

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §9.2, §9.3 and §11 (the map link formats);
   - `tasks/reports/T-051.md`;
   - `packages/kit/src/schema/event.ts` (`Event`, `Part`, `Venue`, `Host`, `Contact`, `RsvpConfig`);
   - `packages/kit/src/registry/types.ts` (`FieldDef`, `FieldType`).
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-052-inspector`.

## 1. Inspector shell

- **Right panel on desktop; a bottom sheet on mobile.** On mobile it opens when a section is tapped on the canvas, and through the "Uslub" tab later.
- **Two tabs:**
  - **"Boʻlim":** the selected section;
  - **"Tadbir":** the global event facts. When nothing is selected, "Tadbir" is shown.
- **Localized fields** edit `doc.defaultLocale` by default. A small locale switcher appears only if `doc.locales.length > 1`. The wedding uses uz-Latn only, so keep it out of the way.
- **Every edit** calls `store.apply(label, recipe, { coalesceKey })`. Text inputs coalesce per field, so typing becomes one undo step.
- **Validation issues** from `store.issues` whose `path` starts with the field's path are shown under that field, in red for errors and amber for warnings. Map the paths with a small `pathToFieldId` helper.

## 2. The "Tadbir" panel

Group the fields into collapsible blocks:

1. **Asosiy:**
   - `event.title`;
   - `event.people[]`, edited with a repeater: role select + name, 1…`MAX_PEOPLE`, with up/down/delete controls;
   - `event.hosts[]`: side + label + members (a chip input), up to `MAX_HOSTS`.
2. **Qismlar (`event.parts[]`),** 1…`MAX_PARTS`, each as a card:
   - `kind` (a select with Uzbek labels: Nahorgi osh, Nikoh, Kechki toʻy, Qiz oshi, Fotiha, Kelin salom, Boshqa);
   - `label`;
   - `start` and `end`: a date and time picker **in Asia/Tashkent**. Store an ISO string with `+05:00`. Use the T-011 date utilities; never use the browser's local timezone. Test this with a non-Tashkent TZ, e.g. `TZ=UTC` in Vitest;
   - `note`.
   - **Venue:**
     - name, address and landmark;
     - the phone, with the same validation as the schema's `Phone`;
     - the links Yandex / Google / 2GIS.
   - **"Xarita havolasini qoʻying" helper:** one input that accepts a pasted Yandex, Google or 2GIS URL (including `maps.app.goo.gl` short links).
     - Recognise the provider and store the URL in the right `links.*` field.
     - If the URL contains coordinates (Google `@lat,lon`, `?q=lat,lon`, `ll=`; Yandex `ll=lon,lat` or `pt=lon,lat` — note that the order differs), fill `geo` too.
     - **Short links cannot be resolved in the browser** (CORS). Store them as they are, and show a hint: "Qisqa havola saqlandi; koordinata kiritilmadi".
     - Write pure parser functions in `packages/kit/src/links/parse-map-url.ts`, with a table of real-world sample URLs.
   - **Delete a part:** confirm. Sections whose `partIds` reference it get the id removed (do it in the same `apply`), and the user is warned if a section is left with no parts.
3. **Kontaktlar (`event.contacts[]`):** label + phone + telegram username, up to `MAX_CONTACTS`.
4. **RSVP (`event.rsvp`):**
   - `enabled`;
   - `deadline` (a date picker, Tashkent date);
   - `maxParty` (1–20, a stepper);
   - `perPart` (a switch, shown only when there is more than one part);
   - `askPhone` (a switch).

## 3. The "Boʻlim" panel (generated from the registry)

**Header:** the section label, the variant select (from `def.variants`), and the visibility switch (as in T-051).

**Fields:** render `def.fields` with one component per `FieldType`:

| FieldType | Control |
|---|---|
| `text`, `textarea` | `UInput` / `UTextarea` with a character count against the schema limit |
| `localized-text`, `localized-textarea` | the same, editing `defaultLocale` |
| `switch` | `USwitch` |
| `select` / `multiselect` | `USelect` / `USelectMenu` with `options` |
| `number` | a stepper with `min`/`max` |
| `part-picker` / `part-multiselect` | a select of `event.parts` by label |
| `image`, `image-list` | a disabled placeholder "Rasm yuklash keyinroq" (images are out of scope) |

**Bindings hint:** when `bindingsHint` is true, show the available placeholders (`{couple}`, `{date}` … from `packages/kit/src/bindings`) as clickable chips that insert at the cursor.

**Style options:** if `def.styleOptions` is not empty, show a collapsed "Uslub" block with the matching controls, if the schema already has fields for them. If it does not, show nothing and note it in the report. **Do not add schema fields in this task.**

**Unknown field types** render a small "Qoʻllab-quvvatlanmaydi: <type>" notice instead of crashing. Add a test.

## 4. UX details

- Labels and help text in uz-Latn with correct `ʻ`/`ʼ`; put them in `apps/studio/app/i18n/uz-Latn.ts`.
- Inputs are at least 44 px tall on mobile.
- When the keyboard opens on mobile, the bottom sheet uses `visualViewport` so the focused input stays visible.
- When a field is changed, the canvas scrolls to the affected section only if it is the selected section. Do not jump around while typing.

## 5. Tests (Vitest)

- the generated form renders one control per `FieldDef` for **every** section type in `SECTION_REGISTRY` (a snapshot of the control list, not the HTML);
- editing a text field, then undo → the previous value (one step after rapid typing);
- the date and time picker stores `+05:00` and shows the correct local time under `TZ=UTC` and `TZ=America/New_York`;
- the map URL parser table: Google long and with `@`, Google `?q=`, `maps.app.goo.gl` short, Yandex with `ll` and `pt` (the lon/lat order), 2GIS, garbage input → null;
- deleting a part cleans `partIds` in the sections in one undo step;
- RSVP `perPart` is hidden when there is one part;
- validation issues appear under the right field.

**Screenshots** (mocked API, the guard on). Save to `tasks/reports/img/T-052/`:
- the desktop "Tadbir" panel with one part expanded;
- the "Boʻlim" panel for venue and for invitation-text (with binding chips);
- the mobile bottom sheet with the keyboard area simulated.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(studio): add inspector with event, venue and section fields`.

## 7. Report

Write `tasks/reports/T-052.md` with:
- the field-type → control map;
- the map-URL parser table;
- the schema gaps found (for example, style options with no fields);
- the screenshots.

Commit it in the workspace (`docs: add T-052 report`). Run `git pull --rebase` first, then push.
