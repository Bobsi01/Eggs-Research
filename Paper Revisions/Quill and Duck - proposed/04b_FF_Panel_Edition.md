**FINANCIAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

---

This study provides the governing financial appraisal for **Eggsfert**, an Internet of Things (IoT) smart reactor converting waste chicken eggshells and cane vinegar into water-soluble calcium acetate (WCA) liquid fertilizer. All figures use the approved **DualNode** (ESP32-S3-N16R8) v1 architecture, constant August 2026 Philippine pesos (PHP, ₱), ₱0.00 Year-5 salvage value, and full consumables budgeting.

The analysis serves two purposes:

**1. Research-Phase Feasibility (Ledger 1):** Tests whether the student team's planned funding covers building, calibrating, and validating one DualNode prototype without external loans.

**2. Deployed Unit Feasibility (Ledger 2):** Evaluates a five-year discounted cash-flow (DCF) model (Years 0–5) under societal shadow valuation (10% discount rate) and direct Barangay 173 municipal cash outlays.

---

**Executive Summary**

- **Affordability and Funding (Ledger 1):** Total research cost is **₱32,831.75**, with **₱30,331.75** net cash after ₱2,500.00 in loaned glassware. A ₱4,500.00 team top-up brings planned funding to **₱32,500.00** (₱29,500.00 team plus a ₱3,000.00 barangay counterpart that has verbal support only), leaving **₱2,168.25** in cash headroom and **₱1,514.93** in uncommitted contingency (**₱3,683.18** combined buffer). If the barangay counterpart is not released, planned cash falls **₱831.75** short of the net requirement, which the uncommitted contingency would have to cover.
- **Production and Unit Economics:** Each 5.0 L batch (4.0 L working volume) converts 134.2 g chicken eggshell and 4.0 L of 4.5% w/v cane vinegar into **51.06 g elemental calcium** at essentially complete shell conversion (2,000 L nominal / **2,004 L exact** spray at the untested 1:500 working dilution). Variable cost is **₱385.89/batch** (**₱244.33** cash), yielding spray at **₱0.1219/L** cash (**₱0.2302/L** annual cash MOOE).
- **Commercial Cost Advantage:** On a five-year Total Cost of Ownership (TCO) of **₱87,361.33**, Eggsfert delivers soluble calcium at **₱14.26/g Ca**, 55.4% below **NutriHydro NH Bio CalBor Supreme** (**₱32.00/g Ca** at an assumed ₱960/L, the maker's field-trial price). Viability requires displacing premium foliar sprays—not bulk calcium nitrate (₱1.26–₱2.32/g Ca)—and clearing the value retention (VR) gates of a future full-season trial (with a dehydrator, **>= 54.9%** at 2.5 h/batch or **>= 56.3%** at 2.75 h/batch; **>= 58.0%** full stack).
- **Investment Appraisal (Single Unit, 24 Batches/Year, Conditional Maximum-Yield Case):** If essentially all shell reacts and all output replaces purchased product, at 10% discount rate and 60% target VR (₱23,526.24/yr gross; **₱9,055.57/yr** net), the unit yields **₱19,424.19** economic NPV, **1.28** discounted BCR (**1.35** undiscounted), **54.63%** IRR, and **22.2 mo** discounted payback (**19.3 mo** simple) on **₱14,588.00** CAPEX and **₱14,470.67/yr** OPEX. Barangay 173 fiscal cash NPV is **-₱56,879.56** (**₱11,073.17/yr** cash MOOE).
- **Scale-Up and Stress Resilience:** An illustrative six-unit shared-backend cluster lowers fixed cost to ₱2,738.88/unit/yr, lifting economic NPV to **₱30,740.61/unit** (**₱184,443.69** total; BCR **1.53**; **14.7 mo** discounted payback). With full yield and full use of the output, single-unit economic NPV stays positive across labor (2.0–2.75 h/batch), monsoon dehydration, VAT stripping, upfront UPS purchase, and the full stress stack (**₱3,048.27** NPV, **57.95%** switching VR). It does not stay positive under lower yield or limited demand: NPV is **₱6,041.30** at 85% shell conversion (**-₱10,334.61** with the full stack), **-₱1,984.58** at 76% (**-₱18,360.50** with the full stack), **-₱2,068.48** for a slow first year with the full stack, and **-₱17,111.52** to **-₱40,832.16** if one garden's highest estimated demand limits use.

---

**1. The Two Questions and Two Appraisal Lenses This Study Answers**

This study separates research affordability (Ledger 1) from deployed investment return (Ledger 2) because each test applies to a different entity (see the Cost-Benefit Analysis, Section 3.1). Within Ledger 2, societal shadow valuation at the 10% National Economic and Development Authority Investment Coordination Committee (NEDA ICC, 2016) social discount rate (SDR) is separated from Barangay 173 municipal fiscal cash flow. Table 1 summarizes this framework.

**Table 1**

*Two-Ledger Financial and Economic Appraisal Architecture (Governing DualNode v1 Baseline)*

| Dimension | Ledger 1 — Research phase | Ledger 2 — Deployed unit (Economic & Fiscal) |
| --- | --- | --- |
| **Question** | Can the team afford to build and validate one DualNode reactor? | Does one reactor generate net economic value, and what is Barangay 173's cash outlay? |
| **Entity** | Student research team plus barangay counterpart | Barangay 173 or adopting LGU |
| **Test** | Net cash requirement against planned funding (incl. top-up) | Five-year (Year 0–5) DCF at 10% NEDA ICC SDR (8% and 15% tested); constant Aug 2026 ₱; ₱0 salvage |
| **Headline** | **₱32,831.75 gross / ₱30,331.75 net cash** | **CAPEX ₱14,588.00; Economic OPEX ₱14,470.67/yr; Cash MOOE ₱11,073.17/yr** |
| **Verdict** | **Affordable: ₱2,168.25 headroom (₱1,514.93 uncommitted contingency)** | **Economic NPV ₱19,424.19 (PV(B) / PV(C) 1.28); Barangay Cash NPV -₱56,879.56 (zero cash revenue)** |

---

**2. Research-Phase Cost, Itemized Schedules, and Funding (Ledger 1)**

**2.1 Fully Itemized Ledger 1 Sub-Schedules (A1–A5)**

Tables 2 through 4 itemize A1–A5 at verified August 2026 Metro Manila rates, matching the active DualNode firmware (Node 1 controller, Node 2 HMI gateway) and the 40-batch validation plan in Chapters 1–3 (Table 3.4.1, Objectives 4–5).

**Table 2**

*Itemized Ledger 1 Reactor Hardware Schedule (A1 Governing DualNode v1 vs. Legacy SingleNode Reference)*

| Line | Component / Specification | Qty | Unit Cost (₱) | DualNode A1 (₱) | SingleNode Ref. (₱) | Hardware & Safety Basis |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| A1.1 | Node 1 Controller: ESP32-S3-DevKitC-1 N16R8 (16 megabyte [MB] Flash, 8 MB pseudo-static random-access memory [PSRAM]) | 1 | 595.00 | 595.00 | — | Radio-free sensor/safety controller |
| A1.2 | Node 2 HMI & Gateway: ESP32-S3-DevKitC-1 N16R8 (16 MB Flash, 8 MB PSRAM) | 1 | 595.00 | 595.00 | — | Wi-Fi/Bluetooth Low Energy (BLE) gateway (dedicated HMI/gateway controller) |
| A1.3 | Node 2 Display: 4.0-in 480x320 ST7796S Serial Peripheral Interface (SPI) thin-film transistor (TFT) + FT6336 Touch | 1 | 1,950.00 | 1,950.00 | — | Replaces integrated 5.0-in Sunton ESP32-8048S050C (₱2,500.00 SingleNode) |
| A1.4 | Load Cell: 5 kg single-point aluminum cantilever | 1 | 135.00 | 135.00 | 135.00 | 10 Hz gravimetric tracking (within ₱99–₱150 range) |
| A1.5 | Load Cell analog-to-digital converter (ADC): HX711 24-bit differential breakout | 1 | 70.00 | 70.00 | 70.00 | Differential bridge conversion (within ₱55–₱80 range) |
| A1.6 | Analog pH Sensor Kit: PH-4502C + E201-BNC probe (SEN0161 equiv.) | 1 | 2,078.00 | 2,078.00 | 2,078.00 | Midpoint of ₱1,256–₱2,900 kit range (replacement probe ₱1,681.00) |
| A1.7 | 16-bit Inter-Integrated Circuit (I2C) ADC (ADS1115 external ADC upgrade) + precision 2:1 divider and decoupling | 1 | 260.00 | 260.00 | 195.00 | ADS1115 (₱195.00) + 0.1% 10 kOhm/10 kOhm divider (<= 2.5 V) + 100 nF/10 uF caps (₱65.00); **budgeted in A1 but pending pre-deployment integration** (current bench firmware reads the controller's onboard ADC input behind a 10 kOhm / 15 kOhm divider, has no external I2C ADC channel assigned yet, and holds batches for operator review until external ADC integration, DS18B20 temperature compensation, and runtime calibration close) |
| A1.8 | Waterproof Temperature Probe: DS18B20 + 4.7 kOhm pull-up | 1 | 155.00 | 155.00 | 155.00 | 1-Wire fluid temperature (T >= 45.0 C safety ceiling; ₱105–₱200) |
| A1.9 | Offline Storage: SPI MicroSD module + 8 gigabyte (GB) Class 10 card | 1 | 265.00 | 265.00 | 265.00 | Fast SPI SD-card batch logger ( within ₱230–₱300 range) |
| A1.10 | Crusher Motor: 12 V DC 40 RPM worm-gear (5840-31ZY, 8–10 kg-cm) | 1 | 455.00 | 455.00 | 455.00 | Eggshell size reduction (within ₱405–₱505 range) |
| A1.11 | Crusher Driver: L298N dual H-bridge driver | 1 | 79.00 | 79.00 | 79.00 | Crusher pulse-width modulation (PWM) + relay interlock |
| A1.12 | Agitator Stage: 12 V stirrer motor, impeller & PWM driver | 1 | 750.00 | 750.00 | — | DualNode continuous stirring absent in SingleNode bill of materials (BOM) |
| A1.13 | Acid Dosing Pump: 12 V DC peristaltic (INTLLAB, 19–100 mL/min) | 1 | 435.00 | 435.00 | 435.00 | Gated by monitoring-only mode with automatic actuation disabled (₱370–₱500) |
| A1.14 | Drain Valve: 12 V DC normally-closed (NC) solenoid valve | 1 | 390.00 | 390.00 | 390.00 | Fail-closed drain (within ₱350–₱427 range) |
| A1.15 | Manual Bypass Ball Valve + chemical tee fittings | 1 | 240.00 | 240.00 | — | Parallel manual drain path while NC solenoid stays locked off (automatic actuation disabled) |
| A1.16 | Inline Sediment Filter: 80-mesh (177 um) food-grade stainless steel | 1 | 240.00 | 240.00 | 240.00 | Upstream of solenoid/bypass below 15-degree conical sump |
| A1.17 | Relay Isolation: 4-channel 5 V optocoupled relay bank | 1 | 110.00 | 110.00 | 110.00 | Active-LOW pre-latched HIGH (Node 1 free GPIOs omit external I/O expander needed in SingleNode, ₱115.00) |
| A1.18 | Hardware Emergency Stop: latching NC mushroom switch | 1 | 220.00 | 220.00 | — | Dedicated pull-up emergency interlock (**budgeted in A1 but pending pre-deployment integration**: current bench firmware runs with hardware E-stop installation and automatic physical actuation disabled) |
| A1.19 | Main Power Supply: 12 V 15 A (180 W) switched-mode power supply (SMPS) | 1 | 525.00 | 525.00 | 525.00 | Primary 12 V actuator rail (within ₱450–₱600 range) |
| A1.20 | DC Regulation & Protection: 2x LM2596/MP1584 5 V buck + 1N5819/1N4007 diodes | 1 | 239.00 | 239.00 | 139.00 | Separate Node 1/Node 2 5 V logic rails + inductive flyback clamping (+₱100.00 DualNode delta) |
| A1.21 | Reaction Vessel: 5.0 L food-grade polypropylene (PP) conical-sump vessel + baffled lid | 1 | 185.00 | 185.00 | 185.00 | 4.0 L working volume with hydrophobic CO2 vent (within ₱100–₱200 range) |
| A1.22 | Fluid Lines: chemical-resistant silicone tubing (4x6 mm, 3 m) + fittings | 1 | 275.00 | 275.00 | 275.00 | Acetic acid and WCA routing (within ₱150–₱400 range) |
| A1.23 | Frame & Dual-Node Enclosure: acrylic/plywood housing + rubber grommets | 1 | 920.00 | 920.00 | 550.00 | Dedicated HMI bezel + controller box + vibration grommets (+₱370.00 DualNode delta) |
| A1.24 | Wiring & Universal Asynchronous Receiver-Transmitter 1 (UART1) Inter-Node Harness: perfboard, 330–1,000 Ohm resistors, star-ground terminals | 1 | 780.00 | 780.00 | 550.00 | Cross-wired UART1 (460.8 kbps) + separate AGND/PGND buses (+₱230.00 DualNode delta) |
| A1.25 | Fasteners & Mounting Hardware: stainless stand-offs, brackets, glands | 1 | 300.00 | 300.00 | 300.00 | Mechanical assembly (within ₱200–₱400 range) |
| | *Legacy SingleNode-only items omitted on DualNode (Sunton 5.0-in ₱2,500 + PCF8574 ₱115)* | — | — | *0.00* | *2,615.00* | Replaced by lines A1.1–A1.3 and native Node 1 GPIOs |
| | **TOTAL A1 REACTOR HARDWARE** | | | **12,246.00** | **9,746.00** | **DualNode delta = +₱2,500.00 (+25.65%) over SingleNode** |

*Note.* Ultrasonic level sensing remains disabled in active v1 firmware, so an optional ultrasonic level sensor is excluded from A1. The upper DualNode price sensitivity (+₱3,500.00 over SingleNode, i.e., A1 = ₱13,246.00) is stress-tested in Section 5.4.

Table 3 itemizes the A2 calibration, A3 analytical validation, and A4 tomato seedling-test schedules.

**Table 3**

*Itemized Ledger 1 Calibration (A2), Analytical Validation (A3), and Pot Trial (A4) Schedules*

| Category / Line | Itemized Specification | Amount (₱) | Reconciliation & Technical Basis |
| --- | --- | ---: | --- |
| **A2.1** | Certified/traceable calibration mass set (100 g, 200 g, 500 g, 1 kg) | 1,450.00 | Referenced to Department of Science and Technology – Industrial Technology Development Institute (DOST-ITDI) calibration schedules; the set totals 1.8 kg, so the upper part of the 5 kg range is covered with borrowed traceable masses or water-filled containers weighed on a calibrated laboratory balance |
| **A2.2** | Reference pH calibration buffers (4.01, 7.00, 10.00, 500 mL each) + 3 M KCl | 592.00 | Commissioning two-point slope verification (85%–105%) |
| **A2.3** | Reference thermometer cross-check and calibration log documentation | 300.00 | Verifies DS18B20 monotonicity across operating range |
| **Subtotal A2** | **Metrological calibration** | **2,342.00** | **Carries into deployed Ledger 2 CAPEX (single set shared in 6-unit cluster)** |
| **A3.1** | Disodium ethylenediaminetetraacetic acid (EDTA) dihydrate, 50 g (reagent grade) | 900.00 | 0.1343 mol = about 13.4 L of 0.01 M titrant, or roughly 800 titrations of about 16 mL (covers the 22 Obj. 3, 90 Obj. 4, 15 Obj. 5, and 15 Obj. 7 sample titrations, plus standards, blanks, and spikes) |
| **A3.2** | Sodium hydroxide (NaOH) United States Pharmacopeia (USP) grade, 500 g | 530.00 | Adjusts sample pH >= 12 for calcium-selective titration |
| **A3.3** | Patton-Reeder indicator (calconcarboxylic acid, Chemical Abstracts Service [CAS] 3737-95-9, 25 g) | 900.00 | Supersedes Eriochrome Black T (avoids Mg2+ interference); distinct from Calcon CAS 2538-85-4 |
| **A3.4** | Calcium carbonate (CaCO3) USP primary standard, 250 g | 900.00 | Standardizes EDTA titrant molarity |
| **A3.5** | Distilled water (20 L: 15 L base + 5 L for Objective 5 titrations) | 400.00 | Blank preparation, dilutions, and glassware rinsing (+₱100.00 over 15 L base) |
| **A3.6** | Qualitative filter paper, funnels, sample vials, and Obj. 5 consumables (+15 titrations) | 1,320.00 | ₱620.00 base filtration + ₱500.00 blanks/spikes + ₱200.00 extra tubes/filters for Obj. 5 n = 5 triplicate runs |
| **A3.7** | University chemistry laboratory glassware loan (burette, pipettes, flasks) | 2,500.00 | **In-kind non-cash loan** (₱0 cash outlay; ₱6,000.00 if bought commercially) |
| **Subtotal A3** | **Analytical validation (₱4,950.00 cash + ₱2,500.00 in-kind)** | **7,450.00** | **Atomic absorption spectroscopy (AAS) withdrawn from base cash; optional 3-sample AAS checked in Sec. 2.2** |
| **A4.1** | Tomato seeds (*Super Pope* determinate, 200 pcs) | 150.00 | Objective 7 four-week, 50-pot randomized complete block design (RCBD) seedling test |
| **A4.2** | Planting bags (50 pcs) | 175.00 | Five treatments x 10 replicates |
| **A4.3** | Standardized potting mix (30 L) | 450.00 | Growing medium for seedlings only (about 0.5 L per pot plus 5 L for raising seedlings) |
| **A4.4** | Commercial formulation comparator (NutriHydro NH Bio CalBor Supreme, 1 L) | 1,080.00 | Research procurement pack (₱36.00/g Ca at 30 g Ca/L; the cost model assumes ₱960/L, which the maker lists as a field-trial price; see the label-strength note in Section 4.3) |
| **A4.5** | Basal complete fertilizer (14-14-14, 500 g) | 265.00 | Uniform nitrogen, phosphorus, and potassium across treatments |
| **A4.6** | Hand sprayer and routine pest control consumables | 350.00 | Uniform foliar application |
| **Subtotal A4** | **Tomato seedling test (Objective 7)** | **2,470.00** | **Reconciles directly with Chapters 1–3, Table 3.4.1** |

Table 4 consolidates the full Ledger 1 research-phase budget, discrete carboy feedstock (A5), and planned funding balance.

**Table 4**

*Reconciled Ledger 1 Research-Phase Budget, Discrete Carboy Feedstock (A5), and Funding Balance*

| Line | Item and Reconciled Scope | Amount (₱) | Basis and Cross-Document Reconciliation |
| --- | --- | ---: | --- |
| A1 | Reactor hardware — DualNode ESP32-S3-N16R8 governing v1 (25 items) | 12,246.00 | Table 2 (+₱2,500.00 over ₱9,746.00 SingleNode reference) |
| A2 | Metrological calibration (3 items) | 2,342.00 | Table 3 (A2.1–A2.3) |
| A3 | Analytical validation (EDTA with Patton-Reeder; at least 142 sample titrations, plus standards, blanks, and spikes) | 7,450.00 | Table 3 (₱4,950.00 cash reagents/Obj. 5 consumables + ₱2,500.00 in-kind glassware) |
| A4 | Tomato seedling test (6 items) | 2,470.00 | Table 3 (A4.1–A4.6) |
| A5 | Reaction feedstock — 40 research batches (160.0 L budget basis, about 136 L expected use; 9 x 19 L carboys) | 5,566.32 | 35 automated runs (30 Obj. 4 + 5 commissioning/blank = 140.0 L -> 8 x 19 L = 152.0 L = **₱4,947.84**, +₱390.62 discrete packaging over ₱4,557.22 pro-rated, leaving 12.0 L in Carboy #8) + **Obj. 5 n = 5 manual batches (20.0 L, ₱651.03 pro-rated value)** consuming the 12.0 L Carboy #8 residual plus 8.0 L from a 9th 19 L carboy (+₱618.48, leaving 11.0 L spill/re-run buffer on the full-charge basis); eggshell = ₱0.00. The 30 validation batches use 2.4, 2.8, 3.2, 3.6, or 4.0 L of vinegar diluted to 4.0 L (96 L in all), so expected use is 96 + 20 + 20 = 136 L if every lot is 4.5% w/v, and about 35 L of the 171 L bought is left for repeats. If the three lowest levels all used 4.0% w/v lots, use would be about 142.3 L, leaving about 28.7 L |
| A6 | Software, cloud, and publishing | 0.00 | Open-source toolchain and free tiers during research phase |
| | **Subtotal (A1–A6)** | **30,074.32** | Exact sum (12,246.00 + 2,342.00 + 7,450.00 + 2,470.00 + 5,566.32 + 0.00) |
| | *Memo: Net cash base (Subtotal less ₱2,500.00 in-kind glassware)* | *27,574.32* | *Basis for 10% contingency calculation* |
| A7 | Contingency, 10% of net cash base (₱27,574.32) | 2,757.43 | Committed draw: ₱1,242.50 collection/drying kit (4 x 10 L pails, 1 x 20 L pail, 5 labels, 2 mesh drying trays, liners, logbook); **₱1,514.93 uncommitted** (5.49% of net base) |
| | **TOTAL PROJECT COST (Gross)** | **32,831.75** | Subtotal (30,074.32) + A7 (2,757.43) |
| | Less in-kind university glassware loan | (2,500.00) | Burette, volumetric flasks, pipettes, Erlenmeyer flasks loaned by chemistry lab |
| | **NET CASH REQUIREMENT** | **30,331.75** | Total Project Cost (32,831.75) - In-Kind Glassware (2,500.00) |
| | Planned base funding (group ₱25,000.00 + barangay counterpart ₱3,000.00, verbal support only) | 28,000.00 | Legacy funding envelope (short by -₱2,331.75 after DualNode, Obj. 5, and whole-carboy upgrades) |
| | Student research group top-up (₱4,500.00 in total; the share per member is to be confirmed by the team) | 4,500.00 | Explicit team equity top-up closing the DualNode and Objective 5 funding gap |
| | **Total Reconciled Planned Funding** | **32,500.00** | Zero external loans or grants required |
| | **Unallocated Cash Headroom** | **2,168.25** | Total Planned Funding (32,500.00) - Net Cash Requirement (30,331.75); without the barangay counterpart the balance is -₱831.75 |

Figure 1 illustrates the Ledger 1 cost build-up and reconciled funding waterfall.

**Figure 1**

*Research-Phase Ledger 1 Cost Build-Up and Reconciled Funding Waterfall (DualNode v1 Baseline)*

```mermaid
flowchart LR
    A1["A1 DualNode HW: PHP 12,246.00"] --> SUB["Subtotal A1-A6: PHP 30,074.32"]
    A2["A2 Calibration: PHP 2,342.00"] --> SUB
    A3["A3 EDTA Obj 4+5: PHP 7,450.00"] --> SUB
    A4["A4 Pot Trial: PHP 2,470.00"] --> SUB
    A5["A5 9x19L Vinegar: PHP 5,566.32"] --> SUB
    A6["A6 Software/Cloud: PHP 0.00"] --> SUB
    SUB --> A7["Plus A7 10pct Contingency: PHP 2,757.43"]
    A7 --> TOT["Total Gross Cost: PHP 32,831.75"]
    TOT --> INK["Less In-Kind Glassware: PHP 2,500.00"]
    INK --> CASH["Net Cash Requirement: PHP 30,331.75"]
    FUND["Planned Funding + Top-Up: PHP 32,500.00"] --> HEAD["Cash Headroom: PHP 2,168.25"]
    CASH --> HEAD
```

**2.2 Reconciliation with Historical Proposal, AAS Cross-Check, and DualNode Topology**

1. **Legacy Proposal vs. Reconciled Ledger 1:** Chapters 1–3 (Table 3.4.1) lists a ₱16,917.00 subtotal omitting calibration (A2), feedstock (A5), contingency (A7), DualNode additions, and Objective 5 runs. Tables 2–4 reconcile all items into ₱32,831.75 gross and ₱30,331.75 net cash.
2. **Liquidity Buffer and Support Equipment:** After committing ₱1,242.50 for the collection/drying kit, **₱1,514.93** in uncommitted contingency and **₱2,168.25** in cash headroom remain (**₱3,683.18** combined buffer). Ledger 1 assumes existing host tools (Chapters 1–3, Section 3.6); an unbudgeted bench 500 VA UPS (₱1,500.00) would draw 40.7% of the combined buffer if needed.
3. **Optional AAS Trigger:** Funding an optional three-sample UPLB CAFS-IPB AAS cross-check (**₱1,950.00**, down from ₱4,750.00) from uncommitted contingency plus ₱435.07 of headroom leaves **₱1,733.18**, enough to also cover a spare ESP32-S3-DevKitC-1 board (**₱595.00**).
4. **DualNode Topology and Pre-Deployment Gates:** Splitting Node 1 (sensor/safety controller) from Node 2 (4.0-in ST7796S HMI and TLS 1.2+ HTTPS gateway) removes legacy SingleNode I/O pin collisions without an external I/O expander. Field deployment remains gated on ADS1115 ADC integration, load-cell span checks, hardware E-stop installation, DS18B20 ATC, runtime calibration persistence, non-volatile sequencing, and power-loss recovery.

---

**3. Physical Basis of One Batch**

Every benefit figure in Ledger 2 descends from Table 5 (cross-checked against the Cost-Benefit Analysis, Section 3.2, and the Multi-Species Feasibility Cross-Examination, Section 2).

**Table 5**

*Physical and Stoichiometric Basis of One Eggsfert Batch and Annual Base Throughput*

| Parameter | Value adopted | Basis |
| --- | --- | --- |
| **Vessel and working volume** | 5.0 L vessel, 4.0 L working | 20% freeboard for carbon dioxide (CO2) foaming |
| **Feedstock** | 134.2 g dry waste chicken eggshell | *Gallus gallus domesticus*, white or brown, ~22.2 eggs at 57.5 g (within the 56.77–66.20 g genotype/age range in Wegner et al., 2026), 10.5% shell fraction |
| **Eggshell purity** | 95% CaCO3 | Design assumption, slightly above the ~94% characterized by Kalaycı et al. (2025); each lot is assayed before use |
| **Extractant** | 4.0 L cane vinegar, 4.5% w/v acetic acid | Design strength, checked by titrating each carboy. Commercial vinegars vary: Rahouma (2025) titrated market samples in Tripoli, Libya, not Philippine cane vinegar. Silva et al. (2026) dissolved eggshell in commercial vinegar. Raiymbekov et al. (2024) studied organic-acid leaching of carbonates in phosphate ore, which is only an analogue for eggshell |
| **Conversion (maximum-yield case)** | About 100% of the shell, equal to 85% of 4.0 L acid capacity | Not an 85% shell conversion. Menglieva et al. (2024) isolated 76% from quail shell (see also calcium acetate synthesis in Farasat Memar & Manteghian, 2024); lower-yield results are in Table 15. Equals 0.85 x 60.0649 g = 51.0552 g Ca, matching ~100% conversion of 134.2 g shell at 95% purity (51.0515 g Ca, limiting-reagent basis) |
| **Batch duration** | Not yet measured; 29 h used for costing | Silva et al. (2026) report ~29 h when stirred at 1,000 rpm. This reactor is not stirred after the first mix, so bench runs must set the duration; at 168 h, standby electricity adds about ₱7.19 per batch |
| **Calcium yielded** | **51.06 g per batch** | 51.0552 g unrounded; 12.76 g Ca/L of concentrate |
| **Ready-to-use spray** | 2,000 L nominal (2,004 L exact) per batch | At 1:500 field dilution (1 part concentrate + 500 parts water, dilution factor D = 501) |
| **Batches per year, deployed** | 24 | Two per month, base case (10% of 240 batches/yr nominal ceiling at 36.5 h/batch reaction + turnaround) |
| **Calcium per year** | **1,225.32 g** | Computed from unrounded 51.0552 g x 24 = 1,225.3248 g |

**Feedstock Scope and Multi-Species Sensitivity:** The primary feedstock, still to be validated, is waste chicken eggshell (*Gallus gallus domesticus*) within the 40-batch Ledger 1 budget. Architecturally supported profiles (pending empirical validation) cover clean quail (*Coturnix japonica*) and unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) shells (Kalbarczyk et al., 2022; Zhang et al., 2022). Validation under A3 uses Patton-Reeder indicator (CAS 3737-95-9, pH >= 12) rather than Eriochrome Black T.

On shell-limited stoichiometry (Ca / CaCO3 = 40.078 / 100.086; ~₱6 five-year NPV variance vs. 85% acid-limited), clean quail (88%–94% CaCO3) yields NPV **₱12,846.88–₱18,479.09** (19.9–23.9 mo simple payback). Clean unsalted duck (an assumed 91% CaCO3, not a measured value, 134.2 g, +₱20.00/batch runtime/wash proxy over 63–89 h) yields **₱13,843.41** (23.1 mo payback), or **₱11,336.94** when +₱47.55/batch explicit wash labor replaces the +₱20.00/batch proxy.

Increasing 91% duck shell mass to 140.0989 g exact (matching 51.0515 g Ca) lifts NPV to **₱17,598.21** with the +₱20.00/batch proxy and **₱15,091.74** with +₱47.55/batch explicit wash labor (**₱17,598.91** and **₱15,092.44** at literal 140.1 g). Unadjusted 75% duck shell turns negative (**-₱1,175.80**, BCR 0.98), requiring upward dosing. Excluded feedstocks: salted duck eggs (*itlog na maalat*, Mopera et al., 2021; Li et al., 2022), pidan, *balut* shells, bone, clam, oyster shell, and non-cane vinegars.

---

**4. Unit Economics and Fixed Operating Schedule (Ledger 2)**

**4.1 Variable Cost per Batch and Unit Cost of Output**

Under the DualNode v1 baseline with full per-batch consumables and 29 h standby electricity, variable cost is **₱385.89/batch** (**₱244.33** cash). Ready-to-use 1:500 spray costs **₱0.1222/L** nominal (**₱0.1219/L** exact) in cash and **₱0.2302/L** on annual cash MOOE across 48,096 L/yr (Table 6).

**Table 6**

*Variable Operating Cost per Batch (Governing DualNode v1, 24 Batches/Year Base Case)*

| Cost element | Amount (₱) | Basis and Precision Note |
| --- | ---: | --- |
| Cane vinegar, 4.0 L @ ₱32.5516/L | 130.21 | 19 L carboy at ₱618.48 (₱130.2063 exact) |
| Waste eggshell, 134.2 g | 0.00 | Donated food-service waste |
| Electricity (0.0083 kWh active + 29 h DualNode standby) | 1.62 | Meralco August 2026 rate (~₱14.73/kWh): ₱0.1223 active motor/pump/valve + ₱1.5000 continuous DualNode standby (~3.51 W avg **unbenchmarked planning estimate pending wattmeter verification** over 29 h = 0.1018 kWh; 0.0083 x 14.73 + 1.5000 = ₱1.622259 unrounded; a 10 W standby sensitivity [~₱4.27/batch standby, ₱4.39/batch total, +₱66.52/yr] shifts Base NPV by -₱252.17 to ₱19,172.02) |
| pH calibration buffers, 3 M KCl, and distilled rinse | 32.50 | pH 4.01/7.00/10.00 buffer cups, storage solution & rinse water (₱780.00/yr at 24 batches) |
| Packaging (4 x 1 L HDPE bottles + waterproof dosing labels) | 80.00 | 4 x ₱18.00 child-capped opaque 1 L HDPE bottles + 4 x ₱2.00 printed labels (96/yr = ₱1,920.00/yr at 24 batches) |
| *Subtotal cash variable cost per batch* | *244.33* | *Excludes imputed labor (₱244.3286 exact; matches sum of printed cash lines)* |
| Operator attendance, 1.0 h (dry-season benchmark) | 94.38 | Wage Order No. NCR-28 (₱755.00/8 h = ₱94.375/h, Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026); realistic 1.0–1.25 h incl. 15–20 min CIP tested in Table 15 |
| Feedstock collection and preparation, 0.5 h (dry-season benchmark) | 47.19 | Wage Order No. NCR-28 (₱47.1875 exact); realistic 1.0–1.5 h prep tested in Table 15 |
| **Total variable cost per batch (Economic)** | **385.89** | **Unrounded exact: ₱385.8911; printed lines sum to ₱385.90 due to centavo rounding on labor** |

*Note.* Batch-amortized pH probe wear (₱11.21/batch) is intentionally removed from Table 6 and budgeted instead on a strictly **12-month calendar replacement schedule** (4 probes in Years 1–4) in Table 8 (₱1,344.80/yr) so there is zero double-counting between DCF and TCO.

Table 7 normalizes unit production costs across batches, concentrate volume, elemental calcium, and diluted spray volumes.

**Table 7**

*Normalized Unit Cost of Output (DualNode v1 Base Case, 24 Batches/Year)*

| Unit of output | Full variable cost | Cash cost only | Five-Year TCO basis |
| --- | ---: | ---: | ---: |
| Per batch (51.0552 g Ca) | ₱385.89 | ₱244.33 | ₱728.01 |
| Per liter of concentrate (4.0 L) | ₱96.47 | ₱61.08 | ₱182.00 |
| Per gram of calcium | ₱7.56 | ₱4.79 | **₱14.26** |
| Per liter of ready-to-use spray at 1:500 (2,000 L nominal / **2,004 L exact**, D = 501) | ₱0.1929 / **₱0.1926** | ₱0.1222 / **₱0.1219** | ₱0.3640 / **₱0.3633** |
| Per liter of ready-to-use spray at 1:1000 (4,000 L nominal / **4,004 L exact**, D = 1001) | ₱0.0965 / **₱0.0964** | ₱0.0611 / **₱0.0610** | ₱0.1820 / **₱0.1818** |

*Note.* On an annual cash MOOE basis (₱11,073.17/yr across 24 batches), spray cost equals ₱0.2307/L (48,000 L/yr nominal) or **₱0.2302/L** (48,096 L/yr exact at 2,004 L/batch).

**4.2 Itemized Annual Fixed OPEX and Reconciled Barangay MOOE Schedule (Ledger 2)**

Table 8 replaces the prior unitemized ₱1,500.00/yr allowance with itemized fixed maintenance and batch-scaled consumables, establishing the annual MOOE budget used across companion studies.

**Table 8**

*Itemized Annual Fixed OPEX and Complete Barangay MOOE Schedule (Single Unit, 24 Batches/Year)*

| OPEX / MOOE Component | Annual (₱/yr) | Monthly (₱/mo) | Classification & Itemized Basis |
| --- | ---: | ---: | --- |
| Backend and data services (standalone) | 2,964.48 | 247.04 | Fixed: starter virtual machine (VM) & database allocation (managed PostgreSQL instance, FastAPI cloud worker with TLS hosting, and push relay) |
| pH probe calendar replacement (12-month schedule) | 1,344.80 | 112.07 | Fixed maintenance reserve: 4 probes x ₱1,681.00 replaced annually in Years 1–4 over 5 yr (within min(150 batches, 12–18 mo) probe spec; a 15–18 mo cycle uses 3 probes) |
| Mechanical spares and neutralization | 400.00 | 33.33 | Fixed maintenance: 4x6 mm silicone tubing (₱180), 80-mesh gaskets (₱120), NaHCO3/lime (₱100) |
| MicroSD card annual replacement | 200.00 | 16.67 | Fixed maintenance: 1 x 8 GB Class 10 card per year against flash wear |
| 500 VA UPS 5-year replacement reserve | 300.00 | 25.00 | Base model (₱1,500.00 unit / 5 yr, assuming an existing municipal office 500 VA UPS at Year 0; bare AVRs explicitly excluded); greenfield Year-0 purchase shifts CAPEX to ₱16,088.00 with ₱0/yr MOOE reserve in Fiscal & Table 15 Sensitivity |
| **Total annual fixed cost (1 unit)** | **5,209.28** | **434.11** | **Cloud (₱2,964.48) + fixed hardware/probe maintenance (₱2,244.80)** |
| *Memo — Batch-scaled MOOE consumables (24 batches)* | *2,700.00* | *225.00* | *pH buffers/KCl/rinse (₱780.00/yr) + 96 x 1 L HDPE bottles and labels (₱1,920.00/yr)* |
| *Memo — Combined consumables, probe & spares MOOE* | *4,944.80* | *412.07* | *Replaces prior ₱1,500.00/yr placeholder (₱2,244.80 fixed + ₱2,700.00 batch-scaled)* |
| *Memo — Variable vinegar + electricity (24 batches)* | *3,163.89* | *263.66* | *Cane vinegar (₱3,124.95/yr) + active & standby electricity (₱38.93/yr, from 24 x ₱1.622259)* |
| **Total Annual Cash MOOE (24 batches/yr)** | **11,073.17** | **922.76** | **All out-of-pocket cash (₱5,863.89 cash variable + ₱5,209.28 fixed; excludes imputed labor)** |
| Imputed operator & prep labor (36.0 h/yr) | 3,397.50 | 283.13 | 24 batches x 1.5 h/batch dry-season minimum benchmark at ₱94.375/h (Wage Order No. NCR-28; realistic 2.0–2.75 h/batch tested in Table 15) |
| **Total Annual Economic OPEX (24 batches/yr)** | **14,470.67** | **1,205.89** | **Cash MOOE (₱11,073.17) + imputed labor (₱3,397.50); unrounded ₱14,470.6658** |

*Note.* The wage basis is Wage Order No. NCR-28 (₱755.00/day, non-agriculture). Its recitals state that the earlier Wage Order No. NCR-27 was stopped by court orders and never took effect.

**4.3 Comparator Benchmarking and Output Valuation**

Evidence on calcium sprays is mixed: Wu et al. (2025) reported better tomato yield and quality, while Karlsons et al. (2023) found no gain in fruit calcium or yield and no prevention of blossom-end rot. One Philippine trial reported less blossom-end rot with eggshell treatments (Laborte & Hitalia, 2025). This product has not been tested on a crop. Against **NutriHydro NH Bio CalBor Supreme** (assumed ₱960.00/L at 30 g Ca/L = **₱32.00/g Ca**; ₱1,080–₱1,200/L in Table 15), Eggsfert's five-year TCO (**₱14.26/g Ca**) is 55.4% lower.

*Label-strength note.* The base case takes CalBor Supreme at an assumed 3.0% w/v calcium (30 g Ca/L). The maker's page gives 2.85% calcium and does not say whether that is by weight (w/w) or weight per volume (w/v), so the label of the purchased bottle must be checked. The same page lists ₱960 per liter as a field-trial price, so the ordinary price must also be confirmed. If 2.85% is w/v (28.5 g Ca/L), the comparator costs ₱33.68/g Ca, base NPV becomes ₱24,118.03, and full-stack NPV becomes ₱7,742.11. If 2.85% is by weight and the liquid has an assumed density of 1.2 kg/L (34.2 g Ca/L), the comparator costs ₱28.07/g Ca, base NPV falls to ₱8,471.90, and full-stack NPV is -₱7,904.02. The base costs stay unchanged until the label is confirmed.

The **60% ex-ante target VR factor** (₱19.20/g Ca) is an unverified threshold hypothesis, not an empirical finding. VR means the share of the commercial price that users really save. A crop trial gives a crop-response ratio, and that equals VR only if gardeners cut their purchases in the same proportion, so avoided purchases must also be recorded. Eggsfert yields unformulated calcium acetate (pH >= 5.20 floor; equilibrium pH ~5.51 vs. pH 7.2–8.2 in British Pharmacopoeia Commission, 2025) without boron or chelators. It disclaims Republic Act No. 10068 (2010) organic certification and lacks Presidential Decree No. 1144 (1977) FPA registration, confining thesis output to the Objective 7 seedling test (supervised, internal, and reviewed by experts before it starts; PD No. 1144 covers both manufacture and use of unregistered fertilizer, and how it applies to small internal research has not been confirmed with the FPA) and requiring post-thesis FPA/DA-BAFS clearance and Republic Act No. 10173 (2012) data custody.

Breakeven VR tightens from **46.9%** (base) and **48.6%** (hardware/probe/kit stack) to **54.8%** (2.5 h/batch + dehydrator), **56.3%** (2.75 h/batch + dehydrator), and **57.95%** (full stack). A future full-season trial would therefore apply a tiered Go/No-Go gate: with a dehydrator, **VR >= 54.9%** at 2.5 h/batch or **VR >= 56.3%** at 2.75 h/batch, and **VR >= 58.0%** under the full operational stack (**48.6%** only if Objective 5 shows <= 1.5 h/batch dry-season labor). Gates are rounded up from the break-even points, and the gate that applies follows the measured labor and equipment. Section 5.3 and Table 15 test substitutes, price bands, and 12% VAT stripping.

Figure 2 compares Eggsfert unit calcium costs and 60% target VR valuation against the NutriHydro benchmark.

**Figure 2**

*Cost and Valuation per Gram of Elemental Calcium Delivered Against NutriHydro NH Bio CalBor Supreme*

```mermaid
xychart-beta
    title "Cost and Valuation per Gram of Calcium Delivered (PHP/g Ca)"
    x-axis ["Eggsfert Cash", "Eggsfert Var", "Eggsfert 5-Yr TCO", "Eggsfert 60pct VR", "NutriHydro Assumed"]
    y-axis "PHP per gram Ca" 0 --> 35
    bar [4.79, 7.56, 14.26, 19.20, 32.00]
```

*Note.* NutriHydro NH Bio CalBor Supreme benchmark is ₱32.00/g Ca, from the assumed ₱960/L and 30 g Ca/L; ₱19.20/g Ca reflects 60% target VR.

---

**5. Investment Appraisal, DCF, and Sensitivity Analysis (Ledger 2)**

**5.1 Economic Appraisal, Fiscal Cash-Flow Appraisal, and Year 0–5 DCF Schedule**

All DCF models use constant August 2026 pesos (Years 0–5), ₱0.00 salvage value, and steady-state 24 batches/yr from Year 1. Under **Financial Market-Price Shadow Valuation at the 10% NEDA ICC SDR** (VAT-inclusive benchmarks, volunteer labor at 100% of the ₱755.00/day NCR-28 wage, Year-3 ₱420.00 solenoid, 60% target VR), the unit yields **NPV = ₱19,424.19**, discounted BCR **1.28** (**1.35** undiscounted), IRR **54.63%**, and payback **22.2 mo discounted** (**19.3 mo simple**). The conservative case fails (**-₱22,477.14**).

Table 9 compares Single-Unit Economic, Barangay 173 Fiscal Cash, and Six-Unit Cluster cash flows. Under Joint Memorandum Circular No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government [DBM-DOF-DILG], 2020), Barangay 173 may charge Year-0 CAPEX (₱14,588.00, 20.7%) to the 20% Development Fund, while recurring cash MOOE (₱11,073.17/yr plus Year-3 ₱420.00 = ₱55,785.83, 79.3%) requires annual MOOE appropriation.

Without prior municipal foliar purchases, fiscal cash NPV is **-₱56,879.56** at 10% (-₱59,133.35 at 8%; -₱51,983.13 at 15%); cash breakeven requires **63.78%** (**₱15,004.69/yr**, 15.63 L/yr of ₱960/L NutriHydro) in avoided outlays. Base CAPEX assumes an existing office 500 VA UPS (never a bare AVR). Greenfield Year-0 UPS purchase (CAPEX ₱16,088.00, MOOE ₱10,773.17/yr) shifts Fiscal NPV to **-₱57,242.32** and Economic NPV to **₱19,061.43** (IRR 50.1%); adding the ₱1,242.50 kit yields **-₱58,484.82** fiscal and **₱17,818.93** economic (Table 15).

**Table 9**

*Complete Year 0–5 DCF Schedule at 10% Discount Rate (Single-Unit Economic, Barangay 173 Fiscal Cash, and Six-Unit Cluster)*

| Year | 10% Disc. Factor | 1-Unit Econ. Net CF (₱) | 1-Unit Econ. PV (₱) | 1-Unit Econ. Cum. PV (₱) | Bgy 173 Fiscal Cash CF (₱) | Bgy 173 Fiscal PV (₱) | 6-Unit / Unit Econ. CF (₱) | 6-Unit / Unit Econ. PV (₱) | 6-Unit Cluster Total PV (₱) |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **0** | 1.0000 | (14,588.00) | (14,588.00) | (14,588.00) | (14,588.00) | (14,588.00) | (12,636.33) | (12,636.33) | (75,818.00) |
| **1** | 0.9091 | 9,055.57 | 8,232.34 | (6,355.66) | (11,073.17) | (10,066.51) | 11,525.97 | 10,478.16 | 62,868.94 |
| **2** | 0.8264 | 9,055.57 | 7,483.94 | 1,128.28 | (11,073.17) | (9,151.38) | 11,525.97 | 9,525.60 | 57,153.58 |
| **3** | 0.7513 | 8,635.57 | 6,488.03 | 7,616.31 | (11,493.17) | (8,634.99) | 11,105.97 | 8,344.08 | 50,064.48 |
| **4** | 0.6830 | 9,055.57 | 6,185.08 | 13,801.39 | (11,073.17) | (7,563.12) | 11,525.97 | 7,872.39 | 47,234.36 |
| **5** | 0.6209 | 9,055.57 | 5,622.80 | **19,424.19** | (11,073.17) | (6,875.56) | 11,525.97 | 7,156.72 | **42,940.33** |
| **Total** | — | **30,269.86** | **19,424.19** | — | **(70,373.83)** | **(56,879.56)** | **44,573.53** | **30,740.61** | **184,443.69** |

*Note.* Year 3 deducts ₱420.00/unit (₱2,520.00 cluster) solenoid replacement. Six-unit Year-0 CAPEX equals 6 x ₱12,246.00 + 1 x ₱2,342.00 = ₱75,818.00 (₱12,636.33/unit). Printed column sums differ by ₱0.01–₱0.03 from exact unrounded totals due to centavo rounding.

Table 10 summarizes the Conservative, Base Case, and Optimistic scenario appraisals at the 10% SDR.

**Table 10**

*Scenario Appraisal (Conservative, Base Case, and Optimistic — Single-Unit Economic DCF at 10%)*

| Measure | Conservative | Base Case | Optimistic |
| --- | ---: | ---: | ---: |
| Batches per year | 12 | 24 | 48 |
| Value retention (target assumption) | 40% | 60% | 80% |
| Implied value of output | ₱12.80/g | ₱19.20/g | ₱25.60/g |
| Capacity utilization (of 240 batches/yr ceiling at 36.5 h/batch) | 5% | 10% | 20% |
| Calcium produced per year | 612.66 g | 1,225.32 g | 2,450.65 g |
| Gross annual benefit | ₱7,842.08 | ₱23,526.24 | ₱62,736.63 |
| Total annual economic OPEX | ₱9,839.97 | ₱14,470.67 | ₱23,732.05 |
| **Net annual economic benefit** | **-₱1,997.89** | **₱9,055.57** | **₱39,004.58** |
| **Payback period (Discounted at 10% / Simple)** | **Not achieved** | **22.2 mo / 19.3 mo** | **4.9 mo / 4.5 mo** |
| **Economic NPV at 10% over 5 years** | **-₱22,477.14** | **₱19,424.19** | **₱132,954.50** |
| **IRR** | **Undefined (all cash flows are negative)** | **55% (54.63%)** | **267% (266.82%)** |
| **BCR (PV(B) / PV(C) at 10% [primary] / 5-yr undisc. TCO)** | **0.57 / 0.61** | **1.28 / 1.35** | **2.27 / 2.35** |

*Note.* Primary PV(B) / PV(C) (10%) equals ₱89,182.95 / ₱69,758.76 = 1.28 in the base case (₱29,727.65 / ₱52,204.79 = 0.57 conservative; ₱237,821.20 / ₱104,866.70 = 2.27 optimistic). Undiscounted five-year TCO totals are ₱64,207.86 (conservative), ₱87,361.33 (base), and ₱133,668.26 (optimistic).

Table 11 reports discount-rate sensitivity across 8%, 10%, and 15%.

**Table 11**

*Discount-Rate Sensitivity (Single-Unit Base Case: 24 Batches/Year, 60% Value Retention)*

| Discount rate | Economic NPV (5 yr, 1 unit) | PV(B) / PV(C) | Discounted payback | Barangay Fiscal Cash NPV (Zero Cash Rev.) | Basis |
| :---: | ---: | ---: | ---: | ---: | --- |
| **8%** | ₱21,234.86 | 1.29 | 21.6 months | (₱59,133.35) | Lower sensitivity bound |
| **10%** | **₱19,424.19** | **1.28** | **22.2 months** | **(₱56,879.56)** | Official NEDA ICC public-sector SDR (base case) |
| **15%** | ₱15,491.52 | 1.24 | 23.8 months | (₱51,983.13) | Pre-2016 NEDA hurdle / commercial upper bound |

*Note.* The 10% rate comes from the 2016 NEDA ICC revision. NEDA has since become the Department of Economy, Planning, and Development. Whether 10% is still the current official rate was not confirmed, so the 8% and 15% rows should be read with it.

Figure 3 visualizes the five-year Economic and Barangay Fiscal NPV spread across scenarios, discount rates, and counterfactuals.

**Figure 3**

*Five-Year Net Present Value Across Scenarios, Discount Rates, and Counterfactuals (PHP)*

```mermaid
xychart-beta
    title "Five-Year Economic and Fiscal NPV Across Scenarios (PHP)"
    x-axis ["CaNO3 Bulk High", "Bgy Fiscal 10pct", "Conservative 10pct", "Base 15pct", "Base 10pct", "Base 8pct", "6-Unit Per Unit", "Optimistic 10pct"]
    y-axis "NPV (PHP)" -65000 --> 140000
    bar [-58982, -56880, -22477, 15492, 19424, 21235, 30741, 132955]
```

**5.2 Five-Year Total Cost of Ownership (Single Unit)**

Embedding the ₱1,344.80/yr calendar pH probe reserve inside fixed OPEX (Table 8) aligns five-year TCO (**₱87,361.33**) identically to CAPEX + 5 x OPEX + Year-3 solenoid with zero discrepancy (Table 12).

**Table 12**

*Five-Year Total Cost of Ownership Breakdown (Single Unit, 120 Batches)*

| Component | Five-year cost (₱) | Share |
| --- | ---: | ---: |
| Capital: DualNode reactor and calibration (A1 + A2) | 14,588.00 | 16.70% |
| Cane vinegar (120 batches) | 15,624.76 | 17.89% |
| Electricity (0.0083 kWh active + 29 h standby, 120 batches; 120 x ₱1.622259, vs. ₱194.68 using rounded ₱1.6223) | 194.67 | 0.22% |
| pH calibration buffers, 3 M KCl, and distilled rinse (120 batches) | 3,900.00 | 4.46% |
| Packaging: 480 x 1 L HDPE bottles & printed dosing labels (120 batches) | 9,600.00 | 10.99% |
| pH probe calendar replacements (4 x ₱1,681.00 over 5 yr, 12-mo Yr 1–4 schedule) | 6,724.00 | 7.70% |
| Solenoid valve replacement (Year 3) | 420.00 | 0.48% |
| Mechanical spares, annual MicroSD cards, & 500 VA UPS 5-year replacement reserve | 4,500.00 | 5.15% |
| Cloud backend and data services (standalone, ₱2,964.48/yr x 5) | 14,822.40 | 16.97% |
| Operator and collection labor, imputed (120 x 1.5 h x ₱94.375/h, dry-season benchmark) | 16,987.50 | 19.45% |
| **TOTAL FIVE-YEAR COST OF OWNERSHIP** | **87,361.33** | **100.00%** |
| **Per gram of calcium (6,126.62 g exact over 5 yr)** | **₱14.26** | |

*Note.* Individual component shares round to 100.01% (16.70 + 17.89 + 0.22 + 4.46 + 10.99 + 7.70 + 0.48 + 5.15 + 16.97 + 19.45) due to two-decimal rounding against the exact 100.00% total.

**5.3 Switching Values, Counterfactual Substitute Sensitivity, and Labor-Only Withdrawal**

Table 13 reports the NPV-zero switching thresholds and operating break-even volume.

**Table 13**

*NPV-Zero Switching Values and Operating Break-Even (NutriHydro Comparator, DualNode Base Case)*

| Switching value (vs. NutriHydro) | Threshold | Base case | Margin |
| --- | ---: | ---: | --- |
| Value of calcium delivered | ₱15.02 per gram | ₱19.20 per gram | 21.8% of value can be lost |
| Value retention factor | 46.9% | 60.0% | 13.1 percentage points |
| Throughput | 15.4 batches per year | 24.0 batches per year | 35.9% of volume can be lost |
| Operating break-even volume | 8.8 batches per year | 24.0 batches per year | Covers annual economic OPEX only (zero CAPEX recovery) |

Table 14 evaluates counterfactual calcium substitutes and lower value-retention cases.

**Table 14**

*Counterfactual Substitute Sensitivity (24 Batches/Year, 10% Economic DCF)*

| Counterfactual / Value Benchmark | Value (₱/g Ca) | Gross Benefit/yr | Net Benefit/yr | 5-Yr NPV (10%) | PV(B) / PV(C) | Conclusion |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| NutriHydro CalBor Supreme, 60% VR (base) | ₱19.20 | ₱23,526.24 | ₱9,055.57 | **₱19,424.19** | **1.28** | Conditional: positive only if all output displaces foliar chelate, essentially all shell reacts, and a future trial confirms 60% VR |
| NutriHydro CalBor Supreme, 30% VR | ₱9.60 | ₱11,763.12 | (₱2,707.55) | (₱25,167.29) | 0.64 | Fails below 46.9% VR switching threshold |
| Manual DIY WCA (labor-inclusive, NCR-28) | ₱8.10 | ₱9,925.13 | (₱4,545.53) | (₱32,134.70) | 0.54 | Manual 3 h labor + vinegar without concentration assay |
| Manual DIY WCA (acid-only) | ₱2.55 | ₱3,124.58 | (₱11,346.09) | (₱57,914.15) | 0.17 | Hardware/cloud/MOOE overhead exceeds acid-only DIY cost |
| Water-soluble Ca(NO3)2, bulk high | ₱2.32 | ₱2,842.75 | (₱11,627.91) | (₱58,982.49) | 0.15 | Reactor is uneconomic as generic bulk soluble-Ca substitute |
| Water-soluble Ca(NO3)2, bulk low | ₱1.26 | ₱1,543.91 | (₱12,926.76) | (₱63,906.13) | 0.08 | Bulk calcium nitrate undercuts reactor TCO (₱14.26/g) |
| Ca(NO3)2 garden repack / eggshell powder | ₱0.63 | ₱771.95 | (₱13,698.71) | (₱66,832.45) | 0.04 | Commodity garden repack / insoluble solid powder |

**Withdrawal of Standalone Labor-Displacement Payback:** An earlier draft claimed CAPEX repaid in 32.0 months on displaced labor alone (2.0 h/batch x 24 x ₱94.375/h = ₱4,530.00/yr). That claim is economically invalid and withdrawn. Excluding fertilizer value, running 24 batches/year incurs **₱11,073.17/yr** in cash MOOE, so ₱4,530.00/yr offsets only **40.91%** and leaves a **-₱6,543.17/yr** cash deficit.

Furthermore, automated labor savings remain conditional on closing mandatory hardware, firmware, and safety gates (external ADC, emergency stop, temperature compensation, calibration persistence, and Objective 5 time-motion trials). The Operational Feasibility (OF) Study budgets **2.0–2.75 h/batch** including cleaning and preparation rather than the 1.5 h/batch dry-season benchmark.

**5.4 Ledger 2 Stress-Test Matrix**

Table 15 stress-tests labor hours, monsoon dehydration, the Full Simultaneous Operational Stack, comparator bands, VAT stripping, Year-0 UPS/kit timing, reusable jugs, and discrete probe aging.

**Table 15**

*Ledger 2 Cost-Boundary, Labor-Hour, Monsoon Dehydrator, Full Operational Stack, Comparator-Band, VAT-Stripped, Year-0 Timing, Reusable-Container, and Probe-Aging Stress Tests (24 Batches/Year, 60% VR, 10% DCF)*

| Stress-Test Scenario | Adjustment vs. Base Case | 5-Yr NPV (₱) | PV(B) / PV(C) | IRR (%) | Switching VR / Price |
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
| Realistic shell conversion (85% of shell, Base) | 43.3938 g Ca/batch; 1.5 h/batch | 6,041.30 | 1.09 | 25.2% | 55.2% (₱17.67/g) |
| Realistic shell conversion (85% of shell + Full Stack) | 43.3938 g Ca/batch with full stack | (10,334.61) | 0.88 | -12.6% | 68.2% (₱21.82/g) |
| Low shell conversion (76% of shell, Base) | 38.7992 g Ca/batch | (1,984.58) | 0.97 | 4.5% | 61.8% (₱19.76/g) |
| Low shell conversion (76% of shell + Full Stack) | 38.7992 g Ca/batch with full stack | (18,360.50) | 0.79 | -38.7% | 76.3% (₱24.40/g) |
| Year-1 12-batch ramp-up + Full Stack | 12 batches in Year 1 (dehydrator electricity also halved that year), then 24/yr, with full stack | (2,068.48) | 0.97 | 6.5% | 61.6% |
| One-garden demand limit (15,600 L/yr used, 24 batches made) | 32.4% of output replaces purchases | (40,832.16) | 0.41 | n/a | Above 100% |
| One-garden demand limit (batches cut to 7.8/yr) | 15,600 L/yr made and used | (17,111.52) | 0.63 | n/a | 95.5% (₱30.56/g) |
| Comparator label strength: 28.5 g Ca/L (if 2.85% is w/v) | ₱960/L = ₱33.68/g Ca (Full Stack NPV ₱7,742.11, SwVR 55.1%) | 24,118.03 | 1.35 | 64.2% | 44.6% (₱15.02/g) |
| Comparator label strength: 34.2 g Ca/L (if 2.85% is by weight, assumed density 1.2 kg/L) | ₱960/L = ₱28.07/g Ca (Full Stack NPV -₱7,904.02, SwVR 66.1%) | 8,471.90 | 1.12 | 30.9% | 53.5% (₱15.02/g) |
| Comparator sensitivity: NutriHydro ₱1,080/L (₱36/g Ca) | Research pack comparator (+₱4.00/g Ca at 60% VR -> ₱26,467.02/yr benefit; Full Stack NPV ₱14,196.13, SwVR 51.5%) | 30,572.05 | 1.44 | 77.1% | 41.7% (₱15.02/g) |
| Comparator sensitivity: NutriHydro ₱1,200/L (₱40/g Ca) | Highest listing found (+₱8.00/g Ca at 60% VR -> ₱29,407.80/yr benefit; Full Stack NPV ₱25,344.00, SwVR 46.4%) | 41,719.92 | 1.60 | 98.7% | 37.5% (₱15.02/g) |
| **12% VAT-stripped economic sensitivity** | **CAPEX ₱13,025.00, MOOE ₱9,886.76/yr, Y3 solenoid ₱375.00, NutriHydro ₱28.57/g VAT-ex; labor 100% NCR-28 (OPEX ₱13,284.26/yr)** | **15,963.11** | **1.25** | **51.4%** | **48.0% (₱13.71/g VAT-ex / ₱15.35/g retail)** |
| Year-0 500 VA UPS purchase (₱1,500.00, zero annual reserve) | CAPEX ₱16,088.00; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV -₱57,242.32) | 19,061.43 | 1.27 | 50.1% | 47.2% (₱15.10/g) |
| Year-0 500 VA UPS + collection/drying kit (+₱2,742.50) | CAPEX ₱17,330.50; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV -₱58,484.82) | 17,818.93 | 1.25 | 45.3% | 48.0% (₱15.36/g) |
| Reusable barangay garden jugs (vs. 96 x 1 L single-use HDPE) | Replace ₱1,920/yr bottles with ₱300/yr caps/labels (-₱1,620/yr; OPEX ₱12,850.67/yr; Fiscal -₱50,738.49) | 25,565.26 | 1.40 | 67.2% | 42.8% (₱13.70/g) |

