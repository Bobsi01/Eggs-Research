**FINANCIAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

---

This document provides the governing financial feasibility study and economic appraisal for **Eggsfert**, an Internet of Things (IoT) smart reactor designed to convert waste chicken eggshells and cane vinegar into water-soluble calcium acetate (WCA) liquid fertilizer with automated concentration measurement. All figures adopt the user-approved **DualNode** (`ESP32-S3-N16R8`) v1 hardware architecture, constant August 2026 Philippine pesos (PHP, ₱), a ₱0.00 Year-5 terminal salvage value convention, and full Maintenance and Other Operating Expenses (MOOE) consumables budgeting.

The analysis serves a dual purpose:

**1. Research-Phase Feasibility (Ledger 1):** To evaluate whether the student research team has sufficient secured funding to construct, calibrate, and validate a fully functional prototype reactor without external financial dependency.

**2. Deployed Unit Feasibility (Ledger 2):** To perform a five-year discounted cash-flow (DCF) appraisal from Year 0 to Year 5 evaluating both (a) a **Financial Market-Price Shadow Valuation at the 10% Philippine public-sector social discount rate (SDR)** established by the National Economic and Development Authority Investment Coordination Committee (NEDA ICC, 2016) (using Metro Manila value-added tax [VAT]-inclusive retail benchmarks without NEDA Shadow Exchange Rate [`SERF = 1.20`] or Shadow Wage Rate [`SWRF < 1.0`] conversion factors while pricing volunteer labor at 100% of the statutory ₱755.00/day NCR-27/NCR-28 minimum wage, supplemented by a uniform `1/1.12` 12% VAT-stripped sensitivity) and (b) direct Barangay 173 fiscal cash outflows excluding imputed labor.

---

**Executive Summary**

- **Affordability and Funding (Research Phase, Governing DualNode v1):** Total research project cost is **₱32,831.75**, with a net cash requirement of **₱30,331.75** after deducting ₱2,500.00 in in-kind university glassware loans. Adopting the split DualNode bench controller (`A1 = ₱12,246.00`, +₱2,500.00 over the legacy SingleNode reference), discrete 19 L carboy purchasing across all 40 research batches including Objective 5 manual comparisons (`A5 = 9 x 19 L = ₱5,566.32`), and Objective 5 titration consumables (`A3 = ₱7,450.00`) raises net cash above the initial ₱28,000.00 envelope. With a transparent **₱4,500.00 student group top-up** (bringing secured funding to **₱32,500.00**: ₱29,500.00 student group + ₱3,000.00 barangay counterpart), the research phase closes with **₱2,168.25** in unallocated cash headroom plus **₱1,514.93** in uncommitted contingency (**₱3,683.18** combined liquid buffer), confirming full research-phase affordability.
- **Production and Unit Economics:** Each 5.0 L batch (4.0 L working volume) utilizes 134.2 g of dry waste chicken eggshell and 4.0 L of 4.5% w/v cane vinegar, yielding **51.06 g of elemental calcium** (`51.0552 g` unrounded; `2,000 L` nominal / **`2,004 L` exact** total volume of ready-to-use spray at `1:500` field dilution, dilution factor `D = 501`). Variable cost per batch is **₱385.89** (**₱244.33** cash cost excluding imputed labor, including vinegar, active plus 29 h standby electricity [`~3.51 W` avg unbenchmarked planning estimate pending wattmeter verification], per-batch pH buffers, and four 1 L high-density polyethylene [HDPE] bottles with printed dosing labels), delivering ready-to-use 1:500 spray at **₱0.1222/L** nominal / **₱0.1219/L** exact (`2,004 L`) in cash (**₱0.1929/L** nominal / **₱0.1926/L** exact full variable cost; **₱0.2302/L** annual cash MOOE across `48,096 L/yr`).
- **Commercial Cost and Comparator Boundary:** On a fully loaded five-year Total Cost of Ownership (TCO) basis (**₱87,361.33**), Eggsfert delivers soluble calcium at **₱14.26/g Ca**, 55.4% below the **₱32.00/g Ca** verified low-end retail price of **NutriHydro NH Bio CalBor Supreme** (a chelated foliar calcium-plus-boron formulation, whereas Eggsfert WCA lacks boron and chelators; the `₱1,080–₱1,200/L` [`₱36–₱40/g Ca`] comparator band is also tested in Table 15). However, sensitivity testing shows that Eggsfert is **not** cost-competitive against commodity bulk water-soluble **calcium nitrate** (`₱1.26–₱2.32/g Ca`, five-year economic net present value [NPV] `-₱58,982.49` to `-₱63,906.13`) or acid-only manual do-it-yourself (DIY) WCA (`₱2.55/g Ca`, NPV `-₱57,914.15`); positive return on investment depends strictly on displacing premium nitrate-free foliar calcium sprays and confirming the **unverified *ex-ante* 60% value retention (VR) threshold hypothesis** (`₱19.20/g Ca`) above a **tiered Objective-7 Go/No-Go Deployment Gate**: **`VR >= 54.8%`** under realistic barangay staffing (`2.5–2.75 h/batch`) plus monsoon dehydrator backup, and **`VR >= 58.0%`** (`57.95%` exact) under the **Full Simultaneous Operational Stack** (whereas **`48.6%`** applies **only** if Objective 5 empirically proves `<= 1.5 h/batch` dry-season labor and solar drying avoids electric dehydration).
- **Economic vs. Fiscal Investment Appraisal (Base Case — Deployed Single Unit):** Operated at the steady-state capacity benchmark of 24 batches/year from Year 1 onward (assuming Year-0 Ledger 1 commissioning completes prior to Year 1; any Year-1 ramp delay reduces Year-1 net benefit proportionally) at the 10% NEDA ICC SDR under Financial Market-Price Shadow Valuation, the unit yields a five-year **economic NPV of ₱19,424.19** (`₱21,234.86` at 8%; `₱15,491.52` at 15%; `₱15,963.11` under 12% VAT stripping), a primary discounted Benefit-Cost Ratio (BCR; `PV_B / PV_C`) of **1.28** (**1.35** undiscounted five-year gross benefit over TCO), an Internal Rate of Return (IRR) of **55%** (`54.63%` exact), and a payback period of **22.2 months discounted** (**19.3 months simple**) on **₱14,588.00** DualNode capital expenditure (CAPEX) against **₱14,470.67/yr** economic operating expenditure (OPEX). Base CAPEX (`₱14,588.00`) assumes an existing municipal office **`500 VA` uninterruptible power supply (UPS)** (never a bare Automatic Voltage Regulator [AVR]) is available at Year 0, charging a `₱300.00/yr` replacement reserve; greenfield deployment requiring upfront Year-0 `500 VA` UPS purchase raises CAPEX to **₱16,088.00**, lowers Cash MOOE to **₱10,773.17/yr**, and adjusts Economic NPV to **₱19,061.43** (`IRR 50.1%`, or `CAPEX = ₱17,330.50` / Economic NPV **₱17,818.93** with the `₱1,242.50` collection kit). Separately, under the **Barangay 173 Fiscal Cash-Flow DCF** (excluding imputed volunteer labor and assuming zero prior municipal foliar-fertilizer cash purchases), the deployment represents a net five-year cumulative municipal cash outlay of **₱70,373.83** (`₱14,588.00` CAPEX plus `₱55,785.83` cumulative MOOE; fiscal cash NPV **-₱56,879.56** at 10%, or **-₱57,242.32** with Year-0 `500 VA` UPS capitalization and **-₱58,484.82** with both UPS and collection kit), requiring explicit Barangay MOOE appropriation of **₱11,073.17/year** (plus ₱420.00 Year-3 solenoid replacement).
- **Scale-Up and Stress-Test Resilience:** Under an illustrative six-unit shared-backend cluster (sharing one set of `A2` calibration standards under co-located logistics rather than duplicating `A2` sixfold, and sharing one cloud backend), annual fixed cost per unit drops from ₱5,209.28 to ₱2,738.88 (`OPEX = ₱12,000.27/unit`), improving `PV_B / PV_C` to **1.53** (`1.61` undiscounted), payback to **14.7 months discounted** (**13.2 months simple**), and economic NPV to **₱30,740.61/unit** (**₱184,443.69** cluster total; or `₱28,788.95/unit` / `₱172,733.69` if distributed gardens each require independent `A2` kits). Base-case economic NPV remains positive (**₱16,950.99**, IRR **43.7%**, `PV_B / PV_C` **1.23**, switching VR **48.6%**) under hardware/probe/kit stress testing (`1.5 h/batch` compressed labor, `CAPEX = ₱16,830.50` + four discrete 12-month calendar-aged pH probes in Years 1–4). Table 15 further verifies resilience under realistic volunteer labor (`2.0–2.75 h/batch`: NPV `₱15,131.12–₱8,691.52`; `3.0 h/batch`: `₱6,544.99`), monsoon electric dehydrator backup (`<= 80 °C`, `+₱2,500.00` CAPEX + `₱176.76/yr` kWh -> `₱16,254.13`; `₱7,668.00` combined with `2.5 h/batch`, switching VR `54.8%`), the **Full Simultaneous Operational Stack** (`CAPEX = ₱19,330.50`, `OPEX = ₱16,133.88/yr`, 4 discrete probes Y1–Y4 -> Economic NPV **₱3,048.27**, `PV_B / PV_C` **1.04**, IRR **15.8%**, switching VR **57.95%**), `NutriHydro` `₱1,080–₱1,200/L` comparator bands (`₱30,572.05–₱41,719.92`), Year-0 `500 VA` UPS + collection kit (`CAPEX = ₱17,330.50`, `MOOE = ₱10,773.17/yr` -> Economic NPV `₱17,818.93` / Fiscal `-₱58,484.82`), and reusable garden jugs (`₱25,565.26`).

---

**1. The Two Questions and Two Appraisal Lenses This Study Answers**

