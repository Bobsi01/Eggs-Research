# Remaining and Unresolved Findings Report (Portfolio, Codebase, and Execution Gates)

**Project:** Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement  
**Audit Date:** 2026-12-02 (Verified against live workspace state at 00:45+08:00)  
**Scope:** Complete register of resolved local regressions and every finding/gate currently **not resolved** across:
1. Live local disk manuscripts in `Paper Revisions/Quill and Duck - proposed/` (Category 1 regressions from the `2026-12-01 13:10–16:00` plain-prose rewrite pass are now **resolved locally**; external Google Docs re-sync is deferred under **Option A**);
2. Residual Round-5 blind panel Minor / external-provenance items;
3. Active codebase and ongoing physical hardware-build deliverables (`Eggs - IoT`, `Eggs - Server`, `Eggs - App`); and
4. Unexecuted laboratory, agronomic, community, fiscal, procurement, and regulatory empirical gates (Category B items set aside because hardware fabrication and tests are still ongoing).

---

## 1. Executive Status Matrix

| Workstream | Current Verified State | Unresolved Count / Status | Blocking or Action Owner |
|---|---|---|---|
| **A. Local Manuscript Regressions (`13:10–16:00` edits) & Theoretical Defense Panel** | **Resolved locally (`PASS`, `0` defects across 10 QA checks; Round 2 `panel2-*` `Ready for Defense`, `9.5–10/10`, `0B/0M/0m`):** `02`/`03` (`251,244` B / `1,402` L / `f5b7e5c0511f`), `04a`–`04e`, and `05a` cleaned and panel-cleared; `02a`/`04`/`07`/`08`/`08a` normalized to `0` CRLF (`0` `\u200e` in `08`); `01` untouched (`7bf52361f412`); Report `12` Section `3.6` updated | **`0` open local defects (Resolved)** | Closed locally (`@panel-verifier` PASS + 7-seat `panel2-*` `Ready for Defense`) |
| **B. Google Docs Sync Drift (Option A)** | `16Lmo8JU0i0qDz3aUy7X4FQi_aNv-5DUhU6yV3MIJKEw` holds the `08:58` QA-verified baseline across `14/14` tabs while local disk holds the cleaned post-cleanup revisions; tab `t.sby9rgzhpycx` title remains `Schematic :)` (`500` error on rename) | **`2` sync discrepancies (Option A deferred)** | User review & `gdocs` plugin OAuth sign-in before Google Docs re-sync + HTTP `500` rename retry |
| **C. Ongoing Hardware Fabrication & Firmware (`Eggs - IoT`)** | Actuation compile-locked (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`), `HD01` I2C/`ADS1115` unwired, `DS18B20` ATC missing, `0.0F`/`1.0F` defaults force `HOLD_REVIEW`, `OP-UI-01` / `OP-FW-01` / `OP-PW-01` open | **14** firmware/hardware deliverables | Phase 2 hardware assembly & firmware integration |
| **D. Backend & Mobile Client (`Eggs - Server`, `Eggs - App`)** | Server `calcium_estimate_g = None`, `eta_s = None`, `evap()`/`ScalarRLS`/`arrhenius()` unwired, `max_length = 500` vs. IoT `512`; `Eggs - App` carries stale `21`-day / `360 g` mock constants & outdated `TECH_STACK.md` | **6** software integration gaps | Phase 2 backend/mobile synchronization |
| **E. Unexecuted Lab, Field, Fiscal & Regulatory Gates** | Round-5 empirical Majors (`04a`, `04b`, `04c`, `04e`, `02`, `05a`) set aside during build: `EV01–EV09`, Obj. 4/5/7 trials, WTP/MOA/GF MOOE sheets, PhilGEPS RFQs, `PD 1144` / `RA 10173` filings | **19** empirical/institutional deliverables (`21` Round-5 empirical Majors/hybrids mapped) | Lab validation, Barangay 173 engagement, post-thesis LGU/FPA |

---

## 2. Category 1 — Local Manuscript Regressions and Formatting Defects (Resolved Locally)

Between `13:10` and `16:00` on `2026-12-01`, an automated plain-prose rewrite pass modified `01` through `07` on local disk, introducing table-column breaks, duplicated words, dangling `:line` fragments, and `CRLF`/`\u200e` drift. All Category 1 local defects have now been **remediated on disk and verified clean (`PASS`, `0` defects across all 10 QA checks)**, while external Google Docs re-sync is deferred under **Option A** (Section `2.5`).

### 2.1 Broken Markdown Tables in Technical Feasibility — Resolved
- **Location:** [04e_TF_Panel_Edition.md](04e_TF_Panel_Edition.md) (`52,148` B, `332` lines, `0` CRLF, SHA-256 `891ecb6d7001`)
- **Resolution:** Normalized the former unescaped `|rate|` expressions (`L121`, `L136`). Full-portfolio table audit across `02`–`08a` confirms **`0` broken Markdown table rows** (every row's unescaped `|` count matches its header).

### 2.2 Duplicated Words, Broken Grammar, and Dangling Line-Number Artifacts — Resolved
- **Locations:** [02_Chapter_1-3_Final.md](02_Chapter_1-3_Final.md) and byte-identical [03_REVISED_TEMPLATE.md](03_REVISED_TEMPLATE.md) (`251,244` B, `1,402` lines, `0` CRLF, SHA-256 `f5b7e5c0511f`); [04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md) (`60,397` B, `569` lines, `0` CRLF, SHA-256 `ff411ff2eefe`).
- **Verification Summary on Disk (`0` Defects):**
  1. **Duplicate / Garbled Tokens (`0` remaining across `02`–`08a`):** Removed all occurrences of `empirical empirical`, doubled `empirical validation gate`, `dry dry`, `startup startup`, `Server server`, `stage stage`, `watchdog timer watchdogs`, and `04b` `year Year` (while preserving valid scientific binomials such as `Gallus gallus`).
  2. **Dangling `:line` Fragments & Code/Gate Leaks (`0` remaining):** Removed all orphaned `:line` fragments across `02`–`08a`, removed raw `02:987` JSON strings, and eliminated remaining raw code/route/macro/gate leaks and inline prose backticks across `02`–`07` (with triple backticks used solely for fenced `mermaid` blocks).
  3. **LaTeX, Emoji, and Financial Invariants (`0` defects):** Confirmed `0` stray raw LaTeX `$...$` tokens across `02`–`07`, `0` emojis/emoticons across `01`–`08a`, byte-identity between `02` and `03` (`f5b7e5c0511f`), and intact Two-Ledger invariants (`32,831.75`, `30,331.75`, `14,588.00`, `19,424.19`, `-₱56,879.56`, `1.28`, `54.63%`, `57.95%`).

### 2.3 Mixed Windows `CRLF` Line Endings in Ancillary Markdown Files — Resolved (Frozen `01` Excluded)
All active manuscripts and ancillary files (`02a` and `02`–`08a`, plus `09`–`13`) now use pure Unix `LF` (`0` CRLF):
- [02a_Cover_Page.md](02a_Cover_Page.md): `586` B, `41` lines, `0` CRLF, SHA-256 `f8765aafd68a`
- [04_Feasibility_Studies.md](04_Feasibility_Studies.md): `1` B, `1` line, `0` CRLF, SHA-256 `01ba4719c80b`
- [07_User_Stories.md](07_User_Stories.md): `18,417` B, `243` lines, `0` CRLF, SHA-256 `f5f1e9d21f6c` (all 3 empty `()` unit placeholders filled)
- [08_TO-DOS.md](08_TO-DOS.md): `2,233` B, `111` lines, `0` CRLF, SHA-256 `16359fa645da`
- [08a_SDP_Reporting.md](08a_SDP_Reporting.md): `4,969` B, `63` lines, `0` CRLF, SHA-256 `7d0833a31e6c`
- [01_Project_Proposal.md](01_Project_Proposal.md): `6,892` B, `70` lines, `70` CRLF, SHA-256 `7bf52361f412` — **frozen original CS 118 baseline, intentionally untouched** per `.agents/rules/research-integrity.md`.

### 2.4 Legacy Team Task File Hygiene and Empty Placeholder — Resolved Locally
- [04_Feasibility_Studies.md](04_Feasibility_Studies.md) is now a clean `1`-byte `LF` placeholder (`01ba4719c80b`), functionally superseded locally by `04a`–`04e` (its Google Docs tab `t.33o1k871nh6e` `Feasibility Studies` acts as a parent container tab).
- [08_TO-DOS.md](08_TO-DOS.md) (`2,233` B, `111` lines, SHA-256 `16359fa645da`) now has **`0` `CRLF`** and **`0` `\u200e`** characters while preserving its historical pre-defense team checklist wording intact.

### 2.5 Google Docs Sync Drift (Option A Deferred) & Theoretical Panel Clearance
Local disk manuscripts and the addendum in [12_Final_Blind_Panel_Convergence_Report.md](12_Final_Blind_Panel_Convergence_Report.md) (Section `3.6`, `2026-12-01 22:50+08:00`) are now synchronized and verified clean. In post-cleanup college-level theoretical defense review, the 7-member panel (`panel-*`) flagged `0` Blockers, `2` Majors (`04b:196`, `04d:97,100,105`), and Minors; all `2` Majors and all Minors were resolved and re-verified clean in Round 2 (`panel2-*`: all 7 seats **`Ready for Defense`**, scores **`9.5/10` to `10/10`**, `0` Blockers, `0` Majors, `0` Minors). Under **Option A**, external Google Docs re-sync (`16Lmo8JU0i0qDz3aUy7X4FQi_aNv-5DUhU6yV3MIJKEw`) remains **deferred** pending user review of the cleaned local output and `gdocs` plugin OAuth sign-in, leaving the `08:58` QA-verified baseline live on Google Docs in the interim:

| File | Report `12` (`08:58` Google Docs Baseline) | Post-Panel Live Disk State (`00:45`) | Sync Status (Option A) |
|---|---|---|---|
| [02_Chapter_1-3_Final.md](02_Chapter_1-3_Final.md) / [03_REVISED_TEMPLATE.md](03_REVISED_TEMPLATE.md) | `249,355` B / `1,358` L / `88041fb7d15e` | `251,244` B / `1,402` L / `f5b7e5c0511f` | Panel-cleared (`9.6–9.7/10` `Ready for Defense`); Docs re-sync deferred (Option A) |
| [04a_Cost-Benefit_Analysis.md](04a_Cost-Benefit_Analysis.md) | `102,969` B / `710` L / `cc0322fdb7ac` | `81,149` B / `731` L / `235e1e9e39b3` | Panel-cleared (`10/10` `Ready for Defense`); Docs re-sync deferred (Option A) |
| [04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md) | `78,718` B / `559` L / `41e2473ac20c` | `60,397` B / `569` L / `ff411ff2eefe` | Panel-cleared (`9.8/10` `Ready for Defense`); Docs re-sync deferred (Option A) |
| [04c_MF_Panel_Edition.md](04c_MF_Panel_Edition.md) | `80,587` B / `407` L / `ae4e129eeac5` | `56,419` B / `414` L / `d0051a8f3882` | Panel-cleared (`9.8/10` `Ready for Defense`); Docs re-sync deferred (Option A) |
| [04d_OF_Panel_Edition.md](04d_OF_Panel_Edition.md) | `86,855` B / `304` L / `f42e074dbf2f` | `58,320` B / `314` L / `0ce0539e4791` | Panel-cleared (`9.5/10` `Ready for Defense`); Docs re-sync deferred (Option A) |
| [04e_TF_Panel_Edition.md](04e_TF_Panel_Edition.md) | `80,289` B / `338` L / `09bbf2d18074` | `52,148` B / `332` L / `891ecb6d7001` | Panel-cleared (`9.8/10` `Ready for Defense`); Docs re-sync deferred (Option A) |
| [05a_Literature_Studies.md](05a_Literature_Studies.md) | `61,307` B / `238` L / `6c994ed627b5` | `58,470` B / `238` L / `d824570511f3` | Cleaned locally (`0` defects); Docs re-sync deferred (Option A) |
| Schematic tab (`t.sby9rgzhpycx`) | Content & `3/3` PNGs synced (`08:58`) | Local [05_Schematic.md](05_Schematic.md) `18,613` B / `148` L / `1e5d0f07e9a8`; tab title remains `Schematic :)` | Tab rename still pending Google API HTTP `500` retry |

*Note:* [01_Project_Proposal.md](01_Project_Proposal.md) remains frozen/untouched at `7bf52361f412` (`6,892` B, `70` L). [05_Schematic.md](05_Schematic.md) (`18,613` B, `148` L, `1e5d0f07e9a8`), [05b_IoT_Hardware_Specification.md](05b_IoT_Hardware_Specification.md) (`35,619` B, `194` L, `b39091ef2e0a`), [05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md](05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md) (`28,191` B, `115` L, `dee824087aaf`), [06_Baranggay_Appointment.md](06_Baranggay_Appointment.md) (`2,991` B, `38` L, `6d8b65d26f4a`), [07_User_Stories.md](07_User_Stories.md) (`18,417` B, `243` L, `f5f1e9d21f6c`), and six `.agents/` files also carry uncommitted `2026-12-01` local edits in `Eggs-Research` (`0` CRLF across `02a` and `02`–`13`).

---

## 3. Category 2 — Residual Non-Test Panel Notes and External Bibliographic Caveats

These items from Round 5 examiners were intentionally left open because they reflect external publisher metadata quirks or depend on formal primary records not yet collected:

1. **Secondary / News / Marketplace Proxy Citations ([04c_MF_Panel_Edition.md](04c_MF_Panel_Edition.md), `blind5-mf` `m3`):** `BetterCaloocan (2025)`, `Citypopulation.de (2025)`, `Daily Tribune (2024)`, and online `NutriHydro` / bulk supplier listings remain interim citations until replaced by Certified True Copies of PSA Census / Barangay 173 LBM tables, DILG FDP Portal GF MOOE sheets, and formal PhilGEPS contractor quotations.
2. **External Crossref Metadata Gaps ([04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md), `blind5-ff` `m4`):** Upstream Crossref anomalies cannot be altered by the team and remain documented in the Bibliographic Note: `Memar & Manteghian (2024)` has no Crossref DOI, `Laborte & Hitalia (2025)` and `Rahouma (2025)` have null Crossref metadata fields, and `Mopera et al. (2021)` omits the sixth co-author (`Sumague, M. J. V.`) in Crossref/OpenAlex versus the published *Food Research* PDF (`İkiz et al., 2024` similarly shifts `Öz, B. C.` vs. `Can Öz, Burak`).
3. **Literature Venue Concentration & Analog Boundaries ([05a_Literature_Studies.md](05a_Literature_Studies.md), `blind5-lit` `m2` & Oral Q5):** `Liu et al. (2022)` appeared in Hindawi's *Journal of Sensors* (discontinued by Wiley in 2024, though un-retracted and supplemented by peer-reviewed weighing studies), 6 of 26 primary works (`23.1%`) are MDPI venues, and kinetic/EKF citations (`Raiymbekov et al., 2024` ore leaching `14.69–35.78 kJ/mol`; `Liu & McAuley, 2025` simulated CSTR) remain literature analogs until experimental eggshell-vinegar `Ea` and covariance datasets are collected.

---

## 4. Category 3 — Unresolved Codebase, Hardware Build, and Phase 2 Software Integration Debt

The physical reactor build, firmware commissioning, server soft-sensor wiring, and mobile client alignment remain actively incomplete across sibling repositories:

### 4.1 Embedded Hardware & Firmware (`Eggs - IoT`)
1. **Physical Actuation Safety Lockout (Intentional Until Final Sign-Off):** `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` remains locked across all three `BlinkAlgorithmAdapter.h` headers (`DualNode/Node1_Controller/src/BlinkAlgorithmAdapter.h:12`, `SingleNode/Blink/src/BlinkAlgorithmAdapter.h:12`, and `tests/interlock_firmware_probe/BlinkAlgorithmAdapter.h:12`). Firmware builds (`arduino-cli compile` green) have not been uploaded/energized against live pumps, agitator, crusher, or solenoid hardware.
2. **Undeclared `ADS1115` I2C Pins & Driver (`HD01`):** `node1_pins.h:15-41` declares zero I2C `SDA/SCL` pins and `Node1_Controller` lacks an `ADS1115` driver and `2:1` resistor divider integration (`0–5.0 V -> 0–2.50 V`). Native ESP32-S3 ADC exhibits `+/- 0.31 pH` jitter and clips linear calibration above `2,900 mV` (`MaxValidAdcMv = 3000UL` sits `100 mV` above `ESP32-S3 Series Datasheet v2.2` `ATTEN3` `0–2900 mV` range).
3. **Uninstalled Safety & Level Hardware (`HD02–HD05`):**
   - `NODE1_ESTOP_HARDWARE_INSTALLED = 0` (physical NC E-stop switch on `GPIO 8` pending mechanical wiring, `HD05`).
   - `NODE1_LEVEL_SENSOR_INSTALLED = 0` (ultrasonic sensor disabled until foam/headspace gating verified).
   - `0–5 kg` full-span HX711 calibration (`HD02`; existing bench log capped at `300.8 g`), splash-shielded wiring/venting (`HD03`), and motor stall/position verification (`HD04`) remain uncompleted.
   - Legacy `SingleNode` PCB (`esp32_8048s050_pins.h:55-90`) still requires `PCF8574` (`HD06`) plus physical PCB trace cuts on `GPIO 18` and `GPIO 38` if ever assembled.
4. **Placeholder Boot Calibration Defaults Force `HOLD_REVIEW` (`ControlTasks.cpp:36-40`):** Stock firmware ships `LoadCellCalibrationFactor = 1.0F`, `PhNeutralVoltageMv = 0.0F`, and `PhAcidVoltageMv = 0.0F`, causing `isCalibrated() == false` and locking `HOLD_REVIEW` on every stock boot.
5. **Missing Nernst Temperature & Slope Safeguards (`NonBlockingPH4502C.cpp:44, 60-68`):** `DS18B20` Nernst automatic temperature compensation (`ATC`) is unimplemented (`L60-68`), and two-point calibration currently accepts any `abs(v2 - v1) > 1.0 mV` (`L44`) without an `85–105%` Nernst slope validation guard (`OP-UI-01`).
6. **Unreachable `COMPLETE_RECORDED` & Missing `pH >= 5.20` Completion Check:** `BlinkAlgorithmAdapter::requestRecordComplete()` (`L154-160`) has zero callers in `Node1_Controller` / `Node2_HmiGateway`, and `EggsFertIpc::CommandType` (`EggsFertIpc.h:32-41`) lacks a `RecordComplete` opcode (`OP-UI-01`). Additionally, `Monitor::step()` allows `CANDIDATE_REVIEW --> COMPLETE_RECORDED` without enforcing `pH >= 5.20`, and `ControlTasks.cpp:523-563` only logs `active_batch_state` (`Monitoring`, `CandidateReview`, `CompleteRecorded`) to microSD, omitting `HOLD_REVIEW` and `FAULT_LATCHED` events.
7. **Cold-Reboot `HTTP 409` SD Stall & Offline NTP Deadlock (`OP-FW-01`, `OP-PW-01`):**
   - `ControlTasks.cpp:469` resets `sample_seq = 0UL` on power loss while `GatewayTasks.cpp:113-124` generates volatile `HMI_B_<millis/1000>_<nonce>` IDs, risking `HTTP 409` uniqueness collisions against `uq_device_telemetry_seq` that permanently stall `CloudSync.cpp:244-246` head-of-line SD acknowledgment until NVS sequence/batch-ID persistence is built.
   - `CloudSync::isTimeSynced()` (`CloudSync.cpp:275-289`, requiring epoch `> 1700000000` via public NTP) silently blocks `isApiReady()` on local LAN-only routers lacking external internet/NTP.
   - Live standby draw (`~3.51 W` planning estimate) and `500 VA` UPS (~`2–4 h` practical hold-up vs. `24–29 h` run) have not been wattmeter-benchmarked (`OP-PW-01`).
8. **Hardcoded Quiescent Motion & Non-Discriminating Rate Threshold (`TR-07`, `TR-11`):**
   - `ControlTasks.cpp:50, 383-392` hardcodes `msg.moving = false` and `PwmAgitator = 0%`, meaning unflagged stirring would bypass motion-disturbance clearing and settling resets.
   - `defaultLiveConfig()` sets `R = 0.04 g^2`, `q = 1e-6 g^2/s^3`, and `rate_limit_g_h = 30.0 g/h`, yielding steady-state `rate_sd = 17.19 g/h` (`2 s`) / `21.85 g/h` (`60 s`) against a `~1.93–2.34 g/h` reaction average—passing `|rate| + rate_sd < 30.0` trivially from `t = 0` until tuned `< 2 g/h`.
   - `max_batch_s = 200,000 s` (`55.56 h`) risks mid-batch `HOLD_REVIEW` timeout on slow quiescent runs.
9. **HMI Tare Label (`ui_manual.cpp:192`):** `ZeroLoadCell` currently displays `"TARE SCALE"` with no guided `500 g` check-weight prompt (`OP-UI-01`).

### 4.2 Backend Server (`Eggs - Server`)
1. **Phase 2 Soft Sensor Unwired in Ingest (`algorithm_math.py`, `overview.py:110-113`):** Production ingest returns `calcium_estimate_g = None` and `eta_s = None`; `evap()`, `ScalarRLS`, and `arrhenius()` remain unwired standalone primitives, and `GET /api/v1/overview` still reports `"mqtt": "not_integrated"`, `"scientific_algorithm": "not_implemented"`, and `"push": "simulation_only"`.
2. **Firmware Parity Sync Needed (`algorithm.py`, `iot_algorithm.py`, `schemas.py`):** Server `algorithm.py` uses `max_length = 500` and omits the firmware `OverTemp >= 45.0 C` interlock and `streaming_mode` (`512`-sample rolling pH window) extensions implemented in `Eggs - IoT`.

### 4.3 Mobile Application (`Eggs - App`)
1. **Legacy Seed Constants & Tech Doc Drift (`package.json`, `EggsFertDataContext.tsx`, `TECH_STACK.md`):** Existing `Expo ^58.0.26` / `React Native 0.88.1` (`minSdkVersion 24` / `targetSdkVersion 36`, `StyleSheet`-styled) client still holds obsolete legacy parameters (`21`-day fermentation, `360 g` shell, `450 mL` acid, `5.72 g/L`, `1:42` mix ratio) and an unupdated `Eggs - App/TECH_STACK.md` (`2026-10-15`), pending Phase 2 REST synchronization (`mobileApiService.ts`).

---

## 5. Category 4 — Unexecuted Empirical, Field, Fiscal, Procurement, and Regulatory Gates (Set Aside During Build)

All Round-5 blind panel **Major** objections in [04b_FF_Panel_Edition.md](04b_FF_Panel_Edition.md) (`2/2`), [04c_MF_Panel_Edition.md](04c_MF_Panel_Edition.md) (`4/4`), [04a_Cost-Benefit_Analysis.md](04a_Cost-Benefit_Analysis.md) (`1` purely empirical + `3` hybrid), [04e_TF_Panel_Edition.md](04e_TF_Panel_Edition.md) (empirical kinetic/trial side), and [02_Chapter_1-3_Final.md](02_Chapter_1-3_Final.md) (Objectives 4, 5, 7 execution) cannot close on paper until physical tests, fieldwork, and institutional approvals occur:

| Gate Domain | Remaining Unresolved Requirement / Empirical Question | Affected Papers | Concrete Closure Criteria |
|---|---|---|---|
| **Wet-Lab Chemistry & Kinetics (`EV01–EV09`)** | Lot vinegar titration (`45.0 g/L` assumed, `EV01`); shell `CaCO3` purity (`95%`) & membrane tare fraction (`EV02`); `30 h` (`> 90 h` duck) load-cell creep + quiescent vs. `1,000 rpm` stirred conversion (`76%` shell conversion drops Full Stack NPV to `-PHP 18,355.64` vs. `+PHP 3,048.27` base ceiling); `r_evap` blank runs & Henry `CO2` lag (`EV05–EV06`); Arrhenius `Ea` identification (`24.5 kJ/mol` uncalibrated); multi-species quail/duck empirical runs (`EV09`) | `02`/`03`, `04a`, `04e`, `05a`, `05c` | Executed lab logs (`EV01–EV09`), `LossFilter` `q` / `< 2 g/h` tuning, verified quiescent yield & Arrhenius parameters |
| **Objective 4 Accuracy Validation (`EV07`)** | Zero paired EDTA titrations run yet; theoretical Davies `pH_eq ~ 5.40` leaves `~0.20 pH` above `5.20`; Gaussian `10% MAPE` yields `95% LoA ~ +/- 24.6%` (`11.57%` tail exceedance above `1.15x` safety factor) | `02`/`03`, `04e`, `05a` | `30` paired batches × `3` Patton-Reeder EDTA titrations (`<= 10%` MAPE, `95% LoA <= +/- 15%` or widened `k*sigma` dilution multiplier) + optional `PHP 1,950` UPLB AAS check |
| **Objective 5 Time-Motion & Variance** | Active operator labor hours remain unmeasured (`1.5 h/batch` compressed vs. `2.0–2.75 h/batch` SOP staffing cuts Base NPV by `22.1%–55.3%`; Full Stack leaves `PHP 3,048.27`); actual PPE, boiling-water energy, CIP rinse utilities (`~PHP 15–35/batch`), and `5 kg` load-cell safety vs. `19 L` carboys untested | `02`/`03`, `04a`, `04b`, `04d` | `n = 5` split-lot manual vs. Eggsfert comparative runs measuring `h/batch`, batch `[Ca]` variance (`F` / Brown-Forsythe / `CV`), and metered PPE/sanitization utilities |
| **Objective 7 Agronomic Trials & Open Data** | *Ex-ante* `60%` value-retention (`VR`) hypothesis against boron-chelated `NutriHydro CalBor Supreme` (`PHP 32.00/g Ca`) is unverified (`57.95%` / `58.19%` Full Stack switching floor leaves ~`2` percentage-point buffer); `T4` (`1:300`, `42.39 mg Ca/L`) overdosing/acetic-acid response untested | `02`/`03`, `04a`, `04b`, `04c`, `04e` | `50`-pot RCBD tomato trial (`T1–T5`), ANOVA/Tukey HSD proving `VR >= 54.8%` (or `>= 58.0%` Full Stack), Zenodo `CC BY 4.0` dataset deposit |
| **Barangay Governance, WTP, & UAT** | September 15, 2026 visit was exploratory reconnaissance only (not a signed MOA; zero baseline gardener headcount recorded); `0` WTP interviews; `0` DILG-documented North Caloocan gardens; `0` verified baseline `NutriHydro` buyers; UAT unexecuted; Android `< 7.0` gardener phone exclusion mitigation untested in field | `02`/`03`, `04c`, `04d`, `06` | Signed Barangay 173 endorsement/MOA, RA 10173 DPO custody/consent forms, `N = 30–50` WTP/practice survey, `n = 5 / 15` ISO/IEC 25010 UAT |
| **LGU Finance, Procurement & Regulatory** | Barangay 173 FY 2025/2026 General Fund MOOE sheets unretrieved (`-PHP 56,879.56` 5-yr fiscal NPV requires ongoing budget subsidy or `63.78%` avoided NutriHydro spend); Table 4 commercial turnkey range (`PHP 24,494.40–PHP 31,340.40`) uses informal allowances rather than PhilGEPS contractor quotes; post-thesis FPA `PD 1144` registration (`~PHP 9,130–PHP 15,680` fees + `~PHP 15,000–PHP 60,000+` bioefficacy + DENR-EMB CNC/ECC) carries `PHP 0` in Ledger 2 | `04a`, `04b`, `04c` | Retrieved Barangay GF MOOE sheets, formal RA 12009 / PhilGEPS RFQs, City/CEMD or vendor CPR sponsorship plan for FPA `PD 1144` & `RA 10068` compliance before public distribution |

---

## 6. Recommended Priority Order Once Build and Tests Advance

1. **Immediate Documentation Cleanup & Google Docs Re-Sync (Pre-Build):**
   - **Done (Local):** Remediated all Category 1 regressions (`04e` broken tables, `02`/`03` duplicate/garbled tokens and dangling `:line` fragments, `04b` `year Year`, `LF` normalization on `02a`/`04`/`07`/`08`/`08a` and `\u200e` removal in `08`, while preserving frozen `01_Project_Proposal.md` at `7bf52361f412`), verified `PASS` (`0` defects across all 10 QA checks), resolved all 7-seat theoretical-panel Majors/Minors (`panel2-*` Round 2 `Ready for Defense`, `9.5–10/10`, `0B/0M/0m`), and recorded the `2026-12-01 22:50+08:00` post-panel manifest addendum in [12_Final_Blind_Panel_Convergence_Report.md](12_Final_Blind_Panel_Convergence_Report.md) (Section `3.6`).
   - **Next (Option A Deferred):** Review cleaned local output, sign in to the `gdocs` plugin (`OAuth`), re-sync Google Docs (`16Lmo8JU0i0qDz3aUy7X4FQi_aNv-5DUhU6yV3MIJKEw`), and retry the `Schematic :)` (`t.sby9rgzhpycx`) tab rename when ready.
2. **Phase 2 Hardware & Firmware Integration:** Close `HD01–HD05`, `DS18B20` ATC, `OP-UI-01` (runtime calibration + `85–105%` slope guard + `RecordComplete` IPC + `pH >= 5.20` completion guard), `OP-FW-01` (NVS monotonic sequence/batch IDs + offline clock handling), `OP-PW-01` (`500 VA` UPS + bench wattage), `Eggs - Server` soft-sensor wiring, and `Eggs - App` parameter alignment while keeping `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` until safety verification passes.
3. **Empirical & Institutional Execution:** Run `EV01–EV09`, Objective 4 (30-batch EDTA), Objective 5 (active labor time-motion + variance), Objective 7 (50-pot RCBD + VR gate), Barangay 173 MOA / WTP survey / UAT / GF MOOE verification, PhilGEPS RFQs, and FPA compliance scoping prior to final oral defense.
