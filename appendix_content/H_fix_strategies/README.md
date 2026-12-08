# Appendix H: How Developers Fix Different Classes of Vulnerabilities

Paper label: `app:how_dev_fix_vuln`
Tables: `tab:pp-mitigation-categories`, `tab:ci-mitigation-categories`, `tab:cmdi-mitigation-categories`, `tab:pt-mitigation-categories`, `tab:redos-mitigation-categories`

## What this shows

How npm package developers mitigated vulnerabilities in the fixed packages of the SecBench.js test suite, grouped by vulnerability class and mitigation technique. The categories came from analyzing the fix diffs and then labeling each package.

## Counts

| Class | Packages | Top category |
|---|---|---|
| Prototype pollution | 86 | Denylist check via equality (40) |
| Code injection | 17 | Avoidance of dynamic code execution APIs (5) |
| Command injection | 26 | Argument array execution (9) |
| Path traversal | 17 | Base-directory containment check (6) |
| ReDoS | 44 | Regex hardening or restructuring (26) |
| **Total** | **190** | |

Prototype pollution detail: equality 40, array method (`indexOf`/`includes`) 13, combined 11, own property 10, string method (`startsWith`/`includes`) 4, RegExp `test` 4, null prototype 2, `Object.defineProperty` 1, external dependency 1.

Each category has a worked example package in the paper (for example `flat`, `mpath`, `convict`, `shvl` for prototype pollution, `clamscan` and `macaddress` for command injection, `ua-parser-js` and `nth-check` for ReDoS).

## Contents

```
H_fix_strategies/
  README.md
  data/prototype_pollution.csv     # package, version, category, example snippet
  data/code_injection.csv
  data/command_injection.csv
  data/path_traversal.csv
  data/redos.csv
  scripts/resolve_polluted_functions.py   # resolves the vulnerable function with Node module resolution logic
  scripts/analyze_mitigations_glm.py      # LLM assisted classification of fix patterns
  scripts/count_categories.py             # produces the five tables
```

## How to reproduce

```bash
export NVIDIA_API_KEY=<key>   # if the classification step uses the NIM API
python scripts/resolve_polluted_functions.py --secbench <path/to/SecBench.js>
python scripts/analyze_mitigations_glm.py --input data/ --out data/
python scripts/count_categories.py --data data/ --out tables/
```

Expected output: five LaTeX or CSV tables whose totals are 86, 17, 26, 17, and 44.

## Notes

- Some categories mark weak fixes explicitly, for example "Insufficient/partial mitigation" and "Path normalization only". These connect to the 57 weak fixes behind the CVEs in Appendix I.
- The LLM assisted labels were checked by hand. Keep the manual review column in the CSV files.
- In the LaTeX source, the intro sentence for the code injection table says "prototype pollution". It should say "code injection". Fix this in the paper.
- Some packages combine techniques, so category counts are per package, with the combined category used for mixed cases.