The study is built on two separate ledgers because research affordability and deployment investment return are distinct tests applied to different entities (see the Cost-Benefit Analysis, Section 3.1). Within Ledger 2, economic shadow valuation (testing total societal resource efficiency) is separated cleanly from Barangay 173 municipal fiscal cash flow (testing actual local government unit [LGU] treasury outlays). Table 1 summarizes this Two-Ledger and dual-lens appraisal structure.

**Table 1**

*Two-Ledger Financial and Economic Appraisal Architecture (Governing DualNode v1 Baseline)*

| Dimension | Ledger 1 — Research phase | Ledger 2 — Deployed unit (Economic & Fiscal) |
| --- | --- | --- |
| **Question** | Can the team afford to build and validate one DualNode reactor? | Does one reactor generate net economic value, and what is Barangay 173's cash outlay? |
| **Entity** | Student research team plus barangay counterpart | Barangay 173 or adopting LGU |
| **Test** | Net cash requirement against secured funding (incl. top-up) | Five-year Year 0–5 DCF at 10% NEDA ICC SDR (8% and 15% tested); constant Aug 2026 ₱; ₱0 salvage |
| **Headline** | **₱32,831.75 gross / ₱30,331.75 net cash** | **CAPEX ₱14,588.00; Economic OPEX ₱14,470.67/yr; Cash MOOE ₱11,073.17/yr** |
| **Verdict** | **Affordable: ₱2,168.25 headroom (₱1,514.93 uncommitted contingency)** | **Economic NPV ₱19,424.19 (`PV_B / PV_C` 1.28); Barangay Cash NPV -₱56,879.56 (zero cash revenue)** |

---

**2. Research-Phase Cost, Itemized Schedules, and Funding (Ledger 1)**

**2.1 Fully Itemized Ledger 1 Sub-Schedules (`A1`–`A5`)**

To eliminate circular attribution between hardware tables and financial ledgers, Tables 2 through 4 summarize and itemize `A1` through `A5` at verified August 2026 Metro Manila retail and institutional rates (Table 2 itemizes `A1`, Table 3 itemizes `A2–A4`, and Table 4 consolidates `A1–A7` with `A5` itemized), matching the active DualNode bench firmware (`Node 1` controller and `Node 2` human-machine interface [HMI] gateway) and the 40-batch research validation plan in Chapters 1–3 (Table 3.4.1 and Objectives 4–5).

**Table 2**

*Itemized Ledger 1 Reactor Hardware Schedule (`A1` Governing DualNode v1 vs. Legacy SingleNode Reference)*

| Line | Component / Specification | Qty | Unit Cost (₱) | DualNode `A1` (₱) | SingleNode Ref. (₱) | Hardware & Safety Basis |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| A1.1 | `Node 1` Controller: `ESP32-S3-DevKitC-1 N16R8` (16 megabyte [MB] Flash, 8 MB pseudo-static random-access memory [PSRAM]) | 1 | 595.00 | 595.00 | — | Radio-free sensor/safety controller (`Node1Pins`) |
| A1.2 | `Node 2` HMI & Gateway: `ESP32-S3-DevKitC-1 N16R8` (16 MB Flash, 8 MB PSRAM) | 1 | 595.00 | 595.00 | — | Wi-Fi/Bluetooth Low Energy (BLE) gateway (`Node2Pins`) |
| A1.3 | `Node 2` Display: 4.0-in `480x320` ST7796S Serial Peripheral Interface (SPI) thin-film transistor (TFT) + FT6336 Touch | 1 | 1,950.00 | 1,950.00 | — | Replaces integrated 5.0-in Sunton `ESP32-8048S050C` (`₱2,500.00` SingleNode) |
| A1.4 | Load Cell: 5 kg single-point aluminum cantilever | 1 | 135.00 | 135.00 | 135.00 | `10 Hz` gravimetric tracking (general-purpose input/output [`GPIO`] `5/6`; within ₱99–₱150 range) |
| A1.5 | Load Cell analog-to-digital converter (ADC): `HX711` 24-bit differential breakout | 1 | 70.00 | 70.00 | 70.00 | Differential bridge conversion (within ₱55–₱80 range) |
| A1.6 | Analog pH Sensor Kit: `PH-4502C` + `E201-BNC` probe (`SEN0161` equiv.) | 1 | 2,078.00 | 2,078.00 | 2,078.00 | Midpoint of ₱1,256–₱2,900 kit range (`GPIO 7`; replacement probe ₱1,681.00) |
| A1.7 | 16-bit Inter-Integrated Circuit (`I2C`) ADC (`ADS1115`, `HD01` upgrade) + precision 2:1 divider & decoupling | 1 | 260.00 | 260.00 | 195.00 | `ADS1115` (₱195.00) + `0.1%` `10 kOhm/10 kOhm` divider (`<= 2.5 V`) + `100 nF/10 uF` caps (₱65.00); **budgeted in `A1` but pending pre-deployment integration** (`Node 1` Wave-1 firmware currently reads native `GPIO 7` behind a `10 kOhm / 15 kOhm` divider, declares zero `I2C` pins in `node1_pins.h`, and ships `1.0F/0.0F` defaults locking `HOLD_REVIEW` until `HD01` + `DS18B20` ATC + `OP-UI-01` close) |
| A1.8 | Waterproof Temperature Probe: `DS18B20` + `4.7 kOhm` pull-up | 1 | 155.00 | 155.00 | 155.00 | `GPIO 4` 1-Wire fluid temperature (`T >= 45.0 C` safety ceiling; ₱105–₱200) |
| A1.9 | Offline Storage: SPI MicroSD module + `8 gigabyte (GB)` Class 10 card | 1 | 265.00 | 265.00 | 265.00 | Fast SPI (`FSPI`) `GPIO 10–13` (`SdBatchLogger`; within ₱230–₱300 range) |
| A1.10 | Crusher Motor: 12 V DC 40 RPM worm-gear (`5840-31ZY`, `8–10 kg-cm`) | 1 | 455.00 | 455.00 | 455.00 | Eggshell size reduction (within ₱405–₱505 range) |
| A1.11 | Crusher Driver: `L298N` dual H-bridge driver | 1 | 79.00 | 79.00 | 79.00 | Crusher pulse-width modulation (PWM) + relay interlock (`GPIO 15/16`) |
| A1.12 | Agitator Stage (`PwmAgitator`): 12 V stirrer motor, impeller & PWM driver | 1 | 750.00 | 750.00 | — | DualNode continuous stirring (`GPIO 14`) absent in SingleNode bill of materials (BOM) |
| A1.13 | Acid Dosing Pump: 12 V DC peristaltic (`INTLLAB`, `19–100 mL/min`) | 1 | 435.00 | 435.00 | 435.00 | Gated `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` (`GPIO 38`; ₱370–₱500) |
| A1.14 | Drain Valve: 12 V DC normally-closed (NC) solenoid valve | 1 | 390.00 | 390.00 | 390.00 | Fail-closed drain (`GPIO 21`; within ₱350–₱427 range) |
| A1.15 | Manual Bypass Ball Valve + chemical tee fittings | 1 | 240.00 | 240.00 | — | Parallel manual drain path while NC solenoid stays locked off (`ACTUATION = 0`) |
| A1.16 | Inline Sediment Filter: `80-mesh` (`177 um`) food-grade stainless steel | 1 | 240.00 | 240.00 | 240.00 | Upstream of solenoid/bypass below 15-degree conical sump |
| A1.17 | Relay Isolation: 4-channel 5 V optocoupled relay bank | 1 | 110.00 | 110.00 | 110.00 | Active-LOW pre-latched HIGH (`Node 1` free GPIOs omit `PCF8574` `HD06`, ₱115.00 in SingleNode) |
| A1.18 | Hardware Emergency Stop: latching NC mushroom switch (`EstopInput`) | 1 | 220.00 | 220.00 | — | `GPIO 8` `INPUT_PULLUP` emergency interlock (**budgeted in `A1` but pending pre-deployment integration**: Wave-1 firmware compiles with `NODE1_ESTOP_HARDWARE_INSTALLED = 0` and `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`) |
| A1.19 | Main Power Supply: 12 V 15 A (`180 W`) switched-mode power supply (SMPS) | 1 | 525.00 | 525.00 | 525.00 | Primary 12 V actuator rail (within ₱450–₱600 range) |
| A1.20 | DC Regulation & Protection: 2x `LM2596/MP1584` 5 V buck + `1N5819/1N4007` diodes | 1 | 239.00 | 239.00 | 139.00 | Separate Node 1/Node 2 5 V logic rails + inductive flyback clamping (+₱100.00 DualNode delta) |
| A1.21 | Reaction Vessel: 5.0 L food-grade polypropylene (PP) conical-sump vessel + baffled lid | 1 | 185.00 | 185.00 | 185.00 | `4.0 L` working volume with hydrophobic `CO2` vent (within ₱100–₱200 range) |
| A1.22 | Fluid Lines: chemical-resistant silicone tubing (`4x6 mm`, 3 m) + fittings | 1 | 275.00 | 275.00 | 275.00 | Acetic acid and WCA routing (within ₱150–₱400 range) |
| A1.23 | Frame & Dual-Node Enclosure: acrylic/plywood housing + rubber grommets | 1 | 920.00 | 920.00 | 550.00 | Dedicated HMI bezel + controller box + vibration grommets (+₱370.00 DualNode delta) |
| A1.24 | Wiring & Universal Asynchronous Receiver-Transmitter 1 (`UART1`) Inter-Node Harness: perfboard, `330–1,000 Ohm` resistors, star-ground terminals | 1 | 780.00 | 780.00 | 550.00 | Cross-wired `UART1` (`460.8 kbps`) + separate `AGND/PGND` buses (+₱230.00 DualNode delta) |
| A1.25 | Fasteners & Mounting Hardware: stainless stand-offs, brackets, glands | 1 | 300.00 | 300.00 | 300.00 | Mechanical assembly (within ₱200–₱400 range) |
| | *Legacy SingleNode-only items omitted on DualNode (Sunton 5.0-in ₱2,500 + `PCF8574` ₱115)* | — | — | *0.00* | *2,615.00* | Replaced by lines A1.1–A1.3 and native `Node 1` GPIOs |
| | **TOTAL `A1` REACTOR HARDWARE** | | | **12,246.00** | **9,746.00** | **DualNode delta = +₱2,500.00 (+25.65%) over SingleNode** |

