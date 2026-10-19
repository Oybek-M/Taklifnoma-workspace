# Vazifalar (implementatsiya promptlari)

Har bir `T-xxx-*.md` fayli implementator model uchun to'liq, mustaqil prompt. Promptlar ingliz tilida (modellar aniqroq ishlaydi), har birining boshida o'zbekcha qisqa mazmun bor.

## Qanday ishga tushiriladi

**Asosiy yo'l — Gemini CLI (Gemini 3.8 Flash).** Claude tokenlari tejaladi.
1. Terminalda workspace ildiziga o'ting: `cd "C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma"`. Shunda `GEMINI.md` → `AGENTS.md` avtomatik yuklanadi.
2. `gemini` ni ishga tushiring va `/model` orqali Flash'ni tanlang.
3. Xabar yozing, masalan: `@tasks/T-002-ci.md vazifasini bajar`

**Muqobil yo'l — Claude Code (Sonnet 5.5).** Shu papkada yangi sessiya oching va effort'ni vazifada ko'rsatilgandek tanlang. Xabar ham xuddi shunday: `tasks/T-xxx-....md vazifasini bajar`.

**Tugagach:** Opus sessiyasiga qaytib, `T-xxx tayyor, review qil` deb yozing. Opus hisobotni (`tasks/reports/`) va kodni tekshiradi, keyin keyingi vazifani beradi.

## Indeks

