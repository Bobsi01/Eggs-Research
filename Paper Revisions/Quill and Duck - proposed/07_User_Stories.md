## **User Stories**


## **1. System Architecture & Persona Profiles**

The Eggsfert software ecosystem is built as a unified cross-platform mobile application connected to a Python/FastAPI backend and an ESP32 microcontroller governing the tabletop reactor. To reduce the inconsistent dilutions used in natural farming, the mobile application provides Role-Based Access Control (RBAC) serving two key personas through specialized interface modes.

### **EGGSFERT UNIFIED MOBILE APPLICATION**

| **OFFICER / HMI MODE (Barangay Agricultural Officer)** | **GARDENER MODE (Community Urban Gardener)** |
| --- | --- |
| • Batch Initialization & Tare | • Batch Completion Notifications |
| • Live Gravimetric HMI Telemetry | • Bottle QR Scanner & Label Info |
| • Soft-Sensing & Kinetic Forecast | • Smart Crop Dilution Calculator |
| • Supervised Endpoint Review & Fault Hold | • Plant Application Guidelines |
| • EDTA Titration Data Entry | • Offline Calculation Engine |






### **Persona Details**

| **Attribute** | **PERSONA 1: Barangay Agricultural Officer / Reactor Operator** | **PERSONA 2: Community Urban Gardener** |
| --- | --- | --- |
| **Access Mode** | Officer / Mobile HMI Mode | Gardener Mode (public / resident access). |
| **Operational Context** | Operates the physical Eggsfert tabletop reactor at the barangay hall, community nursery, or agricultural station. | Backyard growers, container gardeners, and community plot caretakers in the barangay. |
| **Core Responsibilities** | Loads raw eggshells and acetic acid, zeroes the load cell, monitors real-time telemetry curves (mass-loss, pH, temperature), views the estimated time remaining once that model is calibrated, drains the vessel by hand through the bypass valve after candidate review, and logs EDTA laboratory titration values. | Receives mobile push notifications when fertilizer batches are harvested, scans bottle QR codes to view the calcium concentration (g Ca/L, marked as estimated or titrated), and uses the dilution calculator to measure consistent doses for supported crops. |





### **Proposal Specific Objectives (Reference)**

| **SO** | **Proposal Specific Objective (Summary)** |
| --- | --- |
| **1** | Tabletop reactor (ESP32, load cell, pH probe, temperature sensor) producing a timestamped telemetry stream. |
| **2** | Soft-sensor model converting cumulative CO2 mass loss to fractional conversion and a live calcium concentration estimate (g Ca/L). |
| **3** | Kalman-filter rate estimation, kinetic completion forecast, and 7-state monitoring endpoint review (automatic drain gated behind hardware and empirical safety sign-off). |
| **4** | Thirty batches, each compared with triplicate EDTA complexometric titration, to quantify accuracy (planned). |
| **5** | Adapted manual method vs. Eggsfert comparison of cycle time, labor, calcium concentration, recovered calcium mass, and batch-to-batch variance. |
| **6** | FastAPI/REST backend and cross-platform mobile application (officer HMI mode and gardener mode) with concentration label and dilution ratio. |
| **7** | Four-week, 50-pot tomato seedling test of leaf safety and early growth, comparing leaf spray with soil application against a water control and a commercial calcium leaf spray; open reaction-curve dataset. |


## **2. Epic Breakdown**

| **Epic** | **Name** | **User Stories** |
| --- | --- | --- |
| **Track A** | **Mobile HMI for Agricultural Officers** |  |
| **EP-01** | Batch Initialization & Load Cell Calibration | US-OFC-01 |
| **EP-02** | Real-Time Reaction Telemetry & Soft-Sensing | US-OFC-02, US-OFC-03 |
| **EP-03** | Kinetic Prediction & Supervised Endpoint Control | US-OFC-04, US-OFC-05 |
| **EP-04** | Laboratory EDTA Titration & Historical Data Archival | US-OFC-06 |
| **Track B** | **Mobile Experience for Community Gardeners** |  |
| **EP-05** | Batch Readiness & Distribution Notifications | US-GAR-01 |
| **EP-06** | Batch Label Verification & Smart Dilution Calculator | US-GAR-02, US-GAR-03, US-GAR-05 |
| **EP-07** | Crop Agronomic Application Guidance | US-GAR-04 |


