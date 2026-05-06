---
name: model-update
description: Update financial models with new data — quarterly earnings, management guidance, macro changes, or revised assumptions. Adjusts estimates, recalculates valuation, and flags material changes. Triggers on "update model", "plug earnings", "refresh estimates", "update numbers for [company]", "new guidance", or "revise estimates".
---

## Model Update

Update a financial model with new data, revise forward estimates, and recalculate valuation.

### Step 1: Identify the Update Trigger

Determine what is driving the update:
- **Earnings**: New actuals to plug in + guidance revision
- **Guidance change**: Management revised outlook mid-quarter
- **Macro change**: Rate, FX, commodity assumption shift
- **Event-driven**: M&A, restructuring, product launch

### Step 2: Plug New Actuals

For earnings updates, enter reported figures:
- Revenue (total and by segment)
- Gross margin / gross profit
- Operating expenses (by line)
- EBITDA
- EPS (adjusted and GAAP)
- Segment detail as available
- Balance sheet / cash flow highlights if material

Every changed cell must be traceable to a source (earnings release, 10-Q, 8-K).

### Step 3: Revise Forward Estimates

Update current fiscal year and next fiscal year estimates:
- Revenue growth rate
- Gross margin trajectory
- Opex as % of revenue
- EBITDA margin
- EPS

Document key assumption changes:
```
UPDATED ESTIMATES:
                    Old Est     New Est     Change      Reason
FY[Year]E Revenue   $XX.XB      $XX.XB      +X.X%      [Brief reason]
FY[Year]E EBITDA    $X.XB       $X.XB       +X.X%      [Brief reason]
FY[Year]E EPS       $X.XX       $X.XX       +X.X%      [Brief reason]
```

### Step 4: Recalculate Valuation

- Update DCF with revised cash flows
- Recalculate P/E, EV/EBITDA at new estimates
- Derive updated price target
- Check vs. comparable company trading multiples

### Step 5: Summarize Changes

One paragraph capturing:
- What changed and why
- Direction of estimate revision (up/down/neutral)
- Rating/PT action (maintain, raise, lower)
- Key risk to the revised estimates

### Step 6: Output

- Updated Excel model (actuals plugged, estimates revised, valuation refreshed)
- Estimate change summary table (old vs. new with % change)

## Key Notes

- Reconcile reported figures to prior model actuals before rolling forward
- Track revision history — note date and reason for each estimate change
- Separate signal (structural changes) from noise (one-time items)
- Cross-check revised estimates against consensus after updating
- Watch share count carefully — dilution from options/converts changes EPS materially
