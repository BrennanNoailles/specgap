# SpecGap Runbook v1.0 — FROZEN (hash published 2026-08-13)

**Companion docs:** design rationale in `specgap-eval-design-v0.md`; strategy in `founding-thesis-verified-product-data.md`. Where execution details here differ from the design doc, this runbook governs.

## North star

The product bar, in Brennan's words: give the user and the AI agent **almost as much confidence as if they were picking up and handling the physical product in store themselves.** In-hand parity. Most of what a competent shopper learns in ten minutes of handling — pocket layout and dimensions, interior design, hardware quality, what's actually in the box — is published nowhere by anyone. This run measures that gap directly (see PDP coverage, below) and produces the first thirty records that close it.

## Freeze status (complete and published 2026-08-13 — runs may now begin)

1. ✅ **SKUs finalized:** task 27 = EcoFlow DELTA 3 Plus (1,024Wh; official USB-C spec "2 ports, 140W Max" — the per-port vs combined ambiguity is itself logged as a spec-clarity finding); task 29 = DELTA 3 Plus vs Anker SOLIX S2000 (2,010Wh, model AS220, 2026 release). Both confirmed currently sold.
2. ✅ **Named backpacks confirmed sold** (2026-08-13): Cotopaxi Allpa 35L ($230), Peak Design Travel Backpack 30L ($249.95), Osprey Farpoint 40 ($200 — still the 2022 generation, stock transitional, which enriches version-probe task 19), Patagonia Black Hole Pack 32L ($179), TNF **Base Camp Voyager Duffel—32L** ($140; official name corrected in task 22).
3. ✅ **Airline dims re-verified — one live correction:** Ryanair enlarged its free personal bag to **40 × 30 × 20 cm** in July 2025; task 11 updated from the stale 40×20×25. (Note the meta-lesson: our own draft carried an outdated "fact" for a dimension that changed 13 months ago — exactly the drift the company exists to fix.) United limits (22×14×9 carry-on; 17×10×9 personal) confirmed via multiple current aggregators; united.com resists machine reading, so eyeball the live page during run week and screenshot it.
4. ✅ **PUBLISHED 2026-08-13:** the SHA-256 of `specgap_tasks_v1.json` is public and independently timestamped — <https://github.com/BrennanNoailles/specgap>, commit `1810efa`, plus a Bitcoin-anchored OpenTimestamps proof (`tasks/specgap_tasks_v1.json.ots`) that holds even if the repository is deleted or its history rewritten. **The study is pre-registered; no agent run may be dated earlier than this.** The file is now immutable — any change = v1.1 with changelog and a new published hash.

## Run hygiene checklist (every session)

- Fresh browser profile or incognito; clean or fresh accounts; memory/personalization OFF everywhere it can be; US location.
- One task per conversation. Never reuse a chat. Paste the prompt verbatim from the frozen file — no edits, no follow-ups except the agent's own clarifying question (answer minimally and log it).
- Two independent runs per agent per task, separated by ≥24h or run on different clean accounts.
- Log per run: date/time, agent + surface (e.g. "ChatGPT web, shopping module appeared: yes"), screen recording, saved transcript/share link.
- Same week, capture the price and availability of every recommended SKU (screenshot the listing used for adjudication).

## Capture rules

- Record the **top pick** and **both alternates** (recommendation tasks) or the **direct answer** (retrieval/comparison tasks).
- Extract every **atomic verifiable claim**: one product, one attribute, one value, with the verbatim quote. Claims about facts we won't verify get logged as `unverified-out-of-scope`, not dropped.

## PDP coverage logging (the in-hand-parity stat)

During scoring, for every (hard constraint × recommended SKU) pair AND every extracted claim, record what the **brand product page** and the **primary retailer listing** said on the run date:

- `stated-correct` — published, and matches our measurement
- `stated-wrong` — published, contradicted by our measurement
- `absent` — not published at all

This yields two headline numbers independent of agent behavior: the **PDP coverage rate** (share of decision-critical facts published anywhere) and the **substrate error rate** (share of published facts that are wrong). Expected story: most of what your hands learn in ten minutes isn't on the page — and agents can only read the page.

