# CLAUDE.md — SpecGap repo operating instructions

## Context

SpecGap is a pre-registered benchmark measuring how often AI shopping agents get physical-product facts wrong, verified against products we buy and measure. It validates the founding thesis of a physical product-verification company ("verified product data for agentic commerce"). Full plan: `README.md`. Protocol + all 30 task prompts: `runbook/specgap-runbook-v1.md`. Design rationale: `docs/specgap-eval-design-v0.md`.

## Hard invariants — never violate

1. **`tasks/specgap_tasks_v1.json` is FROZEN.** Never edit, reformat, pretty-print, or "fix" it — even whitespace breaks the published pre-registration hash (`sha256:2b0378b438b72f43ecdf7761a9975c6d845f6cd5e5284e86c3f21a5cbe8ae2f1`). If a change is genuinely required, create `specgap_tasks_v1.1.json` with a changelog entry and tell Brennan a new hash must be published; never touch v1.0.
2. **Scoring follows the frozen rubric** in the runbook (labels: correct/wrong/unverifiable/abstained; attribution: source-absent/source-wrong/source-right; edge rules as written). Do not invent new labels mid-analysis; ambiguities get flagged for second-rater adjudication, not silently resolved.
3. **Eval units are retail-purchased only.** No brand-supplied units in this study, ever.
4. **Voice: measurable facts, no superlatives.** Reports and records state values, units, methods, tolerances, and provenance. "Best," "amazing," and editorial adjectives are banned house-wide.
5. **Provenance on everything** — every measurement record carries unit source, date, protocol version, auditor.

## Conventions

- Verified SKU records: one JSON per SKU conforming to `schema/backpack-schema-v0.1.json`, stored in `records/`.
- Run artifacts: `runs/T{task}_{agent}_r{n}_{date}/` containing transcript, screenshots/recording link, listing snapshots.
- Data entry uses the CSV headers in `templates/` — extend columns only by appending, with a note in the README.
- Schema changes = version bump (v0.2, …) with a changelog; old records are never silently migrated.

## Current backlog

See "Build backlog" in `README.md`: scoring pipeline → schema tooling → delta-demo MCP server → report generator → transcript archive. The delta demo (agent grounded on our records vs. ungrounded) is the pitch's closing asset — prioritize correctness over polish.

## Owner

Brennan (brennan@sentinel.world). Strategy documents (founding thesis, identity brief, discovery guide) live in the claude.ai project, not this repo — don't recreate them here.
