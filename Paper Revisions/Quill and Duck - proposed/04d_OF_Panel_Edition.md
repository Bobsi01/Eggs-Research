**OPERATIONAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

---

This operational feasibility study evaluates whether **Barangay 173 (Bagumbong area), Zone 15, District 1, North Caloocan, Caloocan City** can sustainably operate, sanitize, maintain, and govern **Eggsfert**—an Internet of Things (IoT) smart reactor converting waste chicken eggshells and cane vinegar into liquid calcium acetate fertilizer with an estimated concentration that is checked by titration—within municipal staffing, power, biosafety, and budget limits.

Operational viability is assessed across four pillars: (1) **Staffing, Skill, and Human-Factors Realism**, balancing realistic volunteer time budgets, six competency-tested training modules, dual-channel dosing access, and barangay-versus-laboratory boundaries; (2) **Pre-Processing, Manual Operating Standard Operating Procedure (SOP), and Power/Environment Constraints**, reconciling drying reliability, backup power, venting, Lockout/Tagout (LOTO), and the eight-step workflow; (3) **Environment, Health, and Safety (EHS), Biosafety, Maintenance, and Lifecycle Plans**, governing sanitization, personal protective equipment (PPE), probe replacement, outage logging, and commissioning gates; and (4) **Operational Risk Register and Barangay Governance**, formalizing asset custody, annual Maintenance and Other Operating Expenses (MOOE), escalation Service-Level Agreements (SLAs), and privacy ownership.

---

**Executive Summary**

- **System Architecture & Manual-Gated Workflow:** The governing **DualNode** ESP32-S3-DevKitC-1 N16R8 build (**₱14,588.00** deployed capital expenditure [CAPEX]) converts 134.2 g chicken eggshell and 4.0 L cane vinegar into **51.06 g Ca/batch** (12.76 g Ca/L; ~2,000 L spray at 1:500). Automatic actuation stays compile-time disabled behind a manual bypass ball valve and **pH >= 5.20** floor (pHeq = 5.509), gated on hardware, temperature compensation, and Human-Machine Interface (HMI) commissioning.
- **Role Division & Realistic Staffing:** Realistic volunteer labor totals **2.17–2.75 h/batch** (the cost studies also show 2.0 h/batch as a rounded lower sensitivity point; 1.0–1.5 h prep plus 1.17–1.25 h active attendance including clean-in-place [CIP]), versus the 1.5 h/batch dry-season baseline. A six-module 100%-pass competency rubric, ergonomic 2 L pitcher decanting, printed bottle labels and dosing cards for smartphone-less gardeners, and university-only laboratory titrations govern operations.
- **Power/Environment & EHS Safeguards:** Continuous 220 V AC operation requires a dedicated **500 VA uninterruptible power supply (UPS)** (~2–4 h practical blackout ride-through; isolated from any optional <= 80 °C dehydrator) and 60 s microSD logging (~68.27 h). Boiling-water sanitization enforces a zero-tolerance bleach-plus-vinegar ban (chlorine gas hazard), mandatory goggles/N95 PPE, and physical mains plug-pull LOTO.
- **Maintenance & Regulatory Readiness:** Itemized Barangay 173 fiscal cash MOOE totals **₱11,073.17/yr** (including **₱4,944.80/yr** non-vinegar/non-cloud consumables and a 12-month pH-probe reserve). Deployment requires closing commissioning, sequence-persistence, and cold-reboot recovery gates, passing the tiered value-retention gate in a future full-season trial (>= 54.9% / >= 56.3% / >= 58.0%), and executing a council Memorandum of Agreement (MOA) covering Republic Act (RA) No. 10173 custody and a 24–48 h SLA.

---

**1. System in one table**

Table 1 summarizes the governing DualNode v1 operational specification, throughput targets, and realistic staffing baseline for the single Barangay 173 pilot deployment unit.

**Table 1**

*Eggsfert Operational System Specification (Governing DualNode v1 Chicken Eggshell Baseline)*

| **Attribute** | **Specification** |
| --- | --- |
| **Inputs** | Primary baseline (validation pending): clean waste chicken eggshell (*Gallus gallus domesticus*, white or brown, ~95% CaCO3 design baseline vs. ~94% in Kalaycı et al., 2025) and clear 4.5% w/v Philippine cane vinegar (design strength; each carboy is titrated, because commercial vinegar strength varies, as Rahouma, 2025, found for market samples in Tripoli, Libya). Conditional multi-species profiles: clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*). Strictly rejected: salted duck (*itlog na maalat*; Li et al., 2022; Mopera et al., 2021), pidan, *balut*, bone, clam, and oyster shells. |
| **Batch** | 134.2 g dried shell into 4.0 L vinegar in a 5.0 L polypropylene (PP) vessel (20% freeboard); batch duration not yet measured (~29 h is a planning figure from Silva et al., 2026, stirred at 1,000 rpm; initial-baseline monitoring-only lockout uses manual mixing at t = 0 followed by quiescent gravimetric logging until Phase 2 agitation trials), evolving ~56.06 g (~31.16 L at 25 °C) CO2. Multi-species rescaled sensitivity: ~7.3 h quail; ~63–89 h clean duck (exceeds the 30 h load-cell creep baseline and increases outage exposure; on this 26 h reference, only the raw-duck case of about 89 h exceeds the ~68.27 h offline microSD FIFO buffer if Wi-Fi stays offline throughout). |
| **Output** | Liquid calcium acetate concentrate at 12.76 g Ca/L (**51.06 g Ca/batch**; 51.0552 g exact maximum-yield case, about 100% shell conversion; 51.0515 g Ca shell-limited yield at 134.2 g / 95% CaCO3), yielding **~2,000 L ready-to-use spray (2,004 L exact at 1:500 dilution: 1 part concentrate + 500 parts water, dilution factor D = 501)** with batch code, concentration, and crop dilution ratio. |
| **Hardware topology** | **Governing v1 DualNode (A1 = ₱12,246.00, A2 = ₱2,342.00, Ledger 2 CAPEX = ₱14,588.00; +₱2,500.00 over deprecated ₱9,746.00 SingleNode Sunton):** Node 1 radio-free ESP32-S3-DevKitC-1 N16R8 controller—HX711 5 kg load cell (dedicated digital load-cell interface; manual HMI renders "TARE SCALE" only until span calibration commissioning), DS18B20 temperature probe (dedicated digital temperature bus), PH-4502C/E201-BNC (bench native analog input via 10 kOhm / 15 kOhm divider, targeting 16-bit ADS1115 external ADC + 2:1 divider; **Node 1 currently lacks I2C bus wiring definitions and an ADS1115 driver, gating deployment**), PWM agitator (1,000 rpm open-loop target, no tachometer), crusher relay/PWM control, solenoid drain relay + **physical manual bypass ball valve**, acid-pump relay, emergency-stop input (hardware not yet installed), dedicated high-speed MicroSD interface; ultrasonic level sensor disabled and PCF8574 expander omitted (legacy-SingleNode-only). Node 2 ESP32-S3-DevKitC-1 N16R8 drives the 4.0-inch touch HMI, Bluetooth Low Energy (BLE), and encrypted HTTPS cloud client over a checksummed serial link. |
| **Local and remote interfaces** | Local 4.0-inch Node 2 On-Device HMI for offline monitoring/triage (runtime 4.01/7.00 pH, load-cell span, and recorded-completion controls gated on HMI commissioning); React 19 + Vite Web Admin/Commissioning Dashboard for System Administrator and Lab Ops; mobile client (Android 7.0+ through Android 16) for remote officer/gardener alerts, backed by **printed Quick Response (QR)/text bottle labels and laminated dosing cards**. |
| **Attendance required** | Realistic volunteer budget: **1.0–1.5 h pre-processing** (~0.5–0.75 h Step 1 collection, rinse, and boiling-water sanitization + ~0.5–0.75 h Step 2 membrane stripping, drying checks, weighing, and pre-crushing) + **1.17–1.25 h (70–75 min) active reactor attendance** across Steps 3, 6, 7, and 8 including **15–20 min** CIP cleanup (**2.17–2.75 h/batch total**). Across the 2.0–2.75 h/batch economic sensitivity range, Economic NPV shifts from ₱19,424.19 (1.5 h/batch compressed dry-season minimum) to ₱15,131.12–₱8,691.52. |
| **Units deployed in this study** | **One** at **Barangay 173, Zone 15, District 1, North Caloocan, Caloocan City**. The six-unit shared-backend cluster in companion economic studies is an illustrative scale-up model only. |

