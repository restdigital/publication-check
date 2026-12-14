# Launch checklist

Mark each control OK / FIX / NOT APPLICABLE / UNVERIFIED with its proof. Skip what does not apply and say so.

## Block release if any of these is true
A private key is exposed. A user can read or change another user's data. HTTPS is missing or broken. Private tables have no row-level security. Consent trackers fire before consent. Fees are hidden or misleading. The purchase flow is broken.

## 1. Technical security
- HTTPS everywhere, HTTP redirects, no mixed content.
- Security headers: CSP, nosniff, Referrer-Policy, frame protection.
- Secrets server side only; build and repository contain none.
- Server-side validation; a modified request is rejected.
- Every resource checks identity and ownership (account B cannot touch A).
- Parameterized queries, escaped output.
- Cookies Secure, HttpOnly, SameSite; CSRF protection with cookie auth.
- No critical dependency alert; unused packages removed.
- CORS limited to needed origins.
- Uploads: size, real format, renamed, isolated storage.
- Rate limits on login, emails and forms.
- Admin accounts with MFA; no exposed internal panel.
- Production mode: no debug, no published `.env`, quiet logs.
- Sending domain has SPF, DKIM, DMARC.

## 2. Data
- Only the public key in the browser; service key server side.
- Row-level security on every exposed table, one policy per action, tested both ways.
- Storage buckets have their own rules.
- Auth redirects, session expiry, reset and logout tested.
- Backups exist and a restore was tried.
- Logs never contain passwords or tokens.
- Separate environments and a rollback.

## 3. Law and trust (France / EU)
- Legal notice, privacy policy, terms; for stores also refunds, 14-day withdrawal with its online button (since 19 June 2026), consumer mediator.
- Cookie refusal as easy as acceptance, choice editable on every page.
- Forms: notice at collection, unticked boxes, minimal data.
- Third-party tools and non-EU transfers listed.
- No dark pattern, fake urgency, hidden fee, fake review or unprovable claim.
- Licences for images, video and fonts.
- Unsubscribe link in marketing emails; account deletion path.
- Data breach procedure (report within 72 h when there is a risk).

## 4. UX, SEO, conversion
- One clear main action, usable with a thumb.
- Unique title and description per page, social image, favicon.
- sitemap.xml, robots.txt, canonical, private pages noindex.
- Real 404 status; no broken link.
- Contrast, keyboard navigation, visible focus, alt text, 200% zoom.
- LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less.

## 5. Real tests
- Forms: empty, invalid, too long, server error, double click, success, mobile.
- Test purchase then refund; totals and invoice correct.
- Emails actually received.
- Webhooks signed; a replay creates no duplicate.
- Private window: no tracker before consent.
- Domain and DNS protected by MFA.
