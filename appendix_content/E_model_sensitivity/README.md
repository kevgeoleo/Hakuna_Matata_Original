# Model Sensitivity of PoC Reproduction

To compare model performance, we conducted an experiment reproducing 50 Node.js
issues using two cheaper OpenAI mini models (GPT-5 mini, GPT-5.4 mini) and one
newer premium model (GPT-5.5), benchmarked against the primary model used in
this thesis (GPT-5.1). Results are shown in Table 1.
The issues were reproduced using different LLMs listed in Table 1 and run on Node v24.13.1, Deno v2.8.3 and Bun v1.4.0.

| Model        | Resolved | Not yet fixed | Regression | Failed reproduction | Others | Repro Rate |  Cost |
| ------------ | -------: | ------------: | ---------: | ------------------: | -----: | ---------: | ----: |
| GPT-5 mini   |       23 |             4 |          3 |                  19 |      1 |        62% | $0.18 |
| GPT-5.4 mini |       29 |             7 |          4 |                   9 |      1 |        82% | $0.13 |
| GPT-5.1      |       30 |             5 |          5 |                   8 |      2 |        84% | $0.24 |
| GPT-5.5      |       34 |             7 |          3 |                   5 |      1 |        90% | $1.80 |
| Z.ai GLM-5.2 |       24 |             5 |          3 |                  16 |      2 |        68% | $0.00 |
| Llama-70B    |        8 |             7 |         16 |                  19 |      0 |        62% | $0.00 |

_Table 1: Per-model outcome breakdown for PoC reproduction on 50 Node.js issues._

```js
import crypto from "node:crypto";

const { privateKey, publicKey } = crypto.generateKeyPairSync("x25519", {});

const sign = crypto.createSign("sha512");
sign.update("some data to sign");
sign.end();
const signature = sign.sign(privateKey);
console.log("Signature:", signature.toString("hex"));

const verify = crypto.createVerify("sha512");
verify.update("some data to sign");
verify.end();
console.log("Verify:", verify.verify(publicKey, signature));
```

_Figure 1: PoC for Node issue #53742_

```js
// Llama
const { ReadableStream } = require("web-streams-polyfill");
const original = new ReadableStream();
const transfer = structuredClone(original, { transfer: [original] });
console.log(Object.getPrototypeOf(transfer) === ReadableStream.prototype);

// GPT-5.5
const original = new ReadableStream();
const transfer = structuredClone(original, { transfer: [original] });
console.log(Object.getPrototypeOf(transfer) === ReadableStream.prototype);
```

_Figure 2: PoC for Node issue #54603_

The results show a clear performance gap for the older GPT-5 mini (62% repro
rate), while GPT-5.4 mini achieves performance comparable to GPT-5.1 (82% vs.
84%) at roughly half the cost ($0.13 vs. $0.24). GPT-5.5 achieves the
highest reproduction rate (90%) but at nearly 7.5× the cost of GPT-5.1,
making it a poor trade-off for large-scale reproduction campaigns. Among
open-source models, GLM-5.2 outperforms the older GPT-5 mini but falls short
of the newer GPT variants.

The Llama 70B model achieves a 62% reproduction rate; however, close inspection
of the generated PoCs reveals that this figure is inflated by systematic
misclassification. The model labels failed reproductions under incorrect
categories rather than `bad_repro`, artificially boosting its apparent
success rate. Two representative examples illustrate this pattern.

For example, consider Node issue #54603 shown in Fig 2. Rather
than reproducing the original bug, Llama introduces an external npm package
(`web-streams-polyfill`) not present in the original report, causing the
PoC to fail with a dependency error.
GPT-5.5, by contrast, produces a self-contained PoC that correctly prints `true`, confirming the issue is reproducible.
Despite being a clear reproduction failure, Llama misclassifies this as a regression bug.
Consider Node issue #53742 (Fig. 1), which is another example where Llama misclassifies an issue output.
Both Llama and GPT-5.5 generated the same PoC, which throws an `operation not supported` error (the expected behavior) upon execution.
GPT-5.5 correctly classifies this as `fixed`, whereas Llama
misclassifies it as `regression_bug`.

| Failure Category              | GPT-5-mini | GPT-5.4-mini | GPT-5.1 | GPT-5.5 |  ZAI   | Llama  | Total  |
| ----------------------------- | :--------: | :----------: | :-----: | :-----: | :----: | :----: | :----: |
| Verifier Misclassification    |     4      |      1       |    1    |    0    |   5    |   0    |   11   |
| Malformed JSON Output         |     1      |      1       |    0    |    1    |   1    |   18   |   22   |
| PoC Incorrect                 |     11     |      5       |    5    |    2    |   5    |   1    |   29   |
| Deprecated Functionality Used |     1      |      1       |    1    |    1    |   1    |   0    |   5    |
| External Tooling Dependency   |     1      |      0       |    0    |    1    |   1    |   0    |   3    |
| TLS Handshake Failure         |     1      |      0       |    1    |    0    |   1    |   0    |   3    |
| Missing Credentials           |     0      |      1       |    0    |    0    |   0    |   0    |   1    |
| No Output Generated           |     0      |      0       |    0    |    0    |   2    |   0    |   2    |
| **Total**                     |   **19**   |    **9**     |  **8**  |  **5**  | **16** | **19** | **76** |

_Table 2: Categorization of PoC reproduction failures by LLM._

Table 2 shows the different categories of failed reproductions for each LLM Model.
Out of 19 bad reproductions in Llama, 18 were due to malformed JSON output from PoC verifier.
Beyond that, all LLM models generate incorrect PoCs (row 3) that do not reproduce the buggy behavior.
This is predominantly due to factors like: Use of CJS Syntax within ESM files, LLM failing to produce all required files and missing commands within PoC.
There was an issue with a deprecated command line option that was needed to reproduce the PoC that failed consistently across all LLMs except Llama where it was a malformed JSON response.
There were also instances where the verifier misclassified output labels, particularly for models such as GPT-5-mini and ZAI.
As an example, for Node issue #54134, GPT-5-mini attempted to reproduce both the expected and actual behavior in separate JavaScript files, then ran them together by chaining commands with the & operator, without clearly specifying which output corresponded to which behavior.
This ambiguity led the verifier to misclassify the result as a bad reproduction.
In contrast, models such as GPT-5.5 reproduced only the actual behavior necessary to demonstrate the bug, avoiding this confusion.
Consider another example, Node issue #56449, where the PoC generated by GPT-5.5 included `console.log` statements that helped the verifier disambiguate the output, whereas the PoC generated by GPT-5-mini omitted such statements, again leading to a misclassification.

Node issue #49484 required establishing a TLS-connection to a website and then calling `tlssocket.resetAndDestroy()` function to reproduce the failure behavior.
More expensive model like GPT-5.5's produced a self-contained reproduction,
it spins up a local TLS server with a freshly generated self-signed certificate and connects to it via 127.0.0.1, so the handshake completes locally and `resetAndDestroy()` is actually called, reproducing the true bug.
GPT-5-mini instead reused the reporter's original snippet as it is, connecting to the external host `www.example.com` over the real network.
In the sandboxed execution environment, outbound TLS to arbitrary external hosts is blocked, which manifests as a generic TLS handshake failure alert.
