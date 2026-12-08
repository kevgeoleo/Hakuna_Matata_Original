# Appendix A: Issue Reporting and Triage Across Runtimes

Paper label: `app:issue_triage`
Tables: `tab:reported_issue_metrics`, `tab:label_distribution`

## What this shows

How the bugs we reported to Node.js, Deno, and Bun were handled by each project's maintainers. It compares closure rate, pull request linkage, merge rate, time to close, and how much of the triage is done by bots.

## Headline numbers

| Metric | Node | Deno | Bun | Total |
|---|---|---|---|---|
| Total issues reported | 5 | 96 | 128 | 229 |
| Confirmed issues | 3 | 88 | 122 | 213 |
| Confirmed issues with linked PR | 100.0% | 76.1% | 97.5% | 88.7% |
| PR merged (of those with PR) | 66.7% | 77.6% | 20.2% | 41.3% |
| Confirmed issues that are closed | 66.7% | 86.4% | 45.9% | 62.9% |
| Avg. days to close | 9.2 | 13.3 | 36.1 | 22.8 |
| Avg. age of open issues (days) | 122.5 | 81.8 | 96.0 | 94.2 |
| Bot interaction rate (total issues) | 0.00% | 41.67% | 93.75% | 69.87% |

Top labels on confirmed issues: Node (`fs` 66.7%), Deno (`node compat` 65.9%, no label 27.3%), Bun (`needs triage` 98.4%, `bug` 94.3%).

## Definitions

- **Bot interaction**: a meaningful interaction between a bot and an issue. This means commenting, linking a pull request, mentioning the issue in a commit, or assigning labels.
- **Linked PR**: found through the GitHub GraphQL timeline events `CrossReferencedEvent` and `ConnectedEvent`.
- **Bun bot**: `robobun`. The six bot accounts counted are listed in `<path/to/bot_accounts.txt>`.

## Contents

```
A_issue_triage/
  README.md
  data/confirmed_issues.csv      # one row per confirmed issue (213 rows)
  scripts/issue_stats.py         # per runtime statistics and bot interaction rates
  scripts/label_distribution.py  # label percentages per runtime
  output/                        # generated tables
```

## How to reproduce

```bash
export GITHUB_TOKEN=<token>   # needed for the GraphQL calls
python scripts/issue_stats.py --input data/confirmed_issues.csv --out output/
python scripts/label_distribution.py --input data/confirmed_issues.csv --out output/
```

Expected output: `output/issue_metrics.csv` matching the table above, and `output/label_distribution.csv`.

## Notes

- Numbers depend on the date of the GitHub snapshot. Open versus closed state and merge state change over time, so a fresh run will drift from the paper values. Use the frozen snapshot in `data/` to match the paper exactly.
- The Node sample is small (5 reported, 3 confirmed), so its percentages move a lot with a single issue.
- High automation and high PR linkage in Bun do not mean faster resolution. Linked PRs wait for manual maintainer approval.