*Note.* The Operational Feasibility Study itemizes 2.17 to 2.75 h/batch; the 2.0 h/batch row is a rounded lower sensitivity point. With full yield and full use of output, under barangay staffing of 2.0–2.75 h/batch Economic NPV declines 22.1%–55.3% (₱15,131.12–₱8,691.52). Under the **Full Simultaneous Operational Stack** (CAPEX ₱19,330.50, OPEX ₱16,133.88/yr), Economic NPV remains **₱3,048.27** with **57.95%** switching VR (₱18.54/g Ca), establishing the tiered future-trial Go/No-Go gate (**VR >= 54.9%** for 2.5 h/batch + dehydrator; **VR >= 56.3%** for 2.75 h/batch + dehydrator; **VR >= 58.0%** full stack; **48.6%** only if Objective 5 shows <= 1.5 h/batch labor).

Adding Year-0 500 VA UPS capitalization (+₱1,500.00 CAPEX, -₱300.00/yr reserve) inside the full stack shifts NPV by -₱362.76 to ₱2,685.50 (BCR 1.03, IRR 14.8%, switching VR 58.19%, so the gate becomes 58.2%). Eliminating single-use HDPE packaging entirely raises Economic NPV to ₱26,702.50 (Fiscal -₱49,601.25). The 12% VAT-stripped row applies a uniform 1/1.12 divisor across CAPEX, MOOE, and NutriHydro (₱28.57/g VAT-ex) as a first-order check without NEDA SERF (1.20) or SWRF (< 1.0) conversion factors.

