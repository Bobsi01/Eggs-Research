# Swarm Thesis Panel Findings and Resolutions Report

**Project:** Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement  
**Date:** 2026-11-28  
**Methodology:**  
1. Cold-start 7-panelist `/swarm` college/BSCS thesis defense evaluation (CHED CMO No. 25 s. 2015 OBE rubric, zero shared reasoning bias, strict read-only audit).  
2. Disjoint multi-agent `/swarm` remediation across all 7 audited manuscripts and required companion Markdown specifications (`03`, `05_Schematic.md`, `05b`, `05c`, `06`, `09`, and `repository_map.md`) verified against Crossref, OpenAlex, Python DCF/stoichiometry recomputation, `Eggs - Server`, and `Eggs - IoT`.  
3. Closed Maker-Checker `/agent-loop` verification (`agent-loop-verifier`), converging to **`VERDICT: PASS` on Iteration 5 of 5** (`0` remaining Flagged Issues, `0` regressions).

**Scope Boundary:** Local Markdown files in `Eggs-Research` only. Zero edits were made to `"Bobs Copy of EGGSFERT Repository"` on Google Docs, zero code files were altered in `Eggs - Server` or `Eggs - IoT`, and no Git commits or pushes were performed.

---

## 1. Audited and Modified Markdown Deliverables

| Document | Link | Status & Key Verification Metrics |
|---|---|---|
| Chapters 1 to 3 (Master) | [02_Chapter_1-3_Final.md](02_Chapter_1-3_Final.md) | Remediated (`1,261` lines, `190,468` bytes, `99` APA 7th refs, `10` Mermaid diagrams) |
| Chapters 1 to 3 (Mirror) | [03_REVISED_TEMPLATE.md](03_REVISED_TEMPLATE.md) | Byte-identical to `02` (`SHA-256: 223a5e06eefe8c314ef9f52adda98ae38fec2d4a50d1596b0adc948ff615e5f6`) |
| Cost-Benefit Analysis | [04a_Cost-Benefit_Analysis.md](04a_Cost-Benefit_Analysis.md) | Remediated (`504` lines, `19/19` APA parity, complete DCF/substitute/stress sensitivities) |
| Financial Feasibility | [04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md) | Remediated (`341` lines, `4` Mermaid visuals, `20/20` APA parity, full 1- vs 6-unit tables) |
| Market Feasibility | [04c_MF_Panel_Edition.md](04c_MF_Panel_Edition.md) | Remediated (`243` lines, `33/33` APA parity, TCO-aligned TAM/SAM, normalized comparators) |
| Operational Feasibility | [04d_OF_Panel_Edition.md](04d_OF_Panel_Edition.md) | Remediated (`200` lines, Section 6 Risk Register + Mermaid Figure 1, `20/20` APA parity) |
| Technical Feasibility | [04e_TF_Panel_Edition.md](04e_TF_Panel_Edition.md) | Remediated (`274` lines, Section 7 Risk Register + `2` Mermaid figures, `39/39` APA parity) |
| Literature Studies | [05a_Literature_Studies.md](05a_Literature_Studies.md) | Remediated (`216` lines, Crossref-verified `29/29` APA parity, corrected ADC/DualNode/refs) |
| IoT Hardware Specification | [05b_IoT_Hardware_Specification.md](05b_IoT_Hardware_Specification.md) | Remediated (`164` lines, `14/14` APA parity incl. `TI SBAS444E` and `SLYY192`, `180 W` SMPS) |
| Multi-Species Cross-Exam | [05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md](05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md) | Updated `L63` centavo precision note and discounted payback alignment (`113` lines) |
| Hardware Wiring Schematic | [05_Schematic.md](05_Schematic.md) | Replaced `[smart-chip]` stub with `128`-line pin-verified spec + `3` Mermaid schematics |
| Barangay Interview Guide | [06_Baranggay_Appointment.md](06_Baranggay_Appointment.md) | Clarified proposed interview status and fixed `gmail.com` contact address (`38` lines) |
| Panel QA Audit Summary | [09_Panel_QA_Audit_Summary.md](09_Panel_QA_Audit_Summary.md) | Synchronized Part I (`commit 96a11a5`) and Part II working-tree hashes/metrics (`105` lines) |
| Repository Map | [repository_map.md](../../repository_map.md) | Updated file inventory, line counts (`1,261` / `128`), and summary index (`48` lines) |

