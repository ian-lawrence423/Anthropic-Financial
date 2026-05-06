---
name: xlsx-author
description: Produce a .xlsx file on disk (headless) instead of driving a live Excel workbook — for managed-agent sessions with no open Office app.
---

## XLSX Author

Use when running headless (managed-agent / CMA mode) to deliver an Excel workbook as a file artifact rather than editing a live workbook via `mcp__office__excel_*`.

**Output contract:** Write to `./out/<name>.xlsx`. Return relative path in final message.

## Method

Write a short Python script and run it with Bash using `openpyxl`.

## Conventions (mirror audit-xls)

- Blue = hardcoded input, black = formula, green = cross-sheet link
- No hardcodes in calc cells — every calculation is a formula; inputs on an Inputs tab
- Named ranges for values referenced from decks or memos
- Checks tab that surfaces TRUE/FALSE (BS balance, CF tie, etc.)
- One model per file unless explicitly told otherwise

## When NOT to Use

If `mcp__office__excel_*` tools are available (Cowork plugin mode), use those instead to drive the user's live workbook with review checkpoints. This skill is the headless fallback only.