---

**6. Economics Under Replication (Single Unit vs. Illustrative Six-Unit Cluster)**

**Scope and Demand-Absorption Statement:** This study builds **ONE** reactor (40 research batches, one seedling test). The six-unit configuration below is an **illustrative scale-up scenario** only and is neither constructed nor procured here. Six units at 24 batches/year yield **288,000 L/year nominal (288,576 L/year exact)** of diluted spray, enough for about **5,500–11,000 mature tomato plants** at an assumed 0.5 to 1.0 L per plant per week, the same assumption behind the one-garden estimate of 1,300 to 15,600 L/year. This could be absorbed only by a citywide cooperative or *Gulayan sa Paaralan* network of about 19 of the largest or 222 of the smallest gardens, never one barangay garden.

In the co-located six-unit model, reactor hardware (A1 = ₱12,246.00) scales sixfold (₱73,476.00), while one calibration kit (A2 = ₱2,342.00; ₱390.33/unit) and one cloud backend (₱494.08/unit/yr) are shared, cutting annual fixed cost per unit from **₱5,209.28** to **₱2,738.88**. If dispersed gardens require separate A2 kits (+₱11,710.00 cluster), cluster Economic NPV shifts from **₱30,740.61/unit** (**₱184,443.69**) to **₱28,788.95/unit** (**₱172,733.69**). Table 16 compares both configurations.

