# Blind College Thesis Panel Re-Evaluation Report (Round 2)

**Project:** Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement  
**Date:** 2026-11-28  
**Methodology:** Seven fresh, cold-start blind thesis-panel judges (`judge-ch13`, `judge-ff`, `judge-mf`, `judge-of`, `judge-tf`, `judge-lit`, and `judge-cba`) independently evaluated the remediated manuscripts at college BSCS/CSE thesis-defense standards (written manuscript rigor, system/artifact alignment against actual workspace firmware/server code, economic/domain arithmetic, external citation/DOI/Crossref verification, and oral defense readiness). Judges were prohibited from reading prior audit logs (`09_Panel_QA_Audit_Summary.md`, `10_Swarm_Panel_Findings_and_Resolutions_Report.md`, or prior board history).  
**Scope & Read-Only Integrity:** Strictly read-only audit across the seven manuscripts listed below. Zero files were modified in `Eggs-Research`, `Eggs - Server`, `Eggs - IoT`, or Google Docs during this Round 2 evaluation.

---

## 1. Master Blind Re-Evaluation Scorecard (Round 1 vs. Round 2)

*(Rubric criteria across 5 academic thesis dimensions scored on a 1–4 scale; findings grouped by `Blocker / Major / Minor`.)*

| Paper | File | Blind Judge | Round 1 Score / PH Grade / Verdict (B/M/m) | Round 2 Criteria Scores | Round 2 Score / PH Grade / Verdict | Round 2 Counts (B/M/m) |
|---|---|---|---|---|---|---|
| Chapters 1-3 | [02_Chapter_1-3_Final.md](02_Chapter_1-3_Final.md) (`1,261` L) | `judge-ch13` | `55.0%` / `2.50` / Pass with Major Revisions (`1/6/3`) | `3 / 3 / 2 / 3 / 3` | **`68.75%` (`2.75/4.00`) / PH `2.25` / Pass with Major Revisions** | `2 / 5 / 4` |
| Financial Feasibility | [04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md) (`341` L) | `judge-ff` | `55.00%` / `2.75` / Pass with Major Revisions (`2/4/3`) | `3.0 / 3.0 / 3.0 / 3.5 / 2.5` | **`75.63%` (`3.03/4.00`) / PH `1.75` / Pass with Minor Revisions** | `0 / 5 / 4` |
| Market Feasibility | [04c_MF_Panel_Edition.md](04c_MF_Panel_Edition.md) (`243` L) | `judge-mf` | `50.0%` / `2.50` / Pass with Major Revisions (`5/5/2`) | `3 / 3 / 2 / 4 / 2` | **`70.00%` (`2.80/4.00`) / PH `2.00` / Pass with Major Revisions** | `0 / 6 / 4` |
| Operational Feasibility | [04d_OF_Panel_Edition.md](04d_OF_Panel_Edition.md) (`200` L) | `judge-of` | `55.0%` / `2.50` / Pass with Major Revisions (`3/5/1`) | `3 / 3 / 2 / 3 / 3` | **`68.75%` (`2.75/4.00`) / PH `2.00` / Pass with Major Revisions** | `0 / 6 / 6` |
| Technical Feasibility | [04e_TF_Panel_Edition.md](04e_TF_Panel_Edition.md) (`274` L) | `judge-tf` | `55.0%` / `2.75` / Pass with Major Revisions (`4/4/2`) | `3.00 / 3.25 / 2.75 / 3.50 / 3.00` | **`77.19%` / PH `2.00` / Pass with Major Revisions** | `0 / 5 / 3` |
| Literature Studies | [05a_Literature_Studies.md](05a_Literature_Studies.md) (`216` L) | `judge-lit` | `41.25%` / `5.00` / Fail (`3/3/1`) | `3 / 2 / 2 / 3 / 2` | **`60.0%` (`2.40/4.00`) / PH `2.50` / Pass with Major Revisions** | `1 / 7 / 4` |
| Cost-Benefit Analysis | [04a_Cost-Benefit_Analysis.md](04a_Cost-Benefit_Analysis.md) (`504` L) | `judge-cba` | `60.0%` / `2.25` / Pass with Major Revisions (`2/3/1`) | `3 / 3 / 3 / 4 / 3` | **`80.00%` (`3.20/4.00`) / PH `1.75` / Pass with Minor Revisions** | `0 / 4 / 2` |

*Note on `04b_FF_Panel_Edition.md`: Although `judge-ff` graded the manuscript at `Pass with Minor Revisions` (`75.63%`, PH `1.75`), it flagged 5 Major pre-binding checklist items alongside DualNode cap tension.*

---

## 2. Systemic Cross-Paper Blind Discoveries

Fresh inspection against the live codebase, Philippine local-government finance rules, and academic databases surfaced structural issues that were not closed in Round 1:

1. **Silent Data-Loss Loop & Firmware Monitoring Ceilings (`judge-ch13`, `judge-tf`, `judge-lit`, `judge-of`):**
   - `iot_algorithm.py` (`/api/v1/iot/algorithm/replay`) is stateless and writes zero rows to PostgreSQL (`"no durable ingestion acknowledgement"`), while `/telemetry` returns `HTTP 409`. Yet `CloudSync.cpp` duplicates single records (`shell_mass_g: 170.0`, `config: null`) and treats `HTTP 200` as `MSG_LOG_ACK` (`accepted=1`), deleting or compacting `SdBatchLogger` records that were never persisted.
   - `EggsFertAlgorithm.h:15` hardcodes `MaxSamples = 500`, triggering `Status::Capacity` (`HOLD_REVIEW`) in `16 min 40 s` at `2 s` cadence (or `8.33 h` at `60 s`). Furthermore, `SdBatchLogger` (`50U` RAM ring at `2 s`) overflows in `100 s` during network outages (`02:128` claim `"not a limitation"` is falsified), and `BlinkAlgorithmAdapter::configure()` is unwired on `Node 1` / `Blink.ino`.
   - Safety & timing mismatches: `T >= 45 C` thermal cut-off is unimplemented (`EggsFertReplay.h:244` accepts `-50..150 C`); `NODE1_ESTOP_HARDWARE_INSTALLED = 0`; peristaltic pump delivery of `4.0 L` at `19–100 mL/min` takes `40–210 min` vs `MaxAcidPumpContinuousUs = 15 s`; SingleNode `GPIO 18` and `GPIO 38` still collide with touch pins without physical trace cuts.
