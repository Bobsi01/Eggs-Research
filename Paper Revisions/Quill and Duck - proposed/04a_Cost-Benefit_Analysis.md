**COST-BENEFIT ANALYSIS**

**Project Name:** Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement

**Prepared By:** Eggsfert Research Team — University of Caloocan City – Computer Studies Department (UCC-CSD) / Barangay 173, North Caloocan

**Date:** September 17, 2026 *(Updated November 2026 — Governing DualNode v1 Financial Contract)*

---

**1. Executive Summary**

This Cost-Benefit Analysis evaluates the costs and benefits of **Eggsfert**, an Internet of Things (IoT) smart reactor that converts waste chicken eggshells into a water-soluble calcium acetate (WCA) liquid fertilizer while measuring the concentration of the product as it is produced. It covers the hardware, metrological calibration, analytical validation, agronomic trial, and reaction feedstock required to build and prove the prototype, and it separately appraises the economics of a unit placed in service afterward. All calculations adopt the governing **DualNode** (`ESP32-S3-N16R8`) v1 hardware topology, constant August 2026 Philippine pesos (PHP, ₱), and a ₱0.00 Year-5 terminal salvage value convention.

The analysis is deliberately built on **two separate ledgers**, because the project spends money for two different reasons and mixing them produces a misleading result. **Ledger 1** is the research phase: what it costs to build the prototype and satisfy the research objectives, including laboratory validation and a pot trial that exist only to prove the science. **Ledger 2** is the deployed unit: what a barangay actually pays to own and operate a working reactor, and what that reactor returns economically versus what it requires in municipal cash outlay.

**Ledger 1 — research phase (DualNode v1).** Total project cost is **₱32,831.75**, of which **₱30,331.75** is a net cash requirement after deducting ₱2,500.00 of laboratory glassware provided in kind by the university chemistry laboratory. Adopting the split DualNode hardware baseline (`A1 = ₱12,246.00`, +₱2,500.00 over the legacy SingleNode reference), discrete 19 L carboy purchasing across all 40 research batches including Objective 5 manual comparisons (`A5 = 9 x 19 L = ₱5,566.32`), and Objective 5 titration consumables (`A3 = ₱7,450.00`) exceeds the initial ₱28,000.00 cap. Incorporating a transparent **₱4,500.00 student group top-up** (₱29,500.00 student group contribution plus ₱3,000.00 barangay counterpart = **₱32,500.00** secured funding), the research phase closes with **₱2,168.25** of unallocated cash headroom and **₱1,514.93** of uncommitted contingency (**₱3,683.18** combined buffer), requiring no external financing.

**Ledger 2 — deployed unit (Financial Market-Price Shadow Valuation vs. Barangay Fiscal Cash Flow).** Replicable unit capital expenditure (CAPEX) is **₱14,588.00** (DualNode hardware `A1 = ₱12,246.00` plus metrological calibration `A2 = ₱2,342.00`). Operated at the steady-state capacity benchmark of 24 batches a year from Year 1 onward (assuming Year-0 Ledger 1 commissioning completes before Year-1 deployment; any Year-1 onboarding ramp delay toward 12 batches reduces Year-1 net benefit proportionally), a unit yields **1,225.32 g Ca/yr** (`51.0552 g/batch` unrounded) valued at **₱23,526.24/yr** when displacing premium commercial chelated-calcium foliar fertilizer (`NutriHydro NH Bio CalBor Supreme` at ₱32.00/g Ca x 60% unverified *ex-ante* value retention [VR] threshold hypothesis = ₱19.20/g Ca), against **₱14,470.67/yr** of total economic operating expenditure (OPEX; **₱11,073.17/yr** out-of-pocket Maintenance and Other Operating Expenses [MOOE] cash excluding imputed labor), yielding a net annual economic benefit of **₱9,055.57**. The primary Ledger 2 appraisal uses a **Financial Market-Price Shadow Valuation at the 10% Philippine public-sector social discount rate (SDR)** established by the National Economic and Development Authority Investment Coordination Committee (NEDA ICC, 2016), pricing materials at verified Metro Manila retail value-added tax (VAT)-inclusive rates without custom conversion factors (`SERF`/`SWRF`) while valuing volunteer labor at 100% of the statutory ₱755.00/day NCR-27/NCR-28 non-agriculture minimum wage (Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026a, 2026b). Over five years, the discounted cash-flow (DCF) model returns a simple payback of **19.3 months** (**22.2 months** discounted at 10%), a net present value (NPV) of **₱19,424.19** (remaining positive at **₱21,234.86** at 8% and **₱15,491.52** at 15%, and **₱15,963.11** under a 12% VAT-stripped sensitivity), a primary discounted benefit-cost ratio (BCR; present value [PV] of benefits over PV of costs, `PV_B / PV_C`) of **1.28** (**1.35** undiscounted gross benefit over five-year total cost of ownership [TCO] of **₱87,361.33**), and an internal rate of return (IRR) of **55%** (`54.63%` exact). Base CAPEX (`₱14,588.00`) assumes an existing municipal office `500 VA` uninterruptible power supply (UPS; never a bare Automatic Voltage Regulator [AVR]) is already on hand at Year 0, charging a `₱300.00/yr` replacement reserve; greenfield deployment requiring upfront Year-0 `500 VA` UPS purchase raises CAPEX to **₱16,088.00**, lowers Cash MOOE to **₱10,773.17/yr**, and adjusts Economic NPV to **₱19,061.43** (IRR **50.1%**; or `CAPEX = ₱17,330.50` / Economic NPV **₱17,818.93** with the `₱1,242.50` collection kit). Separately, a dedicated **Barangay 173 Fiscal Cash-Flow DCF** (excluding imputed volunteer labor and assuming zero prior foliar-fertilizer purchases) records a five-year cumulative municipal cash outflow of **₱70,373.83** (`₱14,588.00` CAPEX from the 20% Development Fund plus `₱55,785.83` cumulative MOOE; fiscal cash NPV **-₱56,879.56** at 10%, or **-₱57,242.32** with Year-0 `500 VA` UPS capitalization and **-₱58,484.82** with both UPS and collection kit).

**Critical boundary conditions.** The positive economic investment case is conditional. Under sensitivity testing, the base case (`1.5 h/batch` compressed dry-season minimum labor benchmark) survives down to **46.9% VR** (₱15.02/g Ca) or **15.4 batches/yr** (operating break-even **8.8 batches/yr**), and remains positive under combined Ledger 2 hardware/probe/kit stress testing (upper DualNode `+₱3,500.00` hardware bound `CAPEX = ₱15,588.00` plus `+₱1,242.50` collection kit = `₱16,830.50` total CAPEX, plus four discrete 12-month pH probes in Years 1–4, yielding NPV **₱16,950.99**, `PV_B / PV_C` **1.23**, IRR **43.7%**, and switching VR **48.6%** / **₱15.55/g Ca**). Reconciling the `1.5 h/batch` dry-season minimum labor benchmark against the Operational Feasibility Study's realistic `2.0–2.75 h/batch` volunteer workload reduces NPV to **₱15,131.12–₱8,691.52** (`PV_B / PV_C` `1.20–1.11`, switching VR **49.8%–54.2%**), while adding a monsoon electric food-dehydrator backup (`<= 80 °C`, `+₱2,500.00` CAPEX + `₱176.76/yr` seasonal electricity) yields **₱16,254.13** (`₱7,668.00` combined with `2.5 h/batch`, switching VR **54.8%**). Under the **Full Simultaneous Operational Stack** (`CAPEX = ₱19,330.50` [`₱14,588.00` + `₱1,000.00` DualNode upper + `₱1,242.50` kit + `₱2,500.00` dehydrator], `OPEX = ₱16,133.88/yr` incorporating `2.75 h/batch` labor `+₱2,831.25/yr`, `+₱176.76/yr` dehydrator power, and `-₱1,344.80/yr` calendar reserve replaced by four discrete 12-month probe spikes in Years 1–4), five-year Economic NPV narrows to **₱3,048.27** (`PV_B / PV_C` **1.04**, IRR **15.8%**, switching VR **57.95%** / `₱18.54/g Ca`; or **₱2,685.50** / **58.19%** if Year-0 `500 VA` UPS is also capitalized). However, if WCA is evaluated against low-cost water-soluble **calcium nitrate** (₱1.26–₱2.32/g Ca) or **manual do-it-yourself (DIY) WCA** (₱2.55/g Ca acid-only; ~₱8.10/g Ca labor-inclusive), five-year economic NPV turns strongly negative (**-₱32,134.70 to -₱66,832.45**). Positive economic return on investment (ROI) therefore holds strictly when Eggsfert displaces premium nitrate-free foliar calcium sprays (`₱32–₱40/g Ca`) and clears a **tiered Objective-7 Go/No-Go Deployment Gate**: **`VR >= 54.8%`** under realistic barangay staffing (`2.5–2.75 h/batch`) plus monsoon dehydrator backup, and **`VR >= 58.0%`** (`57.95%` exact) under the **Full Simultaneous Operational Stack** (whereas **`48.6%`** applies **only** if Objective 5 empirically proves `<= 1.5 h/batch` dry-season labor and solar drying avoids electric dehydration).

---

**2. Objectives**

This Cost-Benefit Analysis aims to determine whether the benefits of building and deploying Eggsfert justify its cost. The specific objectives are:

