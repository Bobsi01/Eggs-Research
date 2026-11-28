
**COST-BENEFIT ANALYSIS**


**Project Name:** Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement

**Prepared By:** Eggsfert

**Date:** September 17, 2026


**1. Executive Summary**

This Cost-Benefit Analysis evaluates the costs and benefits of Eggsfert, an IoT-based reactor that converts waste eggshells into a water-soluble liquid calcium fertilizer while measuring the concentration of the product as it is produced. It covers the hardware, metrological calibration, analytical validation, agronomic trial and reaction feedstock required to build and prove the prototype, and it separately appraises the economics of a unit placed in service afterwards.

The analysis is deliberately built on **two separate ledgers**, because the project spends money for two different reasons and mixing them produces a misleading result. **Ledger 1** is the research phase: what it costs to build the prototype and satisfy the research objectives, including laboratory validation and a pot trial that exist only to prove the science. **Ledger 2** is the deployed unit: what a barangay would actually pay for a working reactor, and what that reactor returns each year. Charging the thesis validation programme to a barangay as though it were a purchase price overstates what the system costs to own and understates what it returns.

**Ledger 1 — research phase.** Total project cost is **₱28,641.50**, of which **₱26,141.50** is a net cash requirement after the ₱2,500.00 of laboratory glassware provided in kind by the university chemistry laboratory. Against secured funding of ₱28,000 — ₱25,000 contributed by the research group and a ₱3,000 barangay counterpart — the project closes with **₱1,858.50 of headroom** and requires no external financing. The return on Ledger 1 is not cash: it is a working reactor, a validated soft-sensor model and a published dataset.

**Ledger 2 — deployed unit.** Replicable unit capital cost is **₱12,088.00**, being the reactor hardware and its calibration. Operated at the base case of 24 batches a year, a unit displaces **₱23,526.24** of commercial chelated-calcium foliar fertilizer annually against **₱11,258.82** of operating cost, a net annual benefit of **₱12,267.41**. On the five-year appraisal carried in the Financial Feasibility Study this returns a payback of **11.8 months**, a net present value of **₱34,099.59** at a 10 per cent discount rate, a five-year benefit-cost ratio of **1.70** (undiscounted gross benefit over five-year TCO; **1.62** on a 10 per cent discounted PV_B/PV_C basis) and an internal rate of return of **98 per cent**. The unit breaks even on operating account at **6.4 batches a year**, roughly a quarter of the base case.

The project is therefore recommended to proceed. The margin is genuine rather than marginal: the analysis would still return a positive net present value if the fertilizer were valued at only 37.1 per cent of its commercial equivalent, or if the unit ran only 11.1 batches a year. Both switching values are reported in Section 8 so that the panel can judge the distance to failure rather than take the base case on trust.

**2. Objectives**


This Cost-Benefit Analysis aims to determine whether the benefits of building and deploying Eggsfert justify its cost. The specific objectives are:


●     To state the full cost of the research phase on the same ledger used by the Financial Feasibility Study and by Chapters 1 to 3, and to reconcile that ledger against the figure published in the approved proposal.

●     To state separately the capital and operating cost of a deployed unit, so that the cost of proving the science is not mistaken for the cost of owning the system.

●     To value the output of the reactor against a named, price-verified commercial comparator rather than an unattributed market average.

●     To value the labour displaced by automating a reaction that otherwise requires repeated manual inspection over roughly twenty-nine hours.

●     To express the appraisal in discounted terms over a five-year horizon, and to report payback, net present value, benefit-cost ratio and internal rate of return.

●     To identify the switching values at which the investment case fails, so that the robustness of the recommendation can be judged directly.

●     To establish the return on investment for the funding entity and for the end-user, distinguishing benefits that are cash from benefits that are regulatory or social.

●     To record every change from the previous draft of this analysis, with its source.


**3. Basis, Scope and Conventions**


**3.1 Why the analysis uses two ledgers**


The previous draft of this document named the barangay as the funding entity and then charged it for atomic absorption spectroscopy, a tomato pot trial and titration reagents. Those costs are incurred to satisfy Objective 4 of the research; they are not part of the price of a reactor. Presenting them as one investment produced a benefit-cost ratio close to unity and invited the conclusion that the system was barely worth building. Separating them shows the true position: the research phase is a fully funded, non-recurring cost, and the deployed unit is a strong investment on its own account.


