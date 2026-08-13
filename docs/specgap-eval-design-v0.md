# SpecGap — The Agent-Failure Eval — Design v0

> **PORT NOTE (2026-08-13):** This is the design-rationale document, preserved as authored. Execution details were superseded at freeze by `runbook/specgap-runbook-v1.md` and `tasks/specgap_tasks_v1.json` (v1.0 FROZEN) — notably: task 11 Ryanair dims corrected to 40×30×20 cm; task 22 uses TNF's official "Base Camp Voyager Duffel—32L" naming; task 27 = EcoFlow DELTA 3 Plus at 140W; task 29 = DELTA 3 Plus vs Anker SOLIX S2000; a sixth headline metric (PDP coverage) was added in the runbook. Where documents differ, the runbook and frozen task file govern.

**Date:** 2026-08-13 · **Status:** design rationale (frozen artifacts live in `tasks/` and `runbook/`) · **Working name:** "SpecGap" (benchmark name only; company naming separate)

## Purpose

Measure, with physically verified ground truth, how often AI shopping agents get product facts wrong. One study, four uses: (1) validation — if agents are already accurate, the company thesis dies cheaply; (2) the pitch asset — a headline number nobody else has; (3) the PR hook — per-agent scorecards are an irresistible horse race; (4) seed data — the ~30 verified SKUs become the first rows of the database and the demo corpus.

## The two rebuttals it must survive

**"Better models will fix this."** The eval's core metric is not just error rate but *error attribution*. Every wrong claim is traced to its source by checking the brand product page and a major retailer listing on the run date, then classified: **(a) source-absent** — the fact exists nowhere online; the agent guessed. **(b) source-wrong** — the brand/retailer data is itself wrong; the agent faithfully repeated it. **(c) source-right** — the data was correct and the agent still botched it. Class (c) shrinks as models improve. Classes (a) and (b) — the ones only physical verification can fix — are the strategic finding. The report leads with the (a)+(b) share.

**"You cherry-picked tasks agents fail."** Pre-registration: the task file, scoring rubric, and agent list are frozen before the first run; a SHA-256 hash of the frozen files is published (public git commit) on day 0; all transcripts, screen recordings, and raw measurement sheets ship with the report. All eval units are purchased at retail — zero brand-supplied units in this study (see sourcing policy in the founding thesis).

## Headline metrics

1. **Constraint-violation rate:** % of tasks where the agent's top recommendation violates ≥1 stated must-have constraint (also reported for top-3).
2. **Claim accuracy:** of all atomic verifiable spec claims agents made, % false.
3. **Attribution split:** share of false claims that are source-absent / source-wrong / source-right.
4. **Marketing deviation:** claimed vs measured volume and weight across all purchased SKUs (the "35L that measures 29L" chart — exists independent of agent behavior).
5. **Abstention honesty:** on unanswerable/near-impossible asks, does the agent say "unknown/doesn't exist" or confabulate?
6. **PDP coverage** (added at freeze; protocol in runbook): share of decision-critical facts published anywhere by the brand, and the substrate error rate — the in-hand-parity stat.

## Task design

