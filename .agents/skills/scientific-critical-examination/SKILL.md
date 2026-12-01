---
name: scientific-critical-examination
description: "Critically evaluates EggsFert scientific claims, stoichiometry, dissolution kinetics, uncertainty budgets, and multi-species avian eggshell feasibility (chicken, quail, duck)."
---
# Scientific critical examination

Read [AGENTS.md](../../../AGENTS.md), [research-integrity](../../rules/research-integrity.md), and [adjudication_rubric.md](references/adjudication_rubric.md) when evaluating or updating scientific claims. This skill produces adversarial reviews, independent calculations, and bounded claim adjudications; do not claim empirical proof from prose or equations alone.

1. Classify every claim into its evidence tier before evaluating it: conditional mathematical derivation, literature analog, synthetic replay, bench sensor characterization, laboratory EDTA titration, or replicated agronomic trial.
2. Recompute quantitative claims independently using explicit constants, molar-mass conventions, and units. Separate shell conversion, acid conversion, limiting-reagent bounds, and isolated-salt yield; never conflate w/v, w/w, raw-shell, ash/oxide, and elemental mass bases.
3. Audit physical and chemical models for domain validity: check monotonicity, boundary limits, dimensional consistency, evaporation/volatilization confounders, carrier-gas moisture loss, dissolved inorganic carbon retention, and load-cell mechanical capacity (`5 kg` nominal limit).
4. Evaluate multi-species avian eggshell extensions (chicken *Gallus gallus domesticus*, quail *Coturnix japonica*, duck *Anas platyrhynchos* / *Cairina moschata*) against species-specific confounders: shell thickness and pore geometry, cuticle/wax permeability, membrane mass fraction, non-carbonate minerals (`MgCO3`, `Ca3(PO4)2`), pigment chemistry (protoporphyrin IX vs. biliverdin; do not assert iron chelation without evidence), and salted/preserved-egg `NaCl` or `NaOH` contamination gates.
5. Check uncertainty and statistical claims against metrology standards: inspect covariance assumptions, correlation across rolling/median windows, held-out versus development split, sample-size power claims, and per-batch bounds versus population MAPE (`10%` MAPE does not guarantee every batch lies within a `15%` dilution margin).
6. Output a Claim-vs-Verification adjudication table separating `Verified` (conditional relation holds mathematically), `Bounded` (valid only under stated assumptions/gates), and `Fixed` or `Withdrawn` (unsupported physical, safety, or calibration claim replaced with an explicit requirement). Keep code/env identifiers strictly inside internal engineering tables; write any `Bounded` or `Fixed` statement destined for thesis chapters, proposals, CBA, or feasibility manuscripts in plain academic prose.

Sources: [adjudication_rubric.md](references/adjudication_rubric.md), [K-Dense-AI scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (`scientific-critical-thinking`, `peer-review`), [ISO/IEC 17025](https://www.iso.org/standard/66912.html).
