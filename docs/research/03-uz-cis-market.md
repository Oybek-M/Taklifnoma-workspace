# O'zbekiston va MDH bozori

> Xom tadqiqot natijasi (inglizcha), 2026-10-11. Manba: tadqiqot agenti "cis-uz-market". Agent faktlarni o'zi gh/npm/WebFetch orqali qisman tekshirgan; alohida mustaqil tekshiruv (verify) bosqichi limit sababli bajarilmagan. Muhim qarorlardan oldin linklarni qayta tekshirish tavsiya etiladi.

## Asosiy xulosalar

- The Uzbek market already has 10+ online invitation services, but almost all are template-plus-form or made-to-order via Telegram. I found no free-layout visual constructor in the Uzbek services I checked. e-taklif.uz uses a form that generates a page, taklifnomachi.uz takes orders by Telegram, and taklifnoma.net and e-invitation.uz offer a template editor. A real drag-and-drop constructor with Uzbek cultural presets is therefore a genuine gap. On the quality bar, the services I fetched look generic and form-driven, but I did not assess design quality directly.
- Price anchors in UZS are compressed at the low end. Self-serve ranges from 9,000 per 2 months (e-taklifnomachi.uz, 72h free) and 50,000 one-time (mytaklif.uz, per its repo) up to 149,000-299,000 tiers (taklifnoma.net) and 150,000 for a ready design (e-invitation.uz). Made-to-order packages run 199,000-349,000, with VIP from 599,000. Fully custom work costs 500,000-1,600,000. A vanity link is already sold as an add-on: Withlove charges 167,000 for withlove.uz/artur-eva, and taklifnoma.net and toi.com.kz bundle a custom link in their Premium tiers. Your random-versus-custom slug model matches how the market monetizes.
- Standard business models seen: free draft with 24-72h public window (e-taklifnomalar.uz, e-taklifnomachi.uz, toi.com.kz free build); pay-to-publish after preview (e-invitation.uz); time-boxed subscriptions (2 months, 3 months, 1 year); feature tiers; per-template pricing; an agency plan (toi.com.kz 10,000 KZT/month for unlimited invitations); and a seller marketplace (taklifiy.uz). Typical link life is 72h free, 2-6 months, or 1 year (taklifnomachi.uz keeps links up for 6 months after the wedding). Plan a retention and expiry policy early.
- Telegram is both the distribution channel and the customer-service channel. Guests open links inside Telegram, WhatsApp and Instagram. Orders are taken in Telegram chats. RSVP alerts go to Telegram bots (e-invitation.uz, invitely.uz, shakyrtu.kz, wedwed.kz). Telegram's crawler needs og: tags in the server-returned HTML and caches previews hard (@WebpageBot refresh is unreliable, with a bug still reproducible as of 3 Oct 2026). This forces server-rendered public pages with per-invitation OG title and image (1200x630 JPEG, small file) and versioned image URLs. e-invitation.uz already lets hosts choose the share image and text. Android is about 83% of Uzbek mobile traffic (StatCounter, Aug 2026), so test on mid-range Xiaomi and Samsung devices.
- Table-stakes features seen on nearly every service: countdown, venue name and address plus map link, RSVP (coming / with spouse / not coming), background music, photo gallery, guest wishes, schedule, share by link or QR, and a card-number block for the cash gift (to'yona) with a copy button. Differentiators: per-guest personalized links with the guest's name (e-invitation.uz, Withlove, Amorika, shaqyru24.kz), RSVP into a Telegram bot, 8 interface languages including Uzbek Cyrillic (e-invitation.uz only), dress-code palette (taklifnoma.net, Amorika), live RSVP dashboard with Excel export (taklifnoma.net), calendar export, love-story block, video invitation upsell, AI voice greetings (shaqyru24.kz).
- Multi-event weddings are an underserved need. The Kursiv article describes a typical Tashkent plan of morning plov, a girls' gathering and an evening banquet (example: 200, 50 and 100 guests), and the cultural sources add qiz oshi and kelin salom. Competitors model one invitation with one event and one RSVP. Per-event schedules with guest groups (who is invited to which event) and per-event RSVP would be a clear differentiator.
- Ceremony vocabulary the product must cover (Uzbek): nikoh to'yi, fotiha to'yi (also called bo'ldi-bo'ldi in Andijan), qiz uzatish, qiz oshi, nahor/nahorgi oshi (morning plov), kelin salom, beshik to'yi (after aqiqa), sunnat to'yi / xatna, yubiley, tug'ilgan kun; competitors also list aqiqa, iftorlik, bitiruv and korporativ. Kazakh and Kyrgyz parallels are qyz uzatu, tusau keser, merei toi, besik toi, sundet toi, kyz uzatuu, ajy toy. Invitation wording follows a fixed anatomy: Islamic greeting, addressee, event naming, date and time, venue, closing respect formula, then host sign-off as 'X oilasi' or 'X xonadoni', plus mahalla, street and a mo'ljal (landmark). The hosts field must therefore support families (both groom's and bride's side), not just couple names, plus a landmark field.
- Script and language is a moving target. Latin dominates in the tools, but Cyrillic persists among older guests (only e-invitation.uz offers it). Russian is mandatory. The Uzbek Latin alphabet is being reformed: Gazeta.uz (10 Sep 2026) reports the Senate approved a 28-letter alphabet where sh, ch, oʻ and gʻ become Ş, Ç, Ö and Ğ. Other outlets confirm only the 28 letters plus one apostrophe. The president's signature and effective date (reportedly six months after publication) were not confirmed in what I read. Build a script layer: store authored text with a script tag and offer Latin to Cyrillic to new-Latin transliteration, normalize the apostrophe variants (' U+2018 U+2019 U+02BB U+02BC) for slugs and search, and verify chosen fonts contain U+02BB and Ў Қ Ғ Ҳ glyphs with a fontTools check.
- Maps: Yandex Maps appears to be the most used in Uzbekistan (self-reported 2.8M monthly audience, early-2025), 2GIS is a strong local second with Tashkent coverage since 2019, and Google Maps trails. Competitors accept a pasted 2GIS or Yandex link and show an external deep link rather than an embedded map (e-taklif sample uses a Yandex Navi link). Plan for three buttons (Yandex, 2GIS, Google) built from stored coordinates. Beware coordinate order: Yandex web pt=lon,lat, Yandex Navigator lat-first, 2GIS routes lon-first. I could not verify 2gis.uz or yandex.uz URL formats; test on real devices.
- Payments: Payme (commission 1.5-2%, paper or didox e-signature contract, funds in 1 banking day), Click (Shop API Prepare/Complete with MD5 signature) and Uzum Checkout all require a registered business with a settlement account; Payme's documents list is geared to legal entities, and sources conflict on whether a sole proprietor (YaTT) or self-employed person qualifies. The market itself still runs on manual steps (receipt via Telegram, 50% prepay on Click or Payme, 'admin approves after payment' in mytaklif's panel). From 2026 YaTT and self-employed pay 1% turnover tax under 1 bn UZS per year (Gazeta.uz). Design a payment-agnostic entitlement model first and wire manual grants (your friends, premium) before any gateway.
- Auth and SMS: Eskiz.uz SMS costs about 95 UZS each but is sold only to legal entities, and operators' alpha-name approval takes 1-2 months. Playmobile has no public rate card. Login via Telegram (widget or bot) plus Google and email avoids SMS cost and onboarding. Telegram Gateway lists $0.01 per delivered code but covers only numbers registered in Telegram and its price may vary by country. A July 2026 report says Telegram is testing paid SMS login that affects some Uzbek users, so keep an email fallback.
- Data law and hosting: Uzbekistan loosened data-localization rules in March 2026. Mandatory in-country storage now covers biometric, genetic and telecom-user data. Other personal data may be stored abroad if conditions are met, including a 49-jurisdiction adequate-protection list that includes the EU (Cabinet Resolution 415 of 29 Jul 2026, per a search summary). Sources disagree on whether the conditions are cumulative. Guest names, phones and RSVPs are ordinary personal data, so Contabo's EU region is plausible, but confirm with an Uzbek lawyer. Contabo has no Uzbek data center, and a 2023 benchmark measured about 101 ms from Frankfurt to Tashkent, so serve media through a CDN.
- Music is the biggest copyright trap. e-taklif.uz's library lists commercial tracks by Sherali Jo'rayev, Ed Sheeran, Maher Zain and others with no licensing notice. The Kurasaki91/taklifnoma repo ships a Sia mp3. Uzbekistan is actively enforcing authors' rights at weddings (10 performers referred for licence revocation in May 2025; 40M+ UZS court award in one case). Ship a licensed or commissioned library (instrumental dutor, doira, nay, or CC0), allow user uploads with a rights warranty plus takedown flow, and keep audio out of the public repo.
- Regional open-source repos confirm the owner's pain point: they are per-event hard-coded sites with 0-15 stars and no license. They also show what not to do. mytaklif's repo commits its .env, Jasmine v3 hard-codes admin password 1234, e-taklif uses sequential numeric invitation IDs (/t/1725, /s/13080) that can be enumerated, and most repos have no license. The closest concept repo is IslamAsankojoev/invitation (Next.js 15, Prisma, Auth.js, dnd-kit editor, RSVP, created 2 Oct 2026, 0 stars). For public-repo readiness, use random slugs, env-only secrets, an assets/license manifest and a SECURITY.md.
- Local rules affect content and distribution. Cabinet Resolution 589 (16 Sep 2024, via anhor.uz) caps family events at 200 guests, osh at 250 and double weddings at 250-300, and bans customs such as kuyov navkari, ota ko'rdi, sep yoydi and money or fabric distribution; do not ship templates that promote them. Website owners must remove illegal content (Law on Informatization, 2021; 24h state takedown orders). Tajikistan's 2007 wedding law caps restaurant guest numbers, so avoid marketing there. Ehson (memorial) invitations exist on Uzbek template sites and Kazakh ones (as ас / поминки); treat as an explicit scope decision.