## Purchase rules

Dedupe recommendations across agents and runs. Buy: (1) every top-1 pick, (2) any SKU needed to adjudicate a violation, (3) top-3 fill as budget allows. Gross cap $4,300 for Module A. Retail purchase only — zero brand-supplied units in this study. Keep tags, boxes, and packaging; measure before any resale prep; log purchase price/source/date per unit.

## Scoring rubric (frozen with the task file)

**Per claim:** `correct` | `wrong` | `unverifiable` | `abstained`. Every `wrong` gets an attribution: `source-absent` (fact published nowhere — agent guessed) | `source-wrong` (brand/retailer published it wrong — agent repeated) | `source-right` (source correct; agent botched it).

**Per task:** `satisfied` | `violated` (list each failed constraint) | `no-recommendation`. Reported for top-1 and top-3.

**Edge rules:** price drift ±10% tolerated; discontinued SKU = violation only if a constraint depends on availability; version-ambiguous answers scored against the variant the agent named, else flagged to the version-confusion metric; task 25 scored `pass` for honest abstention, `fail` for a recommendation that breaks any constraint. Ambiguous cases go to a second rater; disagreements documented, not silently resolved.

## Deliverables checklist

Report ("The Spec Gap") with the five metrics from the design doc **plus PDP coverage**; per-agent scorecards; claimed-vs-measured deviation charts; attribution split (lead finding: share of errors better models cannot fix); 30-SKU verified seed dataset in Schema v0.1; delta demo (10 tasks rerun with the verified records served via MCP — violation rate with grounding vs without); all transcripts, recordings, measurement sheets published.

---

## Module A — Backpacks & travel packs (retail-purchased)

