# T-010 — Invitation document schema v1 (Zod 4), semantic validation, JSON Schema export

> **O'zbekcha mazmuni:**
> - Taklifnoma hujjatining (JSON) **yagona sxemasi** yoziladi. Renderer, editor, server validatsiyasi va import shu sxemaga tayanadi.
> - Ikki qatlam:
>   - **struktura:** Zod 4, JSON Schema'ga eksport qilinadi va .NET'da ham ishlatiladi;
>   - **semantik qoidalar:** kodli xatolar, masalan "mavjud bo'lmagan tadbirga havola".
> - Shuningdek:
>   - bog'lamalar (`{people.groom}` va h.k.) parseri;
>   - auditoriya guruhi bo'yicha filtr (`filterForAudience`);
>   - "golden" hujjatlar va testlar.
> - Faqat sof TypeScript va testlar. UI yo'q.

- **Executor:** Gemini 3.8 Flash (Gemini CLI), or Sonnet 5.5 (High).
- **Phase:** H1.
- **Depends on:** T-003 (the `pnpm verify` gate exists on `main`).
- **Allowed:**
  - code in `packages/kit` only;
  - dev dependencies `ajv`, `ajv-formats` and `tsx` (all MIT);
  - a local squash-merge into `main` per `AGENTS.md` §6.7.
- **Not allowed:** Vue components, apps, API changes, real personal data in fixtures, starting servers.

## 0. Start here (exact order)

1. **Working directory.** Check that your current directory is the workspace root `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma`. If it is anything else, stop and tell the owner.
2. **Read:**
   - `AGENTS.md`, all of it;
   - this file, all of it;
   - `docs/02-REJA.md` §8 (document model), §10 (section catalog) and §11.1 (audience groups). They are in Uzbek; the JSON and tables are what matter. **Where this file differs from the plan, this file wins.**
3. **Prepare.**
   - `git -C code switch main && git -C code pull`.
   - Check that `pnpm -C code verify` passes **before** you change anything.
   - Then create the branch: `git -C code switch -c task/T-010-document-schema`.
4. **Zod 4 is not Zod 3.** Check the installed version's API in `code/packages/kit/node_modules/zod` (types and README), and use Zod 4 forms:
   - `z.strictObject`, `z.discriminatedUnion`;
   - `z.iso.datetime({ offset: true })`, `z.iso.date()`, `z.uuid()`;
   - `z.toJSONSchema(schema, { target: 'draft-2020-12' })`.

**Shell notes (Windows):**
- Run POSIX commands through `"C:\Program Files\Git\bin\bash.exe" -lc "<command>"`.
- Quote paths, because the workspace path contains a space.
- Use `git -C code ...` for the product repo.

## 1. Design rules (apply everywhere)

1. **Structural schema = Zod, with no refinements, no transforms and no defaults.** It must convert to JSON Schema losslessly. Everything that needs code (cross-references, uniqueness, size) is a **semantic rule** (§4) with a stable error code.
2. **Objects are strict** (`z.strictObject`): unknown keys are rejected.
3. **No `null` in documents.** An optional field is omitted, never `null`.
4. **Localized text:** `LocalizedText(max)` is a strict object with four optional string keys, `uz-Latn`, `uz-Cyrl`, `ru` and `en`, each `max(max)`. Use one factory, `localized(max)`.
5. **Limits** live in one file, `limits.ts`, and nothing is hard-coded elsewhere:
   - `TEXT_SHORT = 200`, `TEXT_MEDIUM = 1000`, `TEXT_LONG = 4000`;
   - `MAX_SECTIONS = 40`, `MAX_PARTS = 10`, `MAX_PEOPLE = 10`, `MAX_HOSTS = 4`, `MAX_CONTACTS = 10`;
   - `MAX_GALLERY_IMAGES = 30`, `MAX_DOC_BYTES = 262144`.
