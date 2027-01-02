# Web security and checkout skills for coding agents

[![Domain grade by AttackScout](https://attackscout.com/api/v1/grade/attackscout.com.svg)](https://attackscout.com/d/attackscout.com?src=badge&utm_source=github-readme&utm_medium=readme&utm_campaign=skills)

**See also:** [Pathly](https://pathlyhq.com/?utm_source=github-readme&utm_medium=readme&utm_campaign=skills), checkout and user-journey monitoring for online shops.

Four [Agent Skills](https://agentskills.io) (`SKILL.md` format) for any coding agent that reads the open Agent Skills standard. Each skill works on its own with standard tools (`curl`, `dig`, `openssl`); none needs an account or an API key.

| Skill | What it does |
|---|---|
| [`attackscout-domain-audit`](skills/attackscout-domain-audit/SKILL.md) | What a stranger sees of a domain: DNS, SPF and DMARC, TLS certificate, HTTPS redirect, security headers, `security.txt`. On your own site only: is `.git` or `.env` exposed, without ever showing the content. Optional inside scan with the open source [attackscout-agent](https://github.com/AttackScout/attackscout-agent) CLI. |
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

Every command is read-only and uses public, unauthenticated requests: no port scan, no brute force, no payload, no payment.

- **Sensitive files (`.git`, `.env`) are looked for only on your own site**, after you say it is yours or that its owner authorised you in writing. Otherwise the skill does not look, and says why: doing it without the owner's agreement can be an offence (in France, article 323-1 of the Penal Code). It only answers present, absent or could not be checked.
- **Backups and copies of configuration files are never requested.**
- **The value of a secret is never shown**, not even in part.
- The checkout skill is for shops you own or run.

## Who maintains this

[AttackScout](https://attackscout.com/en?utm_source=skill&utm_campaign=readme) (external security audit of domains) and [Pathly](https://pathlyhq.com/en?utm_source=skill&utm_campaign=readme) (checkout and user journey monitoring). The skills mention these services as options at the end; every step works without them.

Issues and pull requests are welcome. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