**Table 16**

*Single-Unit vs. Illustrative Six-Unit Shared-Backend Cluster Economics (10% Economic DCF, 24 Batches/Year, 60% VR)*

| Financial Measure | Single Unit | Cluster of Six (Per Unit / Total Cluster) |
| --- | ---: | ---: |
| Initial CAPEX (Year 0, 6 x A1 + 1 x A2 for cluster) | ₱14,588.00 | ₱12,636.33 / ₱75,818.00 |
| Annual fixed cost per unit | ₱5,209.28 | ₱2,738.88 / ₱16,433.28 |
| Annual economic OPEX per unit (₱11,073.17 / ₱8,602.77 cash) | ₱14,470.67 | ₱12,000.27 / ₱72,001.59 |
| Annual net economic benefit per unit | ₱9,055.57 | ₱11,525.97 / ₱69,155.83 |
| Five-year TCO per unit | ₱87,361.33 | ₱73,057.66 / ₱438,345.97 |
| **Payback period (Discounted at 10% / Simple)** | **22.2 mo / 19.3 mo** | **14.7 mo / 13.2 mo** |
| **Five-year economic NPV (10%)** | **₱19,424.19** | **₱30,740.61 / ₱184,443.69** |
| **Internal Rate of Return (IRR)** | **55% (54.63%)** | **87% (86.76%)** |
| **BCR (PV(B) / PV(C) [primary] / 5-yr undisc. TCO)** | **1.28 / 1.35** | **1.53 / 1.61** |

