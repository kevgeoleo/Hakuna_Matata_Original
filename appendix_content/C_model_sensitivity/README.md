# Appendix C: Model Sensitivity of PoC Reproduction

Paper label: `app:llm_models`
Tables: `tab:llm-comparison-full`, `tab:failure-categories`
Figures: `fig:53742`, `fig:54603`

## What this shows

How the choice of LLM changes the PoC reproduction rate, the cost, and the kind of failures. We reproduced the same 50 Node.js issues with six models and compared them against GPT-5.1, the model used in the main study.

## Results (50 Node.js issues)

| Model | Resolved | Not yet fixed | Regression | Failed repro | Others | Repro rate | Cost |
|---|---|---|---|---|---|---|---|
| GPT-5 mini | 23 | 4 | 3 | 19 | 1 | 62% | $0.18 |
| GPT-5.4 mini | 29 | 7 | 4 | 9 | 1 | 82% | $0.13 |
| GPT-5.1 | 30 | 5 | 5 | 8 | 2 | 84% | $0.24 |
| GPT-5.5 | 34 | 7 | 3 | 5 | 1 | 90% | $1.80 |
| Z.ai GLM-5.2 | 24 | 5 | 3 | 16 | 2 | 68% | $0.00 |
| Llama-70B | 8 | 7 | 16 | 19 | 0 | 62% | $0.00 |

Key points: GPT-5.4 mini is close to GPT-5.1 at about half the cost. GPT-5.5 is best at about 7.5 times the cost of GPT-5.1. The Llama rate is inflated by misclassification, because it labels failed reproductions as `regression_bug` instead of `bad_repro`.

## Failure categories (76 failed reproductions in total)

Verifier misclassification 11, malformed JSON output 22 (18 of them Llama), PoC incorrect 29, deprecated functionality used 5, external tooling dependency 3, TLS handshake failure 3, missing credentials 1, no output generated 2. The per model breakdown is in `results/failure_categories.csv`.

## Worked examples

- Node #54603: Llama pulls in `web-streams-polyfill`, which the report never used, and fails with a dependency error. GPT-5.5 writes a self contained PoC that prints `true`.
- Node #53742: both models write the same PoC. It throws `operation not supported`, which is the expected behavior. GPT-5.5 labels it `fixed`, Llama labels it `regression_bug`.
- Node #49484: GPT-5.5 starts a local TLS server with a self signed certificate. GPT-5-mini connects to `www.example.com`, which the sandbox blocks, so it gets a TLS handshake failure.
- Node #54134 and #56449: missing `console.log` labels in the PoC made the verifier misclassify the output.

## Contents

```
C_model_sensitivity/
  README.md
  data/node_issues_50.json
  config/models.yaml               # model names, endpoints, pricing
  results/<model>/                 # PoCs, verifier output, verdicts
  results/failure_categories.csv
  scripts/run_model_comparison.py
  scripts/categorize_failures.py
```

## How to reproduce

```bash
export OPENAI_API_KEY=<key>      # GPT models
export NVIDIA_API_KEY=<key>      # only if the open models are served through NVIDIA NIM
python scripts/run_model_comparison.py --issues data/node_issues_50.json --models config/models.yaml
python scripts/categorize_failures.py --results results/ --out results/failure_categories.csv
```

Run on Node 24.13.1, Deno and Bun 1.4.0. Expected output: `results/comparison.csv` matching the table above, up to LLM nondeterminism.

## Notes

- The paper text gives the Deno version as `v2..3`. This is a typo. Fix it in the paper and use the real version here.
- The failure table is built from the verdict labels. `bad_repro` cases are assigned to categories manually, so keep `results/failure_categories.csv` as the source of truth.
