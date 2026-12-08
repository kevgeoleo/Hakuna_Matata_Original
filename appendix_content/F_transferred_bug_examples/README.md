# Appendix F: Additional Transferred-Bug Examples

Paper label: `app:transfer_examples`
Figures: `fig:node_trans_to_deno1`, `fig:bun_to_node_trans1`, `fig:not_all_diff`

## What this shows

Extra PoCs for bugs that transfer from one runtime to another, as discussed in RQ1. One example also shows that a differing output is not always a bug.

## Examples

| File | Description |
|---|---|
| `pocs/node_to_deno_crypto_cipheriv.js` | Node bug reproduced in Deno. `createCipheriv('aes-128-gcm', ...).update(Buffer.allocUnsafeSlow(2 ** 31 - 1))` inside try/catch, then checks the process is still alive. |
| `pocs/bun_20975_to_node.js` | Bun issue #20975 translated to Node.js. Spawns `jsdoc` through `child_process.spawnSync(process.execPath, ...)`. Equivalent to `node node_modules/jsdoc/jsdoc.js` on Node and `deno node_modules/jsdoc/jsdoc.js` on Deno. Needs `npm install jsdoc`. |
| `pocs/not_all_diff_are_errors.mjs` | Ed25519 `crypto.sign(null, 'hello', key.privateKey)`. Signing output is the same across runtimes, which makes it a case where a differential output is not an error. |

## How to run

```bash
node    pocs/node_to_deno_crypto_cipheriv.js
deno run -A pocs/node_to_deno_crypto_cipheriv.js
bun     pocs/node_to_deno_crypto_cipheriv.js
```

Compare stdout, stderr, and exit codes across the three runtimes. The expected differences are recorded in `expected/<poc>.md`.

## Notes

- The crypto example allocates about 2 GB. Run it in a container with enough memory.
- Install `jsdoc` locally first, because the Bun example expects `node_modules/jsdoc/jsdoc.js`.
