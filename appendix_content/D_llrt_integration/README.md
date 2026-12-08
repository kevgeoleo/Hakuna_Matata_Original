# Integrating a Fourth Runtime (LLRT)

In order to understand the time and effort to integrate additional runtimes into the current cross runtime testing pipeline, we conducted an experiment where we chose a new runtime and systematically integrated it with current pipeline.
The runtime that we chose for this experiment is LLRT [llrt] (Low latency runtime) from Amazon AWS labs.
We chose LLRT for our experiment because it is regularly maintained, up to date, and is popular with more than 8000 stars on GitHub.
It is an experimental, lightweight JavaScript runtime designed to address the growing demand for fast and efficient serverless applications.

| Stage / Outcome                 |  Count |
| ------------------------------- | -----: |
| _Original runtime testing_      |        |
| &nbsp;&nbsp;Regression bug      |      6 |
| &nbsp;&nbsp;Resolved bug        |     22 |
| &nbsp;&nbsp;Not yet fixed       |      0 |
| &nbsp;&nbsp;Failed to reproduce |      7 |
| &nbsp;&nbsp;Others              |      0 |
| &nbsp;&nbsp;**Total**           | **35** |
| _Cross-runtime testing_         |        |
| &nbsp;&nbsp;No differential bug |     15 |
| &nbsp;&nbsp;Output discrepancy  |     10 |
| &nbsp;&nbsp;Translated bug      |      1 |
| &nbsp;&nbsp;Failed to translate |      2 |
| &nbsp;&nbsp;Crash               |      0 |
| &nbsp;&nbsp;Unclassified by LLM |      0 |
| &nbsp;&nbsp;**Total**           | **28** |

_Table 1: Result of LLRT integration into Cross runtime pipeline_

We crawled GitHub issues for LLRT and collected 294 issues. After identifying six relevant labels and filtering by label, 59 issues remained.
An LLM-based filter was then applied, resulting in 35 issues.
The PoC generator prompt was modified to fit LLRT-related issues and is provided in the appendix on the LLRT PoC generator prompt.
The results of running the PoC generator on these issues are shown in the Original runtime testing rows of Table 1.
Of the 35 issues given to the PoC reproduction step, 7 could not be reproduced, giving a successful PoC reproduction rate of 80%. The remaining 28 issues were run on Node.js, Deno, and Bun.
The cross-runtime verification step revealed 11 interesting cases (output discrepancy and translated bug), shown in the Cross-runtime testing rows of Table 1.

Table 2 shows the detailed token consumption and cost breakdown for each stage of the pipeline.
The entire experiment cost less than a dollar in LLM tokens ($0.39), owing to the smaller number of issues processed.
As with the previous cross-runtime experiment, the PoC generation stage cost the most, at $0.193.
Part of the cost reduction is also due to the absence of an LLM in the translation layer: instead, Python-based import translation was used, following the same approach applied to Node.js in the earlier cross-runtime experiment.
The LLM was instructed within the PoC generator stage itself to generate cross-compatible code (see the appendix on the LLRT PoC generator prompt for the prompt).

|          | Filter Input | Filter Output | PoC Generation Input | PoC Generation Output | Verifier Input | Verifier Output | Translator Input | Translator Output | Cross Runtime Verifier Input | Cross Runtime Verifier Output |      Cost |
| -------- | -----------: | ------------: | -------------------: | --------------------: | -------------: | --------------: | ---------------: | ----------------: | ---------------------------: | ----------------------------: | --------: |
| **LLRT** |        33382 |           590 |                58849 |                 12884 |          83164 |             376 |                0 |                 0 |                        33833 |                           194 |           |
| **Cost** |       $0.041 |        $0.005 |               $0.073 |                 $0.12 |         $0.103 |          $0.003 |            $0.00 |             $0.00 |                       $0.042 |                        $0.001 | **$0.39** |

_Table 2: Detailed token consumption and cost breakdown of LLRT Integration_

Although the latest version available at that time was LLRT v0.8.1, the experiment was conducted using LLRT v0.8.0, since the published v0.8.1 package incorrectly bundled the v0.8.0 binaries; installing v0.8.1 therefore actually installed v0.8.0. This was reported to LLRT maintainers as issue #1614, which was later fixed. The other runtime versions used were Node.js 24.13.1, Deno 2.8.3, and Bun 1.4.0.

Table 3 lists the reported cross-runtime and regression bugs. For LLRT issue #1399, Deno exhibited the same behavior: `console.log(process.env);` did not print the environment variables. This was reported to Deno as issue #35449.
LLRT issue #926, a previously fixed bug, reappeared as a regression in v0.8.0: a `Request` object constructed with an empty string no longer threw an error. This was reported to LLRT maintainers as issue #1621 and was fixed shortly after.

Figure 1 shows the generated PoC for LLRT issue #824, where `fs.mkdirSync` did not support `./` within the supplied path. The same bug was observed in Deno and reported as issue #35450.
Figure 2 shows the PoC for LLRT issue #374, where cookies set via `headers.append("Set-Cookie")` were not preserved correctly: when two cookies were appended separately, Deno overwrote the first and kept only the second (`BBB=456` in the PoC shown). This was reported to Deno as issue #35451 and later fixed.

|                                        LLRT issue # | Reported to | Bug type      | Bug title                                                                                         |                                       Reported issue # | Sub. Date  | Res. Date  |
| --------------------------------------------------: | ----------- | ------------- | ------------------------------------------------------------------------------------------------- | -----------------------------------------------------: | ---------- | ---------- |
| [1399](https://github.com/awslabs/llrt/issues/1399) | Deno        | Cross runtime | `console.log(process.env)` prints `{}` while environment variables are present                    | [35449](https://github.com/denoland/deno/issues/35449) | 23-06-2026 |            |
|   [926](https://github.com/awslabs/llrt/issues/926) | LLRT        | Regression    | Request accepts empty-string URL instead of throwing                                              |    [1621](https://github.com/awslabs/llrt/issues/1621) | 23-06-2026 | 25-06-2026 |
|   [824](https://github.com/awslabs/llrt/issues/824) | Deno        | Cross runtime | `fs.mkdirSync({ recursive: true })` fails for paths containing dot-segments (e.g. `"./a/b/c/./"`) | [35450](https://github.com/denoland/deno/issues/35450) | 23-06-2026 |            |
|   [374](https://github.com/awslabs/llrt/issues/374) | Deno        | Cross runtime | Headers.append("Set-Cookie") incorrectly loses or merges values in Deno Node compatibility layer  | [35451](https://github.com/denoland/deno/issues/35451) | 23-06-2026 | 25-06-2026 |

_Table 3: List of Cross runtime and regression bugs from LLRT experiment. Sub. Date: Submission date; Res. Date: Resolution date._

```js
const fs = require("fs");

try {
  fs.mkdirSync("./a/b/c/./", { recursive: true });
  console.log("mkdirSync succeeded");
} catch (err) {
  console.error("mkdirSync threw error:");
  console.error(err && err.stack ? err.stack : err);
}
```

_Figure 1: PoC for LLRT issue #824_

```js
const headers = new Headers();

headers.append(
  "Set-Cookie",
  "AAA=123; expires=Sun, 10-Nov-2024 12:29:35 GMT; path=/; domain=.sample.com; HttpOnly",
);

headers.append(
  "Set-Cookie",
  "BBB=456; expires=Sun, 10-Nov-2024 12:29:35 GMT; path=/; domain=.sample.com; HttpOnly",
);

console.log(headers);
```

_Figure 2: PoC for LLRT issue #374_
