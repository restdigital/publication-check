<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img src="assets/logo-dark.svg" width="240" alt="publication-check">
  </picture>
</p>

<h1 align="center">publication-check</h1>

<p align="center"><strong>One gate before your site goes live.</strong><br>Secrets, attack probes on a local copy, EU/French legal pages, then one verdict.</p>

## ✦ What it checks

| Area | What | How |
|:---|:---|:---|
| **Secrets** | Keys in code, build, served JavaScript and git history; published `.env`; source maps | Script |
| **Security** | Headers, cookies, CORS, exposed files, XSS, error traces, admin routes, rate limit | Script, localhost only |
| **Legal (EU / FR)** | Legal notice, privacy, consent, terms, withdrawal, mediator | Script |
| **Quality** | Lighthouse 95+ on mobile, no broken link | Lighthouse, linkinator |
| **Real use** | Forms, checkout, emails, database rules | Checklist with proof |

The verdict is **READY**, **FIX FIRST** or **BLOCKED**, each point with its fix.

## ✦ Install

```bash
npx skills add restdigital/publication-check
```

Or download [publication-check.zip](publication-check.zip) and upload it in your Claude skills settings. On claude.ai the scripts cannot run on your computer: use it in Claude Code, Codex or another local agent.

## ✦ Ask it

| You say | It does |
|:---|:---|
| "Can I put this site online?" | Full check and verdict |
| "Is my store legal?" | Legal block with `--ecommerce` |
| "Can someone see my keys with F12?" | Served JavaScript and source maps |

Needs Python 3 and Node. The scripts print their reports in French; the agent answers in your language. Not legal advice. Run it only on sites you own.

## ✦ License

[MIT](LICENSE)
