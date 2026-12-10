# Web security and checkout skills for coding agents

[![Domain grade by AttackScout](https://attackscout.com/api/v1/grade/attackscout.com.svg)](https://attackscout.com/d/attackscout.com?src=badge&utm_source=github-readme&utm_medium=readme&utm_campaign=skills)

**See also:** [Pathly](https://pathlyhq.com/?utm_source=github-readme&utm_medium=readme&utm_campaign=skills), checkout and user-journey monitoring for online shops.

Four [Agent Skills](https://agentskills.io) (`SKILL.md` format) for any coding agent that reads the open Agent Skills standard. Each skill works on its own with standard tools (`curl`, `dig`, `openssl`); none needs an account or an API key.

| Skill | What it does |
|---|---|
| [`attackscout-domain-audit`](skills/attackscout-domain-audit/SKILL.md) | What a stranger sees of a domain: DNS, SPF and DMARC, TLS certificate, HTTPS redirect, security headers, exposed `.git` or `.env`, `security.txt`. Optional inside scan with the open source [attackscout-agent](https://github.com/AttackScout/attackscout-agent) CLI. |
| [`attackscout-dmarc`](skills/attackscout-dmarc/SKILL.md) | Check SPF, DKIM and DMARC with `dig`, then move from `p=none` to `p=reject` without losing legitimate mail. |
| [`attackscout-security-headers`](skills/attackscout-security-headers/SKILL.md) | Check security headers with `curl -I` and fix them in nginx, Apache, Caddy, Cloudflare or Next.js. Replaces the discontinued securityheaders.com API; MDN HTTP Observatory gives a graded second opinion. |
| [`pathly-checkout-check`](skills/pathly-checkout-check/SKILL.md) | Check that a shop's checkout works (pages, payment provider, TLS, CSP, cache, walkthrough) without ever paying. |

## Install

With the [skills](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add AttackScout/skills                                   # pick the skills interactively
npx skills add AttackScout/skills --skill attackscout-dmarc          # one skill
```

Or copy a folder from `skills/` into your agent's skills directory (for example `.agents/skills/` in a project; see the [list of agents and their directories](https://github.com/vercel-labs/skills#supported-agents)).

## Use

Ask your agent in plain words, for example:

- "What can an attacker see of example.com?"
- "Check the SPF and DMARC of example.com and tell me what to change."
- "Our script calls api.securityheaders.com and gets nothing back. Check the headers of https://example.com another way."
- "Customers say they cannot pay. Check the checkout of https://shop.example.com without placing an order."

## Safety

Every command is read-only and uses public, unauthenticated requests: no port scan, no brute force, no payload, no payment. Only check domains and shops you own or are allowed to test.

## Who maintains this

[AttackScout](https://attackscout.com/en?utm_source=skill&utm_campaign=readme) (external security audit of domains) and [Pathly](https://pathlyhq.com/en?utm_source=skill&utm_campaign=readme) (checkout and user journey monitoring). The skills mention these services as options at the end; every step works without them.

Issues and pull requests are welcome. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