*Note.* `NODE1_LEVEL_SENSOR_INSTALLED` remains `0` in active v1 firmware, so an optional ultrasonic level sensor is excluded from `A1`. The upper DualNode price sensitivity (+₱3,500.00 over SingleNode, i.e., `A1 = ₱13,246.00`) is stress-tested in Section 5.4.

Table 3 itemizes the `A2` calibration, `A3` analytical validation, and `A4` tomato pot-trial schedules.

**Table 3**

*Itemized Ledger 1 Calibration (`A2`), Analytical Validation (`A3`), and Pot Trial (`A4`) Schedules*

| Category / Line | Itemized Specification | Amount (₱) | Reconciliation & Technical Basis |
| --- | --- | ---: | --- |
| **A2.1** | Certified/traceable calibration mass set (`100 g`, `200 g`, `500 g`, `1 kg`) | 1,450.00 | Referenced to Department of Science and Technology – Industrial Technology Development Institute (DOST-ITDI) calibration schedules |
| **A2.2** | Reference pH calibration buffers (`4.01`, `7.00`, `10.00`, 500 mL each) + `3 M KCl` | 592.00 | Commissioning two-point slope verification (`85%–105%`) |
| **A2.3** | Reference thermometer cross-check and calibration log documentation | 300.00 | Verifies `DS18B20` monotonicity across operating range |
| **Subtotal `A2`** | **Metrological calibration** | **2,342.00** | **Carries into deployed Ledger 2 CAPEX (single set shared in 6-unit cluster)** |
| **A3.1** | Disodium ethylenediaminetetraacetic acid (EDTA) dihydrate, `50 g` (reagent grade) | 900.00 | `0.1343 mol` = `2.686 L` of `0.05 M` titrant (~135–175 titrations; covers all 90 Obj. 4 + 15 Obj. 5 + blanks) |
| **A3.2** | Sodium hydroxide (`NaOH`) United States Pharmacopeia (`USP`) grade, `500 g` | 530.00 | Adjusts sample `pH >= 12` for calcium-selective titration |
| **A3.3** | Patton-Reeder indicator (calconcarboxylic acid, Chemical Abstracts Service [`CAS`] `3737-95-9`, `25 g`) | 900.00 | Supersedes Eriochrome Black T (avoids `Mg2+` interference); distinct from Calcon `CAS 2538-85-4` |
| **A3.4** | Calcium carbonate (`CaCO3`) USP primary standard, `250 g` | 900.00 | Standardizes EDTA titrant molarity |
| **A3.5** | Distilled water (`20 L`: `15 L` base + `5 L` for Objective 5 titrations) | 400.00 | Blank preparation, dilutions, and glassware rinsing (+₱100.00 over `15 L` base) |
| **A3.6** | Qualitative filter paper, funnels, sample vials, and Obj. 5 consumables (`+15` titrations) | 1,320.00 | ₱620.00 base filtration + ₱500.00 blanks/spikes + ₱200.00 extra tubes/filters for Obj. 5 `n = 5` triplicate runs |
| **A3.7** | University chemistry laboratory glassware loan (burette, pipettes, flasks) | 2,500.00 | **In-kind non-cash loan** (₱0 cash outlay; `₱6,000.00` if bought commercially) |
| **Subtotal `A3`** | **Analytical validation (`₱4,950.00` cash + `₱2,500.00` in-kind)** | **7,450.00** | **Atomic absorption spectroscopy (AAS) withdrawn from base cash; optional 3-sample AAS checked in Sec. 2.2** |
| **A4.1** | Tomato seeds (*Super Pope* determinate, `200 pcs`) | 150.00 | Objective 7 50-pot randomized complete block design (RCBD) trial |
| **A4.2** | Planting bags (`50 pcs`) | 175.00 | Five treatments x 10 replicates |
| **A4.3** | Standardized potting mix (`30 L`) | 450.00 | Uniform growing medium |
| **A4.4** | Commercial positive control (`NutriHydro NH Bio CalBor Supreme`, `1 L`) | 1,080.00 | Research procurement pack (`₱36.00/g Ca`; low-end commercial benchmark `₱960/L`) |
| **A4.5** | Basal complete fertilizer (`14-14-14`, `500 g`) | 265.00 | Uniform nitrogen, phosphorus, and potassium across treatments |
| **A4.6** | Hand sprayer and routine pest control consumables | 350.00 | Uniform foliar application |
| **Subtotal `A4`** | **Agronomic pot trial (Objective 7)** | **2,470.00** | **Reconciles directly with Chapters 1–3, Table 3.4.1** |

Table 4 consolidates the full Ledger 1 research-phase budget, discrete carboy feedstock (`A5`), and secured funding balance.

**Table 4**

*Reconciled Ledger 1 Research-Phase Budget, Discrete Carboy Feedstock (`A5`), and Funding Balance*