|  | **Ledger 1 — Research phase** | **Ledger 2 — Deployed unit** |
| --- | --- | --- |
| **Question answered** | What does it cost to build and prove the prototype? | What does a barangay pay, and what does it get back? |
| **Who pays** | Research group ₱25,000 and barangay counterpart ₱3,000 | Barangay or adopting institution |
| **Cost** | ₱28,641.50 total; ₱26,141.50 net cash | ₱12,088.00 capital; ₱11,258.82 a year to operate |
| **Includes** | Hardware, calibration, analytical validation, pot trial, feedstock, contingency | Hardware and calibration only |
| **Excludes** | Nothing — this is the full audited cost | All one-off research validation and trial costs |
| **Return** | A working reactor, a validated model and a published dataset | ₱12,267.41 net a year; payback 11.8 months |
| **Horizon** | Single non-recurring programme | Five years, discounted at 10 per cent |


**3.2 Physical basis of one batch**

Every benefit figure in this analysis descends from the design case adopted in the Financial Feasibility Study. It is recorded here in full because the previous draft used a batch roughly thirty-seven times larger, which made its benefit table irreconcilable with the reactor actually being built and with the feedstock collection scheme designed for it.




| **Parameter** | **Value** | **Basis** |
| --- | --- | --- |
| **Vessel** | 5 L | Working volume 4.0 L with 20 per cent freeboard |
| **Extractant** | 4.5 per cent w/v commercial cane vinegar (Suka ng Tubo) | Food-grade, locally retailed, within the 4.0 to 5.0 per cent w/v range confirmed by Rahouma (2025) and sufficient for the conversion per Silva et al. (2026). Glacial, synthetic, industrial and flavoured vinegars are outside scope. |
| **Eggshell charged per batch** | 134.2 g dry waste chicken eggshell (primary baseline) | Gallus gallus domesticus, white or brown varieties treated identically; about 22.2 eggs at 57.5 g with a 10.5 per cent shell fraction. Clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells are architecturally supported as supplementary profiles in the Server and IoT algorithms (`EV09`), subject to breed-dependent purity (`75-94%` CaCO3) and mass adjustment (e.g., `140.1 g` at `91%` purity to match the baseline Ca bound). Salted duck eggs (*itlog na maalat*), pidan, tissue-contaminated *balut* shells, and non-eggshell carbonates (bone, clam, oyster shell) are strictly excluded. |
| **Eggshell purity** | 95 per cent calcium carbonate (chicken baseline) | Assumption A4 of the Financial Feasibility study, adopted at the top of the range characterised by Kalaycı et al. (2025), who report approximately 94 per cent calcium carbonate alongside about 1 per cent magnesium carbonate, 1 per cent calcium phosphate and 4 per cent organic matter. Comparative poultry studies confirm inter-species shell differences across chicken, quail, and duck (Kalbarczyk et al., 2022; Zhang et al., 2022; corroborated by earlier breed-range assays spanning 75 to 91 per cent in duck shells by Ajayan et al., 2020), requiring lot-specific assay rather than a universal purity default. |
| **Acid conversion** | 85 per cent of 4.0 L acid capacity | Assumption A3 (`0.85 × 60.0649 g = 51.0552 g Ca`), positioned between the 76 per cent isolated quail-shell calcium acetate yield observed by Menglieva et al. (2024) and stoichiometric completion, and corresponding to ~100 per cent stoichiometric conversion of the `134.2 g` shell charge at 95 per cent purity (`51.0515 g Ca`, leaving `27.01 g` residual acetic acid). Shell conversion (`X_B`) and acid conversion (`X_A`) are tracked separately on the limiting-reagent basis so conversion is not double-counted. |
| **Elemental calcium yielded** | 51.06 g per batch | Design case |
| **Concentrate strength** | 12.76 g Ca per litre | 51.06 g in 4.0 L |
| **Ready-to-use spray per batch** | 2,000 L | At the 1:500 field dilution |
| **Batches per year, deployed** | 24 | Two per month, base case |
| **Eggshell consumed per year** | 3.22 kg | 134.2 g times 24 batches |
| **Calcium produced per year** | 1,225.33 g | 51.06 g times 24 batches |


*Per-batch calcium is printed as 51.06 g for legibility; annual totals are computed from the unrounded value of 51.0552 g, which is why 51.06 × 24 does not reproduce 1,225.33 g exactly.*


**3.3 Valuation conventions**