- To state the full, 100%-itemized cost of the DualNode research phase on the same ledger used by the Financial Feasibility Study and Chapters 1–3, and to reconcile that ledger transparently against the legacy proposal subtotal and student top-up funding cap.
- To state separately the capital and operating cost of a deployed DualNode unit, including full itemized annual MOOE consumables (12-month calendar-aged pH probes, buffers, 96 x 1 L high-density polyethylene [HDPE] bottles, mechanical spares, MicroSD cards, and a 500 volt-ampere [VA] uninterruptible power supply [UPS] 5-year replacement reserve—explicitly excluding bare automatic voltage regulators [AVRs]—tested against upfront Year-0 greenfield purchase).
- To value the output of the reactor against a named, price-verified commercial foliar comparator (and test its ₱1,080–₱1,200/L retail band), while benchmarking sensitivity against lower-cost calcium nitrate and manual DIY WCA counterfactuals.
- To quantify the potential labor saved by automating endpoint monitoring over a roughly 29-hour batch, explicitly bounded by current monitoring-only firmware controls (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`), pending `HD01` (`ADS1115`)–`HD05` (`HD06` [`PCF8574`] legacy-SingleNode-only / N/A on DualNode), `DS18B20` Automatic Temperature Compensation (ATC), `OP-UI-01`, `OP-FW-01`, `OP-PW-01`, and `NODE1_ESTOP_HARDWARE_INSTALLED = 0` pre-deployment gates, and Objective 5 time-motion validation, while testing realistic `2.0–3.0 h/batch` volunteer staffing and monsoon electric dehydrator operation.
- To express both the **Financial Market-Price Shadow Valuation (10% NEDA ICC SDR)** and the **Barangay 173 Fiscal Cash-Flow DCF** over Years 0–5 in constant August 2026 pesos with ₱0.00 salvage value, reporting simple and discounted payback, NPV, both BCR conventions (`PV_B / PV_C` and undiscounted gross/TCO), and IRR across 8%, 10%, and 15% discount rates alongside a 12% VAT-stripped economic sensitivity (disclosing uniform `1/1.12` and omitted NEDA `SERF`/`SWRF` scope limits).
- To identify switching values and omitted-cost/calendar-aging stress boundaries (including the Full Simultaneous Operational Stack switching frontier) at which the investment case narrows or fails.
- To establish the return on investment for the funding entity and for the end-user, distinguishing non-cash economic shadow valuation from direct municipal fiscal cash outflows and from regulatory or social benefits.
- To document every substantive revision from superseded drafts with its verified basis.

---

**3. Basis, Scope, and Conventions**

**3.1 Why the Analysis Uses Two Ledgers and Two Appraisal Lenses**

The earliest draft of this document named the barangay as the funding entity and then charged it for atomic absorption spectroscopy (AAS), a tomato pot trial, and titration reagents. Those costs are incurred to satisfy **Objective 4** (30-batch ethylenediaminetetraacetic acid [EDTA] validation), **Objective 5** (`n = 5` manual comparison), and **Objective 7** (agronomic pot trial) of the research (Chapters 1–3); they are not part of the price of a deployed reactor. Separating Ledger 1 (non-recurring research) from Ledger 2 (deployed unit) avoids distorting deployment economics. Within Ledger 2, separating the **Economic Appraisal** (including imputed labor and shadow fertilizer value) from the **Barangay 173 Fiscal Cash-Flow DCF** (actual municipal cash MOOE excluding imputed labor) prevents shadow benefits from masking real local government unit (LGU) cash appropriations. Table 1 summarizes this two-ledger and dual-lens separation.

**Table 1**

*Two-Ledger Separation and Dual Economic-versus-Fiscal Scope*

| Dimension | Ledger 1 — Research phase | Ledger 2 — Deployed unit (Economic & Fiscal) |
| --- | --- | --- |
| **Question answered** | What does it cost to build and prove the DualNode prototype? | What is the economic return vs. Barangay 173's net cash MOOE outlay? |
| **Who pays** | Research group ₱29,500.00 (incl. ₱4,500.00 top-up) + barangay ₱3,000.00 | Barangay 173 or adopting institution |
| **Cost** | ₱32,831.75 total; ₱30,331.75 net cash | ₱14,588.00 capital; ₱14,470.67/yr economic OPEX (₱11,073.17/yr cash MOOE) |
| **Includes** | Itemized DualNode hardware, calibration, EDTA validation, pot trial, `9 x 19 L` feedstock, contingency | DualNode hardware (`A1`) + calibration (`A2`), full MOOE consumables/probe/spares/`500 VA` UPS reserve, Year-3 solenoid |
| **Excludes** | Nothing — full audited research budget | One-off research validation (`A3`), pot trial (`A4`), and research feedstock (`A5`) |
| **Return** | Working DualNode reactor, validated model, and published dataset | Economic: ₱9,055.57 net/yr, NPV ₱19,424.19; Fiscal (zero cash rev.): -₱56,879.56 NPV |
| **Horizon** | Single non-recurring program | Five years (Years 0–5), constant Aug 2026 ₱, ₱0.00 salvage, 10% SDR (8% & 15% tested) |

**3.2 Physical Basis of One Batch**

Every benefit figure in this analysis descends from the design case adopted in the Financial Feasibility Study (summarized in Table 2).

**Table 2**

*Physical and Stoichiometric Basis of One Eggsfert Batch and Annual Throughput*

| Parameter | Value | Basis |
| --- | --- | --- |
| **Vessel** | 5.0 L | Working volume 4.0 L with 20% freeboard for carbon dioxide (`CO2`) foaming |
| **Extractant** | 4.5% w/v commercial cane vinegar (*Suka ng Tubo*) | Food-grade, locally retailed, within the 4.0% to 5.0% w/v band confirmed by Rahouma (2025) and sufficient for conversion per Silva et al. (2026); carbonate-organic acid leaching kinetics follow Raiymbekov et al. (2024). Glacial, synthetic, industrial, and flavored vinegars are outside scope. |
| **Eggshell charged per batch** | 134.2 g dry waste chicken eggshell (primary baseline) | *Gallus gallus domesticus*, white or brown varieties treated identically; ~22.2 eggs at 57.5 g (within the 56.77–66.20 g genotype and hen-age range reported by Wegner et al., 2026) with a 10.5% shell fraction. Clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells are architecturally supported as supplementary profiles in Server and IoT algorithms (`EV09`), subject to breed-dependent purity (75%–94% `CaCO3`) and mass adjustment (e.g., 140.1 g at 91% purity). Salted duck eggs (*itlog na maalat*), pidan, tissue-contaminated *balut* shells, and non-eggshell carbonates (bone, clam, oyster shell) are strictly excluded. |
| **Eggshell purity** | 95% calcium carbonate (chicken baseline) | Adopted at the top of the ~94% `CaCO3` range characterized by Kalaycı et al. (2025) alongside ~1% `MgCO3`, 1% `Ca3(PO4)2`, and 4% organic matter. Comparative poultry studies confirm inter-species and hen-age shell differences across chicken, quail, and duck (Kalaycı et al., 2025; Kalbarczyk et al., 2022; Zhang et al., 2022), requiring lot-specific assay rather than a universal purity default (with lower-purity duck lots modeled down to a 75% `CaCO3` sensitivity floor in Section 9.2). |
| **Acid conversion** | 85% of 4.0 L acid capacity | `0.85 x 60.0649 g = 51.0552 g Ca`, positioned between the 76% isolated quail-shell calcium acetate yield observed by Menglieva et al. (2024) and stoichiometric completion (see also calcium acetate synthesis in Memar & Manteghian, 2024), corresponding to ~100% stoichiometric conversion of the 134.2 g shell charge at 95% purity (`51.0515 g Ca`, leaving `27.01 g` unreacted acetic acid = `15.01%` of initial `180.00 g` acid, or `17.66%` stoichiometric excess). Shell conversion (`X_B`) and acid conversion (`X_A`) are tracked separately on the limiting-reagent basis. |
| **Elemental calcium yielded** | 51.06 g per batch | Design case (`51.0552 g` unrounded) |
| **Concentrate strength** | 12.76 g Ca per liter | 51.0552 g in 4.0 L |
| **Ready-to-use spray per batch** | 2,000 L nominal (`2,004 L` exact) | At the 1:500 field dilution (`1` part concentrate + `500` parts water, dilution factor `D = 501`) |
| **Batches per year, deployed** | 24 | Two per month, base case |
| **Eggshell consumed per year** | 3.22 kg | `134.2 g x 24 batches = 3.2208 kg` |
| **Calcium produced per year** | 1,225.32 g | `51.0552 g x 24 batches` (`1,225.3248 g` exact) |

*Note.* Per-batch calcium is printed as `51.06 g` for legibility; annual totals and gross benefits are computed from the unrounded 85%-acid-capacity value of `51.0552 g` (`51.0552 x 24 = 1,225.3248 g`, printed `1,225.32 g`), which differs by `0.0037 g/batch` from the shell-limited basis (`51.0515 g Ca`) used in Section 9.2 multi-species sensitivity. Nominal spray volume (`2,000 L/batch` = `48,000 L/yr`) reflects `4.0 L x 500`, whereas exact total mixed spray volume at `D = 501` (`1:500` volumetric dilution) is `2,004 L/batch` (`48,096 L/yr`).

**3.3 Valuation Conventions**

Table 3 establishes the valuation, discounting, replacement, labor, and deployment-gate conventions governing Ledger 2.

**Table 3**

*Valuation, Discounting, Price-Base, and Salvage Conventions*

| Convention | Value adopted |
| --- | --- |
| **Appraisal horizon** | Five years (Years 0–5) for the deployed unit |
| **Price base and valuation lens** | Constant August 2026 PHP (₱) in real terms; **Financial Market-Price Shadow Valuation at 10% NEDA ICC SDR** (verified Metro Manila VAT-inclusive retail benchmarks without NEDA Shadow Exchange Rate [`SERF = 1.20` on imported electronics] or Shadow Wage Rate [`SWRF < 1.0` on volunteer labor] conversion factors, paired with 100% statutory NCR-27/NCR-28 minimum wage; **12% VAT-stripped sensitivity** tested in Table 25 as a uniform `1/1.12` approximation) |
| **Terminal salvage value** | **₱0.00 at Year 5** (conservative end-of-life convention; disposal cost assumed offset by power supply unit [PSU]/enclosure scrap) |
| **Discount rate** | 10% real social discount rate, the official Philippine public-sector rate (NEDA ICC, 2016); 8% and 15% also tested in Section 7.4 |
| **Periodic and calendar replacements** | Solenoid valve (`₱420.00`) charged in Year 3; pH electrode (`₱1,681.00`) budgeted on a strictly **12-month calendar replacement schedule** (`4 x ₱1,681.00` across Years 1–4, averaging `₱1,344.80/yr` over 5 yr within the `min(150 batches, 12–18 mo)` probe specification) in fixed OPEX (removing batch-count double counting) and stress-tested as discrete Year 1–4 cash spikes in Section 8.4; `500 VA` UPS (`₱1,500.00`, excluding bare AVRs) modeled as a 5-year replacement reserve (`₱300.00/yr`) assuming an existing municipal office UPS at Year 0, and tested as an upfront Year-0 greenfield CAPEX purchase in Section 8.4 |
| **Labor rate** | ₱755.00 per day, equal to ₱94.375/h (printed ₱94.38/h), under Wage Order No. NCR-27 (effective July 25, 2026) and Wage Order No. NCR-28 (effective September 26, 2026, maintaining ₱755.00/day non-agriculture; Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026a, 2026b); included in Economic DCF (`1.5 h/batch` dry-season minimum benchmark vs. `2.0–2.75 h/batch` realistic workload tested in Table 25), **excluded** in Barangay 173 Fiscal Cash-Flow DCF |
| **Feedstock cost** | ₱0.00 — waste eggshell is obtained without payment under the take-back partnership; collection and preparation are charged as imputed labor in the Economic DCF |
| **Value retention on output** | 60% base case (**unverified *ex-ante* threshold hypothesis**, not an empirical finding, pending Objective 7 pot trials against boron-containing chelated `NutriHydro`); 40% conservative and 80% optimistic in Section 8.1; 30%, manual DIY WCA, `Ca(NO3)2` counterfactuals, and `₱1,080–₱1,200/L` comparator bands tested in Sections 8.2 and 8.4, with a **tiered Objective-7 deployment gate** (`>= 54.8%` VR realistic staffing + dehydrator; `>= 58.0%` Full Simultaneous Operational Stack; `48.6%` only if Objective 5 proves `<= 1.5 h/batch` dry-season labor) |
| **Software and licensing** | ₱0.00 in the research phase (free tiers); deployed unit carries ₱2,964.48/yr standalone backend allowance inside annual fixed cost |

**3.4 Reconciliation with the Approved Proposal**

The approved proposal published a subtotal of `₱16,917.00`. That figure omitted whole categories of expenditure and resolved several ranges at their lower bound. A full un-rescoped audit—pricing commercial laboratory glassware (`₱6,000.00` per Chapters 1–3, Table 3.4.1), bundled external AAS (`₱4,750.00`), DualNode hardware, calibration, full 40-batch discrete carboy feedstock, and 10% contingency—raised total project cost to `₱42,156.75`. A deliberate re-scope (withdrawing external AAS in favor of EDTA titration with Patton-Reeder indicator, securing `₱2,500.00` of university glassware on loan, and reusing the calibrated reactor load cell and campus drying oven) then brought the total down to the locked DualNode Ledger 1 total of **₱32,831.75 gross (`₱30,331.75` net cash)**. Table 4 restores all three transition steps explicitly.

**Table 4**

*Three-Stage Budget Transition from Approved Proposal to Locked DualNode Ledger 1 Total*

| Stage | Gross Total (₱) | Net Cash (₱) | What Changed at This Stage |
| --- | ---: | ---: | --- |
| **1. As published in the proposal** | 16,917.00 | 16,917.00 | Omitted calibration (`A2`), feedstock (`A5`), contingency (`A7`), in-kind glassware valuation, DualNode hardware, and Objective 5 runs |
| **2. Full un-rescoped audit peak** | 42,156.75 | 42,156.75 | Added DualNode `A1` (`₱12,246.00`), `A2` (`₱2,342.00`), cash reagent `A3` (`₱4,950.00`) + commercial glassware (`₱6,000.00`) + bundled external AAS (`₱4,750.00`), `A4` (`₱2,470.00`), `9 x 19 L` `A5` (`₱5,566.32`), plus 10% contingency (`₱3,832.43`) |
| **3. Re-scoped & locked Ledger 1 total** | **32,831.75** | **30,331.75** | Withdrew bundled AAS (`-₱4,750.00`) in favor of Patton-Reeder EDTA titration, replaced purchased glassware (`₱6,000.00`) with university loan (`₱2,500.00` in-kind), retained all 40 research batches (`30` Obj. 4 + `5` blanks + `5` Obj. 5 manual) and 10% net-base contingency (`₱2,757.43`) |

All thirty paired validation batches required by Objective 4 and all five manual comparison batches required by Objective 5 survive the re-scope. Table 5 summarizes every revision across drafts.

**Table 5**

*Summary of Substantive Revisions Across Appraisal Editions*

| Element | Superseded Draft | Adopted Governing DualNode Revision | Source / Basis |
| --- | --- | --- | --- |
| Appraisal structure | Single mixed ledger charging research validation to barangay | Two separate ledgers (Ledger 1 research vs. Ledger 2 deployed) + separated Economic vs. Fiscal DCF | Section 3.1; Financial Feasibility Study Sec. 1 |
| Hardware baseline & `A1–A5` itemization | SingleNode `A1 = ₱9,746.00`; unitemized sub-schedules with circular cross-attribution | Governing DualNode v1 (`A1 = ₱12,246.00`, 25 itemized lines; `CAPEX = ₱14,588.00`); 100% itemized `A1–A5` | Section 4.1; Financial Feasibility Tables 2–4 |
| Research feedstock (`A5`) & funding cap | `35` batches pro-rated (`₱4,557.00`); ₱28,000.00 cap | `40` batches (`35` auto + `5` Obj. 5 manual) in `9 x 19 L` carboys (`₱5,566.32`; `8 x 19 L = ₱4,947.84` + 9th carboy) + `₱4,500.00` student top-up (`₱32,500.00` secured) | Section 4.1–4.2; Chapters 1–3 Obj. 4–5 |
| Annual MOOE consumables | Unitemized `₱1,500/yr` buffer; batch-count probe amortization | Itemized `₱4,944.80/yr` consumables/maintenance (12-month `₱1,681` probes `₱1,344.80/yr` over Yr 1–4, buffers `₱780/yr`, `96 x 1 L` HDPE bottles `₱1,920/yr`, spares `₱400/yr`, SD `₱200/yr`, `500 VA` UPS 5-year replacement reserve `₱300/yr`) | Section 5.2; Financial Feasibility Table 8 |
| 6-unit cluster & Year-5 cell | Duplicated `A2` 6x; Year-5 cluster cell printed cumulative PV instead of Year-5 PV | Single shared `A2` (`₱75,818.00` CAPEX, co-located caveat); Year-5 Cluster PV fixed (`₱42,940.33`; sum `₱184,443.69`); `288,000 L/yr` absorption bounded | Section 7.3; Financial Feasibility Sec. 6 |
| Stress-test table & worst-case frontier | Missing `PV_B/PV_C` and `IRR` columns; omitted labor, dehydrator, VAT-stripped, Year-0 UPS, and reusable-jug rows | All columns completed plus labor (`2.0–3.0 h/batch`), monsoon dehydrator (`<= 80 °C`), 12% VAT-stripped, Year-0 UPS/kit, reusable-jug, **Full Simultaneous Operational Stack** (`CAPEX ₱19,330.50`, `OPEX ₱16,133.88/yr`, switching VR `57.95%`), `₱1,080–₱1,200/L` comparator bands, and tiered Objective-7 gate (`>= 54.8%` / `>= 58.0%`) | Section 8.4; Financial Feasibility Table 15 |

---

**4. Ledger 1 — Cost of the Research Phase**

**4.1 Fully Itemized Cost Schedule (`A1`–`A7`)**

Table 6 consolidates the 100%-itemized DualNode hardware (`A1`, 20 grouped clauses consolidating all 25 itemized BOM lines in the Financial Feasibility Study Table 2 totaling ₱12,246.00; zero circular attribution), calibration (`A2`, 3 lines totaling ₱2,342.00), EDTA analytical validation (`A3`, 7 lines totaling ₱7,450.00 including Objective 5's 15 additional titrations), tomato pot trial (`A4`, 6 lines totaling ₱2,470.00), and discrete 19 L carboy feedstock (`A5`, `9 x 19 L = ₱5,566.32`) summarized in the Financial Feasibility Study (Tables 2–4).

**Table 6**

*Governing DualNode v1 Ledger 1 Research-Phase Cost Schedule*

| Line | Itemized Content | Amount (₱) |
| --- | --- | ---: |
| **A1 Reactor hardware (DualNode v1)** | 2x `ESP32-S3-DevKitC-1 N16R8` (`₱1,190`), 4.0-in ST7796S Serial Peripheral Interface (SPI) thin-film transistor (TFT) + FT6336 touch (`₱1,950`), 5 kg load cell + `HX711` (`₱205`), `PH-4502C` + `E201-BNC` kit (`₱2,078`), `ADS1115` `HD01` + `2:1` divider & decoupling (`₱260`; pending `I2C` integration—active bench reads native `GPIO 7`), `DS18B20` (`₱155`), MicroSD + `8 GB` card (`₱265`), `5840-31ZY` crusher + `L298N` (`₱534`), `PwmAgitator` motor + driver (`₱750`), `INTLLAB` peristaltic pump (`₱435`), 12 V normally closed (NC) solenoid (`₱390`) + manual bypass ball valve (`₱240`), 80-mesh filter (`₱240`), 4-ch relay (`₱110`), NC emergency-stop (E-stop) switch (`₱220`; `NODE1_ESTOP_HARDWARE_INSTALLED = 0` pending), 12 V 15 A switched-mode power supply (SMPS) + 2x `LM2596` + flybacks (`₱764`), 5 L polypropylene (PP) conical vessel (`₱185`), silicone tubing (`₱275`), dual-node enclosure/grommets (`₱920`), Universal Asynchronous Receiver-Transmitter 1 (`UART1`)/star-ground wiring (`₱780`), fasteners (`₱300`) | 12,246.00 |
| **A2 Metrological calibration** | Traceable calibration mass set (`₱1,450`), reference pH `4.01/7.00/10.00` buffers + `3 M KCl` (`₱592`), reference thermometer check (`₱300`) | 2,342.00 |
| **A3 Analytical validation** | EDTA `50 g` (`₱900`), `NaOH` `500 g` (`₱530`), Patton-Reeder (Chemical Abstracts Service [`CAS`] `3737-95-9`) `25 g` (`₱900`), `CaCO3` `250 g` (`₱900`), distilled water `20 L` (`₱400`), filter paper/funnels/blanks + Obj. 5 `+15` titration vials (`₱1,320`), plus in-kind university glassware loan (`₱2,500`) | 7,450.00 |
| **A4 Agronomic pot trial** | *Super Pope* tomato seeds (`₱150`), 50 planting bags (`₱175`), 30 L potting mix (`₱450`), NutriHydro CalBor Supreme 1 L control (`₱1,080`), 14-14-14 `500 g` (`₱265`), sprayer & pest control (`₱350`) | 2,470.00 |
| **A5 Reaction feedstock** | `8 x 19 L` (`152 L`) discrete carboys for 35 automated runs (`₱4,947.84`, `+₱390.62` packaging over `₱4,557.22` pro-rated) + 9th `19 L` carboy (`+₱618.48`) covering Obj. 5 `n = 5` manual runs (`20 L`, `₱651.03` pro-rated value) alongside Carboy #8's `12 L` residual (`11 L` spill buffer); eggshell = `₱0.00` | 5,566.32 |
| **A6 Software, cloud, and publishing** | Open-source toolchain and free hosting tiers during research phase | 0.00 |
| **Subtotal (`A1`–`A6`)** | | **30,074.32** |
| **Less glassware provided in kind** | Burette, volumetric flasks, pipettes, and Erlenmeyer flasks loaned by university chemistry laboratory | (2,500.00) |
| **Net cash base** | | **27,574.32** |
| **A7 Contingency** | 10% of the net cash base of ₱27,574.32 | 2,757.43 |
| **TOTAL PROJECT COST (Gross)** | | **32,831.75** |
| **NET CASH REQUIREMENT** | **Total less the in-kind glassware** | **30,331.75** |

*Note.* Prices are verified Metro Manila retail as of August 2026. DualNode `A1` (`₱12,246.00`) represents a `+₱2,500.00` increase over the legacy SingleNode reference (`₱9,746.00`).

**4.2 Funding Reconciliation, Student Top-Up, and Headroom**

Because DualNode hardware (`+₱2,500.00`), Objective 5 manual runs + 15 titrations (`+₱918.48` discrete feedstock + reagents), and whole-carboy purchasing (`+₱390.62` over the `₱4,557.22` pro-rated 35-batch basis) push the net cash requirement (`₱30,331.75`) above the original ₱28,000.00 funding cap by `₱2,331.75` (after contingency and legacy buffer offsets), Table 7 records the explicit **₱4,500.00 student group top-up** (₱900.00 per member across five researchers) that restores positive cash headroom and contingency protection.

**Table 7**

*Ledger 1 Secured Funding Reconciliation and Cash Headroom*

| Source | Amount (₱) |
| --- | ---: |
| Research group base contribution | 25,000.00 |
| Student group top-up (5 members x ₱900.00, DualNode & Obj. 5 reconciliation) | 4,500.00 |
| Barangay counterpart contribution | 3,000.00 |
| **Total reconciled funding secured** | **32,500.00** |
| Less net cash requirement | (30,331.75) |
| **Unallocated cash headroom** | **2,168.25** |

No external financing, loan, or unverified grant is required at any point in the research phase.

**4.3 Contingency and Its First Committed Call**

The ₱2,757.43 contingency has one committed drawdown. The feedstock take-back scheme requires a collection and solar-drying kit costing ₱1,242.50: four 10 L food-grade pails, one 20 L transport pail, five labels, two covered mesh drying trays, liners, and a chain-of-custody logbook. No separate weighing scale is purchased because the calibrated reactor load cell (`A2`) serves as the balance, and no oven is purchased because research drying uses sun exposure followed by an in-kind campus laboratory oven. After this call, **₱1,514.93 of uncommitted contingency remains** (5.49% of net base), yielding **₱3,683.18** in combined liquid buffer (`₱1,514.93` uncommitted contingency + `₱2,168.25` cash headroom).

**4.4 What Ledger 1 Returns**

The research phase is not expected to return cash and is not appraised as though it should. Its return is a working DualNode reactor whose capital cost carries forward into Ledger 2, a soft-sensor concentration model validated against Patton-Reeder EDTA titration across 30 paired automated batches (`Objective 4`) plus 5 paired manual comparisons (`Objective 5`), a 50-pot tomato agronomic result (`Objective 7`), and an open CC BY 4.0 dataset. Crucially, Ledger 2 Year-0 commercial CAPEX (`₱14,588.00`) and all downstream counterfactual comparisons assume that ongoing Phase-2 soft-sensor wiring and commissioning gates—`HD01` (`ADS1115` I2C pins/driver), replacing Wave-1 `0.0F`/`1.0F` sensor calibration defaults, wiring `evap()`/`ScalarRLS` for live `calcium_estimate_g` and `eta_s`, `OP-UI-01`, `OP-FW-01`, and `OP-PW-01`—complete during Ledger 1 prior to barangay turnover.

---

**5. Ledger 2 — Cost of a Deployed Unit**

**5.1 Capital Cost**

Table 8 states the replicable Year-0 unit capital cost carried forward from Ledger 1.

**Table 8**

*Ledger 2 Replicable DualNode Unit Capital Expenditure (Year 0)*

| Component | Amount (₱) |
| --- | ---: |
| `A1` Reactor hardware (DualNode `ESP32-S3-N16R8` governing v1 baseline) | 12,246.00 |
| `A2` Metrological calibration (traceable weights, reference buffers, verification) | 2,342.00 |
| **Replicable unit capital cost (CAPEX)** | **14,588.00** |

Nothing else in Ledger 1 recurs when a further unit is built. Sensitivity for adding the ₱1,242.50 collection kit to Ledger 2 CAPEX (`₱15,830.50`), moving the `500 VA` UPS (`₱1,500.00`) to Year-0 CAPEX (`₱16,088.00` alone; `₱17,330.50` with the collection kit), adding a monsoon electric dehydrator (`+₱2,500.00` -> `₱17,088.00`), and testing the upper DualNode price bound (`+₱3,500.00` over SingleNode -> `₱15,588.00`) is reported in Section 8.4 (Table 25).

**5.2 Operating Cost and Reconciled MOOE Consumables**

Variable cost per batch (Table 9) includes cane vinegar, active plus 29 h continuous DualNode standby electricity, per-batch pH calibration buffers, and four 1 L child-capped HDPE bottles with waterproof dosing labels, plus imputed labor in the Economic DCF. Notice that the base economic model adopts `1.5 h/batch` (`1.0 h` active operator attendance + `0.5 h` feedstock prep/admin) as a compressed dry-season minimum benchmark and treats `24 batches/yr` as a steady-state Year-1 onward capacity benchmark (assuming Year-0 Ledger 1 commissioning completes before Year-1 operation); the Operational Feasibility Study budgets `2.0–2.75 h/batch` for realistic barangay volunteer staffing (`1.0–1.5 h` prep + `1.0–1.25 h` attendance including `15–20 min` post-batch clean-in-place [CIP] cleanup) while physical actuation remains disabled (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, pending `HD01` [`ADS1115`]–`HD05` [`HD06` `PCF8574` legacy-SingleNode-only], `DS18B20` ATC, `OP-UI-01`, `OP-FW-01`, `OP-PW-01`, and `NODE1_ESTOP_HARDWARE_INSTALLED = 0`), which is explicitly stress-tested across `2.0–3.0 h/batch` in Table 25. Fixed annual costs (Table 10) budget standalone cloud hosting alongside a strictly **12-month calendar replacement schedule** for pH probes (`4 x ₱1,681.00` in Years 1–4, averaging `₱1,344.80/yr` over 5 yr within the `min(150 batches, 12–18 mo)` probe specification), mechanical spares, annual MicroSD card replacements, and a `500 VA` UPS 5-year replacement reserve (`₱300.00/yr` assuming an existing municipal office UPS at Year 0, explicitly excluding bare AVRs; greenfield deployment requires upfront Year-0 `₱1,500.00` purchase with `₱0/yr` MOOE reserve, shifting `CAPEX = ₱16,088.00` and `Cash MOOE = ₱10,773.17/yr` in Fiscal and Table 25 sensitivity).

**Table 9**

*Variable Operating Cost per Batch (DualNode v1 Baseline)*

| Component | Basis | Amount (₱) |
| --- | --- | ---: |
| Cane vinegar | 4.0 L at ₱32.5516/L (₱618.48 per 19 L carboy; `₱130.2063` exact) | 130.21 |
| Waste eggshell | 134.2 g, obtained free under take-back partnership | 0.00 |
| Electricity (active + 29 h standby) | `0.0083 kWh` active (`₱0.1223`) + `29 h` DualNode standby (`~3.51 W` unbenchmarked planning estimate pending wattmeter verification = `0.1018 kWh` -> `₱1.5000`; `10 W` standby sensitivity = `~₱4.27/batch` standby [`₱4.39/batch` total], `+₱66.52/yr`, `-₱252.17` 5-yr NPV) at Manila Electric Company (Meralco) August 2026 residential rate (~₱14.73/kWh; `0.0083 x 14.73 + 1.5000 = ₱1.622259` unrounded) | 1.62 |
| pH buffers, `3 M KCl`, & distilled rinse | `pH 4.01/7.00/10.00` cups, storage solution & rinse (`₱780.00/yr` at 24 batches) | 32.50 |
| Packaging (`4 x 1 L` HDPE + labels) | `4 x ₱18.00` child-capped opaque HDPE bottles + `4 x ₱2.00` labels (`₱1,920.00/yr` at 24 batches) | 80.00 |
| *Cash variable cost per batch* | *Excludes imputed labor (`₱244.3286` exact; matches printed cash sum)* | *244.33* |
| Operator attendance | `1.0 h` dry-season minimum benchmark at ₱94.375/h (printed ₱94.38, Wage Order No. NCR-27 / NCR-28 [RTWPB-NCR, 2026a, 2026b]; realistic `1.0–1.25 h` incl. CIP tested in Table 25) | 94.38 |
| Feedstock collection and preparation | `0.5 h` dry-season minimum benchmark at ₱94.375/h (printed ₱47.19, RTWPB-NCR, 2026a, 2026b; realistic `1.0–1.5 h` tested in Table 25) | 47.19 |
| **Total variable cost per batch (Economic)** | **Unrounded exact: `₱385.8911`** | **385.89** |

*Note.* Printed Table 9 line items sum to `₱385.90` (`244.33 + 94.38 + 47.19`) rather than `₱385.89` (`₱385.8911` unrounded) due to half-centavo rounding on imputed labor (`₱94.3750 + ₱47.1875 = ₱141.5625`). Consistent with the Operational Feasibility Study, sodium hypochlorite (`NaOCl`) household bleach is strictly excluded from both Ledger 1 and Ledger 2 BOMs under the zero-tolerance chlorine gas (`Cl2`) ban (banning `NaOCl` + `CH3COOH` co-location), with sanitization performed via the `boiling-water` + air-dry protocol. Recurring Barangay site outlays for mandatory personal protective equipment (PPE: chemical splash goggles, N95 particulate masks, nitrile gloves), Step-1 `boiling-water` sanitization energy, and `15–20 min` CIP potable vessel rinse water are treated as barangay facility/EHS overheads outside Table 9's reactor consumables; an illustrative `~₱15–₱35/batch` (`₱360–₱840/yr`, `-₱1,364.68` to `-₱3,184.26` five-year PV) sensitivity keeps Base Economic NPV positive (`₱18,059.50–₱16,239.92`) while compressing the `₱3,048.27` Full Simultaneous Operational Stack NPV to `₱1,683.58` to `-₱136.00` unless absorbed by existing LGU utility and PPE lines.

**Table 10**

*Annual Fixed Operating Cost and Total Annual OPEX at 24 Batches/Year (Economic vs. Cash MOOE)*

| Component | Basis / Itemization | Annual (₱/yr) |
| --- | --- | ---: |
| Backend and data services | Starter virtual machine (VM) & database allocation: managed PostgreSQL database, FastAPI cloud worker with Transport Layer Security (TLS) hosting, and push notification relay (`₱247.04/mo`) | 2,964.48 |
| pH probe calendar replacement (`12-month schedule`) | `4` probes x `₱1,681.00` replaced annually in Years 1–4 over `5 yr` (`min(150 batches, 12–18 mo)` spec; a 15–18 mo cycle uses 3 probes) | 1,344.80 |
| Mechanical spares & neutralization | `4x6 mm` silicone tubing (`₱180`), `80-mesh` gaskets (`₱120`), `NaHCO3`/lime (`₱100`) | 400.00 |
| MicroSD card replacement | `1 x 8 GB` Class 10 card per year | 200.00 |
| `500 VA` UPS 5-year replacement reserve | Base model (`₱1,500.00` unit / `5 yr`, assuming existing municipal office UPS; bare AVRs excluded); greenfield Year-0 purchase raises CAPEX to `₱16,088.00` with `₱0/yr` MOOE reserve (Table 25) | 300.00 |
| **Total annual fixed cost (1 unit)** | **Cloud (`₱2,964.48`) + fixed hardware/probe maintenance (`₱2,244.80`)** | **5,209.28** |
| Variable cash (`24 batches x ₱244.3286`) | Vinegar (`₱3,124.95`) + elec. (`₱38.93`, from `24 x ₱1.622259`) + buffers (`₱780.00`) + `96` HDPE/labels (`₱1,920.00`) | 5,863.89 |
| **Total Annual Cash MOOE (`24 batches/yr`)** | **Out-of-pocket municipal cash (excludes imputed labor)** | **11,073.17** |
| Imputed labor (`24 batches x ₱141.5625`) | `36.0 h/yr` dry-season benchmark (`1.5 h/batch` at ₱94.375/h, Wage Order No. NCR-27 / NCR-28 [RTWPB-NCR, 2026a, 2026b]; `2.0–3.0 h/batch` tested in Table 25) | 3,397.50 |
| **Total Annual Economic OPEX (`24 batches/yr`)** | **Unrounded exact: `₱14,470.6658`** | **14,470.67** |

*Note on Non-Cloud Consumables & Sanitization/PPE MOOE:* Combining batch-scaled buffers (`₱780.00/yr`) and `96 x 1 L` HDPE bottles/labels (`₱1,920.00/yr`) with fixed probe (`₱1,344.80/yr`), spares (`₱400.00/yr`), SD card (`₱200.00/yr`), and `500 VA` UPS reserve (`₱300.00/yr`) totals **₱4,944.80/yr**, superseding the prior unitemized `₱1,500.00/yr` allowance. Under the zero-tolerance `NaOCl` bleach exclusion (`Cl2` gas ban), sanitization uses `boiling-water` + air-dry only; recurring barangay MOOE sensitivity for mandatory PPE (goggles, N95, nitrile gloves), Step-1 boiling-water energy, and `15–20 min` CIP potable rinse water (`~₱360–₱840/yr`, `-₱1,364.68` to `-₱3,184.26` 5-yr PV) is disclosed in Table 9 and Table 26.

**5.3 Five-Year Total Cost of Ownership**

Table 11 itemizes the five-year total cost of ownership across all 120 base-case batches.

**Table 11**

*Five-Year Total Cost of Ownership (Single DualNode Unit, 120 Batches)*

| Component | Basis | Amount (₱) | Share |
| --- | --- | ---: | ---: |
| Capital cost (`A1 + A2`) | Year 0 DualNode reactor + calibration | 14,588.00 | 16.70% |
| Cane vinegar | 120 batches over five years | 15,624.76 | 17.89% |
| Electricity (active + 29 h standby) | `120 x ₱1.622259` exact (`₱194.68` using rounded `₱1.6223`) | 194.67 | 0.22% |
| pH buffers, `3 M KCl`, & distilled rinse | `120 x ₱32.50` (`₱780.00/yr x 5`) | 3,900.00 | 4.46% |
| Packaging (`480 x 1 L` HDPE + labels) | `120 x ₱80.00` (`₱1,920.00/yr x 5`) | 9,600.00 | 10.99% |
| pH probe calendar replacements | `4 x ₱1,681.00` over 5 yr (`₱1,344.80/yr x 5`, 12-mo Yr 1–4 schedule) | 6,724.00 | 7.70% |
| Solenoid valve replacement | Year 3 (conservative upper-bound allowance within `₱350–₱427` retail band; `₱390.00` in `A1`) | 420.00 | 0.48% |
| Mechanical spares, SD cards & `500 VA` UPS reserve | `₱900.00/yr x 5` (base reserve; greenfield Year-0 UPS shift in Table 25) | 4,500.00 | 5.15% |
| Backend and data services | Standalone unit, `₱2,964.48/yr x 5` | 14,822.40 | 16.97% |
| Labor (imputed) | `120 x 1.5 h x ₱94.375/h` (dry-season minimum benchmark) | 16,987.50 | 19.45% |
| **Five-year total cost of ownership (TCO)** | **Matches `CAPEX + 5 x OPEX + Year-3 solenoid` identically** | **87,361.33** | **100.00%** |
| **Cost per gram of calcium** | **Over `6,126.62 g Ca` produced in five years** | **₱14.26** | |

*Note.* Individual component shares round to `100.01%` (`16.70 + 17.89 + 0.22 + 4.46 + 10.99 + 7.70 + 0.48 + 5.15 + 16.97 + 19.45`) due to two-decimal rounding against the exact `100.00%` total.

**5.4 Unit Cost of Output**

Table 12 normalizes these unit costs per gram of elemental calcium and per liter of ready-to-use spray.

**Table 12**

*Normalized Unit Cost of Output (DualNode v1 Base Case)*

| Measure | Value | Basis |
| --- | ---: | --- |
| **Cash variable cost per liter of ready-to-use spray (1:500)** | ₱0.1222 / **₱0.1219** | ₱244.33 cash variable cost per batch over `2,000 L` nominal (`₱0.1222/L`) vs. **`2,004 L` exact (`D = 501`, `₱0.1219/L`)**; full variable `₱0.1929/L` nominal vs. **`₱0.1926/L` exact**; 5-yr TCO `₱0.3640/L` nominal vs. **`₱0.3633/L` exact**; annual cash MOOE `₱0.2307/L` (`48,000 L/yr`) vs. **`₱0.2302/L` (`48,096 L/yr`)** |
| **Fully loaded TCO per gram of calcium** | ₱14.26 | Five-year TCO (`₱87,361.33`) over `6,126.62 g Ca` (`₱7.56/g` variable; `₱4.79/g` cash) |
| **Commercial comparator cost per gram of calcium** | ₱32.00 | NutriHydro NH Bio CalBor Supreme, verified low-end retail (`₱960.00/L` at 3.0% Ca) |

---

**6. Benefit Analysis and Return on Investment**

**6.1 Basis of Valuation**

This analysis values Eggsfert output against a named, August 2026 price-verified commercial foliar comparator and applies a VR discount because unformulated calcium acetate solution is not a perfect substitute for a branded chelated formulation. Foliar calcium sprays mitigate tomato blossom-end rot (Karlsons et al., 2023; Wu et al., 2025), and field comparison in South Cotabato showed eggshell-derived calcium sources reduced blossom-end rot incidence alongside commercial calcium nitrate (Laborte & Hitalia, 2025). Table 13 summarizes the verified August 2026 commercial and DIY calcium comparator benchmarks.

**Table 13**

*Commercial and DIY Calcium Comparator Benchmarks (August 2026 Metro Manila Prices)*

| Comparator | Price and Strength | Cost per Gram of Ca |
| --- | --- | ---: |
| **NutriHydro NH Bio CalBor Supreme (adopted foliar comparator)** | ₱960.00/L at 3.0% chelated calcium, verified low end of ₱960–₱1,200/L retail band (Chapters 1–3 Table 3.4.1 records ₱1,080.00/L = ₱36.00/g Ca for research pack) | **₱32.00** (band ₱32.00–₱40.00) |
| **Manual DIY WCA (home/barangay recipe)** | ₱130.21/batch vinegar only; ₱413.33/batch incl. 3.0 h NCR-27/NCR-28 labor (`₱283.13`), without measured concentration | **₱2.55** (acid only) / **₱8.10** (labor-incl.) |
| **Calcium nitrate (`Ca(NO3)2`), water soluble** | ₱12,000–₱22,000 per 50 kg specialty greenhouse-grade soluble bag (19% Ca; ₱240–₱440/kg); ₱120 per 1 kg split-lot retail garden repack (commodity prills) | **₱1.26–₱2.32** (**₱0.63** repack) |
| **Commercial eggshell powder** | ₱475 per 2 kg at 37.5% Ca (insoluble solid soil amendment) | **₱0.63** |

The adopted comparator is the chelated foliar product (`₱32.00/g Ca`). A **60% *ex-ante* target VR factor** (`₱19.20/g Ca`) is applied strictly as an **unverified *ex-ante* threshold hypothesis** (not an empirical finding) to recognize that Eggsfert produces an unformulated calcium acetate solution (`pH >= 5.20` firmware release floor / `pH_eq ~ 5.51` equilibrium vs. the pH 7.2–8.2 10% w/v pharmacopoeial calcium acetate benchmark in British Pharmacopoeia Commission, 2025). Critically, **`NutriHydro NH Bio CalBor Supreme` contains boron and chelation**, whereas Eggsfert WCA contains **neither boron nor chelators** and carries no commercial registration. Because the switching margin is narrow—**46.9% VR** in the base case and **48.6% VR** in the combined hardware/probe/kit stack (`1.5 h/batch` dry-season minimum), rising to **54.8% VR** under realistic `2.5 h/batch` staffing + monsoon dehydrator backup and **57.95% VR** (`₱18.54/g Ca`) under the **Full Simultaneous Operational Stack**—Objective 7 pot trials govern a **tiered Go/No-Go Deployment Gate**: deployment requires **`VR >= 54.8%`** under realistic barangay staffing + monsoon dehydrator backup and **`VR >= 58.0%`** under the **Full Simultaneous Operational Stack** (whereas `48.6%` applies **only** if Objective 5 empirically proves `<= 1.5 h/batch` dry-season labor and solar drying avoids electric dehydration). Section 8.2 explicitly tests lower retention (40% and 30%) as well as calcium nitrate and manual DIY WCA counterfactuals, and Table 25 tests the `₱1,080–₱1,200/L` (`₱36–₱40/g Ca`) comparator band and stripping 12% VAT transfers from `NutriHydro` (`₱28.57/g Ca` VAT-ex; `₱17.14/g Ca` at 60% VR) and capital/operating inputs.

**6.2 Displaced Fertilizer Benefit**

Table 14 computes the annual displaced foliar fertilizer benefit under the 24-batch base case.

**Table 14**

*Annual Displaced Foliar Fertilizer Valuation (Base Case: 24 Batches/Year, 60% Target VR)*

| Parameter | Value | Calculation |
| --- | ---: | --- |
| Eggshell charged per batch | 134.2 g | Design case, Section 3.2 |
| Calcium yielded per batch | 51.06 g | `51.0552 g` unrounded (85% acid capacity / ~100% shell conversion) |
| Batches per year | 24 | Two per month |
| Calcium produced per year | 1,225.32 g | `51.0552 g x 24 = 1,225.3248 g` |
| Commercial value of calcium | ₱32.00/g | NutriHydro NH Bio CalBor Supreme (low-end retail) |
| Value retention | 60% | Unverified *ex-ante* threshold hypothesis pending Objective 7 (tiered gate `>= 54.8%` realistic / `>= 58.0%` full stack; `48.6%` only if `<= 1.5 h/batch`) |
| Effective value | ₱19.20/g | 60% of ₱32.00 |
| **Annual displaced fertilizer benefit** | **₱23,526.24** | `0.85 x 60.064944 g x 24 x ₱19.20` (`₱23,526.2372` exact; `1,225.3248 g x ₱19.20 = ₱23,526.2362` if truncated at 4 decimals) |

**6.3 Labor Displacement Benefit (Conditional; Excluded from Base-Case NPV)**

The reaction runs for roughly 29 hours (Silva et al., 2026). Performed manually, it is estimated to require ~3.0 hours of attendance per batch (`₱283.13/batch` exact at `₱94.375/h`), whereas automated monitoring is designed to reduce active attendance to 1.0 hour (`₱94.38/batch` dry-season minimum benchmark), saving 2.0 hours/batch (`₱188.75/batch` exact, or **₱4,530.00/yr** at 24 batches; `₱4,530.24/yr` using rounded ₱94.38/h). Table 15 summarizes this conditional labor-displacement estimate.

**Table 15**

*Conditional Labor-Displacement Estimate (Excluded from Base-Case DCF)*

| Parameter | Value |
| --- | --- |
| Manual attendance per batch (estimated) | 3.0 h, equal to ₱283.13 (`₱283.125` exact) |
| Eggsfert attendance per batch (dry-season benchmark) | 1.0 h, equal to ₱94.38 (`₱94.375` exact; excludes `0.5 h` prep and `15–20 min` CIP) |
| Labor displaced per batch (conditional) | 2.0 h, equal to ₱188.75 (`₱188.750` exact) |
| **Labor displaced per year at 24 batches (conditional)** | **₱4,530.00** (`₱4,530.24` using rounded ₱94.38/h) |

*Mandatory scope qualifications:* (1) this benefit is **deliberately excluded** from Section 7 DCF (`NPV = ₱19,424.19`); (2) under current firmware (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`), physical drain actuation is compile-time disabled pending mandatory pre-deployment hardware, firmware, and evidence release gates—**`HD01` (`ADS1115` I2C + `2:1` divider), `HD02` (`0–5 kg` load-cell span), `HD03` (gas/foam/venting & containment), `HD04` (crusher stall protection & valve feedback), `HD05` (relay fault & latching NC `EstopInput`; `HD06` [`PCF8574`] applies to legacy SingleNode only / N/A on DualNode), `DS18B20` ATC, `OP-UI-01` (runtime `4.01/7.00` calibration & `requestRecordComplete()`), `OP-FW-01` (non-volatile `sample_seq`/`batch_id` persistence preventing `HTTP 409` head-of-line sync stalls), `OP-PW-01` (cold-reboot persistent state & `SNTP` clock recovery), `NODE1_ESTOP_HARDWARE_INSTALLED = 0`, and `EV01–EV10` (`EV01` vinegar acidity titration, `EV02` shell `CaCO3`/membrane tare assay, `EV03` load-cell creep/`moving` flag/`LossFilter` tuning, `EV04` pH calibration/`DS18B20` ATC/blank `r_evap`, `EV05` `evap()`/aerosol/`CO2` bounds gating `calcium_estimate_g`, `EV06` `arrhenius()`/`ScalarRLS`/`eta_s` endpoint wiring, `EV07` 30-batch EDTA `<= 10% MAPE`, `EV08` Obj. 7 pot trial & tiered VR gate, `EV09` quail/duck multi-species gate, `EV10` archival provenance)**—and Objective 5 time-motion trials have not yet executed; and (3) the Operational Feasibility Study budgets **`2.0–2.75 h/batch`** for total realistic volunteer workload (`1.0–1.5 h` prep + `1.0–1.25 h` attendance including `15–20 min` CIP cleanup), reconciling `1.5 h/batch` as a compressed dry-season minimum benchmark whose full `2.0–3.0 h/batch` range is tested in Table 25.

