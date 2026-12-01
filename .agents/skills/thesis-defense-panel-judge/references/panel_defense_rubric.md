# Academic thesis defense panel rubric

## Four-seat panel evaluation matrix

|Panel seat|Primary documents audited|Blocking failure criteria|
|---|---|---|
|Chair / Methodologist|`01`, `02`/`03` Ch 1-3, `04d`|Broken Objective-to-Method traceability, Scope/Limitation self-contradiction, misstated objective counts, missing consent/locale clarity|
|Technical / Algorithm Examiner|`02`/`03` Ch 1 & 3, `04e`, `05a`-`05c`|Dropped equations/units (`()`), live auto-drain claims contradicting monitoring-only actuation lockout, unbounded claims of species/sensor proof without calibration, wrong EDTA indicator (verify against code without demanding code tokens in prose)|
|Economic / Feasibility Examiner|`04a`, `04b`, `04c`, `02` Table 3.4.1|Mixed Ledger 1/Ledger 2 costs, unreconciled TCO/AAS/contingency numbers, double-counted conversion math, unexplained BCR/NPV discrepancy|
|APA / Editorial Examiner|All references, tables, prose|In-text citations missing from References, unseparated pre-2021 primary claims, APA 7th sorting errors, raw code/file-path leaks or backticked non-code numbers/currency in prose, hanging indents, collapsed title/heading hierarchy or wrong alignment/color/table theme, lost `2.00` spacing, numeric alignment drift, raw LaTeX leaks, missing images, broken Markdown tables/typos/emojis|

## Three-round panel inspection protocol

1. **Round 1 — Macro-Coherence:** Check title, objectives count (`7` Specific Objectives), single-unit vs. illustrative 6-unit cluster boundary, chicken primary baseline vs. `EV09`-gated supplementary quail/duck profiles, and clear `4.5% w/v` Philippine cane vinegar scope.
2. **Round 2 — Deep Line-by-Line Audit:** Inspect every equation, chemical formula, unit, hardware table, cost table, DCF metric, and testing/validation section for dropped Word-to-Markdown expressions (`()`, double-space holes, malformed tabs/typos) and stale draft leftovers.
3. **Round 3 — Cross-Document Reconciliation:** Verify identical headline numbers across `02`/`03`, `04a`, `04b`, `04c`, `04d`, `04e`, and `05c`:
   - Ledger 1 (DualNode v1): Gross `PHP 32,831.75`, Net cash `PHP 30,331.75` (after `PHP 2,500.00` in-kind university glassware), Secured `PHP 32,500.00` (`PHP 25,000.00` base + `PHP 4,500.00` student top-up + `PHP 3,000.00` barangay counterpart), Headroom `PHP 2,168.25`, Contingency `PHP 2,757.43` (`PHP 1,514.93` uncommitted after `PHP 1,242.50` collection/drying kit).
   - Ledger 2 (DualNode v1, 24 batches/yr, 60% VR, 10% SDR): CAPEX `PHP 14,588.00` (`A1 = PHP 12,246.00` + `A2 = PHP 2,342.00`), Annual Economic OPEX `PHP 14,470.67` (Cash MOOE `PHP 11,073.17/yr`), Gross Benefit `PHP 23,526.24`, Net Economic Benefit `PHP 9,055.57`, 5-year Economic NPV `PHP 19,424.19` (Barangay Fiscal Cash NPV `-PHP 56,879.56` at zero cash revenue), IRR `55%` (`54.63%`), Payback `22.2 mo` discounted (`19.3 mo` simple), Switching VR `46.9%` (`48.6%` hardware/probe/kit stack at `1.5 h/batch` solar; Objective-7 Go/No-Go deployment gates `VR >= 54.8%` at `2.5 h/batch` + monsoon dehydrator and `VR >= 58.0%` / `57.95%` exact under full simultaneous stack, `58.19%` with `500 VA` UPS), Switching throughput `15.4 batches/yr`, Operating breakeven `8.8 batches/yr`, Primary BCR (`PV_B / PV_C` at 10%) `1.28` (`1.35` undiscounted gross benefit / 5-yr TCO `PHP 87,361.33`).
   - Byte-identity between `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md`.

## Panel defense readiness rules

- Distinguish **panel-edition executive summary reference lists** (which may inherit broader full-study references) from **strict 1:1 thesis bibliography parity** in Chapters 1-3: flag every missing in-text-to-reference entry as `Major`, and clearly note or reconcile uncited carry-over references so no panelist sees unexplained orphans.
- Separate **authoring/logic contradictions** from **pending empirical or hardware-build deliverables**: when hardware assembly and laboratory/field trials are ongoing and a claim is explicitly bounded as conditional/proposed validation, track the missing trial as a non-blocking build gate rather than failing theoretical alignment.
- Flag raw source-code identifiers (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, `.cpp`/`.py`/`.h`/`.ino`/`.md` paths, HTTP route paths, firmware pin/state macros, and internal gate/QA/swarm IDs) and monospace backticked non-code numbers/currency in thesis, proposal, CBA, or feasibility prose as **Editorial/Register defects**, never requesting more code tokens in stakeholder manuscripts.
- Never silently invent missing lab data, citations, or prices to patch a gap; either verify from primary sources/Crossref/OpenAlex or state the exact assumption/evidence gate transparently.
