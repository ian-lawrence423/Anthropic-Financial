# Anthropic Financial

Tracking repo for Anthropic-released plugins in the financial services domain. Skills and agents here are authored by Anthropic (FSI team) and stored for reference and manual loading.

> **Loading policy:** These skills and agents do NOT auto-load into Claude. Load them explicitly when needed by referencing the skill or agent file directly. Do not add this repo to your Claude skills path.

---

## Repo Structure

```
Anthropic-Financial/
└── plugins/
    └── agent-plugins/         # Anthropic-published plugins (each is a self-contained unit)
        └── [plugin-name]/
            ├── .claude-plugin/
            │   └── plugin.json        # Plugin metadata
            ├── agents/
            │   └── [agent].md         # Agent definition (orchestrator)
            └── skills/
                └── [skill-name]/
                    ├── SKILL.md
                    └── references/    # Supporting reference docs (if any)
```

---

## Installed Plugins

### earnings-reviewer `v0.1.0`
*Anthropic FSI · Added May 2026*

End-to-end post-earnings workflow — transcript to model update to note draft. Designed for equity research coverage; works interactively on a single name or fanned out across a coverage list as a managed agent.

**Agent:** `earnings-reviewer` — orchestrates the full workflow

**Skills:**

| Skill | What It Does |
|---|---|
| `earnings-analysis` | Creates institutional-grade earnings update reports (8–12 pages, 3,000–5,000 words). Beat/miss analysis, estimate updates, thesis impact, 8–12 charts. |
| `earnings-preview` | Pre-earnings framework — consensus table, bull/base/bear scenarios, catalyst checklist, options-implied move. |
| `model-update` | Plugs actuals into coverage model, revises forward estimates, recalculates valuation, flags material changes. |
| `audit-xls` | Audits spreadsheet for formula errors, model integrity (BS balance, cash tie-out, logic sanity). Selection / sheet / full model scope. |
| `morning-note` | Drafts 7am morning note — overnight developments, beat/miss table, trade ideas. Tight, opinionated, max 1 page. |
| `xlsx-author` | Headless Excel output via openpyxl for managed-agent sessions with no live Office app. |

**Workflow sequence:**
```
earnings-analysis → model-update → audit-xls → morning-note
       ↑
  earnings-preview  (pre-earnings, runs before the event)
```

**MCP dependencies:** `mcp__factset__*`, `mcp__daloopa__*` (for actuals and consensus pull in managed-agent mode)

**How to load:**
```
Read the agent definition at:
plugins/agent-plugins/earnings-reviewer/agents/earnings-reviewer.md

Or load individual skills from:
plugins/agent-plugins/earnings-reviewer/skills/[skill-name]/SKILL.md
```

---

## Adding a New Plugin

1. Create folder: `plugins/agent-plugins/[plugin-name]/`
2. Add `.claude-plugin/plugin.json` with name, version, description, author
3. Add agent definition in `agents/[agent-name].md` (if orchestrated)
4. Add skill folders in `skills/[skill-name]/SKILL.md`
5. Update this README under **Installed Plugins**
6. Commit and push

Do not modify the loading policy — these plugins remain opt-in only.

---

## Related Repos

| Repo | Purpose |
|---|---|
| [`Claude-skills`](https://github.com/ian-lawrence423/Claude-skills) | Pattern's custom skill library — investment analysis, research, IC memo workflow, document production |