**6.4 Return on Investment for Barangay 173 (Economic Value vs. Fiscal Cash Outlay)**

- **Shadow economic value vs. municipal cash flow:** Economically, the unit supplies fertilizer with an imputed replacement value of **₱23,526.24/yr**. Under the **Barangay 173 Fiscal Cash-Flow DCF** (Tables 18–19), however, direct municipal **cash savings** arise only to the extent that the barangay would otherwise have spent cash from its MOOE budget on commercial foliar calcium. Given zero verified baseline NutriHydro buyers in local desk records, Barangay 173 incurs a real treasury cash outlay of **₱11,073.17/yr** in recurring MOOE (plus ₱14,588.00 Year-0 CAPEX under the 20% Development Fund and ₱420.00 Year-3 solenoid) totaling **₱70,373.83** over five years (**-₱56,879.56** fiscal cash NPV at 10%).
- **Compliance with solid waste legislation:** Recovering eggshell supports Republic Act No. 9003 (2001) and Regulation No. 99-004 (Metropolitan Manila Development Authority [MMDA], 1999), though direct tipping-fee cash savings are negligible (`₱1.29/yr` for `3.2208 kg/yr` at `₱400/tonne`; `₱64.42/yr` at `₱20/kg` sensitivity).
- **Fertilizer registration and data-privacy boundaries (Barangay 173 deployment):** Consistent with the Operational Feasibility Study, organic-input oversight under Republic Act No. 10068 (2010) sits with the Department of Agriculture – Bureau of Agriculture and Fisheries Standards (DA-BAFS), whereas non-exempt fertilizers fall under Fertilizer and Pesticide Authority (FPA) regulation pursuant to Presidential Decree No. 1144 (1977). Because calcium acetate is not an authorized input under international organic standards, Eggsfert disclaims organic certification and restricts thesis output strictly to the closed Objective 7 pot trial; post-thesis Barangay 173 or LGU public distribution requires resolving FPA/DA-BAFS clearance outside prototype costs. Under the Data Privacy Act of 2012 (Republic Act No. 10173, 2012), coded `BRG-Gxx` records are held by the Research Lead / System Administrator during validation and purged/anonymized at graduation, with post-thesis Data Protection Officer (DPO) custody transferring to the Barangay 173 Secretary (or designated Caloocan LGU DPO) under written informed consent and council Memorandum of Agreement (MOA).
- **Verified production records and food security:** On-device and cloud batch logs document input mass, yield, and concentration, while foliar calcium correction mitigates blossom-end rot in community tomato gardens (Karlsons et al., 2023; Wu et al., 2025).