2. **Literature Integrity & Electrical Anchor Flaws (`judge-lit`, `judge-ch13`):**
   - `Al-Fulaiti et al. (2024)` (`05a:40, 164`) paraphrases `Janratchakool et al. (2024)` (`05a:40, 188`) sentence-by-sentence (retaining inline `[20]` and misspelling RMUTT as `"Than Aburi"`), inflating independent precedents, and appears in *IJETT* (SSRG).
   - `Prokudina & Gabisov (2024)` (`Universal Wiser Publisher`, non-DOAJ) is the sole anchor for `Ea = 42 kJ/mol` despite testing non-acetic acids; `Elkomy et al. (2026)` actually reported MongoDB `2.5x` faster ingestion and `35%` disk savings; `Burman et al. (2024)` covers memory-less neural spike detection rather than a buffered 5-point median vibration filter.
   - `05a:52` feeds `5.0 V` into an `ADS1115` on `3.3 V` I2C (violating `VDD + 0.3 V = 3.6 V` max and clipping `+/- 4.096 V` FSR) and mixes pre-gain and post-divider LSB math. Multiple Crossref print-year mismatches (`Liu & McAuley` 2025 vs 2024, `Hsieh` 2026, `González-Herbón` 2025) and missing `EPA 215.2` / `Wilson (2023)` page fixes remain.
3. **Budget Cap, Public-Finance Law, and Spreadsheet Bugs (`judge-cba`, `judge-ff`, `judge-mf`, `judge-of`):**
   - DualNode `+PHP 2,000–3,500` exceeds Ledger 1's remaining `PHP 2,992.50` / `PHP 1,858.50` buffer ceiling, and `A5` omits Objective 5's `n = 5` manual batches (`PHP 651.03` vinegar + 15 titrations) and whole 19 L carboy purchasing (`8 = PHP 4,947.84`).
   - `04a:324` (`6-Unit Cluster Total PV` Year 5) mistakenly prints the cumulative total `260,786.09` instead of Year 5 PV `54,906.13` (and prints phantom `260,786.13` vs exact `260,786.09`), echoed in `04b:269`.
   - `04c` mixes `30 April 2024` national PSGC counts (`42,004` / `1,710`) with post-August 31, 2024 plebiscite `193` Caloocan barangays (`RA 11993`), divides 5-year TCO by 1-year `20%` Development Fund while `82.5%` is DF-ineligible OPEX under `DBM-DOF-DILG JMC 1 s. 2020`, and advertises `Automated? = Yes` despite `ACTUATION = 0` and the `pH 5.51` vs `5.80` lock.
   - `04d` allocates `PHP 1,500/yr` consumables that cannot cover `12–18 mo` `PHP 1,681` pH probe replacements plus HDPE bottles, spares, and AVR; omits a chlorine-gas (`Cl2`) warning on `NaOCl` bleach + vinegar; lacks a manual bypass ball valve around the de-energized 12 V NC solenoid; and misstates Android `targetSdk` (API 33+) vs `minSdk` (API 24+).

---

## 3. Detailed Blind Panel Evaluations by Paper

### A. Chapters 1-3: [02_Chapter_1-3_Final.md](02_Chapter_1-3_Final.md) (`judge-ch13`)

- **Verdict:** **Pass with Major Revisions** | **Score:** `2.75 / 4.00 (68.75%)` | **PH Grade:** `2.25` (Satisfactory / Conditional) | **Breakdown:** `3 / 3 / 2 / 3 / 3` | **Findings:** `2 Blocker, 5 Major, 4 Minor`
- **Executive Impression:** Strong stoichiometric derivation (`Eqs. 1a–8`), transparent pre-commissioning stance, and solid ethical/statistical design (`n = 30` Bland-Altman, 50-pot RCBD), but compromised by two Blockers where manuscript durability/monitoring claims contradict the firmware and FastAPI codebase.
- **Verified Strengths:**
  - Exact stoichiometry (`1.27380 mol`, `17.66%` excess acid, `51.0515 g Ca`, `pH 5.509`) and Bland-Altman error bounds (`SE = 0.316 s_d`, `+/- 0.65 s_d` at `n = 30`) (`02:399-447, 514`).
  - Candid pre-commissioning disclosures (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, `mqtt: "not_integrated"`, `push: "simulation_only"`, Patton-Reeder `CAS 3737-95-9`, `EV09`) (`02:23, 99, 116, 445, 537, 1047`).
  - Accurate pinout-conflict documentation (`esp32_8048s050_pins.h:68-90` vs `Node1Pins`/`Node2Pins`/`EggsFertIpc.h` `460,800 bps` `0xAA 0x55`) (`02:92-93, 362, 907`).
  - Objective 7 50-pot RCBD + CC BY 4.0 Zenodo plan (`02:80, 520-532`), RA 10173 (`BRG-G01..BRG-G50`), biosafety, and dosing-card equity (`02:107, 534-537`).