---

**2. Governance roles, six training modules, and operator competency rubric**

Table 2 defines operational roles, responsibilities, training scope, and post-thesis support boundaries across Barangay 173 and research personnel.

**Table 2**

*Operational Roles, Responsibilities, Training Scope, and Post-Thesis Support Boundaries*

| **Role** | **Responsibilities** | **Training and Access Scope** |
| --- | --- | --- |
| **Barangay 173 agricultural officer / site operator** | Intake screening, boiling-water + air-dry verification, drying check (< 0.5 g repeatability), PPE crushing with mains LOTO, 2 L pitcher decanting from 19 L carboys, load-cell tare, post-commissioning HMI pH 4.01/7.00/10.00 + automatic temperature compensation (ATC) check, manual t = 0 mixing/charging, monitoring-state triage, **manual bypass ball valve** draining, 15–20 min CIP, and bottling/labeling | Certified via the **six-module competency rubric** (Table 3; adapted from *Chapters 1–3*, Section 3.6): (1) Login & Role-Based Access Control (RBAC); (2) HMI & Web Dashboard Monitoring; (3) Mobile/Label Workflow; (4) Hardware, Calibration & Manual Bypass SOP; (5) EHS, Cl2 Ban, Biosafety, Carboy Ergonomics & Mains LOTO; (6) Power/Outage, Wi-Fi/Sensor Troubleshooting & Cold-Reboot Recovery. |
| **Community gardener (Barangay 173)** | Collects bottled concentrate, reads the g Ca/L (estimated or titrated) and 30-day expiry on the label, applies crop-specific foliar dilution | **Dual-channel accessibility:** Mobile app (Android 7.0+ through Android 16) **OR** printed bottle label + laminated barangay dosing card (no smartphone required). |
| **Barangay Ecological Solid Waste Management Committee (BESWMC) and waste workers** | Segregates chicken eggshells at partner canteens/bakeries in Barangay 173, executes source rinse and **boiling-water sanitization** (zero bleach contact), enforces <= 3-day covered hold | Segregation checklist; rejection of salted (*itlog na maalat*), pidan, and *balut* shells; wet-rinse hygiene and covered-pail transport under Republic Act No. 9003 (2001) and MMDA Regulation No. 99-004 (Metropolitan Manila Development Authority [MMDA], 1999). |
| **Laboratory analyst (Research / Validation)** | Executes 30-batch triplicate Patton-Reeder (CAS 3737-95-9) ethylenediaminetetraacetic acid (EDTA) complexometric titrations (NaOH pH >= 12) and Objective 5 comparative assays in the university chemistry lab; audits safety-hold batches | University chemistry laboratory SOP; NaOH caustic PPE and acid/alkali neutralization (never stationed at the barangay site). |
| **System administrator and Data Protection Officer (DPO) custodian (Research -> LGU IT / Barangay Secretary)** | Approves gardener/officer accounts, maintains FastAPI/PostgreSQL 17 backend (₱2,964.48/yr hosting), monitors telemetry sync health, administers RA No. 10173 (2012) consent, and executes the **24–48 h escalation SLA** | Web Admin Dashboard; Argon2id/opaque-session and device-token governance; research-phase DPO custody by **Research Lead / System Administrator** transitions under MOA to **Barangay 173 Secretary (or Caloocan LGU DPO)** and **Caloocan LGU IT / City Engineering custodian**. |

Before any barangay operator runs an unassisted batch, Table 3 establishes the pass/fail practical competency rubric across all six modules.

**Table 3**

*Six-Module Operator Training Competency Rubric and Independent Sign-Off Threshold*

| **Module** | **Practical Assessment Task** | **Pass / Fail Competency Standard** |
| --- | --- | --- |
| **1. Login & RBAC** | Sign into Web/HMI operator profile, verify participant code (BRG-Gxx) privacy masking, and log out | Zero shared passwords; correctly separates operator, gardener, and System Admin privileges (100% pass). |
| **2. On-Device HMI & Web Dashboard** | Inspect a simulated batch on the Node 2 HMI (millisecond uptime, microSD buffer count) and cross-check live device contact, telemetry (mass, pH, temperature, state), and stateless algorithm replay on the React Web Dashboard | Correctly distinguishes idle-safe, active monitoring, candidate review, safety-hold review, and latched fault on both interfaces, plus post-commissioning recorded-completion sign-off (100% pass; unavailable in Wave 1). |
| **3. Mobile & Label Dosing** | Match a 12.76 g Ca/L batch ID to its printed bottle label, laminated 1:500 dosing card, and mobile-app batch-ready alert (when smartphone access is available) | Prepares target foliar dilution without ambiguity, confirms mobile-alert delivery or printed-label fallback, and verifies 30-day expiry (100% pass). |
| **4. Calibration & Manual SOP** | Perform load-cell tare ("TARE SCALE") + external 500 g check weight, post-commissioning HMI pH 4.01/7.00 calibration + pH 10.00 check (ADS1115 + ATC), 2 L pitcher pour, t = 0 mixing, **manual bypass ball valve** drain, and 15–20 min CIP | Achieves < 0.5 g mass verification, 85–105% Nernst slope, wet 3 M KCl storage, and leak-free bypass valve cycling (100% pass; HMI calibration/slope checks gated on HMI + ADS1115 commissioning). |
| **5. EHS, Cl2 Ban & LOTO** | Demonstrate boiling-water sanitization, PPE donning (splash goggles, N95 mask, nitrile gloves), two-person/2 L pitcher carboy handling, and **physical mains plug-pull LOTO** on a simulated crusher jam | **Zero-tolerance 100% pass:** identifies NaOCl + CH3COOH **Cl2 gas** lethality, refuses unequipped software emergency-stop input as sole lockout, protects 5 kg load cell from shock, and unplugs mains before touching hopper. |
| **6. Faults, Wi-Fi/Sensor & Outage Recovery** | Troubleshoot 2.4 GHz Wi-Fi/SNTP upload stalls and sensor faults (HX711, PH-4502C, DS18B20, MicroSD), and recover from simulated UPS depletion or mid-batch outage | Isolates Wi-Fi vs. sensor faults, inspects HMI uptime/state, refuses to guess elapsed time or dispense interrupted/safety-hold batches, quarantines/neutralizes solution, and logs 24–48 h SLA ticket (100% pass). |

---

**3. Operating environment requirements**

Table 4 specifies Barangay 173 operating environment requirements, verified 500 VA UPS hold-up math, outage/clock behavior, and operational mitigations.

**Table 4**

*Barangay 173 Operating Environment Requirements, Outage/Clock Behavior, and Mitigations*

