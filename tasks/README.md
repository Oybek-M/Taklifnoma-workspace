# Vazifalar (implementatsiya promptlari)

Har bir `T-xxx-*.md` fayli implementator model uchun to'liq, mustaqil prompt. Promptlar ingliz tilida (modellar aniqroq ishlaydi), har birining boshida o'zbekcha qisqa mazmun bor.

## Qanday ishga tushiriladi

**Claude Code (Sonnet 5.5):**
1. `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma` papkasida **yangi sessiya** oching (workspace ildizi — shunda `CLAUDE.md` va `AGENTS.md` avtomatik yuklanadi).
2. Model: Sonnet 5.5, effort vazifada ko'rsatilgandek (Medium yoki High).
3. Xabar: `tasks/T-001-bootstrap.md vazifasini bajar`

**Gemini CLI (Gemini 3.8 Flash):**
1. Terminalda `cd "C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma"` buyrug'ini bering, keyin `gemini` ni ishga tushiring va `/model` orqali Flash'ni tanlang.
2. Xabar: `@tasks/T-002-ci.md vazifasini bajar`

**Tugagach:** shu Opus sessiyasiga qayting va `T-001 tayyor, review qil` deb yozing. Men hisobotni (`tasks/reports/`) va kodni tekshiraman, keyin keyingi vazifani beraman.

## Indeks

| ID | Vazifa | Bosqich | Implementator | Bog'liqlik | Holat |
|---|---|---|---|---|---|
| T-001 | Code repo skeleti (monorepo, Nuxt×2, kit, .NET 10, compose, hook'lar, GitHub) | H0 | Sonnet 5.5 · High | — | **tayyor** |
| T-002 | CI (GitHub Actions), litsenziya va secret tekshiruvi, Dependabot | H0 | Sonnet 5.5 · Medium yoki Gemini 3.8 Flash | T-001 | **tayyor** |
| T-010… | H1 vazifalari (sxema, kit, bo'limlar, API, public SSR, deploy) | H1 | — | T-001, T-002 | T-001/T-002 review'dan keyin yoziladi |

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
