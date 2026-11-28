
**FINANCIAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*


---

This document provides a comprehensive financial feasibility study and economic appraisal for **Eggsfert**, an IoT-based smart reactor designed to convert waste chicken eggshells and cane vinegar into liquid calcium fertilizer with automated concentration measurement.

The analysis serves a dual purpose:

**1. Research-Phase Feasibility (Ledger 1):** To evaluate whether the student research team has sufficient secured funding to construct, calibrate, and validate a fully functional prototype reactor without external financial dependency.

**2. Deployed Unit Feasibility (Ledger 2):** To perform a rigorous 5-year investment appraisal evaluating whether operating a deployed Eggsfert reactor delivers a viable financial return, cost savings, and payback period for a community or barangay unit.

---

**Executive Summary**

- **Affordability & Funding (Research Phase):** The total research project cost is **₱28,641.50**, with a net cash requirement of **₱26,141.50** after accounting for ₱2,500.00 in in-kind glassware loans. Against **₱28,000.00** in secured funding (₱25,000.00 group contribution + ₱3,000.00 barangay grant), the research phase leaves a positive cash headroom of **₱1,858.50**, confirming full financial feasibility.
- **Production & Unit Economics:** Each 5.0 L batch (4.0 L working volume) utilizes 134.2 g of dry waste eggshell and 4.0 L of cane vinegar, yielding **51.06 g of bio-available calcium** (\~2,000 L of ready-to-use spray at 1:500 field dilution). Variable cost per batch is **₱283.10** (₱141.54 cash cost, excluding imputed labor), delivering ready-to-use spray at just **₱0.07 per liter**.
- **Commercial Cost Advantage:** On a fully loaded 5-year Total Cost of Ownership (TCO) basis (including capital, maintenance, consumables, and cloud backend), Eggsfert is designed to deliver soluble calcium at **₱11.28 per gram**, representing a 65% lower cost than the ₱32.00/g undiscounted retail comparator like NutriHydro NH Bio CalBor Supreme.
- **Investment Appraisal (Base Case - Deployed Unit):** Operating 24 batches per year yields a 5-year Net Present Value (NPV) of **₱34,099.59** (at a 10% discount rate), a five-year Benefit-Cost Ratio (BCR) of **1.70** (undiscounted gross benefit over 5-year TCO; **1.62** on a 10% discounted PV_B/PV_C basis), an Internal Rate of Return (IRR) of **98%**, and a rapid payback period of **11.8 months** on an initial CAPEX of ₱12,088.00.
- **Scale-Up Potential:** Under an illustrative 6-unit shared backend model, annual fixed backend costs per unit drop from ₱4,464.48 to ₱1,994.08, improving payback to **9.8 months** and BCR to **2.07** (**1.95** on a 10% discounted PV_B/PV_C basis).

**1.  The two questions this study answers**

The study is deliberately built on two separate ledgers, because affordability and return are different tests applied to different entities. Conflating them is what produced the incoherent appraisal in the superseded draft.

|  | **Ledger 1 — Research phase** | **Ledger 2 — Deployed unit** |
| --- | --- | --- |
| **Question** | Can the team afford to build and validate one reactor? | Does a reactor repay a barangay that operates it? |
| **Entity** | The student research team | A barangay |
| **Test** | Cost against secured funding | Five-year investment appraisal at 10% |
| **Headline** | **₱28,641.50 gross / ₱26,141.50 net cash** | **CAPEX ₱12,088.00, payback 11.8 months** |
| **Verdict** | **Affordable, ₱1,858.50 headroom** | **Viable, NPV ₱34,099.59, BCR 1.70** |

**2.  Research-phase cost and funding**

Total project cost ₱28,641.50; net cash requirement ₱26,141.50 against ₱28,000.00 already secured. No external funding is required.


*Figure 1. Research-phase cost build-up. A7 contingency is 10% of the ₱23,765.00 net base. In-kind glassware reduces cash outlay but not total project cost. Full study, Section 2.7.*

