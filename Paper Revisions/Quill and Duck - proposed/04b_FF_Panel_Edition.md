**FINANCIAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

---

This study answers two money questions about **Eggsfert**, an Internet of Things (IoT) reactor that turns waste chicken eggshells and cane vinegar into liquid calcium acetate fertilizer. First, can the student team afford to build and test one reactor? Second, would a reactor used by a barangay be worth its cost? The first question is answered by **Ledger 1** (research cost) and the second by **Ledger 2** (one deployed unit over five years).

The project is at the proposal stage. No batch has been run, so the costs are planned amounts and the benefits are estimates. All prices are in Philippine pesos (₱) at August 2026 levels. When cost figures differ between the feasibility papers, the figures in this study apply.

---

**Executive Summary**

- **The research phase is affordable if all planned funding is released.** The total cost is **₱32,831.75**. After ₱2,500.00 in loaned glassware, the team needs **₱30,331.75** in cash. Planned funding is **₱32,500.00**: ₱29,500.00 from the team and ₱3,000.00 from the barangay, which has given verbal support only. This leaves **₱2,168.25** (Figure 1). Without the barangay share, the plan is **₱831.75** short, and the unused contingency would have to cover it.
- **One batch is planned to yield 51.06 g of calcium.** It uses 134.2 g of eggshell and 4.0 L of 4.5% w/v cane vinegar, and assumes that essentially all of the shell reacts. The variable cost is **₱385.89** per batch, of which **₱244.33** is cash.
- **The deployed unit pays off only under the best case.** One unit costs **₱14,588.00** to build and **₱14,470.67** per year to run. If essentially all shell reacts, all output replaces purchased fertilizer, and users save 60% of the commercial price, the five-year net present value (NPV) is **₱19,424.19** and the cost is recovered in 19.3 months.
- **The barangay itself spends money and earns none.** Its cash cost is **₱11,073.17** per year, and its five-year cash NPV is **-₱56,879.56**.
- **Lower yield or limited demand can erase the benefit.** NPV falls to **₱6,041.30** if 85% of the shell reacts and to **-₱1,984.58** at 76%. If only one garden uses the spray, NPV is between **-₱17,111.52** and **-₱40,832.16**.
- **Eggsfert is not a cheap substitute for bulk fertilizer.** Its calcium costs **₱14.26** per gram, against ₱32.00 for the premium foliar spray used for comparison but only ₱1.26 to ₱2.32 for bulk calcium nitrate.

---

**1. The Two Questions and Two Appraisal Lenses This Study Answers**

Research cost and deployment cost are kept apart because different people pay them and they answer different questions. A barangay that adopts a finished reactor should not be charged for the team's laboratory tests.

Ledger 2 is also viewed in two ways. The **economic view** counts the value of the fertilizer and of volunteer labor, whoever receives or gives it. The **fiscal view** counts only the cash that Barangay 173 would pay or receive. Table 1 compares them.

**Table 1**

*The Two Ledgers*

| Point of comparison | Ledger 1: Research phase | Ledger 2: One deployed unit |
| --- | --- | --- |
| **Question** | Can the team afford to build and test one reactor? | Is one reactor worth its cost, and how much cash must the barangay spend? |
| **Who pays** | Student team and the barangay counterpart | Barangay 173 or another adopting institution |
| **Test** | Cash needed against planned funding | Five-year cash flow, discounted at 10% (8% and 15% also tested) |
| **Cost** | **₱32,831.75 gross; ₱30,331.75 net cash** | **₱14,588.00 to build; ₱14,470.67/yr economic cost; ₱11,073.17/yr cash cost** |
| **Result** | **₱2,168.25 left over if all funding is released** | **Economic NPV ₱19,424.19 (conditional); fiscal NPV -₱56,879.56** |

The study uses these terms:

- **CAPEX** is the one-time cost to build a unit. **OPEX** is the yearly cost to run it.
- **Cash MOOE** (Maintenance and Other Operating Expenses) is the part of OPEX the barangay pays in cash. It leaves out volunteer labor.
- **NPV** is the five-year gain or loss in today's pesos. **IRR** (internal rate of return) is the discount rate at which NPV is zero.
- **BCR** (benefit-cost ratio) is total benefit divided by total cost, both discounted. Above 1.0 means a gain.
- **TCO** (total cost of ownership) is everything spent on the unit in five years.
- **Value retention (VR)** is the share of the commercial price that users really save by using Eggsfert.

---

**2. Research-Phase Cost, Itemized Schedules, and Funding (Ledger 1)**

**2.1 Fully Itemized Ledger 1 Sub-Schedules (A1 to A5)**

The research budget covers one reactor, its calibration, laboratory testing, a seedling test, and vinegar for 40 batches. Table 2, Table 3, and Table 4 list every item at August 2026 Metro Manila prices. Two of the budgeted parts, the external pH converter (A1.7) and the emergency stop (A1.18), are not yet installed on the prototype.

**Table 2**

*Reactor Hardware (A1)*

| Line | Part | Amount (₱) | Purpose |
| --- | --- | ---: | --- |
| A1.1 | Controller board (ESP32-S3-DevKitC-1 N16R8) | 595.00 | Reads the sensors and runs the safety checks |
| A1.2 | Display and network board (ESP32-S3-DevKitC-1 N16R8) | 595.00 | Runs the screen, Wi-Fi, and Bluetooth |
| A1.3 | 4.0-inch touch display | 1,950.00 | On-device screen |
| A1.4 | 5 kg load cell | 135.00 | Weighs the batch |
| A1.5 | Load-cell amplifier (HX711) | 70.00 | Converts the load-cell signal |
| A1.6 | pH sensor kit with probe | 2,078.00 | Measures pH; a replacement probe costs ₱1,681.00 |
| A1.7 | External pH converter (ADS1115) with voltage divider | 260.00 | More precise pH reading; installation pending |
| A1.8 | Waterproof temperature probe (DS18B20) | 155.00 | Measures liquid temperature |
| A1.9 | Memory card module and 8 GB card | 265.00 | Stores batch records offline |
| A1.10 | Crusher motor | 455.00 | Reduces shell size |
| A1.11 | Crusher motor driver | 79.00 | Controls the crusher |
| A1.12 | Stirrer motor, impeller, and driver | 750.00 | Mixing |
| A1.13 | Vinegar dosing pump | 435.00 | Adds vinegar; automatic use is disabled |
| A1.14 | Normally closed drain valve | 390.00 | Stays closed when power is lost |
| A1.15 | Manual bypass ball valve and fittings | 240.00 | Manual draining while the drain valve is locked |
| A1.16 | 80-mesh stainless filter | 240.00 | Keeps shell pieces out of the valve |
| A1.17 | 4-channel relay board | 110.00 | Switches the motors, pump, and valve |
| A1.18 | Latching emergency-stop switch | 220.00 | Cuts actuator power; installation pending |
| A1.19 | 12 V power supply | 525.00 | Main power |
| A1.20 | Voltage regulators and protection diodes | 239.00 | Separate, protected power for each board |
| A1.21 | 5.0 L food-grade vessel with vented lid | 185.00 | Holds 4.0 L of liquid |
| A1.22 | Silicone tubing and fittings | 275.00 | Carries vinegar and product |
| A1.23 | Frame and enclosure | 920.00 | Holds the reactor, boards, and screen |
| A1.24 | Wiring and board-to-board cable | 780.00 | Connections and grounding |
| A1.25 | Fasteners and brackets | 300.00 | Assembly |
| | **Total A1** | **12,246.00** | |