- **Ranked Remaining Objections:**
  - **[Blocker 1] Stateless Replay Misrepresented as Durable Persistence & Silent Data Loss (`02:449, 666, 921` vs `L787`):** `/api/v1/iot/algorithm/replay` (`iot_algorithm.py:1, 294, 317-364`) writes zero PostgreSQL rows, `/telemetry` returns `HTTP 409` (`devices.py:173-174`), yet `CloudSync.cpp:141-195` duplicates single records (`shell_mass_g: 170.0`, `config: null`) and treats `HTTP 200` as `MSG_LOG_ACK`, deleting/compacting `SdBatchLogger` records never stored in DB.
  - **[Blocker 2] `MaxSamples = 500` & `100 s` RAM Buffer Break 24–29 h Batches (`02:68, 99, 128, 368, 761`):** `EggsFertAlgorithm.h:15` (`MaxSamples = 500` in `EggsFertReplay.h:73, 153`) trips `Status::Capacity` (`HOLD_REVIEW`) in `16 min 40 s` at `2 s` cadence (`8.33 h` at `60 s`); `SdBatchLogger` (`50U` at `2 s` in `SdBatchLogger.h:14`, `ControlTasks.cpp:25`) holds `100 s`, falsifying `02:128` (`"not a limitation"`).
  - **[Major 3] Missing Thermal Gate & Node 1 Safety Gaps (`02:429, 745, 759, 932`):** `T >= 45 C` interlock is absent in code (`EggsFertReplay.h:244` accepts `-50..150 C`); `Node 1` never calls `configure()` and sets `NODE1_ESTOP_HARDWARE_INSTALLED = 0` (`ControlTasks.h:15`).
  - **[Major 4] Pump Watchdog Conflict & Crusher Dead Code (`02:841`):** `19–100 mL/min` needs `40–210 min` for `4.0 L`, conflicting with `MaxAcidPumpContinuousUs = 15 s` (`ControlTasks.cpp:23, 338-344`; `Blink.ino:57, 308`); `ControlTasks.cpp:272-275` toggles `RelayCrusher` with `PwmCrusher = 0%`.
  - **[Major 5] Unresolved `pH 5.51` vs `pH >= 5.80` Equilibrium Trap (`02:445, 835, 931`; `BlinkAlgorithmAdapter.h:190`):** Lacks exact pre-trial `EV04`/`EV07` shell-mass decision rule.
  - **[Major 6] Diagrams Contradict Code (`02:766-797`):** Fig 3.3.5 (`02:797`) puts `+ SD Buffer` on `Node 2` instead of `Node 1` (`node1_pins.h:26-30`); Fig 3.3.4 (`02:766-789`) omits `(planned)` on `USERS->BATCHES` / `BATCHES->NOTIFICATIONS` and omits `NOTIFICATION_RECIPIENTS` (`models.py:239-316`).
  - **[Major 7] Missing & Corrupted References (`02:20, 350, 514, 516, 1217`):** Missing `EPA 215.2`, pyrolysis `De Lannoye`, and arXiv `Randahl` from References; `Wilson (2023)` ELISA paper lists wrong volume/pages (`15(18), 1125-1136` should be `15(21), 1277-1286`) for EDTA precision.
  - **[Minor 8–11]:** Sept 15, 2026 `"scheduled"` vs Nov 2026 date & verbal vs written endorsement wording (`02:476-486, 504`); `PHP 16,917.00` subtotal opacity (`02:865`, rows sum `11,628–19,651`) + DualNode `+PHP 2,000–3,500` vs `PHP 1,858.50` headroom + `pH >= 5.51 equilibrium` wording (`02:835`); Crossref print-year mismatches (`Hsieh` 2026 at `L1111`, `González-Herbón` 2025 at `L1105`, `Liu & McAuley` 2025 at `L1139`) & non-alphabetical `RA 9003` vs `RA 10173` (`L1238-1240`); `postgres` vs `eggsfert` DB role (`02:1024`), internal filenames in prose, `"profound readings"` filler (`L141`), overbroad `L146` journal claim, Fig 3.3.2 Mermaid placeholder, and 46 CRLF / 1,215 LF mixed line endings (`L824-869`).
- **Independent Checks Performed:** Hash check (`02_Chapter_1-3_Final.md` byte-identical to `03_REVISED_TEMPLATE.md`, `SHA-256: 223a5e06eefe8c314ef9f52adda98ae38fec2d4a50d1596b0adc948ff615e5f6`), cross-read firmware/backend (`EggsFertAlgorithm.h`, `EggsFertReplay.h`, `CloudSync.cpp`, `ControlTasks.cpp`, `ControlTasks.h`, `SdBatchLogger.h`, `BlinkAlgorithmAdapter.h`, `Blink.ino`, `iot_algorithm.py`, `devices.py`, `models.py`), stoichiometric recalculation, and Crossref bibliographic lookup.
- **Top 5 Oral Defense Questions:**
  1. Why does the manuscript claim durable batch cloud synchronization when `/api/v1/iot/algorithm/replay` writes zero PostgreSQL rows and `CloudSync.cpp` ACKs HTTP 200 to delete SD records?
  2. How can a 24–29 h batch run finish when `MaxSamples = 500` hits `HOLD_REVIEW` in `16 min 40 s` (at `2 s`) and `SdBatchLogger` (`50U`) overflows in `100 s`?
  3. Under stoichiometric equilibrium `pH 5.509` and missing `T >= 45 C` gating in `EggsFertReplay.h`, why does the termination rule require `pH >= 5.80`?
  4. How does a `19–100 mL/min` pump dispense `4.0 L` (`40–210 min`) under a `15 s` continuous-pump watchdog (`MaxAcidPumpContinuousUs`), and how does DualNode fit the budget cap?
  5. What is your `< 5.6 g` evaporation-correction error budget under ambient drift, and why did you cite `Wilson (2023)` (an ELISA paper with wrong pages) for EDTA titration precision?

---

### B. Financial Feasibility: [04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md) (`judge-ff`)

- **Verdict:** **Pass with Minor Revisions** (with 5 Major pre-binding checklist items) | **Score:** `3.03 / 4.00 (75.63%)` | **PH Grade:** `1.75` (Very Good) | **Breakdown:** `3.0 / 3.0 / 3.0 / 3.5 / 2.5` | **Findings:** `0 Blocker, 5 Major, 4 Minor`
- **Executive Impression:** Disciplined Two-Ledger accounting, candid counterfactual comparisons (`Ca(NO3)2` and DIY), and stress-tested DCF sensitivity (`58.0%` worst-case IRR), weakened primarily by DualNode budget overruns, un-itemized `A1–A4` subtotals, missing in-text Year 0–5 cash-flow tables, and unnumbered tables.
- **Verified Strengths:**
  - Clean Two-Ledger separation (`CAPEX` vs experimental validation `A5`) and vertical summation (`04b:9-13, 45-62`).
  - Honest withdrawal of invalid `32.0-mo` labor payback (`-PHP 3,331.33/yr` net deficit when valued at minimum wage, `04b:237`).
  - Counterfactual candor (`Ca(NO3)2` `-44.3k to -52.2k`, DIY `-17.5k to -43.2k`) and worst-case stress (`24,911.65`, `IRR 58.0%`) (`04b:218-251`).
  - `20/20` APA reference parity and explicit non-claims on tipping fee (`PHP 1.29/yr`) and cloud costs (`PHP 2,964.48/yr`).
