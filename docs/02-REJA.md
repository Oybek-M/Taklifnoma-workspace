# Bosh reja: elektron taklifnoma generatori

> **Holat:** asosiy qarorlar **tasdiqlangan** (2026-10-14). Qarorlar ro'yxati 24-bo'limda.
> **Asos:** [01-TADQIQOT-XULOSA.md](01-TADQIQOT-XULOSA.md) va `research/` (7 yo'nalish, 372 manba).
> **Holat va ochiq savollar:** [00-HOLAT.md](00-HOLAT.md).
> **Nom:** Taklifnoma (brend va repo nomi shu bo'lib qoladi).
> **Domen (hozircha):** `taklif.2007.uz`.

## Mundarija

1. Maqsad va muvaffaqiyat mezonlari
2. Doira
3. Arxitektura
4. Texnologiyalar (stack)
5. Repo tuzilmasi
6. Domenlar va xavfsizlik chegaralari
7. Ma'lumotlar bazasi
8. Taklifnoma hujjati (JSON modeli)
9. Konstruktor (editor)
10. Bo'limlar katalogi
11. Mehmon sahifasi (public)
12. Platforma: auth, rollar, premium, slug, media, musiqa
13. Dashboardlar
14. Analitika va audit
15. Tillar, shriftlar, matn
16. Xavfsizlik va suiiste'mol
17. Performance
18. Deploy va ops
19. Testlar
20. Open-source tayyorgarligi
21. AI bilan ishlash tartibi
22. Bosqichlar va muddatlar
23. Xavflar
24. Qarorlar jurnali (ADR)

---

## 1. Maqsad va muvaffaqiyat mezonlari

**Mahsulot:** har qanday marosim uchun O'zbekistondagi eng chiroyli va eng qulay e-taklifnoma konstruktori. Foydalanuvchi telefondan ham, kompyuterdan ham bir necha daqiqada professional taklifnoma yasaydi va Telegram orqali ulashadi.

**Muvaffaqiyat mezonlari:**

1. Akamning to'y taklifnomasi **generator orqali** yasaladi (hard-code qilinmaydi) va mehmonlarga o'z vaqtida yuboriladi.
2. Telegram va WhatsApp'da link preview to'g'ri chiqadi: ismlar, sana va rasm ko'rinadi.
3. O'rtacha Android telefonda, 4G'da sahifa 2.5 soniyadan tez ochiladi. 320 px dan 1920 px gacha bo'lgan har qanday ekranda gorizontal scroll bo'lmaydi.
4. Yangi foydalanuvchi ro'yxatdan o'tib, 3–5 daqiqada birinchi taklifnomasini publish qila oladi (telefondan ham).
5. Super-admin har bir harakatni (kim, nima qildi, qachon, qayerdan) ko'radi va istalgan taklifnomani boshqara oladi.
6. Repo istalgan payt public qilishga tayyor turadi: secret yo'q, litsenziyalar toza.

## 2. Doira

**v1 (to'ygacha):**
- Ro'yxatdan o'tish va kirish (email+parol, Google, Telegram).
- Gibrid konstruktor: bo'limlar, variantlar, temalar, Custom bo'lim.
- Shablonlar va marosim presetlari.
- Musiqa: kutubxonadan yoki o'zi yuklagan fayl.
- Publish: random slug yoki vanity slug.
- Mehmon sahifasi: cover, RSVP, tilaklar, xarita, kalendar.
- **Auditoriya guruhlari:** bitta taklifnomaning bir nechta "versiyasi". Har bir guruh faqat o'ziga tegishli tadbirlarni ko'radi va o'z linkini oladi (11.1-bo'lim).
- Yaratuvchi dashboardi va super-admin paneli.
- Audit log va analitika.
- 4 til: uz-Latn, uz-Cyrl, ru, en.

**Keyin (v1.5 / v2):**
- "Poster bo'limi" — elementlarni erkin joylashtirish.
- Stickerlar va ornamentlar.
- To'lovlar: Payme, Click, Uzum.
- SMS OTP.
- Rasm yoki Story sifatida eksport.
- AI orqali qoralama yasash.
- Shablon marketplace va dizayner roli.
- Custom domen.
- QR orqali check-in.

**Kirmaydi:**
- Canva'dagi kabi butun sahifani erkin canvas qilish (faqat cheklangan "Poster bo'limi" bo'ladi).
- Bosma (print) xizmati.
- Video montaj.
- To'lovni o'zimiz qayta ishlash (faqat provayderlar orqali).

## 3. Arxitektura

Asosiy tamoyil: **"Nuxt chizadi, .NET hal qiladi."**

```
                    ┌──────────── Nginx (VPS, iBOS bilan umumiy) ────────────┐
Mehmon ──────────►  PUBLIC_HOST   /, /<slug>      ──► Nuxt public (SSR, Node 24) ──┐
                    PUBLIC_HOST   /api/public/*   ──────────────────────────────┐  │
                    MEDIA_HOST    /media/*        ──► disk (statik, cookie'siz)  │  │
                                                                                 ▼  ▼
Yaratuvchi/Admin ►  STUDIO_HOST   /               ──► Nuxt studio (SPA, statik)   .NET 10 API ──► PostgreSQL 18
                    STUDIO_HOST   /api/*          ──────────────────────────────►  (localhost)  ──► disk, libvips, ffmpeg
```

**Tamoyillar:**

1. **Yagona renderer.** `packages/kit` ichidagi bitta Vue komponentlar to'plami ham editor canvas'ida, ham public sahifada ishlatiladi. Har bir blokni ikki marta yozmaymiz.
2. **Hujjat = versiyalangan JSON.** Draft avtomatik saqlanadi. Publish draftdan **o'zgarmas** snapshot yaratadi. Eski publish qilingan versiyalar har doim ochiladigan bo'lib qoladi.
3. **Public sahifalar server tomonda render qilinadi** (OG teglar bilan) va keshlanadi: Nuxt `swr` va Nginx microcache. Link Telegram guruhlarga tashlanganda bir vaqtda kelgan yuzlab so'rovlarni kesh ko'taradi.
4. **Studio alohida origin'da ishlaydi.** Sessiya cookie'si faqat `STUDIO_HOST` da bo'ladi. Shu sababli taklifnoma kontentidagi XSS admin sessiyasini o'g'irlay olmaydi.
5. **Huquqlar data sifatida saqlanadi.** Premium yoki "do'st" bo'lish — kodga yozilgan rol emas, foydalanuvchiga berilgan entitlement.

**Asosiy oqimlar:**

- **Mehmon linkni ochadi.** Nginx keshi → Nuxt SSR → `GET /api/public/invitations/{slug}` (snapshot, ETag) → OG teglar bilan HTML → faqat interaktiv bo'limlar hydrate bo'ladi → `sendBeacon` orqali "view" hodisasi yuboriladi.
- **Autosave.** `PUT /api/invitations/{id}/draft` `If-Match: <revision>` sarlavhasi bilan yuboriladi. Konfliktda server 409 va o'z nusxasini qaytaradi.
- **Publish.** Sxema va qoidalar tekshiriladi → `invitation_versions` jadvaliga yozuv qo'shiladi (`kind=publish`) → `published_version_id` almashtiriladi → OG rasm yaratiladi → kesh tozalanadi → audit yoziladi.

## 4. Texnologiyalar (stack)

Versiyalar 2026-10-11 holatiga ko'ra (tadqiqot agenti npm va Microsoft sahifalaridan tekshirgan).

| Qatlam | Tanlov | Izoh |
|---|---|---|
| Backend | ASP.NET Core, **.NET 10 LTS** | .NET 8/9 ning supporti 2026-11-10 da tugaydi. .NET 10 2028-11 gacha qo'llab-quvvatlanadi |
| API uslubi | Controllers + Services + DTO | iBOS bilan bir xil, tanish uslub |
| DB | **PostgreSQL 18**, EF Core 10 + Npgsql | Hujjatlar JSONB'da, concurrency uchun `xmin` |
| Auth | ASP.NET Core Identity (cookie) + Google + Telegram OIDC | Passkey'lar keyin (.NET 10 da tayyor bor) |
| Frontend | **Nuxt 4** (Vue 3.5, Vite) | public = SSR, studio = `ssr:false` + `nuxt generate` |
| Studio UI | **Nuxt UI 4** (Reka UI + Tailwind 4) | MIT. Dashboard shabloni, Drawer, Editor, ColorPicker bor, `uz` locale ham bor |
| Renderer CSS | O'zimizning kit CSS'i (token'lar, container queries) | Public bundle'da UI kutubxona umuman bo'lmaydi |
| Holat | Pinia + immer | Undo/redo snapshot'lari arzonga tushadi |
| Sxema | **Zod 4** → JSON Schema → .NET'da JsonSchema.Net | Hujjat sxemasining yagona manbasi |
| Drag & drop | vue-draggable-plus (SortableJS) | O'z wrapper'imiz orqali ishlatiladi |
| Rich text | Tiptap 3 (faqat 2–3 maydonda) | HTML emas, ProseMirror JSON saqlanadi |
| Animatsiya | CSS + motion-v | GSAP ishlatilmaydi (litsenziya sababli) |
| i18n | @nuxtjs/i18n | uz-Latn (asosiy), uz-Cyrl, ru, en |
| Rasm | NetVips (libvips) | ImageSharp ishlatilmaydi (litsenziya va xotira muammosi) |
| Audio | ffmpeg (FFMpegCore orqali) | Transcode, loudness normalize |
| Mapping | Mapperly | AutoMapper 15+ ishlatilmaydi (litsenziya) |
| QR | QRCoder (.NET), qrcode (JS) | |
| Telegram | Telegram.Bot | RSVP xabarnomalari |
| Email | MailKit + SMTP provayder | Provayder tanlanadi (00-HOLAT, savol) |
| Fon ishlar | BackgroundService + Channel | Rejali ishlar uchun oddiy timer yoki Quartz.NET |
| Log | Serilog | |
| Test | xUnit + Testcontainers, Vitest, Playwright, axe-core, Lighthouse CI | |
| Infra | Docker Compose, host Nginx, GitHub Actions → GHCR | |
| Monorepo | pnpm workspaces | |

**Muqobil variant (B):** backend'ni ham Nuxt full-stack qilish (Nitro + Drizzle + Better Auth). `kit` va `studio` ikkala variantda bir xil bo'ladi. Shuning uchun .NET qismi kutilganidan sekin borsa, almashtirish arzon. Qayta baholash H1/H2 chegarasida qilinadi.

## 5. Repo tuzilmasi

Loyiha ikkita alohida git repo'dan iborat:

- **Workspace** — `Custom\Taklifnoma\`, private repo `Taklifnoma-workspace`. **Hech qachon public qilinmaydi.**
  - `docs/` — reja va tadqiqot;
  - `tasks/` — implementatsiya promptlari va hisobotlar;
  - `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`;
  - `tools/` — git hook'lar.

  Implementator sessiyalari shu papkadan boshlanadi.
- **Kod** — `Custom\Taklifnoma\code\`, repo `Taklifnoma` (hozir private, keyin public). Faqat mahsulot kodi. Unda AI izlari umuman bo'lmaydi (ADR-011).

```
code/
├─ apps/
│  ├─ api/                          # .NET 10 solution
│  │  ├─ src/Taklifnoma.Api/            # controllerlar, auth, middleware, OpenAPI
│  │  ├─ src/Taklifnoma.Application/    # servislar, DTO, validatsiya, Mapperly
│  │  ├─ src/Taklifnoma.Domain/         # entity, enum, domen qoidalari
│  │  ├─ src/Taklifnoma.Infrastructure/ # EF Core, storage, NetVips, ffmpeg, email, Telegram
│  │  └─ tests/                          # xUnit + Testcontainers (haqiqiy Postgres)
│  ├─ public/                       # Nuxt 4 SSR: landing + /<slug>
│  └─ studio/                       # Nuxt 4 SPA: editor, dashboard, super-admin
├─ packages/
│  ├─ kit/                          # renderer: bo'limlar, temalar, Zod sxema, registry, util'lar
│  ├─ api-client/                   # OpenAPI'dan generatsiya qilinadi (qo'lda tahrirlanmaydi)
│  └─ templates/                    # shablon JSON'lari + demo kontent (faqat litsenziyasi toza assetlar)
├─ deploy/                          # docker-compose.yml, nginx/*.conf, .env.example, skriptlar
├─ docs/                            # inglizcha texnik hujjatlar (arxitektura, ishga tushirish)
└─ .github/workflows/
```

## 6. Domenlar va xavfsizlik chegaralari

Barcha host nomlari `.env` faylida turadi: `PUBLIC_HOST`, `STUDIO_HOST`, `MEDIA_HOST`. Domenni almashtirish faqat konfiguratsiyani o'zgartirishni talab qiladi. Eski domen esa 301 redirect bilan yangisiga yo'naltiriladi.

| Host | Qiymat (2026-10-14 qarori) | Vazifasi | Cookie |
|---|---|---|---|
| PUBLIC | `taklif.2007.uz` | landing, `/<slug>`, `/api/public/*` | **yo'q** |
| STUDIO | `app.taklif.2007.uz` | studio SPA, `/api/*` | `__Host-` sessiya cookie'si |
| MEDIA | v1 da alohida host yo'q: `taklif.2007.uz/media/*` | rasm va audio | yo'q |

**DNS:** `taklif.2007.uz` va `app.taklif.2007.uz` uchun `109.199.108.248` ga qaragan A yozuvlari kerak. Hozir ular yo'q, Oybek qo'shadi. Alohida MEDIA_HOST keyinroq, CDN bilan birga qo'shilishi mumkin.

**Qoidalar:**
- .NET'da autentifikatsiya talab qiladigan endpoint guruhlari faqat `STUDIO_HOST` da ishlaydi (`RequireHost`). Public endpointlar faqat anonim so'rov qabul qiladi.
- Sessiya cookie'si: `__Host-tk_session`, `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/`, `Domain` atributi berilmaydi. O'zgartiruvchi so'rovlarda antiforgery header bo'ladi. Nginx ortida `ForwardedHeaders` va `KnownProxies` sozlanadi.
- Public sahifada qat'iy CSP bo'ladi, taklifnomalarga `noindex` qo'yiladi va foydalanuvchi HTML'i umuman ishlatilmaydi.
- Reserved slug'lar: `api, app, admin, login, signup, studio, assets, _nuxt, media, static, robots.txt, sitemap.xml, favicon.ico, .well-known, help, about, pricing, terms, privacy, report`, shuningdek brend so'zlari. Ro'yxat DB'da saqlanadi.
- Telegram crawler IP diapazonlari (`149.154.160.0/20`, `91.108.4.0/22`) rate limit yoki firewall bilan bloklanmaydi.

## 7. Ma'lumotlar bazasi

Barcha ID'lar UUIDv7. Soft delete `deleted_at` ustuni va global query filter orqali. Har bir jadvalda `created_at` va `updated_at`, kerakli joylarda `created_by` bor.

| Jadval | Asosiy ustunlar |
|---|---|
| `users` (Identity) | email (**null bo'lishi mumkin**, chunki Telegram email bermaydi), display_name, locale, avatar_asset_id, status (active/banned), last_login_at |
| `user_logins` (Identity) | provider, provider_key (UNIQUE): google, telegram |
| `roles`, `user_roles` | SuperAdmin, Admin, User |
| `plans` | code (free/premium/friend), name (i18n), entitlements JSONB, is_active |
| `user_plans` | user_id, plan_id, starts_at, expires_at, source (manual/promo/payment), granted_by, reason |
| `entitlement_overrides` | user_id, key, value JSONB, granted_by, reason, expires_at |
| `premium_requests` | user_id, kind (premium/vanity_slug), requested_slug, plan_id, message, receipt_asset_id, status, reviewed_by, review_note |
| `promo_codes`, `promo_redemptions` | code, plan_id, duration_days, max_redemptions, expires_at · user_id, redeemed_at |
| `invitations` | owner_id, slug (citext UNIQUE), slug_kind (random/vanity), title, ceremony_type, event_date, status, draft_doc JSONB, draft_revision, published_version_id, template_id, settings JSONB, expires_at |
| `invitation_versions` | invitation_id, doc JSONB, schema_version, kind (autosave/publish), created_by. Saqlash muddati: oxirgi 20 ta autosave + barcha publish'lar |
| `slug_history` | slug, invitation_id, retired_at, reserved_until (301 redirect va 90 kunlik karantin uchun) |
| `reserved_slugs` | slug, reason |
| `templates` | code, name (i18n), ceremony_types[], doc JSONB, thumbnail_asset_id, min_plan, status, author_id, license, sort |
| `media_assets` | owner_id, kind (image/audio), mime, bytes, sha256, width/height/duration, variants JSONB, license, status |
| `music_tracks` | title, artist, media_asset_id, license, source_url, proof, tags, is_active |
| `invitation_groups` | **Auditoriya guruhlari** (11.1): invitation_id, token (UNIQUE), name (faqat egasiga ko'rinadi), part_ids[], greeting (i18n), max_party, is_default, sort |
| `guests` | invitation_id, group_id, token (UNIQUE), display_name, max_party, opened_at, revoked |
| `rsvps` | invitation_id, guest_id?, name, attending (yes/no/maybe), party_size, parts JSONB, phone?, note, ip_hash |
| `wishes` | invitation_id, guest_id?, name, message, status (pending/approved/hidden), is_private |
| `invitation_events` | invitation_id, type, visitor_hash, guest_id?, device, os, browser, referrer_class, created_at |
| `daily_stats` | invitation_id, date, views, uniques, rsvp_yes/no, ... (kunlik rollup) |
| `audit_events` | actor_id, on_behalf_of, action, resource_type/id, outcome, ip, user_agent, before/after JSONB, request_id (**faqat qo'shiladi**, o'zgartirilmaydi) |
| `abuse_reports` | invitation_id, reason, details, reporter_ip_hash, status, handled_by |
| `telegram_links` | user_id / invitation_id, chat_id, link_token |
| `site_settings` | key, value JSONB |

## 8. Taklifnoma hujjati (JSON modeli)

**Asosiy g'oya:** faktlar (`event`) va dizayn (`theme`, `sections`) alohida saqlanadi. Shablon almashtirilsa ham ma'lumot yo'qolmaydi. Bitta faktdan countdown, dastur, xarita, OG teglar va `.ics` fayl birdaniga foydalanadi.

```jsonc
{
  "schemaVersion": 1,
  "kind": "nikoh",                        // nikoh | fotiha | qiz_oshi | nahor_oshi | beshik | sunnat | muchal | yubiley | birthday | custom
  "locales": ["uz-Latn", "ru"],           // taklifnoma tillari (mehmon almashtira oladi)
  "defaultLocale": "uz-Latn",
  "event": {                              // FAKTLAR
    "title":  { "uz-Latn": "Nikoh to'yi", "ru": "Свадьба" },
    "people": [ { "role": "groom", "name": "Aziz" }, { "role": "bride", "name": "Malika" } ],
    "hosts":  [ { "side": "groom", "label": { "uz-Latn": "Aliyevlar oilasi" } },
                { "side": "bride", "label": { "uz-Latn": "Karimovlar oilasi" } } ],
    "parts": [ {
      "id": "p1",
      "label": { "uz-Latn": "Nahor oshi" },
      "start": "2026-11-21T06:00:00+05:00", "end": null,
      "venue": { "name": "...", "address": "...", "landmark": "...",   // mo'ljal
                 "geo": { "lat": 40.78, "lon": 72.34 },
                 "links": { "yandex": null, "google": null, "twogis": null } }
    } ],                                  // qaysi guruh qaysi tadbirni ko'rishi DB'da (invitation_groups)
    "contacts": [ { "label": { "uz-Latn": "Kuyov tomoni" }, "phone": "+998..." } ],
    "rsvp": { "enabled": true, "deadline": "2026-11-15", "maxParty": 4, "perPart": true, "questions": [] }
  },
  "theme": {                              // DIZAYN
    "preset": "andijon-oltin",
    "colors": { "bg": "#FBF7F0", "surface": "#FFFFFF", "text": "#2B2118",
                "muted": "#7A6A58", "primary": "#B08A3E", "onPrimary": "#FFFFFF" },
    "fonts":  { "display": "cormorant-garamond", "script": "...", "body": "montserrat" },
    "scale":  { "type": "md", "space": "md", "radius": "sm" },
    "motion": "gentle",                   // off | gentle | lively
    "ornament": "islimi-1"
  },
  "cover": { "style": "envelope", "buttonText": { "uz-Latn": "Taklifnomani ochish" } },
  "music": { "source": "library", "trackId": "trk_...", "startAt": 0, "volume": 0.7, "loop": true },
  "sections": [
    { "id": "s1", "type": "hero", "variant": "photo-arch", "visible": true,
      "props": { "photo": { "assetId": "ast_...", "focal": [0.5, 0.4], "alt": "" },
                 "title": "{people.groom} & {people.bride}" },
      "style": { "bg": { "kind": "token", "token": "bg" }, "pad": "lg", "align": "center", "anim": "fade-up" } },
    { "id": "s2", "type": "countdown", "variant": "boxes", "visible": true, "props": { "partId": "p1" } },
    { "id": "s9", "type": "custom", "variant": "stack", "visible": true,
      "blocks": [ { "id": "b1", "type": "heading", "props": { "text": { "uz-Latn": "..." } } } ] }
  ],
  "seo": { "ogTitle": null, "ogDescription": null, "ogImageAssetId": null }
}
```

**Qoidalar:**
- Matnli maydonlar til xaritasi (`{ "uz-Latn": "...", "ru": "..." }`) ko'rinishida saqlanadi. `uz-Cyrl` qiymati bo'lmasa, `uz-Latn` dan avtomatik transliteratsiya qilinadi. Foydalanuvchi uni qo'lda tuzatishi mumkin.
- Bog'lamalar (binding) faqat oq ro'yxatdagilar bo'ladi: `{people.groom}`, `{part.p1.start|date}`, `{guest}` va hokazo. Skript yoki ifoda yozib bo'lmaydi.
- Cheklovlar: hujjat hajmi ≤256 KB, bo'limlar ≤40 ta, ichma-ichlik faqat bo'lim → blok darajasigacha. Media ID'larining egasi serverda tekshiriladi. URL sxemalari faqat `https`, `tel`, `mailto`, `tg`.
- `schemaVersion` va migratsiyalar sof funksiyalar sifatida yoziladi va render paytida qo'llanadi. Eski publish'lar buzilmasligi uchun "golden" hujjat testlari bo'ladi.
- `slug`, egasi, plan, status va revision hujjat ichida emas, DB ustunlarida turadi.

## 9. Konstruktor (editor)

### 9.1 Gibrid "erkinlik zinapoyasi"

| Daraja | Nima beradi | Bosqich |
|---|---|---|
| L1 | Wizard + shablon: 3 daqiqada tayyor natija | v1 |
| L2 | Tema: preset, "bitta rang tanlang — palitra avtomatik chiqadi", shrift juftligi, ornament, animatsiya darajasi | v1 |
| L3 | Bo'limlar: qo'shish, o'chirish, tartibini o'zgartirish, yashirish, variant tanlash, maydonlarni tahrirlash | v1 |
| L4 | Bo'lim stili (fon: rang/rasm/naqsh, overlay, padding, tekislash, animatsiya, ajratgich) + **Custom bo'lim** (sarlavha, matn, rasm, tugma, ajratgich, bo'shliq, 2 ustun, video bloklaridan iborat stack) | v1 |
| L5 | **Poster bo'limi**: qat'iy nisbatli artboard. Qatlamlar `%` da joylashadi va `cqw` bilan masshtablanadi. DOM'da render qilinadi, shuning uchun editor va public natija bir xil bo'ladi. 3x3 anchor'li stickerlar | v1.5 / v2 |
| Owner | Super-admin uchun "JSON rejimi": hujjatni to'g'ridan-to'g'ri tahrirlash (sxema bilan tekshiriladi) | v1 |

### 9.2 Bo'limlar registri

```ts
defineSection({
  type: 'venue',
  label: { 'uz-Latn': 'Manzil', 'uz-Cyrl': 'Манзил', ru: 'Место', en: 'Venue' },
  category: 'event', icon: 'i-lucide-map-pin', limit: 3,
  variants: ['card', 'split', 'minimal'],
  fields: [
    { key: 'partIds', type: 'part-multiselect' },
    { key: 'showMapButtons', type: 'switch', default: true },
  ],
  styleOptions: ['bg', 'pad', 'align', 'anim'],
  defaults: { /* ... */ }, presets: [ /* ... */ ],
  component: () => import('./VenueSection.vue'),
  migrate: { 2: (props) => props },
})
```

Inspector formasi, "bo'lim qo'shish" oynasi va server validatsiyasi shu bitta ta'rifdan hosil qilinadi.

**Maydon turlari:** `text`, `textarea`, `localized-text`, `richtext-lite`, `number`, `select`, `switch`, `color-token`, `font-role`, `image` (asset + focal point + alt), `gallery`, `datetime`, `part-picker`, `location` (geo + manzil + linklar), `list` (repeater), `link`, `ornament`.

### 9.3 Editor UX

- **Desktop:** 3 panel. Chapda bo'limlar ro'yxati (drag handle bilan), o'rtada jonli canvas (device toggle: 360/390/430/768/1280), o'ngda inspector. Inline matn tahriri, klaviatura yorliqlari, undo/redo.
- **Mobil:** to'liq ekranli preview, pastda tab bar (Bo'limlar | Stil | Musiqa | Ko'rish | Publish). Har bir tahrir bottom sheet'da ochiladi (snap point'lar, pastga tortib yopish). Teginish nishonlari kamida 44 px. Klaviatura maydonni yopib qo'ymasligi uchun `visualViewport` hisobga olinadi. Tartibni drag yoki ↑/↓ tugmalari bilan o'zgartirish mumkin.
- **Matn:** desktop'da `contenteditable="plaintext-only"` ishlatiladi (brauzer qo'llashini tekshirish kerak). Mobilda matn bottom sheet'dagi input orqali tahrirlanadi. Xom HTML umuman yo'q.
- **Holat:** Pinia + immer. Undo tarixi semantik commit'lardan iborat: ketma-ket yozish ~500 ms ichida birlashtiriladi, tarix 100 qadamgacha saqlanadi.
- **Autosave:** 1–2 s debounce. `pagehide` va `visibilitychange` hodisalarida `fetch keepalive` bilan saqlanadi. Internet uzilsa, o'zgarishlar IndexedDB'da (idb-keyval) kutib turadi. `If-Match` → 409 bo'lsa, konflikt oynasi chiqadi. "Saqlandi" holati doim ko'rinib turadi.
- **Preview:** canvas tezkor ko'rinish beradi (iframe'siz, container width orqali). "Haqiqiy ko'rinish" tugmasi draft token bilan public app'da ochiladi. "Telefonimda ko'rish" uchun QR kod chiqadi.
- **Shablon almashtirish:** `applyTemplate(keepFacts)` — tema va bo'limlar almashadi, `event` faktlari saqlanib qoladi.
- **Wizard:** marosim turi → ismlar, sana, tadbirlar, joy → rasmlar → shablon → musiqa → publish. Maqsad: 3 daqiqada chiroyli natija.
- **Tema:** 10–12 ta preset (v1 da 4–6 ta). "Accent → palitra" funksiyasi culori orqali OKLCH'da ishlaydi va WCAG kontrastini avtomatik tekshiradi. Shrift juftliklari tanlangan ro'yxatdan olinadi (15-bo'limga qarang).

## 10. Bo'limlar katalogi

| Tur | Vazifasi | Bosqich |
|---|---|---|
| `cover` | Konvert, parda yoki oddiy cover. Mehmonga murojaat, ismlar va sana ko'rinadi. Bosilganda **musiqa boshlanadi** | H1 |
| `hero` | Ismlar, sana, rasm, ornament | H1 |
| `bismillah` | Ixtiyoriy arabcha sarlavha yoki duo (SVG yoki arab shrifti, `dir=rtl`) | H1 |
| `invitation-text` | Marosimga mos tayyor matn: salom, murojaat, hurmat formulasi, "X oilasi" | H1 |
| `families` | Kuyov va kelin tomonlari, ota-onalar | H1 |
| `countdown` | Teskari sanoq (faqat ekranda ko'rinib turganda yangilanadi) | H1 |
| `program` | Ko'p tadbirli dastur (nahor oshi, nikoh, kechki to'y...) | H1 |
| `venue` | Manzil, mo'ljal, telefon. Yandex, 2GIS, Google tugmalari va "Kalendarga qo'shish" | H1 |
| `gallery` | Grid yoki slider, lightbox | H1 |
| `rsvp` | Keladi/kelmaydi, odamlar soni, tadbirlar bo'yicha, izoh. "Javobni o'zgartirish" imkoni | H1 |
| `wishes` | Tilaklar devori (moderatsiya bilan, "faqat egalariga" rejimi) | H1 |
| `contacts` | Bosib qo'ng'iroq qilish, Telegram | H1 |
| `share` | Telegram, WhatsApp, linkni nusxalash, QR | H1 |
| `footer` | Rahmat matni. Bepul tarifda "made with <brend>" yozuvi | H1 |
| `custom` | Bloklar stack'i (L4) | H3 |
| `love-story` | Timeline | H3 |
| `video` | YouTube facade (bosilgandan keyin yuklanadi) | H3 |
| `dress-code` | Rang palitrasi va izoh | H3 |
| `gift` | To'yona kartasi (nusxalash tugmasi, "raqam ochiq ko'rinadi" degan ogohlantirish bilan) | H3 |
| `poster` | Erkin joylashuv (L5) | v2 |

Musiqa va tema bo'lim emas — ular butun hujjatga tegishli.

## 11. Mehmon sahifasi (public)

- **Cover:** animatsiya 1.5–2.5 s davom etadi va bosib o'tkazib yuborish mumkin. Ismlar va sana darhol ko'rinadi. Paperless Post'ning 9 soniyalik intro xatosini takrorlamaymiz. `prefers-reduced-motion` uchun faqat fade varianti bo'ladi.
- **Musiqa:** bitta `<audio>` elementi (Web Audio emas, chunki iOS'da silent switch uni o'chiradi), `loop`, cover bosilguncha `preload="none"`. `play()` **click handler ichida sinxron** chaqiriladi, oldidan `await` yoki `setTimeout` bo'lmaydi. Ijro rad etilsa, suzuvchi "▶" tugmasi chiqadi. Doimiy pauza/ovoz tugmasi bor (WCAG 1.4.2). `visibilitychange` hodisasida pauza qilinadi va qayta davom ettirish taklif etiladi. Fayl hajmi ~3 MB, 96–128 kbps. Nginx Range so'rovlarini qo'llaydi.
- **Murojaat:** `?to=Ism` — escape qilinadi, ≤40 belgi, faqat kosmetik vazifa bajaradi. `?g=<token>` (H4) — server mehmonning ismi, guruhi, ko'rinadigan tadbirlari va RSVP'ni oldindan to'ldirish ma'lumotini qaytaradi. Mehmon ma'lumoti `og:url` va `og:title` ga kirmaydi.
- **Til:** almashtirgich (`?lang=`), tanlov eslab qolinadi. `<html lang>` har bir til uchun to'g'ri qo'yiladi.
- **Xaritalar** (koordinatalardan generatsiya qilinadi; koordinatalar tartibi har xil, **haqiqiy qurilmalarda test qilinadi**):
  - Yandex pin: `https://yandex.uz/maps/?pt={lon},{lat}&z=17&l=map` (`.uz` domeni hali tekshirilmagan, zaxira — `yandex.ru`)
  - Yandex marshrut: `https://yandex.uz/maps/?rtext=~{lat},{lon}&rtt=auto`
  - Google: `https://www.google.com/maps/dir/?api=1&destination={lat},{lon}`
  - 2GIS: `dgis://2gis.ru/routeSearch/rsType/car/to/{lon},{lat}`, zaxira sifatida egasi qo'ygan 2GIS linki
  - Editor'da xaritadan joy tanlash (Leaflet/OSM) yoki "Yandex/Google/2GIS linkini qo'ying — o'zimiz o'qib olamiz" varianti