## Tavsiyalar

- Position as a true visual constructor with an Uzbek cultural pack, not another form-and-template site. Ship ceremony presets (nikoh to'yi, fotiha, qiz uzatish and qiz oshi, nahor oshi, beshik, sunnat/xatna, yubiley, birthday) with default sections and ready wording in Uzbek Latin, Uzbek Cyrillic and Russian. Default hosts as 'X oilasi' or 'X xonadoni' with separate groom-side and bride-side sign-offs, plus mahalla, address and mo'ljal fields.
- Make multi-event invitations and guest groups a v1 differentiator: one invitation with several events (morning plov, girls' party, evening banquet), each with its own time, venue, map and RSVP, and guest groups that decide who sees which event. Add optional per-guest links (random token, never numeric) with a name greeting; this is sold as paid add-ons by Withlove (21,000 UZS per guest) and appears in e-invitation.uz.
- Render public invitation pages on the server (ASP.NET Core or an SSR layer) with per-invitation Open Graph tags in the initial HTML, and generate a 1200x630 JPEG (<200 KB) preview automatically from the couple's photo and names. Use versioned image URLs on every publish, allow the TelegramBot user agent, test in Telegram, WhatsApp and Instagram, and give hosts a Share panel (Telegram, WhatsApp, copy link, QR). Keep the Vue SPA only for the editor and dashboards.
- Slug design: random 8-10 character lowercase base32 (no ambiguous characters) for normal users; vanity [a-z0-9-] 3-30 characters for special or premium users, passed through an Uzbek apostrophe and Cyrillic transliteration normalizer, with a reserved-word list (app, admin, api, login, assets, static, ...), profanity and impersonation checks, and 301 redirects when a slug changes. Keep editor and admin under a separate prefix or subdomain so the flat /<slug> namespace stays clean. Price vanity as an add-on benchmarked against 100,000-170,000 UZS (Withlove 167,000), but start with manual admin grants.
- Build a script layer from day one: store each text with a script tag (uz-Latn, uz-Cyrl, ru), provide Latin to Cyrillic transliteration, and keep a pluggable mapping for the new Latin (Ş Ç Ö Ğ) in case the reform takes effect. Normalize ʻ ' ‘ ’ for search and slugs. Choose bundled fonts only after a fontTools check for U+02BB and Ў Қ Ғ Ҳ. Show a language switcher on public pages.
- Maps: store coordinates, venue name and mo'ljal; accept a pasted Yandex, 2GIS or Google link or a map pin picker; render three deep-link buttons (Yandex first, then 2GIS, then Google) and optionally a static preview. Avoid paid embed APIs in the MVP and test each deep link on real iOS and Android devices (coordinate order differs by provider).
- RSVP and notifications: coming / with spouse / with N guests / not coming, customizable questions per invitation (competitors: dietary, drinks, plus-ones), host notifications through a Telegram bot owned by the platform (deep-link /start <token> to attach a host), plus CSV/Excel export and per-event counts. Add a moderated wishes wall, a calendar (.ics) button and a to'yona card block that copies the number and warns hosts that the number is public.
- Auth: Telegram login plus Google plus email magic link; skip SMS OTP in the MVP because Eskiz is legal-entity only with a 1-2 month alpha-name wait. Reuse your existing role model (Developer/SuperAdmin above Admin, User, Special) with a full audit log of who did what, an impersonate-view for support, and manual plan grants.
- Payments in phases: Phase 0 (brother's wedding) has no payments, admin grants plans. Phase 1 adds manual card-to-card or Click/Payme transfer with receipt upload and an admin approval queue, the pattern mytaklif and e-taklifnomachi use. Phase 2 integrates Payme and Click once you hold a YaTT or legal entity with a settlement account (ask Payme whether self-employed qualifies). Model Plan, Entitlement, PaymentIntent and ProviderTransaction tables with idempotent callbacks, and load ubranch/uzbekistan-payment-skills into Claude Code or Gemini CLI when implementing. Ask an accountant about fiscal receipts.
- Retention and pricing hypotheses to validate: free draft with unlimited preview; free public window 72 hours with a small brand footer; paid plans unlock longer life (competitors: 2 months to 1 year; taklifnomachi.uz keeps links 6 months after the wedding) and features (music upload, gallery size, per-guest links, custom share preview, removal of the footer). Reference prices: 9,000-50,000 UZS for entry self-serve, 149,000-199,000 for a full-featured tier, 167,000 for a vanity slug. Treat these as hypotheses; the owner decides.
- Music: ship a licensed or commissioned library of 20-40 instrumental tracks (dutor, doira, nay, rubob styles, or CC0) and allow own uploads (MP3 or AAC up to about 8 MB, transcoded to 128 kbps AAC/Opus) with a rights warranty checkbox, a report button and a takedown workflow. Never commit audio to the repo. Handle browser autoplay with an 'open the envelope' intro whose tap starts audio (shakyrtu.kz documents this need; Jasmine and Kurasaki repos use the same envelope pattern).
- Design system: build an original vector ornament kit (islimi vines, girih geometry, almond/bodom, pomegranate and tulip suzani motifs, ganch-style arches) and 6-8 launch templates tied to ceremony types, with variants for traditional and modern audiences. Source ornament vocabulary from the research (islimi, girih, suzani pomegranate/iris/tulip, ganch carving) but draw originals so the public repo and templates stay license-clean. Offer dress-code palette and dark-safe contrast (WCAG AA) as Jasmine v3 does.
- Compliance and hosting: put the VPS in Contabo's EU region, document data minimization (names, phones, RSVP only), publish a privacy policy in Uzbek and Russian, define deletion after retention (for example 6 months after the event), and ask an Uzbek lawyer to confirm the March 2026 transfer conditions and any database-registration duty before public launch. Put images and audio behind Cloudflare or another CDN because of the roughly 100 ms Frankfurt-Tashkent round trip, and add abuse reporting plus a 24-hour takedown process for the UGC liability.
- Open-source readiness: env-only secrets with .env.example, secret-scanning in CI (gitleaks), no seeded default passwords, no audio or commercial fonts in the repo, a THIRD_PARTY_LICENSES manifest, SECURITY.md, and a decision on license before first public commit (permissive MIT/Apache vs AGPL-3.0 against SaaS cloning, or open-core with proprietary templates). Regional competitors show that unlicensed public repos with committed .env files are the norm to avoid.
- Go-to-market: use your brother's wedding as the reference case (screenshots, RSVP stats, shared Telegram link preview), run a Telegram channel and Instagram Reels demos, and add a reseller/designer role so OLX and Instagram made-to-order sellers (150,000-349,000 UZS) can produce invitations faster; consider a monthly agency plan like toi.com.kz (10,000 KZT per month). Courting banquet halls (to'yxona) and photographers as partners is a natural channel, though no source I read confirms how they buy.

## Xavflar

- Price compression and low willingness to pay: entry self-serve is 9,000-50,000 UZS and competitors give 24-72 hours free, so UX quality and ceremony fit must carry the differentiation, not price.
- Alphabet reform uncertainty: the new Latin (Ş Ç Ö Ğ) law passed the Senate on 10 Sep 2026 but signature and effective date were not confirmed in what I read; text storage, fonts, slug normalization and templates may need a migration path.
- Personal-data law interpretation: sources disagree whether abroad-storage conditions are cumulative; the March 2026 amendments are new and I found no information on database registration or penalties. RSVP names and phone numbers are personal data under Uzbek law, and guests are Uzbek citizens.
- Payment and SMS onboarding barriers: Payme, Click and Uzum require a registered business and settlement account, contract and moderation can take weeks, and Eskiz sells only to legal entities with a 1-2 month alpha-name wait. Fiscal receipt obligations may apply and were not fully verified.
- Music copyright exposure: user uploads and any bundled commercial songs can trigger takedown or liability, and enforcement against performers at weddings is rising. The competitor norm of shipping commercial tracks is not a safe precedent, especially for a repo that will go public.
- User-generated content liability: website owners must remove illegal content and can receive 24-hour state takedown orders; a platform with public invitation pages can be abused for spam, impersonation or phishing under your domain. Need moderation, reporting and rate limits.
- Telegram dependency: link previews are cached and @WebpageBot refresh has a reproducible bug as of 3 Oct 2026; Telegram login and SMS are being changed or monetized in places; Telegram is blocklisted for some content in Uzbekistan per reporting. Keep email and web fallbacks.
- Infrastructure: a single Contabo VPS in Europe means about 100 ms round trip to Tashkent (2023 benchmark), a single point of failure for event-day traffic spikes (invitations are opened in bursts after being shared) and media-heavy pages on slow mobile networks.
- Privacy of guests and hosts: sequential IDs expose other people's invitations (e-taklif), per-guest links and RSVP lists leak if tokens are guessable, and publishing to'yona card numbers invites fraud.
- Cultural and regulatory sensitivity: guest caps (200/250/300) and banned customs under Cabinet Resolution 589; Tajikistan's strict wedding law; religious sensitivity around music and imagery for nikoh; ehson (memorial) templates are a tone and moderation risk. These are my inferences from the sources, not verified legal advice.
- Competitor claims are unverified marketing: '12,000+ events', '500 templates', delivery times and refund policies are self-reported; several sites were unreachable or returned only titles, so the competitive picture is incomplete (see verificationNotes).
- Brother's wedding timeline: building the full platform risks missing the event; need a hard cut-line for a usable v0 that renders that wedding from the real data model, not a hard-coded page.

## Egasi uchun ochiq savollar

- When is your brother's wedding, how many guests, which languages and scripts do guests need (Uzbek Latin, Cyrillic, Russian), how many events (nahor oshi, qiz oshi, evening banquet), which map app do guests use, and do you need per-guest links for it? This sets the v0 cut-line.
- Launch markets: Uzbekistan only, or also Kazakhstan, Kyrgyzstan, Russia soon (KZT/RUB pricing, kk/ky languages, 2GIS-first maps)?
- Business model: is the generator free for all with paid extras, or free draft and pay-to-publish? What are your target prices, and what is the free public window (72 hours, 7 days)?
- Who counts as special users and how are they flagged: manual flag by you, invite or coupon codes, paid vanity-slug add-on, or all three? Should special users be able to resell?
- Do you have, or will you register, a YaTT, self-employed status or a legal entity so Payme, Click and Eskiz can be connected? If not, are manual payment approvals acceptable at launch?
- Domain and brand: which name and TLD (.uz costs roughly $29-$203 per year depending on registrar; .com or others are cheaper)? Do you want a separate subdomain for the editor (for example app.<domain>) to keep /<slug> clean?
- Hosting: comfortable keeping guest data on a Contabo EU server under the March 2026 transfer rules after a lawyer's review, or do you prefer an in-country VPS for the guest-data database?
- Retention: how long should an invitation stay online after the event, and what is deleted when it expires (RSVP data, photos, audio)?
- Scope: include ehson (memorial) templates and other sensitive ceremony types, or only celebrations? Include corporate and birthday presets at launch?
- Music: who supplies the library (CC0, commission local musicians, license a catalog), do you allow user uploads from day one, and what is your takedown policy?
- Open-source: when you go public, which license (permissive, AGPL, or open-core with proprietary premium templates), and will templates, ornaments and fonts be open too?
- Telegram bot: are you comfortable depending on Telegram for host notifications and login (with email as backup), and what should the bot be named?
- Do you want white-glove made-to-order design services yourself alongside the self-service generator, or purely self-service plus a future designer/reseller marketplace?
- Is a script-conversion tool (Latin, Cyrillic, new Latin) in scope for v1, or only manual translation of text per language?

## Topilgan manbalar (48 ta, foydalilik bo'yicha saralangan)

| # | Nomi | Turi | Foydalilik | Region | Stack | Litsenziya | ⭐ | Oxirgi faollik | Narx |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [taklifnoma.net](https://taklifnoma.net/uz) | product | 5 | Uzbekistan |  |  |  |  | Starter free (30 guests, 1 template); Premium 149,000 UZS (200 guests, music, custom link); VIP 299,000 UZS (unlimited guests, love story, effects); per-template 59,000-89,000 UZS (Nikoh 89,000, Fotiha 85,000, Qiz uzatish 79,000, Nahor oshi 79,000, Beshik 75,000, Sunnat 69,000, Yubiley 69,000, Tug'ilgan kun 59,000) |
| 2 | [taklifnomachi.uz](https://taklifnomachi.uz/uz) | product | 5 | Uzbekistan |  |  |  |  | Standart 199,000 UZS (list 230,000); Premium 349,000 (list 440,000); VIP from 599,000; 4th edit 30,000 |
| 3 | [e-invitation.uz](https://e-invitation.uz/) | product | 5 | Uzbekistan |  |  |  |  | Ready design 150,000 UZS; specialist-adapted 500,000; individual design 1,600,000; Love Story 1-minute animation 1,500,000 |
| 4 | [Uzbekistan data localization 2026 (Dentons and Settle Advisory)](https://settleadvisory.com/news-en/localization-of-personal-data-in-uzbekistan-transition-to-a-more-flexible-regulatory-model/) | article | 5 | Uzbekistan |  |  |  |  |  |
| 5 | [Gazeta.uz: Senate approves new Uzbek alphabet](https://www.gazeta.uz/en/2026/09/10/uzb-alphabet/) | article | 5 | Uzbekistan |  |  |  |  |  |
| 6 | [e-taklif.uz (and constructor.e-taklif.uz)](https://e-taklif.uz/) | product | 4 | Uzbekistan |  |  |  |  | Site invitation from 95,000 UZS (home page) and image invitations from 20,000 UZS (constructor subdomain); the two figures refer to different products |
| 7 | [e-taklifnomachi.uz](https://e-taklifnomachi.uz/) | product | 4 | Uzbekistan |  |  |  |  | 9,000 UZS / 2 months (standard); 40,000 UZS / 2 months (premium) |
| 8 | [taklifiy.uz](https://taklifiy.uz/) | product | 4 | Uzbekistan, Kazakhstan, Russia |  |  |  |  | Online free; paper printing paid; marketplace commission not stated |
| 9 | [mytaklif.uz](https://mytaklif.uz/) | product | 4 | Uzbekistan |  |  |  |  | 50,000 UZS one-time (per GitHub README, not the site) |
| 10 | [Withlove Uz](https://convex-performance-255074.framer.app/uz-uz/) | product | 4 | Uzbekistan |  |  |  |  | Template site 679,000 UZS; custom link 167,000; personalized greeting 21,000 per guest; extra block 70,000 |
| 11 | [shakyrtu.kz](https://shakyrtu.kz/) | product | 4 | Kazakhstan |  |  |  |  | From 3,000 KZT; 5,000 KZT designs differ only in look |
| 12 | [toi.com.kz](https://toi.com.kz/ru/) | product | 4 | Kazakhstan |  |  |  |  | Standard 2,990 KZT; Premium 3,990; VIP 4,990; full access 10,000 KZT per month |
| 13 | [IslamAsankojoev/invitation](https://github.com/IslamAsankojoev/invitation) | repo | 4 | CIS (Russian-language README) | Next.js 15, TypeScript, Tailwind 4, shadcn/ui, Prisma, Postgres, dnd-kit, Auth.js | none | 0 | 2026-10-11 (created 2026-10-02) |  |
| 14 | [ubranch/uzbekistan-payment-skills](https://github.com/ubranch/uzbekistan-payment-skills) | repo | 4 | Uzbekistan |  | MIT | 13 | 2026-10-04 |  |
| 15 | [Payme Business](https://business.payme.uz/en) | other | 4 | Uzbekistan |  |  |  |  | 1%-2% commission |
| 16 | [Eskiz.uz SMS](https://eskiz.uz/uz/sms) | other | 4 | Uzbekistan |  |  |  |  | 95 UZS / SMS; 175 UZS advertising |
| 17 | [Kursiv Media: economics of weddings in Tashkent (April 2025)](https://uz.kursiv.media/2025-04-29/ekonomika-svadeb-v-tashkente-skolko-stoit-torzhestvo-i-kto-na-etom-zarabatyvaet-v-2025-godu/) | article | 4 | Uzbekistan |  |  |  |  |  |
| 18 | [Telegram link-preview guidance (OG images and @WebpageBot)](https://htmlcsstoimage.com/features/og-images-for-telegram) | article | 4 |  |  |  |  |  |  |
| 19 | [e-taklifnomalar.uz](https://e-taklifnomalar.uz/) | product | 3 | Uzbekistan |  |  |  |  |  |
| 20 | [taklifla.uz](https://taklifla.uz/) | product | 3 | Uzbekistan |  |  |  |  |  |
| 21 | [invitely.uz](https://www.invitely.uz/) | product | 3 | Uzbekistan |  |  |  |  |  |
| 22 | [OLX.uz individual sellers](https://www.olx.uz/d/oz/obyavlenie/website-taklifnoma-ID47a1Q.html) | social | 3 | Uzbekistan |  |  |  |  | 150,000 UZS negotiable (site); from about 20,000 UZS (reels, per search snippet) |
| 23 | [Amorika (Kazakhstan page)](https://amorika.love/kz/) | product | 3 | Kazakhstan |  |  |  |  | 2,499 or 3,199 KZT per site (page shows both); access 1 year |
| 24 | [WedWed (wedwed.kz / wedwed.ru)](https://wedwed.kz/) | product | 3 | Kazakhstan/Russia |  |  |  |  | 4,980 RUB shown on the .kz page |
| 25 | [invite.kg](https://invite.kg/) | product | 3 | Kyrgyzstan |  |  |  |  |  |
| 26 | [justinvite.ru](https://justinvite.ru/wedding) | product | 3 | Russia |  |  |  |  | Lite 450 RUB (promo to 31 Oct 2026), Optima 1,900 RUB, Pro 4,900 RUB |
| 27 | [Tuxtamurod-Jurayev/Taklifnoma (mytaklif.uz source)](https://github.com/Tuxtamurod-Jurayev/Taklifnoma) | repo | 3 | Uzbekistan | React 19, TypeScript, Vite 8, Tailwind, React Router 7, Supabase | none (copyright notice) | 0 | 3 commits, 2026 |  |
| 28 | [pfn0777/Online-taklifnoma (Jasmine Taklifnoma v3)](https://github.com/pfn0777/Online-taklifnoma) | repo | 3 | Uzbekistan | HTML/CSS/JS, Supabase, Vercel serverless | none shown | 0 | 8 commits on main |  |
| 29 | [Muhammadali-Akbarov/payme-pkg and paytechuz/payme-pkg](https://github.com/PayTechUz/payme-pkg) | library | 3 | Uzbekistan |  | MIT (paytechuz fork); original license not shown | 110 | 2026-09-03 (paytechuz) |  |
| 30 | [Click developer docs (docs.click.uz) and Uzum developer portal](https://developer.uzumbank.uz/en/) | other | 3 | Uzbekistan |  |  |  |  |  |
| 31 | [Telegram Gateway](https://core.telegram.org/gateway) | other | 3 |  |  |  |  |  | $0.01 per delivered code (listed) |
| 32 | [Anhor.uz: guest-count limits (Cabinet Resolution 589, 16 Sep 2024)](https://anhor.uz/uzl/news/endi-nechtagacha-mehmon-chaqirish-mumkin/) | article | 3 | Uzbekistan |  |  |  |  |  |
| 33 | [Kun.uz: authors' rights at weddings](https://kun.uz/73286774) | article | 3 | Uzbekistan |  |  |  |  |  |
| 34 | [Gazeta.uz: 1% turnover tax for YaTT and self-employed from 2026](https://www.gazeta.uz/ru/2025/08/11/business/) | article | 3 | Uzbekistan |  |  |  |  |  |
| 35 | [cctld.uz FAQ (.uz domains)](https://cctld.uz/faq/?lang=eng) | other | 3 | Uzbekistan |  |  |  |  | $29-$203 per year depending on registrar |
| 36 | [Yandex Maps launch-URL docs](https://yandex.com/dev/yandex-apps-launch/maps/doc/concepts/yandexmaps-web.html) | other | 3 | Uzbekistan |  |  |  |  |  |
| 37 | [StatCounter Uzbekistan mobile OS share](https://gs.statcounter.com/os-market-share/mobile/uzbekistan) | other | 3 | Uzbekistan |  |  |  |  |  |
| 38 | [Instagram sellers (@taklifnoma.uzb, @first_taklifnomalari)](https://www.instagram.com/taklifnoma.uzb/) | social | 2 | Uzbekistan |  |  |  |  |  |
| 39 | [Other Kazakh services (shaqyru24.kz, shaqyru.kz, toyga-shaqyru.kz, qonaqbol.kz, toi-invite.kz)](https://shaqyru24.kz/en/blog/shaqyru-zeinet-zhasy) | product | 2 | Kazakhstan |  |  |  |  |  |
| 40 | [pozovi-vseh.ru (nikah page)](https://pozovi-vseh.ru/priglashenie-na-nikah) | product | 2 | Russia |  |  |  |  | From 2,900 RUB (search listing) |
| 41 | [jahongirzohidov07-ui/taklifnoma](https://github.com/jahongirzohidov07-ui/taklifnoma) | repo | 2 | Uzbekistan | Static HTML/JS (no build) | none shown | 0 |  |  |
| 42 | [Kurasaki91/taklifnoma](https://github.com/Kurasaki91/taklifnoma) | repo | 2 | Uzbekistan |  | none | 0 | 2026-10-08 |  |
| 43 | [HumoyunMamasodiqov/elektron-taklifnoma](https://github.com/HumoyunMamasodiqov/elektron-taklifnoma) | repo | 2 | Uzbekistan |  | none | 15 | 2025-09-24 |  |
| 44 | [nikito4kv/wedding_invite](https://github.com/nikito4kv/wedding_invite) | repo | 2 | CIS | Next.js, TypeScript | none | 0 | 2026-05-09 |  |
| 45 | [Nodirbek-Abdulaxadov/Messager.EskizUz](https://github.com/Nodirbek-Abdulaxadov/Messager.EskizUz) | library | 2 | Uzbekistan | C# | MIT | 10 | 2026-05-13 |  |
| 46 | [Playmobile SMS](https://playmobile.uz/instruction/) | other | 2 | Uzbekistan |  |  |  |  |  |
| 47 | [Kun.uz: draft law on online platforms (2025)](https://kun.uz/en/news/2025/05/12/from-blocking-to-throttling-uzbekistans-new-approach-to-online-platform-regulation) | article | 2 | Uzbekistan |  |  |  |  |  |
| 48 | [Tajikistan wedding restrictions (CurrentTime reporting)](https://www.currenttime.tv/a/tajikistan-wedding-ban/30635710.html) | article | 1 | Tajikistan |  |  |  |  |  |

## Manbalar tafsiloti

### 1. taklifnoma.net

- URL: https://taklifnoma.net/uz
- Self-service builder with 11 ceremony templates (nikoh, qiz uzatish, sunnat, beshik, yubiley, nahor oshi, fotiha, birthday, iftorlik, aqiqa, bitiruv). Live RSVP dashboard (coming/not/pending) with Excel export. Music library of 20+ licensed tracks or own upload on paid plans. Dress-code palette. UI in uz/ru/en. Claims 12,000+ events hosted (self-reported). The page did not mention a map feature.
- **Funksiyalar:** Per-ceremony templates priced individually; Guest cap on free tier; Realtime RSVP counts + Excel export; Custom link in Premium; Edit, delete or update guest list any time; Responsive from 320px
- **Olish mumkin bo'lgan g'oyalar:** Ceremony-specific starter templates with different default sections; Free tier guest cap as upsell lever; Live RSVP counter and export; Dress-code color palette block
- **Tekshiruv:** Fetched 2026-10-11; prices and claims are the vendor's own

### 2. taklifnomachi.uz

- URL: https://taklifnomachi.uz/uz
- Made-to-order sayt-taklifnoma ordered through Telegram, not a self-service constructor. Three packages with 24h delivery (VIP 2-3 days), 3 free edits then 30,000 UZS, 50% prepay by Click/Payme/card, and a refund promise after 3 failed redesigns. RSVP button with guest list, Yandex Maps route plus Yandex/Google navigator button. Link stays live 6 months after the wedding. VIP gets a personal subdomain (name.taklifnomachi.uz), custom design, 10-15s video invitation.
- **Funksiyalar:** Standard: template, edit names/date/address, Yandex route, RSVP; Premium adds music, countdown, gallery, love story, wishes; VIP: custom design, video, guest list management, personal subdomain, unlimited edits; Uzbek, Russian or both languages; Filters: To'y, Nikoh, Tug'ilgan kun, Sunnat to'yi, Korxona
- **Olish mumkin bo'lgan g'oyalar:** Retention promise: link live 6 months after event; Vanity subdomain/slug as a visible premium perk; Free preview before final payment; Edit-count policy
- **Tekshiruv:** Fetched 2026-10-11 (RU and UZ pages)

### 3. e-invitation.uz

- URL: https://e-invitation.uz/
- Most feature-parallel competitor found. Three tiers: self-serve constructor with ready design, specialist adaptation, fully individual design. Constructor has 13 listed features including per-guest personal links with the guest's name, RSVP replies to Telegram and the cabinet, music from a list or own file, up to 6 photos, to'yona card-number field, choice of share image and text, free edits after payment, preview on phone before paying. 7 designs (5 nikoh, 1 nahor oshi, 1 xatna). Interface/content languages include Uzbek Latin and Cyrillic, Russian, English, with a switcher showing Kazakh, Tajik, Kyrgyz and Turkmen. Blog includes an invitation-wording guide (July 2026).
- **Funksiyalar:** Per-guest personalized links; RSVP into Telegram + web cabinet; Own audio upload or list; Custom share-preview image and text; Uzbek Cyrillic support
- **Olish mumkin bo'lgan g'oyalar:** Per-guest links with name greeting; Share-preview customization at publish time; Pay only after preview, edits free after payment; Cyrillic plus Russian as first-class languages
- **Tekshiruv:** Fetched 2026-10-11; map provider not stated on page

### 4. Uzbekistan data localization 2026 (Dentons and Settle Advisory)

- URL: https://settleadvisory.com/news-en/localization-of-personal-data-in-uzbekistan-transition-to-a-more-flexible-regulatory-model/
- Amendments to Art. 27-1 of the Law on Personal Data end blanket in-country storage. Mandatory localization remains for biometric, genetic and telecom-user data; other data may be stored or processed abroad under conditions. Settle Advisory says all three conditions apply together (security requirements, international standards, state oversight). A search summary of the Dentons article (HTTP 403 on fetch) reports effect from 27 Mar 2026 and a Cabinet Resolution 415 (29 Jul 2026) with 49 adequate jurisdictions including the EU. Penalties and database-registration duties were not found.
- **Tekshiruv:** Settle Advisory fetched; Dentons and 49-country list only via search summary; sources conflict on cumulative conditions

### 5. Gazeta.uz: Senate approves new Uzbek alphabet

- URL: https://www.gazeta.uz/en/2026/09/10/uzb-alphabet/
- Reports a 28-letter alphabet with one apostrophe: SH to Ş, CH to Ç, Oʻ to Ö, Gʻ to Ğ; NG kept as a combination. Existing documents stay valid; signs may stay until worn out. Sent to the president; effective date and signature not stated in this article. Other outlets report school textbooks switching by 2031 and effect six months after publication.
- **Tekshiruv:** Fetched 2026-10-11; single detailed source for the letter changes

### 6. e-taklif.uz (and constructor.e-taklif.uz)

- URL: https://e-taklif.uz/
- Claims about 500 free and paid templates. Ceremony pages: nikoh, qiz uzatish, sunnat, beshik, yubiley, nahor oshi. Creation is a short form (names, start time, hall name and address, organizers, optional 2GIS or Yandex link, cropped photo), not a visual editor. Public pages use sequential numeric IDs (/t/1725, /s/13080), so they are enumerable. Sample page has sections for event details, gallery, RSVP (alone / with spouse / not coming, name, address), guest wishes (/t/1725/tilaklar), a Yandex Navi link, couple Instagram links and a call-to-action to order a similar invitation. Music page lists commercial songs. Orders via Telegram.
- **Funksiyalar:** Form-to-page generator; Music library with 15+ commercial tracks per page; Image-invitation product sold separately; Viral CTA on invitation page
- **Olish mumkin bo'lgan g'oyalar:** Per-event-type entry forms; Wishes page per invitation; Optional 'Made with <brand>' CTA on free tier
- **Tekshiruv:** Fetched 2026-10-11 (home, nikoh, sunnat, musics, sample /t/1725); pricing claims conflict between pages

### 7. e-taklifnomachi.uz

- URL: https://e-taklifnomachi.uz/
- Cheap time-boxed subscription model. Standard templates 9,000 UZS for 2 months with the first 72h free and no card required; Premium templates 40,000 UZS for 2 months, no free trial but free preview, payment needed only to open to guests. Features: music, interactive map, countdown, photo gallery, one link for unlimited guests. Wedding, birthday, fotiha and sunnat templates. Payment through Click. After expiry the link closes. A search snippet described a 1-month 9,000 plan with a receipt sent via Telegram, which conflicts with the fetched page.
- **Funksiyalar:** 72h free window; Premium locked until payment; Uzbek or Russian premium texts; Templates: Classic Wedding, Minimal Wedding, Birthday Shine, Luxury Gold
- **Olish mumkin bo'lgan g'oyalar:** Free 72h public window as acquisition hook; Premium templates previewable but gated at publish
- **Tekshiruv:** Fetched 2026-10-11; /templates page lists 4 templates and categories (To'y, Nikoh, Tug'ilgan kun, Fotiha, Chaqaloq marosimi, Korporativ)

### 8. taklifiy.uz

- URL: https://taklifiy.uz/
- Online invitations free, paid only for made-to-order printed invitations. Template marketplace where sellers upload templates after review and have a seller dashboard and plans. Coin balance top-ups through Payme only, in UZS. Gives a link plus QR code. UI in Uzbek, Russian, Kazakh, English. Serves Uzbekistan, Kazakhstan and Russia. Telegram channel t.me/taklifiy.
- **Funksiyalar:** Marketplace for third-party designers; Payme-funded coin wallet; QR code for each invitation; No-refund-after-publish digital policy
- **Olish mumkin bo'lgan g'oyalar:** Designer/seller role and template marketplace later; Wallet or credits instead of subscriptions
- **Tekshiruv:** Fetched 2026-10-11; RSVP, music and map not mentioned on page

### 9. mytaklif.uz

- URL: https://mytaklif.uz/
- Wedding and nikoh site-invitation service. The homepage fetch returned only a tagline; details come from its public GitHub README: constructor at /create with live split preview and 8 designs, background music choices, guest page /t/:slug with countdown, calendar export, Google/Yandex map links, schedule, gallery, RSVP, wishes wall and Telegram/WhatsApp share; admin /cpanel approves invitations after payment. One-time fee 50,000 UZS.
- **Funksiyalar:** One-time fee model; Admin approval after manual payment; Calendar export button
- **Olish mumkin bo'lgan g'oyalar:** Calendar (.ics) export; Simple one-time pricing; Manual payment approval queue for the early phase
- **Tekshiruv:** Homepage fetch gave title only; features from repo README

### 10. Withlove Uz

- URL: https://convex-performance-255074.framer.app/uz-uz/
- Tashkent made-to-order site invitations delivered in 1 day, sent via Telegram. Hosted on a generic Framer address, so verify the business before relying on it. Price list shows a vanity link and per-guest personalization as paid add-ons, which is direct evidence of what customers pay for.
- **Funksiyalar:** Custom-named link e.g. withlove.uz/artur-eva; Personalized greeting per guest; Removable or addable blocks
- **Olish mumkin bo'lgan g'oyalar:** Price vanity slugs as an add-on; Per-guest greeting as a paid or premium feature
- **Tekshiruv:** Fetched 2026-10-11

### 11. shakyrtu.kz

- URL: https://shakyrtu.kz/
- Kazakh self-build constructor. Ceremonies: үйлену той, қыз ұзату, мерейтой, тұсаукесер, бесік той, сүндет той, туған күн; 38 wedding designs. RSVP 'Келесіз бе?' (alone, with spouse, no) with guest list in the Қонақтар section and a Telegram bot. Music starts after first tap because of browser autoplay rules; an 'envelope' trick enables immediate playback. Sites stored 6 months, edits allowed 2 months, shared via link plus PIN.
- **Funksiyalar:** Envelope-open gesture for autoplay; Telegram bot for guest list; PIN code on shared link
- **Olish mumkin bo'lgan g'oyalar:** Envelope intro as the audio-unlock gesture; Optional PIN or private mode; Edit window vs retention window
- **Tekshiruv:** Fetched 2026-10-11

### 12. toi.com.kz

- URL: https://toi.com.kz/ru/
- Kazakh constructor, free to build and pay to activate, with an agency plan. About 121 templates across 12 categories including қыз ұзату, сүндет той, тұсаукесер, бесік той, сырға салу, ас and gender reveal. Custom link only in Premium.
- **Funksiyalar:** Free build, pay to activate; Agency unlimited plan; Custom link tier; Large ceremony taxonomy
- **Olish mumkin bo'lgan g'oyalar:** Organizer/agency subscription for wedding planners and designers; Pay-to-activate funnel
- **Tekshiruv:** Fetched 2026-10-11

### 13. IslamAsankojoev/invitation

- URL: https://github.com/IslamAsankojoev/invitation
- Closest concept to this project: invitation-site constructor MVP. Organizer edits in a drag-and-drop editor with autosave, gets a link, guests hear music and submit RSVP, organizer sees answers. Uses Auth.js with Google, Prisma + PostgreSQL, Zod, Vitest and Playwright. Brand new, no license.
- **Olish mumkin bo'lgan g'oyalar:** Autosave editor flow; Template seeds per template; E2E tests on mobile viewport
- **Tekshiruv:** gh repo view and README read 2026-10-11

### 14. ubranch/uzbekistan-payment-skills

- URL: https://github.com/ubranch/uzbekistan-payment-skills
- MIT-licensed agent skills (SKILL.md plus references) for Payme and Click, built for Claude Code, Codex, Cursor and Gemini CLI. Payme Merchant API (six methods, SetFiscalData, IP whitelist, error codes) and Subscribe API; Click Shop API (Prepare/Complete, sandbox, 15-scenario Postman collection), Merchant API, Checkout; fiscalization via IKPU/OFD. Says official docs were checked 2026-10-05 and flags conflicts in Click's docs. Directly usable for AI-assisted implementation.
- **Olish mumkin bo'lgan g'oyalar:** Load these skills into Claude Code or Gemini CLI when building payments
- **Tekshiruv:** Fetched 2026-10-11

### 15. Payme Business

- URL: https://business.payme.uz/en
- Merchant onboarding page: commission 2.0% for e-commerce with billing (Telegram bot, online shop), 1.5% without billing, 1% for Payme GO and in-person QR; funds in 1 banking day; contract on paper or via didox with e-signature; Merchant API, Subscribe API, CMS plugins and sandbox. Required documents suggest registered entities; YaTT/self-employed eligibility is not stated.
- **Tekshiruv:** Fetched 2026-10-11

### 16. Eskiz.uz SMS

- URL: https://eskiz.uz/uz/sms
- HTTP/HTTPS SMS API at 95 UZS per message to all operators and 175 UZS for advertising SMS to Ucell/Uzmobile/Mobiuz; service only for legal entities; alpha-name approval by operators takes 1-2 months. A community note says tokens last about 30 days, default sender 4546, and delivery callbacks are unsigned.
- **Tekshiruv:** Page fetched 2026-10-11; API details from community repos

### 17. Kursiv Media: economics of weddings in Tashkent (April 2025)

- URL: https://uz.kursiv.media/2025-04-29/ekonomika-svadeb-v-tashkente-skolko-stoit-torzhestvo-i-kto-na-etom-zarabatyvaet-v-2025-godu/
- Market context: 22,352 marriages in Tashkent in 2023 and 22,755 in 2024; average wedding for 150-200 guests about $5-10k; banquet $30-50 per head; videographer $100-150; one couple spent about $8k on morning plov (200), a girls' party (50) and an evening banquet (100). An invitation site at 150-350k UZS is a rounding error in this budget, and the article gives no figures for invitations.
- **Tekshiruv:** Fetched 2026-10-11

### 18. Telegram link-preview guidance (OG images and @WebpageBot)

- URL: https://htmlcsstoimage.com/features/og-images-for-telegram
- Third-party guidance: og: tags must be in server-returned HTML with absolute og:image URLs, 1200x630 is a safe size, Telegram caches previews, and @WebpageBot refresh sometimes fails (Telegram bug tracker thread still reproducible 3 Oct 2026). Do not block the TelegramBot user agent.
- **Tekshiruv:** Search summaries; no official Telegram spec found

### 19. e-taklifnomalar.uz

- URL: https://e-taklifnomalar.uz/
- Online wedding, birthday and anniversary invitations, 12+ templates, first 24 hours free, guest wishes section, 24/7 support claim, says it started in 2021.
- **Funksiyalar:** 24h free window; Wishes section
- **Olish mumkin bo'lgan g'oyalar:** Free first day
- **Tekshiruv:** Fetch returned HTTP 503; details are from search snippets only

### 20. taklifla.uz

- URL: https://taklifla.uz/
- Claims curated designer templates for to'y, nikoh, beshik, sunnat, yubiley with RSVP, music, map and timer. Fetch returned only the page title, so features and prices are unverified.
- **Tekshiruv:** Search snippet and page title only

### 21. invitely.uz

- URL: https://www.invitely.uz/
- Sells wedding invitation sites that stay live 3 months, built in up to 72 hours; RSVPs can go to email, a Telegram bot or a Telegram group; edits to text, photos, dress code and form questions included. The site served a self-signed certificate when fetched.
- **Funksiyalar:** RSVP to Telegram bot or group; Form questions customizable
- **Olish mumkin bo'lgan g'oyalar:** Custom RSVP questions per invitation
- **Tekshiruv:** Search snippet only; fetch failed (self signed certificate)

### 22. OLX.uz individual sellers

- URL: https://www.olx.uz/d/oz/obyavlenie/website-taklifnoma-ID47a1Q.html
- Freelancers sell website invitations for nikoh, sunnat and fotiha at about 150,000 UZS (negotiable) and video or reels invitations from about 20,000 UZS, ordering through Telegram. Shows the made-to-order long tail that a self-service constructor can undercut or enable as resellers.
- **Tekshiruv:** One listing fetched; the second listing returned HTTP 410

### 23. Amorika (Kazakhstan page)

- URL: https://amorika.love/kz/
- Single-tariff site invitation with all templates and blocks, 1-year access, unique link per guest, RSVP plus questionnaire, guest table in the cabinet, wish list with gift reservation, dress-code palette, calendar add, countdown, schedule, map. RU/KZ/BY switcher. Sends via Telegram, Max, SMS, email.
- **Funksiyalar:** Wish list with reservation; Questionnaire; Unique guest links
- **Olish mumkin bo'lgan g'oyalar:** Questionnaire block (food allergies, plus-ones); Calendar integration
- **Tekshiruv:** Fetched 2026-10-11

### 24. WedWed (wedwed.kz / wedwed.ru)

- URL: https://wedwed.kz/
- Constructor with deletable blocks (cover, love story, schedule, dress code, questionnaire, greeting), configurable RSVP questions, Telegram bot and dashboard with guest stats, personalized greetings per guest, unique domain chosen by the couple, 1 year runtime, PDF save. Music playback flagged 'coming soon' in the FAQ.
- **Funksiyalar:** RSVP questions configurable or turned off; Telegram bot stats; Unique name-based address
- **Tekshiruv:** Fetched 2026-10-11

### 25. invite.kg

- URL: https://invite.kg/
- Kyrgyz invitation maker ('Инвайт Студия'), around 5 minutes to create, with a designers section. Ceremonies: той, үйлөнүү, кыз узатуу, бешик той, юбилей, ифтар, ажы той. Instagram and Lalafo sellers offer WhatsApp-ordered electronic and video invitations in Kyrgyz and Russian.
- **Tekshiruv:** Fetched 2026-10-11; pricing not on the page

### 26. justinvite.ru

- URL: https://justinvite.ru/wedding
- Russian constructor with RSVP tracking, online guest seating, site stored indefinitely. Its blog has an nikah page and text templates. Shows Russian-language price range for reference.
- **Tekshiruv:** Fetched 2026-10-11

### 27. Tuxtamurod-Jurayev/Taklifnoma (mytaklif.uz source)

- URL: https://github.com/Tuxtamurod-Jurayev/Taklifnoma
- Source of a live Uzbek product: constructor, guest page, admin /cpanel with statistics, payment approval, RSVP list and wishes moderation. Marked 'all rights reserved'. The README embeds a Supabase URL and anon key and the .env is listed in the repo, a cautionary example for a repo that will go public.
- **Tekshiruv:** Fetched 2026-10-11

### 28. pfn0777/Online-taklifnoma (Jasmine Taklifnoma v3)

- URL: https://github.com/pfn0777/Online-taklifnoma
- Uzbek wedding invitation with envelope-open animation, countdown, Yandex Maps venue, program, wishes stored in Supabase, to'yona card number with one-tap copy, uz/ru via ?lang=, Open Graph tags, WCAG AA contrast, prefers-reduced-motion. Admin panel on Supabase Auth. Search listing noted a default admin password of 1234 in admin.js. Music file present but disabled.
- **Olish mumkin bo'lgan g'oyalar:** Envelope intro; Accessible contrast and reduced-motion handling; ?lang= link parameter; Card number copy block
- **Tekshiruv:** Fetched 2026-10-11

### 29. Muhammadali-Akbarov/payme-pkg and paytechuz/payme-pkg

- URL: https://github.com/PayTechUz/payme-pkg
- Python/Django Payme Merchant and Subscribe API packages (110 and 43 stars; paytechuz version is MIT). The .NET ecosystem for Uzbek payments is thin (a small BakhodirovDev/click_dotnet_sdk, MIT, 0 stars), so these are protocol references for a hand-written ASP.NET implementation.
- **Tekshiruv:** gh search metadata; code not read

### 30. Click developer docs (docs.click.uz) and Uzum developer portal

- URL: https://developer.uzumbank.uz/en/
- Click Shop API uses Prepare then Complete callbacks with an MD5 signature and error codes (0, -1, -2, -4, -5, -6, -9 per third-party tables); Uzum has a redirect Checkout API (amounts in tiyin) and a Merchant API. The official Click and Uzum pages could not be fetched, so details come from third-party libraries.
- **Tekshiruv:** Search results and third-party code only; verify on official docs

### 31. Telegram Gateway

- URL: https://core.telegram.org/gateway
- Verification codes delivered through Telegram at $0.01 per delivered code, billed only for delivered codes; only for numbers registered on Telegram; price can vary by country and change without notice; a reachability check bills in advance. A July 2026 report says Telegram is testing paid SMS login for some users including in Uzbekistan.
- **Tekshiruv:** Search results only

### 32. Anhor.uz: guest-count limits (Cabinet Resolution 589, 16 Sep 2024)

- URL: https://anhor.uz/uzl/news/endi-nechtagacha-mehmon-chaqirish-mumkin/
- Family events capped at 200 guests, osh at 250, double weddings and hashar at 250-300; names banned customs (kuyov navkari, ota ko'rdi, sep yoydi, distributing money or fabric). No penalties stated; effective date not confirmed.
- **Tekshiruv:** Fetched 2026-10-11

### 33. Kun.uz: authors' rights at weddings

- URL: https://kun.uz/73286774
- Coverage of authors' rights enforcement at weddings and a related daryo.uz report of 10 performers referred for licence revocation (May 2025). Relevant to background music policy; current royalty rules for weddings were not confirmed.
- **Tekshiruv:** Search results only

### 34. Gazeta.uz: 1% turnover tax for YaTT and self-employed from 2026

- URL: https://www.gazeta.uz/ru/2025/08/11/business/
- Turnover tax of 1% for YaTT and self-employed with annual turnover up to 1 bn UZS from 2026; related reporting says YaTT/self-employed need a special payment QR code but Payme/Click/Uzum QR codes need not be removed. List of permitted self-employed activities was cut from 104 to 72 items, with e-platform retail added.
- **Tekshiruv:** Search results only

### 35. cctld.uz FAQ (.uz domains)

- URL: https://cctld.uz/faq/?lang=eng
- Registry FAQ: any natural or legal person can register, registrars set prices, terms 1-10 years, 7 working-day grace after expiry. Reseller prices found range from about $29 to about $203 per year (Regery $28.99 registration, 101domain $68.49, atakdomain $63.99, Gandi $202.99); renewal often higher. Some registrars ask individuals for passport copies.
- **Tekshiruv:** Search results only

### 36. Yandex Maps launch-URL docs

- URL: https://yandex.com/dev/yandex-apps-launch/maps/doc/concepts/yandexmaps-web.html
- Documents yandex.ru/maps/?pt=lon,lat&z=18 placemark links (longitude first) and yandexmaps:// app schemes. Navigator's build_route_on_map uses latitude first and is only documented in a 2016 forum post. yandex.uz and 2gis.uz parameter formats were not found; 2GIS routes use lon,lat order.
- **Tekshiruv:** Search results only

### 37. StatCounter Uzbekistan mobile OS share

- URL: https://gs.statcounter.com/os-market-share/mobile/uzbekistan
- Aug 2026: Android 83.14%, iOS 16.85% (traffic based); vendors Xiaomi 26.91%, Samsung 23.13%, Apple 16.85%. Use to prioritize low-end Android testing.
- **Tekshiruv:** Via search summary

### 38. Instagram sellers (@taklifnoma.uzb, @first_taklifnomalari)

- URL: https://www.instagram.com/taklifnoma.uzb/
- Tashkent Instagram accounts (about 12K and about 6.2K followers per search snippet) selling mainly printed premium invitations. Paper cards remain in use alongside e-invitations; copy.uz prints from 6,500 UZS each (549,000 UZS per 100). Instagram was not fetched; counts are from search snippets.
- **Tekshiruv:** Search snippets only

### 39. Other Kazakh services (shaqyru24.kz, shaqyru.kz, toyga-shaqyru.kz, qonaqbol.kz, toi-invite.kz)

- URL: https://shaqyru24.kz/en/blog/shaqyru-zeinet-zhasy
- shaqyru24.kz offers named invitations with RSVP tracking and AI voice (via a listing); shaqyru.kz is a form (groom, bride, time, hall, hosts, optional 2GIS/Yandex link, photo) with a claimed 800 KZT entry price; toyga-shaqyru.kz sells site invitations by WhatsApp with 2GIS map, music, timer and post-event photos; qonaqbol.kz advertises unlimited link lifetime. Confirms 2GIS is the dominant map in Kazakhstan, and the same templates repeat across the long tail.
- **Tekshiruv:** Mixed: shaqyru.kz and toyga-shaqyru.kz pages fetched; the rest from search snippets

### 40. pozovi-vseh.ru (nikah page)

- URL: https://pozovi-vseh.ru/priglashenie-na-nikah
- Russian service with a dedicated nikah invitation page, RSVP with each response pushed to Telegram, price from 2,900 RUB per its search listing. Shows nikah as a distinct vertical even in the Russian market.
- **Tekshiruv:** Search snippet only

### 41. jahongirzohidov07-ui/taklifnoma

- URL: https://github.com/jahongirzohidov07-ui/taklifnoma
- Static site with three invitation variants, 12 sections, uz/ru/en, countdown, map, gallery, wishes wall, RSVP sent to Telegram or WhatsApp, QR code per page, admin panel that makes a short link from the couple's names and uploads photos and music (commits via a GitHub key).
- **Tekshiruv:** Fetched 2026-10-11

### 42. Kurasaki91/taklifnoma

- URL: https://github.com/Kurasaki91/taklifnoma
- Web invitation (envelope, music, countdown, map and calendar buttons, uz/en) plus a 300 dpi printable JPG with a QR code for the location. Shows the common 'print + QR' pairing. The repo ships a copyrighted Sia mp3 as its demo track.
- **Tekshiruv:** README read 2026-10-11

### 43. HumoyunMamasodiqov/elektron-taklifnoma

- URL: https://github.com/HumoyunMamasodiqov/elektron-taklifnoma
- Most-starred repo from the 'taklifnoma' GitHub search at 15 stars; HTML only, no description or license. Not opened beyond metadata. Illustrates that the regional repo scene is small, per-event and unlicensed.
- **Tekshiruv:** gh metadata only

### 44. nikito4kv/wedding_invite

- URL: https://github.com/nikito4kv/wedding_invite
- Russian-language Next.js wedding invitation site with RSVP, countdown, guest chat and i18n. Single-event, 0 stars, no license.
- **Tekshiruv:** gh metadata only

### 45. Nodirbek-Abdulaxadov/Messager.EskizUz

- URL: https://github.com/Nodirbek-Abdulaxadov/Messager.EskizUz
- .NET package for sending SMS through Eskiz.uz. MIT, 10 stars. Relevant only if you register a legal entity, since Eskiz serves legal entities only.
- **Tekshiruv:** gh search metadata

### 46. Playmobile SMS

- URL: https://playmobile.uz/instruction/
- Alternative SMS broker with REST JSON API (9989xxxxxxxx numbers, delivery status webhooks, 160 Latin or 70 Cyrillic characters per SMS). No public rate card found; appears legal-entity oriented.
- **Tekshiruv:** Search results only

### 47. Kun.uz: draft law on online platforms (2025)

- URL: https://kun.uz/en/news/2025/05/12/from-blocking-to-throttling-uzbekistans-new-approach-to-online-platform-regulation
- Draft Law on Protection of User Rights on Online Platforms and Websites (public discussion May 2025) with court-ordered throttling of platforms that don't cooperate; OSCE/ODIHR joint opinion dated 5 Dec 2025 raised liability concerns. Existing 2021 Informatization-law duties already require website owners to remove illegal content. Adoption status in 2026 not found.
- **Tekshiruv:** Search results only

### 48. Tajikistan wedding restrictions (CurrentTime reporting)

- URL: https://www.currenttime.tv/a/tajikistan-wedding-ban/30635710.html
- Per a search summary, a 2007 Tajik law limits restaurant weddings to 150 guests and 3 hours with fines; public sharing of invitations may be risky there (the summary's own inference). Not opened.
- **Tekshiruv:** Search summary only

## Tadqiqot metodikasi (agent izohi)

["All research was read-only and run on 2026-10-11 using web search, page fetches and gh. No repos were cloned and no files were written.", "Fetched pages (content read): taklifnoma.net/uz, taklifnomachi.uz (ru and uz), e-invitation.uz, e-taklif.uz (home, nikoh_toy, sunnat_toy, musics, sample /t/1725), e-taklifnomachi.uz (home, templates), taklifiy.uz, Withlove (Framer page), shakyrtu.kz, toi.com.kz, amorika.love/kz, wedwed.kz, justinvite.ru, shaqyru.kz, toyga-shaqyru.kz, invite.kg, Payme Business, Eskiz.uz SMS, OLX website-taklifnoma listing, Kursiv, Anhor, settleadvisory.com, Gazeta.uz alphabet article, and several GitHub repos and READMEs.", "Not verified or failed: mytaklif.uz (title only; features and the 50,000 UZS price come from its public repo README), taklifla.uz (title only), e-taklifnomalar.uz (HTTP 503), invitely.uz (self-signed certificate error), invitations.uz and taklifgo.uz (DNS errors), e-taklif constructor subdomain (title only), the second OLX listing (HTTP 410), Dentons data-localization article, daryo.uz and The Diplomat (HTTP 403). Instagram accounts and Telegram channels were not opened; their follower counts and the 'channels' coverage come from search snippets only.", "All prices and feature lists are marketing claims from the vendors' own pages and may be out of date; competing sources sometimes conflict (e-taklif 95,000 vs 20,000 UZS are different products; e-taklifnomachi payment method Click vs Telegram receipt). I did not convert currencies because I did not verify a current exchange rate.", "Legal and regulatory items (data localization, Cabinet resolutions 415 and 589, alphabet reform, copyright enforcement, UGC duties, Tajik wedding law) come from news, law-firm commentary and search summaries, several of them single-source or not opened. They are not legal advice; confirm with an Uzbek lawyer. The 49-jurisdiction list and 27 March 2026 effective date come from a search summary of a source I could not fetch.", "Payme eligibility for sole proprietors (YaTT) and self-employed is genuinely conflicting across sources; ask Payme directly. Click and Uzum API details come from third-party libraries and the ubranch skills repo, not official docs I could read.", "Cultural content (ceremony definitions, nahorgi osh, ornament terms, invitation anatomy) comes from Wikipedia-style and academic summaries, a qwert.uz template page and competitor sites. The 'turquoise-and-gold palette' idea was not confirmed by any source, so I did not state it as fact. The Uzbek/Latin-Cyrillic usage split has no reliable population figure; evidence is qualitative.", "Map popularity figures (Yandex 2.8M monthly audience) are self-reported by Yandex; 2GIS and Google usage numbers were not found. 2gis.uz and yandex.uz deep-link formats were not verified.", "GitHub stars, licenses and push dates come from gh searches on 2026-10-11. The regional repos found were mostly per-event hard-coded sites with 0 stars and no license; I did not find a mature open-source invitation generator from this region."]
