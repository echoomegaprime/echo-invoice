# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.
- Hosted CI (`.github/workflows/ci.yml`): runs the Python test suite and typechecks the legacy
  Worker reference as two independent jobs on every push and pull request.
- Issue templates (bug report, feature request) and a pull-request template.
- `.echo/{apps.json,certification.json,sdk.json}` for ECHO Certification Forge and GitHub App
  Suite enrollment; `scripts/certforge_journey.py` critical journey (source integrity, critical
  surfaces, no install-lifecycle hooks, no hardcoded secret literals).

### Security

- Bumped `hono` from `^4.0.0` (resolved `4.12.9`, vulnerable) to `^4.13.1`, clearing every
  high-severity `npm audit` finding against the legacy Worker's dependency (cookie validation,
  JWT `NumericDate` handling, ReDoS, cache/IP-restriction bypasses, and more -- see
  `GHSA-26pp-8wgv-hjvm` and related advisories). `npm audit --omit=dev` now reports 0
  vulnerabilities. Verified both the Python suite and `tsc --noEmit` still pass after the bump.
- `esbuild`/`sharp`/`undici`/`ws` remain flagged by `npm audit` as transitive dev-only
  dependencies of `wrangler`/`miniflare` (never shipped in a deployed Worker bundle). Fixing
  them requires a `wrangler` major-version bump (`^3.0.0` -> `4.x`) that is a breaking change to
  the pinned toolchain; deferred rather than forced through unverified.

### Fixed

- Added a `license` field to `package.json` pointing at the real `LICENSE` file (previously
  absent).

## [Prior history]

- Fail closed on missing credentials (#2).
- v2.0.0 -- Stripe Checkout, payment links, public invoice portal, webhook handler.
- Security response headers (HSTS, X-Content-Type-Options, X-Frame-Options).
- CORS origin restriction and monetary amount validation on payments/expenses/credits.
