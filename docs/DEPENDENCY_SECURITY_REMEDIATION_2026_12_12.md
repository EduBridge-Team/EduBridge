# Dependency security remediation — 2026-12-12

## Scope

This change updates the locked web and PHP dependency graph to resolve the advisories reported by the repository's existing npm and Composer security audits. No application source code, production configuration, database schema, or deployment configuration is changed.

## Resolved versions

| Package | Locked version |
|---|---|
| react-router | 7.18.7 |
| react-router-dom | 7.18.7 |
| laravel/framework | v13.46.0 |
| guzzlehttp/guzzle | 8.7.0 |
| league/commonmark | 2.10.12 |
| nesbot/carbon | 3.15.2 |
| laravel/pint | v1.32.3 |

## Security floors

- React Router 7.x: patched from 7.18.5 for GHSA-2rq8-3rm6-2w8f and GHSA-qhgm-jj2j-75wj.
- Laravel Framework 13.x: patched from 13.46.0 for the reported 13.41.x advisory set.
- Guzzle 8.x: updated beyond the reported vulnerable ranges; 8.6.4 is the patch floor for the latest response-header advisory.
- CommonMark: updated beyond the reported affected range ending at 2.10.8.
- Carbon 3.x: patched from 3.15.2.
- Laravel Pint: patched from 1.32.2.

## Validation

The remediation workflow completed successfully in both repositories: npm ci, npm audit --audit-level=high (0 vulnerabilities), web lint, web tests, web production build, Composer validation, and composer audit --locked (no security vulnerability advisories found). The normal pull-request CI remains responsible for the full API, database, Flutter/API contract, and production-container checks.

This PR prepares dependency changes only. It does not deploy to production. Deployment requires a separately reviewed and approved release.