| **Line** | **Item** | **Amount (₱)** | **Note** |
| :---: | --- | ---: | --- |
| A1 | Reactor hardware — the replicable unit | 9,746.00 | ESP32-S3-N16R8 branch, 20 line items |
| A2 | Metrological calibration | 2,342.00 | pH meter and weighing, DOST-ITDI rates |
| A3 | Analytical validation | 7,150.00 | AAS withdrawn; EDTA titration respecified |
| A4 | Agronomic pot trial | 2,470.00 | One crop, replicated, with controls |
| A5 | Reaction feedstock, 35 batches | 4,557.00 | 30 paired validation + 5 commissioning |
| A6 | Software, cloud and publishing | 0.00 | Free tiers during the research phase |
|  | **Subtotal** | **26,265.00** |  |
|  | Less in-kind glassware | (2,500.00) | Department loan, not a cash cost |
| A7 | Contingency, 10% of net base | 2,376.50 | 10% of ₱23,765.00; first call: ₱1,242.50 feedstock collection kit (₱1,134.00 uncommitted) |
|  | **TOTAL PROJECT COST** | **28,641.50** |  |
|  | **NET CASH REQUIREMENT** | **26,141.50** |  |
|  | Funding: group ₱25,000 + barangay ₱3,000 | 28,000.00 | Secured |
|  | **Headroom** | **1,858.50** | Unallocated cash buffer above the ₱26,141.50 net cash requirement |

**3.  Physical basis of one batch**

Every benefit figure in the study descends from this one table.

| **Parameter** | **Value adopted** | **Basis** |
| --- | --- | --- |
| **Vessel and working volume** | 5.0 L vessel, 4.0 L working | 20% freeboard for foaming |
| **Feedstock** | 134.2 g dry waste chicken eggshell | Gallus gallus domesticus, white or brown, \~22.2 eggs at 57.5 g, 10.5% shell fraction |
| **Eggshell purity** | 95% CaCO₃ | Design value at the top of the \~94% characterised by Kalaycı et al. (2025) |
| **Extractant** | 4.0 L cane vinegar, 4.5% w/v acetic acid | Within the 4.0–5.0% retail band titrated by Rahouma (2025); sufficient per Silva et al. (2026) |
| **Conversion at equilibrium** | 85% of 4.0 L acid capacity | Between the 76% isolated yield observed by Menglieva et al. (2024) and stoichiometric completion; corresponds to ~100% conversion of the 134.2 g shell charge at 95% purity (limiting-reagent basis) |
| **Batch duration** | \~24 to 29 hours, ambient | Silva et al. (2026) report \~29 h for a stirred open system |
| **Calcium yielded** | **51.06 g per batch** | 12.76 g Ca per litre of concentrate |
| **Ready-to-use spray** | 2,000 L per batch | At the 1:500 field dilution |
| **Batches per year, deployed** | 24 | Two per month, base case |
| **Calcium per year** | **1,225.33 g** | Computed from the unrounded 51.0552 g |

**Feedstock scope and multi-species economic sensitivity:** Primary empirically validated feedstock is waste chicken eggshell (*Gallus gallus domesticus*) within the 35-batch Ledger 1 budget (₱1,858.50 headroom cannot absorb additional 30-batch validation campaigns for other species). Supplementary architecturally supported profiles (`EV09`) cover clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells (Kalbarczyk et al., 2022; Zhang et al., 2022): under Ledger 2 five-year DCF (10%, 24 batches/yr, Year-3 ₱420 solenoid), clean quail (`88–94%` CaCO3) returns NPV ₱27,522–₱33,155 (payback 12.1–13.8 months) and clean unsalted duck (`75–91%` CaCO3 sensitivity reflecting inter-breed variation corroborated by earlier assays in Ajayan et al., 2020, `+₱20/batch` runtime/wash proxy) returns NPV ₱13,500–₱32,274 (payback 12.3–21.2 months). Strictly excluded from scope: salted duck eggs (*itlog na maalat*, Mopera et al., 2021; Li et al., 2022), pidan, tissue-contaminated *balut* shells, bone, clam and oyster shell; glacial, synthetic, industrial and flavoured vinegars. The concentrated-acid case at 19.5% w/v appears in Section 3 of the full study as an economic sensitivity only and is expressly not adopted. Analytical validation under A3 uses calcium-selective Patton-Reeder indicator (calconcarboxylic acid, CAS 3737-95-9) rather than Eriochrome Black T.


**4.  Unit economics**

Variable cost is ₱283.10 per batch, of which only ₱141.54 is cash. A litre of ready-to-use spray costs about seven centavos in cash.