**6.5 Return on Investment for the Gardener**

The gardener receives concentration-verified liquid calcium fertilizer at no cost (assuming ongoing Phase-2 soft-sensor wiring and commissioning—`HD01`, replacing `0.0F`/`1.0F` defaults, `evap()`/`ScalarRLS`, `OP-UI-01`, `OP-FW-01`, and `OP-PW-01`—completes during Ledger 1 prior to barangay turnover), together with a dilution ratio matched to the measured strength of the batch (with a conservative 15% safety margin per Chapters 1–3, Section 1.4.1). One batch dilutes to 2,000 L nominal (`2,004 L` exact total volume at `1:500` dilution: `1` part concentrate + `500` parts water, dilution factor `D = 501`) of ready-to-use spray, removing the under- or over-application risks of unmeasured home vinegar extracts.

**6.6 Intangible Benefits**

Table 16 summarizes the non-monetized institutional and qualitative benefits.

**Table 16**

*Qualitative and Institutional Benefits*

| Benefit | Description | Impact |
| --- | --- | --- |
| **Waste diversion** | Recovers a putrescible commercial waste stream (regulatory/educational impact rather than tipping-fee cash) | High |
| **Process consistency** | Automated monitoring holds extraction conditions steady and removes unaided visual endpoint guesswork | High |
| **Measurement where there was none** | Provides an estimated calcium concentration with stated uncertainty for a product class normally shared unmeasured (Ledger 2 commercial/counterfactual comparison assumes ongoing Phase-2 soft-sensor wiring—`HD01`, `0.0F`/`1.0F` calibration, `evap()`/`ScalarRLS`, `OP-UI-01`, `OP-FW-01`, `OP-PW-01`—completes during Ledger 1 prior to barangay turnover) | High |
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
| --- | --- |
| Total project cost (Gross) | ₱32,831.75 |
| Net cash requirement | ₱30,331.75 |
| Funding secured (₱25,000.00 base + ₱4,500.00 student top-up + ₱3,000.00 barangay) | ₱32,500.00 |
| **Unallocated cash headroom** | **₱2,168.25** (`+ ₱1,514.93` uncommitted contingency = `₱3,683.18` combined buffer) |
| External financing required | None |
| **Verdict** | **Affordable and fully funded** |

