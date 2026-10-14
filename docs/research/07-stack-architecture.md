# Stack va arxitektura variantlari

> Xom tadqiqot natijasi (inglizcha), 2026-10-11. Manba: tadqiqot agenti "stack-architecture". Agent faktlarni o'zi gh/npm/WebFetch orqali qisman tekshirgan; alohida mustaqil tekshiruv (verify) bosqichi limit sababli bajarilmagan. Muhim qarorlardan oldin linklarni qayta tekshirish tavsiya etiladi.

## Asosiy xulosalar

- RECOMMENDATION: Option A, as 'Nuxt renders, .NET decides': .NET 10 Web API (auth, rules, data, files) + Nuxt 4 as TWO apps (public SSR app for /<slug> and marketing; SPA-mode studio for editor, user dashboard and super-admin) + PostgreSQL 18, in one monorepo. Runner-up is Option B (full-stack Nuxt + Better Auth + Drizzle). The renderer, editor and dashboards (the bulk of the work) are identical in A and B, so the A-vs-B choice is only about the backend and is cheap to reverse.
- Scoring (my judgment, 1-5 per criterion, weights: familiarity 18, dev speed 14, maintainability 14, editor ecosystem 10, SSR/OG 10, AI-codegen 10, performance 8, VPS simplicity 8, OSS appeal 8): A 82.6, B 79.0, D (Next.js) 75.0, E2 (Laravel+Inertia Vue) 72.4, C (.NET + Vue SPA + separate Razor/Blazor renderer) 72.2, E3 (Astro public pages) 70.0, E1 (SvelteKit) 64.6. A beats B only while owner familiarity is weighted above ~12/100 against dev speed; treat A vs B as a close call decided by familiarity and reuse of iBOS_Back code.
- Versions as of 2026-10-11 (npm registry / MS support page): .NET 10 is LTS (GA 2025-11-11, supported to 2028-11-14, latest runtime patch 10.0.12); .NET 8 AND .NET 9 both reach end of support 2026-11-10, one month away; .NET 11 is only RC1 (STS). Nuxt 4.6.1 is stable (published 2026-10-09); Nuxt 5 is not stable. Vue 3.5.43 is stable, 3.6 (Vapor) is only an RC (3.6.0-rc.11). Vite 8.3.4, Tailwind CSS 4.3.3, Nuxt UI 4.11.3, PostgreSQL 18 (18.6, supported to 2030-11-14; PG19 is beta). Node: 24 LTS now, 26 becomes LTS on 2026-10-28.
- The key architectural decision is 'one renderer': an invitation is a versioned JSON document (theme tokens + sections + blocks + props + music) rendered by the SAME Vue component kit in the public SSR app and in the editor canvas. Option C (separate Razor/Blazor/HTML renderer for public pages) gives the best raw performance but forces every block and template to be built twice and will drift; it was rejected for that reason, not for speed.
- No off-the-shelf editor fits a Vue stack. Puck (13.4k stars, MIT, @puckeditor/core 0.23.0, pre-1.0) and Craft.js (8.7k, last push 2025-02) are React-only; GrapesJS core (26.3k, BSD-3) emits free-form HTML/CSS and its Studio SDK is commercially licensed; Vue options (EpicDesigner 656 stars, V-Craft last released 2022) are small or stale. Build a constrained section/block editor on Vue + vue-draggable-plus/SortableJS + Tiptap (via Nuxt UI's Editor) + a Pinia undo stack. It is responsive by construction, which fits the 'UI/UX first, works on every device' requirement. Budget it as the largest single work item.
- SSR/OG is solved natively by Nuxt: routeRules give per-route SSR / ssr:false / prerender / swr / isr, and on self-hosted Node only swr is a real full-response cache (isr's CDN layer is Vercel/Netlify only). Use SSR + swr + Nginx microcache for /<slug>, ssr:false for studio/admin, useSeoMeta + nuxt-og-image 6.10.x for 1200x630 previews, and lazy hydration (hydrate-on-visible / hydrate-never) to keep mobile JS small. Link-preview crawlers read the initial HTML (I found no official Telegram statement; Telegram bug-tracker threads from Aug-Sep 2026 show some domains getting no preview at all), so test with curl using a TelegramBot user agent on the real domain early.
- Security topology: serve studio/admin on app.<domain> with a host-only __Host- HttpOnly cookie and serve public invitations on the apex <domain>/<slug>, which never receives session cookies. Then a stored-XSS bug in user-generated invitation content cannot steal a creator's or the super-admin's session. Rules: no raw HTML/script blocks for normal users, strict CSP on public pages, reserved-slug list (api, app, admin, login, assets, _nuxt, .well-known, etc.). Path-based slugs also mean one ordinary TLS cert (apex + app.), no wildcard cert or DNS-01.
- UI library: Nuxt UI 4 (MIT; free since the v4 merge of Pro into core; ~125 components incl. DashboardGroup/Sidebar/Panel, Table, Editor (Tiptap), ColorPicker, FileUpload, Stepper, Drawer, CommandPalette; locales include uz, ru, kk, tr; official MCP at https://ui.nuxt.com/mcp) plus the official MIT dashboard template (nuxt-ui-templates/dashboard, Unovis charts, TanStack table, Zod 4) as the admin/dashboard starting point. Element Plus 2.14.7 (has uz-uz locale) is the familiar fallback but is weaker for a premium creative-tool look. Do NOT use PrimeVue 5: 5.x ships under the PrimeUI License (free tier capped at <$1M revenue / <5 devs, license key, no redistribution as a dev tool), not MIT. Public invitation pages use no UI library, only hand-written kit CSS with design tokens.
- Licensing traps for a repo that will go public (and for a SaaS with a premium tier): AutoMapper 15+ and MediatR 13+ are commercial or RPL-1.5 with a free community tier (reported <$5M revenue); use Mapperly (Apache-2.0, 4.2k stars) and plain service classes. MinIO's repo was archived 2026-04 (use local disk + Nginx now, SeaweedFS (Apache-2.0) or Cloudflare R2/Backblaze later). GSAP's no-charge license bars use in tools that help build visual animations competing with Webflow, so use CSS + motion-v (MIT). SixLabors ImageSharp uses the Six Labors Split License (terms not verified); prefer NetVips (libvips) or sharp. The owner's iBOS CRM already uses AutoMapper 16.x, so check its terms there too.
- Backend shape for A: ASP.NET Core Identity with cookie auth + antiforgery header; roles (SuperAdmin, Admin, User) plus an entitlement/plan table (custom_slug, max_invitations, own_music_upload, premium_templates) so 'friends of the owner get vanity slugs' is just an entitlement the super-admin grants. .NET 10 adds OpenAPI 3.1 generation, built-in minimal-API validation, Server-Sent Events results and Identity passkeys. EF Core 10 + Npgsql 10.0.x, JSONB for documents, xmin concurrency tokens for autosave, an audit-log SaveChanges interceptor, built-in rate limiter for public RSVP/track endpoints, BackgroundService + Channel for event ingestion and rollups.
- Contract-first split makes AI-assisted work parallel: .NET emits OpenAPI 3.1, a generated TS client (hey-api/openapi-ts, orval or openapi-typescript) feeds Nuxt, and Zod 4 (which has native JSON Schema export) is the single source for the invitation-document schema, exported to JSON Schema and validated server-side in .NET (JsonSchema.Net / NJsonSchema) plus size, depth, block-type and URL allow-lists. Official MCP servers exist for Nuxt (https://nuxt.com/mcp) and Nuxt UI (https://ui.nuxt.com/mcp), which matters because LLMs tend to emit Nuxt 3 patterns while Nuxt 4 uses the app/ directory.
- Hosting on the single VPS is simple: Docker Compose for postgres + api + public-web (also gives `docker compose up` for future contributors), host Nginx (already used for iBOS CRM) reverse-proxying to localhost ports, studio shipped as a static `nuxt generate` bundle served by Nginx (no Node process for it), Nuxt public app on Node 24 LTS with the node-server preset. Add Nginx proxy_cache (30-60 s, lock + stale-if-error) so the burst when a link is dropped into Telegram groups does not hit Node/.NET. Media: local disk behind an IBlobStore interface, served by Nginx with immutable caching.
- Uzbek-specific content constraints: Uzbek Latin oʻ/gʻ uses U+02BB/U+02BC, which Google Fonts puts in the 'latin' subset (verified on Playfair Display and Great Vibes). Uzbek Cyrillic қ ғ ҳ (U+049B/0493/04B3) live in 'cyrillic-ext', and Playfair Display's Google CSS lists no cyrillic-ext block, so those letters would fall back to another font. The font picker must be filtered or flagged by Uzbek script coverage; self-host fonts via @nuxt/fonts. Use @nuxtjs/i18n 10.6 for uz-Latn/uz-Cyrl/ru/en, and Nuxt UI/Element Plus both ship uz locales.
- No mature open-source generator exists to fork. Closest finds: dannycahyo/weddingly-builder (Astro+React+Prisma+PostgreSQL+Cloudinary, section builder, music, RSVP, 23 stars), sakeenah-wedding/template (Bun+React+Hono+PostgreSQL, multi-tenant, Apache-2.0, 207 stars), thuanbui23082004/Online-Wedding-Invitation-Builder- (Next.js+NestJS+Prisma+Supabase, 1 star), and static templates like dewanakl/undangan (809 stars, vanilla JS, ?to=Name guest links). Borrow ideas (cover/envelope open gesture, ?to= personalised links, section-based builder, wishes wall), not code.
- Deadline strategy: build a walking skeleton first. Milestone 0 (about 2 weeks): kit with 6-8 blocks + 1-2 templates, hand-seeded JSON for the brother's wedding, public SSR page with OG tags, cover-tap-to-start-music, RSVP form, view counter, deployed on the VPS behind Nginx cache. The editor, admin dashboard and vanity slugs then land on top of a renderer that is already proven in production, and the wedding does not depend on the editor being finished.
- Legal/compliance flag: Uzbekistan's 2021 rule required citizens' personal data to be stored on in-country servers; per press reports (kun.uz, Times of Central Asia) 2026 amendments signed 2026-03-26 relax this for non-sensitive data under conditions (adequate-protection countries, contractual clauses or security safeguards). RSVP data (guest names, phones) on a Contabo VPS abroad needs confirmation with local counsel; keep storage behind interfaces so DB and files can move to an in-country VPS.

## Tavsiyalar

- ADOPT OPTION A and record it as ADR-001 ('Nuxt renders, .NET decides'). Runtime topology: Browser -> host Nginx (shared with iBOS CRM). Apex <domain>: Nuxt public SSR app (Node 24 LTS, node-server preset) serving marketing pages, /<slug>, OG images; it reads published snapshots from the API over localhost (anonymous, ETag). app.<domain>: static studio SPA (nuxt generate) plus /api/* proxied to ASP.NET Core 10 on 127.0.0.1. PostgreSQL 18 holds users, invitations, immutable invitation_versions (JSONB), templates, media_assets, music_tracks, rsvps/guests, events, audit_logs, plans/entitlements, reserved_slugs. Keep the Nuxt apps backend-agnostic via a generated API client so Option B stays a low-cost fallback.
- Monorepo layout (pnpm workspaces): apps/api (.NET 10 solution: Api, Application, Domain, Infrastructure, Tests), apps/public (Nuxt SSR), apps/studio (Nuxt ssr:false, Nuxt UI), packages/kit (Vue block components, themes/tokens, document Zod schema, renderer; no UI-library dependency; consumed as a local Nuxt layer by both apps), packages/api-client (generated from OpenAPI), deploy/ (docker-compose.yml, nginx conf, systemd units, .env.example), docs/ (ADRs, architecture), AGENTS.md. Plain Vite + Vue SPA is an acceptable alternative for studio (Nuxt UI works in plain Vue), but Nuxt keeps conventions, modules and layers shared with the public app.
- Define the document model first (week 1): {schemaVersion, meta{title,locale,ceremonyType}, theme{palette,fonts,radius,motionPreset}, music{source,trackId|mediaId,autoplayOnOpen}, cover{...}, sections[{id,type,props,visibility}]}. Author it in Zod 4, export JSON Schema in CI, validate in .NET (JsonSchema.Net) plus limits (max size ~256 KB, depth, block-type allow-list, URL/media-ID allow-list). Draft is autosaved with whole-document PUT + xmin/If-Match optimistic concurrency; Publish copies the draft into an immutable invitation_versions row and moves published_version_id (gives history, restore and safe rollback).
- Kit design rules: CSS variables for tokens, container queries (cqw/cqh) instead of viewport media queries so a 390 px preview inside the studio is faithful without iframes, dvh with fallbacks and safe-area insets, prefers-reduced-motion, srcset/AVIF-WebP images, no global resets that clash with studio CSS, no raw HTML/script blocks. Public-page budget: roughly <=150 KB gzipped JS, LCP <2.5 s on mid-range Android over 4G; lazy-hydrate galleries/maps/RSVP (hydrate-on-visible), hydrate-never for static sections. Test in Telegram, Instagram and Facebook in-app browsers and Samsung Internet.
- Cover/open-gesture pattern: show an 'Open invitation' cover first; the tap starts the <audio> element (mobile autoplay policies require a user gesture), with a persistent mute/play control, preload='none' until tap, short looped track, and Nginx range-request support. Provide a curated royalty-free music library (admin-managed, with license metadata per track) plus optional user upload (mp3/m4a, magic-byte check, <=10 MB, ffprobe duration check).
- Auth and roles: ASP.NET Core Identity cookie auth on app.<domain> only (name prefixed __Host-, Secure, HttpOnly, SameSite=Lax, Path=/, no Domain attribute) + antiforgery header on mutating calls; set ForwardedHeaders so Secure cookies and redirects work behind Nginx; the public SSR path needs no auth at all. Roles SuperAdmin > Admin > User; capabilities via a plan/entitlement table (custom_slug, max_invitations, max_media_mb, own_music_upload, premium_templates, remove_branding) so vanity slugs for friends/premium are a flag the super-admin toggles. Add passkeys (.NET 10) after MVP; decide Google/Telegram/phone-OTP sign-in with the owner.
- Slugs: random slug = base58-style custom alphabet (no 0/O/I/l), 8-10 chars via nanoid, UNIQUE index, collision retry; vanity slug = entitlement-gated, 3-40 chars, [a-z0-9-], normalised, profanity + reserved list (api, app, admin, login, signup, studio, assets, _nuxt, media, static, robots.txt, sitemap.xml, favicon.ico, .well-known, plus brand words) and a redirect/tombstone table so retired slugs cannot be re-registered by someone else. Nuxt static routes outrank pages/[slug].vue, but the DB-level reserved list is still mandatory.
- Publish and cache pipeline: Publish -> API snapshots JSON, bumps cache_version, pre-generates the 1200x630 JPEG OG image (nuxt-og-image 6.x or NetVips composition, couple names + date over the cover), then calls an internal purge endpoint on the public app. Public route uses routeRules swr plus a Nitro cached handler keyed by slug + version; Nginx adds proxy_cache (30-60 s, proxy_cache_lock, proxy_cache_use_stale) so link bursts in Telegram groups are absorbed. Version the og:image URL (?v=hash) to defeat Telegram/WhatsApp preview caches. Verify with curl -A TelegramBot and the platform debuggers; keep og:image small (commonly cited WhatsApp limit ~300 KB).
- Studio UX: build the editor phone-first because many creators will edit on phones: section list -> tap section -> bottom-sheet inspector (Nuxt UI Drawer/Slideover), device toggle (phone/tablet/desktop frame), autosave indicator, undo/redo, template switcher that preserves content, a guided first-run wizard (ceremony type -> names/date/venue -> template -> publish), and inline editing in the canvas. On desktop use resizable three-pane layout (Nuxt UI DashboardGroup/Panel). Provide Uzbek-first UI copy (uz-Latn default, uz-Cyrl, ru, en).
- Super-admin and creator dashboards: start from nuxt-ui-templates/dashboard. Super-admin: users (search, ban/unban, role, entitlements, impersonate with mandatory audit entry), all invitations (unpublish/kill switch, transfer, delete), audit log (actor, action, entity, before/after, IP, UA), templates and music library management, reserved slugs, site settings, abuse reports, system health. Creator dashboard per invitation: views (total/unique/by day/referrer/device), RSVP counts and guest list with export, link-open per personalised guest link, wishes moderation.
- Analytics and RSVP ingestion: public page sends navigator.sendBeacon to a rate-limited API endpoint; API pushes into a Channel and a BackgroundService batch-inserts into an events table with bot-UA filtering and a daily-rotating salted visitor hash (no cookies, no consent banner); nightly rollup into daily_stats; charts with Unovis as in the Nuxt UI dashboard template. RSVP POST gets ASP.NET Core rate limiting, honeypot field, optional Cloudflare Turnstile, and per-invitation caps.
- Media and files: IBlobStore with a LocalDisk implementation (/var/lib/<app>/media/{userId}/{sha256}.ext) served by Nginx at /media with immutable caching and no cookies; pre-generate 480/960/1600 px WebP/AVIF variants with NetVips on upload; enforce per-plan quotas, content-type sniffing, EXIF stripping, max pixel count, and storage accounting per user. Later swap in SeaweedFS or Cloudflare R2 without touching callers. Do not adopt MinIO.
- Dependency policy for open-source readiness: permissive licenses only (MIT/Apache/BSD); no AutoMapper >=15, MediatR >=13, PrimeVue 5, GSAP, MinIO; use Mapperly + plain services, motion-v/CSS, NetVips/sharp. Add license scanning to CI (license-report for npm, dotnet-project-licenses for NuGet), gitleaks pre-commit + GitHub secret scanning/push protection, .env.example only, and decide the repo license (MIT vs AGPL-3.0) before the first commit. Keep premium template art, fonts and music in a separate private asset store because their licenses may not be redistributable. Never commit the brother's real wedding data: git history is permanent and the repo will go public.
- AI-assisted workflow: write AGENTS.md (with CLAUDE.md and GEMINI.md pointing to it) stating Nuxt 4 app/ directory conventions, Nuxt UI usage, API contract rules and 'never edit generated client'. Install both MCP servers (claude mcp add --transport http nuxt https://nuxt.com/mcp; claude mcp add --transport http nuxt-ui https://ui.nuxt.com/mcp). Suggested lanes: Gemini CLI for leaf work (individual blocks, template CSS, i18n strings, Playwright specs); Claude Code for API, security, migrations, schema, publish pipeline and review. Gate both with CI: dotnet test, vitest, vue-tsc typecheck, ESLint, Playwright smoke, OpenAPI diff check.
- Ops baseline: Docker Compose (postgres:18, api, web) behind host Nginx; GitHub Actions builds images to GHCR (private now) and deploys by SSH `docker compose pull && up -d`; nightly pg_dump + media rsync to off-box storage (reuse the DatabaseBackupWorker idea from iBOS_Back); Serilog to file (+ optional Seq/Loki), /health endpoints, Uptime Kuma; cap Node with --max-old-space-size and set container memory limits so the new stack cannot starve iBOS CRM on the shared VPS. Keep a static HTML fallback snapshot of the wedding page on disk served by Nginx if the app is down on the day.
- Sequence the work: M0 (about 2 weeks) kit + seeded wedding page + RSVP + view counter + deploy; M1 auth, roles, invitations CRUD, draft/publish/versions, random slugs, media upload; M2 constructor v1 (sections, themes, fonts, music, preview, autosave, wizard); M3 creator analytics + RSVP management; M4 super-admin (users, entitlements, vanity slugs, audit log, moderation); M5 templates marketplace, premium/payments, i18n polish; then open-source hardening. Re-test A vs B at the M0/M1 boundary only if API plumbing is proving slower than expected.

## Xavflar

- Editor scope creep: a polished mobile-friendly constructor is the largest and riskiest work item; going from structured sections to Canva-style free-form positioning would roughly double or triple the cost and break guaranteed responsiveness.
- Two runtimes (Node + .NET) plus PostgreSQL on a VPS that already hosts iBOS CRM: unknown RAM/CPU headroom; Nuxt SSR and image processing can starve the CRM unless limits are set. VPS specs were not provided.
- Deadline pressure: the brother's wedding is soon. If the editor is on the critical path the date will slip; mitigated by the M0 walking-skeleton plan and a static fallback snapshot.
- Stored XSS / abuse on a shared origin: user content on the apex domain can be used for phishing or malware links, which can get the whole domain blocklisted (Safe Browsing, Telegram, WhatsApp). Needs email verification, link allow-listing or scanning, rate limits, report button, super-admin kill switch, and origin separation of studio vs public pages.
- Pre-1.0 and fast-moving dependencies (Puck 0.x, Better Auth 1.7 with rc cycles, Drizzle v1 RC, Prisma 8 RC, nuxt-og-image major bumps, Nuxt 5/Nitro 3 coming, Vue 3.6 Vapor RC) cause upgrade churn; pin versions, keep dependency count low, avoid experimental features (Vapor, SSR streaming).
- Licensing traps that surface at open-sourcing time: AutoMapper 15+/MediatR 13+ (RPL-1.5/commercial), PrimeVue 5 (PrimeUI License), GSAP (Webflow-competitor clause), ImageSharp split license, MinIO archived/AGPL, AGPL tools like Plausible/Webstudio; premium fonts, template art and music have their own licenses; user-uploaded copyrighted songs create takedown exposure.
- In-app browsers and low-end Android devices (Telegram, Instagram, WebViews) differ in autoplay, 100vh, fonts and CSS support; heavy animations or large hydration payloads will hurt exactly the audience that receives the invitations.
- Link-preview behaviour is not guaranteed: Telegram and WhatsApp cache aggressively, impose image-size heuristics, and Telegram bug-tracker threads show unexplained non-previews; discovered late it hurts the product's core sharing flow.
- LLM drift: models often emit Nuxt 3 / Options-API / older Tailwind patterns and may hallucinate Nuxt UI props; without MCP servers, AGENTS.md and CI typechecks, AI-generated code will accumulate inconsistencies, and the TS/C# document schema can silently diverge without the Zod -> JSON Schema contract test.
- Personal-data localization and privacy: guest names, phones and RSVP answers of Uzbek citizens hosted on a foreign VPS may be affected by Uzbekistan's data-localization regime (rules reportedly relaxed in 2026 but conditions apply); the situation is based on press reports, not the legal text.
- Single-VPS single point of failure (disk loss, Docker/Nginx misconfig) on the wedding day; backups and restore drills are not yet defined.
- Owner bandwidth: the iBOS CRM runs on .NET 8, which loses support on 2026-11-10; migrating it competes for the same time as this new project.
- Cookie/session design mistakes (SameSite, __Host- prefix, forwarded headers behind Nginx) are easy to get subtly wrong across apex and app. subdomains and would break login or weaken CSRF protection.
- Facts marked 'search results only' (GSAP terms, AutoMapper/MediatR pricing details, Uzbek law specifics, GrapesJS Studio SDK pricing, Nuxt 4.6 Vapor/server-agnostic details) come from secondary sources and must be confirmed against primary documents before decisions.

## Egasi uchun ochiq savollar

- Backend choice: stay with .NET 10 (my recommendation, familiarity plus reuse of iBOS_Back patterns) or prefer an all-TypeScript Nuxt full-stack (easier for future open-source contributors, single deployable)? The two score within a few points; how heavily do you weigh familiarity versus contributor-friendliness?
- VPS facts: Contabo plan (vCPU, RAM, disk), OS version, what else runs besides iBOS CRM, and whether Docker is already installed and acceptable on it.
- Domain: which name and TLD (.uz vs .com/.app)? Are you fine with invitations on the apex <domain>/<slug> and studio/admin on app.<domain> (my security recommendation), or do you insist on a single origin?
- Hosting location and data: are you willing to move the database and media to an in-country VPS if Uzbek data-localization rules require it for guest data? Is Cloudflare in front of the domain acceptable?
- Sign-in methods for v1: email+password only, or also Google, Telegram login, phone OTP via SMS (Eskiz/PlayMobile)? Is email verification mandatory?
- Monetization: free vs premium plans, which features are gated (vanity slug, own music upload, premium templates, branding removal, invitation count), and which payment providers (Payme, Click, Uzum) are needed in v1 versus later?
- Open-source plan: which license (MIT vs AGPL-3.0 vs source-available), and will premium templates, fonts and music stay proprietary outside the repo?
- Editor ambition: is a structured section/block editor (my recommendation, always responsive, faster to ship) enough, or do you expect Canva-style free positioning of any element anywhere? And should a custom HTML/CSS block exist for trusted users (super-admin only)?
- Brother's wedding: exact date and the must-have feature list (RSVP, personalised guest links, gallery, map, countdown, music, wishes wall, languages), so Milestone 0 can be scoped precisely.
- Languages: UI languages (uz-Latn default, uz-Cyrl, ru, en?) and which languages invitations must support; do you need Uzbek Cyrillic font coverage for all fonts?
- Music: curated royalty-free library source, whether users may upload their own tracks (accepting copyright takedown exposure), and maximum file size/duration.
- Analytics and privacy: first-party cookieless counting only (my recommendation) versus adding Umami/Plausible; do you want per-guest open tracking via personalised links?
- Should the studio be fully usable on phones (my assumption, since many creators will edit from a phone), or is desktop-first acceptable for the editor?

## Topilgan manbalar (55 ta, foydalilik bo'yicha saralangan)

| # | Nomi | Turi | Foydalilik | Region | Stack | Litsenziya | ⭐ | Oxirgi faollik | Narx |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [Option A: .NET 10 Web API + Nuxt 4 (public SSR app + SPA studio) + PostgreSQL 18  [RECOMMENDED]](https://nuxt.com) | other | 5 |  | .NET 10 / ASP.NET Core Identity / EF Core 10 + Npgsql / PostgreSQL 18 / Nuxt 4.6 / Vue 3.5 / Nuxt UI 4 / Tailwind 4 / Node 24 LTS |  |  |  |  |
| 2 | [.NET and .NET Core Support Policy (Microsoft)](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) | article | 5 |  |  |  |  | fetched 2026-10-11 |  |
| 3 | [Nuxt (nuxt/nuxt)](https://github.com/nuxt/nuxt) | repo | 5 |  | TypeScript / Vue / Nitro / Vite 8 | MIT | 60927 | 2026-10-11 |  |
| 4 | [Nuxt 4 rendering modes (official docs)](https://nuxt.com/docs/4.x/guide/concepts/rendering) | article | 5 |  |  |  |  |  |  |
| 5 | [Nuxt UI v4 (nuxt/ui)](https://github.com/nuxt/ui) | library | 5 |  | Vue 3 / Nuxt / Tailwind 4 / Reka UI | MIT | 6995 | 2026-10-11 |  |
| 6 | [nuxt-ui-templates/dashboard](https://github.com/nuxt-ui-templates/dashboard) | repo | 5 |  | Nuxt 4 / Nuxt UI / Unovis | MIT | 1093 | 2026-10-11 |  |
| 7 | [Option B: Nuxt 4 full-stack (Nitro server routes + Drizzle/Prisma + Better Auth) + PostgreSQL  [RUNNER-UP]](https://nuxt.com/docs/4.x/getting-started/deployment) | other | 4 |  | Nuxt 4.6 / Nitro / Drizzle ORM or Prisma / Better Auth 1.7 / PostgreSQL 18 |  |  |  |  |
| 8 | [Nuxt deployment (Node server) docs](https://nuxt.com/docs/4.x/getting-started/deployment) | article | 4 |  |  |  |  |  |  |
| 9 | [Nuxt components docs: lazy hydration and server components](https://nuxt.com/docs/4.x/directory-structure/app/components) | article | 4 |  |  |  |  |  |  |
| 10 | [Nuxt MCP server and AI guide (official)](https://nuxt.com/docs/4.x/guide/ai) | article | 4 |  |  |  |  |  |  |
| 11 | [Nuxt UI MCP server (official)](https://ui.nuxt.com/docs/getting-started/ai/mcp) | article | 4 |  |  |  |  |  |  |
| 12 | [nuxt-og-image (Nuxt SEO)](https://nuxtseo.com/docs/og-image/getting-started/introduction) | library | 4 |  | Nuxt module / Satori or Takumi | MIT |  |  |  |
| 13 | [Better Auth (better-auth/better-auth)](https://github.com/better-auth/better-auth) | library | 4 |  |  | MIT | 30262 | 2026-10-11 |  |
| 14 | [vue-draggable-plus](https://github.com/Alfred-Skyblue/vue-draggable-plus) | library | 4 |  |  | MIT | 4012 | 2026-03-13 |  |
| 15 | [Tiptap](https://github.com/ueberdosis/tiptap) | library | 4 |  |  | MIT | 38687 | 2026-10-11 |  |
| 16 | [Tailwind CSS v4](https://github.com/tailwindlabs/tailwindcss) | library | 4 |  |  | MIT | 97882 | 2026-10-09 |  |
| 17 | [PostgreSQL versioning policy](https://www.postgresql.org/support/versioning/) | article | 4 |  |  |  |  |  |  |
| 18 | [Mapperly (riok/mapperly)](https://github.com/riok/mapperly) | library | 4 |  |  | Apache-2.0 | 4186 | 2026-10-11 |  |
| 19 | [AutoMapper and MediatR commercial editions (Jimmy Bogard)](https://www.jimmybogard.com/automapper-and-mediatr-commercial-editions-launch-today/) | article | 4 |  |  |  |  |  | Reported $489-$799/yr smallest paid tier (sources disagree) |
| 20 | [hey-api/openapi-ts, orval, openapi-typescript](https://github.com/hey-api/openapi-ts) | library | 4 |  |  | MIT |  |  |  |
| 21 | [Zod 4 (JSON Schema export)](https://github.com/colinhacks/zod) | library | 4 |  |  | MIT |  |  |  |
| 22 | [dannycahyo/weddingly-builder (The Evermore)](https://github.com/dannycahyo/weddingly-builder) | repo | 4 | Indonesia | Astro / React / Tailwind 4 / Prisma / PostgreSQL / Cloudinary | MIT | 23 | 2025-12-28 |  |
| 23 | [sakeenah-wedding/template](https://github.com/sakeenah-wedding/template) | repo | 4 | Indonesia | Bun / React 19 / Vite / Hono / PostgreSQL / Tailwind 4 | Apache-2.0 | 207 | 2026-07-29 |  |
| 24 | [Uzbekistan personal data amendments (kun.uz)](https://kun.uz/en/news/2026/03/27/uzbekistan-amends-personal-data-law-to-facilitate-global-payment-systems) | article | 4 | Uzbekistan |  |  |  |  |  |
| 25 | [Google Fonts unicode-range subsets (Uzbek coverage check)](https://fonts.google.com) | other | 4 |  |  |  |  |  |  |
| 26 | [Option C: .NET API + Vue 3 SPA + separate server-rendered public pages (Razor / Blazor static SSR / minimal HTML)](https://learn.microsoft.com/en-us/aspnet/core/blazor/) | other | 3 |  | .NET 10 + Razor/Blazor + Vue 3 + Vite + Element Plus |  |  |  |  |
| 27 | [Option D: Next.js 16 / React 19 full-stack + Puck or custom editor + shadcn/ui](https://github.com/vercel/next.js) | other | 3 |  | Next.js 16.4 / React 19.3 / Puck 0.23 / shadcn/ui / Drizzle or Prisma / Better Auth |  |  |  |  |
| 28 | [What's new in ASP.NET Core 10 (InfoQ summary)](https://infoq.com/news/2025/12/asp-net-core-10-release) | article | 3 |  |  |  |  |  |  |
| 29 | [Authentication and authorization enhancements in .NET 10 (Auth0)](https://auth0.com/blog/authentication-authorization-enhancements-dotnet-10/) | article | 3 |  |  |  |  |  |  |
| 30 | [Drizzle ORM](https://github.com/drizzle-team/drizzle-orm) | library | 3 |  |  | Apache-2.0 | 35998 | 2026-10-09 |  |
| 31 | [Puck (puckeditor/puck)](https://github.com/puckeditor/puck) | library | 3 |  |  | MIT | 13458 | 2026-10-09 |  |
| 32 | [Element Plus](https://github.com/element-plus/element-plus) | library | 3 |  |  | MIT | 27797 | 2026-10-11 |  |
| 33 | [shadcn-vue / Reka UI](https://github.com/unovue/shadcn-vue) | library | 3 |  |  | MIT | 10680 | 2026-10-04 |  |
| 34 | [Vue 3 (vuejs/core) and Vapor mode status](https://github.com/vuejs/core) | library | 3 |  |  | MIT | 54626 | 2026-10-11 |  |
| 35 | [MinIO (archived) and self-hosted S3 alternatives](https://pinggy.io/blog/minio_archived_self_hosted_s3_alternatives/) | article | 3 |  |  | AGPL-3.0 (MinIO) / Apache-2.0 (SeaweedFS, RustFS) |  |  |  |
| 36 | [NetVips / libvips for .NET](https://www.nuget.org/packages/NetVips) | library | 3 |  |  | MIT (NetVips); Six Labors Split License (ImageSharp) |  |  |  |
| 37 | [GSAP Standard 'no charge' license](https://gsap.com/community/standard-license/) | article | 3 |  |  | Proprietary 'no charge' license |  |  |  |
| 38 | [Node.js release schedule](https://github.com/nodejs/Release/blob/main/schedule.json) | article | 3 |  |  |  |  |  |  |
| 39 | [dewanakl/undangan](https://github.com/dewanakl/undangan) | repo | 3 | Indonesia | Vanilla JS / Bootstrap 5 | MIT | 809 | 2025-10-05 |  |
| 40 | [Times of Central Asia: Uzbekistan eases data localization rules](https://timesca.com/uzbekistan-eases-data-localization-rules-to-support-global-payment-platforms/) | article | 3 | Uzbekistan |  |  |  |  |  |
| 41 | [@nuxtjs/i18n, @nuxt/image, @nuxt/fonts, @nuxtjs/seo](https://nuxt.com/modules) | library | 3 |  |  | MIT |  |  |  |
| 42 | [Testing and tooling: Vitest 5, Playwright 1.64, Aspire 13.6](https://playwright.dev) | library | 3 |  |  | Apache-2.0 (Playwright), MIT (Vitest, Aspire) |  |  |  |
| 43 | [Option E: SvelteKit / Laravel+Inertia / Astro alternatives](https://github.com/sveltejs/kit) | other | 2 |  | SvelteKit 3 / Laravel 13 + Inertia / Astro 7 |  |  |  |  |
| 44 | [nuxt-auth-utils](https://github.com/atinux/nuxt-auth-utils) | library | 2 |  |  | MIT | 1602 | 2026-10-11 |  |
| 45 | [Prisma ORM](https://github.com/prisma/prisma) | library | 2 |  |  | Apache-2.0 | 47693 | 2026-10-10 |  |
| 46 | [GrapesJS and Studio SDK](https://github.com/GrapesJS/grapesjs) | library | 2 |  |  | BSD-3-Clause (core); commercial (Studio SDK) | 26297 | 2026-10-06 | Studio SDK free Starter plan reported; embedded/white-label reported as Enterprise (unverified) |
| 47 | [EpicDesigner (kchengz/epic-designer)](https://github.com/kchengz/epic-designer) | repo | 2 |  |  | MIT | 656 | 2026-08-05 |  |
| 48 | [PrimeVue 5 (PrimeUI License)](https://unpkg.com/primevue@5.0.2/LICENSE.md) | library | 2 |  |  | PrimeUI License (5.x); MIT (<=4.5.5) | 14444 | 2026-09-24 | Free community tier with eligibility caps; commercial per-developer perpetual license (price not verified) |
| 49 | [Umami (umami-software/umami)](https://github.com/umami-software/umami) | repo | 2 |  |  | MIT | 39306 | 2026-10-10 |  |
| 50 | [thuanbui23082004/Online-Wedding-Invitation-Builder-](https://github.com/thuanbui23082004/Online-Wedding-Invitation-Builder-) | repo | 2 | Vietnam | Next.js / NestJS / Prisma / PostgreSQL / Supabase |  | 1 | 2026-09-15 |  |
| 51 | [ZEDLABS wedding-invitation](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/wedding-invitation) | repo | 2 | Indonesia | Astro / React / Tailwind / SQLite | MIT | 24 | 2026-06-25 |  |
| 52 | [Telegram bug tracker: link preview failures](https://bugs.telegram.org/c/61650/18) | social | 2 |  |  |  |  |  |  |
| 53 | [Duende: The Cookie Apocalypse Already Happened](https://duendesoftware.com/blog/20260414-the-cookie-apocalypse-already-happened) | article | 2 |  |  |  |  |  |  |
| 54 | [Craft.js (prevwong/craft.js)](https://github.com/prevwong/craft.js) | library | 1 |  |  | MIT | 8757 | 2025-02-14 |  |
| 55 | [petershaan12/Weddingly-Free](https://github.com/petershaan12/Weddingly-Free) | repo | 1 |  | Next.js / MongoDB | MIT | 28 | 2026-03-18 |  |

## Manbalar tafsiloti

### 1. Option A: .NET 10 Web API + Nuxt 4 (public SSR app + SPA studio) + PostgreSQL 18  [RECOMMENDED]

- URL: https://nuxt.com
- Scores (1-5): familiarity 5, dev speed 3.5, editor ecosystem 3, SSR/OG 5, performance 4, VPS simplicity 3, OSS appeal 3.5, AI-codegen 4, maintainability 5 = 82.6/100. Strengths: owner knows .NET/Vue/PG, can reuse iBOS_Back patterns (roles, soft-delete, file upload, backup worker, Telegram integration); strong backend batteries (Identity, EF migrations, rate limiter, OpenAPI 3.1, background services); .NET 10 LTS to 2028-11. Weaknesses: two runtimes (Node + .NET) on one VPS, OpenAPI codegen layer, doc-schema must be shared between TS and C# (solve with Zod -> JSON Schema), smaller contributor pool for OSS.
- **Tekshiruv:** Versions verified from npm registry and MS support policy; scores are my judgment, not measured.

### 2. .NET and .NET Core Support Policy (Microsoft)

- URL: https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- Authoritative lifecycle: .NET 10 LTS (2025-11-11 to 2028-11-14, latest 10.0.12); .NET 8 LTS and .NET 9 STS both end 2026-11-10; .NET 11 only RC1 (2026-09-08). Implication: start the new project on .NET 10, and note the owner's iBOS CRM on .NET 8 needs migration within weeks.
- **Tekshiruv:** Fetched directly.

### 3. Nuxt (nuxt/nuxt)

- URL: https://github.com/nuxt/nuxt
- The Vue full-stack framework. Latest stable 4.6.1 (2026-10-09); 4.5 (2026-07) brought Vite 8 and experimental SSR streaming; Nuxt CLI v4 requires Node 22.21+/24.11+/26+. Nuxt 5 (Nitro 3, h3 v2) is still being stabilised; opt-in preview via future.compatibilityVersion 5. 60.9k stars, MIT, very active.
- **Tekshiruv:** Stars, license and version verified via gh and npm registry; 4.5/4.6 feature details from secondary articles.

### 4. Nuxt 4 rendering modes (official docs)

- URL: https://nuxt.com/docs/4.x/guide/concepts/rendering
- Defines universal SSR, client-only (ssr:false), hybrid rendering via routeRules (prerender, swr, isr). Key caveat for this project: on a self-hosted Node server swr is the full-response cache; isr's CDN caching is documented only for Netlify/Vercel; hybrid rendering is unavailable with nuxt generate. Studio can be ssr:false / generated static, public pages SSR + swr.
- **Tekshiruv:** Fetched directly.

### 5. Nuxt UI v4 (nuxt/ui)

- URL: https://github.com/nuxt/ui
- Vue/Nuxt component library on Reka UI + Tailwind CSS v4; v4 merged the former paid Pro components into one free MIT package (4.11.3, 2026-10-01). Includes Dashboard* layout components, Table, Editor (Tiptap), ColorPicker, FileUpload, Stepper, Timeline, Carousel, Marquee, Drawer, Slideover, CommandPalette, PricingPlans; 12 free templates and a Figma kit; works in plain Vue + Vite too. Locales include uz, ru, kk, tr.
- **Tekshiruv:** Version, license, component list and locale files verified from the npm package; blog read at nuxt.com/blog/nuxt-ui-v4.

### 6. nuxt-ui-templates/dashboard

- URL: https://github.com/nuxt-ui-templates/dashboard
- Official MIT dashboard starter: Nuxt 4.6, Nuxt UI 4.11, TanStack table, Unovis charts, date-fns, Zod 4, TypeScript 6. Good base for the super-admin and per-invitation analytics views. Sibling template nuxt-ui-templates/saas (566 stars) covers landing, pricing and auth pages.
- **Tekshiruv:** package.json read via gh api.

### 7. Option B: Nuxt 4 full-stack (Nitro server routes + Drizzle/Prisma + Better Auth) + PostgreSQL  [RUNNER-UP]

- URL: https://nuxt.com/docs/4.x/getting-started/deployment
- Scores: familiarity 3, dev speed 4.5, editor 3, SSR/OG 5, performance 4, VPS simplicity 4, OSS appeal 5, AI-codegen 4.5, maintainability 3.5 = 79.0/100. One language and one deployable; the Zod schema is shared by editor, renderer and server with no drift; Better Auth's admin plugin gives list/ban/set-role/impersonate/session-revoke out of the box, which covers a lot of the super-admin. Costs: Node backend is new to the owner; ORM/auth ecosystems are mid-churn (Drizzle latest 0.45.4 with 1.0.0-rc.5 on the rc tag, Prisma latest tag is 8.0.0-rc.22 with 7.10.0 as 'prev', Better Auth 1.7.7 with 1.7 beta/rc cycles in 2026); fewer built-in server batteries (background jobs, rate limiting, migrations discipline).
- **Tekshiruv:** Tags and dates verified via npm registry; scores are my judgment.

### 8. Nuxt deployment (Node server) docs

- URL: https://nuxt.com/docs/4.x/getting-started/deployment
- node-server preset outputs .output/server/index.mjs; set NODE_ENV=production; PORT/HOST env vars; PM2 cluster example; node_cluster preset; reverse-proxy (nginx) recommended over NITRO_SSL_*. Matches the owner's systemd + Nginx habits.
- **Tekshiruv:** Fetched directly.

### 9. Nuxt components docs: lazy hydration and server components

- URL: https://nuxt.com/docs/4.x/directory-structure/app/components
- Lazy hydration strategies (hydrate-on-visible, -on-idle, -on-interaction, -on-media-query, -after, -when, -never) and .server components/islands. Directly useful to keep the public invitation page's JS small on low-end Android phones.
- **Tekshiruv:** Fetched directly.

### 10. Nuxt MCP server and AI guide (official)

- URL: https://nuxt.com/docs/4.x/guide/ai
- Official Nuxt MCP at https://nuxt.com/mcp (docs, blog, deploy guides); Claude Code setup: claude mcp add --transport http nuxt https://nuxt.com/mcp. Also lists Gemini CLI, Cursor, VS Code etc. Reduces the risk of Nuxt-3-style hallucinated code.
- **Tekshiruv:** Fetched directly.

### 11. Nuxt UI MCP server (official)

- URL: https://ui.nuxt.com/docs/getting-started/ai/mcp
- https://ui.nuxt.com/mcp exposes search-components, get-component(-metadata), search/get documentation, list/get templates and examples, migration guide; Claude Code: claude mcp add --transport http nuxt-ui https://ui.nuxt.com/mcp.
- **Tekshiruv:** Fetched directly.

### 12. nuxt-og-image (Nuxt SEO)

- URL: https://nuxtseo.com/docs/og-image/getting-started/introduction
- Generates OG images from Vue components (Satori; v6 recommends Takumi) on Node or edge. npm latest is 6.10.3 (2026-10-03); v6 stable replaced defineOgImageComponent with defineOgImage. Satori has CSS limitations and needs explicit font files (check Uzbek glyph coverage). Alternative: pre-generate the 1200x630 JPEG at publish time and serve it statically.
- **Tekshiruv:** Version via npm registry; docs via search snippets.

### 13. Better Auth (better-auth/better-auth)

- URL: https://github.com/better-auth/better-auth
- TypeScript auth framework (30.2k stars, MIT, v1.7.7 on 2026-09-30). Nuxt integration via a Nitro catch-all and useSession(useFetch) for SSR. Admin plugin supplies list users, ban (revokes sessions), set role, impersonate (default 1 h), session revoke and custom access control, which would cover much of the super-admin user management in Option B.
- **Tekshiruv:** Docs pages for admin plugin and Nuxt integration fetched; stats via gh/npm.

### 14. vue-draggable-plus

- URL: https://github.com/Alfred-Skyblue/vue-draggable-plus
- Vue 3/2 drag-and-drop wrapper over SortableJS (4k stars, MIT, v0.6.1, last push 2026-03-13). Suitable for section/block reordering in the editor. SortableJS itself has 31.2k stars. @dnd-kit/vue (0.5.0) is a newer alternative with keyboard support.
- **Tekshiruv:** Stats via gh/npm.

### 15. Tiptap

- URL: https://github.com/ueberdosis/tiptap
- Headless rich-text editor (38.7k stars, MIT, v3.31.4); Nuxt UI's Editor, EditorToolbar, EditorDragHandle components are built on it. Use with a restricted schema (bold/italic/links/line breaks) for invitation text blocks so output is structured JSON, not raw HTML.
- **Tekshiruv:** Stats via gh/npm; Nuxt UI peer dependencies read from package.

### 16. Tailwind CSS v4

- URL: https://github.com/tailwindlabs/tailwindcss
- 4.3.3 (97.9k stars, MIT). Required by Nuxt UI 4. Use it in the studio only; keep public invitation pages on kit-scoped CSS with CSS variables so Tailwind preflight/global styles never leak into user-designed pages.
- **Tekshiruv:** Stats via gh/npm.

### 17. PostgreSQL versioning policy

- URL: https://www.postgresql.org/support/versioning/
- PostgreSQL 18 (18.6) is the newest GA major, supported until 2030-11-14; 17 until 2029-11-08; 14 reaches EOL 2026-11-12. PG19 is in beta (Beta 4 on 2026-09-24). Use 18 with JSONB for invitation documents.
- **Tekshiruv:** Fetched directly.

### 18. Mapperly (riok/mapperly)

- URL: https://github.com/riok/mapperly
- Source-generated object mapper for .NET, Apache-2.0, 4.2k stars, 4.3.1. The OSS-safe replacement for AutoMapper in a repo that will become public.
- **Tekshiruv:** Stats via gh/NuGet.

### 19. AutoMapper and MediatR commercial editions (Jimmy Bogard)

- URL: https://www.jimmybogard.com/automapper-and-mediatr-commercial-editions-launch-today/
- Announcement of the licensing change. Per secondary sources: free community license under $5M revenue/$10M capital, paid tiers per developer; AutoMapper 14.x stays MIT but has an unpatched DoS advisory; MediatR 12.5.0 is the last Apache-2.0 release, 13+ is RPL-1.5 or commercial. For an open-sourcing plan, avoid both and use Mapperly + plain handlers.
- **Tekshiruv:** Details from secondary articles in search results; confirm on the vendor site.

### 20. hey-api/openapi-ts, orval, openapi-typescript

- URL: https://github.com/hey-api/openapi-ts
- OpenAPI-to-TypeScript client generators (openapi-ts 0.99.0, orval 8.41.0, openapi-typescript 7.13.0, all MIT). Pair with .NET 10's OpenAPI 3.1 output so Nuxt gets a typed client and the API contract is the interface between Claude Code and Gemini CLI work lanes.
- **Tekshiruv:** Versions via npm registry.

### 21. Zod 4 (JSON Schema export)

- URL: https://github.com/colinhacks/zod
- Zod 4.6.6 includes a core JSON Schema converter. Define the invitation-document schema once in the shared kit, export JSON Schema in CI, validate it in .NET (JsonSchema.Net 9.4 or NJsonSchema 11.6) so TS and C# cannot drift.
- **Tekshiruv:** Presence of the to-json-schema module confirmed in the 4.6.6 package; .NET library versions via NuGet.

### 22. dannycahyo/weddingly-builder (The Evermore)

- URL: https://github.com/dannycahyo/weddingly-builder
- Wedding website builder: section-based visual builder, global palette/fonts, image+audio upload (Cloudinary), RSVP management and export, optional password protection, unique URLs, envelope-open animation, background music on first interaction. Astro 5.14 + React 19 + Tailwind 4 + Prisma 6 + PostgreSQL. Closest feature match found, but tiny and single-purpose.
- **Olish mumkin bo'lgan g'oyalar:** Envelope/cover gesture to unlock audio; Password-protected invitations; RSVP export; Global palette + font tokens
- **Tekshiruv:** README read.

### 23. sakeenah-wedding/template

- URL: https://github.com/sakeenah-wedding/template
- Multi-tenant Islamic wedding invitation platform: one deployment hosts many weddings with isolated data, personalised guest links, attendance tracking, real-time wishes, digital envelope, Motion animations, countdown, maps. Bun + React 19 + Vite + Hono + PostgreSQL + Tailwind 4, deployable to Cloudflare Workers or Docker. Apache-2.0.
- **Olish mumkin bo'lgan g'oyalar:** Personalised guest links generator; Wishes wall with moderation; Multi-tenant data isolation model
- **Tekshiruv:** README read.

### 24. Uzbekistan personal data amendments (kun.uz)

- URL: https://kun.uz/en/news/2026/03/27/uzbekistan-amends-personal-data-law-to-facilitate-global-payment-systems
- News report on the 2026 amendments to the personal data law: sensitive categories (biometric, genetic, telecom subscriber data) must stay on in-country servers; other data may be stored abroad if conditions are met (adequate-protection country list, standard contractual clauses, security safeguards). Signed 2026-03-26 per press. See also Times of Central Asia and Legal 500 coverage.
- **Tekshiruv:** Search results only; exact effective date and all three conditions not confirmed. Consult local counsel / lex.uz.

### 25. Google Fonts unicode-range subsets (Uzbek coverage check)

- URL: https://fonts.google.com
- I fetched the Google Fonts CSS2 output for Playfair Display and Great Vibes: 'latin' includes U+02BB-02BC (Uzbek oʻ gʻ), 'cyrillic-ext' covers U+0460-052F (қ ғ ҳ). Playfair Display's CSS showed cyrillic but no cyrillic-ext block, so Uzbek Cyrillic extended letters would fall back. Build a font catalogue that records per-font Uzbek Latin and Cyrillic coverage and self-host with @nuxt/fonts (1.0.1).
- **Tekshiruv:** Fetched fonts.googleapis.com CSS with a browser user agent; only two families tested.

### 26. Option C: .NET API + Vue 3 SPA + separate server-rendered public pages (Razor / Blazor static SSR / minimal HTML)

- URL: https://learn.microsoft.com/en-us/aspnet/core/blazor/
- Scores: familiarity 5, dev speed 2.5, editor 3, SSR/OG 4, performance 5, VPS simplicity 4.5, OSS appeal 2.5, AI-codegen 3.5, maintainability 2.5 = 72.2/100. Simplest hosting (one .NET process + static SPA) and best raw HTML performance, but two renderers means every block/template is implemented twice and editor preview will diverge from production. Acceptable only as an emergency MVP shortcut for the wedding (server-injected OG tags + SPA), not as the long-term design. Blazor option: MudBlazor 9.11 (10.6k stars, MIT), but AI-codegen quality and 'premium look' ecosystem are weaker than Vue/React.
- **Tekshiruv:** Scores are my judgment.

### 27. Option D: Next.js 16 / React 19 full-stack + Puck or custom editor + shadcn/ui

- URL: https://github.com/vercel/next.js
- Scores: familiarity 1.5, dev speed 3.5, editor 5, SSR/OG 5, performance 4, VPS simplicity 3.5, OSS appeal 5, AI-codegen 5, maintainability 3.5 = 75.0/100. Biggest editor/UI ecosystem (Puck 13.4k stars MIT, shadcn/ui 125k stars, Next 143k stars) and best AI-codegen coverage, but owner has no React experience, Next self-hosting needs care (cache/ISR config, standalone output), and Puck is still 0.x. Puck would save perhaps 1-2 weeks on drag/drop + field UI, yet the product-specific editing UX (mobile preview, fonts, music, themes) is custom either way.
- **Tekshiruv:** Stars and versions verified via gh and npm; scores are my judgment.

### 28. What's new in ASP.NET Core 10 (InfoQ summary)

- URL: https://infoq.com/news/2025/12/asp-net-core-10-release
- Summarises .NET 10 web features relevant here: OpenAPI 3.1 document generation (OpenAPI.NET 2.0), built-in minimal API validation, Server-Sent Events results, Identity passkeys (WebAuthn), cookie-auth API behaviour changes, new auth metrics. Secondary source; the official Microsoft Learn release notes should be checked before coding.
- **Tekshiruv:** From search results only; Microsoft Learn page could not be fetched (session limit).

### 29. Authentication and authorization enhancements in .NET 10 (Auth0)

- URL: https://auth0.com/blog/authentication-authorization-enhancements-dotnet-10/
- Explains passkey support in ASP.NET Core Identity (IdentityPasskeyOptions, schema migration needed for existing Identity DBs) and cookie-auth API changes. Useful for choosing Identity cookie auth over hand-rolled JWT in the new project.
- **Tekshiruv:** From search results only.

### 30. Drizzle ORM

- URL: https://github.com/drizzle-team/drizzle-orm
- TypeScript SQL-first ORM (36k stars, Apache-2.0). npm 'latest' is 0.45.4 (2026-10-08) while v1.0 is at 1.0.0-rc.5 (2026-09-09), so a major migration is likely during the project's first year if Option B is chosen.
- **Tekshiruv:** Dist-tags read from npm registry.

### 31. Puck (puckeditor/puck)

- URL: https://github.com/puckeditor/puck
- MIT visual editor for React with drag/drop, custom component config and render component; Next.js and React Router recipes; @puckeditor/core 0.23.0 (2026-08-07), still pre-1.0. React-only, so it only helps Option D, but its data model (components + fields config -> JSON) is a good design reference for a Vue block registry.
- **Tekshiruv:** README fetched; stats via gh/npm.

### 32. Element Plus

- URL: https://github.com/element-plus/element-plus
- Owner's current Vue 3 UI library (27.8k stars, MIT, 2.14.7). Has uz-uz, ru, kk, tr locales and a Nuxt module. Fine for admin tables/forms, but a more generic enterprise look and less suited to a premium creative-editor shell than Nuxt UI + Tailwind 4; mixing both libraries is not advised.
- **Tekshiruv:** Locale files confirmed via jsDelivr file listing.

### 33. shadcn-vue / Reka UI

- URL: https://github.com/unovue/shadcn-vue
- Copy-paste Vue components on Reka UI + Tailwind (10.7k stars, MIT, 2.8.2). Maximum design control and the same primitives Nuxt UI uses, but you assemble dashboard layouts, tables, editor chrome yourself. Reasonable if Nuxt UI proves too opinionated.
- **Tekshiruv:** Stats via gh/npm.

### 34. Vue 3 (vuejs/core) and Vapor mode status

- URL: https://github.com/vuejs/core
- npm latest is 3.5.43 (2026-09-17); 3.6.0-rc.11 (2026-10-10) is on the rc tag and Vapor mode is feature-complete but not stable. The standalone vuejs/vue-vapor repo is archived. Stay on 3.5.x for production; do not design around Vapor.
- **Tekshiruv:** Dist-tags via npm registry; Vapor status from search results.

### 35. MinIO (archived) and self-hosted S3 alternatives

- URL: https://pinggy.io/blog/minio_archived_self_hosted_s3_alternatives/
- minio/minio (61k stars, AGPL-3.0) is archived on GitHub (last push 2026-04-24). Alternatives: SeaweedFS (35.4k stars, Apache-2.0, one-node minimum), RustFS (34.7k, Apache-2.0, newest), Garage (AGPL-3.0, 3-node recommended). For one VPS, local disk + Nginx behind an IBlobStore interface is simplest; plan S3 compatibility via SeaweedFS or Cloudflare R2/Backblaze B2 later.
- **Tekshiruv:** Archived status and licenses via gh; comparison from search results.

### 36. NetVips / libvips for .NET

- URL: https://www.nuget.org/packages/NetVips
- libvips binding (NetVips 3.2.0). Fast, low-memory resizing and WebP/AVIF encoding for pre-generated image variants and OG composition on upload. SixLabors ImageSharp (4.1.3) is the pure-managed option but is under the Six Labors Split License with a commercial tier. On the Node side, sharp 0.35.5 (Apache-2.0) powers Nuxt Image/IPX.
- **Tekshiruv:** Versions via NuGet/npm; ImageSharp license terms not read in full.

### 37. GSAP Standard 'no charge' license

- URL: https://gsap.com/community/standard-license/
- GSAP is free for commercial use but prohibits implementing it in tools that let users build visual animations without code where that would assist a Webflow competitor (needs Webflow's written consent). An invitation builder with animation presets is borderline; avoid GSAP and use CSS animations, motion-v (MIT, 2.6.0) or anime.js (MIT, 4.5.0).
- **Tekshiruv:** From third-party mirrors via search; the official page would not load. Not legal advice.

### 38. Node.js release schedule

- URL: https://github.com/nodejs/Release/blob/main/schedule.json
- Node 24 'Krypton' is LTS (maintenance from 2026-10-20, end 2028-04-30); Node 26 enters LTS 2026-10-28 (end 2029-04-30); Node 22 ends 2027-04-30. Nuxt CLI v4 needs 22.21+/24.11+/26+. Pick 24 LTS today or 26 after 2026-10-28.
- **Tekshiruv:** Schedule JSON fetched directly.

### 39. dewanakl/undangan

- URL: https://github.com/dewanakl/undangan
- Most-starred open wedding invitation template (809 stars, MIT): vanilla JS + Bootstrap 5 + AOS + confetti, ?to=Name personalised guest link, comments backend and dashboard. Shows the baseline UX Indonesian users expect; not a generator.
- **Tekshiruv:** README read.

### 40. Times of Central Asia: Uzbekistan eases data localization rules

- URL: https://timesca.com/uzbekistan-eases-data-localization-rules-to-support-global-payment-platforms/
- Second press source on the same easing of localization rules; context is payment platforms (Apple Pay/Google Pay) but the change applies to personal-data storage generally.
- **Tekshiruv:** Search results only.

### 41. @nuxtjs/i18n, @nuxt/image, @nuxt/fonts, @nuxtjs/seo

- URL: https://nuxt.com/modules
- First-party-ecosystem modules to adopt: @nuxtjs/i18n 10.6.0 (uz-Latn/uz-Cyrl/ru/en), @nuxt/image 2.1.0 (IPX/sharp), @nuxt/fonts 1.0.1, @nuxtjs/seo 5.3.16, @nuxt/icon 2.5.1, @nuxt/scripts 1.3.12, @nuxt/test-utils 4.3.3. All MIT.
- **Tekshiruv:** Versions via npm registry.

### 42. Testing and tooling: Vitest 5, Playwright 1.64, Aspire 13.6

- URL: https://playwright.dev
- Vitest 5.0.3 for the kit, Playwright 1.64.0 for editor flows plus multi-viewport screenshot and axe checks of public pages, xUnit + Testcontainers for the API. .NET Aspire 13.6.1 (dotnet/aspire, MIT, 6.4k stars) can orchestrate Postgres + API + Nuxt in dev, but Docker Compose is simpler and more OSS-friendly.
- **Tekshiruv:** Versions via npm/NuGet.

### 43. Option E: SvelteKit / Laravel+Inertia / Astro alternatives

- URL: https://github.com/sveltejs/kit
- E1 SvelteKit 3.0.1 (20.8k stars): 64.6/100, best bundle sizes but smallest editor ecosystem and no owner experience. E2 Laravel 13.35 (35k stars) + Inertia + Vue: 72.4/100, very fast SaaS scaffolding (auth, billing, admin panels) but PHP is unknown to the owner and public pages would need a Node SSR sidecar or a second Blade renderer. E3 Astro 7.3.8 for public pages + Vue islands + .NET API: 70.0/100, excellent static/partial-hydration output (two similar OSS wedding builders use Astro), but adds a third rendering technology next to the Vue editor. None beats Nuxt for a Vue-experienced owner.
- **Tekshiruv:** Versions via npm/packagist; stars via gh; scores are my judgment.

### 44. nuxt-auth-utils

- URL: https://github.com/atinux/nuxt-auth-utils
- Sealed-cookie session helpers for Nuxt with OAuth providers (0.5.31). Lightweight, but it is not a user-management system, so it is a weaker fit than Better Auth for admin features.
- **Tekshiruv:** Stats via gh/npm.

### 45. Prisma ORM

- URL: https://github.com/prisma/prisma
- TypeScript ORM (47.7k stars, Apache-2.0). npm 'latest' tag currently points at 8.0.0-rc.22 with 7.10.0 as the stable 'prev'; two of the wedding-builder repos found use Prisma. Fine for Option B/D, but pin carefully.
- **Tekshiruv:** Dist-tags read from npm registry.

### 46. GrapesJS and Studio SDK

- URL: https://github.com/GrapesJS/grapesjs
- Framework-agnostic web builder (26.3k stars; core 0.23.6 BSD-3-Clause). Output is free-form HTML/CSS, which is hard to keep responsive and hard to validate for UGC safety. The embeddable Studio SDK (@grapesjs/studio-sdk 1.2.1) is under a separate commercial license; per a May 2026 third-party snapshot white-label/embedding is an Enterprise feature (unverified). Not recommended.
- **Tekshiruv:** Core license from npm; SDK pricing from search snippets only.

### 47. EpicDesigner (kchengz/epic-designer)

- URL: https://github.com/kchengz/epic-designer
- Vue 3 low-code designer: EDesigner produces a JSON config, EBuilder renders it; supports Element Plus, Ant Design Vue, Naive UI. MIT, 656 stars, active 2026-08. Aimed at forms/admin pages, not designer-grade invitations; useful as a reference for JSON-driven designer architecture.
- **Tekshiruv:** Stats via gh; description from search snippets.

### 48. PrimeVue 5 (PrimeUI License)

- URL: https://unpkg.com/primevue@5.0.2/LICENSE.md
- PrimeVue 5.x (npm latest 5.0.2) is licensed under the PrimeUI License: free Community License only for orgs under $1M revenue, under 5 developers, under 10 employees, under $3M outside funding (non-commercial OSS also qualifies), annual renewal, license key, no redistribution as a dev tool. 4.5.5 was the last MIT release (2026-04-08). A third-party MIT fork 'OpenVue' is promoted but unvetted. Avoid for a SaaS that will be open-sourced.
- **Tekshiruv:** License text fetched from the 5.0.2 package; npm license fields checked.

### 49. Umami (umami-software/umami)

- URL: https://github.com/umami-software/umami
- Self-hosted privacy-friendly analytics (39.3k stars, MIT). Useful as a design reference (cookieless, daily-salted visitor hash, bot filtering) for first-party per-invitation analytics; recommended approach is own events table + daily rollups inside the API. Plausible is AGPL-3.0.
- **Tekshiruv:** Stats via gh.

### 50. thuanbui23082004/Online-Wedding-Invitation-Builder-

- URL: https://github.com/thuanbui23082004/Online-Wedding-Invitation-Builder-
- Drag-and-drop invitation builder with templates, real-time preview, custom fonts/colors, RSVP, wishes, gallery, QR gift info and AI-written content. Next.js + NestJS REST + Prisma + PostgreSQL + Supabase Storage. Very early (1 star, active 2026-09) but shows the typical decoupled-API architecture.
- **Tekshiruv:** README read.

### 51. ZEDLABS wedding-invitation

- URL: https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/wedding-invitation
- Single-wedding site with admin panel (edit content without redeploy), guest management, RSVP, notifications, light/dark theme, music player, countdown. Astro + React + Tailwind + SQLite, MIT. Shows the 'config in DB, no redeploy' pattern.
- **Tekshiruv:** README read.

### 52. Telegram bug tracker: link preview failures

- URL: https://bugs.telegram.org/c/61650/18
- User reports (Aug-Sep 2026) of Telegram not fetching or showing previews for valid OG pages, even static HTML; one fix was replacing the image with a 1200x630 JPEG. Evidence that Telegram previews are finicky and cached, so test the production domain early and version og:image URLs.
- **Tekshiruv:** Search results only; causes unconfirmed.

### 53. Duende: The Cookie Apocalypse Already Happened

- URL: https://duendesoftware.com/blog/20260414-the-cookie-apocalypse-already-happened
- Vendor argument (Duende sells identity software) for server-side session cookies / BFF instead of SPA-held tokens. Supports choosing same-site HttpOnly cookie auth over JWT-in-localStorage, in contrast to the owner's iBOS CRM JWT setup.
- **Tekshiruv:** Search result snippet only; vendor-biased.

### 54. Craft.js (prevwong/craft.js)

- URL: https://github.com/prevwong/craft.js
- React page-editor framework (8.7k stars, MIT, v0.2.12) with no push since 2025-02-14; effectively dormant. Do not build on it. V-Craft (Vue port idea) last published 0.4.0 in 2022.
- **Tekshiruv:** Stats via gh/npm.

### 55. petershaan12/Weddingly-Free

- URL: https://github.com/petershaan12/Weddingly-Free
- Next.js + TypeScript + Tailwind template with MongoDB-backed RSVP, config via environment variables. 28 stars, MIT. Example of the hard-coded-per-wedding approach the owner wants to avoid.
- **Tekshiruv:** README read.

## Tadqiqot metodikasi (agent izohi)

Verified directly this session: npm registry versions, dist-tags and publish dates (nuxt 4.6.1 on 2026-10-09; @nuxt/ui 4.11.3; vue 3.5.43 latest and 3.6.0-rc.11 on rc tag; vite 8.3.4; tailwindcss 4.3.3; element-plus 2.14.7; primevue 5.0.2 with 'SEE LICENSE IN LICENSE.md'; @puckeditor/core 0.23.0; grapesjs 0.23.6; better-auth 1.7.7; drizzle-orm latest 0.45.4 with 1.0.0-rc.5; prisma latest 8.0.0-rc.22; next 16.4.0; react 19.3.0; @sveltejs/kit 3.0.1; astro 7.3.8; nuxt-og-image 6.10.3; zod 4.6.6; many others); GitHub stars, licenses, last-push dates and archived flags via gh (e.g., minio/minio archived, craft.js last push 2025-02-14); NuGet versions; the Microsoft .NET support-policy page and the PostgreSQL versioning page (fetched); Nuxt rendering, deployment, components and AI/MCP docs and the Nuxt UI MCP page (fetched); the PrimeUI license text from the 5.0.2 package; Better Auth admin and Nuxt integration docs (fetched); Nuxt UI component and locale lists from the package file listing; Element Plus locale list; Node release schedule JSON; Google Fonts unicode-range output for two families (curl); READMEs of weddingly-builder, Sakeenah, ZEDLABS, Online-Wedding-Invitation-Builder, Weddingly-Free and dewanakl/undangan. Derived from secondary sources only (search snippets or blogs): Nuxt 4.6 'server-agnostic'/Vapor details (alternativeto article dated 2026-10-07, while npm shows 4.6.0 on 2026-10-05), Nuxt 3 EOL and Nuxt 4 support-window claims, ASP.NET Core 10 feature list (InfoQ/Syncfusion/Auth0; Microsoft Learn page could not be fetched), AutoMapper/MediatR license terms and prices, GSAP license wording (mirrors; official page failed to load), GrapesJS Studio SDK pricing, MinIO timeline, Uzbek data-law amendments, Telegram preview-failure anecdotes, and whether link-preview crawlers run JS (no official Telegram statement found). The A-E scores and weights are my own judgment and not measured; the A-vs-B gap (82.6 vs 79.0) is within normal scoring error. WebSearch/WebFetch hit a session limit near the end, so I did not complete Uzbek-market competitor research (another angle's job) or fetch the Microsoft Learn release notes. No files were written, no repos cloned, no servers started."
