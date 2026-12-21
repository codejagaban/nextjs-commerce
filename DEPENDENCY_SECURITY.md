# Dependency security

Reviewed on 2026-12-21. Run `pnpm audit --prod` for the deployable dependency
tree and `pnpm audit` for the entire development environment. The production
audit remains a required CI gate. Raw `pnpm audit --prod` continues to report every finding.

## Current release status

The production audit reported **8 new findings: 1 critical, 4 high, and 3
moderate**. The updates below reduce that to **zero production findings**, so
`pnpm audit --prod` and `pnpm audit:production` both exit successfully with no
accepted exceptions.

| Dependency | Previous | Updated |
| --- | --- | --- |
| cross-spawn, through cross-env | 7.0.6 | 7.1.2 |
| ws, through Payload | 8.21.3 | 8.23.4 |
| DOMPurify, through Monaco in the Payload admin | 3.4.17 | 3.5.1 |
| semver 7, through Sharp | 7.8.5 | 7.8.6 |
| semver 6, through Babel | 6.3.1 | 6.3.2 |

cross-spawn, ws, and semver are lockfile updates inside the ranges their
dependents already declare. DOMPurify stays a workspace override because Monaco
pins an older release.

The deepmerge exception below **expired on 2026-12-04** and is no longer in use:
GHSA-gcqx-w48m-w2h4 is absent from the current audit report while deepmerge
remains at 4.3.1. The policy code is unchanged, so any reappearance blocks the
release until the owner makes a new decision.

The **full development audit reports 22 findings** (1 critical, 9 high, 11
moderate, 1 low) in Vite, Zod, parse5, and the development copies of Undici and
Happy DOM. They are absent from the production dependency tree and are not
addressed by this update.

Frozen-lockfile installation, the audit policy tests, typechecking, 49 unit
tests, the migration round trip, 33 integration tests, and the production build
passed locally. Lint has zero errors and 110 existing warnings. The browser
suite was not run locally and is left to the pull-request release checks.

## Historical review: 2026-11-04

### Owner-approved temporary exception (expired)

Approved by the project owner on 2026-11-04 for **GHSA-gcqx-w48m-w2h4 only**, in
**deepmerge 4.3.1** through Payload. This accepts the residual low-severity risk
of prototype poisoning in returned merged objects; it does not establish that
every call site is unexploitable. No patched upstream release is available.

The release command is `pnpm audit:production`. It reads the unfiltered audit,
prints the accepted finding explicitly, and blocks every other finding. The
exception expires **2026-12-04 at 00:00 UTC** and also stops applying if severity
increases, the installed version changes, or the advisory publishes a patched
version. Missing reports and registry failures fail closed. Regression tests
verify these conditions. No severity-wide threshold or global ignore is used.

Review the upstream advisory during dependency upgrades and before expiry.
Once a compatible patch is available, upgrade and remove the policy exception.
Expiry requires a new owner decision if a fix remains unavailable.

### Release status at that review

The fresh production audit reported **23 findings: 3 critical, 8 high, 8 moderate,
and 4 low**. The updates below reduce that to **one low-severity finding**, with
zero critical, high, or moderate production findings. **The production audit
still exits unsuccessfully; the approved release policy accepts only the finding below.**

| Dependency | Previous | Updated |
| --- | --- | --- |
| Next.js and matching ESLint packages | 16.3.8 | 16.4.5 |
| Payload and all first-party adapters/plugins | 3.91.0 | 3.93.0 |
| DOMPurify | 3.4.16 | 3.4.17 |
| Undici, through Payload | 7.29.1 | 7.30.1 |
| Happy DOM, scoped to Lexical headless 0.50.0 | 20.14.0 | 21.0.4 |
| fast-uri | 3.1.8 | 3.1.9 |
| qs, scoped to Stripe 18.5.0 | 6.16.0 | 6.16.1 |

