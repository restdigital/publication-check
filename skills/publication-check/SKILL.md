---
name: publication-check
description: "Gate before anything goes live: website, store, app, API or SaaS. Scans for leaked secrets, probes a local copy, checks EU/French legal pages, runs Lighthouse and link checks, then gives one verdict: ready, fix first, or blocked. Use when the user says publish, deploy, launch, go live, security test, pre-launch audit, or asks if the site can be posted."
---

# Publication check

One gate before going live. Run the checks that exist, say what could not be tested, and block the release while anything is open. Answer in the user's language.

## 0. Frame it
- Write first: `Done = verdict in <project>/a_valider/check-YYYY-MM-DD/VERDICT.md, every point with its proof`. A justified BLOCKED is a valid end of the check.
- Targets: source folder, build (`dist`, `build`, `out`), and the URL if one exists. Prefer preview over production.
- Test only what the user owns or is allowed to test.

## 1. Automatic checks (blocking)
1. Security and legal, one command:
   `python <skill>/scripts/scan_securite.py <source> --dist <build> [--ecommerce] --rapport <report.md>`
   App with an API already running locally: `--url http://127.0.0.1:<port>/` instead of `--dist`. Exit code 1 = FAIL. Each failed line carries its fix. The scripts write their reports in French.
   - Static: secret keys in source, build and git history, published `.env`, source maps and `.git` in the build, invented packages, `npm audit` (critical or high blocks), unsigned webhooks.
   - Local probes: headers, cookies, CORS, exposed files, secrets in served JS, error traces, reflected XSS, open admin routes, rate limit.
   - EU/French legal: legal notice, privacy, trackers before consent, pre-ticked boxes; stores also terms, 14-day withdrawal and the online withdrawal button, mediator, prices with tax and shipping. `--pas-ecommerce` for B2B only.
   - A key already revoked but still in git history: add the commit to `<source>/securite/cles-revoquees.txt`.
   - Probes refuse anything but localhost. A remote `--url` sends one headers request.
2. Quality: the project's own pre-release script if it has one, otherwise `npx lighthouse <url>` and `npx linkinator <url> --recurse`. Mobile score 95 or more, no broken internal link. A tool that crashes is UNVERIFIED, never OK.

## 2. Depending on the project
| The project has | Also do |
|---|---|
| Server code, accounts, payments | A source security review (a security-audit skill if installed, else read auth, payment and form files and list them) |
| A database such as Supabase | Row-level security test with three profiles: visitor, user A, user B |
| Public pages | SEO check of each page that matters: title, description, structure |

A static page with no form and no account: steps 1 and 3 are enough.

## 3. Manual checklist
Load `references/checklist.md`, run the blocks that apply, and mark each control OK / FIX / NOT APPLICABLE (why) / UNVERIFIED, with the proof. Every item the scripts left "to verify" becomes a real test here.

## 4. Verdict
1. One line: **READY**, **FIX FIRST** or **BLOCKED** (name the point), then one plain sentence on what it means.
2. Blocking points, then the rest by severity, each with the fix and where to apply it.
3. What could not be tested and the exact test to run.

A failed check means at best FIX FIRST. An exposed key or password, an open admin or open database rules mean BLOCKED. READY needs both automatic checks passed and every "to verify" tested. Legal points are facts and when to ask a professional, never final advice.

## Never
- Publish with a failed or unfinished point.
- Show, copy or store a found key: file and line only, and say to revoke it.
- Attack a site the user does not own, or production without permission.
- Create an account, type a key or buy credits.
