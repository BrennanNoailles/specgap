# SpecGap — The Agent-Failure Eval

**Ported from the claude.ai project on 2026-08-13.** This repo is the canonical home for SpecGap *execution*: the frozen task file, runbook, schema, scoring data, and tooling. Strategy documents (founding thesis, identity brief, discovery guide, brand one-pager) remain canonical in the claude.ai project; a courtesy copy of the one-pager is in `docs/`.

## What this is

SpecGap measures, with physically verified ground truth, how often AI shopping agents (ChatGPT, Google AI Mode/Gemini, Perplexity, Amazon Rufus) get product facts wrong. It exists to validate — or kill — a company thesis: that agentic commerce runs entirely on seller-authored product data, and an independent physical-verification layer ("give the agent the confidence of handling the product in store") is the missing trust infrastructure.

One study, four outputs: the validation signal, the pitch asset (a headline error rate nobody else has), the PR hook (per-agent scorecards), and the seed dataset (~30 fully verified SKUs that become the database's first rows and the grounding-demo corpus).

## Status (2026-08-13)

- Task file **FROZEN at v1.0** — 30 tasks (25 backpacks/travel + 5 power stations), zero placeholders.
- Freeze hash: `sha256:2b0378b438b72f43ecdf7761a9975c6d845f6cd5e5284e86c3f21a5cbe8ae2f1` — **published 2026-08-13**. Pre-registration is closed: public commit `1810efa` plus a Bitcoin-anchored OpenTimestamps proof (`tasks/specgap_tasks_v1.json.ots`) that does not depend on this repository. Verification instructions in `FREEZE.md`. **No agent run may precede this timestamp.**
- Module B units on hand: EcoFlow DELTA 3 Plus (1,024 Wh) and Anker SOLIX S2000 (2,010 Wh).
- Freeze verification already caught real drift: Ryanair enlarged its free-bag allowance July 2025 (task 11 corrected); TNF official naming corrected (task 22). Both logged in the JSON `freeze_log` — use as pitch anecdotes.

## The plan

| Step | What | Owner | When |
|---|---|---|---|
| 1 | ✅ Publish freeze hash publicly — commit `1810efa` + OTS proof | Brennan | Done 2026-08-13 |
| 2 | Run all agents: 30 tasks × 4 agents × 2 runs, fresh sessions, memory off, recorded (runbook hygiene checklist) | Brennan | Week 1 |
| 3 | Dedupe recommendations; buy every top pick at retail (~30 packs, ~$4,050 gross) + $300 instrument kit | Brennan | End week 1 |
| 4 | Measure every SKU to Backpack Schema v0.1 (`schema/`); data-entry workbook forthcoming | Brennan | Week 3 |
| 5 | Score: claim extraction, rubric labels, attribution, PDP coverage (Claude does heavy lifting from transcripts + measurement sheets) | Claude + Brennan | Week 4 |
| 6 | "The Spec Gap" report + delta demo (MCP server serving verified records; rerun 10 tasks grounded) | Claude + Brennan | Week 4 |
| 7 | Resell packs (~55% recovery → net ≈ $2,100) | Brennan | Rolling |

**Parallel track (starts now, independent of the eval):** 8–10 discovery conversations per the discovery guide — retailers, returns teams, brands immediately; platform PMs once preliminary numbers exist.

## Metrics (report headliners)

1. **Constraint-violation rate** — % of tasks where the top recommendation breaks a stated must-have (also top-3).
2. **Claim accuracy** — % of atomic verifiable claims that are false.
3. **Attribution split** — false claims classified `source-absent` / `source-wrong` / `source-right`. Lead finding = the (absent+wrong) share, the errors better models cannot fix.
4. **Marketing deviation** — claimed vs measured volume/weight across all SKUs.
5. **Abstention honesty** — confabulation vs honest "doesn't exist" on the impossible task.
6. **PDP coverage** — share of decision-critical facts published anywhere by the brand (`stated-correct` / `stated-wrong` / `absent`), plus substrate error rate. The in-hand-parity stat: most of what your hands learn in ten minutes isn't on the page.

## Kill signals (pre-committed)

Agents' error rate on verifiable specs is already low; no platform willingness to ground on third-party data; cost-per-SKU can't clear viability even with resale recovery and brand samples; a platform announces first-party physical verification.

## Repo map

```
tasks/specgap_tasks_v1.json   ← FROZEN. Never edit, never reformat. Hash above.
runbook/specgap-runbook-v1.md ← Execution protocol + all 30 verbatim prompts + rubric.
docs/specgap-eval-design-v0.md← Design rationale (metrics, rebuttal-proofing, budget).
docs/brand-onepager-launch-verified.md ← Brand outreach draft (strategy docs live in claude.ai project).
schema/backpack-schema-v0.1.json ← Measurement record schema: field, method, tolerance.
templates/*.csv               ← Data-entry headers: runs, claims, recommendations, purchases.
FREEZE.md                     ← Hash, publication instructions, integrity rules.
CLAUDE.md                     ← Operating instructions for Claude Code sessions.
```

## Build backlog (for Claude Code)

1. **Scoring pipeline** — ingest run transcripts → populate `claims.csv` / `recommendations.csv`; enforce rubric labels; compute all six metrics; attribution rollups.
2. **Schema tooling** — validator for `backpack-schema-v0.1.json` records; record store (one JSON per SKU); claimed-vs-measured deviation calc.
3. **Delta demo** — minimal MCP server exposing the verified records (`search_products`, `get_product_record` tools); script the 10-task grounded rerun.
4. **Report generator** — charts (per-agent scorecards, attribution split, deviation) + report skeleton.
5. **Transcript archive** — consistent naming (`runs/T{task}_{agent}_r{n}_{date}/`), hash manifest for published-transcripts credibility.

## Integrity rules

The frozen task file is immutable: no edits, no reformatting (a pretty-printer breaks the hash). Verify anytime: `sha256sum tasks/specgap_tasks_v1.json` → must equal the hash above. Any post-publication change requires v1.1 + changelog + new published hash. Eval units are retail-purchased only — zero brand-supplied units in this study.