6. Code, identifiers and comments are in English. Ceremony-specific terms keep their Uzbek names as identifiers (`nahor_oshi`, `qiz_oshi`, …).
7. **Additive vs breaking changes:**
   - Adding an optional field or a new section type later is *additive* and keeps `schemaVersion: 1`.
   - Anything else is *breaking*: it needs a new `schemaVersion` and a migration (§5.4).
   - Write this policy as a short comment at the top of `document.ts`.

## 2. Files (all under `code/packages/kit/`)

```
src/schema/
  limits.ts           constants from §1.5
  primitives.ts       Locale, localized(), LocalId, Uuid, HexColor, HttpsUrl, Phone, TelegramUsername, ImageRef
  event.ts            Person, Host, Venue, Part, Contact, RsvpConfig, Event
  theme.ts            Theme, Cover, Music
  sections/
    common.ts         SectionStyle, Background, a helper that builds a section envelope
    <type>.ts         one file per section type in §3.5 (props + variants)
    index.ts          SECTION_TYPES, SECTION_LIMITS, the discriminated union `Section`
  document.ts         InvitationDocument v1 (+ the change-policy comment)
  index.ts            re-exports (schemas and their inferred types)
src/document/
  walk.ts             forEachLocalizedText(doc, cb)
  bindings.ts         binding grammar, parseBindings(), validateBindings()
  validate.ts         validateDocument()
  audience.ts         filterForAudience()
  migrate.ts          CURRENT_SCHEMA_VERSION, migrateToCurrent()
scripts/export-json-schema.ts   writes the JSON Schema file (run with tsx)
schema/invitation-document.v1.schema.json   generated and COMMITTED
test/golden/        v1-minimal.json, v1-full.json
test/invalid/       one file per rejected case (see §6)
test/fixtures/audience/   input + expected output per group (see §5.3)
```

Export everything public from `src/index.ts`, keeping the existing `KitHello`, `clamp` and `KIT_VERSION` exports. Add a `schema:export` script to `packages/kit/package.json`: `tsx scripts/export-json-schema.ts`.

## 3. Structural schema v1

Notation: `?` = optional, `LT(n)` = `localized(n)`, `[]max n` = array with that max.

### 3.1 Primitives (`primitives.ts`)

| Name | Definition |
|---|---|
| `Locale` | enum `uz-Latn`, `uz-Cyrl`, `ru`, `en` |
| `LocalId` | string, regex `^[a-z][a-z0-9-]{0,23}$`. Used for part and section ids |
| `Uuid` | `z.uuid()` |
| `HexColor` | regex `^#[0-9a-fA-F]{6}$` |
| `HttpsUrl` | string, regex `^https://\S+$`, max 2000 |
| `Phone` | regex `^\+[1-9][0-9]{6,14}$` (E.164) |
| `TelegramUsername` | regex `^[A-Za-z0-9_]{5,32}$` (without `@`) |
| `ImageRef` | `{ assetId: Uuid, focal?: [number 0..1, number 0..1] (tuple), alt?: LT(SHORT) }` |

### 3.2 Event (`event.ts`)

- **`PersonRole`:** enum `groom`, `bride`, `celebrant`, `child`, `other`.
- **`Person`:** `{ role: PersonRole, name: LT(SHORT) }`.
- **`HostSide`:** enum `groom`, `bride`, `host`.
- **`Host`:** `{ side: HostSide, label: LT(SHORT), members?: LT(SHORT)[]max 6 }`. Example label: "Aliyevlar oilasi".
- **`Venue`:**
  ```
  {
    name: LT(SHORT),
    address: LT(MEDIUM),
    landmark?: LT(MEDIUM),
    geo?: { lat: number -90..90, lon: number -180..180 },
    links?: { yandex?: HttpsUrl, google?: HttpsUrl, twogis?: HttpsUrl },
    phone?: Phone
  }
  ```