| Line | Item and Reconciled Scope | Amount (₱) | Basis and Cross-Document Reconciliation |
| --- | --- | ---: | --- |
| A1 | Reactor hardware — DualNode `ESP32-S3-N16R8` governing v1 (25 items) | 12,246.00 | Table 2 (`+₱2,500.00` over ₱9,746.00 SingleNode reference) |
| A2 | Metrological calibration (3 items) | 2,342.00 | Table 3 (`A2.1`–`A2.3`) |
| A3 | Analytical validation (EDTA with Patton-Reeder; 105 titrations + blanks) | 7,450.00 | Table 3 (`₱4,950.00` cash reagents/Obj. 5 consumables + `₱2,500.00` in-kind glassware) |
| A4 | Agronomic pot trial (6 items) | 2,470.00 | Table 3 (`A4.1`–`A4.6`) |
| A5 | Reaction feedstock — 40 research batches (`160.0 L` demand; `9 x 19 L` carboys) | 5,566.32 | 35 automated runs (30 Obj. 4 + 5 commissioning/blank = `140.0 L` -> `8 x 19 L = 152.0 L` = **₱4,947.84**, `+₱390.62` discrete packaging over `₱4,557.22` pro-rated, leaving `12.0 L` in Carboy #8) + **Obj. 5 `n = 5` manual batches (`20.0 L`, `₱651.03` pro-rated value)** consuming the `12.0 L` Carboy #8 residual plus `8.0 L` from a 9th `19 L` carboy (`+₱618.48`, leaving `11.0 L` spill/re-run buffer); eggshell = `₱0.00` |
| A6 | Software, cloud, and publishing | 0.00 | Open-source toolchain and free tiers during research phase |
| | **Subtotal (`A1`–`A6`)** | **30,074.32** | Exact sum (`12,246.00 + 2,342.00 + 7,450.00 + 2,470.00 + 5,566.32 + 0.00`) |
| | *Memo: Net cash base (Subtotal less ₱2,500.00 in-kind glassware)* | *27,574.32* | *Basis for 10% contingency calculation* |
| A7 | Contingency, 10% of net cash base (`₱27,574.32`) | 2,757.43 | Committed draw: ₱1,242.50 collection/drying kit (4 x 10 L pails, 1 x 20 L pail, 5 labels, 2 mesh drying trays, liners, logbook); **₱1,514.93 uncommitted** (5.49% of net base) |
| | **TOTAL PROJECT COST (Gross)** | **32,831.75** | `Subtotal (30,074.32) + A7 (2,757.43)` |
| | Less in-kind university glassware loan | (2,500.00) | Burette, volumetric flasks, pipettes, Erlenmeyer flasks loaned by chemistry lab |
| | **NET CASH REQUIREMENT** | **30,331.75** | `Total Project Cost (32,831.75) - In-Kind Glassware (2,500.00)` |
| | Secured base funding (group ₱25,000.00 + barangay counterpart ₱3,000.00) | 28,000.00 | Legacy funding envelope (short by `-₱2,331.75` after DualNode, Obj. 5, and whole-carboy upgrades) |
| | Student research group top-up (5 members x ₱900.00) | 4,500.00 | Explicit team equity top-up closing the DualNode and Objective 5 funding gap |
| | **Total Reconciled Funding Secured** | **32,500.00** | Zero external loans or grants required |
| | **Unallocated Cash Headroom** | **2,168.25** | `Total Funding Secured (32,500.00) - Net Cash Requirement (30,331.75)` |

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
    FUND["Secured Funding + Top-Up: PHP 32,500.00"] --> HEAD["Cash Headroom: PHP 2,168.25"]
    CASH --> HEAD
```

**2.2 Reconciliation with Historical Proposal, AAS Cross-Check, and DualNode Topology**

1. **Legacy Proposal Subtotal vs. Reconciled Ledger 1:** Chapters 1–3 (Table 3.4.1) records a historical `₱16,917.00` proposal subtotal that omitted calibration (`A2`), feedstock (`A5`), contingency (`A7`), DualNode additions, and Objective 5 manual runs. Itemized schedules in Tables 2–4 reconcile all prototype hardware, reagents, and pot-trial consumables cleanly into `₱32,831.75` gross / `₱30,331.75` net cash.
2. **Liquidity Buffer, Unbudgeted Bench UPS, Support Equipment, and Optional AAS Trigger:** After committing `₱1,242.50` for the feedstock collection and solar-drying kit, **₱1,514.93** of uncommitted contingency and **₱2,168.25** of cash headroom remain (**₱3,683.18** combined buffer). Consistent with Chapters 1–3 (Section 3.6), Ledger 1 assumes existing researcher/university support equipment (`>= 8 GB` RAM host laptop, `2.4 GHz` Wi-Fi router, USB-C cables, hand tools, multimeter, soldering station, and PPE/spill kit) and omits a dedicated `500 VA` UPS (`₱1,500.00`, equivalent to `69.2%` of the `₱2,168.25` cash headroom or `40.7%` of the `₱3,683.18` combined buffer if needed during bench validation). If the defense panel mandates an optional three-sample AAS cross-check at the verified University of the Philippines Los Baños – College of Agriculture and Food Science, Institute of Plant Breeding (UPLB CAFS-IPB) rate (**₱1,950.00**; vs. earlier ₱4,750.00 bundled quote), paying it out of uncommitted contingency (`₱1,514.93`) plus `₱435.07` of cash headroom still leaves **₱1,733.18** in cash headroom—sufficient to also absorb a spare `ESP32-S3-DevKitC-1` board (**`₱595.00`**, matching Table 2 lines `A1.1`/`A1.2`, leaving `₱1,138.18`) if needed.
3. **DualNode Governing Topology (`Node 1` + `Node 2`) and Mandatory Pre-Deployment Gates:** Adopting DualNode eliminates the legacy SingleNode `GPIO 18` (`HX711_DOUT`/`Touch::INT`) and `GPIO 38` (`HX711_SCK`/`Touch::RST`) pin collisions documented in the Hardware Schematic without requiring `PCF8574` (`HD06`, legacy-SingleNode-only / N/A on DualNode), while dedicating `Node 1` (`ESP32-S3-DevKitC-1 N16R8`) to deterministic real-time sensing (`DS18B20`, `HX711`, `PH-4502C` via native `GPIO 7` `10 kOhm/15 kOhm` divider pending `ADS1115` `HD01` wiring/driver integration, `EstopInput` pending `NODE1_ESTOP_HARDWARE_INSTALLED = 1`, `FSPI` MicroSD) and `Node 2` to the 4.0-inch ST7796S HMI and Transport Layer Security (TLS) 1.2+ Hypertext Transfer Protocol Secure (HTTPS) Representational State Transfer (REST) gateway. Field deployment remains gated on closing **`HD01`–`HD05` (`HD06` N/A on DualNode), `DS18B20` Automatic Temperature Compensation (ATC), `OP-UI-01`, `OP-FW-01`, and `OP-PW-01`**.

---

**3. Physical Basis of One Batch**

Every benefit figure in Ledger 2 descends from Table 5 (cross-checked against the Cost-Benefit Analysis, Section 3.2, and the Multi-Species Feasibility Cross-Examination, Section 2).

**Table 5**

*Physical and Stoichiometric Basis of One Eggsfert Batch and Annual Base Throughput*

| Parameter | Value adopted | Basis |
| --- | --- | --- |
| **Vessel and working volume** | 5.0 L vessel, 4.0 L working | 20% freeboard for carbon dioxide (`CO2`) foaming |
| **Feedstock** | 134.2 g dry waste chicken eggshell | *Gallus gallus domesticus*, white or brown, ~22.2 eggs at 57.5 g (within the 56.77–66.20 g genotype/age range in Wegner et al., 2026), 10.5% shell fraction |
| **Eggshell purity** | 95% `CaCO3` | Design baseline at the top of the ~94% characterized by Kalaycı et al. (2025) |
| **Extractant** | 4.0 L cane vinegar, 4.5% w/v acetic acid | Within the 4.0%–5.0% retail band titrated by Rahouma (2025); sufficient per Silva et al. (2026); carbonate-organic acid leaching kinetics follow Raiymbekov et al. (2024) |
| **Conversion at equilibrium** | 85% of 4.0 L acid capacity | Between the 76% isolated quail-shell calcium acetate yield observed by Menglieva et al. (2024) and stoichiometric completion (see also calcium acetate synthesis in Memar & Manteghian, 2024); equals `0.85 x 60.0649 g = 51.0552 g Ca`, matching ~100% conversion of 134.2 g shell at 95% purity (`51.0515 g Ca`, limiting-reagent basis) |
| **Batch duration** | ~24 to 29 hours, ambient | Silva et al. (2026) report ~29 h for a stirred open system |
| **Calcium yielded** | **51.06 g per batch** | `51.0552 g` unrounded; `12.76 g Ca/L` of concentrate |
| **Ready-to-use spray** | 2,000 L nominal (`2,004 L` exact) per batch | At 1:500 field dilution (`1` part concentrate + `500` parts water, dilution factor `D = 501`) |
| **Batches per year, deployed** | 24 | Two per month, base case (`10%` of `240 batches/yr` nominal ceiling at `36.5 h/batch` reaction + turnaround) |
| **Calcium per year** | **1,225.32 g** | Computed from unrounded `51.0552 g x 24 = 1,225.3248 g` |

**Feedstock Scope and Multi-Species Economic Sensitivity (`EV09`):** Primary empirically validated feedstock is waste chicken eggshell (*Gallus gallus domesticus*) within the 40-batch Ledger 1 budget (`₱2,168.25` headroom cannot fund additional 30-batch validation campaigns for other species). Supplementary architecturally supported profiles (`EV09`) cover clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells (Kalbarczyk et al., 2022; Zhang et al., 2022): under the updated DualNode Ledger 2 five-year economic DCF (10%, 24 batches/yr, full MOOE consumables, Year-3 ₱420.00 solenoid), multi-species yields are computed directly from shell-limited atomic-weight stoichiometry (`Ca / CaCO3 = 40.078 / 100.086`, giving `51.0515 g Ca/batch` at `134.2 g` chicken shell / `95%` `CaCO3` vs. `51.0552 g Ca/batch` on the main Ledger 2 85%-acid-limited basis, a `~₱6` five-year NPV difference—`₱6.40` on chicken base and `₱6.13` on 91% duck if scaled proportionally). On this `40.078 / 100.086` basis, clean quail (`88%–94%` `CaCO3`) returns NPV **₱12,846.88–₱18,479.09** (simple payback 19.9–23.9 months) and clean unsalted duck (`91%` `CaCO3` at 134.2 g with `+₱20.00/batch` runtime/wash proxy across conditional 63–89 h cycles—explicitly bundling `~₱3.10/batch` of incremental DualNode standby electricity above 29 h alongside extra shell-washing consumables; species- and age-linked variation noted in Kalaycı et al., 2025; Kalbarczyk et al., 2022; Zhang et al., 2022) returns NPV **₱13,843.41** (simple payback 23.1 months), rising to **₱17,598.21** on exact unrounded `134.2 x 95 / 91 = 140.0989 g` (**₱17,598.27** on rounded `140.099 g` [`140.1 g` printed]) and **₱11,336.94** under a `+₱47.55/batch` explicit wash-labor sensitivity (`0.5 h` extra wash labor at ₱47.19 + `3x` active electricity). Notably, unadjusted `134.2 g` low-purity (`75%` stress bound) duck shell turns slightly negative (**-₱1,175.80**, `PV_B / PV_C = 0.98`) under full DualNode MOOE, proving that low-purity lots require upward mass dosing rather than fixed 134.2 g charging. Strictly excluded from scope: salted duck eggs (*itlog na maalat*, Mopera et al., 2021; Li et al., 2022), pidan, tissue-contaminated *balut* shells, bone, clam, and oyster shell; glacial, synthetic, industrial, and flavored vinegars. Analytical validation under `A3` uses calcium-selective Patton-Reeder indicator (calconcarboxylic acid, `CAS 3737-95-9`, `pH >= 12`) rather than Eriochrome Black T.

---

**4. Unit Economics and Fixed Operating Schedule (Ledger 2)**

**4.1 Variable Cost per Batch and Unit Cost of Output**

Under the governing DualNode v1 baseline with full per-batch consumables (buffers and 1 L HDPE bottles) and 29 h continuous controller standby electricity included directly, variable cost is **₱385.89 per batch** (`₱385.8911` unrounded), of which **₱244.33** (`₱244.3286` unrounded) is cash outlay excluding imputed labor. A liter of ready-to-use 1:500 spray costs **₱0.1222** nominal (`2,000 L`) / **₱0.1219** exact (`2,004 L` at `D = 501`) in cash (**₱0.1929/L** nominal / **₱0.1926/L** exact full variable cost; **₱0.2302/L** annual cash MOOE across `48,096 L/yr`). The 24-batch/yr baseline models steady-state Year-1 onward capacity assuming Year-0 Ledger 1 commissioning completes before Year-1 deployment. Table 6 itemizes these per-batch variable operating costs.

**Table 6**

*Variable Operating Cost per Batch (Governing DualNode v1, 24 Batches/Year Base Case)*

| Cost element | Amount (₱) | Basis and Precision Note |
| --- | ---: | --- |
| Cane vinegar, `4.0 L` @ ₱32.5516/L | 130.21 | `19 L` carboy at ₱618.48 (`₱130.2063` exact) |
| Waste eggshell, `134.2 g` | 0.00 | Donated food-service waste |
| Electricity (`0.0083 kWh` active + 29 h DualNode standby) | 1.62 | Meralco August 2026 rate (~₱14.73/kWh): `₱0.1223` active motor/pump/valve + `₱1.5000` continuous DualNode standby (`~3.51 W` avg **unbenchmarked planning estimate pending wattmeter verification** over `29 h` = `0.1018 kWh`; `0.0083 x 14.73 + 1.5000 = ₱1.622259` unrounded; a `10 W` standby sensitivity [`~₱4.27/batch` standby, `₱4.39/batch` total, `+₱66.52/yr`] shifts Base NPV by `-₱252.17` to `₱19,172.02`) |
| pH calibration buffers, `3 M KCl`, & distilled rinse | 32.50 | `pH 4.01/7.00/10.00` buffer cups, storage solution & rinse water (`₱780.00/yr` at 24 batches) |
| Packaging (`4 x 1 L` HDPE bottles + waterproof dosing labels) | 80.00 | `4 x ₱18.00` child-capped opaque 1 L HDPE bottles + `4 x ₱2.00` printed labels (`96/yr = ₱1,920.00/yr` at 24 batches) |
| *Subtotal cash variable cost per batch* | *244.33* | *Excludes imputed labor (`₱244.3286` exact; matches sum of printed cash lines)* |
| Operator attendance, `1.0 h` (dry-season benchmark) | 94.38 | Wage Order No. NCR-27 / NCR-28 (`₱755.00/8 h = ₱94.375/h`, Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026a, 2026b); realistic `1.0–1.25 h` incl. `15–20 min` CIP tested in Table 15 |
| Feedstock collection and preparation, `0.5 h` (dry-season benchmark) | 47.19 | Wage Order No. NCR-27 / NCR-28 (`₱47.1875` exact); realistic `1.0–1.5 h` prep tested in Table 15 |
| **Total variable cost per batch (Economic)** | **385.89** | **Unrounded exact: `₱385.8911`; printed lines sum to `₱385.90` due to centavo rounding on labor** |

*Note.* Batch-amortized pH probe wear (`₱11.21/batch`) is intentionally removed from Table 6 and budgeted instead on a strictly **12-month calendar replacement schedule** (`4` probes in Years 1–4) in Table 8 (`₱1,344.80/yr`) so there is zero double-counting between DCF and TCO.

Table 7 normalizes unit production costs across batches, concentrate volume, elemental calcium, and diluted spray volumes.

**Table 7**

*Normalized Unit Cost of Output (DualNode v1 Base Case, 24 Batches/Year)*

| Unit of output | Full variable cost | Cash cost only | Five-Year TCO basis |
| --- | ---: | ---: | ---: |
| Per batch (`51.0552 g Ca`) | ₱385.89 | ₱244.33 | ₱728.01 |
| Per liter of concentrate (`4.0 L`) | ₱96.47 | ₱61.08 | ₱182.00 |
| Per gram of calcium | ₱7.56 | ₱4.79 | **₱14.26** |
| Per liter of ready-to-use spray at 1:500 (`2,000 L` nominal / **`2,004 L` exact**, `D = 501`) | ₱0.1929 / **₱0.1926** | ₱0.1222 / **₱0.1219** | ₱0.3640 / **₱0.3633** |
| Per liter of ready-to-use spray at 1:1000 (`4,000 L` nominal / **`4,004 L` exact**, `D = 1001`) | ₱0.0965 / **₱0.0964** | ₱0.0611 / **₱0.0610** | ₱0.1820 / **₱0.1818** |

*Note.* On an annual cash MOOE basis (`₱11,073.17/yr` across 24 batches), spray cost equals `₱0.2307/L` (`48,000 L/yr` nominal) or **`₱0.2302/L`** (`48,096 L/yr` exact at `2,004 L/batch`).

**4.2 Itemized Annual Fixed OPEX and Reconciled Barangay MOOE Schedule (Ledger 2)**

Replacing the prior unitemized `₱1,500.00/yr` allowance, Table 8 reconciles every fixed maintenance item and pairs it with batch-scaled consumables to establish the exact annual MOOE budget adopted across the Market Feasibility and Operational Feasibility studies.

**Table 8**

*Itemized Annual Fixed OPEX and Complete Barangay MOOE Schedule (Single Unit, 24 Batches/Year)*

| OPEX / MOOE Component | Annual (₱/yr) | Monthly (₱/mo) | Classification & Itemized Basis |
| --- | ---: | ---: | --- |
| Backend and data services (standalone) | 2,964.48 | 247.04 | Fixed: starter virtual machine (VM) & database allocation (managed PostgreSQL instance, FastAPI cloud worker with TLS hosting, and push relay) |
| pH probe calendar replacement (`12-month schedule`) | 1,344.80 | 112.07 | Fixed maintenance reserve: `4` probes x `₱1,681.00` replaced annually in Years 1–4 over `5 yr` (within `min(150 batches, 12–18 mo)` probe spec; a 15–18 mo cycle uses 3 probes) |
| Mechanical spares and neutralization | 400.00 | 33.33 | Fixed maintenance: `4x6 mm` silicone tubing (`₱180`), `80-mesh` gaskets (`₱120`), `NaHCO3`/lime (`₱100`) |
| MicroSD card annual replacement | 200.00 | 16.67 | Fixed maintenance: `1 x 8 GB` Class 10 card per year against flash wear |
| `500 VA` UPS 5-year replacement reserve | 300.00 | 25.00 | Base model (`₱1,500.00` unit / `5 yr`, assuming an existing municipal office `500 VA` UPS at Year 0; bare AVRs explicitly excluded); greenfield Year-0 purchase shifts CAPEX to `₱16,088.00` with `₱0/yr` MOOE reserve in Fiscal & Table 15 Sensitivity |
| **Total annual fixed cost (1 unit)** | **5,209.28** | **434.11** | **Cloud (`₱2,964.48`) + fixed hardware/probe maintenance (`₱2,244.80`)** |
| *Memo — Batch-scaled MOOE consumables (24 batches)* | *2,700.00* | *225.00* | *pH buffers/KCl/rinse (`₱780.00/yr`) + `96 x 1 L` HDPE bottles & labels (`₱1,920.00/yr`)* |
| *Memo — Combined consumables, probe & spares MOOE* | *4,944.80* | *412.07* | *Replaces prior `₱1,500.00/yr` placeholder (`₱2,244.80` fixed + `₱2,700.00` batch-scaled)* |
| *Memo — Variable vinegar + electricity (24 batches)* | *3,163.89* | *263.66* | *Cane vinegar (`₱3,124.95/yr`) + active & standby electricity (`₱38.93/yr`, from `24 x ₱1.622259`)* |
| **Total Annual Cash MOOE (`24 batches/yr`)** | **11,073.17** | **922.76** | **All out-of-pocket cash (`₱5,863.89` cash variable + `₱5,209.28` fixed; excludes imputed labor)** |
| Imputed operator & prep labor (`36.0 h/yr`) | 3,397.50 | 283.13 | `24 batches x 1.5 h/batch` dry-season minimum benchmark at `₱94.375/h` (Wage Order No. NCR-27 / NCR-28; realistic `2.0–2.75 h/batch` tested in Table 15) |
| **Total Annual Economic OPEX (`24 batches/yr`)** | **14,470.67** | **1,205.89** | **Cash MOOE (`₱11,073.17`) + imputed labor (`₱3,397.50`); unrounded `₱14,470.6658`** |

**4.3 Comparator Benchmarking and Output Valuation**

Foliar calcium sprays mitigate tomato blossom-end rot (Karlsons et al., 2023; Wu et al., 2025), and Philippine field trials confirm eggshell-derived calcium reduces blossom-end rot alongside commercial calcium nitrate (Laborte & Hitalia, 2025). Against **NutriHydro NH Bio CalBor Supreme** (`₱960.00/L` verified low-end retail at 3.0% chelated calcium = **₱32.00/g Ca**; research positive-control pack in Chapters 1–3, Table 3.4.1 is `₱1,080.00/L` = `₱36.00/g Ca`, and the full Metro Manila band reaches `₱1,200.00/L` = `₱40.00/g Ca`, both tested in Table 15), Eggsfert's five-year TCO (`₱14.26/g Ca`) is 55.4% lower. A **60% *ex-ante* target VR factor** (`₱19.20/g Ca`) is adopted in the base case strictly as an **unverified *ex-ante* threshold hypothesis** (not an empirical finding) to reflect that Eggsfert produces an unformulated calcium acetate solution (`pH >= 5.20` firmware release floor / `pH_eq ~ 5.51` equilibrium vs. the pH 7.2–8.2 10% w/v pharmacopoeial calcium acetate benchmark in British Pharmacopoeia Commission, 2025). Crucially, **`NutriHydro NH Bio CalBor Supreme` contains boron and chelation**, whereas Eggsfert WCA contains **neither boron nor chelators**, disclaims organic certification under Republic Act No. 10068 (2010) (DA-BAFS), and carries no Fertilizer and Pesticide Authority (FPA) registration under Presidential Decree No. 1144 (1977) (confining thesis output to the internal Objective 7 pot trial, with post-thesis Barangay 173 deployment subject to FPA/DA-BAFS clearance and Republic Act No. 10173 [2012] Data Privacy Act custody). Because the margin to economic breakeven narrows from **46.9% base** and **48.6% hardware/probe/kit switching VR** (`1.5 h/batch` dry-season minimum) to **54.8% VR** under realistic `2.5 h/batch` staffing + monsoon dehydrator backup and **57.95% VR** (`₱18.54/g Ca`) under the **Full Simultaneous Operational Stack**, Objective 7 pot trials govern a **tiered Go/No-Go Deployment Gate**: deployment requires **`VR >= 54.8%`** under realistic barangay staffing + monsoon dehydrator backup and **`VR >= 58.0%`** under the **Full Simultaneous Operational Stack** (whereas `48.6%` applies **only** if Objective 5 empirically proves `<= 1.5 h/batch` dry-season labor and solar drying avoids electric dehydration). Section 5.3 tests lower VR and commodity calcium nitrate substitutes, and Table 15 tests `₱1,080–₱1,200/L` comparator bands alongside uniform `1/1.12` 12% VAT stripping on `NutriHydro` (`₱28.57/g Ca` VAT-ex; `₱17.14/g Ca` at 60% VR) and capital/operating inputs.

Figure 2 compares Eggsfert unit calcium costs and 60% target VR valuation against the NutriHydro benchmark.

**Figure 2**

*Cost and Valuation per Gram of Elemental Calcium Delivered Against NutriHydro NH Bio CalBor Supreme*

```mermaid
xychart-beta
    title "Cost and Valuation per Gram of Calcium Delivered (PHP/g Ca)"
    x-axis ["Eggsfert Cash", "Eggsfert Var", "Eggsfert 5-Yr TCO", "Eggsfert 60pct VR", "NutriHydro Low-End"]
    y-axis "PHP per gram Ca" 0 --> 35
    bar [4.79, 7.56, 14.26, 19.20, 32.00]
```

*Note.* NutriHydro NH Bio CalBor Supreme benchmark is ₱32.00/g Ca low-end undiscounted retail; ₱19.20/g Ca reflects 60% target VR.

---

**5. Investment Appraisal, DCF, and Sensitivity Analysis (Ledger 2)**

**5.1 Economic Appraisal, Fiscal Cash-Flow Appraisal, and Year 0–5 DCF Schedule**

All DCF models evaluate constant August 2026 pesos over Years 0–5 with ₱0.00 terminal salvage value, modeling 24 batches/year as a steady-state Year-1 onward capacity benchmark (assuming Year-0 Ledger 1 commissioning completes prior to Year 1; any Year-1 ramp delay reduces Year-1 net benefit proportionally). Under the **Economic DCF** (24 batches/year, 60% unverified *ex-ante* VR hypothesis, **Financial Market-Price Shadow Valuation at 10% NEDA ICC SDR**, Year-3 ₱420.00 solenoid replacement): **NPV = ₱19,424.19**, primary discounted BCR (`PV_B / PV_C`) = **1.28** (**1.35** undiscounted gross/TCO), IRR = **55%** (`54.63%`), and payback = **22.2 months discounted** (**19.3 months simple**). The conservative scenario fails to recover capital (**NPV = -₱22,477.14**) and is reported plainly.

Separately, Table 9 embeds the complete **Year 0–5 DCF Schedule** comparing (1) the Single-Unit Economic DCF, (2) the **Barangay 173 Fiscal Cash-Flow DCF** (real cash MOOE excluding imputed labor, assuming zero prior foliar-fertilizer cash purchases), and (3) the **Illustrative Six-Unit Cluster** (`1x A2` calibration shared, `1/6` cloud backend). Under Joint Memorandum Circular No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government [DBM-DOF-DILG], 2020), Barangay 173 may charge Year-0 CAPEX (`₱14,588.00`, 20.7% of five-year cash outlay) to the 20% Development Fund for an approved solid-waste/agricultural asset, whereas recurring cash MOOE (`₱11,073.17/yr` plus Year-3 `₱420.00` = `₱55,785.83`, **79.3%** of five-year cash outlay) must come from annual Barangay MOOE. If Barangay 173 distributes fertilizer free to gardens that were not previously buying NutriHydro (`₱0.00/yr` cash inflow), five-year fiscal cash NPV is **-₱56,879.56** at 10% (`-₱59,133.35` at 8%; `-₱51,983.13` at 15%); fiscal cash breakeven occurs only if **63.78%** (**`₱15,004.69/yr`** exact `₱56,879.56 / 3.790787`, equivalent to `15.63 L/yr` of ₱960/L NutriHydro) represents actual avoided municipal cash outlays. Base `₱14,588.00` assumes an existing municipal office `500 VA` UPS (never a bare AVR); if greenfield deployment requires procuring the physical `500 VA` UPS (`₱1,500.00`) upfront at Year 0 instead of a `₱300.00/yr` MOOE reserve (`CAPEX = ₱16,088.00`, `MOOE = ₱10,773.17/yr`), Fiscal Cash NPV shifts by `-₱362.76` to **`-₱57,242.32`** (`-₱57,242.33` unrounded) and Economic NPV drops to **`₱19,061.43`** (`₱19,061.42` unrounded; IRR **`50.1%`**); adding the `₱1,242.50` collection kit (`CAPEX = ₱17,330.50`) yields Fiscal Cash NPV **`-₱58,484.82`** (`-₱58,484.83` unrounded) and Economic NPV **`₱17,818.93`** (`₱17,818.92` unrounded; IRR **`45.3%`**, Table 15).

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

*Note.* Year 3 deducts `₱420.00/unit` (`₱2,520.00` cluster) solenoid replacement. Six-unit cluster Year-0 CAPEX equals `6 x ₱12,246.00 + 1 x ₱2,342.00 = ₱75,818.00` (`₱12,636.33/unit`). Because printed row figures are rounded to the nearest centavo, printed column sums differ by `₱0.01–₱0.03` from exact unrounded totals (`1-Unit Econ. Net CF` printed rows sum to `₱30,269.85` vs. `₱30,269.86`; `Bgy 173 Fiscal Cash CF` printed rows sum to `-₱70,373.85` vs. `-₱70,373.83`; `6-Unit / Unit Econ. CF` printed rows sum to `₱44,573.52` vs. `₱44,573.53`; and `6 x ₱30,740.61 = ₱184,443.66` vs. `₱184,443.69` exact cluster total PV).

Table 10 summarizes the Conservative, Base Case, and Optimistic scenario appraisals at the 10% SDR.

**Table 10**

*Scenario Appraisal (Conservative, Base Case, and Optimistic — Single-Unit Economic DCF at 10%)*

| Measure | Conservative | Base Case | Optimistic |
| --- | ---: | ---: | ---: |
| Batches per year | 12 | 24 | 48 |
| Value retention (target assumption) | 40% | 60% | 80% |
| Implied value of output | ₱12.80/g | ₱19.20/g | ₱25.60/g |
| Capacity utilization (of `240 batches/yr` ceiling at `36.5 h/batch`) | 5% | 10% | 20% |
| Calcium produced per year | 612.66 g | 1,225.32 g | 2,450.65 g |
| Gross annual benefit | ₱7,842.08 | ₱23,526.24 | ₱62,736.63 |
| Total annual economic OPEX | ₱9,839.97 | ₱14,470.67 | ₱23,732.05 |
| **Net annual economic benefit** | **-₱1,997.89** | **₱9,055.57** | **₱39,004.58** |
| **Payback period (Discounted at 10% / Simple)** | **Not achieved** | **22.2 mo / 19.3 mo** | **4.9 mo / 4.5 mo** |
| **Economic NPV at 10% over 5 years** | **-₱22,477.14** | **₱19,424.19** | **₱132,954.50** |
| **IRR** | **Negative** | **55% (`54.63%`)** | **267% (`266.82%`)** |
| **BCR (`PV_B / PV_C` at 10% [primary] / 5-yr undisc. TCO)** | **0.57 / 0.61** | **1.28 / 1.35** | **2.27 / 2.35** |

*Note.* Primary `PV_B / PV_C` (10%) equals `₱89,182.95 / ₱69,758.76 = 1.28` in the base case (`₱29,727.65 / ₱52,204.79 = 0.57` conservative; `₱237,821.20 / ₱104,866.70 = 2.27` optimistic). Undiscounted five-year TCO totals are `₱64,207.86` (conservative), `₱87,361.33` (base), and `₱133,668.26` (optimistic).

Table 11 reports discount-rate sensitivity across 8%, 10%, and 15%.

**Table 11**

*Discount-Rate Sensitivity (Single-Unit Base Case: 24 Batches/Year, 60% Value Retention)*

| Discount rate | Economic NPV (5 yr, 1 unit) | `PV_B / PV_C` | Discounted payback | Barangay Fiscal Cash NPV (Zero Cash Rev.) | Basis |
| :---: | ---: | ---: | ---: | ---: | --- |
| **8%** | ₱21,234.86 | 1.29 | 21.6 months | (₱59,133.35) | Lower sensitivity bound |
| **10%** | **₱19,424.19** | **1.28** | **22.2 months** | **(₱56,879.56)** | Official NEDA ICC public-sector SDR (base case) |
| **15%** | ₱15,491.52 | 1.24 | 23.8 months | (₱51,983.13) | Pre-2016 NEDA hurdle / commercial upper bound |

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

Because Table 8 embeds the `₱1,344.80/yr` (`4 x ₱1,681.00 / 5 yr`) calendar pH probe reserve inside fixed OPEX and omits batch-count probe amortization from Table 6, five-year TCO (`₱87,361.33`) reconciles identically to `CAPEX + 5 x OPEX + Year-3 Solenoid` with zero accounting discrepancy. Table 12 itemizes these five-year TCO components.

**Table 12**

*Five-Year Total Cost of Ownership Breakdown (Single Unit, 120 Batches)*

| Component | Five-year cost (₱) | Share |
| --- | ---: | ---: |
| Capital: DualNode reactor and calibration (`A1 + A2`) | 14,588.00 | 16.70% |
| Cane vinegar (`120 batches`) | 15,624.76 | 17.89% |
| Electricity (`0.0083 kWh` active + `29 h` standby, `120 batches`; `120 x ₱1.622259`, vs. `₱194.68` using rounded `₱1.6223`) | 194.67 | 0.22% |
| pH calibration buffers, `3 M KCl` & distilled rinse (`120 batches`) | 3,900.00 | 4.46% |
| Packaging: `480 x 1 L` HDPE bottles & printed dosing labels (`120 batches`) | 9,600.00 | 10.99% |
| pH probe calendar replacements (`4 x ₱1,681.00` over 5 yr, 12-mo Yr 1–4 schedule) | 6,724.00 | 7.70% |
| Solenoid valve replacement (Year 3) | 420.00 | 0.48% |
| Mechanical spares, annual MicroSD cards, & `500 VA` UPS 5-year replacement reserve | 4,500.00 | 5.15% |
| Cloud backend and data services (standalone, `₱2,964.48/yr x 5`) | 14,822.40 | 16.97% |
| Operator and collection labor, imputed (`120 x 1.5 h x ₱94.375/h`, dry-season benchmark) | 16,987.50 | 19.45% |
| **TOTAL FIVE-YEAR COST OF OWNERSHIP** | **87,361.33** | **100.00%** |
| **Per gram of calcium (`6,126.62 g` exact over 5 yr)** | **₱14.26** | |

*Note.* Individual component shares round to `100.01%` (`16.70 + 17.89 + 0.22 + 4.46 + 10.99 + 7.70 + 0.48 + 5.15 + 16.97 + 19.45`) due to two-decimal rounding against the exact `100.00%` total.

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

| Counterfactual / Value Benchmark | Value (₱/g Ca) | Gross Benefit/yr | Net Benefit/yr | 5-Yr NPV (10%) | `PV_B / PV_C` | Conclusion |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| NutriHydro CalBor Supreme, 60% VR (base) | ₱19.20 | ₱23,526.24 | ₱9,055.57 | **₱19,424.19** | **1.28** | Viable if displacing foliar chelate & Obj. 7 confirms 60% VR |
| NutriHydro CalBor Supreme, 30% VR | ₱9.60 | ₱11,763.12 | (₱2,707.55) | (₱25,167.29) | 0.64 | Fails below 46.9% VR switching threshold |
| Manual DIY WCA (labor-inclusive, NCR-27/NCR-28) | ₱8.10 | ₱9,925.13 | (₱4,545.53) | (₱32,134.70) | 0.54 | Manual 3 h labor + vinegar without concentration assay |
| Manual DIY WCA (acid-only) | ₱2.55 | ₱3,124.58 | (₱11,346.09) | (₱57,914.15) | 0.17 | Hardware/cloud/MOOE overhead exceeds acid-only DIY cost |
| Water-soluble `Ca(NO3)2`, bulk high | ₱2.32 | ₱2,842.75 | (₱11,627.91) | (₱58,982.49) | 0.15 | Reactor is uneconomic as generic bulk soluble-Ca substitute |
| Water-soluble `Ca(NO3)2`, bulk low | ₱1.26 | ₱1,543.91 | (₱12,926.76) | (₱63,906.13) | 0.08 | Bulk calcium nitrate undercuts reactor TCO (`₱14.26/g`) |
| `Ca(NO3)2` garden repack / eggshell powder | ₱0.63 | ₱771.95 | (₱13,698.71) | (₱66,832.45) | 0.04 | Commodity garden repack / insoluble solid powder |

**Withdrawal of Standalone Labor-Displacement Payback:** An earlier draft claimed CAPEX repaid in `32.0 months` on displaced labor alone (`2.0 h/batch x 24 x ₱94.375/h = ₱4,530.00/yr`; `₱4,530.24/yr` rounded). **That claim is economically invalid and is withdrawn:** ignoring fertilizer value, running the unit 24 times/year still incurs **₱11,073.17/yr in cash MOOE**, so `₱4,530.00/yr` offsets only **40.91%** (`40.9%` rounded) of annual cash MOOE and leaves a **`-₱6,543.17/yr` net cash deficit** (`-₱6,542.93/yr` using rounded `₱4,530.24/yr`). Moreover, automated labor savings remain conditional on closing mandatory pre-deployment hardware, firmware, and evidence gates—**`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, `HD01` (`ADS1115`)–`HD05` (`HD06` [`PCF8574`] legacy-SingleNode-only / N/A on DualNode), `DS18B20` ATC, `OP-UI-01`, `OP-FW-01`, `OP-PW-01`, `NODE1_ESTOP_HARDWARE_INSTALLED = 0`, and `EV01–EV10`**—and Objective 5 time-motion trials; the Operational Feasibility Study budgets **`2.0–2.75 h/batch`** (`1.0–1.5 h` prep + `1.0–1.25 h` attendance incl. `15–20 min` CIP cleanup) rather than the compressed `1.5 h/batch` dry-season minimum benchmark.

**5.4 Ledger 2 Cost-Boundary, Labor-Hour, Monsoon Dehydrator, Full Operational Stack, Comparator-Band, VAT-Stripped, Year-0 UPS/Kit, Reusable Container, and Probe-Aging Stress Tests**

Table 15 presents the complete Ledger 2 stress-test matrix across labor hours, monsoon dehydration, the Full Simultaneous Operational Stack, comparator bands, VAT stripping, Year-0 UPS/kit timing, reusable jugs, and discrete probe aging.

**Table 15**

*Ledger 2 Cost-Boundary, Labor-Hour, Monsoon Dehydrator, Full Operational Stack, Comparator-Band, VAT-Stripped, Year-0 Timing, Reusable-Container, and Probe-Aging Stress Tests (24 Batches/Year, 60% VR, 10% DCF)*

| Stress-Test Scenario | Adjustment vs. Base Case | 5-Yr NPV (₱) | `PV_B / PV_C` | IRR (%) | Switching VR / Price |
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
| Comparator sensitivity: `NutriHydro` `₱1,080/L` (`₱36/g Ca`) | Research pack comparator (`+₱4.00/g Ca` at 60% VR -> `₱26,467.02/yr` benefit; Full Stack NPV `₱14,196.13`, SwVR `51.5%`) | 30,572.05 | 1.44 | 77.1% | 41.7% (₱15.02/g) |
| Comparator sensitivity: `NutriHydro` `₱1,200/L` (`₱40/g Ca`) | High-end retail band (`+₱8.00/g Ca` at 60% VR -> `₱29,407.80/yr` benefit; Full Stack NPV `₱25,344.00`, SwVR `46.4%`) | 41,719.92 | 1.60 | 98.7% | 37.5% (₱15.02/g) |
| **12% VAT-stripped economic sensitivity** | **CAPEX ₱13,025.00, MOOE ₱9,886.76/yr, Y3 solenoid ₱375.00, NutriHydro ₱28.57/g VAT-ex; labor 100% NCR-27/NCR-28 (OPEX ₱13,284.26/yr)** | **15,963.11** | **1.25** | **51.4%** | **48.0% (₱13.71/g VAT-ex / ₱15.35/g retail)** |
| Year-0 `500 VA` UPS purchase (`₱1,500.00`, zero annual reserve) | CAPEX ₱16,088.00; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV `-₱57,242.32`) | 19,061.43 | 1.27 | 50.1% | 47.2% (₱15.10/g) |
| Year-0 `500 VA` UPS + collection/drying kit (`+₱2,742.50`) | CAPEX ₱17,330.50; MOOE ₱10,773.17/yr (OPEX ₱14,170.67/yr; Fiscal NPV `-₱58,484.82`) | 17,818.93 | 1.25 | 45.3% | 48.0% (₱15.36/g) |
| Reusable barangay garden jugs (vs. `96 x 1 L` single-use HDPE) | Replace ₱1,920/yr bottles with ₱300/yr caps/labels (`-₱1,620/yr`; OPEX ₱12,850.67/yr; Fiscal `-₱50,738.49`) | 25,565.26 | 1.40 | 67.2% | 42.8% (₱13.70/g) |

