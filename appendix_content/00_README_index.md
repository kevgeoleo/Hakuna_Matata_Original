# Appendix Material Index

This folder holds one README per appendix section of the paper. Each README states what the appendix section shows, which numbers it reports, how to regenerate them, and what to expect.

| README | Paper appendix | Label |
|---|---|---|
| `A_issue_triage/README.md` | Issue Reporting and Triage Across Runtimes | `app:issue_triage` |
| `B_llrt_integration/README.md` | Integrating a Fourth Runtime (LLRT) | `app:llrt` |
| `C_model_sensitivity/README.md` | Model Sensitivity of PoC Reproduction | `app:llm_models` |
| `D_unsuccessful_reproductions/README.md` | Unsuccessful Reproductions by Runtime | `app:repro_failures` |
| `E_poc_generator_prompt/README.md` | PoC Generator Prompt | `app:poc_prompt` |
| `F_transferred_bug_examples/README.md` | Additional Transferred-Bug Examples | `app:transfer_examples` |
| `G_builtin_modification_measurement/README.md` | Ecosystem Measurement of Built-in Modification | `app:barriers` |
| `H_fix_strategies/README.md` | How developers fix different classes of vulnerabilities | `app:how_dev_fix_vuln` |
| `I_advisories/README.md` | Assigned CVEs and GHSA advisories | `tab:advisories` |
| `J_cost/README.md` | Cost | (unlabeled section) |

## Conventions used in every README

- Paths written as `<...>` are placeholders. Replace them with the real artifact paths.
- Runtime versions used in the paper: Node.js 24.13.1, Deno 2.8.3 (2.7.11 in the main reproduction study, see Appendix D), Bun 1.4.0, LLRT 0.8.0.
- Pipeline stages: Filter, PoC Generation, Verifier, Translator, Cross Runtime Verifier.
- Verdict labels: `fixed`, `regression_bug`, `no_prob`, `bad_repro`, `LLM_op`, `RUN_op`, `verifier_op`.
