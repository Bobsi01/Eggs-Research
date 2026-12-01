**MARKET FEASIBILITY STUDY**

*Eggsfert: An Internet of Things-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

---

This document presents the market feasibility analysis for **Eggsfert**, an Internet of Things (IoT)-based smart reactor designed to convert waste chicken eggshells and commercial Philippine cane vinegar into water-soluble calcium acetate (WCA) liquid fertilizer with concentration estimation. It is reconciled directly against the companion **Cost-Benefit Analysis**, **Financial Feasibility Study**, **Operational Feasibility Study**, and **Chapters 1–3** of this thesis portfolio, with all sizing assumptions, public-finance boundaries, pre-quote turnkey procurement adjustments, competitive benchmarks, regulatory compliance costs, and adoption constraints stated directly inside this document. For cross-document traceability, **Ledger 1** denotes the research-phase budget (`₱32,831.75` gross / `₱30,331.75` net cash), **Ledger 2** denotes the five-year deployed-unit appraisal, **`A1`** denotes the 25-item DualNode v1 reactor hardware bill of materials (`₱12,246.00`), **`A2`** denotes the three-item metrological calibration kit (`₱2,342.00`), **`HD01`** denotes the `ADS1115` 16-bit analog-to-digital converter (ADC) hardware-design gate, **`EV09`** denotes the multi-species feedstock verification release gate, and **locked baseline** refers to the harmonized August 2026 DualNode v1 cost and architecture schedule across the companion manuscripts.

The purpose of this market feasibility study is to evaluate the commercial and institutional viability of Eggsfert by defining its exact product niche, validating macro feedstock supply and uniform post-plebiscite institutional capacity ceilings, benchmarking buyer capital affordability against recurring Maintenance and Other Operating Expenses (MOOE), distinguishing prototype commercial off-the-shelf (COTS) component cost from an illustrative pre-quote public-procurement envelope under Republic Act (RA) No. 12009, assessing direct and indirect substitutes, pricing regulatory pathways under Philippine fertilizer law, and specifying a phased adoption strategy anchored on a single-unit research pilot in Barangay 173, Caloocan City.

---

**Executive Summary**

- **Core Value Proposition and Market Niche:** Eggsfert does not address a raw calcium shortage—solid calcium amendments and water-soluble synthetic calcium nitrate (`Ca(NO3)2`) with label-declared strength already exist commercially. Instead, Eggsfert addresses a specific niche gap: **nitrate-free, waste-derived, locally produced liquid calcium acetate with soft-sensor concentration estimation** for urban community gardens seeking foliar calcium without synthetic nitrate loading or manual dilution guesswork.
- **Institutional Capacity Ceilings vs. Conditioned Planning Scenarios:** Reconciled to the uniform **Philippine Statistics Authority (PSA) Philippine Standard Geographic Code (PSGC) release as of July 31, 2025** (following the August 31, 2024 plebiscite under Republic Act No. 11993 (2024) that partitioned Barangay 176 into six barangays), the national *Halina't Magtanim ng Prutas at Gulay* (*HAPAG*) sa Barangay policy memorandum circular (Department of the Interior and Local Government [DILG], 2023) covers **42,011 barangays nationwide** (Total Addressable Market [TAM] institutional ceiling) and **1,715 barangays in the National Capital Region (NCR)** (Serviceable Addressable Market [SAM] regional ceiling) (PSA, 2025a). Because primary field surveys have not yet commenced, written Barangay 173 council endorsement remains pending as of November 2026, and DILG NCR desk records show no documented ongoing community gardens in North Caloocan (**Chapters 1–3**, Section 3.1.4), Caloocan City's **193 barangays** are screened administratively into **29 North Caloocan** barangays (District 1 North and District 3; Republic Act No. 11545, 2021) and **164 South Caloocan** barangays (District 1 South and District 2), alongside **89 Department of Education (DepEd) Caloocan public schools** (*Gulayan sa Paaralan*; DepEd, 2025). Resulting Serviceable Obtainable Market (SOM) milestones—**6 units (Year 1)**, **29 units (Year 3)**, and **58 units (Year 5)**—are strictly **illustrative institutional deployment milestones** (not empirically validated willingness-to-pay [WTP] demand forecasts) pending primary survey confirmation, formal barangay Memoranda of Agreement (MOAs), and regulatory clearance.
- **Buyer Public Finance, CAPEX vs. MOOE, and Pre-Quote Turnkey Procurement:** Under Joint Memorandum Circular (JMC) No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government [DBM-DOF-DILG], 2020), barangay councils may charge only eligible one-time **capital expenditure (CAPEX)**—specifically solid-waste processing or agricultural-livelihood equipment integrated into the approved Annual Investment Program (AIP)—to their **20% Development Fund (DF)** (`₱14,588.00/unit` raw COTS DualNode `A1 + A2` CAPEX, or an **illustrative pre-quote `₱24,494.40–₱31,340.40/unit` turnkey procurement envelope** under RA No. 12009 Small Value Procurement [SVP] rules after stripping embedded 12% retail value-added tax [VAT], adding non-overlapping enclosure/commissioning/warranty allowances, applying a 20%–30% contractor margin, and re-applying 12% output VAT). By contrast, recurring cash **MOOE** of **`₱11,073.17/unit/year`** (`₱4,944.80/yr` itemized consumables/probe/uninterruptible power supply [UPS] replacement reserve + `₱3,124.95/yr` cane vinegar + `₱38.93/yr` electricity + `₱2,964.48/yr` cloud hosting, computed from unrounded variable cash `₱5,863.89/yr` + fixed `₱5,209.28/yr`; excluding `₱3,397.50/yr` imputed labor under Wage Order No. NCR-27 and superseding Wage Order No. NCR-28, effective September 26, 2026 maintaining `₱755.00/day`, Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026a, 2026b) is **ineligible** for the 20% DF and must come from annual General Fund (GF) MOOE. Base CAPEX assumes an existing municipal office UPS (`500 VA` true UPS required before Batch 1; never a bare automatic voltage regulator [AVR]). Under the **Barangay 173 Fiscal Cash-Flow Discounted Cash Flow (DCF)** baseline (zero prior foliar cash spend), five-year municipal cash outflow totals **`₱70,373.83`** (`20.7%` DF CAPEX; `79.3%` cash MOOE), yielding a **fiscal cash Net Present Value (NPV) of `-₱56,879.56`** at 10% (widening to `-₱57,242.32`, `-₱58,484.82`, and `-₱60,049.62` under Year-0 `500 VA` UPS, UPS + collection kit, and monsoon dehydrator capitalization), whereas the social **Economic Appraisal** (`Economic OPEX ₱14,470.67/yr`, `Net Benefit ₱9,055.57/yr` against `₱23,526.24/yr` displaced foliar value, `Undiscounted BCR 1.35` / `PV_B / PV_C 1.28`, **`15.4` NPV / `8.8` operating batches/yr breakevens**) returns **NPV `₱19,424.19`** (**Owner Five-Year Economic Total Cost of Ownership [TCO] = `₱87,361.33/unit`**, including `₱16,987.50` imputed volunteer/operator labor, strictly separated from vendor hardware revenue; under `2.0–2.75 h/batch` volunteer labor and stacked hardware, switching value retention [VR] rises from `46.9%` to `49.8%–54.2%`, `54.8%` with monsoon dehydrator, and `57.95%` fully stacked, establishing the tiered **`>= 54.8%` / `>= 58.0%`** Objective-7 deployment gate).
- **Competitive Edge and Cost Reality:** Eggsfert delivers soluble calcium at **`₱14.26/g Ca`** on a fully loaded five-year economic TCO basis (**`₱11.49/g Ca`** on five-year all-in fiscal cash outflow [`₱70,373.83 / 6,126.62 g Ca`]; **`₱9.04/g Ca`** on one-year cash MOOE only excluding CAPEX and Year-3 solenoid [`₱11,073.17 / 1,225.3248 g Ca`]; `₱7.56/g Ca` economic variable; **`₱4.79/g Ca`** cash variable; **`₱0.1222/L`** [`2,000 L` nominal] / **`₱0.1219/L`** [`2,004 L` exact at dilution factor `D = 501`] 1:500 variable cash spray vs. **`₱0.2307/L`** [`48,000 L/yr` nominal] / **`₱0.2302/L`** [`48,096 L/yr` exact] one-year cash MOOE spray), outperforming premium chelated foliar sprays such as NutriHydro NH Bio CalBor Supreme (**`₱32.00–₱40.00/g Ca`**) while adding **telemetry-guided manual-actuation v1 (actuation-ready hardware)** concentration estimation unavailable in manual do-it-yourself (DIY) WCA (`₱2.55/g Ca` acid-only; `~₱8.10/g Ca` labor-inclusive). Conversely, Eggsfert does **not** beat water-soluble synthetic `Ca(NO3)2` (**`₱0.63–₱2.32/g Ca`**) on unit nutrient cost (`-₱58,982` to `-₱66,832` economic NPV).
- **Regulatory and Adoption Strategy:** Because calcium acetate is not an authorized organic input under international standards (National Organic Standards Board [NOSB], 2019) and Philippine National Standard `PNS/BAFS 183:2023` eligibility remains unresolved (Department of Agriculture – Bureau of Agriculture and Fisheries Standards [DA-BAFS], 2023), public distribution beyond internal thesis testing triggers **Fertilizer and Pesticide Authority (FPA)** regulation under **Presidential Decree (PD) No. 1144 (1977)** rather than organic exemption under Republic Act No. 10068 (2010). Statutory FPA fees (**`₱9,130–₱15,680`**) plus an illustrative external bioefficacy trial planning envelope (`~₱15,000–₱60,000+` across 3–12+ months) make single-barangay registration uneconomic and require centralized city or vendor registration amortized across 29–58+ units.

---

**1. Market Feasibility Tests and Current Evidence Status**

Table 1 summarizes the six market feasibility validation criteria, their current verification status, and their evidentiary boundaries.

**Table 1**

*Market Feasibility Validation Matrix and Evidence Boundaries*