- **Ranked Remaining Objections:**
  - **[Major 1] DualNode Buffer Breach & Incomplete `A5` Experimental Carboy/Batch Costing (`04b:49, 53, 84-85` vs `02:92-93, 1047`):** DualNode `+PHP 3,500` exceeds Ledger 1's `PHP 2,992.50` combined contingency buffer by `PHP 507.50`; `A5` omits Objective 5's `n = 5` manual batches (`PHP 651.03` vinegar + 15 titrations) and discrete whole-carboy buying (`8 x 19 L = PHP 4,947.84`, `+PHP 390.84`).
  - **[Major 2] Un-Itemized `A1–A4` (`PHP 9,746`–`2,470`) & Circular Cloud/Consumables Accounting (`04b:49-52, 137-141`):** Relies on circular `"Included in A1"` attribution in `02:830-866` without itemized sub-BOMs.
  - **[Major 3] Missing Year 0–5 DCF Cash-Flow Schedule in `04b` & Cross-Document Table Bug:** Readers must verify `58.0%`–`157.8%` IRR off-sheet; cross-check revealed `04a:324` Year-5 cluster PV bug (`260,786.09`, echoed at `04b:269`).
  - **[Major 4] Omitted Barangay Cash-Outflow Schedule (`04a:263`):** `PHP 51,814.65` cumulative 5-year barangay fiscal cash outflow is omitted in `04b`'s affordability narrative alongside shadow-value disclaimers.
  - **[Major 5] Zero Numbered Table Captions & Broken Cross-References:** All 13 tables in `04b` lack APA numbered captions; `02:857, 865, 869` reference a non-existent `"Table 2.7"`.
  - **[Minor 1–4]:** Rounding discrepancies (`PHP 5.55` vs `5.54` [`283.0977/51.0552 = 5.5449`], `35.39` vs `35.38`, `260,786.13` vs `260,786.09`, optimistic `156,981.95` vs `156,981.93` [exact `156,981.92`], `64.40/386.40` vs `64.42/386.50` at `04b:23, 114, 130-131, 152, 171-175, 269, 288`); unstated real-peso / `PHP 0` salvage conventions (`04b:160-189`); 6-unit cluster duplicates `A2` (`PHP 14,052`) and ignores `288,000 L/yr` demand absorption (`04b:259-271`); APA 7th formatting errors (`Prokudina & Gabisov` ampersand at `L98`, unalphabetized citation at `L106`, unexpanded group authors at `L22, 122, 288`, missing pages in `Memar & Manteghian` at `L309`, figure captions below vs above at `L79, 154, 197, 280`).
- **Independent Checks Performed:** Full arithmetic re-verification of Two-Ledger sums, unit `PHP/g Ca`, discrete carboy multiples, DCF/NPV/IRR sensitivity rows, and cross-document checks against `02` and `04a`.
- **Top 5 Oral Defense Questions:**
  1. Given DualNode hardware (`+PHP 3,500`) exceeds Ledger 1's `PHP 2,992.50` buffer and `A5` omits Objective 5 manual batches, is your CAPEX cap still valid?
  2. How do you defend NutriHydro base-case substitution savings when Barangay MOOE experiences a `PHP 51,814.65` net 5-year cash outflow?
  3. Break down `A1` (`PHP 9,746`) and justify excluding `PHP 247.04/mo` cloud hosting from routine operating expenses.
  4. If both the controller board (`PHP 2,500`) and external AAS tests (`PHP 1,950`) trigger together (`> PHP 2,992.50` buffer), what gets cut?
  5. What happens financially if Objective 7 fails the `60%` fertilizer-value recovery threshold, and could Barangay 173 absorb `288,000 L/yr` from a 6-unit cluster?

---

### C. Market Feasibility: [04c_MF_Panel_Edition.md](04c_MF_Panel_Edition.md) (`judge-mf`)

- **Verdict:** **Pass with Major Revisions** | **Score:** `2.80 / 4.00 (70.00%)` | **PH Grade:** `2.00` (Satisfactory) | **Breakdown:** `3 / 3 / 2 / 4 / 2` | **Findings:** `0 Blocker, 6 Major, 4 Minor`
- **Executive Impression:** Notably strong regulatory and market realism (`PD 1144`, `US NOSB 2019`, `0.177%` diversion candor, zero unverified buyer inflation), held back by Philippine public-finance errors, an anachronistic PSGC blend, raw-BOM institutional pricing confusion, and APA formatting flaws.
- **Verified Strengths:**
  - Unvarnished niche & `Ca(NO3)2` counterfactual framing (`04c:15, 18, 107-119`) and candid `0.177% < 0.2%` (`3.22 kg/yr`) municipal diversion scope (`04c:27, 51, 96, 166`).
  - Accurate `PD 1144 s. 9` and `US NOSB 2019` synthetic-acetic prohibition limits (`04c:19, 31, 131-139`).
  - Honest DILG NCR endorsement status matching `02:484`, dosing-card equity (`04c:16, 28, 34, 59, 154-158`), and `33/33` reference/text parity (`04c:46-47, 59-70, 171-243`).
- **Ranked Remaining Objections:**
  - **[Major 1] PSGC Date Anachronism (`04c:63-68, 70, 233`):** Mixes `30 April 2024` national counts (`42,004` barangays / `1,710` cities-municipalities) with post-August 31, 2024 `RA 11993` plebiscite `193` Caloocan barangays.
  - **[Major 2] Public-Finance & MOOE Confusions (`04c:17, 29, 74-82, 165`):** Divides 5-year TCO by 1-year `20%` Development Fund while `82.5%` of TCO is DF-ineligible OPEX under `DBM-DOF-DILG JMC 1 s. 2020`, inflates cash MOOE by `43.2%` (`PHP 11,258.82` including `3,397.50` imputed labor vs `7,861.33` cash), and omits pilot Barangay 173's actual IRA/NTA budget.
  - **[Major 3] Raw BOM Presented as Turnkey Institutional Price (`04c:61-68, 74, 84`):** Treats `PHP 12,088` parts BOM as a PhilGEPS institutional purchase price without enclosure/fabrication/warranty/VAT/margin or the `+PHP 2,000–3,500` DualNode delta.
  - **[Major 4] Misleading `Automated? = Yes` Marketing Claim (`04c:109, 150-159`):** Table 5.1 (`L109`) marks `Automated? = Yes` despite `ACTUATION = 0` and the unresolved `pH 5.51` vs `5.80` `HOLD_REVIEW` deadlock.
  - **[Major 5] Arbitrary `3%/15%/30%` SOM & Unbounded `PD 1144` Costs (`04c:65-68, 135-138`):** Lacks North vs South Caloocan open-garden screening and omits FPA institutional registration cost/timeline modeling.
  - **[Major 6] APA 7th Reference & Citation Errors (`04c:16-19, 44, 96-97, 147, 177, 179, 217-235`):** 9 illegal `[Acronym]` brackets inside group-author entries (`L219-235`), unexpanded first-use acronyms, `Avinews (2026)` homepage link (`L177`), missing direct document URLs, shortened `PNS/BAFS 183:2023` title (`L219`), and missing `WWF-Philippines (2026)` entry (`L147`).
  - **[Minor 1–4]:** Raw `.md` filenames in prose; zero visual charts/diagrams; vinegar cash `PHP 3,124.80` vs unrounded `3,124.95` and `5 x 19 L = 95 L` vs `~96 L/yr` (`L82, 156`); wrong `02` Section `3.6` vs `1.4.1`/`3.4.2` citation, unpriced UPS `~PHP 2,000–3,500`, and `Alqalam` casing (`L154, 157, 197`).
