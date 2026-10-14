# Konstruktor texnologiyasi

> Xom tadqiqot natijasi (inglizcha), 2026-10-11. Manba: tadqiqot agenti "constructor-tech". Agent faktlarni o'zi gh/npm/WebFetch orqali qisman tekshirgan; alohida mustaqil tekshiruv (verify) bosqichi limit sababli bajarilmagan. Muhim qarorlardan oldin linklarni qayta tekshirish tavsiya etiladi.

## Asosiy xulosalar

- No Vue-native, actively maintained, embeddable page-builder framework exists in 2026. Puck (13.4k stars, MIT, v0.23.0, pre-1.0) is React-only; Craft.js (8.7k, last push 2025-02-14) is React-only and stale; Easyblocks (581 stars, AGPL-3.0, last push 2024-08-15) is React-only and stale; Builder.io and Unlayer are hosted; the Vue port of Craft.js (@v-craft3/core 0.4.0) was last published in 2022. For a Vue 3 developer the realistic route is a thin custom editor. The invitation domain is narrow (about 15 section types), so this is much smaller than building a general page builder.
- GrapesJS (26.3k stars, BSD-3-Clause, v0.23.6 released 2026-08-26, active) is the only mature framework-agnostic option, but it is the wrong abstraction here. It edits free-form HTML/CSS, so non-technical users can break responsiveness. It stores HTML/CSS, so template switching is not lossless. Binding to structured data (RSVP, countdown, music, guest name) needs custom components anyway. Its UI is desktop-first and arbitrary HTML is an XSS surface. The newer Studio SDK is commercial (license key, pricing unclear). Use it only if the owner wants a free-form 'advanced mode', which I do not recommend.
- Recommended architecture is a schema-driven block/section editor. One JSON document is rendered by the same Vue renderer package in the editor canvas and on the public page. Model it on three references: Shopify's section schema (settings, blocks, presets, limits), Puck's component-config + fields model, and Easyblocks' 'no-code components' philosophy (developers constrain; users never touch HTML/CSS). Sections are Vue components registered with defineSection({type, variants, fields, styleOptions, defaults, limit, migrate}); the inspector UI is generated from `fields`.
- Separate FACTS from PRESENTATION in the document. `event` holds the structured data (celebrants, parents, parts with datetime/venue, contacts, RSVP rules). `theme` + `sections[]` hold the design. Section text defaults to whitelisted bindings such as {event.title}. Switching templates then never loses the user's data, a wizard can fill the whole invitation in about 3 minutes, and the same facts can drive the countdown, schedule, venue, OG tags and calendar (.ics). Keep bindings to a small whitelist resolved at render time with no scripting.
- Responsiveness must be guaranteed by construction, not by user diligence. Use flow layouts with discrete variants and step-based controls (padding sm/md/lg, size steps, alignment) instead of free pixel values. Write renderer CSS with container queries and cq units (container-type: inline-size, @container, cqw/cqi) rather than viewport @media queries. Then the editor's device toggle (360/390/768/1280) works by resizing a wrapper div with no iframe, and the same code is responsive on real devices. Caveat: vh/dvh and position:fixed still refer to the real viewport inside the frame, so hero heights need container-based sizing. Container queries shipped in Chrome 105, Safari 16 and Firefox 110 (general knowledge, not re-confirmed on the fetched MDN page); older Android WebViews may lack them.
- Free-canvas editors (Konva 10.7.1 MIT, Fabric.js 7.4.0 MIT, Polotno paid SDK on Konva, tldraw license-key SDK) give Canva-like freedom but absolute positions do not reflow. Canva's own help documents that on its mobile view overlapping elements shrink and ungrouped elements drift apart. Wix Studio solves it with per-breakpoint design (desktop 1001+, tablet 751-1000, mobile 320-750, edits cascading downward) and a large engineering investment. Free canvas is therefore a poor default for a solo developer who also needs fully responsive output on every phone.
- Hybrid answer: a 'constrained freedom ladder'. L1 wizard + template. L2 theme (palette/font preset plus 'pick one accent colour' auto-palette). L3 section reorder/toggle/variants/fields. L4 'Custom section' = a vertical stack of blocks (heading, text, image, button, divider, spacer, 2-column, video) which gives most of the perceived 'full control' while staying fluid. L5 (v2) 'Poster section': a fixed-aspect-ratio artboard with anchored layers (stickers, frames, florals) positioned in % and scaled uniformly with cqw, with fit-to-box text. Poster layers should be plain DOM (not canvas) so editor and public page render identically. Konva/Fabric are only useful later for image/Story export, not for the page itself.
- Uzbek typography is a real constraint and I verified it by parsing the font files' cmap tables (Fontsource woff files, 2026-10-11). Full coverage of the Uzbek Latin okina (U+02BB) and the Cyrillic letters ў қ ғ ҳ exists in: Cormorant Garamond, Montserrat, Lora, EB Garamond, Noto Serif, Noto Sans, Inter. The popular wedding script Great Vibes has ў but lacks қ ғ ҳ. Playfair Display, Jost, Marck Script, Tenor Sans, Amatic SC and Oranienbaum lack қ ғ ҳ. Dancing Script has no Cyrillic at all. Pacifico, Caveat, Bad Script, Forum and Kurale cover қ ғ ҳ ў but lack U+02BB. Hence a curated font registry with per-font coverage flags, editor warnings or auto-fallback, and input normalization of o'/g' to oʻ/gʻ is needed. Do not expose all Google Fonts.
- Background music must be designed around autoplay policy. Browsers block audible playback started without user activation (MDN autoplay guide); play() rejects with NotAllowedError. The standard solution is a 'cover / envelope' gate whose tap both opens the invitation and starts the audio (weddingly-builder does exactly this), plus a floating play/pause control, preload='none', and graceful handling of the rejected promise. Music is a document-level object (source library|upload, track/asset id, startAt, volume, loop), not a section. Library tracks need CC0/royalty-free licenses recorded as metadata; user uploads need size caps, transcoding and a takedown policy.
- Text editing UX should differ by device. Desktop: in-place editing with contenteditable='plaintext-only' (paste strips formatting; verify per-browser support for that value) wrapped in an <EditableText> component that is a plain element in public mode. Mobile: tapping a text opens a bottom-sheet with an input (inline contenteditable inside a scaled preview with the on-screen keyboard is fragile on iOS and I recommend testing it before relying on it). Reserve Tiptap (MIT, v3.31.4, official Vue 3 bindings; drag-handle etc. now open-source) for 2-3 long-text fields, store ProseMirror JSON (not HTML) and render through a whitelisting renderer. Never allow raw HTML.
- State management: documents are small (tens of KB), so immutable snapshots are enough. Use a Pinia store with immer (structural sharing makes snapshots nearly free), commit history at semantic boundaries (coalesce keystrokes), cap at about 100 entries. VueUse useRefHistory also works but with deep:true clones every record, so prefer manual commits. Autosave: debounce 1-2 s, flush on pagehide/visibilitychange, IndexedDB crash buffer (idb-keyval), optimistic concurrency via a `revision` + If-Match (409 returns the server copy), a visible 'Saved' status. Draft vs published: published = immutable version row plus a pointer; show an 'unpublished changes' badge; keep the last N autosave versions plus all publish versions.
- Link previews: the public page's initial HTML must contain title/OG tags. Meta documents that WhatsApp's crawler does a plain GET, needs og:title/og:description/og:url in the first 300 KB of HTML, and og:image absolute, under 600 KB, at least 300 px wide, aspect ratio at most 4:1. Telegram does not document its crawler's JS behaviour, so assume none. Telegram is the dominant channel in Uzbekistan (70% of Uzbeks prefer it per a December 2023 CAB survey) and opens links in its built-in browser, so test there. A pure Vue SPA is therefore not enough: the .NET host should inject OG tags and preloaded JSON into the shell, or the publish step should prerender static HTML. Static prerender also protects the VPS when a link is blasted to hundreds of guests at once.
- Keep the public bundle separate and tiny. Use a dedicated Vite entry (apps/public) that imports only packages/renderer + packages/schema, with no Element Plus, no editor code and lazy-loaded section chunks. Self-host subsetted woff2 fonts (latin + cyrillic + cyrillic-ext only), WebP/AVIF images with srcset, and set a budget (for example JS at or under 150 KB gzip, LCP under 2.5 s on 4G). These are targets I suggest, not measured numbers. Guests often open links on mid/low-end phones inside in-app browsers.
- Library/licence hygiene matters because the repo goes public. Avoid AGPL or proprietary components in the core: Easyblocks, Webstudio and Silex are AGPL-3.0; Polotno and tldraw need paid licenses; Unlayer's free tier shows its logo and the first paid tier is reported at $250/month; Builder.io is hosted. GSAP is free but under a proprietary 'no charge' license that bars tools letting users build visual animations without code that compete with Webflow, and an invitation constructor with animation toggles sits near that line, so prefer CSS plus Motion for Vue (MIT). ImageSharp is under a split license (free under $1M revenue as a direct dependency; v4 reportedly needs a license file), so consider NetVips/SkiaSharp/Magick.NET for server-side image processing. Fonts (OFL) are fine; template artwork must be own or CC0 or it cannot live in a public repo.
- UI stack decision. Element Plus (27.8k stars, MIT, v2.14.7) is fast for super-admin tables, but its admin look will not give a consumer-grade mobile editor. Reka UI (6.9k stars, MIT, headless and accessible) with shadcn-vue (10.7k, MIT) gives full visual control. Its Drawer is built on vaul-vue (bottom sheet with drag-to-dismiss and snap points) and is well known to AI coding tools. Recommended split: Tailwind 4 + Reka UI/shadcn-vue for editor, user dashboard and landing, and Element Plus only for the lazy-loaded super-admin area, never in the public bundle. The owner must decide whether that polish is worth the extra learning cost.

