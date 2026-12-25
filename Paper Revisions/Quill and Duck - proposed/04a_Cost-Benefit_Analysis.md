**COST-BENEFIT ANALYSIS**

**Project Name:** Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement

**Prepared By:** Eggsfert Research Team — University of Caloocan City – Computer Studies Department (UCC-CSD) / Barangay 173, North Caloocan

**Date:** September 17, 2026 *(Updated November 2026 — Governing DualNode v1 Financial Contract)*

---

**1. Executive Summary**

This Cost-Benefit Analysis evaluates **Eggsfert**, an Internet of Things (IoT) smart reactor that converts waste chicken eggshells into water-soluble calcium acetate (WCA) liquid fertilizer while estimating product concentration. All figures adopt the governing **DualNode** (ESP32-S3-N16R8) v1 hardware baseline, constant August 2026 Philippine pesos (PHP, ₱), and a ₱0.00 Year-5 terminal salvage value.

The analysis separates **two ledgers** because research and deployment serve different purposes. **Ledger 1** covers non-recurring prototype construction, calibration, laboratory titration, and a tomato seedling test. **Ledger 2** evaluates a deployed barangay unit across two lenses: a five-year Economic Appraisal at the 10% National Economic and Development Authority Investment Coordination Committee (NEDA ICC, 2016) social discount rate, and a Barangay 173 Fiscal Cash-Flow model.

**Ledger 1 — research phase.** Total project cost is **₱32,831.75**, leaving a **₱30,331.75** net cash requirement after deducting **₱2,500.00** in university laboratory glassware provided in kind. Adopting DualNode hardware, 40 discrete-carboy research batches, and Objective 5 titrations is funded through **₱32,500.00** in planned funding, including a **₱4,500.00** student group top-up and a ₱3,000.00 barangay counterpart that has verbal support only. The research phase closes with **₱2,168.25** in unallocated cash headroom and **₱1,514.93** in uncommitted contingency (₱3,683.18 combined buffer), requiring no external financing. If the barangay counterpart is not released, planned cash is ₱831.75 short of the net requirement.

**Ledger 2 — deployed unit.** Replicable capital expenditure (CAPEX) is **₱14,588.00**. At 24 batches/yr, and if essentially all of the shell reacts and all output replaces purchased product, a unit generates **₱23,526.24/yr** in gross displaced foliar value against **₱14,470.67/yr** in economic operating expenditure (OPEX; **₱11,073.17/yr** cash Maintenance and Other Operating Expenses [MOOE]), yielding **₱9,055.57/yr** in net economic benefit. Over five years (TCO **₱87,361.33**), the Economic DCF returns **₱19,424.19** NPV, **55%** IRR (54.63% exact), **19.3 months** simple payback (**22.2 months** discounted), and **1.28** discounted BCR (**1.35** undiscounted). Separately, Barangay 173 Fiscal Cash NPV is **-₱56,879.56** at zero cash revenue.

**Boundary conditions.** The headline result is a conditional, maximum-yield case, not a forecast. It falls to **₱6,041.30** NPV at 85% shell conversion and to **-₱1,984.58** at 76%. If one garden's highest estimated demand (15,600 L/yr) limits use, NPV is **-₱40,832.16** at 24 batches or **-₱17,111.52** if batches are cut to 7.8 per year. No current buyer of the comparator product has been verified. Positive economic return also holds only when Eggsfert displaces premium nitrate-free foliar calcium (₱32–₱40/g Ca) rather than bulk calcium nitrate or manual do-it-yourself (DIY) WCA. Full sensitivity cases—including greenfield uninterruptible power supply (UPS) capitalization, monsoon dehydration, realistic 2.0–2.75 h/batch staffing, and the tiered value-retention (VR) deployment gates of a future full-season trial (**>= 54.9%** at 2.5 h/batch or **>= 56.3%** at 2.75 h/batch, both with a dehydrator; **>= 58.0%** full stack)—are detailed in Section 8.

---

**2. Objectives**

This Cost-Benefit Analysis evaluates whether building and deploying Eggsfert justifies its cost. Specifically, it aims to:

- State the 100%-itemized DualNode research-phase budget and reconcile it against the legacy proposal subtotal and student top-up cap.
- Quantify replicable unit CAPEX and itemized annual MOOE consumables (12-month pH probes, buffers, HDPE bottles, spares, MicroSD cards, and a 500 VA UPS reserve excluding bare AVRs).
- Value reactor output against a foliar comparator at an assumed price of ₱960/L, the maker's field-trial price (also testing ₱1,080–₱1,200/L listings), alongside calcium nitrate and manual DIY WCA counterfactuals.
- Bound conditional labor savings under current monitoring-only firmware controls (automatic actuation disabled pending commissioning sign-off), testing realistic 2.0–3.0 h/batch staffing and monsoon dehydration.
- Report both the **Financial Market-Price Shadow Valuation (10% NEDA ICC SDR)** and **Barangay 173 Fiscal Cash-Flow DCF** over Years 0–5 (payback, NPV, BCR, IRR across 8%–15%, and 12% VAT-stripped sensitivity).
- Define switching values, omitted-cost boundaries, and the Full Simultaneous Operational Stack frontier governing deployment after a future full-season trial.
- Distinguish non-cash economic shadow valuation from municipal fiscal cash outflows, gardener benefits, and regulatory compliance, documenting all substantive draft revisions.

---

**3. Basis, Scope, and Conventions**

**3.1 Why the Analysis Uses Two Ledgers and Two Appraisal Lenses**

The earliest draft charged Barangay 173 for atomic absorption spectroscopy (AAS), a tomato seedling test, and titration reagents. Those expenses satisfy **Objective 4** (30-batch ethylenediaminetetraacetic acid [EDTA] validation), **Objective 5** (n = 5 manual comparison), and **Objective 7** (four-week tomato seedling test) in Chapters 1–3; they do not recur when a working reactor is deployed.

Separating Ledger 1 (non-recurring research) from Ledger 2 (deployed unit) prevents research costs from distorting deployment economics. Within Ledger 2, separating the **Economic Appraisal** from the **Barangay 173 Fiscal Cash-Flow DCF** ensures non-cash shadow benefits never obscure actual local government unit (LGU) cash appropriations (Table 1).

**Table 1**

*Two-Ledger Separation and Dual Economic-versus-Fiscal Scope*

| Dimension | Ledger 1 — Research phase | Ledger 2 — Deployed unit (Economic & Fiscal) |
| --- | --- | --- |
| **Question answered** | What does it cost to build and prove the DualNode prototype? | What is the economic return vs. Barangay 173's net cash MOOE outlay? |
| **Who pays** | Research group ₱29,500.00 (incl. ₱4,500.00 top-up) + barangay ₱3,000.00 | Barangay 173 or adopting institution |
| **Cost** | ₱32,831.75 total; ₱30,331.75 net cash | ₱14,588.00 capital; ₱14,470.67/yr economic OPEX (₱11,073.17/yr cash MOOE) |
| **Includes** | Itemized DualNode hardware, calibration, EDTA validation, seedling test, 9 x 19 L feedstock, contingency | DualNode hardware (A1) + calibration (A2), full MOOE consumables/probe/spares/500 VA UPS reserve, Year-3 solenoid |
| **Excludes** | Nothing — full audited research budget | One-off research validation (A3), seedling test (A4), and research feedstock (A5) |
| **Return** | Working DualNode reactor, model tested against titration, and published dataset (all planned) | Economic: ₱9,055.57 net/yr, NPV ₱19,424.19; Fiscal (zero cash rev.): -₱56,879.56 NPV |
| **Horizon** | Single non-recurring program | Five years (Years 0–5), constant Aug 2026 ₱, ₱0.00 salvage, 10% SDR (8% & 15% tested) |

**3.2 Physical Basis of One Batch**

Every benefit figure in this analysis descends from the design case adopted in the Financial Feasibility Study (summarized in Table 2).

**Table 2**

*Physical and Stoichiometric Basis of One Eggsfert Batch and Annual Throughput*

| Parameter | Value | Basis |
| --- | --- | --- |
| **Vessel** | 5.0 L | Working volume 4.0 L with 20% freeboard for carbon dioxide (CO2) foaming |
| **Extractant** | 4.5% w/v commercial cane vinegar (*Suka ng Tubo*) | Food-grade and locally retailed; each carboy is titrated before use. Commercial vinegars vary: Rahouma (2025) titrated market samples in Tripoli, Libya, not Philippine cane vinegar. Silva et al. (2026) dissolved eggshell in commercial vinegar. Raiymbekov et al. (2024) studied organic-acid leaching of carbonates in phosphate ore, which is only an analogue for eggshell. Glacial, synthetic, industrial, and flavored vinegars are outside scope. |
| **Eggshell charged per batch** | 134.2 g dry waste chicken eggshell (primary baseline) | *Gallus gallus domesticus*, white or brown varieties treated identically; ~22.2 eggs at 57.5 g (within the 56.77–66.20 g genotype and hen-age range reported by Wegner et al., 2026) with a 10.5% shell fraction. Clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells are architecturally supported as supplementary profiles in the server and IoT algorithms (pending multi-species empirical validation), subject to lot-dependent purity (assumed 75%–94% CaCO3) and mass adjustment (e.g., 140.1 g at 91% purity). Salted duck eggs (*itlog na maalat*), pidan, tissue-contaminated *balut* shells, and non-eggshell carbonates (bone, clam, oyster shell) are strictly excluded. |
| **Eggshell purity** | 95% calcium carbonate (chicken baseline) | Design assumption, slightly above the ~94% CaCO3 characterized by Kalaycı et al. (2025) alongside ~1% MgCO3, 1% Ca3(PO4)2, and 4% organic matter. Comparative poultry studies confirm inter-species and hen-age shell differences across chicken, quail, and duck (Kalaycı et al., 2025; Kalbarczyk et al., 2022; Zhang et al., 2022), requiring lot-specific assay rather than a universal purity default (with lower-purity duck lots modeled down to a 75% CaCO3 sensitivity floor in Section 9.2). |
| **Conversion (maximum-yield case)** | About 100% of the shell, equal to 85% of 4.0 L acid capacity | 0.85 x 60.0649 g = 51.0552 g Ca, which is not an 85% shell conversion. For comparison, Menglieva et al. (2024) isolated 76% from quail shell (see also calcium acetate synthesis in Farasat Memar & Manteghian, 2024). The design figure corresponds to ~100% stoichiometric conversion of the 134.2 g shell charge at 95% purity (51.0515 g Ca, leaving 27.01 g unreacted acetic acid = 15.01% of initial 180.00 g acid, or 17.66% stoichiometric excess). Shell conversion (X(B)) and acid conversion (X(A)) are tracked separately on the limiting-reagent basis. |
| **Elemental calcium yielded** | 51.06 g per batch | Design case (51.0552 g unrounded) |
| **Concentrate strength** | 12.76 g Ca per liter | 51.0552 g in 4.0 L |
| **Ready-to-use spray per batch** | 2,000 L nominal (2,004 L exact) | At the 1:500 field dilution (1 part concentrate + 500 parts water, dilution factor D = 501) |
| **Batches per year, deployed** | 24 | Two per month, base case |
| **Eggshell consumed per year** | 3.22 kg | 134.2 g x 24 batches = 3.2208 kg |
| **Calcium produced per year** | 1,225.32 g | 51.0552 g x 24 batches (1,225.3248 g exact) |

*Note.* Per-batch calcium prints as 51.06 g; annual totals use the unrounded 85%-acid-capacity figure of 51.0552 g (1,225.3248 g/yr, printed 1,225.32 g), which differs by 0.0037 g/batch from the shell-limited basis (51.0515 g) in Section 9.2. Nominal spray volume is 2,000 L/batch (48,000 L/yr) versus 2,004 L/batch exact at D = 501 (48,096 L/yr).

**3.3 Valuation Conventions**

Table 3 establishes the valuation, discounting, replacement, labor, and deployment-gate conventions governing Ledger 2.

**Table 3**

*Valuation, Discounting, Price-Base, and Salvage Conventions*