- **`PartKind`:** enum `nahor_oshi`, `nikoh`, `kechki_tuy`, `qiz_oshi`, `fotiha`, `kelin_salom`, `other`.
- **`Part`:**
  ```
  {
    id: LocalId,
    kind: PartKind,
    label: LT(SHORT),
    start: z.iso.datetime({ offset: true }),
    end?: z.iso.datetime({ offset: true }),
    venue: Venue,
    note?: LT(MEDIUM)
  }
  ```
- **`Contact`:** `{ label: LT(SHORT), phone?: Phone, telegram?: TelegramUsername }`.
- **`RsvpConfig`:** `{ enabled: boolean, deadline?: z.iso.date(), maxParty: int 1..20, perPart: boolean, askPhone: boolean }`.
- **`Event`:**
  ```
  {
    title: LT(SHORT),
    timeZone: literal 'Asia/Tashkent',
    people: Person[] 1..MAX_PEOPLE,
    hosts?: Host[]max MAX_HOSTS,
    parts: Part[] 1..MAX_PARTS,
    contacts?: Contact[]max MAX_CONTACTS,
    rsvp: RsvpConfig
  }
  ```

### 3.3 Theme, cover, music (`theme.ts`)

- **`Theme`:**
  ```
  {
    preset: LocalId,
    colors: { bg, surface, text, muted, primary, onPrimary: HexColor },
    fonts: { display: LocalId, body: LocalId, script?: LocalId },
    scale: { type: enum sm|md|lg, space: enum sm|md|lg, radius: enum none|sm|md|lg },
    motion: enum off|gentle|lively,
    ornament?: LocalId
  }
  ```
- **`Cover`:** `{ style: enum envelope|curtain|simple, buttonText?: LT(SHORT), showGuestName: boolean }`.
  - **The cover is document-level, not a section.** This supersedes the plan's §10 table.
- **`Music`:** a discriminated union on `source`:
  - `{ source: 'library', trackId: Uuid, startAt: number 0..600, volume: number 0..1, loop: boolean }`
  - `{ source: 'upload', assetId: Uuid, startAt, volume, loop }`, with the same three fields.

### 3.4 Section envelope (`sections/common.ts`)

Every section is a strict object:

```
{
  id: LocalId,
  type: literal '<type>',
  variant: <enum per type>,
  visible: boolean,
  props: <props per type>,
  style?: SectionStyle
}
```

- **`SectionStyle`:**
  ```
  {
    bg?: Background,
    pad?: enum none|sm|md|lg|xl,
    align?: enum start|center|end,
    anim?: enum none|fade|fade-up|zoom,
    divider?: enum none|line|ornament
  }
  ```
- **`Background`:** a discriminated union on `kind`:
  - `{ kind: 'token', token: enum bg|surface|primary }`
  - `{ kind: 'color', color: HexColor }`
  - `{ kind: 'image', image: ImageRef, overlay?: number 0..0.9 }`
  - `{ kind: 'pattern', pattern: LocalId }`

`Section` = `z.discriminatedUnion('type', [...])` over all types in §3.5.

### 3.5 Section types v1 (H1 catalog)