| **Convention** | **Value adopted** |
| --- | --- |
| **Appraisal horizon** | Five years for the deployed unit |
| **Discount rate** | 10 per cent, the rate conventionally applied to Philippine public-sector projects; 8 and 15 per cent also tested |
| **Periodic replacement** | A solenoid valve replacement of ₱420.00 is charged in year 3; the pH electrode is amortised inside the variable cost over a 150-batch life |
| **Price base** | Philippine peso, Metro Manila retail, verified August 2026 |
| **Labour rate** | ₱755.00 per day, equal to ₱94.38 per hour, under Wage Order No. NCR-27 effective 25 July 2026, non-agriculture |
| **Value retention on output** | 60 per cent base case; 40 per cent conservative; 80 per cent optimistic |
| **Feedstock cost** | ₱0.00 — waste eggshell is obtained without payment under the take-back partnership; the cost of collecting it is charged as labour |
| **Software and licensing** | ₱0.00 in the research phase; the deployed unit carries a backend allowance inside its annual fixed cost |


**3.4 Reconciliation with the approved proposal**

The approved proposal published a cost of ₱16,917. That figure omitted whole categories of expenditure and resolved several ranges at their lower bound. A full audit raised it; a deliberate re-scope then brought it back down. Both steps are shown so that the movement is auditable rather than unexplained.




| **Stage** | **Amount** | **What happened** |
| --- | --- | --- |
| **As published in the proposal** | ₱16,917.00 | Omitted calibration, feedstock, contingency and several consumables |
| **Locked total project cost** | **₱28,641.50** | **The figure carried by this analysis, the Financial Feasibility Study and Chapters 1 to 3** |


All thirty paired validation batches required by Objective 4 survive the re-scope. Nothing that the research claim depends on was removed.

**Summary of revisions from the superseded CBA draft (fulfilling Objective 8):**

| **Element** | **Superseded Draft** | **Adopted Revision** | **Source / Basis** |
| --- | --- | --- | --- |
| Appraisal structure | Single mixed ledger charging research validation to barangay | Two separate ledgers (Ledger 1 research vs. Ledger 2 deployed unit) | Section 3.1; Financial Feasibility Section 1 |
| Research phase cost | ₱16,917.00 (omitted calibration, feedstock, contingency) | ₱28,641.50 gross / ₱26,141.50 net cash (₱28,000.00 secured; ₱1,858.50 headroom) | Section 4.1; Financial Feasibility Table 2.7 |
| Batch scale | ~37× larger hypothetical batch | 4.0 L working volume (5.0 L vessel), 134.2 g shell, 51.06 g Ca/batch | Section 3.2; Financial Feasibility Section 3 |
| Output valuation | Unattributed ₱1,307/kg | NutriHydro NH Bio CalBor Supreme (₱32.00/g Ca) × 60% VR = ₱19.20/g Ca | Section 6.1; verified August 2026 retail |
| Analytical reference & species scope | AAS baseline / EBT indicator / chicken-only | EDTA with Patton-Reeder (CAS 3737-95-9); clean quail/duck gated under `EV09` | Sections 4.1 & 9.2; `05c` cross-examination |
| BCR presentation | Single unlabelled ratio | Both undiscounted 5-yr gross/TCO (1.70 base; 2.07 6-unit) and 10% discounted PV_B/PV_C (1.62 base; 1.95 6-unit) | Sections 7.2 & 7.3; Financial Feasibility Section 5 |


**4. Ledger 1 — Cost of the Research Phase**


**4.1 Cost schedule**



| **Line** | **Content** | **Amount** |
| --- | --- | --- |
| **A1 Reactor hardware** | Twenty line items on the SingleNode ESP32-S3-N16R8 branch, including the ESP32-S3-N16R8 integrated controller and display board, load cell and HX711, pH electrode read through an ADS1115, actuators behind a PCF8574, LM2596 supply, crusher, pump, solenoid valve, vessel, frame and wiring | ₱9,746.00 |
| **A2 Metrological calibration** | Certified calibration masses and pH buffer standards for the load cell and pH channel | ₱2,342.00 |
| **A3 Analytical validation** | EDTA complexometric titration with calcium-selective Patton-Reeder indicator (calconcarboxylic acid, CAS 3737-95-9, at pH ≥ 12, superseding Eriochrome Black T which measures total Ca + Mg hardness), sodium hydroxide, calcium carbonate standard, distilled water, filter paper and glassware | ₱7,150.00 |
| **A4 Agronomic pot trial** | Tomato seed, planting bags, potting medium, positive control fertilizer, complete fertilizer and pest control | ₱2,470.00 |
| **A5 Reaction feedstock** | Cane vinegar for 35 batches at 4 L per batch, being 30 paired validation batches under Objective 4 plus 5 commissioning, blank-baseline and pilot runs; waste eggshell enters at zero cost | ₱4,557.00 |
| **A6 Software, cloud and publishing** | Open-source toolchain; all development and assembly performed by the researchers | ₱0.00 |
| **Subtotal** |  | **₱26,265.00** |
| **Less glassware provided in kind** | Burette, volumetric flasks, pipettes and Erlenmeyer flasks supplied by the university chemistry laboratory | (₱2,500.00) |
| **Net base** |  | **₱23,765.00** |
| **A7 Contingency** | 10 per cent of the net base of ₱23,765.00 | ₱2,376.50 |
| **TOTAL PROJECT COST** |  | **₱28,641.50** |
| **NET CASH REQUIREMENT** | **Total less the in-kind glassware** | **₱26,141.50** |