---

## 2. Master Pre-Remediation Panel Scorecard

*(Rubric weights: Problem/Scope 20%, Literature/Evidence 20%, Methodology/Analytical Validity 25%, Objectivity/Defense Readiness 20%, Writing/APA 7th 15%; 1–4 scale.)*

| Paper Audited | Panel Seat | Original Weighted Score | PH Grade Equiv. | Original Verdict | Findings (Blocker / Major / Minor) |
|---|---|---|---|---|---|
| Chapters 1–3 (`02`) | `panel-ch13` (Chair / Methodologist) | `2.20 / 4.00` (`55.0%`) | `2.50` | Pass with Major Revisions | `1 / 6 / 3` |
| Financial Feasibility (`04b`) | `panel-ff` (Financial Examiner) | `2.20 / 4.00` (`55.00%`) | `2.75` | Pass with Major Revisions | `2 / 4 / 3` |
| Market Feasibility (`04c`) | `panel-mf` (Market Examiner) | `2.00 / 4.00` (`50.0%`) | `2.50` | Pass with Major Revisions | `5 / 5 / 2` |
| Operational Feasibility (`04d`) | `panel-of` (Ops & Human Factors) | `2.20 / 4.00` (`55.0%`) | `2.50` | Pass with Major Revisions | `3 / 5 / 1` |
| Technical Feasibility (`04e`) | `panel-tf` (Tech / IoT / Algorithm) | `2.20 / 4.00` (`55.0%`) | `2.75` | Pass with Major Revisions | `4 / 4 / 2` |
| Literature Studies (`05a`) | `panel-lit` (Literature & APA 7th) | `1.65 / 4.00` (`41.25%`) | `5.00` | Fail / Resubmission Required | `3 / 3 / 1` |
| Cost-Benefit Analysis (`04a`) | `panel-cba` (Economic / CBA Examiner) | `2.40 / 4.00` (`60.0%`) | `2.25` | Pass with Major Revisions | `2 / 3 / 1` |

---

## 3. Panel Findings vs. Resolutions (Paper-by-Paper)

### A. Chapters 1–3 ([02_Chapter_1-3_Final.md](02_Chapter_1-3_Final.md) & [03_REVISED_TEMPLATE.md](03_REVISED_TEMPLATE.md))

