# Assigned CVEs and GHSA Advisories

| CVE / GHSA | GitHub Advisory ID | Package | Fixed version | Mutation | Weekly downloads |
|---|---|---|---|---|---:|
| CVE-2026-25521 | GHSA-rxrv-835q-v5mh | locutus | 2.0.39 | M1, M2 | 603,646 |
| CVE-2026-25047 | GHSA-2733-6c58-pf27 | deepHas | 1.0.8 | M1, M2 | 55 |
| GHSA-gcrg-hrj9-ggqg | GHSA-gcrg-hrj9-ggqg | confinit | 0.5.1 | M1, M2 | 54 |
| CVE-2026-26021 | GHSA-2c4m-g7rx-63q7 | set-in | 2.0.5 | M1, M2 | 131 |
| CVE-2026-27212 | GHSA-hmx5-qpq5-p643 | swiper | 12.1.2 | M2 | 3,820,993 |
| CVE-2026-28491 | GHSA-q5jx-7q8j-95vw | properties-reader | 3.0.0 | M2 | 3,700,316 |
| CVE-2026-33864 | GHSA-44fc-8fm5-q62h | convict | 6.2.5 | M1, M2 | 959,338 |

*Table: Assigned CVEs and GHSA advisories. Mutation records how the disclosed PoC defeated the shipped fix: **M1** re-spells the payload (`__proto__` → `constructor.prototype`); **M2** overrides the mutable built-in the fix trusts as its barrier. Every fix trusted such a built-in: `String.includes` (`locutus`), `Array.includes` (`set-in`), `Array.indexOf` (`swiper`), `String.startsWith` (`convict`), `Object.prototype.hasOwnProperty` (`confinit`, `properties-reader`), and both `hasOwnProperty` and `String.indexOf` (`deepHas`). Every disclosed PoC overrode that built-in; five also used the M1 re-spelling (which alone suffices where the denylist misses the `constructor.prototype` spelling, as in `convict`), while a complete denylist (`set-in`) leaves overriding the only route.*
