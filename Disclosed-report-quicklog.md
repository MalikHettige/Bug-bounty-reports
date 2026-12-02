# Disclosed Report Quicklog

Use this for every report. One row, 2-3 minutes. Promote to the full template (Disclosed reports-template.md) only if a report is rare enough to be worth a deep breakdown — expect maybe 1 in 5 to earn that, not more.

**Method:** read the title only → write your guess → read the report → fill in actual + verdict.

| # | Program | Title | My guess (root cause, before reading) | Actual root cause (one line) | Verdict | Vuln type | Severity | Pattern worth remembering |
|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | |
| 2 | | | | | | | | |

**Verdict** = Right / Partial / Wrong. Same scale as your hypothesis log, so it feeds the same hit-rate habit.

**Pattern worth remembering** — the one thing that transfers to other targets. Not a summary of the report, the reusable lesson. E.g. "export endpoints often skip the ownership check the main CRUD route has" — not "found an IDOR in the export feature."

That's it. No executive summary, no hunter-approach breakdown, no impact analysis — this log is for volume and pattern-matching speed, not for producing a reference document. Save the full template for the rare report where you genuinely want to sit with it.
