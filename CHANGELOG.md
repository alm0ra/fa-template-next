# Changelog

All notable changes follow Keep a Changelog and Semantic Versioning.

## [Unreleased]

## [3.1.1] - 2026-12-09

### Security

- Upgraded Next.js and `eslint-config-next` to 16.4.6, closing critical
  unauthenticated RCE advisories (Image Optimization, `use cache`,
  `next/og` ImageResponse) and the Server Actions DoS.
- Bumped `zod` to 4.6.7 and the `sharp` override to 0.35.6 (libheif).
- Bumped the `ws` override to 8.23.1 (pong memory-exhaustion DoS).
- Refreshed transitive `js-yaml`, `nanoid`, `browserslist` and
  `source-map-js` to patched versions; `npm audit` reports 0 vulnerabilities.

## [3.1.0] - 2026-08-03

### Added

- CI validation on the canonical `main` branch.
- Stable SemVer tags and GitHub Releases generated from this changelog.

### Security

- Upgraded Next.js and pinned patched build/runtime transitive dependencies.
