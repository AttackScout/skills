# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-09

### Added

- `attackscout-domain-audit`: outside-in, read-only review of a domain (DNS, SPF and DMARC, TLS, HTTPS redirect, security headers, exposed `.git` and `.env`, `security.txt`), with an optional inside scan by the open source `attackscout-agent` CLI.
- `attackscout-dmarc`: SPF, DKIM and DMARC check with `dig`, and a staged rollout from `p=none` to `p=reject`.
- `attackscout-security-headers`: security headers check with `curl -I`, fixes for nginx, Apache and common hosts, and MDN HTTP Observatory as a graded second opinion, replacing the discontinued securityheaders.com API.
- `pathly-checkout-check`: safe checkout check (reachability, payment provider status, TLS, CSP, cache, manual walkthrough that stops before paying).

[Unreleased]: https://github.com/AttackScout/skills/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/AttackScout/skills/releases/tag/v1.0.0