| **#** | **Market Feasibility Test** | **Current Status** | **Basis and Evidence Boundary** |
| :---: | --- | --- | --- |
| 1 | Feedstock supply is verified at macro scale and free at intake | **PASS (Macro)** | National 2025 chicken egg output of 847.78 thousand metric tons (MT) (PSA, 2026) yields ~76,300–101,734 MT/yr of shell at 9%–12% (Saraliev et al., 2025) against 3.22 kg/yr/unit; Barangay 173 bakery/canteen intake volumes await Section 3.2 field logging (**Chapters 1–3**) |
| 2 | Unmet demand is documented among the intended users | **PENDING FIELD VALIDATION** | Secondary Philippine adoption and agricultural IoT indicators (Argonza et al., 2023; Briones et al., 2024; Laborte & Hitalia, 2025) and one Barangay 173 reconnaissance visit (**Chapters 1–3**, Section 3.1.4) frame the hypothesis; written barangay endorsement is pending and primary gardener/officer WTP interviews have **not yet commenced** |
| 3 | A buyer is identified with a budget line and a legal mandate | **PROVISIONAL (Subject to Barangay Council & AIP Eligibility Verification)** | Barangay 20% DF allows Year-0 solid-waste/agricultural capital equipment (`₱14,588.00` COTS / `₱24.49k–₱31.34k` illustrative turnkey) if included in the approved Local Development Investment Program (LDIP)/AIP/Project Procurement Management Plan (PPMP) (DBM-DOF-DILG, 2020); recurring `₱11,073.17/yr` cash MOOE (`-₱56,879.56` fiscal NPV) requires annual General Fund appropriation and WTP confirmation |
| 4 | The competitive set leaves a defensible product niche | **CONDITIONALLY DEFENSIBLE (Scoped Desk-Search Boundary)** | A scoped November 2026 desk search (Shopee PH, Lazada PH, FPA registered product lists, OpenAlex/Crossref using `"liquid calcium acetate"`, `"eggshell fertilizer"`, `"water-soluble calcium"`, and `"WCA"`) found no Philippine retail/institutional product pairing locally made nitrate-free WCA with batch soft-sensor estimation; unindexed local agri-vet blends could exist, and synthetic `Ca(NO3)2` (`₱0.63–₱2.32/g Ca`) already supplies known-strength soluble Ca |
| 5 | The regulatory pathway is passable | **QUALIFIED / PHASE-GATED** | Research pot trial consumes output internally; Phase 2–3 public distribution triggers FPA (`PD 1144`) non-traditional fertilizer registration (`₱9,130–₱15,680` statutory fees + illustrative `~₱15,000–₱60,000+` external bioefficacy trials unbudgeted in Ledger 2) |
| 6 | A credible adoption pathway exists | **CONDITIONAL** | Single-unit pilot in Barangay 173 (pending written council endorsement), then illustrative six-unit Bagong Silang cluster (288,000 L/yr nominal / 288,576 L/yr exact at citywide/school scale); contingent on closing `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` gates (`HD01–HD05`, `EV01–EV09`/`EV10`, `OP-UI-01`, `OP-FW-01`, `OP-PW-01`, `DS18B20` ATC), continuous 220 V alternating current (AC) power (`500 VA` UPS, never bare AVR), pH calibration, quiescent active logging after `t = 0` mixing, and dosing-card equity |

---

**2. The Product Being Marketed**

Market sizing and comparator normalization depend on fixing the physical specification, feedstock boundaries, and build scope before quoting unit economics (**Cost-Benefit Analysis**, Section 3.2; **Financial Feasibility Study**, Section 3), as summarized in Table 2.

**Table 2**

*Physical Specification, Feedstock Scope, and Prototype Build Boundary*

| **Parameter** | **Specification** |
| --- | --- |
| **Feedstock** | **Primary validated baseline:** waste chicken eggshell (*Gallus gallus domesticus*), white or brown treated identically, 95% calcium carbonate (`CaCO3`) design purity (~94% characterized by Kalaycı et al., 2025). **Supplementary architecturally supported profiles (Release Gate `EV09`):** clean Japanese quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells (Kalbarczyk et al., 2022; Zhang et al., 2022), requiring lot-specific carbonate assay across species and breeds rather than a single universal default; notes Philippine duck inventory of ~14.01 million birds and 12.50 thousand MT of duck eggs in Q1 2025 (PSA, 2025b), though commercial duck waste is heavily salted or incubated. |
| **Extractant** | Clear, filtered commercial Philippine cane vinegar (*Suka ng Tubo*), standardized at 4.5% weight-per-volume (w/v) acetic acid within the 4.0%–5.0% retail band confirmed by Rahouma (2025) and sufficient for ambient conversion per Silva et al. (2026). |
| **Product** | Liquid calcium acetate concentrate at **12.76 g Ca/L** (chicken baseline; 10.08–12.63 g Ca/L sensitivity range for uncompensated clean duck and quail charges spanning a 75% low-purity stress bound to ~94% characterized `CaCO3` under `EV09`). |
| **Batch and Annual Output** | 134.2 g dried chicken shell into 4.0 L vinegar (5.0 L polypropylene [PP] vessel), yielding **51.06 g elemental calcium** (`51.0552 g` unrounded; `2,000 L` nominal / `2,004 L` exact ready-to-use spray at 1:500 field dilution [`1` part concentrate + `500` parts water, dilution factor `D = 501`]). At 24 batches/year: **3.22 kg/yr shell** (`3.2208 kg` exact), **1,225.32 g/yr Ca** (`1,225.3248 g` exact), and **48,000 L/yr nominal (`48,096 L/yr` exact)** spray. |
| **Excluded from Scope** | Salted duck eggs (*itlog na maalat*, Mopera et al., 2021; Li et al., 2022; Wang et al., 2024; corroborated by Kaewmanee et al., 2009), pidan/century eggs, tissue-contaminated *balut* shells; bone, clam, and oyster shell; glacial, synthetic, industrial, and flavored vinegars. |
| **Units Built** | **One.** The six-unit shared-backend configuration (`288,000 L/yr` nominal / `288,576 L/yr` exact spray for citywide/school networks) analyzed below is an illustrative scale-up scenario only, neither constructed nor procured in this study. |

**Macro Feedstock Supply vs. Study Demand:** Against 2025 Philippine chicken egg production of 847.78 thousand MT (PSA, 2026) and a 9%–12% shell fraction (Saraliev et al., 2025), national chicken eggshell generation totals approximately **76,300 to 101,734 MT/yr** (~89,017 MT at the 10.5% design midpoint). By comparison, the 40-batch research phase (35 automated + 5 manual runs) consumes **5.37 kg** of dry chicken shell (**Cost-Benefit Analysis**, Section 3.2), a single deployed unit consumes **3.22 kg/yr**, an illustrative six-unit cluster consumes **19.32 kg/yr**, and even 100% national saturation across 42,011 barangays would require **135.31 MT/yr** (<0.2% of national shell waste). Local Barangay 173 bakery and canteen collection tonnage will be logged directly during Section 3.2 fieldwork (**Chapters 1–3**).

---

**3. Market Sizing, Spatial Screening, and Local Government Public Finance**

### **3.1 Institutional Capacity Ceilings vs. Caloocan Administrative Screening**

To eliminate cross-date anachronisms, all geographic counts below use a single uniform post-plebiscite reference: **PSA PSGC as of July 31, 2025** (PSA, 2025a), reflecting the August 31, 2024 plebiscite under **Republic Act No. 11993 (2024)** that partitioned Barangay 176 (Bagong Silang) into Barangays `176-A` through `176-F` (`42,011` barangays nationwide across `82` provinces, `149` cities, and `1,493` municipalities; `1,715` barangays in NCR; `193` barangays in Caloocan City).

Crucially, **Table 3 frames TAM, SAM, and SOM strictly as illustrative institutional deployment capacity ceilings**, not as empirically validated demand forecasts or WTP projections. Because **Chapters 1–3** (Section 3.1.4) reports that DILG NCR desk records identified **zero documented ongoing community gardens** in North Caloocan—requiring direct reconnaissance to confirm Barangay 173's active garden, while written council endorsement remains pending—assuming every barangay under the *HAPAG sa Barangay* national policy memorandum circular (DILG, 2023) operates an active garden overstates immediate addressable demand. Caloocan City's **193 barangays** are therefore classified by statutory legislative district and urban settlement pattern without unverified physical-footprint claims:

- **South Caloocan (`164` barangays; `85.0%` of Caloocan):** Barangays `1–4`, `77–85`, and `132–164` in District 1 (`46` barangays) plus Barangays `5–76` and `86–131` in District 2 (`118` barangays) (Republic Act No. 11545, 2021; BetterCaloocan, 2025; PSA, 2025a). Older, densely built urban core where available open space for community plots is constrained, limiting realistic deployment primarily to compact container/rooftop hubs or school-adjacent sites unless site surveys confirm open parcels.
- **North Caloocan (`29` barangays; `15.0%` of Caloocan):** Barangays `165–175`, `176-A` to `176-F`, and `177` in District 1 (`18` barangays) plus Barangays `178–188` in District 3 (`11` barangays) (Republic Act No. 11545, 2021; Republic Act No. 11993, 2024; PSA, 2025a). This sector hosts Barangay 173's confirmed pilot garden (pending written council endorsement) and Bagong Silang's (`176-A` to `176-F`) three materials recovery facilities (MRFs) and 98 trained waste workers under World Wide Fund for Nature (WWF)-Philippines Project COPE (WWF-Philippines, 2026); however, active garden counts and parcel footprints across the remaining 28 North barangays remain unverified in desk records (**Chapters 1–3**, Section 3.1.4).
- **Public School Channel (`89` DepEd Caloocan schools):** Secondary *Gulayan sa Paaralan* channel across the Schools Division Office of Caloocan City (DepEd, 2025) capable of hosting shared or demonstration reactors once FPA clearance is secured.

Figure 1 illustrates this uniform PSGC institutional capacity funnel and the screened Caloocan adoption milestones.

**Figure 1**

*Uniform PSGC Institutional Capacity Funnel and Screened Caloocan Adoption Milestones*

```mermaid
flowchart TD
    TAM["TAM (National Policy Envelope): 42,011 PH Barangays (PSA PSGC July 31, 2025; DILG, 2023)<br/>Raw COTS PHP 612.86 M | Pre-Quote Turnkey PHP 1.03 B - 1.32 B"]
    SAM["SAM (Unscreened NCR Envelope): 1,715 NCR Barangays (PSA, 2025a; parcel/DF filters unexecuted)<br/>Raw COTS PHP 25.02 M | Pre-Quote Turnkey PHP 42.01 M - 53.75 M"]
    CAL["Caloocan Screening (RA 11545; RA 11993): 193 Barangays + 89 DepEd Schools<br/>North Caloocan: 29 Barangays | South Caloocan: 164 Barangays"]
    SOM1["Year 1 SOM (Illustrative Pilot Milestone): 6 Units (3.1pct of 193; 20.7pct of 29 North)<br/>Brgy 173 Pilot (Pending Written Endorsement) + 5 Illustrative Bagong Silang MRF Sites (Pending MOA & FPA)"]
    SOM3["Year 3 SOM (Illustrative North Milestone): 29 Units (15.0pct of 193; 100pct North Equivalent)<br/>29 North Barangays or Blended North + DepEd School Hubs (Post-Full Registration & WTP)"]
    SOM5["Year 5 SOM (Illustrative Institutional Ceiling): 58 Units (30.1pct of 193)<br/>29 North Barangays + 29 Screened DepEd Schools / South Container-Garden Hubs"]

    TAM --> SAM
    SAM --> CAL
    CAL --> SOM1
    SOM1 --> SOM3
    SOM3 --> SOM5
```

