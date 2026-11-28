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
  - Compare `02_Chapter_1-3_Final.md` Section 1.4.2 (currently excludes duck and quail) against `Eggs - Server/algorithm/research/12_supplementary_multi_species_avian_eggshell_kinetics.md`, `08_unresolved_questions_and_future_roadmap.md` (`HD01-HD06`, `EV01-EV10`, notably `EV09` for supplementary feeds), and `backend/app/algorithm_math.py`.
  - Verify which species parameters are conditional geometric/stoichiometric models versus empirically calibrated profiles, and confirm contamination gates (salted duck egg `NaCl`, membrane/wax pretreatment, shell density/thickness variance).
- Soft sensor and state estimation:
  - Compare `04e_TF_Panel_Edition.md` and Chapter 3 against `03_gravimetric_state_estimation_and_evaporation.md`, `04_sensor_fusion_and_kalman_filter_design.md`, and `EggsFertAlgorithm`.
  - Check naming (two-state linear Kalman filter on corrected mass loss vs. EKF on pH/EC), Joseph-form finite-precision checks, median filter correlation, and whether kinetic ETA is enabled or gated pending identification.
- Endpoint detection and safety interlocks:
  - Compare Chapter 1/3 and `04e_TF_Panel_Edition.md` against `05_endpoint_detection_and_safety_interlocks.md`, `algorithm_math.py`, and `EggsFertReplay.h` exact 7-state monitoring FSM (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`).
  - Distinguish actual firmware reality (monitoring-only, `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, all automatic actuator requests `false`) from historical candidate safety thresholds (`pH >= 5.8`, `T < 45 C` stop / `40 C` rearm) which are NOT installed automation defaults; classify autonomous-drain manuscript claims as `Implementation-Gap` or `Evidence-Blocked` rather than `Aligned`, and verify plateau rate units (`g/h` vs. `g/min`).
- Hardware, sensors, and calibration evidence:
  - Compare `05a_Literature_Studies.md`, `05b_IoT_Hardware_Specification.md`, and Chapter 3.5 against `Eggs - IoT` (`DualNode`, `SingleNode`, `calibration_logs/`, `testing_logs/`).
  - Verify ESP32-S3 topology (SingleNode 5-inch vs. DualNode 4-inch ST7796S), DualNode-only peripherals conflicting with unstirred/minimal thesis claims (`PwmAgitator` GPIO14, ultrasonic `LevelSensor` GPIO1/2, hardware `EstopInput` GPIO8, `NimBLE` BLE), actual sensor models (`PH-4502C` vs. `SEN0161`, `ADS1115` proposed vs. installed, `HX711` two-wire synchronous protocol, `DS18B20` 1-Wire), GPIO allocation, and real calibration record counts.
- Backend, mobile, and offline sync:
  - Compare Chapter 1.4.1 and 3.3 against `Eggs - Server` (`repository_map.md`, `docs/ALGORITHM_ENGINE.md`, `docs/IOT_ALGORITHM_API.md`).
  - Note clearly where current thesis text excludes a web dashboard while local server admin tooling exists for development/research replay.
