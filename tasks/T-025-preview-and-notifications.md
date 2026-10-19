# T-025 — Draft preview links + Telegram notifications for the owner

> **O'zbekcha mazmuni:**
> 1. **Draft preview:** egasi publish qilishdan oldin taklifnomani telefonda haqiqiy ko'rinishida ko'rishi uchun vaqtinchalik maxfiy havola (24 soat).
> 2. **Telegram bildirishnoma:** yangi RSVP yoki tilak kelganda egasiga Telegram bot orqali qisqa xabar boradi. Bot token konfiguratsiyadan olinadi; token bo'lmasa funksiya o'chiq turadi.

- **Executor:** Sonnet 5.5 (High) or Gemini. Security-sensitive, so Opus review is mandatory.
- **Worktree:** `code-api/`.
- **Depends on:** T-023 and T-040a (merged).
- **Not allowed:** real bot tokens or chat ids in git, and any real Telegram calls in tests.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `tasks/reports/T-022.md`, `T-023.md` and `T-040a.md`;
   - `docs/02-REJA.md` §11 and §16.
2. Run `git -C code-api fetch origin && git -C code-api switch -c task/T-025-preview-notify origin/main`, then `install` and `verify`. Docker must be running.

## Part A — Draft preview links

**Endpoint** (owner or Admin, cookie + CSRF; anyone else gets 404):

`POST /api/invitations/{id}/preview-link` → 201 `{ url, expiresAt }`.
- **The token:** 32 random bytes, base64url. Only `SHA-256(token)` is stored, in a new table `preview_tokens(id, invitation_id, token_hash char(64) unique, created_by, created_at, expires_at)`; add a migration.
- **Expiry:** 24 hours. At most 5 active tokens per invitation; the oldest is deleted when a 6th is created.
- `url` = `{Public:BaseUrl}/__draft/{token}`.
- Audit `invitation.preview_link`.

**Public endpoint** (anonymous):

`GET /api/public/drafts/{token}?g=`
- Look up by hash. Not found or expired → 404 (the same response for both).
- Returns the same shape as the public snapshot (T-022): `{ slug, versionId: "draft-<draftRevision>", doc, audience, assets }`, built from the **current draft**, with the group filter and the audio asset URLs exactly as the published snapshot does it. Reuse that code; do not duplicate it.
- **Headers:**
  - `Cache-Control: no-store`;
  - `X-Robots-Tag: noindex, nofollow`;
  - `Referrer-Policy: no-referrer`.
- **Rate limit:** 60 per minute per IP.
- **RSVP and wishes are not accepted on drafts.** The public RSVP and wish endpoints work only on published invitations; that is already the case, so add one test to prove it.

**The frontend part** (`/__draft/[token]` in the public app) is **not** in this task. Write the contract in the report; T-054 will do the page.

## Part B — Telegram notifications to the owner

**Configuration:**
- `Telegram:BotToken` comes from env (`Telegram__BotToken`). Add it to `deploy/.env.prod.example` with an empty value.
- **If it is empty, the whole feature is off:** no errors and no background work.

**Linking the owner's chat (simple MVP):**
- Add a user setting `TelegramChatId` (`bigint?`) on `AppUser`, with a migration.
- `PUT /api/auth/me/telegram` `{ chatId }` (cookie + CSRF) and `DELETE` to unlink. This is enough for now: Oybek gets his chat id from @userinfobot. A `/start` deep-link flow can come later; mention it in the report.
- `POST /api/auth/me/telegram/test` sends "Taklifnoma: test xabari ✅" → 204, or 502 with ProblemDetails when Telegram fails.

**Events:**
1. **A new RSVP is created** (not on edit):

   ```
   🆕 RSVP — <invitation title>
   <name>: <Keladi|Kelmaydi|Balki> (<partySize> kishi)
   Jami: <yes> ta javob, <guests> mehmon
   ```

2. **A new wish is created:**

   ```
   💌 Yangi tilak — <title>
   <name>: «<first 200 chars>»
   <"Tasdiqlash kutilmoqda" if Pending>
   ```

**Sending:**
- Use `HttpClient` (`IHttpClientFactory`, named client `telegram`, timeout 10 s) to call `POST https://api.telegram.org/bot{token}/sendMessage` with `parse_mode` **omitted** (plain text, so there is no markup injection) and `disable_web_page_preview: true`.
- **Never log the token:** redact it from URLs in logs. Write a test that captures the logs.
- **Do not block the guest's request.**
  - Enqueue a notification into a `Channel<T>` (bounded, 1000, `DropOldest`).
  - A `BackgroundService` consumes the queue, with its own DI scope per message (the "DbContext disposed" lesson).
  - Retry 3 times with backoff on 429 or 5xx, honouring `retry_after` from Telegram's response.
- Guest names and messages are user input. Send them as plain text, and cut them to Telegram's 4096 limit.

**Networking note.** In production the API container is on the `edge` network, so it has egress and can reach `api.telegram.org`. Confirm this from `deploy/docker-compose.prod.yml` and write it in the report. If it turns out not to have egress, change the compose file minimally and explain why.

## Tests

**Part A:**
- the owner creates a link (201);
- another user → 404;
- the token works and returns the **draft** doc, not the published one;
- expired → 404 (inject `TimeProvider`);
- a wrong token → 404;
- the 6th token evicts the oldest;
- the headers include `no-store`;
- RSVP on an unpublished invitation is still 404.

**Part B** (a fake `HttpMessageHandler`):
- an RSVP enqueues a message, and the handler receives the correct text and chat id;
- no `chat_id` set → nothing is sent;
- an empty bot token → the service is not registered and the RSVP still works;
- a 429 with `retry_after` → retried;
- the token never appears in the logs;
- a wish includes "Tasdiqlash kutilmoqda" when moderation is on;
- link and unlink;
- CSRF required.

## Process

1. Two commits, no attribution:
   - `feat(api): add draft preview links`;
   - `feat(api): add telegram notifications for owners`.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(api): add draft preview links and telegram notifications`.

## Report

Write `tasks/reports/T-025.md` with:
- the endpoints;
- the draft API contract for T-054;
- the Telegram setup steps for Oybek: get the bot token from @BotFather, get his chat id, put the env value on the VPS, link through the API or later the studio;
- the test counts;
- every interpretation of this spec.

Commit it in the workspace (`docs: add T-025 report`). Run `git pull --rebase` first, then push.
