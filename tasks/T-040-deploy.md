# T-040 — Production deploy: Dockerfiles, compose, Nginx, TLS, backup, runbook

> **O'zbekcha mazmuni:**
> - Ishga tushirish uchun kerakli hamma narsa repo'da tayyorlanadi: Dockerfile'lar (api, public), production compose, Nginx konfiguratsiyasi, deploy va backup skriptlari, runbook.
> - VPS'ga ulanish va buyruqlarni ishga tushirishni **Oybekning o'zi** bajaradi. SSH kalitining passphrase'i faqat unda.
> - Agent VPS'ga hech qachon ulanmaydi.

- **Executor:** Sonnet 5.5 (High) or Gemini. Infra-sensitive, so Opus review is mandatory.
- **Phase:** H1.
- **Worktree:** `code-api/`. It touches `deploy/`, `apps/api` and `apps/public`; there is no conflict with the frontend track as long as T-030 has merged, or rebase carefully.
- **Depends on:** T-024 (merged). T-030 should be merged before the real deploy. The files can be written before that.
- **Not allowed:**
  - connecting to the VPS (`ssh`, `scp`) or running anything there;
  - real secrets in git;
  - binding any port to `0.0.0.0`;
  - touching host PostgreSQL 16 or the iBOS Nginx sites.

## 0. Start here

1. Read:
   - `AGENTS.md`;
   - this file;
   - `docs/02-REJA.md` §6 and §18, the VPS facts table (watchtower, UFW bypass, used ports);
   - `tasks/reports/T-021.md` … `T-024.md`, plus `T-030.md` if it exists.
2. Run `git -C code-api fetch origin && git -C code-api switch -c task/T-040-deploy origin/main`, then `install` and `verify`.

## 1. Review follow-ups from T-024 (own commit `fix(api): harden ffmpeg process handling`)

1. On an ffprobe timeout, kill the process tree, exactly as the transcode path does.
2. Add the config overrides `Media:FfmpegPath` and `Media:FfprobePath`. When they are set, use them and skip the locator.
3. When the redirected stdout and stderr are both read, read them concurrently, so a full pipe buffer cannot deadlock the process. Add a test with a large stderr output if practical.

## 2. Dockerfiles

**`apps/api/Dockerfile`:**
- **Multi-stage:**
  - build on `mcr.microsoft.com/dotnet/sdk:10.0`;
  - run on `mcr.microsoft.com/dotnet/aspnet:10.0` (Debian based, so ffmpeg is available through apt).
- In the runtime stage: `apt-get install -y --no-install-recommends ffmpeg && rm -rf /var/lib/apt/lists/*`.
- Run as a non-root user (`app`, uid 10001).
- `ASPNETCORE_URLS=http://+:8080`; health check `curl -f http://localhost:8080/health/live`, or a tiny `HEALTHCHECK` that uses `wget`/`dotnet`; pick a tool that exists in the image.
- The build context is the repo root, because the Application project embeds `packages/kit/schema/*.json`. Add a `.dockerignore` that excludes `node_modules`, `bin`, `obj`, `.data` and `.git`.

**`apps/public/Dockerfile`:**
- Node 24 slim, with pnpm through corepack.
- Install with `pnpm install --frozen-lockfile --filter @taklifnoma/public...`, then `pnpm --filter @taklifnoma/public build`.
- The runtime runs `node .output/server/index.mjs` as a non-root user.
- `PORT=3000`.

**Studio:** no container. Its `nuxt generate` output is built in the deploy script and copied to `/var/www/taklifnoma/studio`, then served by Nginx.

## 3. `deploy/docker-compose.prod.yml`

**Services:**

| Service | Image / build | Ports | Memory | Notes |
|---|---|---|---|---|
| `db` | `postgres:18` | **none** published | 768m | volume `taklifnoma_pg`; healthcheck `pg_isready` |
| `api` | build `apps/api/Dockerfile` | `127.0.0.1:5310:8080` | 512m | depends on db (healthy); volume `taklifnoma_media:/var/lib/taklifnoma/media` |
| `public` | build `apps/public/Dockerfile` | `127.0.0.1:3310:3000` | 384m | `NUXT_API_INTERNAL_BASE=http://api:8080` |

**For every service:**
- `restart: unless-stopped`;
- label `com.centurylinklabs.watchtower.enable=false`;
- the log driver `json-file` with `max-size: 10m` and `max-file: 3`.

**Networks:**
- `internal` for db and api, with `internal: true` so it has no egress. ffmpeg in the API therefore has no outbound network.
- `edge` for api and public, so that public can reach the API.

Note in the README: with `internal: true` the API cannot reach the internet at all. That is fine for now, but Telegram notifications or anything else external will need a change later.

**Environment:** comes from `deploy/.env.prod`, which is **git-ignored**. Commit `deploy/.env.prod.example` with every key and placeholder values:
- `POSTGRES_*`;
- `ConnectionStrings__Default`;
- `Seed__AdminEmail`, `Seed__AdminPassword`;
- `Security__IpHashKey`;
- `Public__BaseUrl=https://taklif.2007.uz`;
- `Media__Root=/var/lib/taklifnoma/media`;
- `Media__PublicBaseUrl=https://taklif.2007.uz/media`;
- `ASPNETCORE_ENVIRONMENT=Production`;
- `NUXT_PUBLIC_SITE_URL`.

**Migrations:** a separate one-shot step, `docker compose run --rm api --migrate` (add a `--migrate` CLI switch to the API that applies the migrations and exits), or an `efbundle`. Choose one and document it. The API **must not** auto-migrate on normal startup in Production.