*Note.* Under realistic barangay volunteer staffing (`2.0–2.75 h/batch`), Economic NPV declines by 22.1%–55.3% (`₱15,131.12–₱8,691.52`); `2.5 h/batch` equals `₱10,838.05` on the `51.0552 g` unrounded basis (`₱10,838.06` on exact `₱23,526.2373` acid stoichiometry). Under the **Full Simultaneous Operational Stack** (`CAPEX = ₱19,330.50`, `OPEX = ₱16,133.88/yr`, `PV_C = ₱86,134.68`), Economic NPV remains `₱3,048.27` with exact switching VR **57.95%** (`₱18.54/g Ca`), establishing the **tiered Objective-7 Go/No-Go Deployment Gate** (`VR >= 54.8%` realistic staffing + dehydrator; `VR >= 58.0%` Full Simultaneous Operational Stack; `48.6%` applies only if Objective 5 proves `<= 1.5 h/batch` dry-season labor). Adding Year-0 `500 VA` UPS capitalization (`+₱1,500.00` CAPEX, `-₱300.00/yr` reserve -> `CAPEX = ₱20,830.50`, `OPEX = ₱15,833.88/yr`) inside the Full Simultaneous Operational Stack shifts NPV by `-₱362.76` to `₱2,685.50` (`PV_B / PV_C = 1.03`, `IRR = 14.8%`, switching VR `58.19%`). For Year-0 UPS/kit timing rows, adding the `-₱362.76` PV timing delta (`-₱1,500.00 + ₱300.00 x 3.790787`) to the printed base yields `₱19,061.43` / `-₱57,242.32` (`₱19,061.42` / `-₱57,242.33` unrounded) and `₱17,818.93` / `-₱58,484.82` (`₱17,818.92` / `-₱58,484.83` unrounded). Full elimination of `₱1,920.00/yr` single-use HDPE packaging (zero cap/label spend) raises Economic NPV to `₱26,702.50` (Fiscal `-₱49,601.25`). The `12% VAT-stripped` row applies a uniform `1/1.12` divisor across CAPEX, MOOE, and retail `NutriHydro` (`₱28.57/g`) as a first-order approximation despite heterogeneous tax incidence on electricity (`₱38.93/yr`) and cloud hosting (`₱2,964.48/yr`), while omitting NEDA `SERF = 1.20` (imported electronics) and `SWRF < 1.0` (volunteer labor) adjustments under the Financial Market-Price Shadow Valuation lens.