| **Requirement** | **Specification** | **Operational Impact if Unavailable and Mitigation** |
| --- | --- | --- |
| **Mains power and UPS** | Continuous 220 V AC for the whole batch (~29 h planning figure from a stirred benchmark; unstirred duration unmeasured; 63–89 h for clean duck) backed by a dedicated **500 VA UPS** with surge protection (₱1,500.00 unit / ₱300.00/yr 5-yr reserve assuming existing municipal UPS, or Year-0 ₱1,500.00 greenfield purchase -> CAPEX ₱16,088.00, Cash MOOE ₱10,773.17/yr); **strictly isolated from 300–500 W dehydrators/ovens** | **Binding Constraint.** A bare Automatic Voltage Regulator (AVR) cannot survive brownouts. A 500 VA UPS (12 V 4.5–7 Ah SLA = 54–84 Wh nominal; **~40–63 Wh usable** at ~75% efficiency) on DualNode's ~3.51 W standby / ~5–10 W active telemetry-only load yields ~4–12 h nominal hold-up, compressing to **~2–4 h practical blackout ride-through** after ~5–10 W offline inverter quiescent tare (~8.5–20 W total DC draw) and 2–3 yr tropical SLA aging. Schedule outside Meralco maintenance windows. In **initial-baseline firmware**, Node 2 time-sync checks gate HTTPS uploads only without forwarding Simple Network Time Protocol (SNTP) status to Node 1 (which runs on its monotonic microsecond timer); outages exceeding UPS hold-up cold-reboot Node 1 through safe boot into idle-safe (batch ID unset), aborting active batch state and risking upload sequence-collision stalls until **power-resilience recovery** and **non-volatile sequence/batch-ID persistence** gates close. |
| **Network** | 2.4 GHz Wi-Fi access point (HTTPS Representational State Transfer [REST] TLS 1.2+ uplink via durable telemetry ingestion; MQTT not integrated in v1) | **Conditional (SD/UPS Buffered).** Persistent records log every **60 s** (separate from 2 s / 0.5 Hz live HMI publishing) to the primary microSD FIFO binary log (4,096 records = **~68.27 h**; Ďud’ák et al., 2023) with a **50-record RAM fallback (50 min)**, safe temporary-file compaction, and durable PostgreSQL server commit acknowledgment (32-bit CRC32 checksum stored in a 64-bit integer; chunked multi-block sync is a planned team design; Demiroglou et al., 2023, describe a related MQTT 5.0 and delay-tolerant network architecture). Wi-Fi remains required for SNTP/NTP upload gating after blackouts without a hardware Real-Time Clock (RTC) (edge processing in general is discussed by Guo et al., 2024) and cloud sync within ~68.27 h (noting that duck runs longer than this, such as the raw-duck case of about 89 h, would exceed the offline buffer if Wi-Fi remains offline throughout), gated on non-volatile sequence/batch-ID persistence to prevent post-reboot upload sequence-collision head-of-line SD stalls. |
| **Siting and venting** | Indoor, sheltered, level bench away from foot traffic (>= 2 air changes per hour [ACH] ventilation) inside a secondary containment spill tray, isolated from household bleach | Not weatherproofed; vibration corrupts HX711 readings. A baffled hydrophobic vessel lid vents ~31.16 L CO2 and trace acetic mist while blocking condensate drip-back. Keeping sodium hypochlorite (NaOCl) out of the room prevents accidental **Cl2 gas** release. |
| **Water, drainage, and drying space** | Potable rinse water, utility sink for rinse water only (reactor liquid follows the disposal route in Step 7), sunlit covered mesh drying rack (~0.5 m²; ₱1,242.50 kit via barangay provision), **plus optional electric food-dehydrator or low-temp oven (<= 80 °C) on a separate grounded 220 V AC wall outlet** | During monsoon humidity (75–90% relative humidity [RH]), solar drying fails to stabilize shell moisture within < 0.5 g. An optional dehydrator/oven (<= 80 °C, **+₱2,500.00 Year-0 CAPEX + 12 batches/yr × 1.0 kWh × ₱14.73/kWh = +₱176.76/yr**, shifting Economic NPV from ₱19,424.19 to **₱16,254.13** and Fiscal NPV to **-₱60,049.62** per Table 15 of the Financial Feasibility Study) supports dry-mass readiness, which is still checked by weighing within the 3-day hold limit, provided it is **never plugged into the 500 VA UPS**. |

---

**4. End-to-end operational workflow, eight-step manual SOP, safety lockouts, and pH >= 5.20 reconciliation**

> **CRITICAL CHEMICAL, MECHANICAL, AND ELECTRICAL SAFETY MANDATES (ZERO TOLERANCE)**
> 1. **Toxic Chlorine Gas (Cl2) Ban (NaOCl + CH3COOH Separation):** **NEVER** mix, rinse sequentially without verified water flush, or co-locate household bleach (NaOCl) with 4.5% w/v cane vinegar (CH3COOH), which immediately evolves toxic **chlorine gas (Cl2)**. All reactor, vessel, filter, bottle, and feedstock sanitization strictly uses the **boiling-water + clean air-dry primary protocol** (*Chapters 1–3*, Section 3.2.3)—zero bleach is permitted in the workspace.
> 2. **Mandatory PPE:** Operators must wear **chemical splash goggles**, an **N95/particulate dust mask**, nitrile gloves, and a protective apron or lab coat during membrane stripping, dry shell handling, and pre-crushing to prevent CaCO3/protein dust inhalation and acetic-acid splash.
> 3. **Physical Mains Plug-Pull LOTO:** Before clearing any jam in the 8–10 kg-cm (5840-31ZY, 40 RPM) worm-gear crusher (operated only via a dedicated manual hardware switch outside autonomous firmware control, or bypassed via manual mechanical crushing while firmware actuation is locked out), operators must **physically unplug the 220 V AC mains cord**, verify zero 12 V switched-mode power supply (SMPS) output, and confirm zero blade motion. Never rely on the software emergency-stop input (hardware not yet installed).
> 4. **UPS Electrical Isolation & Carboy Ergonomics:** **NEVER** plug a 300–500 W dehydrator or oven into the 500 VA electronics UPS; use a separate grounded wall outlet. Move 19 L (~19 kg) vinegar carboys by two-person carry or dolly and decant 4.0 L via a **2 L graduated PP pitcher** (2 × 2.0 L pours) without shock-loading the 5 kg cantilever HX711 load cell.

Because compile-time monitoring-only lockout disables autonomous firmware actuation of the crusher, agitator, dosing pump, and drain solenoid in the audited build, and barangay readiness remains 100% gated on closing the five applicable DualNode hardware gates, DS18B20 ATC, HMI calibration/completion commissioning, non-volatile sequence/batch persistence, and power-resilience recovery, operations follow this eight-step manual-supervised SOP (with Step 2 pre-crushing performed manually—either by manual mechanical crushing or via a dedicated manual hardware switch outside autonomous firmware control—while retaining physical mains plug-pull LOTO for any powered crusher maintenance; mapped to controls in Table 5):

1. **Step 1 — Source Hygiene, Boiling-Water Sanitization, and Intake Exclusion (~0.5–0.75 h of 1.0–1.5 h prep):** BESWMC collectors rinse shells at partner canteens/bakeries, apply the **boiling-water + clean air-dry protocol** (zero NaOCl bleach near the reactor), and hold sanitized shells in covered food-grade pails for **<= 3 days** total post-collection (including the 24 h Step 2 drying window) to limit bacterial growth, mold, and odor. The three-day limit is a proposal to be reviewed by a food-safety adviser and does not come from a study; Kulshreshtha et al. (2021) is cited only for *Salmonella* as a hazard on eggshells. Salted duck, pidan, and *balut* shells are strictly rejected at intake.
2. **Step 2 — Pre-Processing, Monsoon Drying, and Pre-Crushing (~0.5–0.75 h of 1.0–1.5 h prep):**
   - Wearing **splash goggles, N95 mask, and nitrile gloves**, operators strip inner membranes (or log a dry membrane tare fraction; Zhang et al., 2026) and dry shells for 24 h within the <= 3-day post-collection hold window on covered mesh trays—using the optional **<= 80 °C dehydrator/oven on a separate 220 V AC wall outlet** (never on the 500 VA UPS) during monsoon humidity—until crisp fracture and two weighings >= 2 h apart agree within **< 0.5 g repeatability**.
   - Operators weigh 134.2 g and pre-crush to ~3–5 mm flakes manually (via manual mechanical crushing or a dedicated manual hardware switch outside autonomous firmware control, while autonomous firmware actuation remains locked out), applying **physical mains plug-pull LOTO** before touching the hopper or clearing any powered crusher jam. Combined with **1.17–1.25 h (70–75 min)** active attendance across Steps 3, 6, 7, and 8 (including 15–20 min CIP), total volunteer labor is **2.17–2.75 h/batch** (2.0–2.75 h/batch sensitivity -> Economic NPV ₱15,131.12–₱8,691.52 vs. 1.5 h dry-season minimum ₱19,424.19).
