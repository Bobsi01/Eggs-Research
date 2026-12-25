**OPERATIONAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

---

This study asks whether **Barangay 173 (Bagumbong area), Zone 15, District 1, North Caloocan, Caloocan City** could run, clean, maintain, and govern one **Eggsfert** reactor. Eggsfert is an Internet of Things (IoT) reactor that turns waste chicken eggshells and cane vinegar into liquid calcium acetate fertilizer and estimates its calcium concentration.

The study covers people and training, the working steps, safety, upkeep, risks, and governance. The project is at the proposal stage: no batch has been run, and the procedures below are proposed.

---

**Executive Summary**

- **Barangay staff could run the reactor, but it takes more time than first assumed.** One batch needs **2.17 to 2.75 hours** of volunteer work, not the 1.5 hours of the best dry-season case. Operators must pass six short training modules first.
- **The current version monitors; people do the work.** Operators crush, pour, mix, and drain by hand. The motors, pump, and drain valve stay locked until the hardware and safety checks are complete.
- **Power is a firm requirement.** The reactor needs continuous 220 V power and a **500 VA uninterruptible power supply (UPS)**, which gives about 2 to 4 hours of backup. The current version cannot resume a batch after a longer outage.
- **Safety rules are strict.** Shells are sanitized with boiling water. Bleach is never used, because it releases toxic chlorine gas when mixed with vinegar. A batch is released only at a measured **pH of 5.20 or higher**.
- **The yearly cash cost is ₱11,073.17.** Before handover, the remaining technical work must be finished and the barangay council must sign a Memorandum of Agreement (MOA). The barangay has given verbal support only.

---

**1. The System in One Table**

One reactor processes one batch at a time, and an operator is needed only at the start and end (Table 1).

**Table 1**

*Operating Summary*

| Item | Description |
| --- | --- |
| **Inputs** | 134.2 g of clean, dry chicken eggshell and 4.0 L of cane vinegar at 4.5% w/v. Each vinegar carboy is titrated before use |
| **Rejected materials** | Salted duck eggs, century eggs, *balut* shells, bones, and seashells. Quail and unsalted duck shells are outside this study |
| **Output** | 4.0 L of concentrate with about 51.06 g of calcium (12.76 g per liter) if essentially all shell reacts. At 1 part to 500 parts water, this makes about 2,000 L of spray |
| **Batch time** | Not yet measured. The planning figure is about 29 h, from a study that stirred constantly (Silva et al., 2026) |
| **Reactor** | One controller board for the sensors and safety checks, and a second board for the touch screen and internet connection. It weighs the batch and measures pH and temperature. The parts are listed in the IoT Hardware Specification |
| **Ways to view results** | Touch screen on the reactor, web dashboard for administrators, mobile app for officers and gardeners, and printed bottle labels and dosing cards |
| **Volunteer time** | 1.0 to 1.5 h of shell preparation, plus 1.17 to 1.25 h at the reactor, including 15 to 20 min of cleaning |
| **Units** | One. The six-unit cluster in the cost studies is only an illustration |

---

**2. Roles, Training, and Competency**

**The barangay runs the reactor, and the university does the laboratory work.** Table 2 lists who does what.

**Table 2**

*Roles and Responsibilities*

| Role | Responsibilities |
| --- | --- |
| **Agricultural officer or site operator** | Checks and prepares shells, pours vinegar, starts and watches the batch, drains and cleans the reactor, and labels bottles. Must pass all six training modules |
| **Community gardener** | Collects the bottle, reads the concentration and 30-day expiry date on the label, and dilutes for the crop. Can use the mobile app **or** the printed label and dosing card, so no smartphone is needed |
| **Solid waste committee and waste workers** | Collect clean chicken shells from canteens and bakeries, rinse and sanitize them with boiling water, reject excluded shells, and keep them covered for no more than three days |
| **Laboratory analyst (research team)** | Titrates calcium in the university chemistry laboratory, compares the manual and automated methods, and checks batches placed on hold. Sodium hydroxide is used only there |
| **System administrator and data custodian** | Approves accounts, maintains the server, protects personal data, and answers support requests within 24 to 48 hours. This role passes from the research team to the barangay and city after the thesis (Section 7) |