*Note.* Cluster totals reflect exact unrounded per-unit figures (6 x 73,057.6619 = ₱438,345.97; 6 x 12,000.2658 = ₱72,001.59).

Figure 4 illustrates the per-unit economic shifts from single-unit operation to the illustrative six-unit shared-backend cluster.

**Figure 4**

*Single-Unit Versus Illustrative Six-Unit Shared-Backend Economics per Unit (PHP)*

```mermaid
xychart-beta
    title "Single-Unit vs. Illustrative Six-Unit Cluster Per-Unit Economics (PHP)"
    x-axis ["1-Unit Fixed/yr", "6-Unit Fixed/yr", "1-Unit OPEX/yr", "6-Unit OPEX/yr", "1-Unit NPV", "6-Unit NPV", "1-Unit TCO", "6-Unit TCO"]
    y-axis "PHP per unit" 0 --> 90000
    bar [5209, 2739, 14471, 12000, 19424, 30741, 87361, 73058]
```

---

**7. What This Study Does Not Claim**

- **No agronomic yield benefit is monetized in the base case.** Objective 7 measures leaf safety and early growth only; tomato yield, blossom-end rot, and value retention are left to a future full-season trial. The **60% ex-ante VR threshold hypothesis** remains unverified and subject to the tiered future-trial Go/No-Go gate (**VR >= 54.9%** for 2.5 h/batch + dehydrator; **VR >= 56.3%** for 2.75 h/batch + dehydrator; **VR >= 58.0%** [57.95% exact] full operational stack; **48.6%** only if Objective 5 shows <= 1.5 h/batch dry-season labor).
- **No claim that Eggsfert is cheaper than all commercial calcium sources.** Section 5.3 shows bulk and repackaged water-soluble calcium nitrate (₱0.63–₱2.32/g Ca) undercut Eggsfert's ₱14.26/g Ca TCO (-₱58,982 to -₱66,832 economic NPV).
- **No claim that Eggsfert saves Barangay 173 treasury cash without prior foliar spending.** Without redirecting existing NutriHydro purchases, one unit requires **₱11,073.17/yr** in recurring cash MOOE (**₱70,373.83** five-year cash outlay; fiscal NPV **-₱56,879.56**, or **-₱57,242.32** with Year-0 500 VA UPS).
- **No claim of material cash benefit from waste diversion.** Diverting 3.2208 kg/yr yields ~₱1.29/yr at ₱400/tonne (₱64.42/yr at ₱20/kg). Compliance rests on Republic Act No. 9003 (2001) and MMDA Regulation No. 99-004 (1999), while post-thesis distribution and data custody remain bounded by Presidential Decree No. 1144 (1977), Republic Act No. 10068 (2010), and Republic Act No. 10173 (2012).
- **No claim that software and cloud are free in perpetuity.** They are ₱0.00 on free tiers during the research phase and ₱2,964.48/yr for a deployed standalone backend.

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

