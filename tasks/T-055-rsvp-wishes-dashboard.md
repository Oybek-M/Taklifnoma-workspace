# T-055 — RSVP list and wishes moderation (studio)

> **O'zbekcha mazmuni:**
> - Studio'da har bir taklifnoma uchun "Javoblar" sahifasi: RSVP ro'yxati, jami sonlar, qidiruv va filtr, CSV yuklab olish, o'chirish.
> - "Tilaklar" sahifasi: kutilayotgan tilaklarni tasdiqlash, yashirish yoki o'chirish.
> - Telegram ulash sozlamasi (T-025).

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Worktree:** `code/`.
- **Depends on:** T-050 (merged); the T-023 API; T-025 for the Telegram settings.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `tasks/T-023-rsvp-wishes-api.md` §3 and `tasks/reports/T-023.md` (the owner endpoints);
   - `tasks/reports/T-025.md` (`/api/auth/me/telegram`);
   - `tasks/reports/T-050.md`.
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-055-rsvp-dashboard`.

## 1. Navigation

- In the invitation context (`/i/[id]`), add tabs or links: **Tahrirlash | Javoblar | Tilaklar**.
- Routes: `/i/[id]/rsvps` and `/i/[id]/wishes`.
- On mobile, the bottom tab bar on these pages has the same three items.
- Show a count badge on "Tilaklar" when there are `Pending` wishes. Use a cheap `GET …/wishes?status=Pending` on page load; no polling.

## 2. Javoblar (`/i/[id]/rsvps`)

**Totals cards:**
- "Keladi" (yes) — the count, plus the **guest total** from `totals.guests` in big type;
- "Kelmaydi" (no);
- "Balki" (maybe).

**List:**
- a Nuxt UI table on desktop and cards on mobile;
- columns: name, answer (a colored badge), party size, parts (labels, when `perPart`), phone (only if any row has one), note (truncated, expands on click) and time (Tashkent, relative + absolute in a tooltip).

**Filters:**
- answer (all/yes/no/maybe) and a search box (the API `q`), debounced 300 ms;
- keep both in the URL query so they survive a reload.

**Actions:**
- "CSV yuklab olish" → `GET …/rsvps.csv`, downloaded as a file named `<slug>-javoblar.csv`;
- per row "Oʻchirish" (confirm) → `DELETE`, removed from the list with the totals refreshed.

**Empty state:** "Hali javob yoʻq. Havolani ulashing" with a button that opens the T-054 sharing panel; if T-054 is not merged yet, it copies the link.

**Refresh:** a manual "Yangilash" button, and a refresh when the tab becomes visible again. No polling.

## 3. Tilaklar (`/i/[id]/wishes`)

- **Segmented filter:** Kutilmoqda (Pending, the default if any exist) | Tasdiqlangan | Yashirilgan | Hammasi.
- **Card per wish:** name, message (rendered as text, with line breaks preserved through CSS `white-space: pre-line`, never `v-html`), time, and a "Maxfiy" badge if `isPrivate`.
- **Actions:**
  - "Tasdiqlash" → PATCH `Approved`;
  - "Yashirish" → `Hidden`;
  - "Oʻchirish" (confirm) → DELETE.
- **Optimistic updates** with rollback on error, and a toast.
- **Bulk:** select several Pending wishes → "Tanlanganlarni tasdiqlash", sent as sequential PATCH calls with a progress indicator. No new API.

## 4. Telegram settings (`/settings`)

A small settings page reachable from the user menu:
- a "Telegram bildirishnomalari" card;
- instructions: "@userinfobot'ga yozing, u sizga chat ID beradi";
- an input for the chat id (digits, optional leading `-`);
- "Saqlash" → `PUT /api/auth/me/telegram`; "Sinov xabari" → POST test; "Uzish" → DELETE;
- the states:
  - not configured on the server: the API returns 404 or 503 when the bot token is empty. Show "Server'da bot sozlanmagan" and check the actual response from the T-025 report;
  - linked;
  - not linked.

## 5. Tests

**RSVP:**
- totals render;
- the filter and search update the API query and the URL;
- delete removes the row and refreshes the totals;
- CSV download uses the right URL and file name;
- the phone column is hidden when no row has a phone;
- the empty state.

**Wishes:**
- the default tab is Pending when some exist;
- approve moves the card optimistically and rolls back on a 500;
- the private badge;
- messages are rendered as text, so `<img onerror>` stays literal;
- bulk approve calls PATCH N times.

**Telegram settings:** save, test and unlink with each response mapped; chat id validation.

**Screenshots** (mocked API, the guard on). Save to `tasks/reports/img/T-055/`:
- the RSVP page at 1280 with 8 rows;
- the RSVP page on 390 as cards;
- wishes Pending with 3 cards;
- the Telegram settings.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(studio): add rsvp list, wishes moderation and telegram settings`.

## 7. Report

Write `tasks/reports/T-055.md` with the screenshots and every interpretation of this spec. Commit it in the workspace (`docs: add T-055 report`). Run `git pull --rebase` first, then push.