**Training is practical and pass-or-fail.** An operator must pass every module in Table 3 before running a batch alone.

**Table 3**

*Six Training Modules*

| Module | What the operator must show |
| --- | --- |
| **1. Accounts** | Logs in and out, never shares a password, and knows what each type of user may see |
| **2. Screen and dashboard** | Tells apart idle, monitoring, ready-for-review, on-hold, and fault states on the touch screen and web dashboard |
| **3. Labels and dosing** | Matches a batch to its label, dosing card, or app alert, prepares the right dilution, and checks the expiry date |
| **4. Calibration and operation** | Zeroes the scale, checks it with a 500 g weight to within 0.5 g, calibrates pH, pours vinegar, mixes at the start, drains through the manual valve without leaks, and cleans up |
| **5. Safety** | Sanitizes with boiling water, wears protective equipment, explains the chlorine gas danger, handles carboys safely, and unplugs the reactor before touching the crusher |
| **6. Faults and outages** | Finds Wi-Fi and sensor problems, never guesses how long a batch has run, never releases an interrupted batch, and reports the problem |

The calibration and completion parts of Modules 2 and 4 can be taught only after those screens are finished.

---

**3. Operating Environment**

**Power is the hardest requirement to meet, because one long outage ends a batch.** Table 4 lists what the site must provide.

**Table 4**

*Site Requirements*

| Requirement | What is needed | If it is missing |
| --- | --- | --- |
| **Power** | Continuous 220 V for the whole batch, with a dedicated 500 VA UPS (not only a voltage regulator) | The UPS gives about 2 to 4 hours in practice. After that, the current version restarts without the batch, and the batch is discarded. Schedule batches away from announced power interruptions |
| **Internet** | 2.4 GHz Wi-Fi | Readings are saved every 60 seconds on the memory card, which holds about 68 hours, and are sent when Wi-Fi returns. If the card fails, only about 50 minutes are kept. Wi-Fi is needed after an outage to restore the correct time |
| **Location** | Indoor, level, ventilated (at least two air changes per hour), and away from foot traffic, bleach, and vibration, with a tray for spills | The batch releases about 31 L of carbon dioxide and some vinegar vapor. Vibration disturbs the scale |
| **Water and drying** | Clean water, a sink for rinse water only, and a covered drying rack in the sun | In the rainy season, an electric dehydrator set to 80 °C or lower may be used. It costs about ₱2,500.00, plus ₱176.76 per year. It needs its own wall outlet and must **never** be plugged into the UPS |

---

**4. Eight-Step Operating Procedure**

**Safety rules that apply to every step**

1. **No bleach.** Bleach and vinegar together release toxic chlorine gas. Never mix them, use one after the other, or store bleach in the work area. Sanitize only with boiling water, then air-dry (Chapters 1 to 3, Section 3.2.3).
2. **Protective equipment.** Wear splash goggles, an N95 mask, nitrile gloves, and an apron or laboratory coat when handling dry shells or vinegar.
3. **Unplug before touching the crusher.** Pull the 220 V plug and make sure that the blades have stopped. The emergency-stop switch is not yet installed and is never a substitute for unplugging.
4. **Heavy lifting and electrical load.** Two people or a dolly move each 19 L carboy (about 19 kg). Keep the dehydrator off the UPS.

**The steps**