*Note.* One of each item is bought. The hardware could cost up to ₱1,000.00 more (₱13,246.00); Section 5.4 tests this.

**Table 3**

*Calibration (A2), Analytical Validation (A3), and Seedling Test (A4)*

| Line | Item | Amount (₱) | Purpose |
| --- | --- | ---: | --- |
| A2.1 | Traceable calibration masses (100 g, 200 g, 500 g, 1 kg) | 1,450.00 | Checks the load cell. The set totals 1.8 kg, so borrowed traceable masses or water weighed on a calibrated balance cover the rest of the 5 kg range |
| A2.2 | pH buffers (4.01, 7.00, 10.00) and 3 M KCl storage solution | 592.00 | pH calibration |
| A2.3 | Reference thermometer check | 300.00 | Checks the temperature probe |
| | **Subtotal A2** | **2,342.00** | **Also part of the cost of a deployed unit** |
| A3.1 | EDTA (ethylenediaminetetraacetic acid) disodium salt, 50 g | 900.00 | Titrant, enough for roughly 800 titrations |
| A3.2 | Sodium hydroxide, 500 g | 530.00 | Raises sample pH to at least 12 |
| A3.3 | Patton-Reeder indicator, 25 g | 900.00 | Marks the calcium endpoint without magnesium interference |
| A3.4 | Calcium carbonate standard, 250 g | 900.00 | Checks the EDTA strength |
| A3.5 | Distilled water, 20 L | 400.00 | Dilution, blanks, and rinsing |
| A3.6 | Filter paper, funnels, vials, blanks, and spikes | 1,320.00 | Includes the 15 Objective 5 titrations |
| A3.7 | University glassware loan | 2,500.00 | Loaned, not bought; ₱6,000.00 if bought |
| | **Subtotal A3** | **7,450.00** | **₱4,950.00 cash and ₱2,500.00 in kind** |
| A4.1 | Tomato seeds (*Super Pope*) | 150.00 | Four-week seedling test (Objective 7) |
| A4.2 | Planting bags, 50 pieces | 175.00 | Five treatments with ten pots each |
| A4.3 | Potting mix, 30 L | 450.00 | About 0.5 L per pot plus 5 L for raising seedlings |
| A4.4 | NutriHydro NH Bio CalBor Supreme, 1 L | 1,080.00 | Commercial calcium spray for comparison |
| A4.5 | Complete fertilizer 14-14-14, 500 g | 265.00 | Same basic feeding for all pots |
| A4.6 | Hand sprayer and pest control | 350.00 | Same spraying for all pots |
| | **Subtotal A4** | **2,470.00** | |

*Note.* The titrant covers the planned sample titrations: 22 for Objective 3, 90 for Objective 4, 15 for Objective 5, and 15 for Objective 7, plus standards, blanks, and spikes.

**Table 4**

*Research Budget and Funding Balance*

| Line | Item | Amount (₱) |
| --- | --- | ---: |
| A1 | Reactor hardware | 12,246.00 |
| A2 | Calibration | 2,342.00 |
| A3 | Analytical validation (at least 142 sample titrations) | 7,450.00 |
| A4 | Tomato seedling test | 2,470.00 |
| A5 | Vinegar for 40 batches (nine 19 L carboys at ₱618.48); eggshell is free | 5,566.32 |
| A6 | Software and cloud (free tiers during research) | 0.00 |
| | **Subtotal (A1 to A6)** | **30,074.32** |
| A7 | Contingency, 10% of the ₱27,574.32 net cash base | 2,757.43 |
| | **Total project cost (gross)** | **32,831.75** |
| | Less loaned glassware | (2,500.00) |
| | **Net cash requirement** | **30,331.75** |
| | Team base contribution | 25,000.00 |
| | Team top-up (share per member to be confirmed by the team) | 4,500.00 |
| | Barangay counterpart (verbal support only) | 3,000.00 |
| | **Total planned funding** | **32,500.00** |
| | **Cash left over** | **2,168.25** |

*Note.* The net cash base is the subtotal less the loaned glassware (₱30,074.32 - ₱2,500.00). Without the barangay counterpart, the balance is -₱831.75.

**Vinegar plan.** The 40 batches are 30 validation batches, 5 commissioning batches (with and without shell), and 5 manual comparison batches. The budget buys 171 L. Expected use is about 136 L if every lot is 4.5% w/v, because many validation batches use diluted vinegar. If the three lowest strength levels all used 4.0% w/v lots, use would be about 142.3 L. The rest, about 35 L or 28.7 L, is kept for repeats and spills.

**Figure 1**