*Prices are verified Metro Manila retail as at August 2026.*


**4.2 Funding and headroom**



| **Source** | **Amount** |
| --- | ---: |
| **Research group contribution** | ₱25,000.00 |
| **Barangay counterpart** | ₱3,000.00 |
| **Total funding secured** | **₱28,000.00** |
| **Less net cash requirement** | (₱26,141.50) |
| **Headroom** | **₱1,858.50** |


No external financing, grant or loan is required at any point in the research phase.

**4.3 Contingency and its first call**

The ₱2,376.50 contingency has one committed drawdown. The feedstock take-back scheme requires a collection kit costing ₱1,242.50: four ten-litre food-grade pails, one twenty-litre transport pail, five labels, two drying trays, liners and a chain-of-custody logbook. No weighing scale is purchased, because the reactor load cell calibrated under A2 serves as the balance, and no oven is purchased, because drying uses sun exposure followed by an in-kind laboratory oven. After this call, **₱1,134.00 of contingency remains**, equal to 4.77 per cent of the net base. The total project cost is unchanged at ₱28,641.50.

**4.4 What Ledger 1 returns**

The research phase is not expected to return cash and is not appraised as though it should. Its return is a working reactor whose capital cost carries forward intact into Ledger 2, a soft-sensor concentration model validated against a reference titration across thirty paired batches, an agronomic result on a live crop, and a production dataset that no barangay in the study area currently possesses. The correct test for Ledger 1 is whether it is affordable and fully funded, and it is both.


**5. Ledger 2 — Cost of a Deployed Unit**


**5.1 Capital cost**



| **Component** | **Amount** |
| --- | --- |
| **A1 Reactor hardware** | ₱9,746.00 |
| **A2 Metrological calibration** | ₱2,342.00 |
| **Replicable unit capital cost** | **₱12,088.00** |

Nothing else in Ledger 1 recurs when a further unit is built. The analytical validation, the pot trial and the research feedstock are one-off costs of proving the method, not of reproducing the machine.


**5.2 Operating cost**

Variable cost per batch:



| **Component** | **Basis** | **Amount** |
| --- | --- | --- |
| **Cane vinegar** | 4.0 L at ₱32.55 per litre | ₱130.20 |
| **Waste eggshell** | 134.2 g, obtained free under the take-back partnership | ₱0.00 |
| **Electricity** | 0.0083 kWh (active motor/pump/valve duty; continuous controller standby is negligible at <₱1.50/batch and does not move NPV materially) | ₱0.12 |
| **pH electrode amortisation** | ₱1,681 over a 150-batch service life | ₱11.21 |
| **Operator attendance** | 1.0 h at ₱94.38 per hour | ₱94.38 |
| **Feedstock collection and preparation** | 0.5 h at ₱94.38 per hour | ₱47.19 |
| **Variable cost per batch** |  | **₱283.10** |
| **Of which cash** | Excludes the imputed labour of the operator and collector | ₱141.54 |


Annual fixed cost per unit:



| **Component** | **Amount** |
| --- | ---: |
| **Backend and data services** | ₱2,964.48 |
| **Consumables and maintenance allowance** | ₱1,500.00 |
| **Annual fixed cost** | **₱4,464.48** |
|  |  |
| **Annual operating cost at 24 batches** | **Amount** |
| **Variable, 24 batches at ₱283.10** | ₱6,794.34 |
| **Fixed** | ₱4,464.48 |
| **Total annual operating cost** | **₱11,258.82** |



**5.3 Five-year total cost of ownership**



| **Component** | **Basis** | **Amount** |
| --- | --- | --- |
| **Capital cost** | Year 0 | ₱12,088.00 |
| **Cane vinegar** | 120 batches over five years | ₱15,624.76 |
| **Electricity** | Five years | ₱14.67 |
| **pH electrode replacements** | Over a 150-batch service life | ₱1,681.00 |
| **Solenoid valve replacement** | Year 3 | ₱420.00 |
| **Consumables and maintenance allowance** | ₱1,500.00 a year | ₱7,500.00 |
| **Backend and data services** | Standalone unit, five years | ₱14,822.40 |
| **Labour** | Operator attendance and feedstock preparation, 120 batches | ₱16,987.50 |
| **Five-year total cost of ownership** |  | **₱69,138.33** |
| **Cost per gram of calcium** | **Over 6,127 g produced in five years** | **₱11.28** |

