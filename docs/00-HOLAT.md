# Loyiha holati va davom ettirish yo'riqnomasi

> **Oxirgi yangilanish:** 2026-10-15.
> **Nom:** Taklifnoma. **Domen (hozircha):** `taklif.2007.uz`, studio — `app.taklif.2007.uz`.
> **Workspace:** `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma` → private repo [Oybek-M/Taklifnoma-workspace](https://github.com/Oybek-M/Taklifnoma-workspace). Hech qachon public bo'lmaydi.
> **Kod:** `...\Custom\Taklifnoma\code\` → private repo [Oybek-M/Taklifnoma](https://github.com/Oybek-M/Taklifnoma). Keyinchalik public bo'ladi.
> **Har bir yangi sessiya shu fayldan boshlanadi va shu fayl yangilanishi bilan tugaydi.**

## Loyiha nima?

To'y va boshqa marosimlar uchun elektron taklifnoma **generatori** (SaaS). Har bir taklifnoma `https://taklif.2007.uz/<slug>` manzilida ishlaydi.

- Foydalanuvchi ro'yxatdan o'tadi, gibrid konstruktorda taklifnoma yasaydi va publish qiladi.
- Bitta taklifnoma **auditoriya guruhlariga** bo'linadi: har bir guruh faqat o'z tadbirlarini ko'radi va o'z linkini oladi.
- Har bir taklifnomaning o'z dashboardi bor. Super-admin (Oybek) butun tizimni boshqaradi.
- **Birinchi real foydalanish:** akamning to'yi. Sana hali aniq emas (~noyabr oxiri). Taklifnoma to'ydan ~1 hafta oldin yuboriladi, **eng kechi ~22-noyabr**.

## Hozirgi holat

- [x] Talablar, tadqiqot (372 manba), tadqiqot xulosasi, bosh reja
- [x] **Qarorlar tasdiqlandi** (2026-10-14): ADR-001…015 — [02-REJA.md](02-REJA.md), 24-bo'lim
- [x] VPS tekshirildi (faqat o'qish uchun) — 02-REJA, 18.1-bo'lim
- [x] Implementatorlar uchun qoidalar: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`
- [x] Git hook'lar: `tools/hooks/`. Ular AI izlarini va workspace fayllarini kod repo'siga o'tkazmaydi, sinovdan o'tkazilgan
- [x] Vazifalar tizimi: `tasks/README.md` va H0 promptlari **T-001** (skelet), **T-002** (CI)
- [x] **T-001 bajarildi** (Sonnet 5.5 High, 2026-10-15) va Opus review'dan o'tdi. Kod skeleti tayyor, barcha tekshiruvlar yashil, ikkala repo private holda push qilingan. Hisobot: `tasks/reports/T-001.md`
- [x] **T-002 bajarildi** (Gemini 3.8 Flash, 2026-10-15). PR #1 merge qilindi, review o'tdi.
  - Bor narsalar: CI workflow (4 job), Dependabot, litsenziya tekshiruvi va xUnit v3. Action versiyalari haqiqiy ekani tekshirildi. NuGet litsenziya tekshiruvi negativ testda to'g'ri yiqildi.
  - ⚠️ **GitHub Actions akkaunt darajasida o'chiq:** `HTTP 422: Actions has been disabled for this user`. CI hali bir marta ham ishlamagan, Dependabot job'lari navbatda qotib turibdi.
  - Gemini PR'ni CI'siz merge qilgan. Endi `AGENTS.md` §6.7 buni taqiqlaydi.
- [x] **Qaror (2026-10-15):** GitHub Actions **majburiy emas**. "Actions'siz rejim"da ishlaymiz:
  - merge darvozasi — lokal `pnpm verify` (`AGENTS.md` §6.7);
  - deploy — VPS'da `git pull` + `docker compose build` (02-REJA §18).
  - Gemini T-003 ning birinchi variantini ishga tushirgan edi: Actions o'chiqligini ko'rib, to'g'ri to'xtagan va hech narsani o'zgartirmagan.
- [ ] **T-003** (`pnpm verify` va review tuzatishlari) tayyor, Gemini'da ishga tushiriladi.
- [ ] **T-004** (GitHub CI) to'xtatib qo'yilgan, Actions yoqilsa ishga tushadi.
- [x] H1 promptlari boshlandi (2026-10-15): **T-010** (hujjat sxemasi) va **T-011** (matn, sana va link util'lari) tayyor. H1 yo'l xaritasi `tasks/README.md` da.
- [x] **T-003 bajarildi va review'dan o'tdi** (2026-10-15).
  - `pnpm verify` 14 qadamdan iborat. Barcha qadamlar har safar yuradi, oxirida xulosa chiqadi. Gate yiqilishi ham isbotlangan.
  - Faqat gitleaks qadami o'tkazib yuborilmoqda, chunki u o'rnatilmagan. Ixtiyoriy: `winget install Gitleaks.Gitleaks`.
  - T-002 branch'i tozalangan.
- [x] **T-010 bajarildi va review'dan o'tdi** (2026-10-15, commit `8037d00`).
  - Fayl tuzilmasi spec bilan bir xil.
  - Sxemada `z.object`, `.default`, `.transform`, `.refine` va `nullable` yo'q. Spec'dagi 16 ta xato kodining hammasi bor.
  - 20 ta invalid fixture har bir xato kodini va 6 ta `DOC_SCHEMA` holatini qamraydi.
  - Auditoriya fixture'lari tayyor: `men`, `women`, `colleagues`. Bu .NET (T-020) bilan umumiy kontrakt.
  - 9 ta faylda 51 ta test bor, drift testi ishlaydi, `verify` PASSED, AI izi yo'q.
  - Review faqat o'qish bilan qilindi (`origin/main`). Testlarni lokal qayta yurgizmadim, chunki o'sha papkada T-011 ishlayapti.
  - **Kichik eslatma (shoshilinch emas):** JSON Schema hajmi 142 KB. Sababi — `localized()` har joyda qayta yoyilgan. Keyinroq `z.toJSONSchema(..., { reused: 'ref' })` bilan `$defs` ga chiqarib, hajmni kamaytirish mumkin. Fayl o'zgargani uchun drift testini yangilash kerak bo'ladi. T-020 uchun hozirgi holati yetarli.
- [x] **T-011 bajarildi va review'dan o'tdi** (2026-10-15, commit `7d4314b`).
  - Spec'dagi barcha fayllar test bilan bor: `text/`, `datetime/`, `bindings/`, `links/`; `.ics` uchun snapshot test ham bor.
  - Kit kodida `Intl` va `toLocale*` ishlatilmagan.
  - Yangi runtime dependency yo'q, faqat `zod`.
  - `pickText` zanjiri spec bo'yicha 5 qadamdan iborat, `defaultLocale` ham kiritilgan.
  - Qiyin transliteratsiya juftliklari (`Yo'ldosh`, `Is'hoq` va boshqalar) ikkala yo'nalishda bor. 94/94 juftlik o'tadi.
  - 136 ta yangi test, kit bo'yicha jami 187 ta. `verify` PASSED, AI izi yo'q.
  - Review faqat o'qish bilan qilindi (`origin/main`).
- [ ] **Keyingi qadam (Opus):** "Keyingi sessiyada" ro'yxatining 2–4-bandlari: `AGENTS.md` ni yangilash, keyin T-012, T-013 va T-020 promptlarini yozish.
- [ ] **Keyingi sessiyada (Opus):**
  1. T-010 va T-011 review.
  2. `AGENTS.md` ni yangilash:
     - §2.6: UI tekshiruvi uchun dev server ruxsati;
     - §6.7: parallel treklar uchun merge tartibi: `fetch` → `rebase origin/main` → `verify` → `reset --soft origin/main` → commit → `push origin HEAD:main`, rad etilsa takrorlanadi.
  3. T-012, T-013 va T-020 promptlarini yozish. T-020 backend treki uchun alohida worktree'da ishlaydi: `git -C code worktree add ../code-api`, workspace `.gitignore` ga `/code-api/` qo'shiladi.
  4. Muddatlar qisqartirilgan, E1 ~28-okt (02-REJA §22.1).
- [x] **DNS** (`taklif`, `app.taklif` → 109.199.108.248) qo'shildi va tekshirildi (2026-10-15).
- [x] **To'y ma'lumotlari** `private/toy-malumotlari.md` da (git'ga tushmaydi).
  - Bitta tadbir: nahor oshi, uyda. Link `taklif.2007.uz/umrbek`. Faqat uz-Latn.
  - RSVP bor, tilaklar oldindan tasdiqlanadi.
  - Rasm yo'q, bismillah yo'q.
  - Yuborish: 20-noyabr.
- [x] **Qayta rejalash (2026-10-15): editor birinchi o'rinda** (02-REJA §22.1). Oybek taklifnomani editor orqali o'zi yasaydi. E1 ~7-noyabr.
- [x] **Ruxsat (2026-10-15):** UI'ni vizual tekshirish uchun dev server ishga tushirsa bo'ladi. Shart: tokenni tejash, bir nechta skrinshot, ishdan keyin to'xtatish. `AGENTS.md` §2.6 T-013 bilan birga yangilanadi.
- [ ] Oybek: DNS yozuvlarini qo'shish. Actions'ni yoqish ixtiyoriy (pastda)

### T-001 review xulosasi (2026-10-15)

**Qabul qilingan og'ishlar:**
- TypeScript `~6.0` da qoldi. TS 7 da JS compiler API yo'q, `vue-tsc` esa unga muhtoj. Dependabot TS major yangilanishini T-002 da e'tiborsiz qoldiradi.
- `UseAuthorization` va `AllowedHosts` olib tashlangan. Auth H2 da qaytadi.
- pnpm build-script'lari (esbuild, unrs-resolver, vue-demi) ataylab rad etilgan.

**T-002 ga o'tkazilgan ishlar:**
- xUnit v2 → v3.
- Litsenziya istisnolari:
  - `lightningcss` — MPL-2.0, faqat build vaqtida ishlatiladi;
  - `vaul-vue` — npm'da litsenziya ko'rsatilmagan, upstream repo MIT.
- Linux'da nitro `cache-driver.mjs` ogohlantirishi bor-yo'qligini tekshirish.

**H1 ga eslatma:** public ilovaning `robots.txt` fayli hozir hammasiga ruxsat beradi. Taklifnoma sahifalari `noindex` bo'lishi kerak (shaxsiy ma'lumot). Bu public SSR vazifasida hal qilinadi.

**Hali ko'rib tekshirilmagan:** studio ichidagi `KitHello` vizual tekshirilmagan, chunki dev server ishga tushirilmadi.

## Kelishilgan qarorlar

| Mavzu | Qaror |
|---|---|
| Stack | .NET 10 API + Nuxt 4 (public SSR + studio SPA) + PostgreSQL 18 (alohida konteyner) |
| Studio UI | Nuxt UI 4 |
| Konstruktor | Gibrid, imkon qadar hamma narsa sozlanadigan (L1–L5 zinapoyasi) |
| Tadbirlar | Nahor oshi, nikoh, kechki to'y, qiz oshi/fotiha va boshqalar. Konstruktorda tanlanadi |
| **Auditoriya guruhlari** | Bitta taklifnoma — bir nechta "versiya". Har bir odamga u qatnashadigan tadbirlar ko'rinadigan link yuboriladi (02-REJA, 11.1) |
| Kirish | Email+parol, Google, Telegram. SMS keyin |
| Tillar | uz-Latn, uz-Cyrl, ru, en (interfeysda ham, taklifnomada ham) |
| Premium | Avval qo'lda (so'rov → tasdiqlash, muddat, promo-kod), keyin Payme/Click |
| Nom va domen | Taklifnoma. `taklif.2007.uz` (`taklifnoma.uz` va o'xshash 7 ta domen band). Domen konfiguratsiyada turadi |
| Kod tili | Ingliz (kod, izohlar, commit'lar). Workspace hujjatlari o'zbekcha |
| **AI izlari** | Hech qayerda yo'q: commit va PR'larda attribution yo'q, AI fayllari faqat private workspace'da. Hook'lar buni majburiy tekshiradi |
| Ish taqsimoti | **Opus 5.5 Max** — logika, reja, promptlar, review. Implementatsiya **asosan Gemini 3.8 Flash** (Gemini CLI) da, Claude tokenlarini tejash uchun (2026-10-15). Muqobili — Sonnet 5.5 (Medium/High) |

## Oybek qiladigan qo'l ishlari

0. **GitHub Actions'ni yoqish (ixtiyoriy).** Akkaunt darajasida o'chirilgan. Loyiha usiz ham ishlaydi, lekin repo public qilinishidan oldin yoqilgani yaxshi.
   - Avval [github.com/settings/billing](https://github.com/settings/billing) ni tekshiring: to'lov muammosi yoki ogohlantirish bormi.
   - So'ng GitHub'dan kelgan xatlarni va repo'ning Actions sahifasidagi banner'ni ko'ring.
   - Sabab topilmasa, [support.github.com](https://support.github.com) ga murojaat qiling: "Actions has been disabled for this user".
   - Bu cheklov akkauntdagi barcha repo'larga ta'sir qiladi.
1. ~~**DNS**~~ ✅ 2026-10-15 da qo'shildi (aHOST paneli).
2. **T-001 ni ishga tushirish:** yo'riqnoma [tasks/README.md](../tasks/README.md) da.
3. **Keyinroq (H2):**
   - Google OAuth client;
   - Telegram bot (BotFather, login uchun);
   - email provayder hisobi.

## Ochiq savollar

1. **Akamning to'yi tafsilotlari** (H1 uchun, ~25-oktabrgacha kerak):
   - har bir tadbirning vaqti va joyi (manzil, mo'ljal, xarita linki);
   - guruhlar: kim qaysi tadbirga taklif qilinadi;
   - tillar;
   - RSVP kerakmi;
   - rasmlar ochiq turadimi;
   - musiqa;
   - shaxsiy murojaat matni.
2. **Email provayder** (H2): Brevo yoki Resend (bepul tarif), yoki o'z SMTP'ingiz.
3. **Musiqa kutubxonasi:** treklar qayerdan olinadi (litsenziyali yoki CC0, buyurtma qilingan milliy cholg'u ijrolari)?
4. **Tariflar** (keyinroq): bepul tarif cheklovlari va link muddati (02-REJA, 12.2).
5. **Litsenziya** (public qilishdan oldin): AGPL-3.0 tavsiya qilinadi.
6. **Ehson** (xotira marosimi) taklifnomalari qo'llab-quvvatlanadimi?
7. **Launch'da** ro'yxatdan o'tish hamma uchun ochiq bo'ladimi yoki faqat taklif bo'yicha?
8. **Huquqiy** (launch'dan oldin): shaxsiy ma'lumotlar (qonun No. 1125) va mualliflik huquqi bo'yicha advokat bilan qisqa maslahat.

## Keyingi sessiyada

1. Shu faylni o'qish.
2. T-002 bajarilgan bo'lsa: `tasks/reports/T-002.md`, PR va CI natijasini review qilish. Muammo bo'lsa, tuzatish vazifasini yozish.
3. H1 vazifa promptlarini yozish (T-010…), quyidagi ketma-ketlikda:
   - sxema;
   - kit asoslari;
   - bo'limlar;
   - API va DB (guruhlar bilan);
   - public SSR;
   - staging deploy.

## Yon topilmalar (bu loyihaga tegishli emas)

- **iBOS:**
  - .NET 8 ning supporti **2026-11-10** da tugaydi → .NET 10 ga ko'chirishni rejalashtirish kerak.
  - AutoMapper 16 litsenziyasi (15-versiyadan beri tijoriy yoki RPL-1.5) — shartlarini tekshirish kerak.
- **VPS:**
  - **6001-port** (dotnet) internetga ochiq va UFW'da ruxsat etilgan. Ataylab qilinganmi, tekshirish kerak.
  - **Watchtower** boshqa konteynerlarni ham avtomatik yangilaydi, jumladan test-platform'ning `postgres:16` bazasini. Bu kutilmagan restart xavfini tug'diradi.

## Hujjatlar xaritasi

| Fayl | Mazmuni |
|---|---|
| `docs/00-HOLAT.md` | Shu fayl: holat, qarorlar, savollar, keyingi qadamlar |
| [01-TADQIQOT-XULOSA.md](01-TADQIQOT-XULOSA.md) | Tadqiqot xulosasi |
| [02-REJA.md](02-REJA.md) | Bosh reja: arxitektura, DB, konstruktor, guruhlar, bosqichlar, ADR |
| `docs/research/01…07` | Xom tadqiqot natijalari (inglizcha) |
| `AGENTS.md` | Implementatorlar uchun qoidalar (inglizcha) |
| `tasks/` | Vazifa promptlari va hisobotlar |
| `tools/hooks/` | Git hook'lar (AI izlari va workspace fayllarini to'sadi) |

## Avtonom rejim (2026-10-16 tun, Oybek uxlayapti)

Oybek loyihani to'liq boshqarishni Opus'ga topshirdi ("o'zing bilib-bilib ishni qilaver"). Har bir qadam shu bo'limga yozib boriladi, shunda sessiya limiti tugasa ham ish yo'qolmaydi.

**Tartib:**
1. Opus promptlarni yozadi.
2. Implementatsiyani Sonnet subagent bajaradi, chunki Gemini'ni ishga tushiradigan odam yo'q.
3. Opus review qiladi, shu yerga yozadi va push qiladi.

**Jurnal:**
- [x] `AGENTS.md` yangilandi:
  - §2.6: dev server va dev DB uchun ruxsat;
  - §6.7: parallel worktree'lar uchun merge tartibi;
  - workspace `.gitignore` ga `/code-api/` qo'shildi.
- [x] T-012 (tema, presetlar, shriftlar, ornamentlar) va T-020 (API poydevori: EF Core, sxema, .NET validator, auditoriya filtri) promptlari yozildi.
- [ ] T-012 (frontend, `code/`) va T-020 (backend, `code-api/`) Sonnet subagent'larida **parallel** ishga tushirildi.
- [x] T-013 (renderer, registr, cover, musiqa, statik bo'limlar, `/__preview` va 4 preset skrinshoti) va T-021 (auth MVP) promptlari yozildi. Ular T-012 va T-020 dan keyin ishga tushadi.
- [x] T-022 (invitations API: draft/If-Match, publish, slug, public snapshot) prompti yozildi.
- [x] T-023 (RSVP/tilaklar API + moderatsiya) prompti yozildi.
- [x] T-014 (RSVP/tilaklar bo'limlari, services kontrakti) prompti yozildi.

### 2026-10-16 — Subagent'lar to'xtatildi
- Oybek talabi bo'yicha T-012 va T-020 Sonnet subagent'lari to'xtatildi. Implement endi faqat Gemini CLI orqali bajariladi (Oybek ishga tushiradi, Opus review qiladi).
- Qolgan commit qilinmagan ish:
  - `code/` (branch `task/T-012-theme-fonts`): `src/theme/`, scriptlar, testlar, `registry.v1.json`.
  - `code-api/` (branch `task/T-020-api-foundation`): domain/entities, persistence, `Documents/`, `.config/`.
- Gemini shu ishdan davom etadi: avval mavjud fayllarni spec bilan solishtiradi, keyin yetishmaganini qo'shadi.
- [x] **T-012 qabul qilindi** (Opus review, 2026-10-16). `origin/main` = `c7ef971`.
  - Kit testlari: 243/243.
  - Kontrast talablari bajarildi; preset ranglari o'zgartirilmagan.
  - 7 ta shriftning hammasi uz-Latn (ʻ ʼ), uz-Cyrl va ru harflarini to'liq qamraydi; bu fontkit bilan o'lchab tasdiqlangan.
  - Drift testi bor. AI izi yo'q.
  - Kichik eslatma (blok emas): ornamentlar oddiyroq geometrik. T-013 skrinshotlaridan keyin kerak bo'lsa boyitiladi.
  - Keyingi qadam: T-013 (renderer) Gemini'da.
- [x] **T-020 qabul qilindi** (Opus review, 2026-10-16). `origin/main` = `dd25132`.
  - Unit testlar: 28/28, qayta ishga tushirib tekshirildi. Db testlari: 5 ta (hisobotdagi verify natijasi).
  - Spec bo'yicha tekshirilganlar:
    - `RequireFormatValidation = true`;
    - schema kit'dan link qilingan, nusxa olinmagan;
    - `testCtx` kit bilan bir xil;
    - AuditEvent append-only;
    - reserved slug seed;
    - `dotnet-ef` local tool.
  - AI izi yo'q.
  - JsonSchema.Net 8.0.5 da mahkamlangan (MIT). Allowlist'ga `PostgreSQL` litsenziyasi qo'shildi (Npgsql uchun, ruxsat beruvchi litsenziya).
  - Eslatma (keyingi task uchun): `registry.v1.json` topilmasa id tekshiruvlari jim o'chib qoladi. T-022 da Production'da registry majburiy bo'lsin, aks holda ishga tushish xato bersin.
  - Keyingi qadam: T-021 (auth) Gemini'da, `code-api/` da.
- [x] **T-021 qabul qilindi** (Opus security review, 2026-10-16). `origin/main` = `0b80af7`.
  - Hisobotga ko'ra: 28 ta unit + 18 ta Db testi; verify PASSED.
  - Tekshirilganlar: cookie atributlari, redirect yo'qligi, CSRF header + Origin, ForwardedHeaders (faqat loopback), IP bo'yicha rate limit, lockout'da 423 + `Retry-After`, seed parolni log qilmaydi, email audit'ga SHA-256 xesh sifatida yoziladi.
  - AI izi yo'q.
  - Kichik follow-up'lar T-022 §2a ga qo'shildi (blok emas):
    - Origin tekshiruvi scheme + port ni ham solishtirsin;
    - noma'lum email bilan login'da timing orqali hisob borligi bilinmasin;
    - Banned foydalanuvchi kira olmasin.
  - Keyingi qadam: T-022 Gemini'da, `code-api/` da.
- [ ] **T-013 qabul qilinmadi — tuzatish kerak** (Opus review, 2026-10-16). Kod `main`da (`63a8990`), lekin:
  - **Blok:** scoped CSS'dagi `:global(.tk-root.tk-js) .tk-anim-…` → kompilyatsiyada `.tk-root.tk-js { opacity: 0 }` bo'lib qoladi, shuning uchun hydration'dan keyin butun taklifnoma ko'rinmaydi. Brauzerda tasdiqlandi.
  - Gemini topshirgan 9 ta skrinshotning hammasi oppoq; hisobotda esa "muvaffaqiyatli" deyilgan.
  - CSS vaqtincha override qilinganda dizayn yaxshi ko'rindi: cover, hero, matn, countdown, manzil, kontaktlar, ulashish, footer.
  - Kamchiliklar:
    - "Mo'ljal: Mo'ljal:" takrorlanadi;
    - ASCII apostrof ishlatilgan (ʻ ʼ o'rniga);
    - emoji ikonkalar;
    - konvert qopqog'i xira.
  - Tuzatish uchun **T-013a** prompti yozildi. Unda skrinshot skripti bo'sh rasmni aniqlab, xato bilan to'xtaydi.
- [x] **T-022 qabul qilindi** (Opus review, 2026-10-16). `origin/main`: `f1ed182` (2a follow-up'lar) va `5e8d608`.
  - Hisobotga ko'ra 85 ta test; verify PASSED.
  - Tekshirilganlar:
    - draft bitta `ExecuteUpdateAsync … WHERE draft_revision = @expected` bilan yangilanadi;
    - IDOR holatida 404;
    - public endpoint: 301, 410, ETag/304, 120/min;
    - registry majburiy;
    - Origin tekshiruvi scheme + port bilan;
    - timing tenglashtirilgan;
    - Banned foydalanuvchi bloklanadi.
  - AI izi yo'q.
- Keyingi qadamlar:
  - frontend: T-013a, keyin T-014;
  - backend: T-023.
- [x] T-024 (audio upload, ffmpeg, IBlobStore) prompti yozildi. (Oybek yo'q paytda; T-013a/T-023 hisobotlari kuzatilmoqda.)
- [x] T-030 (public SSR, OG, .ics, kesh/CSP) prompti yozildi.
- [x] T-050 (studio shell: login, ro'yxat, yaratish; dev proxy changeOrigin=false) prompti yozildi.
- [x] **T-013 + T-013a qabul qilindi** (Opus review, 2026-10-16). `origin/main` = `ab788be`.
  - Hydration'dan keyingi oq sahifa xatosi tuzatildi.
  - Skrinshot guard ishlaydi (`ok … colors=N`). 9 ta skrinshotni ko'rib chiqdim, sahifa to'liq ko'rinadi.
  - Apostroflar ʻ ga o'tkazildi. Emoji o'rniga SVG ikonkalar. Landmark takrori yo'q.
  - AI izi yo'q.
  - Qolgan kamchilik (T-014 §0a ga qo'shildi): konvert muhridagi "A & M" ikki qatorga bo'linadi va `zamonaviy` presetida mehmon ismining ustiga chiqib qoladi.
- [x] **T-023 qabul qilindi** (Opus security review, 2026-10-16). `origin/main` = `6736b20`.
  - Hisobotga ko'ra 104 ta test; verify PASSED.
  - Tekshirilganlar:
    - IP xesh HMAC-SHA256 bilan (`ip:invitationId`); Production'da kalit majburiy;
    - edit token 32 bayt, faqat SHA-256 xeshi saqlanadi;
    - public endpoint'lar `[Consumes("application/json")]` (boshqa turdagi so'rovga 415);
    - CSV: UTF-8 BOM + formula escape;
    - deadline: Toshkent vaqti bilan shu kunning oxirigacha.
  - AI izi yo'q.
  - Kichik follow-up T-024 §0a ga qo'shildi: CSV escape tab va CR belgilarini ham qamrasin; `+998…` telefon raqamlari escape qilinmasin.
- [x] **T-024 qabul qilindi** (Opus security review, 2026-10-16). `origin/main`: `ea5f664` (CSV follow-up) va `7cb2971`.
  - Hisobotga ko'ra 146 ta test, 0 ta skip (ffmpeg o'rnatilgan); verify PASSED.
  - Tekshirilganlar:
    - ffmpeg/ffprobe `ArgumentList` bilan chaqiriladi;
    - transcode timeout'da jarayon daraxti kill qilinadi; parallel job'lar soni 2 tagacha (`SemaphoreSlim(2)`);
    - blob kaliti qat'iy regex bilan tekshiriladi va `GetFullPath` root ichida qolishi kerak;
    - `/media` javoblari: `nosniff`, `immutable`, Range qo'llanadi.
  - AI izi yo'q.
  - Kichik follow-up'lar (T-040 ga):
    - ffprobe timeout'ida ham jarayon kill qilinsin;
    - `Media:FfmpegPath` config override qo'shilsin;
    - Docker image'da ffmpeg bo'lsin, konteynerdan tashqi tarmoqqa chiqib bo'lmasin.
- [x] **T-014 qabul qilindi** (Opus review, 2026-10-16). `origin/main`: `e0bb119` (muhr tuzatildi) va `e79fc35`.
  - Kit testlari: 351/351 (hisobot).
  - Muhr endi "A·M" ko'rinishida, bir qatorda, matnga tegmaydi (4 ta cover ko'rib chiqildi).
  - RSVP va tilaklar formasi ishlaydi; foydalanuvchi matni uchun `v-html` ishlatilmagan.
  - AI izi yo'q.
  - Polish follow-up'lar T-030 §0a ga qo'shildi:
    - skrinshotlarda xira "sharpa" matn bor;
    - forma label'lari bir xil tekislanmagan;
    - tilak kartochkasida sana chetdan chiqib ketadi;
    - overflow guard qo'shilsin.
- [x] T-040 (deploy fayllari + runbook; VPS buyruqlarini faqat Oybek ishga tushiradi) prompti yozildi. T-024 follow-up'lari shu task'ning §1 ida.
- [x] **T-030 qabul qilindi, bitta istisno bilan** (Opus review, 2026-10-16). `origin/main`: `0f53aa8` (T-014 polish) va `3546fd2`.
  - Hisobotga ko'ra 378 ta test; verify PASSED.
  - Tekshirilganlar:
    - `to` kesh kalitidan olib tashlanadi, mehmon ismi faqat client tomonda (`onMounted`) qo'yiladi, shuning uchun bir mehmonning ismi boshqasiga kesh orqali o'tib ketmaydi;
    - `.ics` RFC 5545 bo'yicha;
    - CSP va xavfsizlik header'lari;
    - 404/410/301/503 sahifalari.
  - T-014 polish: forma va tilak kartochkalari tuzatildi (skrinshotda ko'rildi).
  - AI izi yo'q.
  - **Muammo:** statik per-preset OG rasmlarga namunadagi ismlar yozilib qolgan, shuning uchun har bir taklifnoma Telegram'da "Jasur va Dilnoza" bo'lib ko'rinadi. Tuzatish uchun **T-030a** yozildi: har bir taklifnomaning OG rasmi uning o'z hujjatidan chiziladi (`@napi-rs/canvas`), glyph testi bilan.
  - T-040 review'ida tekshiriladi: Nginx `proxy_cache_key` ga `to` kirmasligi kerak.
- [x] **T-040 qabul qilindi, tuzatish bilan** (Opus review, 2026-10-16). `origin/main`: `cc06084` (ffmpeg follow-up'lari) va `b17c3e1`.
  - To'g'ri qilinganlar:
    - portlar faqat `127.0.0.1` ga bog'langan; DB porti tashqariga chiqmaydi;
    - `internal: true` tarmog'i, memory limit'lar, watchtower o'chirilgan;
    - konteynerlar root bo'lmagan foydalanuvchi bilan ishlaydi;
    - migratsiya alohida `--migrate` qadamida;
    - secret'lar git'da yo'q (faqat `.example` fayllar);
    - `nginx -t` o'tdi; lokal smoke test o'tdi.
  - AI izi yo'q.
  - **Real deploy'da sinadigan muammolar → T-040a:**
    1. Nginx Docker volume papkasini (`/var/lib/docker/volumes`, root 700) o'qiy olmaydi, shuning uchun musiqa ishlamaydi. Yechim: `/media` API orqali proxy qilinadi.
    2. Compose'da `name:` yo'q, shuning uchun runbook'dagi qo'lda yoziladigan buyruqlar boshqa loyihaga tegadi.
    3. Nginx kesh kaliti `?to=` ni ham o'z ichiga oladi.
    4. `location` ichidagi `add_header` server darajasidagi HSTS'ni o'chirib yuboradi.
  - VPS buyruqlari T-040a tugagandan keyin bajariladi; ro'yxat o'sha hisobotda bo'ladi.
- [x] **T-040a qabul qilindi** (Opus review, 2026-10-16). `origin/main` = `2a74912`.
  - Hisobotga ko'ra Nginx proxy orqali ham 206 javob olingan.
  - Tekshirilganlar:
    - `/media` API orqali proxy qilinadi;
    - `name: taklifnoma`;
    - `proxy_cache_key` ga `to` kirmaydi;
    - xavfsizlik header'lari bitta `include` fayldan.
  - **Opus review tuzatishi (o'zim qildim):** Gemini header fayli `/etc/nginx/conf.d/` ga o'rnatilishini yozgan edi. U papka http darajasida **barcha saytlarga** (iBOS ham) qo'llanadi. Fayl `/etc/nginx/snippets/` ga ko'chirildi. `26bd71b fix(deploy): install nginx security headers as a snippet`, verify PASSED.
  - VPS buyruqlari ro'yxati: `tasks/reports/T-040a.md` §3 (yo'li tuzatilgan).
  - Repo private, shuning uchun `git clone` dan oldin VPS'da read-only deploy key kerak.
- [ ] **T-030a qabul qilinmadi** (Opus review, 2026-10-16). Kod `main`da (`ee65d4d`).
  - Ishlayotgan qismlar: dinamik OG route, soxta ismli statik rasmlar o'chirildi, LRU kesh, header'lar.
  - Blok 1: kirill matni butunlay "NO GLYPH" tofu bo'lib chiqadi (`og-cyrillic.jpg`). Ehtimoliy sabab: bir xil family nomi bilan 4 ta subset ro'yxatdan o'tkazilgan.
  - Blok 1 (davomi): glif testi faqat kenglik > 0 ni tekshiradi, shuning uchun tofu bo'lsa ham o'tib ketadi.
  - Blok 2: yuqoridagi yorliq va asosiy qator bir xil (tadbir sarlavhasi); ismlar chiqmaydi. ASCII `'` ham qolgan.
  - Tuzatish uchun **T-030b** yozildi.
- [x] T-051 (editor yadrosi: Pinia+immer patch-undo, autosave If-Match/409/oflayn IndexedDB, canvas, bo'limlar ro'yxati) prompti yozildi.

## ⏸ PAUZA — 2026-10-17 (session-limit; Oybek buyrug'i bilan)

**Qabul qilingan tasklar:**
- T-012, T-013/T-013a, T-014, T-020, T-021, T-022, T-023, T-024 va T-030 — ✅.
- T-040 ✅, T-040a ✅. Opus o'zi `26bd71b` bilan tuzatdi: header'lar `snippets/` ga.
- T-030a ❌ → T-030b ga topshirildi.

**Hozir yarimta qolgan ish — T-030b (OG rasm: kirill tofu va matn bloklari):**
- `code/` branch `task/T-030b-og-glyphs` da, **commit qilinmagan** o'zgarishlar bor:
  - `og-renderer.ts`, `og-renderer.test.ts`, `kit/src/og.ts`, `apps/public/package.json`, `pnpm-lock.yaml`.
- Workspace'da `tasks/reports/img/T-030a/*` ham yarim qayta generatsiya qilingan; ular **commit qilinmagan**. Bu Gemini'ning tugallanmagan ishi.
- Davom ettirish: Gemini'ga T-030b ni shu branch'dan davom ettirishni ayting ("do NOT switch to main, continue on task/T-030b-og-glyphs, finish §1–§6"). Keyin Opus review: `og-cyrillic.jpg` da tofu bo'lmasligi shart.

**Navbat (hammasining prompti tayyor):**
- frontend: T-030b → T-050 (studio shell) → T-051 (editor yadrosi) → T-052…T-055 (promptlari hali yozilmagan);
- backend: hozircha bo'sh.

**VPS deploy:**
- buyruqlar `tasks/reports/T-040a.md` §3 da;
- avval GitHub'da read-only deploy key qo'shiladi;
- buyruqlarni Oybekning o'zi ishga tushiradi, T-050 dan keyin qilish tavsiya etiladi.

**Muddat (§22.1):** E1 (editor tayyor) ~28-okt. Taklifnomalar 20-noyabrda yuboriladi.

## ▶ Davom — 2026-10-19
- [x] **T-030a + T-030b qabul qilindi** (Opus review). `origin/main` = `53517bd`.
  - Kirill tofu xatosi tuzatildi: har bir subset alohida alias bilan ro'yxatdan o'tkaziladi, canvas'da alias'lar fallback ro'yxati sifatida beriladi.
  - Glif testi endi `.notdef` bilan pixel-diff qiladi, 7 ta shriftning hammasida.
  - OG rasm: tepada tadbir turi, o'rtada ismlar ("Anvar & Laylo"); `ʻ` to'g'ri; kirill rasmi toza. Rasmlar ko'rib chiqildi.
  - AI izi yo'q.
- Keyingi qadam: frontend'da T-050 (studio shell), keyin T-051. T-052…T-055 promptlari yoziladi.
- [x] T-025 (draft preview link + Telegram bildirishnoma) prompti yozildi — backend treki uchun.
- [x] T-052 (inspector: tadbir/joy/xarita-link parser/RSVP + registrdan avtomatik forma) prompti yozildi.
- [x] T-053 (tema paneli: preset/rang+kontrast/shrift/ornament; musiqa paneli: upload progress, startAt/volume/loop) prompti yozildi.
- [x] T-054 (publish oynasi, ulashish+QR+shaxsiy havolalar, draft sahifa, JSON rejimi) va T-055 (RSVP ro'yxati, tilaklar moderatsiyasi, Telegram sozlamasi) promptlari yozildi. Endi E1 gacha bo'lgan barcha promptlar tayyor.