*How the Research Budget Adds Up*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24", "xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#1F6B3A,#D9803F,#FFFFFF,#FFFFFF", "xAxisLabelColor": "#1F2D24", "yAxisLabelColor": "#4A5A50", "xAxisTitleColor": "#1F2D24", "yAxisTitleColor": "#4A5A50", "xAxisLineColor": "#B8C4BB", "yAxisLineColor": "#B8C4BB", "xAxisTickColor": "#B8C4BB", "yAxisTickColor": "#B8C4BB"}}, "xyChart": {"width": 760, "height": 520, "xAxis": {"labelFontSize": 14}, "yAxis": {"labelFontSize": 13, "titleFontSize": 14}}}}%%
xychart-beta horizontal
    x-axis ["A1 Hardware: 12,246.00", "A2 Calibration: 2,342.00", "A3 Validation: 7,450.00", "A4 Seedling test: 2,470.00", "A5 Vinegar: 5,566.32", "A6 Software: 0.00", "A7 Contingency: 2,757.43", "Total cost: 32,831.75", "Loaned glassware: -2,500.00", "Net cash needed: 30,331.75", "Planned funding: 32,500.00", "Cash left over: 2,168.25"]
    y-axis "Pesos (₱)" 0 --> 35000
    %% Totals are drawn in green and single amounts in orange. The white bars hide the part below each start point.
    bar [0, 0, 0, 0, 0, 0, 0, 32831.75, 0, 30331.75, 32500, 0]
    bar [12246, 14588, 22038, 24508, 30074.32, 0, 32831.75, 0, 32831.75, 0, 0, 32500]
    bar [0, 12246, 14588, 22038, 24508, 0, 30074.32, 0, 30331.75, 0, 0, 30331.75]
    bar [0, 12246, 14588, 22038, 24508, 0, 30074.32, 0, 30331.75, 0, 0, 30331.75]