Table 3 strictly separates **Vendor Turnkey Hardware Revenue** (`₱24,494.40–₱31,340.40/unit`, pre-quote envelope from Table 4) from **Institutional Owner Lifecycle Burden** (`₱70,373.83/unit` five-year municipal cash outflow and `₱87,361.33/unit` five-year economic TCO from **Financial Feasibility Study**, Section 5.2, and **Cost-Benefit Analysis**, Section 5.3). Because the `₱87,361.33/unit` TCO includes `₱55,785.83` in recurring cash MOOE plus `₱16,987.50` in imputed volunteer/operator labor (`5 yr x ₱3,397.50/yr`), owner TCO must **never** be summed or interpreted as vendor hardware market revenue. Furthermore, SOM milestones (`6`, `29`, and `58` units) are illustrative institutional planning bounds, not empirically derived adoption-curve forecasts.

**Table 3**

*Institutional Capacity Ceilings: Raw COTS CAPEX, Pre-Quote Vendor Revenue Envelope, and Owner Lifecycle Cost*

| **Tier** | **Institutional Qualification & Screening Basis** | **Units** | **Raw COTS CAPEX (`₱14,588/unit`)** | **Illustrative Turnkey Vendor Revenue (`₱24,494.40–₱31,340.40/unit`)** | **Owner 5-Yr Cash Outflow (`₱70,373.83/unit`)** | **Owner 5-Yr Economic TCO (`₱87,361.33/unit`; Not Vendor Revenue)** |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **TAM (National Envelope)** | All Philippine barangays under *HAPAG sa Barangay* policy circular (DILG, 2023; PSA, 2025a); unscreened upper bound | 42,011 | ₱612.86 M | ₱1.03 B–₱1.32 B | ₱2.96 B | ₱3.67 B |
| **SAM (Regional Envelope)** | All NCR barangays (PSA, 2025a); parcel-level power, connectivity, garden prevalence, and 20% DF screening not yet executed | 1,715 | ₱25.02 M | ₱42.01 M–₱53.75 M | ₱120.69 M | ₱149.82 M |
| **SOM Yr 1 (Illustrative Milestone)** | Brgy. 173 pilot (pending written endorsement) + 5 illustrative Bagong Silang MRF sites (`176-A` to `176-F`; contingent on future MOA, not baseline data sites; `20.7%` of 29 North; `3.1%` of 193) | 6 | ₱87,528 | ₱146,966–₱188,042 | ₱422,243 | ₱524,168 |
| **SOM Yr 3 (Illustrative Milestone)** | 29 North Caloocan barangays (or ~20 North + ~9 DepEd school hubs; `15.0%` of 193), contingent on Full Certificate of Product Registration (CPR) & WTP survey | 29 | ₱423,052 | ₱710,338–₱908,872 | ₱2.04 M | ₱2.53 M |
| **SOM Yr 5 (Illustrative Ceiling)** | 29 North barangays + 29 screened DepEd schools (`89`) / South container hubs (`164`; `30.1%` of 193) | 58 | ₱846,104 | ₱1.42 M–₱1.82 M | ₱4.08 M | ₱5.07 M |
| **Citywide Ceiling (Theoretical)** | Caloocan City, 100% of 193 barangays (Republic Act No. 11993, 2024) | 193 | ₱2,815,484 | ₱4.73 M–₱6.05 M | ₱13.58 M | ₱16.86 M |

*Note on shared-backend cluster scaling and turnkey pricing:* Table 3 prices the 6-unit turnkey vendor revenue column (`₱146,966–₱188,042`) conservatively as `6x` standalone procurement. Under the illustrative six-unit shared-backend model (`6 x A1 + 1 x A2`, `1/6` cloud, **Financial Feasibility Study**, Section 6), sharing one `A2` calibration kit avoids `5 x A2 = ₱11,710.00` of redundant retail calibration purchases so cluster Year-0 raw COTS CAPEX drops from `₱87,528.00` to **`₱75,818.00`** (`₱12,636.33/unit`, corresponding to a `~₱132,914–₱172,819` single-lot turnkey envelope if integrator allowances stay per-unit), annual fixed cost falls to **`₱2,738.88/unit`**, annual cash MOOE falls to **`₱8,602.77/unit`** (`₱51,616.62/yr` printed as `6 x ₱8,602.77` vs. `₱51,616.59/yr` unrounded, a `₱0.03` centavo rounding difference), annual economic operating expenditure (OPEX) falls to **`₱12,000.27/unit`** (`₱72,001.59` unrounded cluster vs. `6 x ₱12,000.27 = ₱72,001.62`, also `₱0.03` rounding), and five-year owner economic TCO falls to **`₱73,057.66/unit`** (`₱438,345.97` unrounded cluster), lowering theoretical five-year owner TCO ceilings proportionally to **`₱3.07 B`** (TAM), **`₱125.29 M`** (SAM), and **`₱14.10 M`** (193-unit citywide). Because six units produce `288,000 L/yr` nominal (`288,576 L/yr` exact at `D = 501`) of spray, multi-unit clusters are demand-viable only at citywide or DepEd school-network scale (`20–80` gardens).

### **3.2 Raw COTS BOM vs. Pre-Quote Turnkey Procurement under RA No. 12009**

Treating a laboratory bill of materials (BOM) as a municipal purchase order understates public procurement costs. In **Chapters 1–3** (Table 3.4.1) and the **Financial Feasibility Study** (Section 2.1), DualNode v1 raw reactor hardware (`A1`) totals **`₱12,246.00`** (`+₱2,500.00` over the `₱9,746.00` SingleNode reference), and adding `A2` metrological calibration (`₱2,342.00`) gives **`₱14,588.00`** in Year-0 VAT-inclusive retail COTS CAPEX (**Cost-Benefit Analysis**, Section 3.3).

Philippine Local Government Unit (LGU) procurement is governed by **Republic Act No. 12009 (2024)** (*New Government Procurement Act* [NGPA], which superseded RA No. 9184) and its Implementing Rules and Regulations (IRR; Government Procurement Policy Board [GPPB], 2025). Two modes apply directly depending on whether an LGU buys a finished unit or assembles COTS parts in-house:

1. **Small Value Procurement (SVP) for Turnkey Institutional Purchase (IRR Section 34):** For barangays, the SVP ceiling is **`₱100,000`** (Section 34.2; `₱2,000,000` for 1st-class cities such as Caloocan City). A single-unit turnkey purchase (`₱24,494.40–₱31,340.40` illustrative pre-quote envelope in Table 4) sits well below the `₱100,000` barangay SVP threshold and below the `₱200,000` threshold where Request for Quotation (RFQ) posting on the Philippine Government Electronic Procurement System (PhilGEPS) is exempt (Section 34.3[b]). The barangay Bids and Awards Committee (BAC) must still request at least three price quotations, with receipt of one responsive quotation sufficient to evaluate and award (Section 34.1). By contrast, a six-unit turnkey purchase (`₱146,966.40–₱188,042.40`) exceeds a single barangay's `₱100,000` SVP cap and must either be procured at city level (`₱2,000,000` city SVP cap) or undergo competitive bidding without contract splitting.
2. **Direct Acquisition for In-House COTS Assembly (IRR Section 32):** For non-common-use goods not available in the Procurement Service–DBM with an Approved Budget for the Contract (ABC) up to **`₱200,000`**, Section 32 permits direct procurement from PhilGEPS-registered or reputable retail/e-commerce stores when included in the Annual Procurement Plan (APP), providing a lawful path for the `₱14,588.00` COTS component baseline where technical staff assemble the unit.

To avoid VAT double-counting and component overlap against `A1.23` (enclosure, `₱920.00`), `A1.24` (wiring harness, `₱780.00`), and `A2` (calibration kit, `₱2,342.00`), Table 4 strips embedded 12% retail VAT from `₱14,588.00` (`₱14,588.00 / 1.12 = ₱13,025.00` pre-VAT COTS base), adds explicit non-overlapping integrator allowances, applies a transparent 20%–30% overhead/profit margin on direct pre-VAT cost, and re-applies 12% output VAT once on the turnkey invoice. **Table 4 is strictly an illustrative pre-quote procurement envelope (pending formal PhilGEPS vendor quotations).**

**Table 4**

*Raw DualNode COTS CAPEX vs. Illustrative Pre-Quote Turnkey Procurement Envelope (Pending Formal Vendor Quotes)*

| **Cost Layer** | **Single-Unit Estimate (₱)** | **Basis & Non-Overlapping Procurement Scope** |
| --- | ---: | --- |
| **DualNode Raw Reactor Hardware (`A1`, VAT-incl.)** | 12,246.00 | 25 itemized COTS parts (`2 x ESP32-S3-N16R8`, `4.0-in` On-Device Human-Machine Interface [HMI], `PH-4502C` [active bench reads via native `GPIO 7` `10k/15k` divider], `HX711`, `DS18B20`, manual bypass valve; plus `ADS1115` `HD01` + `2:1` divider [`node1_pins.h` lacks I2C `SDA/SCL` pins and driver yet] and normally closed [NC] emergency stop [`NODE1_ESTOP_HARDWARE_INSTALLED = 0` on `GPIO 8`], both pending pre-deployment commissioning) |
| **Metrological Calibration (`A2`, VAT-incl.)** | 2,342.00 | Certified calibration weights (`₱1,450`), buffer and potassium chloride (`KCl`) kit (`₱592`), thermometer verification (`₱300`) |
| **Subtotal: Raw COTS CAPEX (`A1 + A2`, VAT-incl.)** | **14,588.00** | Direct COTS hardware + calibration baseline (**Financial Feasibility Study**, Tables 2–3) |
| Less Embedded Retail VAT (`12%` stripped) | (1,563.00) | `₱14,588.00 - (₱14,588.00 / 1.12)`; removes retail VAT prior to commercial markup |
| **Pre-VAT COTS Hardware & Calibration Base** | **13,025.00** | Exact pre-VAT component base (`₱14,588.00 / 1.12`); retains `A1.23`, `A1.24`, and `A2` base materials |
| Incremental Enclosure Upgrade & Assembly Labor | 2,200.00–3,500.00 | Incremental sealed cabinet upgrade, DIN-rail mounting, and assembly labor (explicitly excluding `A1.23`/`A1.24` bench parts already in base) |
| Pre-Delivery Wet-Run QA, SOP Binder & Commissioning | 1,500.00–2,500.00 | Factory wet-test, laminated dosing/HMI binder, Caloocan delivery & on-site commissioning (excluding `A2` calibration kit already in base) |
| 12-Month Warranty & Spare-Gasket Reserve | 1,500.00–2,500.00 | One-year defect-liability service allowance + spare tubing/gaskets |
| **Subtotal: Pre-VAT Direct Turnkey Cost** | **18,225.00–21,525.00** | Sum of pre-VAT COTS base and incremental integrator direct allowances |
| Contractor Overhead & Profit Margin (`20%–30%`) | 3,645.00–6,457.50 | Explicit `20%` (low) to `30%` (high) margin applied directly to pre-VAT direct cost (`₱18,225` / `₱21,525`) |
| **Pre-VAT Turnkey Bid Price** | **21,870.00–27,982.50** | Pre-tax institutional supplier offer prior to output VAT |
| Output Value-Added Tax (`12%` VAT on Turnkey Invoice) | 2,624.40–3,357.90 | Single statutory `12%` output VAT on pre-VAT turnkey bid (`0.12 x ₱21,870` / `0.12 x ₱27,982.50`) |
| **Illustrative Pre-Quote Turnkey Procurement Envelope** | **24,494.40–31,340.40** | **VAT-inclusive pre-quote range (`1.68x–2.15x` raw COTS CAPEX); pending formal PhilGEPS vendor quotes** |

