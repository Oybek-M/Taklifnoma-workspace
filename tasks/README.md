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
| T-003 | Lokal tekshiruv darvozasi `pnpm verify` (Actions'siz rejim) + Dependabot compose va SPDX tuzatishlari | H0 | Gemini 3.8 Flash | T-002 | **tayyor**, hozir ishga tushirish mumkin |
| T-004 | GitHub CI: gitleaks butun tarix bo'yicha va CI'ning birinchi haqiqiy ishga tushishi | H0 | Gemini 3.8 Flash | T-003, **Actions yoqilgan bo'lishi** | ⏸ to'xtatib qo'yilgan, Actions yoqilishini kutadi |
| T-010 | Hujjat sxemasi v1 (Zod 4), semantik validatsiya, JSON Schema eksporti, auditoriya filtri, golden hujjatlar | H1 | Gemini 3.8 Flash (yoki Sonnet 5.5 · High) | T-003 | **tayyor** |
| T-011 | Kit util'lari: transliteratsiya, sana (Toshkent), bog'lamalar, xarita va kalendar (`.ics`) | H1 | Gemini 3.8 Flash | T-010 | **tayyor** |

**H1 ning keyingi vazifalari** (T-010/T-011 review'idan keyin yoziladi, M1 = 31-oktabr):

| ID | Vazifa | Bog'liqlik |
|---|---|---|
| T-012 | Tema token'lari → CSS o'zgaruvchilari, 2 ta preset (biri to'y uchun), shrift registri (Fontsource, qamrov testi) | T-010 |
| T-013 | `defineSection` registri, `InvitationRenderer`, cover va musiqa pleyeri, matn va tadbir bo'limlari | T-011, T-012 |
| T-014 | Interaktiv bo'limlar: galereya (lightbox), RSVP formasi, tilaklar devori | T-013 |
| T-020 | API va DB: EF Core migratsiyalari, JSON Schema validatsiyasi, auditoriya filtri (o'sha fixture'lar bilan), public endpointlar, rate limit | T-010 |
| T-021 | Admin CLI: JSON import (hujjat + guruhlar + rasmlar) → draft → publish, OG rasm | T-020 |
| T-022 | Media: rasm import va NetVips variantlari, musiqa kutubxonasi (1–3 trek) | T-020 |
| T-030 | Public SSR `/<slug>`: `?g=`, `?to=`, til, OG, `noindex`, swr kesh, 404, `.ics` route | T-013, T-020 |
| T-040 | Staging deploy: compose, Nginx, TLS, deploy skripti, backup | T-030, DNS |
| T-041 | Statik zaxira HTML | T-030 |

Xavfsizlikka oid vazifalar (T-020, T-021, T-040) majburiy ravishda Opus review'dan o'tadi. Ular uchun Sonnet 5.5 (High) tavsiya qilinadi, lekin qaysi model ishlashini Oybek tanlaydi.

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