- **Kalendar:** har bir tadbir uchun Google linki (`action=TEMPLATE`, `ctz=Asia/Tashkent`) va serverda generatsiya qilingan `.ics` fayl (`TZID=Asia/Tashkent`, barqaror UID). Vaqt keyin o'zgartirilsa, "yangilangan: <sana>" banneri chiqadi.
- **RSVP va tilaklar:** mehmonga akkaunt kerak emas. Rate limit, honeypot, ixtiyoriy Turnstile. Kelmaydigan mehmon ham tilak qoldira oladi. RSVP yuborilganda konfetti (js-confetti) — ixtiyoriy.
- **Tadbirdan keyingi rejim:** `event_date + 1` dan boshlab rahmat matni, tilaklar arxivi va ixtiyoriy foto albom ko'rsatiladi. URL o'zgarmaydi.
- **Meta:** SSR'da `useSeoMeta`. og:image 1200x630 JPEG (<200 KB). URL'ga versiya qo'shiladi: `?v=<hash>`. `noindex`. Har sahifada "Shikoyat qilish" linki bo'ladi.
- **Zaxira:** akamning taklifnomasi uchun statik HTML nusxa diskda saqlanadi. Ilova ishlamay qolsa, Nginx shu nusxani beradi.

### 11.1 Auditoriya guruhlari ("bitta taklifnoma — bir nechta versiya")

