# Cross-examination alignment matrix

## Discrepancy classification decision matrix

|Class|Meaning|Manuscript action|
|---|---|---|
|Aligned|Manuscript matches audited algorithm research and Server/IoT reality|Retain with exact provenance note|
|Manuscript-Stale|Manuscript states superseded draft assumptions contradicted by audited docs/code|Update manuscript to match audited evidence|
|Implementation-Gap|Manuscript promises a feature not yet built in Server/IoT|Mark clearly as proposed/planned target, not implemented|
|Evidence-Blocked|Both prose and code lack empirical calibration or lab validation|Bound as hypothesis/validation gate; withhold safety claim|

## Mandatory cross-check domains

- Multi-species feedstock support (chicken, quail, duck) and release gates:
  - Compare `02_Chapter_1-3_Final.md` Section 1.4.2 (updated to cover clean quail and clean unsalted duck architecturally/stoichiometrically under `EV09`, excluded from enabled operational profiles pending empirical validation; salted/pidan/balut strictly excluded) against `Eggs - Server/algorithm/research/12_supplementary_multi_species_avian_eggshell_kinetics.md`, `08_unresolved_questions_and_future_roadmap.md` (active `HD01-HD05`, `EV01-EV09`; `HD06` legacy-SingleNode-only; `EV10` archival), and `backend/app/algorithm_math.py`.
  - Verify which species parameters are conditional geometric/stoichiometric models versus empirically calibrated profiles, and confirm contamination gates (salted duck egg `NaCl`, membrane/wax pretreatment, shell density/thickness variance).
- Soft sensor and state estimation:
  - Compare `04e_TF_Panel_Edition.md` and Chapter 3 against `03_gravimetric_state_estimation_and_evaporation.md`, `04_sensor_fusion_and_kalman_filter_design.md`, and `EggsFertAlgorithm`.
  - Check naming (two-state linear Kalman filter on apparent mass loss `L(t)` with unwired `evap()` in `ReplayEngine::ingest()` vs. EKF on pH/EC), Joseph-form finite-precision checks, median filter correlation, and whether kinetic ETA is enabled or gated pending identification.
- Endpoint detection and safety interlocks:
  - Compare Chapter 1/3 and `04e_TF_Panel_Edition.md` against `05_endpoint_detection_and_safety_interlocks.md`, `algorithm_math.py`, `BlinkAlgorithmAdapter.h`, and `EggsFertReplay.h` exact 7-state monitoring FSM (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`).
  - Distinguish actual firmware reality (monitoring-only, `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, all automatic actuator requests `false`; installed `T >= 45.0 C` -> `HOLD_REVIEW` firmware gate pending server `algorithm.py` parity; installed `pH >= 5.20` `DrainValve` interlock superseding historical `pH >= 5.80` with Davies-shifted `pH_eq ~ 5.40`) from uncalibrated physical automation defaults; classify autonomous-drain manuscript claims as `Implementation-Gap` or `Evidence-Blocked` rather than `Aligned`, and verify plateau rate units (`g/h` vs. `g/min`).
- Hardware, sensors, and calibration evidence:
  - Compare `05a_Literature_Studies.md`, `05b_IoT_Hardware_Specification.md`, `05_Schematic.md`, and Chapter 3.5 against `Eggs - IoT` (`DualNode`, `SingleNode`, `calibration_logs/`, `testing_logs/`).
  - Verify ESP32-S3 topology with **DualNode v1** (4-inch ST7796S HMI + Node 1 Controller, `A1 = PHP 12,246.00`) as the governing thesis BOM vs. legacy SingleNode 5-inch Sunton (`A1 = PHP 9,746.00`), distinguish active vs. gated peripherals (`PwmAgitator` GPIO14, `EstopInput` GPIO8 `NODE1_ESTOP_HARDWARE_INSTALLED = 0` budgeted pending switch fitment, `LevelSensor` GPIO1/2 `NODE1_LEVEL_SENSOR_INSTALLED = 0` disabled/excluded from `A1`, `NimBLE` BLE, standard `A1` `GPIO 21`/`38` pump/solenoid/sediment filter, `A1`-budgeted `Proposed` `ADS1115` `HD01`, and legacy-SingleNode-only `PCF8574` `HD06`), check Phase-2 commissioning gates (`OP-UI-01`, `OP-FW-01`, `OP-PW-01`, `DS18B20` ATC), and verify actual sensor models (`PH-4502C` vs. `SEN0161`, `HX711`, `DS18B20`), GPIO allocation, and real calibration record counts.
- Backend, mobile, and offline sync:
  - Compare Chapter 1.4.1 and 3.3 against `Eggs - Server` (`repository_map.md`, `docs/ALGORITHM_ENGINE.md`, `docs/IOT_ALGORITHM_API.md`).
  - Verify alignment between Chapter 1.4.1 #7 / `04d` React 19 + Vite commissioning/admin web dashboard and `Eggs - Server` local/cloud endpoints and replay tooling.

## Prose translation rule (internal audit vs. manuscript text)

- Keep exact implementation identifiers (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, `CloudSync.cpp`, `algorithm_math.py`, `/api/v1/...`, `FAULT_LATCHED`, `DS18B20_DATA`, `Touch::INT`, `HD01-HD06`, `EV01-EV10`) strictly in the internal cross-examination matrix for engineering traceability.
- When drafting or recommending text for thesis chapters, proposals, user stories, CBA, or feasibility studies, rewrite those constraints in plain academic/operational language (for example, *"the prototype runs in monitoring-only mode with automatic physical actuation disabled pending hardware and safety verification"*), never pasting code symbols or file paths into stakeholder manuscripts.
