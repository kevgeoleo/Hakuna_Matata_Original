# Appendix G: Ecosystem Measurement of Built-in Modification

Paper label: `app:barriers`
Related section: `sec:discussion:barriers`

## What this shows

How often shipped code modifies JavaScript built-ins such as `Array.prototype.includes` or `String.prototype.startsWith`, which many security fixes use as their barrier. This explains why the M2 mutation (overriding the built-in) can defeat a fix that looked correct to its maintainer.

## Two measurements

**Client side.** Scan of the JavaScript shipped by the Tranco top 1000 sites.
- 64% of JS bearing sites modify a built-in.
- 24.7% override exactly the `String` and `Array` methods that guards dispatch through. Most are benign polyfills such as `core-js`.
- `Function.prototype.toString` is modified on 97 of the top 1000 sites.

**Server side.** 173 self hostable applications from the `awesome-selfhosted` catalogue.
- 30 curated modifiers (`core-js`, `dd-trace`, other monitoring agents, single method shims) were loaded one at a time in an instrumented Node process (v26.5.0). Built-in identities were diffed before and after.
- Result: 120 replaced built-in prototype and static methods and zero on the guard dispatch surface.
- `core-js` reaches the server entry in 25.4 to 37.3% of applications. Report this as a range, not a single number.
- `dd-trace` replaces 228 core module slots on import, 115 of them in `fs`, and touches no built-in prototype.
- 21 of the 30 modifiers change nothing when loaded in isolation.

## Reporting rules (keep these when editing the paper)

1. Report guard, broad, and core module buckets separately. Do not merge them into one percentage.
2. Give the server guard surface as a range (25.4 to 37.3%).
3. The dynamic result holds for Node v26.5.0. The guard methods predate Node 11. Do not claim it is runtime independent.
4. Prevalence is not exploitability.

## Contents

```
G_builtin_modification_measurement/
  README.md
  client/tranco_top1000.csv
  client/scan_builtins.js          # headless browser scan
  client/results.csv
  server/awesome_selfhosted_173.json
  server/closure_analysis.py       # static reachability of core-js and others
  server/diff_builtins.js          # instrumented Node loader, diffs built-in identities
  server/modifiers_30.json
  server/results.csv
```

## How to reproduce

```bash
# client side
node client/scan_builtins.js --sites client/tranco_top1000.csv --out client/results.csv
# server side (use Node v26.5.0)
node server/diff_builtins.js --modifiers server/modifiers_30.json --out server/results.csv
python server/closure_analysis.py --apps server/awesome_selfhosted_173.json
```

Expected output: 120 replaced methods in total and none on the guard surface.

## Limitations

- The `awesome-selfhosted` catalogue is externally curated but product shaped. It under represents commercial monitoring (`dd-trace` reaches 1.4% of production closures, `newrelic` 0.7%). The percentages describe this population.
- Static reachability counts presence in a dependency closure, not execution.
- The dynamic measurement covers Node.js only. Deno and Bun are unmeasured. The guard surface null should hold there too.
- Which methods are replaced is decided at runtime by feature detection, so it is a property of the deployment and not of the lockfile.

## Notes

- The LaTeX source has `VERIFY-final` comments and a reference to `PAPER_BRIEF.md` next to the numbers. Resolve these and copy the final brief into this folder as `PAPER_BRIEF.md` before the artifact is submitted.