Oybekning talabi (2026-10-14): bitta taklifnoma tayyorlanadi, har bir odamga esa u qatnashadigan tadbirlarga mos link yuboriladi.

- **Guruh** quyidagilardan iborat:
  - nom, faqat egasiga ko'rinadi ("Erkaklar", "Ayollar", "Hamkasblar");
  - ko'rinadigan tadbirlar ro'yxati (`part_ids`);
  - ixtiyoriy murojaat matni ("Hurmatli hamkasblar");
  - RSVP'da maksimal odam soni;
  - tasodifiy **token**.
- **Link:** `taklif.2007.uz/<slug>?g=<token>`. Token 8 belgidan iborat va uni taxmin qilib bo'lmaydi, shuning uchun mehmon URL'ni o'zgartirib boshqa guruhning tadbirlarini topa olmaydi.
- **Tokensiz link** standart guruhni (`is_default`) ko'rsatadi. Qaysi tadbirlar unda ko'rinishini egasi tanlaydi, masalan "faqat kechki to'y".
- **Filtrlash serverda bo'ladi (muhim):**
  - Public API faqat guruhga ruxsat etilgan tadbirlarni qaytaradi. Yashirin tadbirlar na HTML'ga, na JSON'ga tushadi.
  - Yashirin tadbirga bog'langan bo'limlar avtomatik yashiriladi.
  - Countdown birinchi ko'rinadigan tadbirni ko'rsatadi, RSVP esa faqat ko'rinadigan tadbirlarni so'raydi.