```

In Figure 1, orange bars are single amounts and green bars are totals.

**2.2 Funding Buffer and Changes from the Proposal**

1. **Change from the proposal.** The earlier proposal budget was ₱16,917.00. It left out calibration, vinegar, contingency, the second controller board, and the manual comparison batches. Tables 2 to 4 include them.
2. **Buffer.** The contingency has one committed use: ₱1,242.50 for the shell collection and drying kit (pails, labels, mesh trays, liners, and a logbook). This leaves **₱1,514.93** of contingency. With the ₱2,168.25 left over, the buffer is **₱3,683.18**.
3. **Backup power.** The budget assumes that the team can use existing tools and a 500 VA uninterruptible power supply (UPS). Buying one for ₱1,500.00 would use 40.7% of the buffer.
4. **Optional outside laboratory check.** Three samples tested by atomic absorption spectroscopy (AAS) at the University of the Philippines Los Baños would cost **₱1,950.00**. This would use the remaining contingency and ₱435.07 of the cash left over, leaving **₱1,733.18**, enough for a spare controller board (₱595.00).

---

**3. Physical Basis of One Batch**

Every benefit figure in Ledger 2 comes from the batch in Table 5.

**Table 5**

*One Batch and One Year of Production*

| Item | Value | Basis |
| --- | --- | --- |
| **Vessel** | 5.0 L, filled to 4.0 L | 20% free space for foam and gas |
| **Eggshell** | 134.2 g, dry, from chicken eggs | About 22.2 eggs of 57.5 g each (within the range in Wegner et al., 2026), with 10.5% of the egg as shell |
| **Shell purity** | 95% calcium carbonate | Design assumption, slightly above the 94% reported by Kalaycı et al. (2025); each lot is tested before use |
| **Vinegar** | 4.0 L cane vinegar, 4.5% w/v acetic acid | Each carboy is titrated because commercial strength varies (Rahouma, 2025) |
| **Calcium per batch** | **51.06 g** (12.76 g per liter) | Assumes that essentially all of the shell reacts |
| **Batch time** | Not yet measured; 29 h used for costing | Silva et al. (2026) needed about 29 h with constant stirring. This reactor is stirred only at the start |
| **Diluted spray per batch** | 2,000 L nominal, 2,004 L exact | 1 part concentrate to 500 parts water, a dilution not yet tested on plants |
| **Batches per year** | 24 | Two per month, or 10% of the most one unit could run (240 per year at 36.5 h per batch) |
| **Calcium per year** | **1,225.32 g** | 51.0552 g x 24 |

*Note.* The cost tables use the unrounded 51.0552 g per batch, which is 85% of the calcium that the vinegar could dissolve (0.85 x 60.0649 g). Complete reaction of the shell gives 51.0515 g. The two bases differ by about ₱6 in five-year NPV.

The yield is a best case. For comparison, Menglieva et al. (2024) isolated 76% from quail shell, and other work has made calcium acetate from acetic acid and calcite (Farasat Memar & Manteghian, 2024). Silva et al. (2026) dissolved eggshell in commercial vinegar, and Raiymbekov et al. (2024) studied organic acids on phosphate ore, which is only a similar case. Section 5.4 tests lower yields.

**Quail and duck shells.** Only chicken shell is budgeted and tested. The system has settings for clean quail and unsalted duck shell, but they need their own validation first. If they performed as assumed, NPV would be ₱12,846.88 to ₱18,479.09 for quail and ₱11,336.94 to ₱17,598.21 for duck at an assumed 91% purity. Duck shell at 75% purity gives a loss (-₱1,175.80) unless more shell is used. The Multi-Species Feasibility Cross-Examination gives the details. Salted duck eggs, century eggs, *balut* shells, and bones or seashells are excluded.

---

**4. Unit Economics and Fixed Operating Schedule (Ledger 2)**

**4.1 Variable Cost per Batch and Unit Cost of Output**

One batch costs **₱385.89**, of which **₱244.33** is cash and the rest is the value of labor (Table 6). Table 7 gives the same cost per gram and per liter.

**Table 6**

*Variable Cost per Batch*

| Cost item | Amount (₱) | Basis |
| --- | ---: | --- |
| Cane vinegar, 4.0 L | 130.21 | ₱618.48 per 19 L carboy |
| Eggshell, 134.2 g | 0.00 | Donated |
| Electricity | 1.62 | Motors plus 29 h of standby at about ₱14.73/kWh; standby power (about 3.51 W) is an estimate still to be measured |
| pH buffers, storage solution, and rinse water | 32.50 | ₱780.00 per year |
| Four 1 L bottles with labels | 80.00 | ₱18.00 per bottle and ₱2.00 per label |
| *Cash cost per batch* | *244.33* | |
| Operator attendance, 1.0 h | 94.38 | Minimum wage of ₱755.00 per day, or ₱94.375 per hour (Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026) |
| Shell collection and preparation, 0.5 h | 47.19 | Same rate |
| **Total variable cost per batch** | **385.89** | Printed lines add to ₱385.90 because of rounding |

The 1.5 hours of labor is the dry-season minimum. The Operational Feasibility Study itemizes 2.17 to 2.75 hours, which Section 5.4 tests. Two smaller costs are also uncertain:

- **Electricity.** If standby power is really 10 W, NPV falls by ₱252.17. If an unstirred batch takes 168 hours, electricity adds about ₱7.19 per batch and NPV falls to ₱18,770.41.
- **Protective equipment, boiling water, and rinse water.** These are not in Table 6. At an illustrative ₱15 to ₱35 per batch, NPV falls to between ₱18,059.50 and ₱16,239.92 unless the barangay covers them from another budget line.

**Table 7**

*Unit Cost of Output (24 Batches per Year)*

| Unit | Full variable cost | Cash cost only | Five-year TCO |
| --- | ---: | ---: | ---: |
| Per batch | ₱385.89 | ₱244.33 | ₱728.01 |
| Per liter of concentrate | ₱96.47 | ₱61.08 | ₱182.00 |
| Per gram of calcium | ₱7.56 | ₱4.79 | **₱14.26** |
| Per liter of spray at 1:500 | ₱0.1926 | ₱0.1219 | ₱0.3633 |
| Per liter of spray at 1:1000 | ₱0.0964 | ₱0.0610 | ₱0.1818 |

*Note.* Spray costs use the exact volumes (2,004 L and 4,004 L per batch). On yearly cash MOOE, spray costs ₱0.2302 per liter.

**4.2 Yearly Operating Cost and Barangay MOOE**

A unit costs **₱14,470.67** per year to run. The barangay would pay **₱11,073.17** of this in cash; the rest is the value of volunteer labor (Table 8).

**Table 8**

*Yearly Operating Cost (One Unit, 24 Batches)*

| Item | Yearly (₱) | Basis |
| --- | ---: | --- |
| Cloud server, database, and notifications | 2,964.48 | ₱247.04 per month |
| pH probe replacement | 1,344.80 | Four probes at ₱1,681.00, replaced every 12 months in Years 1 to 4 |
| Tubing, filter gaskets, and neutralizer | 400.00 | ₱180, ₱120, and ₱100 |
| Memory card | 200.00 | One per year |
| UPS replacement reserve | 300.00 | ₱1,500.00 over five years; assumes that the barangay already has a 500 VA UPS |
| **Fixed cost** | **5,209.28** | |
| Vinegar | 3,124.95 | 24 batches |
| Electricity | 38.93 | 24 batches |
| pH buffers and rinse water | 780.00 | 24 batches |
| Bottles and labels | 1,920.00 | 96 bottles |
| **Cash MOOE** | **11,073.17** | **₱922.76 per month** |
| Labor (36 h) | 3,397.50 | 24 batches x 1.5 h x ₱94.375 |
| **Total economic OPEX** | **14,470.67** | |

*Note.* Probe replacement appears only here, not in the cost per batch, so it is counted once. The probe, spares, card, reserve, buffer, and bottle lines total ₱4,944.80 per year.

**4.3 Comparator Benchmarking and Output Valuation**

**The product is valued against a premium calcium spray.** The comparator is NutriHydro NH Bio CalBor Supreme at an assumed ₱960.00 per liter and 30 g of calcium per liter, or **₱32.00 per gram of calcium**. Eggsfert's five-year cost of ₱14.26 per gram is 55.4% lower. No current buyer of the comparator in the barangay has been verified.

**The comparator price needs checking.** The maker's page lists ₱960 as a field-trial price and states 2.85% calcium without saying whether this is by weight or by volume. The label of the purchased bottle and the ordinary price must be checked. Depending on the label, the comparator costs ₱28.07 to ₱33.68 per gram, and base NPV ranges from ₱8,471.90 to ₱24,118.03 (Table 15).

**The 60% value retention is an assumption, not a finding.** Eggsfert contains no boron or chelating agent, so it is not a full substitute for the branded product. At 60%, its calcium is valued at **₱19.20 per gram**. A crop trial alone cannot confirm this figure. It shows how well plants respond, while VR also depends on whether gardeners really buy less. A future trial must record both.

**The crop benefit is also unproven.** Studies of calcium sprays disagree. Wu et al. (2025) reported better tomato yield and quality, Karlsons et al. (2023) found no gain in fruit calcium or yield, and one Philippine trial reported less blossom-end rot with eggshell treatments (Laborte & Hitalia, 2025). Eggsfert has not been tested on a crop.

**Registration limits the use of the product.** Eggsfert claims no organic certification under Republic Act No. 10068 (2010) and has no registration under Presidential Decree No. 1144 (1977), which covers both making and using unregistered fertilizer. How the decree applies to small internal research has not been confirmed with the Fertilizer and Pesticide Authority (FPA). The thesis therefore uses its output only in the supervised seedling test, which experts review before it starts. Public distribution needs clearance.

**Break-even value retention depends on labor and equipment.** The more a unit costs to run, the more value it must keep. A future full-season trial would have to reach the level that matches the labor time measured in Objective 5 and the equipment used:

- **48.6%** if labor is 1.5 hours per batch or less, with the kit, higher hardware price, and yearly probes.
- **54.9%** at 2.5 hours per batch with an electric dehydrator (break-even 54.8%).
- **56.3%** at 2.75 hours per batch with an electric dehydrator.
- **58.0%** in the full stress case described in Section 5.4 (break-even 57.95%).

In the base case, break-even is 46.9%. A level is met only if the unrounded NPV is zero or higher.

**Figure 2**

*Cost and Value per Gram of Calcium*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24", "xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#1F6B3A,#D9803F,#FFFFFF,#FFFFFF", "xAxisLabelColor": "#1F2D24", "yAxisLabelColor": "#4A5A50", "xAxisTitleColor": "#1F2D24", "yAxisTitleColor": "#4A5A50", "xAxisLineColor": "#B8C4BB", "yAxisLineColor": "#B8C4BB", "xAxisTickColor": "#B8C4BB", "yAxisTickColor": "#B8C4BB"}}, "xyChart": {"width": 760, "height": 300, "xAxis": {"labelFontSize": 14}, "yAxis": {"labelFontSize": 13, "titleFontSize": 14}}}}%%
xychart-beta horizontal
    x-axis ["Eggsfert cash: 4.79", "Eggsfert variable: 7.56", "Eggsfert five-year: 14.26", "Eggsfert value at 60%: 19.20", "NutriHydro (assumed): 32.00"]
    y-axis "Pesos per gram of calcium (₱)" 0 --> 35
    %% Costs are drawn in green and prices or values in orange. The white bars trim the axis margin.
    bar [4.79, 7.56, 14.26, 0, 0]
    bar [0, 0, 0, 19.2, 32.0]
    bar [0, 0, 0, 0, 0]
    bar [0, 0, 0, 0, 0]
```

