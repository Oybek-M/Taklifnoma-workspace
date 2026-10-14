# GitHub'dagi open-source loyihalar

> Xom tadqiqot natijasi (inglizcha), 2026-10-11. Manba: tadqiqot agenti "github-oss". Agent faktlarni o'zi gh/npm/WebFetch orqali qisman tekshirgan; alohida mustaqil tekshiruv (verify) bosqichi limit sababli bajarilmagan. Muhim qarorlardan oldin linklarni qayta tekshirish tavsiya etiladi.

## Asosiy xulosalar

- There is NO mature open-source, multi-user wedding-invitation generator with a visual constructor on GitHub. The biggest repos are single hard-coded sites (rampatra/wedding-website 1,837 stars, dewanakl/undangan 809, hallee9000/wedding-invitation-for-programmers 805, heejin-hwang/mobile-wedding-invitation 440). The nearest 'platforms' are tiny or early: sakeenah-wedding/template (207 stars, multi-tenant but config/DB-driven with no visual editor), dannycahyo/weddingly-builder (23), adhidevara/invyte (3, planning stage), niscahyo/undangan-saas (1). Nothing is worth forking; this project fills a real gap.
- The dominant architecture is 'invitation = data record + fixed renderer', served at /{slug} with a guest-name query param. Sakeenah does exactly the owner's URL shape: wedding rows live in PostgreSQL, slug (uid) regex ^[a-z0-9-]+$, link is /{uid}?guest=<base64 name>. Dewanakl/danixsofyan use ?to=Name; niscahyo uses /u/{slug}?to={code}.
- Fixed-column schemas are the anti-pattern for a constructor. weddingly-builder stores heroEnabled/galleryEnabled/musicUrl/... as columns on one WeddingSite row (1 site per user), so every new section or ceremony type needs a migration. The right model, shown by Puck (13.4k stars, MIT) and vue-wswg-editor (Vue 3, MIT): a registry of block types with a field schema -> sidebar form auto-generated -> JSON document {root/settings, blocks[{id,type,props}]} -> renderer. Store it as JSONB with schemaVersion.
- No mature Vue 3 equivalent of Puck exists. Candidates: vue-wswg-editor (66 stars, created Nov 2025, MIT), myissue-studio/vue-website-page-builder (116 stars, MIT, HTML/Tailwind-based and e-commerce oriented), buqiyuan/vite-vue3-lowcode (3.4k stars, MIT, Vue3 + Element Plus, but unmaintained since Aug 2024 on Vite 2). Realistic path for a Vue + Element Plus developer: build a small custom section-based editor using the Puck/wswg pattern, optionally vendoring ideas from wswg.
- Free-form HTML editors (GrapesJS BSD-3, Webstudio AGPL-3.0, Silex AGPL-3.0, VvvebJs Apache-2.0) and canvas editors (fabric.js, Konva, vue-fabric-editor 8k stars) are the wrong core for non-designer users: output is hard to keep responsive, they add XSS surface, and they fight the 'guided, always-beautiful' UX. Successful invitation builders (weddingly-builder, Baswara, ThiepCuoi, mytaklif.uz source) all use guided sections + global style tokens (palette, fonts) instead. Canvas tools are only relevant for a later 'export as image card' feature.
- Best editor UX references found: ThiepCuoi (inline editing - click text to type, click image to replace, drag to set face crop in frame), mytaklif.uz source (/create = form on the left, live phone preview on the right), vue-wswg-editor and Baswara (desktop/mobile viewport toggle, live preview). Combine: inline edit + sidebar fields + phone-frame preview + undo/redo (premium-wedding-website-builder portfolio README mentions local draft + undo/redo).
- The guest-side feature set has converged across the whole ecosystem and is the natural MVP section catalog: cover/envelope 'open' screen, names + date hero, countdown, event timeline (multiple events), map (Google/Yandex), photo gallery with lightbox, RSVP (attendance + guest count), guestbook/wishes (moderated), digital gift/'envelope' (bank/QR; in Uzbek context 'to'yona karta'), add-to-calendar, share buttons (Telegram/WhatsApp), background music, personalized greeting, multi-language. The envelope/cover tap also doubles as the user gesture that browsers require before audio autoplay.
- Per-guest personalization comes in three levels: (a) ?to=Name (dewanakl, danixsofyan - trivially forgeable, fine for casual use), (b) base64 name (Sakeenah), (c) opaque per-guest code/token with open-tracking (niscahyo ?to={kode}, ThiepCuoi per-guest path, Invyte guests+checkins tables). Level (c) is needed for 'who opened / who RSVPed' dashboards and is a natural premium feature; wa.me and Telegram share links with prefilled text are the delivery channel (niscahyo, ThiepCuoi).
- Role/entitlement models worth copying as ideas: niscahyo/undangan-saas has Superadmin > Master (reseller/agent) > Client with expiry, suspend, password reset (spatie roles); Invyte SCHEMA.md has tenants + memberships + plan + limits JSONB, UUIDv7 ids, soft delete, created_by/updated_by audit fields and RLS. Map to this project: Owner/SuperAdmin, normal User, 'special' User via a per-user flag (can_use_custom_slug) or plan, plus per-user limits - no need for full multi-tenant workspaces in v1.
- Link previews matter more than usual: invitations are shared mainly through Telegram/WhatsApp, which scrape Open Graph tags without running JavaScript. Pure SPAs (Sakeenah, mytaklif source) show generic previews. Baswara built a dynamic /api/og image generator and Diundang themes advertise OG support for WhatsApp. The public /{slug} page therefore needs server-injected meta tags (names, date, cover image) or SSR/prerender, even if the editor is a pure Vue SPA.
- Licensing is the main trap given the repo will go public. Safely reusable (MIT/Apache/BSD): Sakeenah (Apache-2.0), dewanakl/undangan + undangan-api (MIT), weddingly-builder (MIT), heejin-hwang (MIT), juhonamnam (MIT), iphone-wedding-invitation (MIT), django-wedding-website (Apache-2.0), Puck, vue-wswg-editor, Tiptap. Copyleft (GPL-3.0: rampatra, hallee9000, luban-h5, gathio, WeddingShare/Memtly; AGPL-3.0: Webstudio, Silex, Invyte, cactoide, vinitshahdeo, Plausible) - ideas only. NO LICENSE = all rights reserved (ThiepCuoi, mytaklif.uz source, niscahyo/undangan-saas, Baswara, NgodingSolusi, nikahfix) - ideas only. GitHub labels several Apache/MIT repos as 'Other' (Sakeenah, iphone-wedding-invitation, django-wedding-website, iammapping/wedding) because of custom headers; I read the LICENSE files to confirm.
- Local (Uzbek) OSS is essentially empty: the search 'taklifnoma' returns only one-off static HTML pages with 0-15 stars (e.g. HumoyunMamasodiqov/elektron-taklifnoma 15). The only sizeable Uzbek code is the mytaklif.uz source (Tuxtamurod-Jurayev/Taklifnoma, React 19 + Vite + Supabase) and it is explicitly 'all rights reserved'. Competitors are closed SaaS: e-taklifnomachi.uz (72h free, then 9,000 UZS / 2 months; Premium 40,000 UZS / 2 months; auto-activation via Click), taklifiy.uz (free online invitations, designer marketplace, Payme top-ups, UZ/RU/KZ/EN), mytaklif.uz (50,000 UZS one-time, manual admin approval of payment). Vanity slug, builder power and a designer marketplace are differentiation levers.
- Indonesia has by far the largest OSS wedding-invitation ecosystem (undangan digital) and its feature vocabulary maps well to Uzbek culture: Bismillah/quote section, multiple events (akad/resepsi ~ nikoh/to'y), 'amplop digital' (bank/QR gift) ~ to'yona karta, guestbook with prayers/wishes, love story, gallery, livestream link. Vietnam (ThiepCuoi) and Korea (mobile cheopcheopjang repos) add: lunar date display, Zalo/Kakao sharing, 6-language switch, guest photo upload via QR. Treat these as feature references, not code sources.
- Star counts of 2026-created repos are noisy: ThiepCuoi reached 80 stars in ~10 days, and many 0-3 star repos (utopusc, VUXXE, eunola, mahmoudfalous, vivahcraft, etc.) look like early or AI-assisted prototypes. Judge by README depth, docs (Invyte has PRD.md/SCHEMA.md/ARCHITECTURE.md) and license, not stars alone.
- For a .NET developer: no invitation SaaS exists in C#. The only notable C# project is WeddingShare/Memtly (guest photo sharing via QR, GPL-3.0, 912 + 294 stars). Useful MIT .NET building blocks are QRCoder, Audit.NET, SkiaSharp/NetVips; avoid ImageSharp for the public repo (Six Labors Split License needs a commercial license in many cases).

## Tavsiyalar

- Do not fork anything. Build the generator in the owner's stack (.NET 8 API + Vue 3 + Element Plus + PostgreSQL). Treat Sakeenah (Apache-2.0) as the architectural reference for 'invitation = row + renderer at /{slug}', and Invyte's SCHEMA.md/ARCHITECTURE.md (AGPL, read-only) as a design checklist for the schema.
- Core data model: invitations table with slug (unique, citext/lowercase), owner_user_id, status (draft/published/archived), template_id, and a JSONB document {schemaVersion, theme:{palette, headingFont, bodyFont, radius}, music:{source: library|upload|none, url, autoplay-on-open}, sections:[{id, type, visible, props}], i18n}. Keep guests, rsvps, wishes, views/events, media, audit_logs as separate tables. Use soft delete (is_deleted - same pattern the owner already uses) and created_by/updated_by.
- Constructor approach: guided section-based editor (not free-form HTML, not Canva-style canvas) built in Vue 3 on the Puck/vue-wswg pattern: a section registry where each section type declares a props schema, default props, an Element Plus form (auto-generated from the schema) and a render component; editor = section list (SortableJS/vue-draggable-plus) + inline text editing + phone-frame live preview with desktop/tablet/mobile toggle + undo/redo + autosave drafts. Spike vue-wswg-editor for 1-2 days before deciding to build fully custom; keep the JSON schema owned by the project either way.
- MVP section catalog (from ecosystem convergence): cover/envelope gate, hero (names, date, tagline), couple/family (parents names), countdown, event timeline (multi-event: nikoh, to'y, ...), venue + map (Google/Yandex), gallery (lightbox), story/quote (Bismillah/duo), gift/to'yona karta (card number or QR), RSVP, guestbook wishes (moderated), music player, share bar (Telegram/WhatsApp), footer/credits. Add ceremony presets (nikoh to'yi, fotiha, qiz oshi, beshik to'yi, sunnat to'yi, muchal, yubiley, birthday) as template families that pre-fill sections and Uzbek copy.
- Public delivery: serve /{slug} as a lightweight, separately-bundled renderer with server-injected Open Graph tags (title with names, description with date/place, cover image 1200x630) so Telegram/WhatsApp previews work; consider a dynamic OG-image endpoint (Baswara idea). Put the app under app.<domain> (or /app/*) and the vanity namespace at domain/{slug}; enforce a reserved-slug list (start from shouldbee/reserved-usernames + project routes), slug regex ^[a-z0-9-]{3,50}$ (Sakeenah/Invyte), and profanity/brand-squatting checks. Random slugs: 8-10 chars from an unambiguous alphabet, collision-checked.
- Entitlements instead of hard roles for 'special users': roles (Owner/SuperAdmin, User) + per-user plan/feature flags and limits (can_use_custom_slug, max_invitations, can_upload_music, premium_templates, expires_at). Super-admin UI grants these manually (owner's friends) now; payments (Click/Payme, as used by e-taklifnomachi/taklifiy) can flip the same flags later. Keep the reseller/agent role (niscahyo Master) as a possible future extension.
- Guests and analytics: guests table with opaque code per guest (not a guessable name), party/household grouping (czue Party/Guest), invited_at/opened_at, RSVP linked to guest, optional anonymous RSVP for public link; CSV import/export; 'copy personalized link' and prefilled Telegram/WhatsApp share text. Record lightweight events (view, open envelope, music play, rsvp, share click, map click) in an events table for the per-invitation dashboard; super-admin dashboard aggregates users, invitations, storage, and an audit_logs table (actor, action, entity, before/after, IP, UA) - Audit.NET (MIT) or a hand-rolled EF Core interceptor.
- Licensing hygiene before the repo goes public: pick the license now (see open questions); never copy code from GPL/AGPL or unlicensed repos (ThiepCuoi, mytaklif source, niscahyo, Invyte, rampatra, luban-h5) - read for ideas only; keep a THIRD_PARTY_NOTICES file for MIT/Apache/BSD code you do reuse (Sakeenah, Ulems, Puck patterns); separate ASSETS license for templates/fonts/music (Google Fonts OFL, CC0 music); add gitleaks/secret scanning pre-commit, .env.example only, no audio/photos/user data in git history, and never repeat the README anon-key leak seen in mytaklif's repo.
- Template strategy: ship 4-6 polished JSON-driven templates (1 for the brother's wedding, 1 Uzbek-national ornamental, 1 minimal, 1 romantic, 1 birthday, 1 sunnat/beshik), each a theme + default sections. Model template ownership (author, license, status) from day one so a Taklifiy-style designer marketplace or a 'custom HTML template' escape hatch (storytune-style sandboxed ZIP) is possible later without migrations.
- Music: built-in library of CC0/royalty-free or properly licensed tracks (plus folk melodies recorded/licensed for this use); user upload limited (mp3/ogg/m4a, size and duration caps, server-side validation/transcoding) with a copyright acknowledgement and takedown path; start playback only from the cover tap (browser autoplay policy), persist mute choice, and test inside Telegram/Instagram in-app browsers and iOS Safari early.
- Images: resize/convert on upload to WebP/AVIF with SkiaSharp or NetVips (MIT) rather than ImageSharp; store originals outside the web root; serve through Nginx with long cache headers; per-user storage quota controlled by plan.
- Security for user-generated content on your own domain: strict CSP on public pages, no raw HTML/script from users (allow-list rich text from Tiptap), rate-limit and captcha (e.g. Cloudflare Turnstile) on RSVP/wishes, wish moderation queue, report/abuse button + admin takedown, noindex option, and a monitor for phishing misuse (UGC on the apex domain can get the whole domain flagged by Safe Browsing).
- Delivery plan for the first real use: time-box a vertical slice (auth, one template, 8 core sections, slug, RSVP, OG preview, music, admin grant of custom slug) and use it for the brother's wedding as the production pilot; keep a hard-coded static fallback copy of that invitation (exported HTML) in case the generator slips. Use Sakeenah/Ulems/iPhone/ThiepCuoi pages as visual benchmarks in review.

## Xavflar

- Scope creep toward 'Canva in the browser': free-position canvas editing, drag-resize everywhere and custom HTML are the expensive, fragile features; competitors that succeed use guided sections.
- License contamination: many of the most attractive references are GPL-3.0, AGPL-3.0 or have no license (ThiepCuoi, mytaklif.uz source, niscahyo, Baswara, Invyte AGPL). Copying even snippets can force relicensing or create takedown risk once the repo is public. GitHub also mislabels some Apache/MIT repos as 'Other', so verify LICENSE files, not badges.
- Immature building blocks: the only Vue 3 builder aligned with the plan (vue-wswg-editor) has 66 stars and ~10 months of history; buqiyuan/vite-vue3-lowcode is unmaintained; AOS is unmaintained since Mar 2024. Pin versions, wrap behind your own interfaces.
- Star counts and READMEs for repos created in 2026 are unreliable (rapid-growth repos, AI-assisted prototypes with 0-3 stars). Verify by reading code/docs before depending on any pattern.
- Link previews and in-app browsers: SPA-only public pages will show generic previews in Telegram/WhatsApp; Telegram/Instagram in-app webviews may restrict autoplay, fullscreen, fonts or storage. Needs early cross-device testing.
- Copyright of music and fonts/images: competitors ship famous songs (e.g. mytaklif.uz lists 'A Thousand Years'); user-uploaded copyrighted music is a takedown/legal risk for the platform and its public repo. Template photos/ornaments (Pixabay/Freepik in some repos) have their own terms.
- Abuse and reputation: custom vanity slugs on a shared domain invite squatting, impersonation and phishing; one flagged user page can damage the domain's reputation (Safe Browsing, Telegram link blocks).
- Personal data of guests (names, phone numbers, attendance) and Uzbek law: the 2021 data-localization rule was loosened in March 2026 (cross-border storage allowed under adequacy/SCC/standards conditions, a 49-country adequacy list adopted July 2026, US only for DPF-certified companies) but some categories remain local. Contabo VPS location matters; this is from news summaries only - confirm with a lawyer.
- Security design mistakes seen in OSS: admin panel as a client-side SPA route over a BaaS protected only by RLS (mytaklif source), guessable ?to=Name personalization, secrets/keys committed in READMEs or .env files. Keep authz in the .NET API and use opaque guest tokens.
- Single-VPS operational risk: media storage growth (photos, mp3), backups and restore tests, and traffic spikes on the wedding day; plan object storage or quota + CDN/Nginx caching and nightly pg_dump + media backups (owner already runs this on Contabo).
- Image library licensing trap: SixLabors ImageSharp (Six Labors Split License) can require a paid commercial license depending on use; choose SkiaSharp/NetVips/Magick.NET for a repo that will be public and possibly monetized.
- Open-sourcing a SaaS: going public with a permissive license lets others host a competing service with the same code; AGPL or a split (AGPL core + permissive templates, as Invyte does) is a deliberate choice that should be made before the first public commit.

## Egasi uchun ochiq savollar

- Which open-source license for the final public repo: MIT/Apache-2.0 (max adoption, others may run competing paid services), AGPL-3.0 (protects against closed SaaS clones, blocks some corporate users), or AGPL core + MIT templates (Invyte-style)? This decides which third-party code and ideas can be reused starting today.
- Editor depth for v1: guided section editor with theme tokens (recommended), or also a free-position canvas / custom HTML mode? Who is the target user - non-technical couples on a phone, or the owner and a few friends first?
- Hosting topology: app.<domain> vs domain/app for the editor, and is a wildcard subdomain or path-only (domain/slug) enough? Is Nginx + .NET serving injected OG tags acceptable, or do you prefer SSR/prerendering (Nuxt) for public pages?
- Monetization and tiers: is there a free tier with limits (number of invitations, expiry after X days like the 72-hour/2-month models in Uzbekistan), what makes 'premium' (custom slug, premium templates, personalized guest links, own music), and when do Click/Payme integrations matter versus manual grants by the super-admin?
- Music policy: curated library only, or allow user uploads? Who sources/licenses the library (Uzbek folk and wedding tracks), and what is the takedown procedure?
- Languages at launch: Uzbek Latin only, or Latin + Cyrillic + Russian + English? Any need for right-to-left or special calendar display (Hijri, lunar) for some ceremonies?
- Which ceremony types and template families must exist on day one (nikoh, fotiha, qiz oshi, beshik, sunnat, muchal, yubiley, birthday) and what specific cultural sections are required (Bismillah/ayat header, parents' names, to'yona karta, kelin salom, men/women separate events)?
- Guest data: collect phone numbers? Retention period after the event (auto-delete like gathio)? Where may data be stored given Uzbekistan's data-localization rules - is the Contabo region acceptable?
- Brother's wedding: what is the date, and is a hard-coded static fallback acceptable if the generator is not ready? That date should fix the MVP scope.
- Who may create templates: only the owner, trusted friends, or external designers (marketplace like taklifiy.uz) - and should template authors get revenue share later?
- Abuse and moderation stance for vanity slugs and user content: manual approval of custom slugs, banned-words list, report-and-takedown process, can the super-admin impersonate/edit any invitation and is that logged?
- Open-source scope: is the entire app public (including admin, billing hooks and premium templates) or a public core with private premium assets?

## Topilgan manbalar (50 ta, foydalilik bo'yicha saralangan)

| # | Nomi | Turi | Foydalilik | Region | Stack | Litsenziya | ⭐ | Oxirgi faollik | Narx |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [sakeenah-wedding/template (Sakeenah)](https://github.com/sakeenah-wedding/template) | repo | 5 | Indonesia | Bun, React 19 + Vite, Hono API, PostgreSQL, Tailwind v4, Motion, Zod, TanStack Query, Cloudflare Workers or Docker | Apache-2.0 (README + LICENSE file; GitHub shows 'Other') | 207 | 2026-07-29 (created 2024-12-24) |  |
| 2 | [adhidevara/invyte](https://github.com/adhidevara/invyte) | repo | 4 | Indonesia | Next.js 15, TypeScript, PostgreSQL 16 + Drizzle (RLS), Redis + BullMQ, MinIO/S3, Better Auth, Tailwind 4 + shadcn/ui, Framer Motion, Turborepo, Caddy/Nginx | AGPL-3.0 core (LICENSE file is AGPL; README states templates are MIT) | 3 | 2026-06-29 (created 2026-05-20) |  |
| 3 | [dannycahyo/weddingly-builder (The Evermore)](https://github.com/dannycahyo/weddingly-builder) | repo | 4 | Global (Indonesian author) | Astro 5, React 19, Tailwind 4, Prisma 6 + PostgreSQL, Framer Motion, React Hook Form + Zod, Radix UI, Cloudinary | MIT | 23 | 2025-12-28 (created 2025-10-21) |  |
| 4 | [niscahyo/undangan-saas](https://github.com/niscahyo/undangan-saas) | repo | 4 | Indonesia | Laravel 9, Inertia.js + Vue 3 + Vite (dashboard), Blade + Tailwind (public pages), MySQL, spatie/laravel-permission, spatie/laravel-medialibrary, Breeze | none (all rights reserved - ideas only) | 1 | 2026-08-03 (created 2026-08-03) |  |
| 5 | [phamduybk/ThiepCuoi (thiep.site)](https://github.com/phamduybk/ThiepCuoi) | repo | 4 | Vietnam | PHP + SQLite (php-cli, gd, zip, curl), run by .bat/.sh script; public URL via *.jagame.vn subdomain relay | none (all rights reserved - ideas only) | 80 | 2026-10-08 (created 2026-09-30) |  |
| 6 | [Tuxtamurod-Jurayev/Taklifnoma (mytaklif.uz source)](https://github.com/Tuxtamurod-Jurayev/Taklifnoma) | repo | 4 | Uzbekistan | React 19 + TypeScript, Vite 8, Tailwind (CDN), React Router 7, Supabase (PostgreSQL) + localStorage cache | none / 'all rights reserved' in README (ideas only) | 0 | 2026-09-24 (created 2026-09-16) | 50,000 UZS one-time per invitation (README) |
| 7 | [dewanakl/undangan + dewanakl/undangan-api (Ulems)](https://github.com/dewanakl/undangan) | repo | 4 | Indonesia | HTML/CSS/vanilla JS, Bootstrap 5.3, AOS, Canvas Confetti; backend PHP custom framework 'Kamu', PostgreSQL, Docker, JWT | MIT (both repos) | 809 | 2025-10-05 / 2025-10-06 |  |
| 8 | [puckeditor/puck](https://github.com/puckeditor/puck) | library | 4 |  | React/TypeScript | MIT | 13458 | 2026-10-09 |  |
| 9 | [sjmc11/vue-wswg-editor](https://github.com/sjmc11/vue-wswg-editor) | library | 4 |  | Vue 3, TypeScript, Vite plugin | MIT | 66 | 2026-08-24 |  |
| 10 | [E-Taklifnomachi (e-taklifnomachi.uz)](https://e-taklifnomachi.uz/) | product | 4 | Uzbekistan |  |  |  |  | 72h free; 9,000 UZS / 2 months; Premium 40,000 UZS / 2 months |
| 11 | [VUXXE/baswara-cloudflare (and predecessor VUXXE/Baswara)](https://github.com/VUXXE/baswara-cloudflare) | repo | 3 | Indonesia | TanStack Start (React 19), Cloudflare Workers + D1 (SQLite) + R2, Drizzle, Better Auth, Tailwind v4, Framer Motion, workers-og (Satori + resvg WASM) | none (ideas only) | 1 | 2026-09-13 (created 2026-06-16) |  |
| 12 | [handharr-labs/invitatio](https://github.com/handharr-labs/invitatio) | repo | 3 | Indonesia | Next.js 16, React 19, TS 6, Tailwind 4, Supabase, NextAuth, @handharr-labs Forge Kit (GitHub Packages) | MIT | 0 | 2026-07-09 (created 2026-07-08) |  |
| 13 | [6ixGODD/storytune-site](https://github.com/6ixGODD/storytune-site) | repo | 3 | Global | Next.js 16, MongoDB 7, JWT cookies, Resend, Zod, Pino, Vitest + Testcontainers, nginx, Docker | none (ideas only) | 2 | 2026-07-28 (created 2026-05-12) |  |
| 14 | [dhannyjsb/wedding-invitation (Diundang official themes)](https://github.com/dhannyjsb/wedding-invitation) | repo | 3 | Indonesia | Vue 3, Vite, Tailwind, Animate CSS, AOS, Vue Router, Vue Viewer, Vue 3 Video Player | MIT (per GitHub search listing) | 37 | 2022-05-16 |  |
| 15 | [heejin-hwang/mobile-wedding-invitation](https://github.com/heejin-hwang/mobile-wedding-invitation) | repo | 3 | South Korea | React + TypeScript + Vite, emotion/styled, Kakao Maps SDK, Firebase | MIT | 440 | 2025-08-12 |  |
| 16 | [czue/django-wedding-website](https://github.com/czue/django-wedding-website) | repo | 3 | USA | Django, Bootstrap | Apache-2.0 (LICENSE header; GitHub shows 'Other') | 501 | 2024-06-24 |  |
| 17 | [Cirx08/WeddingShare -> Memtly/Memtly.Community](https://github.com/Memtly/Memtly.Community) | repo | 3 | Global | C# / ASP.NET, Docker, env-var configuration (GALLERY_ALLOWED_FILE_TYPES etc.) | GPL-3.0 | 294 | 2026-09-26 (Memtly.Community); WeddingShare 2026-05-08 |  |
| 18 | [myissue-studio/vue-website-page-builder](https://github.com/myissue-studio/vue-website-page-builder) | library | 3 |  | Vue 3, TypeScript, Tailwind | MIT | 116 | 2026-09-23 |  |
| 19 | [GrapesJS/grapesjs](https://github.com/GrapesJS/grapesjs) | library | 3 |  | TypeScript, framework-agnostic | BSD-3-Clause (LICENSE text read; GitHub shows 'Other') | 26297 | 2026-10-06 |  |
| 20 | [buqiyuan/vite-vue3-lowcode](https://github.com/buqiyuan/vite-vue3-lowcode) | repo | 3 |  | Vue 3, TypeScript, Vite 2, Element Plus, Vant | MIT | 3405 | 2024-08-20 |  |
| 21 | [ueberdosis/tiptap](https://github.com/ueberdosis/tiptap) | library | 3 |  |  | MIT | 38687 | 2026-10-11 |  |
| 22 | [SortableJS/Sortable and Alfred-Skyblue/vue-draggable-plus](https://github.com/Alfred-Skyblue/vue-draggable-plus) | library | 3 |  |  | MIT | 4012 | 2026-03-13 |  |
| 23 | [motiondivision/motion-vue (motion-v)](https://github.com/motiondivision/motion-vue) | library | 3 |  |  | MIT | 2217 | 2026-10-10 |  |
| 24 | [pure-admin/vue-pure-admin, vbenjs/vue-vben-admin, kailong321200875/vue-element-plus-admin](https://github.com/pure-admin/vue-pure-admin) | repo | 3 |  |  | MIT | 20669 | 2026-10-09 / 2026-10-10 / 2026-09-01 |  |
| 25 | [.NET building blocks: Audit.NET, QRCoder, SkiaSharp, NetVips, Magick.NET (and ImageSharp warning)](https://github.com/thepirat000/Audit.NET) | library | 3 |  |  | MIT / MIT / MIT / MIT / Apache-2.0; ImageSharp Six Labors Split | 2659 | 2026-09-16 and later |  |
| 26 | [shouldbee/reserved-usernames](https://github.com/shouldbee/reserved-usernames) | library | 3 |  |  | MIT | 669 | 2023-05-26 |  |
| 27 | [Taklifiy (taklifiy.uz)](https://taklifiy.uz/) | product | 3 | Uzbekistan / Kazakhstan / Russia |  |  |  |  | online free; coins via Payme (exact prices not stated on page) |
| 28 | [utopusc/invitation-builder (Sanal Davetiye)](https://github.com/utopusc/invitation-builder) | repo | 2 | Turkey | Next.js 16, Supabase (Postgres + Auth), shadcn/ui, Framer Motion | none | 0 | 2026-02-11 |  |
| 29 | [rampatra/wedding-website](https://github.com/rampatra/wedding-website) | repo | 2 | India/global | HTML + Sass + jQuery, Gulp, Google Apps Script, GitHub Pages | GPL-3.0 (copyleft - do not copy code) | 1837 | 2025-10-08 |  |
| 30 | [hallee9000/wedding-invitation-for-programmers](https://github.com/hallee9000/wedding-invitation-for-programmers) | repo | 2 | China | Vue | GPL-3.0 | 805 | 2023-10-27 |  |
| 31 | [juhonamnam/wedding-invitation](https://github.com/juhonamnam/wedding-invitation) | repo | 2 | South Korea | React, Vite, Naver Map + Kakao SDK | MIT | 68 | 2026-07-29 |  |
| 32 | [nguyenhuugiatri/iphone-wedding-invitation](https://github.com/nguyenhuugiatri/iphone-wedding-invitation) | repo | 2 | Vietnam | TypeScript (Vite/Vercel deploy) | MIT (LICENSE file; GitHub shows 'Other') | 52 | 2026-09-29 |  |
| 33 | [iammapping/wedding](https://github.com/iammapping/wedding) | repo | 2 | China | Sails.js (Node), WeChat official account | Apache-2.0 (LICENSE header; GitHub shows 'Other') | 3113 | 2022-05-25 |  |
| 34 | [lowercasename/gathio](https://github.com/lowercasename/gathio) | repo | 2 | Global |  | GPL-3.0 | 466 | 2026-09-30 |  |
| 35 | [polaroi8d/cactoide](https://github.com/polaroi8d/cactoide) | repo | 2 | Global |  | AGPL-3.0 | 397 | 2026-08-20 |  |
| 36 | [hasanhatemdev/gateqr](https://github.com/hasanhatemdev/gateqr) | repo | 2 | Global | JavaScript, Postgres, Redis, Docker | MIT | 1 | 2026-07-25 |  |
| 37 | [WeddingBlocks (iwanperkilo/weddingblocks, WordPress plugin)](https://wordpress.org/plugins/weddingblocks/) | repo | 2 | Indonesia | WordPress / Gutenberg blocks | GPL-2.0-or-later (per wordpress.org) | 0 | 2026-09-15 (GitHub repo created 2026-07-01) |  |
| 38 | [ikuaitu/vue-fabric-editor (+ Qiu-Jun/element-fabric-editor)](https://github.com/ikuaitu/vue-fabric-editor) | library | 2 |  | Vue, fabric.js | MIT | 7995 | 2026-07-21 |  |
| 39 | [ly525/luban-h5](https://github.com/ly525/luban-h5) | repo | 2 |  | Vue 2/JS | GPL-3.0 | 6243 | 2026-01-03 |  |
| 40 | [fabricjs/fabric.js and konvajs/konva](https://github.com/fabricjs/fabric.js) | library | 2 |  |  | MIT (Konva LICENSE verified; fabric via GitHub) | 31463 | 2026-10-11 / 2026-10-07 |  |
| 41 | [goldfire/howler.js and katspaugh/wavesurfer.js](https://github.com/goldfire/howler.js) | library | 2 |  |  | MIT / BSD-3-Clause | 25363 | 2025-11-23 / 2026-10-09 |  |
| 42 | [umami-software/umami (and plausible/analytics)](https://github.com/umami-software/umami) | library | 2 |  |  | MIT (Umami) / AGPL-3.0 (Plausible) | 39306 | 2026-10-10 / 2026-10-09 |  |
| 43 | [OrchardCMS/OrchardCore](https://github.com/OrchardCMS/OrchardCore) | library | 2 |  |  | BSD-3-Clause | 8194 | 2026-10-11 |  |
| 44 | [Other Uzbek competitors seen only in search snippets (mytaklif.uz, e-taklif.uz + constructor.e-taklif.uz, e-taklifnomalar.uz, taklifnoma.online)](https://mytaklif.uz/) | product | 2 | Uzbekistan |  |  |  |  | roughly 9,000-95,000 UZS depending on service/tier |
| 45 | [daengdoang/simple-wedding-invitation](https://github.com/daengdoang/simple-wedding-invitation) | repo | 1 | Indonesia |  | MIT | 301 | 2026-09-07 (archived) |  |
| 46 | [vinitshahdeo/Wedding-Invitation (+ sarthak-1998/WeddingEvite fork)](https://github.com/vinitshahdeo/Wedding-Invitation) | repo | 1 | India |  | AGPL-3.0 | 256 | 2024-07-17 |  |
| 47 | [arifintajul4/nikahfix](https://github.com/arifintajul4/nikahfix) | repo | 1 | Indonesia |  | none | 69 | 2026-03-06 |  |
| 48 | [prevwong/craft.js, webstudio-is/webstudio, silexlabs/Silex, givanz/VvvebJs](https://github.com/prevwong/craft.js) | library | 1 |  |  | MIT / AGPL-3.0 / AGPL-3.0 / Apache-2.0 | 8757 | see description |  |
| 49 | [Uzbek and regional OSS long tail (HumoyunMamasodiqov/elektron-taklifnoma, muslimbek-sotvoldiyev/taklifnoma, oybekjohn/taklifnoma, khamraev03/ToyTaklifnoma, ...)](https://github.com/HumoyunMamasodiqov/elektron-taklifnoma) | repo | 1 | Uzbekistan / Turkey / Russia / Kazakhstan |  | mostly none | 15 |  |  |
| 50 | [Long tail of young builder prototypes (0-3 stars)](https://github.com/topics/digital-invitation) | other | 1 |  |  |  |  |  |  |

## Manbalar tafsiloti

### 1. sakeenah-wedding/template (Sakeenah)

- URL: https://github.com/sakeenah-wedding/template
- Multi-tenant digital wedding invitation platform: one deployment serves unlimited weddings, each a DB row addressed by a uid slug (regex ^[a-z0-9-]+$), with personalized guest links, attendance tracking, real-time wishes, audio, countdown, Google Maps and digital envelope. Weddings are data, not code. No visual editor (config/DB driven), and the repo ships only the template/app side of the 'Sakeenah platform'. Closest OSS match to the owner's /slug model.
- **Funksiyalar:** Multi-tenant: uid-based routing, isolated wishes/analytics per wedding; Personalized links /{uid}?guest=<base64 name> via generate-links script; i18n (id/en), agenda list, bank accounts (digital envelope), wishes with unique constraint; Zod validation at API boundary, Vitest + e2e tests, Docker + docker-compose; Config shape (title, groom/bride, parents, agenda[], audio{src,title,autoplay}, ogImage) is a good seed for a JSON document
- **Olish mumkin bo'lgan g'oyalar:** Slug rule and /{slug}?guest= link format; Data-driven invitation config shape (agenda array, audio block, ogImage); Per-invitation isolation of wishes/RSVP/analytics; Zod-style validation at the edge (use FluentValidation on .NET); Bulk personalized link generation script -> admin 'export guest links' feature
- **Tekshiruv:** gh repo view metadata; README, Architecture wiki, invitation.schema.js, config.js, routes.js and generate-invitation-link.js read; LICENSE head read (Apache 2.0).

### 2. adhidevara/invyte

- URL: https://github.com/adhidevara/invyte
- Early-stage (created May 2026) self-hosted, open-source digital wedding invitation SaaS for couples AND operators/wedding organizers, with 7 planning documents in-repo (PRD.md, SCHEMA.md, ARCHITECTURE.md, DEPLOYMENT.md, todo.md, CLAUDE.md, lessons.md). Rich roadmap: templates with color/font/photo customization, per-guest links, RSVP, moderated guestbook, digital envelope, multi-event, CSV import of thousands of guests, analytics (who opened, when), WhatsApp blast and QR check-in (marked 'coming soon'), AI design generation. Code is immature (3 stars, 'early development') but the docs are a ready-made reference plan.
- **Funksiyalar:** SCHEMA.md: users, tenants(slug regex ^[a-z0-9][a-z0-9-]{2,49}$, plan, limits JSONB), memberships(role), invitations, events, guests, rsvps, checkins, themes, media, wishes, subscriptions; UUIDv7 primary keys, soft delete, created_by/updated_by, TIMESTAMPTZ; Path-based multi-tenant routing + row-level security; Pluggable adapters for storage/messaging/AI/payment; Progressive enhancement: public invitation pages should work without JS
- **Olish mumkin bo'lgan g'oyalar:** Read SCHEMA.md and ARCHITECTURE.md as a checklist when designing the owner's PG schema; Plan/limits JSONB per account for free vs special users; Dual licensing idea: AGPL core + permissively licensed templates; Moderation of guestbook wishes before display; Adapter pattern for WhatsApp/Telegram/SMS senders
- **Tekshiruv:** gh metadata; README, SCHEMA.md and first part of ARCHITECTURE.md read; LICENSE head read (AGPL-3.0). Do not copy code or schema text verbatim (AGPL).

### 3. dannycahyo/weddingly-builder (The Evermore)

- URL: https://github.com/dannycahyo/weddingly-builder
- Section-based wedding website builder with a couple dashboard: edit hero, story, events, gallery, registry, music sections; global palette + heading/body font; Cloudinary image and audio upload; password-protected guest page; unique shareable slug; RSVP table with export; envelope-opening entrance animation with music started on interaction. One site per user. Good concrete MVP of 'constructor + user dashboard + slug', and a cautionary data model (one wide row with per-section boolean/column fields).
- **Funksiyalar:** Global styles: primaryColor/secondaryColor/accentColor + headingFont/bodyFont; Per-section enable toggles and titles; Music upload (musicUrl/title/artist) with autoplay-on-interaction; isPublished + optional site password; RSVP with dietary restrictions and message; events ordered by order int
- **Olish mumkin bo'lgan g'oyalar:** Global style tokens (3 colors + 2 fonts) as the first level of customization; Publishing state (draft/published) + optional password protection; RSVP export (CSV/Excel) from per-invitation dashboard; Avoid its wide-row schema: use a sections JSONB array instead
- **Tekshiruv:** gh metadata, README and prisma/schema.prisma read in full.

### 4. niscahyo/undangan-saas

- URL: https://github.com/niscahyo/undangan-saas
- Multi-tenant SaaS for digital invitations (wedding, birthday, events) with an agent/reseller hierarchy. Roles: Superadmin (all users, clients, templates, global stats), Master (agent who manages own clients, extends validity, suspends), Client (creates invitations, guests, gallery, RSVP/wishes). 4 public templates with customizable colors, countdown, music, gallery, RSVP + guestbook, per-guest unique link with open tracking, WhatsApp wa.me sending with 'sent' marking, transactions table. Self-registration is disabled (accounts created in panel). Closest match to the owner's 'super-admin + special users' model, but no license and a classic server-rendered template approach (no visual constructor).
- **Funksiyalar:** Models: Event, EventDetail, EventSetting, Agenda, Gallery, Guest, GuestbookMessage, Rsvp, Template, Transaction, Setting; Public URL /u/{slug}?to={guest code}; tracks when a guest opened; Public pages are lightweight Blade, dashboard is a Vue SPA (two-surface split); Account validity/expiry and suspend controls for resellers
- **Olish mumkin bo'lgan g'oyalar:** Two-surface architecture: heavy editor app vs very light public renderer; Reseller/agent role as a future extension of 'special users'; Expiry/suspend and manual account creation by admin; Guest code + opened_at tracking
- **Tekshiruv:** gh metadata; README read; app/Models and migrations file list read; no LICENSE file present.

### 5. phamduybk/ThiepCuoi (thiep.site)

- URL: https://github.com/phamduybk/ThiepCuoi
- Vietnamese free, self-run online wedding card: download, double-click, get a public link. Best-in-class editing UX in OSS: edit directly on the page (click text to type, click image to replace, drag to align a face inside a frame), 10 themes, per-guest personalized card (opens as an envelope with the guest's name; 16 Vietnamese honorific forms with prefilled invitation text), RSVP with groom-side/bride-side stats and Excel export, send via Zalo/Messenger, guests upload photos via a QR on tables, background music (classical wedding tracks or own), effects (hearts, petals, snow, glitter), lunar-date + countdown, 6 languages, password-lock of page/album. Very new and fast growing; NO license file.
- **Funksiyalar:** Inline WYSIWYG editing on the live page; Theme switcher bar + music + effects pickers at bottom; Guest list with relationship-aware greetings, personal link per guest, RSVP stats by side; QR code for guest photo upload (event-day feature); Optional page/album password
- **Olish mumkin bo'lgan g'oyalar:** Inline editing + 'bottom bar' for theme/music/effects as the editor UX; Per-guest envelope with the guest's name; Event-day QR photo upload (maybe v2); Honorific/greeting presets (Uzbek equivalents: hurmatli ..., aziz mehmonlar)
- **Tekshiruv:** gh metadata; full README read (features, install, usage); no LICENSE file; not cloned.

### 6. Tuxtamurod-Jurayev/Taklifnoma (mytaklif.uz source)

- URL: https://github.com/Tuxtamurod-Jurayev/Taklifnoma
- The only sizeable Uzbek-language code found: source of mytaklif.uz, an online wedding/nikoh/sunnat/fotiha invitation service (50,000 UZS one-time). Home page with 3D phone preview, 8 themes (Yashil Zumrad, Zarhal Hashamat, Romantik Pushti, Klassik Oq, Milliy Zardo'zi, Boho Terrakota, Moviy Qirollik, Qora Velvet), /create constructor with real-time split-screen preview, music picker (Yor-yor, A Thousand Years, Sensiz, or own link), 'to'yona karta' gift card number, guest page /t/:slug (floating music player, countdown, Google Calendar add, Google+Yandex Maps buttons, agenda, gallery lightbox, RSVP, wishes board, Telegram/WhatsApp share), /cpanel admin (stats, approve invitation after manual payment, RSVP lists, wish moderation). Explicitly 'all rights reserved'; README also exposes a live Supabase project URL and anon key.
- **Funksiyalar:** Public route /t/:slug and wishes page /t/:slug/tilaklar; Admin approves invitation after payment ('Ruxsat berish & Havolani ochish'); Site stats: visits, created invitations, pending orders, total revenue
- **Olish mumkin bo'lgan g'oyalar:** Local feature expectations: Yandex Maps button, to'yona karta, Yor-yor/national music, milliy/hashamatli/romantik categories; Draft -> pending -> published lifecycle with admin approval; Lesson: admin panel as an SPA route over a BaaS with only RLS is weak - keep admin authz in the .NET API
- **Tekshiruv:** gh metadata; README read in full (features, routes, stack, license line).

### 7. dewanakl/undangan + dewanakl/undangan-api (Ulems)

- URL: https://github.com/dewanakl/undangan
- Most popular Indonesian invitation template (809 stars, 498 forks, MIT): single vanilla HTML/JS page with Bootstrap 5, AOS animations, confetti, Google Fonts, light/dark theme, ?to=Guest name greeting, comments/likes/GIF (Tenor) via a separate self-hostable PHP API (undangan-api, 118 stars, JWT, Postgres/Docker, Postman collection) that issues an access key from a dashboard.html. Author warns v4 is in development and recommends v3.14.0. Shows how much the market values 'copy template, edit index.html' - i.e. the exact pain the owner wants to remove.
- **Funksiyalar:** ?to= personalization; Comment/like API decoupled from the static page; Hosted trial API for non-developers; Edit-by-hand index.html (no builder)
- **Olish mumkin bo'lgan g'oyalar:** Section markup and animation choices (MIT, safe to study/copy with attribution); Decouple guest interactions (wishes/likes/RSVP) into a small public API with rate limiting and moderation; Dark/light theme toggle on guest page
- **Tekshiruv:** gh metadata and READMEs read.

### 8. puckeditor/puck

- URL: https://github.com/puckeditor/puck
- MIT-licensed modular visual editor for React: you define components with typed fields and a render function; Puck gives drag-and-drop canvas, sidebar field editor and outputs JSON {root, content[], zones}, each item {type, props{id,...}}; slot fields replace deprecated DropZones. Not usable from Vue, but the best-documented model for 'component registry -> fields -> JSON -> renderer' to replicate in Vue.
- **Tekshiruv:** gh metadata; README and data-model doc page read.

### 9. sjmc11/vue-wswg-editor

- URL: https://github.com/sjmc11/vue-wswg-editor
- Vue 3 library for visual page builders: drag-and-drop blocks, sidebar field editor (text, textarea, select, color, repeater) with validation, desktop/mobile responsive preview, layouts, JSON data ({blocks, settings}), Vite plugin that auto-discovers blocks/layouts/fields. Closest ready-made fit for a Vue 3 constructor, but very young (created Nov 2025, 66 stars) and docs are thin.
- **Olish mumkin bo'lgan g'oyalar:** Timebox a 1-2 day spike to judge fit vs custom editor; if used, pin version and keep data schema owned by you
- **Tekshiruv:** gh metadata; README and docs landing page read (field schema details not documented on landing page).

### 10. E-Taklifnomachi (e-taklifnomachi.uz)

- URL: https://e-taklifnomachi.uz/
- Uzbek online invitation service (closed). Invitations are live web pages: music, countdown, interactive map, gallery, event types (wedding, birthday, fotiha, sunnat to'yi), editable after publishing. Standard: free for 72 hours, then 9,000 UZS for 2 months. Premium: 40,000 UZS for 2 months - multi-page, opening scene, letter to guests, scratch-to-reveal date, personalized guest-name links, Uzbek/Russian. Payment via Click (Uzcard/Humo) with automatic activation; link closes when the paid period ends.
- **Olish mumkin bo'lgan g'oyalar:** Time-limited activation model and 'link closes after expiry' behavior; Premium = personalized guest links + richer scenes; Click payment integration as a later monetization step
- **Tekshiruv:** WebFetch of the site on 2026-10-11.

### 11. VUXXE/baswara-cloudflare (and predecessor VUXXE/Baswara)

- URL: https://github.com/VUXXE/baswara-cloudflare
- Digital invitation platform with visual builder (4 templates: Wedding Classic, Birthday Fun, Seminar, Other Party), sidebar editor + live preview, RSVP tracking, guest list with WhatsApp templates, guest check-in with QR, and a dynamic /api/og social-card image generator so WhatsApp/Facebook/X previews show the couple's names. Public route $slug.tsx with OG/WhatsApp meta. Rewritten from Supabase/Vercel to Cloudflare.
- **Olish mumkin bo'lgan g'oyalar:** Dynamic OG image per invitation (couple names + date over cover photo) for Telegram/WhatsApp previews; Event types beyond wedding (birthday, seminar) as template families; QR guest check-in
- **Tekshiruv:** gh metadata; README read.

### 12. handharr-labs/invitatio

- URL: https://github.com/handharr-labs/invitatio
- Admin-scaffolded, per-couple published wedding sites: persists a config per couple and renders it via a shared <Invitation config /> component from a design-system package; runs with zero config using an in-memory sample at /inka-riyadi; /dashboard is the admin area. Demonstrates the pure 'config in, page out' renderer contract.
- **Olish mumkin bo'lgan g'oyalar:** Renderer = pure function of a typed config document (makes preview, SSR and export trivial); Works with sample data without any backend - useful for template previews/gallery
- **Tekshiruv:** gh metadata; README read.

### 13. 6ixGODD/storytune-site

- URL: https://github.com/6ixGODD/storytune-site
- Alternative template model: admins upload self-contained HTML/CSS/JS invitation packages (ZIP); the platform stores, serves and tracks them at a per-card delivery URL, with a marketing landing page and an inspiration gallery.
- **Olish mumkin bo'lgan g'oyalar:** Option for the owner/designers to ship fully custom HTML templates as ZIPs for special cases (e.g. the brother's wedding) alongside JSON-driven templates - serve them sandboxed on a separate origin or iframe sandbox; Per-card view tracking
- **Tekshiruv:** gh metadata; README head read.

### 14. dhannyjsb/wedding-invitation (Diundang official themes)

- URL: https://github.com/dhannyjsb/wedding-invitation
- Vue 3 + Vite + Tailwind theme repo of the commercial 'Diundang' product: countdown, backsound, event timeline, map, quote, love story, guestbook (Google Sheets), digital envelope, Open Graph for Facebook/Twitter/WhatsApp, gallery (Vue Viewer), video player, invited guests, couple profiles. Useful as a Vue 3 section-component reference.
- **Olish mumkin bo'lgan g'oyalar:** Vue 3 section decomposition (cover, couple, story, gallery, gift, wishes); Related repo or-abdillh/diundang-message-api shows a tiny 'platform-as-a-service' for guest messages
- **Tekshiruv:** gh metadata and README read; license value from gh search output only.

### 15. heejin-hwang/mobile-wedding-invitation

- URL: https://github.com/heejin-hwang/mobile-wedding-invitation
- Korean mobile wedding invitation (440 stars, MIT): all content in src/data.json, photo gallery (react-photoswipe-gallery), Kakao map, optional Firebase likes + guestbook, confetti, i18n README. Good example of a clean content-in-JSON template and of the Korean 'mobile cheopcheopjang' conventions.
- **Olish mumkin bo'lgan g'oyalar:** Single data.json contract for all editable content (maps directly to the JSON document the editor should produce); Gallery lightbox and confetti micro-interactions
- **Tekshiruv:** gh metadata; README read.

### 16. czue/django-wedding-website

- URL: https://github.com/czue/django-wedding-website
- Django wedding website + guest management: Party and Guest models (group guests into one invitation, is_invited flag for tiered invitations, rehearsal-dinner flag), save-the-date and invitation emails, personal invitation page /invite/<id>/ with built-in RSVP, guest dashboard.
- **Olish mumkin bo'lgan g'oyalar:** Party (household) vs Guest data model: one link per family, N attendees; Tiered invitation waves (is_invited) and per-party RSVP
- **Tekshiruv:** gh metadata; README and LICENSE head read.

### 17. Cirx08/WeddingShare -> Memtly/Memtly.Community

- URL: https://github.com/Memtly/Memtly.Community
- Only notable C#/.NET project in this space: guests scan a QR/link and upload photos/videos to a shared gallery for an event (WeddingShare, 912 stars, rebranded to Memtly; the Memtly.Community repo, 294 stars, says it publishes front-end code for community use). Relevant as a later 'guest photo wall' module and as a .NET + Docker + env-config reference.
- **Olish mumkin bo'lgan g'oyalar:** Event-day QR photo upload with per-event galleries and file-type/size limits; Env-var driven limits and allowed upload types
- **Tekshiruv:** gh metadata; Memtly README read. Backend licensing/openness of Memtly beyond the community front end not verified.

### 18. myissue-studio/vue-website-page-builder

- URL: https://github.com/myissue-studio/vue-website-page-builder
- MIT Vue 3 drag-and-drop page builder meant to be embedded in admin/SaaS/e-commerce products; HTML+Tailwind output, custom media library hook, TypeScript. Oriented to ecommerce sections, so only partly relevant.
- **Tekshiruv:** gh metadata and README head; license file checked via API.

### 19. GrapesJS/grapesjs

- URL: https://github.com/GrapesJS/grapesjs
- Most popular open-source web builder framework (26.3k stars, BSD-3-Clause) with free-form HTML/CSS editing, blocks, style manager, plugin ecosystem. Powerful but heavy and free-form: users can break responsiveness; output is HTML (sanitization burden). Consider only for a 'power user' mode or for admin-designed templates.
- **Tekshiruv:** gh metadata; LICENSE head read.

### 20. buqiyuan/vite-vue3-lowcode

- URL: https://github.com/buqiyuan/vite-vue3-lowcode
- Vue 3 + Element Plus + Vant H5 low-code platform (3.4k stars, MIT): drag-and-drop editor, model-driven view. Author calls it an experimental toy and it has not been updated since Aug 2024 (Vite 2 era) - study the structure, do not build on it.
- **Tekshiruv:** gh metadata; README read.

### 21. ueberdosis/tiptap

- URL: https://github.com/ueberdosis/tiptap
- MIT headless rich-text editor (38.7k stars) with first-class Vue 3 support; suitable for editable text blocks with limited formatting (bold, italic, alignment) inside sections. Output must be sanitized/allow-listed.
- **Tekshiruv:** gh metadata.

### 22. SortableJS/Sortable and Alfred-Skyblue/vue-draggable-plus

- URL: https://github.com/Alfred-Skyblue/vue-draggable-plus
- Drag-and-drop list reordering for section ordering and gallery sorting (Sortable 31.2k stars MIT; vue-draggable-plus 4k stars MIT, Vue 3 composable/component).
- **Tekshiruv:** gh metadata.

### 23. motiondivision/motion-vue (motion-v)

- URL: https://github.com/motiondivision/motion-vue
- Vue port of Motion (ex Framer Motion), MIT, 2.2k stars, active - for scroll/entrance animations of invitation sections. Alternatives: AOS (28k stars MIT but unmaintained since Mar 2024), canvas-confetti (ISC), lottie-web/dotLottie (MIT), Swiper (MIT) for galleries.
- **Tekshiruv:** gh metadata for motion-vue, AOS, lottie-web, dotlottie-web, canvas-confetti, swiper.

### 24. pure-admin/vue-pure-admin, vbenjs/vue-vben-admin, kailong321200875/vue-element-plus-admin

- URL: https://github.com/pure-admin/vue-pure-admin
- MIT Vue 3 + Element Plus admin dashboards to borrow layouts, tables, role-menu patterns for the super-admin and creator dashboards: vue-pure-admin 20.7k stars (active), vue-vben-admin 33.6k stars (active; whether its current major supports Element Plus was not verified), vue-element-plus-admin 3.7k stars. Use as pattern libraries, not as a base to inherit complexity.
- **Tekshiruv:** gh metadata only.

### 25. .NET building blocks: Audit.NET, QRCoder, SkiaSharp, NetVips, Magick.NET (and ImageSharp warning)

- URL: https://github.com/thepirat000/Audit.NET
- Audit.NET (2.7k stars, MIT) for who-did-what audit trail; QRCoder (5.2k stars, MIT, repo now Shane32/QRCoder) for guest/invitation QR codes; SkiaSharp (5.6k, MIT), NetVips (531, MIT) or Magick.NET (4k, Apache-2.0) for image resize/WebP. SixLabors ImageSharp (8k stars) uses the 'Six Labors Split License' with a paid commercial tier - avoid it for a public repo you may monetize.
- **Tekshiruv:** gh metadata; ImageSharp README license section read.

### 26. shouldbee/reserved-usernames

- URL: https://github.com/shouldbee/reserved-usernames
- Dictionary of 590+ reserved usernames to prevent URL collisions with resource paths (669 stars, MIT, last push 2023). Directly relevant because invitations live at domain/{slug} next to /login, /admin, /api, /assets. Extend with Uzbek/own routes.
- **Tekshiruv:** gh metadata and description.

### 27. Taklifiy (taklifiy.uz)

- URL: https://taklifiy.uz/
- Uzbek digital invitation marketplace: online invitations free, template catalog, link + QR code output, printed paper invitations paid, coins topped up via Payme, designers can open a seller dashboard and sell templates after review. UI in Uzbek, Russian, Kazakh, English; operates in Uzbekistan, Kazakhstan, Russia. Shows a designer-marketplace business model.
- **Olish mumkin bo'lgan g'oyalar:** Template marketplace with seller dashboard (design the template entity with author/owner and review status from day one); QR code generation for each invitation
- **Tekshiruv:** WebFetch of the site on 2026-10-11.

### 28. utopusc/invitation-builder (Sanal Davetiye)

- URL: https://github.com/utopusc/invitation-builder
- Turkish digital-invitation builder: dashboard stats (total/published/draft/views), 10 invitation types x 10 theme styles x 11 animation options, color/font customization, live preview, countdown, RSVP form, public /i/[slug] page with view counter.
- **Olish mumkin bo'lgan g'oyalar:** Dashboard KPI cards (total, published, draft, views); Type x theme x animation matrix as template taxonomy
- **Tekshiruv:** gh metadata; README read.

### 29. rampatra/wedding-website

- URL: https://github.com/rampatra/wedding-website
- Most-starred wedding site on GitHub (1,837 stars): single static page with responsive layout, RSVP posting to a Google Sheet via Apps Script (no backend), RSVP email alerts, add-to-calendar for 4 services, Book Uber, embedded Google Map and YouTube. A reference for a minimal guest page; hard-coded, not a generator.
- **Olish mumkin bo'lgan g'oyalar:** Add-to-calendar button set (generate .ics server-side instead); RSVP email notification to the creator
- **Tekshiruv:** gh metadata; README summary fetched.

### 30. hallee9000/wedding-invitation-for-programmers

- URL: https://github.com/hallee9000/wedding-invitation-for-programmers
- Popular (805 stars) Vue-based, programmer-themed hard-coded wedding invitation; example of the 'one repo per wedding' approach the owner wants to avoid.
- **Tekshiruv:** gh metadata only; features not reviewed in depth.

### 31. juhonamnam/wedding-invitation

- URL: https://github.com/juhonamnam/wedding-invitation
- Korean mobile invitation template (68 stars, MIT, actively updated July 2026): gallery, venue map, guestbook, KakaoTalk share, attendance form; env-driven keys; GitHub Pages deploy.
- **Olish mumkin bo'lgan g'oyalar:** Platform-native sharing (Kakao there; Telegram/WhatsApp share intents here)
- **Tekshiruv:** gh metadata; README read.

### 32. nguyenhuugiatri/iphone-wedding-invitation

- URL: https://github.com/nguyenhuugiatri/iphone-wedding-invitation
- Concept template (52 stars in 2 weeks): invitation disguised as an iPhone - lock screen with music widget, home screen with Calendar/Maps/Reading-List widgets, Notes (full invitation), Photos (masonry album), Phone, YouTube, Wallet (gift QR), Calculator; RSVP via Google Form. Strong 'delight' reference for a special premium template.
- **Olish mumkin bo'lgan g'oyalar:** Template concepts as interactive 'scenes' (phone UI, envelope, scratch-to-reveal date) - differentiators for premium templates
- **Tekshiruv:** gh metadata; README and LICENSE head read.

### 33. iammapping/wedding

- URL: https://github.com/iammapping/wedding
- Wedding interaction system (3,113 stars): WeChat-side e-invitation shared in advance plus a big-screen mode (/wall) for the venue (live wishes/interaction, lottery-style features). Event-day 'live wall' idea; WeChat-specific and old.
- **Olish mumkin bo'lgan g'oyalar:** Optional venue 'live wall' page showing incoming wishes/photos on a projector (later phase)
- **Tekshiruv:** gh metadata; README head and LICENSE head read.

### 34. lowercasename/gathio

- URL: https://github.com/lowercasename/gathio
- Self-destructing, shareable, no-registration event pages (466 stars, GPL-3.0, TypeScript, active). Reference for minimal-friction event page + RSVP and for auto-expiring events (data minimization).
- **Olish mumkin bo'lgan g'oyalar:** Auto-expire/delete event data after a retention period; Edit link without account for guests/organizers (optional)
- **Tekshiruv:** gh metadata only.

### 35. polaroi8d/cactoide

- URL: https://github.com/polaroi8d/cactoide
- Federated mobile-first open-source RSVP platform (397 stars, AGPL-3.0, Svelte, Docker image on GHCR) - alternative to meetup.com/Partiful-style RSVP. Generic events, not invitations.
- **Tekshiruv:** gh metadata + snippet from web search.

### 36. hasanhatemdev/gateqr

- URL: https://github.com/hasanhatemdev/gateqr
- Self-hosted WhatsApp + email event invitations with RSVP and QR check-in; docker compose starts Postgres, Redis and the app; unique QR per accepted guest.
- **Olish mumkin bo'lgan g'oyalar:** QR per accepted guest and door check-in flow
- **Tekshiruv:** gh metadata; features from web-search snippet.

### 37. WeddingBlocks (iwanperkilo/weddingblocks, WordPress plugin)

- URL: https://wordpress.org/plugins/weddingblocks/
- Gutenberg/FSE plugin for digital wedding invitations: RSVP form logging to the DB, guestbook, countdown, music player block (MP3 upload), invitation template, guest name from URL parameter, admin dashboard for RSVPs/guestbook. WordPress-bound; GPL v2+.
- **Tekshiruv:** web-search snippet from wordpress.org and gh metadata; not inspected further.

### 38. ikuaitu/vue-fabric-editor (+ Qiu-Jun/element-fabric-editor)

- URL: https://github.com/ikuaitu/vue-fabric-editor
- Canvas-based image/poster editor on fabric.js + Vue (7,995 stars, MIT) with custom fonts, materials and design templates; an Element Plus port exists (Qiu-Jun/element-fabric-editor, 27 stars). Relevant only for a free-position 'image card' mode or exporting a shareable JPG/PNG of the invitation.
- **Tekshiruv:** gh metadata only.

### 39. ly525/luban-h5

- URL: https://github.com/ly525/luban-h5
- Well-known mobile H5 page builder ('mini webflow for mobile', 6.2k stars) in the style of Chinese e-invitation makers (eqxiu). GPL-3.0, so ideas only. Sister: ymm-tech/gods-pen (4.4k stars, MIT, stale since 2023).
- **Tekshiruv:** gh metadata only.

### 40. fabricjs/fabric.js and konvajs/konva

- URL: https://github.com/fabricjs/fabric.js
- Canvas libraries (31.5k and 14.9k stars, both MIT) for free-position editors; only needed if a Canva-style image editor is added later.
- **Tekshiruv:** gh metadata.

### 41. goldfire/howler.js and katspaugh/wavesurfer.js

- URL: https://github.com/goldfire/howler.js
- Audio playback helpers for the background-music player (Howler 25.4k stars MIT, last push Nov 2025; wavesurfer 10.4k stars BSD-3). Key constraint is browser autoplay policy, not the library: start music from the cover 'Open invitation' tap.
- **Tekshiruv:** gh metadata.

### 42. umami-software/umami (and plausible/analytics)

- URL: https://github.com/umami-software/umami
- Self-hosted privacy-friendly web analytics (Umami 39.3k stars MIT; Plausible 29.4k stars AGPL-3.0). Option for site-wide traffic stats, but per-invitation dashboards (views, opens per guest, RSVP funnel, music plays) are better served by an own events table in the same PostgreSQL.
- **Tekshiruv:** gh metadata.

### 43. OrchardCMS/OrchardCore

- URL: https://github.com/OrchardCMS/OrchardCore
- Modular multi-tenant .NET CMS (8.2k stars, BSD-3-Clause, very active). Considered as a build-vs-adopt alternative for tenancy/admin; judged overkill because invitations are structured JSON documents, not CMS pages, and its tenancy is host/prefix based.
- **Tekshiruv:** gh metadata only.

### 44. Other Uzbek competitors seen only in search snippets (mytaklif.uz, e-taklif.uz + constructor.e-taklif.uz, e-taklifnomalar.uz, taklifnoma.online)

- URL: https://mytaklif.uz/
- mytaklif.uz (site-style invitations, music, countdown, map links, 50,000 UZS one-time), e-taklif.uz (claims ~500 free/paid templates, constructor subdomain, prices from 20,000-95,000 UZS depending on page), e-taklifnomalar.uz (24h free, 12+ templates), taklifnoma.online (8+ templates, UZ/RU/EN). Details are from search snippets only; the e-taklif constructor page itself could not be read.
- **Tekshiruv:** web-search snippets only (not individually fetched).

### 45. daengdoang/simple-wedding-invitation

- URL: https://github.com/daengdoang/simple-wedding-invitation
- Simple Indonesian wedding invitation landing page (301 stars, MIT) - now archived. Typical hard-coded template.
- **Tekshiruv:** gh metadata only.

### 46. vinitshahdeo/Wedding-Invitation (+ sarthak-1998/WeddingEvite fork)

- URL: https://github.com/vinitshahdeo/Wedding-Invitation
- Animated invitation site for a sibling's wedding (256 stars) with countdown and background music - closest in spirit to the owner's 'brother's wedding' use case, but AGPL-3.0 and hard-coded.
- **Tekshiruv:** gh metadata only.

### 47. arifintajul4/nikahfix

- URL: https://github.com/arifintajul4/nikahfix
- Wedding invitation styled like Netflix (69 stars) - another example of themed-concept templates. No license.
- **Tekshiruv:** gh metadata only.

### 48. prevwong/craft.js, webstudio-is/webstudio, silexlabs/Silex, givanz/VvvebJs

- URL: https://github.com/prevwong/craft.js
- Other builders checked: Craft.js (React, MIT, 8.8k stars, last push Feb 2025 - stale), Webstudio (9k stars, AGPL-3.0), Silex (3k stars, AGPL-3.0), VvvebJs (8.7k stars, Apache-2.0, PHP/JS drag-drop page builder). None fits a Vue + .NET stack; the AGPL ones are copyleft.
- **Tekshiruv:** gh metadata only.

### 49. Uzbek and regional OSS long tail (HumoyunMamasodiqov/elektron-taklifnoma, muslimbek-sotvoldiyev/taklifnoma, oybekjohn/taklifnoma, khamraev03/ToyTaklifnoma, ...)

- URL: https://github.com/HumoyunMamasodiqov/elektron-taklifnoma
- GitHub search for taklifnoma / toy taklifnoma returns only single static pages with 0-15 stars (elektron-taklifnoma 15 stars HTML, taklifnoma 3 stars JS; oybekjohn/taklifnoma is Apache-2.0 HTML created 2026-10-11 - unrelated to this session's account, not inspected). Same for Turkish (davetiye), Russian (svadebnoe priglashenie) and Kazakh queries: all 0-2 star hard-coded pages. Confirms no serious OSS competitor in the region.
- **Tekshiruv:** gh search results only; repos not inspected.

### 50. Long tail of young builder prototypes (0-3 stars)

- URL: https://github.com/topics/digital-invitation
- Seen but not worth deep review: thuanbui23082004/Online-Wedding-Invitation-Builder-, chandanvfxcomp/vivahcraft, mahmoudfalous/wedding-invitation- (flow: type -> details -> message -> theme -> animation -> link), DanangRds26/eunola (roadmap only: template marketplace, payments), puthsitha/khmer-e-invitation (Next.js + Firebase, km/en, /i/[slug], dashboard, admin), dofy/invite-maker 'Tsudoi' (local-only canvas editor with CSV batch image generation), AtsukoAditia/adaundangan-msr, FIBA00/tiri (event invitations + check-in). marwanharisudin/premium-wedding-website-builder is a proprietary portfolio README (not OSS) but lists useful builder features: section reorder, desktop/mobile preview, local draft with undo/redo, static ZIP export.
- **Tekshiruv:** gh search results; READMEs of baswara, storytune, eunola, khmer-e-invitation, tsudoi, invitatio, premium-wedding-website-builder, mahmoudfalous, tiri skimmed.

## Tadqiqot metodikasi (agent izohi)

Research date 2026-10-11. READ-ONLY: no repos cloned, no files written (only gh API, WebFetch, WebSearch). Stars, license, created and last-push values were pulled live with gh repo view / gh search / gh api on this date. READMEs actually read (partially or fully) for: sakeenah-wedding/template (plus Architecture wiki, invitation.schema.js, config.js, routes.js, generate-invitation-link.js, LICENSE), dewanakl/undangan and undangan-api, adhidevara/invyte (README, SCHEMA.md, ARCHITECTURE.md, LICENSE head), dannycahyo/weddingly-builder (README + prisma schema), niscahyo/undangan-saas (README + models/migrations list), phamduybk/ThiepCuoi, Tuxtamurod-Jurayev/Taklifnoma, VUXXE/baswara-cloudflare, handharr-labs/invitatio, 6ixGODD/storytune-site, utopusc/invitation-builder, DanangRds26/eunola, puthsitha/khmer-e-invitation, dofy/invite-maker, marwanharisudin/premium-wedding-website-builder, mahmoudfalous/wedding-invitation-, nguyenhuugiatri/iphone-wedding-invitation, juhonamnam/wedding-invitation, heejin-hwang/mobile-wedding-invitation, czue/django-wedding-website, iammapping/wedding, Memtly.Community, dhannyjsb/wedding-invitation, myissue-studio/vue-website-page-builder, buqiyuan/vite-vue3-lowcode, sjmc11/vue-wswg-editor, puckeditor/puck, rampatra/wedding-website (via WebFetch). Only metadata/snippet-level (not deeply reviewed): hallee9000, daengdoang, vinitshahdeo, nikahfix, gathio, cactoide, gateqr, WeddingBlocks (license from wordpress.org snippet), luban-h5, gods-pen, fabric.js, Konva (LICENSE head only), Craft.js, Webstudio, Silex, VvvebJs, Tiptap, Sortable, vue-draggable-plus, motion-v, Howler, wavesurfer, AOS, lottie, Swiper, vue-pure-admin, vue-vben-admin, vue-element-plus-admin, Umami, Plausible, Audit.NET, QRCoder, SkiaSharp, NetVips, Magick.NET, OrchardCore, shouldbee/reserved-usernames. License caveat: GitHub reports 'Other/NOASSERTION' for Sakeenah, iphone-wedding-invitation, django-wedding-website, iammapping/wedding, GrapesJS and Konva; I read their LICENSE headers (Apache-2.0 / MIT / Apache-2.0 / Apache-2.0 / BSD-3-Clause / MIT) but did not run a full legal review. Invyte's LICENSE file is AGPL-3.0 while its README claims MIT templates. GitHub search API was rate-limited several times (30 req/min); some multi-word queries returned empty (GitHub quirk), so coverage of non-English queries (Turkish, Russian, Kazakh, Persian, Chinese) is thin - Chinese queries were dominated by unrelated spam repos and were discarded. Uzbek competitor pricing/features: e-taklifnomachi.uz and taklifiy.uz were fetched directly; mytaklif.uz pricing comes from its GitHub README; e-taklif.uz, e-taklifnomalar.uz and taklifnoma.online are search-snippet-level only (the e-taklif constructor page returned only a title). Uzbek data-law summary comes from news/legal-blog snippets, not lex.uz. Unverified: whether vue-vben-admin's current major version supports Element Plus; maintenance status of vue-wswg-editor beyond its commit dates; oybekjohn/taklifnoma (appeared in search, different account from the session user, not inspected). No emojis used."