---

**6. Economics Under Replication (Single Unit vs. Illustrative Six-Unit Cluster)**

**Scope and Demand-Absorption Statement (Stated Before the Numbers):** This study builds **ONE** reactor (one unit, 40 research batches, one pot trial). The six-unit configuration below is an **illustrative scale-up scenario** in the economic appraisal only; it is neither constructed, procured, nor deployed within this study. Furthermore, six units at 24 batches/year generate **288,000 L/year nominal (`288,576 L/year` exact at `D = 501`) of diluted foliar spray** (`24,000 L/month`, `576 L/year` of concentrate). At standard foliar tomato dosing (`~0.25–0.50 L/plant/week`), `288,000 L/year` supplies **11,000–22,000 mature tomato plants continuously**—far exceeding a single barangay community garden (`~50–300` pots absorbing `~1,300–15,600 L/year`). Consequently, a six-unit cluster is demand-viable only at a **citywide municipal cooperative or public-school network** (*Gulayan sa Paaralan*) scale across 20–80 active gardens, never within a single barangay garden. Moreover, sharing one `A2` calibration kit (`₱2,342.00`) assumes co-located or centrally managed calibration logistics; if six units are dispersed across 20–80 separate gardens without rotating central standards, site-level `A2` kits (`+₱11,710.00` cluster / `+₱1,951.67/unit`) reduce cluster Economic NPV from `₱30,740.61/unit` (`₱184,443.69`) to `₱28,788.95/unit` (`₱172,733.69`).