The remaining production finding is
[deepmerge prototype poisoning, GHSA-gcqx-w48m-w2h4](https://github.com/advisories/GHSA-gcqx-w48m-w2h4).
Payload 3.93.0 still depends on deepmerge 4.3.1. The advisory lists no patched
release, and 4.3.1 is the latest published version at this review. It is retained
in the raw audit and governed by the temporary exception above.
Do not downgrade to an older merge implementation or replace this dependency
without a separate compatibility and security review.

The **full development audit reports 20 findings** (8 high, 10 moderate, 2 low),
including Vite, Zod, development copies of Undici/Happy DOM, minimatch, and
Tailwind typography's selector parser. Those are separate from the single
production finding; this update does not claim a clean development audit.

The cloud-storage removal is re-scoped to 3.93.0 after inspecting all 32 shipped
JavaScript files and confirming no `find-node-modules` import. Its version guard
is updated. The Happy DOM override intentionally adopts v21's disabled-by-default
iframe and CSS fetching; a regression test exercises actual Lexical HTML
import/export and confirms those network-loading settings remain disabled.

Frozen-lockfile installation, typechecking, 33 unit tests, 21 integration tests,
and all 11 production-build storefront/admin browser tests passed with these
updates. Lint has zero errors and 110 existing warnings. The
production release gate now applies the documented owner-approved exception;
the underlying raw audit remains nonzero.

## Historical review: 2026-10-19

The following records the previous security pass, before the new advisories above.

### Security updates

| Dependency                                      | Previous       | Updated         |
| ----------------------------------------------- | -------------- | --------------- |
| Next.js and its ESLint packages                 | 16.3.6         | 16.3.8          |
| Sharp                                           | 0.35.4         | 0.35.5          |
| Payload and all first-party adapters/plugins    | 3.90.2         | 3.91.0          |
| Nodemailer, through Payload's supported adapter | 9.1.1          | 10.1.7          |
| Undici, through Payload                         | 7.29.0         | 7.29.1          |
| source-map-js                                   | 1.2.1          | 1.2.2           |
| fast-uri                                        | 3.1.7          | 3.1.8           |
| Vitest and its matching internal packages       | 4.0.18         | 4.1.12          |
| brace-expansion                                 | 1.1.18 / 5.0.9 | 1.1.21 / 5.0.12 |

The Next.js patch addresses [image-optimizer SSRF and related security issues](https://github.com/vercel/next.js/releases/tag/v16.3.8).
Payload's [3.91.0 release](https://github.com/payloadcms/payload/releases/tag/v3.91.0)
provides the supported Nodemailer 10 and Undici updates, avoiding a forced
cross-major mail-adapter override. Sharp fixes its
[vulnerable librsvg dependency](https://github.com/advisories/GHSA-wq5f-xc86-pv6w).

### Removing production paths to braces

`braces` has [no published fix](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm).
Instead of hiding that finding, the version-scoped overrides in
`pnpm-workspace.yaml` remove its production dependency paths:

- Sass 1.77.4 is replaced with 1.105.2, which uses Chokidar 5 without `braces`.
  This also applies to Next.js's optional Sass peer, not just Payload's copy.
- `@payloadcms/plugin-cloud-storage@3.91.0` declares `find-node-modules` but has
  no references to it in its distributed JavaScript. Removing that unused
  dependency also removes its `findup-sync → micromatch → braces` chain.
  A unit test checks the inspected release and its distributed files. Re-evaluate
  this removal when upgrading Payload; it is not a blanket override.

The new Sass watcher requires Node.js 20.19.0 or later. Node.js 24 LTS is used in
CI. Its optional native Parcel watcher has an explicitly approved build script.
Keep the production build, admin browser checks, and R2 upload/derivative/delete
smoke test in the verification path for future changes to these overrides.

### Remaining development-only findings at that review

- **High: braces 3.0.3**, through `lint-staged → micromatch` and the Next.js
  ESLint plugin's `fast-glob → micromatch`. No upstream patched version exists.
  These paths process developer-controlled file patterns; they are absent from
  the production dependency tree. Do not expose these tools or accept untrusted
  glob configuration. Keep the advisory visible until upstream replaces or
  fixes the dependency.
- **Moderate: postcss-selector-parser 6.0.10**, pinned by
  `@tailwindcss/typography`. The [fix is in 7.1.6 or later](https://github.com/advisories/GHSA-rj75-hqrm-r3gf).
  A cross-major override needs a separate compatibility review of generated
  typography CSS. It has not been silently forced into this high-severity pass.

A clean production audit does not mean the full development audit is clean, nor
does it prove the absence of unknown vulnerabilities. Re-run both audits after
dependency changes and retain the lockfile in review.

### Verification at that review

- `pnpm install --frozen-lockfile`: passed.
- `pnpm audit --prod`: **0 findings**, down from 25, including 8 high-severity findings.
- `pnpm audit`: **2 findings**, down from 35; the remaining findings are listed above.
- Unit tests: **32 passed**. Integration tests: **21 passed**.
- Production-build storefront/admin browser suite: **11 passed** on Node.js 24.
- Typecheck and lint passed; lint retains 110 existing warnings and no errors.
- Production-build commerce smoke: **passed** on Node.js 24 with real Stripe
  sandbox card entry, webhook settlement, confirmation retries, private order access,
  captured SMTP receipt/reset emails, and R2 original/thumbnail/optimizer delivery.
  The runner exited normally and removed its temporary application records and media.
  This uses a disposable loopback test database, not the store database. It does not
  substitute for the separate hosted HTTPS smoke check or external inbox delivery.

An earlier smoke run on Node.js 26 completed its assertions and fixture cleanup but
stalled during worker shutdown and required stopping that worker. The final Node.js
24 run completed unattended. Use the CI-matched LTS runtime for reproducible checks.

Next.js's stricter private-IP image protection exposed two admin components passing
same-origin media as remote URLs. They now use the existing media-URL normalizer,
with URL and browser regression coverage. Private-IP fetching remains disabled.
