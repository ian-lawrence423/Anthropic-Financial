# earnings-reviewer

**Author:** Anthropic FSI  
**Version:** 0.1.0

End-to-end post-earnings workflow for equity research coverage. Given a ticker, produces three artifacts: updated model (actuals + rolled estimates), variance table (actual vs. consensus vs. prior), and a draft morning note — all within 24 hours of the print.

## Skills

| Skill | Trigger phrases |
|---|---|
| `earnings-analysis` | "earnings update", "quarterly update", "post-earnings report", "Q1/Q2/Q3/Q4 results for [company]" |
| `earnings-preview` | "earnings preview", "what to watch for [company] earnings", "pre-earnings", "preview Q[X] for [company]" |
| `model-update` | "update model", "plug earnings", "refresh estimates", "update numbers for [company]", "new guidance" |
| `audit-xls` | "audit this sheet", "check my formulas", "QA this spreadsheet", "model won't balance", "model review" |
| `morning-note` | "morning note", "morning meeting", "what happened overnight", "trade idea", "morning call prep" |
| `xlsx-author` | Used automatically in headless / managed-agent sessions to write Excel output to disk |

## Agent

**`earnings-reviewer`** — Orchestrates the full workflow end to end. Invoke with a ticker and period; it fans out across skills in sequence and surfaces drafts for senior analyst review.

Example: *"Run earnings-reviewer for SHOP"*

## Optional MCP integrations

| MCP | Purpose |
|---|---|
| `mcp__factset__*` | Pull reported actuals, consensus, and filings |
| `mcp__daloopa__*` | Structured earnings data extraction |

Both are optional. When unavailable, the agent falls back to web search — but verifies the release date is within 3 months of today before proceeding.

## Loading policy

This plugin is **opt-in only**. It is not auto-loaded. Reference it explicitly:
- *"Load earnings-reviewer"*
- *"Run earnings-reviewer for [ticker]"*
- Or invoke any individual skill by name