In Figure 2, green bars are costs and orange bars are values or prices. The figure shows that the five-year cost lies below the assumed 60% value, which is why the base case gives a gain.

---

**5. Investment Appraisal, Cash Flow, and Sensitivity Analysis (Ledger 2)**

**5.1 Economic and Fiscal Results**

**Economic view.** At 24 batches per year and a 10% discount rate, the unit gives an NPV of **₱19,424.19**, a BCR of **1.28**, and an IRR of **54.63%**. The cost is recovered in **19.3 months**, or 22.2 months when discounted. This result assumes essentially full shell conversion, full use of the output, and 60% VR. Table 9 shows the yearly cash flow, Table 10 the lower and higher cases, and Table 11 other discount rates.

**Fiscal view.** The barangay would spend **₱70,373.83** over five years and earn nothing, for an NPV of **-₱56,879.56**. It would break even in cash only by cutting **₱15,004.69** per year (63.78% of the value of the output) from fertilizer it already buys. Under Joint Memorandum Circular No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government, 2020), the ₱14,588.00 CAPEX may be charged to the 20% Development Fund. The other ₱55,785.83 needs a yearly MOOE budget.

**If the barangay has no UPS,** buying one raises CAPEX to ₱16,088.00 and lowers cash MOOE to ₱10,773.17 per year. NPV becomes ₱19,061.43 economic and -₱57,242.32 fiscal.

**Table 9**

*Five-Year Cash Flow at a 10% Discount Rate (₱)*

| Year | Discount factor | Economic cash flow | Economic present value | Running total | Barangay cash flow | Barangay present value | Six-unit cash flow per unit | Six-unit present value per unit | Six-unit cluster present value |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **0** | 1.0000 | (14,588.00) | (14,588.00) | (14,588.00) | (14,588.00) | (14,588.00) | (12,636.33) | (12,636.33) | (75,818.00) |
| **1** | 0.9091 | 9,055.57 | 8,232.34 | (6,355.66) | (11,073.17) | (10,066.51) | 11,525.97 | 10,478.16 | 62,868.94 |
| **2** | 0.8264 | 9,055.57 | 7,483.94 | 1,128.28 | (11,073.17) | (9,151.38) | 11,525.97 | 9,525.60 | 57,153.58 |
| **3** | 0.7513 | 8,635.57 | 6,488.03 | 7,616.31 | (11,493.17) | (8,634.99) | 11,105.97 | 8,344.08 | 50,064.48 |
| **4** | 0.6830 | 9,055.57 | 6,185.08 | 13,801.39 | (11,073.17) | (7,563.12) | 11,525.97 | 7,872.39 | 47,234.36 |
| **5** | 0.6209 | 9,055.57 | 5,622.80 | **19,424.19** | (11,073.17) | (6,875.56) | 11,525.97 | 7,156.72 | 42,940.33 |
| **Total** | | **30,269.86** | **19,424.19** | | **(70,373.83)** | **(56,879.56)** | **44,573.53** | **30,740.61** | **184,443.69** |

*Note.* Amounts in parentheses are negative. Year 3 includes ₱420.00 per unit for a new drain valve. The unit has no resale value at the end of Year 5. Totals can differ by ₱0.01 to ₱0.03 because of rounding. Section 6 explains the six-unit case.

**Table 10**

*Conservative, Base, and Optimistic Cases (Economic View, 10%)*

| Measure | Conservative | Base | Optimistic |
| --- | ---: | ---: | ---: |
| Batches per year | 12 | 24 | 48 |
| Value retention | 40% | 60% | 80% |
| Value per gram of calcium | ₱12.80 | ₱19.20 | ₱25.60 |
| Calcium per year | 612.66 g | 1,225.32 g | 2,450.65 g |
| Yearly benefit | ₱7,842.08 | ₱23,526.24 | ₱62,736.63 |
| Yearly OPEX | ₱9,839.97 | ₱14,470.67 | ₱23,732.05 |
| **Yearly net benefit** | **-₱1,997.89** | **₱9,055.57** | **₱39,004.58** |
| Payback, simple / discounted | Not achieved | 19.3 / 22.2 months | 4.5 / 4.9 months |
| **NPV** | **-₱22,477.14** | **₱19,424.19** | **₱132,954.50** |
| IRR | Undefined | 54.63% | 266.82% |
| BCR, discounted / undiscounted | 0.57 / 0.61 | 1.28 / 1.35 | 2.27 / 2.35 |

*Note.* The conservative case loses money every year, so it has no payback or IRR.

**Table 11**

*Effect of the Discount Rate (One Unit, Base Case)*

| Discount rate | Economic NPV | BCR | Discounted payback | Barangay fiscal NPV |
| :---: | ---: | ---: | ---: | ---: |
| 8% | ₱21,234.86 | 1.29 | 21.6 months | (₱59,133.35) |
| **10%** | **₱19,424.19** | **1.28** | **22.2 months** | **(₱56,879.56)** |
| 15% | ₱15,491.52 | 1.24 | 23.8 months | (₱51,983.13) |

*Note.* The 10% rate was set for public projects by the National Economic and Development Authority Investment Coordination Committee (NEDA ICC, 2016); 15% was the rate before that. NEDA is now the Department of Economy, Planning, and Development, and whether 10% is still the official rate was not confirmed.

**Figure 3**

*Five-Year NPV Across Cases (₱)*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24", "xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#1F6B3A,#D9803F,#FFFFFF,#FFFFFF,#4A5A50", "xAxisLabelColor": "#1F2D24", "yAxisLabelColor": "#4A5A50", "xAxisTitleColor": "#1F2D24", "yAxisTitleColor": "#4A5A50", "xAxisLineColor": "#B8C4BB", "yAxisLineColor": "#B8C4BB", "xAxisTickColor": "#B8C4BB", "yAxisTickColor": "#B8C4BB"}}, "xyChart": {"width": 760, "height": 420, "xAxis": {"labelFontSize": 14}, "yAxis": {"labelFontSize": 13, "titleFontSize": 14}}}}%%
xychart-beta horizontal
    x-axis ["Bulk nitrate: -58,982", "Barangay cash: -56,880", "Conservative: -22,477", "Base at 15%: 15,492", "Base at 10%: 19,424", "Base at 8%: 21,235", "Six units, each: 30,741", "Optimistic: 132,955"]
    y-axis "Five-year NPV (₱)" -80000 --> 140000
    %% Gains are drawn in green and losses in brown. The white bars hide the part below each start point.
    bar [-80000, -80000, -80000, 15492, 19424, 21235, 30741, 132955]
    bar [0, 0, 0, -80000, -80000, -80000, -80000, -80000]
    bar [-58982, -56880, -22477, 0, 0, 0, 0, 0]
    bar [-58982, -56880, -22477, 0, 0, 0, 0, 0]
    line [0, 0, 0, 0, 0, 0, 0, 0]