### **3.3 Public-Finance Separation: 20% Development Fund CAPEX vs. General Fund MOOE**

Under **DBM-DOF-DILG JMC No. 1, s. 2020** (DBM-DOF-DILG, 2020, Section 3.2), LGUs allocate 20% of their National Tax Allotment (NTA; formerly Internal Revenue Allotment [IRA]) strictly to **capital-forming development projects** included in their approved **Local Development Investment Program (LDIP)** and **Annual Investment Program (AIP)** (executed through the APP/PPMP), and **prohibit** charging routine administrative, utility, consumable, and personnel expenses to the 20% DF. A smart reactor unit is provisionally eligible under two Section 3.2 capital project tracks—**ecological solid-waste management / MRF processing equipment** supporting Republic Act No. 9003 (2001) shell diversion, and **local agricultural/food-security capital equipment** supporting *HAPAG sa Barangay* (DILG, 2023)—subject to Barangay Council resolution, AIP line-item encoding, and Commission on Audit (COA) / budget-officer eligibility verification. Accordingly, Table 5 never divides five-year TCO by a one-year Development Fund; instead, it matches **Year-0 CAPEX** (`20%` DF provisional) against annual Development Funds and matches **recurring cash MOOE** (`₱11,073.17/yr` excluding `₱3,397.50/yr` imputed labor) against annual NTA and General Fund MOOE.

