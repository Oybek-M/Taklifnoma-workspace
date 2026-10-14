# Platforma: auth, rollar, analitika, slug, media, ops

> Xom tadqiqot natijasi (inglizcha), 2026-10-11. Manba: tadqiqot agenti "platform-saas". Agent faktlarni o'zi gh/npm/WebFetch orqali qisman tekshirgan; alohida mustaqil tekshiruv (verify) bosqichi limit sababli bajarilmagan. Muhim qarorlardan oldin linklarni qayta tekshirish tavsiya etiladi.

## Asosiy xulosalar

- START ON .NET 10 LTS, NOT .NET 8. Microsoft's support policy page lists .NET 8 and .NET 9 both ending support on 2026-11-10 (about a month from today, 2026-10-11). .NET 10 is LTS until 2028-11-14 and ships built-in ASP.NET Core Identity passkeys. The owner's .NET 8 + Vue 3 + Postgres skills carry over unchanged.
- TELEGRAM LOGIN IS NOW OIDC. Telegram's current docs describe Authorization Code + PKCE (S256) against oauth.telegram.org (/auth, /token, JWKS). The ID token is RS256-signed and scopes are openid, profile, phone (verified number, with user consent) and telegram:bot_access. There is no UserInfo endpoint, localhost redirects do not work, and Allowed URLs plus Client ID/Secret come from BotFather. The old iframe widget is archived, and two Sep-Oct 2026 GitHub PRs report its phone-confirmation step failing in production. aspnet-contrib's provider list has no Telegram provider, so use the generic AddOpenIdConnect handler with GetClaimsFromUserInfoEndpoint=false. Telegram gives no email, so the data model must allow users without email.
- AUTH MVP = email+password (ASP.NET Core Identity, with verification and reset) + Google + Telegram OIDC. Skip phone-SMS OTP at first. Eskiz (95 so'm/SMS) is for legal entities only, needs 1-2 months for alpha-name approval, and gives 100 free test SMS. PlayMobile's price is not public. Telegram Gateway is about $0.01 per code, but its ToS says fees accrue on dispatch regardless of delivery. A Telegram OIDC login with the phone scope already yields a verified phone number for free. Only one third-party stats site was found backing Telegram's popularity in Uzbekistan (66.7% of detected auth services, but a small 1,662-site sample).
- ACCOUNT-LINKING SECURITY: never auto-link a Google or Telegram identity to an existing account by matching email (the classic FindByEmail + AddLogin takeover). Store external_logins(provider, subject) as the key and require the user to prove control of the existing account (login or emailed link) before linking. Treat email_verified as unverified until the principal's claims are inspected at runtime.
- ROLES vs ENTITLEMENTS: keep roles minimal (SuperAdmin, Admin, User). Make plans and entitlements data: a plans table with limit/feature JSON plus per-user overrides (granted_by, reason, expires_at). The owner's 'special users' (friends) and 'premium' then become the same mechanism: an entitlement like custom_slug=true, not a hard-coded role. Admin-granted manual upgrades need no payment code, so they cover the brother's wedding and friends on day one.
- AUDIT LOG: one append-only audit_events table (actor_type/actor_id, on_behalf_of for impersonation, action like invitation.publish, resource_type/id, outcome success|denied|error, ip, user_agent, before/after JSONB diff, request id). Use UPDATE/DELETE/TRUNCATE triggers plus a REVOKE for the app role, write denied or failed attempts in a separate transaction, partition monthly, and keep PII out of the diff. A hash chain is optional. On a single-owner self-hosted box the owner is also the DBA, so it only proves integrity if the head hash is anchored off-box (a daily export to object storage).
- ANALYTICS: build per-invitation analytics as your own events table (view, open, rsvp, music_play, map_click, calendar_add, guest_token). Umami's own analysis found no per-key scoping, which makes it hard to give each creator a scoped dashboard. Count uniques the Plausible way: hash(daily_salt + invitation_id + ip + user_agent) with the salt rotated and deleted every 24h, so there are no cookies and no cross-day tracking (Plausible data policy). Filter bots and link-preview fetchers (TelegramBot, WhatsApp, facebookexternalhit, Instagram, Twitterbot, Slackbot) with crawler-user-agents or isbot, because Umami's own bot filtering is user-agent-only and weak. Umami (MIT, Postgres-only since v3, v3.4.0 on 2026-09-17) is fine as an optional site-level tool. Plausible CE is AGPL, needs ClickHouse and about 2 GB RAM, and is heavy on a shared VPS.
- SLUGS: for random slugs use 8 characters from a 31-symbol unambiguous lowercase alphabet (2-9 and a-z without i, l, o), giving 8.5e11 combinations. I computed that at 1M invitations the chance one random probe hits a valid slug is about 1.2e-6 and expected birthday collisions are about 0.6. At 6 characters the same figures are 1.1e-3 and about 563 collisions. Always rely on a UNIQUE (case-insensitive) index plus retry on conflict, not on collision-proofing. Use a CSPRNG (.NET 8+ RandomNumberGenerator.GetString should make a library unnecessary; verify). Vanity slugs need 3-40 chars in [a-z0-9-], a reserved-word list (api, app, admin, login, assets, robots.txt and so on), Unicode/homoglyph normalization, and an Uzbek (Latin+Cyrillic)/Russian/English profanity list.
- SLUG RENAMES: keep a slug_history table (old_slug -> invitation_id) that serves a 301 redirect, and keep retired and deleted slugs reserved for a cooling period (say 90 days) so nobody can hijack a link already sent to guests. Rate-limit lookups of unknown slugs to blunt enumeration.
- PUBLIC PAGES MUST BE PRE-RENDERED. Link previews in Telegram, WhatsApp and Instagram come from crawler fetches. I found no official Telegram doc on SPA rendering, so treat 'crawlers do not run JS' as the safe assumption and verify with curl using the TelegramBot user agent. On Publish, render an immutable versioned snapshot to static HTML (OG tags, a server-made 1200x630 JPEG og:image kept small, since one Telegram bug report only recovered after switching from a 1 MB PNG to an 84 KB JPEG) plus a JSON snapshot, and serve it via Nginx. Draft and published are separate versions. Do not rate-limit or firewall Telegram's crawler ranges (149.154.160.0/20, 91.108.4.0/22).
- ORIGIN ISOLATION (XSS blast radius): invitations live at domain/slug, which is user-generated content on your root origin. Serve the dashboard and API from a separate origin (e.g. app.<domain>) with cookies scoped there, and keep public pages cookie-free. Store invitation content as structured JSON blocks rendered with escaped text (no raw user HTML), allow-list link schemes, add a strict CSP, and send noindex. Otherwise one stored XSS in a user invitation can take over accounts, and one phishing report can get the whole domain flagged.
- STORAGE: do not choose MinIO. minio/minio was archived (read-only) on 2026-04-24, and community builds were source-only before that. Start with local disk behind an IStorage abstraction. When you need S3, use Cloudflare R2 (third-party sources: 10 GB free, $0.015/GB-month, no egress fees; confirm on Cloudflare), or self-host RustFS (Apache-2.0, 1.0 GA in Sept 2026, 1.0.1 on 2026-10-03) or SeaweedFS (Apache-2.0, long track record). For images prefer libvips via NetVips (MIT, streaming, low memory, WebP/AVIF). ImageSharp has a documented memory-spike problem under concurrency in an Umbraco container case, and its Six Labors Split License is Apache-2.0 only if your software is OSS/Source-Available-licensed or you are a for-profit under $1M revenue. Strip EXIF/GPS, cap pixel dimensions, sniff magic bytes, limit concurrency, and enforce per-plan quotas.
- MUSIC COPYRIGHT: separate platform-library tracks (you must hold a license that covers embedding, storage and streaming from your servers) from user uploads. Pixabay's summary says redistribution on a 'standalone' basis is prohibited and that the full ToS is what binds, so read that ToS before bundling its tracks. Uzbekistan has no dedicated intermediary-liability regime. Takedowns run through the Agency of Information and Mass Communications under Cabinet Resolution 707 (2018, per a law-firm note). A law firm reports criminal liability for IP violations from Nov 2025, and the draft online-platform users' law was not confirmed as adopted. Practical design: ToS, a report/takedown button, a per-invitation 'disable audio' switch, a repeat-infringer policy, and uploads gated by plan and verification. Autoplay with sound is blocked by browsers, so use an 'open invitation' tap/cover screen that starts audio on a user gesture (general browser behaviour; MDN not re-verified this session).
- LOCAL MARKET PRICING (use as anchors): Invia.uz sells Classic at 150,000 UZS and Premium at 200,000 UZS one-time, with RSVP +30,000, per-guest personal links 3,000 each, and links that stay live 2 months. Taklifnomachi.uz sells Standard at 199,000 and Premium at 349,000. Momento.uz charges 200,000 per invitation. E-taklif.uz starts from 95,000. Taklifiy.uz offers free online invitations with a Payme-funded coin balance. The norm is per-event one-time pricing with paid add-ons and expiring links, so model entitlements per invitation (and link validity as a lever) rather than only a monthly subscription.
- PAYMENTS (later phase): Payme (Merchant API as JSON-RPC 2.0; Subscribe API for card tokenization needs enabling by Payme; amounts in tiyin; Payme Business fee shown as 1-2% depending on cashbox, E-commerce 2%), Click (Shop API Prepare/Complete callbacks signed with MD5; Merchant API invoices; a third party says there is no public sandbox) and Uzum Bank (Checkout with card binding). All onboard businesses (TIN, registration certificate, corporate bank account; a vendor blog says 3-7 business days review). Whether a sole proprietor (YaTT) qualifies is contradictory for Payme and open for Click, so get written confirmation. Design a payment-provider interface plus idempotent webhook handling, but do not build it before the wedding.
- UZBEK DATA LAW: Law No. 1125, effective 2026-03-27, narrowed localization to biometric, genetic and local-telecom-user data. Other personal data may be stored abroad if the destination is deemed adequate, or the operator uses approved standard clauses or recognized standards. Guests' names, phones and RSVPs on a Contabo VPS outside Uzbekistan are probably allowed, but I could not confirm that the implementing lists were published, and one law firm lists 'facial images' under biometrics (which could implicate uploaded couple photos). Treat this as a counsel question before launch.
- OPS: one Contabo VPS can run Docker Compose (app + Postgres + Nginx or Caddy) with Kamal 2 (kamal-proxy gives zero-downtime deploys via a /up health check; ASP.NET Core needs ASPNETCORE_FORWARDEDHEADERS_ENABLED and port 8080), or plain systemd + Nginx with a blue/green script if you prefer your current workflow. Backups: nightly pg_dump plus WAL archiving through pgBackRest or WAL-G, uploads via restic/rclone to off-site object storage, and a monthly restore drill. Monitoring: Uptime Kuma, health endpoints, structured logs. Hardening: UFW, fail2ban or CrowdSec, Postgres bound to localhost, unattended-upgrades. Contabo has locations in Germany (Munich/Nuremberg), US, Singapore, Japan, India and Australia, but I found no measured latency from Uzbekistan, so ping and traceroute from a Tashkent ISP before you buy.
- OPEN-SOURCE READINESS: choose the license now. AGPL-3.0 is the one that forces modified hosted forks to publish source (precedents: Grafana, Nextcloud, Plausible), but it does not stop someone hosting an unmodified copy and it adds enterprise friction. MIT/Apache-2.0 maximize adoption but allow closed forks. FSL/BSL are source-available, not OSI open source. Start with .env.example, secrets only in env or a secret store, gitleaks in pre-commit and CI from commit #1, SECURITY.md, CONTRIBUTING.md and a CLA/DCO decision, and a per-asset license manifest because templates, fonts, images and music often cannot be redistributed under the code license. Given the owner's earlier CRM repo needed a commit removing a hardcoded VPS password, scan history before flipping public.

## Tavsiyalar

- Platform stack: .NET 10 LTS Web API + ASP.NET Core Identity + EF Core/Postgres; Vue 3 + Vite + Element Plus only for the authenticated builder/dashboards (admin and creator); and a SEPARATE tiny public renderer. Public pages = pre-rendered static HTML + JSON snapshots written at publish time and served by Nginx.
- Origins: app.<domain> (builder, dashboards, API, cookies) vs <domain>/<slug> (public, cookie-free, strict CSP, noindex). Put /admin (super-admin UI) behind the app origin with mandatory 2FA (TOTP now, passkeys via .NET 10 Identity).
- Auth build order: (1) email+password with verification and reset plus lockout, (2) Google, (3) Telegram OIDC via AddOpenIdConnect (authority https://oauth.telegram.org, PKCE, scopes openid profile, add phone only if needed, GetClaimsFromUserInfoEndpoint=false, validate iss/aud/exp/nonce yourself). Register BotFather Allowed URLs for prod and use a tunnel or dev domain for local testing because localhost is not accepted. Defer SMS OTP; if added later, put it behind an ISmsSender and start with Eskiz test credits.
- Schema sketch: users, external_logins(provider, subject UNIQUE), roles, plans, plan_entitlements, user_entitlement_overrides(user_id, key, value, granted_by, reason, expires_at), invitations(owner_id, slug, status, published_version_id, event_type, event_date, expires_at, archived_at, deleted_at), invitation_versions(snapshot JSON), slug_history, assets(owner_id, kind, bytes, sha256, license), guests(token), rsvps, invitation_events, audit_events, abuse_reports, rate-limit counters (in memory is fine on a single VPS).
- Entitlement keys (examples to put in data, not code): max_invitations, max_published, max_storage_mb, max_images_per_invitation, custom_slug, own_music_upload, remove_branding, guest_personal_links, rsvp_export, link_valid_days_after_event, password_protection. Seed Free/Premium/Friend plans and a Super-admin screen to grant overrides with a mandatory reason, written to the audit log.
- Super-admin: seed the owner as SuperAdmin from an env-configured email and mark the role immutable via the UI. Impersonation should be SuperAdmin-only, time-boxed (e.g. 30 minutes), show a visible banner, write start/stop plus every mutating action with actor=owner, on_behalf_of=user, and block changing the target's email, password or 2FA while impersonating. Add a read-only 'view as' mode for support and a full edit mode for fixing a client's invitation.
- Audit: write through an EF Core SaveChanges interceptor (before/after for tracked entities) plus explicit calls for login success/failure, role changes, publish/unpublish, slug changes, exports and impersonation. Log failed logins without setting actor_id to avoid account enumeration. Keep IP from trusted proxy headers only (KnownProxies), truncate or hash user agents if you want privacy. Retain 12-24 months, partition monthly, export a daily digest off-box.
- Super-admin dashboard metrics: signups/day and signup-to-first-publish funnel, DAU/WAU, invitations by status and event_type, top-viewed and fastest-growing invitations, RSVP totals, storage used per user and total vs disk free, failed-login and rate-limit spikes, pending abuse reports, job-queue failures, last-backup age, and recent audit events with filters (actor, action, resource, date).
- Per-invitation dashboard: views and unique visitors per day, device/OS/browser split, referrer class (Telegram, Instagram, WhatsApp, direct, other), opens per personalized guest link, RSVP funnel (yes/no/maybe, party size, meal/notes), music play rate, map and calendar clicks, QR scan source. Exclude bots and preview fetchers server-side and show 'bot hits filtered' separately.
- Analytics ingest: a tiny unauthenticated POST /e endpoint (or beacon on the static page) with its own strict rate limit, a 24-hour rotating salt table, and IP truncation; store no raw IP. Do not use localStorage or cookies on public pages (also keeps consent banners unnecessary).
- Slug service: generate with a CSPRNG over the alphabet 23456789abcdefghjkmnpqrstuvwxyz, length 8, INSERT with UNIQUE (lower(slug)) and retry up to 5 times. Vanity: 3-40 chars, [a-z0-9-], no leading/trailing/double hyphen, NFKC-normalize and reject confusables, check reserved list (seed from shouldbee/reserved-usernames + your own routes + file names like robots.txt, sitemap.xml, favicon.ico), check profanity (uz Latin, uz Cyrillic, ru, en, plus leetspeak/transliteration), require custom_slug entitlement, log changes, 301 from slug_history, reserve released slugs ~90 days.
- Lifecycle state machine: draft -> published -> unpublished -> expired -> archived -> deleted(soft, purge after 30 days), with explicit transitions in code and audit events. Expiry = event_date + plan-defined grace (e.g. 30 days free, 365 premium). On event day +1 flip to post-event mode (thank-you message, photo gallery, guestbook, frozen stats) while keeping the same URL; before expiry email the creator offering extension/archive/export (RSVP CSV, photos). Make 'expires_at' an entitlement lever like Invia's 2-month links.
- Abuse and moderation: Turnstile (or equivalent) on signup, RSVP and guestbook; ASP.NET Core rate limiter policies (auth 5/min/IP and lockout per account, signup 3/hour/IP, RSVP 10/hour/IP+invitation, publish 10/hour/user, upload 30/hour/user; return 429 and Retry-After; UseForwardedHeaders first). New accounts: emailed verification before publishing, limit links to an allow-list (Google/Yandex Maps, Telegram, Instagram, WhatsApp) on free plans, a 'Report this invitation' link on every public page feeding an admin review queue, one-click unpublish/ban with audit, and a content policy in the ToS (no gambling/adult, which .uz forbids if you pick that TLD).
- Media pipeline: upload to a quarantine dir, sniff magic bytes, cap size (images 10 MB, audio 10-12 MB, max 6 minutes), process in a background worker with concurrency limit and timeouts: images -> strip EXIF/GPS, max 2560 px, WebP (+AVIF optional) in 3 widths plus a 1200x630 JPEG for OG; audio -> ffmpeg transcode to 128 kbps AAC/MP3, strip tags, loudness-normalize, reject if over duration; store originals only if needed. Quotas per plan, with orphan-asset cleanup job. Keep ffmpeg in a container/sandbox with no network.
- Music policy: ship a small curated library with a per-track license record (source, license, URL, proof) and reviewed ToS; label user uploads as user-provided with a rights-confirmation checkbox, restrict uploads to premium/verified users at first, add takedown handling (disable audio for an invitation within hours, notify creator, repeat-infringer strikes). Avoid popular commercial songs in the library.
- Hosting: confirm the Contabo region and test latency from Tashkent mobile and fixed ISPs at peak hours before deciding; if latency or packet loss is poor, put Cloudflare (or another CDN) in front for static pre-rendered pages. Keep Postgres, uploads and snapshots on the same VPS for v1, but run nightly pgBackRest/pg_dump and restic/rclone off-site copies, test a restore before the wedding.
- Deploy: GitHub Actions builds the .NET API image and the Vue static bundle, pushes to GHCR, and deploys via Kamal (or an SSH script doing docker compose pull + health-gated switch). Run EF Core migrations as a separate step with a pre-deploy backup. Health endpoints /up (liveness) and /ready (db). Pin images by digest, enable Dependabot or Renovate, run Trivy and gitleaks in CI.
- Brother's wedding path (de-risk first): ship the thinnest vertical slice early (email login + one template + publish snapshot + RSVP + music from library + manual super-admin grant of custom slug + basic view/RSVP counts + backups), dogfood it for his invitation, and keep payments, SMS, Telegram login polish, impersonation UI and analytics extras for after the event.
- Open-source plan: private repo now with: LICENSE decided (recommend AGPL-3.0 if the goal is to prevent closed hosted forks, otherwise Apache-2.0), NOTICE/third-party license report (ImageSharp qualifies for Apache-2.0 only when your code is OSS-licensed), README with architecture, .env.example, docker-compose.example.yml (no real credentials), SECURITY.md, CONTRIBUTING.md (DCO or CLA), CODE_OF_CONDUCT, issue/PR templates, assets/ licensing manifest, and keep proprietary/premium template packs or commercial music out of the public repo (separate private repo or git submodule).
- Secrets hygiene from commit #1: no appsettings.Production.json, no keys in scripts or compose files, use environment variables plus a secrets file outside git on the VPS, rotate any key that was ever committed, install gitleaks as pre-commit and CI gate, and require branch protection before flipping the repo public.

## Xavflar

- Scope: the visual constructor (blocks, themes, responsive preview, undo) is the hardest part; platform work (auth, admin, audit, analytics) can swallow the time before the wedding date.
- .NET 8 reaches end of support on 2026-11-10; starting on it creates immediate upgrade debt. Using .NET 10 means checking that every NuGet package you pick supports it.
- Telegram OIDC login is new: few .NET examples exist, there is no ready ASP.NET provider, localhost is unsupported, and the legacy widget reportedly fails in production; budget extra time or ship Google+email first.
- Phone-OTP via SMS is gated by business status (Eskiz is legal entities only), 1-2 month alpha-name approval, and unknown PlayMobile pricing; Telegram Gateway ToS bills on dispatch.
- Account takeover via sloppy email-based account linking, and stored XSS in user-supplied text on the same origin as the dashboard.
- Domain reputation: free user-generated pages on the root domain can be abused for phishing, causing Google Safe Browsing or ISP blocks that take down every invitation, including the brother's.
- Link previews: if public pages are SPA-rendered, Telegram/WhatsApp/Instagram previews may be blank, which kills sharing; Telegram preview behavior is poorly documented.
- Music copyright: library licenses may not cover SaaS embedding or redistribution; user uploads of popular songs can trigger takedowns; Uzbekistan's criminal IP provisions (reported from Nov 2025) and a pending online-platform law are unclear for operators.
- Data law: Law No. 1125 allows more cross-border storage, but implementing adequacy/standard-clause lists were not confirmed, and 'facial images' are listed as biometric by one firm, which may affect uploaded photos. Guest phone numbers and event addresses are sensitive in practice.
- Single-VPS single point of failure: disk full (uploads, ClickHouse query logs if Plausible is used), failed upgrades, provider outage, and Contabo's variable network performance from Central Asia (no measured data).
- Object storage ecosystem churn: MinIO is archived; RustFS just hit 1.0 (Sept 2026) and may still have edge-feature gaps; R2 pricing and free-tier terms came from secondary sources.
- Image libraries: ImageSharp's license depends on revenue and open-source status and it can spike memory under concurrency; NetVips adds a native dependency in Docker.
- AGPL choice adds corporate friction and does not stop anyone from hosting an unmodified copy; MIT/Apache invites closed SaaS forks; changing license later requires contributor consent unless a CLA exists.
- Payment provider onboarding needs a registered business (TIN, bank account), and YaTT eligibility for Payme is contradictory across sources; integration testing is awkward (Click has no public sandbox per one source).
- Free tier economics: local competitors charge one-time fees (95k-349k UZS) or offer free basics; unlimited free storage/music hosting can create unbounded costs without quotas and expiry.

## Egasi uchun ochiq savollar

- Business status: do you have a YaTT/legal entity (needed for Eskiz SMS, Payme/Click/Uzum merchant accounts, and possibly for hosting-data compliance)? If not, is a no-payments launch with manual premium grants acceptable for now?
- Where is your Contabo VPS located (Munich/Nuremberg, US, Singapore...) and what latency/packet loss do you get from your own ISP and a mobile network in Uzbekistan? Are you open to putting Cloudflare (or another CDN) in front?
- Domain: do you want a .uz (shorter trust signal locally but roughly $84-$220/yr via foreign registrars, WHOIS not hideable, content restrictions) or a cheaper generic TLD? How short must it be, given slugs will be pasted in Telegram?
- License direction: AGPL-3.0 (blocks closed modified hosted forks), Apache/MIT (max adoption), or source-available (FSL)? Do you want contributors to sign a CLA so you can relicense or dual-license later?
- Phone login/verification: do you actually need verified phone numbers, or is Google + Telegram + email enough? If SMS is wanted, should cost per OTP be capped, and who pays?
- Telegram login: are you comfortable creating a BotFather bot for the product and requesting the phone scope (users must consent), given Telegram returns no email?
- Plans: what exactly does a regular user get free (invitation count, storage, publish duration, music upload, watermark)? Per-event one-time pricing like local competitors (e.g. 100-200k UZS) or subscriptions? Should 'special users' (friends) be unlimited or just have custom_slug?
- Music: will you only offer a curated library, or allow user uploads at launch? Do you accept the takedown/copyright-handling duty (report button, repeat-infringer policy, ToS) for uploads?
- Impersonation: should the owner be able to fully edit as any user (with audit), and do you want to disclose that in the ToS/privacy policy?
- Retention: how long should expired or deleted invitations, RSVP data and uploaded photos be kept, and should creators be able to export/delete all guest data?
- Languages for the platform UI and public pages: Uzbek Latin, Uzbek Cyrillic, Russian, English? This affects slug normalization, profanity lists, fonts and templates.
- Moderation stance: will you review reported invitations yourself, and is a policy against gambling/adult/political content acceptable in the ToS?
- Deadline: what is the brother's wedding date? That defines the MVP cutoff and how much platform hardening (backups, monitoring, 2FA) must exist before it.

## Topilgan manbalar (65 ta, foydalilik bo'yicha saralangan)

| # | Nomi | Turi | Foydalilik | Region | Stack | Litsenziya | ⭐ | Oxirgi faollik | Narx |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [Log In With Telegram (OIDC) - official docs](https://core.telegram.org/bots/telegram-login) | article | 5 |  |  |  |  |  | Free |
| 2 | [.NET support policy (Microsoft)](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) | article | 5 |  |  |  |  |  |  |
| 3 | [Dentons: Uzbekistan dismantles strict data localization regime](https://www.dentons.com/en/insights/articles/2026/march/31/uzbekistan-dismantles-strict-data-localization-regime) | article | 5 |  |  |  |  |  |  |
| 4 | [Eskiz.uz SMS gateway](https://eskiz.uz/en/sms) | product | 4 |  |  |  |  |  | 95 UZS/SMS (standard) |
| 5 | [Ory: Everything you need to know about secure account linking](https://www.ory.sh/blog/secure-account-linking-iam-sso-oidc-saml) | article | 4 |  |  |  |  |  |  |
| 6 | [ASP.NET Core built-in rate limiting (guides)](https://codewithmukesh.com/blog/rate-limiting-aspnet-core/) | article | 4 |  |  |  |  |  |  |
| 7 | [Umami (self-hosted analytics)](https://github.com/umami-software/umami) | repo | 4 |  | Node.js + PostgreSQL | MIT | 39305 | 2026-10-10 |  |
| 8 | [Plausible data policy (visitor counting method)](https://plausible.io/data-policy) | article | 4 |  |  |  |  |  |  |
| 9 | [monperrus/crawler-user-agents](https://github.com/monperrus/crawler-user-agents) | repo | 4 |  |  | MIT | 1408 | 2026-09-29 |  |
| 10 | [minio/minio (archived)](https://github.com/minio/minio) | repo | 4 |  |  | AGPL-3.0 | 61328 | 2026-04-24 |  |
| 11 | [kleisauke/net-vips (libvips for .NET)](https://github.com/kleisauke/net-vips) | library | 4 |  | C# + libvips | MIT | 531 | 2026-09-28 |  |
| 12 | [Pixabay Content License summary](https://pixabay.com/service/license-summary/) | article | 4 |  |  |  |  |  |  |
| 13 | [Protection of Copyright in the Digital Environment in Uzbekistan (Grata)](https://gratanet.com/publications/protection-of-copyright-in-the-digital-environment-in-uzbekistan) | article | 4 |  |  |  |  |  |  |
| 14 | [Invia.uz](https://invia.uz/) | product | 4 | Uzbekistan |  |  |  |  | 150k-200k UZS + add-ons |
| 15 | [sakeenah-wedding/template](https://github.com/sakeenah-wedding/template) | repo | 4 |  | Bun, React, Hono, PostgreSQL | Apache-2.0 per README (GitHub: other) | 207 | 2026-07-29 |  |
| 16 | [Kamal + kamal-proxy](https://github.com/basecamp/kamal) | repo | 4 |  | Ruby CLI (kamal-proxy in Go) | MIT | 14641 | 2026-10-08 |  |
| 17 | [pgBackRest / WAL-G / restic / rclone](https://github.com/pgbackrest/pgbackrest) | repo | 4 |  |  |  | 4429 | 2026-10-11 |  |
| 18 | [Uptime Kuma](https://github.com/louislam/uptime-kuma) | repo | 4 |  |  | MIT | 92325 | 2026-10-11 |  |
| 19 | [gitleaks](https://github.com/gitleaks/gitleaks) | repo | 4 |  |  | MIT | 29851 | 2026-09-30 |  |
| 20 | [FOSSA: MIT vs AGPL-3.0 compatibility](https://fossa.com/resources/license-compliance-tools/license-compatibility-checker/mit-vs-agpl-3-0/) | article | 4 |  |  |  |  |  |  |
| 21 | [Telegram Gateway (verification codes via Telegram)](https://core.telegram.org/gateway) | product | 3 |  |  |  |  |  | ~$0.01 per code (prepaid credits) |
| 22 | [Telegram Mini Apps (Web Apps) docs](https://core.telegram.org/bots/webapps) | article | 3 |  |  |  |  |  |  |
| 23 | [ASP.NET Core Identity passkeys (.NET 10) - Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/passkeys) | article | 3 |  |  |  |  |  |  |
| 24 | [Auth0 community: Account takeover using 'Log In with Google'](https://community.auth0.com/t/account-takeover-using-log-in-with-google/48208) | article | 3 |  |  |  |  |  |  |
| 25 | [Tamper-evident audit trails in PostgreSQL (AppMaster)](https://appmaster.io/blog/tamper-evident-audit-trails-postgresql) | article | 3 |  |  |  |  |  |  |
| 26 | [thepirat000/Audit.NET](https://github.com/thepirat000/Audit.NET) | library | 3 |  | C# / .NET | MIT | 2659 | 2026-09-16 |  |
| 27 | [Plausible Analytics (CE)](https://github.com/plausible/analytics) | repo | 3 |  | Elixir + ClickHouse + PostgreSQL | AGPL-3.0 | 29365 | 2026-10-09 |  |
| 28 | [totpero/DeviceDetector.NET](https://github.com/totpero/DeviceDetector.NET) | library | 3 |  | C# / .NET | Apache-2.0 | 410 | 2026-07-30 |  |
| 29 | [ai/nanoid](https://github.com/ai/nanoid) | library | 3 |  | JavaScript | MIT | 27097 | 2026-10-10 |  |
| 30 | [shouldbee/reserved-usernames](https://github.com/shouldbee/reserved-usernames) | repo | 3 |  |  | MIT |  |  |  |
| 31 | [RustFS](https://github.com/rustfs/rustfs) | repo | 3 |  | Rust | Apache-2.0 | 34720 | 2026-10-11 |  |
| 32 | [SeaweedFS](https://github.com/seaweedfs/seaweedfs) | repo | 3 |  | Go | Apache-2.0 | 35395 | 2026-10-11 |  |
| 33 | [Cloudflare R2 pricing (third-party summary)](https://filebase.com/blog/cloudflare-r2-pricing-costs-savings-and-alternatives-in-2026/) | article | 3 |  |  |  |  |  | Free 10 GB; $0.015/GB-month; no egress fee |
| 34 | [SixLabors/ImageSharp](https://github.com/SixLabors/ImageSharp) | library | 3 |  | C# / .NET | Six Labors Split License | 8037 | 2026-10-09 |  |
| 35 | [Click Merchant/Shop API docs](https://docs.click.uz/en/) | article | 3 |  |  |  |  |  |  |
| 36 | [Payme Business (merchant) and Subscribe API docs](https://developer.help.paycom.uz/protokol-subscribe-api) | article | 3 |  |  |  |  |  | 1%-2% by cashbox type (per Payme Business page via search) |
| 37 | [ubranch/uzbekistan-payment-skills](https://github.com/ubranch/uzbekistan-payment-skills) | repo | 3 |  |  | MIT | 13 | 2026-10-04 |  |
| 38 | [Taklifnomachi.uz](https://taklifnomachi.uz/uz) | product | 3 | Uzbekistan |  |  |  |  | 199k-349k UZS |
| 39 | [Momento.uz](https://www.momento.uz/) | product | 3 | Uzbekistan |  |  |  |  | 200k UZS |
| 40 | [Taklifiy.uz](https://taklifiy.uz/) | product | 3 | Uzbekistan |  |  |  |  | Free online invitations; coin balance |
| 41 | [CrowdSec / fail2ban](https://github.com/crowdsecurity/crowdsec) | repo | 3 |  |  | MIT | 15141 | 2026-10-09 |  |
| 42 | [Cloudflare Turnstile vs reCAPTCHA vs hCaptcha (pricing notes)](https://www.phpcaptcha.org/recaptcha-pricing) | article | 3 |  |  |  |  |  |  |
| 43 | [Transactional email options](https://dupple.com/learn/best-transactional-email-services) | article | 3 |  |  |  |  |  |  |
| 44 | [Hangfire](https://github.com/HangfireIO/Hangfire) | library | 3 |  | C# / .NET | other (verify) | 10147 | 2026-10-09 |  |
| 45 | [.uz domain pricing (NiceNic listing)](https://domainoffer.net/tld/uz/nicenic) | article | 3 | Uzbekistan |  |  |  |  | ~$84-$220/year via foreign registrars |
| 46 | [Contabo data center locations (HostAdvice)](https://hostadvice.com/hosting-company/contabo-reviews/data-center-locations/) | article | 3 |  |  |  |  |  |  |
| 47 | [Telegram bug tracker: link preview failures](https://bugs.telegram.org/c/61650/28) | social | 3 |  |  |  |  |  |  |
| 48 | [DevSMS API docs (Eskiz-template OTP reseller)](https://devsms.uz/api/docs.php) | product | 2 |  |  |  |  |  |  |
| 49 | [Play Mobile (SMS provider) - kun.uz advertorial](https://kun.uz/kr/news/2025/07/30/play-mobile-sms-xabarlari-biznes-uchun-qulay-va-samarali-vositadir) | article | 2 |  |  |  |  |  |  |
| 50 | [Nodirbek-Abdulaxadov/Messager.EskizUz](https://github.com/Nodirbek-Abdulaxadov/Messager.EskizUz) | library | 2 |  | C# / .NET | MIT | 10 | 2026-05-13 |  |
| 51 | [AspNet.Security.OAuth.Providers (aspnet-contrib)](https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers) | library | 2 |  | C# / ASP.NET Core | Apache-2.0 | 2509 | 2026-09-28 |  |
| 52 | [passwordless-lib/fido2-net-lib](https://github.com/passwordless-lib/fido2-net-lib) | library | 2 |  | C# / .NET | MIT | 1456 | 2026-10-09 |  |
| 53 | [OpenIddict](https://github.com/openiddict/openiddict-core) | library | 2 |  | C# / ASP.NET Core | Apache-2.0 | 5266 | 2026-10-10 |  |
| 54 | [omrilotan/isbot](https://github.com/omrilotan/isbot) | library | 2 |  | JavaScript | Unlicense | 1162 | 2026-10-01 |  |
| 55 | [sqids/sqids-dotnet](https://github.com/sqids/sqids-dotnet) | library | 2 |  | C# / .NET | MIT | 1163 | 2026-02-27 |  |
| 56 | [marteinn/The-Big-Username-Blocklist](https://github.com/marteinn/The-Big-Username-Blocklist) | repo | 2 |  |  | MIT | 643 | 2021-10-13 |  |
| 57 | [LDNOOBW bad-words lists](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words) | repo | 2 |  |  | CC-BY-4.0 | 3463 | 2024-08-05 |  |
| 58 | [RustFS vs SeaweedFS vs Garage comparison](https://blog.elest.io/rustfs-vs-seaweedfs-vs-garage-which-minio-alternative-should-you-pick/) | article | 2 |  |  |  |  |  |  |
| 59 | [imgproxy](https://github.com/imgproxy/imgproxy) | repo | 2 |  | Go + libvips | Apache-2.0 | 11117 | 2026-10-06 |  |
| 60 | [Uzum Bank developer portal](https://developer.uzumbank.uz/en/) | article | 2 |  |  |  |  |  |  |
| 61 | [bek-shoyatbek/payme-uzum-click-integration-example](https://github.com/bek-shoyatbek/payme-uzum-click-integration-example) | repo | 2 |  |  |  |  |  |  |
| 62 | [E-taklif.uz](https://e-taklif.uz/) | product | 2 | Uzbekistan |  |  |  |  | from 95k UZS |
| 63 | [dewanakl/undangan-api](https://github.com/dewanakl/undangan-api) | repo | 2 |  | PHP | MIT | 118 | 2025-10-06 |  |
| 64 | [Coolify / Dokploy (self-hosted PaaS)](https://github.com/coollabsio/coolify) | repo | 2 |  |  | Apache-2.0 | 62858 | 2026-10-11 |  |
| 65 | [Casbin.NET / OpenFGA / Lago / Flagsmith (considered, probably overkill)](https://github.com/apache/casbin-Casbin.NET) | repo | 2 |  |  | Apache-2.0 | 1337 | 2026-08-15 |  |

## Manbalar tafsiloti

### 1. Log In With Telegram (OIDC) - official docs

- URL: https://core.telegram.org/bots/telegram-login
- Official page for Telegram's OpenID Connect login. Endpoints are discovery /.well-known/openid-configuration, /auth, /token and JWKS at oauth.telegram.org. It supports Authorization Code with PKCE (S256) and scopes openid, profile, phone and telegram:bot_access. ID tokens are RS256 by default, and EdDSA/ES256K are limited to the openid scope. There is no UserInfo endpoint. The site must not send COOP same-origin. Allowed URLs and Client ID/Secret come from BotFather. The legacy iframe widget is archived but not called deprecated.
- **Funksiyalar:** Auth code + PKCE; Optional verified phone number; No email returned; No localhost redirect
- **Olish mumkin bo'lgan g'oyalar:** Use AddOpenIdConnect with authority https://oauth.telegram.org; Store (provider='telegram', sub) in external_logins; Request phone scope only when needed
- **Tekshiruv:** WebFetched 2026-10-11

### 2. .NET support policy (Microsoft)

- URL: https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- .NET 8 (LTS) and .NET 9 (STS) both end support on 2026-11-10. .NET 10 (LTS) was released 2025-11-11 and is supported to 2028-11-14. .NET 11 is expected at .NET Conf, Nov 10-13, 2026 (STS by the odd-number rule).
- **Tekshiruv:** WebFetched 2026-10-11

### 3. Dentons: Uzbekistan dismantles strict data localization regime

- URL: https://www.dentons.com/en/insights/articles/2026/march/31/uzbekistan-dismantles-strict-data-localization-regime
- Explains Law No. 1125 (signed 2026-03-26, in force 2026-03-27): mandatory local storage only for biometric, genetic and local-telecom-user data; other data may go abroad with an adequacy finding, standard clauses or recognized standards. Companion: kun.uz/en/news/2026/03/27/uzbekistan-amends-personal-data-law-to-facilitate-global-payment-systems.
- **Tekshiruv:** Search summary; statutory text and implementing lists not checked

### 4. Eskiz.uz SMS gateway

- URL: https://eskiz.uz/en/sms
- Uzbek SMS gateway with HTTP/HTTPS API (Postman guide). 95 UZS per SMS to all operators, 175 UZS for advertising to Ucell/Uzmobile/Mobiuz. Footnote says service is only for legal entities. Alpha-name approval by operators takes 1-2 months. 160 Latin or 70 Cyrillic chars per SMS. 100 free test SMS on registration. No OTP-specific tariff published.
- **Tekshiruv:** WebFetched 2026-10-11

### 5. Ory: Everything you need to know about secure account linking

- URL: https://www.ory.sh/blog/secure-account-linking-iam-sso-oidc-saml
- Explains link-on-login: when an external login matches an existing identifier, make the user confirm ownership of the existing account before merging. Auto-link only with high trust in the IdP's email verification.
- **Tekshiruv:** Search snippet only

### 6. ASP.NET Core built-in rate limiting (guides)

- URL: https://codewithmukesh.com/blog/rate-limiting-aspnet-core/
- Built-in Microsoft.AspNetCore.RateLimiting (fixed window, sliding window, token bucket, concurrency) needs no NuGet package. Per-instance in-memory, which suits a single VPS. Set RejectionStatusCode to 429 (the default is 503 per one guide), add Retry-After in OnRejected, partition per IP/user, and call UseForwardedHeaders (with KnownProxies) before UseRateLimiter, otherwise every request shares Nginx's IP.
- **Tekshiruv:** Search snippet; other guide: oneuptime.com/blog/post/2026-01-25-aspnet-core-rate-limiting/view

### 7. Umami (self-hosted analytics)

- URL: https://github.com/umami-software/umami
- Privacy-first analytics. v3 (Nov 2025) dropped MySQL, so Postgres only. v3.1 added Boards and Session Replay, v3.2 heatmaps, v3.3 TOTP 2FA, v3.4.0 released 2026-09-17. Full REST API but, per one review, no per-key tenant scoping. Uses isbot-style UA matching (weak against disguised bots). Light footprint (~200 MB per one comparison). Good for site-level stats, less so for per-creator dashboards.
- **Tekshiruv:** gh repo view + release check 2026-10-11

### 8. Plausible data policy (visitor counting method)

- URL: https://plausible.io/data-policy
- Unique visitors are counted by hash(daily_salt + website_domain + ip + user_agent); the salt is rotated and deleted every 24 hours; no cookies, cache or local storage are used. A directly reusable cookieless design for the own events table.
- **Tekshiruv:** WebFetched 2026-10-11

### 9. monperrus/crawler-user-agents

- URL: https://github.com/monperrus/crawler-user-agents
- Maintained JSON list of crawler/bot user-agent patterns. Use to exclude Telegram, WhatsApp, Facebook, Slack and search bots from view counts.
- **Tekshiruv:** gh repo view 2026-10-11

### 10. minio/minio (archived)

- URL: https://github.com/minio/minio
- Community edition archived read-only 2026-04-24 (maintenance mode since Dec 2025; admin UI features stripped from community build in 2025; README points to commercial AIStor). Do not build on it.
- **Tekshiruv:** gh repo view isArchived=true

### 11. kleisauke/net-vips (libvips for .NET)

- URL: https://github.com/kleisauke/net-vips
- libvips bindings. Streaming pipelines keep memory low, support WebP/AVIF/JPEG/PNG, shrink-on-load thumbnails. NetVips.Native ships Linux x64/arm64/musl binaries (8.18.5 on NuGet). Binding author's benchmark claims ~5x faster than ImageSharp (self-reported). libvips itself is LGPL-2.1.
- **Tekshiruv:** gh repo view + NuGet snippets

### 12. Pixabay Content License summary

- URL: https://pixabay.com/service/license-summary/
- Free use, attribution not required, modification allowed. Prohibits selling or distributing Content on a standalone basis, recognisable trademarks in commercial use, misleading uses. States only the full ToS is legally binding. Check whether a music library inside a SaaS counts as distribution.
- **Tekshiruv:** WebFetched 2026-10-11

### 13. Protection of Copyright in the Digital Environment in Uzbekistan (Grata)

- URL: https://gratanet.com/publications/protection-of-copyright-in-the-digital-environment-in-uzbekistan
- Law-firm overview of the 2006 Copyright Law (70-year term after 2021), takedown route via Cabinet Resolution 707 (2018), and absence of a dedicated intermediary regime. Criminal IP liability from Nov 2025 is reported by MSP Corporate (mspcorporate.com/news/2025/uzbekistan-ip-law-criminal-code-amendments-2025).
- **Tekshiruv:** Search snippets; lex.uz text not read

### 14. Invia.uz

- URL: https://invia.uz/
- Uzbek digital invitation seller. Classic 150,000 UZS, Premium 200,000 UZS one-time; add-ons RSVP 30,000, named guest links 3,000 per guest, guest wishes 20,000; link lives 2 months. Pricing anchor and lifecycle precedent.
- **Tekshiruv:** WebFetched 2026-10-11

### 15. sakeenah-wedding/template

- URL: https://github.com/sakeenah-wedding/template
- Multi-tenant wedding invitation platform: one deployment, unlimited weddings with isolated data, personalized guest links, attendance, real-time wishes, audio, countdown, digital envelope. Bun + React 19 + Vite + Hono + PostgreSQL, Cloudflare Workers. GitHub license field says 'other' while README says Apache 2.0. Good platform-architecture reference.
- **Tekshiruv:** README read via gh api 2026-10-11

### 16. Kamal + kamal-proxy

- URL: https://github.com/basecamp/kamal
- Docker deploy tool for plain VPSs with zero-downtime via kamal-proxy (health check GET /up each second, drains old container). ServiceStack documents using it for .NET 8 templates (docs.servicestack.net/kamal-deploy): set ASPNETCORE_FORWARDEDHEADERS_ENABLED=true, app port 8080, exclude /up from HTTPS redirect. Postgres can run as an accessory; bind it to localhost and keep off-host backups.
- **Tekshiruv:** gh repo view 2026-10-11; kamal-proxy 1,110 stars MIT

### 17. pgBackRest / WAL-G / restic / rclone

- URL: https://github.com/pgbackrest/pgbackrest
- Backup toolchain: pgBackRest (4,429 stars) and WAL-G (4,301 stars, github.com/wal-g/wal-g) for Postgres base backups plus WAL archiving to S3-compatible storage (both show license 'other' on GitHub); restic (36,520 stars, BSD-2, github.com/restic/restic) for the uploads directory; rclone (60,247 stars, MIT, github.com/rclone/rclone) for off-site sync.
- **Tekshiruv:** gh repo view 2026-10-11

### 18. Uptime Kuma

- URL: https://github.com/louislam/uptime-kuma
- Self-hosted uptime/status monitoring with Telegram notifications. Run it on a different host than the app, or use an external monitor, so it can alert when the VPS is down.
- **Tekshiruv:** gh repo view 2026-10-11

### 19. gitleaks

- URL: https://github.com/gitleaks/gitleaks
- Secret scanner for git history and pre-commit hooks. Run before making the repo public. TruffleHog (28,427 stars, AGPL-3.0) and Trivy (38,353 stars, Apache-2.0) cover verified-secret detection and container/dependency scanning.
- **Tekshiruv:** gh repo view 2026-10-11

### 20. FOSSA: MIT vs AGPL-3.0 compatibility

- URL: https://fossa.com/resources/license-compliance-tools/license-compatibility-checker/mit-vs-agpl-3-0/
- AGPL-3.0 requires network users to be offered source of modified versions and a combined work with AGPL code must stay copyleft; MIT code can be included in an AGPL project. Vendor-authored; not legal advice. See also fsl.software for the Functional Source License alternative (source-available, converts to Apache/MIT after 2 years).
- **Tekshiruv:** Search summaries

### 21. Telegram Gateway (verification codes via Telegram)

- URL: https://core.telegram.org/gateway
- Paid API that sends verification codes through Telegram instead of SMS. The page lists about $0.01 per code and free test messages to your own number. The ToS says fees accrue at dispatch and prices may vary by country, which conflicts with the marketing page's refund claim. No Uzbekistan-specific info was found, so test +998 numbers with checkSendAbility (it can bill).
- **Tekshiruv:** WebFetched 2026-10-11; country coverage not confirmed

### 22. Telegram Mini Apps (Web Apps) docs

- URL: https://core.telegram.org/bots/webapps
- Bot API 10.1 (2026-06-11) is the latest entry. A server validates initData by deriving a secret via HMAC-SHA256 with the key 'WebAppData' over the bot token, then HMAC-SHA256 of the sorted data-check-string, and checks auth_date. The user object carries id, name, username, language_code and photo_url. Mini Apps are not documented as a login mechanism, so any login flow is your own design. Could later offer the builder as a Telegram Mini App.
- **Tekshiruv:** WebFetched 2026-10-11 (first 100k of 113k chars)

### 23. ASP.NET Core Identity passkeys (.NET 10) - Microsoft Learn

- URL: https://learn.microsoft.com/en-us/aspnet/core/security/authentication/passkeys
- Built-in passkey registration/authentication in ASP.NET Core Identity on .NET 10 (IdentityPasskeyOptions, SignInManager.PasskeySignInAsync, IUserPasskeyStore). Scope is authentication only. Andrew Lock notes a password is still required first in early previews.
- **Tekshiruv:** Search snippet only

### 24. Auth0 community: Account takeover using 'Log In with Google'

- URL: https://community.auth0.com/t/account-takeover-using-log-in-with-google/48208
- Describes the pre-registration takeover where an attacker creates a password account with the victim's email, then the victim later signs in with Google.
- **Tekshiruv:** Search snippet only

### 25. Tamper-evident audit trails in PostgreSQL (AppMaster)

- URL: https://appmaster.io/blog/tamper-evident-audit-trails-postgresql
- Hash-chained audit rows in Postgres, verification pass, per-tenant chains. Pair with REVOKE UPDATE/DELETE/TRUNCATE and BEFORE triggers that raise exceptions. Caveat: a DBA can recompute the chain, so anchor the head off-box.
- **Tekshiruv:** Search snippet only

### 26. thepirat000/Audit.NET

- URL: https://github.com/thepirat000/Audit.NET
- Extensible .NET auditing framework that can capture operations and EF changes. Could automate before/after diffs, but a hand-rolled SaveChanges interceptor writing audit_events gives tighter control over action names, impersonation and outcomes.
- **Tekshiruv:** gh repo view 2026-10-11

### 27. Plausible Analytics (CE)

- URL: https://github.com/plausible/analytics
- Privacy-first analytics, AGPL-3.0. Community Edition repo (plausible/community-edition, 2,893 stars, shows MIT license on GitHub) lists v3.2.1, needs Docker Compose, ClickHouse (SSE4.2/NEON CPU) and about 2 GB RAM. Supports shared-link iframe embedding. Whether the Stats API is available in CE conflicts between sources. AGPL and ClickHouse are heavy for this project.
- **Tekshiruv:** gh repo view + CE README WebFetch 2026-10-11

### 28. totpero/DeviceDetector.NET

- URL: https://github.com/totpero/DeviceDetector.NET
- C# port of Matomo's device-detector (parses UA into device type, OS, browser, bot flag). Matomo's original is LGPL-3.0. Use for the device/browser split on the invitation dashboard.
- **Tekshiruv:** gh search 2026-10-11

### 29. ai/nanoid

- URL: https://github.com/ai/nanoid
- URL-friendly secure ID generator with custom alphabets. For .NET there is codeyu/nanoid-net (565 stars, MIT, last push 2025-12-09), but .NET 8+ RandomNumberGenerator.GetString may remove the dependency (from memory; verify).
- **Tekshiruv:** gh repo view 2026-10-11

### 30. shouldbee/reserved-usernames

- URL: https://github.com/shouldbee/reserved-usernames
- 590+ reserved names that collide with URL paths, in JSON/CSV/SQL/text. Seed list for the reserved-slug table; extend with your routes and static file names.
- **Tekshiruv:** gh repo view (stars cut off in output)

### 31. RustFS

- URL: https://github.com/rustfs/rustfs
- Apache-2.0 S3-compatible object store in Rust. 1.0 GA in September 2026 (beta April, RC August); 1.0.1 released 2026-10-03. Some edge features (Object Lock, certain encryption modes) had gaps before GA. Closest single-node MinIO replacement.
- **Tekshiruv:** gh api releases 2026-10-11; GA per linuxiac.com/rustfs-1-0-s3-compatible-object-storage-reaches-ga/

### 32. SeaweedFS

- URL: https://github.com/seaweedfs/seaweedfs
- Apache-2.0 distributed storage with S3, filer, WebDAV; around since 2012. More moving parts (master, volume, optional filer). Release 4.48 on 2026-09-28.
- **Tekshiruv:** gh api releases 2026-10-11

### 33. Cloudflare R2 pricing (third-party summary)

- URL: https://filebase.com/blog/cloudflare-r2-pricing-costs-savings-and-alternatives-in-2026/
- Reports R2 free tier of 10 GB-month, 1M Class A and 10M Class B ops, $0.015/GB-month Standard, zero egress. Source is a competitor; a cost-bench page disagrees on the free tier. Confirm on Cloudflare's own pricing page. Also weigh data-law questions for user data stored abroad.
- **Tekshiruv:** Search snippet; Cloudflare's page not opened

### 34. SixLabors/ImageSharp

- URL: https://github.com/SixLabors/ImageSharp
- Managed .NET image library. Six Labors Split License v1.0 (June 2022): Apache-2.0 if used in software under an Open Source/Source Available license, as a transitive dependency, by for-profit under $1M revenue, or by non-profits; otherwise a commercial license. A documented Umbraco-middleware case showed ~60 MB per 4000x3000 to 300x300 thumbnail and OOM kills at concurrency. AVIF support was not confirmed.
- **Tekshiruv:** LICENSE read via gh api 2026-10-11

### 35. Click Merchant/Shop API docs

- URL: https://docs.click.uz/en/
- Official Click docs: Shop API (Prepare/Complete callbacks, MD5), Merchant API (invoices, status, card tokens, reversal), payment links with card_type uzcard/humo, Click Pass, fiscalization. A third party says there is no public sandbox.
- **Tekshiruv:** Search snippet

### 36. Payme Business (merchant) and Subscribe API docs

- URL: https://developer.help.paycom.uz/protokol-subscribe-api
- Payme's developer docs: Merchant API (JSON-RPC 2.0 callbacks), Subscribe API (card tokenization, SMS verification, receipts), amounts in tiyin. Payme Business page (business.payme.uz) shows 2% for E-commerce cashboxes, 1.5% general, 1% Payme GO/on-site, with promos; confirm in contract. Subscribe API must be enabled per cashbox.
- **Tekshiruv:** Search snippets

### 37. ubranch/uzbekistan-payment-skills

- URL: https://github.com/ubranch/uzbekistan-payment-skills
- Agent skills documenting Payme and Click merchant/subscribe/shop APIs, fiscalization and testing, for use with Claude Code and similar tools. Claims official docs were checked 2026-10-05 (self-reported). Tiny but potentially useful for AI-assisted implementation later.
- **Tekshiruv:** gh repo view 2026-10-11

### 38. Taklifnomachi.uz

- URL: https://taklifnomachi.uz/uz
- Site-invitation service: couple names, date, venue, map, countdown, music, RSVP. Standard 199,000 UZS, Premium 349,000 UZS, advertises 24h turnaround; content collected via Telegram.
- **Tekshiruv:** Search snippet

### 39. Momento.uz

- URL: https://www.momento.uz/
- 100+ designs, 200,000 so'm per electronic invitation incl. one Instagram story, languages RU/EN/UZ (Latin and Cyrillic), ready-made music tracks or suggest your own, QR for paper invites. Hand-made service rather than self-serve constructor.
- **Tekshiruv:** WebFetched 2026-10-11

### 40. Taklifiy.uz

- URL: https://taklifiy.uz/
- Marketplace for digital invitations; online invitations advertised as free, paid items via coin balance topped up with Payme; link plus QR output. Shows a free-tier competitor exists locally.
- **Tekshiruv:** WebFetched 2026-10-11

### 41. CrowdSec / fail2ban

- URL: https://github.com/crowdsecurity/crowdsec
- Host intrusion prevention. CrowdSec 15,141 stars, MIT, active 2026-10-09; fail2ban 18,777 stars (github.com/fail2ban/fail2ban). Pair with Nginx logs to ban abusive IPs.
- **Tekshiruv:** gh repo view 2026-10-11

### 42. Cloudflare Turnstile vs reCAPTCHA vs hCaptcha (pricing notes)

- URL: https://www.phpcaptcha.org/recaptcha-pricing
- Third-party pricing notes: reCAPTCHA free tier reportedly cut to 10,000 assessments/month in April 2026 (date disputed); Turnstile free with unlimited challenges per most sources (one source says 1M/month); hCaptcha free about 100K/month with visible challenges. Sources conflict, so verify before relying. Use for signup, RSVP and guestbook forms.
- **Tekshiruv:** Search summary; vendor pages not opened

### 43. Transactional email options

- URL: https://dupple.com/learn/best-transactional-email-services
- Free tiers per third-party comparisons: Brevo 300/day, Resend 3,000/month with 100/day cap, Amazon SES $0.10 per 1,000, Postmark 100/month free, Mailgun conflicting. Send verification and reset mail through a provider with SPF/DKIM/DMARC on your domain; MailKit (6,862 stars, MIT) is the .NET SMTP client; Postal (16,858 stars, MIT) is self-hosted but deliverability is on you.
- **Tekshiruv:** Search summary; prices as of mid-2026 per sources

### 44. Hangfire

- URL: https://github.com/HangfireIO/Hangfire
- Background job processing for .NET with Postgres storage option via community packages. Useful for image/audio processing, expiry and email jobs. GitHub shows license 'other' (the core is LGPL-3.0 from memory; verify). A plain BackgroundService with a Postgres job table is a lighter alternative.
- **Tekshiruv:** gh repo view 2026-10-11

### 45. .uz domain pricing (NiceNic listing)

- URL: https://domainoffer.net/tld/uz/nicenic
- Foreign registrar pricing for .uz is high: $107.99/year at NiceNic (July 2026), other registrars $84-$220. Sources disagree on residency requirements; WHOIS cannot be hidden; gambling and adult content are banned on .uz. Check local accredited registrars via cctld.uz for so'm prices, or choose a cheaper generic TLD.
- **Tekshiruv:** Search summary

### 46. Contabo data center locations (HostAdvice)

- URL: https://hostadvice.com/hosting-company/contabo-reviews/data-center-locations/
- Lists nine regions: two in Europe (Munich/Nuremberg), three US, Singapore, Japan, India, Sydney (counts vary between sources). No measured latency from Uzbekistan found; theoretical RTT to Germany is roughly 45-50 ms and to Singapore 55-60 ms before routing overhead (my estimate).
- **Tekshiruv:** Search summary

### 47. Telegram bug tracker: link preview failures

- URL: https://bugs.telegram.org/c/61650/28
- Anecdotal reports about missing link previews: crawler user agent contains 'TelegramBot (like TwitterBot)', IP ranges 149.154.160.0/20 and 91.108.4.0/22, one fix after replacing a 1 MB PNG with an 84 KB 1200x630 JPEG. No official size limit published.
- **Tekshiruv:** Search snippets; reports are anecdotal

### 48. DevSMS API docs (Eskiz-template OTP reseller)

- URL: https://devsms.uz/api/docs.php
- Third-party API whose 'universal_otp' type sends through Eskiz-approved templates (confirmation, password reset, registration, login). Company name goes through AI moderation and balance is charged even if rejected. Sample response shows total_cost 50 - illustrative only. Whether it serves non-legal-entity customers was not verified.
- **Tekshiruv:** Search snippet only

### 49. Play Mobile (SMS provider) - kun.uz advertorial

- URL: https://kun.uz/kr/news/2025/07/30/play-mobile-sms-xabarlari-biznes-uchun-qulay-va-samarali-vositadir
- Uzbek SMS operator, supported by uzbek/laravel-sms. No public per-SMS OTP price found. A related 2025 article says Play Mobile doubled its card-notification SMS price from 84.2 to 168.4 UZS on Mar 1, 2025. Get a written quote.
- **Tekshiruv:** Search snippet only

### 50. Nodirbek-Abdulaxadov/Messager.EskizUz

- URL: https://github.com/Nodirbek-Abdulaxadov/Messager.EskizUz
- .NET package for sending SMS via Eskiz. Tiny (10 stars) but shows the API is trivial to wrap; writing your own thin client behind an ISmsSender interface is probably safer.
- **Tekshiruv:** gh repo view 2026-10-11

### 51. AspNet.Security.OAuth.Providers (aspnet-contrib)

- URL: https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers
- Large set of OAuth providers for ASP.NET Core. A directory check found Vkontakte and Yandex but no Telegram provider, so Telegram needs the generic OIDC handler.
- **Tekshiruv:** gh api src listing 2026-10-11

### 52. passwordless-lib/fido2-net-lib

- URL: https://github.com/passwordless-lib/fido2-net-lib
- FIDO2/WebAuthn library for .NET. Microsoft points to it for advanced features such as attestation that Identity's passkeys don't cover. Useful for admin/super-admin hardware-key 2FA.
- **Tekshiruv:** gh repo view 2026-10-11

### 53. OpenIddict

- URL: https://github.com/openiddict/openiddict-core
- OAuth2/OIDC server stack for .NET. Not needed unless you want to become an identity provider or issue tokens to third-party apps. Cookie auth (same site) or JWT with refresh in an httpOnly cookie is enough for a first-party SPA.
- **Tekshiruv:** gh repo view 2026-10-11

### 54. omrilotan/isbot

- URL: https://github.com/omrilotan/isbot
- JS bot detector (used by Umami). Handy for a Node pre-render step; for .NET prefer the crawler list above or DeviceDetector.NET.
- **Tekshiruv:** gh repo view 2026-10-11

### 55. sqids/sqids-dotnet

- URL: https://github.com/sqids/sqids-dotnet
- Encodes integers into short, URL-safe IDs. Deterministic and reversible, so not suitable as unguessable slugs; useful only to mask sequential internal IDs.
- **Tekshiruv:** gh repo view 2026-10-11

### 56. marteinn/The-Big-Username-Blocklist

- URL: https://github.com/marteinn/The-Big-Username-Blocklist
- Opinionated blocklist of unwanted usernames/slugs. Last push 2021, so use as a seed only.
- **Tekshiruv:** gh repo view 2026-10-11

### 57. LDNOOBW bad-words lists

- URL: https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words
- Multilingual bad-word lists (CC-BY-4.0). Coverage of Uzbek and Russian transliteration was not verified; plan to maintain your own uz/ru/en list plus homoglyph normalization.
- **Tekshiruv:** gh repo view 2026-10-11; language coverage unverified

### 58. RustFS vs SeaweedFS vs Garage comparison

- URL: https://blog.elest.io/rustfs-vs-seaweedfs-vs-garage-which-minio-alternative-should-you-pick/
- Third-party comparison. Garage is AGPL, Rust, replication only (no erasure coding or lifecycle), lacks bucket policies/ACLs/versioning in the compatibility table; best for multi-site small clusters. Garage's own repo URL was not verified.
- **Tekshiruv:** Search summary only

### 59. imgproxy

- URL: https://github.com/imgproxy/imgproxy
- Standalone on-the-fly image resizing/conversion server (libvips-based). An alternative to in-app processing, with signed URLs for safety.
- **Tekshiruv:** gh repo view 2026-10-11

### 60. Uzum Bank developer portal

- URL: https://developer.uzumbank.uz/en/
- Checkout (website/app/bot payment forms with card binding, refunds, fiscalization), Merchant API, FastPay QR, Dynamic QR. Onboarding via merchants.uzumbank.uz.
- **Tekshiruv:** Search snippet

### 61. bek-shoyatbek/payme-uzum-click-integration-example

- URL: https://github.com/bek-shoyatbek/payme-uzum-click-integration-example
- Example repo for Payme, Uzum and Click Shop API integration. Stats and language not checked; treat as reference only.
- **Tekshiruv:** Search snippet only

### 62. E-taklif.uz

- URL: https://e-taklif.uz/
- Claims ~500 free and paid templates, prices from 95,000 so'm, creation in minutes.
- **Tekshiruv:** Search snippet

### 63. dewanakl/undangan-api

- URL: https://github.com/dewanakl/undangan-api
- API backend for the Ulems digital invitation product (PHP, Docker). Postman collection for API spec. Low relevance beyond seeing how a guest-comment API is shaped.
- **Tekshiruv:** gh repo view 2026-10-11

### 64. Coolify / Dokploy (self-hosted PaaS)

- URL: https://github.com/coollabsio/coolify
- Self-hosted Heroku-like panels with UI deploys, Git integration and backups. Coolify 62,858 stars, Apache-2.0, last push 2026-10-11. Dokploy (github.com/Dokploy/dokploy) 37,752 stars, license 'other'. Convenient but adds another privileged service to a one-VPS stack that holds user data.
- **Tekshiruv:** gh repo view 2026-10-11

### 65. Casbin.NET / OpenFGA / Lago / Flagsmith (considered, probably overkill)

- URL: https://github.com/apache/casbin-Casbin.NET
- Authorization and entitlement/billing infrastructure: Casbin.NET 1,337 stars Apache-2.0; OpenFGA 5,950 stars Apache-2.0; Lago billing 10,671 stars AGPL-3.0; Flagsmith 6,593 stars BSD-3. ASP.NET Core policy-based authorization with owner-or-admin resource handlers plus a plans/entitlements table is enough for 3 roles and plan limits.
- **Tekshiruv:** gh repo view 2026-10-11

## Tadqiqot metodikasi (agent izohi)

Verified directly this session: Telegram OIDC docs (WebFetch of core.telegram.org/bots/telegram-login), Telegram Gateway page, Telegram Mini Apps page (first 100k of 113k chars), Eskiz SMS page, Plausible data policy, Plausible CE README (v3.2.1, 2 GB RAM, SSE4.2/NEON), Microsoft .NET support policy table, Pixabay license summary, and the local competitor pages for Invia, Momento and Taklifiy. GitHub numbers (stars, license, last push, latest release, archived flag) came from gh repo view / gh api on 2026-10-11 and the ImageSharp LICENSE text was read via gh api. Slug collision and guessing math was computed locally with Python. Taken from search snippets or summaries only, so treat as less certain: Payme/Click/Uzum details, Payme Business fee percentages, Eskiz/DevSMS OTP details, Cloudflare R2 pricing, Turnstile/reCAPTCHA/hCaptcha pricing, transactional email free tiers, .uz domain prices, Contabo locations, Uzbek data-localization and copyright summaries (law-firm and news pages, not lex.uz), and the Umami/Plausible comparison claims (including whether Plausible CE exposes the Stats API). Not verified: PlayMobile's price, DevSMS availability to individuals, Garage's repo URL, whether LDNOOBW covers Uzbek, Telegram's official link-preview/OG requirements (only anecdotal bug-tracker reports), and whether .NET 8's RandomNumberGenerator.GetString suits the slug use (from memory). The session limit was reached before I could fetch the MDN autoplay guide and ffmpeg licensing, so the autoplay-gesture advice and any ffmpeg LGPL/GPL build-license caveat are general knowledge, not checked this session. GitHub's 'other' license field for pgBackRest, WAL-G, Hangfire, Sentry self-hosted and fail2ban was not resolved. A search for dedicated platform-style invitation repos found mostly tiny or unlicensed projects, and the only notable one was sakeenah-wedding/template. No files were created or modified and no servers or clones were used, as instructed.