| Convention | Value adopted |
| --- | --- |
| **Appraisal horizon** | Five years (Years 0–5) for the deployed unit |
| **Price base and valuation lens** | Constant August 2026 PHP (₱) in real terms; **Financial Market-Price Shadow Valuation at 10% NEDA ICC SDR** (verified Metro Manila VAT-inclusive retail benchmarks without NEDA Shadow Exchange Rate [SERF = 1.20 on imported electronics] or Shadow Wage Rate [SWRF < 1.0 on volunteer labor] conversion factors, paired with 100% statutory NCR-28 minimum wage; **12% VAT-stripped sensitivity** tested in Table 25 as a uniform 1/1.12 approximation) |
| **Terminal salvage value** | **₱0.00 at Year 5** (conservative end-of-life convention; disposal cost assumed offset by power supply unit [PSU]/enclosure scrap) |
| **Discount rate** | 10% real social discount rate, set as the Philippine public-sector rate by NEDA ICC (2016). NEDA has since become the Department of Economy, Planning, and Development, and whether 10% is still the current rate was not confirmed; 8% and 15% are also tested in Section 7.4 |
| **Periodic and calendar replacements** | Solenoid valve (₱420.00) charged in Year 3; pH electrode (₱1,681.00) budgeted on a strictly **12-month calendar replacement schedule** (4 x ₱1,681.00 across Years 1–4, averaging ₱1,344.80/yr over 5 yr within the min(150 batches, 12–18 mo) probe specification) in fixed OPEX (removing batch-count double counting) and stress-tested as discrete Year 1–4 cash spikes in Section 8.4; 500 VA UPS (₱1,500.00, excluding bare AVRs) modeled as a 5-year replacement reserve (₱300.00/yr) assuming an existing municipal office UPS at Year 0, and tested as an upfront Year-0 greenfield CAPEX purchase in Section 8.4 |
| **Labor rate** | ₱755.00 per day, equal to ₱94.375/h (printed ₱94.38/h), under Wage Order No. NCR-28 (effective September 26, 2026, raising the non-agriculture minimum from ₱695.00 to ₱755.00/day; its recitals state that the earlier Wage Order No. NCR-27 was stopped by court orders and never took effect; Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026); included in Economic DCF (1.5 h/batch dry-season minimum benchmark vs. 2.0–2.75 h/batch realistic workload tested in Table 25), **excluded** in Barangay 173 Fiscal Cash-Flow DCF |
| **Feedstock cost** | ₱0.00 — waste eggshell is obtained without payment under the take-back partnership; collection and preparation are charged as imputed labor in the Economic DCF |
| **Value retention on output** | 60% base case (**unverified ex-ante threshold hypothesis**, not an empirical finding, pending a future full-season trial against boron-containing chelated NutriHydro; Objective 7 is a four-week seedling test and cannot measure it); 40% conservative and 80% optimistic in Section 8.1; 30%, manual DIY WCA, Ca(NO3)2 counterfactuals, and ₱1,080–₱1,200/L comparator bands tested in Sections 8.2 and 8.4, with a **tiered future-trial deployment gate** (>= 54.9% VR for 2.5 h/batch + dehydrator; >= 56.3% for 2.75 h/batch + dehydrator; >= 58.0% Full Simultaneous Operational Stack; 48.6% only if Objective 5 shows <= 1.5 h/batch dry-season labor) |
| **Software and licensing** | ₱0.00 in the research phase (free tiers); deployed unit carries ₱2,964.48/yr standalone backend allowance inside annual fixed cost |

**3.4 Reconciliation with the Approved Proposal**

The approved proposal published a ₱16,917.00 subtotal that omitted calibration, feedstock, contingency, and DualNode hardware. A full un-rescoped audit—adding commercial glassware (₱6,000.00), bundled external AAS (₱4,750.00), DualNode hardware, calibration, 40-batch carboy feedstock, and 10% contingency—reached ₱42,156.75.

Re-scoping then brought the budget to the locked DualNode Ledger 1 total of **₱32,831.75 gross (₱30,331.75 net cash)**. Key savings came from replacing external AAS with Patton-Reeder EDTA titration, borrowing ₱2,500.00 of university glassware, and reusing the reactor load cell and campus oven (Table 4).

**Table 4**

*Three-Stage Budget Transition from Approved Proposal to Locked DualNode Ledger 1 Total*

| Stage | Gross Total (₱) | Net Cash (₱) | What Changed at This Stage |
| --- | ---: | ---: | --- |
| **1. As published in the proposal** | 16,917.00 | 16,917.00 | Omitted calibration (A2), feedstock (A5), contingency (A7), in-kind glassware valuation, DualNode hardware, and Objective 5 runs |
| **2. Full un-rescoped audit peak** | 42,156.75 | 42,156.75 | Added DualNode A1 (₱12,246.00), A2 (₱2,342.00), cash reagent A3 (₱4,950.00) + commercial glassware (₱6,000.00) + bundled external AAS (₱4,750.00), A4 (₱2,470.00), 9 x 19 L A5 (₱5,566.32), plus 10% contingency (₱3,832.43) |
| **3. Re-scoped & locked Ledger 1 total** | **32,831.75** | **30,331.75** | Withdrew bundled AAS (-₱4,750.00) in favor of Patton-Reeder EDTA titration, replaced purchased glassware (₱6,000.00) with university loan (₱2,500.00 in-kind), retained all 40 research batches (30 Obj. 4 + 5 commissioning, with and without shell + 5 Obj. 5 manual) and 10% net-base contingency (₱2,757.43) |

All thirty paired validation batches required by Objective 4 and all five manual comparison batches required by Objective 5 survive the re-scope. Table 5 summarizes every revision across drafts.

**Table 5**

*Summary of Substantive Revisions Across Appraisal Editions*

| Element | Superseded Draft | Adopted Governing DualNode Revision | Source / Basis |
| --- | --- | --- | --- |
| Appraisal structure | Single mixed ledger charging research validation to barangay | Two separate ledgers (Ledger 1 research vs. Ledger 2 deployed) + separated Economic vs. Fiscal DCF | Section 3.1; Financial Feasibility Study Sec. 1 |
| Hardware baseline & A1–A5 itemization | SingleNode A1 = ₱9,746.00; unitemized sub-schedules with circular cross-attribution | Governing DualNode v1 (A1 = ₱12,246.00, 25 itemized lines; CAPEX = ₱14,588.00); 100% itemized A1–A5 | Section 4.1; Financial Feasibility Tables 2–4 |
| Research feedstock (A5) & funding cap | 35 batches pro-rated (₱4,557.00); ₱28,000.00 cap | 40 batches (35 auto + 5 Obj. 5 manual) in 9 x 19 L carboys (₱5,566.32; 8 x 19 L = ₱4,947.84 + 9th carboy) + ₱4,500.00 student top-up (₱32,500.00 planned) | Section 4.1–4.2; Chapters 1–3 Obj. 4–5 |
| Annual MOOE consumables | Unitemized ₱1,500/yr buffer; batch-count probe amortization | Itemized ₱4,944.80/yr consumables/maintenance (12-month ₱1,681 probes ₱1,344.80/yr over Yr 1–4, buffers ₱780/yr, 96 x 1 L HDPE bottles ₱1,920/yr, spares ₱400/yr, SD ₱200/yr, 500 VA UPS 5-year replacement reserve ₱300/yr) | Section 5.2; Financial Feasibility Table 8 |
| 6-unit cluster & Year-5 cell | Duplicated A2 6x; Year-5 cluster cell printed cumulative PV instead of Year-5 PV | Single shared A2 (₱75,818.00 CAPEX, co-located caveat); Year-5 Cluster PV fixed (₱42,940.33; sum ₱184,443.69); 288,000 L/yr absorption bounded | Section 7.3; Financial Feasibility Sec. 6 |
| Stress-test table & worst-case frontier | Missing PV(B)/PV(C) and IRR columns; omitted labor, dehydrator, VAT-stripped, Year-0 UPS, and reusable-jug rows | All columns completed plus labor (2.0–3.0 h/batch), monsoon dehydrator (<= 80 °C), 12% VAT-stripped, Year-0 UPS/kit, reusable-jug, **Full Simultaneous Operational Stack** (CAPEX ₱19,330.50, OPEX ₱16,133.88/yr, switching VR 57.95%), ₱1,080–₱1,200/L comparator bands, and tiered future-trial VR gate (>= 54.9% / >= 56.3% / >= 58.0%) | Section 8.4; Financial Feasibility Table 15 |

---

**4. Ledger 1 — Cost of the Research Phase**

**4.1 Fully Itemized Cost Schedule (A1–A7)**

Table 6 consolidates the 100%-itemized Ledger 1 schedule from the Financial Feasibility Study (Tables 2–4): DualNode hardware (A1, ₱12,246.00 across 25 BOM lines), calibration (A2, ₱2,342.00), EDTA analytical validation including Objective 5's 15 additional titrations (A3, ₱7,450.00), tomato seedling test (A4, ₱2,470.00), and discrete 19 L carboy feedstock (A5, 9 x 19 L = ₱5,566.32).

**Table 6**

*Governing DualNode v1 Ledger 1 Research-Phase Cost Schedule*