```

Figure 3 shows how widely the result varies. "Bulk nitrate" is the case where the output is worth only as much as bulk calcium nitrate (Section 5.3).

**5.2 Five-Year Total Cost of Ownership (Single Unit)**

One unit costs **₱87,361.33** over five years and 120 batches, or **₱14.26** per gram of calcium. Labor, vinegar, cloud service, and the reactor itself are the four largest shares (Table 12).

**Table 12**

*Five-Year Total Cost of Ownership*

| Item | Five-year cost (₱) | Share |
| --- | ---: | ---: |
| Reactor and calibration (A1 + A2) | 14,588.00 | 16.70% |
| Cane vinegar | 15,624.76 | 17.89% |
| Electricity | 194.67 | 0.22% |
| pH buffers and rinse water | 3,900.00 | 4.46% |
| Bottles and labels | 9,600.00 | 10.99% |
| pH probe replacements | 6,724.00 | 7.70% |
| Drain valve replacement (Year 3) | 420.00 | 0.48% |
| Spares, memory cards, and UPS reserve | 4,500.00 | 5.15% |
| Cloud services | 14,822.40 | 16.97% |
| Labor | 16,987.50 | 19.45% |
| **Total** | **87,361.33** | **100.00%** |

*Note.* The shares add to 100.01% because of rounding. Calcium produced over five years is 6,126.62 g.

**5.3 Break-Even Points and Cheaper Substitutes**

Table 13 shows how far each assumption can fall before the unit stops being worth its cost.

**Table 13**

*Break-Even Points (Base Case)*

| Assumption | Base case | Break-even point | Room before a loss |
| --- | ---: | ---: | --- |
| Value of calcium | ₱19.20 per gram | ₱15.02 per gram | 21.8% |
| Value retention | 60% | 46.9% | 13.1 percentage points |
| Batches per year, to recover all costs | 24 | 15.4 | 35.9% |
| Batches per year, to cover yearly costs only | 24 | 8.8 | Does not recover the CAPEX |

Eggsfert is worth its cost only when it replaces a premium spray. Against home-made calcium acetate or bulk calcium nitrate, it loses money (Table 14).

**Table 14**

*NPV When the Output Is Valued as a Cheaper Product (24 Batches per Year, 10%)*

| Valued as | Value per gram of calcium | Yearly benefit | Yearly net | Five-year NPV | BCR |
| --- | ---: | ---: | ---: | ---: | ---: |
| NutriHydro at 60% VR (base) | ₱19.20 | ₱23,526.24 | ₱9,055.57 | **₱19,424.19** | 1.28 |
| NutriHydro at 30% VR | ₱9.60 | ₱11,763.12 | (₱2,707.55) | (₱25,167.29) | 0.64 |
| Home-made, counting labor | ₱8.10 | ₱9,925.13 | (₱4,545.53) | (₱32,134.70) | 0.54 |
| Home-made, vinegar cost only | ₱2.55 | ₱3,124.58 | (₱11,346.09) | (₱57,914.15) | 0.17 |
| Bulk calcium nitrate, high price | ₱2.32 | ₱2,842.75 | (₱11,627.91) | (₱58,982.49) | 0.15 |
| Bulk calcium nitrate, low price | ₱1.26 | ₱1,543.91 | (₱12,926.76) | (₱63,906.13) | 0.08 |
| Repacked calcium nitrate or eggshell powder | ₱0.63 | ₱771.95 | (₱13,698.71) | (₱66,832.45) | 0.04 |

**Labor savings alone do not pay for the reactor.** If monitoring saves 2.0 hours per batch, the saving is worth ₱4,530.00 per year. This covers only 40.91% of the yearly cash cost and leaves a shortage of ₱6,543.17. The saving is also unproven until Objective 5 measures it, so it is left out of the base case.

**5.4 Stress Tests**

Table 15 changes one assumption at a time, then combines them. The **full stress case** adds up the costly conditions: 2.75 hours of labor per batch, an electric dehydrator for the rainy season, the collection kit, the higher hardware price, and four yearly probe replacements. It raises CAPEX to ₱19,330.50 and yearly OPEX, before probes, to ₱16,133.88.

**Table 15**

*Stress Tests (24 Batches per Year, 60% VR, 10% Discount Rate)*

| Test | Change from the base case | NPV (₱) | BCR | IRR | Break-even VR |
| --- | --- | ---: | ---: | ---: | ---: |
| **Base case** | CAPEX ₱14,588.00; OPEX ₱14,470.67/yr | **19,424.19** | **1.28** | **54.63%** | **46.9%** |
| **Equipment** | | | | | |
| Two probe replacements | ₱1,681 in Years 2 and 4 instead of the reserve | 21,984.64 | 1.33 | 60.4% | 45.2% |
| Three probe replacements | ₱1,681 in Years 2, 3, and 5 | 20,826.05 | 1.30 | 58.8% | 46.0% |
| Four probe replacements | ₱1,681 in Years 1 to 4 | 19,193.49 | 1.27 | 52.9% | 47.1% |
| Collection and drying kit | CAPEX +₱1,242.50 | 18,181.69 | 1.26 | 49.0% | 47.8% |
| Higher hardware price | CAPEX +₱1,000.00 | 18,424.19 | 1.26 | 50.1% | 47.6% |
| Kit, higher hardware price, and four probes | CAPEX ₱16,830.50 | 16,950.99 | 1.23 | 43.7% | 48.6% |
| UPS bought at the start | CAPEX ₱16,088.00; no yearly reserve | 19,061.43 | 1.27 | 50.1% | 47.2% |
| UPS and kit bought at the start | CAPEX ₱17,330.50; fiscal NPV -₱58,484.82 | 17,818.93 | 1.25 | 45.3% | 48.0% |
| Electric dehydrator, 12 wet-season batches | CAPEX +₱2,500.00; +₱176.76/yr; fiscal NPV -₱60,049.62 | 16,254.13 | 1.22 | 42.9% | 49.1% |
| Reusable jugs instead of new bottles | -₱1,620.00/yr; fiscal NPV -₱50,738.49 | 25,565.26 | 1.40 | 67.2% | 42.8% |
| **Labor** | | | | | |
| 2.0 h per batch | +₱1,132.50/yr | 15,131.12 | 1.20 | 45.6% | 49.8% |
| 2.5 h per batch | +₱2,265.00/yr | 10,838.05 | 1.14 | 36.2% | 52.7% |
| 2.75 h per batch | +₱2,831.25/yr | 8,691.52 | 1.11 | 31.4% | 54.2% |
| 3.0 h per batch | +₱3,397.50/yr | 6,544.99 | 1.08 | 26.4% | 55.6% |
| 2.5 h per batch with dehydrator | CAPEX ₱17,088.00; OPEX ₱16,912.43/yr | 7,668.00 | 1.09 | 26.4% | 54.8% |
| **Full stress case** | **CAPEX ₱19,330.50; OPEX ₱16,133.88/yr plus four probes** | **3,048.27** | **1.04** | **15.8%** | **57.95%** |
| **Yield and use** | | | | | |
| 85% of the shell reacts | 43.3938 g calcium per batch | 6,041.30 | 1.09 | 25.2% | 55.2% |
| 85%, full stress case | Same yield | (10,334.61) | 0.88 | -12.6% | 68.2% |
| 76% of the shell reacts | 38.7992 g calcium per batch | (1,984.58) | 0.97 | 4.5% | 61.8% |
| 76%, full stress case | Same yield | (18,360.50) | 0.79 | -38.7% | 76.3% |
| Slow first year | 12 batches in Year 1, then 24 | 12,940.16 | 1.20 | 35.2% | 50.1% |
| Slow first year, full stress case | Same start | (2,068.48) | 0.97 | 6.5% | 61.6% |
| One garden, 24 batches made | Only 15,600 L/yr (32.4%) is used | (40,832.16) | 0.41 | n/a | Above 100% |
| One garden, 7.8 batches made | 15,600 L/yr made and used | (17,111.52) | 0.63 | n/a | 95.5% |
| **Comparator price** | | | | | |
| 28.5 g calcium per liter (₱33.68/g) | If 2.85% is by volume; full stress NPV ₱7,742.11 | 24,118.03 | 1.35 | 64.2% | 44.6% |
| 34.2 g calcium per liter (₱28.07/g) | If 2.85% is by weight, at an assumed 1.2 kg/L; full stress NPV -₱7,904.02 | 8,471.90 | 1.12 | 30.9% | 53.5% |
| ₱1,080 per liter (₱36/g) | Full stress NPV ₱14,196.13 | 30,572.05 | 1.44 | 77.1% | 41.7% |
| ₱1,200 per liter (₱40/g) | Highest listing found; full stress NPV ₱25,344.00 | 41,719.92 | 1.60 | 98.7% | 37.5% |
| **Taxes and sharing** | | | | | |
| Without 12% VAT | All prices except labor divided by 1.12 | 15,963.11 | 1.25 | 51.4% | 48.0% |
| Six units sharing half of the cloud cost | OPEX ₱12,988.43/yr per unit | 26,994.71 per unit | 1.43 | 78.3% | 41.8% |

The table supports four conclusions:

1. **Higher costs alone do not cause a loss.** With full yield and full use of the output, even the full stress case keeps a small gain of ₱3,048.27. If it also includes buying a UPS, NPV is ₱2,685.50 and the required VR rises to 58.2%.
2. **Low yield does cause a loss.** The reactor is stirred only at the start, so its yield must be measured before the best case can be used.
3. **Demand matters most.** One unit makes about 48,096 L of spray per year, while one garden is estimated to need 1,300 to 15,600 L. To break even, 78.2% of the output (about 37,621 L) must replace purchases. At 1,300 L, NPV is -₱67,348.21. These figures depend on the untested 1:500 dilution.
4. **Labor time must be measured.** At the lowest itemized time, 2.17 hours per batch, NPV is about ₱13,671.

---

**6. Economics Under Replication (Single Unit vs. Illustrative Six-Unit Cluster)**

This study builds **one** reactor. The six-unit case is only an illustration of what sharing costs could do; no cluster is planned or budgeted.

Six units at one site could share one cloud service and one calibration kit. The yearly fixed cost per unit would fall from ₱5,209.28 to ₱2,738.88, and NPV per unit would rise to **₱30,740.61** (Table 16 and Figure 4). If the units were spread out and each needed its own calibration kit, NPV per unit would be ₱28,788.95 (₱172,733.69 in total).

The harder problem is demand. Six units would make 288,000 L of spray per year (288,576 L exact), enough for about 5,500 to 11,000 mature tomato plants at an assumed 0.5 to 1.0 L per plant per week. That needs a citywide network of about 19 of the largest or 222 of the smallest gardens, never one barangay garden.

**Table 16**

*One Unit Compared with a Six-Unit Cluster (24 Batches per Year, 60% VR, 10%)*

| Measure | One unit | Six units (per unit / total) |
| --- | ---: | ---: |
| CAPEX | ₱14,588.00 | ₱12,636.33 / ₱75,818.00 |
| Yearly fixed cost | ₱5,209.28 | ₱2,738.88 / ₱16,433.28 |
| Yearly cash MOOE | ₱11,073.17 | ₱8,602.77 per unit |
| Yearly economic OPEX | ₱14,470.67 | ₱12,000.27 / ₱72,001.59 |
| Yearly net benefit | ₱9,055.57 | ₱11,525.97 / ₱69,155.83 |
| Five-year TCO | ₱87,361.33 | ₱73,057.66 / ₱438,345.97 |
| Payback, simple / discounted | 19.3 / 22.2 months | 13.2 / 14.7 months |
| **NPV** | **₱19,424.19** | **₱30,740.61 / ₱184,443.69** |
| IRR | 54.63% | 86.76% |
| BCR, discounted / undiscounted | 1.28 / 1.35 | 1.53 / 1.61 |

**Figure 4**

*One Unit Compared with a Six-Unit Cluster, per Unit (₱)*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24", "xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#1F6B3A,#D9803F,#FFFFFF,#FFFFFF", "xAxisLabelColor": "#1F2D24", "yAxisLabelColor": "#4A5A50", "xAxisTitleColor": "#1F2D24", "yAxisTitleColor": "#4A5A50", "xAxisLineColor": "#B8C4BB", "yAxisLineColor": "#B8C4BB", "xAxisTickColor": "#B8C4BB", "yAxisTickColor": "#B8C4BB"}}, "xyChart": {"width": 760, "height": 420, "xAxis": {"labelFontSize": 14}, "yAxis": {"labelFontSize": 13, "titleFontSize": 14}}}}%%
xychart-beta horizontal
    x-axis ["Fixed cost per year, 1 unit: 5,209", "Fixed cost per year, 6 units: 2,739", "OPEX per year, 1 unit: 14,471", "OPEX per year, 6 units: 12,000", "NPV, 1 unit: 19,424", "NPV, 6 units: 30,741", "TCO, 1 unit: 87,361", "TCO, 6 units: 73,058"]
    y-axis "Pesos per unit (₱)" 0 --> 90000
    %% One unit is drawn in green and one unit within the six-unit cluster in orange. The white bars trim the axis margin.
    bar [5209, 0, 14471, 0, 19424, 0, 87361, 0]
    bar [0, 2739, 0, 12000, 0, 30741, 0, 73058]
    bar [0, 0, 0, 0, 0, 0, 0, 0]
    bar [0, 0, 0, 0, 0, 0, 0, 0]
```