## **3. Mobile User Stories: Barangay Agricultural Officer (HMI Mode)**

### **US-OFC-01: Mobile Batch Initialization & Gravimetric Tare**

- **Epic:** EP-01 Batch Initialization & Load Cell Calibration
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 1 & Scope 1
- **User Story:**
    - **As a** Barangay Agricultural Officer,
    - **I want to** initialize a batch, input raw material weights, and tare the load cell via the mobile app,
    - **So that** gravimetric carbon dioxide tracking begins from an accurate, calibrated baseline.
- **Acceptance Criteria (Gherkin):**
    - **AC-OFC-01.0:** Given the mobile app is opened, when accessing the Reactor HMI section, then the app prompts for an authorized Operator PIN/credentials, ensuring Community Gardeners cannot access reactor controls or trigger solenoid valves.
    - **AC-OFC-01.1:** Given the reactor is powered on and connected via WiFi/Bluetooth, when the officer opens "New Batch" in the mobile app, selects the baseline feedstock profile (chicken, validation pending; supplementary clean quail or clean unsalted duck profiles remain locked behind multi-species empirical validation, with an explicit intake checklist rejecting salted *itlog na maalat*, pidan, and *balut* shells), inputs eggshell mass (g) and acid volume (mL), and taps "Tare & Start", then the load cell records the baseline and a unique batch identifier and baseline record are created in active monitoring state.
    - **AC-OFC-01.2:** Given the load cell reading is unstable or drifting before start, then the mobile screen displays a calibration warning before allowing the operator to proceed.


### **US-OFC-02: Real-Time Mobile HMI Telemetry Stream**

- **Epic:** EP-02 Real-Time Reaction Telemetry & Soft-Sensing
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 1 & Scope 2, 7
- **User Story:**
    - **As a** Reactor Operator,
    - **I want to** view live graphs of cumulative mass loss (g), pH, and temperature on the On-Device HMI and, once live sync is available, on my smartphone,
    - **So that** I can monitor reaction safety and progress without needing a dedicated desktop computer.
- **Acceptance Criteria (Gherkin):**
    - **AC-OFC-02.1:** Given an active reaction, when the mobile HMI screen is open, then charts for mass loss (g), pH, and temperature (°C) update at least once every 5 seconds over WebSocket/REST without page lag.
    - **AC-OFC-02.2:** Given telemetry packets cease for > 15 seconds, the app displays: "Telemetry Stream Interrupted — Reconnecting...", and automatically fetches backfilled batch telemetry once the connection is restored.

### **US-OFC-03: Soft-Sensor Calcium Concentration Readout**

- **Epic:** EP-02 Real-Time Reaction Telemetry & Soft-Sensing
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 2 & Scope 3
- **User Story:**
    - **As an** Operator,
    - **I want to** view live estimates of calcium concentration in grams per liter (g/L) and fractional conversion (α),
    - **So that** I can track current fertilizer strength while the reaction is underway.
- **Acceptance Criteria (Gherkin):**
    - **AC-OFC-03.1:** Given timestamped mass-loss data, when processed through the stoichiometric soft-sensor equation, then the mobile HMI displays the estimated calcium concentration in g Ca/L with model confidence bounds.
    - **AC-OFC-03.2:** Given fractional conversion (α) calculations, the app displays an animated progress ring from 0% to 100% of theoretical yield.

### **US-OFC-04: Shrinking-Core Predictive Time-to-Completion**

- **Epic:** EP-03 Kinetic Prediction & Supervised Endpoint Control
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 3 & Scope 3
- **User Story:**
    - **As an** Operator,
    - **I want to** view a dynamic completion countdown predicted by the calibrated depleted-slab kinetic model (used for thin shell flakes in place of the earlier shrinking-core form),
    - **So that** I can prepare collection containers and schedule distribution before the reaction ends.