- **Independent Checks Performed:** Audited TAM/SAM/SOM arithmetic (`33/33` reference parity), Barangay 173 / PSGC `RA 11993` timeline verification, `DBM-DOF-DILG JMC 1 s. 2020` eligibility rules, and cross-checks against `02` and `04b`.
- **Top 5 Oral Defense Questions:**
  1. Under `DBM-DOF-DILG JMC 1 s. 2020`, how can Barangay 173 legally charge recurring vinegar/labor OPEX to the `20%` Development Fund, and what share of Barangay 173's actual MOOE does `PHP 7,861.33/yr` represent?
  2. If your Section 3.2 survey found zero NutriHydro buyers, why shouldn't barangay gardens simply buy agricultural `Ca(NO3)2` or steep manual WCA buckets?
  3. What is the realistic turnkey PhilGEPS procurement price once enclosure, assembly, warranty, DualNode, and contractor taxes are added to `PHP 12,088`?
  4. How are FPA `PD 1144` registration fees and analytical testing costs amortized across only `6–58` SOM units?
  5. Why does Table 5.1 market `Automated? = Yes` when physical actuation is disabled (`0`) and stoichiometric equilibrium (`pH 5.51`) locks batches at `HOLD_REVIEW`?

---

### D. Operational Feasibility: [04d_OF_Panel_Edition.md](04d_OF_Panel_Edition.md) (`judge-of`)

- **Verdict:** **Pass with Major Revisions** | **Score:** `2.75 / 4.00 (68.75%)` | **PH Grade:** `2.00` (Satisfactory) | **Breakdown:** `3 / 3 / 2 / 3 / 3` | **Findings:** `0 Blocker, 6 Major, 6 Minor`
- **Executive Impression:** Honest SOP structure separating municipal lab (`NaOH`) from barangay operation (`dosing-card`), realistic probe lifetime bounds, and truthful interview-guide scoping (`06`), but vulnerable on unfunded consumables, chemical/mechanical safety gaps (chlorine gas risk, missing manual bypass valve, unsafe soft-GPIO LOTO), and unrealistic operator time/drying claims.
- **Verified Strengths:**
  - Transparent fail-closed actuation and `pH 5.51 vs 5.80` lock disclosure (`04d:17, 72, 126, 151`).
  - Honest documentation of `06` interview guide status and `RA 10068` non-certification (`04d:136-138, 152`).
  - Clean lab-vs-barangay `NaOH` boundary and `min(150 batches, 12–18 mo)` probe cap (`04d:48, 93-94, 128`).
  - Dual-channel printed bottle-label equity (`04d:18, 35, 46, 75, 130`) and `20/20` 1:1 APA reference parity (`04d:156-200`).
- **Ranked Remaining Objections:**
  - **[Major 1] Unfunded MOOE Consumables & Replacement Hardware (`04d:57, 75, 94-100, 138, 152`):** `PHP 1,500/yr` consumables cannot cover `12–18 mo` `PHP 1,681` probe swaps (`+852 to +1,412/yr` deficit), `96 x 1 L` HDPE bottles, mechanical spares, annual SD cards, and a `500 VA` AVR.
  - **[Major 2] Chemical Safety & Sanitization Contradictions (`04d:68, 123, 128` vs `02:537`):** Lacks an explicit toxic chlorine-gas (`Cl2`) warning against mixing `NaOCl` bleach with `CH3COOH` vinegar; diluted sanitization protocol conflicts with `02:537` (`"boiling-water"`); omits splash goggles and eggshell dust-mask PPE.
  - **[Major 3] Missing Manual Solenoid Bypass, Agitation Inconsistency & Unsafe LOTO (`04d:16-17, 34, 69, 71, 73, 82, 127`):** No manual bypass ball valve is specified past the de-energized 12 V NC solenoid under `ACTUATION = 0`; manual agitation conflicts with the `1,000 rpm` / `1.0 h` / `moving` rule; relies on soft-GPIO `EstopInput` instead of physical mains LOTO before clearing a jammed `8 kg-cm` crusher.
  - **[Major 4] Connectivity, SD Buffer, Brownout & Missing RTC Overstated (`04d:57-58, 99, 124, 149`):** Declaring connectivity `"Not a Constraint"` ignores that `SdBatchLogger` (`50` slots @ `2 s`) holds only `100 s`, an AVR does not ride through brownouts, and missing a hardware RTC risks `BOOT_SAFE -> FAULT_LATCHED` (`bad clock`).
  - **[Major 5] `pH 5.51 vs 5.80` Lock Risk Underrated (`04d:17, 72, 114, 126, 144-152`):** Rated only `Medium` in `OR-04` and omitted from Section 8 readiness despite locking `100%` of stoichiometric batches; ignores `157.89 g` ripple effects.
  - **[Major 6] Unrealistic Task Timings & Monsoon Solar Drying (`04d:18, 36, 69-70`):** `5 min` CIP cleanup (`L70`), `0.5 h` membrane stripping + drying + crushing prep (`L18, L36`), and `< 0.5 g` moisture-convergence checking on a `0.5 g`-floor load cell without a rainy-season drying backup are operationally fragile.
  - **[Minor 1–6]:** Inverted margin wording (`L75`, `"above crop tolerance bounds"`); `targetSdk` API 33+ vs `minSdk` API 24+ swap (`L18, L130`); omitted named locale Barangay 173 & post-graduation SLA/DPO handover (`L100, L138`); `pH 4.0/7.0` calibration missing DS18B20 ATC / `pH 10.00` slope check & unverified training rubric (`L45, 70, 93`); `51.06` vs `51.051 g Ca` rounding & `1:500` final-volume clarity (`L33`); `MMDA Reg. 99-004` author mismatch, undefined/undated abbreviations (`L19, L152`), unnumbered tables, Figure 1 caption placement + steps `1–7` vs `1–8` (`L106-119`), and raw `.md` filenames.