1. **Collect and sanitize (about 0.5 to 0.75 h).** Rinse the shells at the canteen or bakery, sanitize them with boiling water, and air-dry them. Reject salted, century-egg, and *balut* shells. Keep the shells covered for no more than three days in total. This limit is a proposal for a food-safety adviser to review. *Salmonella* is a known hazard on eggshells (Kulshreshtha et al., 2021).
2. **Dry, weigh, and crush (about 0.5 to 0.75 h).** Remove the inner membrane, or record how much remains (Zhang et al., 2026). Dry the shells for 24 hours. They are ready when they snap cleanly and two weighings at least two hours apart agree within 0.5 g. Weigh 134.2 g and crush it by hand to about 3 to 5 mm.
3. **Check, calibrate, and load (30 min).** Zero the scale and check it with the 500 g weight. Calibrate the pH probe at pH 4.01 and 7.00, and check it at pH 10.00 from time to time. Use a 2 L pitcher to pour in 4.0 L of vinegar gently, so that the scale is not overloaded. Add the shells and mix once.
4. **Monitor (planning figure of about 29 h).** The reactor records weight, pH, and temperature by itself. Do not stir or move it during the batch, because this disturbs the weight reading.
5. **Check before release.** Release a batch only if all of these are true:
   - a calibrated probe reads **pH 5.20 or higher**;
   - the temperature is below **45.0 °C**;
   - all sensor readings are valid, the required waiting period has passed, and the batch log is complete.

   Never use a calculated pH for release. If a batch finishes below 5.20, hold it for laboratory review. Never override a hold or a fault.
6. **Record completion and drain (15 min).** Record the batch as complete, then open the manual bypass valve and drain the liquid through the filter.
7. **Clean up (15 to 20 min).** Brush the filter, valve, and vessel, and rinse them with clean water. Check the scale again with the 500 g weight. Rinse the pH probe and store it wet in potassium chloride (3 M KCl) solution. Neutralize any rejected batch or used buffer to pH 6.0 to 8.0 with baking soda or lime before disposal.
8. **Bottle and label (10 min).** Fill four clean, opaque 1 L bottles with child-resistant caps. The label shows the batch number, harvest date, expiry date, dilution, and calcium concentration, marked *estimated* or *titrated*.

**Disposal.** A rejected batch is never bottled or used on plants. During the study, disposal follows the university's written waste procedure. After handover, it follows a route agreed in writing with the barangay. Each discarded batch gets a record with its number, reason, volume, pH before and after neutralizing, date, operator, and supervisor.

**Shelf life.** The 30-day limit, stored cool and shaded, is a planning value that has not been tested. Discard any bottle that is cloudy, moldy, or sour. The research batch for the seedling test follows its own 45-day rule (Chapters 1 to 3, Section 3.2.2).

**Two dilution rules must be kept apart.** A *titrated* batch uses the fixed 1:500 recipe, which is 3.0 mL in 1.5 L of water. An *estimated* batch uses the dilution calculator, which first raises the estimated concentration by 15% for safety. For the same target, this gives about 2.6 mL in 1.5 L. The 1:500 spray is much weaker than the calcium sprays studied by Wu et al. (2025) and İkiz et al. (2024), but it has not been tested with this product.

**Why pH needs care.** Our calculations put the finished pH at about 5.2 to 5.5, so a real batch may finish at or below the 5.20 limit. The controller's own pH input is also too noisy to trust near the limit. The external pH converter, temperature compensation, and calibration screen must therefore be finished before the reactor is used at the barangay.

Table 5 matches the main hazards to their controls.

**Table 5**

*Main Hazards and Controls*

| Hazard | Control |
| --- | --- |
| **Spray too strong for the leaves** | The label shows the concentration, the calculator adds a 15% margin, and Objective 7 tests leaf safety |
| **Vibration or stirring disturbs the readings** | Mix only at the start; the software waits for the weight to settle and filters out noise |
| **Liquid too acidic or pH reading wrong** | Release only at a measured pH of 5.20 or higher with a calibrated probe |
| **Chlorine gas, germs, or shell dust** | Boiling water only, no bleach, three-day limit, goggles, mask, and gloves |
| **Jammed crusher, locked valve, or heavy carboy** | Unplug first, use the manual bypass valve, and use a pitcher and two people |

---

**5. Maintenance and Yearly Cost**

**Most upkeep is simple cleaning and checking after each batch.** Table 6 gives the schedule.

**Table 6**

