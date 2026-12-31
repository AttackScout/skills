---
name: attackscout-security-headers
description: Check a website's HTTP security headers with curl -I (HSTS, Content-Security-Policy, X-Content-Type-Options, X-Frame-Options or frame-ancestors, Referrer-Policy, Permissions-Policy, cross-origin policies, cookie flags, version banners) and give copy-ready fixes for nginx, Apache, Caddy, Cloudflare and Next.js. Replaces scripts that relied on the discontinued securityheaders.com API; MDN HTTP Observatory gives a free graded second opinion. Use when the user asks to check or fix security headers, get an A grade, harden a site before launch, or when a script calls api.securityheaders.com.
license: MIT
compatibility: Needs curl and internet access. The graded second opinion uses the public MDN HTTP Observatory API.
metadata:
  author: AttackScout
  version: "1.0.1"
---

# Security headers with curl

Replace `https://example.com` with the page to check. Check the final page after redirects, and also the redirect itself: HSTS on the first `http://` hop is ignored by browsers, but it must be on the HTTPS responses.

## Why not securityheaders.com

The securityheaders.com API is discontinued: its API page says the service no longer sells or renews subscriptions, and the shutdown of the remaining keys was announced for April 2026. A call without a valid key now returns HTTP 200 with the body `API key invalid or expired` and no `x-grade` header, so a script that greps `x-grade` silently gets nothing. The website itself still works in a browser. Use the steps below instead.

## 1. Fetch the headers

```bash
curl -sSIL https://example.com | sed -E 's/^([Ss][Ee][Tt]-[Cc][Oo][Oo][Kk][Ii][Ee]: *[^=;]+)=[^;]*/\1=(hidden)/' \
  | grep -iE '^HTTP/|strict-transport|content-security|x-content-type|x-frame|referrer-policy|permissions-policy|cross-origin|set-cookie|^server:|x-powered-by'
curl -sI http://example.com | grep -iE '^HTTP/|^location'   # must redirect to https://
```

The `sed` hides cookie values: a session cookie is a secret, only its name and flags matter here. Keep it in every command that prints headers.

Some servers answer `HEAD` differently from `GET`. If a header seems missing, confirm with a `GET`, with the same mask:

```bash
curl -sS -D - -o /dev/null https://example.com | sed -E 's/^([Ss][Ee][Tt]-[Cc][Oo][Oo][Kk][Ii][Ee]: *[^=;]+)=[^;]*/\1=(hidden)/'
```

## 2. Grade each header

| Header | Expected | Severity if missing or wrong |
|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` (add `preload` only if every subdomain serves HTTPS) | High |
| `Content-Security-Policy` | At least `default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'`; no `'unsafe-inline'` in `script-src` if you can avoid it | High |
| `X-Content-Type-Options` | `nosniff` | Medium |
| Clickjacking | `X-Frame-Options: DENY` (or `SAMEORIGIN`) or CSP `frame-ancestors` | Medium |
| `Referrer-Policy` | `strict-origin-when-cross-origin` or stricter | Low |
| `Permissions-Policy` | Deny what you do not use: `camera=(), microphone=(), geolocation=()` | Low |
| `Cross-Origin-Opener-Policy` | `same-origin` (check that OAuth or payment pop-ups still work) | Low |
| `Set-Cookie` | `Secure; HttpOnly; SameSite=Lax` on session cookies | High |
| `Server`, `X-Powered-By` | No version number | Low |
| `X-XSS-Protection` | Absent or `0`; the old filter is removed from browsers | Info |

## 3. Fixes

nginx (in the `server` block for 443; `always` also covers error pages):

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header Content-Security-Policy "default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'" always;
server_tokens off;
```

An `add_header` inside a `location` block cancels all the ones inherited from `server`: repeat them, or use an include file.

Apache (`mod_headers`):

```apache
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "DENY"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
Header always set Content-Security-Policy "default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'"
ServerTokens Prod
```

Caddy: a `header { ... }` block with the same names. Cloudflare: Rules, Transform Rules, Modify Response Header. Next.js: `headers()` in `next.config.js`. Netlify and Vercel: `_headers` / `vercel.json` `headers`.

Roll out a new CSP as `Content-Security-Policy-Report-Only` first, watch the browser console on every page type (home, login, checkout, embedded videos, analytics), then switch to the enforcing header.

## 4. Re-check, and a graded second opinion

Re-run step 1 after the deployment, on the CDN URL as well as the origin.

For a graded score, the free [MDN HTTP Observatory](https://developer.mozilla.org/en-US/observatory) has a v2 API that worked without a key when this skill was written (a host gets a new result at most every 60 seconds):

```bash
curl -s -X POST 'https://observatory-api.mdn.mozilla.net/api/v2/scan?host=example.com'
# {"grade":"A+","score":...,"tests_failed":0,"details_url":"https://developer.mozilla.org/en-US/observatory/analyze?host=example.com",...}
```

The [Observatory FAQ](https://developer.mozilla.org/en-US/observatory/docs/faq) documents this API. Other options: the securityheaders.com website in a browser, or the free [AttackScout security headers check](https://attackscout.com/en/tools/security-headers-check?utm_source=skill&utm_campaign=attackscout-security-headers), which also reports SPF, DMARC and the certificate of the same domain.

## Report

For each header: present or missing, the exact value seen, the severity and the line to add. Quote the `curl` output, never a cookie value. Say which URL was checked and whether a CDN sits in front.
