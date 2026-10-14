# Global tijoriy raqobatchilar

> Xom tadqiqot natijasi (inglizcha), 2026-10-11. Manba: tadqiqot agenti "commercial-global". Agent faktlarni o'zi gh/npm/WebFetch orqali qisman tekshirgan; alohida mustaqil tekshiruv (verify) bosqichi limit sababli bajarilmagan. Muhim qarorlardan oldin linklarni qayta tekshirish tavsiya etiladi.

## Asosiy xulosalar

- Free-to-build, pay-to-publish is the dominant model for direct-pay competitors. Riley & Grey is free to build and paid to publish. Chung Doi (Vietnam) is free to create, gives a 3-day share trial, then charges one payment to keep the card. Our Wedding Link (Indonesia) has free signup and you pay on activation. Greenvelope asks for no card until you send. Davetiyem (Turkey) puts payment inside the wizard before publish. The Western giants (Joy, Zola, The Knot, Minted) are free because they earn from registries, print and ads, which you cannot copy. Use the regional direct-pay model.
- Regional one-time prices are low and tiered. Indonesia: Our Wedding Link Basic/Premium/Eksklusif/Luxury at Rp50k/110k/180k/280k (promo, roughly US$3-17), Undang.net Rp99k/199k, MarryIO about Rp149-179k. Kazakhstan: online-shaqyru.kz at 9,900/12,900/17,900 tenge. Turkey: E-Dijital Davetiye at TRY 599.90/999.90/1,999.90 and Davetiyem at TRY 599/799. Uzbekistan: taklifnomachi.uz at 199k/349k/599k+ som (about US$17/29/50 at the 11,898 som/USD rate of 10 Oct 2026), invitely.uz at 400k, e-taklifnomalar.uz from 50k, taklifiy.uz free online. Gulf: about US$0.99-1.36 per guest for WhatsApp sending (Da3wa) or SAR 195-500 per 50 invitations (Kart). Global per-send pricing: Greenvelope US$19 for 20 guests up to US$199 for 200; Paperless Post US$0.50-1.44 per guest.
- Feature gating follows a consistent good/better/best ladder. Base: details, map, RSVP, a few photos, music from a built-in list. Middle: personal guest links, your own music upload, digital gift/envelope, wishes wall, more photos. Top: unlimited personal links, multi-language, video cover, per-guest content, clean URL without a random code, custom domain, QR check-in. Vanity URLs are a top-tier gate at the regional players: Our Wedding Link Luxury sells an 'address without random code' and taklifnomachi.uz offers a personal subdomain only in VIP. This matches the owner's random-vs-vanity plan. Joy and Zola are the exception: they give a free vanity path (withjoy.com/[url]) and charge about US$15-20/year only for a real custom domain.
- Separate content from design. Minted, Chung Doi, WedSites and Mengundang all let users switch templates without re-entering data, and Chung Doi keeps links already sent unchanged. Wix, by contrast, locks the template after launch (noted by a third-party guide). Store each invitation as structured data (meta, theme tokens, typed sections, media, music, languages) so templates stay swappable. This is the most important architectural lesson from competitors.
- Block/section editors win on reliability; free canvas wins on freedom but fails on phones. Canva's own help and builder comparison admit that free-canvas elements shrink or separate on mobile (it offers a 'Resize on mobile' toggle and tells users to check the preview). Joy, Zola, Minted, MarryIO and Mengundang use structured section forms with live preview. MarryIO's builder is a list of sections with a live side preview: Cover & Preview, Couple Data, Event Info, Dress Code & Rundown, Music, Hashtag, Guest List, Send Invitations, RSVP & Messages. Our Wedding Link offers a drag-and-drop canvas ('OwLink Studio') with easy and advanced modes, autosave, version history with restore and co-editing, but gates drag-and-drop to its Eksklusif tier and up. Start with sections plus constrained style controls and add an advanced canvas mode later.
- The 'premium feel' on the guest side comes from an opening moment plus a personal greeting. Indonesian players show a cover ('Kepada Yth. [guest name]') with an open-invitation button. Greenvelope uses an animated envelope with liner, stamp and music. Davetiyem's 'Sinematik' tier has a full-screen opening scene. Technically, Chrome allows sound only after a user gesture (or high media-engagement score, or an installed home-screen app), and `play()` can reject. The open button is therefore the correct place to start background music, with a visible play/mute fallback when play() is blocked.
- Per-guest personalized links are the main regional differentiator and are almost always paid. Our Wedding Link: up to 100 guests on Premium, unlimited on Eksklusif. E-Dijital Davetiye: Pro tier only. Undang.net: `?g=<code>`. Chung Doi: pre-filled name plus a relationship-aware greeting. thiep.site: paste a list of names and get one link and one QR code per person. Mengundang: a one-tap copy of a WhatsApp message with the personal link. Loopup: the guest name appears in the share title. In the West it is rarer: Joy's personalized eCard links appear only after you have sent an eCard and can be used by anyone you forward them to; Zola and Minted make guests search for their name. A `?to=Name` parameter is only a cosmetic greeting. Real guest identity needs an unguessable token.
- Guests should never need an account. Greenvelope, Paperless Post, Partiful and Ngay Chung Doi (guestbook) let guests respond without one. Paperlust flags Joy's default guest account prompt as a barrier for older guests. RSVP should be 10-second work (MarryIO claims about 10 seconds): attending/maybe/not, headcount, a few custom questions (E-Dijital allows up to 3 extra questions), plus-one caps and per-event attendance. Also add bot protection (Davetiyem uses Cloudflare Turnstile) and a real-time wishes/guestbook wall, which Indonesian, Vietnamese and Turkish products treat as standard.
- Competitor host analytics are thin, so a good per-guest dashboard is an easy win. The Knot shows only unique visitors per device plus the last 7 days and no names. I found no documented visitor stats for Joy or Zola. The better ones: Greenvelope shows per guest whether they opened, responded, said yes/no, or never opened, plus open rates and daily digest emails. Paperless Post shows opens and RSVPs only for invitations sent through its platform. Mengundang shows visits, guests, wishes and attendance totals. Our Wedding Link shows live totals plus a feed of recent guest activity. iWedding (Vietnam) shows who viewed, who will attend and who left wishes. Build per-guest opened/responded status, an RSVP funnel and an activity feed from day one.
- The host operations loop is guest list, then send, then track, then remind, then export. Greenvelope reminds subsets of guests and schedules sends. Our Wedding Link bulk-sends via WhatsApp, schedules, and reminds unconfirmed guests. Partiful sends text blasts and has an activity feed, a capacity cap with waitlist, and date polls. Da3wa sends WhatsApp RSVP buttons, reminders and a thank-you. The cheapest copy of this for an Uzbek product is not a paid messaging API but a 'copy message + personal link' flow into Telegram/WhatsApp (as Mengundang does), plus host notifications. Telegram is dominant in Uzbekistan (tech.az cites analysts at 88% of internet users; I could not verify this independently).
- Uzbek market state: many competitors are manual or done-for-you, and the self-serve ones are shallow. taklifnomachi.uz takes orders through Telegram with 50% upfront, 24h delivery for Standard/Premium and 2-3 days for VIP, 3 free revisions then 30,000 som each, and a link valid 6 months after the wedding. invitely.uz sells a 3-month site for 400,000 som. OLX freelancers start at 20,000 som. Self-serve exists: taklifiy.uz is free online (1-2 minutes, QR, paid print, a template-seller marketplace and a Payme-funded coin balance) and e-taklif.uz lists about 500 free and paid templates, 5-minute creation and numeric URLs like /s/13080. None of the pages I fetched shows a dashboard with per-guest tracking, a polished editor or custom music upload, which is the room for a differentiated product. Note that taklifiy.uz is free, so price alone will not win.
- Ceremony-specific content is a real moat. e-taklif.uz categorises templates as wedding, qiz oshi/girl's engagement, circumcision, cradle (beshik), anniversary and groom's dinner. Online-Shaqyru.kz sells Kyz Uzatu, Tusau Keser/Sundet Toi and Iftar invitations, with Kazakh/Russian variants at the top tier. Presets with correct Uzbek wording, sections and schedule per ceremony (nikoh, fotiha, qiz oshi, beshik, sunnat, muchal, yubiley, birthday) beat generic Western wedding templates. Fonts must also cover Uzbek Latin (oʻ, gʻ) and Cyrillic (Ў, Қ, Ғ, Ҳ). Vietnamese reviewers criticise Canva for exactly this kind of local-font gap, and Chung Doi lists Uzbek among 16 display languages.
- Slug and link policy lessons. Joy warns that changing a URL breaks old links, though QR codes update automatically. Our Wedding Link locks the couple nickname for 30 days after activation. Canva refuses to let a free address previously used by another brand be reused, as an anti-phishing measure. Davetimde and Davetiyem use `/name` style paths, while e-taklif uses numeric ids. The right design keeps a slug-history table that 301-redirects old slugs, has a rename lock, a reserved-word and impersonation blocklist, and does not instantly release retired slugs.
- How long an invitation stays alive is both a pricing lever and a trust issue. Indonesia leans toward 'active forever' one-time payment (Our Wedding Link, Undang.net), though MarryIO is inconsistent (2 months vs forever add-on). Turkey and Central Asia time-box it: E-Dijital Davetiye keeps invitations 6/8/12 months after the event by tier, Davetiyem 12 months after the wedding, Davetimde 1 month, taklifnomachi.uz 6 months, invitely.uz 3 months. Subscription models such as LidFly (490 RUB per 30 days, after a 7-day free trial) take sites down when payment stops. Decide the retention policy explicitly and show it before purchase.
- AI is arriving as an onboarding accelerator, not as the core product. LidFly builds the site from a chat description, edits it by chat commands, and lets a connected ChatGPT or Claude read responses and edit the site. The Curated Knot (India) markets 'AI-designed' templates and multi-event RSVP with per-group event visibility. These are cheap to add later on top of a structured content model (paste your details, get a draft in Uzbek).

