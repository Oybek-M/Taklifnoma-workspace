# T-040a — Deploy review fixes (media access, cache key, project name, headers)

> **O'zbekcha mazmuni:** T-040 review'ida topilgan, real deploy'da sinadigan xatolarni tuzatish.
> - Nginx Docker volume papkasini o'qiy olmaydi, shuning uchun musiqa ishlamaydi.
> - Nginx keshi har bir `?to=` uchun alohida yozuv yaratadi.
> - Compose loyiha nomi aniq belgilanmagan.
> - Ba'zi `location` bloklarida HSTS header'i yo'qolib qoladi.

- **Executor:** Gemini 3.8 Flash, or Sonnet 5.5 (Medium).
- **Worktree:** `code-api/`.
- **Depends on:** T-040 (merged, `b17c3e1`).
- **Not allowed:** connecting to the VPS.

## 0. Start here

1. Read `AGENTS.md`, this file and `tasks/reports/T-040.md`.
2. Run `git -C code-api fetch origin && git -C code-api switch -c task/T-040a-deploy-fixes origin/main`, then `install` and `verify`.

## 1. BLOCKER — Nginx cannot read the media volume

**The problem.** `location /media/` uses `alias /var/lib/docker/volumes/taklifnoma_taklifnoma_media/_data/`.
- `/var/lib/docker` and `/var/lib/docker/volumes` are owned by root with mode `710`/`700`, so the `www-data` Nginx workers cannot traverse them. Every media request would return 403/404.
- The runbook's `chmod 755 …/_data` does not help, because the parent directories still block access. Loosening Docker's own directories is not acceptable.

**Fix.**
- Proxy `/media/` to the API, which already serves media with Range support, `immutable` and `nosniff` (T-024):

  ```nginx
  location /media/ {
      proxy_pass http://127.0.0.1:5310;
      proxy_set_header Host $host;
      proxy_http_version 1.1;
      proxy_set_header Range $http_range;
      proxy_set_header If-Range $http_if_range;
      proxy_buffering on;
  }
  ```

- **No Nginx cache for media.** The browser caches it, because the files are `immutable` and the audio is about 3 MB.
- Remove the `chmod` step from `deploy/README.md`, and explain the choice in one sentence.

## 2. Compose project name

- Add `name: taklifnoma` at the top of `deploy/docker-compose.prod.yml`.
- **Why:** with `-f deploy/docker-compose.prod.yml` the project name defaults to the compose file's directory (`deploy`). Manual commands from the runbook, such as `docker compose logs`, would then target a different project than the scripts, which pass `-p`.
- Make the scripts and the README consistent: either rely on `name:` everywhere, or keep `-p taklifnoma` everywhere. Prefer `name:` and drop `-p`.
- The volume names become `taklifnoma_taklifnoma_media` and `taklifnoma_taklifnoma_pg`. Check that `backup.sh` uses the right name.

## 3. Nginx cache key must ignore `to`

The default key is `$scheme$proxy_host$request_uri`, so every personalised link (`?to=Ali`, `?to=Vali`) creates its own cache entry. That defeats the cache; the SSR HTML is identical for every guest (T-030). In the public `location /`, set:

```nginx
proxy_cache_key "$scheme$host$uri|g=$arg_g|lang=$arg_lang";
proxy_cache_valid 200 60s;
proxy_cache_valid 404 410 10s;
```

Add a comment saying the key must match the Nitro cache-key middleware (`to` excluded).

## 4. `add_header` inheritance

- In Nginx, an `add_header` inside a `location` drops **all** the `add_header` lines inherited from the server level. With the current file, `HSTS` and the other security headers disappear on `/media/` and on any location that adds its own headers.
- **Fix:** move the server-level headers into `deploy/nginx/taklifnoma-security-headers.conf` and `include` it in the server block **and** in every location that has its own `add_header`. With §1, `/media/` has no `add_header` of its own any more. Use `always` on the security headers.

## 5. Checks

- Run `nginx -t` in the `nginx:1.27` container again.
- `docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env.prod.example config` must show `name: taklifnoma`.
- **Local smoke test:**
  1. `up -d`, then migrate;
  2. upload an audio file through the API: log in with the seed admin from the example env, sending the CSRF header and an Origin that matches;
  3. `curl -H "Range: bytes=0-99" http://127.0.0.1:5310/media/<key>` → 206;
  4. if practical, also run a temporary `nginx:1.27` container with the config, pointed at the host API, and `curl` `/media/<key>` through it → 206;
  5. `down -v`.
- Update the "commands for Oybek" list in the report.

## 6. Process

1. Use small commits with no attribution.
2. `pnpm -C code-api verify` must print `PASSED`.
3. Integrate per `AGENTS.md` §6.7 with the message `fix(deploy): proxy media through api and fix nginx cache key`.

## 7. Report

Write `tasks/reports/T-040a.md` with:
- the changes;
- the smoke-test output (short);
- the final, ordered VPS command list for Oybek.

Commit it in the workspace (`docs: add T-040a report`). Run `git pull --rebase` first, then push.
