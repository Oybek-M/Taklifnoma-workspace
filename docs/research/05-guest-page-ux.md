# Mehmon sahifasi: funksiyalar va UX

> Xom tadqiqot natijasi (inglizcha), 2026-10-11. Manba: tadqiqot agenti "guest-page-ux". Agent faktlarni o'zi gh/npm/WebFetch orqali qisman tekshirgan; alohida mustaqil tekshiruv (verify) bosqichi limit sababli bajarilmagan. Muhim qarorlardan oldin linklarni qayta tekshirish tavsiya etiladi.

## Asosiy xulosalar

- LOCAL MARKET (verified by fetching pages on 2026-10-11): Uzbek/Kazakh services are mostly manual-order shops. taklifnomachi.uz sells Standard 199,000 / Premium 349,000 / VIP from 599,000 so'm (Standard = template + text edit + Yandex route card + yes/no RSVP; Premium adds music, countdown, gallery, love story, wishes; VIP adds video invite, guest-list management, personal subdomain). online-shaqyru.kz sells 9,900 / 12,900 / 17,900 tenge, edits go through a manager in working hours. None of the local pages I read mention per-guest personalised links or a self-service host dashboard, so a self-serve constructor with per-guest links plus RSVP/wishes dashboard is a real differentiator.
- UNLOCKING MUSIC: Chrome allows sound only after a user click/tap on the domain, after the Media Engagement Index threshold (desktop only), or for sites added to the home screen; muted autoplay is always allowed; an AudioContext created before a gesture stays suspended until resume(). iOS Safari (WebKit policy) requires play() to be called directly from a touchend/click/keydown handler; a call from another event, or deferred with setTimeout, fails. The 'Open invitation' envelope tap is therefore the natural unlock, but audio.play() must run synchronously inside that handler.
- Use a plain HTMLAudioElement, not Web Audio, for background music. WebKit bug 237322 shows iOS mutes Web Audio output when the ringer/silent switch is on while audio/video elements still play; navigator.audioSession.type='playback' is the opt-in workaround but MDN marks it experimental. Also re-check state on visibilitychange: iOS interrupts audio when the user switches apps and may need a new gesture.
- Guests will mostly open the link inside Telegram's, Instagram's or WhatsApp's in-app browser (Central Asia Barometer 2023: 70% of Uzbek respondents prefer Telegram, 18% WhatsApp; StatCounter Aug 2026: Android 83% of mobile browsing in Uzbekistan). Autoplay behaviour in those WebViews is set by the app, not by you, and I found no authoritative documentation for it. Design for failure: a visible floating play/pause button, and a test matrix of real devices and in-app browsers.
- Keep the cover short and never hide content. Paperless Post's own retrospective says its envelope intro took about 9 seconds, was widely mocked as a time sink, hid the RSVP and event details, and did badly on phones (about 55% of views). Target 1.5-2.5 s, show names and date on the cover, make it skippable, and give a reduced-motion variant.
- LINK PREVIEWS need server-rendered HTML: WhatsApp's official spec says og:title/og:description/og:url must be non-empty in the head, the head must be within the first 300KB, og:image must be an absolute URL under 600KB, at least 300px wide, aspect 4:1 or flatter, and it crawls with a plain HTTP GET (UA WhatsApp/2.x). Third-party sources say Telegram and WhatsApp bots do not run JavaScript. Telegram caches previews and has no official og:image limits; @WebpageBot refreshes it. A client-only Vue SPA will show no preview, so inject per-slug meta on the server and pre-render a 1200x630 JPEG (under about 150-300KB) at publish time.
- PER-GUEST LINKS: the simple pattern ?to=Name is used by dewanakl/undangan (ulems.my.id) and Holymaiden/wedding-app. Sakeenah uses ?guest=<base64 name> and itself documents it as not secret. A free-text name in the URL lets anyone craft a link with an insult or script under the couple's domain (must escape and length-limit), and cannot carry permissions. Better: an opaque random token per guest that the server resolves to name, group, allowed party size and visible events, enabling RSVP prefill and open/RSVP tracking (Joy and RSVPify both do this; Joy warns that others could RSVP as that guest). Keep guest data out of og:url (WhatsApp wants an undecorated URL).
- FONTS - verified today against the Google Fonts CSS API: Uzbek Cyrillic letters Қ Ғ Ҳ live in the cyrillic-ext subset (U+0460-052F), while the base cyrillic subset covers U+0400-045F (so Ў ў are fine) plus U+0490-0491 and U+04B0-04B1 only. Playfair Display, Marck Script, Jost, Amatic SC and Tenor Sans ship cyrillic but NOT cyrillic-ext; Cinzel, Parisienne and Dancing Script have no Cyrillic at all. The newer 'Playfair' family, Great Vibes, Cormorant Garamond, Pacifico, Lobster, Caveat, Montserrat, Lora and Bad Script have both. Uzbek Latin apostrophes (ʻ U+02BB, ʼ U+02BC, curly quotes U+2018/2019) are inside Google's latin subset. The font picker must show script coverage and hide fonts that cannot render the invitation's language.
- DATES/CALENDAR/MAPS: do not trust device Intl for Uzbek. Node's ICU gives 'shanba, 14-noyabr, 2026' for uz (CLDR form, not natural prose) and old Android WebViews may lack data, so ship your own month/weekday tables for uz-Latn, uz-Cyrl, ru. Add-to-calendar: Google link (calendar.google.com/calendar/render?action=TEMPLATE&text&dates=start/end&details&location&ctz) plus a downloadable .ics (Apple has no add-event URL). Maps: offer Yandex, Google and 2GIS buttons. Yandex web: pt=lon,lat for a pin, rtext=lat,lon~lat,lon for a route (note the swapped order); 2GIS app scheme: dgis://2gis.ru/routeSearch/rsType/car/to/lon,lat; I found no documented 2GIS web URL format.
- Typical feature set across local and global competitors (appearing on nearly every product reviewed): hero names/date, countdown, music, multi-event program, map/route, RSVP with guest count, guest wishes, gallery, love story, shareable link and QR. Local specifics: Kazakh services list ceremony types (uylenu toy, qyz uzatu, sundet toy, merejtoj, bestik toy, 1 zhas toyy, ash beru, 40 kun, etc.); e-taklif.uz lists Nikoh to'y, Qiz uzatish, Sunnat to'y, Beshik to'y, Yubiley, Nahor oshi; mytaklif's open README includes a 'to'yona' card number block, a national 'Yor-yor' track and an Arabic Bismillah header.
- RSVP and wishes are where the host gets value. Evidence: online-shaqyru.kz counts family members, children and spouse and writes to a Google Sheet; Joy supports plus-ones, meal choices, custom questions and separate schedules per guest group; mytaklif has a moderated 'Tilaklar doskasi'; Ulems has likes, replies and GIFs on comments. For Uzbek events, per-group schedules matter (e.g. morning nahor oshi for men vs nikoh vs evening party), and a moderation queue is a must because the wall is public under the host's name.
- PERFORMANCE: budget for mid/low-end Android on cellular. Ookla (via Ranking.kz): Uzbekistan median mobile download 61 Mbps in May 2026 but Tashkent about 92, so regions and in-app WebViews are slower in practice. Resize and re-encode every upload server-side (AVIF/WebP with JPEG fallback; AVIF support estimates range 92-96% across sources), blurhash/thumbhash placeholders, lazy-load below the fold, load audio only after the tap, convert HEIC (Memtly's README says HEIC is unsupported in browsers), and only animate transform/opacity. The iphone-wedding-invitation README says 'nothing resizes photos for you, guests are on mobile data' - your generator must do it.
- ANIMATION LIBRARIES: Motion (MIT, 33.9k stars, pushed 2026-10-09) and motion-v for Vue (MIT, 2.2k stars, pushed 2026-10-10) fit Vue 3. CSS scroll-driven animations (animation-timeline) work in Chromium 115+ and Safari 26 but Firefox status was unconfirmed, so use them only behind @supports. AOS is effectively unmaintained (last push 2024-03-26, 375 open issues, no GitHub releases). GSAP is now free including plugins but under a custom 'no charge' licence, not OSI open source, and it prohibits tools that let users build visual animations without code that compete with Webflow - a risk for an end-user constructor in a repo you plan to open-source. Avoid smooth-scroll hijacking (Lenis) on low-end phones.
- ACCESSIBILITY AND CONSENT: WCAG 2.2 SC 1.4.2 (Level A) requires a pause/stop or independent volume control if audio autoplays more than 3 seconds; audio started by the guest's deliberate tap counts as user-initiated. Also honour prefers-reduced-motion, keep contrast over photos with an automatic scrim, set html lang per language, and offer photo-free/modest templates because many families do not want bride photos public (an inference from the market, to confirm with the owner).
- OPEN-SOURCE REFERENCE HYGIENE: the best permissive references are dewanakl/undangan (MIT), juhonamnam/wedding-invitation (MIT), Holymaiden/wedding-app (MIT), heejin-hwang/mobile-wedding-invitation (MIT) and Sakeenah (Apache-2.0 per README; GitHub shows 'other', check LICENSE). rampatra/wedding-website and hallee9000's repo are GPL-3.0, and vinitshahdeo's and cactoide are AGPL-3.0, so do not copy code from them if you want a permissive licence later. The mytaklif repo README exposes a Supabase URL and anon key - a reminder to keep every key in env files.

## Tavsiyalar

- MUST-HAVE (launch with the brother's wedding): (1) Cover/gate screen with names, date and one 'Open' button that starts music inside the same click handler; (2) hero with names, date, hosts line and optional Bismillah/Arabic header; (3) countdown (tick only while visible); (4) multi-event program with per-event time, venue and optional audience group; (5) venue block with address, landmark ('mo'ljal'), contact phone (tap-to-call) and Yandex / Google / 2GIS buttons built from stored lat/lon; (6) Add to calendar: Google link plus .ics download per event; (7) RSVP: yes/no, party size capped by allowance, optional phone and note, thank-you state with 'edit my answer'; (8) wishes wall with host moderation and a 'private to couple' option; (9) photo gallery with lightbox; (10) language toggle uz-Latn / uz-Cyrl / ru (remember choice, use ?lang=); (11) greeting from ?to= (escaped, max about 40 chars) and later from tokens; (12) share buttons (Telegram t.me/share/url, WhatsApp wa.me/?text=) and a per-invitation QR; (13) server-rendered OG/Twitter meta plus a pre-rendered 1200x630 JPEG; (14) noindex on invitations; (15) after-event mode: thank-you message, wishes archive, optional photo album.
- NICE-TO-HAVE (V2): love story timeline; dress code and colour palette; gift/to'yona block with copy-to-clipboard card number (display only, no payment handling at first); video section (host a YouTube/Telegram link rather than self-hosting); per-guest opaque tokens with CSV import, RSVP prefill, group-based event visibility and open/RSVP tracking; RSVP reminders and new-answer notifications through a Telegram bot (you already run Telegram bot code in iBOS CRM, so reuse that pattern); PIN/password gate; per-guest QR for door check-in; guest photo upload via QR (Memtly model, with HEIC conversion); livestream embed for relatives abroad; seating/table number on the personal link; song-request field; 'Save the date' mode before details are final; taxi deep link (Yandex Go) after testing it.
- WOW-FACTOR (pick one or two premium templates, not everything): phone-UI template (iPhone lock screen as cover, apps as sections - iphone-wedding-invitation); 3D envelope with wax seal (Holymaiden); danmaku wishes overlay and a projector view of the live wishes at the venue; video loop hero with a poster frame and no autoplay on cellular/Save-Data; confetti on RSVP success (js-confetti); subtle petals via dotLottie; 'day-of mode' where the page switches to 'Today' with live schedule and one-tap navigation (my idea, not seen in competitors); chat-to-edit AI draft in the constructor (LidFly-style).
- PUBLISH PIPELINE (guest page architecture): build the public viewer as its own small bundle, separate from the editor SPA. On publish, snapshot the invitation to JSON, pre-render the HTML head (title, description, og:*, canonical, hreflang for uz/ru, lang) and generate the OG JPEG, QR and resized image variants. Serve /{slug} with ETag/immutable caching through Nginx or ASP.NET; only RSVP, wishes, stats and token resolution need live API calls. This also satisfies the crawlers that do not execute JavaScript.
- AUDIO SPEC: one <audio> element, loop, preload='none' until the tap; MP3 or AAC at 96-128 kbps, target 3 MB or less; same-origin with HTTP Range support (Nginx serves ranges by default; iOS needs it); call play() synchronously in the click/touchend handler (no await or setTimeout before it) and handle the rejected promise by showing the floating 'tap to play' button; fade in/out; pause on visibilitychange/pagehide and offer resume; persist the on/off choice with try/catch localStorage; a persistent toggle on every screen for WCAG 1.4.2. In the editor, offer 'template music' and 'upload own' (limit about 8 MB, validate file signature, transcode with ffmpeg to 128 kbps and trim), and show a copyright notice and takedown path.
- COVER SPEC: animation 1.5-2.5 s, skippable by tap, guest greeting ('Aziz Aliyevlar oilasiga') and names/date visible immediately, reduced-motion variant (fade only), body scroll locked only while the cover is shown, and no content hidden behind the animation. Use transform/opacity only. Test that it remains usable when the audio is blocked.
- PER-GUEST TOKEN DESIGN: table guest(invitation_id, token, display_name, group, max_party, opened_at, rsvp_id, revoked). Token = 8-10 chars from a base32 alphabet (about 40-50 bits), link /{slug}?g=<token>; server resolves it and returns only the name, group, allowed events and prefilled RSVP. Rate-limit lookups, treat revoked/unknown tokens with a friendly page (WedSites-style), keep ?to= as a free-text fallback that is HTML-escaped and never trusted for permissions, and never put the guest in og:url/og:title. Provide 'copy invitation message' templates for Telegram/WhatsApp and a CSV export of name + link.
- MAPS SPEC: store lat/lon plus the address text plus optional pasted links. Generate: Yandex pin https://yandex.ru/maps/?pt={lon},{lat}&z=17&l=map; Yandex route https://yandex.ru/maps/?rtext=~{lat},{lon}&rtt=auto (test the empty origin); Google https://www.google.com/maps/dir/?api=1&destination={lat},{lon}; 2GIS dgis://2gis.ru/routeSearch/rsType/car/to/{lon},{lat} with fallback to a host-pasted 2gis.uz link. Mind the swapped coordinate orders. Provide a map picker in the editor (Leaflet/OSM is free; Yandex JS API needs a key) or 'paste a Yandex/Google/2GIS link and we parse it'.
- CALENDAR SPEC: generate .ics server-side (UTC DTSTART/DTEND or TZID=Asia/Tashkent with VTIMEZONE, stable UID, CRLF, line folding, text/calendar) and a Google link with action=TEMPLATE, text, dates, details, location, ctz=Asia/Tashkent. One button per event. Do not depend on add-to-calendar-button (Elastic License 2.0). Because calendar entries do not update when the host later changes the time, show an 'updated on <date>' banner on the invitation.
- RSVP/WISHES SPEC: minimal fields first (name prefilled from token, attending, party size, note); optional extras per invitation (children count, meal, transport, phone). Anti-abuse: server rate-limit per IP and per token, honeypot, optional invite code (rampatra pattern), optional Cloudflare Turnstile. Wishes: approve-first or auto-publish setting, hide/delete, profanity filter for uz/ru (needs a word list), max length, likes (Ulems) as a later extra. Allow 'not attending' guests to leave a wish (online-shaqyru). Notify the host in the dashboard and by Telegram bot; export RSVP to CSV/Excel.
- TYPOGRAPHY AND LOCALISATION SPEC: ship a curated font catalog built from Fontsource files, each tagged with scripts (latin, latin-ext, cyrillic, cyrillic-ext) and a test string 'Қ Ғ Ҳ Ў ў O‘ G‘ o‘ g‘ ʼ'; hide fonts that fail the invitation's language set; prefer Cormorant Garamond, Playfair (new), Great Vibes, Lora, Montserrat, Raleway, Philosopher, Forum, Bad Script, Pacifico/Lobster for display/script needs, and avoid Cinzel/Parisienne/Dancing Script/Playfair Display for Cyrillic. Self-host woff2 with unicode-range subsets, font-display: swap, at most 2 families and 3-4 files per invitation, preload only the hero font. Normalise o' / o` / oʻ / o‘ when matching or searching, but render what the user typed. Do your own date strings: months 'yanvar ... dekabr', weekdays 'dushanba ... yakshanba', plus Cyrillic and Russian tables; support the '14-noyabr, 2026-yil' style. Arabic Bismillah: use an SVG/image or an Arabic font subset with dir=rtl.
- PERFORMANCE BUDGET (my proposal, to validate on your test devices): critical path (HTML + CSS + JS, gzip) under about 150-200 KB; hero image 80-100 KB (AVIF/WebP, JPEG fallback in <picture>); gallery thumbs 20-40 KB each, full images loaded on open; 480/800/1200/1600 px variants generated on upload with NetVips; resize client-side before upload (phone photos are 4-8 MB, HEIC from iPhones); thumbhash/blurhash placeholders; loading='lazy' below the fold; no video autoplay on cellular or when Save-Data/Low Power Mode; only transform/opacity animation; total initial transfer under about 1 MB before the tap. Verify with Lighthouse on throttled Slow 4G and a 2 GB RAM Android.
- ANIMATION POLICY: default stack = CSS + IntersectionObserver reveals, Motion (motion-v) for sequences and the cover, CSS scroll-driven animations behind @supports (animation-timeline: view()). Skip AOS and Lenis; keep GSAP out of the editor/public core unless you get written clearance for the no-code-animation clause or decide the licence risk is acceptable. Cap the number of simultaneously animated layers per section and respect prefers-reduced-motion.
- TEST MATRIX before the wedding link goes out: iPhone Safari, Telegram iOS in-app browser, Instagram iOS and Android in-app browsers, WhatsApp in-app browser, Telegram Android in-app browser, Chrome on a budget Samsung/Redmi, with the iPhone silent switch on and Low Power Mode on, app-switch-and-return (audio resume), Slow 4G throttling, airplane-mode failure of RSVP (retry, offline message), Uzbek Cyrillic and Latin strings, long names, 320 px wide screens, 200% font size, and landscape. Check link previews by sending the real link to a Telegram and a WhatsApp chat before announcing it.
- SCOPE FOR THE BROTHER'S WEDDING (ship in days, not weeks): hard-code nothing but use the generator's data model; first cut = cover + music, hero, countdown, program with 2-3 events, venue with 3 map buttons, calendar, RSVP with Telegram notification, wishes with moderation, gallery, uz-Latn (+ ru if needed), ?to= greeting, OG image, QR. Defer tokens, check-in, guest album and wow templates until the core is stable.
- PRODUCT/POLICY: reserve system slugs and block profanity/brand names for vanity slugs (special users) to prevent impersonation; ensure random slugs are at least 8 characters; add a 'report this invitation' link and an admin kill switch since user-generated pages on your domain can get the whole domain flagged; add a retention policy (competitors: 6 months to 1 year after the event) with an export of RSVPs and wishes before expiry.

## Xavflar

- In-app browser audio: Telegram/Instagram/WhatsApp WebViews may block or interrupt audio and you cannot configure them; I found no authoritative documentation. Mitigation: visible play button, real-device tests. Note too that iOS Low Power Mode can block even muted media playback (one vendor doc), and iOS may need a new gesture after app switching.
- Preview caching: WhatsApp can keep a stale preview for weeks (anecdotal) and Telegram caches until @WebpageBot is used, so a wrong OG image or title sent early sticks. Publish the final preview before the first share and do not change slug after sharing.
- Client-only rendering breaks previews: crawlers read raw HTML (WhatsApp docs say plain HTTP GET; Telegram/WhatsApp not executing JS per third-party sources). A Vue SPA without server-side meta will produce blank cards.
- Missing glyphs: popular wedding fonts silently fall back for Қ Ғ Ҳ (verified list above), producing ugly mixed-font names on Cyrillic invitations. Custom font subsets that omit U+02BB/02BC/2018/2019 would break o‘ g‘.
- Intl and locale data on old Android WebViews/in-app browsers can differ from desktop ICU; use your own tables. Also the CLDR Uzbek date pattern reads unnaturally.
- Licensing traps: GSAP custom licence (no-code animation builders competing with Webflow need written consent; not OSI), add-to-calendar-button is Elastic License 2.0, ImageSharp is Six Labors Split License, several wedding repos are GPL/AGPL. Copying their code would constrain your future public licence.
- Music copyright: allowing users to upload popular songs exposes you to takedown claims, especially once the repo and service are public. I could not verify any royalty-free library's terms in this session (the last web calls hit a session limit), so check licences (including whether a library may be redistributed inside a SaaS) before bundling tracks; prefer CC0, commissioned or self-recorded Uzbek instrumentals.
- Personal data: RSVPs contain names and phone numbers. I recall that Uzbekistan's personal data law (ZRU-547, 2019) requires data on Uzbek citizens to be stored on servers physically located in Uzbekistan, which may conflict with a Contabo VPS outside the country, but I did not verify this here - confirm with a lawyer or the regulator before collecting phone numbers at scale. Minimise fields and keep analytics first-party.
- Guest-link abuse: free-text ?to= can be forged (insults, script injection if unescaped); token links can be forwarded (Joy's own warning). Rate-limit and escape everything.
- Abuse of the platform: user-generated pages on your domain can host phishing or offensive content; vanity slugs can impersonate banks/officials. Add reserved words, reporting and a kill switch.
- Over-animation on low-end Android (parallax, large Lottie, video backgrounds) causes jank and data cost; the cover must not become another 9-second Paperless Post intro.
- Large phone uploads (4-8 MB JPEG, HEIC) will wreck mobile load and storage if not resized and converted; Memtly explicitly does not support HEIC.
- Calendar changes: events added to guests' calendars do not update when you change the time; Apple forum reports problems updating .ics events in Safari. Show an update banner and consider re-sending.
- Firefox support for scroll-driven animations was unconfirmed and Safari AVIF minor-version support conflicted between sources (16.0 vs 16.4); keep fallbacks (JPEG, IntersectionObserver).
- Culture/privacy: some families do not want bride photos online or event addresses public. Provide photo-free templates, unlisted links with noindex and optional PIN.
- Research gaps: I could not read the live pages of mytaklif.uz (almost empty) or several competitors beyond search snippets; GitHub search hit a rate limit once (retried successfully); Instagram DM preview specs came only from unofficial guides; Pixabay/music licensing and 2GIS web URL formats were not verified.

## Egasi uchun ochiq savollar

- When exactly is the brother's wedding, and which events does it have (nahor oshi, nikoh, kechki to'y, kelin salom)? Are different events for different audiences (men/women, family/friends)? That decides whether per-group event visibility is MVP.
- Which languages at launch: Uzbek Latin only, plus Cyrillic, plus Russian, plus English? Who writes the translations for each invitation, and do you want automatic Latin-to-Cyrillic conversion as a helper?
- Per-guest links: is a shared link plus ?to=Name enough for this wedding, or do you want real guest lists with unique tokens, open tracking and RSVP prefill from day one?
- RSVP notifications: Telegram bot to the hosts (reusing your iBOS CRM bot approach) acceptable? Any SMS budget (local gateways) for reminders?
- Wishes: public wall by default or approve-first? Should hosts be able to keep wishes private? Should 'not attending' guests be allowed to leave wishes?
- Photos: will bride photos be public, or do you want photo-free/modest templates and an optional PIN?
- Music: curated royalty-free/commissioned Uzbek tracks only, or also user uploads? Who is responsible for copyright, and will you accept a takedown process?
- Gifts: only display a to'yona card number (Humo/Uzcard) with a copy button, or also Payme/Click payment links later? (Display-only avoids payment compliance.)
- Maps: which is the priority for your region (Yandex, 2GIS, Google)? Prefer a map picker in the editor or 'paste a link and we extract coordinates'?
- How long should an invitation stay online after the event (competitors: 6 months to 1 year), and should hosts get an export of RSVPs/wishes before expiry?
- Analytics and privacy: are first-party counts (views, opens, RSVPs) enough, with no Google Analytics? Is the VPS location acceptable for personal data under local law (needs checking)?
- Budget for premium/vanity features: which features go behind premium (vanity slug, more photos, per-guest tokens, video, check-in QR)? Local price anchors: about 199k-599k so'm for manually made sites.
- Domain: can you secure a short domain (short links look better in Telegram and on printed QR codes) before the brother's wedding link is sent?

## Topilgan manbalar (52 ta, foydalilik bo'yicha saralangan)

| # | Nomi | Turi | Foydalilik | Region | Stack | Litsenziya | ⭐ | Oxirgi faollik | Narx |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [taklifnomachi.uz](https://taklifnomachi.uz/ru) | product | 5 | UZ |  |  |  |  | 199,000 / 349,000 / from 599,000 so'm (as stated on the page, 2026-10-11) |
| 2 | [Joy (withjoy.com)](https://withjoy.com/wedding-website/) | product | 5 | Global (US) |  |  |  |  | Free site, templates and RSVP; custom domain extra |
| 3 | [dewanakl/undangan (Ulems)](https://github.com/dewanakl/undangan) | repo | 5 | ID | HTML/Bootstrap 5.3/AOS/Vanilla JS (+ PHP API) | MIT | 809 | 2025-10-05 | Free |
| 4 | [sakeenah-wedding/template (Sakeenah)](https://github.com/sakeenah-wedding/template) | repo | 5 | ID | React 19 + Vite + Hono + PostgreSQL + Motion | Apache-2.0 per README (GitHub: other) | 207 | 2026-07-29 | Free |
| 5 | [Motion (motion.dev) and motion-v](https://github.com/motiondivision/motion) | library | 5 | Global | JS/TS, Vue via motion-v | MIT | 33967 | 2026-10-09 | Free |
| 6 | [Chrome autoplay policy](https://developer.chrome.com/blog/autoplay) | article | 5 | Global |  |  |  |  |  |
| 7 | [WebKit: New video policies for iOS](https://webkit.org/blog/6784/new-video-policies-for-ios/) | article | 5 | Global |  |  |  |  |  |
| 8 | [WhatsApp link previews (Meta docs)](https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews/) | article | 5 | Global |  |  |  |  |  |
| 9 | [Yandex Maps URL launch docs](https://yandex.com/dev/yandex-apps-launch-maps/doc/en/concepts/yandexmaps-web.md) | article | 5 | RU/UZ |  |  |  |  |  |
| 10 | [taklifiy.uz](https://taklifiy.uz/) | product | 4 | UZ/KZ/RU |  |  |  |  | Online invitations free (per site); paid print and seller plans |
| 11 | [mytaklif.uz (site) and its open README (Tuxtamurod-Jurayev/Taklifnoma)](https://github.com/Tuxtamurod-Jurayev/Taklifnoma) | repo | 4 | UZ | React 19 + TypeScript + Vite 8 + Tailwind + Supabase | none declared | 0 | 2026-09-24 | 50,000 so'm one-time (per README, unverified) |
| 12 | [toyga-shaqyru.kz (Kazakhstan)](https://toyga-shaqyru.kz/) | product | 4 | KZ |  |  |  |  |  |
| 13 | [online-shaqyru.kz (Kazakhstan)](https://online-shaqyru.kz/ru/) | product | 4 | KZ |  |  |  |  | 9,900 / 12,900 / 17,900 tenge |
| 14 | [Paperless Post - envelope animation retrospective](https://invisionapp.com/inside-design/paperless-post) | article | 4 | US |  |  |  |  |  |
| 15 | [nguyenhuugiatri/iphone-wedding-invitation](https://github.com/nguyenhuugiatri/iphone-wedding-invitation) | repo | 4 | VN | React + Vite (Vercel) | other (see repo) | 52 | 2026-09-29 | Free |
| 16 | [Holymaiden/wedding-app](https://github.com/Holymaiden/wedding-app) | repo | 4 | ID | Next.js 15 + TypeScript + Framer Motion + Tailwind | MIT | 35 | 2025-06-20 | Free |
| 17 | [juhonamnam/wedding-invitation (+ wedding-invitation-server)](https://github.com/juhonamnam/wedding-invitation) | repo | 4 | KR | React + TypeScript (GitHub Pages) | MIT | 68 | 2026-07-29 | Free |
| 18 | [VUXXE/baswara-cloudflare](https://github.com/VUXXE/baswara-cloudflare) | repo | 4 | ID | TanStack Start + Cloudflare Workers + D1 + R2 | none declared | 1 | 2026-09-13 | Free |
| 19 | [QRCoder (Shane32/QRCoder)](https://github.com/Shane32/QRCoder) | library | 4 | Global | C# | MIT | 5168 | 2026-09-11 | Free |
| 20 | [NetVips (kleisauke/net-vips)](https://github.com/kleisauke/net-vips) | library | 4 | Global | C# / libvips | MIT | 531 | 2026-09-28 | Free |
| 21 | [Fontsource (@fontsource/*)](https://fontsource.org/) | library | 4 | Global |  | OFL-1.1 |  |  | Free |
| 22 | [WebKit bug 237322 (Web Audio muted by silent switch)](https://auto-bugs.webkit.org/show_bug.cgi?id=237322) | article | 4 | Global |  |  |  |  |  |
| 23 | [Telegram sharing and link preview notes](https://core.telegram.org/widgets/share) | article | 4 | Global |  |  |  |  |  |
| 24 | [2GIS deeplink help](https://help.2gis.com/question/developers-launching-2gis-navigation-using-deeplink) | article | 4 | UZ/KZ/RU |  |  |  |  |  |
| 25 | [WCAG 2.2 SC 1.4.2 Audio Control](https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html) | article | 4 | Global |  |  |  |  |  |
| 26 | [Central Asia Barometer: messaging apps in Uzbekistan, Kyrgyzstan, Kazakhstan](https://ca-barometer.org/en/publications/which-messaging-apps-are-popular-in-uzbekistan-kyrgyzstan-and-kazakhstan) | article | 4 | UZ |  |  |  |  |  |
| 27 | [e-taklif.uz](https://e-taklif.uz/) | product | 3 | UZ |  |  |  |  | from 95,000 so'm (search snippet, unverified) |
| 28 | [LidFly](https://lidfly.ru/events/) | product | 3 | RU |  |  |  |  | 490 RUB per 30 days after 7-day trial |
| 29 | [vc.ru: top-12 wedding invitation site builders 2026](https://vc.ru/services/3041069-konstruktor-saytov-svadb-privlecheniy) | article | 3 | RU/Global |  |  |  |  |  |
| 30 | [WedSites](https://wedsites.com/) | product | 3 | Global |  |  |  |  | $39 / $99 / $199 one-time (via vc.ru) |
| 31 | [RSVPify - personalised RSVP links and QR codes (May 4 2026 update)](https://support.rsvpify.com/en/articles/15072687-may-4th-2026-personalized-rsvp-links-and-printable-qr-codes-for-guests) | article | 3 | Global (US) |  |  |  |  |  |
| 32 | [heejin-hwang/mobile-wedding-invitation](https://github.com/heejin-hwang/mobile-wedding-invitation) | repo | 3 | KR | React + TypeScript + Vite | MIT | 440 | 2025-08-12 | Free |
| 33 | [rampatra/wedding-website](https://github.com/rampatra/wedding-website) | repo | 3 | Global (IN) | HTML, jQuery, SCSS, Gulp | GPL-3.0 | 1837 | 2025-10-08 | Free |
| 34 | [hallee9000/wedding-invitation-for-programmers](https://github.com/hallee9000/wedding-invitation-for-programmers) | repo | 3 | CN | Vue | GPL-3.0 | 805 | 2023-10-27 | Free |
| 35 | [Memtly.Community (formerly WeddingShare)](https://github.com/Memtly/Memtly.Community) | repo | 3 | Global | C# / ASP.NET | GPL-3.0 | 294 | 2026-09-26 | Free |
| 36 | [GSAP](https://gsap.com/community/standard-license/) | library | 3 | Global | JS | GSAP Standard 'no charge' licence | 29059 | 2026-04-13 | Free |
| 37 | [add-to-calendar-button](https://github.com/add2cal/add-to-calendar-button) | library | 3 | Global | TypeScript web component | Elastic License 2.0 | 1487 | 2026-09-30 | Free |
| 38 | [InteractionDesignFoundation/add-event-to-calendar-docs](https://github.com/InteractionDesignFoundation/add-event-to-calendar-docs/blob/master/services/google.md) | article | 3 | Global |  |  |  |  |  |
| 39 | [vercel/satori](https://github.com/vercel/satori) | library | 3 | Global | JS | MPL-2.0 | 14045 | 2026-10-09 | Free |
| 40 | [thumbhash / blurhash](https://github.com/evanw/thumbhash) | library | 3 | Global | JS and many ports | MIT | 4219 | 2024-05-26 | Free |
| 41 | [StatCounter Uzbekistan mobile OS share](https://gs.statcounter.com/os-market-share/mobile/uzbekistan) | article | 3 | UZ |  |  |  |  |  |
| 42 | [e-taklifnomachi.uz](https://e-taklifnomachi.uz/templates) | product | 2 | UZ |  |  |  |  |  |
| 43 | [e-taklifnomalar.uz and taklifnoma.online](https://e-taklifnomalar.uz/) | product | 2 | UZ |  |  |  |  |  |
| 44 | [Zola and The Knot wedding websites](https://www.zola.com/wedding-planning/website) | product | 2 | US |  |  |  |  | Free; domain extra (The Knot from $19.99/year per vc.ru) |
| 45 | [Day of Us](https://www.producthunt.com/products/day-of-us/makers) | product | 2 | Global |  |  |  |  | $19 one-time upgrade (snippet, unverified) |
| 46 | [cactoide](https://github.com/polaroi8d/cactoide) | repo | 2 | Global | Svelte | AGPL-3.0 | 397 | 2026-08-20 | Free |
| 47 | [vinitshahdeo/Wedding-Invitation](https://github.com/vinitshahdeo/Wedding-Invitation) | repo | 2 | IN | HTML/CSS | AGPL-3.0 | 256 | 2024-07-17 | Free |
| 48 | [daengdoang/simple-wedding-invitation](https://github.com/daengdoang/simple-wedding-invitation) | repo | 2 | ID | HTML | MIT | 301 | 2026-09-07 | Free |
| 49 | [AOS (Animate On Scroll)](https://github.com/michalsnik/aos) | library | 2 | Global | JS/CSS | MIT | 28056 | 2024-03-26 | Free |
| 50 | [Lenis smooth scroll](https://github.com/darkroomengineering/lenis) | library | 2 | Global | JS | MIT | 16415 | 2026-10-02 | Free |
| 51 | [Howler.js](https://github.com/goldfire/howler.js) | library | 2 | Global | JS | MIT | 25363 | 2025-11-23 | Free |
| 52 | [dotLottie web player](https://github.com/LottieFiles/dotlottie-web) | library | 2 | Global | Rust/WASM + JS | MIT | 893 | 2026-10-07 | Free |

## Manbalar tafsiloti

### 1. taklifnomachi.uz

- URL: https://taklifnomachi.uz/ru
- Uzbek wedding site-invitation service, order-based (50% upfront, ready in 24 h, three free revisions). Standard 199,000 / Premium 349,000 / VIP from 599,000 so'm. Standard: template, edit names/date/address, Yandex Maps route card, Attending/Not attending button with auto guest list and headcount. Premium: music, countdown, gallery, Love story, guest wishes. VIP: custom design, 10-15 s video invite, guest list management, personal subdomain. Link lives 6 months after the wedding. Filter lists Wedding, Nikoh, Birthday, Sunnat, Corporate but only wedding templates are shown.
- **Funksiyalar:** Tiered feature gating (music/countdown/gallery/story/wishes = Premium); RSVP with 'who is coming with you' and auto attendee list; Yandex or Google navigator button; uz, ru or both languages; One link for any number of guests; per-guest links not mentioned
- **Olish mumkin bo'lgan g'oyalar:** Use these tiers as a baseline for your free/premium split; Retention window (months after the event) as an explicit plan feature; Wedding / Nikoh / Birthday / Sunnat / Corporate category filter for templates
- **Tekshiruv:** Page fetched 2026-10-11

### 2. Joy (withjoy.com)

- URL: https://withjoy.com/wedding-website/
- Free international wedding site builder with strong RSVP: plus-ones, meal choices, custom questions, separate schedules per guest group, page or site password, maps, travel info, gift lists, shared gallery and multiple editors. Personalised eCard links are tied to guests on the guest list; Joy warns that others could RSVP as that guest if the link is shared.
- **Funksiyalar:** Per-group schedules; Personalised links per guest; Password protection; Multiple editors (co-hosts)
- **Olish mumkin bo'lgan g'oyalar:** Per-group event visibility (men/women, family/friends); Co-host editor access for the couple's families; Optional password or PIN
- **Tekshiruv:** Features via vc.ru review; personalised-link behaviour via Joy help article fetched 2026-10-11

### 3. dewanakl/undangan (Ulems)

- URL: https://github.com/dewanakl/undangan
- Most popular Indonesian open-source invitation template: static HTML/Bootstrap/AOS/Canvas Confetti/Vanilla JS, with a separate API (dewanakl/undangan-api, PHP, 118 stars, MIT) and a dashboard for access keys. Live demo shows: boot loader then 'Open Invitation' cover, ?to=Name greeting, sticky nav, couple profiles, verses, love story chapters, countdown, schedule, dress code, Google Maps link, gallery with prev/next, Love Gift (bank transfer, QRIS), guestbook with attending/not attending, likes, WhatsApp-style formatting, GIFs. v4 is flagged as in development.
- **Funksiyalar:** Cover plus ?to= guest name; Comments with likes, replies, GIF; Love gift tabs (bank, QRIS); Light/dark theme; Own backend API
- **Olish mumkin bo'lgan g'oyalar:** Section order as a default template skeleton; Gift tabs with copy buttons; Likes on wishes; WhatsApp-style bold/italic in wishes
- **Tekshiruv:** README read via gh and demo page fetched 2026-10-11

### 4. sakeenah-wedding/template (Sakeenah)

- URL: https://github.com/sakeenah-wedding/template
- Open-source multi-tenant Islamic wedding invitation platform: one deployment, unlimited weddings, wishes isolated per wedding, personalised links, attendance tracking, Motion animations, audio, countdown, Google Maps, digital envelope (gift). Stack Bun, React 19, Vite, Hono, PostgreSQL, Tailwind 4, Cloudflare Workers. README says Apache-2.0 though GitHub reports 'other'. Personalised link format: /<wedding-uid>?guest=<url-safe base64 name>; the app stores it in localStorage for 30 days and rewrites the address bar. Its own docs describe the base64 as not secret.
- **Funksiyalar:** Multi-tenant slug routing; Personalised links script (generate-links); Wishes per wedding; Edge deployment option
- **Olish mumkin bo'lgan g'oyalar:** Slug-as-tenant routing model; Rewrite the URL after first load so guest data is not left in the address bar; But use opaque tokens instead of base64 names
- **Tekshiruv:** README and wiki pages fetched 2026-10-11; wiki API/Security pages did not load

### 5. Motion (motion.dev) and motion-v

- URL: https://github.com/motiondivision/motion
- Motion is the former Framer Motion engine: MIT, 33,967 stars, pushed 2026-10-09. motion-v (github.com/motiondivision/motion-vue) is the Vue port: MIT, 2,217 stars, pushed 2026-10-10. Docs claim a hybrid WAAPI engine and small bundle options in the React build; Vue-specific sizes not verified.
- **Funksiyalar:** Declarative variants, in-view triggers, WAAPI hardware acceleration
- **Olish mumkin bo'lgan g'oyalar:** Primary animation library for both editor and public viewer
- **Tekshiruv:** Metadata via gh 2026-10-11; bundle sizes unverified for Vue

### 6. Chrome autoplay policy

- URL: https://developer.chrome.com/blog/autoplay
- Official rules: muted autoplay always allowed; sound allowed after user interaction with the domain, via MEI (desktop), home-screen install on mobile, or installed desktop PWA; cross-origin iframes need allow=autoplay; Web Audio contexts start suspended until resume() after a gesture. Page says last updated 2017-09-13 while describing the April 2018 rollout, so confirm against current Chrome behaviour.
- **Funksiyalar:** Autoplay rules
- **Olish mumkin bo'lgan g'oyalar:** Tap-to-open gate as the audio unlock
- **Tekshiruv:** Fetched 2026-10-11; date is old

### 7. WebKit: New video policies for iOS

- URL: https://webkit.org/blog/6784/new-video-policies-for-ios/
- iOS 10-era Safari policy that still defines the model: play() needs a user gesture unless muted or no audio track; gesture must come directly from touchend/click/doubleclick/keydown; playsinline avoids forced fullscreen on iPhone; WKWebView apps can override. I did not find a source testing iOS 18 specifically.
- **Funksiyalar:** Gesture rules
- **Olish mumkin bo'lgan g'oyalar:** Call play() synchronously in the open handler
- **Tekshiruv:** Fetched 2026-10-11; old policy, test on current iOS

### 8. WhatsApp link previews (Meta docs)

- URL: https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews/
- Official requirements: head within first 300KB, non-empty og:title/description/url in head, absolute og:image under 600KB, at least 300px wide with ratio 4:1 or flatter, title without branding, description about 80 characters, undecorated og:url, UA 'WhatsApp/2.x.x.x A|I|N', plain HTTP GET. Warns fallbacks should not be relied on.
- **Funksiyalar:** Preview spec
- **Olish mumkin bo'lgan g'oyalar:** Per-slug server-side meta injection
- **Tekshiruv:** Fetched 2026-10-11

### 9. Yandex Maps URL launch docs

- URL: https://yandex.com/dev/yandex-apps-launch-maps/doc/en/concepts/yandexmaps-web.md
- Documented web URLs: https://yandex.ru/maps/?pt=lon,lat&z=18&l=map (pin), ?rtext=lat,lon~lat,lon&rtt=auto|mt|pd|bc (route; coordinate order is latitude,longitude in rtext but longitude,latitude in pt). App scheme: yandexmaps://maps.yandex.ru/?rtext=... .
- **Funksiyalar:** Pin and route URLs
- **Olish mumkin bo'lgan g'oyalar:** Build map buttons from stored lat/lon
- **Tekshiruv:** Fetched 2026-10-11; behaviour of an empty origin (rtext=~lat,lon) not documented here, test it

### 10. taklifiy.uz

- URL: https://taklifiy.uz/
- Uzbek self-service platform: pick a template, fill name/date/venue, get a shareable link and QR code. Online invitations are advertised as completely free; paper print is paid. Template marketplace where sellers upload templates that are approved into the catalog; coin balance topped up through Payme in so'm. Languages uz, ru, kk, en; says it works in Uzbekistan, Kazakhstan and Russia.
- **Funksiyalar:** Self-service flow in about 1-2 minutes; Link plus QR; Seller marketplace with approval; 4-language interface; Payme coin top-up
- **Olish mumkin bo'lgan g'oyalar:** QR plus link as the default share output; Template marketplace with admin approval as a later growth path; Coin/credit balance model for premium slugs
- **Tekshiruv:** Page fetched 2026-10-11; RSVP, music, maps and per-guest names are not mentioned on the page

### 11. mytaklif.uz (site) and its open README (Tuxtamurod-Jurayev/Taklifnoma)

- URL: https://github.com/Tuxtamurod-Jurayev/Taklifnoma
- Uzbek invitation service whose project README is public (React 19, TypeScript, Vite 8, Tailwind, Supabase; 0 stars, no licence, pushed 2026-09-24). It states a one-time price of 50,000 so'm (unverified claim; the live site returned only a tagline when fetched). Guest page /t/:slug has a floating music player with spinning disc, Arabic Bismillah header, live countdown, Google Calendar button, Google and Yandex map buttons, agenda, lightbox gallery, RSVP (name, phone, attending, number of people), wishes board, Telegram/WhatsApp share. Constructor has split-screen live preview, 8 designs, music choice (Yor-yor, A Thousand Years, own link) and a to'yona card-number block. Admin /cpanel shows visits, invitations, revenue, a manual 'approve and publish after payment' step, RSVP list and wishes moderation.
- **Funksiyalar:** Phone-frame live preview in the constructor; Wishes board with moderation; Manual approve-after-payment publishing; To'yona card number block; Slug route /t/kelin-va-kuyov
- **Olish mumkin bo'lgan g'oyalar:** Copy the admin 'pending approval then publish' state as a manual-premium workflow; To'yona card block with copy button; Arabic Bismillah header as an optional section; Cautionary: README exposes a Supabase URL and anon key
- **Tekshiruv:** README read via gh api 2026-10-11; mytaklif.uz homepage itself returned almost no content

### 12. toyga-shaqyru.kz (Kazakhstan)

- URL: https://toyga-shaqyru.kz/
- Kazakh-language online invitations ordered through WhatsApp. Each invitation includes music, 2GIS map, guest answers, timer, Instagram link, and photos that can be added after the event. Free downloadable photo-invitations plus a premium site. Switch kk/ru. Event types: wedding, uylenu toy, qyz uzatu, sundet toy, merejtoj, bestik toy, 1 zhas toyy, memorial events, corporate. Payments: cards and e-wallets.
- **Funksiyalar:** Post-event photo section; 2GIS as the map; Memorial and many Central Asian event types; Free image invitation tier plus premium site
- **Olish mumkin bo'lgan g'oyalar:** After-event photo mode; Free downloadable image card as a lead magnet; Instagram link block
- **Tekshiruv:** Page fetched 2026-10-11; prices not shown

### 13. online-shaqyru.kz (Kazakhstan)

- URL: https://online-shaqyru.kz/ru/
- Kazakh invitation landing sites with three tiers: Vecher 9,900, Prazdnik 12,900, Sobytie 17,900 tenge. All tiers: 2GIS route and email notification of answers. Higher tiers: video, music track, answers saved to Google Sheet with totals, wedding schedule, dress code and wedding colours, ru and kk versions. RSVP shows how many come from a family, whether children and spouse come, and a non-attending guest can leave a wish. Online for one year; edits through a manager in working hours.
- **Funksiyalar:** RSVP with family count, children, spouse; Wish from guests who cannot come; Dress code and colours block; Totals in a sheet
- **Olish mumkin bo'lgan g'oyalar:** Let 'not attending' guests still leave a wish; Dress code and palette as an optional section; Tier prices as a regional benchmark
- **Tekshiruv:** Page fetched 2026-10-11

### 14. Paperless Post - envelope animation retrospective

- URL: https://invisionapp.com/inside-design/paperless-post
- Company's own account of reworking its signature envelope intro: about 9 seconds, mocked as slow, hid RSVP and event details, did not adapt to phones (about 55% of views), built in Flash. Reviewers still praised the 'unsealing' feel. Greenvelope's comparison page (a competitor) claims music can play when its envelope opens.
- **Funksiyalar:** Envelope intro lessons
- **Olish mumkin bo'lgan g'oyalar:** Cap intro at about 2 s, make it skippable, never hide RSVP behind it
- **Tekshiruv:** Search results summary; article not fetched in full

### 15. nguyenhuugiatri/iphone-wedding-invitation

- URL: https://github.com/nguyenhuugiatri/iphone-wedding-invitation
- Wow-factor example from Vietnam: the invitation is an iPhone. Lock screen with photo and music widget (tap play and it unlocks), home screen with Calendar, Maps, Notes, Photos (masonry plus swipe viewer), Music playlist, Messages, Phone call log, Wallet gift QR, YouTube embed, Settings and Calculator easter eggs. RSVP is a Google Form with branching questions (guest count, shuttle bus) and prefilled personal URLs generated by an Apps Script. Notes: keep photos near 1600 px because nothing resizes them; pnpm gen:meta builds og-image.jpg.
- **Funksiyalar:** Lock-screen tap doubles as the music unlock; Prefilled personal RSVP URLs; Native-app metaphors; Branching RSVP incl. shuttle seats
- **Olish mumkin bo'lgan g'oyalar:** A 'phone UI' premium template; Lock-screen cover that starts music on first tap; Shuttle/transport question type in RSVP
- **Tekshiruv:** README read via gh 2026-10-11

### 16. Holymaiden/wedding-app

- URL: https://github.com/Holymaiden/wedding-app
- Next.js 15 / Framer Motion / Tailwind invitation with an interactive letter-opening animation (3D envelope with wax seal, floating hearts), ?to=name personalisation, music player with autoplay detection and fallback, countdown, venue maps, schedule, gallery, RSVP form, i18n (Indonesian/English), floating nav and scroll progress.
- **Funksiyalar:** Wax-seal envelope; Music with browser-restriction fallback; ?to= greeting; Scroll-spy nav
- **Olish mumkin bo'lgan g'oyalar:** Envelope and wax-seal visual language; Autoplay detection with graceful fallback
- **Tekshiruv:** README read via gh 2026-10-11

### 17. juhonamnam/wedding-invitation (+ wedding-invitation-server)

- URL: https://github.com/juhonamnam/wedding-invitation
- Korean mobile invitation template (React, TypeScript) with gallery, Naver map, guestbook, KakaoTalk share and attendance messages; a separate server repo hosts the guestbook and RSVP. If no server is configured it can show a frozen guestbook from offlineGuestBook.json, suggested as an archive after the wedding. Env flag VITE_STATIC_ONLY runs it as a pure static site.
- **Funksiyalar:** Static-only mode; Post-wedding guestbook archive; Messenger share SDK integration
- **Olish mumkin bo'lgan g'oyalar:** After-event 'archive mode' that freezes wishes as read-only; Telegram share button as the equivalent of Kakao share
- **Tekshiruv:** README read via gh 2026-10-11

### 18. VUXXE/baswara-cloudflare

- URL: https://github.com/VUXXE/baswara-cloudflare
- Small (1 star, no licence) digital invitation builder for wedding, birthday, seminar: visual builder with sidebar editor and live preview, RSVP tracking, guest check-in, WhatsApp templates, QR plus /api/og dynamic social card generator (workers-og: Satori plus resvg WASM), $slug public route with OG meta, Better Auth, D1, R2. Architecture mirror of your goal.
- **Funksiyalar:** $slug route with meta for WhatsApp; Dynamic OG image endpoint; Guest check-in
- **Olish mumkin bo'lgan g'oyalar:** Per-slug meta route design; OG image generated from invitation data
- **Tekshiruv:** README read via gh 2026-10-11

### 19. QRCoder (Shane32/QRCoder)

- URL: https://github.com/Shane32/QRCoder
- Pure C# QR generator, MIT, 5,168 stars, pushed 2026-09-11; fits your .NET backend for per-invitation and later per-guest QR images/SVG. Client-side alternatives: node-qrcode (MIT, 8,178 stars, last push 2024-08) and qr-code-styling (MIT, 2,961 stars).
- **Funksiyalar:** PNG/SVG QR generation server-side
- **Olish mumkin bo'lgan g'oyalar:** Generate QR on publish and cache as SVG/PNG
- **Tekshiruv:** Metadata via gh (repo name redirected from codebude/QRCoder)

### 20. NetVips (kleisauke/net-vips)

- URL: https://github.com/kleisauke/net-vips
- .NET binding for libvips: fast, low-memory resizing and AVIF/WebP/JPEG encoding for the upload pipeline (MIT, 531 stars, pushed 2026-09-28). ImageSharp uses the Six Labors Split License, so check terms before using it commercially.
- **Funksiyalar:** Resize and format conversion
- **Olish mumkin bo'lgan g'oyalar:** Generate 480/800/1200/1600 widths in AVIF/WebP/JPEG at upload
- **Tekshiruv:** Metadata via gh; ImageSharp licence header read

### 21. Fontsource (@fontsource/*)

- URL: https://fontsource.org/
- npm packages that self-host Google Fonts. @fontsource/cormorant-garamond 5.3.0 (OFL-1.1) ships separate woff2 files per subset (cyrillic, cyrillic-ext, latin, latin-ext, vietnamese), so you can serve only the subsets an invitation needs.
- **Funksiyalar:** Per-subset woff2; Self-hosted
- **Olish mumkin bo'lgan g'oyalar:** Build a curated font catalog with coverage flags from Fontsource files
- **Tekshiruv:** npm view and jsDelivr file listing run 2026-10-11

### 22. WebKit bug 237322 (Web Audio muted by silent switch)

- URL: https://auto-bugs.webkit.org/show_bug.cgi?id=237322
- Documents that AudioContext output is muted by the iOS ringer switch while audio/video elements still play, and the suggested opt-in navigator.audioSession.type='playback'. Closed as invalid by WebKit. MDN labels the Audio Session API experimental.
- **Funksiyalar:** Silent switch behaviour
- **Olish mumkin bo'lgan g'oyalar:** Use HTMLAudioElement; feature-detect audioSession as an extra
- **Tekshiruv:** From search results; thread not fully read

### 23. Telegram sharing and link preview notes

- URL: https://core.telegram.org/widgets/share
- Share button uses t.me/share/url?url=&text=. Link previews are built from Open Graph/Twitter/title meta tags and cached; @WebpageBot refreshes up to 10 URLs (per third-party guides). Telegram has no documented og:image limits; one bug report saw a 1MB PNG fail while a 1200x630 JPEG (about 84KB) worked.
- **Funksiyalar:** Share URL; Preview cache
- **Olish mumkin bo'lgan g'oyalar:** Telegram share button on the invitation and in the dashboard; Publish-time OG JPEG under about 150KB
- **Tekshiruv:** Share URL format from search results; caching details from third-party guides

### 24. 2GIS deeplink help

- URL: https://help.2gis.com/question/developers-launching-2gis-navigation-using-deeplink
- App scheme dgis://2gis.ru/routeSearch/rsType/<car|ctx|pedestrian|taxi>/from/<lon>,<lat>/to/<lon>,<lat>; omit from to use current location. No documented web fallback or point-display pattern on that page; test 2gis.uz links before relying on them.
- **Funksiyalar:** Route deeplink
- **Olish mumkin bo'lgan g'oyalar:** 2GIS button plus fallback to a host-pasted 2gis.uz link
- **Tekshiruv:** Fetched 2026-10-11

### 25. WCAG 2.2 SC 1.4.2 Audio Control

- URL: https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html
- Level A: audio that plays automatically for more than 3 seconds needs a pause/stop or independent volume mechanism; system volume does not count; audio started by a deliberate user action counts as user-initiated.
- **Funksiyalar:** Accessibility rule
- **Olish mumkin bo'lgan g'oyalar:** Persistent music toggle on every screen
- **Tekshiruv:** Fetched 2026-10-11

### 26. Central Asia Barometer: messaging apps in Uzbekistan, Kyrgyzstan, Kazakhstan

- URL: https://ca-barometer.org/en/publications/which-messaging-apps-are-popular-in-uzbekistan-kyrgyzstan-and-kazakhstan
- December 2023 survey: 70% of Uzbek respondents prefer Telegram, 18% WhatsApp, 4% IMO; stronger among younger and urban users. Data is from the search summary; page not fetched.
- **Funksiyalar:** Messenger preference
- **Olish mumkin bo'lgan g'oyalar:** Optimise Telegram sharing and the Telegram in-app browser first
- **Tekshiruv:** Search summary only; 2023 data

### 27. e-taklif.uz

- URL: https://e-taklif.uz/
- Uzbek template shop claiming close to 500 free and paid templates and 5-minute turnaround; price from 95,000 so'm per a search snippet (not on the fetched page). Ceremony categories: Nikoh to'y, Qiz uzatish, Sunnat to'y, Beshik to'y, Yubiley, Nahor oshi. Public gallery of recently made invitations. Page does not describe editor, RSVP, map or personalisation.
- **Funksiyalar:** Six Uzbek ceremony categories; Large template count; Navigation has a Musiqalar section
- **Olish mumkin bo'lgan g'oyalar:** Use this ceremony list as your event-type taxonomy; A music section in navigation
- **Tekshiruv:** Page fetched 2026-10-11; pricing only from search snippet

### 28. LidFly

- URL: https://lidfly.ru/events/
- Russian service where AI builds the invitation site from a chat description and edits via chat (for example moving gathering time). 490 RUB per 30 days after a 7-day free trial; program, map/route, countdown, music, gallery, RSVP with plus-ones, personal links, seating, wishlist, custom domain, no guest limit (per the vc.ru review).
- **Funksiyalar:** Chat-to-edit; Personal guest links; Seating and wishlist; Custom domain
- **Olish mumkin bo'lgan g'oyalar:** Optional 'describe your event' AI draft in the constructor; Seating/table number shown on the personal link
- **Tekshiruv:** Via vc.ru review fetched 2026-10-11; the vendor page itself was not fetched

### 29. vc.ru: top-12 wedding invitation site builders 2026

- URL: https://vc.ru/services/3041069-konstruktor-saytov-svadb-privlecheniy
- Russian-language 2026 roundup (prices checked 22 July 2026) comparing LidFly, Joy, Zola, The Knot, WeddingWire, Minted, Say I do, WedSites, Bliss & Bone, Riley & Grey, Wix and Squarespace with pros, cons and prices. Useful for a quick feature matrix; some copy is promotional.
- **Funksiyalar:** Pricing and feature lists for 12 services
- **Olish mumkin bo'lgan g'oyalar:** Feature matrix to rank must-have vs nice-to-have
- **Tekshiruv:** Fetched 2026-10-11

### 30. WedSites

- URL: https://wedsites.com/
- One-time-payment wedding site builder (Basic $39, Standard $99, Pro $199 per vc.ru). Supports separate QR codes for RSVP, check-in and the main site; a personal-invitation QR can point to the guest's own RSVP page, invitation page or a custom URL; removed guests' links show an 'invitation no longer valid' message instead of breaking.
- **Funksiyalar:** Several QR purposes; Graceful invalid-link message; Check-in form for the venue entrance
- **Olish mumkin bo'lgan g'oyalar:** Show a friendly page for revoked/unknown guest tokens; Separate QR for website vs RSVP vs check-in
- **Tekshiruv:** QR details via search result of WedSites help; pricing via vc.ru

### 31. RSVPify - personalised RSVP links and QR codes (May 4 2026 update)

- URL: https://support.rsvpify.com/en/articles/15072687-may-4th-2026-personalized-rsvp-links-and-printable-qr-codes-for-guests
- RSVPify's 2026 update: personal links skip the guest-list lookup step and each guest gets a unique QR, downloadable singly or in bulk for printing; the QR doubles as an entry ticket for check-in. The page carries an 'Enterprise Only' label near the QR feature.
- **Funksiyalar:** Per-guest unique link and QR; Bulk QR export; QR check-in
- **Olish mumkin bo'lgan g'oyalar:** Per-guest QR for printed cards and door check-in as a later feature
- **Tekshiruv:** Search snippet; article page not fetched

### 32. heejin-hwang/mobile-wedding-invitation

- URL: https://github.com/heejin-hwang/mobile-wedding-invitation
- Korean mobile invitation (React, Vite, emotion): photo gallery via react-photoswipe-gallery, Kakao map, js-confetti, optional Firebase likes and guestbook.
- **Funksiyalar:** Photoswipe gallery; Confetti; Likes and guestbook (optional)
- **Olish mumkin bo'lgan g'oyalar:** Pinch-zoom lightbox; Confetti on RSVP success
- **Tekshiruv:** README read via gh 2026-10-11

### 33. rampatra/wedding-website

- URL: https://github.com/rampatra/wedding-website
- Most-starred wedding site repo: responsive design, RSVP uploaded to a Google Sheet with email alerts and an invite-code gate, add-to-calendar for four calendars, 'Book Uber' button, YouTube venue video, Google map; hosted free on GitHub Pages.
- **Funksiyalar:** Invite code on RSVP; Ride-hailing button; Calendar for four providers
- **Olish mumkin bo'lgan g'oyalar:** Invite code gate on RSVP (spam control); Taxi/ride deep link button (Yandex Go) as a nice-to-have idea
- **Tekshiruv:** README read via gh 2026-10-11

### 34. hallee9000/wedding-invitation-for-programmers

- URL: https://github.com/hallee9000/wedding-invitation-for-programmers
- Vue-based Chinese invitation that simulates typing and running code before it opens; guests write a wish that then flies across the screen as a danmaku (bullet-comment) overlay.
- **Funksiyalar:** Themed intro; Danmaku wish overlay
- **Olish mumkin bo'lgan g'oyalar:** Floating wishes overlay as a wow template (and for a projector at the venue)
- **Tekshiruv:** README read via gh 2026-10-11

### 35. Memtly.Community (formerly WeddingShare)

- URL: https://github.com/Memtly/Memtly.Community
- C# self-hosted site where guests view and upload event photos and videos via a link or printed QR code. README states HEIC is not supported by design (let phones convert to JPG). WeddingShare (Cirx08) had 912 stars before the rebrand.
- **Funksiyalar:** Guest photo/video upload via QR; Docker image
- **Olish mumkin bo'lgan g'oyalar:** Day-of guest album as a nice-to-have module; Plan for HEIC conversion yourself
- **Tekshiruv:** README read via gh 2026-10-11

### 36. GSAP

- URL: https://gsap.com/community/standard-license/
- Now 100% free including ScrollTrigger, SplitText and others (Webflow, April 2025), under a custom Standard no-charge licence (not OSI). Permitted: any website or web app. Prohibited without written consent: use in tools that let users build visual animations without code and that compete with Webflow's visual animation builder. No enforcement reports found.
- **Funksiyalar:** ScrollTrigger, SplitText, MorphSVG, Flip
- **Olish mumkin bo'lgan g'oyalar:** Optional for custom hero sequences built by you; Avoid inside a public no-code animation editor without written consent
- **Tekshiruv:** License summary via search and ScanCode record fetched 2026-10-11; not legal advice

### 37. add-to-calendar-button

- URL: https://github.com/add2cal/add-to-calendar-button
- Web component for Google, Apple, Microsoft, Yahoo and ICS. README says it works in restricted WebViews such as the Instagram in-app browser. Licence is Elastic License 2.0 (source-available, not OSI).
- **Funksiyalar:** Multi-calendar button; Time zone handling
- **Olish mumkin bo'lgan g'oyalar:** Use as a behavioural reference; implement your own ICS and Google link to stay permissive
- **Tekshiruv:** README and LICENSE read via gh 2026-10-11

### 38. InteractionDesignFoundation/add-event-to-calendar-docs

- URL: https://github.com/InteractionDesignFoundation/add-event-to-calendar-docs/blob/master/services/google.md
- Third-party reference for Google Calendar add-event URL parameters (action=TEMPLATE, text, dates with trailing Z for UTC, details, location, ctz).
- **Funksiyalar:** URL parameter reference
- **Olish mumkin bo'lgan g'oyalar:** Build the Google Calendar link from this reference
- **Tekshiruv:** Seen in search results; not independently verified against Google's docs

### 39. vercel/satori

- URL: https://github.com/vercel/satori
- Converts HTML/CSS to SVG for OG images (MPL-2.0, 14,045 stars). Node-based; baswara uses it on Workers through workers-og. For .NET alternatives: SkiaSharp (MIT, 5,594 stars) or Playwright rendering of an HTML template.
- **Funksiyalar:** OG image from markup
- **Olish mumkin bo'lgan g'oyalar:** Pre-render OG at publish time; do not render per request
- **Tekshiruv:** Metadata via gh

### 40. thumbhash / blurhash

- URL: https://github.com/evanw/thumbhash
- Tiny image placeholders: thumbhash (MIT, 4,219 stars, last push 2024-05) and blurhash (MIT, 17,082 stars, last push 2024-07). Both stable but not recently updated.
- **Funksiyalar:** Compact placeholders
- **Olish mumkin bo'lgan g'oyalar:** Store a placeholder per photo so the gallery never shows empty boxes on slow data
- **Tekshiruv:** Metadata via gh

### 41. StatCounter Uzbekistan mobile OS share

- URL: https://gs.statcounter.com/os-market-share/mobile/uzbekistan
- Per search summary: mobile-only August 2026 Android 83.14% and iOS 16.85% (page views, not devices). Ookla median mobile download of 61.03 Mbps in May 2026 (Tashkent 92.44) is reported by Ranking.kz.
- **Funksiyalar:** Device mix and speed
- **Olish mumkin bo'lgan g'oyalar:** Android-first performance budget
- **Tekshiruv:** Search summaries; pages not fetched

### 42. e-taklifnomachi.uz

- URL: https://e-taklifnomachi.uz/templates
- Uzbek template catalog for weddings, birthdays and fotiha; advertises music, map and timer. Only the search snippet was read.
- **Funksiyalar:** Music, map, timer
- **Olish mumkin bo'lgan g'oyalar:** Fotiha as a first-class event type
- **Tekshiruv:** Search snippet only

### 43. e-taklifnomalar.uz and taklifnoma.online

- URL: https://e-taklifnomalar.uz/
- Two more small Uzbek services: e-taklifnomalar.uz claims to be the cheapest with 12+ templates and 24/7 support; taklifnoma.online (also /en) claims 8+ templates and 5-minute creation. Only search snippets were read.
- **Funksiyalar:** Templates, quick sharing
- **Olish mumkin bo'lgan g'oyalar:** Confirms the market sells on speed and price
- **Tekshiruv:** Search snippets only

### 44. Zola and The Knot wedding websites

- URL: https://www.zola.com/wedding-planning/website
- Two dominant US free builders: templates, schedule, venue info, online RSVP tied to a guest list, registry/gift lists, public or invite-only access; The Knot adds RSVP custom questions and a custom domain from $19.99/year. US-centric (registries, vendors).
- **Funksiyalar:** Guest list plus RSVP in one dashboard; Invite-only access
- **Olish mumkin bo'lgan g'oyalar:** Guest list as the central object that RSVP and links hang off
- **Tekshiruv:** Via vc.ru review only

### 45. Day of Us

- URL: https://www.producthunt.com/products/day-of-us/makers
- App-free wedding tool bundling RSVPs, song requests, photo uploads and a wishes wall; a one-time $19 upgrade unlocks unlimited guests/photos, custom link, wishes wall and PDF export (per search snippet).
- **Funksiyalar:** Song requests; Photo uploads; Wishes wall
- **Olish mumkin bo'lgan g'oyalar:** Song-request field in the RSVP form for the evening party
- **Tekshiruv:** Search snippet only

### 46. cactoide

- URL: https://github.com/polaroi8d/cactoide
- Federated, mobile-first open-source RSVP platform (Svelte), positioned as an alternative to meetup, eventbrite and partiful.
- **Funksiyalar:** Mobile-first RSVP flow
- **Olish mumkin bo'lgan g'oyalar:** Look at its RSVP form UX only; licence prevents copying
- **Tekshiruv:** Metadata only

### 47. vinitshahdeo/Wedding-Invitation

- URL: https://github.com/vinitshahdeo/Wedding-Invitation
- Animated invitation with timer and background music built for a family wedding.
- **Funksiyalar:** Timer; Background music
- **Olish mumkin bo'lgan g'oyalar:** None beyond confirming the baseline; AGPL licence
- **Tekshiruv:** Metadata only

### 48. daengdoang/simple-wedding-invitation

- URL: https://github.com/daengdoang/simple-wedding-invitation
- Simple wedding invitation landing page, recently active.
- **Funksiyalar:** Simple landing page
- **Olish mumkin bo'lgan g'oyalar:** Minimal-weight baseline for comparison
- **Tekshiruv:** Metadata only

### 49. AOS (Animate On Scroll)

- URL: https://github.com/michalsnik/aos
- Popular in Indonesian templates, but last push 2024-03-26, 375 open issues and no GitHub releases.
- **Funksiyalar:** Attribute-based scroll reveals
- **Olish mumkin bo'lgan g'oyalar:** Replace with IntersectionObserver plus CSS or Motion inView
- **Tekshiruv:** Metadata and release list via gh 2026-10-11

### 50. Lenis smooth scroll

- URL: https://github.com/darkroomengineering/lenis
- Active smooth-scroll library. Smooth-scroll hijacking can hurt low-end phones and accessibility, so avoid for a guest page aimed at cheap Android devices (my judgement).
- **Funksiyalar:** Smooth scroll
- **Olish mumkin bo'lgan g'oyalar:** Only as an opt-in desktop-only effect
- **Tekshiruv:** Metadata via gh

### 51. Howler.js

- URL: https://github.com/goldfire/howler.js
- Audio library that handles unlock logic and fallbacks; v3.2.0 released 2026-01-01 after years on 2.2.4. For one looping background track a plain HTMLAudioElement is enough, Howler is only needed for crossfades or sound effects.
- **Funksiyalar:** HTML5 audio and Web Audio abstraction
- **Olish mumkin bo'lgan g'oyalar:** Consider only if you add sound effects or crossfade between tracks
- **Tekshiruv:** Metadata and releases via gh

### 52. dotLottie web player

- URL: https://github.com/LottieFiles/dotlottie-web
- Lottie/dotLottie player (MIT, 893 stars, pushed 2026-10-07). Use only for small decorative loops (petals, hearts); airbnb/lottie-web is MIT, 32,203 stars, last push 2025-09-01.
- **Funksiyalar:** Vector animations
- **Olish mumkin bo'lgan g'oyalar:** Decorative petals or sparkles; cap file size
- **Tekshiruv:** Metadata via gh

## Tadqiqot metodikasi (agent izohi)

Research date 2026-10-11. Fetched and read directly: Chrome autoplay doc (page itself is dated 2017), WebKit iOS video policies post, Meta WhatsApp link-preview doc, WCAG 1.4.2 understanding page, Yandex Maps web launch doc (pt, rtext, rtt), 2GIS deeplink help page, taklifnomachi.uz, taklifiy.uz, toyga-shaqyru.kz, online-shaqyru.kz, e-taklif.uz, Ulems demo (ulems.my.id), vc.ru 2026 review, Joy personalised-links help page. Read via gh: READMEs and metadata (stars, licence, last push) for dewanakl/undangan, undangan-api, Sakeenah, iphone-wedding-invitation, Holymaiden/wedding-app, juhonamnam, heejin-hwang, hallee9000, rampatra, Memtly, baswara-cloudflare and Tuxtamurod-Jurayev/Taklifnoma (= mytaklif.uz README); release lists for AOS, Lenis, Howler. Measured myself: Google Fonts CSS API subsets for 28 fonts (unicode-range for Playfair Display), Fontsource Cormorant Garamond file list, Node Intl output for Uzbek locales. Only from search snippets or secondary summaries (treat as unconfirmed): mytaklif.uz price (50,000 so'm), e-taklif.uz price (from 95,000), Greenvelope music claim, RSVPify May 2026 update, WedSites QR details, Day of Us pricing, Instagram DM preview behaviour, AVIF support percentages (92-96% across vendor blogs; Safari 16.0 vs 16.4 conflict), CSS scroll-driven animation support (Firefox unconfirmed), Android/iOS share (StatCounter), Ookla speeds (via Ranking.kz), Central Asia Barometer 2023 messenger shares, GSAP licence terms (summary and ScanCode record, not legal advice). Not verified at all: Pixabay or other music licence terms, 2GIS web URL format, Uzbek personal-data localisation law (stated from memory with a flag), behaviour of Telegram/Instagram/WhatsApp in-app browsers for audio. GitHub search rate limit was hit once and succeeded on retry; the web tools hit a session limit at the very end of the run, so no further checks could be made."
