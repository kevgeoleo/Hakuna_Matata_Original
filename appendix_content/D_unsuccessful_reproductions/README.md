# Appendix D: Unsuccessful Reproductions by Runtime

Paper label: `app:repro_failures`

## What this shows

Why some issues could not be reproduced, for each runtime, with exemplar issues for every failure reason.

## Filtering and reproduction numbers

| | Node.js | Deno | Bun |
|---|---|---|---|
| Extracted issues | 19,426 | 13,146 | 13,013 |
| After filtering | 724 | 1,160 | 1,148 |
| Randomly selected (60%) | 431 | 700 | 700 |
| Unsuccessful reproductions | 82 | 280 | 213 |
| PoC reproduction rate | 80.97% | 60% | 69.57% |
| Marked as regression bugs | 32 | 56 | 42 |
| Confirmed as regression by the project | 2 (3 reported) | 5 | 9 |

## Failure reasons with exemplar issues

**Node.js**: vague expected behavior (#36531), wrong assumption by the LLM about old behavior (#25835), PoC without code (#1644), GUI needed for terminal resize (#16194), debugger client missing (#9175), tool missing in container such as `emcc` (#33175).

**Deno**: deprecated functionality such as `deno bundle`, `Deno.resources()`, `--unstable` (#8988, #23012, #14128), Windows only issues (#6892), changed function signatures (#10049, #4849), browser automation not possible in the container (#25528, #15425), deprecated npm packages (#21062), environment not reproducible (#19935). False regression from an expired TLS certificate (#14579). Issues that are really about npm packages (#22801, #25066). Documentation fixes (#8889).

**Bun**: connection refused or dead URLs (#15499), reporter assumed wrong expected output (#8255), manual input needed (#1877, #14697), browser automation (#13562), deprecated npm packages (#14522), runs of several hours (#21560), missing generated files (#3657), file content not given (#3668).

## Contents

```
D_unsuccessful_reproductions/
  README.md
  data/<runtime>_failed_repros.csv   # issue number, verdict, failure reason
  notes/<runtime>_manual_review.md   # manual investigation notes per issue
  scripts/summarize_failures.py
```

## How to reproduce

```bash
python scripts/summarize_failures.py --results <path/to/main_study_results> --out data/
```

Expected output: the three CSV files, with row counts of 82, 280, and 213.

## Notes

- The classification of failure reasons was done by hand. The script only collects the failed cases and counts them.
- The PoC generator and verifier do not read issue comments. Some issues labeled as confirmed bugs are explained away in comments, which explains some misclassified regressions.
- Deno 2.7.11 was the version in the main reproduction study. The LLRT experiment used Deno 2.8.3.