## Tavsiyalar

- ARCHITECTURE DECISION: build a custom schema-driven section editor in Vue 3 (not GrapesJS, not a React library). Use a pnpm monorepo: packages/schema (Zod schemas, types, migrations, binding resolver, section registry metadata), packages/renderer (Vue section components + CSS on container queries, no UI-kit dependencies, SSR-safe), packages/templates (preset JSON + demo content + auto-generated thumbnails), apps/web (marketing, auth, user dashboard, editor, super-admin), apps/public (tiny entry that mounts the renderer), and a .NET 8 API. This lets the brother's wedding go live through the same pipeline as every future invitation.
- DOCUMENT MODEL v1 (sketch). { schema:1, kind:'nikoh'|'fotiha'|'qiz_oshi'|'beshik'|'sunnat'|'muchal'|'yubiley'|'birthday'|'custom', locale:'uz-Latn'|'uz-Cyrl'|'ru'|'en', event:{ title, people:[{role,name,parents}], parts:[{id,label,start,tz:'Asia/Tashkent',venue:{name,address,geo,links:{google,yandex,twogis}}}], contacts:[{label,phone}], rsvp:{enabled,deadline,maxGuests,fields} }, theme:{ preset, colors:{bg,surface,text,muted,primary,onPrimary}, fonts:{display,script,body}, scale:{type,space,radius}, motion:'off|gentle|lively', ornament }, cover:{style:'envelope|curtain|none', buttonText}, music:{source:'library|upload', trackId|assetId, startAt, volume, loop}, sections:[{ id, type, variant, visible, props:{...}, style:{ bg:{kind,color|assetId,overlay}, pad:'sm|md|lg', align, anim, tone }, blocks?:[{id,type,props}] }], seo:{ogTitle,ogDescription,ogImageAssetId} }. Text props default to whitelisted bindings such as '{event.title}', '{event.parts[0].start|date}', '{guest}'. Slug, owner, plan, status, revision and template id live in DB columns, not in the document. Cap depth at section to block, document size at about 256 KB, at most 40 sections, and validate asset ownership server-side.
- SECTION REGISTRY: defineSection({ type, label{uz,ru,en}, icon, category, limit, variants[], fields[], styleOptions[], defaults, presets[], component: () => import(...), migrate:{N:fn} }). About 12 field types suffice (text, textarea, richtext-lite, number, select, switch, color-token, font-role, image (asset + focal point + alt), date, time, location, list/repeater, link). The inspector, the 'add section' picker (with live preset thumbnails) and server validation derive from this one definition, as in Shopify and Puck.
- V1 SECTION CATALOG (prioritise by the brother's wedding): cover/envelope gate (starts music), hero, celebrants and families, invitation text, countdown, programme/schedule with multiple parts (nikoh, ziyofat etc.), venue(s) with Google/Yandex/2GIS buttons, gallery (grid or slider plus lightbox), video (YouTube facade), RSVP, dress code/notes, contacts (tap-to-call/Telegram), share and add-to-calendar (.ics), footer, plus the 'Custom section' block stack (heading, text, image, button, divider, spacer, 2-column, video) as the escape hatch. Defer guestbook and gift/card details.
- RESPONSIVENESS RULES in the renderer: (1) container-type:inline-size on the invitation root and @container/cq units instead of @media, so the editor's device toggle is just a width wrapper (360/390/430/768/1280) with no iframe; add an iframe/real-tab 'full fidelity' preview as a fallback. (2) Fluid type and spacing via clamp() and cqw, with the user choosing discrete steps only. (3) Image slots with fixed aspect ratios plus a stored focal point (object-position). (4) text-wrap:balance, hyphenation off for names, min/max line lengths. (5) Desktop v1: centred mobile-width column with a decorative backdrop (consistent and cheap); wide variants per section later. (6) No horizontal overflow: add a Playwright assertion that scrollWidth <= innerWidth at 320/360/390/430/768/1024/1280/1920 for every template, plus long-text fuzz (very long names, Cyrillic) and screenshot diffs. Reuse the same screenshots as gallery thumbnails.
- EDITOR UX SPEC. Desktop: three panes (section outline with drag handles | live canvas with device toggle | context inspector), inline text editing, keyboard shortcuts, undo/redo. Mobile: full-screen live preview + bottom tab bar (Sections | Style | Music | Preview | Publish) + bottom sheets for every edit (snap points, drag-to-dismiss, wrapped behind your own BottomSheet component), 44 px targets, visualViewport handling so the keyboard never covers the field, reorder via handle plus up/down buttons. Onboarding wizard: ceremony kind, template, facts (names, date, venue), photos, music, publish; aim for a beautiful result in under 3 minutes. Always visible: save status chip, 'Preview on my phone' QR (qrcode lib) to a tokenised draft preview URL, 'unpublished changes' badge, one-tap publish and share (Telegram, WhatsApp, copy link).
- THEME SYSTEM: tokens exposed as CSS variables on the renderer root. Ship 10-12 hand-designed presets (palette + font pair + ornament pack + motion level). Add 'pick one accent colour, derive the palette' using culori in OKLCH with automatic WCAG contrast checks and onPrimary flipping. Font registry limited to about 30 curated fonts, each with Uzbek coverage flags (okina U+02BB, ў қ ғ ҳ). When the invitation locale or text contains Cyrillic and a chosen script font lacks the glyphs, warn and offer a Cyrillic-complete pair (for example Cormorant Garamond + Montserrat). Self-host @fontsource woff2 with only latin/cyrillic/cyrillic-ext, preload the 1-2 critical fonts, font-display:swap. Normalise o'/g' to oʻ/gʻ on blur or with a one-click fix. Re-verify glyphs visually before shipping each preset.
- STATE AND PERSISTENCE: Pinia store holding an immer-managed document + selection + dirty flag + revision. Operations as small functions (addSection, moveSection, updateProps(path), applyTemplate(keepFacts), setTheme). History = immutable snapshots with semantic commits (coalesce typing for about 500 ms), capacity about 100. Autosave: debounce 1-2 s; PUT /api/invitations/{id}/draft with If-Match revision, 409 returns the server copy; flush on pagehide via fetch keepalive; IndexedDB buffer for flaky mobile networks. Tables: invitations(draft_doc jsonb, revision, published_version_id), invitation_versions(id, invitation_id, doc jsonb, kind autosave|publish, created_by, created_at) with retention (last 20 autosaves + all publishes). Publish = immutable snapshot + pointer swap; published docs must render forever, so keep migrations as pure functions applied at render and add golden-document tests.
- PUBLIC DELIVERY: Phase 1 (enough for the brother's wedding): .NET serves /{slug} by reading the Vite-built public index.html and injecting <title>, OG/Twitter tags, canonical, robots noindex and a preloaded JSON blob; response/output caching with ETag; reserved-slug list (app, admin, api, login, static, etc.); default OG image = server-generated 1200x630 crop of the hero photo. Phase 2: prerender static HTML on publish (vite-ssg or Nuxt 4) so nginx can serve guests even if the API is down and a link blast cannot overload the VPS. Serve user uploads from a separate cookie-less origin with nosniff, strip EXIF/GPS on upload, and run the editor/admin on its own subdomain with host-only cookies so an XSS on an invitation page cannot touch admin sessions. Add a CSP on the public origin. Support personal guest links (?to=Name or signed token) to fill {guest}.
- TEXT AND RICH-TEXT POLICY: no raw HTML anywhere. Plain strings with typed style tokens for 95% of text. <EditableText path=...> renders a plain element in public mode; in the editor it is contenteditable='plaintext-only' on desktop and a bottom-sheet input on touch devices, with max lengths and paste sanitising. Use Tiptap (StarterKit minimal: bold, italic, link) only for 2-3 long fields, stored as ProseMirror JSON and rendered by a whitelist renderer; link schemes limited to https/tel/mailto/tg; embeds limited to an allowlist (YouTube, Google/Yandex maps) via sandboxed iframes or click-to-load facades.
- MUSIC PIPELINE: cover gate tap starts audio (handle play() rejection by showing a visible play button); floating mute/play control; preload='none' until the gate is tapped to save guests' mobile data; library of 15-30 CC0/royalty-free tracks with license metadata and attribution page; user uploads limited to mp3/m4a at about 8-10 MB, transcoded server-side with ffmpeg to 96-128 kbps, served with HTTP Range by nginx, per-user quota, a copyright notice in the terms and a super-admin takedown switch. Optional trim UI with startAt only in v1.
- HYBRID FREEDOM ROADMAP: v1 = sections + variants + theme + Custom block-stack section (this already delivers 'edit everything'). v1.5 = per-section background/overlay/spacing/animation controls and decorative ornament stickers snapped to a 3x3 anchor grid with size steps. v2 = 'Poster section' (fixed-aspect artboard, layers positioned in % and scaled with cqw, fit-to-box text, DOM-based so editor equals public output) using pointer-event handles or Moveable (MIT, but last release Dec 2023). Konva/Fabric only if image/Story export is wanted. Do not adopt Polotno or tldraw.
- TEMPLATES: a template is preset JSON (theme, sections, demo facts in uz/ru, ceremony kinds, minPlan, thumbnail) kept in the repo and seeded into the DB; copy-on-create (no live link, so updating a template never changes existing invitations); applyTemplate(keepFacts) swaps theme and sections while keeping event data; super-admin 'save this invitation as template' and a JSON dev-mode editor for the owner. Use Claude/Gemini against the exported JSON Schema (structured output) to author new section variants and template JSON quickly, and later offer an end-user 'describe your event to get a first draft' feature.
- DELIVERY ORDER for time-to-brother's-wedding: (1) schema + renderer + 6-8 sections + 2 themes; (2) hand-author the brother's invitation as JSON and publish it through the real slug pipeline with OG tags, music gate, RSVP and countdown; (3) build the editor on top (outline, inspector, theme picker, autosave, publish); (4) user dashboards, super-admin, plans/vanity slugs; (5) template gallery and wizard. This dogfoods the renderer early and avoids a one-off hard-coded page.
- UI STACK: Tailwind 4 + Reka UI + shadcn-vue for the landing, editor and user dashboard; Element Plus only in the lazy-loaded super-admin routes (tables, filters, audit log). Never ship Element Plus in apps/public. Use vue-i18n (11.x) for the editor UI in uz/ru/en. Chosen dependencies: pinia, immer, zod, vue-draggable-plus, culori, embla-carousel-vue, qrcode, idb-keyval, motion-v or CSS, and DOMPurify only if needed. Avoid: GSAP, Polotno, tldraw, AGPL libs, and ImageSharp 4+ without a licence check (consider NetVips or SkiaSharp).
- QUALITY GATES in CI: Playwright screenshot + overflow tests at the breakpoint matrix for every template and section variant; axe-core accessibility checks; contrast checks on presets; Lighthouse budgets for the public page; a font-coverage test that fails when a preset's fonts lack glyphs for the demo content in uz-Latn and uz-Cyrl; schema fuzz and golden-document migration tests. Because implementation will be AI-assisted, these tests are the main guardrail against regressions.

## Xavflar

- Scope creep: the editor is the largest cost centre. Mitigate by renderer-first delivery, a fixed v1 section catalog, no free canvas in v1, and dogfooding with the brother's wedding before the editor exists.
- Responsiveness regressions and ugly user-made designs (low contrast, overlapping layers) damage the product's perceived quality. Mitigate with constrained controls, presets, contrast guards and a visual regression suite. A poster/free-layer mode raises this risk sharply.
- Uzbek glyph gaps: many popular script and display fonts lack қ ғ ҳ and/or U+02BB, causing mixed-font fallback (looks broken) in Uzbek Cyrillic or Latin text. Needs the coverage registry, warnings and visual checks.
- Browser and in-app-browser quirks: audio autoplay rules, iOS keyboard resizing, 100vh/dvh inside previews, backdrop-filter, and container-query support on older Android WebViews (queries shipped in Chrome 105, Safari 16, Firefox 110). Test inside the Telegram in-app browser and on real low-end phones.
- Security of user-generated content on your own domain: XSS via HTML/SVG/links/embeds, IDOR on asset ids, slug enumeration, RSVP spam and abuse, EXIF GPS leaks in guest photos. Mitigate with no-HTML policy, URL/embed allowlists, SVG upload ban or sanitisation, separate origins, CSP, rate limiting plus honeypot/Turnstile on RSVP, ownership checks.
- Copyright and content risk: copyrighted wedding music uploaded by users or bundled in the library; template artwork bought from stock sites cannot be committed to a public repo. Needs a takedown policy, CC0/own assets and recorded license metadata. Not legal advice.
- Licence traps: AGPL (Easyblocks, Webstudio, Silex), proprietary SDKs (Polotno, tldraw, Unlayer, Builder hosted, Tiptap Pro, GrapesJS Studio SDK), GSAP's no-code-animation-builder restriction, ImageSharp split license. Decide the project's own license (MIT vs AGPL vs source-available) early and audit dependencies.
- Dependency maturity: Puck is pre-1.0 (and React-only), vue-draggable-plus is 0.x, vaul-vue 0.4.1 was last published Mar 2025, Moveable's last release was Dec 2023, V-Craft is abandoned. Wrap third-party UI behind your own components so they can be replaced.
- Schema evolution debt: every published invitation must keep rendering after renderer changes. Without versioned schema, migrations and golden tests, old invitations will silently break.
- Traffic spikes on a single Contabo VPS when a link is sent to hundreds of guests at once, especially with large images and audio. Needs caching, image variants, preload='none' for audio, and static prerender in Phase 2.
- Link preview unreliability: Telegram caches previews and its crawler behaviour is undocumented; WhatsApp has strict image rules. Plan a refresh procedure (@WebpageBot) and a unique og:image URL per publish.
- Mobile editing is genuinely hard (virtual keyboard, small screens, dense inspector). Expect iteration; the inline-contenteditable-on-phone approach is unverified and should be prototyped before committing.
- Legal/data residency: guest and RSVP data hosted on a foreign VPS may be subject to Uzbekistan's personal-data law (localisation requirement). I did not verify this; the owner should get a quick legal check.
- AI-assisted implementation can produce plausible but inconsistent UI and code at this size. Counter with the shared Zod schema, strict TypeScript, tests and the CI gates above.

## Egasi uchun ochiq savollar

- How much freedom do end users really need? Are guided sections + theme + a 'Custom section' block stack acceptable for v1, or is Canva-style free dragging of every element a must-have (more cost, higher risk of broken layouts on phones)?
- Public invitation on desktop: is a centred phone-width column with a decorative backdrop acceptable (fast, consistent), or do you want genuinely wide desktop layouts for each template?
- Which devices will creators mainly use to edit: phone or laptop? This decides how much effort goes into the mobile bottom-sheet editor vs a desktop-first editor with mobile preview.
- UI library: are you willing to learn Tailwind + Reka UI/shadcn-vue for the editor and dashboard (more polish, more work), or should everything stay on Element Plus for speed?
- Which languages must invitations support (Uzbek Latin, Uzbek Cyrillic, Russian, English)? Should one invitation hold several languages with a guest-facing toggle, and which languages should the editor UI itself have?
- What exactly must the brother's wedding invitation include and by what date (RSVP, guest-personalised links, multiple parts such as nikoh and ziyofat, maps, live stream, gallery, music)? This sets the v1 cut line.
- Music policy: only a curated royalty-free library at first, or user uploads from day one? Size limit, quota per plan, and who handles copyright complaints?
- Slug rules: random format and length, vanity rules (minimum length, reserved and offensive words, ability to change later with redirects), and how 'special' status is granted (manual flag by you only, or paid plans later, and with which local payment provider)?
- Do you want guest-specific links with a bulk guest list import (name placeholders like {guest}) in v1 or later?
- Is adding a Node process (SSR/prerender) acceptable on the VPS, or must the stack stay .NET + static files only?
- Should free invitations carry a small 'made with <brand>' footer (growth vs polish, and relevant to the open-source licence story)?
- Which licence will the public repo use (MIT, AGPL-3.0, source-available), and will templates, artwork and sample music be open too? This constrains which dependencies and assets are allowed from today.
- Do users need to export an invitation as an image/PDF/Instagram Story, or is the link enough? (Export would justify adding Konva or a server-side screenshot service.)
- Are you comfortable with a fixed curated font and template catalog (about 30 fonts, no arbitrary Google Fonts or custom font upload), in exchange for guaranteed Uzbek glyph coverage and performance?
- Have you checked whether Uzbekistan's personal-data rules require guest/RSVP data to be stored on servers in Uzbekistan, given the Contabo VPS location?

## Topilgan manbalar (51 ta, foydalilik bo'yicha saralangan)

| # | Nomi | Turi | Foydalilik | Region | Stack | Litsenziya | ⭐ | Oxirgi faollik | Narx |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [Shopify Online Store 2.0 section schema](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema) | article | 5 |  |  |  |  |  |  |
| 2 | [Fontsource (self-hosted Google Fonts) with Uzbek coverage check](https://www.npmjs.com/package/@fontsource/cormorant-garamond) | library | 5 |  |  | OFL-1.1 (fonts) |  |  |  |
| 3 | [Puck (puckeditor)](https://github.com/puckeditor/puck) | repo | 4 |  | React/TypeScript | MIT | 13458 | pushed 2026-10-09; v0.23.0 released 2026-08-07 |  |
| 4 | [Tiptap](https://github.com/ueberdosis/tiptap) | library | 4 |  | TypeScript, ProseMirror, Vue 3 bindings | MIT | 38687 | pushed 2026-10-11; v3.31.4 released 2026-09-30 |  |
| 5 | [MDN: CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries) | article | 4 |  |  |  |  |  |  |
| 6 | [MDN: Autoplay guide](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay) | article | 4 |  |  |  |  |  |  |
| 7 | [immer](https://github.com/immerjs/immer) | library | 4 |  |  | MIT | 28985 | pushed 2026-10-02; v11.1.21 |  |
| 8 | [Zod](https://github.com/colinhacks/zod) | library | 4 |  |  | MIT | 44088 | pushed 2026-10-11 |  |
| 9 | [vue-draggable-plus](https://github.com/Alfred-Skyblue/vue-draggable-plus) | library | 4 |  |  | MIT | 4012 | pushed 2026-03-13; npm 0.6.1 on 2026-01-11 |  |
| 10 | [Reka UI](https://github.com/unovue/reka-ui) | library | 4 |  |  | MIT | 6864 | pushed 2026-10-11 |  |
| 11 | [shadcn-vue (Drawer built on vaul-vue)](https://github.com/unovue/shadcn-vue) | library | 4 |  |  | MIT | 10680 | pushed 2026-10-04; shadcn-vue 2.8.2 |  |
| 12 | [GrapesJS](https://github.com/GrapesJS/grapesjs) | repo | 3 |  | TypeScript, vanilla JS (framework-agnostic) | BSD-3-Clause (npm and LICENSE file; GitHub UI shows 'Other') | 26297 | pushed 2026-10-06; v0.23.6 released 2026-08-26 |  |
| 13 | [Easyblocks](https://github.com/easyblockshq/easyblocks) | repo | 3 |  | React/TypeScript | AGPL-3.0 | 581 | pushed 2024-08-15 |  |
| 14 | [Konva + vue-konva](https://github.com/konvajs/konva) | library | 3 |  | TypeScript | MIT (npm); GitHub shows 'Other' (KineticJS notice) | 14859 | pushed 2026-10-07; npm 10.7.1 on 2026-10-05 |  |
| 15 | [weddingly-builder ('The Evermore')](https://github.com/dannycahyo/weddingly-builder) | repo | 3 |  | Astro, React, Tailwind, Prisma | MIT | 23 | pushed 2025-12-28 |  |
| 16 | [Wix Studio: designing across breakpoints](https://support.wix.com/en/article/studio-editor-designing-across-breakpoints) | article | 3 |  |  |  |  |  |  |
| 17 | [Canva help: responsive website issues](https://www.canva.com/help/responsive-website-issues/) | article | 3 |  |  |  |  |  |  |
| 18 | [MDN: contenteditable](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/contenteditable) | article | 3 |  |  |  |  |  |  |
| 19 | [VueUse useRefHistory](https://vueuse.org/core/useRefHistory/) | library | 3 |  |  | MIT |  |  |  |
| 20 | [Element Plus](https://github.com/element-plus/element-plus) | library | 3 |  |  | MIT | 27797 | pushed 2026-10-11 |  |
| 21 | [Motion for Vue (motion-v)](https://github.com/motiondivision/motion-vue) | library | 3 |  |  | MIT | 2217 | pushed 2026-10-10 |  |
| 22 | [culori](https://github.com/Evercoder/culori) | library | 3 |  |  | MIT | 1238 | pushed 2026-07-02 |  |
| 23 | [DOMPurify](https://www.npmjs.com/package/dompurify) | library | 3 |  |  | MPL-2.0 OR Apache-2.0 |  |  |  |
| 24 | [JsonSchema.Net / NJsonSchema (NuGet)](https://www.nuget.org/packages/JsonSchema.Net) | library | 3 |  |  |  |  |  |  |
| 25 | [WhatsApp link preview requirements (Meta)](https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews/) | article | 3 |  |  |  |  |  |  |
| 26 | [CAB Barometer: messaging apps in Uzbekistan](https://ca-barometer.org/en/publications/which-messaging-apps-are-popular-in-uzbekistan-kyrgyzstan-and-kazakhstan) | article | 3 | Uzbekistan |  |  |  |  |  |
| 27 | [Maps in Uzbekistan: Yandex Maps and Google Maps](https://www.wmtips.com/technologies/maps/country/uz/) | article | 3 | Uzbekistan |  |  |  |  |  |
| 28 | [Nuxt 4 / vite-ssg / unhead (SSR and prerender options)](https://www.npmjs.com/package/vite-ssg) | library | 3 |  |  | MIT |  |  |  |
| 29 | [GrapesJS Studio SDK](https://grapesjs.com/blog/meet-studio-sdk) | product | 2 |  |  | Proprietary (license key) |  |  | Unclear; third-party snapshot: free Starter / $10 per month Pro / Enterprise on request (embedding SDK reportedly in Enterprise). Confirm on grapesjs.com/pricing. |
| 30 | [Craft.js](https://github.com/prevwong/craft.js) | repo | 2 |  | React/TypeScript | MIT | 8757 | pushed 2025-02-14 |  |
| 31 | [Editor.js](https://github.com/codex-team/editor.js) | library | 2 |  | TypeScript, framework-agnostic | Apache-2.0 | 31968 | pushed 2026-09-17 |  |
| 32 | [Tiptap: 'we are open-sourcing more of Tiptap'](https://tiptap.dev/blog/release-notes/were-open-sourcing-more-of-tiptap) | article | 2 |  |  |  |  |  |  |
| 33 | [Fabric.js](https://github.com/fabricjs/fabric.js) | library | 2 |  |  | MIT | 31463 | pushed 2026-10-11; npm 7.4.0 modified 2026-05-18 |  |
| 34 | [Polotno SDK](https://polotno.com/sdk/product/compare/polotno-sdk-vs-konvajs) | product | 2 |  |  | Proprietary |  |  | Conflicting third-party listings: $199-$249/month entry, $399-$899/month higher tier; confirm with vendor |
| 35 | [vue-fabric-editor (ikuaitu)](https://github.com/ikuaitu/vue-fabric-editor) | repo | 2 |  | Vue 3, TypeScript, fabric 5.3.0 | MIT | 7995 | pushed 2026-07-21 |  |
| 36 | [Webstudio](https://github.com/webstudio-is/webstudio) | repo | 2 |  |  | AGPL-3.0 | 9052 | pushed 2026-10-11 |  |
| 37 | [myissue-studio/vue-website-page-builder](https://github.com/myissue-studio/vue-website-page-builder) | repo | 2 |  | Vue 3, TypeScript, Vite, Tailwind | MIT | 116 | pushed 2026-09-23 |  |
| 38 | [@vue-dnd-kit/core](https://github.com/ZiZIGY/vue-dnd-kit) | library | 2 |  |  | MIT | 255 | pushed 2026-07-14 |  |
| 39 | [Vant (mobile Vue 3 UI)](https://github.com/youzan/vant) | library | 2 |  |  | MIT | 24388 | pushed 2026-10-10 |  |
| 40 | [GSAP Standard 'No Charge' License](https://gsap.com/community/standard-license/) | article | 2 |  |  | Proprietary 'no charge' (npm gsap 3.15.0) |  |  |  |
| 41 | [embla-carousel-vue / Swiper / PhotoSwipe](https://www.npmjs.com/package/embla-carousel-vue) | library | 2 |  |  | MIT |  |  |  |
| 42 | [cropperjs / vue-advanced-cropper](https://www.npmjs.com/package/cropperjs) | library | 2 |  |  | MIT |  |  |  |
| 43 | [idb-keyval](https://www.npmjs.com/package/idb-keyval) | library | 2 |  |  | Apache-2.0 |  |  |  |
| 44 | [Six Labors ImageSharp licensing](https://docs.sixlabors.com/articles/imagesharp) | article | 2 |  |  |  |  |  |  |
| 45 | [V-Craft / @v-craft3/core (Vue port of Craft.js)](https://www.npmjs.com/package/@v-craft3/core) | library | 1 |  | Vue 3 | MIT |  | npm last modified 2022-04-07 |  |
| 46 | [Builder.io (SDKs incl. @builder.io/sdk-vue)](https://github.com/BuilderIO/builder) | product | 1 |  |  | MIT (SDKs); hosted platform proprietary | 8863 | pushed 2026-10-09 | Free tier + paid tiers; sources conflict, see builder.io/pricing |
| 47 | [Unlayer (react-email-editor / vue-email-editor)](https://github.com/unlayer/vue-email-editor) | product | 1 |  |  | Wrapper repo has no declared license; editor is proprietary SaaS | 665 | vue wrapper pushed 2026-03-27 | Free (branded); Launch about $250/month per vendor article (Sept 2025) |
| 48 | [tldraw SDK](https://tldraw.dev/sdk-features/license-key) | product | 1 |  |  | Custom SDK license (key required in production) | 50841 |  |  |
| 49 | [Plasmic](https://github.com/plasmicapp/plasmic) | repo | 1 |  |  | MIT | 7087 | pushed 2026-10-09 |  |
| 50 | [Silex](https://github.com/silexlabs/Silex) | repo | 1 |  |  | AGPL-3.0 | 3000 | pushed 2026-10-09 |  |
| 51 | [Alibaba lowcode-engine](https://github.com/alibaba/lowcode-engine) | repo | 1 |  |  | MIT | 15875 | pushed 2025-03-10 |  |

## Manbalar tafsiloti

### 1. Shopify Online Store 2.0 section schema

- URL: https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema
- The best-documented real-world schema-driven section system: each section declares name, settings[], blocks[] (typed, with limits), max_blocks, presets[] (named default configurations shown in the 'add section' picker, with categories), limit, enabled_on/disabled_on and locales. Pages are JSON templates listing section instances. Directly mappable to the proposed defineSection registry, variant/preset picker and depth-2 (section to block) hierarchy.
- **Tekshiruv:** page fetched; JSON template storage details not on this page

### 2. Fontsource (self-hosted Google Fonts) with Uzbek coverage check

- URL: https://www.npmjs.com/package/@fontsource/cormorant-garamond
- Self-hostable woff/woff2 packages per font and subset (OFL-1.1). I parsed the cmap of the latin/cyrillic/cyrillic-ext woff files for 26 fonts and checked U+02BB, U+02BC, ў, қ, ғ, ҳ. Full coverage: Cormorant Garamond, Montserrat, Lora, EB Garamond, Noto Serif, Noto Sans, Inter. Great Vibes: ў only (no қ ғ ҳ). Pacifico/Caveat/Bad Script/Forum/Kurale: қ ғ ҳ ў yes, U+02BB no. Playfair Display, Jost, Marck Script, Tenor Sans, Amatic SC, Oranienbaum: no қ ғ ҳ. Dancing Script: Latin only. Visual checks are still needed.
- **Tekshiruv:** own cmap analysis via jsDelivr woff files on 2026-10-11 (format 4/12 cmaps; first available weight per subset)

### 3. Puck (puckeditor)

- URL: https://github.com/puckeditor/puck
- The closest conceptual match: open-source visual editor that outputs clean JSON from your own component config (fields map to props), with viewports (same-origin iframe simulating screen sizes), dynamic fields/props, categories, root config, permissions API for toggling features, data migration across versions, multi-column layouts and nested drop zones. React-only; no Vue port found. Package renamed from @measured/puck (0.20.2) to @puckeditor/core (0.23.0); still pre-1.0. Puck Cloud/AI are optional hosted add-ons.
- **Funksiyalar:** Component config + fields; Viewports/iframe preview; Permissions API; Data migration
- **Olish mumkin bo'lgan g'oyalar:** Config-driven component registry; Fields to inspector UI; Per-feature permissions (maps to plan tiers: free vs premium vs admin); JSON data with migrations
- **Tekshiruv:** gh repo view, gh api LICENSE and releases, npm view, docs page fetched. Exact data-model page could not be fetched (session limit).

### 4. Tiptap

- URL: https://github.com/ueberdosis/tiptap
- Headless rich-text editor on ProseMirror with official Vue 3 bindings (@tiptap/vue-3 3.31.4). Best choice for the few rich-text fields (programme text, personal message): bold/italic/link, JSON document output, bubble menus. Do not use it as the page builder. Tiptap 3 open-sourced several former Pro extensions (drag handle, emoji, math, file handling per release notes), but hosted collaboration, AI and version history stay on the paid Platform, and the Vue drag-handle docs still carry a stale 'Pro' label.
- **Olish mumkin bo'lgan g'oyalar:** Store rich text as JSON and render through a whitelist renderer; Bubble menu for inline formatting
- **Tekshiruv:** gh repo view, npm view; open-sourcing details from tiptap.dev blog via search summary

### 5. MDN: CSS container queries

- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries
- Reference for container-type, @container, and cq length units (cqw, cqh, cqi, cqb, cqmin, cqmax). Basis for a device-toggle preview without iframes and for scaling poster sections. Browser baseline status should be checked on the MDN compatibility table.
- **Tekshiruv:** page fetched (first 100k chars)

### 6. MDN: Autoplay guide

- URL: https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay
- Audible autoplay is generally blocked unless the user has interacted with the site, play() rejects with NotAllowedError, and navigator.getAutoplayPolicy() can detect policy. Justifies the cover/envelope gate and play-button fallback for background music.
- **Tekshiruv:** page fetched

### 7. immer

- URL: https://github.com/immerjs/immer
- Immutable updates with structural sharing (and patches). Ideal for the document store: cheap snapshots for undo/redo and easy change detection for autosave.
- **Tekshiruv:** gh repo view, npm view

### 8. Zod

- URL: https://github.com/colinhacks/zod
- TypeScript-first schema validation (v4.6.6). Use as the single source of truth for the document and section props schemas shared by editor and renderer packages. I believe Zod 4 has native z.toJSONSchema(), which would let the .NET API validate documents with JsonSchema.Net or NJsonSchema. This was not confirmed (the docs fetch hit the session limit). Valibot 1.5.0 is a lighter alternative.
- **Tekshiruv:** gh repo view, npm view; toJSONSchema claim from memory

### 9. vue-draggable-plus

- URL: https://github.com/Alfred-Skyblue/vue-draggable-plus
- Vue 3 drag-and-drop component built on SortableJS (touch support, handles, delay). Recommended for section reordering together with explicit move up/down buttons for accessibility and phones. The older vuedraggable/vue.draggable.next has had no release since 2023.
- **Tekshiruv:** gh repo view, npm view

### 10. Reka UI

- URL: https://github.com/unovue/reka-ui
- Headless accessible primitive components for Vue 3 (successor to radix-vue; v2.11.0). Foundation for a custom-styled editor UI, sheets, popovers, sliders, tabs.
- **Tekshiruv:** gh repo view, npm view

### 11. shadcn-vue (Drawer built on vaul-vue)

- URL: https://github.com/unovue/shadcn-vue
- Copy-in component collection for Vue 3 on Reka UI + Tailwind. The Drawer component is built on vaul-vue (bottom sheet, drag-to-dismiss, snap points, 'Dialog on desktop, Drawer on mobile' pattern). vaul-vue itself was last published 2025-03-15 (0.4.1), so wrap it behind your own BottomSheet component.
- **Tekshiruv:** gh repo view, npm view vaul-vue; docs via search summary

### 12. GrapesJS

- URL: https://github.com/GrapesJS/grapesjs
- Mature framework-agnostic web builder framework (TypeScript). Free-form HTML/CSS component tree with blocks, style manager, layer manager, device manager (responsive canvas), storage manager, undo manager, canvas in an iframe. Works with Vue by instantiating it in a mounted hook. Output is HTML/CSS plus a project-data JSON. Community Vue wrapper vue-grapesjs-composables is reportedly unmaintained. Main fit problem: unconstrained editing, so non-technical users can break responsiveness, and content is not bound to structured data. Dense desktop-centric UI that would need heavy reskinning for phone editing. A third-party 2026 review claims sluggishness with hundreds of components (unverified).
- **Funksiyalar:** Device manager for responsive canvas; Storage/undo/layer/style managers; Plugin ecosystem (webpage, newsletter, MJML presets); Stores HTML/CSS + project JSON
- **Olish mumkin bo'lgan g'oyalar:** Device switcher concept; Layer/outline panel; Storage manager autosave hooks
- **Tekshiruv:** gh repo view, gh api LICENSE and releases, npm view (2026-10-11); docs intro fetched; Vue/mobile claims from search summaries only

### 13. Easyblocks

- URL: https://github.com/easyblockshq/easyblocks
- React toolkit for building custom visual builders around 'No-Code Components' (a component plus a definition of editable props, styling options, children, constraints and responsive fields). Its docs explicitly argue that HTML/CSS-based builders like GrapesJS or Webstudio are too unconstrained for non-technical users, which is the same conclusion as this research. Stale (last push Aug 2024), AGPL-3.0 and React-only, so use as a philosophy reference only (docs.easyblocks.io).
- **Olish mumkin bo'lgan g'oyalar:** Responsive-aware schema fields; Variants and 'simplicity levels' of controls; Design tokens in the editor
- **Tekshiruv:** gh repo view, npm view @easyblocks/core 1.0.10 (2024-07-24, ISC), docs page fetched

### 14. Konva + vue-konva

- URL: https://github.com/konvajs/konva
- HTML5 canvas scene-graph library for design editors (Konva 10.7.1; vue-konva 4.0.1 for Vue 3). Good for free-placement editors and image/Story export, but canvas output is not responsive text/DOM, which is poor for accessibility, SEO and fonts. Use only if a Level-5 'poster' editor or export-to-image feature is added.
- **Tekshiruv:** gh repo view, npm view, LICENSE head

### 15. weddingly-builder ('The Evermore')

- URL: https://github.com/dannycahyo/weddingly-builder
- Small MIT wedding-site builder (Astro + React + Prisma/Postgres + Tailwind + Zod, Cloudinary media). Section-based builder form, global palette and font, uploaded background music, envelope-opening entrance with music starting on interaction, RSVP, gallery, maps, password protection and /[slug] pages. Not a visual editor (form-based), but a compact reference of the feature set and the music-on-interaction pattern.
- **Tekshiruv:** gh search, README read

### 16. Wix Studio: designing across breakpoints

- URL: https://support.wix.com/en/article/studio-editor-designing-across-breakpoints
- Documents the 'per-breakpoint design' approach: default breakpoints, up to 3 extra, edits cascading from larger to smaller, hide instead of delete per breakpoint. Illustrates the cost of free-form responsive design.
- **Tekshiruv:** details from search summaries of Wix help pages

### 17. Canva help: responsive website issues

- URL: https://www.canva.com/help/responsive-website-issues/
- Canva documents that in mobile view overlapping elements shrink and ungrouped elements may separate, and recommends grouping and avoiding overlaps. Evidence that even Canva cannot fully automate responsiveness of free-placed layouts.
- **Tekshiruv:** search summary of Canva help page

### 18. MDN: contenteditable

- URL: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/contenteditable
- Documents contenteditable='plaintext-only' (raw text editable, pasted formatting stripped), used for inline text editing on the canvas. Per-browser support of that specific value needs checking in the compatibility table.
- **Tekshiruv:** page fetched; Firefox version not shown

### 19. VueUse useRefHistory

- URL: https://vueuse.org/core/useRefHistory/
- Undo/redo for refs with deep tracking, clone/dump/parse, capacity, manual commit and batch. With deep:true every record is a clone, so memory grows with size times count; set capacity and commit manually. VueUse itself: 22.4k stars, MIT, @vueuse/core 15.0.0.
- **Tekshiruv:** page fetched; repo stats via gh

### 20. Element Plus

- URL: https://github.com/element-plus/element-plus
- The owner's current Vue 3 UI library (v2.14.7). Good for admin tables and forms; el-drawer supports direction btt, but it has no drag-to-dismiss or snap points. Keep for the super-admin area, lazy-loaded and out of the public bundle.
- **Tekshiruv:** gh repo view, npm view

### 21. Motion for Vue (motion-v)

- URL: https://github.com/motiondivision/motion-vue
- MIT animation library for Vue 3 (v2.6.0). Safe alternative to GSAP for scroll-reveal and gesture animations. CSS plus IntersectionObserver is enough for most invitation effects; honour prefers-reduced-motion.
- **Tekshiruv:** gh repo view, npm view

### 22. culori

- URL: https://github.com/Evercoder/culori
- Colour library with OKLCH support (v4.0.2, MIT). Use for 'pick one accent colour' palette derivation and WCAG contrast guards. Alternatives: colorjs.io 0.7.1, chroma.js (license listed as 'other').
- **Tekshiruv:** gh repo view, npm view

### 23. DOMPurify

- URL: https://www.npmjs.com/package/dompurify
- HTML sanitizer (3.4.16, MPL-2.0 OR Apache-2.0). Only needed if any HTML ever enters the system (for example imported text); preferred design is no HTML at all.
- **Tekshiruv:** npm view

### 24. JsonSchema.Net / NJsonSchema (NuGet)

- URL: https://www.nuget.org/packages/JsonSchema.Net
- .NET JSON Schema validators (JsonSchema.Net latest seen 9.4.0; NJsonSchema 11.6.1) for validating saved documents server-side against a schema exported from the Zod definitions. Licenses not re-verified here (believed MIT).
- **Tekshiruv:** NuGet flat-container version lists only; license from memory

### 25. WhatsApp link preview requirements (Meta)

- URL: https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews/
- Crawler does a standard GET; metadata must be in the first 300 KB; og:image absolute URL under 600 KB, at least 300 px wide, aspect ratio at most 4:1; og:url must be canonical. Telegram's preview behaviour is undocumented (use @WebpageBot to refresh; cached previews).
- **Tekshiruv:** search summary of Meta docs

### 26. CAB Barometer: messaging apps in Uzbekistan

- URL: https://ca-barometer.org/en/publications/which-messaging-apps-are-popular-in-uzbekistan-kyrgyzstan-and-kazakhstan
- Dec 2023 survey: 70% of Uzbeks prefer Telegram (WhatsApp leads in Kazakhstan/Kyrgyzstan). Supports Telegram-first testing and sharing UX (in-app browser, OG preview, share button).
- **Tekshiruv:** search summary

### 27. Maps in Uzbekistan: Yandex Maps and Google Maps

- URL: https://www.wmtips.com/technologies/maps/country/uz/
- Website-based share: Google Maps 65.3%, Yandex Maps 33.9% (WMTips 2026). Yandex reported 2.8M monthly users in Uzbekistan in Oct 2024 (Afisha.uz). Venue blocks should offer Google, Yandex and 2GIS links plus coordinates, using lazy 'tap to open map' instead of heavy embeds.
- **Tekshiruv:** search summaries; WMTips measures websites, not app usage

### 28. Nuxt 4 / vite-ssg / unhead (SSR and prerender options)

- URL: https://www.npmjs.com/package/vite-ssg
- Options for later static prerendering of published invitations with OG tags: vite-ssg 28.3.0, Nuxt 4.6.1, @unhead/vue 3.4.2 (all MIT). Phase 1 can skip these by letting .NET inject OG tags into the Vite-built shell; design the renderer to be SSR-safe (no window access at setup) so Phase 2 is cheap.
- **Tekshiruv:** npm view 2026-10-11

### 29. GrapesJS Studio SDK

- URL: https://grapesjs.com/blog/meet-studio-sdk
- Commercial, embeddable, modernised UI on top of GrapesJS (@grapesjs/studio-sdk). Vendor claims React/Vue/Angular compatibility, but the README only shows a React plugin. License key required; one third-party snapshot (May 2026) lists a free Starter, a $10/month Pro and a sales-only Enterprise tier with the embedded SDK, which is unreliable.
- **Tekshiruv:** web search summaries only; not confirmed on the vendor pricing page

### 30. Craft.js

- URL: https://github.com/prevwong/craft.js
- React framework for building extensible drag-and-drop page editors (nodes, serializable editor state, user components). React-only; no commits since Feb 2025, i.e. about 20 months stale as of today. Useful as an architecture reference (node tree, serialization, rules for what can drop where).
- **Olish mumkin bo'lgan g'oyalar:** Node tree + rules for allowed parents/children; Serializable editor state
- **Tekshiruv:** gh repo view 2026-10-11

### 31. Editor.js

- URL: https://github.com/codex-team/editor.js
- Block-style editor with clean JSON output (Apache-2.0, v2.31.7). Good for article-like content, not for designed, themed, responsive invitation layouts; inline text styling and layout control are limited. Possibly useful only as inspiration for 'blocks as JSON'.
- **Tekshiruv:** gh repo view, npm view

### 32. Tiptap: 'we are open-sourcing more of Tiptap'

- URL: https://tiptap.dev/blog/release-notes/were-open-sourcing-more-of-tiptap
- Announcement that former Pro extensions are now free and open, and that the Cloud free tier was retired. Relevant to avoiding licensing surprises when the repo goes public. The exact extension list was not read.
- **Tekshiruv:** URL and gist from search results; full text not read

### 33. Fabric.js

- URL: https://github.com/fabricjs/fabric.js
- Canvas object model with SVG import/export, text, groups, filters, serialization to JSON (fabric 7.4.0 on npm). Powers many Canva-like editors. Same responsiveness limitation as Konva.
- **Tekshiruv:** gh repo view, npm view

### 34. Polotno SDK

- URL: https://polotno.com/sdk/product/compare/polotno-sdk-vs-konvajs
- Commercial embeddable Canva-like design editor built on Konva by the same author, with a JSON schema, templates and export. Closed, paid, one-domain licensing, so it conflicts with the 'open-source later' goal. Reported prices conflict ($199 or $249 per month entry, $399 or $899 per month higher tier). Useful as a benchmark for what a free-canvas editor needs.
- **Tekshiruv:** web search summaries only

### 35. vue-fabric-editor (ikuaitu)

- URL: https://github.com/ikuaitu/vue-fabric-editor
- Open-source plugin-based image/design editor in Vue 3 + TypeScript on fabric.js 5.3.0 with ViewUI Plus (layers, history, guides, custom fonts, templates, JSON/PSD import, PNG/SVG export). Chinese-oriented, aimed at image editing rather than responsive pages. Useful reference for canvas-editor plumbing in Vue.
- **Tekshiruv:** gh repo view; README and package.json read

### 36. Webstudio

- URL: https://github.com/webstudio-is/webstudio
- Open-source Webflow alternative (React). Full CSS-property visual builder with breakpoints. Useful as a UX reference for style panel and breakpoint switching, but AGPL-3.0 and far more unconstrained than needed.
- **Tekshiruv:** gh repo view

### 37. myissue-studio/vue-website-page-builder

- URL: https://github.com/myissue-studio/vue-website-page-builder
- Most current Vue 3 + TypeScript drag-and-drop page builder found (MIT, Tailwind-prefixed, undo/redo, reorder, global styles, HTML editor and export, Unsplash/YouTube). It saves full HTML, calls itself 'general-purpose by design', has no documented template locking, field constraints or mobile-editing UX, and has no releases. Not suited as a constrained invitation core, but a reference for Vue-3 section reordering and global styles.
- **Tekshiruv:** gh repo view; README fetched

### 38. @vue-dnd-kit/core

- URL: https://github.com/ZiZIGY/vue-dnd-kit
- Newer composable-based DnD toolkit for Vue 3 (v2.4.7). Young, with only 255 stars; keep as an option for free-form drag in a future poster mode.
- **Tekshiruv:** gh repo view, npm view

### 39. Vant (mobile Vue 3 UI)

- URL: https://github.com/youzan/vant
- Mobile-first Vue 3 component library (Popup, ActionSheet, pickers; v4.10.2). Alternative source of mobile-native patterns, but would be a third UI kit, so prefer Reka UI.
- **Tekshiruv:** gh repo view, npm view

### 40. GSAP Standard 'No Charge' License

- URL: https://gsap.com/community/standard-license/
- GSAP is free including former Club plugins, but under a proprietary license that prohibits use in tools that let users build visual animations without code and compete with Webflow. An invitation constructor with animation presets is borderline; the vendor suggests contacting them for gray cases. Avoid unless cleared.
- **Tekshiruv:** search summary of the license; not legal advice

### 41. embla-carousel-vue / Swiper / PhotoSwipe

- URL: https://www.npmjs.com/package/embla-carousel-vue
- Gallery building blocks: embla-carousel-vue 8.6.0 (MIT, light), Swiper 14.3.0 (MIT, heavier), PhotoSwipe 5.4.4 (MIT lightbox, last release 2024-05). Pick one carousel and one lightbox, lazy-loaded only when a gallery section exists.
- **Tekshiruv:** npm view 2026-10-11

### 42. cropperjs / vue-advanced-cropper

- URL: https://www.npmjs.com/package/cropperjs
- Image crop tools for the asset picker (cropperjs 2.3.0 active; vue-advanced-cropper 2.8.9 last updated 2024-06). A focal-point picker (store x,y and apply object-position) is usually better than hard crops for responsive layouts.
- **Tekshiruv:** npm view 2026-10-11

### 43. idb-keyval

- URL: https://www.npmjs.com/package/idb-keyval
- Tiny IndexedDB key-value store (6.3.0, Apache-2.0) for the local crash buffer of unsaved editor drafts.
- **Tekshiruv:** npm view

### 44. Six Labors ImageSharp licensing

- URL: https://docs.sixlabors.com/articles/imagesharp
- Split license: Apache-2.0 for open-source consumers and for direct use by for-profit companies under $1M revenue; commercial license otherwise. A thread reports that targeting 4.0+ requires a license file. Alternatives: NetVips 3.2.0, SkiaSharp, Magick.NET 15.0.0. Check before choosing the server-side image pipeline for a project that will be public.
- **Tekshiruv:** search summaries; not read on the vendor site

### 45. V-Craft / @v-craft3/core (Vue port of Craft.js)

- URL: https://www.npmjs.com/package/@v-craft3/core
- Only Vue 3 Craft.js-style toolkit found: engine only (no editor UI), 'serializable editor state', built-in DnD. Last published 2022-04-07 (v0.4.0), so effectively abandoned.
- **Tekshiruv:** npm view 2026-10-11; description from search summary

### 46. Builder.io (SDKs incl. @builder.io/sdk-vue)

- URL: https://github.com/BuilderIO/builder
- Visual CMS/page builder with open-source MIT SDKs for React, Vue, Svelte, Qwik etc. (@builder.io/sdk-vue 5.4.1), but the visual editor and content store are Builder's hosted platform (API key). Not self-hostable as far as found, so incompatible with 'own VPS, open-source later, owner controls everything'. Pricing sources conflict (free tier; $30, $49, $99 or $525 per month depending on source).
- **Tekshiruv:** gh repo view, npm view; pricing from third-party aggregators only

### 47. Unlayer (react-email-editor / vue-email-editor)

- URL: https://github.com/unlayer/vue-email-editor
- Hosted drag-and-drop email/page/popup/document builder embedded via a Vue wrapper (vue-email-editor 2.2.0, 665 stars, repo shows no license). Free plan keeps Unlayer branding; white-label starts on a paid tier reported at $250/month. Email-centric, not self-hostable (not confirmed), content tied to Unlayer's runtime.
- **Tekshiruv:** gh repo view; pricing from vendor article via search summary

### 48. tldraw SDK

- URL: https://tldraw.dev/sdk-features/license-key
- React infinite-canvas SDK (50.8k stars). Production use on HTTPS non-localhost domains requires a license key (trial 100 days, commercial annual, hobby with watermark). React-only and unrelated to responsive pages.
- **Tekshiruv:** gh repo view; licensing from search summary

### 49. Plasmic

- URL: https://github.com/plasmicapp/plasmic
- Visual builder for React that registers your code components in a canvas; MIT. React-only, large and hosted-first.
- **Tekshiruv:** gh repo view

### 50. Silex

- URL: https://github.com/silexlabs/Silex
- GrapesJS-based online tool for visually creating static sites (AGPL-3.0). Shows what a GrapesJS-based product looks like in practice.
- **Tekshiruv:** gh repo view

### 51. Alibaba lowcode-engine

- URL: https://github.com/alibaba/lowcode-engine
- Enterprise low-code engine (React, MIT, 15.9k stars, last push 2025-03). Heavy, enterprise-app oriented, useful only as an architecture reference for protocol/schema separation.
- **Tekshiruv:** gh repo view

## Tadqiqot metodikasi (agent izohi)

Verified directly on 2026-10-11 via gh CLI and npm view: stars, pushedAt, license and latest versions for GrapesJS, Puck, Craft.js, Builder.io, Easyblocks (easyblockshq and DwareLab fork), Tiptap, Konva, Fabric.js, Editor.js, Webstudio, Plasmic, Silex, tldraw, vue-fabric-editor, Element Plus, Reka UI, shadcn-vue, vue-draggable-plus, immer, Zod, motion-vue and others. The GrapesJS LICENSE file text is BSD-3-Clause (GitHub shows 'Other'; npm says BSD-3-Clause). Puck LICENSE is MIT. Page fetches succeeded for: Puck docs home, GrapesJS docs intro (little detail), Easyblocks docs (document JSON shape not described), myissue-studio README, weddingly-builder README, Shopify section schema, MDN autoplay, MDN container queries (first 100k chars; baseline status not on the page text), MDN contenteditable, VueUse useRefHistory. Font coverage was measured by my own cmap parse of Fontsource woff files (latin, cyrillic, cyrillic-ext; first available weight per subset; cmap formats 4 and 12 only); treat as strong evidence but verify visually. Unverified or weakly sourced items (search-summary only): Polotno, Builder.io, Unlayer and GrapesJS Studio SDK prices (sources conflict), Wix/Canva responsive behaviour details, Tiptap open-sourcing specifics, ImageSharp v4 license change, vaul-vue/shadcn-vue Drawer docs, Telegram crawler behaviour (undocumented), Telegram and maps usage statistics in Uzbekistan (CAB 2023, WMTips, Yandex self-reported), NuGet license types, and the claim that Zod 4 has z.toJSONSchema(). Two final fetches (Zod JSON Schema docs and Puck's data-model page) failed because the session limit was reached, so the JSON model sketch is my own design informed by Shopify's schema and the Puck docs home, not a copy of Puck's format. No repositories were cloned, no files written to the project, and no servers started."
