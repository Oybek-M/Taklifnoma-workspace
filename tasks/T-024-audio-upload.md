# T-024 — Media: audio upload (MVP, audio only)

> **O'zbekcha mazmuni:**
> - Egasi o'z musiqasini (mp3/m4a/aac/ogg, ≤10 MB, ≤6 daqiqa) yuklaydi.
> - Server faylni tekshiradi va ffmpeg bilan 128 kbps MP3 ga o'tkazadi; teglar o'chiriladi, ovoz balandligi normallashtiriladi.
> - Fayl diskka `sha256` nomi bilan saqlanadi.
> - Public snapshot'da taklifnomadagi audio uchun URL qaytariladi.
> - Rasm pipeline'i keyinroq qilinadi.

- **Executor:** Sonnet 5.5 (High) or Gemini. Security-sensitive, so Opus review is mandatory.
- **Phase:** H1, backend track.
- **Worktree:** `code-api/`.
- **Depends on:** T-022 (merged). T-023 should be merged first if possible, to avoid merge conflicts in `Program.cs`.

## 0. Start here

1. **Working directory.** Check that your current directory is the workspace root.
2. **Read:**
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §12.6 and §12.7;
   - `tasks/reports/T-022.md`;
   - the `Music` schema in `code-api/packages/kit/src/schema/theme.ts` (`source: 'upload'` + `assetId`).
3. **Prepare the worktree:** `git -C code-api fetch origin && git -C code-api switch -c task/T-024-audio origin/main`. Then run `pnpm -C code-api install` and `verify`.
4. **ffmpeg:**
   - Check `ffmpeg -version` and `ffprobe -version`.
   - If they are missing, install with `winget install --id Gyan.FFmpeg -e --accept-source-agreements --accept-package-agreements`. If that is not possible, continue and follow the skip rule in §5.
   - Record which happened in the report.

## 0a. Review follow-up from T-023 (small, own commit `fix(api): harden csv export`)

In the RSVP CSV export, formula-injection escaping also has to cover cells that start with a tab (`\t`) or a carriage return (`\r`), per OWASP. Phone numbers are the exception: keep a leading `+` unescaped when the cell matches `^\+\d{7,15}$`, because those are numbers, not formulas. Add two tests.

## 1. Storage (`IBlobStore`)

**Interface** in Application:

```csharp
Task PutAsync(string key, Stream content, CancellationToken ct);
Task<Stream?> OpenReadAsync(string key, CancellationToken ct);
Task DeleteAsync(string key, CancellationToken ct);
bool Exists(string key);
```

**`LocalDiskBlobStore`** in Infrastructure:
- The root comes from `Media:Root`. Development default: `<repo>/.data/media`; add `.data/` to `.gitignore`. Production example: `/var/lib/taklifnoma/media`.
- **Path safety:** keys look like `audio/{ownerId}/{sha256}.mp3`. Validate each key with a strict regex, then resolve the full path and assert that it stays under the root. A traversal attempt → `ArgumentException`.
- **Writes are atomic:** write a temp file in the same directory, then move it into place.

## 2. Audio pipeline (`AudioIngestService`)

1. **Upload limits.** Use `[RequestSizeLimit(10 MiB + small overhead)]` and `MultipartBodyLengthLimit`. A file over 10 MiB → **413**.
2. **Quarantine.** Copy the upload to a temp file in `Media:Quarantine` (default `<root>/../quarantine`). **Never trust** the file name or the `Content-Type`.
3. **Magic bytes.** Accept only:
   - MP3: `ID3`, or a frame sync `0xFFE` in the first bytes;
   - M4A/AAC: `ftyp` at offset 4 with brand `M4A `, `mp42`, `isom` or `dash`; also ADTS `0xFFF1`/`0xFFF9`;
   - OGG: `OggS`.

   Anything else → 415 `MEDIA_UNSUPPORTED`.
4. **Probe.** Run `ffprobe -v error -show_entries format=duration:stream=codec_type -of json <file>`:
   - there must be exactly one audio stream; a video stream is allowed only as cover art and is dropped;
   - duration > 360 s → 422 `MEDIA_TOO_LONG`.
