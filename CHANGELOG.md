# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-31

### Changed

- `attackscout-domain-audit`: sensitive files (`/.git/HEAD`, `/.git/config`, `/.env`) are looked for only when the user states that the site is theirs, or that its owner authorised them in writing. Otherwise the step is skipped and the report says why. `robots.txt` is read first and respected, and the requests carry a name and an address.

### Removed

- `attackscout-domain-audit`: requests to `/wp-config.php.bak`, `/backup.zip`, `/.DS_Store`, `/phpinfo.php` and `/server-status`. The inside scan is the right way to find such files on your own server.

### Fixed

- `attackscout-domain-audit` 1.0.0 ran these requests on any domain, displayed the first 100 bytes of `/.env` and `/.git/HEAD`, and downloaded backups in full to measure them. If you ran it on a site that exposed its `.env`, a secret may be in your agent's conversation: first remove or block the file on the site, then change every secret it contained and delete the conversation. The new command prints only present, absent or could not be checked, and says absent only with a proof (404, 410, an HTML page, or a 403 while the home page answers normally).
- `attackscout-security-headers`: cookie values are hidden in the output.
- `attackscout-dmarc`: the rollout no longer uses `pct=`, removed by RFC 9989 (May 2026, appendix A.6). Each stage lasts at least a month, as the RFC advises for domains whose users post to mailing lists, and the `t=y` test tag is explained with its limit. SPF stays at `~all` on a domain that sends mail: `-all` can get a message that fails SPF rejected before DKIM and DMARC are read (section 7.1).

## [1.0.0] - 2026-12-09

### Added

- `attackscout-domain-audit`: outside-in, read-only review of a domain (DNS, SPF and DMARC, TLS, HTTPS redirect, security headers, exposed `.git` and `.env`, `security.txt`), with an optional inside scan by the open source `attackscout-agent` CLI.
- `attackscout-dmarc`: SPF, DKIM and DMARC check with `dig`, and a staged rollout from `p=none` to `p=reject`.
- `attackscout-security-headers`: security headers check with `curl -I`, fixes for nginx, Apache and common hosts, and MDN HTTP Observatory as a graded second opinion, replacing the discontinued securityheaders.com API.
- `pathly-checkout-check`: safe checkout check (reachability, payment provider status, TLS, CSP, cache, manual walkthrough that stops before paying).

[Unreleased]: https://github.com/AttackScout/skills/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/AttackScout/skills/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/AttackScout/skills/releases/tag/v1.0.0
