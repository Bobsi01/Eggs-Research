---
name: feasibility-and-cba-modeling
description: "Audits and models EggsFert Two-Ledger financial feasibility, CBA (NPV, IRR, BCR, payback, switching values), and market, operational, and technical feasibility impacts."
---
# Feasibility and CBA modeling

Read [AGENTS.md](../../../AGENTS.md), [research-integrity](../../rules/research-integrity.md), and [two_ledger_checklist.md](references/two_ledger_checklist.md) when reviewing or updating `04a_Cost-Benefit_Analysis.md` or `04b`-`04e` feasibility studies. Financial Feasibility (`04b_FF_Panel_Edition.md`) governs conflicting manuscript ledger/cost totals, while any mismatch against actual `Eggs - IoT` hardware BOM must be flagged for explicit budget and hardware reconciliation rather than silently overwritten.

1. Enforce strict Two-Ledger separation: keep **Ledger 1 (Research Phase)** (prototype build, calibration, laboratory titration/validation, pot trial, feedstock, contingency against secured funding) completely separate from **Ledger 2 (Deployed Unit)** (replicable unit CAPEX, annual OPEX, displaced commercial fertilizer value, 5-year DCF appraisal at `10%` discount rate).
2. Recompute every derived financial and physical figure independently from primary inputs (do not copy stale summary numbers): batch shell charge, vinegar volume, stoichiometric/conversion calcium yield, ready-to-use spray volume, cost per gram soluble Ca, variable/fixed OPEX, annual net benefit, payback period, NPV, BCR, IRR, operating breakeven batches/year, and failure switching values.
3. Evaluate feedstock-extension impacts explicitly when modeling quail or duck eggshell support:
   - Financial: shell-collection/pretreatment consumables (washing, boiling, membrane/wax handling), potential cycle-time change (electricity and annual throughput capacity), yield variance per batch, and additional validation/assay costs in Ledger 1 (extra EDTA titrations or salinity assays).
   - Market: Philippine local supply availability and waste-stream concentration (chicken vs. duck balut/salted-egg vs. quail food-service streams), plus contamination exclusions.
   - Operational: extra operator time for pretreatment/sorting, odor/foaming/crushing load differences, and species-profile selection ergonomics on the On-Device HMI.
   - Technical: load-cell capacity headroom, thicker duck-shell crushing torque and diffusion time, quail-shell crushing fines and sediment-filter clogging, and uncalibrated kinetic/interlock bounds.
4. Keep single-unit deployment distinct from illustrative scale-up scenarios (such as the 6-unit shared-backend cluster) and keep excluded economic sensitivity cases (such as concentrated acid) clearly labeled as non-adopted.
5. Maintain stakeholder/business prose and clean numeric/visual formatting: express monitoring-only operational limits and system gates in plain workflow language (no raw env vars like `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, firmware filenames, API routes, or internal `.md` filenames in narrative text — cite companion studies by formal title), never wrap peso amounts, percentages, or gram yields in backticks (`` `...` ``), keep Page-1 Executive Summaries concise rather than multi-page audit walls, and preserve each study's template when exporting or syncing to Docs (`04a` `16 pt` centered `#073763` title with plain unshaded tables; `04b`-`04e` `21 pt` centered `#073763` title, `13.5 pt` italic `#073763` subtitle, `12.5 pt` `#000000` headings, left-aligned `#000000` body, `#12324F` tables with `END`-aligned numeric columns, and shaded callout boxes).
6. Record every changed assumption in a revision changelog citing the governing source, and flag any unverified commercial comparator price or labor rate before finalizing.

Sources: [two_ledger_checklist.md](references/two_ledger_checklist.md), EggsFert Two-Ledger CBA and FF/MF/OF/TF panel methodology.