**7.2 Ledger 2 — The Investment Test (Base-Case Economic vs. Fiscal Summary)**

Table 18 compares the base-case single-unit Economic Appraisal directly against the Barangay 173 Fiscal Cash-Flow DCF.

**Table 18**

*Ledger 2 Base-Case Summary (Single DualNode Unit, 24 Batches/Year, 10% Discount Rate)*

| Measure | Financial Market-Price Shadow Valuation (10% SDR) | Barangay 173 Fiscal Cash DCF (Zero Cash Rev.) |
| --- | --- | --- |
| Capital cost (Year 0, `A1 + A2`) | ₱14,588.00 | ₱14,588.00 (20% Development Fund [DF] eligible) |
| Annual gross benefit / cash revenue | ₱23,526.24 (shadow foliar value; unverified 60% VR) | ₱0.00 (unless replacing prior foliar cash spend) |
| Annual operating cost (OPEX / MOOE) | ₱14,470.67 (incl. ₱3,397.50 labor at 1.5 h/batch) | ₱11,073.17 (cash MOOE only; excludes labor) |
| Annual net cash flow (Years 1–2, 4–5) | ₱9,055.57 | (₱11,073.17) |
| Five-year cumulative cost / TCO | ₱87,361.33 (`₱14.26/g Ca`) | ₱70,373.83 (`₱14,588.00` DF + `₱55,785.83` MOOE) |
| **Payback period (Simple / Discounted)** | **19.3 mo / 22.2 mo** | **Not achieved (requires 63.78% / ₱15,004.69/yr avoided spend)** |
| **Five-year NPV (10%)** | **₱19,424.19** | **(₱56,879.56)** |
| **Benefit-cost ratio (`PV_B / PV_C` / Undisc.)** | **1.28 / 1.35** (`₱89,182.95 / ₱69,758.76`) | **0.00** (at zero cash revenue) |
| **Internal rate of return (IRR)** | **55%** (`54.63%` exact) | Negative |
| **Operating break-even** | **8.8 batches/yr** (`8.76` exact) | n/a without cash revenue |

*Year-0 Hardware Timing Note (Barangay Fiscal & Economic Sensitivity):* Base CAPEX (`₱14,588.00`) assumes an existing municipal office `500 VA` UPS (never a bare AVR) is on hand at Year 0, charging a `₱300.00/yr` replacement reserve. For greenfield deployment lacking an existing UPS, procuring the physical `500 VA` UPS (`₱1,500.00`) upfront in Year 0 raises Year-0 CAPEX to **`₱16,088.00`**, lowers recurring Cash MOOE to **`₱10,773.17/yr`** (Economic OPEX **`₱14,170.67/yr`**), shifts Barangay 173 Fiscal Cash NPV by `-₱362.76` to **`-₱57,242.32`** (`-₱57,242.33` unrounded), and adjusts Economic NPV by `-₱362.76` to **`₱19,061.43`** (`₱19,061.42` unrounded; IRR **`50.1%`**). Adding the Year-0 collection/drying kit (`+₱1,242.50` -> `CAPEX = ₱17,330.50`, `MOOE = ₱10,773.17/yr`) yields Fiscal Cash NPV **`-₱58,484.82`** (`-₱58,484.83` unrounded) and Economic NPV **`₱17,818.93`** (`₱17,818.92` unrounded; IRR **`45.3%`**, Table 25).

**7.3 Complete Year 0–5 DCF Schedule (Single-Unit Economic, Barangay Fiscal Cash, and Six-Unit Cluster)**

A single reactor is the research configuration. The illustrative six-unit cluster shares one cloud backend across six reactors (`₱2,964.48 / 6 = ₱494.08/unit/yr`) and **shares one set of `A2` calibration standards** (`₱2,342.00 / 6 = ₱390.33/unit`, avoiding the sixfold `A2` duplication of ₱11,710.00 in prior drafts). Cluster Year-0 CAPEX is therefore `6 x ₱12,246.00 + ₱2,342.00 = ₱75,818.00` (`₱12,636.33/unit`), annual fixed cost per unit drops from ₱5,209.28 to ₱2,738.88, annual economic OPEX per unit drops to **₱12,000.27** (`₱72,001.59/yr` cluster), and five-year TCO per unit drops to **₱73,057.66** (`₱438,345.97` cluster).

**Demand-Absorption and Distributed `A2` Caveat (`288,000 L/yr`):** Six units at 24 batches/year yield **288,000 L/year nominal (`288,576 L/year` exact at `D = 501`) of diluted 1:500 foliar spray** (`24,000 L/month`, `576 L/year` concentrate), sufficient for roughly **11,000–22,000 mature tomato plants continuously**. Because a single barangay urban garden (`~50–300` pots) absorbs only `~1,300–15,600 L/year`, a six-unit cluster is demand-viable only at a **citywide municipal cooperative or public-school network scale** across 20–80 active gardens, never within a single barangay garden. Moreover, sharing a single `A2` calibration kit (`₱2,342.00`) assumes **co-located or centrally managed calibration logistics**; if the six reactors are dispersed across 20–80 separate gardens without rotating central standards, equipping each unit with its own `A2` kit (`+₱11,710.00` cluster CAPEX, `+₱1,951.67/unit`) lowers cluster Economic NPV from `₱30,740.61/unit` (`₱184,443.69`) to `₱28,788.95/unit` (`₱172,733.69`).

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