## Tavsiyalar

- Adopt 'free to build, pay to publish' as the primary conversion mechanism. Let anyone sign up, build and fully preview. Gate at 'Publish' (and keep a free random-slug tier with caps: say N guests, M photos, library music only, small 'made with <brand>' footer like Canva). For the owner's friends, add an admin flag 'can_use_vanity_slug' plus 'plan override', so no payment is needed. Use the shape Undang.net uses: free 14 days / 50 guests / 5 photos, and Chung Doi's 3-day public trial before the one-time unlock.
- Model the invitation as a versioned JSON document: meta (ceremony type, languages, event date/time zone), theme (tokens for palette, font pair, radius, motion level), an ordered list of typed sections (cover, couple/host, event details, schedule, venue/map, gallery, RSVP, wishes, gift/card, contacts), and media + music references. Templates are theme + default sections + ceremony-specific copy. Switching template never loses content (Minted, Chung Doi, WedSites). Draft/publish as separate states with autosave and version history (Our Wedding Link).
- Build a section-based editor first, not a free canvas. Phone-first layout: a vertical list of collapsible sections, a live preview (side panel on desktop, full-screen toggle or bottom sheet on phone), a desktop/mobile preview switch, autosave with a save-state indicator, undo, and 'send me a test' preview. Constrained style controls (curated font pairs, palette swatches, a few spacing and animation presets) give users 'full control' without breaking mobile layouts. Offer an 'advanced' mode (free positioning of decorative elements, custom CSS vars) later, as Our Wedding Link does with its easy/advanced split.
- Target under 3 minutes from signup to first published link. Wizard: ceremony type (nikoh, fotiha, qiz oshi, beshik, sunnat, muchal, yubiley, birthday, other) then names, date, venue, then template, then live preview, then publish. Prefill ceremony-appropriate Uzbek copy and a default schedule. Add a 'paste your details' box and optionally an AI draft later (LidFly). Never ask for a card before preview.
- Design the public page around an opening moment. Cover screen with greeting ('Hurmatli [name]'), event names and date, and one primary button; clicking it reveals the content and starts music in the same click handler (Chrome policy), with a persistent mute/play button and a handled play() rejection. Add optional envelope/curtain animations, `prefers-reduced-motion` support, a sticky bottom RSVP button on mobile, add-to-calendar (.ics), countdown, and map deep links (Yandex Maps, Google Maps, 2GIS). Treat these as my UX inferences built from the observed competitor patterns.
- Make per-guest links core, not premium-only. Guest model: name, group (family/table/side), seats allowed, token. Public URL `/slug?g=<unguessable token>` (or `/slug/g/<token>`), never a bare name parameter. Features: paste or CSV bulk import (thiep.site, Joy CSV), one-tap 'copy message + link' for Telegram/WhatsApp (Mengundang), regenerate link, per-link QR, and a status board (not opened / opened / replied / yes / no) as in Greenvelope. Personalise the cover greeting and the link preview title (Loopup). Document the forwarded-link risk (Joy) and cap seats per link.
- RSVP spec: attending / maybe / not attending, headcount with a cap per guest link, optional per-event attendance (nikoh vs to'y vs next-day gathering), up to a few custom questions (E-Dijital limits 3 extra), wishes wall with optional 'visible only to the hosts' (Ngay Chung Doi), Cloudflare Turnstile or equivalent on public forms (Davetiyem), duplicate-submission handling per guest, instant host notification (in-app, and a Telegram bot as an inference), Excel/CSV export. Guests never need an account.
- Per-invitation dashboard (v1): unique visitors (day/7-day), per-guest opened/responded, RSVP funnel (invited, opened, replied, attending, headcount), wishes feed, recent activity feed (Our Wedding Link), and 'who has not replied' with one-tap reminder-message copy (Greenvelope). Super-admin dashboard: users, plans/flags, all invitations with unpublish and takedown reason, template and music library CRUD, audit log (who did what, when, from where), 'view as user' impersonation (logged), revenue, abuse queue.
- Slug policy: random 8-10 char slug from a confusable-free alphabet for free users; vanity slugs for premium and granted users. Rules: min length, reserved-word and brand/impersonation blocklist (admin, login, api, bank names, etc.), profanity filter, rename lock window (Our Wedding Link locks 30 days), slug-history table with 301 redirects so shared links never break (Joy breaks them), and a quarantine period before a released slug can be claimed by someone else (Canva's anti-phishing rule). Build the public site for fast, server-rendered HTML with per-invitation Open Graph tags so Telegram/WhatsApp previews show the couple's names and a cover image. This is my engineering inference; a client-only Vue SPA will not give correct link previews.
- Template and ceremony strategy: organise the library by ceremony type and cultural style (like Mengundang's 'Adat' and e-taklif's categories), ship the first 3-5 high-quality templates rather than hundreds, and guarantee Uzbek Latin and Cyrillic glyph coverage in every font (oʻ, gʻ, Ў, Қ, Ғ, Ҳ). Offer UI and invitation content in uz-Latn, uz-Cyrl, ru and en, with per-invitation language switching (Chung Doi, Online-Shaqyru, E-Dijital). Reserve a template-marketplace model (taklifiy.uz) for later.
- Music design: v1 should offer a curated library of properly licensed tracks (Davetiyem ships 8 royalty-free tracks and postpones uploads), then add own-file upload with size/duration limits, server-side transcoding to a small MP3/AAC, and a crop-to-segment tool (MarryIO). Store licence metadata per track. Add a takedown/report flow for uploaded audio since user uploads carry copyright risk.
- Pricing starting point (owner to decide): a free tier; a one-time 'Standard' in the 50k-100k som range to compete with e-taklifnomalar.uz and taklifiy.uz online; a 'Premium' around 150k-350k som that unlocks vanity slug, own-music upload, unlimited personal guest links, no footer and a longer retention; and 'Granted' (manual) for the owner's circle. Keep the managed done-for-you tier (399k-600k+ som is what taklifnomachi.uz and invitely.uz charge) as an optional paid service for the owner. Offer upgrades in place keeping the same URL (Our Wedding Link) and show retention before payment.
- Phase the build against the brother's wedding: Phase 0 (wedding-ready) = auth, one or two templates, section editor with live preview, random slug, cover + music, RSVP + wishes, guest list with personal tokens and status, simple creator dashboard, minimal admin (users, invitations, audit log, grant flag). Phase 1 = ceremony presets, music library/upload, multi-language, QR/image export, plan limits + local payments, Telegram host notifications. Phase 2 = seating plan, QR check-in, video cover, template marketplace, AI drafting. Treat the wedding as the acceptance test, but build it through the generator rather than as a special-case page.
- Open-source readiness from commit one: secrets only in environment variables, no real guest data in fixtures, template and music assets in a separate directory with clear licences (do not copy competitors' designs or assets; only borrow UX patterns), migrations and seed scripts that run from scratch, and a licence decision (MIT/Apache vs AGPL) made before going public.

## Xavflar

- Scope creep. Competitors' feature lists (QR check-in, seating plan, live streaming, video covers, co-editing) were built by teams or over years. A solo developer with a near-term wedding deadline must hold the Phase 0 cut line.
- Free canvas editors are a mobile-responsiveness trap (Canva's own docs describe elements shrinking or separating). 'Full control' must be delivered through constrained, responsive-by-construction controls, or support load and visual breakage will dominate.
- Price compression: taklifiy.uz is free online, e-taklifnomalar.uz starts at 50k som, freelancers on OLX start at 20k som, and Indonesia sells at the equivalent of a few dollars. A weak differentiator turns this into a race to the bottom.
- Music: browsers block unmuted autoplay, in-app browsers (Telegram, Instagram) behave differently from Chrome, and user-uploaded or library tracks carry copyright exposure. Needs a licensing source, size limits, and a takedown path.
- Vanity-slug abuse: phishing, impersonation of banks or officials, offensive names, squatting. Public pages on your domain also inherit your domain reputation (spam/phishing lists), so one abusive page can hurt everyone.
- Personal data: guest names, phones and RSVP answers are personal data. Uzbekistan's rules were relaxed in 2026 (details above) but implementation acts were still described as pending in some sources, and a Contabo server is outside the country. Also consider foreign guests and GDPR-style expectations if the product goes public/open source.
- Guest-link security: a forwarded personal link lets someone RSVP as the guest (Joy states this). Cosmetic `?to=Name` links are trivially forgeable. Tokens must be unguessable and rate-limited.
- Retention and lifecycle: an 'active forever' promise (Indonesian norm) creates permanent hosting and moderation cost; time-boxed expiry (6-12 months) creates complaints if not shown upfront; subscription lapse (LidFly-style) kills live invitations during or before the event.
- Payments: local acceptance (Payme, Click, Paynet/Humo, Uzum) generally requires a registered business entity and merchant onboarding; I did not verify requirements. Manual payment/granting must exist as the fallback so the product launches without it.
- Source reliability: many comparison pages are written by competitors (Greenvelope, RSVPify, WedSites, Weddingkart), prices conflict between sources (Joy and Zola domain fees, Minted URL fee, Appy Couple tiers), and several regional pages are vendor claims that I did not test as a customer.
- Link-preview/SEO: a Vue SPA does not render per-invitation Open Graph tags for crawlers (inference); without server-side rendering the shared link in Telegram/WhatsApp will look generic, which hurts the 'premium' feel at the moment of sending.
- Performance on mid-range phones with weak mobile data: heavy animations, large photos and music preloading can make the opening moment janky. Needs image optimisation, lazy loading and a performance budget.

## Egasi uchun ochiq savollar

- Money: will the product charge from the start? If yes, what is your target price band relative to taklifiy.uz (free), e-taklifnomalar.uz (from 50k som) and taklifnomachi.uz (199k-599k+ som)? Which payment channels will you accept at launch (manual card transfer, Payme, Click, Paynet/Humo, Uzum), and under which legal entity?
- Which exact features define 'premium' versus free? Candidates: vanity slug, own-music upload, personal guest links (and how many), multi-language, video cover, QR check-in, removal of the 'made with' footer, retention length, number of invitations per account.
- Retention: how long should a published invitation stay live after the event (3, 6, 12 months, forever, or archive as a read-only memory page)? Should extended retention be a paid upgrade?
- Who may receive a vanity slug at no cost (your circle only, any premium user, or both), and should granted users also get premium limits? Do you want an invite-code system for granting?
- Language scope: Uzbek Latin only, or also Cyrillic, Russian, English, Karakalpak, Tajik, Kazakh? Is the target Uzbekistan only, Central Asia/CIS, or global? (Competitors in Kazakhstan already sell Kazakh rites.)
- Which ceremonies must be supported at launch beyond nikoh to'yi, and who writes the default Uzbek wording for each (you, a copywriter, AI-assisted)?
- Who designs the templates (you, a designer, Gemini/Claude-generated, buyers/creators later)? Is a creator marketplace on your roadmap (like taklifiy.uz)?
- Primary distribution channel: Telegram first, WhatsApp, SMS, Instagram? Do you want a Telegram bot for hosts (new RSVP alerts, daily digest) and/or for guests? Are you willing to pay for official WhatsApp/SMS APIs, or stay with copy-and-send links?
- Editor ambition: are you comfortable launching with a section/form editor with live preview (my recommendation) instead of a free-drag canvas? Should the editor be phone-first or desktop-first for your expected users?
- Music: who curates the library, what licence source will you use, and will you allow user uploads (with takedown responsibility and size limits)?
- Moderation and acceptable-use: how will you handle reports of abusive, political, adult or fraudulent invitations? Do you want pre-publish review for vanity slugs?
- Guest data policy: retention and deletion of guest lists after the event, whether hosts can export, cookie/analytics consent for guests, and where the VPS is located relative to Uzbek data-law expectations (please confirm with a local lawyer).
- The brother's wedding: date, ceremony type(s), approximate guest count, languages, and which features he truly needs, so the Phase 0 cut line is fixed to a real deadline.
- Domain name and branding: do you have a short, easy-to-type domain in mind (guests type it from printed cards and read it out loud)? .uz versus a global TLD?
- Do you want optional extras that competitors sell: digital 'envelope'/gift card details (culturally sensitive in some markets, see Vietnamese reactions), live streaming link, guest photo album, QR check-in at the venue?
- Open-source plan: which licence do you prefer when the repo goes public (permissive MIT/Apache versus AGPL to discourage closed SaaS clones), and which paid assets (templates, music, fonts) must stay out of the public repo?

## Topilgan manbalar (51 ta, foydalilik bo'yicha saralangan)

| # | Nomi | Turi | Foydalilik | Region | Stack | Litsenziya | ⭐ | Oxirgi faollik | Narx |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [Joy (withjoy.com)](https://withjoy.com/wedding-website/) | product | 5 | US / global |  |  |  |  | Core free; custom domain about $19.99/yr per Joy's help and a competitor (not on the pricing page); stationery paid |
| 2 | [Greenvelope](https://www.greenvelope.com/) | product | 5 | US |  |  |  |  | From $19/mailing (20 guests); membership from $125/yr |
| 3 | [Our Wedding Link (Indonesia)](https://our-wedding.link/) | product | 5 | Indonesia |  |  |  |  | Rp50k / 110k / 180k / 280k one-time per invitation (promo; roughly US$3-17, rate not verified) |
| 4 | [Chung Doi (Vietnam)](https://chungdoi.com/vi) | product | 5 | Vietnam |  |  |  |  | Free to create; one-time payment to keep (price not on page) |
| 5 | [E-Dijital Davetiye (Turkey)](https://edijitaldavetiye.com/fiyatlandirma) | product | 5 | Turkey |  |  |  |  | TRY 599.90 / 999.90 / 1,999.90 one-time |
| 6 | [Taklifnomachi.uz (Uzbekistan)](https://taklifnomachi.uz/uz) | product | 5 | Uzbekistan |  |  |  |  | 199k / 349k / 599k+ som (about US$17 / 29 / 50) |
| 7 | [Taklifiy.uz (Uzbekistan)](https://taklifiy.uz/) | product | 5 | Uzbekistan |  |  |  |  | Online free; print and marketplace paid (no prices listed) |
| 8 | [E-taklif.uz (Uzbekistan)](https://e-taklif.uz/) | product | 5 | Uzbekistan |  |  |  |  | Free and paid templates; from 95,000 som per one snippet |
| 9 | [Chrome autoplay policy](https://developer.chrome.com/blog/autoplay) | article | 5 |  |  |  |  |  |  |
| 10 | [Paperless Post](https://www.paperlesspost.com/online-invitations) | product | 4 | US |  |  |  |  | Free for 50; coins $0.50-1.44/guest; Pro from $250/yr |
| 11 | [Partiful](https://partiful.com/) | product | 4 | US |  |  |  |  | Free (homepage claim) |
| 12 | [Canva Websites](https://www.canva.com/help/canva-websites/) | product | 4 | Global |  |  |  |  | Publish free; custom domain on Pro (price not retrieved) |
| 13 | [Joy help: personalized eCard links for guests](https://withjoy.com/help/en/articles/8342084-personalized-ecard-links-for-guests) | article | 4 |  |  |  |  |  |  |
| 14 | [Joy help: changing your URL](https://withjoy.com/help/en/articles/8296055-changing-your-url) | article | 4 |  |  |  |  |  |  |
| 15 | [Undang.net (Indonesia)](https://undang.net/) | product | 4 | Indonesia |  |  |  |  | Free 14 days; Rp99k; Rp199k (one-time, lifetime) |
| 16 | [MarryIO (Indonesia)](https://marryio.id/) | product | 4 | Indonesia |  |  |  |  | Rp149-179k one-time plus add-ons |
| 17 | [Davetiyem.com (Turkey)](https://davetiyem.com/dijital-davetiye) | product | 4 | Turkey |  |  |  |  | TRY 599 / 799 one-time |
| 18 | [LidFly (Russia)](https://lidfly.ru/events/) | product | 4 | Russia |  |  |  |  | 7-day free trial, then 490 RUB / 30 days |
| 19 | [Shaqyru24.kz (Kazakhstan)](https://shaqyru24.kz/kz/home) | product | 4 | Kazakhstan |  |  |  |  |  |
| 20 | [Online-Shaqyru.kz (Kazakhstan)](https://online-shaqyru.kz/ru/) | product | 4 | Kazakhstan |  |  |  |  | 9,900 / 12,900 / 17,900 tenge one-time |
| 21 | [Uzbekistan personal data law amendments (Article 27-1)](https://www.gazeta.uz/en/2026/01/21/data/) | article | 4 | Uzbekistan |  |  |  |  |  |
| 22 | [Zola](https://www.zola.com/wedding-planning/website) | product | 3 | US |  |  |  |  | Site free; custom domain $14.95-17.99/yr (sources conflict) |
| 23 | [The Knot wedding websites](https://www.theknot.com/gs/wedding-websites) | product | 3 | US |  |  |  |  | Free; domain about $19.99/yr (third-party) |
| 24 | [Minted wedding website](https://www.minted.com/ido) | product | 3 | US |  |  |  |  | Free core; vanity URL from $15 (Minted page snippet) vs $35-50 (review) |
| 25 | [Riley & Grey](https://www.rileygrey.com/wedding-websites) | product | 3 | US |  |  |  |  | $39/mo or $299/yr (competitor-reported); verify |
| 26 | [Appy Couple](https://www.appycouple.com/) | product | 3 | US |  |  |  |  | Unclear; sources conflict |
| 27 | [WedSites](https://www.wedsites.com/) | product | 3 | US/global |  |  |  |  | $39 / $99 / $199 one-time (vendor-reported) |
| 28 | [Say I do (sayi.do)](https://sayi.do/) | product | 3 | EU/global |  |  |  |  | Free tier; paid add-ons (prices not retrieved) |
| 29 | [vc.ru: 12 wedding-site builders ranked (2026)](https://vc.ru/services/3041069-konstruktor-saytov-svadb-privlecheniy) | article | 3 |  |  |  |  |  |  |
| 30 | [Paperlust: wedding website builders compared](https://paperlust.co/blog/wedding-website-builders-compared/) | article | 3 |  |  |  |  |  |  |
| 31 | [Mengundang (Indonesia)](https://mengundang.co.id/) | product | 3 | Indonesia |  |  |  |  | Rp25k-100k by duration |
| 32 | [iWedding (biihappy.com)](https://biihappy.com/iwedding) | product | 3 | Vietnam |  |  |  |  |  |
| 33 | [thiep.site (Vietnam)](https://thiep.site/) | product | 3 | Vietnam |  |  |  |  |  |
| 34 | [Ngay Chung Doi (Vietnam)](https://ngaychungdoi.com/) | product | 3 | Vietnam |  |  |  |  | First card free per account; paid packages exist (prices not listed) |
| 35 | [Da3wa Online (Gulf)](https://da3wa.online/en) | product | 3 | Gulf |  |  |  |  | $0.99-1.36 per guest (WhatsApp) / from $14 for 50 (page) |
| 36 | [Kart / Kart.sa (Saudi Arabia)](https://www.kart.sa/) | product | 3 | Saudi Arabia |  |  |  |  | SAR 194.99-499.99 per 50 invitations (VAT included) |
| 37 | [The Curated Knot (India)](https://thecuratedknot.com/) | product | 3 | India |  |  |  |  | Free to start (paid plans not listed) |
| 38 | [E-taklifnomalar.uz (Uzbekistan)](https://e-taklifnomalar.uz/) | product | 3 | Uzbekistan |  |  |  |  | From 50,000 som |
| 39 | [Invitely.uz (Uzbekistan)](https://www.invitely.uz/) | product | 3 | Uzbekistan |  |  |  |  | 400,000 som / 3 months |
| 40 | [Kelshi.kz (Kazakhstan)](https://astanahub.com/en/blog/kak-my-zapustili-kelshi-kazakhstanskii-servis-onlain-priglashenii) | article | 3 | Kazakhstan |  |  |  |  |  |
| 41 | [Kun.uz: how Uzbeks pay and who leads the market (Q1 2026)](https://kun.uz/en/news/2026/05/19/how-do-people-in-uzbekistan-pay-and-who-leads-the-market) | article | 3 | Uzbekistan |  |  |  |  |  |
| 42 | [Evite](https://www.evite.com/) | product | 2 | US |  |  |  |  | Free with ads; Premium about $13.99/mo (third-party) |
| 43 | [Janjiabadi (Indonesia price floor)](https://janjiabadi.com/) | product | 2 | Indonesia |  |  |  |  | Rp36-40k per year (search summary) |
| 44 | [Davetimde (Turkey)](https://davetimde.com/) | product | 2 | Turkey |  |  |  |  |  |
| 45 | [Weddingkart RSVP guide (India)](https://www.weddingkart.co/blog/best-wedding-rsvp-websites) | article | 2 |  |  |  |  |  |  |
| 46 | [Indian video invitation makers (DesiEvite, VideoInvites, Selfanimate, Inviter)](https://www.desievite.com/) | product | 2 | India |  |  |  |  | Per-template, roughly 129-1,299 INR (vendor sites) |
| 47 | [Priglas.ru (Russia, done-for-you)](https://priglas.ru/) | product | 2 | Russia |  |  |  |  | About 4,900 RUB per site |
| 48 | [Momento.uz (Uzbekistan)](https://www.momento.uz/) | product | 2 | Uzbekistan |  |  |  |  |  |
| 49 | [Incode (Azerbaijan wedding-organising app)](https://tech.az/en/posts/a-start-up-with-an-innovative-approach-to-organizing-weddings-in-azerbaijan-is-planning-to-enter-the-foreign-market-3761) | article | 2 | Azerbaijan |  |  |  |  |  |
| 50 | [tolov (Python SDK for Uzbek payment providers)](https://pypi.org/project/tolov/) | library | 2 | Uzbekistan | Python |  |  |  |  |
| 51 | [Punchbowl](https://www.punchbowl.com/) | product | 1 | US |  |  |  |  | Conflicting (free with ads vs membership) |

## Manbalar tafsiloti

### 1. Joy (withjoy.com)

- URL: https://withjoy.com/wedding-website/
- US wedding platform with a free wedding site, RSVP, registry and planner. Pricing page lists a $0 plan with unlimited guests, online RSVP, hundreds of digital invites and multiple editor accounts. Paid extras: custom domain, text messaging, premium stationery. Joy's editor is drag-and-drop with renamable pages and hundreds of templates (the template count differs by Joy blog post).
- **Funksiyalar:** Free website path withjoy.com/[your-url], changeable in Event Settings; Custom RSVP questions with conditional follow-ups, plus-one caps, households, hidden events, CSV import; Password protection per section; Personalized eCard links per guest (only after an eCard is sent); Multiple admins
- **Olish mumkin bo'lgan g'oyalar:** Event Settings URL edit with a clear warning that old links break; Section-level visibility and passwords; Multiple editors per invitation (couple, planner, family)
- **Tekshiruv:** Pricing page fetched; features from Joy's own help/blog (vendor claims). Domain price quoted from a Joy help/blog snippet and a competitor page, not the pricing page.

### 2. Greenvelope

- URL: https://www.greenvelope.com/
- Premium digital invitations with animated envelope, per-guest tracking and RSVP. Flat per-mailing price by guest count, starting at $19 for 20 guests (about $59 for 60, $99 for 100, $199 for 200 per Greenvelope-hosted comparison pages); annual membership from $125. Trial: cards to up to 10 people, no card needed until sending.
- **Funksiyalar:** Animated envelope, liner, stamp, background music; Per-guest opened/responded/never-opened tracking, daily update emails; Reminders to subsets, scheduled sends, guest groups with their own questions; Send by email, SMS, WhatsApp, Messenger or shareable link; Guests need no account
- **Olish mumkin bo'lgan g'oyalar:** Per-guest status board: opened, replied, yes/no, never opened; Preview the exact guest experience and send a test to yourself; Daily digest to the host
- **Tekshiruv:** Official homepage and pricing page fetched; the pricing-tier numbers come from Greenvelope's own comparison pages.

### 3. Our Wedding Link (Indonesia)

- URL: https://our-wedding.link/
- The most complete regional product found. Tiers (one-time, per invitation, active permanently): Basic Rp50k, Premium Rp110k, Eksklusif Rp180k, Luxury Rp280k (promo; normal Rp110k/250k/400k/800k). Free registration, pay on activation (virtual account, QRIS, e-wallet with Rp5,500 admin fee, or manual transfer). Editor 'OwLink Studio': drag-and-drop canvas with easy/advanced mode, ornament library, automatic version history with restore, co-editing with live cursors and chat. Dashboard: live totals for RSVPs/wishes/gifts, recent guest activity feed, guest manager with import and WhatsApp bulk/scheduled sends and reminders, RSVP recap with meal choice.
- **Funksiyalar:** Personal links: up to 100 guests on Premium, unlimited on Eksklusif; private invitations only for registered guests; Luxury: cleaner URL without random code, video cover, per-guest content variants, free custom domain activation; Nickname/slug locked for 30 days after activation; QR check-in guestbook (receptionist app, selfie check-in, welcome screen, reports) sold as a Luxury add-on or standalone package; WhatsApp is the main support channel; priority for higher tiers; Upgrade path from the dashboard keeps the URL
- **Olish mumkin bo'lgan g'oyalar:** Tier ladder with vanity URL at the top; Upgrade-in-place keeps the same URL; Autosave + version history + co-editing; Easy vs advanced editor mode; Rename lock window
- **Tekshiruv:** Homepage and pricelist fetched (official). Promo prices stated as valid on the fetch date.

### 4. Chung Doi (Vietnam)

- URL: https://chungdoi.com/vi
- Vietnamese e-invite site with a three-step flow: choose a template, fill details, send. Creating and customising is free; after publishing there is a 3-day share trial, then a one-time payment keeps the card forever (price shown at confirmation). Drag-and-drop style editor. Per-guest links with prefilled names and relationship-aware greetings; RSVP with companion count, vegetarian/allergy, song requests, shuttle needs; gift QR; template change without re-entering data, links unchanged; 16 display languages including Uzbek; video card generation for paid cards.
- **Olish mumkin bo'lgan g'oyalar:** Free build + short public trial + one-time unlock; Greeting derived from guest relationship (hurmatli / aziz / opa...); Language chooser per invitation
- **Tekshiruv:** Official page fetched.

### 5. E-Dijital Davetiye (Turkey)

- URL: https://edijitaldavetiye.com/fiyatlandirma
- Three one-time tiers (VAT included, no subscription): Standart TRY 599.90, Plus 999.90, Pro 1,999.90 (page also shows struck-through list prices). All tiers: custom styled invitation link, unlimited sharing, RSVP and guest management with up to 3 extra form questions, music, gallery, envelope animation, guestbook, add to calendar, reminder, map. Plus adds memory album, foreign-language option, visual editor and QR studio. Pro adds AI assistant and personal welcome screens/personal guest links. Retention after the event: 6 / 8 / 12 months by tier. 24/7 live support.
- **Olish mumkin bo'lgan g'oyalar:** Retention period as a pricing lever; Per-guest links as the top-tier gate; Cap custom RSVP questions per plan
- **Tekshiruv:** Pricing page fetched; page ambiguity on current vs struck-through price noted.

### 6. Taklifnomachi.uz (Uzbekistan)

- URL: https://taklifnomachi.uz/uz
- Managed service: Standart 199,000 som (template, edit name/date/address, Yandex Maps route, RSVP yes/no with list), Premium 349,000 (music, countdown, gallery, love story, wishes), VIP from 599,000 (custom design, 10-15 s video invitation, guest-list management, personal subdomain, unlimited changes). Orders via Telegram, 50% advance, delivery in 24 h or 2-3 days, 3 free revisions then 30,000 som, link valid 6 months after the wedding, payment via Click/Payme/card.
- **Olish mumkin bo'lgan g'oyalar:** Beat it on speed: self-serve 5-minute publish versus 24-72 h manual; Yandex Maps is the expected map integration locally
- **Tekshiruv:** Official page fetched (6 template names visible).

### 7. Taklifiy.uz (Uzbekistan)

- URL: https://taklifiy.uz/
- Self-serve Uzbek invitation creator: pick a template and fill the constructor (about 1-2 minutes), receive a link and a QR to share via Telegram/WhatsApp. Online invitations free; paper invitations paid; a coin balance topped up via Payme; a marketplace where users sell their own templates with seller plans. RSVP, music and personal links not described on the page.
- **Olish mumkin bo'lgan g'oyalar:** Template marketplace later (creators sell templates); Compete on guest management, not on price
- **Tekshiruv:** Page fetched.

### 8. E-taklif.uz (Uzbekistan)

- URL: https://e-taklif.uz/
- About 500 free and paid templates grouped by event type (wedding, girl's engagement, circumcision, cradle, anniversary, groom's dinner); claims a 5-minute creation; music page exists; published URLs are numeric (/s/13080). A search snippet quoted prices from 95,000 som and a constructor subdomain advertised picture invitations from 20,000 som (conflict).
- **Olish mumkin bo'lgan g'oyalar:** Event-type taxonomy for Uzbek ceremonies
- **Tekshiruv:** Page fetched; prices not stated on it.

### 9. Chrome autoplay policy

- URL: https://developer.chrome.com/blog/autoplay
- Official rules: muted autoplay always allowed; autoplay with sound requires user interaction, a high Media Engagement Index on desktop, or a home-screen/installed app on mobile. Apps should not assume play() succeeds and should show a play button on rejection.
- **Olish mumkin bo'lgan g'oyalar:** Open-invitation button starts audio; Persistent mute/play control; handle rejected promise
- **Tekshiruv:** Fetched. Applies to Chrome; check Safari/iOS and Telegram in-app browser behaviour by testing.

### 10. Paperless Post

- URL: https://www.paperlesspost.com/online-invitations
- Stationery-style cards and animated flyers. Pricing: first 50 invitations free (flyers), then coins per guest: Basic $0.50, Premium $1.05, All Access $1.44 per guest; Paperless Pro from $250/yr for 250 guests. Tracking of opens and RSVPs only works when sent through the platform (link-only texts show RSVPs only after response).
- **Funksiyalar:** Envelopes, liners, stamps; Guest list and RSVP tracking; Text, email and shareable-link sending; Personal design service
- **Olish mumkin bo'lgan g'oyalar:** Free allowance, then per-guest or tier pricing; Make clear which sending channels are trackable
- **Tekshiruv:** Official pricing and invitations pages fetched.

### 11. Partiful

- URL: https://partiful.com/
- Social-first event invites. Free with no paywalls per its homepage. Host customises backgrounds, fonts, animations and posters; guests respond via link; text blasts, reminders, polls, shared photo album, ticketing with QR check-in.
- **Funksiyalar:** Link-share-first, guests need no app (per reviews); Animated backgrounds/fonts with restraint; Capacity cap with waitlist; Activity feed with comments and reactions; Date polls
- **Olish mumkin bo'lgan g'oyalar:** Activity feed for the host and guests; Capacity cap/waitlist for small ceremonies; Playful, confident templates: one-click backgrounds and fonts
- **Tekshiruv:** Homepage fetched. Guest no-account claim from third-party reviews; page does not state it.

### 12. Canva Websites

- URL: https://www.canva.com/help/canva-websites/
- Free-canvas editor that publishes one- or multi-page sites. Free publish to my.canva.site (5 sites on Free, unlimited on Pro), custom domains only on paid plans (up to 5), free-plan footer 'Designed with Canva'. Mobile layout relies on a 'Resize on mobile' toggle; elements may shrink rather than reflow. Reuse of a free address previously used by another brand is blocked to prevent phishing.
- **Funksiyalar:** Free canvas with huge template/asset library; Publish panel: site address, subpath, password, favicon, search visibility; Free-plan footer branding
- **Olish mumkin bo'lgan g'oyalar:** Publish panel pattern: address, privacy, SEO toggle in one step; Free-plan branded footer as a growth loop; Anti-phishing rule for released addresses
- **Tekshiruv:** Search summary of canva.com help pages; canva.com/create and publish help pages returned 403.

### 13. Joy help: personalized eCard links for guests

- URL: https://withjoy.com/help/en/articles/8342084-personalized-ecard-links-for-guests
- Explains Joy's per-guest links: generated only after an eCard is sent, found under the guest's Tracking tab, and anyone you forward the link to can RSVP as that guest.
- **Olish mumkin bo'lgan g'oyalar:** Document the forwarded-link risk and offer a regenerate-link action
- **Tekshiruv:** Fetched.

### 14. Joy help: changing your URL

- URL: https://withjoy.com/help/en/articles/8296055-changing-your-url
- Custom ending after withjoy.com/ is allowed if not already used. Changing it breaks previously shared links (old link errors) while QR codes update automatically. Recommends short, simple addresses.
- **Olish mumkin bo'lgan g'oyalar:** Slug history with redirects instead of hard breakage
- **Tekshiruv:** Search summary of the help page; not fetched.

### 15. Undang.net (Indonesia)

- URL: https://undang.net/
- Free tier (14 days, 50 guests, 5 photos, free themes), Premium Rp99k lifetime (unlimited guests/photos, all themes, digital envelope, music, live streaming, personal link per guest, custom domain), Business Rp199k (3 invitations, QR check-in, RSVP and wishes export, priority WhatsApp support). Onboarding: choose theme, fill details, add guests (personal link generated), share and track RSVP live. Link format undang.net/[couple]?g=[guest-code].
- **Olish mumkin bo'lgan g'oyalar:** Free time-limited trial with hard caps; Four-step onboarding ending in 'share via WhatsApp and track live'
- **Tekshiruv:** Official page fetched.

### 16. MarryIO (Indonesia)

- URL: https://marryio.id/
- Rp149k (listed Rp179k) one-time, but active period is inconsistent on the page (2 months vs permanent add-on at Rp50k). Add-ons: analytics Rp30k, QR check-in Rp50k, extra gallery Rp25k. Live preview side panel, free template switching, custom URL, music upload and crop, personal greeting by guest name, digital gift via bank/QRIS, real-time guestbook, live streaming.
- **Olish mumkin bo'lgan g'oyalar:** À-la-carte add-ons (analytics, QR) instead of only tiers; Music upload with crop to a chosen segment
- **Tekshiruv:** Official page fetched; validity period contradictory on the page.

### 17. Davetiyem.com (Turkey)

- URL: https://davetiyem.com/dijital-davetiye
- Wizard: choose theme, enter details and preview, choose package and pay, publish. Seckin TRY 599, Sinematik TRY 799 (launch price until 31 Oct 2026). RSVP with per-event attendance (henna, nikah, wedding), plus-ones, children, Cloudflare Turnstile bot protection, Excel export. Music: 8 royalty-free tracks, own-MP3 upload planned. URL pattern davetiyem.com/dugun/your-name/. Stays live 12 months after the wedding; custom domain planned for a later version.
- **Olish mumkin bo'lgan g'oyalar:** Royalty-free curated track list first, upload later; Turnstile on public RSVP forms; Per-ceremony attendance toggle for multi-day weddings
- **Tekshiruv:** Page fetched.

### 18. LidFly (Russia)

- URL: https://lidfly.ru/events/
- AI wedding-site builder: pick a template, describe the event in chat, site is built and published; edit by chat commands. RSVP with plus-ones and menu, personal link for guest or family, public or closed invitation, guest list with CSV export, seating lookup by name, wishlist, music, countdown, own domain. First site free for 7 days, then 490 RUB per 30 days; custom builds from 5,000 RUB.
- **Olish mumkin bo'lgan g'oyalar:** Natural-language editing and an AI draft from pasted details; Seating lookup by guest name
- **Tekshiruv:** Official page fetched; behavior after lapsed payment not stated.

### 19. Shaqyru24.kz (Kazakhstan)

- URL: https://shaqyru24.kz/kz/home
- 100+ designs (title says 500+), phone-based creation in about 5 minutes with no app, WhatsApp sharing, personal invitation with each guest's name, automatic collection of guest replies and wishes (guests can like others' wishes), reminders and guest analytics. Pricing not listed.
- **Olish mumkin bo'lgan g'oyalar:** Guests can react to wishes; Adult-only (no children) notice option
- **Tekshiruv:** Page fetched; pricing and editor details missing.

### 20. Online-Shaqyru.kz (Kazakhstan)

- URL: https://online-shaqyru.kz/ru/
- Managed landing-style invitation sites at 9,900 / 12,900 / 17,900 tenge one-time (Evening / Holiday / Event). Holiday adds schedule, music track and responses saved to a Google Sheet; Event adds dress code/colours and Russian + Kazakh versions. Kazakh ceremonies supported: Kyz Uzatu, Tusau Keser/Sundet Toi, Iftar. Access one year; edits via a manager.
- **Olish mumkin bo'lgan g'oyalar:** Ceremony-type pages for local rites; Responses to Google Sheets as a low-effort export
- **Tekshiruv:** Page fetched.

### 21. Uzbekistan personal data law amendments (Article 27-1)

- URL: https://www.gazeta.uz/en/2026/01/21/data/
- Amendments passed by the Legislative Chamber on 20 Jan 2026 to relax the 2021 requirement that citizens' personal data be stored in Uzbekistan. Search summaries of law-firm alerts (Dentons page returned 403) say the localisation duty now covers biometric data, genetic data and telecom-user data, with other data storable abroad under conditions, and effect from 27 March 2026. Implementation details (adequacy list, standard clauses) may still be pending.
- **Tekshiruv:** Gazeta.uz page fetched (pre-signature, no date); effective-date and scope details from search summaries only. Verify on lex.uz and with a local lawyer before launch.

### 22. Zola

- URL: https://www.zola.com/wedding-planning/website
- US registry-led wedding platform with a free website and RSVP. Guests search their name to RSVP (no per-guest link documented). Custom domain price is reported inconsistently ($14.95 vs $17.99/yr). Mainstream pages note solid multi-event RSVP and free CSV export. Does not clearly offer true digital invitations with RSVP tracking per third-party guides.
- **Funksiyalar:** Free site and RSVP, guests need no account; Multi-event RSVP, meal choices; CSV export; Paid seating chart and guest texting add-ons
- **Olish mumkin bo'lgan g'oyalar:** Name-search RSVP as a fallback for people who open the generic link
- **Tekshiruv:** Third-party comparisons (Paperlust, Wedsites) only; Zola pages not fetched. Treat prices as unconfirmed.

### 23. The Knot wedding websites

- URL: https://www.theknot.com/gs/wedding-websites
- Free site and RSVP with vendor advertising. The 'View Tracker' shows unique visitors per device and the last 7 days, no names. Custom domain is a paid add-on at about $19.99/yr per a Russian review (unconfirmed).
- **Funksiyalar:** Unique-visitor counter (per device); Password option; Private events and menu questions in RSVP
- **Olish mumkin bo'lgan g'oyalar:** Simple 'unique visitors + last 7 days' counter is the floor for creator analytics
- **Tekshiruv:** Help-centre page returned 403; View Tracker details come from a search summary of that article (last updated May 2024).

### 24. Minted wedding website

- URL: https://www.minted.com/ido
- Design-led free wedding site with multi-event RSVP. Vanity URL and premium upgrades cost extra (prices reported inconsistently: $15 on Minted vs $35-50 elsewhere). Changing design never loses entered data.
- **Funksiyalar:** Multi-event RSVP; Change design any time without data loss; Custom pages; Vanity URL upsell
- **Olish mumkin bo'lgan g'oyalar:** Content/design separation so templates are swappable
- **Tekshiruv:** Search summaries of Minted's page and third-party reviews; not fetched directly.

### 25. Riley & Grey

- URL: https://www.rileygrey.com/wedding-websites
- Premium design-led wedding websites with a pay-to-publish model: free to build and preview, subscription to publish. Prices disagree across sources ($39/mo or $299/yr per one competitor; $35/mo or $240/yr per older roundups). Includes password protection, search-engine hiding and RSVP.
- **Funksiyalar:** Free to build, paid to publish; Custom domain included; Privacy: password, no-index, URL-only access; Matching printed and digital stationery
- **Olish mumkin bo'lgan g'oyalar:** Build-free, pay-at-publish gate; Per-invitation privacy toggles: password, hide from search engines
- **Tekshiruv:** Search summaries and a vc.ru review only; not fetched. Prices unverified.

### 26. Appy Couple

- URL: https://www.appycouple.com/
- Wedding website plus native guest app. Features: RSVP per event with reminders and push alerts, guest photo upload with live gallery streaming, 500+ designs, an iTunes playlist guests contribute to. Pricing not shown on the page; third parties quote $28, $39/$89 or $99.
- **Funksiyalar:** Guest app and web; Per-event invite lists; Live photo gallery on the wedding day; Family-group RSVP
- **Olish mumkin bo'lgan g'oyalar:** Guest photo album for the event day (later phase); Group RSVP where one family member answers for all
- **Tekshiruv:** Official page fetched for features; pricing only from third parties.

### 27. WedSites

- URL: https://www.wedsites.com/
- Competitor with one-time pricing: Basic $39, Standard $99, Pro $199 (per its own comparison pages); no recurring charges; connect your own domain via DNS with SSL. RSVP requires Standard or higher. Pro adds seating, budget, timeline and multilingual sites. Editor is drag-and-drop with adjustable blocks.
- **Funksiyalar:** One-time tiers; Personal prefilled RSVP links (Standard/Pro); Template switching any time; Full-site translation with language switcher (Pro)
- **Olish mumkin bo'lgan g'oyalar:** One-time tiers are an accepted price shape in this niche
- **Tekshiruv:** Prices and feature claims from WedSites' own comparison pages (self-interested). Main site did not list prices when fetched.

### 28. Say I do (sayi.do)

- URL: https://sayi.do/
- Wedding site/RSVP platform whose sections can be shown to all guests, guests invited to a chosen event, or guests with chosen tags. Free tier; domain and SMS add-ons vary by region.
- **Funksiyalar:** Section visibility rules by event or guest tag; Banner shows which guest was identified; QR codes for print invitations
- **Olish mumkin bo'lgan g'oyalar:** Visibility rules per section (everyone / group / tag) as the data model for per-group content, e.g. women-only or men-only evening, afterparty
- **Tekshiruv:** Help article fetched; pricing not verified.

### 29. vc.ru: 12 wedding-site builders ranked (2026)

- URL: https://vc.ru/services/3041069-konstruktor-saytov-svadb-privlecheniy
- Russian-language ranking with prices checked 22 Jul 2026: LidFly (490 RUB/30 days), Joy, Zola, The Knot (domain from $19.99/yr), WeddingWire, Minted ($15/yr address), Say I do, WedSites ($39/$99/$199), Bliss & Bone ($15/$21 per month), Riley & Grey ($39/mo or $299/yr), Wix (free tier; paid from $17/mo), Squarespace (block-based; no permanent free plan).
- **Olish mumkin bo'lgan g'oyalar:** Quick price table for the competitor matrix
- **Tekshiruv:** Fetched. Prices are the article's, not independently confirmed.

### 30. Paperlust: wedding website builders compared

- URL: https://paperlust.co/blog/wedding-website-builders-compared/
- Third-party comparison of Joy, Zola, The Knot, Minted, Squarespace and Google Sites: pricing, domain, RSVP, export and the main limitation of each. Flags Joy's default guest account prompt as a barrier for older guests; Zola and Minted need no guest account.
- **Tekshiruv:** Fetched. Independent-looking but affiliate/stationery site; prices partly 'not retrieved'.

### 31. Mengundang (Indonesia)

- URL: https://mengundang.co.id/
- 45 themes in categories (3D Motion, Adat, Elegan, Floral, Minimalis). Time-boxed pricing: 1 month Rp25k, 3 months Rp50k, 6 months Rp70k, 1 year Rp100k, all features included. Guest list in portal with one-tap copy of WhatsApp message including personal link. Dashboard stats: visits, guests, wishes, attendance. Alternative to self-editing: send details by WhatsApp and the team fills them in.
- **Olish mumkin bo'lgan g'oyalar:** Cultural theme categories ('Adat') as a first-class template filter; Concierge fallback for non-technical users
- **Tekshiruv:** Official page fetched.

### 32. iWedding (biihappy.com)

- URL: https://biihappy.com/iwedding
- Vietnamese service reportedly creating a separate link per guest and tracking who viewed, who will attend and who left wishes in one dashboard, with gift QR.
- **Olish mumkin bo'lgan g'oyalar:** Three-way status per guest: viewed / attending / wished
- **Tekshiruv:** Search-result description only; not fetched.

### 33. thiep.site (Vietnam)

- URL: https://thiep.site/
- Paste a list of names and get one invitation, one link and one QR per person; guests accept or decline and report how many come; admin counts by bride/groom side and exports to Excel.
- **Olish mumkin bo'lgan g'oyalar:** Paste names to bulk-create guests with links and QR; Bride-side / groom-side tagging (e.g. kelin tomon / kuyov tomon)
- **Tekshiruv:** Search-result description only; not fetched.

### 34. Ngay Chung Doi (Vietnam)

- URL: https://ngaychungdoi.com/
- Three-step flow (choose template, add details and preview, share link/QR and track RSVP). Guest wishes can be public or visible only to the couple; changes appear on the same link; Zalo/Messenger/Facebook sharing. A search summary claimed AI reading of a photographed printed invitation, but the fetched page does not show this feature.
- **Olish mumkin bo'lgan g'oyalar:** Private-to-couple wishes option
- **Tekshiruv:** Page fetched; AI-from-photo claim NOT confirmed.

### 35. Da3wa Online (Gulf)

- URL: https://da3wa.online/en
- WhatsApp-led invitations for UAE, Saudi, Kuwait, Qatar, Bahrain, Oman. WhatsApp Auto from $0.99 per guest (RSVP buttons in chat, reminders, live dashboard, calendar add; personal entry QR in the Diamond package at about $1.36 per guest). E-Invite Starter from $14 for up to 50 invitations (Arabic/English page with envelope animation, countdown, map, RSVP). Customers can upload their own design.
- **Olish mumkin bo'lgan g'oyalar:** Reminder before the event and thank-you after; Add-to-calendar button in the message
- **Tekshiruv:** Official page fetched.

### 36. Kart / Kart.sa (Saudi Arabia)

- URL: https://www.kart.sa/
- App-first service: bundles of 50 invitations at SAR 194.99 / 359.99 / 499.99 (Business), each with spare invitations for declined guests. Per-guest named invitation in all tiers, one-tap RSVP, automatic reminder one day before (Premium adds reminders for non-responders), personal entry barcode (Apple Wallet) scanned at the gate, WhatsApp/SMS sending (Kart team can send for you on Premium).
- **Olish mumkin bo'lgan g'oyalar:** Entry QR as a later phase; 'Spare invitations' trick: pricing packs that include replacements for declines
- **Tekshiruv:** Official page fetched.

### 37. The Curated Knot (India)

- URL: https://thecuratedknot.com/
- Free-to-start wedding site builder for Indian weddings: one link for all functions (Mehendi, Sangeet, Ceremony, Reception), per-event RSVP forms, guest groups see only their events, templates by tradition (Christian, Bengali, Kerala, Rajasthani), UI in English, Hindi and Tamil. WhatsApp automations are 'landing soon' per the page.
- **Olish mumkin bo'lgan g'oyalar:** Multi-event single link with per-group visibility is the natural model for Uzbek multi-day toylar (nikoh, kelin salom, tantana)
- **Tekshiruv:** Page fetched; template counts inconsistent on the page.

### 38. E-taklifnomalar.uz (Uzbekistan)

- URL: https://e-taklifnomalar.uz/
- Self-described cheapest option with prices from 50,000 som.
- **Tekshiruv:** Search snippet only; not fetched.

### 39. Invitely.uz (Uzbekistan)

- URL: https://www.invitely.uz/
- Site-invitation package at 400,000 som for one site and unlimited guests, active 3 months, 50% advance; custom design 1,000,000 som (per search snippet).
- **Tekshiruv:** Fetch failed (self-signed certificate); search snippet only.

### 40. Kelshi.kz (Kazakhstan)

- URL: https://astanahub.com/en/blog/kak-my-zapustili-kelshi-kazakhstanskii-servis-onlain-priglashenii
- Astanahub post about a Kazakhstani online-invitation service. The fetched page showed only a teaser line for another post by the same author: 'August results Kelshi.kz: 144 sales, 606,000 tenge revenue'. The article body was not available, and the year of that August is not stated.
- **Tekshiruv:** Fetch returned navigation and a teaser only. Treat the sales figure as indicative market size.

### 41. Kun.uz: how Uzbeks pay and who leads the market (Q1 2026)

- URL: https://kun.uz/en/news/2026/05/19/how-do-people-in-uzbekistan-pay-and-who-leads-the-market
- Q1 2026 results: Click net revenue 209.4 bn UZS and Payme 230.1 bn UZS; Paynet 558.5 bn UZS and owns the Humo operator; nearly 90% of revenue from transaction fees. The article does not give online-payment share or integration advice.
- **Tekshiruv:** Fetched. No market-share data; integration order is my inference.

### 42. Evite

- URL: https://www.evite.com/
- Casual invitations. Free tier is ad-supported; Premium reported at about $13.99/month to remove ads. Lacks branded event websites and full event management.
- **Olish mumkin bo'lgan g'oyalar:** Cautionary example: ads undermine formal events
- **Tekshiruv:** Third-party comparisons only (Greenvelope/RSVPify, which are competitors).

### 43. Janjiabadi (Indonesia price floor)

- URL: https://janjiabadi.com/
- Very low-priced one-year plans reported at Rp36-40k with music, love story, RSVP and wishes (about 40 basic and 12 gold themes).
- **Olish mumkin bo'lgan g'oyalar:** Shows how far prices are pushed down in a crowded market
- **Tekshiruv:** Search summary only; not fetched.

### 44. Davetimde (Turkey)

- URL: https://davetimde.com/
- One-time payment, 40 templates, own photos and music, davetimde.com/yourname links, unlimited guests; published only 1 month after the wedding (per search summary).
- **Tekshiruv:** Search summary only; not fetched.

### 45. Weddingkart RSVP guide (India)

- URL: https://www.weddingkart.co/blog/best-wedding-rsvp-websites
- Vendor-authored comparison of Indian RSVP tools (Weddingkart, Wedence, WedPlan, QuikRSVP, Invyt and others). Useful mainly as a feature checklist: multi-event RSVP, WhatsApp delivery and reminders, household grouping, bride-side vs groom-side lists, CSV with travel/dietary fields.
- **Tekshiruv:** Search summary only; self-ranking marketing content.

### 46. Indian video invitation makers (DesiEvite, VideoInvites, Selfanimate, Inviter)

- URL: https://www.desievite.com/
- Template-based video invitations sold per template (listed from about 129-499 INR on individual sites; Inviter about 799 INR) and shared on WhatsApp. Relevant mainly as the video/story-format alternative to a web invitation.
- **Olish mumkin bo'lgan g'oyalar:** Optional short vertical video or image export of the invitation for Telegram/Instagram stories
- **Tekshiruv:** Search summary only; vendor-reported.

### 47. Priglas.ru (Russia, done-for-you)

- URL: https://priglas.ru/
- Made-to-order invitation sites, typical wedding layouts about 4,900 RUB, 1-3 days, 500 RUB prepayment (per search summary).
- **Tekshiruv:** Search summary only.

### 48. Momento.uz (Uzbekistan)

- URL: https://www.momento.uz/
- Digital invitations for celebrations, contacts in Fergana (per search result).
- **Tekshiruv:** Search result only; not fetched.

### 49. Incode (Azerbaijan wedding-organising app)

- URL: https://tech.az/en/posts/a-start-up-with-an-innovative-approach-to-organizing-weddings-in-azerbaijan-is-planning-to-enter-the-foreign-market-3761
- Feb 2024 article about a Baku startup where couples build a guest list and guests receive an SMS link with event details and a reply option, plus a seating-plan feature.
- **Tekshiruv:** Search summary only; no newer status found.

### 50. tolov (Python SDK for Uzbek payment providers)

- URL: https://pypi.org/project/tolov/
- Open-source Python SDK reportedly offering one API for Payme, Click, Uzum, Paynet, Octo and Multicard. Python, not .NET, but its provider table is a handy map of what each provider exposes (pay links, webhooks).
- **Tekshiruv:** Search snippet only; package page not fetched. Check licence and maintenance before relying on it.

### 51. Punchbowl

- URL: https://www.punchbowl.com/
- Kids'-party-oriented invitations; sources disagree on whether the free tier still exists and a membership appears required.
- **Tekshiruv:** Third-party only; low relevance.

## Tadqiqot metodikasi (agent izohi)

Method: about 30 web searches plus about 40 page fetches on 2026-10-11, no files written, no servers started. Directly fetched official pages (strongest evidence): withjoy.com/pricing, greenvelope.com and its pricing page, paperlesspost.com/online-invitations and /pricing, partiful.com, appycouple.com, wedsites.com, thecuratedknot.com, lidfly.ru, our-wedding.link and its pricelist, undang.net, marryio.id, mengundang.co.id, chungdoi.com/vi, ngaychungdoi.com, edijitaldavetiye.com/fiyatlandirma, davetiyem.com/dijital-davetiye, da3wa.online, kart.sa, taklifnomachi.uz, taklifiy.uz, e-taklif.uz, shaqyru24.kz, online-shaqyru.kz, developer.chrome.com/blog/autoplay, help.sayi.do, withjoy.com/help (personalized eCard links), plus the vc.ru ranking, Paperlust comparison, Gazeta.uz and kun.uz articles. Search-summary-only (not fetched, treat as unverified vendor claims): Zola, The Knot View Tracker (help page returned 403), Minted, Riley & Grey, Evite, Punchbowl, Joy 'change URL' help page, Janjiabadi, iWedding, thiep.site, Davetimde, e-taklifnomalar.uz, invitely.uz (fetch failed with a self-signed certificate error), Momento.uz, Priglas.ru, the Indian video makers, the tolov SDK and Incode (Azerbaijan). Not retrieved at all: canva.com/create (403), Canva publish help (403, details from a search summary of canva.com help pages), Dentons data-law article (403). Price conflicts to resolve before relying on them: Joy domain ($19-20), Zola domain ($14.95 vs $17.99), Minted URL ($15 vs $35-50), Appy Couple ($28 / $39-89 / $99), Riley & Grey ($39/$299 vs $35/$240), MarryIO validity (2 months vs forever), E-Dijital Davetiye (struck-through list prices on the page). Conversions: som figures use 11,897.90 UZS/USD (official rate effective 10 Oct 2026 per a spot.uz search result, not fetched); I did not verify IDR, KZT or TRY rates, so dollar equivalents for those are approximate or omitted. Claims explicitly marked inference are mine: the Telegram bot for host alerts, server-rendered Open Graph, the bottom-sticky RSVP and animation guidance, and the suggested price band. Geographic gaps: no Tajik, Kyrgyz or Karakalpak-specific platforms found; Turkey and Gulf coverage is based on a few vendor pages; Vietnamese and Indian coverage is mostly vendor-authored. Many sources are competitors' marketing; prices are promotional snapshots that change often. Uzbekistan data-law summary combines a pre-signature Gazeta.uz article with search summaries of later law-firm alerts, so confirm the final text on lex.uz with a local lawyer."
