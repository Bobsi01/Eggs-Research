**TECHNICAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

**Study Stage (Pre-Commissioning Proposal):** initial-baseline edge firmware, IEEE-754 binary64 stoichiometry, CWNA Kalman filtering, 7-state monitoring FSM, microSD FIFO logging, and FastAPI/PostgreSQL ingestion are verified against source code. Physical integration, ADS1115/ATC wiring, wet EDTA titration, kinetic calibration, and the four-week 50-pot tomato seedling test remain unexecuted Phase 2 deliverables.

---

This study evaluates pre-commissioning technical feasibility for **Eggsfert**, an IoT smart reactor converting waste chicken eggshells (*Gallus gallus domesticus*) and 4.5% w/v Philippine cane vinegar (*Suka ng Tubo*) into liquid calcium acetate fertilizer with an estimated concentration that is checked by titration. Technical feasibility is assessed across four engineering pillars:

1. **Edge Autonomy:** Local ESP32-S3 state estimation and 7-state FSM gating independent of cloud connectivity, under monitoring-only actuation lockout.
2. **Stoichiometry & Soft Sensing:** Gravimetric CO2 tracking (0.9107 g Ca / g CO2) with bounded evaporation, dissolved CO2, vibration, thermal drift, and pH noise.
3. **Safety Interlocks:** CWNA Kalman filtering paired with fail-closed 45.0 °C thermal and pH >= 5.20 drain-valve safety gates.
4. **Offline & Agronomic Safety:** Durable microSD buffering and conservative 1.15x floor-rounded dilution guidance pending EDTA validation and the seedling test.

---

**Executive Summary**

- **DualNode v1 Architecture & Edge Autonomy:** Governing v1 **DualNode** pairs radio-free Node 1 (ESP32-S3-DevKitC-1 N16R8) with Node 2 (4.0-inch ST7796S HMI, authenticated NimBLE 5.0 BLE, TLS HTTPS over 460,800 bps CRC16 UART1) with zero pin collisions (Ledger 1 A1 PHP 12,246.00; deployed unit CAPEX PHP 14,588.00), resolving legacy SingleNode GPIO 18/38 conflicts. Running control on the edge device, without relying on the cloud, follows the general approach of Guo et al. (2024).
- **Stoichiometry & Apparent Mass-Loss Soft Sensing:** Reacting 134.2 g chicken shell (95% CaCO3) in 4.0 L cane vinegar (4.5% w/v) yields up to 51.0515 g Ca (12.76 g Ca/L) and 56.06 g CO2 over ~29 h at 1,000 rpm (Silva et al., 2026); the duration without stirring is unmeasured. A CWNA Kalman filter tracks mass loss, pending rate-limit tuning (from measured end-of-reaction and blank-run rates) and evaporation calibration.
- **Safety Interlocks & Monitoring Lockout:** Physical actuation stays compile-time locked disabled (monitoring-only actuation lockout) until DualNode hardware, ADS1115 with 2:1 divider, DS18B20 ATC, HMI completion wiring, and validation gates close. Edge firmware enforces a 45.0 °C thermal hold and a separate pH >= 5.20 drain-valve floor beneath the modeled equilibrium (pHeq ~ 5.51 ideal, ~ 5.40 with the Davies correction). The model leaves out calcium-acetate ion pairing, which could lower the pH to about 5.20 with an assumed association constant, so no margin is guaranteed and the measured pH decides release.
- **Offline Resilience & Dilution Validation:** A 4,096-record microSD FIFO (~68.27 h at 60 s) advances only after HTTP 200 PostgreSQL commit, requiring non-volatile sequence/batch persistence and 500 VA UPS backup. Dilution applies 1.15x floor-rounded dosing, gated by 30-batch Patton-Reeder EDTA titration (<= 10% MAPE) and a four-week 50-pot RCBD tomato seedling test.

---

**1. System architecture**

Figure 1 illustrates the four-tier Eggsfert hardware, edge-controller, network-relay, and cloud-persistence architecture.

```mermaid
flowchart TB
    subgraph Physical["Physical & Edge Layer (Governing v1 DualNode: Node 1 ESP32-S3-DevKitC-1 N16R8)"]
        S["Sensors: 5 kg Load Cell + HX711 (10/80 Hz), pH (PH-4502C / ADS1115 + 2:1 Div), DS18B20"] -->|"100 Hz Poll / 0.5 Hz (2 s) HMI / 60 s Persistent Log"| DSP["5-Point Median + CWNA Kalman Filter + Streaming Replay (pH Window 512, Over-Temp >= 45 C) + 7-State FSM"]
        DSP -->|"60 s Persistent Log + Start (Completion Unwired: HMI Gate)"| SD["MicroSD-Primary Batch Logger: Bounded FIFO (4096 Rec, Safe Compaction) / 50-Rec RAM Fallback (50 min)"]
    end

    subgraph Net["Edge HMI & Gateway Layer (Node 2 ESP32-S3-DevKitC-1 N16R8: Wi-Fi 2.4 GHz / Authenticated BLE Relay)"]
        HMI["Node 2 4.0-in ST7796S LVGL HMI (UART1 460.8 kbps CRC16)"] <-->|"On-Node UI & Gateway Queue (Start / Emergency Hold / Status)"| GW["Node 2 Cloud Sync (256 KiB PSRAM, TLS 1.2+ HTTPS) / BLE Gateway (NimBLE 5.0)"]
    end

    subgraph Cloud["Cloud Application Layer (FastAPI + PostgreSQL 17)"]
        API["FastAPI Backend (Argon2id + Opaque Sessions + Device Bearer)"] -->|"Commit Telemetry Record Before ACK"| DB["PostgreSQL 17 Persistence & Batch Analytics"]
    end

    subgraph UI["User-Facing Layer"]
        MOB["Web Admin (React 19) & Target Mobile Clients (Dilution Ratio)"]
    end

    DSP -->|"Advisory State Only (UART1 460.8 kbps CRC16; Actuation Disabled; Drain Floor pH >= 5.20)"| HMI
    SD -->|"UART1 Log Record Frame"| GW
    GW -->|"TLS HTTPS Durable Telemetry Ingestion Endpoint"| API
    API -->|"HTTP 200 Durable Commit + CRC32 Match"| GW
    GW -->|"Log ACK Advances SD Cursor"| SD
    GW -.->|"Stateless Parity Check: Algorithm Replay Endpoint (<= 500 Samples); Target: MQTTS"| API
    DB -->|"HTTPS REST"| MOB
```

*Figure 1. Four-tier Eggsfert architecture separating durable telemetry ingestion (advancing the microSD FIFO cursor only after HTTP 200 commit) from stateless algorithm replay and target MQTTS extensions. Endpoint evaluation runs on Node 1 without autonomous drain commands. Live completion-recording UI/IPC wiring awaits the HMI commissioning gate, 45.0 °C thermal hold and 512-sample streaming mode await backend parity sync (500-sample server cap), and Node 2 relays authenticated BLE commands using pre-flashed read-only NVS credentials.*

**Hardware, Evidence, and Commissioning Release Gates:** Physical actuation remains locked disabled (monitoring-only actuation lockout) until all five applicable DualNode hardware gates, DS18B20 ATC, experimental validation gates, and commissioning gates close. Installation at the barangay follows the conditions in Table 3.7.2 of Chapters 1 to 3:

| **Gate / Milestone** | **Engineering / Evidence Scope & Disposition** |
| --- | --- |
| **Hardware Gate 1: pH Acquisition & Divider** | PCB/BOM sign-off and precision 2:1 voltage divider (0–2.50 V) + ADS1115 I2C pH acquisition (SDA/SCL pins and driver currently Proposed on Node 1), paired with DS18B20 ATC. |
| **Hardware Gate 2: Load-Cell Span & Capacity** | Gross/dynamic load capacity and calibrated 0–5 kg multi-point operating range (prior bench run verified only 300.8 g). |
| **Hardware Gate 3: Venting & Containment** | Gas/foam venting, headspace freeboard, and receiving-vessel containment procedure (5.0 L vessel, 4.0 L working charge). |
| **Hardware Gate 4: Crusher Stall & Shutdown** | Crusher motor-current stall detection, valve position feedback, and independent hardware shutdown (no stall sensor in v1). |
| **Hardware Gate 5: Relay Fault & E-Stop** | Separately powered relay fault behavior, power sequencing, and physical NC emergency-stop input (GPIO 8, hardware not yet installed). |
| **Hardware Gate 6: Legacy SingleNode Expander** | Concurrent wiring via PCF8574 I2C relay expander + PCB trace cuts on GPIO 18/38; applies to **legacy SingleNode only** (**N/A on DualNode**, zero pin collisions). |
| **Experimental Gate 1: Reagent Assay** | Total acidity, composition, density, and lot characterization for 4.5% w/v Philippine cane vinegar. |
| **Experimental Gate 2: Feedstock Assay** | Dry carbonate fraction and acid-consuming impurities versus the 95% CaCO3 chicken eggshell baseline. |
| **Experimental Gate 3: Load-Cell Creep & Tuning** | Gain, noise, thermal drift, 30 h (>90 h duck) creep, motion-flag wiring, quiescent vs. 1,000 rpm stirred runs (Silva et al., 2026; 200,000 s timeout risk), and Kalman rate-limit tuning (from measured end-of-reaction and blank-run rates). |
| **Experimental Gate 4: pH & Evaporation** | Buffer calibration, ADS1115 + 2:1 divider gain, DS18B20 Nernst ATC, electrode fouling, and blank-run evaporation calibration. |
| **Experimental Gate 5: Aqueous CO2 & Nuisance Bounds** | Evaporation, the combined correction R of Chapter 3 (mainly dissolved CO2, with small aerosol and drift terms), and the liquid-volume check gating live calcium estimates. |
| **Experimental Gate 6: Kinetics & Endpoint** | Reactor geometry, wetting, agitation, kinetic identification (Arrhenius, scalar recursive least squares, ETA), and Kalman endpoint verification. |
| **Experimental Gate 7: EDTA Titration Validation** | Triplicate Patton-Reeder (CAS 3737-95-9, pH >= 12) EDTA titration matrix recovery, blanks/spikes, <= 10% MAPE over 30 paired batches, and empirical kσ dilution check. |
| **Experimental Gate 8: Leaf-Safety & Application-Route Test** | Formulation, product pH/EC, and the replicated four-week Objective 7 RCBD tomato seedling test (50 pots planned; 40 if the commercial spray is dropped) comparing leaf spray with soil application at equal calcium. Fruit yield and value retention need a future full-season trial. |
| **Experimental Gate 9: Multi-Species Exclusion/Validation** | Supplementary clean quail, clean unsalted duck, and salted/*balut* exclusion/validation (disabled until separately validated). |
| **Experimental Gate 10: Archival Provenance** | Server roadmap gate for unverified upstream extracts and historical simulation claims (separate from firmware actuation gates). |
| **Commissioning Gate: HMI Calibration & Completion** | Wire Node 2 runtime 4.01/7.00 pH and load-cell calibration (replacing 1.0 / 0.0 mV defaults; adding 85–105% Nernst slope guard) and wire the recorded-completion command and live callers (currently 0 callers). |
| **Commissioning Gate: Non-Volatile Sequence & Batch ID** | Persist Node 1 sample sequence and Node 2 monotonic batch IDs in non-volatile storage across reboots to prevent HTTP 409 head-of-line SD sync stalls. |
| **Commissioning Gate: Power Resilience & Cold-Reboot** | True 500 VA UPS (~2–4 h practical ride-through after 5–10 W tare and 2–3 yr SLA fade), local-LAN clock sync (bypassing silent public NTP block), and cold-reboot recovery. |

---

**2. Soft sensing, stoichiometry, and sensor physics limitations**

The reaction follows the stoichiometric acid-carbonate balance (molar masses: CaCO3 = 100.086, CH3COOH = 60.052, CO2 = 44.009, Ca = 40.078 g/mol):

CaCO3(s) + 2 CH3COOH(aq) -> Ca(CH3COO)2(aq) + H2O(l) + CO2(g)

Each mole of evolved CO2 (44.009 g) corresponds to 1 mol of dissolved Ca2+ (40.078 g, or 0.9107 g Ca / g CO2). Processing 134.2 g dried chicken shell (95% CaCO3, 1.2738 mol) in 4.0 L cane vinegar (4.5% w/v, 2.9974 mol, 180.00 g CH3COOH) yields up to 51.0515 g Ca (12.76 g Ca/L) and 56.06 g CO2, leaving 27.01 g unreacted acetic acid (15.01% of charge; 17.66% stoichiometric excess). Seven physical failure modes must be bounded:

| **Threat to the estimate** | **Physical mechanism and quantitative impact** | **Implemented baseline vs. target mitigation (Phase 2 Calibration Gates)** |
| --- | --- | --- |
| **1. Evaporation counted as CO2** | Over the ~29 h 1,000 rpm stirred benchmark (Silva et al., 2026), water and volatile acetic acid (Hsieh et al., 2026) evaporate continuously via rEvap = 1000 × A × h × (fSol × es(Tliq) − RH × es(Tamb)), where rEvap is the evaporative mass-loss rate (g/s), 1000 converts kg/s to g/s, A is exposed liquid surface area (m²), h is the mass-transfer coefficient (kg/(m²·s·kPa)), fSol is the dimensionless solution vapor-pressure depression factor, es(Tliq) and es(Tamb) are saturation vapor pressures at liquid and ambient temperatures (kPa), and RH is dimensionless relative humidity (0–1). Even a 0.2 g/h synthetic rate accumulates **5.8 g over 29 h (10.3% of 56.06 g CO2)**, enough by itself to exceed <= 10% MAPE, and reaches 11.11 g (19.8%) at the 55.56 h timeout. | **Target:** Matched-stirring blank-run evaporation calibration (plus optional DHT22/SHT31 ambient T/RH) subtracted as ΔmCO2(k) = ΔmTotal(k) − ∫0..k rEvap dτ. **Current Firmware:** Evaporation helper is unwired; replay passes raw baseline minus median mass, keeping live calcium unavailable. |
| **2. Aqueous CO2 supersaturation (early-batch lag)** | By Henry's law (Hcp ~ 3.3×10⁻⁴ mol/(m³·Pa)), 4.0 L at 1 atm CO2 dissolves ~0.0334 mol/L, retaining **~5.88 g CO2** (~10.5% of 56.06 g) in solution before degassing. Bicarbonate adds to this, for a total of about 6.5 to 7.0 g at pH 5.2 to 5.5 (pKa 6.35 and an assumed bicarbonate activity coefficient of 0.72; 6.3 to 6.7 g if activity is ignored). | **Impact:** Gravimetric loss underestimates dissolved Ca until the CO2 escapes; at the endpoint any CO2 still in solution has the same effect. The combined correction R in Equation (4) of Chapter 3, measured in the commissioning runs, is meant to cover this. Live calcium waits on empirical nuisance bounds (reporting wide inventory intervals), and ETA evaluates from t >= 2 h onward. |
| **3. Crusher / agitator vibration & mixing SOP** | Motor vibration on a shared chassis disturbs load-cell readings (Varma N et al., 2025, use digital filters to suppress it), while unflagged stirring disturbs gravimetric mass readings. | **Baseline & initial-baseline SOP:** Replay enforces a 60 s default (5 s target) settling window, 5-point median pre-filter, and 7-sample driver median (team design; Liu et al., 2022, and Kok et al., 2024, treat weighing noise with other methods). Because firmware hardcodes the motion flag inactive, initial-baseline trials mix manually at t = 0 and run **quiescently** (agitator PWM = 0%), risking the 200,000 s (55.56 h) timeout until Phase 2 calibrates intermittent agitation. |
| **4. Load cell thermal drift & 24–89 h creep** | Aluminum single-point cells exhibit temperature-field zero/span drift (Zhuang et al., 2024) and sustained-load viscoelastic creep and hysteresis (Dizdar et al., 2022). | **Bench Reality:** Prior testing logged only a 60 s plateau at **300.8 g** (66,456 raw counts; 176 counts = **0.797 g p2p noise** at factor 220.931; 0.26% spread; ~15x below a ~4.5 kg reactor) plus a 60 s tare (+6.8 mean counts, +5.4 counts/sample drift). Node 1 defaults (1.0 / 0.0 mV) force mass-invalid and pH-invalid flags on boot. Full **0–5 kg span**, thermal compensation, and **30 h (>90 h duck) creep** tests remain open. |
| **5. pH ADC resolution, Nernst slope, & fouling** | Native ESP32-S3 12-bit ADC resolves ~0.806 mV/LSB vs. 3.3 V ADS1115 (+/- 4.096 V PGA FSR, 15 magnitude bits = 32,768 codes, 0.125 mV/LSB ADC pin; Texas Instruments, 2024, Literature No. SBAS444E; Pawłowski et al., 2023; Fishta & Fiori, 2024). A **precision 2:1 divider** (0–5.0 V -> 0–2.50 V <= 3.6 V VDD max) yields **0.250 mV/LSB sensor-referred** (2.37x finer than 0.59 mV / 0.01 pH, though true 0.01 pH depends on front-end ENOB across LM358 noise and 5 V ripple). SingleNode GPIO 7 bench testing (10/15 kOhm divider) hit 22 mV peak-to-peak jitter (+/- 0.31 pH at 35.5 mV per pH, that is, 59.2 mV per pH through the 0.60x divider; the board's real gain must be measured), exceeding the ~0.20 pH Davies margin, alongside electrode fouling (Beard et al., 2023; Fratz-Berilla et al., 2024). | **Bench & Wiring Reality:** The PH-4502C driver averages 20 samples (0.2 s at 100 Hz), accepts any > 1.0 mV span without an 85–105% Nernst slope guard, omits DS18B20 ATC, and defaults to 0.0 mV on Node 1. Node 1 pin definitions do not yet declare I2C SDA/SCL pins or an ADS1115 driver (Proposed). Wiring ADS1115 + 2:1 divider, ATC, HMI calibration, and cleaning SOPs is mandatory. |
| **6. TDS/EC probe non-selectivity** | Commercial EC/TDS probes assume NaCl mobility, whereas reactor broth is a concentrated Ca(CH3COO)2 + CH3COOH buffer whose conductivity saturates non-linearly and shifts with NaCl impurities. | **Design Boundary:** In-situ EC/TDS is excluded as a concentration estimator; gravimetric CO2 loss, pH, and Patton-Reeder EDTA titration govern calibration, and rinse EC cannot verify salted-duck NaCl removal. |
| **7. Ultrasonic level interference (DualNode)** | Optional Node 1 ultrasonic level sensing (GPIO 1/2) faces CO2 foam, acidic mist condensation, and CO2-enriched headspace altering speed of sound (driver assumes fixed 0.01715 cm/µs at ~20 °C). | **Implemented Guard:** Ultrasonic level sensing defaults to disabled in firmware until foam and temperature compensation are bench-verified. |

---

**3. The state estimator, specified against audited code**

The CWNA linear Kalman mass-loss filter, 7-state monitoring FSM, and 21 calculation primitives match across the backend server and IoT firmware in IEEE-754 binary64 precision. By contrast, the 45.0 °C over-temperature hold and streaming mode (512-sample pH window and circular pH-slope ring bypassing the 500-sample halt for ~29 h runs while preserving 500-sample replay parity) are **IoT firmware extensions** pending backend parity sync.

| **Element** | **Audited Codebase Specification (Kalman Mass-Loss Filter / Replay Engine)** |
| --- | --- |
| **State vector** | x = [filtered mass loss (g), loss rate (g/s)]ᵀ (hourly rate = rate × 3600 reported externally). |
| **Initial covariance P0** | diag(0.1 g², 1×10⁻⁵ g²/s²). |
| **Transition model F** | Constant-velocity transition [[1, dt], [0, 1]] over variable step dt (s). |
| **Measurement model H** | H = [1, 0] observing 5-point median-filtered apparent mass loss (baseline − 5-point median mass). |
| **Control matrix B** | Null (dosing and crushing trigger FSM holds and estimator reset rather than entering B). |
| **Measurement noise R(z)** | Measurement variance = 0.04 g² in live and synthetic config (σ = 0.2 g, consistent with 0.5 g resolution). |
| **Process noise Q(dt)** | Scalar CWNA q = 1×10⁻⁶ g²/s³ in both server and firmware live config: Q(dt) = q × [[dt³/3, dt²/2], [dt²/2, dt]]. *(Supersedes earlier diagonal approximation.)* |
| **Tuning & uncertainty** | Initialized from instrument variance and calibrated against titrated endpoints (Liu & McAuley, 2025; Schiemer et al., 2023). Progress percentage tracks filtered mass loss, while live calcium and ETA stay unset (server reports scientific algorithm not implemented) until Phase 2 calibration. |
| **Shipped rate-limit commissioning defect** | At R(z) = 0.04 g² and q = 1×10⁻⁶ g²/s³, steady-state **rate SD = 17.19 g/h** at dt = 2.0 s and **21.85 g/h** at dt = 60.0 s against a 30.0 g/h limit (\|rate\| + rate SD < 30.0). Because a 56.06 g CO2 batch over ~29 h at 1,000 rpm (Silva et al., 2026) averages **~1.93 g/h**, any live rate below 12.81 g/h (2 s) or 8.15 g/h (60 s) passes once the filter has settled, leaving endpoint gating driven by pH slope alone. Retuning q and setting the rate limit from measured end-of-reaction and blank-run rates is mandatory. Startup has a different uncertainty and is tested separately. A fixed 2 g/h is not adopted: either rate SD alone is larger than it, and even without the uncertainty it would be met at only about 78% conversion (first-order curve reaching 99% at 29 h). |
| **Active vs. unwired helpers** | **Active:** 5-point median, CWNA Kalman filter, OLS pH-slope windows, 7-state FSM, >= 45.0 °C thermal hold, and pH >= 5.20 drain-valve interlock. **Unwired placeholders:** evaporation formula, scalar recursive least squares, Arrhenius correction (24,500 J/mol = 24.5 kJ/mol server default), live calcium, ETA, and inactive motion flag. |
| **Discontinuities** | Restarts, over-temperature (T >= 45.0 °C), mass transfers, active motion, hard faults, or excessive time gaps trigger safety-hold review or latched fault and reset the estimator. |

---

**4. Thermal behavior, deterministic monitoring FSM, and candidate safety interlocks**

Control executes as a deterministic 7-state monitoring FSM (safe boot, idle-safe, active monitoring, candidate review, safety-hold review, latched fault, and recorded completion) with physical actuation compile-time locked disabled (monitoring-only actuation lockout) until all applicable DualNode hardware, DS18B20 ATC, experimental validation, and commissioning gates close. Startup configuration on both DualNode Node 1 and legacy SingleNode loads 134.2 g shell, 0.95 carbonate fraction, 45.0 g/L acetic acid, 4.0 L volume, streaming mode enabled, and 45.0 °C maximum temperature.

| **Condition** | **Candidate threshold / design gate** | **Audited firmware status vs. target behavior** |
| --- | --- | --- |
| **Kinetic rate correction** | k(T) = A × exp(−Ea / (R × T)), where A is the pre-exponential factor, Ea is activation energy (J/mol), R = 8.314 J/(mol·K), and T is absolute temperature in Kelvin (K); provisional Ea = 42 kJ/mol prior (24.5 kJ/mol server default; Raiymbekov et al., 2024) | **Primitive ready, unwired in replay.** Firmware and server accept activation energy (J/mol) at runtime, with 24,500 J/mol illustrative server default. Raiymbekov et al. (2024) report 14.69 kJ/mol (formic) and 35.78 kJ/mol (citric) on carbonate ore; Eggsfert treats 42 kJ/mol strictly as a provisional prior until cane-vinegar/avian CaCO3 kinetics are fitted. |
| **Thermal warning and hold** | T >= 45.0 °C fail-closed over-temperature ceiling | **Implemented in edge replay (pending server parity sync):** The 45.0 °C limit is a design choice: more water and acetic acid evaporate as temperature rises, so blank runs made at room temperature no longer apply. Replay flags over-temperature, marks validity false, and latches safety-hold review while T >= 45.0 °C. Cooling below 45.0 °C is only one of the conditions for release; valid readings and operator acknowledgment are also needed. |
| **pH drain release floor & Davies reconciliation** | pH >= 5.20 drain-valve actuator interlock (candidate review or recorded completion) | **Updated in firmware adapter:** Pure 5% w/v calcium acetate is pH 7.2–8.2 (British Pharmacopoeia Commission, 2025), whereas ideal Henderson-Hasselbalch (pKa = 4.756) on the 134.2 g baseline yields **pHeq = 5.51 (5.509)**. Applying **Davies ionic-strength correction** ([Ca²⁺] ~ 0.318 M, [CH3COO⁻] ~ 0.637 M, **I ~ 0.955 M**) lowers equilibrium to **pHeq ~ 5.40 (5.403)**, leaving only **~0.20 pH** above the pH >= 5.20 floor (and possibly less, because ion pairing is not modeled)—smaller than +/- 0.31 pH native ADC jitter—making ADS1115 + 2:1 divider and ATC mandatory. |
| **Candidate completion vs. drain gate & unwired UI/IPC** | Stable rate + stable pH slope + T < 45.0 °C (FSM) vs. pH >= 5.20 (drain valve only) | Candidate review requires no over-temperature, stable pH slope, and \|rate\| + rate SD < rate limit (non-discriminating at 30.0 g/h until tuned) across a 300 s dwell (min 6 samples). Although recorded completion is an administrative event without a pH check, **its request method has zero callers and no inter-node command**, leaving it unreachable until HMI commissioning closes. The pH >= 5.20 interlock sits strictly on drain-valve permission. |

**4b. Multi-species technical feasibility (quail and duck eggshells — Multi-Species Validation Gate)**

Cross-examination against the server and firmware confirms species-agnostic IEEE-754 binary64 stoichiometry plus flake-edge geometry, species-scaling, and salt-dilution primitives. Clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) shells are **architecturally feasible** but **empirically gated under Phase 2 multi-species validation**:

- **Lot-dependent carbonate purity & MgCO3 interference:** Duck and quail shells vary by species, age, color, and matrix content (Kalbarczyk et al., 2022; Zhang et al., 2022; Fu et al., 2023; Wang et al., 2025; Kalaycı et al., 2025; Nowaczewski et al., 2025). Kalaycı et al. (2025) report ~94% CaCO3 alongside ~1% MgCO3 and ~1% calcium phosphate (50.51 g Ca on 134.2 g vs. 51.0515 g at 95%). Because MgCO3 releases CO2 without calcium, lot-specific feedstock assays are required.
- **Edge geometry & literature-scaled dissolution hypotheses:** Edge area fraction fEdge = 2L/(w + 2L) yields **12.02%** for quail (3.0 mm, 0.205 mm), **15.46%** for chicken (3.5 mm, 0.320 mm), and **19.19%** for duck (4.0 mm, 0.475 mm; an uncited assumption, since the cited duck studies measured about 0.31–0.36 mm, and Kalaycı et al., 2025, quote 0.36–0.42 mm from an earlier source, so the duck durations below are probably overstated). Relative to an assumed 26.0 h chicken scaling reference (Silva et al., 2026, report ~29 h when stirred at 1,000 rpm, and using 29 h would lengthen the scaled times below by about 12%; ρm = 23,540 mol/m³, Deff = 1.52×10⁻¹⁰ m²/s), species scaling yields conditional hypotheses of **~7.29 h** for quail (ρm = 21,810, Deff = 2.06×10⁻¹⁰), **~63.05 h** for washed duck (ρm = 23,010, Deff = 1.35×10⁻¹⁰), and **~88.66 h** for raw duck if the cuticle slows wetting (Deff = 0.96×10⁻¹⁰, an untested assumption). Kulshreshtha et al. (2021) and Mahato et al. (2024) describe the chicken cuticle, and Wellman-Labadie et al. (2008, 2010) studied antimicrobial activity of waterfowl shells; none measured dissolution in acid.
- **Server reconciliation, slab formula, & endurance limits:** The uncalibrated absolute slab formula yields 0.412 h / 1.468 h / 5.007 h at Cacid = 750 mol/m³ (0.4123 / 1.4697 / 5.0117 h at exact 749.35 mol/m³). By contrast, server sandbox unit-ratio L² scaling (reference 93,600 s = 26.0 h) yields **10.67 h** for quail and **57.29 h** for duck. Because ρm and Deff in cane vinegar remain unmeasured, quiescent initial-baseline runs risk the 200,000 s (55.56 h) timeout, and both duck scenarios (63.05 h washed, 88.66 h raw) exceed that timeout and the 30 h creep tests. On this 26 h reference, only the raw-duck scenario exceeds the ~68.27 h SD FIFO; on a 29 h reference, washed duck would take about 70.3 h and would exceed it too.
- **Salted/balut exclusion & stock-vs-applied Na/Cl basis:** Salted duck eggs (1.03% NaCl, Mopera et al., 2021; Li et al., 2022; Wongnen et al., 2023; Wang et al., 2024; Kaewmanee et al., 2009) add **501.58 mg Na/L and 773.42 mg Cl/L in 4.0 L stock** at 3% assumed shell NaCl on 170 g feed (135.94 / 209.62 mg/L at 1.03% on 134.2 g, a hypothetical case that applies the salt content of the whole salted egg to the shell). At 1:500 dilution (D = 501), applied spray drops to **~1.00 mg Na/L** and **~1.54 mg Cl/L**; nevertheless, salted/*balut* shells stay excluded pending validated wash protocols and Na+/Cl− assays.
- **DualNode vs. legacy SingleNode topology reconciliation:** Governing v1 **DualNode** (Ledger 1 A1 **PHP 12,246.00**, +PHP 2,500.00 over SingleNode, +PHP 3,500.00 stress sensitivity; deployed unit **CAPEX PHP 14,588.00**) pairs radio-free Node 1 (GPIO 7 bench pH pending undeclared ADS1115 I2C SDA/SCL; GPIO 14/15/16/21/38/1/2/8) with Node 2 (ST7796S, FT6336, authenticated NimBLE 5.0 BLE, pre-flashed NVS credentials) at zero pin collisions (PCF8574 N/A). Legacy SingleNode (A1 PHP 9,746.00, Sunton ESP32-8048S050C) retains GPIO 18/38 collisions requiring PCB trace cuts; neither topology includes motor-current stall sensing.

---

**5. Offline resilience, task cadences, and durable telemetry transport**

- **Control & persistent logging cadences:** Node 1 executes deterministic **100 Hz (10 ms)** safety, sensor, and UART polling (7-sample HX711 median), publishes HMI telemetry at **0.5 Hz (2 s)**, and decouples persistent logging to **60 s** strictly during active batch states (active monitoring, candidate review, recorded completion) with immediate start/completion hooks. Safety-hold and latched-fault events are not persisted to SD, and live completion recording awaits the HMI commissioning gate.
- **MicroSD-primary FIFO & crash-safe compaction:** The FSPI microSD binary log serves as the primary bounded durable FIFO (**4,096 records = ~68.27 h at 60 s**, covering ~29 h stirred and 55.56 h timeout runs, though exceeded by ~88.66 h raw duck runs; Ďud’ák et al., 2023). It caches a 50-record RAM window (50 min fallback when unmounted), performs crash-safe temporary-file compaction at 200 records, and advances its cursor only upon verified Node 2 acknowledgment.
- **Durable TLS HTTPS ingestion vs. stateless replay:** Node 2 gates API readiness on public NTP time sync (silently blocking offline local Wi-Fi LANs) and uploads CRC32-protected JSON telemetry over CA-verified TLS HTTPS (256 KiB Octal PSRAM buffer) to the **durable telemetry ingestion endpoint**. FastAPI commits records to PostgreSQL 17 (unique device-batch-sequence constraint, 32-bit CRC32 stored in a 64-bit signed integer column) before returning HTTP 200. Node 2 advances the cursor only on verified batch ID, sequence, and CRC32 match. Algorithm replay stays stateless (500-sample cap), legacy simulator ingestion returns HTTP 409, and MQTT is not integrated.
- **Volatile reboot reset & HTTP 409 head-of-line stall risk:** Node 1 resets its volatile 32-bit sample sequence counter to zero on boot, while Node 2 regenerates batch IDs from volatile millisecond uptime and UI nonce. After a UPS-depleting blackout, a new batch can collide on a prior batch ID with sequence = 1, triggering **HTTP 409**. Because Node 2 retries all non-200 responses indefinitely, HTTP 409 permanently stalls head-of-line SD acknowledgment. Pre-deployment mitigation mandates non-volatile sequence and monotonic batch-ID/UUID persistence plus 500 VA UPS backup (~2–4 h practical ride-through).
- **Target pre-deployment extensions:** Extend store-and-forward with optional multi-record batched block upload (a planned team design; Demiroglou et al., 2023, describe a related delay-tolerant architecture) and late-arrival time-series indexing (Wang et al., 2023), paired with authenticated MQTTS live streaming (Tran et al., 2024) once a broker is deployed.

---

**6. Agronomic safety in the dilution engine**

The parity-matched dilution calculator executes quantized **floor-rounded** dosing rather than continuous R = D − 1 subtraction. Given conservative stock Cstock = Cest × 1.15 (strictly requiring Cstock > Ctarget > Cwater in g Ca/L), final spray volume Vfinal, and dispenser step ΔVres, it computes Vdose = floor(Vfinal × (Ctarget − Cwater) / (ΔVres × (Cstock − Cwater))) × ΔVres and Vwater = Vfinal − Vdose, guaranteeing upper concentration <= Ctarget (dilution ratio D = Vfinal / Vdose; water-to-stock parts R = Vwater / Vdose).

Statistically, 1.15x does **not** guarantee zero exceedance at the upper bound of <= 10% MAPE. Under zero-mean Gaussian relative errors at MAPE = 10% (σ = MAPE / √(2/π) ≈ 12.53%, 95% LoA ≈ ±24.6%), a static 1.15x multiplier leaves a **14.9%** one-sided probability that true [Ca] exceeds Cstock when error is expressed relative to the true concentration (11.6% if expressed relative to the estimate). Empirical Bland-Altman bias and dispersion from the pH and EDTA validation trials will govern whether a run-specific kσ factor replaces 1.15x prior to deployment.

| **Crop group** | **Published working range (source units)** | **Normalized elemental Ca (g Ca/L)** | **Source** |
| --- | --- | --- | --- |
| **Tomato (Solanaceae)** | 3–6 g/L CaCl2 foliar (efficiency reverses by 9 g/L) | 1.08–2.17 g Ca/L (9 g/L = 3.25 g Ca/L) | Wu et al. (2025) |
| **Tomato (field varieties)** | 0.3%, 0.6%, 0.9% calcium | 3.0, 6.0, 9.0 g Ca/L nominal, if the percentages are w/v of calcium. This basis is not confirmed, and the calcium levels would be lower if the percentages refer to a hydrated salt. Only the abstract was read, so the full text must be checked before these levels are used | Muche et al. (2025) |
| **Leafy greens (Romaine)** | 200–800 ppm CaO on a red cultivar (promising for tipburn); 600–1,000 ppm on a green cultivar (negative tipburn result) | 0.143–0.572 and 0.429–0.715 g Ca/L | İkiz et al. (2024) |

*Unit Reconciliation Note:* On nominal 12.76 g Ca/L Eggsfert stock (51.0515 g Ca / 4.0 L), the 1:500 working dilution (D = 501) yields 0.0255 g Ca/L (25.47 mg Ca/L). This is **43 to 85x below** Wu et al.'s (2025) 1.08–2.17 g Ca/L range, so 1:500 is treated as an untested practitioner dilution with no claimed crop benefit. The seedling test therefore first sprays spare plants at 1:500, 1:100, 1:50, 1:20, and 1:10 (about 25, 126, 250, 608, and 1,160 mg Ca/L, with about 13 to 614 mg/L residual acetic acid) and uses, for both the leaf and the soil treatment, the strongest dilution that causes no more than slight leaf injury and at which every weaker dilution also passes. If 1:500 fails, a weaker dilution such as 1:1,000 is pre-tested first.

By comparison, the commercial leaf-spray treatment T2 (NutriHydro CalBor Supreme, cross-referenced as NutriHydro NH Bio CalBor Supreme; an assumed 3.0% w/v chelated Ca = 30.0 g Ca/L as used in our cost studies; the maker's page gives 2.85%, so the label value and its basis must be confirmed) at its 2 mL/L maintenance rate supplies **~60.0 mg Ca/L** (59.88 mg Ca/L exact; 89.7–119.5 mg Ca/L at 3–4 mL/L rescue rate) plus 9,360 ppm stock boron (~18.7 mg B/L at 2 mL/L) and chelators, explicitly bounded as a formulation-level comparator confound. The 15% safety factor is a project design bound used by the calculator for estimated batches. The fixed 1:500 recipe is used only with a titrated batch; for the same 25.5 mg Ca/L target, the calculator gives about 2.6 mL per 1.5 L instead of 3.0 mL. The Objective 7 seedling test sets the strongest leaf-safe test strength, and a future full-season trial is needed before any dosing schedule is recommended.

---

**7. Technical risk register**

Figure 2 details the complete deterministic 7-state monitoring FSM and its separate drain-valve safety interlock gate, followed by the technical risk register.

```mermaid
stateDiagram-v2
    [*] --> SafeBoot
    SafeBoot --> IdleSafe: "Valid Config + Valid Sensors + Not Moving + No Gap"
    SafeBoot --> SafetyHold: "Missing Config / Invalid / Over-Temp (T >= 45 C) / Motion / Transfer / Gap / Restart"
    SafeBoot --> LatchedFault: "Hard Fault / Non-Monotonic Time / Numerical Fault / Duplicate Seq"
    IdleSafe --> ActiveMonitoring: "Start Batch (Valid Unseen IDs) + Valid Sensors"
    IdleSafe --> SafetyHold: "Invalid Start / Premature Completion / Motion / Transfer / Over-Temp (T >= 45 C) / Missing Config / Gap / Restart"
    IdleSafe --> LatchedFault: "Hard Fault / Non-Monotonic Time / Numerical Fault / Duplicate Seq"
    ActiveMonitoring --> CandidateReview: "Stable Rate + Stable pH Slope (Dwell >= 300 s, N >= 6, T < 45 C)"
    CandidateReview --> ActiveMonitoring: "Criterion Drops (Rate or pH Slope Unstable, No Completion Request)"
    ActiveMonitoring --> SafetyHold: "Missing Config / Invalid / Motion / Transfer / Over-Temp (T >= 45 C) / Timeout (200,000 s) / Gap / Restart / Unexpected New Batch / Premature Completion"
    CandidateReview --> SafetyHold: "Missing Config / Invalid / Motion / Transfer / Over-Temp (T >= 45 C) / Timeout (200,000 s) / Gap / Restart / Unexpected New Batch / Criterion Drops + Premature Completion"
    CandidateReview --> RecordedCompletion: "Completion Request (0 Live Callers / Lacks Command until HMI Gate, No pH Check, No Auto-Drain)"
    RecordedCompletion --> IdleSafe: "Operator Acknowledge"
    RecordedCompletion --> SafetyHold: "Unexpected New Batch / Motion / Transfer / Over-Temp (T >= 45 C) / Missing Config / Invalid / Gap / Restart"
    ActiveMonitoring --> LatchedFault: "Hard Fault / Non-Monotonic Time / Numerical Fault / Duplicate Seq"
    CandidateReview --> LatchedFault: "Hard Fault / Non-Monotonic Time / Numerical Fault / Duplicate Seq"
    SafetyHold --> LatchedFault: "Hard Fault / Non-Monotonic Time / Numerical Fault / Duplicate Seq"
    RecordedCompletion --> LatchedFault: "Hard Fault / Non-Monotonic Time / Numerical Fault / Duplicate Seq"
    SafetyHold --> IdleSafe: "Acknowledge + Valid + Configured + Not Moving + No Gap + T < 45 C"
    LatchedFault --> IdleSafe: "Acknowledge + Valid + Configured + Not Moving + No Gap + T < 45 C + No E-Stop"

    note right of CandidateReview
        Combinational Drain-Valve Permission Check
        State is Candidate Review or Recorded Completion
        pH >= 5.20, pH Available, Crusher Inactive, Not E-Stopped
        Compile-time locked: Monitoring-Only Actuation Lockout
    end note
```

*Figure 2. Complete deterministic 7-state monitoring FSM under monitoring-only actuation lockout. Guards match audited firmware and backend logic, including universal latched-fault edges, 200,000 s timeout, and safety-hold transitions on motion, transfer, over-temperature, missing configuration, or restart. Recorded completion currently has zero callers and no inter-node command until HMI commissioning closes; the pH >= 5.20 drain-valve interlock is a separate combinational permission guard rather than an eighth FSM state.*

| **Risk ID** | **Subsystem / Failure Mode** | **Technical Impact** | **Mitigation & Current Gate Status** |
| --- | --- | --- | --- |
| **TR-01** | Legacy SingleNode GPIO collisions | GPIO 17/18/38/43/44 shared; GPIO 18 (load-cell DOUT / touch INT) and GPIO 38 (SCK / touch RST) collide even after expansion. | **Mitigated via DualNode:** Governing v1 DualNode has zero pin collisions (PCF8574 N/A); legacy SingleNode needs ADS1115 + PCF8574 plus GPIO 18/38 trace cuts. |
| **TR-02** | Native ADC pH jitter (+/- 0.31 pH), undeclared I2C pins, missing ATC | Masks equilibrium-to-floor margin; corrupts slope gate; 0.0 mV defaults force pH invalid on boot. | **Open (pH, pH/Evap, HMI Gates):** Declare Node 1 I2C SDA/SCL and ADS1115 driver, add **precision 2:1 divider** (0–2.50 V, +/- 4.096 V FSR, 0.250 mV/LSB sensor-referred; Texas Instruments, 2024, SBAS444E), keep 20-sample average, add 85–105% Nernst guard and DS18B20 ATC. |
| **TR-03** | Davies-shifted pHeq ~ 5.40 vs. pH 5.20 floor | Davies correction (I ~ 0.955 M) shifts ideal pHeq = 5.51 to ~5.40, leaving **~0.20 pH** above 5.20 (about zero if the assumed ion pairing is counted)—smaller than +/- 0.31 pH native jitter. | **Mitigated / Gated:** Drain floor updated from 5.80 to 5.20 paired with candidate review or recorded completion; monitoring-only lockout holds until ADS1115 + 2:1 divider, ATC, and EDTA close. |
| **TR-04** | Aqueous CO2 hold-up (~5.88 g at 1 atm, plus bicarbonate) | Early-batch (t < 2 h) mass loss underestimates dissolved Ca. | **Gated (pH/Evap & Nuisance Gates):** Gate live calcium on nuisance bounds (inventory interval) and evaluate ETA from t >= 2 h onward. |
| **TR-05** | Unmodeled RH & ambient T in evaporation | Tropical RH swings (50–90%) bias CO2; 0.2 g/h × 29 h = 5.8 g (10.3% of 56.06 g), enough by itself to exceed <= 10% MAPE. | **Gated (pH/Evap & Nuisance Gates):** Parameterize unwired evaporation formula via matched-stirring blank runs plus optional DHT22/SHT31 ambient T/RH. |
| **TR-06** | Load-cell 300.8 g bench limit, drift, & >30 h creep | Bench test stopped at 300.8 g (0.797 g p2p, ~15x below ~4.5 kg load); Node 1 1.0 / 0.0 mV defaults force invalid flags on boot. | **Gated (Load-Cell, Creep, HMI Gates):** Run **0–5 kg multi-point span**, HMI-calibrate Node 1, wire DS18B20 thermal drift (Zhuang et al., 2024), and run 30 h (>90 h duck) creep tests (Dizdar et al., 2022). |
| **TR-07** | Crusher vibration, inactive motion flag, & mixing SOP | Firmware hardcodes motion flag inactive; unflagged stirring bypasses safety-hold motion gating and settling reset. | **Open (Load-Cell/Agitation Gate):** Wire active motion flag, retain 5-point median + 60 s settling + 7-sample median, and run initial-baseline **quiescently** after t = 0 mix (PWM = 0%) until Phase 2 resolves 1,000 rpm (Silva et al., 2026) vs. 200,000 s timeout. |
| **TR-08** | Ultrasonic level foam/CO2/temperature error | Foam scattering and CO2 headspace distort echo timing. | **Mitigated:** Disabled by default in firmware until foam and temperature gating are verified. |
| **TR-09** | Crusher motor stall & RAM buffer exhaustion | No motor-current sensor installed; 50-slot RAM ring holds 50 min without SD. | **Mitigated / Open:** 60 s crusher cap with synchronized PWM/relay drive; 4,096-record microSD FIFO (~68.27 h) + durable ACK + safe compaction prevents loss; add stall sense if automated. |
| **TR-10** | Unvalidated actuation / valve clogging / pump duration | Phytotoxic acid drain, jammed solenoid, or 4.0 L pump mismatch. | **Mitigated:** Monitoring-only lockout, separate pH >= 5.20 drain interlock, T < 45.0 °C gate, NC solenoid, 15-deg conical sump, 80-mesh filter, E-stop input (GPIO 8, pending install), and 15 s manual bench-jog pump cap (4.0 L pour is manual in v1). |
| **TR-11** | Non-discriminating Kalman rate limit (30.0 g/h) | Rate SD = 17.19 g/h (2 s) / 21.85 g/h (60 s) vs. ~1.93 g/h mean: once settled, any rate below 12.81 or 8.15 g/h passes, leaving pH slope alone to gate endpoints. | **Open (Load-Cell/Kinetics Gates):** Retune process noise q and set the rate limit from measured end-of-reaction and blank-run rates before endpoint validation. |
| **TR-12** | Volatile sequence & uptime-nonce batch ID reset | Blackout restarts reset Node 1 sequence to zero and Node 2 uptime/nonce, colliding on (batch, seq = 1) -> **HTTP 409** head-of-line SD stall. | **Open (Sequence & Power Gates):** Persist sample sequence and monotonic batch IDs/UUIDs in non-volatile storage plus 500 VA UPS (~2–4 h ride-through). |

---

**8. Acceptance criteria**

| **Objective** | **Acceptance criterion** |
| --- | --- |
| **1. Instrumented telemetry** | Mass resolution <= 0.5 g across 0–5 kg span; uninterrupted 60 s microSD FIFO logging (4,096 records) with non-volatile sequence/batch IDs, durable PostgreSQL ingestion, and 0.5 Hz (2 s) HMI updates. |
| **2. Live concentration estimate** | Target g Ca/L estimate once settling, blank-run evaporation calibration, and nuisance bounds are satisfied, reporting explicit inventory uncertainty intervals. |
| **3. Prediction and endpoint gating** | Mean absolute percentage error of the forecast total time (counted from the start of the reaction) within 15% at the 6 h checkpoint (2 h and 12 h also reported) on the 22 batches planned to run to completion, with no more than 2 that cannot be scored, timeouts included, once kinetics (Arrhenius, recursive least squares) are calibrated (proposed); Kalman rate limit set from measured end-of-reaction and blank-run rates; 7-state FSM enters candidate review under monitoring-only lockout, a safety hold at T >= 45.0 °C, and the pH >= 5.20 drain interlock until all hardware, ATC, validation, HMI, sequence, and power gates close. |
| **4. Accuracy against titration** | **<= 10% MAPE** against triplicate **Patton-Reeder (CAS 3737-95-9, pH >= 12)** EDTA titration over 30 paired batches (blanks, matrix spikes), with 95% Bland-Altman limits of agreement within ±15%. At least 27 usable pairs are needed for a verdict and more than 3 failed estimates is a fail (proposed). The 10% target is a project choice; for scale, Cho et al. (2023) reported a 10.6 ± 8.0% error when controlling, not estimating, calcium in a nutrient solution. Plus empirical kσ dilution check. |
| **5. Comparison to manual method** | Pilot comparison with an adapted manual WCA method on five split lots (same vinegar and recipe in both arms): calcium concentration, recovered calcium mass, cycle time, labor, and variance reported with paired methods (Pitman-Morgan test, proposed). Five pairs can detect only a very large difference in variance. |
| **6. Interfaces** | Network-independent On-Device HMI operational (runtime calibration and recorded-completion command wired); React 19 + Vite web admin portal and target React Native mobile client serving officer/gardener roles (authenticated BLE telemetry, emergency-hold, acknowledgment, and batch-start relay). |
| **7. Agronomic evidence** | Replicated four-week **50-pot RCBD** tomato seedling test (*Solanum lycopersicum* cv. Super Pope, 5 treatments × 10 replicates; 40 pots if T2 is dropped): T1 water control, T2 NutriHydro CalBor Supreme leaf spray (~60.0 mg Ca/L at 2 mL/L, contains boron), T3 Eggsfert leaf spray at 1:500 (25.47 mg Ca/L), **T4 Eggsfert leaf spray at the strength chosen in the leaf-injury pre-test**, and **T5 the same volume and strength applied to the soil**. Success is a blinded leaf-injury score of 0 or 1 on every scored plant of the Eggsfert leaf treatments (T3 and T4, or T4 only when the test strength is 1:500 or weaker), with at least eight plants scored per treatment, and a reported leaf-versus-soil growth comparison, with CC BY 4.0 dataset release. Fruit yield, blossom-end rot, and the VR thresholds (>= 54.9% / >= 56.3% / >= 58.0%) belong to a future full-season trial. |

**Pre-Commissioning Conclusion:** initial-baseline software architecture (CWNA Kalman mass-loss filter, 7-state monitoring FSM, 21 calculation primitives, microSD-primary FIFO, and durable PostgreSQL ingestion) and DualNode hardware partitioning (Ledger 1 A1 PHP 12,246.00; deployed unit CAPEX PHP 14,588.00; zero pin collisions) are verified directly against source code. Physical, chemical, and agronomic feasibility remains **unexecuted Phase 2 work**, gated on closing the five DualNode hardware gates (ADS1115 + 2:1 divider, 0–5 kg span and 30 h creep, stall/E-stop), DS18B20 ATC, Kalman rate-limit retuning, HMI calibration/completion wiring, non-volatile sequence/batch persistence, 500 VA UPS recovery, and the 30-batch EDTA validation plus the four-week 50-pot seedling test.

---

**References**

*Bibliographic Note:* Contemporary primary studies and technical datasheets (2021–2026) are listed alphabetically below; foundational pre-2021 studies are separated under *Other Supporting / Foundational Studies (Pre-2021)*. On Mopera et al. (2021), the published PDF lists six authors including Sumague, M. J. V., whereas the Crossref metadata record omits Sumague, M. J. V. (five indexed authors); on İkiz et al. (2024), Öz, B. C. follows the published PDF (Can Öz, Burak in Crossref).

Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In *Ullmann's Encyclopedia of Industrial Chemistry* (pp. 1–39). Wiley-VCH. https://doi.org/10.1002/14356007.e19_e01.pub2

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In *British Pharmacopoeia 2025*. Medicines and Healthcare products Regulatory Agency. https://www.pharmacopoeia.com/

Cho, W.-J., Gang, M.-S., Kim, D.-W., Kim, J., Jung, D.-H., & Kim, H.-J. (2023). Decision-tree-based ion-specific dosing algorithm for enhancing closed hydroponic efficiency and reducing carbon emissions. *Frontiers in Plant Science*, *14*, Article 1301490. https://doi.org/10.3389/fpls.2023.1301490

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In *Proceedings of the 2023 IEEE 9th World Forum on Internet of Things (WF-IoT)* (pp. 1–6). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Dizdar, H., Aydemir, B., & Vatan, C. (2022). Investigation of the effect of load rate on creep and hysteresis errors in strain gauge and piezoelectric force transducer. *Measurement: Sensors*, *22*, Article 100374. https://doi.org/10.1016/j.measen.2022.100374

Ďud’ák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. *IEEE Sensors Journal*, *23*(24), 31178–31195. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. *IEEE Transactions on Electromagnetic Compatibility*, *66*(5), 1515–1524. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. *Heliyon*, *10*(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Fu, K., Zheng, D., Xiao, Z., Chen, Y., Wang, L., Lian, S., Li, A., & Wu, X. (2023). Correlations between organic matrix and eggshell properties of 3 kinds of eggshells in Muscovy duck (*Cairina moschata*). *Poultry Science*, *102*(9), Article 102836. https://doi.org/10.1016/j.psj.2023.102836

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In *2024 IEEE 22nd International Conference on Industrial Informatics (INDIN)* (pp. 1–6). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2026). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. *Fluid Phase Equilibria*, *600*, Article 114546. https://doi.org/10.1016/j.fluid.2025.114546

İkiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. *BIO Web of Conferences*, *85*, Article 01003. https://doi.org/10.1051/bioconf/20248501003

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Kok, C. L., Ho, C. K., Dai, Y., Lee, T. K., Koh, Y. Y., & Chai, J. P. (2024). A novel and self-calibrating weighing sensor with intelligent peristaltic pump control for real-time closed-loop infusion monitoring in IoT-enabled sustainable medical devices. *Electronics*, *13*(9), Article 1724. https://doi.org/10.3390/electronics13091724

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and *Salmonella* adherence in table eggs. *Foods*, *10*(11), Article 2559. https://doi.org/10.3390/foods10112559

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Liu, D., Liao, X., Ouyang, S., & Li, C. (2022). Combined EEMD with a novel flexible wavelet threshold function for weighing signal denoising approach. *Journal of Sensors*, *2022*, Article 5314532. https://doi.org/10.1155/2022/5314532

Liu, Q. A., & McAuley, K. B. (2025). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. *The Canadian Journal of Chemical Engineering*, *103*(1), 323–338. https://doi.org/10.1002/cjce.25386

Mahato, P. L., Weatherby, T., Ewell, K., Jha, R., & Mishra, B. (2024). Scanning electron microscope-based evaluation of eggshell quality. *Poultry Science*, *103*(3), Article 103428. https://doi.org/10.1016/j.psj.2024.103428

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Muche, G., Tagele, A., Belay Abera, B., & Mulugeta, A. (2025). Influence of foliar-applied calcium concentrations on growth, yield, and quality of tomato (*Solanum lycopersicum* L.) varieties in Fogera District, Northwest Ethiopia. *International Journal of Agronomy*, *2025*(1), Article 6407796. https://doi.org/10.1155/ioa/6407796

Nowaczewski, S., Grzegrzółka, B., Gruszczyńska, J., Szablewski, T., Stuper-Szablewska, K., Cegielska-Radziejewska, R., Tomczyk, Ł., Biadała, A., Lewko, L., Szulc, K., Kaczmarek, S., Racewicz, P., Jarosz, Ł., & Hejdysz, M. (2025). Physical and biochemical characteristics of Japanese quail (*Coturnix japonica*) eggs based on shell color. *Animal Science Papers and Reports*, *43*(2), 203–214. https://doi.org/10.2478/aspr-2025-0014

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. *Energies*, *16*(3), Article 1060. https://doi.org/10.3390/en16031060

Raiymbekov, Y., Abdurazova, P., & Nazarbek, U. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids as leaching agents. *Mining*, *4*(4), 766–776. https://doi.org/10.3390/mining4040043

Schiemer, R., Weggen, J. T., Schmitt, K. M., & Hubbuch, J. (2023). An adaptive soft-sensor for advanced real-time monitoring of an antibody-drug conjugation reaction. *Biotechnology and Bioengineering*, *120*(7), 1914–1928. https://doi.org/10.1002/bit.28428

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Texas Instruments. (2024). *ADS111x ultra-small, low-power, I2C-compatible, 860-SPS, 16-bit ADCs with internal reference, oscillator, and programmable comparator* (Literature No. SBAS444E). https://www.ti.com/lit/ds/symlink/ads1115.pdf

Tran, K. T. M., Pham, A. X., Nguyen, N. P., & Dang, P. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. *International Journal of Networked and Distributed Computing*, *12*(1), 131–143. https://doi.org/10.1007/s44227-024-00021-4

Varma N, M. K., Muppalla, K., Kim, J., Reddy Muli, V. K., & Reddy Pathakunta, L. (2025). Vibration suppression of load cell signal using digital filters. In *2025 7th International Symposium on Advanced Electrical and Communication Technologies (ISAECT)* (pp. 1–7). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. *Proceedings of the ACM on Management of Data*, *1*(2), 1–27. https://doi.org/10.1145/3589775

Wang, L., Liu, H., Yu, S., Lu, M., Zhang, Y., Wang, S., & Hou, S. (2025). Transcriptome-based analysis reveals relationship between duck eggshell color and eggshell strength. *BMC Genomics*, *26*(1), Article 410. https://doi.org/10.1186/s12864-025-11452-w

Wang, X., Zhang, J., Vidyarthi, S. K., Xu, M., Liu, Z., Zhang, C., & Xiao, H. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling technologies and value-added applications. *Sustainable Food Technology*, *2*(5), 1409–1427. https://doi.org/10.1039/d4fb00129j

Wongnen, C., Panpipat, W., Saelee, N., Rawdkuen, S., Grossmann, L., & Chaijan, M. (2023). A novel approach for the production of mildly salted duck egg using ozonized brine salting. *Foods*, *12*(11), Article 2261. https://doi.org/10.3390/foods12112261

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. *Horticulturae*, *11*(8), Article 986. https://doi.org/10.3390/horticulturae11080986

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. *Poultry Science*, *101*(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

Zhuang, S., Yang, W., Zhou, Y., Zou, Y., Liu, C., Zhang, L., Tong, M., & Ma, J. (2024). Temperature field analysis and compensation improvement of load cell. *Scientific Reports*, *14*(1), Article 26213. https://doi.org/10.1038/s41598-024-76688-0

### Other Supporting / Foundational Studies (Pre-2021)

Kaewmanee, T., Benjakul, S., & Visessanguan, W. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of duck egg. *Journal of the Science of Food and Agriculture*, *89*(4), 625–633. https://doi.org/10.1002/jsfa.3492

Wellman-Labadie, O., Lemaire, S., Mann, K., Picman, J., & Hincke, M. T. (2010). Antimicrobial activity of lipophilic avian eggshell surface extracts. *Journal of Agricultural and Food Chemistry*, *58*(18), 10156–10161. https://doi.org/10.1021/jf101954g

Wellman-Labadie, O., Picman, J., & Hincke, M. T. (2008). Antimicrobial activity of the Anseriform outer eggshell and cuticle. *Comparative Biochemistry and Physiology Part B: Biochemistry and Molecular Biology*, *149*(4), 640–649. https://doi.org/10.1016/j.cbpb.2008.01.001