- **Acceptance Criteria (Gherkin):**
    - **AC-OFC-04.1:** Given a calibrated kinetic model and at least 2 hours of valid telemetry, when the data are fitted to the kinetic curve, then the mobile app displays an estimated time remaining (e.g., "Est. completion: about 18 hours"). Forecasts at 2, 6, and 12 hours are saved unchanged as total time from the start of the reaction (elapsed time plus time remaining) so they can be scored later. The proposed target is a mean absolute percentage error of no more than 15% at the 6-hour forecast, averaged over the batches planned to run to completion. It is not a limit for each batch.
    - **AC-OFC-04.2:** Given temperature shifts affect the reaction rate, then the model re-estimates parameters and dynamically updates the countdown.

### **US-OFC-05: Candidate Endpoint Review & Supervised Drain Gate**

- **Epic:** EP-03 Kinetic Prediction & Supervised Endpoint Control
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 3 & Scope 4
- **User Story:**
    - **As an** Operator,
    - **I want** the app and On-Device HMI to alert me when the monitoring state machine enters the candidate review state (with hardware-gated drain control disabled by default until safety sign-off),
    - **So that** batches are reviewed and harvested safely without premature acidic dispensing.
- **Acceptance Criteria (Gherkin):**
    - **AC-OFC-05.1:** Given the onboard 7-state monitoring state machine (safe startup, safe idle, active monitoring, candidate review, safety hold review, latched fault, and recorded completion) satisfies configured rate-stability and pH-window criteria, then the system enters the candidate review state, notifies the operator, keeps automatic actuation disabled in monitoring-only mode until hardware and empirical safety sign-off, and records completion only after explicit operator/laboratory disposition.
    - **AC-OFC-05.2:** Given an emergency or abnormal sensor reading (e.g., thermal warning or sensor fault), then the state machine latches a safety hold review or fault state, disables dependent estimates, and requires physical hardware E-stop/inspection and explicit acknowledgement before returning to safe idle.
    - **AC-OFC-05.3:** Given a batch that will be drained by hand, when the calibrated pH reading is below 5.20, the temperature is 45.0 °C or higher, a reading is invalid, the dwell period has not passed, or the batch log is incomplete, then the app shows "Hold: do not drain" and the batch is kept for laboratory review. If the reviewer decides to discard it, a supervised disposal record is kept and the batch is not marked as a completed product.

### **US-OFC-06: EDTA Titration Data Entry & CSV Dataset Export**

- **Epic:** EP-04 Laboratory EDTA Titration & Historical Data Archival
- **Priority (MoSCoW):** Should Have
- **Linked Objective / Scope:** Specific Objectives 4, 5 & Scope 6, 10
- **User Story:**
    - **As an** Officer / Researcher,
    - **I want to** enter laboratory EDTA complexometric titration results into the mobile app and export batch logs,
    - **So that** soft-sensor accuracy is verified against the laboratory reference method and exported.
- **Acceptance Criteria (Gherkin):**
    - **AC-OFC-06.1:** Given a validation batch that ran to completion, was stopped early on purpose, or was sampled at the timeout, when the user inputs 3 EDTA titration measurements, then the app calculates the average reference concentration, with the background calcium of the vinegar and water subtracted, and the absolute percentage error of the soft-sensor estimate for that batch. If the estimate or a valid reference is missing, no percentage error is shown and the batch is listed with the reason. The Mean Absolute Percentage Error (MAPE) is calculated across batches. Entering a titration never marks a batch as completed or released as a product.
    - **AC-OFC-06.2:** Given batch logs, when the user taps "Share / Export Batch Data", then the mobile app exports a .CSV file containing timestamped sensor data, soft-sensor estimates, reference titration results, and how the batch ended (completed, stopped early, or timed out).
    - **AC-OFC-06.3:** Given the five-pair manual comparison, when the study data are gathered, then the shared lot number, labor time, cycle time, recovered volume, and any excluded pair with its reason are kept in a dated study worksheet outside the app. The app is not required to record or analyze them.

## **4. Mobile User Stories: Community Urban Gardener (Gardener Mode)**

### **US-GAR-01: Push Notification for Available Fertilizer**

- **Epic:** EP-05 Batch Readiness & Distribution Notifications
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 6 & Scope 8
- **User Story:**
    - **As a** Community Urban Gardener,
    - **I want to** receive a push notification on my smartphone when a batch has been harvested, bottled, and marked ready,
    - **So that** I can collect fresh fertilizer from the barangay station promptly.