*Note: Five-year TCO (`₱69,138.33`) charges one full pH-electrode replacement (`₱1,681.00`), whereas `CAPEX + 5 × Annual OPEX + Year-3 solenoid` (`₱68,802.10`) reflects 120 amortized batch allocations (`₱1,344.80`, a `₱336.20` lump-sum timing difference).*


**5.4 Unit cost of output**



| **Measure** | **Value** | **Basis** |
| --- | --- | --- |
| **Cash cost per litre of ready-to-use spray** | ₱0.07 | ₱141.54 cash cost per batch over 2,000 L at 1:500 dilution |
| **Fully loaded cost per gram of calcium** | ₱11.28 | Five-year total cost of ownership over calcium produced |
| **Commercial cost per gram of calcium** | ₱32.00 | NutriHydro NH Bio CalBor Supreme, undiscounted retail |


The comparison that matters is the last line against the commercial price of the same nutrient. A gram of chelated calcium bought retail costs ₱32.00. Produced by Eggsfert on a fully loaded basis, including capital recovery, it costs ₱11.28.


**6. Benefit Analysis and Return on Investment**


**6.1 Basis of valuation**

The previous draft valued output at an unattributed price of ₱1,307 per kilogram. This revision values it against a named product whose price and calcium content were both verified, and then applies an explicit discount for the fact that a locally produced fertilizer is not a perfect substitute for a branded chelated formulation.


| **Comparator** | **Price and strength** | **Cost per gram of calcium** |
| --- | --- | --- |
| **NutriHydro NH Bio CalBor Supreme (adopted)** | ₱960 per litre at 3.0 per cent chelated calcium, the verified low end of a ₱960 to ₱1,200 range | **₱32.00** |
| **Calcium nitrate, water soluble (commercial bulk / garden repack)** | ₱12,000 to ₱22,000 per 50 kg commercial water-soluble grade (19 per cent calcium); ₱120 per 1 kg garden repack in Market Feasibility | ₱1.26 to ₱2.32 (₱0.63 repack) |
| **Commercial eggshell powder** | ₱475 per 2 kg at 37.5 per cent calcium | ₱0.63 |


The adopted comparator is the chelated foliar product, because that is what a gardener actually buys to correct blossom-end rot and it is the function Eggsfert output performs. A **60 per cent value retention factor** is then applied, recognising that the Eggsfert product is a calcium acetate solution rather than a chelate and carries no boron, no formulation package and no brand assurance. The effective valuation is therefore **₱19.20 per gram of calcium**. Retention of 40 and 80 per cent is tested in Section 8.


**6.2 Displaced fertilizer benefit**



| **Parameter** | **Value** | **Calculation** |
| --- | --- | --- |
| **Eggshell charged per batch** | 134.2 g | Design case, Section 3.2 |
| **Calcium yielded per batch** | 51.06 g | 85 per cent of 4.0 L acid capacity (~100 per cent conversion of 134.2 g shell at 95 per cent purity; limiting-reagent basis per Section 3.2) |
| **Batches per year** | 24 | Two per month |
| **Calcium produced per year** | 1,225.33 g | 51.06 g times 24 |
| **Commercial value of calcium** | ₱32.00 per g | NutriHydro NH Bio CalBor Supreme |
| **Value retention** | 60 per cent | Base case |
| **Effective value** | ₱19.20 per g | 60 per cent of ₱32.00 |
| **Annual displaced fertilizer benefit** | **₱23,526.24** | **1,225.33 g times ₱19.20** |


**6.3 Labour displacement benefit**

The reaction runs for roughly twenty-nine hours. Performed manually it requires about 3.0 hours of attendance per batch spread across repeated inspection, because the endpoint cannot be seen without testing for it. Eggsfert reduces this to 1.0 hour, because the reactor watches the reaction and reports the endpoint itself.




| **Parameter** | **Value** |
| --- | --- |
| **Manual attendance per batch** | 3.0 h, equal to ₱283.14 |
| **Eggsfert attendance per batch** | 1.0 h, equal to ₱94.38 |
| **Labour displaced per batch** | 2.0 h, equal to ₱188.76 |
| **Labour displaced per year at 24 batches** | **₱4,530.24** |


