# Appendix E: PoC Generator Prompt

Paper label: `app:poc_prompt`
Figure: `fig:poc-gen-template`

## What this shows

The structure of the prompt that turns a GitHub issue into a machine readable PoC. The paper shows an idealized version. This folder holds the exact prompts.

## Prompt variants

| Runtime | File | Role line |
|---|---|---|
| Node.js | `prompts/poc_generator_node.txt` | PoC reproduction agent for Node |
| Deno | `prompts/poc_generator_deno.txt` | Senior QA Engineer and Deno/Node.js runtime specialist |
| Bun | `prompts/poc_generator_bun.txt` | Senior QA Engineer and Bun/Node.js runtime specialist |
| LLRT | `prompts/poc_generator_llrt.txt` | See Appendix B |

## Output format

The model must return only a valid JSON object, with no markdown code fences and no extra text. The exact schema is in `prompts/output_schema.json`. This is the schema referred to as Figure 7 in the paper.

## Rules in the prompt

1. Minimalism: fewest commands and files, everything in one folder.
2. Runtime centric commands: `node <file>`, `deno run <file>`, `npm install` and so on.
3. File extension strictness: correct `.mjs` and `.cjs` use so CJS code runs on Deno and ESM code runs on Node. Correct test runner file names for Bun.
4. Linux environment: only Linux commands and paths.
5. Postgres: connection details when a database is needed.
6. Cleanup: free the port before running.
7. Code fixes: add missing imports, variables, and files.
8. Key generation: use `openssl` rather than invented keys.
9. Focus on the bug: do not generate code for the expected behavior.
10. Fail fast: if "X works but Y crashes", reproduce Y.
11. Server rule: start long running servers in the background.

## How to use

```bash
python scripts/generate_poc.py --runtime node --issue <issue.json> --prompt prompts/poc_generator_node.txt
```

## Notes

- Keep the prompt files in sync with the version actually used for the reported numbers. Record the git commit of the prompt in `results/` for every run.
