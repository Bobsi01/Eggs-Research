# Two-ledger feasibility verification checklist

## Governing ledger decision matrix

|Ledger|Entity and question|Included costs|Key metrics|
|---|---|---|---|
|Ledger 1 (Research)|Research team affordability|Hardware A1, calibration A2, lab/EDTA validation, pot trial, feedstock, contingency|Gross cost, net cash, funding headroom|
|Ledger 2 (Deployed)|Barangay 5-year investment return|Replicable unit CAPEX (A1+A2) and annual OPEX (vinegar, power, maintenance, backend)|Payback, NPV (10%), BCR, IRR, breakeven, switching values|

## Arithmetic verification invariants

- Batch chemistry to economics chain (limiting-reagent basis): compute `n_B0 = m_shell * purity / 100.086`, `n_A0 = c_a_mol_L * V_a_L` (`4.0 L` of `4.5% w/v` vinegar supplies `2.997402 mol` `CH3COOH`, or `1.498701 mol` max Ca = `60.064944 g Ca`), `xi_max = min(n_B0, n_A0 / 2)`, and `Ca_yield_g = xi_actual * 40.078`. Separate shell conversion (`X_B = xi / n_B0`), acid conversion (`X_A = 2 * xi / n_A0`), and limiting-reagent progress (`X_L = xi / xi_max`); note that FF/CBA's `51.06 g Ca` corresponds to `85%` of acid capacity (`~100%` conversion of `134.2 g` shell at `95%` purity = `51.0515 g Ca`), NOT `85%` of `134.2 g` shell (`43.3938 g Ca`). Never double-count acid conversion or bypass the acid limit in excess-shell (`170+ g`) scenarios.
- Annual displaced value: `annual_batches * Ca_yield_g * comparator_price_per_g_Ca` (verify commercial comparator product name, active calcium percentage, package price, and date).
- Five-year DCF at discount rate `r = 0.10` (governing DualNode v1 deployed `CAPEX = A1 + A2 = PHP 14,588.00`):
  - `PV_benefits = sum_{t=1..5} B_t / (1 + r)^t`
  - `PV_costs = CAPEX + sum_{t=1..5} C_t / (1 + r)^t`
  - `Economic NPV = PV_benefits - PV_costs` (keep separate from **Barangay Fiscal Cash NPV**, which values zero direct cash revenue against `CAPEX + sum PV(Cash MOOE)`)
  - `BCR = PV_benefits / PV_costs`
  - `IRR`: discount rate `r*` solving `NPV(r*) = 0`
  - `Simple_Payback_months = 12 * CAPEX / annual_net_benefit`; compute `Discounted_Payback_months` separately from cumulative discounted net cash flows (`PV_t` at `r = 0.10`) crossing `CAPEX` (never apply the simple formula to report discounted payback).
- Switching values: compute exact minimum comparator valuation fraction and minimum batches/year where `NPV = 0`, plus operating breakeven batches/year where annual gross benefit equals annual operating cost.

## Multi-species (quail and duck) feasibility stress checks

- Ledger 1 impact check: adding quail and duck validation requires specifying whether extra validation batches, triplicate EDTA titrations, or ion/salinity assays stay within the existing secured funding envelope (`PHP 32,500.00` DualNode v1 secured funding) or require scope/budget revision.
- Throughput capacity check: if duck eggshells extend cycle time significantly beyond 24-29 hours, verify maximum feasible batches/year per unit and whether electricity/maintenance OPEX changes.
- Feedstock cleanliness check: if duck shells come from salted-egg (*itlog na maalat*) or balut processors, account for water/energy/labor pretreatment cost or exclude contaminated streams cleanly in Market and Operational Feasibility.
- Cross-document parity check: confirm identical headline figures across `04a_Cost-Benefit_Analysis.md`, `04b_FF_Panel_Edition.md`, `04c_MF_Panel_Edition.md`, `04d_OF_Panel_Edition.md`, `05a_Literature_Studies.md` Section 9, and `02_Chapter_1-3_Final.md`.