*Note.* Year 3 deducts `₱420.00/unit` (`₱2,520.00` cluster) solenoid replacement. Under Joint Memorandum Circular No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government [DBM-DOF-DILG], 2020), `20.7%` (`₱14,588.00`) of five-year municipal cash outlay (`₱70,373.83`) is eligible for the 20% Development Fund while `79.3%` (`₱55,785.83`) is recurring MOOE. Printed row values are rounded to the nearest centavo, so printed column sums differ by `₱0.01–₱0.03` from exact unrounded totals (`1-Unit Econ. Net CF` printed sum `₱30,269.85` vs. `₱30,269.86`; `Bgy 173 Fiscal Cash CF` printed sum `-₱70,373.85` vs. `-₱70,373.83`; `6-Unit / Unit Econ. CF` printed sum `₱44,573.52` vs. `₱44,573.53`; `6 x ₱12,000.27 = ₱72,001.62` vs. `₱72,001.59` unrounded cluster OPEX; `6 x ₱73,057.66 = ₱438,345.96` vs. `₱438,345.97` unrounded cluster TCO; and `6 x ₱30,740.61 = ₱184,443.66` vs. `₱184,443.69` exact cluster total PV).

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
| **Internal rate of return (IRR)** | **55% (`54.63%`)** | **87% (`86.76%`)** |
| **Benefit-cost ratio (`PV_B / PV_C` at 10% / undisc. TCO)** | **1.28 / 1.35** | **1.53 / 1.61** |

**7.4 Discount-Rate Sensitivity (8%, 10%, 15%)**

Table 21 tests sensitivity across 8%, 10%, and 15% real discount rates.

**Table 21**

*Discount-Rate Sensitivity Across Single-Unit Economic, Six-Unit Economic, and Barangay Fiscal Cash Models*

| Discount rate | 1-Unit Econ. NPV | 1-Unit `PV_B / PV_C` | 1-Unit Disc. Payback | Bgy 173 Fiscal Cash NPV | 6-Unit Econ. NPV / Unit | Basis |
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

| Scenario | Batches/yr | VR | Gross benefit/yr | Economic OPEX/yr | Net/yr | NPV (10%) | `PV_B / PV_C` / Undisc. BCR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **Conservative** | 12 | 40% | ₱7,842.08 | ₱9,839.97 | (₱1,997.89) | **(₱22,477.14)** | 0.57 / 0.61 |
| **Base case** | **24** | **60%** | **₱23,526.24** | **₱14,470.67** | **₱9,055.57** | **₱19,424.19** | **1.28 / 1.35** |
| **Optimistic** | 48 | 80% | ₱62,736.63 | ₱23,732.05 | ₱39,004.58 | ₱132,954.50 | 2.27 / 2.35 |

The optimistic case achieves simple payback in 4.5 months (4.9 months discounted; IRR 266.8%). The conservative case never achieves payback (negative IRR) and is disclosed plainly as a failure mode when low utilization coincides with heavy value discounting.

**8.2 Switching Values and Counterfactual Substitute Sensitivity**

Table 23 reports the NPV-zero switching thresholds for output value and annual batch throughput.

**Table 23**

*NPV-Zero Switching Values (NutriHydro Comparator, DualNode Base Case)*

| Variable | Base case | NPV-zero switching value | Margin |
| --- | --- | --- | --- |
| Value of calcium | ₱19.20/g (60% VR) | ₱15.02/g (46.9% VR) | Output value may fall by 21.8% before NPV turns negative |
| Utilization | 24 batches/yr | 15.4 batches/yr | Throughput may fall by 35.9% before NPV turns negative |

Table 24 tests Eggsfert against lower value-retention assumptions, manual DIY WCA recipes, and commodity calcium nitrate counterfactuals.

**Table 24**

*Counterfactual Substitute Sensitivity (24 Batches/Year, 10% Economic DCF)*

| Counterfactual / Value Benchmark | Effective Value (₱/g Ca) | Gross Benefit/yr | Net Benefit/yr | 5-Yr NPV (10%) | `PV_B / PV_C` | Economic Interpretation |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| NutriHydro CalBor Supreme, 60% VR (base) | ₱19.20 | ₱23,526.24 | ₱9,055.57 | **₱19,424.19** | **1.28** | Viable if displacing nitrate-free foliar chelate & Obj. 7 confirms 60% VR |
| NutriHydro CalBor Supreme, 30% VR | ₱9.60 | ₱11,763.12 | (₱2,707.55) | (₱25,167.29) | 0.64 | Fails below 46.9% VR switching threshold |
| Manual DIY WCA (labor-inclusive, NCR-27/NCR-28) | ₱8.10 | ₱9,925.13 | (₱4,545.53) | (₱32,134.70) | 0.54 | Cost of manual WCA (`₱130.21` vinegar + `₱283.13` 3 h labor) without concentration assay |
| Manual DIY WCA (acid-only) | ₱2.55 | ₱3,124.58 | (₱11,346.09) | (₱57,914.15) | 0.17 | Hardware/cloud/MOOE overhead exceeds acid-only DIY preparation |
| Water-soluble `Ca(NO3)2`, bulk high | ₱2.32 | ₱2,842.75 | (₱11,627.91) | (₱58,982.49) | 0.15 | Reactor is uneconomic as a generic bulk soluble-Ca substitute |
| Water-soluble `Ca(NO3)2`, bulk low | ₱1.26 | ₱1,543.91 | (₱12,926.76) | (₱63,906.13) | 0.08 | Bulk commodity calcium nitrate undercuts reactor TCO (`₱14.26/g`) |
| `Ca(NO3)2` repack / eggshell powder | ₱0.63 | ₱771.95 | (₱13,698.71) | (₱66,832.45) | 0.04 | Split-lot commodity retail repack (`₱120/kg` prills vs. `₱240–₱440/kg` specialty greenhouse `50 kg` bags) / solid shell powder |

*Bottom-line counterfactual conclusion:* Eggsfert is **not** cost-competitive as a generic bulk calcium source against synthetic calcium nitrate (`₱0.63–₱2.32/g Ca`). Its economic case relies strictly on displacing premium nitrate-free foliar calcium sprays (`₱32.00–₱40.00/g Ca`) while delivering verified concentration measurement that uninstrumented DIY preparations lack—an advantage that explicitly assumes ongoing Phase-2 soft-sensor wiring and commissioning gates (`HD01`, replacing Wave-1 `0.0F`/`1.0F` defaults, `evap()`/`ScalarRLS` for `calcium_estimate_g`/`eta_s`, `OP-UI-01`, `OP-FW-01`, and `OP-PW-01`) complete during Ledger 1 prior to barangay turnover.

**8.3 Labor-Displacement Check Without Fertilizer Value (Withdrawal of Standalone Payback)**

Earlier draft language tested CAPEX against displaced labor alone and reported a `32.0-month` payback. That metric is **economically invalid and is withdrawn**: ignoring fertilizer value, running the unit 24 times/year still incurs **₱11,073.17/yr in cash MOOE**, so even full conditional labor displacement (`₱4,530.00/yr` exact at `₱94.375/h`, equal to **40.91%** [`40.9%` rounded] of annual cash MOOE and leaving a **net cash deficit of -₱6,543.17/yr**; or `₱4,530.24/yr` / `-₱6,542.93/yr` using rounded `₱94.38/h`) never recovers capital.

**8.4 Omitted Cost Boundaries, Labor-Hour, Monsoon Dehydrator, VAT-Stripped, Year-0 UPS/Kit, Reusable Container, Comparator-Band, Full Operational Stack, and Probe-Aging Stress Tests**

Table 25 completes all appraisal columns (`5-Yr NPV`, `PV_B / PV_C`, `IRR`, and exact switching VR / price) across discrete pH-probe calendar-aging profiles, collection-kit capitalization, the upper DualNode hardware bound (`+₱3,500.00` over SingleNode), non-linear cloud sharing, the hardware/probe/kit stack, **volunteer labor sensitivity (`2.0–3.0 h/batch` reconciling the Operational Feasibility Study's `2.0–2.75 h/batch` workload)**, **monsoon electric dehydrator (`<= 80 °C`) backup**, the **Full Simultaneous Operational Stack**, **NutriHydro `₱1,080–₱1,200/L` (`₱36–₱40/g Ca`) comparator sensitivity**, **12% VAT-stripped economic sensitivity**, **Year-0 `500 VA` UPS + collection-kit cash timing**, and **reusable barangay garden containers**.

**Table 25**

*Complete Cost-Boundary, Labor-Hour, Monsoon Dehydrator, Full Operational Stack, Comparator-Band, VAT-Stripped, Year-0 Timing, Reusable-Container, and Probe-Aging Stress Tests (24 Batches/Year, 60% VR, 10% DCF)*

| Cost Boundary / Stress Test | Adjustment vs. Base Case | Adjusted 5-Yr NPV (₱) | `PV_B / PV_C` | IRR (%) | Switching VR / Price |
| --- | --- | ---: | ---: | ---: | --- |
| **Base Case (DualNode v1, 1.5 h/batch, 12-mo probe reserve)** | CAPEX ₱14,588.00; OPEX ₱14,470.67/yr | **19,424.19** | **1.28** | **54.63%** | **46.9% (₱15.02/g)** |
| Discrete pH-probe aging (2 probes: Y2, Y4) | Remove ₱1,344.80/yr reserve; charge ₱1,681 in Y2 & Y4 | 21,984.64 | 1.33 | 60.4% | 45.2% (₱14.47/g) |
| Discrete pH-probe aging (3 probes, 18-mo: Y2, Y3, Y5) | Remove ₱1,344.80/yr reserve; charge ₱1,681 in Y2, Y3, Y5 | 20,826.05 | 1.30 | 58.8% | 46.0% (₱14.72/g) |
| Discrete pH-probe aging (4 probes, 12-mo: Y1–Y4) | Remove ₱1,344.80/yr reserve; charge ₱1,681 in Y1–Y4 | 19,193.49 | 1.27 | 52.9% | 47.1% (₱15.07/g) |
| Feedstock collection kit in Ledger 2 CAPEX | Add ₱1,242.50 kit to Year-0 CAPEX (₱15,830.50) | 18,181.69 | 1.26 | 49.0% | 47.8% (₱15.29/g) |
| Upper DualNode hardware bound (`+₱3,500` over SingleNode) | CAPEX rises +₱1,000.00 to ₱15,588.00 | 18,424.19 | 1.26 | 50.1% | 47.6% (₱15.23/g) |
| 6-Unit cluster non-linear cloud scaling (50% shared, `1x A2`) | Cloud/unit = ₱1,482.24/yr; OPEX ₱12,988.43/yr | 26,994.71 / unit | 1.43 | 78.3% | 41.8% (₱13.39/g) |
| Combined hardware/probe/kit stack (`1.5 h/batch` dry-season) | CAPEX ₱15,588.00 + ₱1,242.50 kit (₱16,830.50) + 4 discrete probes (Y1–Y4) | 16,950.99 | 1.23 | 43.7% | 48.6% (₱15.55/g) |
| Realistic labor lower bound (`2.0 h/batch`, OF lower bound) | `+0.5 h/batch` (`+₱1,132.50/yr`); OPEX ₱15,603.17/yr | 15,131.12 | 1.20 | 45.6% | 49.8% (₱15.94/g) |
| Realistic labor midpoint (`2.5 h/batch`, incl. CIP + prep) | `+1.0 h/batch` (`+₱2,265.00/yr`); OPEX ₱16,735.67/yr | 10,838.05 | 1.14 | 36.2% | 52.7% (₱16.87/g) |
| Realistic labor upper bound (`2.75 h/batch`, OF upper bound) | `+1.25 h/batch` (`+₱2,831.25/yr`); OPEX ₱17,301.92/yr | 8,691.52 | 1.11 | 31.4% | 54.2% (₱17.33/g) |
| Extended manual labor sensitivity (`3.0 h/batch`) | `+1.5 h/batch` (`+₱3,397.50/yr`); OPEX ₱17,868.17/yr | 6,544.99 | 1.08 | 26.4% | 55.6% (₱17.79/g) |
| Monsoon electric dehydrator (`<= 80 °C`, 6 mo / 12 wet batches) | `+₱2,500.00` CAPEX (₱17,088.00) + `12 x 1.0 kWh x ₱14.73` (`+₱176.76/yr`; Fiscal `-₱60,049.62`) | 16,254.13 | 1.22 | 42.9% | 49.1% (₱15.70/g) |
| Combined `2.5 h/batch` labor + monsoon dehydrator (`<= 80 °C`) | CAPEX ₱17,088.00; OPEX ₱16,912.43/yr | 7,668.00 | 1.09 | 26.4% | 54.8% (₱17.55/g) |
| **Full Simultaneous Operational Stack (`2.75 h/batch` + dehydrator + kit + upper DualNode + 4 discrete probes)** | **CAPEX ₱19,330.50 (`14,588 + 1,000 + 1,242.50 + 2,500`); OPEX ₱16,133.88/yr (`14,470.67 - 1,344.80 + 2,831.25 + 176.76`) + 4x ₱1,681 probes (Y1–Y4)** | **3,048.27** | **1.04** | **15.8%** | **57.95% (₱18.54/g)** |
| Quiescent yield floor (`76%` acid capacity, Base) | `45.6494 g Ca/batch` (Menglieva et al., 2024 isolated yield vs. `85%` stirred target); `1.5 h/batch` | 9,981.28 | 1.14 | 34.3% | 52.5% (₱16.80/g) |
| Quiescent yield floor (`76%` acid capacity + Full Operational Stack) | `45.6494 g Ca/batch` jointly with Full Simultaneous Operational Stack (`CAPEX ₱19,330.50`, `OPEX ₱16,133.88/yr`, 4 probes Y1–Y4) | (6,394.63) | 0.93 | -3.3% | 64.8% (₱20.74/g) |
| Quiescent shell conversion floor (`76%` of `134.2 g` shell, Base) | `38.8020 g Ca/batch` (`0.76 x 51.0552 g`; `-₱1,984.58` on `51.0515 g` basis) vs. `~100%` stirred shell target | (1,979.72) | 0.97 | 4.5% | 61.8% (₱19.76/g) |
| Quiescent shell conversion floor (`76%` shell + Full Operational Stack) | `38.8020 g Ca/batch` jointly with Full Simultaneous Operational Stack (`-₱18,360.50` on `51.0515 g` basis) | (18,355.64) | 0.79 | -38.7% | 76.2% (₱24.40/g) |
| Year-1 `12`-batch ramp-up (Base vs. Full Operational Stack) | Year 1 = `12` batches (`0.5x` variable/benefit; `6` wet dehydrator batches `₱88.38`), Years 2–5 = `24` batches/yr; Full Stack NPV `-₱2,068.48` (`0.97`, `6.5%`, SwVR `61.6%`; `-₱2,148.83` if full `₱176.76` Y1 dehydrator) | 12,940.16 *(Base)* / (2,068.48) *(Full Stack)* | 1.20 / 0.97 | 35.2% / 6.5% | 50.1% / 61.6% |
| Comparator sensitivity: `NutriHydro` `₱1,080/L` (`₱36/g Ca`) | Research pack comparator (`+₱4.00/g Ca` at 60% VR -> `₱26,467.02/yr` benefit; Full Stack NPV `₱14,196.13`, SwVR `51.5%`) | 30,572.05 | 1.44 | 77.1% | 41.7% (₱15.02/g) |
| Comparator sensitivity: `NutriHydro` `₱1,200/L` (`₱40/g Ca`) | High-end retail band (`+₱8.00/g Ca` at 60% VR -> `₱29,407.80/yr` benefit; Full Stack NPV `₱25,344.00`, SwVR `46.4%`) | 41,719.92 | 1.60 | 98.7% | 37.5% (₱15.02/g) |
| **12% VAT-stripped economic sensitivity** | **CAPEX ₱13,025.00, MOOE ₱9,886.76/yr, Y3 solenoid ₱375.00, NutriHydro ₱28.57/g VAT-ex; labor 100% NCR-27/NCR-28 (RTWPB-NCR, 2026a, 2026b; OPEX ₱13,284.26/yr)** | **15,963.11** | **1.25** | **51.4%** | **48.0% (₱13.71/g VAT-ex / ₱15.35/g retail)** |
| Year-0 `500 VA` UPS purchase (`₱1,500.00`, zero annual reserve) | CAPEX ₱16,088.00; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV `-₱57,242.32`) | 19,061.43 | 1.27 | 50.1% | 47.2% (₱15.10/g) |
| Year-0 `500 VA` UPS + collection/drying kit (`+₱2,742.50`) | CAPEX ₱17,330.50; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV `-₱58,484.82`) | 17,818.93 | 1.25 | 45.3% | 48.0% (₱15.36/g) |
| Reusable barangay garden jugs (vs. `96 x 1 L` single-use HDPE) | Replace ₱1,920/yr bottles with ₱300/yr caps/labels (`-₱1,620/yr`; OPEX ₱12,850.67/yr; Fiscal `-₱50,738.49`) | 25,565.26 | 1.40 | 67.2% | 42.8% (₱13.70/g) |