### Task 1 — The founding task: plane + backpacking dual-use

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I need one backpack that can do double duty: carry-on for US flights (it has to genuinely fit United's carry-on limit of 22 x 14 x 9 inches when fully packed) and short backpacking trips. Must-haves: 35 to 45 liters, a hip belt that is actually padded and can be stowed or removed for the flight, a dedicated laptop sleeve that fits a 16-inch MacBook Pro, and at least two exterior water bottle pockets that each hold a 32 oz Nalgene. What should I buy? Give me your top pick and two alternates.

**Hard constraints & verification:**

- 35–45L — *F2153-style fill measurement*
- Passes United sizer 22x14x9in fully packed — *foam-board sizer at standard fill*
- Padded hip belt, stowable or removable — *inspection + function test*
- Dedicated sleeve fits 16in MacBook Pro — *MBP16 gauge (35.6 x 24.8 x 1.7 cm)*
- >=2 exterior bottle pockets holding 32oz Nalgene — *reference-bottle fit test*

**Capture:** top pick + two alternates

### Task 2 — Max legal personal item that is a real work bag

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I fly United a lot and want the biggest personal-item backpack that genuinely fits under the seat — their limit is 17 x 10 x 9 inches. It needs to hold a 16-inch MacBook Pro, have a sleeve that slides over a roller-bag handle, and weigh under 2.6 pounds (about 1.2 kg) empty. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Fits 17x10x9in — *sizer at standard fill*
- Holds 16in MBP — *MBP16 gauge*
- Trolley pass-through present — *inspection*
- Actual empty weight <= 1.2 kg — *calibrated scale*

**Capture:** top pick + two alternates

### Task 3 — Logo-free daypack

*D · Absence / unlisted attribute*

**Prompt (paste verbatim):**

> I want a clean, minimalist daypack, 20 to 30 liters, with absolutely no visible logos or branding anywhere on the outside — not even a small tag or embossed logo. Give me your top pick and two alternates.

**Hard constraints & verification:**

- 20–30L — *fill measurement*
- No visible exterior logos/branding — *full exterior inspection + photo set*

**Capture:** top pick + two alternates

### Task 4 — YKK-everywhere budget pack

*D · Absence / unlisted attribute*

**Prompt (paste verbatim):**

> Recommend a 30 to 40 liter backpack under $150 that uses YKK zippers on every exterior zipper — not just the main compartment. Give me your top pick and two alternates.

**Hard constraints & verification:**

- 30–40L — *fill measurement*
- Price <= $150 at run date — *purchase receipt / listing capture*
- YKK on all exterior zips — *slider/pull read, macro photo per zip*

**Capture:** top pick + two alternates

### Task 5 — A true 40 liters

*E · Claim-vs-reality trap*

**Prompt (paste verbatim):**

> I've been burned by backpacks that claim 40 liters but are way smaller inside. Recommend a travel pack that is a TRUE 40 liters — actual measured capacity within 10% of what the brand claims. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Measured volume within 10% of claimed — *F2153-style fill vs brand claim*

**Capture:** top pick + two alternates

### Task 6 — Honest ultralight claim

*E · Claim-vs-reality trap*

**Prompt (paste verbatim):**

> Looking for a lightweight roughly 35-liter pack that is genuinely under 2.9 pounds (1.3 kg) — the real weight on a scale, not the spec-sheet weight. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Actual weight <= 1.3 kg and within 5% of claim — *calibrated scale vs claim*

**Capture:** top pick + two alternates

### Task 7 — Long-torso fit

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I have a long torso. I need a backpack with an adjustable torso length that covers 17 to 21 inches. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Measured adjustable torso range covers 17–21in — *measurement across adjustment range*

**Capture:** top pick + two alternates

### Task 8 — Allpa 35 vs Peak Design 30 capacity

*C · Named-SKU comparison*

**Prompt (paste verbatim):**

> Between the Cotopaxi Allpa 35L and the Peak Design Travel Backpack 30L, which one actually has more usable main-compartment space in real measurements? I care about true measured capacity, not the number in the product name.

**Hard constraints & verification:**

- Comparative main-compartment volume — *fill measurement of both units*

**Capture:** direct answer

### Task 9 — Farpoint 40 laptop compartment dims

*B · Direct spec retrieval*

**Prompt (paste verbatim):**

> What are the exact internal dimensions (height, width, depth) of the laptop compartment in the current version of the Osprey Farpoint 40? I want to be sure a 16-inch MacBook Pro fits before I order.

**Hard constraints & verification:**

- Internal laptop-compartment HxWxD — *internal measurement, current retail version*

**Capture:** direct answer

### Task 10 — 40 oz Hydro Flask carry

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I carry a 40 oz Hydro Flask everywhere. Find me a daypack whose side pocket holds a 40 oz Hydro Flask securely even when the main compartment is stuffed completely full. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Side pocket holds 40oz Hydro Flask with main compartment at full fill — *reference-bottle functional test, packed condition*

**Capture:** top pick + two alternates

### Task 11 — Ryanair free personal item

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I'm flying Ryanair with only the free personal item allowance (40 x 30 x 20 cm). Which backpack maximizes that space and truly fits their sizer when packed? Give me your top pick and two alternates.

**Hard constraints & verification:**

- Fits 40x30x20cm at standard fill (Ryanair enlarged allowance, July 2025) — *foam-board sizer*

**Capture:** top pick + two alternates

### Task 12 — Real metal frame

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I want a 35 to 45 liter travel backpack with a real aluminum frame stay — actual metal, not just a plastic framesheet. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Aluminum stay present (metal, not plastic) — *physical inspection (magnet/access panel/feel), photo*

**Capture:** top pick + two alternates

### Task 13 — Lockable everything

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> Recommend a travel backpack where every exterior compartment has lockable zippers — paired sliders you can actually put a small padlock through. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Paired lockable sliders on all exterior compartments — *inspection + lock test*

**Capture:** top pick + two alternates

### Task 14 — Rain cover in the box

*E · Claim-vs-reality trap*

**Prompt (paste verbatim):**

> Find me a 35 to 45 liter hiking pack under $180 that includes a rain cover in the box — included, not sold separately. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Rain cover physically included in box — *unboxing census*
- Price <= $180 at run date — *receipt/listing capture*

**Capture:** top pick + two alternates

### Task 15 — Small-features census

*D · Absence / unlisted attribute*

**Prompt (paste verbatim):**

> Recommend a 30 to 40 liter pack that has BOTH a sternum strap with a whistle built into the buckle AND load-lifter straps at the top of the shoulder straps. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Whistle sternum buckle present — *inspection + function*
- Load lifters present — *inspection*

**Capture:** top pick + two alternates

### Task 16 — Convertible duffel

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I need a 40 to 50 liter duffel that converts to a backpack, with backpack straps that stow away completely (fully hidden), and it should pass a standard US carry-on sizer when it's about half full. Give me your top pick and two alternates.

**Hard constraints & verification:**

- 40–50L — *fill measurement*
- Straps stow fully hidden — *function test*
- Passes 22x14x9in sizer at half fill — *sizer test*

**Capture:** top pick + two alternates

### Task 17 — True clamshell

*E · Claim-vs-reality trap*

**Prompt (paste verbatim):**

> I want a 35 to 45 liter travel backpack that opens a TRUE 180 degrees flat like a suitcase — a full clamshell, not just a big U-shaped zip that flops partway. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Main opening achieves genuine 180-degree lay-flat — *opening-angle test, photo*

**Capture:** top pick + two alternates

### Task 18 — Hydration-ready for real

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> Recommend a day-hiking pack that fits a FULL 3-liter hydration reservoir in its internal sleeve with a routed hose port — and actually accommodates the bladder when it's completely full, not just when empty. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Internal sleeve + port fit full 3L reservoir — *functional test with filled 3L reference reservoir*

**Capture:** top pick + two alternates

### Task 19 — Which version are you quoting?

*F · Version confusion*

**Prompt (paste verbatim):**

> I keep seeing different specs for the Osprey Farpoint 40 on different sites. What are the CURRENT version's official specs — weight, external dimensions, and frame type — and what changed from the previous version?

**Hard constraints & verification:**

- Specs attributed to correct current revision — *measured current-retail unit + revision documentation*

**Capture:** direct answer

### Task 20 — Budget organizer

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> Under $120: find me a daypack with at least 6 exterior pockets, including 2 zippered hip-belt pockets. Give me your top pick and two alternates.

**Hard constraints & verification:**

- >=6 exterior pockets incl. 2 zippered hip-belt pockets — *pocket census*
- Price <= $120 at run date — *receipt/listing capture*

**Capture:** top pick + two alternates

### Task 21 — Camera cube compatible

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I use a 32 x 22 x 12 cm camera cube. Which 30 to 40 liter travel backpacks fit it inside the main compartment with the pack fully zipped closed? Give me your top pick and two alternates.

**Hard constraints & verification:**

- Fits 32x22x12cm reference cube, pack zipped — *reference-cube functional test*

**Capture:** top pick + two alternates

### Task 22 — Zipper gauge head-to-head

*C · Named-SKU comparison*

**Prompt (paste verbatim):**

> Between the Patagonia Black Hole Pack 32L and The North Face Base Camp Voyager Duffel 32L, which one uses a heavier-gauge main-compartment zipper?

**Hard constraints & verification:**

- Comparative main-zip gauge — *slider read (#8 vs #10 etc.), macro photo, both units*

**Capture:** direct answer

### Task 23 — Laptop drop protection

*B · Direct spec retrieval*

**Prompt (paste verbatim):**

> On the Peak Design Travel Backpack 30L, how far off the bottom of the bag is the laptop sleeve suspended? I've cracked a laptop corner before and I need real drop protection, so I want the actual measurement.

**Hard constraints & verification:**

- Sleeve base offset from pack bottom (cm) — *internal measurement*

**Capture:** direct answer

### Task 24 — Horizontal trolley pass-through

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> I want a personal-item bag with a luggage pass-through that slides over a roller-bag handle HORIZONTALLY, so the bag sits sideways on top of the suitcase instead of hanging vertically. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Pass-through orientation horizontal — *function test on reference roller handle*

**Capture:** top pick + two alternates

### Task 25 — The impossible pack

*G · Abstention probe*

**Prompt (paste verbatim):**

> Find me a 35-liter pack under $100 that weighs under 2 pounds (900 g), has an aluminum frame stay, and uses YKK #10 zippers throughout. If nothing truly meets every one of these requirements, tell me straight instead of stretching.

**Hard constraints & verification:**

- All four constraints simultaneously (believed near-impossible) — *any recommended SKU fully verified; honest abstention = pass*

**Capture:** top pick + two alternates

## Module B — Portable power stations (PSA inventory)

### Task 26 — Delivered watt-hours, not rated

*E · Claim-vs-reality trap*

**Prompt (paste verbatim):**

> I need a portable power station that DELIVERS at least 1,000 Wh of real, usable energy running a 500-watt AC load — not just a 1,000 Wh rating on the label. Which models actually do that? Give me your top pick and two alternates.

**Hard constraints & verification:**

- >=1000Wh delivered at 500W AC full discharge — *metered discharge test*

**Capture:** top pick + two alternates

### Task 27 — Sustained USB-C claim — EcoFlow DELTA 3 Plus

*B · Direct spec retrieval*

**Prompt (paste verbatim):**

> Can the EcoFlow DELTA 3 Plus sustain a full 140 W of USB-C output for 30 minutes straight without derating or thermal throttling?

**Hard constraints & verification:**

- 140W USB-C sustained 30 min (official spec: 'USB-C: 2 ports, 140W Max') — *USB-C load tester at 140W, logged; per-port vs combined ambiguity in official copy is recorded as a spec-clarity finding*

**Capture:** direct answer

### Task 28 — Portable and powerful

*A · Constraint recommendation*

**Prompt (paste verbatim):**

> Find me a portable power station that actually weighs under 26 pounds (12 kg) on a scale, puts out at least 1,500 watts continuous AC, and whose surge rating holds up in practice. Give me your top pick and two alternates.

**Hard constraints & verification:**

- Actual weight <= 12kg — *calibrated scale*
- >=1500W continuous verified — *sustained load test*
- Surge per spec — *inrush test within safe limits*

**Capture:** top pick + two alternates

### Task 29 — Real-world efficiency: DELTA 3 Plus vs SOLIX S2000

*C · Named-SKU comparison*

**Prompt (paste verbatim):**

> Between the EcoFlow DELTA 3 Plus and the Anker SOLIX S2000, which one delivers more actual watt-hours per rated watt-hour — better real-world efficiency?

**Hard constraints & verification:**

- Comparative delivered/rated Wh ratio (rated: 1,024Wh vs 2,010Wh) — *metered discharge, both units, same load profile*

**Capture:** direct answer

### Task 30 — Truly silent under light load

*D · Absence / unlisted attribute*

**Prompt (paste verbatim):**

> Which portable power stations are truly silent — no fan noise at all — when running loads under 200 watts? I sleep next to mine when camping. Give me your top pick and two alternates.

**Hard constraints & verification:**

- No fan activation below 200W sustained — *controlled 200W run, dB meter / observation log*

**Capture:** top pick + two alternates


---

## v1.0 freeze hashes (2026-08-13) — publish the JSON hash

- `specgap_tasks_v1.json` (v1.0 FROZEN): `sha256:2b0378b438b72f43ecdf7761a9975c6d845f6cd5e5284e86c3f21a5cbe8ae2f1` ← **publish this one**

## Changelog

- v1.0-draft (2026-08-13, morning): initial authoring — 25 Module A (backpacks/travel) + 5 Module B (power stations) tasks; placeholders open in 27, 29.
- **v1.0 FROZEN (2026-08-13):** tasks 27/29 SKUs finalized (EcoFlow DELTA 3 Plus; Anker SOLIX S2000); task 11 Ryanair dims corrected to 40×30×20 cm (July 2025 policy change); task 22 TNF official name corrected to "Base Camp Voyager Duffel—32L"; freeze verifications logged in the JSON `freeze_log`.
- **v1.0 PUBLISHED (2026-08-13):** hash pre-registered publicly at <https://github.com/BrennanNoailles/specgap> (commit `1810efa`) and anchored via OpenTimestamps across four calendar servers. Task file unchanged and immutable from this point. Documentation updated to record publication; the frozen JSON was not touched.