| Severity | Panel Finding (`panel-ch13`) | Resolution Applied |
|---|---|---|
| **Blocker** | Chapter 3 architecture contradicted `Eggs - Server` and `Eggs - IoT` (claimed live MQTTS, TimescaleDB hypertables, an 8-table schema with `mass_g`, `"no web portal"` / React Native client, lossless 50-record MicroSD block deletion, `115,200 bps` COBS UART1, and SingleNode hardware despite unresolved GPIO17/18/38/43/44 collisions and active DualNode bench firmware). | Reconciled Sections `1.4.1`, `3.1.2`, `3.3.4`–`3.7`, `Table 3.4.1`, and `Table 3.4.2` cleanly into **implemented codebase baseline** (`HTTPS REST` `/api/v1/iot/algorithm/replay`, `mqtt: "not_integrated"`, plain `PostgreSQL 17`, implemented React 19 + Vite Web Admin Dashboard, active `DualNode` over `460,800 bps` `0xAA 0x55` SOF + `CRC16-CCITT`, `SdBatchLogger` 50-slot ring with `MSG_LOG_ACK` compaction, `CloudSync.cpp` `170.0 g` stub flagged) vs. **target pre-field deliverables** (SingleNode `A1` + `HD01`/`HD06` pin mitigation, MQTTS, chunked block sync, `TimescaleDB`, React Native client + printed dosing-card fallback). |
| **Major** | Specific Objective 7 (replicated tomato pot trial and open dataset) had zero experimental methodology in Chapter 3. | Added Section `3.2.2` defining a 50-pot RCBD protocol (`5 treatments x 10 replicates`, uniform basal 14-14-14 NPK, untreated control vs. `NutriHydro CalBor Supreme` positive control, foliar dosing schedule, ANOVA/Tukey HSD) and `CC BY 4.0` open-dataset plan. |
| **Major** | Governing equations omitted from Chapter 3 prose; Arrhenius ETA predictor implied active despite being disabled in `ALGORITHM_ENGINE.md`; dry-tare membrane handling undefined. | Added numbered `Eqs. (1a)–(8)` in Section `3.1.2.C` (`CaCO3 + 2 CH3COOH -> Ca(CH3COO)2 + H2O + CO2`, RH-dependent evaporation, Henry `CO2` lag, depleted-slab `G(X)`, CWNA `LossFilter` `q = 1e-6 g^2/s^3` with Joseph update, `settling_s = 60 s` default / `5 s` target, `pH ~ 5.51` vs. fail-closed `pH >= 5.80` gate, membrane-removed dry tare, and `EV06`/`EV08` ETA gate). |
| **Major** | Missing RA 10173 data privacy, informed consent, *Salmonella* shell sanitization, and `NaOH pH >= 12` biosafety/neutralization SOPs. | Added Section `3.2.3` covering Barangay 173 council endorsement, informed consent, RA 10173 anonymization/retention rules, raw shell sanitization, and `NaOH` PPE/neutralization SOP. |
| **Major** | Proposal-stage vs. past-tense field narration contradictions and missing respondent/trial sample sizes (`N`). | Standardized proposal-stage future tense across Chapter 3 and declared explicit sample sizes (`n = 5`, `n = 15`, `N = 30–50`, `N = 30` paired runs). |
| **Major** | All 10 figures missing (captions only), empty `Image` columns in tables, divergent `3.4`/`3.6` tables with unreconciled `PHP 16,917.00` subtotal, and raw Word `\t`/`\x0b`/`●`/`○`/`\.` artifacts. | Embedded all 10 valid Mermaid diagrams (`Figures 3.3.1–3.5.1`), removed empty `Hardware Image` columns, reconciled `PHP 16,917.00` against Ledger 1 (`PHP 28,641.50` gross / `PHP 26,141.50` net cash), UPLB AAS (`PHP 1,950` vs. `PHP 4,750`), and `NutriHydro` (`PHP 1,080` pack vs. `PHP 960/L` commercial), and stripped all raw Word artifacts. |
| **Major & Minor** | Missing Chapter 2 RRL synthesis matrix, watchlist citation `Jadhav et al. (2025)`, Crossref metadata errors (`Mastul`, `Prokudina & Gabisov`, `Nur'Aden`, `Tran`, `Song`, `Al-Fulaiti`, `Zhang, X.`), missing PSA/WWF COPE refs, APA §8.20 initial errors, and `02 == 03` sync. | Added `Table 2.1` RRL comparative synthesis matrix (clarifying `Argonza et al., 2023` steeping), replaced `Jadhav` with `Dizdar et al. (2022)` & `Zhuang et al. (2024)`, corrected all Crossref entries (plus `Belay Abera`), added PSA/WWF/statutory entries (`99/99` 1:1 parity), added retrieval date for `Lau (n.d.)`, and mirrored `02` byte-identically to `03`. |

---

### B. Financial Feasibility ([04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md))