3. **Step 3 — Pre-Batch Tare, Commissioning-Gated Calibration, and Manual Charging (30 min active):**
   - **Initial-Baseline Gate:** Node 1 control tasks currently hardcode uncalibrated defaults (load-cell factor 1.0, pH voltages 0.0 mV), latching safety-hold review, while HMI/gateway screens expose **only load-cell zero tare** (no runtime span or pH 4.01/7.00 calibration UI), and Node 1 lacks I2C SDA/SCL pin definitions and an ADS1115 driver. Operators cannot perform HMI pH calibration or 85–105% Nernst slope checks until the **ADS1115 hardware gate (0.250 mV/LSB + 2:1 divider), DS18B20 ATC, and HMI calibration commissioning** close.
   - **Post-Commissioning Routine:** Perform load-cell zero tare and 500 g check-weight verification (10 min), then HMI two-point pH 4.01/7.00 calibration plus periodic pH 10.00 linearity check in ~30 mL discardable cups with **DS18B20 ATC** ((T + 273.15) / 298.15 slope correction) (10 min). Using two-person/dolly transport and a **2 L PP pitcher** (2 × 2.0 L pours; the 15 s acid-pump cap is a bench-jog limit only), decant 4.0 L vinegar gently onto the 5 kg load cell and charge 134.2 g shell with manual t = 0 initial mixing (10 min).
4. **Step 4 — Autonomous Edge Monitoring and Unstirred Reaction (~29 h planning figure, duration to be measured):**
   - Node 1 polls HX711 (100 Hz / 7-sample median), PH-4502C, and DS18B20, runs the 5-point median pre-filter and Joseph-form continuous white-noise acceleration (CWNA) Kalman mass-loss filter (team design; Liu et al., 2022, show the general need to denoise weighing signals but use a different method; 2 s / 0.5 Hz HMI publish), and logs every **60 s** to the primary microSD FIFO binary log (4,096 records = ~68.27 h; 50-record RAM fallback = 50 min). Node 2 syncs via durable HTTPS telemetry ingestion (32-bit CRC32 checksum, verified server commit acknowledgment), gated on non-volatile sequence/batch-ID persistence to prevent post-reboot upload sequence-collision stalls.
   - **Quiescent Monitoring Rule:** The PWM agitator (1,000 rpm target, no tachometer) stays locked at 0% duty and the motion flag remains inactive. Aligned with the Market Feasibility Study, manual mixing occurs only at t = 0, followed by **quiescent gravimetric logging** until Phase 2 agitation trials benchmark stirred vs. quiescent timing (Silva et al., 2026). Operators must not stir mid-batch: an unflagged disturbance passes through the 5-point median while bypassing safety-hold motion gating and settling-window reset.
