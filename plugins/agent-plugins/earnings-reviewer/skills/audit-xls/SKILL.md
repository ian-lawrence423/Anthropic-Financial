---
name: audit-xls
description: Audit a spreadsheet for formula accuracy, errors, and common mistakes. Scopes to a selected range, a single sheet, or the entire model (including financial-model integrity checks like BS balance, cash tie-out, and logic sanity). Triggers on "audit this sheet", "check my formulas", "find formula errors", "QA this spreadsheet", "sanity check this", "debug model", "model check", "model won't balance", "something's off in my model", "model review".
---

## Audit Spreadsheet

Audit formulas and data for accuracy and mistakes. Scope determines depth — from quick formula checks on a selection up to full financial-model integrity audits.

### Step 1: Determine Scope

Ask users which scope they want audited:
- **selection** — currently selected range only
- **sheet** — active sheet only  
- **model** — entire workbook with financial-model integrity checks (BS balance, cash tie-out, roll-forwards, logic sanity)

The **model** scope is deepest for DCF, LBO, 3-statement, merger, comps, or integrated financial models.

### Step 2: Formula-Level Checks (All Scopes)

Check for: formula errors (#REF!, #VALUE!, #N/A, #DIV/0!, #NAME?), hardcodes inside formulas, inconsistent formulas, off-by-one ranges, pasted-over formulas, circular references, broken cross-sheet links, unit/scale mismatches, and hidden rows/tabs.

### Step 3: Model-Integrity Checks (Model Scope Only)

**3a. Structural review:** Input/formula separation, color convention consistency, logical tab flow, date header consistency, unit consistency.

**3b. Balance Sheet:** BS balances every period; RE rollforward logic; goodwill/intangibles flow.

**3c. Cash Flow Statement:** Cash tie-out to BS; CF sums; D&A, CapEx, and working capital matching.

**3d. Income Statement:** Revenue builds; tax calculation; share count tracking.

**3e. Circular references:** Flag intentional (verify iteration exists) vs. unintentional loops.

**3f. Logic & reasonableness:** Growth rates, margins, terminal value dominance, hockey-stick projections, compounding, edge cases.

**3g. Model-type-specific bugs:** DCF (discount rate timing, terminal value, WACC, FCF, tax shield), LBO (debt paydown, PIK interest, management rollover, exit multiple, fees), Merger (accretion/dilution, synergies, purchase allocation, interest, fees), 3-statement (WC signs, depreciation, debt schedule, dividends).

### Step 4: Report

Output findings in a table with columns: #, Sheet, Cell/Range, Severity, Category, Issue, Suggested Fix.

**Severity levels:** Critical (wrong output), Warning (risky patterns), Info (best-practice).

For model scope, prepend: "Model type: [type] — Overall: [status] — [N] critical, [N] warnings, [N] info"

---

## Key Notes

- BS balance is priority
- Hardcoded overrides are the leading silent-bug source
- Sign convention errors (cash inflows/outflows) are common
- VBA macro calculations cannot be audited from formulas alone