| Severity | Panel Finding (`panel-ff`) | Resolution Applied |
|---|---|---|
| **Blocker** | Repeated references to non-existent `"Full study, Section X"` (`04_Feasibility_Studies.md` is 2 bytes), 4 orphaned Figure captions with zero visuals, omitted `A1–A5`/cloud/maintenance build-ups, and missing 6-unit comparative table. | Removed all 6 `"Full study"` stubs; embedded 4 valid Mermaid visuals (`Figure 1` Ledger 1 waterfall `flowchart LR`; `Figures 2–4` `xychart-beta` charts); inlined `A1–A5`, itemized `PHP 2,964.48/yr` cloud and `PHP 1,500/yr` consumables/buffers schedules, and added the full 1- vs. 6-unit comparison table (`OPEX = PHP 8,788.43/unit`, `NPV = PHP 43,464.35/unit`, `IRR = 119.11%`, `PV_B/PV_C = 1.95`). |
| **Blocker** | Comparator selection bias (`PHP 32.00/g Ca` NutriHydro at uncited `60%` VR = `PHP 19.20/g Ca`) while hiding negative-NPV water-soluble `Ca(NO3)2` comparators (`PHP 0.63–2.32/g Ca`). | Added Substitute Comparator Sensitivity tables (`Ca(NO3)2` `PHP 2.32 / 1.26 / 0.63/g` -> `NPV = -PHP 44,307.09 / -49,230.73 / -52,157.04`, `BCR 0.20 / 0.11 / 0.05`; manual WCA `PHP 2.55/g` acid-only / `PHP 8.10/g` labor-inclusive), explicitly bounding ROI to nitrate-free chelated foliar displacement pending Objective 7 equivalence. |
| **Major** | Invalid `32.0-month` labor-only payback ignoring `PHP 7,861.33/yr` cash OPEX; omitted `PHP 1,242.50` collection kit CAPEX, calendar pH-probe aging, standby electricity, DualNode BOM delta, and linear `1/6` cloud scaling assumption. | Withdrew the `32.0-month` payback claim (stating `-PHP 3,331.33/yr` cash deficit without fertilizer value); added Section `5.4` Stress-Test Table covering `PHP 1,242.50` collection kit CAPEX (`NPV = PHP 32,857.09`), 2–4 calendar-aged probes (`NPV = PHP 29,790.62–32,581.76`), `+PHP 1.50/batch` standby power, 50% shared 6-unit cloud (`NPV = PHP 39,718.45/unit`), DualNode delta (`+PHP 2,000/+3,500`), and combined worst-case (`NPV = PHP 24,911.65`). |
| **Major** | Razor-thin `PHP 1,134` uncommitted contingency vs. legacy `PHP 4,750` AAS quote; leading with undiscounted BCR (`1.70`) and simple payback (`11.8 mo`); missing `8%` and `15%` discount sensitivities. | Reconciled `PHP 1,950` UPLB AAS (`02:858` vs. legacy `PHP 4,750`) and board-attrition headroom; promoted `PV_B/PV_C = 1.62` and discounted payback `13.1 mo`; added `8%` (`NPV = PHP 36,558.81`) and `15%` (`NPV = PHP 28,758.11`) sensitivities. |
| **Minor** | Broken vertical addition in Ledger 1 Table `2.1`, `PHP 0.01–0.06` centavo drifts, implicit `240 batches/yr` capacity denominator, and uncited benchmarks/7 orphan references. | Reordered Table `2.1` (`Net base = 23,765.00` before `A7`/glassware), documented centavo precision and `36.5 h/batch` (`240 batches/yr`) capacity basis, updated `02` line refs (`858`, `862`, `865`), fixed Crossref pagination, and achieved `20/20` 1:1 APA 7th parity. |

---

### C. Market Feasibility ([04c_MF_Panel_Edition.md](04c_MF_Panel_Edition.md))

| Severity | Panel Finding (`panel-mf`) | Resolution Applied |
|---|---|---|
| **Blocker** | Delegated TAM/SAM filters, Five Forces, and unsourced `6,867x` feedstock oversupply to non-existent `"Full study, Sections 4, 6, 8, 11, 15"`. | Removed all 4 `"Full study"` pointers and the unverified `6,867x` claim; inlined national/regional macro shell-supply math (`76,300–101,734 MT/yr` vs. `3.22 kg/yr/unit`), Porter Five Forces matrix, and Barangay 173 / 176-A WWF Project COPE context. |
| **Blocker** | Claimed all `1,710` NCR barangays operate gardens (`SAM`) and scored Market Test #2 `PASS` despite `02:484` stating DILG NCR records show zero documented North Caloocan gardens and data collection has not commenced. | Downgraded Market Test #2 to **`PENDING FIELD VALIDATION`**; reframed `42,004` / `1,710` as Statutory Mandate Envelopes under `DILG MC No. 2023-001` and `6 / 29 / 58` units (`3.1% / 15.0% / 30.1%` rounded counts) as conditional planning scenarios. |
| **Blocker** | Asserted soluble known-concentration calcium *"does not exist at any price"* while listing `Ca(NO3)2` at `PHP 0.63/g Ca` in Table 5. | Retracted exclusivity overclaim; positioned Eggsfert strictly in the nitrate-free waste-derived foliar niche against `NutriHydro` (`PHP 32.00–40.00/g Ca`, reconciled with `02` `PHP 1,080/L` pack) and disclosed `Ca(NO3)2` negative-NPV bounds. |
| **Blocker** | Claimed DA-BAFS (`RA 10068`) exemption while disclaiming organic status, and falsely claimed Ledger 1 contingency funds Phase 2–3 commercial registration fees. | Clarified that non-organic `Ca(CH3COO)2` distribution triggers FPA (`PD 1144 s. 9`) oversight rather than organic exemption; removed Ledger 1 contingency conflation and recorded FPA licensing as an unpriced Phase 2–3 Ledger 2 prerequisite. |
| **Major & Minor** | Omitted recurring `PHP 11,258.82/yr` OPEX/MOOE and collection/drying kit in affordability, used `PHP 68,382` instead of `PHP 69,138.33` TCO in 5-yr TAM/SAM, mixed Table 5 units / wrong `~2.8` manual cost, over-pitched `3.22 kg/yr` waste diversion, omitted adoption barriers, and left `10/15` orphan refs + zero APA italics. | Aligned 5-year TAM (`PHP 2.90 B`) and SAM (`PHP 118.23 M`) to `PHP 69,138.33/unit` TCO, added recurring `PHP 11,258.82/yr` barangay MOOE + collection/drying hardware disclosure, fixed manual WCA acid cost to `PHP 2.55/g Ca`, normalized Table 5 solely to `PHP/g Ca`, recalibrated CEMD diversion (`3.22 kg/yr/unit` = demonstration/education), added 5 binding adoption barriers (continuous `220 V AC`, pH calibration, printed dosing-card fallback), verified `Mastul et al. (2023)`, and enforced `33/33` 1:1 APA 7th parity with full italics. |