- **Acceptance Criteria (Gherkin):**
    - **AC-GAR-01.1:** Given a batch has passed the release checks, has completed draining, and the officer confirms bottling in the app, when the batch status is toggled to "Ready for Distribution", then registered gardeners receive a push notification: "Eggsfert Batch \#\[ID\] Ready! Strength: \[X\] g Ca/L (\[estimated or titrated\])". This feature is for use after the thesis; no batch is given to the public before the required FPA clearance.
    - **AC-GAR-01.2:** Given the gardener opens the app, the home tab shows the latest available batches and current distribution inventory at the barangay hall.

### **US-GAR-02: Bottle QR Code Scanner & Strength Verification**

- **Epic:** EP-06 Batch Label Verification & Smart Dilution Calculator
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 6 & Scope 8
- **User Story:**
    - **As a** Community Urban Gardener,
    - **I want to** scan the QR code printed on the fertilizer bottle using my phone camera,
    - **So that** the app automatically loads that specific bottle's calcium concentration and shows whether it was estimated or titrated.
- **Acceptance Criteria (Gherkin):**
    - **AC-GAR-02.1:** Given a bottle with an Eggsfert QR code label, when scanned using the mobile app camera, then the app displays the batch ID, the calcium concentration in g Ca/L marked as estimated or titrated, and the production date.
    - **AC-GAR-02.2:** Given camera permissions are unavailable, the gardener can manually type the 6-character batch code printed on the label to retrieve the same specifications.

### **US-GAR-03: Smart Crop Dilution Calculator**

- **Epic:** EP-06 Batch Label Verification & Smart Dilution Calculator
- **Priority (MoSCoW):** Must Have
- **Linked Objective / Scope:** Specific Objective 6 & Scope 8
- **User Story:**
    - **As a** Community Urban Gardener,
    - **I want to** select my target crop and input my watering container volume,
    - **So that** the app calculates the exact milliliters of fertilizer to add, so that dilution is consistent and the risk of leaf burn is reduced.
- **Acceptance Criteria (Gherkin):**
    - **AC-GAR-03.1:** Given a titrated batch concentration (e.g., 12.76 g Ca/L), when the gardener selects "Tomato (research trial dilution 1:500)" and enters "1.5 Liters of water", then the app computes and outputs: "Add 3 mL of Eggsfert liquid to 1.5 L of water (1:500, about 25 mg Ca/L)" and shows that this dilution is untested. No crop recommendation is displayed until a target concentration has been supported by trials.
    - **AC-GAR-03.1a:** Given a batch with only a soft-sensor estimate (e.g., 12.76 g Ca/L), when the same target is selected, then the app first raises the estimate by the 15% safety margin and rounds the dose down to the dispenser step, giving 2.6 mL of liquid in a final volume of about 1.5 L for a 0.1 mL step, and shows that the concentration is an estimate.
    - **AC-GAR-03.2:** The calculation must be derived from the target foliar concentration (mg Ca/L) rather than static unverified ratios.

### **US-GAR-04: Foliar Application Guide & Deficiency Symptoms**

- **Epic:** EP-07 Crop Agronomic Application Guidance
- **Priority (MoSCoW):** Should Have
- **Linked Objective / Scope:** Specific Objectives 6, 7 & Scope 8
- **User Story:**
    - **As a** Community Urban Gardener,
    - **I want to** view plant-specific foliar spray instructions and deficiency photos (e.g., Blossom End Rot),
    - **So that** I know the right time and frequency to apply fertilizer for optimal plant uptake.
- **Acceptance Criteria (Gherkin):**
    - **AC-GAR-04.1:** When viewing a dilution recipe, the app displays application best practices (e.g., "Apply before 8:00 AM or after 4:30 PM").
    - **AC-GAR-04.2:** Given the user selects "Calcium Deficiency Guide", the app provides visual reference images showing Blossom End Rot in tomatoes/peppers and tip burn in leafy greens.

### **US-GAR-05: Offline Calculation Engine**