| **Cost element** | **Amount (₱)** | **Basis** |
| --- | ---: | --- |
| Cane vinegar, 4 L @ ₱32.55/L | 130.20 | 19 L carboy at ₱618.48, verified |
| Waste eggshell, 134.2 g | 0.00 | Donated food-service waste |
| Electricity, 0.0083 kWh | 0.12 | Meralco August 2026 rate (active motor/pump/valve duty; continuous controller standby is <₱1.50/batch and immaterial to NPV) |
| pH probe amortisation | 11.21 | ₱1,681 over 150 batches |
| Operator attendance, 1.0 h | 94.38 | Wage Order NCR-27 |
| Feedstock collection and prep, 0.5 h | 47.19 | Wage Order NCR-27 |
| **Total variable cost per batch** | **283.10** |  |
| of which cash cost | 141.54 | Excluding imputed labour |
| **Unit of output** | **Full cost** | **Cash cost only** |
| Per batch | ₱283.10 | ₱141.54 |
| Per litre of concentrate | ₱70.77 | ₱35.39 |
| Per gram of calcium | ₱5.55 | ₱2.77 |
| Per litre of ready-to-use spray at 1:500 | ₱0.1415 | ₱0.0708 |
| Per litre of ready-to-use spray at 1:1000 | ₱0.0708 | ₱0.0354 |

Against the only comparable Philippine product, Eggsfert is designed to deliver soluble calcium at about a third of the price even on a fully loaded five-year basis.


*Figure 2. Cost per gram of calcium delivered. Comparator is NutriHydro NH Bio CalBor Supreme at ₱960/L and 3.0% chelated calcium, equal to ₱32.00/g, adjusted to ₱19.20/g at the 60% value-retention factor applied in the base case. Full study, Sections 4.3 and 4.4.*



**5.  Investment appraisal of a deployed unit**

Base case: payback 11.8 months, five-year NPV ₱34,099.59, BCR 1.70, IRR 98%. The conservative case does not repay, and the study says so.

| **Measure** | **Conservative** | **Base** | **Optimistic** |
| --- | ---: | ---: | ---: |
| Batches per year | 12 | 24 | 48 |
| Value retention | 40% | 60% | 80% |
| Implied value of output | ₱12.80/g | ₱19.20/g | ₱25.60/g |
| Capacity utilisation | 5% | 10% | 20% |
| Calcium produced per year | 613 g | 1,225 g | 2,451 g |
| Gross annual benefit | ₱7,842.08 | ₱23,526.24 | ₱62,736.63 |
| Total annual OPEX | ₱7,861.65 | ₱11,258.82 | ₱18,053.17 |
| **Net annual benefit** | **−₱19.57** | **₱12,267.41** | **₱44,683.46** |
| Payback period | not achieved | **11.8 months** | 3.2 months |
| NPV at 10% over 5 years | −₱12,477.75 | **₱34,099.59** | ₱156,981.93 |
| IRR | negative | **98%** | 369% |
| Benefit-cost ratio (5-yr undiscounted / 10% discounted) | 0.74 / 0.70 | **1.70 / 1.62** | 3.03 / 2.94 |


*Figure 3. Five-year net present value by scenario, CAPEX ₱12,088.00 in year 0, 10% discount rate. Undiscounted BCR is computed consistently across all scenarios as `5 × Gross Annual Benefit / 5-Year TCO` using integer pH-probe replacements (1 probe = ₱1,681 for Conservative ₱52,824.85 TCO and Base ₱69,138.33 TCO; 2 probes = ₱3,362 for Optimistic ₱103,446.25 TCO; 1 probe for six-unit ₱56,786.33 TCO per unit, giving 2.07). Standard 10%-discounted `PV_B / PV_C` ratios (0.70 Conservative; 1.62 Base; 2.94 Optimistic; 1.95 six-unit) are shown alongside for full transparency. Full study, Section 6.*

**Where the case breaks**

| **Switching value** | **Threshold** | **Base case** | **Margin** |
| --- | ---: | ---: | --- |
| Value of calcium delivered | ₱11.86 per gram | ₱19.20 per gram | 38% of value can be lost |
| Value retention factor | 37.1% | 60% | 22.9 points |
| Throughput | 11.1 batches per year | 24 batches per year | 54% of volume can be lost |
| Break-even volume | 6.4 batches per year | 24 batches per year | — |

*Capital tested against labour displacement alone, ignoring all fertilizer value, still repays in 32.0 months. Full study, Sections 7 and 8.*

**Five-year total cost of ownership**

| **Component** | **Five-year cost (₱)** | **Share** |
| --- | ---: | ---: |
| Capital: reactor and calibration | 12,088.00 | 17.5% |
| Vinegar, 120 batches | 15,624.76 | 22.6% |
| Electricity | 14.67 | 0.02% |
| pH probe replacement | 1,681.00 | 2.4% |
| Solenoid valve replacement, year 3 | 420.00 | 0.6% |
| Consumables: buffers, tubing, vessel, incidentals | 7,500.00 | 10.8% |
| Cloud hosting, standalone unit | 14,822.40 | 21.4% |
| Operator and collection labour, imputed | 16,987.50 | 24.6% |
| **TOTAL FIVE-YEAR COST OF OWNERSHIP** | **69,138.33** | **100%** |
| **Per gram of calcium (6,127 g)** | **₱11.28** |  |