*This benefit is deliberately excluded from the net present value in Section 7, which is computed on displaced fertilizer alone. The appraisal is therefore conservative by roughly the amount shown here. The labour saving is instead reported on its own account in Section 8, where the capital cost is tested against labour displacement in isolation.*



**6.4 Return on investment for the barangay**


●     **Supply of a purchased input at no cost.** The barangay obtains fertilizer for the school and community gardening programmes that it would otherwise buy or go without. At the base case this is ₱23,526.24 of displaced purchase a year per unit.

●     **Compliance with solid waste legislation.** Segregating and recovering eggshell supports the resource recovery mandate of Republic Act No. 9003 and the segregation compliance regime of MMDA Regulation No. 99-004, under which compliance is a prerequisite for business permit renewal in Metro Manila. This is a regulatory benefit, and it is a real one.

●     **Verified production records.** The unit logs raw material consumed, batch yield and measured concentration, and presents them on the on-device interface and the companion mobile application. Barangays are assessed on environmental and agricultural performance but generally cannot evidence it. Eggsfert produces the evidence as a by-product of operating.

●     **Food security and household economy.** Correcting calcium deficiency reduces blossom-end rot in tomato and similar crops, raising marketable yield in the gardening programmes the fertilizer supplies.


**6.5 Return on investment for the gardener**


The gardener receives concentration-verified liquid calcium fertilizer at no cost, together with a dilution ratio matched to the measured strength of the batch rather than to a label assumption. One batch dilutes to 2,000 litres of ready-to-use spray. The commercial alternative for correcting blossom-end rot is a chelated foliar product at ₱960 per litre, which is the expenditure displaced. Because the concentration is measured rather than assumed, the dilution advice is specific to the batch, which removes the under-application and over-application that make unverified home remedies unreliable.


**6.6 Intangible benefits**




| **Benefit** | **Description** | **Impact** |
| --- | --- | --- |
| **Waste diversion** | Recovers a putrescible household and commercial waste stream that is otherwise landfilled | High |
| **Process consistency** | Automated monitoring holds extraction conditions steady between batches and removes operator judgement from the endpoint decision | High |
| **Measurement where there was none** | Provides a stated calcium concentration for a product class normally sold or shared without one | High |
| **Research value** | Generates paired soft-sensor and reference titration data on eggshell-derived calcium extraction | High |
| **Educational value** | Serves as a working teaching platform for reaction kinetics, instrumentation and embedded control | High |
| **Institutional capability** | Leaves the barangay with production records it can report to the city government, the Department of the Interior and Local Government and the Department of Environment and Natural Resources | Medium to high |
| **Replication potential** | Establishes a unit cost and an operating envelope for further units and for the planned expansion barangay | Medium to high |


**7. Cost-Benefit Comparison**


**7.1 Ledger 1 — the affordability test**



| **Test** | **Result** |
| --- | --- |
| **Total project cost** | ₱28,641.50 |
| **Net cash requirement** | ₱26,141.50 |
| **Funding secured** | ₱28,000.00 |
| **Headroom** | **₱1,858.50** |
| **External financing required** | None |
| **Verdict** | Affordable and fully funded |


**7.2 Ledger 2 — the investment test**

The deployed unit is appraised over five years at a 10 per cent discount rate. The figures below are those carried in the Financial Feasibility Study and are reproduced here unchanged so that the two documents cannot diverge.



| **Measure** | **Base case** | **Reading** |
| --- | --- | --- |
| **Capital cost** | ₱12,088.00 | Hardware and calibration |
| **Annual gross benefit** | ₱23,526.24 | Displaced fertilizer only |
| **Annual operating cost** | ₱11,258.82 | Fixed plus variable at 24 batches |
| **Annual net benefit** | **₱12,267.41** |  |
| **Payback period** | **11.8 months** | Under one year |
| **Net present value, five years** | **₱34,099.59** | Positive |
| **Benefit-cost ratio** | **1.70** (1.62 discounted at 10%) | Comfortably above unity (undiscounted 5-yr gross/TCO = 1.70; 10% discounted PV_B/PV_C = 1.62) |
| **Internal rate of return** | **98 per cent** | Far above the 10 per cent discount rate |
| **Operating break-even** | **6.4 batches a year** | About a quarter of the base case; contains no capital term |


**7.3 The six-unit cluster**

A single reactor is the research configuration. The realistic procurement unit for a barangay is a cluster, which shares one backend across several reactors and reduces fixed cost per unit from ₱4,464.48 to ₱1,994.08 a year.