- **Independent Checks Performed:** Audited SOP timing budgets, MOOE annualized replacement math, pin/FSM/RTC behavior in firmware headers, safety interlock logic, and APA 1:1 parity (`20/20`).
- **Top 5 Oral Defense Questions:**
  1. Why is the `pH 5.51 vs 5.80` 100%-batch lock only rated `Medium` in `OR-04`, and what downstream volume/dosing errors occur if operators bump shell mass to `157.89 g`?
  2. Show how `PHP 1,500/yr` covers probe replacements (`PHP 1,681`), `96` HDPE bottles, SD cards, spares, and an AVR without breaking Barangay 173's MOOE.
  3. Under `ACTUATION = 0`, where is the physical manual bypass around the closed 12 V NC solenoid, how is mains power physically locked out before unjamming the crusher, and where is the `NaOCl` + vinegar `Cl2` hazard warning?
  4. What happens during a 3-hour brownout or Wi-Fi drop when `SdBatchLogger` fills in `100 s` and no hardware RTC exists on wake-up?
  5. Prove on a live demo that one volunteer can strip membranes, dry to constant weight, crush `150 g` eggshells in `0.5 h`, complete CIP in `5 min`, and dry shells during typhoon season — plus define your post-graduation 24–48 h SLA.

---

### E. Technical Feasibility: [04e_TF_Panel_Edition.md](04e_TF_Panel_Edition.md) (`judge-tf`)

- **Verdict:** **Pass with Major Revisions** | **Score:** `77.19%` | **PH Grade:** `2.00` (Satisfactory) | **Breakdown:** `3.00 / 3.25 / 2.75 / 3.50 / 3.00` | **Findings:** `0 Blocker, 5 Major, 3 Minor`
- **Executive Impression:** Mathematically strong estimator parity (`binary64`, Joseph CWNA `LossFilter`), honest physical-limitation disclosures (`5.886 g` Henry CO2, `+/- 0.31 pH` noise), and `39/39` APA reference parity, undermined by serious firmware/API citation inaccuracies, the unwired `configure()` / stateless `/replay` ACK bugs, an Objective 2 `t = 10 min` regression, and SingleNode `GPIO 18/38` pin collisions.
- **Verified Strengths:**
  - Exact `binary64` Arrhenius/dissolution & Joseph CWNA `LossFilter` math parity (`04e:68-72, 88-100`).
  - Honest error-source disclosures (`5.886 g` Henry CO2, `pH 5.51` vs `5.80`, `+/- 0.31 pH` `PH-4502C` noise, `NODE1_LEVEL_SENSOR_INSTALLED = 0`) (`04e:76-82, 112`).
  - Explicit codebase-vs-target disclosures (`ACTUATION = 0`, `calcium_estimate_g = None`, `mqtt: not_integrated`, `HTTP 409`, `moving = false`, `170.0 g` stub) (`04e:9, 29, 106, 128, 176`).
  - Agronomic unit normalization & domain guards (`04e:135-143, 187`) and `39/39` 1:1 APA parity (`04e:194-274`).
- **Ranked Remaining Objections:**
  - **[Major 1] False-Durable-ACK Silent Data Loss & Misleading Figure 1 (`04e:48-62, 128`):** `/api/v1/iot/algorithm/replay` (`iot_algorithm.py:317-364`) writes zero DB rows, yet `CloudSync.cpp:175-195` returns `MSG_LOG_ACK` (`accepted=1`) on `HTTP 200`, purging `SdBatchLogger`; `CloudSync.cpp:136-139, 160` also hardcodes sample 0 `valid:true` and bitwise-ORs `sample1_valid`.
  - **[Major 2] Unwired `BlinkAlgorithmAdapter::configure()` & Raw-Mass Progress Bug (`04e:29, 79, 128`):** Neither `Blink.ino:290-291` nor `Node1_Controller` invokes `configure()`, trapping live runs in `MissingConfig` (`HOLD_REVIEW`), bypassing `LossFilter` and `SdBatchLogger` (`ControlTasks.cpp:517-519`); `progress_percent` also uses uncompensated raw mass.
  - **[Major 3] Objective 2 `t = 10 min` Regression (`04e:16, 77, 185` vs `02:70-72`):** Reintroduces `t = 10 min` despite `02:70-72` removing `t = 10 min` in favor of `EV05` + `t >= 2 h` ETA due to Henry's law `5.89 g` dissolution lag.
  - **[Major 4] Executive Summary Stoichiometric Error (`04e:28`):** States `"27.01 g (17.66%) residual acetic acid"`, conflating `15.01%` unreacted acid fraction with `17.66%` stoichiometric excess.
  - **[Major 5] Four Incorrect Firmware Citations & SingleNode `GPIO 18/38` Pin Collisions (`04e:27, 43, 88, 110, 128, 167`):** Cites 2-line `EggsFertEngine.h` instead of `EggsFertAlgorithm.h:148-178` / `109-114`, `SdBatchLogger.cpp:14` instead of `SdBatchLogger.h:14`, `CloudSync.cpp` for TLS instead of `EggsFertHttps.h:48-57`, conflates `100 Hz` / `10 Hz` / `0.5 Hz` task cadences, and understates that SingleNode `GPIO 18` (`HX711_DOUT`/`Touch::INT`) and `GPIO 38` (`HX711_SCK`/`Touch::RST`) still collide even with `ADS1115`/`PCF8574` unless PCB traces are cut.
  - **[Minor 1–3]:** Incomplete Fig 2 FSM arcs (`COMPLETE_RECORDED -> IDLE_SAFE`, `CANDIDATE_REVIEW -> MONITORING`, fault arcs at `04e:149-163`); omitted ambient `T_amb`/`RH` sensor in BOM for `TR-05` `r_evap` (`04e:76, 171`); `CAL-20261026-LOAD_CELL-001` omitted `300.8 g` (retroactive in `LOAD_CELL-002`/`Blink.ino`), backticked citations, and unnecessary `"C. Wang et al., 2023"` initial.
