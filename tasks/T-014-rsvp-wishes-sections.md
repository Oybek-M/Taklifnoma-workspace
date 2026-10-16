# T-014 — RSVP and wishes sections (renderer, interactive)

> **O'zbekcha mazmuni:**
> - Renderer'dagi RSVP va tilaklar bo'limlarini haqiqiy, interaktiv komponentlarga aylantirish (T-013'dagi placeholder o'rniga).
> - API chaqiruvlari `services` prop orqali kiritiladi, shunda renderer API'ga bog'liq bo'lmaydi.
> - Galereya bu taskda yo'q.

- **Executor:** Sonnet 5.5 (Medium), or Gemini 3.8 Flash.
- **Phase:** H1, frontend track.
- **Worktree:** `code/`.
- **Depends on:** T-013 (merged). Uses the T-023 API contract, but does **not** need the API running: every test uses fake services.

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root.
2. **Read:**
   - `AGENTS.md`;
   - this file;
   - `tasks/T-023-rsvp-wishes-api.md` §2 (the contract);
   - `tasks/reports/T-013.md`;
   - the renderer package from T-013 (the section registry, `services` prop, `ui-strings.ts`).
3. **Prepare:** `git -C code switch main && git -C code pull --ff-only`, check that `verify` passes, then `git -C code switch -c task/T-014-rsvp-wishes`.

## 0a. Review follow-up from T-013a (do first, own commit `fix(kit): fix envelope seal layout`)

The envelope seal is broken on the cover (see `tasks/reports/img/T-013/*-cover.png`):

1. **Monogram wraps.** "A & M" breaks onto two lines inside the seal. Fix:
   - render initials as `A·M`, or as two letters with a thin separator;
   - add `white-space: nowrap`;
   - size the font relative to the seal (about 38% of its diameter);
   - make the seal 56px.
2. **The seal overlaps text.** In `zamonaviy` (no ornament) it covers the guest name, and in `oltin-islimi` the ornament line runs through it. Fix:
   - anchor the seal at the flap tip;
   - reserve space below it in the card content (`padding-top` ≥ seal radius + 16px);
   - place the ornament **below** the seal, never on the same line.
3. **Guard.** Extend the screenshot guard: on the cover, assert that the seal's bounding box does not intersect the guest-name or names element.

Regenerate the 4 cover screenshots into `tasks/reports/img/T-013/`.

## 1. Services contract (renderer package)

Define it in TypeScript and export it:

```ts
interface InvitationServices {
  submitRsvp(input: RsvpInput): Promise<{ id: string; editToken: string }>;
  updateRsvp(id: string, token: string, input: RsvpInput): Promise<void>;
  submitWish(input: WishInput): Promise<{ id: string; status: 'Pending' | 'Approved' }>;
  listWishes(cursor?: string): Promise<{ items: WishItem[]; nextCursor?: string }>;
}
```

- **Errors:** a `ServiceError { status, code? }` class. The UI maps `RSVP_CLOSED`/410, `RSVP_PARTY_TOO_LARGE`, 429 and network failures to localized messages in `ui-strings.ts`, for all 4 locales.
- **When `services` is missing**, for example in the editor preview: the forms render, but submitting shows the note "Ko'rib chiqish rejimi — yuborilmaydi" and calls nothing.
- Also add `createFetchServices({ baseUrl, slug, groupToken })`, a thin `fetch` implementation of the T-023 endpoints that sends `Content-Type: application/json`. The public app uses it in T-030.

## 2. `RsvpSection`

**Fields:**
- name;
- attending, as 3 large radio buttons;
- party size, as a stepper from 1 to max: `audience.maxParty ?? section.maxParty`. It is hidden when the answer is "no";
- parts, as checkboxes, only when more than one part is visible;
- phone, only if the section asks for it;
- note;
- a hidden honeypot field `website` (`tabindex=-1`, `autocomplete=off`, visually hidden, not `display:none`).

**Deadline:**
- Show the deadline as "26-noyabrgacha javob bering" using the T-011 date utils.
- After the deadline (use the `now` prop), show a closed state instead of the form.

**After submitting:**
- Store `{ id, editToken, answer }` in `localStorage` under `tk:rsvp:<slug>`, wrapped in try/catch.
- Show a thank-you state with a "Javobni o'zgartirish" button, which reopens the form prefilled and calls `updateRsvp`.

**Accessibility and UX:**
- labels, `aria-invalid`, an `aria-live` region for errors;
- the submit button is disabled while sending;
- no double submits.

## 3. `WishesSection`

**Form:**
- name and message, with a character counter;
- an "only for the hosts" checkbox (`isPrivate`), shown only if the section allows it;
- the honeypot.

**After sending:**
- if the status is `Pending`, show the text "Tilagingiz tasdiqlangandan so'ng ko'rinadi";
- otherwise, add the wish optimistically to the top of the list.

**List:**
- the first page is loaded on mount (client-only, so SSR renders an empty list skeleton);
- a "Yana ko'rsatish" button handles cursor paging;
- empty state.

**Security:** escape text by rendering it as text. No `v-html`.

## 4. Tests (Vitest + @vue/test-utils, fake services)

**RSVP:**
- validation (an empty name blocks submit);
- the party stepper respects max;
- "no" hides the party size;
- the deadline shows the closed state;
- submit calls the service once and stores the record in localStorage;
- reload with a stored record shows the thank-you state;
- edit calls `updateRsvp`;
- each `ServiceError` shows its message;
- with no services, the preview note is shown.

**Wishes:**
- Pending vs Approved behaviour;
- paging appends without duplicates;
- `isPrivate` is hidden when not allowed;
- the text is escaped (`<img onerror>` stays literal).

Also update the SSR smoke test from T-013 so that these sections render on the server without errors.

**Screenshots:** add RSVP and wishes states to `scripts/screenshot.mjs`, using the dev preview page with fake services. Save them to `tasks/reports/img/T-014/`, at 390px in `oltin-islimi`:
- the form;
- the thank-you state;
- the closed state;
- the wishes list.

Stop the server afterwards.

## 5. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(renderer): add interactive rsvp and wishes sections`.

## 6. Report

Write `tasks/reports/T-014.md` with the screenshots list and every interpretation of this spec. Commit it in the workspace (`docs: add T-014 report`). Run `git pull --rebase` first, then push.