---

### D. Operational Feasibility ([04d_OF_Panel_Edition.md](04d_OF_Panel_Edition.md) & [06_Baranggay_Appointment.md](06_Baranggay_Appointment.md))

| Severity | Panel Finding (`panel-of`) | Resolution Applied |
|---|---|---|
| **Blocker** | Section 6 Operational Risk Assessment was completely blank (orphan `Figure 1` caption + broken pointer to `"Section 5 of the full study"`). | Removed `"Section 5 of the full study"` pointer; authored an 8-row Operational Risk Register (`OR-01` to `OR-08`) paired with a valid Mermaid `flowchart TD` (`Figure 1`). |
| **Blocker** | Concealed `pH ~ 5.51` vs. `pH >= 5.80` release deadlock and omitted manual operating SOP under `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`. | Added an 8-step manual operating SOP under monitoring mode and explicit `HOLD_REVIEW` triage rules (batches `< 5.80` lock fail-closed pending `EV04`/`EV08` and Obj 7 foliar proof or stoichiometric shell-mass adjustment). |
| **Blocker** | Omitted *Salmonella*/mold, `CO2`/acetic venting, `NaOH` validation, and sludge/buffer disposal EHS protocols, while overstating `"two fail-safe interlocks"` without `HD03–HD05` physical sensors. | Withdrew `"two fail-safe interlocks"` phrasing in favor of software candidate gates + manual operator verification; added source sanitization (`<= 3-day` covered hold), baffled hydrophobic venting (`~31.16 L` `CO2` + acetic mist) over a spill tray (`>= 2 ACH`), university-lab boundary for `NaOH pH >= 12` validation, and neutralization/disposal SOPs. |
| **Major** | Assumed university lab drying oven absent in barangays, omitted membrane/crusher jam and bottling/QR/printed dosing-card workflows, assumed `6.25-yr` (`150-batch`) pH probe life, omitted 60-min time breakdown, and excluded non-API-33+ gardeners. | Added barangay mesh-rack solar/air drying with `< 0.5 g` constant-mass check, membrane/crusher jam SOP, `1 L` opaque HDPE bottling (`30-day` limit) + printed QR/text bottle-label dosing cards, revised glass pH probe cap to `min(150 batches, 12–18 months)`, itemized the 60-min attendance breakdown, and added annual scale verification. |
| **Major & Minor** | Omitted tubing/crusher/SD/RTC maintenance, Meralco outage recovery, `DualNode` alignment, `System Admin`/`Lab Analyst` roles, post-defense governance/`RA 10173`, `*Cairina moschata*`, 6 training modules, APA parity, and `06` email typo (`gmai.com`). | Added wear-item intervals, `< 1 h` MTTR spare kit, `500 VA` AVR / `BOOT_SAFE -> HOLD_REVIEW` outage SOP, `SingleNode` vs. `DualNode` alignment, `System Admin`/`Lab Analyst` governance + barangay MOOE/`RA 10173` ownership, `*Cairina moschata*`, all 6 training modules, Crossref-verified `20/20` 1:1 APA parity, clarified `06` as proposed interview guide, and fixed `gmail.com`. |