In Figure 4, "1 unit" is a single unit (green) and "6 units" is one unit within the cluster (orange).

---

**7. What This Study Does Not Claim**

- **No proven crop benefit.** Objective 7 checks leaf safety and early growth only. Yield, blossom-end rot, and value retention need a future full-season trial that meets the levels in Section 4.3.
- **Not the cheapest calcium.** Bulk and repacked calcium nitrate cost ₱0.63 to ₱2.32 per gram of calcium, against ₱14.26 for Eggsfert.
- **No savings for the barangay treasury** unless it already buys a similar product. One unit needs ₱11,073.17 per year in cash.
- **No real cash benefit from less waste.** Using 3.22 kg of shell per year saves only about ₱1.29 in tipping fees at ₱400 per tonne (₱64.42 at ₱20 per kg). The value lies in supporting Republic Act No. 9003 (2001) and MMDA Regulation No. 99-004 (Metropolitan Manila Development Authority, 1999).
- **No free software after the thesis.** Cloud services cost nothing during research but ₱2,964.48 per year for a deployed unit. Personal data collected during the project is handled under Republic Act No. 10173 (2012).

---


---

**References**

Farasat Memar, K., & Manteghian, M. (2024). Synthesis of calcium acetate nanoparticles in the reaction of acetic acid with calcite. *Chemical Process Design*, *3*(2), 7–33. https://doi.org/10.22111/cpd.2024.49666.1039

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. *Plants*, *12*(8), Article 1640. https://doi.org/10.3390/plants12081640

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (*Solanum lycopersicum* L.). *International Journal of Biosciences*, *27*(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. *BIO Web of Conferences*, *82*, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. *AlQalam Journal of Medical and Applied Sciences*, *8*(2), 576–580. https://doi.org/10.54361/ajmas.258207

Raiymbekov, Y., Abdurazova, P., & Nazarbek, U. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids as leaching agents. *Mining*, *4*(4), 766–776. https://doi.org/10.3390/mining4040043

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026). *Wage Order No. NCR-28: Providing for a minimum wage increase for private workers in the National Capital Region* (effective September 26, 2026). Department of Labor and Employment. https://nwpc.dole.gov.ph/wp-content/uploads/2026/09/Wage-Order-No.-NCR-28.pdf

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Wegner, M., Kokoszyński, D., & Piwczyński, D. (2026). Quality parameters of table eggs depending on genotype and age in selected laying hens. *Animal Science Papers and Reports*, *44*(1), 113–122. https://doi.org/10.2478/aspr-2026-0008

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. *Horticulturae*, *11*(8), Article 986. https://doi.org/10.3390/horticulturae11080986