| **Measure** | **Single unit** | **Cluster of six** |
| --- | --- | --- |
| **Capital cost** | ₱12,088.00 | ₱72,528.00 |
| **Annual fixed cost per unit** | ₱4,464.48 | ₱1,994.08 |
| **Payback period** | 11.8 months | 9.8 months |
| **Net present value, five years** | ₱34,099.59 | ₱260,786.13, or ₱43,464.35 per unit |
| **Benefit-cost ratio** | 1.70 (1.62 discounted) | 2.07 (1.95 discounted) |


**8. Sensitivity, Switching Values and Risk**


**8.1 Scenario analysis**

The two variables that actually govern the result are how heavily the output is discounted against its commercial equivalent, and how often the unit is run. Both are varied together.



| **Scenario** | **Batches per year** | **Value retention** | **Net present value** |
| --- | --- | --- | --- |
| **Conservative** | 12 | 40 per cent | (₱12,477.75) |
| **Base case** | **24** | **60 per cent** | **₱34,099.59** |
| **Optimistic** | 48 | 80 per cent | ₱156,981.93 |


The optimistic case pays back in 3.2 months. The conservative case does not pay back within five years, and this is stated plainly rather than buried: a unit run once a month whose output is valued at only 40 per cent of the commercial equivalent does not recover its capital. The conservative case is a genuine failure mode, and Section 8.2 identifies exactly where the boundary lies.


**8.2 Switching values**

A switching value is the point at which the investment case turns from positive to negative. These are the two that matter.



| **Variable** | **Base case** | **Switching value** | **Margin** |
| --- | --- | --- | --- |
| **Value of calcium** | ₱19.20 per g, 60 per cent retention | ₱11.86 per g, 37.1 per cent retention | Output may be worth 38 per cent less than assumed before the case fails |
| **Utilisation** | 24 batches a year | 11.1 batches a year | Throughput may fall by 54 per cent before the case fails |

Both margins are wide. The break-even on operating account is lower still at 6.4 batches a year, because it carries no capital recovery term; below that figure a unit does not cover even its own running costs.


**8.3 Capital tested against labour alone**

As a final check, the capital cost can be tested against the labour it displaces, ignoring the fertilizer entirely. At 24 batches a year the unit displaces ₱4,530.24 of labour, which recovers the ₱12,088.00 capital cost in **32.0 months**. The system therefore pays for itself on labour displacement alone inside three years, before any value is attributed to the fertilizer it produces.


**8.4 Risk matrix**



| **Risk** | **Effect if it occurs** | **Mitigation** |
| --- | --- | --- |
| **Hardware price movement or component discontinuation** | Capital cost rise | ESP32-S3-N16R8 controller board sourced from multiple suppliers; ₱1,134.00 of contingency remains uncommitted |
| **Conversion below the 85 per cent assumption** | Calcium per batch falls and the benefit falls in direct proportion | Benefit scales linearly with yield, so the switching value applies equally here: output may fall to 37.1 per cent of the assumed value before the case fails. Extraction parameters are optimised during the commissioning runs funded under A5 |
| **Utilisation below plan** | Fixed cost is spread over fewer batches | Operating break-even is 6.4 batches a year; the anchor school canteen partnership supplies feedstock continuously |
| **Feedstock interruption** | Batches cannot be run | Four-tier take-back partnership with a school canteen anchor; dried shell is shelf-stable for 12 to 24 months, decoupling collection from batch timing |
| **Sensor drift or electrode failure** | Concentration estimates lose accuracy | pH electrode amortised over a 150-batch life and budgeted as a consumable; calibration masses and buffers funded under A2 |
| **Titration disputed by the panel** | Objective 4 validation is questioned | Atomic absorption spectroscopy remains available as an optional independent cross-check at ₱1,950 for three samples at the verified UPLB CAFS-IPB per-sample rate (note: Table 3.4.1 in Chapter 3 retains the earlier ₱4,750 bundled proposal quote); funding ₱1,950 draws ₱1,134.00 from uncommitted contingency plus ₱816.00 from the ₱1,858.50 cash headroom |
| **Inconclusive agronomic result** | The plant trial does not demonstrate an effect | Trial is one of seven specific objectives (Objective 7); the concentration measurement claim, which is the core contribution, does not depend on it |


**8.5 Risk assessment**


Exposure is limited for four reasons:


●     **The research phase is fully funded.** Maximum cash exposure is ₱26,141.50 against ₱28,000.00 secured, with ₱1,858.50 of headroom and ₱1,134.00 of contingency still uncommitted.

●     **The capital at risk in deployment is small.** A unit costs ₱12,088.00, and its capital is recovered by labour displacement alone in 32.0 months even if the fertilizer is valued at nothing.

