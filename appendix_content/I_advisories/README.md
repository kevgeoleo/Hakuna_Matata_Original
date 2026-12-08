# Appendix I: Assigned CVEs and GHSA Advisories

Paper label: `tab:advisories`

## What this shows

The advisories assigned for vulnerabilities found by mutating published PoCs against the latest versions of previously vulnerable npm packages.

| CVE / GHSA | Package | Fixed version | Mutation | Weekly downloads |
|---|---|---|---|---|
| CVE-2026-25521 | locutus | 2.0.39 | M1, M2 | 603,646 |
| CVE-2026-25047 | deepHas | 1.0.8 | M1, M2 | 55 |
| GHSA-gcrg-hrj9-ggqg | confinit | 0.5.1 | M1, M2 | 54 |
| CVE-2026-26021 | set-in | 2.0.5 | M1, M2 | 131 |
| CVE-2026-27212 | swiper | 12.1.2 | M2 | 3,820,993 |
| CVE-2026-28491 | properties-reader | 3.0.0 | M2 | 3,700,316 |
| CVE-2026-33864 | convict | 6.2.5 | M1, M2 | 959,338 |

The GitHub advisory IDs for each CVE are in `advisories.csv`.

## Mutation types

- **M1**: re-spell the payload, for example `__proto__` becomes `constructor.prototype`.
- **M2**: override the mutable built-in that the fix trusts as its barrier.

Built-in trusted by each fix: `String.includes` (locutus), `Array.includes` (set-in), `Array.indexOf` (swiper), `String.startsWith` (convict), `Object.prototype.hasOwnProperty` (confinit, properties-reader), and both `hasOwnProperty` and `String.indexOf` (deepHas).

Every disclosed PoC overrode that built-in. Five also used M1. M1 alone is enough where the denylist misses the `constructor.prototype` spelling, as in convict. A complete denylist, as in set-in, leaves overriding as the only route.

## Contents

```
I_advisories/
  README.md
  advisories.csv                 # CVE, GHSA, package, fixed version, mutation, downloads
  pocs/<package>/poc.js          # disclosed PoC per package
  pocs/<package>/package.json    # pins the fixed version
```

## How to run a PoC

```bash
cd pocs/<package>
npm install                      # installs the pinned fixed version
node poc.js
```

Expected output: the PoC pollutes `Object.prototype` (or otherwise shows the bypass) on the fixed version listed above. Once a maintainer ships a newer fix, the PoC should fail on that version.

## Notes

- Download counts are weekly numbers from the time of disclosure.
- The PoCs here target already fixed and disclosed issues. Do not publish PoCs for any advisory still under embargo.
