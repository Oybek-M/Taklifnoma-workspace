# T-051 — Editor core: store, undo/redo, autosave, canvas, section list

> **O'zbekcha mazmuni:**
> - Studio editor'ining yadrosi:
>   - hujjat holati (Pinia + immer);
>   - undo/redo;
>   - avtomatik saqlash (`If-Match`, konflikt oynasi, oflayn navbat);
>   - o'rtada jonli canvas, chapda bo'limlar ro'yxati (qo'shish, o'chirish, tartib, yashirish).
> - Inspector (maydonlarni tahrirlash) T-052 da.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (High). This is the most complex frontend task, so Opus review is mandatory.
- **Worktree:** `code/`.
- **Depends on:** T-050 (merged). Also uses T-013 (renderer and registry) and the T-022 API.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §9 (editor), especially §9.3;
   - `tasks/reports/T-050.md`;
   - `packages/kit/src/registry/` (`SECTION_REGISTRY`, `createDefault`, `limit`, `createSectionId`);
   - `packages/kit/src/render/InvitationRenderer.vue` (the `selectedId` prop and the `select` emit).
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-051-editor-core`.

## 1. Document store (`apps/studio/app/stores/editor.ts`)

**Pinia store:**

```ts
state: { invitationId, doc, serverRevision, savedDoc, selectedId, saveState: 'saved'|'dirty'|'saving'|'offline'|'conflict'|'error', lastSavedAt, issues }
```

**Mutations go only through `apply(label, recipe, opts?)`:**
- `recipe` is an immer `produce` draft function.
- `apply` records **patches and inverse patches** with `produceWithPatches`. Do not store document snapshots per step.
- **Coalescing:** consecutive `apply` calls with the same `opts.coalesceKey` within 500 ms merge into one undo step. Typing in one field passes `coalesceKey = sectionId + fieldKey`.
- **History:** at most 100 steps; drop the oldest.

**Other operations:**
- `undo()` and `redo()` apply the inverse or forward patches.
- `canUndo` and `canRedo` getters.
- Keyboard shortcuts: `Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z` and `Ctrl+Y`. They are ignored while focus is in an input or textarea, except when the target is the canvas.

**Validation:**
- After every change, run the kit's `validateDocument(doc, getValidateContext())`, debounced by 300 ms, and keep the result in `issues`.
- **Errors block publish (T-054) but not saving.** The API rejects a draft with errors with a 422 (T-022), so autosave must **skip** a doc that has errors and set `saveState='error'`, with a message that lists the first issue. Warnings are fine to save.

**Use `markRaw`** for immutable chunks where it helps performance. Measure: 50 consecutive single-character edits must stay under 16 ms each on desktop. Add a simple benchmark test that reports the number; it must not be flaky. If the timing is unreliable in CI, assert only that the history coalesces.

## 2. Autosave (`useAutosave`)

**Debounce:** 1200 ms after the last change → `PUT /api/invitations/{id}/draft` with `If-Match: "<serverRevision>"`.

**Responses:**
- **200** → update `serverRevision`, `savedDoc` and `lastSavedAt`; `saveState='saved'`.
- **409** → `saveState='conflict'`, and open a modal with "Boshqa oyna yoki qurilmada oʻzgartirilgan". Two choices:
  - "Serverdagisini olish": load the server doc and clear the history;
  - "Meniki ustidan yozilsin": refetch the revision, then PUT again with the new `If-Match`.
- **422** → `saveState='error'`, show the issues.
- **Network failure** → `saveState='offline'`.
  - Put `{ id, doc, baseRevision }` in IndexedDB with `idb-keyval` (MIT; check its licence).
  - Retry with backoff 2, 4, 8 … up to 60 s, and also on the `online` event.
  - On editor load, if IndexedDB holds a newer pending doc for this id, offer "Saqlanmagan oʻzgarishlar topildi — tiklash?".
- **On `pagehide`, and on `visibilitychange` to hidden,** when the doc is dirty: send the save with `fetch(..., { keepalive: true })` and the same headers. The body limit is 64 KB, so if the body is larger, skip it and rely on IndexedDB.

**Single flight:** never run two PUTs at the same time. If a change arrives while one is in flight, queue exactly one follow-up save.

**Status chip** in the header:
- "Saqlandi · 12:04";
- "Saqlanmoqda…";
- "Oflayn — keyinroq saqlanadi";
- "Xato: <first issue>".

Use `aria-live="polite"`.

## 3. Layout (`/i/[id]`, which replaces the T-050 placeholder)

**Desktop (≥ 1024 px), 3 columns:**
- **Left (280 px):** the section list (§4).
- **Center:** the canvas.
  - `InvitationRenderer` with `mode="editor"`, the doc from the store, `selectedId`, and `@select` → `store.select(id)`.
  - A device toggle: 360 / 390 / 430 / 768 / 1280. It changes the width of the frame container; the renderer uses container queries, so no iframe is needed.
  - Clicking empty space clears the selection.
- **Right (340 px):** an inspector placeholder. It shows the selected section's label and type, and "Tez kunda" (T-052).

**Mobile (< 1024 px):**
- the canvas is full screen;
- a bottom tab bar: "Boʻlimlar | Uslub | Musiqa | Koʻrish | Publish". Only "Boʻlimlar" and "Koʻrish" work in this task; the others show "Tez kunda";
- "Boʻlimlar" opens a bottom sheet (Nuxt UI `UDrawer` or similar) with the section list;
- touch targets are at least 44 px.

**Header:**
- back to the list;
- the title, editable inline and saved through `apply`, since the title derives from the doc (T-022). Edit `doc.event.title` in `defaultLocale`;
- the save-status chip;
- undo and redo buttons;
- "Publish" stays as in T-050, but uses the store revision and is disabled while `issues` has errors.

## 4. Section list

**Each item:** the icon, the label (uz-Latn), the variant badge, a hide or show toggle (the section's `hidden` field, if the schema has it; check it and report), and a menu with "Yuqoriga", "Pastga", "Nusxa olish" and "Oʻchirish".

**Reordering:**
- drag and drop with `vuedraggable@next` or `@vueuse/integrations/useSortable` (both MIT; check them);
- **also the up/down buttons**, which are required for keyboard and mobile use.

**Selection:** clicking an item selects it and scrolls the canvas to it (`scrollIntoView({ block: 'center', behavior: 'smooth' })`, honouring reduced motion).

**"Boʻlim qoʻshish" dialog:**
- the sections grouped by `category`, with the labels;
- sections at their `limit` are disabled, with a tooltip "Bu boʻlimdan faqat N ta boʻlishi mumkin";
- inserting uses `def.createDefault(doc)` with a new id from `createSectionId`, placed **after the selected section**, or at the end;
- then the new section is selected.

**Deleting:** a confirm dialog. Undo restores the section.

**Duplicating:** a deep copy with a new id. Respect the limits.

Every operation goes through `apply` with an Uzbek label (for example "Boʻlim qoʻshildi: Manzil"). Show the label in a small toast after undo or redo: "Bekor qilindi: …".

## 5. Tests (Vitest)

**Store:**
- apply / undo / redo round trip with deep equality;
- coalescing within 500 ms vs a new step after it, using fake timers;
- the history cap at 100;
- undo after delete restores the section at the same index;
- reorder and undo;
- limits are respected.

**Autosave (mock `$fetch` and fake timers):**
- the debounce;
- `If-Match` is sent;
- 409 opens the conflict state;
- a network error stores to IndexedDB (use `fake-indexeddb`, MIT, as a dev dependency) and retries;
- single flight: a change during a PUT queues exactly one follow-up;
- docs with errors are not sent;
- the `pagehide` keepalive path.

**Section list:** the add dialog disables sections at their limit; keyboard up and down reorder.

**Screenshots** (mock the API as in T-050; use the guard). Save to `tasks/reports/img/T-051/`:
- desktop 1280 with a section selected;
- the add dialog;
- the conflict modal;
- mobile 390 with the sections bottom sheet open;
- the offline chip.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(studio): add editor core with undo, autosave and section list`.

## 7. Report

Write `tasks/reports/T-051.md` with:
- the store API;
- the benchmark numbers;
- the libraries added and their licences;
- the screenshots;
- every interpretation of this spec.

Commit it in the workspace (`docs: add T-051 report`). Run `git pull --rebase` first, then push.
