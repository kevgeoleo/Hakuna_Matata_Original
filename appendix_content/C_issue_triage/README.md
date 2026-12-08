# Issue Reporting and Triage Across Runtimes

## Issue Reporting and Resolution Metrics

| Metric                              |   Node |   Deno |    Bun |  Total |
| :---------------------------------- | -----: | -----: | -----: | -----: |
| Total issues reported               |      5 |     96 |    128 |    229 |
| Confirmed issues                    |      3 |     88 |    122 |    213 |
| Confirmed issues with linked PR     | 100.0% |  76.1% |  97.5% |  88.7% |
| PR merged (of those w/ PR)          |  66.7% |  77.6% |  20.2% |  41.3% |
| Confirmed issues that are closed    |  66.7% |  86.4% |  45.9% |  62.9% |
| Avg. days to close                  |    9.2 |   13.3 |   36.1 |   22.8 |
| Avg. age of open issues (days)      |  122.5 |   81.8 |   96.0 |   94.2 |
| Bot interaction rate (total issues) |  0.00% | 41.67% | 93.75% | 69.87% |

_Table: Issue Tracking and Resolution Metrics by Runtime._

The table above summarizes the issue resolution and bot interaction statistics across the three runtimes. For this analysis, bot interaction refers to a meaningful interaction between a bot and an issue, including commenting on the issue, linking a pull request, mentioning the issue in a commit, or assigning labels. The number of reported issues varies considerably, with 5 issues for Node.js, 96 for Deno, and 128 for Bun. Deno records the highest proportion of closed issues at 86.4% and the fastest resolution cycle (averaging 13.3 days), followed by Node.js at 66.7% (9.2 days), while Bun lags with a closure rate of 45.9% and an average time to close of 36.1 days.

These closure trends are complemented by differences in pull request outcomes: Deno successfully merges 77.6% of its linked PRs, whereas Bun merges only 20.2%, despite 97.5% of Bun's confirmed issues having a linked PR. This discrepancy in Bun is primarily driven by its automated workflow, where the repository's bot (robobun) rapidly identifies and links relevant pull requests shortly after issue creation; however, these linked PRs remain unmerged until receiving manual maintainer approval, leading to extended resolution delays. The bot interaction data shows a clear divide in repository management styles: 93.75% of Bun issues involved at least one bot interaction, compared to 41.67% of Deno issues and none of the Node.js sample. These metrics indicate that while automated workflows and linkage are heavily integrated into Bun and Deno, high automation and high PR linkage do not automatically translate to faster or more successful issue resolution, maintainers still need to do manual verification.

## Label Distribution Across Confirmed Issues

| Runtime  | Label           | Percentage |
| :------- | :-------------- | ---------: |
| **Node** | fs              |      66.7% |
| **Node** | abortcontroller |      33.3% |
| **Node** | stale           |      33.3% |
| **Deno** | node compat     |      65.9% |
| **Deno** | _no label_      |      27.3% |
| **Deno** | panic           |       2.3% |
| **Deno** | ext/web         |       1.1% |
| **Deno** | node resolution |       1.1% |
| **Deno** | tls             |       1.1% |
| **Deno** | node:http       |       1.1% |
| **Deno** | ext/http        |       1.1% |
| **Deno** | web             |       1.1% |
| **Bun**  | needs triage    |      98.4% |
| **Bun**  | bug             |      94.3% |
| **Bun**  | crash           |       4.1% |
| **Bun**  | enhancement     |       0.8% |
| **Bun**  | node:process    |       0.8% |
| **Bun**  | _no label_      |       0.8% |

_Table: Top Label Distribution Across Confirmed Issues by Runtime._

An analysis of the label distribution across confirmed issues (see the table above) points to different repository management strategies among the runtimes. Bun demonstrates a highly automated approach driven by its repository bot, robobun. Upon issue creation, generic labels such as needs triage (98.4%) and bug (94.3%) are automatically applied. While earlier iterations of the project relied on manual categorization, the introduction of automated tooling has largely replaced human labeling and maintainers rarely intervene to assign more specific technical categories later in the issue lifecycle. In contrast, Deno's triage process is distinctly hands-on and human-driven. Although this manual approach results in a substantial portion of confirmed issues remaining completely unlabeled (27.3%), the labels that are assigned, most prominently node compat (65.9%), are the result of maintainers actively investigating and categorizing reports. This indicates that Deno relies less on AI bots for initial issue handling, fostering a more responsive culture where human maintainers engage directly with the issue content. Meanwhile, Node.js utilizes a targeted categorization strategy that isolates specific core modules, such as the file system (fs, 66.7%).