- **Independent Checks Performed:** Line-by-line verification of `EggsFertAlgorithm.h`, `EggsFertEngine.h`, `EggsFertHttps.h`, `CloudSync.cpp`, `SdBatchLogger.h`, `ControlTasks.cpp`, `BlinkAlgorithmAdapter.h`, `Blink.ino`, `iot_algorithm.py`, and calibration JSON logs.
- **Top 5 Oral Defense Questions:**
  1. Walk through `CloudSync.cpp:175-195` and `iot_algorithm.py`: how do you guarantee zero telemetry loss when `/replay` writes zero PostgreSQL rows before `MSG_LOG_ACK` deletes the SD log?
  2. Given `+/- 0.31 pH` noise on the `PH-4502C` probe, how does the gate reliably distinguish `pH 5.51` from `pH 5.80` without false holds or premature termination?
  3. Without an ambient `RH`/`T_amb` sensor in the BOM, how is `r_evap` parameterized in `TR-05`, and why did `04e` reintroduce `t = 10 min` despite Henry's law lag?
  4. Why is `BlinkAlgorithmAdapter::configure()` uncalled in live firmware, and why does SingleNode still collide on `GPIO 18` and `GPIO 38` even after adding `ADS1115`/`PCF8574`?
  5. How will you separate 30-hour `HX711` load-cell creep and unknown `MgCO3` impurity bias from dissolution mass loss, especially since `CAL-20261026-LOAD_CELL-001` did not record `300.8 g`?

---

### F. Literature Studies: [05a_Literature_Studies.md](05a_Literature_Studies.md) (`judge-lit`)

- **Verdict:** **Pass with Major Revisions** (Upgraded from Round 1 `Fail`) | **Score:** `2.40 / 4.00 (60.0%)` | **PH Grade:** `2.50` (Marginal / Conditional) | **Breakdown:** `3 / 2 / 2 / 3 / 2` | **Findings:** `1 Blocker, 7 Major, 4 Minor`
- **Executive Impression:** Substantial recovery from Round 1's `Fail` verdict—now grounded in 26 genuine non-retracted `2022–2026` DOIs plus 3 HTTP-200 datasheets (`29/29` parity) and exact pinout/budget sync—but retained 1 severe citation-integrity Blocker (verbatim derivative source `Al-Fulaiti` -> `Janratchakool`), a Beall's-listed kinetic anchor, selective reporting of `Elkomy (2026)`, and flawed `ADS1115` voltage/LSB math.
- **Verified Strengths:**
  - Clear Chapter 3 rationale framing and Ledger 1 cost parity (`05a:1-5, 16, 152-154`).
  - Exact pinout and control contract alignment (`05a:16-17, 67, 69, 111, 136`) and honest `EV09` / `ACTUATION = 0` bounds.
  - Strong metrology/EMC anchors (`Fishta & Fiori`, `Dizdar`, `Ďud’ák`, `Beard`, `Wang 2023`, `Zhang 2023`) and `29/29` DOI/URL parity.
