# Security & quality audit — November 2026

Scope: PHP and npm dependencies, application code, configuration and the full test suite.

## Result

| Check | Before | After |
|---|---|---|
| Known-vulnerable PHP packages | 10 packages, 29 production advisories + 1 dev | 0 |
| npm advisories | 11 vulnerabilities (1 moderate, 10 high) | 9 (one dev tool, needs a major upgrade — see below) |
| Test suite (after the update) | — | 1458 passed, 3 skipped, 7 failed (4 need AVIF on this test machine, 3 pre-existing; see notes) |

## Fixed

### PHP dependency updates

Each package moved to the newest release of its current line, which is what `composer update <package>` does for a
patch release. Packages with no advisory moved only because an updated package requires the newer version.

| Package | From | To | Why |
|---|---|---|---|
| web-auth/webauthn-lib | 5.3.9 | 5.3.17 | 6 advisories (GHSA-8gvp-8vj9-p3q7, GHSA-rxc4-cg58-jrpw, GHSA-c9p6-r72h-rp3x, …) |
| symfony/http-foundation | 7.4.20 | 7.4.25 | 5 advisories (CVE-2026-135802, CVE-2026-121619, CVE-2026-118514, …) |
| symfony/serializer | 8.1.7 | 8.1.13 | 5 advisories (CVE-2026-118515, CVE-2026-133761, CVE-2026-122053, …) |
| symfony/html-sanitizer | 8.1.8 | 8.1.13 | 4 advisories (CVE-2026-121949, CVE-2026-133756, CVE-2026-121373, …) |
| symfony/routing | 7.4.20 | 7.4.24 | 3 advisories (CVE-2026-118516, CVE-2026-133746, CVE-2026-133754) |
| symfony/http-kernel | 7.4.20 | 7.4.25 | 2 advisories (CVE-2026-123339, CVE-2026-133743) |
| symfony/mailer | 7.4.19 | 7.4.24 | 2 advisories (CVE-2026-133755, CVE-2026-133751) |
| league/csv | 9.28.0 | 9.28.1 | 1 advisory — CharsetConverter - Denial of Service through unbounded buffering of… |
| symfony/mime | 7.4.19 | 7.4.24 | 1 advisory (CVE-2026-45070) |
| symfony/yaml (dev) | 8.1.6 | 8.1.13 | 1 advisory (CVE-2026-123792) |

### npm

`npm audit fix` (no breaking upgrades) cleared 2 advisories. `npm run build` passes.

## Bug fixed: a PHP build without AVIF broke all image processing

`ProcessMediaVariants` encodes AVIF, WebP and JPEG in one loop. Some PHP builds ship GD with AVIF switched off; there `imageavif()` throws, the job fails, and an upload gets no WebP or JPEG copies either. The site then has no image to show. AVIF is now treated as optional: if it cannot be encoded, the job logs a warning, skips that format and still builds WebP and JPEG. The views already fall back when a format has no variants (`Media::hasFormat()`, `thumbnailUrl()`). A new test forces the AVIF failure and checks the other formats are still built.

## npm: what is left, and why

9 advisories remain (from 11). All of them come from `puppeteer-core` 24, a local dev tool for screenshots. It is not part of the production build. Fixing them needs `puppeteer-core` 25, a major upgrade that should be checked by hand on its own.

## Test run notes

- 4 media tests expect AVIF files, and this test machine's PHP has AVIF disabled, so they cannot pass here. On a PHP build with AVIF they produce the files as before.
- 3 cases in `TranslatableSaveTest::test_the_edit_modal_cannot_destroy_the_other_locale` (Article, Service, Page) were already failing before this update; no Filament package changed. These three resources have their own edit page, so the row's Edit button opens that page and no modal is mounted. The edit page itself is covered by `test_the_edit_page_cannot_destroy_the_other_locale`, which passes. The test cases should be removed or changed to match the intended behaviour. This was left for the owner to decide.

## Reviewed, no change needed

- Session cookies are HTTPS-only in production by default.
- No secrets or `.env` files tracked in git.
- Deploys run only on a push to the `production` branch, so this PR to `main` does not deploy anything.

## After merging

The live site updates only when `main` is pushed to `production`; the deploy workflow then runs `composer install` and the build on its own.