5. **Step 5 — Candidate Review, pH >= 5.20 Floor, and 100% Readiness Gate:**
   - Ideal Henderson-Hasselbalch arithmetic on 134.2 g / 4.0 L (17.66% excess acetic acid) yields **pHeq = 5.509** (~5.51), versus pH 7.2–8.2 for neutral 5% w/v calcium acetate (British Pharmacopoeia Commission, 2025). initial-baseline firmware updates the drain-valve floor from 5.80 to **5.20** paired with candidate-review or recorded-completion dwell (300 s, >= 6 candidate samples) and T < 45.0 °C. The ideal arithmetic leaves a 0.31 pH margin above the floor. This is an illustration only: activity corrections lower the predicted pH to about 5.40, and calcium-acetate ion pairing could bring it close to 5.20. Activity models exist for acetic acid solutions (Hsieh et al., 2026) but have not been applied to this mixture.
   - **Manual Release Checks (proposed; apply to every batch, including manual draining):** the operator opens the bypass valve only when a calibrated probe reads pH 5.20 or higher, temperature is below 45.0 °C, all readings are valid, the dwell period has passed, and the batch log is complete. A modeled pH is never used for release. A batch that finishes below 5.20 is held for laboratory review. These checks apply to product. A batch that will be discarded (stopped, timed out, or failed) follows the disposal record in Step 7 and is never bottled or applied to plants.
   - **Deployment Gate:** Native ESP32-S3 ADC bench jitter (±0.31 pH, assuming 59 mV per pH at the board output; the board's real gain must be measured) is as large as the 0.31 pH margin of the ideal model, and the real margin is probably smaller, so readings cannot be trusted near the floor. Uncalibrated initial-baseline defaults latch safety-hold review. Deployment is therefore **100% gated** on closing the five applicable DualNode hardware gates (ADS1115 I2C wiring/driver behind a 2:1 divider), DS18B20 ATC, HMI calibration/completion commissioning, non-volatile sequence/batch persistence, and power-resilience recovery. Operators never override safety-hold or latched-fault states; held batches are quarantined for lab verification or neutralized disposal.
6. **Step 6 — Recorded Completion and Manual Bypass Ball Valve Draining (15 min active):** In initial-baseline firmware, recorded-completion recording has no inter-node command or HMI button caller, so transitioning from candidate review to recorded completion awaits **HMI completion-control commissioning**. Once commissioned and recorded complete—with the 12 V normally closed (NC) drain solenoid de-energized under monitoring-only lockout—the operator manually opens the **physical manual bypass ball valve** downstream of the 80-mesh (177 µm) inline filter and 15° conical sump to drain finished concentrate.
7. **Step 7 — Post-Batch CIP and Neutralized Disposal (15–20 min active):** Brush unreacted calcite and membrane sludge from the 80-mesh screen, bypass valve port, and 15° conical sump into compost; rinse the 5.0 L vessel and lines thoroughly with potable water; run an end-of-batch 500 g load-cell check; rinse the pH probe tip with distilled water (~30 mL/batch budgeted in Table 7) and store the probe wet in **3 M KCl**; and neutralize spent buffer cups or quarantined batches with sodium bicarbonate (NaHCO3) or agricultural lime to pH 6.0–8.0 before disposal. During the study, disposal follows the university's written waste procedure; after deployment, it follows a route confirmed in writing with the barangay, and no drain is used until then. Each discarded batch gets a disposal record (proposed): batch ID, reason, volume, pH before and after neutralizing, date, operator, and supervisor.
8. **Step 8 — Bottling, Shelf-Life, and Dual-Channel Dosing (10 min active):** Bottle harvest into 4 × 1 L clean, opaque, child-capped high-density polyethylene (HDPE) bottles labeled with batch ID, concentration in g Ca/L marked as estimated or titrated (12.76 g Ca/L is the design value), harvest date, 30-day cool-shaded expiry (a planning limit not yet tested for shelf life; discard if turbid, moldy, or sour; the sealed research batch for the seedling test follows its own 45-day limit and retesting rule in **Chapters 1–3**, Section 3.2.2), QR code, and **printed crop dilution ratio**. Two dilution rules must be kept apart. The fixed 1:500 recipe (3.0 mL per 1.5 L of water, D = 501, about 25.5 mg Ca/L) is used only with a titrated batch, as in the Objective 7 seedling test. The dilution calculator, used for an estimated batch, first raises the estimated stock concentration by 15% (Cstock = Cest × 1.15); for the same 25.5 mg Ca/L target it gives about 2.6 mL per 1.5 L, or about 1:575. The 1:500 spray is far weaker than the foliar calcium levels studied by Wu et al. (2025) and İkiz et al. (2024), and neither its safety nor its benefit has been tested with this product.

Table 5 maps core operational hazards across Steps 1–8 to their engineered controls and human-factors safeguards.

**Table 5**

*Operational Hazard-to-Control and Human-Factors Safeguard Mapping*

| **Operational Hazard** | **Control Mechanism and Human-Factors Safeguard** |
| --- | --- |
| **Unknown concentration causes foliar burn** | Soft sensor estimates g Ca/L; dilution calculator applies a 15% upward safety margin (Cstock = 1.15 × Cest), and the 1:500 (D = 501) working dilution of a titrated batch is well below the foliar calcium levels studied by İkiz et al. (2024) and Wu et al. (2025); leaf safety of this product, including its residual acid, is tested in Objective 7; printed dosing cards back up the mobile app. |
| **Sensor noise, vibration, or unflagged stirring corrupts readings** | Enforces 60 s default settling window (5 s target), 7-sample HX711 median, 5-point median pre-filter, and CWNA Kalman filter. Because the agitator stays locked at 0% and the motion flag is inactive, manual mixing occurs only at t = 0 followed by quiescent logging until Phase 2 agitation trials (Silva et al., 2026); mid-batch stirring bypasses motion gating and settling reset. |
| **Residual free acid (pH < 5.20), jitter masking, or uncalibrated lock** | Fail-closed monitoring finite state machine (FSM) with pH >= 5.20 floor (pHeq = 5.509) and candidate-review/recorded-completion dwell; deployment 100% gated on five applicable hardware gates (ADS1115 I2C + driver + 2:1 divider), DS18B20 ATC, HMI calibration/completion commissioning, non-volatile persistence, and power-resilience recovery. |
| **Chlorine gas (Cl2) or biological/dust exposure** | Zero-tolerance ban on NaOCl bleach near reactor/vinegar; **boiling-water + air-dry** primary sanitization; <= 3-day covered hold; mandatory **splash goggles, N95 mask, and nitrile gloves** during stripping/crushing. |
| **Jammed crusher, locked NC solenoid, or 19 L carboy overload** | **Physical mains plug-pull LOTO** (never software emergency-stop) before unjamming; **physical manual bypass ball valve** downstream of 80-mesh (177 µm) filter and locked 12 V NC solenoid; two-person/2 L pitcher decanting protecting the 5 kg cantilever HX711 load cell. |

---

**5. Maintenance, calibration, spare-parts, SLA schedule, and reconciled Barangay 173 MOOE**

Table 6 defines preventive maintenance, calibration, on-site spares, and post-graduation escalation SLA intervals for DualNode v1.

**Table 6**

*Preventive Maintenance, Calibration, Spare-Parts, and Escalation SLA Schedule (DualNode v1)*

| **Item** | **Interval** | **Operational Action and Reconciled Budget Basis** |
| --- | --- | --- |
| **pH probe calibration (4.01/7.00/10.00), ATC, and storage** | Every batch (4.01/7.00) + periodic 10.00 check | Two-point pH 4.01/7.00 calibration (~30 mL discardable cups; replace stock every 15 batches), periodic pH 10.00 linearity check (85–105% Nernst slope), **DS18B20 ATC**, distilled rinse, wet **3 M KCl** cap storage (₱32.50/batch = **₱780.00/yr**). Runtime HMI calibration and slope checks require closing **ADS1115 hardware + DS18B20 ATC + HMI commissioning** pre-handoff. |
| **pH probe replacement** | **min(150 batches, 12–18 months)** (12-mo schedule, 4 probes / 5 yr) | Dedicated **₱1,344.80/yr** reserve (4 probes × ₱1,681.00 over 5 yr; 12-month schedule in Years 1–4) at 24 batches/yr. Electrochemical pH probes lose accuracy and responsiveness over time (Fratz-Berilla et al., 2024); the replacement interval itself is a planning value. |
| **Load cell verification and annual calibration** | Every batch (tare / 500 g check) + **Annually** | Zero tare and 500 g check weight at batch start/end; annual metrological verification with A2 calibration kit (₱2,342.00 CAPEX). Runtime span calibration awaits **HMI calibration commissioning** (initial-baseline hardcodes 1.0). |
| **Inline 80-mesh filter, bypass ball valve, and sump** | Every batch (15–20 min CIP) | Disassemble, brush calcite/membrane sludge into compost, cycle and flush **manual bypass ball valve**, inspect O-ring gasket, and refit leak-tight. |
| **Mechanical spares and neutralizer** | Inspect every 10 batches; tubing every **50 batches / 12 mo** | Replace 4 mm × 6 mm silicone tubing (₱180/yr), 80-mesh gaskets (₱120/yr), and NaHCO3/lime neutralizer (₱100/yr) under the **₱400.00/yr** allowance. |
| **Crusher gearbox, blades, DS18B20, and relays** | Dry wipe every batch (**mains LOTO**); inspect every **25 batches** | Unplug mains (**physical LOTO**) before dry wipe; inspect 5840-31ZY blade fasteners, DS18B20 sheath seal, and 12 V relay/L298N terminals for acid corrosion. |
| **MicroSD card, 500 VA UPS, and cold-reboot check** | Monthly check; MicroSD replaced **annually** | Check microSD FIFO free blocks and run 500 VA UPS battery self-test monthly (₱300.00/yr reserve or Year-0 ₱1,500.00 greenfield; ~2–4 h practical ride-through on electronics only—never plug in a dehydrator); inspect HMI uptime/idle-safe state after power cycles (power-resilience and sequence-persistence gates required pre-handoff); replace Class 10 8 GB card annually (**₱200.00/yr**). |
| **Solenoid, on-site spares, and 24–48 h SLA handover** | Year 3 (₱420.00) + **On-site kit** | Stock 1 spare pH probe, 1 m silicone tubing, 1 80-mesh gasket, and 1 pre-imaged MicroSD card on site (< 1 h Mean Time to Repair [MTTR]). Graduating researchers support Year-1 commissioning, then transfer Tier-2 24–48 h escalation under MOA to the **Barangay 173 Agricultural Officer and Caloocan LGU IT / City Engineering custodian**. |

Replacing the prior underfunded ₱1,500.00/yr placeholder, Table 7 reconciles the exact itemized Barangay 173 fiscal cash MOOE aligned with Table 8 of the Financial Feasibility Study.

**Table 7**

*Itemized Barangay 173 Annual Fiscal Cash MOOE and Non-Vinegar/Non-Cloud Maintenance Schedule (DualNode v1, 24 Batches/Year)*

| **MOOE / Maintenance Line Item** | **Annual (₱/yr)** | **Monthly (₱/mo)** | **Itemized Basis** |
| --- | ---: | ---: | --- |
| pH probe calendar replacement reserve (12-mo schedule, 4 probes / 5 yr) | 1,344.80 | 112.07 | 4 probes × ₱1,681.00 over 5 yr (12-month replacement in Years 1–4 within min(150 batches, 12–18 mo)) |
| Calibration buffers (4.01/7.00/10.00), 3 M KCl, & rinse | 780.00 | 65.00 | 24 batches/yr × ₱32.50/batch (~30 mL discardable cups, probe distilled-water rinse, + stock) |
| Packaging (96 × 1 L opaque HDPE bottles + labels) | 1,920.00 | 160.00 | 24 batches/yr × 4 bottles (₱18.00 bottle + ₱2.00 label = ₱80.00/batch) |
| Mechanical spares and NaHCO3/lime neutralizer | 400.00 | 33.33 | 4×6 mm silicone tubing (₱180), 80-mesh gaskets (₱120), neutralizer (₱100) |
| MicroSD card annual replacement | 200.00 | 16.67 | 1 × 8 GB Class 10 card per year against flash wear |
| 500 VA surge-protected UPS reserve | 300.00 | 25.00 | Base model (₱1,500.00 / 5 yr, existing municipal UPS); greenfield Year-0 purchase shifts CAPEX to ₱16,088.00 and Cash MOOE to ₱10,773.17/yr |
| **Subtotal non-vinegar / non-cloud MOOE** | **4,944.80** | **412.07** | **Replaces underfunded ₱1,500.00/yr placeholder (+₱3,444.80/yr)** |
| Cane vinegar (4.0 L × 24 = 96.0 L/yr) | 3,124.95 | 260.41 | ₱618.48 / 19 L carboy (₱32.5516/L, ₱130.21/batch) |
| Electricity (active + 29 h DualNode standby) | 38.93 | 3.24 | Meralco rate (₱1.6223/batch = ₱0.1223 active + ₱1.5000 standby); excludes optional monsoon dehydrator (<= 80 °C, +₱2,500.00 CAPEX + +₱176.76/yr) |
| Backend cloud hosting, PostgreSQL, & push relay | 2,964.48 | 247.04 | Standalone deployed FastAPI / PostgreSQL 17 TLS service |
| **Total Barangay 173 Fiscal Cash MOOE (24 batches/yr)** | **11,073.17** | **922.76** | **Excludes ₱3,397.50/yr (1.5 h/batch minimum) imputed volunteer labor at ₱755.00/day (₱94.375/h; Wage Order No. NCR-28, Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026; Economic OPEX = ₱14,470.67/yr) and Year-3 ₱420.00 solenoid** |

*Note.* Printed cash lines sum to ₱11,073.16/yr due to centavo rounding on cane vinegar (₱3,124.9516/yr) and electricity (₱38.9342/yr); the exact unrounded total is ₱11,073.1658/yr (₱11,073.17/yr).

*Sensitivity impacts (Financial Feasibility Study Tables 9 & 15; Cost-Benefit Analysis Table 25):* Capitalizing the ₱1,500.00 500 VA UPS at Year 0 shifts CAPEX to ₱16,088.00, Cash MOOE to ₱10,773.17/yr, Economic NPV to ₱19,061.43, and Fiscal NPV to -₱57,242.32. Adding the optional <= 80 °C dehydrator (+₱2,500.00 CAPEX + +₱176.76/yr) shifts Economic NPV to ₱16,254.13 and Fiscal NPV to -₱60,049.62; pricing realistic 2.0–2.75 h/batch labor shifts Economic NPV to ₱15,131.12 (2.0 h) and ₱8,691.52 (2.75 h).

*Tiered future-trial deployment gate:* Empirical value retention must reach **>= 54.9%** at 2.5 h/batch or **>= 56.3%** at 2.75 h/batch, both with the monsoon dehydrator, and **>= 58.0%** (57.95% exact; ₱3,048.27 Economic NPV at 60% VR) under the **Full Simultaneous Operational Stack** (CAPEX ₱19,330.50 [base ₱14,588.00 + ₱1,000.00 upper DualNode + ₱1,242.50 kit + ₱2,500.00 dehydrator], OPEX ₱16,133.88/yr excluding discrete probes)—or **58.19% switching VR** (CAPEX ₱20,830.50, OPEX ₱15,833.88/yr, Economic NPV ₱2,685.50, PV(B) / PV(C) = 1.03, IRR = 14.8%), and so a gate of 58.2%, if Year-0 UPS is also capitalized inside the Full Stack (48.6% applies only if <= 1.5 h/batch labor is empirically confirmed).

---

**6. Operational workflow and operational risk assessment**

Figure 1 maps the eight-step manual operating workflow, monitoring triage pathways, and fail-closed quarantine gates under compile-time monitoring-only actuation lockout.

**Figure 1**

*End-to-End Eight-Step Barangay Operational Workflow, Monitoring Triage, and Fail-Closed Quarantine Pathways (Monitoring-Only Actuation Lockout)*

```mermaid
flowchart TD
    S1["1. Source Rinse, Boiling-Water Sanitize, and <= 3 d Hold (Zero Bleach / Reject Salted)"] --> S2["2. PPE (Goggles + N95) Strip/Dry (Solar or <= 80 C Dehydrator Isolated from UPS) + Mains LOTO Crush"]
    S2 --> S3["3. Load-Cell Tare, 500 g Check, Post-Commissioning pH Cal + ATC, 2 L Pitcher Pour (<= 5 kg Cell)"]
    S3 --> S4["4. Autonomous Monitoring FSM (t = 0 Mix, Quiescent Logging, 60 s SD FIFO, Durable Telemetry Sync)"]
    S4 --> S5{"5. Endpoint & Safety Gate Check (T < 45.0 C, pH >= 5.20 + Dwell, No Reboot)"}
    S5 -- "UPS Depleted / Cold Reboot" --> F1["initial-baseline Safe Boot -> Idle Safe (Batch ID Unset; Sequence-Collision Stall Risk) / Post-Recovery Gate: Quarantine & Neutralize"]
    S5 -- "pH < 5.20 or Uncalibrated/Jitter" --> F2["Safety-Hold Review: Do Not Dispense; Quarantine (Gated on Hardware, ATC & HMI Commissioning)"]
    S5 -- "All Gates Valid (Post-Commissioning)" --> S6["6. Recorded Completion (HMI Commissioned) -> Manual Bypass Ball Valve Drain via 80-Mesh Filter"]
    S6 --> S7["7. Post-Batch CIP (15-20 min), 500 g Check, 3 M KCl Probe Store, Neutralize Waste"]
    S7 --> S8["8. Bottle (4 x 1 L HDPE), QR + Printed Card (1:500 if Titrated; Calculator with 15% Margin if Estimated), 30-d Shelf Limit"]
```

*Note.* Steps 1–8 align 1:1 with Section 4 while compile-time monitoring-only lockout keeps the 12 V NC solenoid, crusher, and peristaltic pump disabled in v1. In initial-baseline firmware, runtime HMI pH/load-cell calibration and recorded-completion transition await HMI commissioning (plus the five applicable hardware gates and DS18B20 ATC), collision-free sequence/batch-ID sync awaits non-volatile persistence, and cold-reboot recovery/bad-clock escalation awaits power-resilience commissioning.

Table 8 catalogs the nine operational and human-factors risks (OR-01 to OR-09) with their engineered controls and recovery SOPs.

**Table 8**

*Operational Risk Register and Human-Factors Safeguards (OR-01 to OR-09)*

| **Risk ID** | **Operational / Human-Factors Hazard** | **Likelihood / Impact** | **Preventive Control and Recovery SOP** |
| --- | --- | --- | --- |
| **OR-01** | **Biological contamination** (*Salmonella*, mold, flies) on stored waste shells or unpreserved liquid concentrate | Medium / High | Rinse and **boiling-water + air-dry** sanitize at source (zero NaOCl near reactor); <= 3-day covered-pail hold (proposed limit, to be reviewed); nitrile gloves/handwashing; 30-day shaded HDPE expiry; discard turbid or malodorous batches. |
| **OR-02** | **Mains power outage (220 V AC), 500 VA UPS depletion, cold-reboot batch loss, and upload sequence-collision SD sync stall** (~29 h chicken, stirred benchmark; 63–89 h clean duck) | Medium / High | Dedicated **500 VA UPS** (~40–63 Wh usable -> ~4–12 h nominal, compressing to **~2–4 h practical ride-through** after ~5–10 W inverter tare and 2–3 yr SLA aging on telemetry-only load; strictly isolated from 300–500 W dehydrators). Schedule outside Meralco outages. Because initial-baseline Node 1 cold-reboots to idle-safe (batch ID unset, zeroed volatile sequence) without forwarded SNTP status—risking upload sequence-collision head-of-line SD stalls—**power-resilience recovery** and **non-volatile sequence/batch persistence** must close pre-handoff; operators inspect HMI uptime/state and quarantine/neutralize interrupted batches. |
| **OR-03** | **Glass pH probe drift, dry-out, or missing initial-baseline runtime calibration UI** (24 batches/yr) | High / Medium | Enforce min(150 batches, 12–18 months) replacement on a 12-month schedule (₱1,344.80/yr reserve, 4 probes / 5 yr), wet 3 M KCl storage, and 1 spare on site (< 1 h swap). Runtime HMI pH 4.01/7.00 calibration, 85–105% slope checks, and recorded-completion controls require closing **HMI calibration commissioning + ADS1115 hardware + DS18B20 ATC** pre-handoff. |
| **OR-04** | **pH sensor drift and pH >= 5.20 drain-gate margin compression** (pHeq = 5.509 vs. ±0.31 pH native ADC jitter) | **High / High** | Lowering the floor from 5.80 to **pH >= 5.20** removes the conflict in the ideal model only, which leaves a 0.31 pH margin (about 0.20 with the Davies correction, and about zero with the assumed ion pairing). The ±0.31 pH native ADC jitter is as large as the best case, and initial-baseline hardcoded 0.0/1.0 defaults force safety-hold review. Readiness is **100% gated on ADS1115 I2C wiring/driver (0.250 mV/LSB + 2:1 divider), DS18B20 ATC, and HMI calibration commissioning**; operators never override safety-hold review. |
| **OR-05** | **Crusher stall / dust inhalation / unsafe software-only LOTO** without motor-current sensor | Medium / High | Strip/dry membranes to < 0.5 g repeatability (Zhang et al., 2026); enforce 3–5 mm feed; mandate **physical mains plug-pull LOTO** (never software emergency-stop) before clearing jams; wear **splash goggles and N95 dust mask**. |
| **OR-06** | **Toxic chlorine gas (Cl2) from NaOCl + CH3COOH, acetic vapor, or NaOH exposure** | Low–Med / High | **Zero-tolerance ban** on NaOCl bleach near reactor/vinegar (boiling-water sanitization only); baffled lid venting ~31.16 L CO2 (>= 2 ACH room, spill tray); restrict NaOH pH >= 12 EDTA titration strictly to the university chemistry lab. |
| **OR-07** | **Monsoon moisture error from barangay sun-drying** skewing 134.2 g dry charge | High / Medium | 24 h covered mesh-rack drying **or optional <= 80 °C electric dehydrator/oven backup** (+₱2,500.00 CAPEX + +₱176.76/yr -> Economic NPV ₱16,254.13, Fiscal NPV -₱60,049.62; **dedicated 220 V AC wall outlet only, never the 500 VA UPS**), verified by crisp fracture and two readings >= 2 h apart within < 0.5 g repeatability. |
| **OR-08** | **Volunteer turnover (2.17–2.75 h/batch), manual bypass/stirring error, or smartphone exclusion** | Medium / Medium | Enforce 6-module 100%-pass rubric (Table 3); budget realistic 2.17–2.75 h/batch labor (2.0–2.75 h sensitivity -> NPV ₱15,131.12–₱8,691.52); enforce **manual bypass ball valve** and t = 0-only quiescent monitoring rules (mid-batch stirring bypasses motion gating); printed bottle labels and laminated cards remove smartphone/Android compatibility barriers. |
| **OR-09** | **Ergonomic 19 L (~19 kg) carboy handling and 5 kg cantilever HX711 load-cell shock-overload** | Medium / Medium–High | Require **two-person carry or wheeled dolly/floor cradle** for full 19 L (~19 kg) vinegar carboys; decant 4.0 L via a **2 L graduated PP pitcher (2 × 2.0 L pours)** with zero-shock loading so the 5 kg cantilever HX711 load cell is never overloaded or torqued. |

---

**7. Regulatory, compliance, and barangay governance position**

- **Solid Waste and Supplier Incentives:** Republic Act No. 9003 (2001) and MMDA Regulation No. 99-004 (MMDA, 1999) mandate source segregation and barangay Materials Recovery Facilities (BESWMC), making non-monetary canteen/bakery take-back viable because compliance supports Metro Manila business-permit renewal. Waste diversion is framed as statutory compliance rather than tipping-fee profit: one unit diverts 3.22 kg/yr (₱1.29/yr at ₱400/tonne, or ₱64.42/yr at ₱20/kg sensitivity), and an illustrative six-unit cluster diverts 19.32 kg/yr (₱7.73/yr, or at most ₱386.50/yr).
- **Fertilizer Jurisdiction and Research Boundary:** Under Republic Act No. 10068 (2010), organic-input oversight sits with the Department of Agriculture – Bureau of Agriculture and Fisheries Standards (DA-BAFS), while non-exempt fertilizers fall under the Fertilizer and Pesticide Authority (FPA) per Presidential Decree (PD) No. 1144 (1977). Because the team has not confirmed any organic authorization for this calcium acetate, and rules differ by country, Eggsfert claims only a **waste-derived, locally produced liquid calcium input**. Thesis output is used solely in the Objective 7 seedling test, under supervision and after recorded expert consultation (PD No. 1144 covers both manufacture and use of unregistered fertilizer, and how it applies to small internal research has not been confirmed with the FPA); post-thesis public or Local Government Unit (LGU) distribution requires separate FPA/DA-BAFS clearance.
- **Documentary Status and Pre-Handoff Readiness Gates:** The *Barangay Stakeholder Interview Guide* (September 15, 2026 baseline for **Barangay 173 [Bagumbong area], Zone 15, District 1, North Caloocan**) is **not** a signed MOA, SLA, or asset-transfer contract, and its ~1.5 h/batch staffing note reflects dry-season solar drying of pre-prepared shells rather than the full 2.17–2.75 h/batch budget. Post-thesis handoff requires closing the five applicable DualNode hardware gates, DS18B20 ATC, HMI calibration/completion commissioning, non-volatile sequence/batch persistence, and power-resilience recovery, plus passing the tiered future-trial VR gate (with the dehydrator, **>= 54.9%** at 2.5 h/batch or **>= 56.3%** at 2.75 h/batch; **>= 58.0%** [57.95% exact] Full Stack, or 58.2% with Year-0 UPS).
- **Asset Custody and Annual MOOE Appropriation:** Under Republic Act No. 7160 (1991) and Joint Memorandum Circular No. 1, s. 2020 (Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government [DBM-DOF-DILG], 2020), a formal **Barangay 173 Council MOA** must designate: (1) physical custody of the **₱14,588.00 DualNode prototype** (eligible under the 20% Development Fund alongside separate Year-0 provision for the ₱1,242.50 drying kit and optional ₱2,500.00 dehydrator); and (2) an annual General Fund MOOE appropriation covering **₱11,073.17/yr** fiscal cash cost (including ₱4,944.80/yr non-vinegar/non-cloud maintenance)—or **CAPEX ₱16,088.00 / Cash MOOE ₱10,773.17/yr** if the ₱1,500.00 500 VA UPS is greenfield-purchased at Year 0, plus +₱176.76/yr if the dehydrator is operated.
- **Post-Graduation Escalation SLA and RA No. 10173 Data Privacy Custody:** The council MOA must name primary and backup certified operators and formalize a **post-graduation 24–48 h escalation SLA**, transferring Tier-2 hardware/backend support from graduating researchers to the **Barangay 173 Agricultural Officer and Caloocan LGU IT / City Engineering custodian**. Under **Republic Act No. 10173 (2012)**, the **Research Lead / System Administrator** serves as DPO custodian during thesis validation (with coded BRG-Gxx records purged/anonymized upon graduation), transferring deployment DPO custody to the **Barangay 173 Secretary (or designated Caloocan LGU DPO)** under written informed consent.

---

**8. Summary of findings**

Table 9 synthesizes operational feasibility readiness across all eight Barangay 173 deployment dimensions.

**Table 9**

*Operational Feasibility Readiness Summary Across Key Dimensions (Barangay 173 DualNode v1)*

| **Dimension** | **Assessment** |
| --- | --- |
| **Staffing and time budget** | **Conditionally Feasible** — realistic **2.17–2.75 h/batch** volunteer time (1.0–1.5 h prep + 1.17–1.25 h active attendance including 15–20 min CIP; 2.0–2.75 h sensitivity -> Economic NPV ₱15,131.12–₱8,691.52 vs. 1.5 h baseline ₱19,424.19), backed by optional <= 80 °C monsoon dehydrator (+₱2,500.00 CAPEX, +₱176.76/yr, isolated from UPS) and tiered future-trial VR gate (**>= 54.9% / >= 56.3% / >= 58.0%**). |
| **Skill and accessibility** | **Conditionally Feasible (Gated on HMI Commissioning)** — six trainable modules verified via a 100%-pass competency rubric (Table 3; runtime pH/load-cell calibration and recorded-completion controls gated on HMI + hardware + ATC commissioning), plus printed bottle labels and laminated dosing cards alongside the mobile app (Android 7.0+ through Android 16). |
| **Power and siting** | **Binding Constraint (Gated on Power-Resilience & Persistence Commissioning)** — continuous 220 V AC (~29 h chicken, stirred benchmark; 63–89 h duck) backed by a dedicated **500 VA UPS** (~2–4 h practical ride-through on electronics only; dehydrators strictly isolated; greenfield Year-0 CAPEX ₱16,088.00). Power-resilience and sequence-persistence gates must close before handoff, alongside baffled CO2 venting, spill tray, and bleach-free siting. |
| **Connectivity** | **Conditional (SD/UPS Buffered)** — 60 s persistent microSD FIFO logging (4,096 records = ~68.27 h; 50-record RAM fallback = 50 min) and durable HTTPS ingestion (32-bit CRC32 checksum, verified server commit acknowledgment), while 2.4 GHz Wi-Fi remains required for post-blackout SNTP upload gating and non-volatile sequence/batch persistence is required to prevent upload sequence-collision head-of-line SD stalls. |
| **pH endpoint and calibration readiness** | **Not Ready — 100% Gated on Hardware Gates + DS18B20 ATC + HMI Commissioning** — the **pH >= 5.20** floor removes the conflict with the old 5.80 floor in the ideal model only (pHeq = 5.509); a real batch may finish near or below 5.20, and ±0.31 pH native ADC jitter is as large as the ideal-model margin of 0.31 pH (smaller once ionic strength and ion pairing are counted), initial-baseline hardcoded defaults latch safety-hold review, and Node 1 lacks I2C bus wiring definitions and an ADS1115 driver; closing ADS1115 (0.250 mV/LSB + 2:1 divider), DS18B20 ATC, and HMI commissioning is mandatory pre-deployment. |
| **Maintenance and spares** | **Conditionally Feasible** — min(150 batches, 12–18 months) probe cap funded on a 12-month schedule (4 probes / 5 yr = ₱1,344.80/yr) within **₱4,944.80/yr** non-vinegar/non-cloud MOOE, < 1 h on-site spare swap, and 24–48 h post-graduation LGU/Barangay SLA. |
| **Safety and biosafety** | **Managed Under Monitoring Lock** — boiling-water + air-dry sanitization, zero-tolerance **NaOCl + CH3COOH Cl2 ban**, mandatory splash goggles + N95 mask, **physical mains plug-pull LOTO**, **two-person/2 L pitcher carboy decanting** protecting the 5 kg load cell (OR-09), **manual bypass ball valve**, quiescent t = 0 monitoring until Phase 2 agitation trials, university-only NaOH titration, and compile-time actuation lockout. |
| **Governance** | **Pending Post-Proposal MOA, Economic Gate & Commissioning Gates** — possible in **Barangay 173, North Caloocan** under RA No. 7160, DBM-DOF-DILG JMC No. 1 s. 2020, RA No. 9003 / MMDA Reg. 99-004, PD No. 1144 / RA No. 10068, and RA No. 10173 once commissioning gates and the tiered future-trial VR gate (**>= 54.9% / >= 56.3% / >= 58.0%**) pass and a council MOA formalizes ₱14,588.00 custody (₱16,088.00 greenfield UPS), **₱11,073.17/yr** Cash MOOE (₱10,773.17/yr greenfield), 24–48 h SLA, and DPO ownership. |

---

**References**

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In *British Pharmacopoeia 2025*. Medicines and Healthcare products Regulatory Agency.

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In *Proceedings of the 2023 IEEE 9th World Forum on Internet of Things (WF-IoT)* (pp. 1–6). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Ďud’ák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. *IEEE Sensors Journal*, *23*(24), 31178–31195. https://doi.org/10.1109/jsen.2023.3328357

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. *Heliyon*, *10*(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In *2024 IEEE 22nd International Conference on Industrial Informatics (INDIN)* (pp. 1–6). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2026). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. *Fluid Phase Equilibria*, *600*, Article 114546. https://doi.org/10.1016/j.fluid.2025.114546

İkiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. *BIO Web of Conferences*, *85*, Article 01003. https://doi.org/10.1051/bioconf/20248501003

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and *Salmonella* adherence in table eggs. *Foods*, *10*(11), Article 2559. https://doi.org/10.3390/foods10112559

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Liu, D., Liao, X., Ouyang, S., & Li, C. (2022). Combined EEMD with a novel flexible wavelet threshold function for weighing signal denoising approach. *Journal of Sensors*, *2022*, Article 5314532. https://doi.org/10.1155/2022/5314532

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. *AlQalam Journal of Medical and Applied Sciences*, *8*(2), 576–580. https://doi.org/10.54361/ajmas.258207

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

**Methodological and Local Market Rate Sources (August 2026)**

- **Utility Tariff:** Manila Electric Company (Meralco) August 2026 Metro Manila residential schedule (~₱14.73/kWh composite benchmark, kept as a planning rate; the published overall rate for a typical household was ₱14.7833/kWh; ₱1.6223/batch = ₱0.1223 active + ₱1.5000 29 h DualNode standby; +₱176.76/yr for 12 wet-season dehydrator batches at 1.0 kWh/batch).
- **Local Reagent, Probe, Packaging, and Equipment Benchmarks:** Metro Manila August 2026 retail quotes for 4.5% w/v cane vinegar (₱618.48 / 19 L carboy = ₱32.5516/L), PH-4502C + E201-BNC kit (₱2,078.00; replacement probe ₱1,681.00), pH 4.01/7.00/10.00 buffers, 3 M KCl, and rinse (₱32.50/batch = ₱780.00/yr), 1 L opaque HDPE bottles (₱18.00) + labels (₱2.00 = ₱1,920.00/yr), optional <= 80 °C dehydrator/oven (₱2,500.00), and 500 VA UPS (₱1,500.00 / ₱300.00/yr reserve).
- **Cloud Infrastructure and Institutional Analytical Rates:** Standalone FastAPI / PostgreSQL 17 TLS cloud hosting and push relay (₱2,964.48/yr); DOST-ITDI metrological calibration reference schedule (A2 = ₱2,342.00); and UPLB CAFS-IPB Analytical Services Laboratory atomic absorption spectroscopy (AAS) per-sample schedule (₱1,950.00 for three samples vs. earlier ₱4,750.00 bundled quote). Companion modeling appears in Chapters 1–3, the Cost-Benefit Analysis, the Financial Feasibility Study, the Market Feasibility Study, and the Multi-Species Feasibility Cross-Examination.
