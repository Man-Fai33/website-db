# Changelog

## 0.0.1 - 2026-12-12

### Security

- Upgrade `drizzle-orm` from 0.45.1 to 0.45.4 (`^0.45.2`) to fix SQL injection via improperly escaped SQL identifiers (GHSA-gpj5-g38j-94v9).
- Upgrade `wrangler` from 4.51.0 to 4.173.1, the latest patched 4.x release. This also updates the high-severity transitive packages reported with it: `miniflare` 4.20251125.0 to 5.20261208.1, `sharp` 0.33.5 to 0.35.5, `undici` 7.14.0 to 8.13.1, `ws` 8.18.0 to 8.23.1, and `zod` 3.22.3 to 4.6.6. Includes the fix for OS command injection in `wrangler pages deploy` (GHSA-36p8-mvp6-cv38).

This package had no `version` field. `0.0.1` is the patch bump from npm's implicit `0.0.0`.
