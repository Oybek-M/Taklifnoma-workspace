# T-054 — Publish flow, sharing (link + QR), draft preview page, super-admin JSON mode

> **O'zbekcha mazmuni:**
> - "Publish" oynasi: tekshiruv natijalari, slug va havola.
> - Ulashish: nusxa olish, Telegram/WhatsApp, QR kod va mehmonga atalgan shaxsiy havola (`?to=Ism`) yasagich.
> - "Telefonimda ko'rish": draft preview havolasi va QR (T-025 API). Public app'da `/__draft/<token>` sahifasi.
> - Super-admin uchun JSON rejimi: hujjatni to'g'ridan-to'g'ri tahrirlash, sxema bilan tekshiriladi.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Worktree:** `code/`.
- **Depends on:** T-051 and T-025 (merged). T-052 and T-053 are preferred first, to avoid conflicts in the layout.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `tasks/reports/T-022.md`, `T-025.md` (the draft API contract), `T-030.md` and `T-051.md`;
   - `docs/02-REJA.md` §9.3 (preview) and §12.4 (slugs).
2. Run `git -C code switch main && git -C code pull --ff-only` and `verify`. Then `git -C code switch -c task/T-054-publish-share`.

## 1. Publish dialog (the header button "Publish")

**Pre-check list**, from `store.issues` (errors are red and block; warnings are amber and allowed). Also add soft checks that do not block:
- no music;
- an RSVP deadline after the first part's date;
- a part date in the past.

Each issue row has a "Koʻrsatish" button that selects the section or field it belongs to (reuse T-052's `pathToFieldId`).

**Slug:**
- shows the current public URL;
- admins can change the slug inline (T-022 PATCH, with live regex validation and the API's 422 messages);
- a note: "Eski havola 90 kun davomida yangisiga yoʻnaltiriladi".

**Publish:**
- calls `publish(id, store.serverRevision)`. Any pending save is flushed first (await the autosave single flight);
- a 409 goes through the T-051 conflict flow;
- on success, a celebration state shows the URL with copy, a QR and the share buttons (§2).

The dialog shows **"Yangilash"** instead of "Publish" when the invitation is already published, and "Qaytarib olish" (unpublish) as a secondary action with a confirm.

## 2. Sharing panel (also reachable from the "Publish" mobile tab)

- **Copy link:** `navigator.clipboard`, with a fallback (a selected input plus a hint).
- **Share buttons:**
  - Telegram: `https://t.me/share/url?url=<encoded>&text=<encoded title>`;
  - WhatsApp: `https://wa.me/?text=<encoded title + url>`;
  - the native `navigator.share` when available.
- **QR code:**
  - generate it client-side with `qrcode` (MIT; check the licence) as SVG;
  - offer a PNG download at 1024 px;
  - the QR encodes the plain public URL.
- **Personal link builder:**
  - an input "Mehmon ismi";
  - output `<url>?to=<encodeURIComponent(name)>`, with copy and share;
  - a hint: "Ism faqat salomlashuvda koʻrinadi; havola boshqalarga ham ochiladi".
  - Limit the name to 40 characters (the same limit as T-030's sanitizer; reuse that helper from the kit if it is there, otherwise move it into the kit).
- **Bulk names:**
  - a textarea with one name per line → a table of personal links;
  - "Hammasini nusxalash" copies `Name — link` lines;
  - "CSV yuklab olish" exports `name;link` with a UTF-8 BOM, applying the same formula-injection escaping as T-023.
  - This is how Oybek will send personal links through Telegram.

## 3. "Telefonimda koʻrish" (draft preview)

**In the editor header:**
- calls `POST /api/invitations/{id}/preview-link` (T-025);
- shows a modal with a QR and the URL (it expires in 24 h; show the time).

**Public app page `apps/public/app/pages/__draft/[token].vue`:**
- SSR fetch of `GET /api/public/drafts/{token}`, server-side, through the same API base as T-030;
- renders `InvitationRenderer` with `mode="public"`, **plus** a fixed top banner "Qoralama koʻrinishi — mehmonlar buni koʻrmaydi";
- `services` is **undefined**, so RSVP and wishes show the preview note from T-014;
- **meta:** `robots: noindex, nofollow`, no OG image, and `Cache-Control: no-store`. Add a Nitro route rule; the page must never enter the SWR cache;
- 404 → "Havola eskirgan yoki notoʻgʻri".

Add route tests to the public app: 200, 404, the `no-store` header, and that the page is excluded from SWR.

## 4. Super-admin JSON mode

Only when `me.roles` includes `SuperAdmin`: a header menu item "JSON rejimi".

- A full-screen code editor: a `<textarea>` with a monospace font is enough; add CodeMirror only if it is light and MIT, and note its size.
- Pretty-printed `JSON.stringify(doc, null, 2)`.
- **"Tekshirish":** parse, then `validateDocument`; list the issues with their paths.
- **"Qoʻllash":** only if the JSON parses and has no errors. It replaces the doc through **one** `apply` ("JSON tahrir"), so undo works.
- Esc or "Bekor qilish" discards the changes.

## 5. Tests

- **Publish:**
  - errors disable the button;
  - warnings do not;
  - the pending save is flushed before the publish call (fake timers + mock);
  - a 409 goes into the conflict flow;
  - the "Yangilash" label when the invitation is published.
- **Sharing:**
  - the Telegram and WhatsApp URLs are encoded correctly, including `ʻ` and Cyrillic;
  - the personal link trims names and caps them at 40 characters;
  - bulk CSV has the BOM, `;` and escaping.
- **QR:** the SVG contains the URL (decode with a tiny test helper, or just assert that the generator was called with the URL).
- **JSON mode:**
  - invalid JSON shows a parse error;
  - schema errors block "Qoʻllash";
  - apply then undo restores the original document;
  - the menu item is hidden for non-super-admins.
- **The public draft page:** as listed in §3.

**Screenshots** (mocked API, the guard on). Save to `tasks/reports/img/T-054/`:
- the publish dialog with one warning;
- the success state with the QR;
- the bulk personal links table;
- the draft page on 390 with the banner;
- the JSON mode.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(studio): add publish, sharing, draft preview and json mode`.

## 7. Report

Write `tasks/reports/T-054.md` with:
- the libraries and their licences;
- the share URL formats;
- the screenshots;
- every interpretation of this spec.

Commit it in the workspace (`docs: add T-054 report`). Run `git pull --rebase` first, then push.