- **Kesh kaliti:** `slug + versiya + guruh`.
- **Shaxsiy linklar (H4):** har bir mehmon biror guruhga tegishli bo'ladi, shu guruhning tadbirlarini ko'radi va o'z ismi bilan murojaat oladi (`?g=<mehmon tokeni>`).
- **Editor (H3):** "Guruhlar" paneli. Unda guruh yaratiladi, tadbirlar belgilanadi, link nusxalanadi yoki Telegram/WhatsApp orqali yuboriladi, har bir guruh uchun QR kod olinadi.
- **Akamning to'yi (H1):** guruhlar JSON import orqali yaratiladi. Masalan:
  - "Erkaklar": nahor oshi + nikoh + kechki to'y;
  - "Ayollar": qiz oshi + kechki to'y;
  - "Hamkasblar": faqat kechki to'y.
- **Saqlanishi:** guruhlar hujjatda emas, DB'da turadi. O'zgarishlar darhol kuchga kiradi, qayta publish qilish shart emas. Agar guruh mavjud bo'lmagan tadbirga ishora qilsa, u tadbir e'tiborsiz qoldiriladi.

## 12. Platforma

### 12.1 Auth

- **Email+parol:** ASP.NET Core Identity. Email tasdiqlash (publish qilishdan oldin majburiy), parolni tiklash, lockout.
- **Google:** `AddGoogle` orqali.
- **Telegram:** Telegram Login hozir **OIDC** asosida ishlaydi (oauth.telegram.org, Authorization Code + PKCE, JWKS; eski widget arxivlangan — tadqiqot ma'lumoti, implementatsiyada qayta tekshiriladi). Umumiy `AddOpenIdConnect` ishlatiladi, `GetClaimsFromUserInfoEndpoint=false`. `iss`, `aud`, `exp` va `nonce` o'zimiz tekshiramiz. Allowed URL'lar BotFather'da ro'yxatga olinadi. Localhost ishlamaydi, shuning uchun dev uchun tunnel yoki staging domen kerak. Telegram email bermaydi.
- **Akkauntlarni bog'lash:** email mos kelgani uchun hech qachon avtomatik bog'lanmaydi (akkaunt o'g'irlashning klassik yo'li). Foydalanuvchi avval mavjud akkauntiga kirgan bo'lishi kerak.
- **Adminlar:** SuperAdmin va Admin uchun 2FA (TOTP) majburiy. Passkey'lar keyin qo'shiladi.
- **SMS OTP (keyin):** `ISmsSender` interfeysi orqali. Eskiz faqat yuridik shaxslar bilan ishlaydi va alfa-nom 1–2 oyda tasdiqlanadi. Telegram Gateway ~$0.01 turadi.

### 12.2 Rollar va entitlement'lar

- **Rollar:** `SuperAdmin` (Oybek: hamma narsa, UI orqali o'zgartirib bo'lmaydi, env'dagi email orqali seed qilinadi), `Admin`, `User`.
- **Plan'lar:** `free`, `premium`, `friend` (qo'lda beriladi). Bundan tashqari, sabab va muddat ko'rsatilgan shaxsiy override'lar bo'ladi.

| Kalit (taklif, Oybek hal qiladi) | Free | Premium | Friend |
|---|---|---|---|
| `max_invitations` (faol) | 1 | 5 | 10 |
| `custom_slug` (vanity) | – | ✓ | ✓ |
| `own_music_upload` | – | ✓ | ✓ |
| `max_storage_mb` | 50 | 500 | 1000 |
| `max_photos_per_invitation` | 10 | 60 | 100 |
| `guest_personal_links` (tokenlar) | – | ✓ | ✓ |
| `premium_templates` | – | ✓ | ✓ |
| `remove_branding` | – | ✓ | ✓ |
| `link_valid_days_after_event` | 30 | 365 | 365 |
| RSVP, tilaklar, CSV eksport | ✓ | ✓ | ✓ |

### 12.3 Premium oqimi ("yaxshilangan qo'lda" usul)

1. Foydalanuvchi "Premium olish" yoki "O'z nomini olish" tugmasini bosadi. Ochilgan formada: kerakli slug (bandligi darhol tekshiriladi), plan, izoh va ixtiyoriy to'lov cheki (kartadan o'tkazma skrinshoti). So'rov `pending` holatiga tushadi.
2. Super-admin xabar oladi: dashboard'da badge va Telegram bot orqali Oybekka xabar. U so'rovni muddat ko'rsatib tasdiqlaydi yoki sababini yozib rad etadi.
3. Foydalanuvchiga natija keladi (in-app, email yoki Telegram). Tasdiqlansa, entitlement darhol ishga tushadi.
4. **Promo-kodlar:** admin kod yaratadi (plan, kunlar soni, foydalanish limiti, amal qilish muddati). Foydalanuvchi kodni UI'da kiritadi.
5. **To'g'ridan-to'g'ri berish:** admin foydalanuvchiga plan yoki override beradi. Sabab yozish majburiy.
6. Hamma amallar audit'ga yoziladi.
7. **Keyin:** Payme, Click va Uzum `IPaymentProvider` interfeysi orqali ulanadi va xuddi shu entitlement'ni yoqadi. Webhook'lar idempotent bo'ladi, `payment_intents` va `provider_transactions` jadvallari qo'shiladi. Buning uchun ro'yxatdan o'tgan biznes kerak (YaTT masalasi noaniq).

### 12.4 Slug'lar

- **Random:** 8 belgi, alfavit `23456789abcdefghjkmnpqrstuvwxyz` (31 belgi, chalkashtiradigan belgilarsiz). CSPRNG (`RandomNumberGenerator.GetString`) bilan generatsiya qilinadi. `UNIQUE(lower(slug))` va konfliktda 5 martagacha qayta urinish. Kombinatsiyalar soni ≈ 8.5·10¹¹.
- **Vanity:** 3–40 belgi `[a-z0-9-]`, boshida, oxirida yoki ketma-ket ikkita defis bo'lmaydi. NFKC normalizatsiya va o'xshash belgilarni (confusables) rad etish. O'zbekcha apostroflar va kirill harflari lotinga o'tkazilib, taklif sifatida ko'rsatiladi. Reserved ro'yxat, so'kinish filtri (uz-Latn, uz-Cyrl, ru, en) va brend nomlarini band qilishdan himoya. `custom_slug` entitlement'i talab qilinadi.
- **Nomni o'zgartirish:** `slug_history` orqali 301 redirect ishlaydi. Bo'shagan slug 90 kun karantinda turadi. O'zgartirishdan keyin 30 kunlik qulf (taklif). Noma'lum slug so'rovlari rate limit qilinadi (enumeratsiyaga qarshi).

### 12.5 Taklifnoma hayot sikli

`draft → published ⇄ unpublished → expired → archived → deleted` (soft delete, 30 kundan keyin butunlay o'chiriladi). `expires_at = event_date + link_valid_days_after_event`. Muddat tugashidan oldin egasiga ogohlantirish va eksport (RSVP CSV, tilaklar, rasmlar) taklifi yuboriladi. Barcha o'tishlar kodda aniq belgilangan va audit'ga yoziladi.

### 12.6 Media

- **Rasm:** brauzerda yuklashdan oldin kichraytiriladi (telefon rasmlari 4–8 MB bo'ladi). Server tomonda: quarantine papkasi → magic byte tekshiruvi → EXIF/GPS o'chiriladi → maksimal 2560 px → WebP (+AVIF) variantlar 480/960/1600 px → thumbhash → OG uchun 1200x630 JPEG. HEIC qo'llab-quvvatlanadi (libvips/libheif — tekshiriladi). **SVG yuklash taqiqlanadi.** Hajm ≤10 MB.
- **Audio:** mp3/m4a/aac/ogg, ≤10 MB va ≤6 daqiqa. ffmpeg bilan 128 kbps AAC/MP3 ga o'tkaziladi, teglar o'chiriladi, loudness normalize qilinadi. ffmpeg tarmoqqa chiqa olmaydigan konteynerda ishlaydi.
- **Saqlash:** `IBlobStore` interfeysi, birinchi implementatsiya LocalDisk: `/var/lib/<app>/media/{ownerId}/{sha256}.{ext}`. Nginx `MEDIA_HOST` da immutable kesh bilan beradi. Keyin Cloudflare R2, SeaweedFS yoki RustFS ga o'tish mumkin. **MinIO ishlatilmaydi** (2026-04 da arxivlangan).
- Plan bo'yicha kvotalar, ishlatilmayotgan (orphan) fayllarni tozalash job'i, fon ishlar uchun concurrency limiti va timeout'lar.

### 12.7 Musiqa

- **Kutubxona:** 15–30 ta trek. Har bir trekda litsenziya yozuvi bo'ladi: manba, litsenziya turi, URL, dalil. Manbalar: CC0 yoki litsenziyasi aniq bo'lgan treklar, buyurtma qilingan milliy cholg'u ijrolari (dutor, doira, nay, rubob). Pixabay kabi saytlarning ToS'i oldindan o'qiladi (u yerda "standalone" tarqatish taqiqlangan). Mashhur tijoriy qo'shiqlar ishlatilmaydi.
- **O'zi yuklagan musiqa:** faqat `own_music_upload` entitlement'i bilan va "huquqlar menda" checkbox'i belgilangandan keyin. Takedown jarayoni: har bir taklifnomada "audioni o'chirish" tugmasi, muallifni ogohlantirish va qayta buzganlik uchun ogohlantirishlar (strike).
- **Audio fayllar hech qachon git'ga tushmaydi.**

## 13. Dashboardlar

**Yaratuvchi (har bir taklifnoma uchun):**
- Ko'rishlar va unique tashrifchilar (kunlik), qurilma va OS, manba (Telegram, Instagram, WhatsApp, to'g'ridan-to'g'ri), musiqa ijro foizi, xarita va kalendar bosishlari.
- RSVP voronkasi: taklif qilingan → ochgan → javob bergan → keladi → odamlar soni, tadbirlar bo'yicha.
- RSVP jadvali va CSV/Excel eksport.
- Tilaklar moderatsiyasi.
- Mehmonlar va shaxsiy linklar: CSV import, "xabar + link" nusxalash (Telegram/WhatsApp), status (ochilmagan / ochgan / javob bergan), javob bermaganlarga eslatma matni.
- Faoliyat lentasi.
- Sozlamalar: RSVP, tilaklar rejimi, muddat, slug.
- Telegram bot ulash (deep link `t.me/<bot>?start=<token>`) — yangi RSVP va tilaklar haqida xabar keladi.

**Super-admin:**
- **Umumiy ko'rinish:** kunlik ro'yxatdan o'tishlar, "ro'yxatdan o'tish → birinchi publish" voronkasi, DAU/WAU, statuslar va marosim turlari bo'yicha taklifnomalar, eng ko'p ko'rilganlar, RSVP jami, disk (ishlatilgan va bo'sh), muvaffaqiyatsiz kirish urinishlari va rate limit to'lqinlari, kutilayotgan shikoyatlar, xato bergan job'lar, oxirgi backup qachon olingani.
- **Users:** qidiruv, ban/unban, rol, plan va override (sabab bilan), **impersonate**. Impersonate faqat SuperAdmin'ga ruxsat etiladi, 30 daqiqa bilan cheklanadi, ko'rinadigan banner chiqadi va har bir amal `on_behalf_of` bilan audit'ga yoziladi. Bu rejimda email, parol yoki 2FA'ni o'zgartirib bo'lmaydi. Faqat ko'rish uchun "view as" rejimi ham bor.
- **Taklifnomalar:** istalgan amal, kill switch (sabab bilan), boshqa foydalanuvchiga o'tkazish, JSON rejimi, versiyalar va tiklash.
- Premium so'rovlar navbati, promo-kodlar, audit log (aktor, amal, resurs, sana bo'yicha filtrlar), shikoyatlar navbati, shablonlar va musiqa kutubxonasi CRUD, reserved slug'lar, sayt sozlamalari, tizim holati.

## 14. Analitika va audit

- **Hodisalar:** `view`, `open_cover`, `music_play`, `rsvp_submit`, `wish_submit`, `map_click`, `calendar_add`, `share_click`, `guest_open`. Public sahifa `sendBeacon` orqali `POST /api/public/e` ga yuboradi (rate limit qilingan). API hodisani Channel'ga qo'yadi, BackgroundService ularni batch bilan insert qiladi.
- **Unique hisoblash** Plausible usulida: `hash(kunlik_salt + invitation_id + ip + ua)`. Salt har 24 soatda almashtiriladi va eskisi o'chiriladi. Cookie va localStorage ishlatilmaydi, xom IP saqlanmaydi, consent banner kerak emas.
- **Bot filtri:** isbot va crawler-user-agents ro'yxatlari, shuningdek preview fetcher'lar (TelegramBot, WhatsApp, facebookexternalhit, Instagram, Twitterbot). Filtrlangan bot so'rovlari dashboard'da alohida ko'rsatiladi.
- Har kecha `daily_stats` jadvaliga rollup qilinadi. Xom hodisalar ~90 kun saqlanadi (taklif). Grafiklar Unovis'da (Nuxt UI dashboard shablonida bor).
- **Audit:** EF Core `SaveChanges` interceptor (before/after diff, PII'siz) va aniq chaqiruvlar: login muvaffaqiyatli yoki muvaffaqiyatsiz (aktor ID'siz, enumeratsiyaga qarshi), rol va plan o'zgarishi, publish/unpublish, slug o'zgarishi, eksport, impersonate, kill switch. Ilovaning DB roli uchun `UPDATE` va `DELETE` huquqlari `REVOKE` qilinadi (append-only). IP faqat ishonchli proxy header'laridan olinadi. Saqlash muddati 12–24 oy, har kuni server tashqarisiga eksport qilinadi.

## 15. Tillar, shriftlar, matn

- **Interfeys:** @nuxtjs/i18n. Asosiy til uz-Latn, qo'shimcha uz-Cyrl, ru, en. Locale fayllar lazy yuklanadi. Studio va public matnlari alohida saqlanadi.
- **Taklifnoma tillari:** interfeysdan mustaqil (`locales[]`). Mehmon tilni almashtira oladi.
- **Transliteratsiya:** Lotin ↔ Kirill util'i. Yangi lotin alifbosi islohoti (Ş Ç Ö Ğ; Senat 2026-09-10 da ma'qullagan, kuchga kirish sanasi tasdiqlanmagan) uchun mapping almashtiriladigan qilib yoziladi.
- **Apostroflar:** qidiruv va slug uchun `' ‘ ’ ʻ ʼ` bir xil deb normalizatsiya qilinadi. Ko'rsatishda foydalanuvchi yozgani o'zgarmaydi. "o'/g' → oʻ/gʻ" bir tugmali tuzatish sifatida taklif qilinadi.
- **Sana:** brauzer Intl'iga ishonilmaydi. Oy va hafta kunlari uchun uz-Latn, uz-Cyrl, ru, en jadvallari o'zimizda bo'ladi. Format: "21-noyabr, 2026-yil, shanba".
- **Shriftlar:** ~20–30 ta tanlangan shrift registri. Har bir shriftda qamrov bayroqlari bor: `U+02BB` (ʻ), `Ў Қ Ғ Ҳ`. Taklifnoma tiliga mos kelmaydigan shrift yashiriladi yoki ogohlantirish chiqadi.
  - Qamrovi to'liq (tadqiqotda cmap orqali tekshirilgan): Cormorant Garamond, Montserrat, Lora, EB Garamond, Noto Serif, Noto Sans, Inter.
  - Muammoli: Playfair Display, Jost, Marck Script, Tenor Sans, Amatic SC — `Қ Ғ Ҳ` yo'q. Dancing Script, Cinzel, Parisienne — kirill umuman yo'q.
  - Great Vibes haqida tadqiqot natijalari bir-biriga zid → CI'dagi qamrov testi hal qiladi.
  - Shriftlar Fontsource orqali o'zimizda host qilinadi. woff2, faqat latin/cyrillic/cyrillic-ext subsetlari. Bitta taklifnomada ≤2 oila, `font-display: swap`, faqat hero shrifti preload qilinadi.

## 16. Xavfsizlik va suiiste'mol

- Origin'lar ajratilgan (6-bo'lim). Public sahifada qat'iy CSP, xom HTML yo'q, link sxemalari va embed'lar oq ro'yxat bo'yicha (YouTube facade, xaritalar).
- IDOR'dan himoya: har bir media va taklifnoma uchun egasi tekshiriladi. Mehmon tokenlari tasodifiy, raqamli ID'lar umuman ishlatilmaydi.
- **Rate limit (ASP.NET Core):** auth 5/daq/IP + akkaunt lockout; signup 3/soat/IP; RSVP 10/soat/(IP + taklifnoma); publish 10/soat/user; upload 30/soat/user. 429 va `Retry-After` qaytariladi.
- Signup, RSVP va tilaklarda Cloudflare Turnstile (ixtiyoriy). Publish'dan oldin email tasdiqlangan bo'lishi kerak. Bepul tarifda linklar faqat oq ro'yxatdan.
- Har bir taklifnomada "Shikoyat" tugmasi → admin navbati → bir bosishda unpublish yoki ban (audit bilan). Qonun bo'yicha noqonuniy kontent 24 soat ichida olib tashlanishi kerak.
- **Sababi:** foydalanuvchi kontenti asosiy domenda turadi, shuning uchun phishing domenni Safe Browsing yoki Telegram qora ro'yxatiga tushirishi mumkin. Bunda **akamning taklifnomasi ham ochilmay qoladi**.
- **Secret'lar:** faqat env yoki serverdagi git tashqarisidagi fayl. Birinchi commit'dan gitleaks (pre-commit + CI), GitHub secret scanning va push protection yoqiladi. Dependabot yoki Renovate, Docker image'lar uchun Trivy.
- **Real ma'lumotlar (akamning to'yi, mehmonlar) git'ga hech qachon tushmaydi.** Ular faqat DB'da yoki repo tashqarisidagi shaxsiy JSON faylda turadi.

