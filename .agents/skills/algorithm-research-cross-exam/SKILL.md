---
name: algorithm-research-cross-exam
description: "Cross-examines Eggs-Research thesis manuscripts against Eggs - Server and Eggs - IoT algorithm research, numerical implementations, hardware pinouts, and calibration logs."
---
# Algorithm and engineering cross-examination

Read [AGENTS.md](../../../AGENTS.md), [repository_map.md](../../../repository_map.md), [research-integrity](../../rules/research-integrity.md), [security](../../rules/security.md), and [cross_exam_matrix.md](references/cross_exam_matrix.md). Treat sibling repositories (`Eggs - Server`, `Eggs - IoT`) as optional read-only evidence inputs when present in the workspace; if absent, record unavailable sibling verification explicitly rather than guessing implementation details.

1. Inventory authoritative engineering sources before comparing claims:
   - In `Eggs - Server`: inspect `algorithm/research/` (including `08_unresolved_questions_and_future_roadmap.md` release gates `HD01-HD06`/`EV01-EV10`, `12_supplementary_multi_species_avian_eggshell_kinetics.md`, and `references_and_bibliography.md`), `algorithm/audit/` reports, `backend/app/algorithm_math.py`, and `docs/ALGORITHM_ENGINE.md`.
   - In `Eggs - IoT`: inspect `libraries/EggsFertAlgorithm/`, `tests/algorithm/`, `DualNode/`, `SingleNode/`, `calibration_logs/`, and `testing_logs/`.
2. Reconcile mathematical and algorithmic definitions: verify molar-mass bases, stoichiometry, multi-species avian profile status (implemented vs. withdrawn/gated under `EV09`), linear KF vs. EKF naming, state vectors, `Q`/`R` covariance units, float64 vs. float32 numerical safeguards, evaporation handling, and offline chunked sync semantics (`50`-record blocks, application acknowledgment before delete).
3. Reconcile hardware and firmware architecture: distinguish actually wired/tested hardware (DualNode ESP32-S3 Node 1 Controller with `PwmAgitator`, ultrasonic `LevelSensor`, and hardware `EstopInput` + Node 2 4-inch SPI HMI Gateway with `NimBLE` BLE, or legacy SingleNode Sunton ESP32-8048S050C) from proposed additions (`ADS1115`, `PCF8574`, sediment filter, solenoid valve, peristaltic pump), and verify GPIO conflict records and actual calibration log provenance.
4. Reconcile safety and control boundaries: separate actual firmware reality (monitoring-only, `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, all automatic actuator requests `false`, release gates `HD01-HD06`/`EV01-EV10` open) from unvalidated historical candidate safety thresholds (`pH >= 5.8`, `T < 45 C`, `5 kg` load-cell limits), which are NOT installed automation defaults yet must never be relaxed without empirical validation.
5. Classify every discrepancy in a Cross-Examination Discrepancy Matrix (`Aligned`, `Manuscript-Stale`, `Implementation-Gap`, or `Evidence-Blocked`) and recommend the exact bounded manuscript update without modifying sibling repositories unless explicitly requested (if sibling edits are explicitly requested, read that repository's `AGENTS.md`, `repository_map.md`, and `git status --short` first).

Sources: [cross_exam_matrix.md](references/cross_exam_matrix.md), EggsFert 2026-11-11 algorithm audit protocol, [K-Dense-AI scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (`peer-review`).