●     **The switching values are distant.** The case survives a 38 per cent fall in the value of the output or a 54 per cent fall in throughput.

●     **The research output is independent of the financial result.** The paired validation dataset and the soft-sensor model retain their value whatever the appraisal shows.


**9. Recommendations**


**9.1 Proceed with implementation**

Implementation of the single-unit system is recommended, on the following grounds:


●     **The research phase is affordable.** ₱28,641.50 total, ₱26,141.50 net cash, fully covered by ₱28,000.00 of secured funding with ₱1,858.50 to spare and no external financing.

●     **The deployed unit is a strong investment.** Payback in 11.8 months, a five-year net present value of ₱34,099.59, a benefit-cost ratio of 1.70 and an internal rate of return of 98 per cent.

●     **The margin of safety is wide.** Operating break-even at 6.4 batches a year against a base case of 24, and switching values at 37.1 per cent value retention and 11.1 batches a year.

●     **The output undercuts its commercial equivalent decisively.** A gram of calcium costs ₱11.28 to produce on a fully loaded five-year basis against ₱32.00 to buy, and a litre of ready-to-use spray costs about ₱0.07 in cash.

●     **Scaling improves the case rather than straining it.** A six-unit cluster raises the benefit-cost ratio to 2.07 and shortens payback to 9.8 months by sharing the backend.

●     **The non-financial return is substantial.** Waste diversion, statutory compliance, verified production records, and a measured concentration for a product class that is normally distributed without one.


**9.2 Quality assurance, multi-species sensitivity, and experimental validation**

The reference method is EDTA complexometric titration using calcium-selective Patton-Reeder indicator (calconcarboxylic acid, CAS 3737-95-9, at pH ≥ 12 — distinct from Calcon CAS 2538-85-4 and superseding Eriochrome Black T, which measures total Ca + Mg hardness), run with reagent blanks and matrix-spike recovery across thirty paired chicken validation batches under Objective 4. Its purpose is to:


●       Verify the 85 per cent acid-capacity limiting-reagent design assumption and the resulting yield of 51.06 g of elemental calcium per batch.

●       Establish the accuracy and bias of the soft-sensor concentration estimate against a reference measurement, which is the central claim of the research.

●       Confirm the concentration baseline on which candidate endpoint review and bounded dilution advice both depend.

●       Validate the cost and operating assumptions used in this analysis against observed batch performance.

**Supplementary quail and duck economic boundary (`EV09`):** Under Ledger 1, the ₱1,858.50 headroom (₱1,134.00 uncommitted contingency) cannot fund additional 30-batch triplicate EDTA programs or ion-specific salinity assays for quail and duck eggshells; full empirical validation of supplementary species therefore remains gated post-baseline under `EV09`. Under Ledger 2 (24 batches/year, 10% five-year DCF including Year-3 ₱420 solenoid), clean quail (`88–94%` CaCO3) remains strongly viable (NPV ₱27,522–₱33,155, payback 12.1–13.8 months), and clean unsalted duck (`91%` CaCO3, `+₱20/batch` runtime/wash proxy across conditional 63–89 h cycles) returns NPV ₱28,519 (₱32,274 mass-adjusted to `140.1 g` [`140.099 g` exact]; ₱26,012 under a `+₱47.55/batch` labor-explicit sensitivity combining `0.5 h` extra wash labor at ₱47.19 + `3x` electricity at ₱0.36 replacing the `+₱20` proxy; ₱13,500 at a `75%` low-purity duck sensitivity case reflecting breed variation noted in Zhang et al., 2022 and earlier assays by Ajayan et al., 2020). Salted duck eggs (*itlog na maalat*, Mopera et al., 2021; Li et al., 2022) and tissue-contaminated *balut* shells are excluded. See `05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md` for full calculations.


**10. Approval**



Checked and Verified by:


\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**JOEMEN G. BARRIOS, MIT**

**BSCS Program Coordinator**

**UCC-CSD**




**References (Primary Supporting Studies, 2021–2026)**

*Note: References below list primary 2021–2026 studies cited directly in this Cost-Benefit Analysis together with supporting analytical and agronomic sources from the companion Financial Feasibility Study.*


British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In British Pharmacopoeia 2025. Medicines and Healthcare products Regulatory Agency.


Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. Scientific Reports, 15(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y


Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. Materials, 15(3), Article 934. https://doi.org/10.3390/ma15030934


Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. Plants, 12(8), Article 1640. https://doi.org/10.3390/plants12081640


Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (Solanum lycopersicum L.). International Journal of Biosciences, 27(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272


Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. Foods, 11(19), Article 2949. https://doi.org/10.3390/foods11192949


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