| `type` | variants | props | max per doc |
|---|---|---|---|
| `hero` | `photo-arch`, `photo-full`, `text-only` | `photo?: ImageRef, title?: LT(SHORT), subtitle?: LT(SHORT), partId?: LocalId, showDate: boolean` | 1 |
| `bismillah` | `calligraphy`, `text` | `showTranslation: boolean` | 1 |
| `invitation-text` | `classic`, `modern` | `greeting?: LT(SHORT), body: LT(LONG), signature?: LT(SHORT)` | 3 |
| `families` | `columns`, `stacked` | `title?: LT(SHORT), showMembers: boolean` | 1 |
| `countdown` | `boxes`, `inline` | `partId?: LocalId, title?: LT(SHORT)` | 1 |
| `program` | `timeline`, `cards` | `title?: LT(SHORT), partIds?: LocalId[]max MAX_PARTS, showVenue: boolean` | 2 |
| `venue` | `card`, `split`, `minimal` | `title?: LT(SHORT), partIds?: LocalId[]max MAX_PARTS, showMapButtons: boolean, showCalendarButton: boolean` | 3 |
| `gallery` | `grid`, `slider` | `title?: LT(SHORT), images: ImageRef[] 1..MAX_GALLERY_IMAGES, lightbox: boolean` | 3 |
| `rsvp` | `form` | `title?: LT(SHORT), note?: LT(MEDIUM)` | 1 |
| `wishes` | `wall`, `list` | `title?: LT(SHORT), moderation: enum pre\|post, allowPrivate: boolean` | 1 |
| `contacts` | `buttons`, `list` | `title?: LT(SHORT)` (shows `event.contacts`) | 1 |
| `share` | `buttons` | `title?: LT(SHORT), channels: enum telegram\|whatsapp\|copy\|qr [] 1..4` | 1 |
| `footer` | `simple` | `text?: LT(MEDIUM), showBranding: boolean` | 1 |

**Meaning of part references:**
- An omitted `partId` means "the first visible part".
- An omitted or empty `partIds` means "all visible parts".

Export `SECTION_TYPES` (the list) and `SECTION_LIMITS` (the last column) from `sections/index.ts`.

### 3.6 Document (`document.ts`)

```
InvitationDocument = {
  schemaVersion: literal 1,
  kind: enum wedding|fotiha|beshik_tuy|sunnat_tuy|muchal|yubiley|birthday|custom,
  locales: Locale[] 1..4,
  defaultLocale: Locale,
  event: Event,
  theme: Theme,
  cover: Cover,
  music?: Music,
  sections: Section[]max MAX_SECTIONS,
  seo?: { ogTitle?: LT(SHORT), ogDescription?: LT(MEDIUM), ogImage?: ImageRef }
}
```

Export the schema as `invitationDocumentSchema` and the type as `InvitationDocument` (`z.infer`). Also export `Section`, `Part`, `Venue`, `LocalizedText`, `Locale` and the other types.

## 4. Semantic validation (`validate.ts`)

```ts
type IssueSeverity = 'error' | 'warning'
interface Issue { code: IssueCode; severity: IssueSeverity; path: (string | number)[]; message: string }
interface ValidateContext {
  knownFonts?: ReadonlySet<string>
  knownPresets?: ReadonlySet<string>
  knownOrnaments?: ReadonlySet<string>
}
function validateDocument(input: unknown, ctx?: ValidateContext):
  { ok: true; doc: InvitationDocument; issues: Issue[] }   // issues contains only warnings
  | { ok: false; issues: Issue[] }
```

**Order:**
1. Check the size: UTF-8 bytes of `JSON.stringify(input)`.
2. Parse with Zod. If it fails, map every Zod issue to `DOC_SCHEMA`, keeping Zod's path and message, and return.
3. Run every semantic rule and collect **all** issues; don't stop at the first one.

`ok` is `false` when any issue has severity `error`.