## 17. Performance

| Ko'rsatkich | Maqsad |
|---|---|
| Kritik yo'l (HTML+CSS+JS, gzip) | ≤150–200 KB |
| LCP (o'rtacha Android, 4G) | <2.5 s |
| Hero rasm | 80–100 KB (AVIF/WebP, `<picture>` ichida JPEG fallback) |
| Galereya thumbnail'lari | 20–40 KB, to'liq rasm ochilganda yuklanadi |
| Cover bosilgunga qadar umumiy yuklama | <1 MB |
| Audio | cover bosilgandan keyin yuklanadi, ~3 MB |

Usullar: lazy hydration (`hydrate-on-visible`, `hydrate-never`), bo'limlar alohida chunk'larga bo'linadi, `loading="lazy"`, thumbhash placeholder'lar, animatsiya faqat `transform` va `opacity` bilan, cellular tarmoqda yoki Save-Data yoqilganda video autoplay qilinmaydi, Lenis yoki AOS ishlatilmaydi. Tekshiruv: Lighthouse (Slow 4G throttling) va 2 GB RAM'li Android telefon.

## 18. Deploy va ops

### 18.1 VPS haqida ma'lumot (2026-10-14 da tekshirildi)

| Ko'rsatkich | Qiymat |
|---|---|
| Server | Contabo `vmi2662466`, Ubuntu 24.04.5 LTS |
| Resurslar | 3 vCPU, 7.8 GB RAM (6.4 GB bo'sh), 145 GB disk (9% band) |
| Docker | 29.1 + Compose 2.40 o'rnatilgan, ishlab turibdi |
| Host'dagi dasturlar | Nginx 1.24, certbot 2.9, PostgreSQL 16 (iBOS, SmartCRM, AkifMarket), Node 20 (pm2), .NET 8 runtime |
| Ishlab turgan servislar | iboscrm, smartcrm, datecalculation, 5tashabbus-bot, pm2 ilovalari |
| Konteynerlar | test-platform (+ postgres:16), **watchtower**, shadowbox (Outline VPN), prometheus |
| Band portlar | 5199, 5001, 6001, 8001, 9090–9092, 11405, 7738 |
| UFW | 22, 80, 443, 6001, 7738 ochiq |
| Ping (Oybek → VPS) | ~121 ms, yo'qotish 0% |
| DNS | `2007.uz` VPS'ga qaragan, `test.2007.uz` va `updates.2007.uz` ishlatilmoqda |

**Xulosalar:**
1. RAM yetarli. Bizning konteynerlarimiz (PG18 + API + Nuxt) jami ~1–1.5 GB oladi.
2. **Watchtower** konteynerlarni avtomatik yangilaydi. Bizning konteynerlarga `com.centurylinklabs.watchtower.enable=false` label'i qo'yiladi, aks holda DB kutilmaganda yangilanib, restart bo'lishi mumkin.
3. **Docker publish qilgan portlar UFW'ni chetlab o'tadi.** Shuning uchun barcha portlar faqat `127.0.0.1:` ga bind qilinadi. Production portlari: API `127.0.0.1:5310`, public `127.0.0.1:3310`.
4. Host'dagi PostgreSQL 16 ga tegilmaydi. Bizda alohida `postgres:18` konteyner bo'ladi.
5. ~121 ms ping bo'lgani uchun media qattiq keshlanadi (immutable). Kerak bo'lsa keyinroq Cloudflare ulanadi.

### 18.2 Konfiguratsiya

- **Docker Compose:** `postgres:18`, `api`, `public` (Node 24). Har biriga memory limit qo'yiladi (masalan: pg 768 MB, api 512 MB, public 384 MB), shunda iBOS CRM resurssiz qolmaydi. Studio statik bundle sifatida Nginx orqali beriladi.
  - Host'dagi PostgreSQL 16 ishlatilmaydi (18.1-bo'lim, 4-band).
- **Nginx (host'da, iBOS bilan umumiy):**
  - public uchun `proxy_cache`: 30–60 s, `proxy_cache_lock`, `proxy_cache_use_stale`;
  - studio statik fayllar;
  - media: Range so'rovlari va immutable kesh;
  - `/api` uchun proxy;
  - TLS (certbot).
- **Server:** UFW, fail2ban, Postgres faqat localhost'da tinglaydi, unattended-upgrades.
- **CI** (GitHub Actions): `dotnet build/test`, `vitest`, `vue-tsc`, ESLint, Playwright smoke, OpenAPI diff, litsenziya skaneri (npm va NuGet), gitleaks.
  - **Actions'siz rejim** (2026-10-15 dan, akkauntda Actions o'chiq): xuddi shu tekshiruvlar lokal `pnpm verify` buyrug'i bilan bajariladi. Bu merge darvozasi (`AGENTS.md` §6.7). Actions yoqilsa, CI o'zi ishlay boshlaydi (T-004).
- **CD:** image'lar GHCR'ga (private) push qilinadi → SSH orqali `docker compose pull && up -d`. EF migratsiyalari alohida qadamda, oldidan backup olinadi. Health endpointlar: `/health/live`, `/health/ready`.
  - **Actions'siz variant:** VPS'ning o'zida `git pull` (read-only deploy key) → `docker compose build` → `up -d`. VPS resursi (3 vCPU, 7.8 GB) build uchun yetadi. Staging deploy vazifasi shu variantdan boshlanadi.
- **Backup:** har kecha `pg_dump` (keyinroq WAL arxivlash) va media fayllar restic/rclone bilan server tashqarisiga. **To'ydan oldin restore mashqi qilinadi.**
- **Monitoring:** Uptime Kuma, Serilog fayllarga, alertlar Telegram'ga.
- **Latency:** Oybekdan VPS'gacha ~121 ms. Media sekin ochilsa, Cloudflare (CDN) ulanadi.

## 19. Testlar

- **Backend:** xUnit + Testcontainers (haqiqiy PostgreSQL), auth, slug va publish uchun integratsiya testlari.
- **Kit:** Vitest (bog'lamalar, transliteratsiya, sana, xarita va kalendar linklari).
- **Kontrakt:** Zod'dan chiqarilgan JSON Schema ↔ .NET validatsiya. Golden hujjatlar migratsiya testlari.
- **Vizual:** Playwright, har bir shablon va variant uchun 320/360/390/430/768/1024/1280/1920 kengliklarda screenshot va `scrollWidth <= innerWidth` tekshiruvi. Uzun ism va kirill matnli fuzz testlar. Shu screenshot'lar shablon galereyasi uchun thumbnail sifatida ham ishlatiladi.
- **Sifat:** axe-core (a11y), presetlar kontrasti, Lighthouse CI budjeti, **shrift qamrovi testi** (preset shriftida demo matn glifi bo'lmasa, test yiqiladi).
- **Qurilmalar matritsasi (to'ydan oldin, qo'lda):**
  - brauzerlar: iPhone Safari; Telegram iOS va Android ichki brauzeri; Instagram iOS va Android; WhatsApp; arzon Samsung yoki Redmi'da Chrome;
  - sharoitlar: silent switch va Low Power Mode yoqilgan; ilovadan chiqib qaytish (audio davom etishi); Slow 4G; internetsiz RSVP; 320 px ekran; 200% shrift; landscape;
  - **link preview'ni haqiqiy Telegram va WhatsApp chatga yuborib tekshirish.**

## 20. Open-source tayyorgarligi

- **Litsenziya:** tavsiya — **AGPL-3.0**. U o'zgartirilgan versiyani yopiq SaaS qilib ishlatishga yo'l qo'ymaydi. Muqobili MIT yoki Apache-2.0 (yopiq fork'larga ruxsat beradi). Repo public qilinishidan oldin hal qilinadi.
- **Dependency'lar birinchi kundan faqat permissive** (MIT, Apache, BSD). Ishlatilmaydi: AutoMapper ≥15, MediatR ≥13, PrimeVue 5, GSAP, MinIO, ImageSharp, AGPL kutubxonalar (Easyblocks, Webstudio, Silex), Polotno, tldraw, add-to-calendar-button (Elastic License).
- **Assetlar:** `ASSETS-LICENSES.md` manifest. Premium shablon art'i, pullik shriftlar va musiqa **alohida private repo yoki private storage'da** turadi. Ornamentlar (islimi, girih, suzani, bodom, anor, lola) o'zimiz chizgan original vektorlar bo'ladi.
- **Fayllar:** `.env.example`, `SECURITY.md`, `CONTRIBUTING.md` (DCO), `CODE_OF_CONDUCT.md`, issue va PR shablonlari, `THIRD_PARTY_NOTICES`.
- **Public qilishdan oldin:** git tarixini gitleaks bilan skanerlash, branch himoyasi, test seed'larida real ma'lumot yo'qligini tekshirish.
- **Til (qaror, 2026-10-14):** kod, izohlar va commit'lar ingliz tilida. Workspace hujjatlari (`docs/`) o'zbekcha. UI matnlari i18n fayllarida 4 tilda.
- **AI izlari yo'q (qaror, 2026-10-14):**
  - commit, PR va kodda "Co-Authored-By" yoki "Generated with" yozuvlari, AI vositalari nomlari bo'lmaydi;
  - AI fayllari (`AGENTS.md` va boshqalar) faqat private workspace'da turadi;
  - `tools/hooks/` dagi `commit-msg` va `pre-commit` hook'lari buni majburiy tekshiradi.

## 21. AI bilan ishlash tartibi

**Rollar (Oybek qarori, 2026-10-14):**
- **Opus 5.5 (Max):** logika, arxitektura, reja, vazifa promptlarini yozish va review.
- **Sonnet 5.5 (Medium/High) yoki Gemini 3.8 Flash:** implementatsiya. Har bir vazifa `tasks/T-xxx-*.md` faylida yozilgan professional prompt asosida bajariladi.

**Sikl:**
1. Opus vazifa promptini yozadi.
2. Oybek uni Sonnet yoki Gemini sessiyasida ishga tushiradi (yo'riqnoma `tasks/README.md` da).
3. Implementator kodni yozadi, tekshiruvlardan o'tkazadi va `tasks/reports/T-xxx.md` hisobotini yozadi.
4. Opus review qiladi, kerak bo'lsa tuzatish vazifasini beradi, keyingi vazifani yozadi.

- **Yagona qoidalar fayli: `AGENTS.md`** (workspace ildizida). `CLAUDE.md` va `GEMINI.md` unga ishora qiladi. Mazmuni:
  - Nuxt 4 konvensiyalari (`app/` papka, `<script setup lang="ts">`), Nuxt UI'dan foydalanish;
  - `kit` ichida UI kutubxona ishlatilmaydi;
  - API kontrakt qoidalari, generatsiya qilingan klient qo'lda tahrirlanmaydi;
  - commit'larga "Co-Authored-By" qatori qo'shilmaydi (Oybek qoidasi).
- **MCP serverlar:** `claude mcp add --transport http nuxt https://nuxt.com/mcp` va `claude mcp add --transport http nuxt-ui https://ui.nuxt.com/mcp`. LLM'lar ko'pincha Nuxt 3 pattern'larini yozadi, MCP bunga qarshi yordam beradi.
- **Ish yo'laklari:**
  - **Sonnet 5.5 (High):** murakkab va ko'p faylli ishlar — skelet, API, DB, auth, publish pipeline, editor yadrosi.
  - **Gemini 3.8 Flash yoki Sonnet 5.5 (Medium):** "barg" vazifalar — alohida bo'lim komponentlari va variantlari, shablon JSON'lari, marosim matnlari va tarjimalar, Playwright testlari, CI.
  - **Opus:** arxitektura qarorlari va review. Xavfsizlikka oid ishlar (auth, publish, media, slug, rate limit, guruh filtrlash) **majburiy** Opus review'dan o'tadi.
- **Vazifa formati:** har bir vazifa — issue va qabul mezonlari, alohida branch, PR va CI darvozalari (typecheck, test, lint, Playwright, OpenAPI diff).
- **Kontekst tejash:** har bir sessiya `docs/00-HOLAT.md` dan boshlanadi va shu fayl bilan yakunlanadi (holat yangilanadi).

## 22. Bosqichlar va muddatlar

**Vaziyat (2026-10-14):**
- To'y sanasi hali aniq emas, taxminan noyabr oxiri.
- Taklifnoma to'ydan ~1 hafta oldin yuboriladi, **eng kechi ~22-noyabr**.
- Demak akamning taklifnomasi **~15-noyabrgacha** yakuniy holatda bo'lishi kerak (1 haftalik zaxira bilan).
- **"Avval renderer"** strategiyasi saqlanadi: editor kechiksa ham, taklifnoma JSON orqali yasaladi.

> **Kritik yo'l (to'y uchun):** H0 → H1 → H2'ning publish qismi. H3–H5 kechiksa ham, to'y taklifnomasiga ta'sir qilmaydi.
>
> ⚠️ **2026-10-15 dagi qayta rejalash** (pastdagi 22.1) H1–H3 tartibini almashtiradi: endi **editor birinchi o'rinda**.

### 22.1 Qayta rejalash (2026-10-15): editor birinchi o'rinda

**Yangi vaziyat** (Oybek javoblari, `private/toy-malumotlari.md`):
- **Taklifnoma:**
  - faqat **bitta tadbir** uchun: nahor oshi, uyda (hovlida);
  - faqat uz-Latn tilida;
  - rasm yo'q;
  - RSVP bor;
  - tilaklar devori bor, tilaklar oldindan tasdiqlanadi;
  - bismillah yo'q.
- **Oybek taklifnomani o'zi, editor orqali yasaydi.** Bu endi asosiy maqsad. JSON import yo'li bekor qilinadi. Zaxira yo'l sifatida editor ichida super-admin uchun "JSON rejimi" bo'ladi.
- **Yuborish:** 20-noyabr. Demak editor va publish **~7-noyabrgacha** ishlashi kerak, shunda yasash, real qurilmalarda test qilish va tuzatishlar uchun ~10 kun qoladi.
- **DNS** (`taklif`, `app.taklif`) 2026-10-15 da qo'shildi va tekshirildi.

**Yangi kritik yo'l** (vazifalar `tasks/README.md` da):
1. **Kit (renderer):**
   - T-010 sxema, T-011 util'lar;
   - T-012 tema, shriftlar va presetlar;
   - T-013 registr (inspector uchun maydon ta'riflari bilan), renderer, cover, musiqa pleyeri va statik bo'limlar;
   - T-014 RSVP, tilaklar, galereya.
2. **API MVP:**
   - T-020 DB va hujjat validatsiyasi (.NET'ga port qilinadi, o'sha fixture'lar bilan);
   - T-021 auth MVP: email+parol, faqat taklif bo'yicha, super-admin env'dan seed qilinadi;
   - T-022 invitations API: draft autosave `If-Match` bilan, publish, slug;
   - T-023 RSVP va tilaklar: public va egasi uchun moderatsiya;
   - T-024 media: rasm va audio upload.
3. **Studio (editor MVP):**
   - T-050 shell: login, ro'yxat, yangi taklifnoma;
   - T-051 editor yadrosi: Pinia+immer, undo/redo, autosave, canvas, bo'limlar ro'yxati;
   - T-052 inspector: tadbir, joy, xarita, RSVP sozlamalari;
   - T-053 tema va musiqa panellari;
   - T-054 publish, ulashish va JSON rejimi;
   - T-055 RSVP ro'yxati va tilaklar moderatsiyasi.
4. **Public va deploy:** T-030 public SSR, T-040 deploy, T-041 statik zaxira.

**Muddatlar** (2026-10-15 da Oybekning so'rovi bilan qisqartirildi):

Ikki trek parallel ishlaydi: **frontend** `code/` papkasida, **backend** alohida git worktree'da. Har kuni 2 ta Gemini sessiyasi ishlaydi, review o'sha kuni bo'ladi.

| Sana | Frontend treki | Backend treki |
|---|---|---|
| 15–17 okt | T-010, T-011, T-012 | T-020 |
| 18–20 okt | T-013, T-014 | T-021, T-022 |
| 21–23 okt | T-051 | T-023, T-024, T-050 |
| 24–26 okt | T-052, T-053 | T-030, T-040 → public sahifa ~26-okt jonli |
| 27–28 okt | T-054 | T-055 → **E1 ~28-okt**: editor tayyor |

- **29-okt – 10-noy:** Oybek taklifnomani yasaydi. Real qurilmalar testi, backup/restore mashqi va tuzatishlar bo'ladi. Bu vaqtning bir qismi zaxira.
- **20-noy:** yuborish.
- Bitta sessiya bilan ishlansa, E1 ~3-noyabrga suriladi.

**Doirani qisqartirish** (taklifnomada rasm yo'q):
- T-014 galereyasiz bajariladi.
- T-024 faqat audio bilan. Rasm pipeline'i (NetVips) keyinga suriladi.
- OG rasm matn va ornamentdan generatsiya qilinadi (`nuxt-og-image`, MIT), T-030 da.

**To'ydan keyinga yoki parallel ishga suriladi:**
- Google va Telegram login, ochiq ro'yxatdan o'tish;
- plan'lar va premium;
- to'liq super-admin dashboardi;
- guruhlar UI'si (sxema va API mos holda qoladi);
- wizard, shablonlar galereyasi, Custom bo'lim;
- mobil editor'ning to'liq UX'i;
- analitika.

### H0 — Tayyorgarlik (14–17 okt) → vazifalar T-001, T-002
- [x] Ochiq savollarga javob olish, ADR'larni tasdiqlash (2026-10-14)
- [ ] Nom, domen va DNS (PUBLIC/STUDIO/MEDIA), VPS ma'lumotlarini aniqlash
- [ ] GitHub private repo: branch himoyasi, secret scanning va push protection
- [ ] Monorepo skeleti: pnpm, `apps/api` (.NET 10 sln), `apps/public` va `apps/studio` (Nuxt 4), `packages/kit`, `deploy/`
- [x] AGENTS.md, CLAUDE.md, GEMINI.md, git hook'lar (`tools/hooks/`) — workspace'da tayyor
- [ ] ESLint, `vue-tsc`, `dotnet format`, EditorConfig, gitleaks pre-commit
- [ ] CI: build, test, typecheck, gitleaks, litsenziya skaneri
- [ ] Dev uchun docker-compose (postgres:18) va `.env.example`

### H1 — Renderer + akamning taklifnomasi (17–31 okt) → **M1**
- [ ] Auditoriya guruhlari: `invitation_groups` jadvali, `?g=` token, serverda filtrlash (11.1)
- [ ] Zod sxema v1, JSON Schema eksporti, golden hujjat
- [ ] `defineSection` registri va H1 bo'limlari (10-bo'lim) + musiqa pleyeri
- [ ] Tema token'lari, 2 ta preset (biri akamning to'yi uchun), shrift registri (qamrov bilan), sana jadvallari, transliteratsiya
- [ ] Container queries, `prefers-reduced-motion`, lazy hydration
- [ ] .NET: DB migratsiyalari (invitations, versions, rsvps, wishes, events, media, reserved_slugs)
- [ ] Public API: snapshot (ETag), RSVP, tilak, hodisa (beacon), `.ics`; rate limit va honeypot
- [ ] Vaqtinchalik admin yo'li: **JSON import → draft → publish**. Akamning taklifnomasi shu pipeline orqali yasaladi, real ma'lumot repo'ga tushmaydi
- [ ] Minimal media: rasm yuklash va NetVips variantlari, kutubxonadan 1–3 ta trek
- [ ] Nuxt public: `/<slug>` SSR, `useSeoMeta`, OG rasm (cover'dan 1200x630 crop), `swr` kesh, 404 va "muddati tugagan" sahifalari, `?to=`, til almashtirgich
- [ ] Staging deploy: compose, Nginx, TLS. `curl -A TelegramBot` va haqiqiy Telegram/WhatsApp preview testi
- [ ] Statik zaxira HTML skripti
- **M1 (31-okt):** akamning taklifnomasi guruh linklari bilan `taklif.2007.uz` da ishlaydi, oila ko'rib chiqadi

### H2 — Platforma (27-okt – 9-noy) → **M2**
- [ ] Identity: email+parol (tasdiqlash, reset, lockout), Google, Telegram OIDC. Bog'lash qoidalari, `__Host-` cookie, antiforgery, ForwardedHeaders, admin 2FA
- [ ] Rollar, plan'lar, entitlement'lar va override'lar. SuperAdmin env'dan seed qilinadi
- [ ] Invitations CRUD, autosave (`If-Match`), publish/unpublish, versiyalar va tiklash
- [ ] Slug servisi: random, vanity, reserved, profanity, `slug_history` (301), karantin
- [ ] To'liq media pipeline (kvota, orphan cleanup) va audio (ffmpeg)
- [ ] Musiqa kutubxonasi (admin CRUD, litsenziya metadata)
- [ ] Audit log (interceptor va aniq amallar), append-only
- [ ] OpenAPI → `api-client` generatsiyasi
- **M2 (9-noy):** API to'liq tayyor, studio ulanishga tayyor

### H3 — Konstruktor v1 (2–15-noy) → **M3**
- [ ] "Guruhlar" paneli: guruh yaratish, tadbirlarni belgilash, link va QR
- [ ] Studio shell (Nuxt UI): auth sahifalari, layout, 4 tilli i18n
- [ ] Editor: outline va reorder, avtomatik inspector, canvas (device toggle), inline matn, mobil bottom sheet'lar
- [ ] Pinia + immer, undo/redo, autosave (keepalive, IndexedDB), 409 konflikt oynasi
- [ ] Tema paneli: presetlar, accent → palitra (kontrast bilan), shrift juftliklari (qamrov ogohlantirishi bilan)
- [ ] Musiqa paneli (kutubxona, upload, `startAt`) va media kutubxonasi (focal point)
- [ ] Preview: draft token, "telefonimda ko'rish" QR
- [ ] Publish oqimi: tekshiruvlar, slug tanlash, ulashish paneli
- [ ] Wizard, Custom bo'lim, H3 bo'limlari
- [ ] 4–6 shablon (nikoh milliy, nikoh zamonaviy, minimal, sunnat/beshik, tug'ilgan kun/yubiley) va marosim presetlari (uz-Latn, uz-Cyrl, ru, en matnlari)
- **M3 (15-noy):** foydalanuvchi telefon yoki kompyuterdan boshidan oxirigacha taklifnoma yasay oladi
- **Akamning taklifnomasi ~15-noyabrgacha yakunlanadi** va to'ydan ~1 hafta oldin (eng kechi ~22-noyabr) guruh linklari orqali yuboriladi

### H4 — Dashboardlar (9–22-noy) → **M4**
- [ ] Yaratuvchi dashboardi: statistika, RSVP va eksport, tilaklar moderatsiyasi, mehmonlar va tokenli linklar, sozlamalar, Telegram bot xabarnomasi
- [ ] Super-admin: umumiy ko'rinish, users (impersonate bilan), taklifnomalar (kill switch, JSON), premium so'rovlar, promo-kodlar, audit, shikoyatlar, kutubxonalar, reserved slug'lar, sozlamalar, tizim holati
- [ ] Premium oqimi foydalanuvchi tomonida
- **M4 (22-noy)**

### H5 — Sifat va ishga tushirish (16–29-noy) → **M5**
> Akamning taklifnomasi uchun qurilmalar matritsasi, backup va restore mashqi **~18-noyabrgacha** bajariladi (yuborishdan oldin). Platformani hamma uchun ochish esa to'ydan keyin bo'lishi ham mumkin.
- [ ] Qurilmalar matritsasi, Lighthouse budjeti, a11y
- [ ] CSP, rate limit, Turnstile, IDOR va XSS bo'yicha mini-pentest
- [ ] Backup va **restore mashqi**, Uptime Kuma, alertlar
- [ ] Production'ga chiqarish (yopiq yoki ochiq ro'yxatdan o'tish — qaror qilinadi)
- **M5 (29-noy)**

### H6 — To'y kuni (sana hali aniq emas, ~noyabr oxiri)
Monitoring, statik zaxira tayyor turadi. Ulgurilsa, "bugun" rejimi (jonli dastur, bir bosishda navigatsiya). To'ydan keyin tadbirdan keyingi rejim yoqiladi.

### H7 — To'ydan keyin (dekabr va undan keyin)
- v1.5: bo'lim stillari kengaytiriladi, stickerlar.
- v2: Poster bo'limi.
- Payme, Click, Uzum; SMS OTP.
- Rasm yoki Story eksport; AI orqali qoralama.
- Marketplace va dizayner roli; custom domen; passkey'lar.
- **Open-source release.**

## 23. Xavflar

| Xavf | Ta'sir | Yechim |
|---|---|---|
| Editor hajmi rejadan oshib ketadi | Muddat cho'ziladi | Avval renderer, bo'limlar katalogi qat'iy, canvas v2'da |
| To'y muddati | Juda katta | M1'da taklifnoma tayyor bo'ladi, statik zaxira, kritik yo'l alohida |
| Link preview chiqmaydi yoki eskisi keshdan chiqadi | Ulashish buziladi | SSR, OG `?v=hash`, kichik JPEG, erta test |
| Mehmonlar ichki brauzerda ochadi (autoplay, 100vh, shrift) | UX buziladi | Cover gate, qurilmalar matritsasi |
| UGC phishing → domen qora ro'yxatga tushadi | Barcha taklifnomalar ochilmay qoladi | Origin'lar ajratilgan, shikoyat va kill switch, email tasdiqlash, link oq ro'yxati |
| Shriftlarda glif yo'q | "Buzilgan" ko'rinish | Registr va CI qamrov testi |
| Musiqa mualliflik huquqi | Yuridik muammo | Litsenziyali kutubxona, upload faqat premium, takedown |
| VPS iBOS bilan umumiy | Ikkala tizim sekinlashadi | Memory limitlar, kesh, monitoring |
| Bitta VPS — yagona nosozlik nuqtasi | To'y kuni ishlamay qolish xavfi | Backup va restore mashqi, statik zaxira |
| AI chalkash kod yozadi (Nuxt 3 pattern'lari) | Texnik qarz | AGENTS.md, MCP, typecheck, CI, Opus review |
| Dependency litsenziyasi tuzoqlari | Public qilish to'xtaydi | Permissive siyosat, CI'da litsenziya skaneri |
| Shaxsiy ma'lumotlar qonuni | Yuridik muammo | Advokat bilan tekshirish, storage interfeys orqali |
| Alifbo islohoti | Matnlarni migratsiya qilish kerak bo'ladi | Transliteratsiya qatlami almashtiriladigan qilib yoziladi |

## 24. Qarorlar jurnali (ADR)

| # | Qaror | Holat |
|---|---|---|
| ADR-001 | Stack: .NET 10 API + Nuxt 4 (public SSR + studio SPA) + PostgreSQL 18 | **qabul qilindi** (2026-10-14) |
| ADR-002 | Yagona renderer (`packages/kit`): editor va public sahifa bir xil komponentlardan foydalanadi | **qabul qilindi** |
| ADR-003 | Konstruktor: schema-driven bo'limlar + gibrid zinapoya (L1–L5). GrapesJS va to'liq canvas emas | **qabul qilindi** (gibrid — Oybek qarori) |
| ADR-004 | Origin'lar ajratilgan: PUBLIC va STUDIO host'lari (MEDIA v1 da public ichida) | **qabul qilindi** |
| ADR-005 | Rollar minimal, premium va "do'st" — entitlement data'si | **qabul qilindi** |
| ADR-006 | Hujjat: faktlar va dizayn alohida, JSONB, versiyalar, o'zgarmas publish | **qabul qilindi** |
| ADR-007 | Faqat permissive dependency'lar (ro'yxat 20-bo'limda va AGENTS.md'da) | **qabul qilindi** |
| ADR-008 | Analitika o'zimizniki, cookie'siz | **qabul qilindi** |
| ADR-009 | Storage: local disk + `IBlobStore`, MinIO emas | **qabul qilindi** |
| ADR-010 | Musiqa: cover bosilganda ijro, litsenziya metadata, upload faqat premium | **qabul qilindi** |
| ADR-011 | Ikki repo: private workspace (docs, tasks, AI fayllari) va kod repo'si (keyin public). Kod repo'sida AI izlari yo'q, hook'lar buni majburiy tekshiradi | **qabul qilindi** (2026-10-14) |
| ADR-012 | Auditoriya guruhlari: bitta taklifnoma, guruhlarga bo'lingan linklar, filtrlash serverda (11.1) | **qabul qilindi** (2026-10-14) |
| ADR-013 | Studio UI: Nuxt UI 4 | **qabul qilindi** (2026-10-14) |
| ADR-014 | Domen: `taklif.2007.uz` va `app.taklif.2007.uz`, konfiguratsiya orqali almashtiriladi | **qabul qilindi** (2026-10-14) |
| ADR-015 | Production: alohida `postgres:18` konteyner (host PG16 emas), watchtower'dan chiqarilgan, portlar faqat 127.0.0.1 da | **qabul qilindi** (2026-10-14) |
| — | Kirish: email+parol, Google, Telegram; SMS keyin | **kelishilgan** (2026-10-11) |
| — | Tillar: uz-Latn, uz-Cyrl, ru, en | **kelishilgan** |
| — | Premium: avval qo'lda (so'rov, tasdiqlash, promo), keyin to'lov | **kelishilgan** |
| — | Nom: Taklifnoma. Kod tili: ingliz. Rollar: Opus — reja va review; Sonnet/Gemini — implementatsiya | **kelishilgan** (2026-10-14) |