*Maintenance Schedule*

| Item | When | What to do |
| --- | --- | --- |
| **pH probe** | Every batch | Calibrate at pH 4.01 and 7.00, and store wet. Replace the buffer stock every 15 batches |
| **pH probe replacement** | Every 12 months | The limit is 150 batches or 12 to 18 months, whichever comes first, because pH probes lose accuracy over time (Fratz-Berilla et al., 2024) |
| **Scale** | Every batch and once a year | Zero and check with 500 g each batch; do a full check with the calibration weights yearly |
| **Filter, bypass valve, and vessel** | Every batch | Brush, rinse, and check for leaks |
| **Tubing and gaskets** | Check every 10 batches | Replace tubing every 50 batches or 12 months |
| **Crusher, temperature probe, and relays** | Wipe every batch; inspect every 25 batches | Unplug first; look for loose blades and corrosion |
| **Memory card and UPS** | Monthly | Check free space and test the battery. Replace the card yearly |
| **Drain valve** | Year 3 | Replace (₱420.00) |

The site keeps a spare pH probe, 1 m of tubing, a gasket, and a prepared memory card, so that common faults can be fixed in under an hour.

**The barangay needs a yearly cash budget of ₱11,073.17** for Maintenance and Other Operating Expenses (MOOE). Table 7 lists the items, which match the Financial Feasibility Study.

**Table 7**

*Yearly Cash Cost for Barangay 173 (24 Batches)*

| Item | Yearly (₱) |
| --- | ---: |
| pH probe replacement (four probes over five years) | 1,344.80 |
| pH buffers, storage solution, and rinse water | 780.00 |
| 96 bottles with labels | 1,920.00 |
| Tubing, gaskets, and neutralizer | 400.00 |
| Memory card | 200.00 |
| UPS replacement reserve | 300.00 |
| **Subtotal** | **4,944.80** |
| Cane vinegar (96 L) | 3,124.95 |
| Electricity | 38.93 |
| Cloud server, database, and notifications | 2,964.48 |
| **Total yearly cash cost** | **11,073.17** |

*Note.* Printed lines add to ₱11,073.16 because of rounding. The total leaves out volunteer labor, valued at ₱3,397.50 per year for 1.5 h per batch at the ₱755.00 daily minimum wage (Regional Tripartite Wages and Productivity Board – National Capital Region, 2026).

**How operating conditions change the result.** The base-case net present value (NPV) of ₱19,424.19 assumes that users save 60% of the commercial price, 1.5 hours of labor, essentially full shell conversion, and full use of the output. The Financial Feasibility Study (Table 15) gives these changes:

- Labor of 2.0 to 2.75 hours per batch lowers NPV to between ₱15,131.12 and ₱8,691.52.
- An electric dehydrator lowers NPV to ₱16,254.13.
- Buying a UPS raises the cost of one unit from ₱14,588.00 to ₱16,088.00, lowers the yearly cash cost to ₱10,773.17, and lowers NPV to ₱19,061.43.

---

**6. Workflow and Risks**

Figure 1 shows the eight steps and what happens when a check fails.

**Figure 1**

*Eight-Step Workflow and Hold Points*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 40, "rankSpacing": 32, "padding": 14, "wrappingWidth": 240, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    S1("<b>1.</b> Collect, rinse, and sanitize with boiling water"):::main --> S2("<b>2.</b> Dry, weigh, and crush by hand"):::main
    S2 --> S3("<b>3.</b> Check scale, calibrate pH, load, and mix once"):::main
    S3 --> S4("<b>4.</b> Monitor without stirring"):::main
    S4 --> S5{"<b>5.</b> pH 5.20 or higher,<br/>below 45.0 °C,<br/>readings valid?"}:::ask
    S4 -- "Outage longer than<br/>the UPS lasts" --> F1("Batch interrupted: hold, neutralize, and discard"):::stop
    S5 -- "No" --> F2("Hold for laboratory review; do not release"):::stop
    S5 -- "Yes" --> S6("<b>6.</b> Record completion and drain by the manual valve"):::main
    S6 --> S7("<b>7.</b> Clean the reactor and store the pH probe wet"):::main
    S7 --> S8("<b>8.</b> Bottle and label; use within 30 days"):::strong
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**The highest risks are a wrong pH reading, wet shells in the rainy season, and power loss.** Table 8 lists all nine.