## 4. Nginx (`deploy/nginx/taklifnoma.conf`)

**This file is new and is never merged with the iBOS configs.** Write two server blocks for 443, plus 80 → 301:

**`taklif.2007.uz`:**
- `location /` → `proxy_pass http://127.0.0.1:3310`, with:
  - `proxy_cache taklif_public`, valid for 30–60 s;
  - `proxy_cache_lock on`;
  - `proxy_cache_use_stale error timeout updating`;
  - bypass the cache when the request has a cookie.
- `location /api/public/` → `proxy_pass http://127.0.0.1:5310`, with no cache at the Nginx level (the API sends its own headers).
- `location /media/` → `alias /var/lib/docker/volumes/<project>_taklifnoma_media/_data/`, with:
  - `add_header Cache-Control "public, max-age=31536000, immutable"`;
  - `add_header X-Content-Type-Options nosniff`;
  - `types { audio/mpeg mp3; }`;
  - `default_type application/octet-stream`.
  - Range works by default. Alternatively proxy to the API; choose and document. The alias path must match the real volume path, which the runbook explains how to find.
- `location /api/` (anything that is not public) → `return 404` on this host.

**`app.taklif.2007.uz`:**
- `root /var/www/taklifnoma/studio`; `try_files $uri $uri/ /index.html`;
- `location /api/` → `proxy_pass http://127.0.0.1:5310`, with:
  - `proxy_set_header Host $host`;
  - `X-Forwarded-For $proxy_add_x_forwarded_for`;
  - `X-Forwarded-Proto $scheme`.
- `client_max_body_size 12m`.

**Both hosts:**
- TLS from certbot (`/etc/letsencrypt/live/taklif.2007.uz/`, with one certificate covering both names);
- HSTS `max-age=31536000` (no `preload` yet);
- `server_tokens off`;
- gzip for text types.

The `proxy_cache_path` lines go in `deploy/nginx/taklifnoma-cache.conf`, which is included from `http {}`. Explain where to put it.

**Do not rate-limit or block Telegram's crawler ranges** (`149.154.160.0/20`, `91.108.4.0/22`).

## 5. Scripts (`deploy/scripts/`, bash, `set -euo pipefail`, idempotent)

**`deploy.sh` runs on the VPS, by Oybek:**
1. `git pull --ff-only`;
2. backup first (`backup.sh`);
3. `docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env.prod build`;
4. migrate;
5. `up -d`;
6. wait for `/health/ready` through `curl http://127.0.0.1:5310/health/ready`, retrying for up to 60 s;
7. build the studio (`pnpm --filter @taklifnoma/studio generate` inside a throwaway `node:24` container) and `rsync` it to `/var/www/taklifnoma/studio`;
8. `nginx -t && systemctl reload nginx`.

**Rollback:** keep the previous image tags (`taklifnoma-api:prev`) and use `deploy.sh --rollback`.

**`backup.sh`:**
- `docker compose exec -T db pg_dump -Fc` → `/var/backups/taklifnoma/db-YYYYmmdd-HHMM.dump`;
- tar the media volume;
- keep 14 daily copies.
- Document a cron line, but do not install it.

**`restore.sh <dump>`:** restores into a **new** database `taklifnoma_restore_test` and prints row counts. This is the restore drill.

## 6. Runbook (`deploy/README.md`, Uzbek text with English commands)

Step by step, for Oybek:
1. **One-time setup:**
   - `git clone` with a read-only deploy key;
   - `cp deploy/.env.prod.example deploy/.env.prod` and fill it in (how to generate strong values: `openssl rand -base64 32`);
   - certbot (`certbot certonly --nginx -d taklif.2007.uz -d app.taklif.2007.uz`);
   - copy the Nginx files, `nginx -t`, reload.
2. The first deploy, the first admin login, and the restore drill.
3. Troubleshooting:
   - logs (`docker compose logs -f api`);
   - the ports used and why they are bound to 127.0.0.1;
   - the watchtower label.

## 7. Tests and checks

- `docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env.prod.example config` works. Add this to `verify`'s compose step.
- **Build both images locally:** `docker build -f apps/api/Dockerfile .` and `docker build -f apps/public/Dockerfile .`. Write the image sizes in the report.
  - If the public app fails to build because T-030 is not merged, note that and still build the API.
- **Smoke test locally:**
  - `up -d` with the example env (`ASPNETCORE_ENVIRONMENT=Production`, dummy secrets);
  - run the migrate step;
  - `curl` `/health/ready` → 200;
  - `curl` `/api/auth/me` → 401 JSON;
  - `docker compose down -v`.
  - Docker Desktop is allowed; stop the containers afterwards.
- `bash -n` on every script, and `shellcheck` if available.
- Nginx syntax: run `docker run --rm -v <conf>:/etc/nginx/conf.d/t.conf:ro nginx:1.27 nginx -t`, with dummy cert paths or a test variant of the file. Document the method.

## 8. Process

1. Use small commits with no attribution.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `feat(deploy): add production compose, nginx and deploy scripts`.

## 9. Report

Write `tasks/reports/T-040.md` with:
- the image sizes;
- the smoke-test output (short);
- the decisions (migrate method, media serving, cache bypass);
- **the exact command list for Oybek to run on the VPS**, in order.

Commit it in the workspace (`docs: add T-040 report`). Run `git pull --rebase` first, then push.