| Line | Itemized Content | Amount (₱) |
| --- | --- | ---: |
| **A1 Reactor hardware (DualNode v1)** | 2x ESP32-S3-DevKitC-1 N16R8 (₱1,190), 4.0-in ST7796S Serial Peripheral Interface (SPI) thin-film transistor (TFT) + FT6336 touch (₱1,950), 5 kg load cell + HX711 (₱205), PH-4502C + E201-BNC kit (₱2,078), ADS1115 external ADC + 2:1 divider & decoupling (₱260; pending external ADC integration—active bench reads the controller's onboard ADC input), DS18B20 (₱155), MicroSD + 8 GB card (₱265), 5840-31ZY crusher + L298N (₱534), agitator motor + PWM driver (₱750), INTLLAB peristaltic pump (₱435), 12 V normally closed (NC) solenoid (₱390) + manual bypass ball valve (₱240), 80-mesh filter (₱240), 4-ch relay (₱110), NC emergency-stop (E-stop) switch (₱220; hardware E-stop installation pending), 12 V 15 A switched-mode power supply (SMPS) + 2x LM2596 + flybacks (₱764), 5 L polypropylene (PP) conical vessel (₱185), silicone tubing (₱275), dual-node enclosure/grommets (₱920), Universal Asynchronous Receiver-Transmitter 1 (UART1)/star-ground wiring (₱780), fasteners (₱300) | 12,246.00 |
| **A2 Metrological calibration** | Traceable calibration mass set (₱1,450), reference pH 4.01/7.00/10.00 buffers + 3 M KCl (₱592), reference thermometer check (₱300) | 2,342.00 |
| **A3 Analytical validation** | EDTA 50 g (₱900), NaOH 500 g (₱530), Patton-Reeder (Chemical Abstracts Service [CAS] 3737-95-9) 25 g (₱900), CaCO3 250 g (₱900), distilled water 20 L (₱400), filter paper/funnels/blanks + Obj. 5 +15 titration vials (₱1,320), plus in-kind university glassware loan (₱2,500) | 7,450.00 |
| **A4 Tomato seedling test** | *Super Pope* tomato seeds (₱150), 50 planting bags (₱175), 30 L potting mix (₱450), NutriHydro CalBor Supreme 1 L control (₱1,080), 14-14-14 500 g (₱265), sprayer & pest control (₱350) | 2,470.00 |
| **A5 Reaction feedstock** | 8 x 19 L (152 L) discrete carboys for 35 automated runs (₱4,947.84, +₱390.62 packaging over ₱4,557.22 pro-rated) + 9th 19 L carboy (+₱618.48) covering Obj. 5 n = 5 manual runs (20 L, ₱651.03 pro-rated value) alongside Carboy #8's 12 L residual (11 L spill buffer); eggshell = ₱0.00 | 5,566.32 |
| **A6 Software, cloud, and publishing** | Open-source toolchain and free hosting tiers during research phase | 0.00 |
| **Subtotal (A1–A6)** | | **30,074.32** |
| **Less glassware provided in kind** | Burette, volumetric flasks, pipettes, and Erlenmeyer flasks loaned by university chemistry laboratory | (2,500.00) |
| **Net cash base** | | **27,574.32** |
| **A7 Contingency** | 10% of the net cash base of ₱27,574.32 | 2,757.43 |
| **TOTAL PROJECT COST (Gross)** | | **32,831.75** |
| **NET CASH REQUIREMENT** | **Total less the in-kind glassware** | **30,331.75** |

*Note.* Prices are verified Metro Manila retail as of August 2026. DualNode A1 (₱12,246.00) represents a +₱2,500.00 increase over the legacy SingleNode reference (₱9,746.00).

**4.2 Funding Reconciliation, Student Top-Up, and Headroom**

DualNode hardware (+₱2,500.00), Objective 5 runs and titrations (+₱918.48), and whole-carboy purchasing (+₱390.62 over pro-rated volume) lift the net cash requirement (₱30,331.75) above the original ₱28,000.00 cap by ₱2,331.75. Table 7 records the **₱4,500.00 student group top-up** (in total; the share per member is to be confirmed by the team) that restores positive cash headroom.

**Table 7**

*Ledger 1 Planned Funding Reconciliation and Cash Headroom*

| Source | Amount (₱) |
| --- | ---: |
| Research group base contribution | 25,000.00 |
| Student group top-up (total, DualNode & Obj. 5 reconciliation) | 4,500.00 |
| Barangay counterpart contribution (verbal support only) | 3,000.00 |
| **Total reconciled planned funding** | **32,500.00** |
| Less net cash requirement | (30,331.75) |
| **Unallocated cash headroom** | **2,168.25** |

No external financing, loan, or unverified grant is required at any point in the research phase.

**4.3 Contingency and Its First Committed Call**

The ₱2,757.43 contingency carries one committed drawdown of ₱1,242.50 for the feedstock collection and solar-drying kit: four 10 L pails, one 20 L transport pail, labels, two covered mesh trays, liners, and a logbook. The calibrated reactor load cell (A2) and campus drying oven eliminate separate scale and oven purchases.

After this call, **₱1,514.93 of uncommitted contingency remains** (5.49% of net base). Combined with ₱2,168.25 in cash headroom, the research phase holds **₱3,683.18** in liquid buffer.

**4.4 What Ledger 1 Returns**

Ledger 1 is not appraised for cash return. Its deliverables are a working DualNode reactor whose capital cost enters Ledger 2, a soft-sensor model tested against Patton-Reeder EDTA titration across 30 automated batches (Objective 4) and 5 manual comparisons (Objective 5), a four-week, 50-pot tomato seedling test (Objective 7), and an open CC BY 4.0 dataset.

All Ledger 2 valuations assume Phase-2 soft-sensor and firmware commissioning completes during Ledger 1 prior to barangay turnover. This includes external ADS1115 ADC integration, calibrated sensor slopes and offsets, live evaporation-corrected kinetics estimation, runtime pH calibration and record completion, non-volatile batch/sample sequencing, and power-loss state recovery.

---

**5. Ledger 2 — Cost of a Deployed Unit**

**5.1 Capital Cost**

Table 8 states the replicable Year-0 unit capital cost carried forward from Ledger 1.

**Table 8**

*Ledger 2 Replicable DualNode Unit Capital Expenditure (Year 0)*

| Component | Amount (₱) |
| --- | ---: |
| A1 Reactor hardware (DualNode ESP32-S3-N16R8 governing v1 baseline) | 12,246.00 |
| A2 Metrological calibration (traceable weights, reference buffers, verification) | 2,342.00 |
| **Replicable unit capital cost (CAPEX)** | **14,588.00** |

Nothing else in Ledger 1 recurs for a deployed unit. Section 8.4 (Table 25) tests adding the collection kit (₱15,830.50), Year-0 500 VA UPS purchase (₱16,088.00; ₱17,330.50 with kit), monsoon dehydrator (₱17,088.00), and the upper DualNode bound (₱15,588.00).

**5.2 Operating Cost and Reconciled MOOE Consumables**

Variable batch costs (Table 9) cover cane vinegar, active plus 29 h DualNode standby electricity (the stirred literature duration; an unstirred batch of 168 h would add about ₱7.19 per batch and lower NPV to ₱18,770.41), pH buffers, and four 1 L child-capped HDPE bottles with labels, plus imputed labor in the Economic DCF. The base case models 24 batches/yr at a 1.5 h/batch dry-season minimum labor benchmark (1.0 h attendance + 0.5 h prep).

Because the Operational Feasibility Study budgets **2.0–2.75 h/batch** for realistic volunteer staffing (including 15–20 min post-batch clean-in-place [CIP] cleanup) while automatic physical actuation remains disabled pending safety and commissioning sign-off, Table 25 stress-tests 2.0–3.0 h/batch.

Fixed annual costs (Table 10) budget standalone cloud hosting, mechanical spares, annual MicroSD cards, and a **12-month calendar pH-probe replacement schedule** (4 x ₱1,681.00 across Years 1–4, averaging ₱1,344.80/yr). A 500 VA UPS replacement reserve (₱300.00/yr; bare AVRs excluded) assumes an existing municipal office UPS at Year 0, while greenfield Year-0 purchase (CAPEX ₱16,088.00, Cash MOOE ₱10,773.17/yr) is tested in Section 7.2 and Table 25.

**Table 9**

*Variable Operating Cost per Batch (DualNode v1 Baseline)*

| Component | Basis | Amount (₱) |
| --- | --- | ---: |
| Cane vinegar | 4.0 L at ₱32.5516/L (₱618.48 per 19 L carboy; ₱130.2063 exact) | 130.21 |
| Waste eggshell | 134.2 g, obtained free under take-back partnership | 0.00 |
| Electricity (active + 29 h standby) | 0.0083 kWh active (₱0.1223) + 29 h DualNode standby (~3.51 W unbenchmarked planning estimate pending wattmeter verification = 0.1018 kWh -> ₱1.5000; 10 W standby sensitivity = ~₱4.27/batch standby [₱4.39/batch total], +₱66.52/yr, -₱252.17 5-yr NPV) at Manila Electric Company (Meralco) August 2026 residential rate (~₱14.73/kWh; 0.0083 x 14.73 + 1.5000 = ₱1.622259 unrounded) | 1.62 |
| pH buffers, 3 M KCl, & distilled rinse | pH 4.01/7.00/10.00 cups, storage solution & rinse (₱780.00/yr at 24 batches) | 32.50 |
| Packaging (4 x 1 L HDPE + labels) | 4 x ₱18.00 child-capped opaque HDPE bottles + 4 x ₱2.00 labels (₱1,920.00/yr at 24 batches) | 80.00 |
| *Cash variable cost per batch* | *Excludes imputed labor (₱244.3286 exact; matches printed cash sum)* | *244.33* |
| Operator attendance | 1.0 h dry-season minimum benchmark at ₱94.375/h (printed ₱94.38, Wage Order No. NCR-28 [RTWPB-NCR, 2026]; realistic 1.0–1.25 h incl. CIP tested in Table 25) | 94.38 |
| Feedstock collection and preparation | 0.5 h dry-season minimum benchmark at ₱94.375/h (printed ₱47.19, RTWPB-NCR, 2026; realistic 1.0–1.5 h tested in Table 25) | 47.19 |
| **Total variable cost per batch (Economic)** | **Unrounded exact: ₱385.8911** | **385.89** |

*Note.* Printed Table 9 line items sum to ₱385.90 rather than ₱385.89 (₱385.8911 unrounded) due to half-centavo rounding on imputed labor (₱94.3750 + ₱47.1875 = ₱141.5625). Under the zero-tolerance chlorine gas (Cl2) ban, sodium hypochlorite (NaOCl) bleach is excluded from all BOMs; sanitization uses boiling water and air-drying only.

Barangay facility overheads for mandatory personal protective equipment (PPE: splash goggles, N95 masks, nitrile gloves), boiling-water energy, and CIP rinse water fall outside Table 9. An illustrative ₱15–₱35/batch sensitivity (₱360–₱840/yr, -₱1,364.68 to -₱3,184.26 five-year PV) keeps Base NPV positive (₱18,059.50–₱16,239.92) but compresses the ₱3,048.27 Full Simultaneous Operational Stack NPV to ₱1,683.58 to -₱136.00 unless absorbed by LGU facility lines.

**Table 10**

*Annual Fixed Operating Cost and Total Annual OPEX at 24 Batches/Year (Economic vs. Cash MOOE)*

| Component | Basis / Itemization | Annual (₱/yr) |
| --- | --- | ---: |
| Backend and data services | Starter virtual machine (VM) & database allocation: managed PostgreSQL database, FastAPI cloud worker with Transport Layer Security (TLS) hosting, and push notification relay (₱247.04/mo) | 2,964.48 |
| pH probe calendar replacement (12-month schedule) | 4 probes x ₱1,681.00 replaced annually in Years 1–4 over 5 yr (min(150 batches, 12–18 mo) spec; a 15–18 mo cycle uses 3 probes) | 1,344.80 |
| Mechanical spares & neutralization | 4x6 mm silicone tubing (₱180), 80-mesh gaskets (₱120), NaHCO3/lime (₱100) | 400.00 |
| MicroSD card replacement | 1 x 8 GB Class 10 card per year | 200.00 |
| 500 VA UPS 5-year replacement reserve | Base model (₱1,500.00 unit / 5 yr, assuming existing municipal office UPS; bare AVRs excluded); greenfield Year-0 purchase raises CAPEX to ₱16,088.00 with ₱0/yr MOOE reserve (Table 25) | 300.00 |
| **Total annual fixed cost (1 unit)** | **Cloud (₱2,964.48) + fixed hardware/probe maintenance (₱2,244.80)** | **5,209.28** |
| Variable cash (24 batches x ₱244.3286) | Vinegar (₱3,124.95) + elec. (₱38.93, from 24 x ₱1.622259) + buffers (₱780.00) + 96 HDPE/labels (₱1,920.00) | 5,863.89 |
| **Total Annual Cash MOOE (24 batches/yr)** | **Out-of-pocket municipal cash (excludes imputed labor)** | **11,073.17** |
| Imputed labor (24 batches x ₱141.5625) | 36.0 h/yr dry-season benchmark (1.5 h/batch at ₱94.375/h, Wage Order No. NCR-28 [RTWPB-NCR, 2026]; 2.0–3.0 h/batch tested in Table 25) | 3,397.50 |
| **Total Annual Economic OPEX (24 batches/yr)** | **Unrounded exact: ₱14,470.6658** | **14,470.67** |

*Note on Non-Cloud Consumables:* Batch-scaled buffers (₱780.00/yr) and 96 x 1 L HDPE bottles/labels (₱1,920.00/yr) plus fixed probes (₱1,344.80/yr), spares (₱400.00/yr), SD cards (₱200.00/yr), and UPS reserve (₱300.00/yr) total **₱4,944.80/yr**, superseding the prior unitemized ₱1,500.00/yr allowance. Barangay PPE and boiling-water/CIP utility sensitivity (~₱360–₱840/yr) is disclosed in Table 9 and Table 26.

**5.3 Five-Year Total Cost of Ownership**

Table 11 itemizes the five-year total cost of ownership across all 120 base-case batches.

**Table 11**

*Five-Year Total Cost of Ownership (Single DualNode Unit, 120 Batches)*

| Component | Basis | Amount (₱) | Share |
| --- | --- | ---: | ---: |
| Capital cost (A1 + A2) | Year 0 DualNode reactor + calibration | 14,588.00 | 16.70% |
| Cane vinegar | 120 batches over five years | 15,624.76 | 17.89% |
| Electricity (active + 29 h standby) | 120 x ₱1.622259 exact (₱194.68 using rounded ₱1.6223) | 194.67 | 0.22% |
| pH buffers, 3 M KCl, & distilled rinse | 120 x ₱32.50 (₱780.00/yr x 5) | 3,900.00 | 4.46% |
| Packaging (480 x 1 L HDPE + labels) | 120 x ₱80.00 (₱1,920.00/yr x 5) | 9,600.00 | 10.99% |
| pH probe calendar replacements | 4 x ₱1,681.00 over 5 yr (₱1,344.80/yr x 5, 12-mo Yr 1–4 schedule) | 6,724.00 | 7.70% |
| Solenoid valve replacement | Year 3 (conservative upper-bound allowance within ₱350–₱427 retail band; ₱390.00 in A1) | 420.00 | 0.48% |
| Mechanical spares, SD cards & 500 VA UPS reserve | ₱900.00/yr x 5 (base reserve; greenfield Year-0 UPS shift in Table 25) | 4,500.00 | 5.15% |
| Backend and data services | Standalone unit, ₱2,964.48/yr x 5 | 14,822.40 | 16.97% |
| Labor (imputed) | 120 x 1.5 h x ₱94.375/h (dry-season minimum benchmark) | 16,987.50 | 19.45% |
| **Five-year total cost of ownership (TCO)** | **Matches CAPEX + 5 x OPEX + Year-3 solenoid identically** | **87,361.33** | **100.00%** |
| **Cost per gram of calcium** | **Over 6,126.62 g Ca produced in five years** | **₱14.26** | |

*Note.* Individual component shares round to 100.01% (16.70 + 17.89 + 0.22 + 4.46 + 10.99 + 7.70 + 0.48 + 5.15 + 16.97 + 19.45) due to two-decimal rounding against the exact 100.00% total.

**5.4 Unit Cost of Output**

Table 12 normalizes these unit costs per gram of elemental calcium and per liter of ready-to-use spray.

**Table 12**

*Normalized Unit Cost of Output (DualNode v1 Base Case)*

| Measure | Value | Basis |
| --- | ---: | --- |
| **Cash variable cost per liter of ready-to-use spray (1:500)** | ₱0.1222 / **₱0.1219** | ₱244.33 cash variable cost per batch over 2,000 L nominal (₱0.1222/L) vs. **2,004 L exact (D = 501, ₱0.1219/L)**; full variable ₱0.1929/L nominal vs. **₱0.1926/L exact**; 5-yr TCO ₱0.3640/L nominal vs. **₱0.3633/L exact**; annual cash MOOE ₱0.2307/L (48,000 L/yr) vs. **₱0.2302/L (48,096 L/yr)** |
| **Fully loaded TCO per gram of calcium** | ₱14.26 | Five-year TCO (₱87,361.33) over 6,126.62 g Ca (₱7.56/g variable; ₱4.79/g cash) |
| **Commercial comparator cost per gram of calcium** | ₱32.00 | NutriHydro NH Bio CalBor Supreme, low end of the listed prices (₱960.00/L at an assumed 3.0% w/v Ca; the maker's page lists ₱960 as a field-trial price) |

---

**6. Benefit Analysis and Return on Investment**

**6.1 Basis of Valuation**

Output is valued against a foliar comparator at an assumed ₱960/L (August 2026; the maker's field-trial price, with the ordinary price still to be confirmed) with a VR discount because unformulated WCA is not a perfect substitute for a branded chelate. Evidence on calcium sprays is mixed: Wu et al. (2025) reported better tomato yield and quality, while Karlsons et al. (2023) found no gain in fruit calcium or yield and no prevention of blossom-end rot. A South Cotabato field trial reported less blossom-end rot with eggshell treatments (Laborte & Hitalia, 2025). Calcium acetate from this process has not been tested, so the comparator price measures what a buyer pays, not a proven crop benefit. Table 13 lists the comparator benchmarks.

**Table 13**

*Commercial and DIY Calcium Comparator Benchmarks (August 2026 Metro Manila Prices)*

| Comparator | Price and Strength | Cost per Gram of Ca |
| --- | --- | ---: |
| **NutriHydro NH Bio CalBor Supreme (adopted foliar comparator)** | ₱960.00/L at an assumed 3.0% w/v chelated calcium, or 30 g Ca/L (label basis to be checked; the maker's page gives 2.85% and lists ₱960 as a field-trial price, so the ordinary price must be confirmed); other listings run up to ₱1,200/L (Chapters 1–3 Table 3.4.1 records ₱1,080.00/L = ₱36.00/g Ca for research pack) | **₱32.00** (band ₱32.00–₱40.00; ₱28.07 to ₱33.68 at ₱960/L if the label strength is 2.85%, see Table 25) |
| **Manual DIY WCA (home/barangay recipe)** | ₱130.21/batch vinegar only; ₱413.33/batch incl. 3.0 h NCR-28 labor (₱283.13), without measured concentration | **₱2.55** (acid only) / **₱8.10** (labor-incl.) |
| **Calcium nitrate (Ca(NO3)2), water soluble** | ₱12,000–₱22,000 per 50 kg specialty greenhouse-grade soluble bag (19% Ca; ₱240–₱440/kg); ₱120 per 1 kg split-lot retail garden repack (commodity prills) | **₱1.26–₱2.32** (**₱0.63** repack) |
| **Commercial eggshell powder** | ₱475 per 2 kg at 37.5% Ca (insoluble solid soil amendment) | **₱0.63** |

The adopted comparator is NutriHydro NH Bio CalBor Supreme (₱32.00/g Ca). A **60% ex-ante VR factor** (₱19.20/g Ca) is applied strictly as an unverified threshold hypothesis, not an empirical finding. VR here means the share of the commercial price of the calcium that users really save, so it depends on both crop response and purchases avoided. A crop trial alone gives a crop-response ratio. Using that ratio as VR assumes that gardeners cut their purchases in the same proportion, which needs its own evidence. For example, a 60% crop response with 78% of the output replacing purchases gives a VR of about 47%. Eggsfert WCA (pH >= 5.20 release floor / pHeq ~ 5.51 vs. the pH 7.2–8.2 benchmark for 5% w/v calcium acetate in British Pharmacopoeia Commission, 2025) contains neither the boron nor chelation present in NutriHydro and carries no commercial registration.

Because switching margins are narrow (**46.9% VR** base; **48.6%** hardware/probe/kit stack; **54.8%** for 2.5 h/batch + dehydrator; **56.3%** for 2.75 h/batch + dehydrator; **57.95%** Full Simultaneous Operational Stack), a future full-season trial would govern a **tiered Go/No-Go Deployment Gate**: with monsoon dehydration, **VR >= 54.9%** at 2.5 h/batch or **VR >= 56.3%** at 2.75 h/batch, and **VR >= 58.0%** under the Full Stack (48.6% applies only if Objective 5 shows <= 1.5 h/batch dry-season labor). The gate that applies follows the labor time measured in Objective 5 and the equipment used, gates are rounded up from the break-even points, and a gate is met only if the unrounded NPV is zero or higher. Section 8.2 and Table 25 test lower VR, DIY WCA, calcium nitrate, ₱1,080–₱1,200/L comparator bands, and 12% VAT stripping.

**6.2 Displaced Fertilizer Benefit**

Table 14 computes the annual displaced foliar fertilizer benefit under the 24-batch base case.

**Table 14**

*Annual Displaced Foliar Fertilizer Valuation (Base Case: 24 Batches/Year, 60% Target VR)*

| Parameter | Value | Calculation |
| --- | ---: | --- |
| Eggshell charged per batch | 134.2 g | Design case, Section 3.2 |
| Calcium yielded per batch | 51.06 g | 51.0552 g unrounded (maximum-yield case: ~100% shell conversion, 85% acid capacity) |
| Batches per year | 24 | Two per month |
| Calcium produced per year | 1,225.32 g | 51.0552 g x 24 = 1,225.3248 g |
| Commercial value of calcium | ₱32.00/g | NutriHydro NH Bio CalBor Supreme (assumed; ₱960/L field-trial price at 30 g Ca/L) |
| Value retention | 60% | Unverified *ex-ante* threshold hypothesis pending a future full-season trial (tiered gate >= 54.9% / >= 56.3% / >= 58.0%, by labor and equipment; 48.6% only if <= 1.5 h/batch) |
| Effective value | ₱19.20/g | 60% of ₱32.00 |
| **Annual displaced fertilizer benefit** | **₱23,526.24** | 0.85 x 60.064944 g x 24 x ₱19.20 (₱23,526.2372 exact; 1,225.3248 g x ₱19.20 = ₱23,526.2362 if truncated at 4 decimals) |

**6.3 Labor Displacement Benefit (Conditional; Excluded from Base-Case NPV)**

The reaction took roughly 29 hours when stirred at 1,000 rpm (Silva et al., 2026); the duration in the unstirred Eggsfert vessel has not been measured. Performed manually as a visual-endpoint process, it is estimated to require ~3.0 hours of attendance per batch (₱283.13/batch exact at ₱94.375/h), whereas automated monitoring is designed to reduce active attendance to 1.0 hour (₱94.38/batch dry-season minimum benchmark), saving 2.0 hours/batch (₱188.75/batch exact, or **₱4,530.00/yr** at 24 batches; ₱4,530.24/yr using rounded ₱94.38/h). Table 15 summarizes this conditional labor-displacement estimate.

**Table 15**

*Conditional Labor-Displacement Estimate (Excluded from Base-Case DCF)*

| Parameter | Value |
| --- | ---: |
| Manual attendance per batch (estimated) | 3.0 h, equal to ₱283.13 (₱283.125 exact) |
| Eggsfert attendance per batch (dry-season benchmark) | 1.0 h, equal to ₱94.38 (₱94.375 exact; excludes 0.5 h prep and 15–20 min CIP) |
| Labor displaced per batch (conditional) | 2.0 h, equal to ₱188.75 (₱188.750 exact) |
| **Labor displaced per year at 24 batches (conditional)** | **₱4,530.00** (₱4,530.24 using rounded ₱94.38/h) |

*Mandatory scope qualifications:* First, this conditional benefit is **deliberately excluded** from Section 7 DCF (NPV = ₱19,424.19). Second, Objective 5 time-motion trials have not yet executed, and the Operational Feasibility Study budgets **2.0–2.75 h/batch** for realistic volunteer workload (including 15–20 min CIP cleanup), tested across 2.0–3.0 h/batch in Table 25.

Third, under current monitoring-only firmware controls, automatic physical drain actuation remains disabled pending pre-deployment hardware, firmware, and empirical release gates. Required sign-offs include external ADS1115 ADC integration, load-cell span verification, venting and containment, crusher stall protection, latching NC emergency-stop hardware, DS18B20 temperature compensation, runtime calibration and record completion, non-volatile batch/sample sequencing, power-loss recovery, and full empirical validation (30-batch EDTA <= 10% MAPE, Objective 7 seedling test, future full-season trial, and multi-species testing).

**6.4 Return on Investment for Barangay 173 (Economic Value vs. Fiscal Cash Outlay)**

- **Shadow value vs. municipal cash flow:** If all output replaced purchased product, the unit would yield **₱23,526.24/yr** in shadow foliar value, but real treasury savings arise only if replacing prior commercial purchases. With zero verified baseline NutriHydro buyers, Barangay 173 incurs **₱11,073.17/yr** in recurring MOOE plus ₱14,588.00 Year-0 CAPEX (20% Development Fund) and ₱420.00 Year-3 solenoid, totaling **₱70,373.83** over five years (**-₱56,879.56** fiscal NPV at 10%).
- **Solid waste compliance:** Eggshell recovery supports Republic Act No. 9003 (2001) and MMDA Regulation No. 99-004 (1999), though direct tipping-fee savings are negligible (₱1.29/yr at ₱400/tonne; ₱64.42/yr at ₱20/kg).
- **Fertilizer registration:** Organic-input oversight under Republic Act No. 10068 (2010) sits with DA-BAFS, while non-exempt fertilizers fall under FPA rules (Presidential Decree No. 1144, 1977). Because the team has not confirmed any authorization of WCA as an organic input, Eggsfert makes no organic claim and confines thesis output to the Objective 7 seedling test. Section 9 of PD No. 1144 covers both the manufacture and the use of unregistered fertilizer, and how it applies to small internal research has not been confirmed with the FPA. Under the course requirements and the adviser's guidance, the supervised test relies on recorded expert consultation and does not wait for a permit; public distribution requires FPA/DA-BAFS clearance.
- **Data-privacy custody:** Under the Data Privacy Act of 2012 (Republic Act No. 10173, 2012), coded BRG-Gxx records stay with the Research Lead during validation and are purged or anonymized at graduation. Post-thesis DPO custody transfers to the Barangay 173 Secretary (or Caloocan LGU DPO) under written consent and a council MOA.
- **Verified records & food security:** On-device and cloud logs document input mass, yield, and concentration. A crop benefit in community gardens is not claimed, because the evidence for calcium sprays is mixed (Karlsons et al., 2023; Wu et al., 2025) and this product is untested.

**6.5 Return on Investment for the Gardener**

The gardener receives liquid calcium fertilizer with a stated calcium concentration at no cost—assuming Phase-2 soft-sensor commissioning (Section 4.4) completes before turnover—paired with a batch-matched dilution ratio (the fixed 1:500 recipe for a titrated batch, or a calculated dose with a 15% safety margin for an estimated batch, per Chapters 1–3, Section 1.4.1). Each batch dilutes to 2,000 L nominal (2,004 L exact at the untested 1:500 working dilution, D = 501) of ready-to-use spray, reducing the dosing guesswork of unmeasured home vinegar extracts.

**6.6 Intangible Benefits**

Table 16 summarizes the non-monetized institutional and qualitative benefits.

**Table 16**

*Qualitative and Institutional Benefits*

| Benefit | Description | Impact |
| --- | --- | --- |
| **Waste diversion** | Recovers a putrescible commercial waste stream (regulatory/educational impact rather than tipping-fee cash) | High |
| **Process consistency** | Automated monitoring holds extraction conditions steady and removes unaided visual endpoint guesswork | High |
| **Measurement where there was none** | Provides an estimated calcium concentration with stated uncertainty for a product class normally shared unmeasured (Ledger 2 commercial/counterfactual comparison assumes ongoing Phase-2 soft-sensor wiring—external ADS1115 integration, calibrated sensor slopes/offsets, live evaporation-corrected kinetics estimation, runtime pH calibration/record completion, non-volatile batch/sample sequencing, and power-loss state recovery—completes during Ledger 1 prior to barangay turnover) | High |
| **Research value** | Generates paired soft-sensor and Patton-Reeder EDTA titration data on eggshell calcium extraction | High |
| **Educational value** | Serves as a working teaching platform for reaction kinetics, instrumentation, and embedded control | High |
| **Institutional capability** | Leaves the barangay with auditable batch records for city, Department of the Interior and Local Government (DILG), and Department of Environment and Natural Resources (DENR) reporting | Medium to high |
| **Replication potential** | Establishes a unit cost and operating envelope for multi-unit municipal/school clusters | Medium to high |

---

**7. Cost-Benefit Comparison**

**7.1 Ledger 1 — The Affordability Test**

Table 17 summarizes the Ledger 1 affordability test.

**Table 17**

*Ledger 1 Affordability Summary (Governing DualNode v1)*

| Test | Result |
| --- | ---: |
| Total project cost (Gross) | ₱32,831.75 |
| Net cash requirement | ₱30,331.75 |
| Planned funding (₱25,000.00 base + ₱4,500.00 student top-up + ₱3,000.00 barangay, verbal support only) | ₱32,500.00 |
| **Unallocated cash headroom** | **₱2,168.25** (+ ₱1,514.93 uncommitted contingency = ₱3,683.18 combined buffer) |
| External financing required | None |
| **Verdict** | **Affordable if all planned funding is released; ₱831.75 short without the barangay counterpart** |

**7.2 Ledger 2 — The Investment Test (Base-Case Economic vs. Fiscal Summary)**

Table 18 compares the base-case single-unit Economic Appraisal directly against the Barangay 173 Fiscal Cash-Flow DCF.

**Table 18**

*Ledger 2 Base-Case Summary (Single DualNode Unit, 24 Batches/Year, 10% Discount Rate)*

| Measure | Financial Market-Price Shadow Valuation (10% SDR) | Barangay 173 Fiscal Cash DCF (Zero Cash Rev.) |
| --- | --- | --- |
| Capital cost (Year 0, A1 + A2) | ₱14,588.00 | ₱14,588.00 (20% Development Fund [DF] eligible) |
| Annual gross benefit / cash revenue | ₱23,526.24 (shadow foliar value; unverified 60% VR) | ₱0.00 (unless replacing prior foliar cash spend) |
| Annual operating cost (OPEX / MOOE) | ₱14,470.67 (incl. ₱3,397.50 labor at 1.5 h/batch) | ₱11,073.17 (cash MOOE only; excludes labor) |
| Annual net cash flow (Years 1–2, 4–5) | ₱9,055.57 | (₱11,073.17) |
| Five-year cumulative cost / TCO | ₱87,361.33 (₱14.26/g Ca) | ₱70,373.83 (₱14,588.00 DF + ₱55,785.83 MOOE) |
| **Payback period (Simple / Discounted)** | **19.3 mo / 22.2 mo** | **Not achieved (requires 63.78% / ₱15,004.69/yr avoided spend)** |
| **Five-year NPV (10%)** | **₱19,424.19** | **(₱56,879.56)** |
| **Benefit-cost ratio (PV(B) / PV(C) / Undisc.)** | **1.28 / 1.35** (₱89,182.95 / ₱69,758.76) | **0.00** (at zero cash revenue) |
| **Internal rate of return (IRR)** | **55%** (54.63% exact) | Undefined (all cash flows are negative) |
| **Operating break-even** | **8.8 batches/yr** (8.76 exact) | n/a without cash revenue |

*Year-0 Hardware Timing Note:* Base CAPEX (₱14,588.00) assumes an existing municipal 500 VA UPS (never a bare AVR) with a ₱300.00/yr reserve. Greenfield Year-0 UPS purchase (₱1,500.00) raises CAPEX to **₱16,088.00**, lowers Cash MOOE to **₱10,773.17/yr** (Economic OPEX **₱14,170.67/yr**), and shifts both NPVs by -₱362.76 (Fiscal **-₱57,242.32**; Economic **₱19,061.43**, IRR **50.1%**). Adding the Year-0 collection kit (+₱1,242.50 -> CAPEX ₱17,330.50) yields Fiscal NPV **-₱58,484.82** and Economic NPV **₱17,818.93** (IRR **45.3%**, Table 25).

**7.3 Complete Year 0–5 DCF Schedule (Single-Unit Economic, Barangay Fiscal Cash, and Six-Unit Cluster)**

A single reactor is the research baseline. The illustrative six-unit cluster shares one cloud backend (₱494.08/unit/yr) and **one set of A2 calibration standards** (₱390.33/unit), cutting cluster CAPEX to ₱75,818.00 (₱12,636.33/unit), annual fixed cost to ₱2,738.88/unit, annual economic OPEX to **₱12,000.27/unit** (₱72,001.59/yr cluster), and five-year TCO to **₱73,057.66/unit** (₱438,345.97 cluster).

**Demand-Absorption and Distributed A2 Caveat (288,000 L/yr):** Six units yield **288,000 L/year nominal (288,576 L/year exact at D = 501)** of diluted spray, enough for roughly **5,500–11,000 mature tomato plants** at an assumed 0.5 to 1.0 L per plant per week (26 to 52 L per year). On the same assumption one barangay garden (~50–300 pots) absorbs only ~1,300–15,600 L/year, so a six-unit cluster could be absorbed only by a citywide cooperative or school network of about 19 of the largest or 222 of the smallest gardens. The same limit applies to one unit: it makes about 48,096 L/year, at least three times what one garden can use, and must replace purchases with 78.2% of its output (about 37,621 L/year) to break even.

Sharing one A2 kit (₱2,342.00) also assumes co-located or centrally rotated calibration. If six dispersed units each require their own A2 kit (+₱11,710.00 cluster CAPEX, +₱1,951.67/unit), cluster Economic NPV drops from ₱30,740.61/unit (₱184,443.69) to ₱28,788.95/unit (₱172,733.69).

Table 19 presents the complete Year 0–5 DCF schedules for the single unit, Barangay 173 fiscal cash flow, and the illustrative six-unit cluster.

**Table 19**

*Complete Year 0–5 DCF Schedule at 10% Discount Rate (Single-Unit Economic, Barangay 173 Fiscal Cash, and Six-Unit Cluster)*

| Year | 10% Disc. Factor (DF) | 1-Unit Econ. Net Cash Flow (CF, ₱) | 1-Unit Econ. PV (₱) | 1-Unit Econ. Cum. PV (₱) | Bgy 173 Fiscal Cash CF (₱) | Bgy 173 Fiscal PV (₱) | 6-Unit / Unit Econ. CF (₱) | 6-Unit / Unit Econ. PV (₱) | 6-Unit Cluster Total PV (₱) |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **0** | 1.0000 | (14,588.00) | (14,588.00) | (14,588.00) | (14,588.00) | (14,588.00) | (12,636.33) | (12,636.33) | (75,818.00) |
| **1** | 0.9091 | 9,055.57 | 8,232.34 | (6,355.66) | (11,073.17) | (10,066.51) | 11,525.97 | 10,478.16 | 62,868.94 |
| **2** | 0.8264 | 9,055.57 | 7,483.94 | 1,128.28 | (11,073.17) | (9,151.38) | 11,525.97 | 9,525.60 | 57,153.58 |
| **3** | 0.7513 | 8,635.57 | 6,488.03 | 7,616.31 | (11,493.17) | (8,634.99) | 11,105.97 | 8,344.08 | 50,064.48 |
| **4** | 0.6830 | 9,055.57 | 6,185.08 | 13,801.39 | (11,073.17) | (7,563.12) | 11,525.97 | 7,872.39 | 47,234.36 |
| **5** | 0.6209 | 9,055.57 | 5,622.80 | **19,424.19** | (11,073.17) | (6,875.56) | 11,525.97 | 7,156.72 | **42,940.33** |
| **Total** | — | **30,269.86** | **19,424.19** | — | **(70,373.83)** | **(56,879.56)** | **44,573.53** | **30,740.61** | **184,443.69** |

*Note.* Year 3 deducts ₱420.00/unit (₱2,520.00 cluster) for solenoid replacement. Under Joint Memorandum Circular No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government [DBM-DOF-DILG], 2020), 20.7% (₱14,588.00) of five-year municipal cash outlay (₱70,373.83) qualifies for the 20% Development Fund, while 79.3% (₱55,785.83) is recurring MOOE. Printed centavo-rounded rows differ by ₱0.01–₱0.03 from exact unrounded totals (including 6 x ₱30,740.61 = ₱184,443.66 vs. ₱184,443.69 exact cluster PV).

Table 20 contrasts the single-unit and illustrative six-unit shared-backend cluster summary metrics.

**Table 20**

*Single-Unit vs. Illustrative Six-Unit Shared-Backend Cluster Summary (10% Economic DCF)*

| Measure | Single unit | Cluster of six (per unit / cluster) |
| --- | ---: | ---: |
| Capital cost (Year 0) | ₱14,588.00 | ₱12,636.33 / ₱75,818.00 |
| Annual fixed cost per unit | ₱5,209.28 | ₱2,738.88 / ₱16,433.28 |
| Annual economic OPEX per unit | ₱14,470.67 | ₱12,000.27 / ₱72,001.59 |
| Five-year TCO per unit | ₱87,361.33 | ₱73,057.66 / ₱438,345.97 |
| Simple payback / Discounted payback (10%) | 19.3 mo / 22.2 mo | 13.2 mo / 14.7 mo |
| **Net present value (5 yr, 10%)** | **₱19,424.19** | **₱30,740.61 / ₱184,443.69** |
| **Internal rate of return (IRR)** | **55% (54.63%)** | **87% (86.76%)** |
| **Benefit-cost ratio (PV(B) / PV(C) at 10% / undisc. TCO)** | **1.28 / 1.35** | **1.53 / 1.61** |

**7.4 Discount-Rate Sensitivity (8%, 10%, 15%)**

Table 21 tests sensitivity across 8%, 10%, and 15% real discount rates.

**Table 21**

*Discount-Rate Sensitivity Across Single-Unit Economic, Six-Unit Economic, and Barangay Fiscal Cash Models*

| Discount rate | 1-Unit Econ. NPV | 1-Unit PV(B) / PV(C) | 1-Unit Disc. Payback | Bgy 173 Fiscal Cash NPV | 6-Unit Econ. NPV / Unit | Basis |
| :---: | ---: | ---: | ---: | ---: | ---: | --- |
| **8%** | ₱21,234.86 | 1.29 | 21.6 months | (₱59,133.35) | ₱33,050.12 | Lower sensitivity bound |
| **10%** | **₱19,424.19** | **1.28** | **22.2 months** | **(₱56,879.56)** | **₱30,740.61** | Official NEDA ICC SDR (base case) |
| **15%** | ₱15,491.52 | 1.24 | 23.8 months | (₱51,983.13) | ₱25,724.35 | Pre-2016 NEDA hurdle / commercial bound |

Figure 1 illustrates the five-year Economic and Barangay Fiscal NPV spread across scenarios, discount rates, and calcium nitrate counterfactuals.

**Figure 1**

*Five-Year Net Present Value Across Scenarios, Discount Rates, and Counterfactuals (PHP)*

```mermaid
xychart-beta
    title "Five-Year Economic and Fiscal NPV Comparison (PHP)"
    x-axis ["CaNO3 Bulk High", "Bgy Fiscal 10pct", "Conservative 10pct", "Base 15pct", "Base 10pct", "Base 8pct", "6-Unit Per Unit", "Optimistic 10pct"]
    y-axis "NPV (PHP)" -65000 --> 140000
    bar [-58982, -56880, -22477, 15492, 19424, 21235, 30741, 132955]
```

---

**8. Sensitivity, Switching Values, Counterfactuals, and Cost-Boundary Stress Tests**

**8.1 Scenario Analysis (Volume x Value Retention)**

Table 22 evaluates the Conservative, Base, and Optimistic volume-by-retention scenarios.

**Table 22**

*Volume and Value-Retention Scenario Analysis (10% Economic DCF)*

| Scenario | Batches/yr | VR | Gross benefit/yr | Economic OPEX/yr | Net/yr | NPV (10%) | PV(B) / PV(C) / Undisc. BCR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **Conservative** | 12 | 40% | ₱7,842.08 | ₱9,839.97 | (₱1,997.89) | **(₱22,477.14)** | 0.57 / 0.61 |
| **Base case** | **24** | **60%** | **₱23,526.24** | **₱14,470.67** | **₱9,055.57** | **₱19,424.19** | **1.28 / 1.35** |
| **Optimistic** | 48 | 80% | ₱62,736.63 | ₱23,732.05 | ₱39,004.58 | ₱132,954.50 | 2.27 / 2.35 |

The optimistic case achieves simple payback in 4.5 months (4.9 months discounted; IRR 266.8%). The conservative case never achieves payback (its IRR is undefined, because every yearly cash flow is negative) and is disclosed plainly as a failure mode when low utilization coincides with heavy value discounting.

**8.2 Switching Values and Counterfactual Substitute Sensitivity**

Table 23 reports the NPV-zero switching thresholds for output value and annual batch throughput.

**Table 23**

*NPV-Zero Switching Values (NutriHydro Comparator, DualNode Base Case)*

| Variable | Base case | NPV-zero switching value | Margin |
| --- | ---: | ---: | --- |
| Value of calcium | ₱19.20/g (60% VR) | ₱15.02/g (46.9% VR) | Output value may fall by 21.8% before NPV turns negative |
| Utilization | 24 batches/yr | 15.4 batches/yr | Throughput may fall by 35.9% before NPV turns negative |

Table 24 tests Eggsfert against lower value-retention assumptions, manual DIY WCA recipes, and commodity calcium nitrate counterfactuals.

**Table 24**

*Counterfactual Substitute Sensitivity (24 Batches/Year, 10% Economic DCF)*

| Counterfactual / Value Benchmark | Effective Value (₱/g Ca) | Gross Benefit/yr | Net Benefit/yr | 5-Yr NPV (10%) | PV(B) / PV(C) | Economic Interpretation |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| NutriHydro CalBor Supreme, 60% VR (base) | ₱19.20 | ₱23,526.24 | ₱9,055.57 | **₱19,424.19** | **1.28** | Conditional: positive only if all output displaces nitrate-free foliar chelate, essentially all shell reacts, and a future trial confirms 60% VR |
| NutriHydro CalBor Supreme, 30% VR | ₱9.60 | ₱11,763.12 | (₱2,707.55) | (₱25,167.29) | 0.64 | Fails below 46.9% VR switching threshold |
| Manual DIY WCA (labor-inclusive, NCR-28) | ₱8.10 | ₱9,925.13 | (₱4,545.53) | (₱32,134.70) | 0.54 | Cost of manual WCA (₱130.21 vinegar + ₱283.13 3 h labor) without concentration assay |
| Manual DIY WCA (acid-only) | ₱2.55 | ₱3,124.58 | (₱11,346.09) | (₱57,914.15) | 0.17 | Hardware/cloud/MOOE overhead exceeds acid-only DIY preparation |
| Water-soluble Ca(NO3)2, bulk high | ₱2.32 | ₱2,842.75 | (₱11,627.91) | (₱58,982.49) | 0.15 | Reactor is uneconomic as a generic bulk soluble-Ca substitute |
| Water-soluble Ca(NO3)2, bulk low | ₱1.26 | ₱1,543.91 | (₱12,926.76) | (₱63,906.13) | 0.08 | Bulk commodity calcium nitrate undercuts reactor TCO (₱14.26/g) |
| Ca(NO3)2 repack / eggshell powder | ₱0.63 | ₱771.95 | (₱13,698.71) | (₱66,832.45) | 0.04 | Split-lot commodity retail repack (₱120/kg prills vs. ₱240–₱440/kg specialty greenhouse 50 kg bags) / solid shell powder |

*Bottom-line counterfactual conclusion:* Eggsfert is **not** cost-competitive as a generic bulk calcium source against synthetic calcium nitrate (₱0.63–₱2.32/g Ca). Its economic case relies strictly on displacing premium nitrate-free foliar calcium sprays (₱32.00–₱40.00/g Ca) while delivering a stated concentration that uninstrumented DIY preparations lack, assuming Phase-2 soft-sensor commissioning (Section 4.4) completes prior to turnover.

**8.3 Labor-Displacement Check Without Fertilizer Value (Withdrawal of Standalone Payback)**

Earlier draft language tested CAPEX against displaced labor alone and reported a 32.0-month payback. That metric is **economically invalid and is withdrawn**: ignoring fertilizer value, running 24 batches/year still incurs **₱11,073.17/yr in cash MOOE**, so even full conditional labor displacement (₱4,530.00/yr, or **40.91%** of annual cash MOOE) leaves a **-₱6,543.17/yr net cash deficit** and never recovers capital.

**8.4 Omitted Cost Boundaries and Stress Tests**

Table 25 reports 5-Yr NPV, PV(B) / PV(C), IRR, and exact switching VR across discrete pH-probe aging, collection-kit capitalization, the upper DualNode hardware bound (+₱3,500.00 over SingleNode), non-linear cloud sharing, **realistic volunteer labor (2.0–3.0 h/batch)**, **monsoon electric dehydration (<= 80 °C)**, the **Full Simultaneous Operational Stack**, **NutriHydro ₱1,080–₱1,200/L comparator bands**, **12% VAT stripping**, **Year-0 500 VA UPS timing**, and **reusable garden containers**.

**Table 25**

*Complete Cost-Boundary, Labor-Hour, Monsoon Dehydrator, Full Operational Stack, Comparator-Band, VAT-Stripped, Year-0 Timing, Reusable-Container, and Probe-Aging Stress Tests (24 Batches/Year, 60% VR, 10% DCF)*

| Cost Boundary / Stress Test | Adjustment vs. Base Case | Adjusted 5-Yr NPV (₱) | PV(B) / PV(C) | IRR (%) | Switching VR / Price |
| --- | --- | ---: | ---: | ---: | --- |
| **Base Case (DualNode v1, 1.5 h/batch, 12-mo probe reserve)** | CAPEX ₱14,588.00; OPEX ₱14,470.67/yr | **19,424.19** | **1.28** | **54.63%** | **46.9% (₱15.02/g)** |
| Discrete pH-probe aging (2 probes: Y2, Y4) | Remove ₱1,344.80/yr reserve; charge ₱1,681 in Y2 & Y4 | 21,984.64 | 1.33 | 60.4% | 45.2% (₱14.47/g) |
| Discrete pH-probe aging (3 probes, 18-mo: Y2, Y3, Y5) | Remove ₱1,344.80/yr reserve; charge ₱1,681 in Y2, Y3, Y5 | 20,826.05 | 1.30 | 58.8% | 46.0% (₱14.72/g) |
| Discrete pH-probe aging (4 probes, 12-mo: Y1–Y4) | Remove ₱1,344.80/yr reserve; charge ₱1,681 in Y1–Y4 | 19,193.49 | 1.27 | 52.9% | 47.1% (₱15.07/g) |
| Feedstock collection kit in Ledger 2 CAPEX | Add ₱1,242.50 kit to Year-0 CAPEX (₱15,830.50) | 18,181.69 | 1.26 | 49.0% | 47.8% (₱15.29/g) |
| Upper DualNode hardware bound (+₱3,500 over SingleNode) | CAPEX rises +₱1,000.00 to ₱15,588.00 | 18,424.19 | 1.26 | 50.1% | 47.6% (₱15.23/g) |
| 6-Unit cluster non-linear cloud scaling (50% shared, 1x A2) | Cloud/unit = ₱1,482.24/yr; OPEX ₱12,988.43/yr | 26,994.71 / unit | 1.43 | 78.3% | 41.8% (₱13.39/g) |
| Combined hardware/probe/kit stack (1.5 h/batch dry-season) | CAPEX ₱15,588.00 + ₱1,242.50 kit (₱16,830.50) + 4 discrete probes (Y1–Y4) | 16,950.99 | 1.23 | 43.7% | 48.6% (₱15.55/g) |
| Labor sensitivity (2.0 h/batch, rounded point below the itemized 2.17 to 2.75 h) | +0.5 h/batch (+₱1,132.50/yr); OPEX ₱15,603.17/yr | 15,131.12 | 1.20 | 45.6% | 49.8% (₱15.94/g) |
| Realistic labor midpoint (2.5 h/batch, incl. CIP + prep) | +1.0 h/batch (+₱2,265.00/yr); OPEX ₱16,735.67/yr | 10,838.05 | 1.14 | 36.2% | 52.7% (₱16.87/g) |
| Realistic labor upper bound (2.75 h/batch, OF upper bound) | +1.25 h/batch (+₱2,831.25/yr); OPEX ₱17,301.92/yr | 8,691.52 | 1.11 | 31.4% | 54.2% (₱17.33/g) |
| Extended manual labor sensitivity (3.0 h/batch) | +1.5 h/batch (+₱3,397.50/yr); OPEX ₱17,868.17/yr | 6,544.99 | 1.08 | 26.4% | 55.6% (₱17.79/g) |
| Monsoon electric dehydrator (<= 80 °C, 6 mo / 12 wet batches) | +₱2,500.00 CAPEX (₱17,088.00) + 12 x 1.0 kWh x ₱14.73 (+₱176.76/yr; Fiscal -₱60,049.62) | 16,254.13 | 1.22 | 42.9% | 49.1% (₱15.70/g) |
| Combined 2.5 h/batch labor + monsoon dehydrator (<= 80 °C) | CAPEX ₱17,088.00; OPEX ₱16,912.43/yr | 7,668.00 | 1.09 | 26.4% | 54.8% (₱17.55/g) |
| **Full Simultaneous Operational Stack (2.75 h/batch + dehydrator + kit + upper DualNode + 4 discrete probes)** | **CAPEX ₱19,330.50 (14,588 + 1,000 + 1,242.50 + 2,500); OPEX ₱16,133.88/yr (14,470.67 - 1,344.80 + 2,831.25 + 176.76) + 4x ₱1,681 probes (Y1–Y4)** | **3,048.27** | **1.04** | **15.8%** | **57.95% (₱18.54/g)** |
| Realistic shell conversion (85% of shell, Base) | 43.3938 g Ca/batch (0.85 x 51.0515 g); 1.5 h/batch | 6,041.30 | 1.09 | 25.2% | 55.2% (₱17.67/g) |
| Realistic shell conversion (85% of shell + Full Operational Stack) | 43.3938 g Ca/batch jointly with Full Simultaneous Operational Stack | (10,334.61) | 0.88 | -12.6% | 68.2% (₱21.82/g) |
| One-garden demand limit (15,600 L/yr used, 24 batches made) | 32.4% of output replaces purchases; the rest has no value | (40,832.16) | 0.41 | n/a | Above 100% |
| One-garden demand limit (batches cut to 7.8/yr) | 15,600 L/yr made and used | (17,111.52) | 0.63 | n/a | 95.5% (₱30.56/g) |
| Lower yield (76% of acid capacity, Base) | 45.6494 g Ca/batch (equals 89.4% of the shell, so it is not the 76% shell yield of Menglieva et al., 2024); 1.5 h/batch | 9,981.29 | 1.14 | 34.3% | 52.5% (₱16.80/g) |
| Lower yield (76% of acid capacity + Full Operational Stack) | 45.6494 g Ca/batch jointly with Full Simultaneous Operational Stack (CAPEX ₱19,330.50, OPEX ₱16,133.88/yr, 4 probes Y1–Y4) | (6,394.63) | 0.93 | -3.3% | 64.8% (₱20.74/g) |
| Quiescent shell conversion floor (76% of 134.2 g shell, Base) | 38.7992 g Ca/batch (0.76 x 51.0515 g, the same shell basis as the 85% rows) vs. ~100% stirred shell target | (1,984.58) | 0.97 | 4.5% | 61.8% (₱19.76/g) |
| Quiescent shell conversion floor (76% shell + Full Operational Stack) | 38.7992 g Ca/batch jointly with Full Simultaneous Operational Stack | (18,360.50) | 0.79 | -38.7% | 76.3% (₱24.40/g) |
| Year-1 12-batch ramp-up (Base vs. Full Operational Stack) | Year 1 = 12 batches (0.5x variable/benefit; 6 wet dehydrator batches ₱88.38), Years 2–5 = 24 batches/yr; Full Stack NPV -₱2,068.48 (0.97, 6.5%, SwVR 61.6%; -₱2,148.83 if full ₱176.76 Y1 dehydrator) | 12,940.16 *(Base)* / (2,068.48) *(Full Stack)* | 1.20 / 0.97 | 35.2% / 6.5% | 50.1% / 61.6% |
| Comparator label strength: 28.5 g Ca/L (if 2.85% is w/v) | ₱960/L = ₱33.68/g Ca (Full Stack NPV ₱7,742.11, SwVR 55.1%) | 24,118.03 | 1.35 | 64.2% | 44.6% (₱15.02/g) |
| Comparator label strength: 34.2 g Ca/L (if 2.85% is by weight, assumed density 1.2 kg/L) | ₱960/L = ₱28.07/g Ca (Full Stack NPV -₱7,904.02, SwVR 66.1%) | 8,471.90 | 1.12 | 30.9% | 53.5% (₱15.02/g) |
| Comparator sensitivity: NutriHydro ₱1,080/L (₱36/g Ca) | Research pack comparator (+₱4.00/g Ca at 60% VR -> ₱26,467.02/yr benefit; Full Stack NPV ₱14,196.13, SwVR 51.5%) | 30,572.05 | 1.44 | 77.1% | 41.7% (₱15.02/g) |
| Comparator sensitivity: NutriHydro ₱1,200/L (₱40/g Ca) | Highest listing found (+₱8.00/g Ca at 60% VR -> ₱29,407.80/yr benefit; Full Stack NPV ₱25,344.00, SwVR 46.4%) | 41,719.92 | 1.60 | 98.7% | 37.5% (₱15.02/g) |
| **12% VAT-stripped economic sensitivity** | **CAPEX ₱13,025.00, MOOE ₱9,886.76/yr, Y3 solenoid ₱375.00, NutriHydro ₱28.57/g VAT-ex; labor 100% NCR-28 (RTWPB-NCR, 2026; OPEX ₱13,284.26/yr)** | **15,963.11** | **1.25** | **51.4%** | **48.0% (₱13.71/g VAT-ex / ₱15.35/g retail)** |
| Year-0 500 VA UPS purchase (₱1,500.00, zero annual reserve) | CAPEX ₱16,088.00; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV -₱57,242.32) | 19,061.43 | 1.27 | 50.1% | 47.2% (₱15.10/g) |
| Year-0 500 VA UPS + collection/drying kit (+₱2,742.50) | CAPEX ₱17,330.50; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV -₱58,484.82) | 17,818.93 | 1.25 | 45.3% | 48.0% (₱15.36/g) |
| Reusable barangay garden jugs (vs. 96 x 1 L single-use HDPE) | Replace ₱1,920/yr bottles with ₱300/yr caps/labels (-₱1,620/yr; OPEX ₱12,850.67/yr; Fiscal -₱50,738.49) | 25,565.26 | 1.40 | 67.2% | 42.8% (₱13.70/g) |

*Joint Operational Stack, Quiescent Yield, VAT/Shadow-Pricing, & Sensitivity Notes:*
- **Tiered Future-Trial Deployment Gate:** Combined hardware/probe/kit stacking at 1.5 h/batch yields a **48.6%** switching VR (₱15.55/g Ca; PV(C) = ₱72,231.95). Staffing of 2.5 h/batch plus monsoon dehydration lifts switching VR to **54.8%** (54.84% exact, ₱17.55/g Ca), and 2.75 h/batch lifts it to **56.3%** (56.29% exact, ₱18.01/g Ca). Under the **Full Simultaneous Operational Stack** (CAPEX ₱19,330.50, OPEX ₱16,133.88/yr, PV(C) = ₱86,134.68), NPV remains **₱3,048.27** with **57.95%** switching VR (₱18.54/g Ca), establishing the **>= 54.9% / >= 56.3% / >= 58.0%** future-trial VR gate (capitalizing a Year-0 UPS inside the Full Stack shifts NPV by -₱362.76 to ₱2,685.50, IRR 14.8%, switching VR 58.19%, so the gate becomes 58.2%).
- **Quiescent initial-baseline Conversion vs. Stirred Target:** Because monitoring-only firmware holds the agitator at 0% duty after initial manual mixing, the maximum-yield case (essentially all shell dissolved, as in the stirred work of Silva et al., 2026) is not yet verified without stirring. At 85% shell conversion Base NPV falls to ₱6,041.30. If yield drops to 76% (45.6494 g on the acid basis; 38.7992 g on the shell basis, the same percentage that Menglieva et al., 2024, isolated from quail shell), Base NPV falls to ₱9,981.29 (acid) or **-₱1,984.58** (shell), while Full Stack NPV turns negative (**-₱6,394.63** acid; **-₱18,360.50** shell).
- **Demand Limit:** Benefits count only spray that replaces a purchase. One garden is estimated to use 1,300 to 15,600 L/year against about 48,096 L/year produced. At the upper figure NPV is **-₱40,832.16** with 24 batches or **-₱17,111.52** with 7.8 batches; at 1,300 L/year with 24 batches it is **-₱67,348.21**. Break-even needs 78.2% of output to replace purchases. These figures depend on the untested 1:500 dilution: a stronger dose would use more calcium per liter and raise the share of output one garden can absorb. Garden area, plant count, and current purchases must be measured before any deployment decision.
- **Labor Range:** The Operational Feasibility Study itemizes 2.17 to 2.75 h/batch. The 2.0 h/batch row is a rounded lower sensitivity point; at 2.17 h/batch Base NPV is about ₱13,671.
- **Year-1 Ramp-Up Risk:** A Year-1 12-batch onboarding ramp (12 batches in Year 1, 24 in Years 2–5) keeps Base NPV positive (₱12,940.16, PV(B) / PV(C) = 1.20) but pushes the Full Simultaneous Operational Stack negative (**-₱2,068.48**, PV(B) / PV(C) = 0.97, switching VR 61.6%), confirming that steady-state readiness is required before turnover.
- **Labor, Standby Power, & Packaging Precision:** Realistic volunteer staffing (2.0–2.75 h/batch) trims Base NPV by 22.1%–55.3% (₱15,131.12 to ₱8,691.52). Testing a 10 W real standby draw (~₱4.27/batch standby, +₱66.52/yr vs. the unbenchmarked ~3.51 W estimate) shifts Base NPV by -₱252.17 to ₱19,172.02. Fully eliminating ₱1,920.00/yr single-use HDPE bottles raises Base NPV to ₱26,702.50 (Fiscal -₱49,601.25).
- **Uniform 1/1.12 VAT-Stripping Caveat:** The 12% VAT-stripped row applies a uniform 1/1.12 divisor across CAPEX, MOOE, and NutriHydro (₱28.57/g) as a first-order tax-transfer check, even though electricity (₱38.93/yr) and cloud hosting (₱2,964.48/yr) carry distinct tax incidence. Full NEDA ICC Shadow Exchange Rate (SERF = 1.20) and Shadow Wage Rate (SWRF < 1.0) factors are omitted under the Financial Market-Price Shadow Valuation lens.

**8.5 Risk Matrix**

Table 26 summarizes the principal financial and technical-economic risks and their project mitigations.

**Table 26**

*Financial and Technical-Economic Risk Matrix*

| Risk | Effect if It Occurs | Mitigation |
| --- | --- | --- |
| **Hardware price movement (+₱3,500 upper DualNode bound)** | Capital cost rises +₱1,000.00 to ₱15,588.00 | Multi-vendor sourcing; ₱3,683.18 combined Ledger 1 liquidity buffer; Ledger 2 NPV remains ₱18,424.19 (50.1% IRR) |
| **Shell conversion below the ~100% maximum-yield case & Year-1 ramp-up** | Calcium per batch and benefit fall proportionally; 76% isolated yield (Menglieva et al., 2024) pushes Base 76% shell NPV to -₱1,984.58, Full Stack 76% acid to -₱6,394.63, and Full Stack 76% shell to -₱18,360.50; Year-1 12-batch ramp turns Full Stack NPV to -₱2,068.48 | Distinguish quiescent initial-baseline (t = 0 mix only) from Silva et al.'s (2026) 1,000 rpm stirred target; verify conversion under quiescent-vs.-stirred validation and A5 commissioning runs before turnover; enforce tiered future-trial VR gate (>= 54.9% / >= 56.3% / >= 58.0%) |
| **Joint realistic staffing (2.75 h/batch) + monsoon dehydrator stack compression** | Full Simultaneous Operational Stack (CAPEX ₱19,330.50, OPEX ₱16,133.88/yr, 4 discrete probes Y1–Y4) cuts NPV by 84.3% to ₱3,048.27 and lifts switching VR to 57.95% (leaving only 2.05 percentage points below 60%) | Prioritize solar/air drying when dry (<= 80 °C dehydrator only in monsoon months, isolated from UPS); validate 2.0–2.75 h/batch time-motion in Objective 5; require VR >= 58.0% under Full Stack before scaling |
| **Mains outage exceeding 500 VA UPS ~2–4 h practical ride-through** | Across ~29 h batches (stirred benchmark; possibly longer unstirred; 63–89 h duck), outages past ~2–4 h practical SLA hold-up cold-reboot Node 1 from safe boot to idle standby, losing active batch state and risking SD-card cloud sync sequence conflicts toward 15.4 batches/yr NPV break-even | Complete persistent power-loss state/clock recovery and non-volatile batch/sample sequence persistence prior to turnover; schedule outside Meralco maintenance windows; never plug 300–500 W dehydrator into UPS |
| **Utilization or demand below plan** | Fixed cost spread over fewer batches; unused spray has no value (one garden: NPV -₱17,111.52 to -₱40,832.16) | Operating break-even is 8.8 batches/yr (NPV break-even 15.4 batches/yr); school canteen anchor provides steady shell supply |
| **Feedstock interruption & multi-species low-purity shell variance** | Batches cannot run, or unadjusted 134.2 g low-purity (75% CaCO3 duck floor) turns 5-yr NPV negative (-₱1,175.80, PV(B) / PV(C) = 0.98) | Four-tier take-back scheme; dried shell shelf-stable 12–24 months; enforce multi-species lot-specific carbonate assay and upward mass dosing (e.g., 140.1 g at 91%), strictly excluding salted/*balut* shells |
| **pH electrode calendar aging** | Probes fail every 12–18 months regardless of batch count | Base OPEX already budgets ₱1,344.80/yr (4 probes / 5 yr); Section 8.4 shows NPV stays ₱19,193.49–₱21,984.64 across 2–4 discrete probes |
| **Titration disputed by panel** | Objective 4 validation questioned | Optional AAS cross-check at ₱1,950.00 for 3 samples (verified University of the Philippines Los Baños – College of Agriculture and Food Science, Institute of Plant Breeding [UPLB CAFS-IPB] rate), funded from ₱1,514.93 uncommitted contingency + ₱435.07 headroom (leaving ₱1,733.18 cash headroom) |
| **Inconclusive agronomic result or lower VR** | A future full-season trial fails to confirm 60% VR vs. NutriHydro, or the Objective 7 seedling test shows leaf injury | Objective 7 screens leaf safety and early growth only; concentration soft-sensor claim (Objectives 1–4) remains valid independently, though economic case narrows below 46.9%–57.95% VR |
| **NaOCl exclusion & unbudgeted PPE / sanitization / CIP MOOE** | Barangay site incurs unbudgeted PPE (splash goggles, N95, nitrile gloves), Step-1 boiling-water energy, and 15–20 min CIP potable rinse water (~₱360–₱840/yr sensitivity compresses Full Stack NPV near break-even) | Enforce zero-tolerance NaOCl bleach ban (Cl2 gas prevention) and boiling-water protocol in SOP; fund recurring PPE/utility items from Barangay EHS/utility lines or confirm MOOE headroom |
| **Barangay MOA / MOOE appropriation & FPA/DA-BAFS regulatory delay** | No signed MOA (September 15, 2026 guide is not a contract) or delayed PD No. 1144 / RA No. 10068 clearance blocks 24 batches/yr rollout and ₱11,073.17/yr MOOE continuity | Confine thesis output strictly to the internal Objective 7 seedling test; execute Barangay 173 Council MOA + General Fund MOOE encoding + RA No. 10173 DPO transfer before handoff; centralize post-thesis FPA CPR at city/vendor scale |

**8.6 Risk Assessment**

Exposure is bounded for four reasons:
- **Bounded research phase:** Maximum net cash exposure is ₱30,331.75 against ₱32,500.00 planned (including ₱3,000.00 not yet confirmed in writing), with ₱2,168.25 cash headroom and ₱1,514.93 uncommitted contingency.
- **Resilient foliar economics:** Under hardware/probe/kit stress testing (CAPEX ₱16,830.50 + 4 discrete probes), five-year NPV remains **₱16,950.99** (PV(B) / PV(C) **1.23**, IRR **43.7%**).
- **Transparent municipal cash exposure:** Exact MOOE cash (**₱11,073.17/yr**; -₱56,879.56 fiscal NPV) is reported separately from shadow benefits (+₱19,424.19 economic NPV).
- **Independent scientific value:** The paired soft-sensor and EDTA dataset retains academic value regardless of commercial fertilizer pricing.

---

**9. Recommendations**

**9.1 Proceed with Implementation (Bounded by Validation Gates)**

Proceed with the single-unit DualNode research system while reporting its economic and fiscal boundaries clearly:
- **Affordable research phase:** ₱32,831.75 gross (₱30,331.75 net cash) is covered by ₱32,500.00 in planned funding with ₱2,168.25 headroom and no external financing, provided the ₱3,000.00 barangay counterpart is released.
- **Conditional deployment result:** Only if essentially all shell reacts, all output replaces purchased premium foliar calcium, and 60% VR is confirmed, Base simple payback is 19.3 months (22.2 months discounted), NPV **₱19,424.19** (₱21,234.86 at 8%; ₱15,491.52 at 15%), PV(B) / PV(C) **1.28** (1.35 undiscounted), and IRR **55%**, requiring **₱11,073.17/yr** in Barangay MOOE.
- **Citywide scaling upside:** A six-unit shared-backend cluster yields PV(B) / PV(C) **1.53** (1.61 undiscounted), NPV ₱30,740.61/unit (₱184,443.69 total), and 13.2-month simple payback when 288,000 L/yr (288,576 L/yr exact) serves a multi-garden network.
- **Agronomic & yield gates:** Verify the **60% ex-ante VR hypothesis** in a future full-season trial against NutriHydro under the **tiered Go/No-Go Gate**: **VR >= 54.9%** (2.5 h/batch + dehydrator), **VR >= 56.3%** (2.75 h/batch + dehydrator), and **VR >= 58.0%** (Full Stack, 57.95% break-even; 48.6% only if <= 1.5 h/batch). The trial must record avoided purchases as well as crop response. Verify unstirred shell conversion against the 85% (₱6,041.30) and 76% cases (-₱1,984.58 to -₱18,360.50) and avoid a 12-batch Year-1 ramp under the Full Stack (-₱2,068.48).
- **Hardware & institutional gates:** Close all Ledger 1 commissioning gates (Sections 4.4 and 6.3) prior to turnover while keeping automatic actuation disabled pending safety sign-off. Require a true **500 VA UPS** (never a bare AVR; greenfield CAPEX ₱16,088.00), NaOCl exclusion, Barangay 173 MOA/MOOE encoding, FPA/DA-BAFS clearance (PD No. 1144; RA No. 10068), and RA No. 10173 DPO custody before rollout.

**9.2 Quality Assurance, Multi-Species Sensitivity, and Experimental Validation**

EDTA complexometric titration with Patton-Reeder indicator (CAS 3737-95-9, pH >= 12) runs with blanks and matrix-spike recovery across 30 paired chicken batches (Objective 4) and 5 manual comparisons (Objective 5) to verify the maximum-yield baseline (51.06 g Ca/batch, ~100% shell conversion), pH against British Pharmacopoeia Commission (2025), soft-sensor accuracy, and Objective 5/7 operating assumptions.

**Supplementary quail and duck economic boundary:** Ledger 1 headroom (₱2,168.25) cannot fund extra 30-batch EDTA or salinity assays, so supplementary species remain gated post-baseline. On shell-limited stoichiometry (40.078 / 100.086 = 51.0515 g vs. 51.0552 g acid-limited, ~₱6 five-year NPV difference), clean quail (88%–94% CaCO3 at 134.2 g) gives a positive conditional result (**₱12,846.88–₱18,479.09** NPV; 19.9–23.9 months payback).

Clean unsalted duck (91% CaCO3 at 134.2 g, +₱20.00/batch runtime/wash proxy across 63–89 h cycles including ~₱3.10/batch standby power) returns **₱13,843.41** NPV (**₱11,336.94** when +₱47.55/batch explicit wash labor replaces the +₱20.00/batch proxy). Increasing 91% duck shell mass to 140.0989 g exact (matching 51.0515 g Ca) lifts NPV to **₱17,598.21** with the +₱20.00/batch proxy and **₱15,091.74** with +₱47.55/batch explicit wash labor (**₱17,598.91** and **₱15,092.44** at literal 140.1 g). Low-purity duck shell (75% floor) turns negative (**-₱1,175.80**, PV(B) / PV(C) = 0.98), requiring upward mass dosing. The 91% and 75% purities are assumed scenario values, not measurements of duck shell; Kalbarczyk et al. (2022) and Zhang et al. (2022) are the general duck-shell references. Salted duck (*itlog na maalat*, Mopera et al., 2021; Li et al., 2022) and *balut* shells remain excluded.

---

**10. Approval**

Checked and Verified by:

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**JOEMEN G. BARRIOS, Master in Information Technology (MIT)**

**Bachelor of Science in Computer Science (BSCS) Program Coordinator**

**University of Caloocan City – Computer Studies Department (UCC-CSD)**

---

**References**

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In *British Pharmacopoeia 2025*. Medicines and Healthcare products Regulatory Agency.

Farasat Memar, K., & Manteghian, M. (2024). Synthesis of calcium acetate nanoparticles in the reaction of acetic acid with calcite. *Chemical Process Design*, *3*(2), 7–33. https://doi.org/10.22111/cpd.2024.49666.1039

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. *Plants*, *12*(8), Article 1640. https://doi.org/10.3390/plants12081640

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (*Solanum lycopersicum* L.). *International Journal of Biosciences*, *27*(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. *BIO Web of Conferences*, *82*, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. *AlQalam Journal of Medical and Applied Sciences*, *8*(2), 576–580. https://doi.org/10.54361/ajmas.258207

Raiymbekov, Y., Abdurazova, P., & Nazarbek, U. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids as leaching agents. *Mining*, *4*(4), 766–776. https://doi.org/10.3390/mining4040043

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026). *Wage Order No. NCR-28: Providing for a minimum wage increase for private workers in the National Capital Region* (effective September 26, 2026). Department of Labor and Employment. https://nwpc.dole.gov.ph/wp-content/uploads/2026/09/Wage-Order-No.-NCR-28.pdf

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Wegner, M., Kokoszyński, D., & Piwczyński, D. (2026). Quality parameters of table eggs depending on genotype and age in selected laying hens. *Animal Science Papers and Reports*, *44*(1), 113–122. https://doi.org/10.2478/aspr-2026-0008

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. *Horticulturae*, *11*(8), Article 986. https://doi.org/10.3390/horticulturae11080986

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. *Poultry Science*, *101*(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

### Statutory, Regulatory, and Policy References (Pre-2021)

Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government. (2020). *Revised guidelines on the appropriation and utilization of the twenty percent (20%) of the Annual Internal Revenue Allotment for development projects* (Joint Memorandum Circular No. 1, s. 2020).

Metropolitan Manila Development Authority. (1999). *MMDA Regulation No. 99-004: Regulation governing proper refuse management at source in the Metro Manila area and for other purposes*. Metropolitan Manila Development Authority.

National Economic and Development Authority Investment Coordination Committee. (2016). *Revisions on ICC guidelines and procedures: Updating the social discount rate from 15% to 10%*. National Economic and Development Authority.

Presidential Decree No. 1144. (1977). *Creating the Fertilizer and Pesticide Authority and abolishing the Fertilizer Industry Authority*. Office of the President of the Philippines.

Republic Act No. 9003. (2001). *Ecological Solid Waste Management Act of 2000*. Congress of the Philippines.

Republic Act No. 10068. (2010). *Organic Agriculture Act of 2010*. Congress of the Philippines.

Republic Act No. 10173. (2012). *Data Privacy Act of 2012*. Congress of the Philippines.

**Methodological and Local Market Rate Sources (August 2026)**

- **Utility Tariff:** Manila Electric Company (Meralco) August 2026 Metro Manila residential rate schedule (~₱14.73/kWh, Generation + Distribution + System Loss + VAT composite residential bill benchmark, August 2026 billing cycle). This is a planning rate. Meralco's published overall rate for a typical household that month was ₱14.7833/kWh; using it would lower Base NPV by about ₱0.53, or about ₱2.96 with the monsoon dehydrator. The rate class of the actual site must be confirmed.
- **Local Reagent, Hardware, & Packaging Benchmarks (August 2026):** Verified Metro Manila agricultural supply, reagent distributor, and domestic e-commerce quotes (Shopee/Lazada PH verified stores and Caloocan/Manila food-service suppliers; records retained in procurement files): 4.5% w/v cane vinegar (₱618.48 per 19 L carboy), NutriHydro NH Bio CalBor Supreme (₱960.00–₱1,200.00/L at an assumed 3.0% w/v Ca, to be checked against the maker's stated 2.85%; ₱960.00 is the maker's field-trial price; research pack ₱1,080.00/L), bulk/repack Ca(NO3)2 (₱12,000–₱22,000 per 50 kg; ₱120/kg retail), DualNode A1 hardware (₱12,246.00), 500 VA UPS (₱1,500.00), and electric dehydrator (₱2,500.00).
- **Institutional Analytical Rates:** University of the Philippines Los Baños – College of Agriculture and Food Science, Institute of Plant Breeding (UPLB CAFS-IPB) Analytical Services Laboratory AAS schedule (₱1,950.00 for three samples vs. earlier ₱4,750.00 bundled quote) and Department of Science and Technology – Industrial Technology Development Institute (DOST-ITDI) calibration benchmark (A2 = ₱2,342.00).
- **Bibliographic & Companion Study Provenance:** Farasat Memar & Manteghian (2024) resolves via DOI 10.22111/cpd.2024.49666.1039 to its *Chemical Process Design* publisher page (the DOI is not in Crossref), and Rahouma (2025) resolves via Crossref DOI 10.54361/ajmas.258207 with author/volume/issue fields verified on the *AlQalam Journal of Medical and Applied Sciences* publisher page. Companion modeling appears in Chapters 1–3, the Financial, Market, Operational, and Technical Feasibility Studies, and the Multi-Species Feasibility Cross-Examination.