**Table 8**

*Operating Risks*

| No. | Risk | Likelihood / Impact | Response |
| --- | --- | --- | --- |
| 1 | Germs or mold on shells or in the bottled liquid | Medium / High | Boiling-water sanitizing, three-day limit, gloves and handwashing, 30-day expiry; discard spoiled bottles |
| 2 | Power outage longer than the UPS lasts | Medium / High | Dedicated UPS, scheduling around announced outages, and discarding interrupted batches; recovery after an outage and restart-safe record numbers must be finished before handover |
| 3 | pH probe drifts or dries out | High / Medium | Calibrate every batch, store wet, replace yearly, and keep a spare |
| 4 | pH reading wrong near the 5.20 limit | High / High | Finish the external pH converter, temperature compensation, and calibration screen before handover; never override a hold |
| 5 | Crusher jam or shell dust | Medium / High | Unplug before clearing, feed 3 to 5 mm pieces, wear goggles and mask |
| 6 | Chlorine gas, vinegar vapor, or caustic exposure | Low to medium / High | No bleach, ventilation, spill tray; sodium hydroxide stays in the university laboratory |
| 7 | Shells still damp in the rainy season | High / Medium | Repeat weighing within 0.5 g; use a dehydrator on its own outlet if needed |
| 8 | Volunteers leave, make mistakes, or lack a smartphone | Medium / Medium | Six training modules, realistic time budget, printed labels and cards |
| 9 | Injury or scale damage from a 19 L carboy | Medium / Medium to high | Two people or a dolly; pour with a 2 L pitcher |

---

**7. Regulation and Governance**

- **Waste.** Republic Act No. 9003 (2001) and MMDA Regulation No. 99-004 (Metropolitan Manila Development Authority, 1999) require waste to be separated at source. This gives canteens and bakeries a reason to join a shell take-back program. One unit uses only 3.22 kg of shell per year, so the saving in tipping fees (about ₱1.29) is negligible.
- **Fertilizer rules.** Eggsfert makes no organic claim under Republic Act No. 10068 (2010). Presidential Decree No. 1144 (1977) covers both making and using unregistered fertilizer, and how it applies to small internal research has not been confirmed with the Fertilizer and Pesticide Authority (FPA). Thesis output is used only in the supervised seedling test, after recorded expert consultation. Public distribution needs clearance from the FPA or the Bureau of Agriculture and Fisheries Standards.
- **Current agreement.** The Barangay Stakeholder Interview Guide of September 15, 2026 is not a signed agreement. Its estimate of about 1.5 hours per batch covers dry-season work with prepared shells, not the full 2.17 to 2.75 hours.
- **Conditions before handover.** Chapters 1 to 3, Table 3.7.2, list all conditions for installation. In plain terms: finish the hardware and safety checks, the calibration and completion screens, pH temperature compensation, restart-safe record numbering, and recovery after an outage.
- **Conditions for wider use.** A future full-season trial must show that users really save enough of the commercial price (value retention). The required level is 48.6% at 1.5 hours per batch or less with the drying kit, higher hardware price, and yearly probes. It is 54.9% at 2.5 hours or 56.3% at 2.75 hours, both with a dehydrator, and 58.0% when all the costly conditions are combined. The Financial Feasibility Study, Section 4.3, explains these levels.
- **What the MOA must cover.** Under Republic Act No. 7160 (1991) and Joint Memorandum Circular No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government, 2020), the council agreement must name:
  1. who keeps the ₱14,588.00 reactor, which may be charged to the 20% Development Fund, and who provides the ₱1,242.50 drying kit;
  2. the yearly MOOE budget of ₱11,073.17;
  3. the main and backup trained operators; and
  4. who answers support requests within 24 to 48 hours after the team graduates, namely the barangay agricultural officer and the city's information technology or engineering office.