In the co-located six-unit model, reactor hardware (`A1 = ₱12,246.00`) scales sixfold (`₱73,476.00`), while certified calibration weights and reference standards (`A2 = ₱2,342.00`) are shared once across the cluster (`₱390.33/unit`) rather than duplicated six times (avoiding ₱11,710.00 of redundant calibration CAPEX). Sharing one cloud backend reduces annual cloud cost per unit from ₱2,964.48 to ₱494.08 (linear 1/6 split), lowering annual fixed cost per unit from **₱5,209.28** to **₱2,738.88**.

Table 16 compares single-unit and illustrative six-unit shared-backend cluster economics.

**Table 16**

*Single-Unit vs. Illustrative Six-Unit Shared-Backend Cluster Economics (10% Economic DCF, 24 Batches/Year, 60% VR)*

| Financial Measure | Single Unit | Cluster of Six (Per Unit / Total Cluster) |
| --- | ---: | ---: |
| Initial CAPEX (Year 0, `6 x A1 + 1 x A2` for cluster) | ₱14,588.00 | ₱12,636.33 / ₱75,818.00 |
| Annual fixed cost per unit | ₱5,209.28 | ₱2,738.88 / ₱16,433.28 |
| Annual economic OPEX per unit (`₱11,073.17` / `₱8,602.77` cash) | ₱14,470.67 | ₱12,000.27 / ₱72,001.59 |
| Annual net economic benefit per unit | ₱9,055.57 | ₱11,525.97 / ₱69,155.83 |
| Five-year TCO per unit | ₱87,361.33 | ₱73,057.66 / ₱438,345.97 |
| **Payback period (Discounted at 10% / Simple)** | **22.2 mo / 19.3 mo** | **14.7 mo / 13.2 mo** |
| **Five-year economic NPV (10%)** | **₱19,424.19** | **₱30,740.61 / ₱184,443.69** |
| **Internal Rate of Return (IRR)** | **55% (`54.63%`)** | **87% (`86.76%`)** |
| **BCR (`PV_B / PV_C` [primary] / 5-yr undisc. TCO)** | **1.28 / 1.35** | **1.53 / 1.61** |