---

### E. Technical Feasibility ([04e_TF_Panel_Edition.md](04e_TF_Panel_Edition.md), [05_Schematic.md](05_Schematic.md), [05b_IoT_Hardware_Specification.md](05b_IoT_Hardware_Specification.md))

| Severity | Panel Finding (`panel-tf`) | Resolution Applied |
|---|---|---|
| **Blocker** | Claimed live MQTTS telemetry (`93x`) and ack-before-delete 50-record MicroSD blocks vs. `Eggs - Server`/`Eggs - IoT` reality (`HTTPS REST`, `mqtt: "not_integrated"`, `HTTP 409` on `/telemetry`, overwriting 50-slot ring + `CloudSync.cpp` `170.0 g` hardcoded constant). | Rewrote transport sections in `04e` and `05b` to clearly separate **implemented HTTPS REST + overwriting 50-slot `SdBatchLogger` ring (`dropped_overflow_` + `/eggsfert_log_v1.bin` + `CloudSync.cpp` `170.0 g` audit defect)** from **target pre-deployment MQTTS / chunked block reconciliation**. |
| **Blocker** | Contradicted `ReplayEngine`/`LossFilter` code (`Q = diag(10^-4, 10^-5)` vs. CWNA `q = 1e-6`, `calcium_estimate_g = None`, `settling_s = 60 s` vs. `5 s`, hardcoded `moving = false`, unimplemented `T < 45 C` / thermal / evaporation hooks). | Replaced `diag(10^-4, 10^-5)` with exact CWNA `Q(dt)`, candidly marked `calcium_estimate_g`, `eta_s`, Nernst/DS18B20 thermal drift, RH evaporation, and `T < 45 C` hold as **target `EV03–EV06` deliverables** while preserving `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, and unified `05b` `16 MB Flash / 8 MB PSRAM` and `180 W` SMPS. |
| **Blocker** | Empty Section 7 Risk Register in `04e`, missing Figures 1–2, blank `[smart-chip]` `05_Schematic.md`, and unresolved SingleNode `esp32_8048s050_pins.h` GPIO17/18/38/43/44 collisions. | Populated `04e` Section 7 with a 10-row Technical Risk Register (`TR-01` to `TR-10`) + Mermaid Figures 1–2; authored complete `128`-line `05_Schematic.md` with 3 valid Mermaid diagrams (`180 W` SMPS power/fluidic, `DualNode` pins from `node1_pins.h`/`node2_pins.h`, and `SingleNode HD01/HD06` I2C collision mitigation). |
| **Blocker** | Unaddressed `pH 5.51 vs 5.80` buffer deadlock, `PH-4502C` `+/-0.31 pH` native jitter, `~5.89 g` Henry-law aqueous `CO2` lag at `t = 10 min`, probe fouling, EC non-selectivity, and ultrasonic foam/condensation limits. | Documented the `pH 5.51 vs 5.80` deadlock and ADC/Nernst constraints mathematically (converting `|ph_slope|` pipes to `abs(ph_slope)`), quantified aqueous `CO2` lag (`~10.5%` requiring wide `inventory_interval` bounds at `t = 10 min`), and analyzed probe fouling, EC, and `LevelSensor` (`NODE1_LEVEL_SENSOR_INSTALLED = 0`) bounds. |
| **Major & Minor** | Omitted balanced equation & Patton-Reeder indicator, omitted `RH` in `r_evap`, unnormalized crop units (`g Ca/L`) & missing `C_s > C_target > C_water` guard, partial bench logs vs. pending `30 h` creep (`EV03`), Objectives order, `Jadhav` watchlist source, and `05b` `SLYY192` vs. `SBAS444E` citation. | Added balanced stoichiometry + Patton-Reeder (`CAS 3737-95-9`), RH-dependent `r_evap`, dilution guard with normalized `g Ca/L` crop benchmarks, honest `CAL-20261026` status, Objectives 1–7 before Section 6, `Zhuang et al. (2024)` / `Dizdar et al. (2022)`, `Texas Instruments (2024)` `SBAS444E` in `05b`, and 1:1 APA 7th parity (`39/39` in `04e`, `14/14` in `05b`). |

---

### F. Literature Studies ([05a_Literature_Studies.md](05a_Literature_Studies.md))

| Severity | Panel Finding (`panel-lit` — Original Fail `41.25% / 5.00`) | Resolution Applied |
|---|---|---|
| **Blocker** | Misrepresented `Bogdan et al. (2023)` (`10.3390/s23083919`) as an ESP32 deployment when the paper actually used an Arduino UNO + BT04 Bluetooth. | Removed `Bogdan et al. (2023)` from ESP32 precedent, citing it accurately as an Arduino UNO + BT04 `SEN0161`/`DS18B20` pattern alongside verified ESP32 works (`Song et al., 2023`, `Janratchakool et al., 2024`, `Al-Fulaiti et al., 2024`, `Abu Sneineh & Shabaneh, 2023`, `Nur'Aden et al., 2025`). |
| **Blocker** | Crossref metadata errors across `Tran et al. (2024)`, `Song et al. (2023)`, `Al-Fulaiti et al. (2024)`, `Zhang, X. et al. (2023)` (first author listed as `Zhang, Z.`), and `Varma N et al. (2025)`. | Verified and corrected every author name, journal/proceedings title, volume, issue, pagination, and DOI against Crossref (`100%` `is_retracted = False`). |
| **Blocker** | Self-contradictory ADC math (`0.0625 mV`/`1.0 mV` vs. `0.125 mV`/`~1.2 mV`/`0.00015 V per unit`) and legacy ESP32-WROOM specs applied to `ESP32-S3-N16R8`. | Standardized on `ESP32-S3-N16R8` (`16 MB Flash / 8 MB Octal PSRAM`, `512 KB` internal SRAM, `45` GPIOs) and unified `+/-4.096 V` FSR `0.125 mV/LSB` (`ADS1115`, `4.7x` margin over `0.59 mV` / `0.01 pH`) vs. `~0.81 mV/LSB` native 12-bit SAR ADC. |
| **Major & Minor** | Contained watchlist `Jadhav et al. (2025)`, off-domain COVID-19 `Ashraf et al. (2023)`, misapplied Apache IoTDB/adaptive-Kalman/FIR comparisons, detached `Section 3.5.x` stubs, `Node2_HMI_Gateway` typo, `0/20` APA italics, `11/20` incomplete pagination, and `\_` DOI escape. | Reframed `05a` as supporting Chapter 3 Hardware/Sensor/Kinetics/Data Rationale; removed all 6 `Section 3.5.x` stubs; replaced `Jadhav`/`Ashraf` with Crossref/OpenAlex-verified studies (`Dizdar et al., 2022`, `Zhuang et al., 2024`, `Burman et al., 2024`, `Elkomy et al., 2026`, `Liu & McAuley, 2024`, `Abu Sneineh & Shabaneh, 2023`, `Nur'Aden et al., 2025`, `Abaa et al., 2022`) + datasheets (`Espressif`, `TI SBAS444E`, `TI SLYY192`); reconciled `DualNode` (`Node2_HmiGateway`, `460,800 bps` `0xAA 0x55` + `CRC16-CCITT`), fixed-model CWNA Kalman (`q = 1e-6`), and `Prokudina & Gabisov (2024)` analog; fixed `\_` and formatting; achieved `29/29` italicized, fully paginated 1:1 APA 7th parity. |