| Code | Severity | Rule |
|---|---|---|
| `DOC_TOO_LARGE` | error | the serialized document is larger than `MAX_DOC_BYTES` |
| `DOC_SCHEMA` | error | structural failure (from Zod) |
| `DOC_LOCALE_DUPLICATE` | error | `locales` has duplicates |
| `DOC_DEFAULT_LOCALE_MISSING` | error | `defaultLocale` is not in `locales` |
| `DOC_ID_DUPLICATE` | error | duplicate part ids, or duplicate section ids |
| `DOC_PART_REF_UNKNOWN` | error | a section `partId` / `partIds` entry, or a binding, names a part that does not exist |
| `DOC_PART_TIME_ORDER` | error | `end` is present and not after `start` |
| `DOC_TEXT_REQUIRED_EMPTY` | error | a **required** localized text has an empty or whitespace-only value for `defaultLocale`. Required texts: `event.title`, `person.name`, `host.label`, `part.label`, `venue.name`, `venue.address`, `contact.label`, `invitation-text.body` |
| `DOC_TEXT_LOCALE_DISABLED` | warning | a localized text has a key for a locale that is not in `locales` |
| `DOC_BINDING_INVALID` | error | a `{...}` in any localized text is not a valid binding (§5.1) |
| `DOC_CONTACT_EMPTY` | error | a contact has neither `phone` nor `telegram` |
| `DOC_SECTION_LIMIT` | error | more sections of one type than `SECTION_LIMITS` allows |
| `DOC_RSVP_DISABLED` | warning | an `rsvp` section exists but `event.rsvp.enabled` is false |
| `DOC_FONT_UNKNOWN`, `DOC_PRESET_UNKNOWN`, `DOC_ORNAMENT_UNKNOWN` | error | only checked when the matching `ctx` set is given |

Write `message` in English and keep it short. The codes are a stable contract, because the .NET side will reuse them. Export `ISSUE_CODES`.

## 5. Document utilities

### 5.1 Bindings (`bindings.ts`)

**Grammar.** Literal braces are not supported in v1: every `{...}` must be a valid binding.

```
binding = "{" path [ "|" format ] "}"
path    = "guest" | "date" | "event.title"
        | "people." PersonRole
        | "hosts."  HostSide
        | "part." LocalId "." ( "label" | "start" | "end" | "venue" | "address" )
format  = "date" | "time" | "weekday" | "datetime"
```

**Rules:**
- `format` is allowed only on `date`, `part.<id>.start` and `part.<id>.end`.
- `{date}` means the start of the first visible part.
- A candidate is any match of `/\{[^{}\n]{0,64}\}/g`. A candidate that does not match the grammar is invalid.
- An unbalanced `{` or `}` is also invalid.

**API:**
- `parseBindings(text)` returns `Array<{ raw, index, path, format? }>`, or throws on invalid input.
- `validateBindings(text, partIds: ReadonlySet<string>)` returns `{ code, raw }[]`, using the codes `DOC_BINDING_INVALID` and `DOC_PART_REF_UNKNOWN`.

Resolving bindings into display text belongs to T-011. **Do not implement formatting here.**

### 5.2 Walker (`walk.ts`)

`forEachLocalizedText(doc, cb(path, value: LocalizedText))` visits every localized text in a parsed document.

Detection rule: a value is a localized text if it is a plain object with at least one key, every key is a `Locale`, and every value is a string. The schema guarantees this is unambiguous.

### 5.3 Audience filter (`audience.ts`)

`filterForAudience(doc, visiblePartIds: readonly string[]): InvitationDocument` is pure: it never mutates its input (use `structuredClone`).

**Rules:**
1. Ignore unknown ids in `visiblePartIds`. If no part remains visible, throw `AudienceEmptyError`.
2. Keep only the visible parts in `event.parts`, in their original order.
3. A section with a single `partId` that points to a hidden part: **delete that prop**. The section stays and falls back to "first visible part".
4. A section with `partIds`: drop the hidden ids. If the list was non-empty and is now empty, **remove the section**. An originally empty or absent list stays as it is.
5. Change nothing else: theme, texts and bindings stay. A binding to a hidden part resolves to an empty string at render time (T-011), and the hidden part's data is gone, so nothing leaks.
6. The output must pass `validateDocument` with no errors. A test asserts this for every fixture.

**Fixtures in `test/fixtures/audience/`:**
- Input: the full golden document.
- One case per group, from plan §11.1:
  - `men`: `[nahor, nikoh, kechki]`;
  - `women`: `[qiz-oshi, kechki]`;
  - `colleagues`: `[kechki]`.
- Each case is a file `{ "visiblePartIds": [...], "expected": <document> }`.
- These fixtures are a **cross-language contract**: the .NET API (T-020) will run the same files.

