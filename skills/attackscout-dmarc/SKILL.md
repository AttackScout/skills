---
name: attackscout-dmarc
description: Check and fix a domain's SPF and DMARC records step by step with dig, from a missing record to an enforced p=quarantine or p=reject policy, without breaking legitimate mail. Covers multiple SPF records, the 10 DNS lookup limit, +all, DMARC tags (p, rua, adkim, aspf, pct), DKIM selectors and domains that send no mail. Use when the user mentions SPF, DMARC, DKIM, email spoofing, emails landing in spam, a Google or Yahoo bulk sender requirement, or "is my domain protected against spoofing".
license: MIT
compatibility: Needs dig (or nslookup / Resolve-DnsName / DNS over HTTPS with curl) and internet access. Changing records needs access to the domain's DNS provider.
metadata:
  author: AttackScout
  version: "1.0.0"
---

# SPF and DMARC: check, then fix step by step

Replace `example.com` with the domain. Read first, change DNS second, and never jump straight to `p=reject` on a domain that sends mail.

## 1. Read the current state

```bash
dig +short TXT example.com | grep -i 'v=spf1'
dig +short TXT _dmarc.example.com
dig +short MX example.com
```

No `dig`? `nslookup -type=TXT _dmarc.example.com`, `Resolve-DnsName -Type TXT _dmarc.example.com` (PowerShell) or `curl -s 'https://dns.google/resolve?name=_dmarc.example.com&type=TXT'`.

DNS answers can be split in several quoted strings (`"v=spf1 include:a" " include:b ~all"`): join them before reading.

## 2. Check SPF

| Finding | Severity | Fix |
|---|---|---|
| No `v=spf1` record | High | Publish one listing every service that sends mail as the domain |
| Two or more `v=spf1` records | High | Merge them into one: several records make SPF fail (permerror) |
| Ends with `+all` | Critical | Anyone may send as the domain: use `~all`, then `-all` |
| Ends with `?all` or has no `all` | Medium | Use `~all` while testing, then `-all` |
| More than 10 DNS lookups | High | permerror: remove unused includes, or replace an include with its `ip4:`/`ip6:` ranges |

Count lookups: each `include:`, `a`, `mx`, `ptr`, `exists:` and `redirect=` counts, recursively. Expand includes one by one:

```bash
dig +short TXT _spf.google.com
```

List every sender before editing: mailbox provider (Google Workspace `include:_spf.google.com`, Microsoft 365 `include:spf.protection.outlook.com`), newsletter and transactional tools, CRM, helpdesk, invoicing, the web server's contact form. Each provider documents its own include.

**Domain that sends no mail at all** (parked or web-only domain):

```
example.com.         TXT  "v=spf1 -all"
_dmarc.example.com.  TXT  "v=DMARC1; p=reject;"
```

## 3. Check DKIM

DMARC passes with SPF **or** DKIM aligned with the From domain. DKIM survives forwarding, SPF does not, so enable DKIM at every sender. There is no list of selectors: try the common ones or read them in a received message header (`DKIM-Signature: ... s=<selector>; d=<domain>`).

```bash
for s in google selector1 selector2 default k1 k2 s1 s2 mail dkim smtp mandrill brevo1 brevo2; do
  r=$(dig +short TXT "$s._domainkey.example.com"); [ -n "$r" ] && echo "$s: $r"
done
```

## 4. Check DMARC

| Finding | Severity | Fix |
|---|---|---|
| No `_dmarc` record | High | Publish `v=DMARC1; p=none; rua=mailto:...` (step 5) |
| `p=none` for months | Medium | Monitoring only, spoofing still works: move to quarantine |
| No `rua=` | Medium | Without aggregate reports you cannot move safely to enforcement |
| `pct` below 100 at `p=reject` | Low | Raise to 100 once reports are clean |
| `rua` to another domain | Info | That domain must publish `example.com._report._dmarc.<their-domain>` TXT `v=DMARC1` |
| Several `_dmarc` records | High | Keep one |

## 5. Roll out without losing mail

1. **Monitor.** `v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com` (a mailbox you read or a free DMARC report service). Wait 2 to 4 weeks.
2. **Read the reports.** Every legitimate source must pass SPF or DKIM **aligned** with `example.com`. Fix each failing source at the sender (custom domain DKIM, return-path).
3. **Quarantine.** `v=DMARC1; p=quarantine; pct=25; rua=...`, then `pct=100` after a week without legitimate failures.
4. **Reject.** `v=DMARC1; p=reject; rua=...`. Add `sp=reject` if subdomains send no mail.
5. Switch SPF from `~all` to `-all` once DMARC is enforced.

Change one record at a time, keep the old value in the notes, and check propagation after each change:

```bash
dig +short TXT _dmarc.example.com @1.1.1.1
dig +short TXT _dmarc.example.com @8.8.8.8
```

## 6. Report

Give the current records verbatim, the findings with severity, the exact records to publish (copy-ready), and the next step with a date. Do not invent senders: ask the user which services send mail as the domain.

To double-check the result, a free checker (no account) parses the records and counts SPF lookups: [AttackScout DMARC check](https://attackscout.com/en/tools/dmarc-check?utm_source=skill&utm_campaign=attackscout-dmarc) and [SPF check](https://attackscout.com/en/tools/spf-check?utm_source=skill&utm_campaign=attackscout-dmarc). Step-by-step guides for each mail provider: [AttackScout guides](https://attackscout.com/en/blog?utm_source=skill&utm_campaign=attackscout-dmarc).
