# T-004 — GitHub CI: full-history secret scan and the first real CI run

> **O'zbekcha mazmuni:**
> - **To'xtatib qo'yilgan vazifa:** faqat GitHub Actions akkauntda yoqilgandan keyin ishga tushiriladi. Actions o'chiq bo'lsa, vazifa birinchi qadamdayoq to'xtaydi.
> - Secret skaneri butun git tarixini tekshiradigan qilinadi.
> - CI birinchi marta GitHub'da haqiqatan ishga tushadi.
> - Dependabot va SPDX tuzatishlari T-003 da qilingan.

- **Executor:** Gemini 3.8 Flash (Gemini CLI), or Sonnet 5.5 (Medium).
- **Phase:** H0 (parked).
- **Depends on:**
  - T-003 (merged);
  - **GitHub Actions enabled for the `Oybek-M` account.** The owner does this by hand.
- **Allowed:**
  - a branch and a PR;
  - merging it **only after all CI jobs are green**;
  - listing (not merging) Dependabot PRs.
- **Not allowed:** product code changes, repository settings, merging Dependabot PRs, starting servers.

## 0. Start here (exact order)

1. **Working directory.** Check that your current directory is the workspace root `C:\Users\Oybek\Documents\Projects programming\Custom\Taklifnoma`. If it is anything else, stop and tell the owner.
2. **Read:**
   - `AGENTS.md` §2 and §6. Note §6.7: with Actions available, merge only after every CI job is green.
   - This file.
   - `tasks/reports/T-002.md` and `tasks/reports/T-003.md`.
3. **Gate — Actions must work.** Run `gh workflow run ci.yml -R Oybek-M/Taklifnoma --ref main`.
   - If it prints `HTTP 422: Actions has been disabled for this user`, **stop now, change nothing**, and tell the owner in Uzbek that GitHub Actions is still disabled on the account.
   - Otherwise, wait for that run to finish (`gh run watch`, or poll `gh run list --workflow ci.yml --limit 1` about every 60 s). This is the first real CI run. Note which jobs fail and why (`gh run view <id> --log-failed`).
4. Update `main` and create a branch: `git -C code switch main && git -C code pull && git -C code switch -c task/T-004-github-ci`.

**Shell notes (Windows):**
- Run POSIX commands through `"C:\Program Files\Git\bin\bash.exe" -lc "<command>"`.
- Quote paths, because the workspace path contains a space.
- Use `git -C code ...` for the product repo.

## 1. Changes

### 1.1 Secret scanning over the full history (`.github/workflows/ci.yml`, job `secrets`)

The current `gitleaks/gitleaks-action` step has two problems:
- On push and PR events it scans only the new commits, not the full history that T-002 required.
- On PRs it calls the GitHub API, which needs more token permission than our `contents: read`.

**Fix:** run the gitleaks **CLI** over the full history on every event, with no API token.

- Use the official container image, pinned to an **exact** release tag. Look the tag up with `gh api repos/gitleaks/gitleaks/releases/latest --jq .tag_name`.
- Example (verify the subcommand and flags against `gitleaks --help` for that version):
  ```yaml
  - uses: actions/checkout@v7
    with:
      fetch-depth: 0
  - name: Gitleaks (full history)
    run: docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:vX.Y.Z git /repo --redact --no-banner --verbose
  ```
- If git inside the container refuses the mounted repo ("dubious ownership"), solve it properly. Either run the container as the runner user (`--user "$(id -u):$(id -g)"`), or configure `safe.directory` for that one command.
- Remove the `GITHUB_TOKEN` env from this job.
- **Proof that it really scanned:**
  - the job log must show the number of commits scanned;
  - that number must equal `git -C code rev-list --count HEAD` on the branch.
  - Put both numbers in the report.

## 2. Process

1. Commit with no attribution, for example `ci: scan full history with gitleaks cli` and `ci: run the workflow fixes found in the first real run`. Then push and open the PR:
   `gh pr create --base main --title "ci: review fixes" --body "<neutral description>"`
2. Wait for all checks: `gh pr checks <n> --watch`, or poll.
   - If a job fails — including failures that already existed in the gate run in §0.3 — fix it in this PR, provided the fix is CI configuration. Allowed examples: a missing permission, a wrong path, a Linux-only issue in the workflow.
   - If the fix would need product code or anything outside scope, **leave the PR open**, stop, and report.
3. Merge **only when every job is green**: `gh pr merge <n> --squash --delete-branch`, with no attribution in the message.
4. `git -C code switch main && git -C code pull`, then confirm that the run on `main` succeeds: `gh run list --workflow ci.yml --branch main --limit 1`.
5. **Dependabot.** Once Actions works, Dependabot will open PRs. **Do not merge them.** List them in the report: title, ecosystem and CI status.

## 3. Report

Write `tasks/reports/T-004.md` using the template. Include:

- the result of the §0.3 gate run, and which jobs failed before your fixes;
- per-job durations and the total CI wall time on `main`;
- the gitleaks version, and the two "commits scanned" numbers;
- whether the Linux `web` job still prints the nitro `cache-driver.mjs ... could not be resolved` warning. Check with `gh run view <id> --log | grep -i cache-driver`;
- the open Dependabot PRs (not merged).

Commit the report in the workspace repo (`docs: add T-004 report`) and push.
