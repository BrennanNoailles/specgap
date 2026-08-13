# FREEZE.md — Pre-registration record

**File:** `tasks/specgap_tasks_v1.json` · **Version:** 1.0 · **Frozen:** 2026-08-13

**SHA-256:** `2b0378b438b72f43ecdf7761a9975c6d845f6cd5e5284e86c3f21a5cbe8ae2f1`

## Publication

The hash must be public and independently timestamped BEFORE the first agent run.

**A local git commit is not a timestamp.** Commit dates are author-supplied and
can be set to any value via `GIT_COMMITTER_DATE`; an offline repository proves
nothing about when a file existed. Pre-registration requires a record witnessed
by a party other than the author. Two are used here, and they fail independently:

### 1. OpenTimestamps (Bitcoin-anchored) — COMPLETE

`tasks/specgap_tasks_v1.json.ots` is a timestamp proof committed alongside the
frozen file. Created 2026-08-13, submitted to four independent calendar servers
(alice + bob @ opentimestamps.org, finney @ eternitywall.com, catallaxy.com),
and anchored into the Bitcoin blockchain. It does not depend on GitHub, on this
repository's history, or on trusting the author's clock.

Verify (requires `pip install opentimestamps-client`):

```
ots verify tasks/specgap_tasks_v1.json.ots
```

The proof binds to file hash `2b0378b4…8ae2f1`. If the task file is altered by
even one byte, verification fails.

**Pending upgrade:** attestations are initially *pending* — the Bitcoin block
confirming them is mined within a few hours. Once confirmed, run:

```
ots upgrade tasks/specgap_tasks_v1.json.ots
```

then commit the upgraded proof. This replaces the calendar attestations with a
complete Bitcoin block-header path, at which point the timestamp is verifiable
with no live server at all.

### 2. Public GitHub push — COMPLETE

Published 2026-08-13 to <https://github.com/BrennanNoailles/specgap>, initial
commit `1810efa332a501f59c814949748fd926356e6cb6`. GitHub records the push
server-side, and the file is readable by anyone wanting to re-run the hash.

End-to-end check performed at publication (anyone can repeat it):

```
curl -sL -o t.json https://raw.githubusercontent.com/BrennanNoailles/specgap/main/tasks/specgap_tasks_v1.json
shasum -a 256 t.json
# → 2b0378b438b72f43ecdf7761a9975c6d845f6cd5e5284e86c3f21a5cbe8ae2f1
```

Optional third witness — tweet:

> Pre-registering a study: 30 shopping tasks for AI agents, to be scored against physically measured products. Task file SHA-256: 2b0378b438b72f43ecdf7761a9975c6d845f6cd5e5284e86c3f21a5cbe8ae2f1. Tasks, methodology, and all transcripts publish with the results.

## Verify integrity anytime

```
sha256sum tasks/specgap_tasks_v1.json
# → 2b0378b438b72f43ecdf7761a9975c6d845f6cd5e5284e86c3f21a5cbe8ae2f1
```

If it doesn't match: the file was modified (even reformatting whitespace does this). Restore from the original; never re-freeze silently.

`.gitattributes` marks the file `-text` so that no contributor's `core.autocrlf`
setting can normalize its line endings on checkout. That rewrite would change
the bytes, break this hash, and leave no visible trace in a diff.

### One intentional discrepancy

The frozen file's own `status` field reads *"FROZEN v1.0 — pending public hash
publication by founder."* That sentence is now outdated and will never be
corrected. It records the file's state at the instant it was frozen, which is
precisely what a pre-registration is for; editing it to say "published" would
change the bytes and destroy the hash it describes. The frozen artifact is a
historical record, not a live document. This file tracks current status.

## Freeze log (what was verified/corrected at freeze — full detail in the JSON `freeze_log` field)

- Tasks 27/29 finalized: EcoFlow DELTA 3 Plus; Anker SOLIX S2000 (both confirmed sold 2026-08-13).
- Task 11 corrected: Ryanair free-bag allowance is 40×30×20 cm since July 2025 (draft had stale 40×20×25).
- Task 22 corrected: official name "The North Face Base Camp Voyager Duffel—32L."
- Five backpack SKUs confirmed at retail; Osprey Farpoint 40 noted transitional stock (enriches version-probe task 19).
- United dims confirmed via aggregators; eyeball united.com during run week and screenshot (page resists machine reading).