**Census, Fiscal-Year, and Transparency Reconciliation:**
- **Public Disclosure and Data-Privacy Status:** Under Section 352 of the Local Government Code (Republic Act No. 7160, 1991) and the **DILG Barangay Full Disclosure Policy (BFDP)** (DILG, 2010, 2024), enacted barangay budgets, 20% DF utilization reports, and annual procurement plans are public-disclosure records posted on barangay hall boards and the DILG Full Disclosure Policy (FDP) Portal. However, Barangay 173's detailed FY 2025/2026 General Fund MOOE line-item sheets were **not yet obtained during desk scoping (and were not retrieved from the online FDP portal prior to field entry)** and are queued for formal barangay hall board inspection and treasurer/Freedom of Information (FOI) request during Section 3.2 fieldwork (**Chapters 1–3**), while all stakeholder willingness-to-pay interviews and cloud-hosted telemetry records remain governed by the Data Privacy Act of 2012 (Republic Act No. 10173, 2012).
- **2020 vs. 2024 Census Reconciliation:** Department of Budget and Management (DBM, 2024) Local Budget Memorandum (LBM) No. 90 legally computes indicative FY 2025 barangay NTA shares from the **`₱206,920,973,800`** statutory barangay pool across **`41,911` pre-plebiscite barangays** using **2020 Census of Population** counts (`109,035,343` national population; `15,165` Barangay 173 population; `261,729` Bagong Silang population; PSA, 2021; Citypopulation.de, 2025) under Section 285 of Republic Act No. 7160 (`₱80,000` floor, then `60%` population share / `40%` equal share). Updated **2024 Census** counts (`15,702` for Barangay 173; Citypopulation.de, 2025) and the **July 31, 2025 PSGC** (`42,011` barangays post-RA 11993; PSA, 2025a) are used for current demographic context and market-tier counts, while the FY 2025 NTA formula retains the statutory 2020 Census inputs (`₱19,010,619/yr` total NTA and `₱3,802,124/yr` 20% DF for Barangay 173; and `~₱305.32 M/yr` total NTA / `~₱61.06 M/yr` 20% DF for the partitioned six-barangay Bagong Silang group vs. `~₱295.21 M` / `~₱59.04 M` pre-partition—noting a `~3.4%` pool-divisor sensitivity because applying six separate floors/equal shares without re-normalizing the `41,911`-barangay denominator shifts Bagong Silang's indicative DF by `~₱2.02 M` pending updated DBM post-plebiscite allocations).
- **FY 2025 Fiscal Benchmarks vs. Constant August 2026 Prices:** Published FY 2025 NTA and city appropriations (DBM, 2024; Department of Finance [DOF], 2025; Daily Tribune, 2024) serve as the latest complete public-finance baseline prior to field budget collection and are paired directly against constant August 2026 project prices strictly as an **unadjusted order-of-magnitude affordability benchmark** (nominal FY 2026/2027 LGU allotments would slightly reduce the percentage burden).

**Table 5**

*Annual LGU Capital Affordability (20% DF) vs. Recurring Cash MOOE Benchmark (FY 2025 Public Benchmarks vs. Aug 2026 Prices)*

| **Jurisdiction / Benchmark** | **Annual Benchmark Fund (₱)** | **Year-0 CAPEX Share (Raw `₱14,588` / Turnkey `₱24.49k–₱31.34k`)** | **Annual Cash MOOE (`₱11,073.17/unit/yr`)** | **Share of Benchmark** |
| --- | ---: | ---: | ---: | --- |
| **Barangay 173 Indicative FY 2025 20% DF** (1 unit; RA 7160 s. 285 & DBM LBM No. 90) | 3,802,124 | **0.38%** *(0.64%–0.82% turnkey)* | Ineligible for 20% DF | 0.00% DF *(MOOE only)* |
| **Barangay 173 Indicative FY 2025 Total NTA** (1 unit; `15,165` 2020 pop., DBM, 2024) | 19,010,619 | 0.077% *(0.13%–0.16% turnkey)* | ₱11,073.17/yr | **0.058%** of total NTA *(competes in GF MOOE)* |
| **Bagong Silang Group (176-A to 176-F) Indicative 20% DF** (6 units; LBM No. 90 6-brgy formula, `261,729` 2020 pop.) | 61,064,941 | **0.14%** *(0.24%–0.31% turnkey; `0.12%` raw cluster)* | ₱66,439.02/yr *(standalone)* / ₱51,616.62/yr *(cluster, ₱8,602.77/unit; ₱51,616.59 unrounded)* | **`0.022%`** *(standalone)* / **`0.017%`** *(cluster)* of `₱305.32 M` NTA *(GF MOOE)* |
| **Caloocan City 20% DF** (2025 NTA `₱4.90 B`, DOF, 2025; 58 SOM / 193 ceiling) | 980,000,000 | **0.086%** raw *(0.14%–0.19% tk, 58u)* / **0.287%** raw *(0.48%–0.62% tk, 193u)* | ₱642,244/yr *(58)* / ₱2.14 M/yr *(193)* | Must come from City/Department/Barangay MOOE |
| **Caloocan City Environmental Management Department (CEMD)** (2025 approp., Daily Tribune, 2024) | 1,110,000,000 | **0.076%** raw *(0.13%–0.16% tk, 58u)* / **0.254%** raw *(0.43%–0.54% tk, 193u)* | 0.058% *(58)* / 0.193% *(193)* | Operating appropriation |

*LBM No. 90 pool-divisor footnote:* Computing the partitioned six-barangay Bagong Silang NTA (`~₱305.32 M/yr` total / `₱61,064,941/yr` 20% DF) adds five extra `₱80,000` fixed floors and equal-share allocations against the pre-plebiscite `41,911`-barangay LBM No. 90 pool divisor without re-normalizing the national denominator, introducing a `~3.4%` (`~₱2.02 M` DF / `~₱10.11 M` NTA) sensitivity relative to pre-partition Barangay 176 (`~₱295.21 M` NTA / `~₱59.04 M` DF) pending updated DBM LBM 90-A / FY 2026 post-plebiscite schedules.

**Itemized Recurring Cash MOOE vs. Barangay 173 Fiscal Cash-Flow DCF:**
1. **Exact Cash MOOE Composition (`₱11,073.17/unit/yr`, excluding `₱3,397.50/yr` imputed labor):** Under the locked Ledger 2 schedule (**Cost-Benefit Analysis**, Section 5.2; **Financial Feasibility Study**, Section 4.2), out-of-pocket municipal MOOE comprises:
   - **Itemized non-vinegar/non-cloud MOOE (`₱4,944.80/yr`):** `₱1,344.80/yr` calendar pH-probe reserve (`4 x ₱1,681.00 / 5 yr`, 12-month replacement schedule across Years 1–4), `₱780.00/yr` buffers/`KCl`/rinse (`24 x ₱32.50`), `₱1,920.00/yr` `96 x 1 L` high-density polyethylene (HDPE) bottles and printed labels (`24 x ₱80.00`), `₱400.00/yr` mechanical spares/neutralizer, `₱200.00/yr` `8 GB` MicroSD card, and **`₱300.00/yr` `500 VA` UPS replacement reserve** (`₱1,500.00` true UPS amortized over 5 years; never a bare AVR—the Base model assumes an existing municipal office UPS, whereas greenfield deployment without an existing UPS requires Year-0 UPS capitalization before Batch 1).
   - **Cane vinegar cash (`₱3,124.95/yr`):** Exact `24 batches x 4.0 L = 96.0 L/yr` at `₱618.48 / 19 L = ₱32.5516/L` (`24 x ₱130.2063 = ₱3,124.95`; noting that multiplying the rounded per-batch display `₱130.20` yields `₱3,124.80` [`₱0.15` rounding drift], and discrete `5 x 19 L = 95.0 L` carboy purchasing [`₱3,092.40`] leaves `1.0 L/yr` covered via Carboy #6 multi-year carryover).
   - **Electricity (`₱38.93/yr`):** `24 batches x ₱1.622259 = ₱38.9342/yr` (`0.0083 kWh` active + `29 h` DualNode standby at `~₱14.73/kWh` Meralco rate; combined unrounded vinegar + electricity `₱3,124.9516 + ₱38.9342 = ₱3,163.8858/yr`, printed `₱3,163.89/yr`, reconciling exact `₱5,863.89/yr` variable cash [`₱5,863.8858/yr`] and `₱11,073.17/yr` total cash MOOE [`₱11,073.1658/yr`]).
   - **Cloud backend and data services (`₱2,964.48/yr`):** `₱247.04/mo` standalone managed PostgreSQL/FastAPI/Transport Layer Security (TLS) hosting (drops to `₱494.08/unit/yr` under a six-unit shared backend).
2. **Barangay 173 Fiscal Cash-Flow DCF (`-₱56,879.56` Base Cash NPV) and Cross-Document Stress Bounds:** While the **10% National Economic and Development Authority Investment Coordination Committee (NEDA ICC) Economic Appraisal** (NEDA ICC, 2016) values displaced foliar calcium at `₱23,526.24/yr` against `₱14,470.67/yr` Economic OPEX (**`₱9,055.57/yr` net economic benefit**, `NPV = ₱19,424.19`, benefit-cost ratio [present value of benefits to present value of costs, `PV_B / PV_C`] = `1.28`, **undiscounted BCR = `1.35`**, internal rate of return [IRR] = `55%` [`54.63%`], `19.3 mo` simple / `22.2 mo` discounted payback, **`15.4 batches/yr` NPV breakeven**, and **`8.8 batches/yr` operating breakeven**), Barangay 173 receives **zero cash revenue** unless it avoids actual budgeted NutriHydro outlays. Over five years, Barangay 173 incurs **`₱70,373.83`** in total cash outflows (`₱14,588.00` Year-0 DF CAPEX [`20.7%`] + `₱55,785.83` cumulative cash MOOE including Year-3 `₱420.00` solenoid [`79.3%`]), yielding a **fiscal cash NPV of `-₱56,879.56`** at 10% (`-₱59,133.35` at 8%; `-₱51,983.13` at 15%). Under cross-document cash-timing and hardware stress bounds (**Cost-Benefit Analysis**, Section 8.4; **Financial Feasibility Study**, Section 5.4), capitalizing a Year-0 **`500 VA` UPS** (`CAPEX ₱16,088.00`, `MOOE ₱10,773.17/yr`), **Year-0 UPS + collection/drying kit** (`CAPEX ₱17,330.50`, `MOOE ₱10,773.17/yr`), or a **monsoon electric dehydrator** (`<= 80 °C`, `CAPEX ₱17,088.00`, `+₱176.76/yr` electricity) widens Barangay 173's five-year fiscal cash NPV to **`-₱57,242.32`**, **`-₱58,484.82`**, and **`-₱60,049.62`**, respectively. Concurrently, realistic barangay volunteer labor (`2.0–2.75 h/batch` under manual prep/CIP) lowers Economic NPV by `22.1%–55.3%` (`₱15,131.12` to `₱8,691.52`) and shifts the switching VR floor from `46.9%` (`48.6%` hardware/probe/kit stack at `1.5 h/batch`) to **`49.8%–54.2%`**, **`54.8%`** (with `2.5 h/batch` labor + monsoon dehydrator), and **`57.95%`** under the Full Simultaneous Operational Stack (`CAPEX ₱19,330.50`, `OPEX ₱16,133.88/yr`, and 4 discrete Y1–Y4 probes)—establishing the tiered **`>= 54.8%` / `>= 58.0%`** Objective-7 deployment gate. Even though `₱11,073.17/yr` is only `0.058%` of Barangay 173's indicative NTA, mandatory statutory set-asides (20% DF, 10% Sangguniang Kabataan, 5% Barangay Disaster Risk Reduction and Management Fund, 5% Gender and Development) and Personnel Services constrain discretionary General Fund MOOE, meaning ongoing MOOE survival requires explicit council line-item commitment or **`63.78%` (`₱15,004.69/yr`)** avoided municipal foliar spend.
3. **Unbudgeted Collection Hardware and WTP Gap:** The `₱1,242.50` feedstock collection/drying kit is funded from Ledger 1 research contingency (`A7`, leaving `₱1,514.93` uncommitted + `₱2,168.25` unallocated cash headroom) and initial research drying uses a university oven; adopting barangays must absorb pails/trays via MOOE (or Year-0 CAPEX `₱17,330.50` with UPS, widening fiscal cash NPV to `-₱58,484.82`) and use solar drying (with optional `<= 80 °C` monsoon dehydrator backup). Zero primary LGU WTP interviews have been conducted to date (**Chapters 1–3**, Section 3.1.4).

---

**4. The Buyer-User Asymmetry and Channel Roles**

The defining structural feature of this market is a principal-agent split: **the institutional party that pays (barangay council) is not the end-user who applies the fertilizer (community gardener)**. Every adoption lever must address both parties' incentives and constraints, as mapped in Table 6.

**Table 6**

*Institutional Buyer, Channel Sponsor, and End-User Asymmetry Matrix*

| **Actor** | **Market Role** | **Primary Incentive and Operational Constraint** |
| --- | --- | --- |
| **Barangay agricultural officer or council** | Institutional buyer (holds 20% DF & General Fund MOOE lines) | Needs auditable productivity and circular-economy activity reports; constrained by competing civic infrastructure priorities, AIP/PPMP encoding under `DBM-DOF-DILG` JMC No. 1, s. 2020, recurring `₱11,073.17/yr` cash MOOE continuity, and COA / RA No. 12009 vendor documentation |
| **Community urban gardener** | Non-paying end-user (applies foliar spray) | Needs reliable batch-ready alerts and a clear dilution ratio without chemistry guesswork (Argonza et al., 2023); constrained by smartphone access/digital literacy if reliant solely on mobile apps |
| **City Environmental Management Department (CEMD)** | Institutional sponsor | At **3.22 kg/yr** of eggshells per unit (`19.32 kg/yr` per six-unit cluster; worth only `₱1.29/yr` per unit in municipal tipping fees at `₱400/tonne` per **Financial Feasibility Study**, Section 7), Eggsfert is **not** a bulk waste-tonnage solution; its CEMD value lies in visible Republic Act No. 9003 / Metropolitan Manila Development Authority (MMDA) Regulation No. 99-004 circular-economy education (MMDA, 1999; Republic Act No. 9003, 2001) |
| **DepEd Caloocan City Division** | Secondary institutional channel (89 public schools; DepEd, 2025) | Needs a standardized *Gulayan sa Paaralan* educational and horticultural calcium input with documented concentration; subject to school MOOE limits and FPA clearance prior to multi-school rollout |

---

**5. Competitive Landscape and Substitution Boundaries**

### **5.1 Normalized Comparator Benchmark (`₱/g Ca`)**

To eliminate unit distortion, every quantified comparator in Table 7 is normalized strictly to **Philippine pesos per gram of elemental calcium (`₱/g Ca`)**, reconciled against the **Cost-Benefit Analysis** (Section 6.1), **Financial Feasibility Study** (Section 4.3), and **Chapters 1–3** (Table 3.4.1). Crucially, Table 7 discloses the true v1 operational and analytical status of the reactor:

1. **Telemetry-Guided Manual-Actuation v1 (Actuation-Ready Hardware) and Quiescent Active Logging:** Under `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` in the live DualNode firmware, **all four motorized and valve actuators—the eggshell crusher, continuous pulse-width-modulated (PWM) agitator, acid dosing peristaltic pump, and drain solenoid valve (`DrainValve`)—are compile-time locked in v1**. Consequently, feedstock crushing/charging (`134.2 g` shell + `4.0 L` vinegar) and **manual initial mixing at `t = 0` (`Sample_0` baseline capture)** are performed manually, after which **Wave-1 batches proceed quiescently during active gravimetric logging** (`SampleMsg::moving` defaults to `false`; unflagged mid-batch agitation passes through `EggsFertReplay.h:126-154`'s five-point median filter while bypassing `HOLD_REVIEW` motion gating and `settling_s` reset, whereas `EV03` empirically characterizes quiescent conversion against the stirred ~29 h benchmark of Silva et al., 2026). Firmware enforces the `pH >= 5.20` + `CandidateReview`/`CompleteRecorded` dwell interlock (and `T >= 45.0 C` fail-closed `HoldReview` guard) on the **compile-time locked drain solenoid (`DrainValve`)**, whereas physical product drainage in v1 routes through the **parallel manual bypass ball valve (`A1.15`)**, which is **operator-gated against the On-Device HMI readiness status screen rather than electronically solenoid-locked**.
2. **Unvalidated Soft-Sensor Target:** Because Objective 4's 30 paired ethylenediaminetetraacetic acid (EDTA) titration runs have not yet been executed, Table 7 lists Eggsfert's concentration knowledge strictly as **`Target Only (Pending Obj. 4; <= 10% MAPE Gate)`** rather than equating an unvalidated target with label-declared commercial assays.

**Table 7**

*Normalized Calcium Input Comparator Benchmark (`₱/g Ca`), Analytical Status, and Actuation Boundary*

| **Alternative** | **Normalized Cost (`₱/g Ca`)** | **Concentration Known?** | **Automation Status** | **Philippine Availability and Agronomic Positioning** |
| --- | ---: | --- | --- | --- |
| **Eggsfert (5-yr Econ. TCO / 5-yr All-In Cash / 1-yr Cash MOOE / Econ. Var. / Cash Var.)** | **14.26** *(5-yr econ. TCO)* / **11.49** *(5-yr all-in cash outflow `₱70,373.83`)* / **9.04** *(1-yr cash MOOE only, excl. CAPEX & Y3 solenoid)* / 7.56 *(econ. var.)* / 4.79 *(cash var.)* | **Target Only (Pending Obj. 4; `<= 10%` MAPE Gate)** | **Telemetry-Guided Manual-Actuation v1 (Actuation-Ready Hardware)** *(`ACTUATION = 0` locks crusher, agitator, dosing pump & solenoid; `t = 0` manual mixing, quiescent `24–29 h` logging, & `A1.15` HMI-guided bypass drain)* | Prototype; nitrate-free, waste-derived liquid calcium acetate (`12.76 g Ca/L`; **`₱0.1222/L`** [`2,000 L` nominal] / **`₱0.1219/L`** [`2,004 L` exact, `D = 501`] variable cash vs. **`₱0.2307/L`** [`48,000 L/yr` nominal] / **`₱0.2302/L`** [`48,096 L/yr` exact] 1-yr cash MOOE 1:500 spray; Base Economic OPEX `₱14,470.67/yr`, Net Benefit `₱9,055.57/yr`, Undisc. BCR `1.35` [`PV_B / PV_C` `1.28`], `15.4` NPV / `8.8` operating batches/yr breakevens) |
| **Manual WCA / Korean Natural Farming (KNF) / JADAM preparation** | **2.55** *(acid only)* / **~8.10** *(incl. 3 h Wage Order No. NCR-27 / No. NCR-28 labor; RTWPB-NCR, 2026a, 2026b)* | No (visual bubble endpoint) | Manual | Recipe only (KNF / ultra-low-cost natural farming [JADAM]); 4.0 L vinegar (`₱130.21`) / 51.0552 g Ca; unknown strength risks crop burn (Argonza et al., 2023) |
| **NutriHydro NH Bio CalBor Supreme (3.0% chelated Ca)** | **32.00–40.00** *(₱36.00 pot-trial pack)* | Yes (label declared) | n/a | Verified Metro Manila retail at `₱960–₱1,200/L` (`₱1,080/L` research pack in **Chapters 1–3**); adopted foliar positive-control comparator |
| **Calcium nitrate (`Ca(NO3)2`, 19% Ca, water-soluble)** | **0.63** *(repack)* / **1.26–2.32** *(bulk)* | Yes (label declared) | n/a | Widely sold synthetic benchmark (`₱120/kg` repack; `₱12k–₱22k` per 50 kg bulk); **6.1x–22.6x cheaper** than Eggsfert TCO, but supplies synthetic nitrate nitrogen |
| **Commercial eggshell powder (37.5% Ca)** | **0.63** | Approximate (solid `CaCO3`) | No | Verified retail (`₱475 / 2 kg = ₱237.50/kg`); insoluble solid soil amendment, not immediately foliar-available |

*Note on unnormalized secondary stock-keeping unit (SKU):* Retail hydroponic formulations such as **NutriHydro NH Bio CalMag Protect+** retail at approximately `₱1,200–₱1,500/L` in Philippine online channels; because its exact elemental `% Ca` label assay is unverified in the project ledger, it is excluded from normalized `₱/g Ca` ranking.

### **5.2 Competitive Vulnerability and Porter Five Forces Summary**

As the **Financial Feasibility Study** (Section 7) explicitly states, **Eggsfert is not cheaper than all commercial calcium sources**. Against water-soluble synthetic `Ca(NO3)2`, counterfactual DCF modeling yields a **strongly negative five-year economic NPV of `-₱58,982` to `-₱66,832` (`PV_B / PV_C = 0.04–0.15`)**, and against manual DIY WCA yields **`-₱32,135` to `-₱57,914` (`PV_B / PV_C = 0.17–0.54`)**. While exogenous calcium nutrition supports cell-wall integrity and acidic-soil stress mitigation in crops (Jing et al., 2024)—and foliar calcium applications reduce tomato blossom-end rot in both Philippine eggshell/commercial tomato trials (Laborte & Hitalia, 2025) and protected-cultivation tomato `CaCl2` trials in China (Wu et al., 2025)—commercial viability holds **only** where buyers specifically seek a **nitrate-free, waste-derived foliar calcium input** displacing premium chelated foliar sprays (`₱32.00–₱40.00/g Ca`, discounted by an unverified 60% target value-retention [VR] factor to `₱19.20/g Ca`, with a `46.9%` switching VR floor). Whether urban community gardeners actually purchase `₱960+/L` chelated sprays—or rely on `Ca(NO3)2` or free manual WCA—must be verified directly by the pending Section 3.2 baseline survey (**Chapters 1–3**). Table 8 summarizes the resulting structural market dynamics under Porter's Five Forces framework.

**Table 8**

*Porter Five Forces Structural Market Assessment*

| **Porter Force** | **Rating** | **Market Mechanism** |
| --- | :---: | --- |
| **Threat of Substitutes** | **HIGH** | Manual DIY WCA is promoted free of charge (`₱2.55/g Ca` acid-only), while synthetic water-soluble `Ca(NO3)2` delivers known-concentration Ca at `₱0.63–₱2.32/g Ca` with zero hardware CAPEX or MOOE lock-in. |
| **Competitive Rivalry** | **LOW (Niche) / HIGH (Nutrient)** | Scoped November 2026 desk searches show no Philippine commercial product selling a concentration-monitored WCA reactor; however, broad foliar and granular calcium suppliers compete aggressively on `₱/g Ca`. |
| **Bargaining Power of Buyers** | **MODERATE–HIGH** | Barangay councils govern scarce 20% DF and General Fund MOOE budgets across competing civic needs and face no statutory requirement to choose IoT reactors over manual recipes or purchased packets. |
| **Bargaining Power of Suppliers** | **LOW** | Waste chicken eggshells are donated via take-back partnerships and 4.5% cane vinegar is an undifferentiated retail commodity; electronic parts use multi-vendor COTS components. |
| **Threat of New Entrants** | **MODERATE** | Low raw BOM (`₱12,246.00` reactor / `₱14,588.00` COTS CAPEX) allows replication once open reaction datasets publish, though RA No. 12009 turnkey procurement (`₱24.49k–₱31.34k`), FPA `PD 1144` registration, and soft-sensor calibration create entry friction. |

---

**6. Regulatory Feasibility — Jurisdictional Paradox and Bounded `PD 1144` Sensitivity**

Two unfavourable regulatory findings are disclosed transparently rather than glossed over, and their post-thesis commercialization consequences are separated cleanly from the research prototype phase:

1. **Finding 1 — The DA-BAFS vs. FPA Jurisdictional Boundary (`PD 1144` vs. `RA 10068`):** Presidential Decree No. 1144 (1977), Sections 8–9 regulate the licensing of handlers and require registration prior to the manufacture, formulation, storage, **distribution**, sale, or delivery of any fertilizer product—meaning free distribution by an LGU cannot automatically be assumed exempt. While FPA states that jurisdiction over *organic* fertilizers transferred to DA-BAFS following the Organic Agriculture Act (Republic Act No. 10068, 2010; Fertilizer and Pesticide Authority [FPA], n.d.), that transfer applies strictly to **certified organic inputs** complying with Philippine National Standards (PNS) and Participatory Guarantee System (PGS) rules under Republic Act No. 11511 (2020).
2. **Finding 2 — Calcium Acetate Is Not an Authorized Organic Input (`US NOSB` and `PNS/BAFS 183:2023`):** The United States (U.S.) National Organic Standards Board (NOSB, 2019) formally recommended in April 2019 (0 Yes, 14 No) that calcium acetate not be added to the organic National List, and eligibility under *Organic Soil Amendments and Plant Supplements (OSAPS) — Product Standard — Specifications* (`PNS/BAFS 183:2023`; DA-BAFS, 2023) remains unresolved from available sources. Consequently, the thesis explicitly **withdraws any claim that Eggsfert produces a certified organic fertilizer**, describing the output accurately as a **waste-derived, locally produced liquid calcium input**.

### **6.1 Bounded `PD 1144` / FPA Institutional Registration Cost and Timeline Sensitivity**

Because the output is **not** a certified organic input, Phase 2–3 public distribution across Caloocan barangays or DepEd schools triggers **FPA Non-Traditional / Specialty Inorganic Fertilizer** licensing and registration under `PD 1144`, FPA Memorandum Circular No. 2023-12 (FPA, 2023), and the FPA Citizen's Charter (FPA, 2025)—unless FPA/DA-BAFS grants an explicit written institutional exemption. Table 9 models bounded FPA statutory fees (`₱9,130–₱15,680`) alongside an illustrative market-quote external bioefficacy trial planning envelope (`~₱15,000–₱60,000+`, unverified against a formal accredited-researcher quote; `₱0` is currently budgeted in Ledger 2) across the **6–58 SOM unit** horizon. During Phase 1 (this thesis), all output is consumed solely in the team's internal pot trial (**Operational Feasibility Study**, Section 7), triggering no external distribution, and Ledger 1's remaining `₱1,514.93` uncommitted contingency applies strictly to research expenses.

**Table 9**

*Bounded FPA (`PD 1144`) Registration Cost and Timeline Sensitivity Across 6–58 SOM Units*

| **Compliance Component** | **Statutory Fee / Timeline (FPA, 2025)** | **Estimated External Cost & Elapsed Lead Time** | **Amortized Burden Across 6 SOM Units (Yr 1)** | **Amortized Burden Across 29–58 SOM Units (Yr 3–5)** |
| --- | --- | --- | --- | --- |
| **1. Handler License to Operate (LTO, New)** | `₱3,600` filing + `₱1,800–₱5,400/yr` license (by capitalization `<= ₱500k` to `₱5M`); `7 working days` | Plus Department of Environment and Natural Resources – Environmental Management Bureau (DENR-EMB) Certificate of Non-Coverage (CNC) / Environmental Compliance Certificate (ECC) & LGU clearance | `₱900–₱1,500/unit` | `₱93–₱310/unit` |
| **2. Experimental Use Clearance (EUC)** | `₱600` local application fee; `20 working days` | Required prior to accredited bioefficacy trials | `₱100/unit` | `₱10–₱21/unit` |
| **3. FPA Laboratory Services Division (FPA-LSD) Confirmatory Assay** | `₱1,010` Ca + `₱320` pH (`+ ₱550` specific gravity [SG]) = `₱1,330–₱1,880/sample`; `20 working days` | Sample prep & re-test contingency (`valid 1 yr`) | `₱222–₱313/unit` | `₱23–₱65/unit` |
| **4. Non-Traditional / Specialty CPR** | `₱600` filing + `₱1,200` (1-yr Provisional) to `₱1,800–₱3,600` (3-yr Full); `20 working days` | 1 trial for Provisional; 2 site/season trials for Full | `₱300–₱700/unit` | `₱31–₱145/unit` |
| **Subtotal: FPA Statutory Fees Only** | **`₱9,130–₱15,680`** *(incl. `₱1,800–₱4,200` CPR)* | `~67 working days` agency queue | **`₱1,522–₱2,613/unit`** | **`₱157–₱541/unit`** |
| **5. Accredited Bioefficacy Trials & Filing Prep** | FPA-accredited researcher required (`1` trial Prov.; `2` trials Full) | **Illustrative planning envelope `~₱15,000–₱60,000+`** *(pending accredited-researcher quote)*; `~3–6 mo` *(Prov.)* to `~9–12+ mo` *(Full)* | `~₱2,500–₱10,000/unit` | `~₱259–₱2,069/unit` |
| **Total Institutional Compliance Envelope** | **Combined Statutory + Illustrative External Trials** | **`~₱24,130–₱75,680+`**; **`~3–12+ months`** | **`~₱4,022–₱12,613/unit`** *(prohibitive per-barangay)* | **`~₱416–₱2,610/unit`** *(viable only via city/vendor CPR)* |

*Policy implication:* Individual barangays cannot cost-effectively obtain standalone FPA product registration for single units (`+28%–86%` over raw COTS CAPEX at 6-unit scale). Commercial deployment therefore requires a **single centralized CPR held by a PhilGEPS vendor or Caloocan City/CEMD cooperative** amortized across `29–58+` units.

---

**7. Adoption Pathway and Operational Barriers**

Table 10 outlines the three-phase pilot-to-institutional adoption roadmap and its governing contingencies.

**Table 10**

*Phased Pilot-to-Institutional Adoption Roadmap*

| **Phase** | **Scope and Geographic Role** | **Status** |
| --- | --- | --- |
| **Phase 1** | Single-unit research pilot in **Barangay 173 (Bagumbong)** — hardware validation, 30 paired EDTA batches, baseline survey, and internal pot trial (**Chapters 1–3**, Section 3.1.4) | **This study** *(verbal support only; written council endorsement pending)* |
| **Phase 2** | Illustrative six-unit shared-backend configuration (`288,000 L/yr` citywide/school scale) anchored on the **Bagong Silang barangay group (`176-A` to `176-F`)**, referencing the group's three MRFs and 98 trained waste workers under Project COPE (WWF-Philippines, 2026; **Chapters 1–3**, Section 3.1.4) | Post-study, illustrative only *(contingent on future MOA; not baseline data sites)* |
| **Phase 3** | Full North Caloocan (`29` barangays) and DepEd *Gulayan sa Paaralan* (`89` public schools) / screened South Caloocan institutional expansion (`58` units) | Post-study, contingent on FPA CPR, RA No. 12009 vendor, & WTP validation |

### **7.1 Binding Field Adoption Barriers Beyond Price**

Even where municipal funds cover Year-0 CAPEX, five practical adoption barriers documented across the **Operational Feasibility Study** and Philippine agricultural IoT literature (Briones et al., 2024; Kemp, 2025; Mastul et al., 2023) govern whether barangays sustain operation:

1. **Continuous 24–29 h Mains Power Dependency:** The reactor requires uninterrupted 220 V AC power across each batch with no internal battery backup (**Operational Feasibility Study**, Section 3); voltage sags or brownouts abort batch reconstruction unless an external **`500 VA` UPS** (`₱1,500.00` true UPS; never a bare AVR) is provisioned before Batch 1. While the Base ledger assumes an existing municipal office UPS (`₱300.00/yr` amortized inside Ledger 2's `₱4,944.80/yr` non-vinegar/non-cloud MOOE), greenfield Year-0 UPS capitalization (`CAPEX ₱16,088.00`), UPS + collection/drying kit (`CAPEX ₱17,330.50`), and adding a monsoon electric dehydrator (`<= 80 °C`, `CAPEX ₱17,088.00`, `+₱176.76/yr` electricity) widen Barangay 173's five-year fiscal cash NPV to **`-₱57,242.32`**, **`-₱58,484.82`**, and **`-₱60,049.62`**, respectively.
2. **Operator Calibration, Quiescent Logging After `t = 0` Mixing, Labor Realism, and Commissioning Gates:** Because v1 operates as **Telemetry-Guided Manual-Actuation v1** (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` compile-time locks the crusher, PWM agitator, acid dosing pump, and drain solenoid), barangay officers must manually crush/weigh/load feedstock, perform two-point pH buffer calibration (`pH 4.01` and `7.00`), **mix reagents manually at `t = 0` (`Sample_0` baseline capture) and allow active gravimetric logging to proceed quiescently** (because unflagged manual agitation during logging bypasses `HOLD_REVIEW` motion gating while `EV03` characterizes quiescent vs. stirred duration), clean the 80-mesh inline filter, and open the **parallel manual bypass ball valve (`A1.15`)** only after checking the On-Device HMI readiness screen (`pH >= 5.20` + `CandidateReview`/`CompleteRecorded` interlock governing the locked solenoid). Full pre-deployment operation requires closing **`HD01–HD05` (`HD06` legacy-SingleNode-only / N/A on DualNode), `EV01–EV09`/`EV10`, `OP-UI-01`, `OP-FW-01`, `OP-PW-01`, and `DS18B20` automatic temperature compensation (ATC)** (including `ADS1115` I2C pin/driver wiring in `node1_pins.h` and installing the NC emergency stop currently flagged `NODE1_ESTOP_HARDWARE_INSTALLED = 0`). Crucially, reconciled barangay volunteer time (`2.0–2.75 h/batch` incl. prep and CIP vs. `1.5 h/batch` compressed dry-season minimum; **Operational Feasibility Study**, Sections 2 and 5) shifts the switching VR to **`49.8%–54.2%`** (`54.8%` with `2.5 h/batch` labor + monsoon dehydrator; **`57.95%`** under the Full Simultaneous Operational Stack at `CAPEX ₱19,330.50`, `OPEX ₱16,133.88/yr`, and 4 discrete Y1–Y4 probes), establishing the tiered **`>= 54.8%` / `>= 58.0%`** Objective-7 deployment gate.
3. **Feedstock Sanitation and Vinegar Logistics:** Food-service shells must be rinsed, sanitized, and solar-dried within a three-day holding limit to control odor and microbial contamination (with an optional `<= 80 °C` electric food-dehydrator backup during monsoon weeks), alongside storing **`96.0 L/yr`** of 4.5% cane vinegar (`₱3,124.95/yr` exact; `5 x 19 L = 95.0 L` discrete carboys plus `1.0 L` Carboy #6 carryover).
4. **Digital Literacy, On-Device HMI Truthfulness, and Smartphone Exclusion:** Although national internet penetration stands at 83.8% (Kemp, 2025), urban community gardeners frequently face device, Android version, and onboarding friction (Mastul et al., 2023; **Chapters 1–3**, Section 1.4.1 and Table 3.4.2), while stakeholder surveys and cloud telemetry records remain governed by Republic Act No. 10173 (2012). **Mitigation and Wave-1 HMI Boundary:** On the live DualNode `480 x 320` On-Device HMI (`ui_dashboard`), Wave-1 displays **`"--"`** for estimated concentration (`EST. CALCIUM (g/L)`) and `ETA` because `ReplayEngine::ingest()` keeps `calcium_estimate_g` unavailable (`available = false`) until Phase 2 soft-sensor wiring and Objective 4 calibration close; moreover, the `480 x 320` HMI renders concentration, `ETA`, reaction `%`, `CO2` mass loss, live `pH`, and temperature **with no crop-specific dilution ratio screen or field**. Consequently, **crop-specific dilution ratios** (and finished batch strength) are delivered via the **printed bottle label and laminated dosing card** (and planned mobile app), ensuring zero exclusion for gardeners without smartphones.
5. **Alternative-Fertilizer Adoption Friction:** Briones et al. (2024) document that Philippine adoption of alternative and organic-based fertilizers stalls when quality consistency, nutrient concentration transparency, and extension training are absent—making verified concentration labeling and simple printed dosing cards more decisive for retention than hardware automation alone.

---

**8. Conclusion**

- **Refined Market Niche:** Eggsfert targets a specific niche—nitrate-free, waste-derived liquid calcium acetate with soft-sensor concentration estimation—competing against premium chelated foliar sprays (`₱32.00–₱40.00/g Ca`) rather than cheap synthetic calcium nitrate (`₱0.63–₱2.32/g Ca`).
- **Public-Finance Realism, RA No. 12009 Procurement, and Turnkey Separation:** Under `DBM-DOF-DILG` JMC No. 1, s. 2020 (DBM-DOF-DILG, 2020), the 20% DF provisionally covers Year-0 solid-waste/agricultural capital equipment (`₱14,588.00` raw COTS CAPEX via RA No. 12009 Section 32 Direct Acquisition, or an **illustrative pre-quote `₱24,494.40–₱31,340.40` turnkey procurement envelope** via RA No. 12009 Section 34 SVP, representing `0.38%–0.82%` of Barangay 173's indicative `₱3.80 M/yr` 20% DF), subject to council AIP encoding. Recurring cash MOOE (`₱11,073.17/unit/yr`) must come from General Fund MOOE and produces a **`-₱56,879.56`** five-year fiscal cash NPV (`₱70,373.83` owner cash outflow [`₱11.49/g Ca` all-in five-year cash vs. `₱9.04/g Ca` one-year cash MOOE only vs. `₱14.26/g Ca` five-year economic TCO]; widening to `-₱57,242.32` to `-₱60,049.62` under Year-0 `500 VA` UPS, collection kit, and monsoon dehydrator capitalization) without prior foliar cash displacement. Under realistic `2.0–2.75 h/batch` volunteer labor and stacked hardware, commercial viability requires clearing the tiered **`>= 54.8%` / `>= 58.0%`** Objective-7 VR deployment gate.
- **Macro Supply vs. Micro Diversion:** National eggshell supply (76,300–101,734 MT/yr) overwhelmingly exceeds reactor demand (3.22 kg/yr/unit), yet per-unit shell throughput is too small for bulk municipal waste-tonnage economics and must be framed as circular-economy education.
- **Conditioned Capacity Ceilings and Regulatory Gates:** Uniform post-plebiscite PSGC sizing (`42,011` national / `1,715` NCR / `193` Caloocan) combined with North (`29`) vs. South (`164`) administrative screening bounds illustrative Phase 2–3 deployment milestones at `6–58` units (`29` North barangays + `29` DepEd/South container hubs), contingent on written Barangay 173 endorsement, centralized FPA (`PD 1144`) registration (`~₱24,130–₱75,680+` total across `3–12+` months), primary WTP confirmation, and closing `500 VA` UPS, quiescent active logging (`t = 0` manual mixing), pH calibration, `HD01–HD05` / `EV01–EV09` (`EV10`) / `OP-UI-01` / `OP-FW-01` / `OP-PW-01` / `DS18B20` ATC, and printed dosing-card execution.

---

**References**

Argonza, A. C. L., De Chavez, A. R. D., Supan, R. B., & Cabral, K. P. (2023). A comparative study on the effects of varying concentrations of eggshell tea fertilizer on *Capsicum annum* (bell pepper). *Sinaya: A Philippine Journal for Senior High School Teachers and Students*, *2*(1), 173–199. https://doi.org/10.59588/3027-9283.1058

BetterCaloocan. (2025). *List of barangays in Caloocan City (Districts 1, 2, and 3)*. https://www.bettercaloocan.org/barangays

Briones, R. M., Pastolero, H. L. C., & Galang, I. M. R. (2024). *Prospects for widespread adoption of organic-based fertilizers in the Philippines: A rapid appraisal* (PIDS Discussion Paper Series No. 2024-30). Philippine Institute for Development Studies. https://www.pids.gov.ph/publication/discussion-papers/prospects-for-widespread-adoption-of-organic-based-fertilizers-in-the-philippines-a-rapid-appraisal

Citypopulation.de. (2025). *Barangay 173, Caloocan City: 2020 and 2024 Census of Population* [Data compiled from Philippine Statistics Authority]. https://www.citypopulation.de/en/philippines/caloocan/137501173__barangay_173/

Daily Tribune. (2024, October 22). *Caloocan earmarks P10.7B 2025 budget*. https://tribune.net.ph/2024/10/22/caloocan-earmarks-2025-budget

Department of Agriculture – Bureau of Agriculture and Fisheries Standards. (2023). *Organic soil amendments and plant supplements (OSAPS) — Product standard — Specifications* (PNS/BAFS 183:2023). https://bafs.da.gov.ph/index.php/approved-philippine-national-standards/

Department of Budget and Management. (2024). *Indicative FY 2025 National Tax Allotment (NTA) shares of Local Government Units (LGUs) and guidelines on the preparation of the FY 2025 annual budgets of LGUs* (Local Budget Memorandum No. 90). https://www.dbm.gov.ph/index.php/local-budget-memorandum?view=article&id=2826:local-budget-memorandum-no-90&catid=355

Department of Education. (2025). *National Inventory Dashboard: Schools Division Office of Caloocan City (89 public schools)*. https://nid.deped.gov.ph/public-dashboard/region/NCR/division/Caloocan%20City

Department of Finance. (2025). *DOF Hearts series: DOF funds LGUs' Hearts projects through higher NTA*. https://www.dof.gov.ph/dof-hearts-seriesdof-funds-lgus-hearts-projects-through-higher-nta/

Department of the Interior and Local Government. (2023). *Implementation of the Halina't Magtanim ng Prutas at Gulay (HAPAG) sa Barangay Project* (Memorandum Circular No. 2023-001). https://www.dilg.gov.ph/posting/implementation-of-the-halinat-magtanim-ng-prutas-at-gulay-hapag-sa-barangay-project/12516

Department of the Interior and Local Government. (2024). *Revised implementing guidelines on the Full Disclosure Policy and the Full Disclosure Policy Portal* (Memorandum Circular No. 2024-021). https://www.dilg.gov.ph/posting/revised-implementing-guidelines-on-the-full-disclosure-policy-fdp-and-fdp-portal/12695

Fertilizer and Pesticide Authority. (2023). *Reinforcement of guidelines for application/filing fee, product registration fee, and Certificate of Product Registration duration* (Memorandum Circular No. 2023-12). https://fpa.da.gov.ph/wp-content/uploads/2023/08/MC_12_2023.pdf

Fertilizer and Pesticide Authority. (2025). *Citizen's charter: External services (FY 2025 updated)*. Department of Agriculture. https://fpa.da.gov.ph/wp-content/uploads/2025/11/Citizens-Charter-View-Report_FY-2025-External-Services_updated.pdf

Government Procurement Policy Board. (2025). *Implementing Rules and Regulations of Republic Act No. 12009 (New Government Procurement Act)*. https://lawphil.net/statutes/repacts/ra2025/irr_12009_2025.html

Jing, T., Li, J., He, Y., Shankar, A., Saxena, A., Tiwari, A., Maturi, K. C., Solanki, M. K., Singh, V., Eissa, M. A., Ding, Z., Xie, J., & Awasthi, M. K. (2024). Role of calcium nutrition in plant physiology: Advances in research and insights into acidic soil conditions — A comprehensive review. *Plant Physiology and Biochemistry*, *210*, Article 108602. https://doi.org/10.1016/j.plaphy.2024.108602

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Kemp, S. (2025, November 5). *Digital 2026: The Philippines*. DataReportal. https://datareportal.com/reports/digital-2026-philippines

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (*Solanum lycopersicum* L.). *International Journal of Biosciences*, *27*(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Mastul, A.-R. H., Awae, A., Bara, Z. J., & Yaro, Y. (2023). The use of IoT on smart agriculture in the Philippines: A narrative review. *Bincang Sains dan Teknologi*, *2*(3), 98–107. https://doi.org/10.56741/bst.v2i03.416

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Philippine Statistics Authority. (2021). *2020 Census of Population and Housing (Proclamation No. 1179): Total population of the Philippines and Barangay 176 (Bagong Silang)*. https://psa.gov.ph/statistics/population-and-housing

Philippine Statistics Authority. (2025a, July 31). *Philippine Standard Geographic Code (PSGC): National summary of provinces, cities, municipalities, and barangays*. https://psa.gov.ph/classification/psgc

Philippine Statistics Authority. (2025b). *Duck situation report, January–March 2025 (Q1 2025 inventory and egg production)*. https://psa.gov.ph/statistics/livestock-poultry

Philippine Statistics Authority. (2026). *Chicken situation report: Full-year 2025 Philippine chicken egg production*. https://psa.gov.ph/statistics/livestock-poultry

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. *AlQalam Journal of Medical and Applied Sciences*, *8*(2), 576–580. https://doi.org/10.54361/ajmas.258207

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026a). *Wage Order No. NCR-27: Providing for a minimum wage increase in the National Capital Region* (effective July 25, 2026; subject to RTC injunction). Department of Labor and Employment – National Wages and Productivity Commission. https://nwpc.dole.gov.ph/wp-content/uploads/2026/07/Wage-Order-No.-NCR-27.pdf

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026b). *Wage Order No. NCR-28: Providing for a minimum wage increase in the National Capital Region* (effective September 26, 2026). Department of Labor and Employment – National Wages and Productivity Commission. https://nwpc.dole.gov.ph/wp-content/uploads/2026/09/Wage-Order-No.-NCR-28.pdf

Republic Act No. 11545. (2021). *An Act reapportioning the First Legislative District of the City of Caloocan into two (2) legislative districts*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra2021/ra_11545_2021.html

Republic Act No. 11993. (2024). *An Act dividing Barangay 176 in Caloocan City into six separate and independent barangays (Barangays 176-A, 176-B, 176-C, 176-D, 176-E, and 176-F)*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra2024/ra_11993_2024.html

Republic Act No. 12009. (2024). *New Government Procurement Act*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra2024/ra_12009_2024.html

Saraliev, P., Kolev, N., Vlahova-Vangelova, D., Dragoev, S., & Balev, D. (2025). Egg by-products: Composition, bioactive potential, and utilization in the circular economy. *Biomass*, *5*(4), Article 80. https://doi.org/10.3390/biomass5040080

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Wang, X., Zhang, J., Vidyarthi, S. K., Xu, M., Liu, Z., Zhang, C., & Xiao, H. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling technologies and value-added applications. *Sustainable Food Technology*, *2*(5), 1409–1427. https://doi.org/10.1039/d4fb00129j

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. *Horticulturae*, *11*(8), Article 986. https://doi.org/10.3390/horticulturae11080986

WWF-Philippines. (2026). *Project COPE (Circular Operations for a Plastic Pollution-Free Environment): Caloocan City capacity-building and material recovery facility operations*. https://plasticsmartcities.org/project-cope-circular-operations-for-pollution-free-environment/

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. *Poultry Science*, *101*(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

### Statutory, Regulatory, and Policy References (Pre-2021 and Undated)

Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government. (2020). *Revised guidelines on the appropriation and utilization of the twenty percent (20%) of the Annual Internal Revenue Allotment for development projects* (Joint Memorandum Circular No. 1, s. 2020). http://city.eacomm.com/UserFiles/League_of_Cities/file/DILG_DBM_JMC01.pdf

Department of the Interior and Local Government. (2010). *Full disclosure of local budget and finances, and bids and public offerings* (Memorandum Circular No. 2010-083). https://www.dilg.gov.ph/posting/full-disclosure-of-local-budget-and-finances-and-bids-and-public-offerings/10449

Fertilizer and Pesticide Authority. (n.d.). *Frequently asked questions: Jurisdiction over organic and inorganic fertilizers*. Department of Agriculture. https://fpa.da.gov.ph/FAQs/

Metropolitan Manila Development Authority. (1999). *Providing for mandatory waste segregation at source in Metro Manila* (MMDA Regulation No. 99-004; enforced via Presidential Memorandum Circular No. 42, s. 1999). https://www.lawphil.net/executive/mc/mc1999/pdf/mc_42_1999.pdf

National Economic and Development Authority Investment Coordination Committee. (2016). *Revisions on ICC guidelines and procedures: Updating the social discount rate from 15% to 10%* (in Public-Private Partnership Center ICC Evaluation Criteria Annex B). https://ppp.gov.ph/wp-content/uploads/2022/12/NEDA_6-AnnexB-ICC-Evaluation-Criteria.pdf

National Organic Standards Board. (2019, April). *Formal recommendation on calcium acetate*. United States Department of Agriculture Agricultural Marketing Service. https://www.ams.usda.gov/sites/default/files/media/CSCalciumAcetateApr2019FinalRec.pdf

Presidential Decree No. 1144. (1977). *Creating the Fertilizer and Pesticide Authority and abolishing the Fertilizer Industry Authority*. Official Gazette of the Republic of the Philippines. https://faolex.fao.org/en/documents/LEX-FAOC022789/presidential-decree-no-1144-creating-the-fertiliser-and-pest-phl-1977

Republic Act No. 7160. (1991). *Local Government Code of 1991*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra1991/ra_7160_1991.html

Republic Act No. 9003. (2001). *Ecological Solid Waste Management Act of 2000*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra2001/ra_9003_2001.html

Republic Act No. 10068. (2010). *Organic Agriculture Act of 2010*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra2010/ra_10068_2010.html

Republic Act No. 10173. (2012). *Data Privacy Act of 2012*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra2012/ra_10173_2012.html

Republic Act No. 11511. (2020). *An Act amending Republic Act No. 10068 (Participatory Guarantee System)*. Congress of the Philippines. https://lawphil.net/statutes/repacts/ra2020/ra_11511_2020.html

### Other Supporting / Foundational Studies (Pre-2021)

Kaewmanee, T., Benjakul, S., & Visessanguan, W. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of duck egg. *Journal of the Science of Food and Agriculture*, *89*(4), 625–633. https://doi.org/10.1002/jsfa.3492