*Joint Operational Stack, Quiescent Yield, VAT/Shadow-Pricing, & Sensitivity Notes:*
- **Tiered Objective-7 Deployment Gate:** Under combined hardware/probe/kit stacking (`1.5 h/batch` compressed dry-season labor, `PV_C = ₱72,231.95` vs. `PV_B = ₱89,182.95`), switching VR is **48.6%** (`₱15.55/g Ca`). Under realistic barangay staffing + monsoon dehydrator (`2.5–2.75 h/batch` + `₱2,500.00` dehydrator), switching VR rises to **54.8%** (`₱17.55/g Ca`). Under the **Full Simultaneous Operational Stack** (`CAPEX = ₱19,330.50`, `OPEX = ₱16,133.88/yr`, `PV_C = ₱86,134.68`), Economic NPV remains positive at **₱3,048.27** with exact switching VR **57.95%** (`₱18.54/g Ca`), establishing **`VR >= 54.8%` (realistic staffing + dehydrator) / `VR >= 58.0%` (Full Simultaneous Operational Stack)** as the binding **tiered Objective-7 Go/No-Go Deployment Gate** (`48.6%` applies **only** if Objective 5 empirically proves `<= 1.5 h/batch` dry-season labor and solar drying avoids electric dehydration). Additionally capitalizing the Year-0 `500 VA` UPS inside the Full Simultaneous Operational Stack (`CAPEX = ₱20,830.50`, `OPEX = ₱15,833.88/yr`) shifts NPV by `-₱362.76` to `₱2,685.50` (`PV_B / PV_C = 1.03`, `IRR = 14.8%`, switching VR `58.19%`).
- **Quiescent Wave-1 Conversion vs. Stirred Target & Year-1 Ramp-Up:** Because `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` locks `PwmAgitator` at `0%` duty and Wave-1 active logging runs quiescently after `t = 0` manual mixing (`Sample_0`), the base design (`85%` acid capacity / `~100%` shell conversion in `29 h`) reflects Silva et al.'s (2026) `1,000 rpm` stirred target rather than an empirically verified quiescent Wave-1 yield. If quiescent conversion drops to Menglieva et al.'s (2024) `76%` isolated yield (`76%` acid = `45.6494 g Ca/batch`; `76%` shell = `38.8020 g Ca/batch`), Base Economic NPV falls to `₱9,981.28` (`76%` acid) or turns negative at **`-₱1,979.72`** (`76%` shell), while under the **Full Simultaneous Operational Stack** both turn negative (**`-₱6,394.63`** for `76%` acid and **`-₱18,355.64`** for `76%` shell). Similarly, a Year-1 `12`-batch onboarding ramp-up (`12` batches in Year 1, `24` in Years 2–5) preserves positive Base NPV (`₱12,940.16`, `PV_B / PV_C = 1.20`) but turns the Full Simultaneous Operational Stack negative (**`-₱2,068.48`**, `PV_B / PV_C = 0.97`, switching VR `61.6%`), confirming that `EV03` quiescent-vs.-stirred validation and steady-state `24 batches/yr` onboarding readiness are required before turnover.
- **Labor, Timing, Standby Power, & Packaging Precision:** Under realistic barangay volunteer staffing (`2.0–2.75 h/batch` due to `1.0–1.5 h` prep and `15–20 min` CIP while `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, `HD01`, `DS18B20` ATC, `OP-UI-01`, `OP-FW-01`, `OP-PW-01`, and `NODE1_ESTOP_HARDWARE_INSTALLED = 0` remain pending), Economic NPV declines by 22.1%–55.3% (`₱15,131.12` to `₱8,691.52`), and `2.5 h/batch` yields `₱10,838.05` on the `51.0552 g` unrounded basis (`₱10,838.06` on exact `₱23,526.2372` acid stoichiometry). For Year-0 UPS/kit timing rows, adding the `-₱362.76` PV timing delta (`-₱1,500.00 + ₱300.00 x 3.790787`) to the printed base yields `₱19,061.43` / `-₱57,242.32` (`₱19,061.42` / `-₱57,242.33` unrounded) and `₱17,818.93` / `-₱58,484.82` (`₱17,818.92` / `-₱58,484.83` unrounded). Because DualNode `~3.51 W` standby (`₱1.5000/batch`) is an unbenchmarked planning estimate, testing a `10 W` real draw (`~₱4.27/batch` standby, `₱4.39/batch` total electricity, `+₱66.52/yr`) shifts Base NPV by `-₱252.17` to `₱19,172.02`. Full elimination of `₱1,920.00/yr` single-use HDPE packaging (zero cap/label spend) would raise Economic NPV to `₱26,702.50` (Fiscal `-₱49,601.25`).
- **Uniform `1/1.12` VAT-Stripping Caveat & Omitted NEDA `SERF`/`SWRF`:** The `12% VAT-stripped` row applies a uniform `1 / 1.12` divisor across CAPEX, MOOE, and retail `NutriHydro` (`₱28.57/g`) as a first-order tax-transfer sensitivity check, even though residential electricity (`₱38.93/yr`, incorporating franchise/distribution charges and tiered/lifeline tax rules) and cloud VM hosting (`₱2,964.48/yr`, cross-border SaaS billing) do not share identical retail hardware VAT incidence; full NEDA ICC Shadow Exchange Rate (`SERF = 1.20` on imported electronics such as `ESP32-S3`, `ADS1115`, `E201-BNC`, and UPS) and Shadow Wage Rate (`SWRF < 1.0` on volunteer labor) adjustments are omitted under the Financial Market-Price Shadow Valuation lens.

**8.5 Risk Matrix**

Table 26 summarizes the principal financial and technical-economic risks and their project mitigations.

**Table 26**

*Financial and Technical-Economic Risk Matrix*

| Risk | Effect if It Occurs | Mitigation |
| --- | --- | --- |
| **Hardware price movement (`+₱3,500` upper DualNode bound)** | Capital cost rises +₱1,000.00 to ₱15,588.00 | Multi-vendor sourcing; ₱3,683.18 combined Ledger 1 liquidity buffer; Ledger 2 NPV remains ₱18,424.19 (`50.1%` IRR) |
| **Quiescent conversion below `~100%` / `85%` stirred target & Year-1 ramp-up** | Calcium per batch and benefit fall proportionally; `76%` isolated yield (Menglieva et al., 2024) pushes Base `76%` shell NPV to `-₱1,979.72`, Full Stack `76%` acid to `-₱6,394.63`, and Full Stack `76%` shell to `-₱18,355.64`; Year-1 `12`-batch ramp turns Full Stack NPV to `-₱2,068.48` | Distinguish quiescent Wave-1 (`t = 0` mix only) from Silva et al.'s (2026) `1,000 rpm` stirred target; verify conversion under `EV03` and `A5` commissioning runs before turnover; enforce tiered Objective-7 VR gate (`>= 54.8%` / `>= 58.0%`) |
| **Joint realistic staffing (`2.75 h/batch`) + monsoon dehydrator stack compression** | Full Simultaneous Operational Stack (`CAPEX ₱19,330.50`, `OPEX ₱16,133.88/yr`, 4 discrete probes Y1–Y4) cuts NPV by 84.3% to `₱3,048.27` and lifts switching VR to `57.95%` (leaving only `2.05` percentage points below `60%`) | Prioritize solar/air drying when dry (`<= 80 °C` dehydrator only in monsoon months, isolated from UPS); validate `2.0–2.75 h/batch` time-motion in Objective 5; require `VR >= 58.0%` under Full Stack before scaling |
| **Mains outage exceeding `500 VA` UPS `~2–4 h` practical ride-through** | Across `24–29 h` batches (`63–89 h` duck), outages past `~2–4 h` practical SLA hold-up cold-reboot `Node 1` (`BOOT_SAFE -> IDLE_SAFE`), losing active batch state and risking `HTTP 409` SD sync stalls toward `15.4 batches/yr` NPV break-even | Close `OP-PW-01` (persistent state/`bad clock`) and `OP-FW-01` (non-volatile `sample_seq`/`batch_id`) prior to turnover; schedule outside Meralco maintenance windows; never plug `300–500 W` dehydrator into UPS |
| **Utilization below plan** | Fixed cost spread over fewer batches | Operating break-even is 8.8 batches/yr (NPV break-even 15.4 batches/yr); school canteen anchor provides steady shell supply |
| **Feedstock interruption & `EV09` low-purity shell variance** | Batches cannot run, or unadjusted `134.2 g` low-purity (`75%` `CaCO3` duck floor) turns 5-yr NPV negative (`-₱1,175.80`, `PV_B / PV_C = 0.98`) | Four-tier take-back scheme; dried shell shelf-stable 12–24 months; enforce `EV09` lot-specific carbonate assay and upward mass dosing (e.g., `140.1 g` at `91%`), strictly excluding salted/*balut* shells |
| **pH electrode calendar aging** | Probes fail every 12–18 months regardless of batch count | Base OPEX already budgets `₱1,344.80/yr` (4 probes / 5 yr); Section 8.4 proves NPV stays `₱19,193.49–₱21,984.64` across 2–4 discrete probes |
| **Titration disputed by panel** | Objective 4 validation questioned | Optional AAS cross-check at ₱1,950.00 for 3 samples (verified University of the Philippines Los Baños – College of Agriculture and Food Science, Institute of Plant Breeding [UPLB CAFS-IPB] rate), funded from `₱1,514.93` uncommitted contingency + `₱435.07` headroom (leaving `₱1,733.18` cash headroom) |
| **Inconclusive agronomic result or lower VR** | Plant trial fails to confirm 60% VR vs. NutriHydro | Trial is Objective 7; concentration soft-sensor claim (Objectives 1–4) remains valid independently, though economic case narrows below `46.9%–57.95%` VR |
| **`NaOCl` exclusion & unbudgeted PPE / sanitization / CIP MOOE** | Barangay site incurs unbudgeted PPE (splash goggles, N95, nitrile gloves), Step-1 `boiling-water` energy, and `15–20 min` CIP potable rinse water (`~₱360–₱840/yr` sensitivity compresses Full Stack NPV near break-even) | Enforce zero-tolerance `NaOCl` bleach ban (`Cl2` gas prevention) and `boiling-water` protocol in SOP; fund recurring PPE/utility items from Barangay EHS/utility lines or confirm MOOE headroom |
| **Barangay MOA / MOOE appropriation & FPA/DA-BAFS regulatory delay** | No signed MOA (`September 15, 2026` guide is not a contract) or delayed PD No. 1144 / RA No. 10068 clearance blocks `24 batches/yr` rollout and `₱11,073.17/yr` MOOE continuity | Confine thesis output strictly to internal Objective 7 pot trial; execute Barangay 173 Council MOA + General Fund MOOE encoding + RA No. 10173 DPO transfer before handoff; centralize post-thesis FPA CPR at city/vendor scale |

**8.6 Risk Assessment**

Exposure is bounded for four reasons:
- **The research phase is fully funded.** Maximum net cash exposure is ₱30,331.75 against ₱32,500.00 secured (including the ₱4,500.00 student top-up), with ₱2,168.25 cash headroom and ₱1,514.93 uncommitted contingency.
- **Full MOOE consumables and DualNode costs do not break the foliar economic case.** Even under the combined worst-case stress test (`CAPEX ₱16,830.50` + 4 discrete probes), five-year economic NPV remains **₱16,950.99** (`PV_B / PV_C` **1.23**, IRR **43.7%**).
- **Municipal fiscal cash exposure is explicitly bounded and disclosed.** Barangay 173 sees exact MOOE cash requirements (**₱11,073.17/yr**) separately from shadow fertilizer benefits (`+₱19,424.19` economic NPV vs. `-₱56,879.56` fiscal NPV).
- **The scientific output is independent of the commercial appraisal.** The paired soft-sensor and EDTA validation dataset retains academic value regardless of commercial fertilizer pricing.

---

**9. Recommendations**

**9.1 Proceed with Implementation (Bounded by Validation Gates)**

Implementation of the single-unit DualNode research system is recommended, subject to transparent reporting of its economic and fiscal boundaries:
- **The research phase is affordable.** ₱32,831.75 gross, ₱30,331.75 net cash, fully covered by ₱32,500.00 secured with ₱2,168.25 cash headroom and zero external financing.
- **The deployed unit is economically viable against foliar calcium comparators.** Simple payback 19.3 months (22.2 months discounted at 10%), five-year economic NPV ₱19,424.19 (₱21,234.86 at 8%; ₱15,491.52 at 15%), `PV_B / PV_C` = **1.28** (1.35 undiscounted TCO), and IRR **55%**, while requiring transparent Barangay MOOE appropriation of **₱11,073.17/yr**.
- **Scaling improves unit economics when citywide demand exists.** A six-unit cluster sharing one `A2` calibration kit and one cloud backend yields `PV_B / PV_C` = **1.53** (1.61 undiscounted), NPV ₱30,740.61/unit (`₱184,443.69` cluster), and simple payback 13.2 months (14.7 months discounted), provided output (`288,000 L/yr` nominal; `288,576 L/yr` at `D = 501`) is distributed across a multi-garden municipal or school network.
- **Required research gates before commercial deployment:** Verify the **60% *ex-ante* threshold hypothesis** experimentally via the Objective 7 tomato pot trial against boron-containing chelated `NutriHydro NH Bio CalBor Supreme` under the **tiered Objective-7 Go/No-Go Deployment Gate**: deployment requires **`VR >= 54.8%`** under realistic barangay staffing (`2.5–2.75 h/batch`) plus monsoon dehydrator backup and **`VR >= 58.0%`** (`57.95%` exact) under the **Full Simultaneous Operational Stack** (`CAPEX ₱19,330.50`, `OPEX ₱16,133.88/yr`), whereas **`48.6%`** applies **only** if Objective 5 empirically proves `<= 1.5 h/batch` dry-season labor and solar drying avoids electric dehydration. Concurrently, verify quiescent Wave-1 conversion (`t = 0` manual mixing only vs. Silva et al.'s [2026] `1,000 rpm` stirred target) under `EV03` so yield does not settle at Menglieva et al.'s (2024) `76%` floor (`-₱1,979.72` Base shell NPV; `-₱6,394.63` to `-₱18,355.64` under Full Stack) and ensure Year-1 onboarding avoids a `12`-batch ramp-up under the Full Stack (`-₱2,068.48`). Close mandatory hardware, firmware, and evidence release gates—**`HD01` (`ADS1115`)–`HD05` (`HD06` [`PCF8574`] legacy-SingleNode-only / N/A on DualNode), `DS18B20` ATC, `OP-UI-01` (runtime `4.01/7.00` pH calibration & `requestRecordComplete()`), `OP-FW-01` (non-volatile `sample_seq`/`batch_id` persistence preventing `HTTP 409` head-of-line sync stalls), `OP-PW-01` (cold-reboot persistent state & `SNTP` clock recovery), `NODE1_ESTOP_HARDWARE_INSTALLED = 0`, and `EV01–EV10`** (including `evap()`/`ScalarRLS` wiring)—during Ledger 1 prior to barangay turnover and before claiming automated labor savings (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`). Ensure a true **`500 VA` UPS** (never a bare AVR; greenfield `CAPEX ₱16,088.00`), realistic `2.0–2.75 h/batch` volunteer staffing, monsoon dehydrator backup, zero-tolerance `NaOCl` exclusion (`boiling-water` sanitization + barangay PPE/CIP utility allocation), written Barangay 173 MOA/MOOE encoding, FPA/DA-BAFS regulatory clearance (Presidential Decree No. 1144, 1977; Republic Act No. 10068, 2010), and Republic Act No. 10173 (2012) DPO custody in Barangay 173 deployment planning, and keep bulk calcium nitrate separated as a non-foliar synthetic comparator.