### 5.4 Migrations (`migrate.ts`)

- `CURRENT_SCHEMA_VERSION = 1`.
- `migrateToCurrent(input: unknown): unknown` reads `schemaVersion`. Then:
  - `1`: return the input unchanged;
  - missing, or greater than current: throw;
  - lower than current: apply `migrations[n]` step by step. The map is empty for now.
- Add a one-line comment that every future migration needs a golden test.

## 6. Golden and invalid documents, tests (Vitest)

**Golden documents. Fake data only** — no real names, phones or addresses. Use obviously fictional values, e.g. `+998900000001`, "Restoran «Namuna»".
- `v1-minimal.json`:
  - one locale, one part, one `hero` section;
  - `rsvp.enabled: false`, no music.
- `v1-full.json`:
  - `kind: wedding`;
  - locales `uz-Latn`, `uz-Cyrl` and `ru`;
  - four parts: ids `nahor`, `nikoh`, `qiz-oshi`, `kechki`, with kinds to match;
  - every section type from §3.5 at least once;
  - music from the library;
  - bindings in texts, e.g. `{people.groom}`, `{part.kechki.start|date}`, `{guest}`;
  - one `hero` with `partId: "nahor"`, so the audience rule 3 is exercised;
  - one `venue` with `partIds: ["qiz-oshi"]`, so rule 4 is exercised.

**Invalid cases:** `test/invalid/<code>-<n>.json`. Each file holds `{ "expect": ["DOC_..."], "doc": { ... } }`. Cover:
- every **error** code in §4;
- at least these `DOC_SCHEMA` cases:
  - an unknown key;
  - a `null` value;
  - a bad hex color;
  - an `http://` link;
  - an unknown section type;
  - a wrong variant for a type.

**Tests:**
1. Both golden documents pass `validateDocument` with zero errors.
2. Both golden documents validate against the **exported JSON Schema** with Ajv. Use draft 2020-12 (`ajv/dist/2020`) with `ajv-formats` and `strict: true`.
3. Each invalid file yields exactly the expected error codes.
4. Every invalid file whose `expect` is only `DOC_SCHEMA` is also rejected by Ajv. This is the parity check: the JSON Schema must be as strict as Zod.
5. **Drift test:** regenerate the JSON Schema in memory and deep-compare it with the committed file. The test fails with the message `run: pnpm --filter @taklifnoma/kit schema:export`.
6. Unit tests:
   - bindings: at least 12 valid and 12 invalid strings;
   - the walker;
   - `migrateToCurrent`;
   - the size limit (build an oversized document in code).
7. Audience: every fixture matches `expected` exactly, and every output passes `validateDocument`. Also test that the input is not mutated, and the `AudienceEmptyError` case.

**JSON Schema export (`scripts/export-json-schema.ts`):**
- Output: `z.toJSONSchema(invitationDocumentSchema, { target: 'draft-2020-12' })`, plus `$id: "urn:taklifnoma:invitation-document:v1"` and a `title`.
- Write it with 2-space indent and a trailing newline.
- If the generator reports an unrepresentable type, fix the schema. Do not suppress the error.

## 7. Process (No-Actions mode)

1. Use small commits with no attribution, for example:
   - `feat(kit): add document schema v1`
   - `feat(kit): add semantic validation and bindings`
   - `feat(kit): add audience filter and migrations`
   - `test(kit): add golden and invalid documents`
2. `pnpm -C code verify` must print `verify: PASSED`.
3. Squash-merge locally per `AGENTS.md` §6.7, with the message `feat(kit): add invitation document schema v1`. Then push `main` and delete the branch.

## 8. Report

Write `tasks/reports/T-010.md` using the template. Include:

- the final file list;
- the number of tests;
- the size of the JSON Schema file;
- any Zod feature that did not survive JSON Schema export, and how you solved it;
- every place where you had to interpret this spec.

Commit the report in the workspace repo (`docs: add T-010 report`) and push.
