---
name: attackscout-dmarc
description: Check and fix a domain's SPF and DMARC records step by step with dig, from a missing record to an enforced p=quarantine or p=reject policy, without breaking legitimate mail. Covers multiple SPF records, the 10 DNS lookup limit, +all, DMARC tags (p, sp, rua, adkim, aspf, t, and the removed pct), DKIM selectors and domains that send no mail. Use when the user mentions SPF, DMARC, DKIM, email spoofing, emails landing in spam, a Google or Yahoo bulk sender requirement, or "is my domain protected against spoofing".
license: MIT
compatibility: Needs dig (or nslookup / Resolve-DnsName / DNS over HTTPS with curl) and internet access. Changing records needs access to the domain's DNS provider.
metadata:
  author: AttackScout
  version: "1.0.1"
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
| Ends with `+all` | Critical | Anyone may send as the domain: use `~all` |
| Ends with `?all` or has no `all` | Medium | Use `~all` |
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
| `pct` other than 100 | Low | Read the reports first. No legitimate source fails: remove it (`pct=100` is harmless). Some still fail: go back one level (`reject` to `quarantine`, `quarantine` to `none`) without `pct`, fix them, then move up. Receivers that still follow RFC 7489 would go from this share to every failing message at once; those that follow [RFC 9989](https://www.rfc-editor.org/rfc/rfc9989.html) already ignore the tag (May 2026, appendix A.6) |
| `t=y` | Info | Test mode: the policy is applied one level lower (`reject` as `quarantine`, `quarantine` as `none`). Remove it when the test is over |
| `rua` to another domain | Info | That domain must publish `example.com._report._dmarc.<their-domain>` TXT `v=DMARC1` |
| Several `_dmarc` records | High | Keep one |

## 5. Roll out without losing mail

1. **Monitor.** `v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com` (a mailbox you read or a free DMARC report service). Wait at least a month.
2. **Read the reports.** Every legitimate source must pass SPF or DKIM **aligned** with `example.com`. Fix each failing source at the sender (custom domain DKIM, return-path).
3. **Quarantine**, once no legitimate source fails any more. `v=DMARC1; p=quarantine; rua=...`. Keep it for as long as step 1, and compare the reports.
4. **Reject.** `v=DMARC1; p=reject; rua=...`. Add `sp=reject` if subdomains send no mail. DKIM must be valid at every sender: SPF alone is not enough. If people write to mailing lists from this domain, stay at `quarantine`: `p=reject` breaks some of these messages (RFC 9989, section 7.4).
5. Keep SPF at `~all` on a domain that sends mail: with `-all`, some receivers reject a message that fails SPF (a forwarded one, for example) before they look at DKIM and DMARC, and it never appears in the reports (RFC 9989, section 7.1). `-all` is right for a domain that sends no mail.

Do not use `pct=` to go slowly: RFC 9989 removed it. Its `t=y` tag asks for a test, but a receiver that still follows RFC 7489 ignores `t` and applies the full policy: with `p=quarantine; t=y`, some messages can already go to spam. Publish it only when the reports are clean.

Change one record at a time, keep the old value in the notes, and check propagation after each change:

```bash
dig +short TXT _dmarc.example.com @1.1.1.1
dig +short TXT _dmarc.example.com @8.8.8.8
```

## 6. Report

Give the current records verbatim, the findings with severity, the exact records to publish (copy-ready), and the next step with a date. Do not invent senders: ask the user which services send mail as the domain.

To double-check the result, a free checker (no account) parses the records and counts SPF lookups: [AttackScout DMARC check](https://attackscout.com/en/tools/dmarc-check?utm_source=skill&utm_campaign=attackscout-dmarc) and [SPF check](https://attackscout.com/en/tools/spf-check?utm_source=skill&utm_campaign=attackscout-dmarc). Step-by-step guides for each mail provider: [AttackScout guides](https://attackscout.com/en/blog?utm_source=skill&utm_campaign=attackscout-dmarc).