**9.2 Quality Assurance, Multi-Species Sensitivity, and Experimental Validation**

The reference method is EDTA complexometric titration using calcium-selective Patton-Reeder indicator (calconcarboxylic acid, `CAS 3737-95-9`, at `pH >= 12` — distinct from Calcon `CAS 2538-85-4` and superseding Eriochrome Black T, which measures total `Ca + Mg` hardness), run with reagent blanks and matrix-spike recovery across 30 paired chicken validation batches (Objective 4) and 5 paired manual comparisons (Objective 5). Its purpose is to:
- Verify the 85% acid-capacity limiting-reagent design assumption (`51.06 g Ca/batch`) and characterize product pH relative to pharmacopoeial calcium acetate benchmarks (British Pharmacopoeia Commission, 2025).
- Establish the accuracy and bias of the soft-sensor concentration estimate against a reference measurement.
- Confirm the concentration baseline on which candidate endpoint review and bounded dilution advice depend.
- Validate the cost and operating assumptions (including Objective 5 timing and Objective 7 agronomic equivalence) against observed batch performance.

**Supplementary quail and duck economic boundary (`EV09`):** Under Ledger 1, the ₱2,168.25 headroom (₱1,514.93 uncommitted contingency) cannot fund additional 30-batch triplicate EDTA programs or ion-specific salinity assays for quail and duck eggshells; full empirical validation of supplementary species remains gated post-baseline under `EV09`. Under the updated DualNode Ledger 2 economic DCF (24 batches/yr, 10% SDR, full MOOE consumables, Year-3 ₱420.00 solenoid), multi-species yields are computed directly from the shell-limited atomic-weight stoichiometry (`Ca / CaCO3 = 40.078 / 100.086`, giving `51.0515 g Ca/batch` at `134.2 g` chicken shell / `95%` `CaCO3` vs. `51.0552 g Ca/batch` on the main Ledger 2 85%-acid-limited basis, a `~₱6` five-year NPV difference—specifically `₱6.40` on chicken base and `₱6.13` on 91% duck if scaled proportionally). On this `40.078 / 100.086` basis, clean quail (`88%–94%` `CaCO3` at `134.2 g`) remains viable (NPV **₱12,846.88–₱18,479.09**, simple payback 19.9–23.9 months). Clean unsalted duck (`91%` `CaCO3` at `134.2 g`, `+₱20.00/batch` runtime/wash proxy across conditional 63–89 h cycles—explicitly bundling `~₱3.10/batch` of incremental DualNode standby electricity above 29 h alongside extra shell-washing consumables, independently bounded below) returns NPV **₱13,843.41** (**₱17,598.21** on exact unrounded `134.2 x 95 / 91 = 140.0989 g`, or **₱17,598.27** on rounded `140.099 g` [`140.1 g` printed]; **₱11,336.94** under a `+₱47.55/batch` explicit wash-labor sensitivity), whereas unadjusted `134.2 g` low-purity (`75%` stress floor) duck shell turns slightly negative (**-₱1,175.80**, `PV_B / PV_C = 0.98`) under full DualNode MOOE, confirming that lower-purity lots require upward mass dosing (species- and age-linked shell variation noted in Kalaycı et al., 2025; Kalbarczyk et al., 2022; Zhang et al., 2022). Salted duck eggs (*itlog na maalat*, Mopera et al., 2021; Li et al., 2022) and tissue-contaminated *balut* shells remain excluded.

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

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. *Plants*, *12*(8), Article 1640. https://doi.org/10.3390/plants12081640

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (*Solanum lycopersicum* L.). *International Journal of Biosciences*, *27*(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Memar, K. F., & Manteghian, M. (2024). Synthesis of calcium acetate nanoparticles in the reaction of acetic acid with calcite. *Chemical Process Design*, *3*(2), 7–33. https://cpd.usb.ac.ir/article_8752.html

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. *BIO Web of Conferences*, *82*, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. *AlQalam Journal of Medical and Applied Sciences*, *8*(2), 576–580. https://doi.org/10.54361/ajmas.258207

Raiymbekov, Y., Abdurazova, P., & Nazarbek, U. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids as leaching agents. *Mining*, *4*(4), 766–776. https://doi.org/10.3390/mining4040043

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026a). *Wage Order No. NCR-27: Providing for a minimum wage increase in the National Capital Region* (effective July 25, 2026). Department of Labor and Employment.

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026b). *Wage Order No. NCR-28: Providing for a minimum wage increase in the National Capital Region* (effective September 26, 2026). Department of Labor and Employment.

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

- **Utility Tariff:** Manila Electric Company (Meralco) August 2026 Metro Manila residential rate schedule (~₱14.73/kWh, Generation + Distribution + System Loss + VAT composite residential bill benchmark, August 2026 billing cycle).
- **Local Reagent, Hardware, & Packaging Benchmarks (August 2026 Retail/Institutional Provenance):** Verified August 2026 Metro Manila local agricultural supply, chemical reagent distributor, and domestic e-commerce marketplace quotes (Shopee/Lazada PH verified hardware stores and Caloocan/Manila food-service suppliers; vendor quote records retained in team procurement files rather than static web archives): 4.5% w/v cane vinegar (`₱618.48` per `19 L` carboy, food-service wholesale channel, August 2026), NutriHydro NH Bio CalBor Supreme (`₱960.00–₱1,200.00/L` at 3.0% Ca across Metro Manila hydroponics/agri-supply listings, August 2026; research positive-control pack `₱1,080.00/L` in Chapters 1–3, Table 3.4.1), commodity bulk/repack `Ca(NO3)2` (`₱12,000–₱22,000` per `50 kg`; `₱120/kg` agricultural supply retail, August 2026), DualNode `A1` hardware (`₱12,246.00`, domestic electronics distributors, August 2026), and `500 VA` UPS (`₱1,500.00`) / electric food-dehydrator backup (`₱2,500.00`).
- **Institutional Analytical & Bibliographic Metadata Notes:** University of the Philippines Los Baños – College of Agriculture and Food Science, Institute of Plant Breeding (UPLB CAFS-IPB) Analytical Services Laboratory atomic absorption spectroscopy (AAS) per-sample schedule (`₱1,950.00` for three samples vs. earlier `₱4,750.00` bundled quote; August 2026 institutional rate sheet) and Department of Science and Technology – Industrial Technology Development Institute (DOST-ITDI) calibration benchmark (`A2 = ₱2,342.00`). For bibliographic provenance, Memar & Manteghian (2024) is indexed via its University of Sistan and Baluchestan *Chemical Process Design* publisher landing page (no Crossref DOI assigned), and Rahouma (2025) resolves via Crossref DOI `10.54361/ajmas.258207` (title, journal, 2025 date, pp. `576–580`) with author, volume, and issue fields verified directly against the *AlQalam Journal of Medical and Applied Sciences* publisher page because Crossref metadata leaves those fields null. Companion modeling appears in Chapters 1–3, the Financial Feasibility Study, the Market Feasibility Study, the Operational Feasibility Study, and the Multi-Species Feasibility Cross-Examination.
