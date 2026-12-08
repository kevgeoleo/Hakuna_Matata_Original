# Appendix B: Integrating a Fourth Runtime (LLRT)

Paper label: `app:llrt`
Tables: `tab:llrt_reproduction_crossruntime_results`, `tab:LLRT_token_consumption`, `tab:llrt_bug_reports`
Figures: `fig:824_LLRT`, `fig:374_LLRT`

## What this shows

How much effort it takes to add a new runtime to the cross runtime pipeline. We used LLRT (AWS Labs Low Latency Runtime), which has more than 8000 GitHub stars and is actively maintained.

## Pipeline funnel

| Stage | Count |
|---|---|
| Crawled GitHub issues | 294 |
| After label filter (six relevant labels) | 59 |
| After LLM filter | 35 |
| Successfully reproduced in LLRT | 28 (80%) |
| Interesting cross runtime cases | 11 |

Original runtime testing: 6 regression, 22 resolved, 0 not yet fixed, 7 failed to reproduce.
Cross runtime testing (28 issues): 15 no differential bug, 10 output discrepancy, 1 translated bug, 2 failed to translate.

## Cost

Total LLM cost is $0.39. PoC generation is the most expensive stage at $0.193. There is no LLM translator stage. Import translation is done with Python, as for Node in the main study. The generator prompt itself asks for cross compatible code.

## Bugs found and reported

| LLRT issue | Reported to | Type | Reported issue | Status |
|---|---|---|---|---|
| 1399 | Deno | Cross runtime | denoland/deno#35449 | open |
| 926 | LLRT | Regression | awslabs/llrt#1621 | fixed 25-06-2026 |
| 824 | Deno | Cross runtime | denoland/deno#35450 | open |
| 374 | Deno | Cross runtime | denoland/deno#35451 | fixed 25-06-2026 |

Also reported: LLRT#1614, where the published v0.8.1 package bundled v0.8.0 binaries. It was fixed later.

## Versions

LLRT v0.8.0 (not v0.8.1, because of the packaging bug above), Node.js 24.13.1, Deno 2.8.3, Bun 1.4.0.

## Contents

```
B_llrt_integration/
  README.md
  prompts/llrt_poc_generator.txt   # modified PoC generator prompt
  data/llrt_issues_294.json        # crawled issues
  data/llrt_issues_filtered_35.json
  pocs/                            # generated PoCs, including 824 and 374
  results/                         # verdicts and cross runtime outputs
  scripts/run_llrt_pipeline.sh
```

## How to reproduce

```bash
# 1. install pinned runtimes
npm install -g @aws/llrt@0.8.0   # or download the 0.8.0 release binary
# 2. run the pipeline with the LLRT prompt
bash scripts/run_llrt_pipeline.sh --model gpt-5.1 --out results/
```

Expected output: `results/summary.csv` with the counts above. LLM outputs are not deterministic, so counts can differ by a small amount between runs.

## Notes

- The token table lists the PoC generation output cost as $0.12. At $10 per million output tokens, 12,884 tokens is about $0.129, which would bring the total to about $0.40. Check this before publishing the camera ready.
