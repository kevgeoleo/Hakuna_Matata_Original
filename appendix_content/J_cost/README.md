# Appendix J: Cost

Paper label: unlabeled section, with `tab:token_consumption`

## What this shows

Token usage and money spent on the cross runtime study, by pipeline stage and by runtime.

## Pricing used

GPT-5.1 at $1.25 per million input tokens and $10 per million output tokens.

## Breakdown (tokens)

| Stage | Input | Output | Cost |
|---|---|---|---|
| Filter | 4,152,340 | 58,511 | $5.19 + $0.585 |
| PoC Generation | 3,889,971 | 1,469,925 | $4.86 + $14.69 |
| Verifier | 4,543,222 | 33,152 | $5.67 + $0.33 |
| Translator | 1,161,640 | 614,230 | $1.45 + $6.14 |
| Cross Runtime Verifier | 4,332,746 | 21,567 | $5.41 + $0.21 |
| **Total** | | | **$44.55** |

Per runtime: Node is the cheapest, then Deno, then Bun. Node uses Python based import translation instead of an LLM translator, so its translator cost is zero. The exact per runtime dollar values are generated into `output/cost_summary.tex` (the `\nodecost`, `\denocost`, `\buncost`, `\totalcost` macros).

## Contents

```
J_cost/
  README.md
  data/token_usage_per_stage.csv   # raw token counts per runtime and stage
  scripts/compute_cost.py          # applies pricing and writes the table and macros
  output/cost_summary.tex
```

## How to reproduce

```bash
python scripts/compute_cost.py --usage data/token_usage_per_stage.csv \
  --input-price 1.25 --output-price 10 --out output/
```

Expected output: total cost of about $44.55 and the `\totalinputtokens`, `\totaloutputtokens`, `\totalcost`, `\nodecost`, `\denocost`, `\buncost` macros.

## Notes

- Costs scale linearly with token counts, so switching models only needs a new pricing pair.
- The LLRT experiment (Appendix B) cost $0.39 separately.
- The LaTeX source contains an older commented out cost table (about $28.9 total). Only the current table, with a total of $44.55, is the reported one.