- **Ranked Remaining Objections:**
  - **[Blocker 1] Derivative Duplicate Precedent (`05a:40, 164` vs `05a:40, 188`):** `Al-Fulaiti et al. (2024)` paraphrases `Janratchakool et al. (2024)` sentence-by-sentence (keeping `[20]` in its OpenAlex abstract and misspelling RMUTT as `"Than Aburi"`) and publishes in SSRG *IJETT* (watchlist-flagged/non-DOAJ), artificially doubling cited smart-fermentation precedents.
  - **[Major 2] Weak & Watchlisted Kinetic Anchor (`05a:82, 198`):** `Prokudina & Gabisov (2024)` (`Universal Wiser Publisher`, Beall's-listed, non-DOAJ, 1 citation, missing vol/issue, non-acetic acids) is the sole literature anchor for `Ea = 42 kJ/mol`.
  - **[Major 3] Selective Distortion of `Elkomy et al. (2026)` (`05a:137, 178`):** Cites `Elkomy` to back PostgreSQL without disclosing that `Elkomy` actually reported MongoDB `2.5x` faster ingestion and `35%` lower disk usage.
  - **[Major 4] Methodological Mismatch in `Burman et al. (2024)` (`05a:67, 170`):** `Burman` investigates memory-less neural spike detection, not a buffered 5-point median vibration-rejection filter.
  - **[Major 5] Unsafe `ADS1115` Voltage & Mixed-Stage Math (`05a:52`):** Feeds `5.0 V` into an `ADS1115` on `3.3 V` I2C (exceeding `VDD + 0.3 V = 3.6 V` absolute pin max and saturating `+/- 4.096 V` FSR) and mixes pre-gain (`0.59 mV`) with post-conditioning/divider LSB sensitivity.
  - **[Major 6] `SdBatchLogger` `100 s` Ring Overflow & Compaction Condition (`05a:94`):** Ignores `50U` (`100 s`) RAM overflow before SD flush and `SdBatchLogger.cpp:71`'s restrictive compaction trigger (`count_ == 0U && sd_written_records_ >= 200U`).
  - **[Major 7] Wrong Crossref Year & Overstated Chemical EKF Claim (`05a:69, 192`):** `Liu, Q. A. & McAuley, K. B.` Crossref print-issue year is **`2025`** (not `2024`), and the cited work does not validate dual-sensor eggshell-vinegar dissolution EKF.
  - **[Major 8] Auth Architecture Mismatch & Omitted Firmware Stubs (`05a:131`):** Claims `RBAC/JWT`, contradicting the backend's opaque browser session cookies + SHA-256 device tokens, and omits live firmware/API stubs (`moving = false`, `170.0 g`, `synthetic_config()`).
  - **[Minor 9–12]:** Unwarranted/inverted narrative initials (`Wang, C.`, `Zhang, X.`, `` `Liu, K.` ``) and missing initials; backticked citations and internal report IDs embedded in prose (`05a:52, 53, 67, 69`); `Tran, K. T.-M.` hyphen vs Crossref `Tran, K. T. M.`, `Malgorzata, V. W.` name inversion, `SLYY192A` e-book mislabeled as an Application Report, `Varma N` / `Ďud’ák` inconsistencies vs `02`, `internet-of-things` casing; understated ESP32-S3 TX peaks (`285–355 mA` vs `80–160 mA`), PLC price `PHP 800–1,500+` vs `PHP 8k–50k+`, analogical stretch (`Abaa`, `Fratz-Berilla`, `Zhuang`, `Guo`), and no cross-study synthesis matrix.
- **Independent Checks Performed:** Crossref & OpenAlex abstract/metadata audits across all 26 DOIs, publisher/DOAJ vetting, datasheet voltage-spec checks (`ADS1115` / `ESP32-S3`), and firmware/auth inspection.
- **Top 5 Oral Defense Questions:**
  1. Why did your panel-revised RRL cite both `Al-Fulaiti et al. (2024)` (which copies `Janratchakool` verbatim) and Universal Wiser's `Prokudina & Gabisov (2024)` as core system/kinetic pillars?
  2. Show the schematic proving a `5.0 V` `PH-4502C` output will not exceed `VDD + 0.3 V = 3.6 V` or clip `+/- 4.096 V` on a `3.3 V` `ADS1115`, and reconcile your `0.59 mV` sensitivity math.
  3. Why did you cite `Elkomy et al. (2026)` to justify PostgreSQL while omitting that their benchmark showed MongoDB had `2.5x` faster ingestion and `35%` lower storage?
  4. What happens to telemetry buffered during a 2-hour barangay brownout or Wi-Fi outage when `SdBatchLogger`'s RAM ring overflows after `100 s`?
  5. Explain how `Burman et al. (2024)`, `Liu & McAuley (2025)`, and `"RBAC/JWT"` accurately describe your median filter, Joseph CWNA estimator, and opaque-cookie/SHA-256 auth stack.

---

### G. Cost-Benefit Analysis: [04a_Cost-Benefit_Analysis.md](04a_Cost-Benefit_Analysis.md) (`judge-cba`)

- **Verdict:** **Pass with Minor Revisions** | **Score:** `3.20 / 4.00 (80.00%)` | **PH Grade:** `1.75` (Very Good) | **Breakdown:** `3 / 3 / 3 / 4 / 3` | **Findings:** `0 Blocker, 4 Major, 2 Minor` *(plus grouped rounding/style details)*
- **Executive Impression:** Strongest manuscript in the portfolio—methodologically mature Two-Ledger accounting, rigorous counterfactual benchmarks, clear refusal to double-count automation labor under `ACTUATION = 0`, and multi-rate DCF sensitivity (`8%`/`10%`/`15%`, 9 stress tests)—marred by a single copy-paste cell corruption in Table 7.3 Year 5, one omitted Section 3.4 transition step, unseparated financial vs economic price bases, and minor missing cells in Table 8.4.
- **Verified Strengths:**
  - Clean Two-Ledger architecture & Ledger 1 reconciliation (`04a:13-17, 36-48, 108-145`).
  - Counterfactual rigor (`Ca(NO3)2` `-44.3k to -52.2k`, manual WCA `-17.5k to -43.2k`, `37.1%` min VR) (`04a:19, 220-231, 362-383`).
  - Honest withdrawal of `32.0-mo` labor payback and refusal to claim automation labor under `ACTUATION = 0` (`04a:246-259, 385-387`).
  - Complete `8%/10%/15%` DCF, `1.62`/`1.70` BCR, `13.1 mo` discounted payback, 9 stress scenarios (`04a:297-349, 389-403`), and `19/19` APA parity (`04a:458-504`).
- **Ranked Remaining Objections:**
  - **[Major 1] Corrupted Year-5 Cell in Table 7.3 (`04a:324-325, 336`; echoed at `04b:269`):** Year 5 `6-Unit Cluster Total PV` prints cumulative **`260,786.09`** instead of Year 5 PV **`54,906.13`**, and the total row prints **`260,786.13`** instead of exact **`260,786.09`** (`6 x 43,464.3489`).
  - **[Major 2] Missing Section 3.4 Audit Transition Row (`04a:85-90`):** Section 3.4 prose promises an intermediate full-audit peak figure before netting that is omitted from the table.
  - **[Major 3] Hybrid Economic/Financial Prices & Missing Fiscal Cash-Flow DCF (`04a` vs `04b:140`):** Mixes NEDA real social discount rate (`10%`) and imputed labor with VAT-inclusive market prices without stating constant-peso / `PHP 0` salvage conventions or showing a pure barangay fiscal cash-flow DCF (`+46,978.79` economic vs `-42,202.98` cash PV); `PHP 1,500/yr` buffer allocation is unitemized despite per-batch calibration in `04b:140`.
  - **[Major 4] Missing Table 8.4 Columns & Joint Worst-Case Switching Value (`04a:403`):** Table 8.4 omits `PV_B/PV_C` and `IRR` cells, and does not compute the joint worst-case switching Value Recovery (`43.2% VR` / `PHP 13.84/g` when `PV_C = 64,271.30`, yielding `PV_B/PV_C = 1.39` at `04a:403`).
  - **[Minor 5–6]:** Rounding drifts (`1,225.33` vs `1,225.32 g`, `283.0978` vs `283.0977`, `6,794.34` / `11,258.82` vs `6,794.35` / `11,258.83`, optimistic `04a` `156,981.95` vs `04b` `156,981.93` [exact `156,981.92`], standby `33,974.04` vs `33,974.24`, silent `51.0511 g` switch at `04a:444`, `A2` `6x` duplication at `L331`); APA group-author abbreviations (`NEDA ICC`, `RTWPB-NCR`, `MMDA`), undefined acronyms (`WCA`, `MOOE`, `FSM`, `DILG`/`DENR`, `UPLB CAFS-IPB`, `VR`), mixed UK/US spelling, unnumbered tables, raw `.md` filenames, and zero charts.
- **Independent Checks Performed:** Full independent DCF recalculation (`8%`/`10%`/`15%` annuities and per-year PVs), counterfactual breakeven algebra, Ledger 1–2 cross-checks with `04b`/`02`, and `19/19` APA parity verification.
- **Top 5 Oral Defense Questions:**
  1. Why should Barangay 173 choose this system over subsidized/retail `Ca(NO3)2`, and what happens to your `BCR > 1.0` claim if Objective 7 recovers `< 37.1%`–`43.2%` agronomic value?
  2. Reconcile the `PHP +46,978.79` economic NPV with Barangay 173's `PHP -42,202.98` MOOE fiscal cash deficit—why wasn't a financial-vs-economic conversion presented cleanly?
  3. Explain the corrupted Year-5 `260,786.09` entry in Table 7.3 and locate the missing Section 3.4 audit transition row.
  4. Given per-batch calibration in `04b:140`, prove `PHP 1,500/yr` covers pH buffers and probes, and defend the `43.2% VR` joint worst-case frontier.
  5. Clarify how `1.0 h/batch` (`PHP 3,397.50/yr`) in Table 5.1 avoids implicitly crediting `2.0 h/batch` (`PHP 4,530/yr`) automation savings while `ACTUATION = 0`, and how Ledger 1 covers `PHP 2,500 + 1,950 > PHP 2,992.50`.