| ID | Vazifa | Bosqich | Implementator | Bog'liqlik | Holat |
|---|---|---|---|---|---|
| T-001 | Code repo skeleti (monorepo, Nuxt×2, kit, .NET 10, compose, hook'lar, GitHub) | H0 | Sonnet 5.5 · High | — | ✅ **bajarildi**, review o'tdi (2026-10-15) |
| T-002 | CI (GitHub Actions), litsenziya va secret tekshiruvi, Dependabot, xUnit v3 | H0 | Gemini 3.8 Flash | T-001 | ✅ **bajarildi**, review o'tdi (2026-10-15). CI hali GitHub'da ishlamagan: akkauntda Actions o'chiq |
| T-003 | Lokal tekshiruv darvozasi `pnpm verify` (Actions'siz rejim) + Dependabot compose va SPDX tuzatishlari | H0 | Gemini 3.8 Flash | T-002 | ✅ **bajarildi**, review o'tdi (2026-10-15) |
| T-004 | GitHub CI: gitleaks butun tarix bo'yicha va CI'ning birinchi haqiqiy ishga tushishi | H0 | Gemini 3.8 Flash | T-003, **Actions yoqilgan bo'lishi** | ⏸ to'xtatib qo'yilgan, Actions yoqilishini kutadi |
| T-010 | Hujjat sxemasi v1 (Zod 4), semantik validatsiya, JSON Schema eksporti, auditoriya filtri, golden hujjatlar | H1 | Gemini 3.8 Flash (yoki Sonnet 5.5 · High) | T-003 | ✅ **bajarildi**, review o'tdi (2026-10-15) |
| T-011 | Kit util'lari: transliteratsiya, sana (Toshkent), bog'lamalar, xarita va kalendar (`.ics`) | H1 | Gemini 3.8 Flash | T-010 | ✅ **bajarildi**, review o'tdi (2026-10-15) |

**Editor-first yo'l xaritasi** (qayta rejalash 2026-10-15, `docs/02-REJA.md` §22.1). Vazifalar oldingisining review'idan keyin yoziladi.
- Maqsad: **E1 ~28-oktabr**, yuborish **20-noyabr**.
- Frontend va backend treklari parallel ishlaydi.
- T-014 galereyasiz, T-024 faqat audio bilan bajariladi.

| ID | Vazifa | Bog'liqlik |
|---|---|---|
| T-012 ✅ | Tema token'lari → CSS o'zgaruvchilari, 4 ta preset, shrift registri (Fontsource, qamrov testi), 2 ta ornament | T-010 |
| T-013 ✅ | `defineSection` registri (inspector uchun maydon ta'riflari bilan), `InvitationRenderer`, cover, musiqa pleyeri, statik bo'limlar | T-011, T-012 |
| T-013a ✅ | T-013 review tuzatishlari: hydration'dan keyin oq sahifa, skrinshot himoyasi, SVG ikonkalar, konvert | T-013 |
| T-014 ✅ | Interaktiv bo'limlar: RSVP formasi, tilaklar devori, galereya. API klienti tashqaridan beriladi | T-013 |
| T-020 ✅ | API poydevori: EF Core, migratsiyalar, hujjat validatsiyasi va auditoriya filtri (.NET port, o'sha fixture'lar bilan) | T-010 |
| T-021 ✅ | Auth MVP: email+parol, faqat taklif bo'yicha, super-admin seed, cookie, antiforgery, rate limit | T-020 |
| T-022 ✅ | Invitations API: yaratish, slug, draft autosave (`If-Match`), publish/unpublish, versiyalar, public snapshot | T-021 |
| T-023 ✅ | RSVP va tilaklar API: public yozish (rate limit, honeypot), egasi uchun ro'yxat va moderatsiya | T-022 |
| T-024 ✅ | Media: audio upload (ffmpeg, MVP). Rasm keyinroq | T-021 |
| T-025 | Draft preview havolasi (24 soat) + egasiga Telegram bildirishnomalari (RSVP, tilak) | T-023 |
| T-030 ✅ | Public SSR `/<slug>`: OG, `noindex`, swr kesh, 404, `.ics` route | T-013, T-022 |
| T-030a ✅ | Har bir taklifnoma uchun dinamik OG rasm (statik namuna rasmlari o'rniga) | T-030 |
| T-030b ✅ | OG rasm: kirill "tofu" xatosi va matn bloklari | T-030a |
| T-040 ✅ | Deploy: compose, Nginx, TLS, deploy skripti, backup | T-030 |
| T-040a ✅ | Deploy review tuzatishlari: media proxy, Nginx kesh kaliti, compose nomi, header'lar | T-040 |
| T-041 | Statik zaxira HTML | T-030 |
| T-050 | Studio shell: login, taklifnomalar ro'yxati, yangi taklifnoma | T-021 |
| T-051 | Editor yadrosi: Pinia+immer, undo/redo, autosave, canvas, bo'limlar ro'yxati | T-013, T-022, T-050 |
| T-052 | Inspector: avtomatik formalar, tadbir/joy/xarita, RSVP sozlamalari | T-051 |
| T-053 | Tema va musiqa panellari | T-051, T-024 |
| T-054 | Publish, ulashish (link, QR), super-admin JSON rejimi | T-051 |
| T-055 | RSVP ro'yxati va tilaklar moderatsiyasi | T-023, T-050 |

Xavfsizlikka oid vazifalar (T-020…T-024, T-040) majburiy ravishda Opus review'dan o'tadi. Ular uchun Sonnet 5.5 (High) tavsiya qilinadi, lekin qaysi model ishlashini Oybek tanlaydi. Kit va studio vazifalari Gemini uchun mos. Docker kerak bo'ladigan vazifalarda (T-020 dan boshlab) Docker Desktop yoqilgan bo'lishi kerak.

## Hisobot shabloni (`tasks/reports/T-xxx.md`)

```markdown
# Report T-xxx — <title>
- Executor: <model + effort>
- Date: <YYYY-MM-DD>

## Summary
<3–6 lines: what exists now>

## Changes
<key files/directories created or changed>

## Verification
| Command | Result |
|---|---|
| ... | pass / fail (+ short reason) |

## Deviations / open questions
<anything done differently from the task, and why; decisions you had to make>

## Manual steps for the owner
<things only the owner can do (DNS, secrets, approvals) — or "none">
```