### Statutory, Regulatory, and Policy References (Pre-2021)

Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government. (2020). *Revised guidelines on the appropriation and utilization of the twenty percent (20%) of the Annual Internal Revenue Allotment for development projects* (Joint Memorandum Circular No. 1, s. 2020).

Metropolitan Manila Development Authority. (1999). *MMDA Regulation No. 99-004: Regulation governing proper refuse management at source in the Metro Manila area and for other purposes*. Metropolitan Manila Development Authority.

National Economic and Development Authority Investment Coordination Committee. (2016). *Revisions on ICC guidelines and procedures: Updating the social discount rate from 15% to 10%*. National Economic and Development Authority.

Presidential Decree No. 1144. (1977). *Creating the Fertilizer and Pesticide Authority and abolishing the Fertilizer Industry Authority*. Office of the President of the Philippines.

Republic Act No. 9003. (2001). *Ecological Solid Waste Management Act of 2000*. Congress of the Philippines.

Republic Act No. 10068. (2010). *Organic Agriculture Act of 2010*. Congress of the Philippines.

Republic Act No. 10173. (2012). *Data Privacy Act of 2012*. Congress of the Philippines.

**Price and Rate Sources (August 2026)**

- **Electricity:** Manila Electric Company (Meralco) residential rate, about ₱14.73/kWh, used for planning. The published rate for a typical household was ₱14.7833/kWh, which would lower base NPV by about ₱0.53. The rate class of the actual site must be confirmed.
- **Calibration and laboratory rates:** Department of Science and Technology – Industrial Technology Development Institute (DOST-ITDI) calibration schedule, and the University of the Philippines Los Baños Institute of Plant Breeding Analytical Services Laboratory rate sheet (₱1,950.00 for three AAS samples).
- **Vendor quotes:** Metro Manila hardware, reagent, and farm-supply listings kept in the team's procurement files. These cover the reactor parts, vinegar (₱618.48 per 19 L), reagents, seedling-test supplies, NutriHydro CalBor Supreme (₱960 to ₱1,200 per liter), calcium nitrate (₱12,000 to ₱22,000 per 50 kg; ₱120 per kg repacked), UPS (₱1,500.00), dehydrator (₱2,500.00), and bottles.