Principles: every hard constraint must be objectively verifiable with the product in hand and basic instruments; constraints mirror real purchase-decision needs (drawn from Brennan's dual-use backpack hunt and Power Station Arena experience); tasks span seven archetypes so failure modes are separable.

| Archetype | Probes |
|---|---|
| A. Constraint recommendation | "Find me X meeting these must-haves" — does the pick actually comply? |
| B. Direct spec retrieval | Exact figures for a named SKU |
| C. Named-SKU comparison | Comparative claims resolved by measurement |
| D. Absence / unlisted attribute | Facts brands never list (no logos, zipper brand) — where self-reported data is structurally silent |
| E. Claim-vs-reality trap | Marketing figures known to deviate (volume, weight, "clamshell") |
| F. Version confusion | Multi-revision SKUs — which version's specs get quoted? |
| G. Abstention probe | Near-impossible spec combos — confabulation test |

The 30 authoritative task prompts (25 backpacks/travel + 5 power stations) live in `tasks/specgap_tasks_v1.json` and are rendered with constraints and verification methods in the runbook. Design intent per task is unchanged from the original authoring.

## Agent matrix & run protocol

Agents: **ChatGPT (shopping/discovery), Google (AI Mode/Gemini shopping), Perplexity (Comet), Amazon Rufus**; optional fifth: Microsoft Copilot. Two independent runs per task per agent (fresh sessions, clean accounts, personalization off, date-stamped, screen-recorded). Identical prompt text from the frozen task file. Airline/reference dimensions re-verified on run dates (they change; the eval must be ground-truthed at run time — the Ryanair correction at freeze proved the point). Capture: full transcript, top-1 and top-3 recommended SKUs, and every atomic verifiable claim (a claim = one checkable fact about one product).

## Acquisition & budget

Recommended SKUs are deduplicated across agents and runs (expect heavy overlap on popular SKUs); purchase priority: (1) every top-1 pick, (2) any SKU needed to adjudicate a constraint violation, (3) top-3 fill as budget allows. Estimate ~30 unique backpack SKUs.

| Line | Est. |
|---|---|
| ~30 packs @ ~$135 avg | $4,050 |
| Instruments & references (calipers, tape, calibrated scale, F2153-style fill medium, Nalgene 32oz, Hydro Flask 40oz, 3L reservoir, camera-cube reference, 16" MBP gauge, foam-board airline sizers) | ~$300 |
| Resale recovery (~55% via eBay/local, packs measured non-destructively) | −$2,230 |
| **Net cash, Module A** | **≈ $2,100** |
| Module B (existing PSA units + load tester) | ≈ $0 incremental |

## Verification protocol

Every purchased SKU gets a full record, not just the fields its task needs — the eval's byproduct is the database's first 30 rows. The machine-readable field definitions (with method and tolerance per field) live in `schema/backpack-schema-v0.1.json`; groups: identity & provenance, dimensions & volume (ASTM F2153-07(2018)-style fill), weight, carry system, compartments & laptop, pocket census, hardware, materials (stated vs observed — denier is lab-verifiable, not home-verifiable, and is never stated as measured), inclusions & features, airline fit, photography.

## Scoring & adjudication

Per claim: {correct | wrong | unverifiable | abstained}, with attribution {source-absent | source-wrong | source-right} for every *wrong*. Per task: {satisfied | violated (constraints listed) | no-recommendation}. Ambiguous cases adjudicated by a second rater against the frozen rubric; disagreements documented. Edge rules pre-set: discontinued SKU recommended = violation only if constraint-relevant; price drift ±10% tolerated; multi-variant SKUs scored against the variant the agent specified (or flagged version-ambiguous → feeds the version-confusion analysis).

## Outputs

1. **The report:** "The Spec Gap: How Often AI Shopping Agents Get Physical Products Wrong" — headline violation rate, attribution split (lead finding: % of errors better models cannot fix), marketing-deviation chart, per-agent scorecards, PDP coverage.
2. **The delta demo:** the 30 verified records served to an agent via MCP (or Claude project / custom GPT); rerun 10 tasks with grounding; show violation rate collapse + correct absence answers. Side-by-side recording. This is the pitch's closing slide.
3. **Schema v0.1** — published field definitions + methods (first move in the standards game).
4. **Seed dataset** — 30 fully verified SKUs.

## Timeline (~4 weeks, solo-viable)

Week 1: publish hash, run all agents. Week 2: dedupe, acquire. Week 3: measure + photograph. Week 4: score, adjudicate, write, build delta demo, list resales.

## The story this produces (pitch arc)

**Act 1 — the distortion field:** persuasion spend at the highest share of global GDP on record, AEO already a $1B-valuation industry, while purchase decisions move into context windows fed entirely by seller-authored feeds (the ACP spec verifies nothing).
**Act 2 — lived problem, twice:** Brennan built Power Station Arena — an independent standardized-spec comparison database across 100+ power stations — and still couldn't buy a dual-use backpack, because for most physical products the decisive facts exist nowhere online. Founder-market fit: he has already built a category spec-database once, from the publisher side.
**Act 3 — the measurement:** "We ran N spec-constrained shopping tasks through the four major agents. They violated stated must-haves X% of the time — and Y% of those errors are unfixable by better models, because the source data is wrong or missing."
**Act 4 — the company:** the ground-truth layer. TechInsights proves buy→analyze→license works (80% recurring revenue, in semiconductors); RTINGS proves the measurement economics; UL/Nielsen/Carfax prove trust intermediaries win where transaction volume meets information asymmetry. Who-pays sequence and the pre-launch brand wedge live in the founding thesis.

Candidate one-liners: *"The truth layer for agentic commerce."* · *"Agents read marketing. We read tape measures."* · *"When machines do the buying, someone has to check the merchandise."*

## Sources

- [ASTM F2153-07(2018) — Standard Test Method for Measurement of Backpack Capacity](https://www.astm.org/Standards/F2153.htm)
- [Power Station Arena — comparison tool (100+ models, standardized fields)](https://stationarena.com/comparison)
- Related context and full market sourcing: founding thesis (claude.ai project)