5. **Transcode.** Run `ffmpeg -nostdin -hide_banner -y -i <in> -vn -map_metadata -1 -ac 2 -ar 44100 -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:a libmp3lame -b:a 128k <out.mp3>`.
   - Use `ProcessStartInfo` with an `ArgumentList`, **never** a string-concatenated command line.
   - Timeout of 60 s → kill the process → 422 `MEDIA_PROCESSING_FAILED`.
   - At most 2 jobs at the same time, through a `SemaphoreSlim`.
   - Note in a code comment: in production the container has no outbound network.
6. **Store and record.**
   - Compute the SHA-256 of the **output**; the key is `audio/{ownerId}/{sha}.mp3`.
   - If the same owner already has the same hash → return the existing `MediaAsset` (deduplication).
   - Otherwise store it and insert a `MediaAsset { Kind = Audio, Mime = "audio/mpeg", Bytes, Sha256, DurationMs, StoragePath = key, OriginalName (trimmed, ≤200, never used as a path) }`.
7. **Clean up.** Delete the quarantine and temp files in `finally`.
8. **Quota.** The total audio bytes per owner may not exceed 50 MiB (non-deleted assets) → 422 `MEDIA_QUOTA`.

## 3. Endpoints

**Owner** (cookie + CSRF):

| Method | Path | Behaviour |
|---|---|---|
| POST | `/api/media/audio` | multipart: `file`, `rightsConfirmed=true` (required; otherwise 422 `MEDIA_RIGHTS_REQUIRED`). Returns 201 `{ id, durationMs, bytes, url }`. Audit `media.upload` |
| GET | `/api/media?kind=audio` | the caller's assets |
| DELETE | `/api/media/{id}` | Owner or Admin, otherwise 404. Soft delete. Delete the file from disk only if no other non-deleted asset uses the same key. Audit |

**Serving files:**
- `GET /media/{**key}`, anonymous.
- **Development** serves it from the blob store with `enableRangeProcessing: true`.
- **Production** serves it through Nginx `alias` (T-040). This endpoint still works there, as a fallback.
- **Headers:**
  - `Cache-Control: public, max-age=31536000, immutable`;
  - `Content-Type: audio/mpeg`;
  - `X-Content-Type-Options: nosniff`.
- Only keys that match the regex; anything else → 404.
- The `url` returned by the API is `{Media:PublicBaseUrl}/{key}` (Development: `/media/{key}`).

**Public snapshot (T-022):**
- If the doc has `music.source == 'upload'`, look up that asset; it must belong to the invitation owner and not be deleted.
- Add `"assets": { "<assetId>": { "url": "...", "mime": "audio/mpeg" } }` to the response.
- If the asset is missing → omit it, and the renderer simply plays no music.
- **Validate on publish:** if an uploaded `assetId` does not exist, or belongs to another user → 422 `DOC_ASSET_MISSING`.

## 4. Library music placeholder

There is no library yet. If `music.source == 'library'`, the snapshot leaves the URL out. Document this in the report. The Yor-yor placeholder for the real invitation will be an **upload** by the owner.

## 5. Tests

**Unit tests (no Docker):**
- the magic-byte sniffer: a table of headers, each one accepted or rejected;
- the blob store rejects `../`, absolute paths and odd characters;
- the atomic write;
- the key regex.

**Integration tests (`Category=Db`):**
- happy path: upload → 201 → `GET /media/...` returns 200 with `audio/mpeg`, and a Range request returns 206;
- dedupe returns the same id;
- `rightsConfirmed` missing → 422;
- 11 MiB → 413;
- a `.txt` renamed to `.mp3` → 415;
- too long → 422;
- quota exceeded → 422;
- IDOR on delete → 404;
- publish with a missing `assetId` → 422;
- the public snapshot includes `assets`.

**Generating fixtures.** Create the audio fixtures at test time with ffmpeg (`-f lavfi -i sine=frequency=440:duration=2`, and `duration=400` for the too-long case).
- **Do not commit audio files to git.**
- If ffmpeg is not on PATH, the tests that need it are skipped through a custom `[FfmpegFact]` that calls `Assert.Skip` with a clear message. All other tests still run.
- `verify` must stay green either way. Write the number of skipped tests in the report.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(api): add audio upload with ffmpeg transcoding`.

## 7. Report

Write `tasks/reports/T-024.md` with:
- the ffmpeg version, or why it was skipped;
- the endpoints and error codes;
- the test counts (run / skipped);
- every interpretation of this spec.

Commit it in the workspace (`docs: add T-024 report`). Run `git pull --rebase` first, then push.
