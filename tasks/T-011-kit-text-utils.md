# T-011 — Kit utilities: transliteration, dates, bindings, map and calendar links

> **O'zbekcha mazmuni:**
> - Renderer uchun sof TypeScript util'lar va testlar yoziladi:
>   - lotin ↔ kirill transliteratsiyasi;
>   - apostroflarni normalizatsiya qilish;
>   - 4 tildagi sana jadvallari (Toshkent vaqti, brauzer Intl'isiz);
>   - countdown;
>   - bog'lamalarni (`{people.groom}` …) matnga aylantirish;
>   - Yandex/Google/2GIS linklari;
>   - Google Calendar linki va `.ics` fayl.
> - UI yo'q. T-010 sxemasining tiplaridan foydalaniladi.

- **Executor:** Gemini 3.8 Flash (Gemini CLI), or Sonnet 5.5 (Medium).
- **Phase:** H1.
- **Depends on:** T-010 (merged).
- **Allowed:** code in `packages/kit` only, and a local squash-merge into `main` per `AGENTS.md` §6.7.
- **Not allowed:** new runtime dependencies (everything here is plain TS), relying on `Intl` or `toLocaleString` for output, real personal data in tests.

## 0. Start here (exact order)

1. **Working directory.** Check that your current directory is the workspace root `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma`. If it is anything else, stop and tell the owner.
2. **Read:**
   - `AGENTS.md`;
   - this file;
   - `tasks/reports/T-010.md`;
   - `code/packages/kit/src/schema/` and `src/document/bindings.ts`. Reuse their types; never redefine them.
3. **Prepare.**
   - `git -C code switch main && git -C code pull`.
   - Check that `pnpm -C code verify` passes.
   - Create the branch: `git -C code switch -c task/T-011-kit-text-utils`.

**Shell notes (Windows):**
- Run POSIX commands through `"C:\Program Files\Git\bin\bash.exe" -lc "<command>"`.
- Quote paths, because the workspace path contains a space.
- Use `git -C code ...` for the product repo.

## 1. Files (under `code/packages/kit/src/`)

```
text/apostrophe.ts      APOSTROPHES, normalizeApostrophes(), suggestOkinaFix()
text/translit.ts        latnToCyrl(), cyrlToLatn(), createTransliterator(table)
text/localize.ts        pickText(), GUEST_FALLBACK
datetime/tables.ts      month and weekday names for 4 locales
datetime/tashkent.ts    toTashkentParts(iso)
datetime/format.ts      formatDate(), formatTime(), formatWeekday(), formatDateTime()
datetime/countdown.ts   getCountdown()
bindings/resolve.ts     resolveText()
links/maps.ts           getMapLinks()
links/calendar.ts       googleCalendarUrl(), buildIcs()
```

Export all of them from `src/index.ts`. Every file gets a sibling `*.test.ts`.

## 2. Apostrophes (`text/apostrophe.ts`)

- `APOSTROPHES`: the characters U+0027 `'`, U+2018 `‘`, U+2019 `’`, U+02BB `ʻ`, U+02BC `ʼ`, U+0060 `` ` `` and U+00B4 `´`.
- `normalizeApostrophes(s)` replaces every one of them with U+0027. Use it for search and slug comparison, **never** for display.
- `suggestOkinaFix(s)`:
  - An apostrophe directly after `o`, `g`, `O` or `G` becomes U+02BB (`oʻ`, `gʻ`).
  - Every other apostrophe (the *tutuq belgisi*, as in `ma'no`) becomes U+02BC.
  - It returns a new string; the UI offers it as a one-click fix.

## 3. Transliteration (`text/translit.ts`)

`latnToCyrl(text)` and `cyrlToLatn(text)` are pure functions. Non-letters and other scripts pass through unchanged.

**Latin → Cyrillic rules, in priority order:**
1. Treat every character in `APOSTROPHES` as an apostrophe.
2. `o'` → `ў` and `g'` → `ғ`. These are checked **before** `yo`, so `Yo'ldosh` → `Йўлдош`.
3. `sh` → `ш`, `ch` → `ч`. An apostrophe between `s` and `h` is a separator and is dropped: `Is'hoq` → `Исҳоқ`.
4. `yo` → `ё`, `yu` → `ю`, `ya` → `я`.
5. `ye` → `е` at the start of a word or after a vowel (`a e i o u`, `o'`). Elsewhere it is `й` + `е`.
6. `e` → `э` at the start of a word or after a vowel. Elsewhere it is `е`.
7. Any other apostrophe (the *tutuq belgisi*) → `ъ`.
8. Single letters:

   | Latin | a | b | d | f | g | h | i | j | k | l | m | n | o | p | q | r | s | t | u | v | x | y | z |
   |---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
   | Cyrillic | а | б | д | ф | г | ҳ | и | ж | к | л | м | н | о | п | қ | р | с | т | у | в | х | й | з |

9. **Reform letters are accepted as input:** `ş`→`ш`, `ç`→`ч`, `ö`→`ў`, `ğ`→`ғ`. A future "Latin 2026" output table must be a data change only, via `createTransliterator(table)`.
10. **Case:**
    - A digraph takes the case of its first letter: `Sh`→`Ш`, `sh`→`ш`.
    - In an all-caps word, digraphs stay caps: `SHAVKAT`→`ШАВКАТ`.
    - A "word start" is the start of the string, or a position after a non-letter.

**Cyrillic → Latin:** the reverse table, plus these rules:
- `ў`→`oʻ` and `ғ`→`gʻ` (U+02BB).
- `ъ`→`ʼ` (U+02BC). `ь` is dropped.
- `ё`→`yo`, `ю`→`yu`, `я`→`ya`, `ц`→`ts`, `щ`→`sh`, `ы`→`i`, `э`→`e`, `ҳ`→`h`, `х`→`x`, `қ`→`q`.
- `е`→`ye` at the start of a word, after a vowel, or after `ъ`/`ь`. Elsewhere it is `e`.
- `с` followed by `ҳ` → `sʼh`, so `Исҳоқ` → `Isʼhoq`.
- In an all-caps word, digraphs are all caps: `ШАВКАТ`→`SHAVKAT`.

**Required test pairs** (Latin → Cyrillic; all must pass). Also test the reverse for every pair marked ↔, with the Latin side written using U+02BB/U+02BC:

```
Aziz→Азиз ↔            Malika→Малика ↔          Shohruh→Шоҳруҳ ↔
G'ulom→Ғулом ↔          O'g'iloy→Ўғилой ↔        Ma'mura→Маъмура ↔
Yelena→Елена ↔          Ergash→Эргаш ↔           Yoqubjon→Ёқубжон ↔
Yulduz→Юлдуз ↔          Yashnar→Яшнар ↔          Chorshanba→Чоршанба ↔
Nikoh to'yi→Никоҳ тўйи ↔   Kechki to'y→Кечки тўй ↔   Qiz oshi→Қиз оши ↔
Nahor oshi→Наҳор оши ↔  Andijon→Андижон ↔        Is'hoq→Исҳоқ ↔
Mo'ljal→Мўлжал ↔        Aliyevlar oilasi→Алиевлар оиласи ↔   Toshkent→Тошкент ↔
Farg'ona→Фарғона ↔      SHAVKAT→ШАВКАТ ↔         Yo'ldosh→Йўлдош ↔
Ra'no→Раъно ↔           Ne'mat→Неъмат ↔          Ulug'bek→Улуғбек ↔
Eshonqul→Эшонқул ↔      Ilyos→Илёс ↔             Ziyoda→Зиёда ↔
Ahmad→Аҳмад ↔           Xurshida→Хуршида ↔       Mehmon→Меҳмон ↔
Shamsiyev→Шамсиев ↔     Oydin→Ойдин ↔            Saodat→Саодат ↔
Nikoh to'yiga taklif qilamiz→Никоҳ тўйига таклиф қиламиз ↔
Şavkat→Шавкат   Çorşanba→Чоршанба   Öğiloy→Ўғилой   Ğulom→Ғулом
Ma’mura→Маъмура   Maʻmura→Маъмура   (curly and modifier apostrophes)
```

## 4. Picking localized text (`text/localize.ts`)

`pickText(text: LocalizedText | undefined, locale, defaultLocale): string` uses this fallback chain:
1. the exact locale, if it is non-empty after trimming;
2. if the locale is `uz-Cyrl`: `latnToCyrl(text['uz-Latn'])`;
3. if the locale is `uz-Latn`: `cyrlToLatn(text['uz-Cyrl'])`;
4. `defaultLocale`;
5. the first non-empty value in the order `uz-Latn`, `uz-Cyrl`, `ru`, `en`;
6. `''`.

`GUEST_FALLBACK` is the text used when there is no guest name:

| Locale | Text |
|---|---|
| `uz-Latn` | aziz mehmon |
| `uz-Cyrl` | азиз меҳмон |
| `ru` | дорогой гость |
| `en` | dear guest |

## 5. Dates and time (`datetime/*`)

- **No `Intl` and no `toLocale*`.** Output comes only from our own tables.
- Asia/Tashkent is UTC+05:00 with no daylight saving time.
- `toTashkentParts(iso)` runs `Date.parse(iso)` (the ISO string has an offset), adds 5 hours, and reads the UTC getters. It returns `{ year, month (1–12), day, hour, minute, weekday (0 = Monday … 6 = Sunday) }`.

**Tables** (`tables.ts`):

| Locale | Months (Jan → Dec) | Weekdays (Mon → Sun) |
|---|---|---|
| `uz-Latn` | yanvar, fevral, mart, aprel, may, iyun, iyul, avgust, sentabr, oktabr, noyabr, dekabr | dushanba, seshanba, chorshanba, payshanba, juma, shanba, yakshanba |
| `uz-Cyrl` | январь, февраль, март, апрель, май, июнь, июль, август, сентябрь, октябрь, ноябрь, декабрь | душанба, сешанба, чоршанба, пайшанба, жума, шанба, якшанба |
| `ru` | **genitive:** января, февраля, марта, апреля, мая, июня, июля, августа, сентября, октября, ноября, декабря | понедельник, вторник, среда, четверг, пятница, суббота, воскресенье |
| `en` | January, February, March, April, May, June, July, August, September, October, November, December | Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday |

**Formats.** The examples use `2026-11-21T18:00:00+05:00`, which is a Saturday.

| Function | uz-Latn | uz-Cyrl | ru | en |
|---|---|---|---|---|
| `formatDate` | `21-noyabr, 2026-yil, shanba` | `21-ноябрь, 2026-йил, шанба` | `21 ноября 2026 г., суббота` | `Saturday, 21 November 2026` |
| `formatTime` | `18:00` | `18:00` | `18:00` | `18:00` |
| `formatWeekday` | `shanba` | `шанба` | `суббота` | `Saturday` |
| `formatDateTime` | `21-noyabr, 2026-yil, shanba, 18:00` | `21-ноябрь, 2026-йил, шанба, 18:00` | `21 ноября 2026 г., суббота, 18:00` | `Saturday, 21 November 2026, 18:00` |

**Tests:**
- every locale and function above;
- `2026-11-21T01:30:00+00:00`, which is 06:30 the same day in Tashkent;
- `2026-11-20T21:00:00+00:00`, which is 02:00 on **21 November** in Tashkent;
- 1 January and 31 December;
- a leap day, `2028-02-29`.

**`getCountdown(targetIso, nowMs)`** returns `{ days, hours, minutes, seconds, done }`.
- All values are integers.
- Once `nowMs >= target`, everything is 0 and `done` is true.
- Test it with fixed `nowMs` values. Never use the real clock in tests.

## 6. Resolving bindings (`bindings/resolve.ts`)

```ts
interface ResolveContext {
  doc: InvitationDocument
  locale: Locale
  guestName?: string
}
function resolveText(text: LocalizedText | undefined, ctx: ResolveContext): string
```

1. Pick the string with `pickText(text, ctx.locale, ctx.doc.defaultLocale)`.
2. Replace each binding, using the grammar from T-010 `bindings.ts`:

   | Binding | Value |
   |---|---|
   | `{guest}` | `ctx.guestName` (trimmed). If empty, `GUEST_FALLBACK[locale]` |
   | `{people.<role>}` | `pickText` of the **first** person with that role, or `''` |
   | `{hosts.<side>}` | the label of the first host with that side, or `''` |
   | `{event.title}` | the event title |
   | `{part.<id>.label}` | the part's label |
   | `{part.<id>.venue}` | the part's venue name |
   | `{part.<id>.address}` | the part's venue address |
   | `{part.<id>.start}` and `{part.<id>.end}` | the formatted date. The default format is `datetime`; `\|date`, `\|time`, `\|weekday` and `\|datetime` choose another |
   | `{date}` | the start of the **first part in `doc.event.parts`**. The default format is `date` |

   - A part that does not exist (for example one hidden by `filterForAudience`) resolves to `''`.
   - So does `end` when it is absent.
3. **The output is plain text.** Never produce HTML; escaping happens in Vue.
4. If the text contains no valid binding, return it unchanged.
5. Malformed text must not throw at render time. A broken `{...}` is left as it is; the validator catches it earlier.

**Tests** use the T-010 golden full document, in all three of its locales:
- with and without `guestName`;
- a hidden part;
- every format.

## 7. Map links (`links/maps.ts`)

`getMapLinks(venue): { yandexPin?, yandexRoute?, google?, twogisApp?, twogisWeb? }`

- **Owner links come first.** If `venue.links.yandex` exists, use it for **both** Yandex fields. If `venue.links.google` exists, use it for `google`. If `venue.links.twogis` exists, it becomes `twogisWeb`.
- Otherwise generate links from `venue.geo`, if it is present. **Watch the coordinate order:**
  - `yandexPin`: `https://{YANDEX_MAPS_HOST}/maps/?pt={lon},{lat}&z=17&l=map`
  - `yandexRoute`: `https://{YANDEX_MAPS_HOST}/maps/?rtext=~{lat},{lon}&rtt=auto`
  - `google`: `https://www.google.com/maps/dir/?api=1&destination={lat},{lon}`
  - `twogisApp`: `dgis://2gis.ru/routeSearch/rsType/car/to/{lon},{lat}`
- `YANDEX_MAPS_HOST` is an exported constant, `'yandex.uz'`. Add a comment: "verify on real devices; fallback yandex.ru".
- Numbers have at most 6 decimals, no trailing zeros and a `.` separator: `40.78`, not `40.780000`.
- With neither geo nor links, return `{}`.
- Tests cover every branch, with exact URL strings.

## 8. Calendar (`links/calendar.ts`)

`DEFAULT_PART_DURATION_MIN = 180` is the length used when a part has no `end`.

**`googleCalendarUrl(part, ctx: { doc, locale, details? }): string`**
- Base: `https://calendar.google.com/calendar/render?action=TEMPLATE`.
- Parameters:
  - `text` = `resolveText(part.label)` + ` — ` + `resolveText(doc.event.title)`;
  - `dates` = `{start}/{end}` as **local Tashkent time** `YYYYMMDDTHHMMSS`, with no `Z`;
  - `ctz=Asia/Tashkent`;
  - `location` = venue name + `, ` + address;
  - `details`, if given.
- Every value is encoded with `encodeURIComponent`.

**`buildIcs(input): string`**

```ts
buildIcs({
  doc,
  locale,
  parts,       // Part[]
  uidBase,     // string
  now,         // epoch ms, injected so tests are deterministic
  sequence = 0,
  url?,
})
```

- Follow RFC 5545. Lines end with **CRLF**.
- **Line folding:** a line longer than 75 **octets** (UTF-8 bytes) is folded with CRLF + one space. Never split inside a multi-byte character.
- **Escaping text values:** `\` → `\\`, `;` → `\;`, `,` → `\,`, a newline → `\n`.
- **Structure:**

  ```
  BEGIN:VCALENDAR
  VERSION:2.0
  PRODID:-//Taklifnoma//Invitation//EN
  CALSCALE:GREGORIAN
  METHOD:PUBLISH
  BEGIN:VTIMEZONE
  TZID:Asia/Tashkent
  BEGIN:STANDARD
  DTSTART:19700101T000000
  TZOFFSETFROM:+0500
  TZOFFSETTO:+0500
  TZNAME:+05
  END:STANDARD
  END:VTIMEZONE
  BEGIN:VEVENT          (one per part)
  UID:{uidBase}-{part.id}@taklifnoma
  DTSTAMP:{now as UTC YYYYMMDDTHHMMSSZ}
  SEQUENCE:{sequence}
  DTSTART;TZID=Asia/Tashkent:{local start}
  DTEND;TZID=Asia/Tashkent:{local end}
  SUMMARY:{label — title}
  LOCATION:{venue name, address}
  GEO:{lat};{lon}       (only when geo exists)
  URL:{url}             (only when given)
  END:VEVENT
  END:VCALENDAR
  ```

- **Tests:**
  - a snapshot of the full output for the golden document, with fixed `now`;
  - a folding test with a long Cyrillic `SUMMARY`: no line is longer than 75 bytes, and unfolding restores the text exactly;
  - an escaping test.
- The `.ics` file will be served by the public app's server route (T-030). This task only builds the string.

## 9. Process (No-Actions mode)

1. Use small commits with no attribution, for example:
   - `feat(kit): add transliteration and apostrophe utils`
   - `feat(kit): add tashkent date formatting`
   - `feat(kit): add binding resolver`
   - `feat(kit): add map and calendar links`
2. `pnpm -C code verify` must print `verify: PASSED`.
3. Squash-merge locally per `AGENTS.md` §6.7, with the message `feat(kit): add text, date and link utilities`. Then push `main` and delete the branch.

## 10. Report

Write `tasks/reports/T-011.md` using the template. Include:

- the test count per file;
- any transliteration pair you could not make pass, with the reason;
- every place where you interpreted this spec.

Commit the report in the workspace repo (`docs: add T-011 report`) and push.