---

### G. Cost-Benefit Analysis ([04a_Cost-Benefit_Analysis.md](04a_Cost-Benefit_Analysis.md) & [05c](05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md))

| Severity | Panel Finding (`panel-cba`) | Resolution Applied |
|---|---|---|
| **Blocker** | Counterfactual selection bias (`PHP 32/g` NutriHydro at uncited `60%` VR = `PHP 19.20/g Ca`) omitting negative-NPV `Ca(NO3)2` and manual WCA comparators, while conflating shadow valuation with cash savings. | Added Section `8.2` Counterfactual Sensitivity Table (`Ca(NO3)2` `-PHP 44,307.09` to `-PHP 52,157.04`; manual WCA `-PHP 43,238.75` acid-only / `-PHP 17,459.30` labor-inclusive; `30%` VR `-PHP 10,491.88`), separated shadow economic value from fiscal cash savings, and qualified `60%` VR pending Objective 7. |
| **Blocker** | Premature automation labor-displacement credit while `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` and invalid `32.0-month` labor-only payback. | Qualified Section `6.3` behind `HD01–HD06`/`EV01–EV10` and Objective 5 time-motion runs, and withdrew the `32.0-month` payback in Section `8.3` (`-PHP 3,331.33/yr` exact cash deficit without fertilizer value). |
| **Major** | Missing Year 0–5 cash-flow schedule, omitted discounted payback (`13.1 mo`), missing 6-unit OPEX/TCO table, and missing promised `8%` and `15%` discount sensitivities. | Added Section `7.3` Year 0–5 DCF schedules (1-unit & 6-unit), promoted `PV_B/PV_C = 1.62` and discounted payback `13.1 mo`, and added Section `7.4` `8%` (`NPV = PHP 36,558.81`, `BCR = 1.64`) and `15%` (`NPV = PHP 28,758.11`, `BCR = 1.57`) sensitivities citing NEDA ICC (2016). |
| **Major & Minor** | Reconcile probe OPEX (`PHP 1,344.80`) vs. TCO (`PHP 1,681`), calendar probe aging, omitted collection kit/standby/cloud breakdowns, DualNode BOM delta, `0/15` APA italics, 6 orphan refs, Obj `4` vs. `7` typo, stale `02` line refs (`642`/`646`), and `05c:63` centavo precision. | Added Section `8.4` stress tests (2–4 calendar-aged probes, `+PHP 1,242.50` kit CAPEX, standby power, itemized cloud/consumables, 50% shared 6-unit cloud, DualNode `+PHP 2,000/+3,500`, combined worst-case `NPV = PHP 24,911.65`), fixed Objective `4` -> `4 and 7`, updated `02` line refs (`858`, `862`), harmonized `05c:63` notes, standardized `%`, and achieved `19/19` italicized 1:1 APA 7th parity. |