- **Personal data.** Under Republic Act No. 10173 (2012), the Research Lead keeps coded records during the study and deletes or anonymizes them at graduation. After handover, the Barangay Secretary or the city's data protection officer takes over, with written consent.

---

**8. Summary of Findings**

Operation at Barangay 173 is **feasible with conditions**. The working steps, training, and upkeep are within reach of trained volunteers. The reactor is not yet ready for handover, because pH measurement, outage recovery, and the signed agreement are still pending (Table 9).

**Table 9**

*Operational Readiness*

| Area | Assessment |
| --- | --- |
| **Staff time** | Feasible if the barangay plans for 2.17 to 2.75 h per batch |
| **Skills and access** | Feasible with the six modules; printed labels and cards serve users without smartphones |
| **Power and site** | Firm requirement: 500 VA UPS, ventilation, spill tray, and no bleach nearby |
| **Internet** | Workable with gaps, because readings are stored for about 68 h |
| **pH measurement** | **Not ready** until the external converter, temperature compensation, and calibration screen are finished |
| **Maintenance** | Feasible within the yearly budget |
| **Safety** | Manageable with the four safety rules while the motors, pump, and valve stay locked |
| **Governance** | **Pending** a signed MOA, a yearly budget, and a named data custodian |

---


---

**References**

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. *Heliyon*, *10*(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

İkiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. *BIO Web of Conferences*, *85*, Article 01003. https://doi.org/10.1051/bioconf/20248501003

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and *Salmonella* adherence in table eggs. *Foods*, *10*(11), Article 2559. https://doi.org/10.3390/foods10112559

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026). *Wage Order No. NCR-28: Providing for a minimum wage increase for private workers in the National Capital Region* (effective September 26, 2026). Department of Labor and Employment. https://nwpc.dole.gov.ph/wp-content/uploads/2026/09/Wage-Order-No.-NCR-28.pdf

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. *Horticulturae*, *11*(8), Article 986. https://doi.org/10.3390/horticulturae11080986

Zhang, Y., Wen, Z., Wei, T., Wu, N., Yao, Y., Zhao, Y., & Tu, Y. (2026). Eggshell membrane: Composition, extraction, functional properties, and high-value applications in functional foods and nutraceuticals. *Comprehensive Reviews in Food Science and Food Safety*, *25*(3), Article e70485. https://doi.org/10.1111/1541-4337.70485

### Statutory, Regulatory, and Policy References (Pre-2021)

Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government. (2020). *Revised guidelines on the appropriation and utilization of the twenty percent (20%) of the Annual Internal Revenue Allotment for development projects* (Joint Memorandum Circular No. 1, s. 2020).

Metropolitan Manila Development Authority. (1999). *MMDA Regulation No. 99-004: Regulation governing proper refuse management at source in the Metro Manila area and for other purposes*. Metropolitan Manila Development Authority.

Presidential Decree No. 1144. (1977). *Creating the Fertilizer and Pesticide Authority and abolishing the Fertilizer Industry Authority*. Office of the President of the Philippines.

Republic Act No. 7160. (1991). *Local Government Code of 1991*. Congress of the Philippines.

Republic Act No. 9003. (2001). *Ecological Solid Waste Management Act of 2000*. Congress of the Philippines.

Republic Act No. 10068. (2010). *Organic Agriculture Act of 2010*. Congress of the Philippines.

Republic Act No. 10173. (2012). *Data Privacy Act of 2012*. Congress of the Philippines.

**Price and Rate Sources (August 2026)**

Prices and rates are the same as in the Financial Feasibility Study: electricity at about ₱14.73/kWh (Manila Electric Company residential rate, a planning value), vinegar at ₱618.48 per 19 L carboy, replacement pH probe at ₱1,681.00, UPS at ₱1,500.00, and dehydrator at ₱2,500.00.