*Fully loaded, including capital, one full pH-probe replacement (accounting for the ₱336.20 lump-sum difference vs. 120 amortized batch allocations in `CAPEX + 5 × OPEX + ₱420 = ₱68,802.10`), Year-3 solenoid replacement, imputed labour at the statutory minimum wage, and a dedicated cloud backend a multi-unit deployment would share. Still 65% below the ₱32.00 per gram low-end retail price of the comparator.*


**6.  Economics under replication**

**Scope statement, stated before the numbers**

This study builds ONE reactor. One unit, 35 batches, one pot trial. The six-unit configuration below is an illustrative scale-up scenario in the economic appraisal only. It is modelled to establish whether the design’s unit economics improve under replication, and it is neither constructed, procured nor deployed within the scope of this study.



Replication improves every metric, because the backend cost is shared rather than duplicated — fixed cost per unit falls from ₱4,464.48 to ₱1,994.08 per year.


*Figure 4. One unit against a modelled six-unit configuration (illustrative scale-up scenario; not constructed in this study). Six-unit CAPEX ₱72,528.00, NPV ₱260,786.13, ₱43,464.35 per unit. Full study, Section 8.*

**7.  What this study does not claim**

·   No agronomic yield benefit is monetised in the base case. Objective 7 will measure agronomic effect; the appraisal does not spend it in advance.

·   No claim that the product is cheaper than all commercial calcium sources. Section 4.4 of the full study shows plainly where it is not.

·   No claim of material financial benefit from waste diversion. At a ₱400/tonne (₱0.40/kg) municipal tipping fee, diverting 3.22 kg/yr per unit yields roughly ₱1.29 per year for one unit and ₱7.73 per year for the modelled six-unit configuration (19.32 kg/yr); even at an illustrative ₱20.00/kg upper-bound sensitivity, diversion would equal only ₱64.40 per year per unit (₱386.40 per year for six units). The diversion argument therefore rests on RA 9003 and MMDA Regulation 99-004 compliance rather than on cash.

·   No claim that software and cloud are free in perpetuity. They are ₱0 during the research phase on free tiers, and ₱2,964.48 per year for a deployed backend.

**References (Primary Supporting Studies, 2021–2026)**

*Note: References below include primary 2021–2026 studies cited directly in this panel edition as well as supporting references from the corresponding full Financial Feasibility Study.*


British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In British Pharmacopoeia 2025. Medicines and Healthcare products Regulatory Agency.

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. Scientific Reports, 15(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. Materials, 15(3), Article 934. https://doi.org/10.3390/ma15030934

Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. Plants, 12(8), Article 1640. https://doi.org/10.3390/plants12081640

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (Solanum lycopersicum L.). International Journal of Biosciences, 27(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. Foods, 11(19), Article 2949. https://doi.org/10.3390/foods11192949

Memar, K. F., & Manteghian, M. (2024). Synthesis of calcium acetate nanoparticles in the reaction of acetic acid with calcite. Chemical Process Design, 3(2). https://cpd.usb.ac.ir/article_8752.html

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. BIO Web of Conferences, 82, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Mopera, L. E., Saludo, P. M., Flores, F. P., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (Anas platyrhynchos L.) eggs. Food Research, 5(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Prokudina, N. A., & Gabisov, A. S. (2024). Peculiarities of calcite interaction with carboxylic acids. Fine Chemical Engineering, 5(1). https://doi.org/10.37256/fce.5120244171

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. Alqalam Journal of Medical and Applied Sciences, 8(2), 576–580. https://doi.org/10.54361/ajmas.258207

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. Sustainability, 18(3), Article 1448. https://doi.org/10.3390/su18031448

Wegner, M., Kokoszyński, D., & Piwczyński, D. (2026). Quality parameters of table eggs depending on genotype and age in selected laying hens. Animal Science Papers and Reports. https://doi.org/10.2478/aspr-2026-0008

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. Horticulturae, 11(8), Article 986. https://doi.org/10.3390/horticulturae11080986

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. Poultry Science, 101(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

**Other Supporting Studies (Pre-2021)**

Ajayan, N., Shahanamol, K. P., Arun, A. U., & Soman, S. (2020). Quantitative variation in calcium carbonate content in shell of different chicken and duck varieties. Advances in Zoology and Botany, 8(1), 1–5. https://doi.org/10.13189/azb.2020.080101