---

## 4. `/agent-loop` Independent QA Verification History

| Iteration | Verifier Verdict | Issues Flagged & Resolved |
|---|---|---|
| **Iteration 1** | `FAIL` | Flagged 6 items (`QA-01` unescaped table pipes in `04e:113`; `QA-02` remaining `Jadhav` in `02`/`03`; `QA-03` `115,200 bps`/COBS vs. `EggsFertIpc.h` `460,800 bps` `0xAA 0x55` + `CRC16-CCITT`; `QA-04` `120 W` vs. `180 W` SMPS in `05_Schematic:13`; `QA-05` Crossref pagination/metadata across `02`/`03`/`04a`/`04b`/`04d`; `QA-06` stale `02` line refs in `04a`/`04b`). Fixed all 6 and mirrored `02 -> 03`. |
| **Iteration 2** | `FAIL` | Verified `QA-01`–`QA-04` fixed; flagged remaining `04a:414` `line 642` (`QA-06`), `Dizdar et al. (2022)` altered title (`QA-07`), `Nur'Aden et al. (2025)` author/conference mismatch in `02`/`03` (`QA-08`), and `Node2_HMI_Gateway` typo in `05a:17` (`QA-09`). Fixed all 4 and mirrored `02 -> 03`. |
| **Iteration 3** | `FAIL` | Verified `QA-06`–`QA-09` fixed; flagged `05b:60, 158` `SLYY192` vs. `SBAS444E` attribution (`QA-10`) and stale metadata in `repository_map.md` / `09_Panel_QA_Audit_Summary.md` (`QA-11`). Fixed both. |
| **Iteration 4** | `FAIL` | Verified `QA-10` and `QA-11` (`repository_map.md`) fixed; flagged truncated 48-char SHA-256 / `96a11a5` byte-count mismatch (`QA-12`) and `98` vs. `99` ref count / `02:421` vs. `02:484` (`QA-13`) in `09_Panel_QA_Audit_Summary.md`. Fixed both. |
| **Iteration 5** | **`PASS`** | Confirmed `QA-12` and `QA-13` fixed, exact `git status --short` scope (`13 M` + `1 ??` prior to creating this report, `0` code edits), exact `02 == 03` SHA-256 parity (`223a5e06eefe8c314ef9f52adda98ae38fec2d4a50d1596b0adc948ff615e5f6`), `96a11a5` baseline parity (`3570748e697e19913799bfbbb78d806ad50ae92e4570b2bf82b621a01a88cede`), `0` emojis, and `0` regressions. |