- **Utility Tariff:** Manila Electric Company (Meralco) August 2026 Metro Manila residential schedule (~₱14.73/kWh composite benchmark, kept as a planning rate; the published overall rate for a typical household was ₱14.7833/kWh, which would lower Base NPV by about ₱0.53).
- **Institutional Calibration and AAS Rates:** Department of Science and Technology – Industrial Technology Development Institute (DOST-ITDI) calibration schedule (A2 = ₱2,342.00) and UPLB CAFS-IPB Analytical Services Laboratory AAS schedule (₱1,950.00 for three samples; August 2026 rate sheet).
- **Bibliographic Provenance:** Farasat Memar & Manteghian (2024) resolves via DOI 10.22111/cpd.2024.49666.1039 to its publisher page (not in Crossref); Rahouma (2025) resolves via DOI 10.54361/ajmas.258207 with author and issue verified on the publisher page; Mopera et al. (2021) retains all six authors per the *Food Research* article record.
- **Local Vendor Quotes (August 2026):** Verified Metro Manila hardware, reagent, and agri-supply listings retained in team procurement files: DualNode A1 electronics/mechanics (₱12,246.00; replacement pH probe ₱1,681.00), cane vinegar (₱618.48/19 L carboy = ₱32.5516/L), cash A3 reagents (₱4,950.00), A4 seedling-test inputs (₱2,470.00), NutriHydro CalBor Supreme (₱960–₱1,200/L; ₱960 is the maker's field-trial price), bulk/repack Ca(NO3)2 (₱12,000–₱22,000/50 kg; ₱120/kg), 500 VA UPS (₱1,500.00), <= 80 °C dehydrator (₱2,500.00), and 1 L HDPE bottles with labels (₱80.00/batch). Companion modeling appears in the Cost-Benefit Analysis, Market Feasibility Study, Operational Feasibility Study, and Multi-Species Feasibility Cross-Examination.