- **Epic:** EP-06 Batch Label Verification & Smart Dilution Calculator
- **Priority (MoSCoW):** Should Have
- **Linked Objective / Scope:** Specific Objective 6 & Scope 8
- **User Story:**
    - **As a** Community Urban Gardener,
    - **I want to** use the dilution calculator without mobile data or internet access,
    - **So that** I can prepare fertilizer mixtures directly in outdoor garden plots.
- **Acceptance Criteria (Gherkin):**
    - **AC-GAR-05.1:** Given no active internet connection, the app retains cached crop presets and allows manual entry of the printed bottle concentration.
    - **AC-GAR-05.2:** All mathematical dilution calculations execute locally on the phone with zero network latency.

## **5. Requirements Traceability Matrix (RTM)**

Each Specific Objective in the Eggsfert project proposal is mapped to the scope items it covers, the subsystems that realize it, the user stories that specify it, and the benchmark that will be demonstrated at defense.

| **Proposal Specific Objective** | **Scope Item** | **Subsystem / Module** | **Mapped User Stories** | **Defense Verification Benchmark** |
| --- | --- | --- | --- | --- |
| **Objective 1:** Gravimetric tracking of CO2 mass loss, pH, and temp telemetry via ESP32. | Scope 1, 2 | ESP32 Firmware + Sensors + Mobile HMI Screen | US-OFC-01, US-OFC-02 | End-to-end telemetry streaming; screen update at least once every 5 seconds; zero-tare check. |
| **Objective 2:** Soft-sensor model for fractional conversion & calcium concentration (g Ca/L). | Scope 3 | Python Kinetic Engine + Mobile HMI View | US-OFC-03 | Calculation check against known mass-loss steps; accuracy against titration is tested under Objective 4. |
| **Objective 3:** Kalman filter rate estimation, completion forecast, and supervised endpoint gating. | Scope 3, 4 | Kalman Module + Kinetic Model + 7-State Monitoring FSM | US-OFC-04, US-OFC-05 | Forecast error of no more than 15% on average at the 6-hour checkpoint (proposed); candidate review gating with automatic physical actuation disabled in monitoring-only mode. |
| **Objectives 4 & 5:** 30-batch EDTA titration comparison and five-pair manual comparison. | Scope 6, 10 | Mobile Titration Input Form + CSV Exporter; study worksheet for the paired comparison | US-OFC-06 | Triplicate titration entry; automatic MAPE computation and .CSV export; completed worksheet for the five pairs. |
| **Objective 6:** Cross-platform mobile app with notifications & calculated dilution ratios. | Scope 7, 8 | Mobile Push Service + QR Scanner + Dilution Engine | US-GAR-01, US-GAR-02, US-GAR-03, US-GAR-04, US-GAR-05 | Push alert delivery test; mathematical dilution verification (g Ca/L to mL of stock per L of water). |
| **Objective 7:** Seedling-test evidence and public release of the reaction-curve dataset. | Scope 9, 10 | CSV Exporter + Crop Guidance Content | US-OFC-06, US-GAR-04 | Exported dataset ready for public release; application guidance reflects seedling-test findings and states that no yield benefit has been shown. |





## **6. Proposal Constraints Affecting the Software**

The proposal's stated limitations shape what the software can promise. They are listed here so acceptance criteria are read within that scope.

| **Area** | **Constraint** |
| --- | --- |
| **Power dependency** | The reactor has no built-in battery. A separate 500 VA uninterruptible power supply is planned and covers about 2 to 4 hours; a longer outage stops the batch, which is then held and not used. Edge buffering (US-OFC-02) covers network loss only, not power loss. |
| **Batch size** | Small laboratory-scale batches of 4.0 L of vinegar in a 5.0 L vessel. Large-scale or continuous production is out of scope. |
| **Materials** | Only chicken eggshell with cane vinegar will be tested. The software is built to accept other materials later, but they are not verified. |
| **Product type** | A calcium fertilizer to feed plants, not a liming agent for neutralizing acidic soil. The app's dilution guidance is foliar/feeding oriented. |
| **Agronomic testing** | Single crop, controlled screenhouse, four-week seedling test; no fruit yield or blossom-end rot data. Crop presets in the app beyond the tested crop are reference content only. |
| **Hardware status** | Indoor academic prototype: not weatherproofed, ruggedized, or certified for commercial fertilizer production. |