*Note.* Cluster totals reflect exact unrounded per-unit figures (`6 x 73,057.6619 = ₱438,345.97`; `6 x 12,000.2658 = ₱72,001.59`).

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

- **No agronomic yield benefit is monetized in the base case.** Objective 7 will measure tomato yield and blossom-end rot response; the appraisal does not spend unmeasured crop gains in advance, and the **60% *ex-ante* VR threshold hypothesis** remains an unverified assumption subject to a **tiered Objective-7 Go/No-Go Deployment Gate**: **`VR >= 54.8%`** under realistic barangay staffing (`2.5–2.75 h/batch`) plus monsoon dehydrator backup, and **`VR >= 58.0%`** (`57.95%` exact) under the **Full Simultaneous Operational Stack** (`CAPEX ₱19,330.50`, `OPEX ₱16,133.88/yr`), whereas **`48.6%`** applies **only** if Objective 5 empirically proves `<= 1.5 h/batch` dry-season labor and solar drying avoids electric dehydration.
- **No claim that Eggsfert is cheaper than all commercial calcium sources.** Section 5.3 proves plainly that bulk and repackaged water-soluble calcium nitrate (`₱0.63–₱2.32/g Ca`) undercut Eggsfert's `₱14.26/g Ca` TCO (`-₱58,982` to `-₱66,832` economic NPV).
- **No claim that Eggsfert saves Barangay 173 treasury cash without prior foliar spending.** Table 9 shows plainly that if Barangay 173 does not redirect existing NutriHydro purchases, operating one unit requires **₱11,073.17/yr** in recurring cash MOOE (**₱70,373.83** five-year cumulative cash outlay; fiscal cash NPV **-₱56,879.56**; or **-₱57,242.32** with greenfield Year-0 `500 VA` UPS purchase).
- **No claim of material financial benefit from waste diversion.** At a ₱400/tonne (₱0.40/kg) municipal tipping fee, diverting 3.2208 kg/yr per unit yields ~₱1.29/yr (₱7.73/yr for six units, 19.3248 kg/yr); even at an illustrative ₱20.00/kg upper-bound sensitivity, diversion equals only **₱64.42/yr** per unit (**₱386.50/yr** for six units). Diversion rests on Republic Act No. 9003 (2001) and Regulation No. 99-004 (Metropolitan Manila Development Authority [MMDA], 1999) compliance rather than cash, while post-thesis public distribution and Barangay 173 data custody remain bounded by Presidential Decree No. 1144 (1977) (FPA), Republic Act No. 10068 (2010) (DA-BAFS organic certification disclaimer), and Republic Act No. 10173 (2012) (Data Privacy Act DPO custody).
- **No claim that software and cloud are free in perpetuity.** They are ₱0.00 during the research phase on free tiers, and ₱2,964.48/yr for a deployed standalone backend.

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

- **Utility Tariff:** Manila Electric Company (Meralco) August 2026 Metro Manila residential rate schedule (~₱14.73/kWh, composite Generation + Distribution + System Loss + VAT residential benchmark, August 2026 billing cycle).
- **Institutional Calibration, Analytical, & Bibliographic Notes:** Department of Science and Technology – Industrial Technology Development Institute (DOST-ITDI) metrological calibration reference schedule (`A2 = ₱2,342.00`); University of the Philippines Los Baños – College of Agriculture and Food Science, Institute of Plant Breeding (UPLB CAFS-IPB) Analytical Services Laboratory atomic absorption spectroscopy (AAS) per-sample schedule (`₱1,950.00` for three samples vs. earlier `₱4,750.00` bundled quote; August 2026 institutional rate sheet). For bibliographic provenance, Memar & Manteghian (2024) is indexed via its University of Sistan and Baluchestan *Chemical Process Design* publisher landing page (no Crossref DOI assigned); Rahouma (2025) resolves via Crossref DOI `10.54361/ajmas.258207` (title, journal, 2025 date, pp. `576–580`) with author, volume, and issue metadata verified against the *AlQalam Journal of Medical and Applied Sciences* publisher page because Crossref leaves those fields null; and Mopera et al. (2021) retains all six authors (Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T.) as verified directly on the *Food Research* article record despite Crossref/OpenAlex metadata omitting the fourth author (M. J. V. Sumague).
- **Local Reagent & Commercial Comparator Quotes (August 2026 Itemized Vendor-Quote Provenance Summary):** Verified August 2026 Metro Manila local agricultural supply, chemical reagent distributor, and domestic e-commerce marketplace quotes (Shopee/Lazada PH verified hardware stores and Caloocan/Manila food-service suppliers; vendor quote records retained in team procurement files rather than static web archives). Itemized August 2026 quote log summary:
  - *DualNode `A1` Electronics & Mechanics (`₱12,246.00`, August 2026):* Metro Manila electronics and e-commerce verified hardware listings (2x `ESP32-S3-DevKitC-1 N16R8` `₱1,190`, `4.0-in` ST7796S/FT6336 HMI `₱1,950`, `PH-4502C` + `E201-BNC` `₱2,078` [replacement probe `₱1,681`], `ADS1115` + divider `₱260`, `HX711` + `5 kg` load cell `₱205`, `DS18B20` `₱155`, MicroSD `₱265`, crusher + `L298N` `₱534`, `PwmAgitator` `₱750`, peristaltic pump `₱435`, solenoid + bypass `₱630`, `80-mesh` filter `₱240`, relay/E-stop/SMPS/bucks/vessel/tubing/enclosure/harness/fasteners `₱3,354`).
  - *Feedstock & Reagents (`₱618.48` vinegar; `₱4,950.00` cash `A3`; `₱2,470.00` `A4`, August 2026):* Caloocan/Manila food-service wholesale `4.5% w/v` cane vinegar (`₱618.48` per `19 L` carboy = `₱32.5516/L`), local chemical reagent suppliers (`EDTA`, `NaOH`, Patton-Reeder `CAS 3737-95-9`, `CaCO3`, pH buffers/`3 M KCl`, distilled water), and agri-supply `A4` inputs.
  - *Commercial Comparators (`₱960.00–₱1,200.00/L` NutriHydro; `₱12,000–₱22,000` bulk / `₱120/kg` repack `Ca(NO3)2`, August 2026):* Metro Manila hydroponics/agri-supply listings (`NutriHydro NH Bio CalBor Supreme` `₱960.00/L` low-end retail, `₱1,080.00/L` research positive-control pack in Chapters 1–3 Table 3.4.1, `₱1,200.00/L` upper retail band; specialty `50 kg` greenhouse soluble `Ca(NO3)2` vs. `1 kg` split-lot commodity prill repack).
  - *Power, Dehydration, & Packaging (`₱1,500.00` UPS; `₱2,500.00` dehydrator; `₱80.00/batch` HDPE + labels, August 2026):* Domestic electrical/hardware and packaging supply listings (`500 VA` surge-protected UPS `₱1,500.00`; `<= 80 °C` electric food dehydrator `₱2,500.00`; `1 L` child-capped opaque HDPE bottles `₱18.00` + waterproof dosing labels `₱2.00`). Companion modeling appears in the Cost-Benefit Analysis, Market Feasibility Study, Operational Feasibility Study, and Multi-Species Feasibility Cross-Examination.
