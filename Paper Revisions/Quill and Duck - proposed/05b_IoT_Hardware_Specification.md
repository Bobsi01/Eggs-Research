# **EGGSFERT IOT HARDWARE & SENSOR SPECIFICATION DOCUMENT**


## **1. System Overview**

The Eggsfert Smart Reactor is an edge-controlled IoT reactor designed primarily around waste chicken eggshells (*Gallus gallus domesticus*, white and brown varieties, ~95% CaCO3 design baseline) and commercial Philippine cane vinegar (*Suka ng Tubo*, 4.5% w/v acetic acid design strength, titrated for each carboy) to produce liquid calcium acetate with an estimated concentration that is checked by titration. On-device binary64 linear Kalman mass-loss filtering, the 7-state monitoring FSM, and the 21 stoichiometric and kinetic calculation primitives match the backend server, whereas the over-temperature hold condition (T >= 45.0 °C) and streaming pH slope ring buffer (512-sample capacity) are currently firmware extensions pending backend replay parity synchronization (where server offline replay caps at 500 samples). The species-agnostic batch-recipe contract accommodates clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshell profiles once empirically validated under multi-species release criteria; salted (*itlog na maalat*), pidan, and tissue-contaminated *balut* duck shells remain strictly excluded. All monitoring and candidate endpoint evaluation execute on the controller via a 7-state deterministic FSM (boot-safe initialization, idle-safe standby, active monitoring, candidate endpoint review, hold review, latched fault, and completed record) with physical actuation compile-time disabled pending hardware integration, DS18B20 automatic temperature compensation (ATC), experimental validation, and Phase 2 commissioning sign-off. A standard chicken baseline batch charges 134.2 g of dried shell into 4.0 L of vinegar in a 5.0 L vessel (~29 h per Silva et al., 2026, when stirred at 1,000 rpm; the unstirred duration is unmeasured; conditional duck cycles of ~63–89 h require extended load-cell creep validation beyond 30 h). Companion Android mobile builds target Android API levels 24 (minimum) to 36 (target).

**Implementation Topology Reconciliation:** Active firmware designates the split DualNode ESP32-S3-N16R8 architecture—Node 1 radio-free ESP32-S3-DevKitC-1 N16R8 Controller (DS18B20 on GPIO 4, HX711 on GPIO 5/6, PH-4502C bench ADC on GPIO 7 via a 10 kOhm / 15 kOhm divider pending proposed ADS1115 I2C wiring, emergency-stop input on GPIO 8, optional ultrasonic level sensor on GPIO 1/2, PWM agitator on GPIO 14, PWM crusher on GPIO 16, fail-closed relays on GPIO 15, 21, and 38, FSPI MicroSD on GPIO 10 to 13, and UART1 on GPIO 17/18) paired with Node 2 HMI Gateway (ESP32-S3-DevKitC-1 N16R8 + 4.0-inch 480x320 ST7796S SPI touchscreen + FT6336 I2C touch + authenticated NimBLE 5.0 telemetry and emergency-hold/acknowledge/start command relay [with Wi-Fi/API credentials pre-flashed read-only in NVS, not BLE Wi-Fi provisioning] + TLS HTTPS cloud sync)—as the governing v1 build (Line A1 = PHP 12,246.00, +PHP 2,500.00 over the PHP 9,746.00 SingleNode reference in the *Financial Feasibility Study*, with +PHP 3,500.00 upper stress sensitivity). DualNode includes the proposed ADS1115 + 2:1 divider (whose I2C SDA/SCL pins and driver are not yet declared in Node 1 firmware), PWM agitator, manual bypass ball valve, NC emergency-stop input, 2x buck converters, UART1 harness, and dual enclosure while omitting the PCF8574 I2C relay expander (legacy-SingleNode-only; N/A on DualNode). The legacy SingleNode board (Sunton ESP32-8048S050C with ST7262 RGB LCD and GT911 touch) retains GPIO 18 (HX711 data-out / Touch INT) and GPIO 38 (HX711 clock / Touch RST) collisions requiring physical PCB trace cuts even after ADS1115 and PCF8574 are installed (*IoT Hardware Wiring and System Schematic Specification*). In Wave 1 firmware, startup configuration sets streaming mode enabled, a 512-sample pH slope ring, and a 45.0 °C maximum temperature threshold; T >= 45.0 °C enforces a fail-closed hold-review state; and the pH >= 5.20 drain release floor sits strictly on the drain-valve actuator interlock during candidate review or completed record—not on the completed-record FSM transition itself—while critically, the record-complete request currently has zero callers across DualNode/SingleNode firmware and the inter-node command protocol lacks a record-complete opcode, leaving the completed-record state unreachable on live hardware until Phase 2 HMI completion closes. The ADS1115 + 2:1 divider, DS18B20 ATC, motor-current stall sensing, hardware E-stop switch, ultrasonic level sensor, and optional DHT22/SHT31 ambient monitoring remain uninstalled or gated on the physical bench build, and Node 1 startup defaults retain placeholder 1.0 and 0.0 calibration factors forcing uncalibrated mass and pH hold flags on boot pending Phase 2 HMI completion and bench calibration.

### **1.1 Hardware, Evidence, and Commissioning Release Gates**

| **Gate Domain** | **Engineering / Evidence Scope & Disposition** |
| --- | --- |
| **pH ADC & Pin Resolution** | Integrated pin resolution, PCB/BOM sign-off, and precision 2:1 divider (0–2.50 V) + ADS1115 I2C pH acquisition (proposed; I2C SDA/SCL pins and driver not yet declared in Node 1 firmware), paired with DS18B20 automatic temperature compensation (ATC). |
| **Load-Cell Span Capacity** | Gross/dynamic load capacity and 0–5 kg multi-point span verification (October 26, 2026 bench load-cell logs only verified 300.8 g). |
| **Vessel Containment** | Gas/foam/venting, headspace freeboard, and receiving-vessel containment (5.0 L vessel, 4.0 L charge). |
| **Crusher Stall & Valve Feedback** | Crusher motor-current stall sensing, drain-valve position feedback, and independent shutdown (stall sensor uninstalled in v1). |
| **E-Stop & Power-Sequence Safety** | Relay/expander power-sequence fault behavior and physical NC emergency-stop switch (GPIO 8, hardware switch pending fitment). |
| **Legacy SingleNode I2C Expansion** | Supported concurrent pH/temp/mass/display/network wiring; maps to PCF8574 I2C relay expander + PCB trace cuts (GPIO 18/38) on legacy SingleNode only (N/A on DualNode, which has zero pin collisions). |
| **Reagent & Shell Assay** | Lot-specific vinegar acidity/density and dry eggshell carbonate/impurity assay. |
| **Load-Cell & pH Bench Calibration** | 0–5 kg load-cell gain/drift/creep (30 h / >90 h duck), live motion flagging, quiescent vs. stirred (Silva et al., 2026) characterization, and Kalman process-noise/rate-limit tuning to a limit set from measured end-of-reaction and blank-run rates; pH buffers, ADS1115 + 2:1 divider gain, DS18B20 Nernst compensation (ATC), and blank-run evaporation calibration. |
| **Nuisance & Kinetic Identification** | Evaporation/aerosol/Henry CO2 lag nuisance bounds gating calcium yield estimates; kinetic identification (Arrhenius, recursive least squares, ETA) and Kalman endpoint verification. |
| **Titration, Pot Trials & Multi-Species** | Patton-Reeder EDTA titration (<= 10% MAPE and 95% limits of agreement within ±15%), the leaf-injury pre-test, and the four-week Objective 7 50-pot RCBD tomato seedling test; supplementary quail/duck/salted-exclusion validation. |
| **Archival Provenance** | Archival provenance tracking in the server algorithm roadmap for unverified upstream extracts/historical claims (separate from live firmware actuation gates). |
| **Phase 2 HMI Completion & Calibration** | Wire Node 2 runtime 4.01/7.00 pH & load-cell calibration (replacing Node 1 1.0/0.0 placeholder defaults) and wire the inter-node record-complete command opcode plus live UI callers. |
| **Phase 2 Non-Volatile Persistence** | Persist both Node 1 sample sequence counters and Node 2 monotonic batch IDs in non-volatile storage across reboots to prevent HTTP 409 unique-constraint head-of-line SD stalls. |
| **Phase 2 Power Resilience** | True 500 VA UPS (~2–4 h practical ride-through after ~5–10 W offline inverter quiescent tare and 2–3 yr tropical SLA capacity fade), clock sync, and safe boot recovery across multi-hour outages. |


## **2. Summary Table of Selected Hardware Components**

| **Category** | **Component Name** | **Key Specifications** | **Primary Project Function** |
| --- | --- | --- | --- |
| Core Controller (Governing v1 DualNode) | 2 x ESP32-S3-DevKitC-1 N16R8 + 4.0-in ST7796S/FT6336 SPI HMI | Dual-Core Xtensa LX7 240 MHz, 2.4 GHz Wi-Fi + BLE 5.0, 16 MB Flash, 8 MB Octal PSRAM per node; 480x320 SPI touchscreen on Node 2; 460.8 kbps CRC16 UART1 | Separates radio-free real-time sensing/FSM/SD (Node 1) from LVGL HMI, authenticated BLE telemetry and command relay (pre-flashed NVS Wi-Fi/API credentials), and TLS HTTPS cloud sync (Node 2) with zero GPIO collisions (Line A1 = PHP 12,246.00, +PHP 2,500.00 over SingleNode). |
| Legacy Controller (Deprecated SingleNode) | Sunton ESP32-8048S050C (ESP32-S3-N16R8) + PCF8574 | Integrated 5.0" 800x480 ST7262 RGB LCD + GT911 touch; requires I2C expander (legacy-SingleNode-only) + PCB trace cuts on GPIO 18/38 | Retained only as legacy Ledger 1 Line A1 (PHP 9,746.00) reference (no SD logging). |
| Offline Storage | MicroSD Card Module + 8 GB Card (FSPI on Node 1) | SPI Protocol (FSPI GPIO 10 to 13, 10 MHz), 3.3V / 5V Compatible, 8 GB Class 10 Card | Primary bounded durable FIFO (4,096 pending records at 60 s persistent logging; 50-record RAM fallback = 50 min at 60 s; safe temporary-file compaction on Node 1; Phase 2 sequence persistence required). |
| Mass Tracking | 5 kg Load Cell + HX711 Module | 24-Bit Differential ADC, 10 Hz / 80 Hz Output Rate (polled at 100 Hz, 7-sample median), 0.05% Rated Accuracy | Measures reactor mass loss over time; all supported parts are weighed before assembly (charge about 4.2 kg) and a 10 kg cell is substituted if the total exceeds 4.5 kg (completion progress from filtered apparent mass loss; quiescent logging after t = 0 manual mix while motion flag is fixed stationary; Kalman tuning, 0–5 kg span, evaporation subtraction, HMI calibration, and nuisance bounds required before calcium/ETA estimates). |
| Acidity Tracking & Conditioning | PH-4502C/E201-BNC (Bench GPIO 7) or SEN0161 + Proposed ADS1115 + 2:1 Precision Divider | 0.00–14.00 pH probe (+/- 0.1 pH at 25 °C); 20-sample avg (0.2 s at 100 Hz); 2:1 divider (0–5.0 V -> 0–2.50 V <= 3.6 V VDD max); ADS1115 +/- 4.096 V FSR (0.250 mV/LSB sensor-referred; I2C SDA/SCL undeclared in Node 1) | Monitors solution neutralization for pH slope plateau and separate drain-valve interlock (pH >= 5.20 during candidate review or completed record; DS18B20 ATC & HMI calibration required). |
| Temp Tracking | DS18B20 Waterproof Probe | 1-Wire Digital Protocol (4.7 kOhm pull-up), -55 °C to +125 °C, +/- 0.5 °C accuracy, 12-bit (0.0625 °C) | Enforces T >= 45.0 °C over-temperature fail-closed hold review (firmware extension) and supports target DS18B20 ATC + thermal/evaporation/drift couplings. |
| Ambient Monitoring (Optional) | DHT22 or SHT31 (I2C) Sensor (Uninstalled v1) | Ambient temperature and relative humidity (RH, 0–100%) | Optional expansion for evaporation modeling. Until it is installed, room temperature and humidity are read from a stand-alone thermo-hygrometer and logged by hand for every blank and reaction batch. |
| Eggshell Crusher | 12V DC Worm Gear Motor (5840-31ZY) | 12V DC, 40 RPM, 8 to 10 kg-cm Torque, Self-Locking Gearbox | Drives the mechanical crusher (60 s cutoff, synchronized crusher PWM and relay; stall sensor uninstalled). |
| Motor Control | L298N Dual H-Bridge Driver | Dual H-Bridge, 2A Peak per Bridge, 5V Logic, 5V–35V Driving Voltage | Provides PWM/relay-interlocked drive for the 12V crusher motor. |
| Acid Dosing | 12V DC Peristaltic Dosing Pump | 12V DC, 19 to 100 mL/min Flow Rate, Silicone Tubing | Bench-jog / target dosing actuator (15 s continuous manual bench-jog safety pulse cap; 4.0 L charging is manual pour in v1). |
| Solution Drain | 12V Normally-Closed (NC) Solenoid Valve | 12V DC, Normally Closed, 1/4 inch or 1/2 inch Chemical-Resistant Body | Target drain actuator gated behind drain-valve interlocks (candidate review or completed record, pH >= 5.20), T < 45.0 °C, and compile-time physical actuation lockout. |
| Actuator Interface | 4-Channel 5V Optocoupled Relay | 5V Optocoupled Trigger (5mA), Switches up to 10A 250VAC / 30VDC | Galvanically isolates 3.3 V ESP32 GPIOs (Node 1 15/21/38) or SingleNode PCF8574 from 12V actuators. |
| Safety Interlock | NC Emergency Stop Switch (GPIO 8) | Normally-closed loop to GND (internal pull-up), physical switch pending fitment | Hardware E-stop gate on Node 1 pending physical switch installation. |
| System Power | 12V 15A Switching Power Supply | 180W rating (12V 15A), 110V/220V AC Input, 12V DC Output | Supplies main DC power for motors, pumps, solenoid valves, and buck converters. |
| Voltage Regulation | LM2596 / MP1584 Buck Converter | 12V DC Input to 5V DC Output | Steps down main 12V supply to 5V DC for ESP32 and sensor breakout boards. |
| Reaction Vessel | 5 L Food-Grade PP Container | 5 Liters Capacity, Polypropylene (PP) Material, 15-deg conical sump | Corrosion-resistant vessel holding eggshells and liquid extraction solution (4.0 L working volume). |
| Fluid Lines | Chemical-Resistant Silicone Tubing | 4 mm Inner Diameter x 6 mm Outer Diameter | Routes acetic acid and finished fertilizer safely between pumps, tanks, and valves. |
| Main Framing | Plywood or Acrylic Framing Structure | Custom Cut Acrylic / Plywood | Supports and secures mechanical assemblies, load cell cantilever, and electrical boards. |
| Auxiliary Sensor | 7-in-1 RS485 Modbus Sensor (Optional) | RS485 Bus, Modbus RTU, 9V–24V Input (Needs MAX485 Transceiver) | Used exclusively for ex-situ agricultural testing in soil/potting media. |

### **2.1 Governing v1 DualNode vs. Legacy SingleNode BOM Itemization**

- **Governing v1 DualNode Ledger 1 Line A1 (PHP 12,246.00, +PHP 2,500.00 over SingleNode PHP 9,746.00; +PHP 3,500.00 upper stress sensitivity):** Replaces the single integrated Sunton ESP32-8048S050C (PHP 2,500.00) and PCF8574 (legacy-SingleNode-only; N/A and omitted on DualNode) with two ESP32-S3-DevKitC-1 N16R8 boards (Node 1 controller + Node 2 HMI/gateway), a 4.0-inch 480x320 ST7796S SPI + FT6336 capacitive touchscreen, an external FSPI MicroSD breakout + 8 GB card, a PH-4502C / E201-BNC pH kit, proposed ADS1115 + precision 2:1 resistor divider (2 x 10 kOhm 0.1%; I2C SDA/SCL pins and driver not yet declared in Node 1 firmware), PWM agitator motor/driver (GPIO 14), manual bypass ball valve, dedicated GPIO 8 NC E-stop switch (physical switch pending fitment), 2 x LM2596/MP1584 5 V buck converters, UART1 harness, dual enclosure, and shared reactor hardware (5 kg load cell + HX711, DS18B20, 5840-31ZY 8–10 kg-cm crusher + L298N, 12 V peristaltic pump, 12 V NC solenoid, 80-mesh SS filter, 4-ch optocoupled relay, 12 V 15 A SMPS, 5 L PP vessel, 4x6 mm silicone tubing, and fasteners). Optional ultrasonic level sensor (GPIO 1/2) and DHT22/SHT31 ambient sensor are excluded from the v1 Line A1 baseline. Companion Android mobile builds target Android API levels 24 to 36.
- **Legacy SingleNode Baseline (Financial Feasibility Line A1 PHP 9,746.00, Deprecated):** Integrated Sunton ESP32-8048S050C (ESP32-S3-N16R8, onboard MicroSD unintegrated in legacy SingleNode firmware), SEN0161 pH probe, proposed ADS1115 (+ 2:1 divider), proposed PCF8574 I2C relay expander, and mandatory physical PCB trace cuts on GPIO 18 (Touch INT) and GPIO 38 (Touch RST) to clear HX711 data-out and clock lines.


## **3. Core Controller & Data Logging**

### **3.1 Microcontroller Unit (MCU)**

- **Component:** Governing v1 DualNode uses two ESP32-S3-DevKitC-1 N16R8 modules (Node 1 radio-free controller + Node 2 4.0-inch ST7796S SPI HMI & gateway); deprecated legacy SingleNode uses Sunton ESP32-8048S050C (ESP32-S3-N16R8), aligned with Song et al. (2023) for ESP32-S3 industrial monitoring rather than Arduino UNO water-quality precedent in Bogdan et al. (2023).
- **Specifications:** Dual-core Xtensa LX7 @ 240 MHz, 2.4 GHz Wi-Fi (802.11 b/g/n) + BLE 5.0, 16 MB SPI Flash, 8 MB Octal PSRAM, with a 4.0-inch 480x320 ST7796S SPI + FT6336 capacitive touchscreen on DualNode Node 2 (or integrated 5.0-inch 800x480 ST7262 parallel RGB + GT911 on legacy SingleNode). Companion Android mobile builds target API levels 24 to 36.
- **Function, Cadences & Durable Transport Boundary:** On Node 1, the control task loop executes 100 Hz (10 ms) safety, non-blocking sensor acquisition, and UART1 polling; 0.5 Hz (2 s) live HMI snapshot publishing; and 60 s persistent batch logging (plus immediate enqueue hooks on batch start and record completion, noting live completed-record UI/IPC reachability awaits Phase 2 HMI completion wiring the record-complete opcode and live callers). Over 460,800 bps CRC16-CCITT UART1, Node 2 (using TLS HTTPS with root-CA verification and a 256 KiB Octal PSRAM buffer, alongside authenticated BLE telemetry and emergency-hold/acknowledge/start command relay with Wi-Fi/API credentials pre-flashed read-only in NVS, not BLE Wi-Fi provisioning) uploads JSON telemetry records to the durable telemetry ingestion endpoint. The backend server persists each telemetry record to PostgreSQL 17 (updating device last-contact timestamps and enforcing an idempotent unique constraint on device ID, batch ID, and sequence) before returning HTTP 200 with a durable commit confirmation, and Node 2 issues an SD acknowledgment to Node 1 only after verifying the durable commit flag, batch ID, sequence, and CRC32. By contrast, the algorithm replay endpoint is strictly stateless (500-sample cap, no durable ingestion acknowledgment), the legacy simulator telemetry endpoint returns HTTP 409 for simulator-only blocks, and MQTT and backend scientific algorithm orchestration remain unintegrated/unimplemented.
- **Volatile Sequence and Batch-ID Reboot Reset & HTTP 409 Stall Constraint:** Although the SD logger persists unacknowledged records across reboots, two volatile reboot resets compound collision risk: Node 1 initializes the sample sequence counter to 0 in volatile RAM at boot, and Node 2 generates uptime-based HMI batch IDs from volatile millisecond timers and volatile nonces. Reusing a batch ID after blackout/reboot restarts sequence numbering at 1, colliding with the database unique constraint and returning HTTP 409, which the cloud sync client treats as retry-backoff and stalls head-of-line SD acknowledgment. Persisting both sample sequence counters and monotonic batch IDs in NVS alongside true 500 VA UPS ride-through (~2–4 h practical after ~5–10 W inverter tare/aging) is mandatory prior to field deployment.

### **3.2 Local Storage Module**

- **Component:** MicroSD Card Module (FSPI Interface) + 8 GB Class 10 MicroSD Card.
- **Specifications:** 3.3V / 5V logic compatibility, dedicated FSPI bus (GPIO 10 to 13, 10 MHz in Node 1).
- **Function:** Serves as the primary offline durable FIFO store (Ďud’ák et al., 2023). In Wave 1 DualNode firmware, when MicroSD is mounted, the binary log file acts as the primary bounded durable FIFO up to 4,096 pending records (~68.27 h at the 60 s persistent cadence), while a 50-record RAM ring caches the oldest unacknowledged records and refills from SD as acknowledgment checkpoints advance upon durable commit confirmation. When SD is unmounted, the logger falls back to the 50-record RAM ring (holding 50 min at 60 s before overwriting oldest entries and incrementing the overflow counter). Compaction (triggered at 200 acknowledged records) writes surviving unacknowledged records to a temporary file, flushes before removing/renaming, and recovers interrupted swaps on boot. Legacy SingleNode firmware does not integrate MicroSD logging.


## **4. Reaction Sensors & ADCs**

### **4.1 Gravimetric Mass Sensor**

- **Component:** 5 kg Single-Point Aluminum Load Cell + HX711 24-Bit ADC Module.
- **Specifications:** 24-bit differential ADC, selectable 10 Hz / 80 Hz output rate, 0.05% rated output accuracy.
- **Function & Bench Reality:** Measures real-time reactor mass reduction caused by escaping CO2 (CaCO3 + 2 CH3COOH -> Ca(CH3COO)2 + H2O + CO2). The non-blocking HX711 driver (Node 1 GPIO 5/6) is polled non-blockingly at 100 Hz (10 ms tick, ~25 us clock burst) into a 7-sample driver median and published every 2 s (0.5 Hz) to the replay engine, where readings pass through configurable post-motion settling (60 s default, 5 s target) and a 5-point median pre-filter before entering the CWNA linear Kalman loss filter (team design; Liu et al., 2024, use an adaptive Kalman filter for load-cell calibration, and Varma N et al., 2025, use digital filters against vibration). However, running the default live Kalman configuration (measurement variance R(z) = 0.04 g², process noise q = 1e-6 g²/s³) yields steady-state rate standard deviations of 17.19 g/h (at 2.0 s cadence) and 21.85 g/h (at 60.0 s cadence) against a 30.0 g/h rate plateau limit, whereas the 56.06 g CO2 reaction over ~29 h averages ~1.93 g/h; thus, once the filter has settled, any loss rate below 12.81 g/h (2.0 s) or 8.15 g/h (60.0 s) passes the shipped threshold (startup has a different uncertainty and is tested separately) until process noise and rate limits are tuned to measured end-of-reaction and blank-run rates. Likewise, unsubtracted evaporation (0.2 g/h synthetic baseline x 29 h = 5.8 g, or 10.3% of 56.06 g CO2) is enough by itself to exceed the <= 10% MAPE allowance, and evaporation subtraction remains unwired in the replay engine. Current bench firmware hardcodes the motion flag to stationary; because unflagged manual agitation passes through the 5-point median while bypassing motion-hold gating and settling-timer resets, Wave-1 batches mix manually at t = 0 (initial sample capture) and then proceed quiescently during active gravimetric logging until live motion flagging is wired and quiescent vs. stirred (Silva et al., 2026) duration is quantified. On bench records from October 26, 2026, load-cell testing captured only a 60 s loaded plateau at 300.8 g (66,456 mean raw counts, 176 counts = 0.797 g peak-to-peak noise at factor 220.931, 0.26% spread; ~15x below a ~4.5 kg loaded 4.0 L reactor) in raw mode (1.0), documented retroactively alongside a 60 s zero-load tare baseline (+6.8 mean counts, +5.4 counts/sample warmup/thermal trend), and Node 1 startup defaults retain 1.0/0.0 placeholder factors forcing uncalibrated mass and pH flags on boot. Multi-point 0–5 kg span verification, DS18B20 thermal-drift compensation (Zhuang et al., 2024), evaporation subtraction, and continuous 30 h (>90 h duck) viscoelastic creep testing (Dizdar et al., 2022) remain open pending commissioning and HMI calibration.

### **4.2 Reaction Acidity Sensor**

- **Component:** Analog pH Sensor Kit (PH-4502C + E201-BNC via 10 kOhm / 15 kOhm divider on native GPIO 7 ADC1 channel 6 in Node 1; SEN0161 / PH-4502C via precision 2:1 resistor divider + proposed ADS1115 16-bit I2C ADC, whose I2C SDA/SCL pins and driver are not yet declared in Node 1 firmware).
- **Specifications:** Measurement range 0.00 to 14.00 pH, probe accuracy +/- 0.1 pH at 25 °C, 5 V conditioning board.
- **Function, Precision 2:1 Divider, & ADC Resolution Math:** Monitors acidity neutralization for pH slope plateau and the separate drain-valve actuator interlock (checking pH >= 5.20 during candidate review or completed record, distinct from the completed-record FSM transition itself, which currently has zero live callers until Phase 2 HMI completion closes; Beard et al., 2023; Fratz-Berilla et al., 2024, on loss of probe accuracy with batch age). Under the Davies ionic-strength correction (I ~ 0.955 M), baseline equilibrium pH shifts from ideal 5.51 down to ~5.40, narrowing the buffer margin above pH >= 5.20 from ~0.31 to ~0.20 pH. Calcium-acetate ion pairing is not modeled and could narrow it further, so the measured pH decides release. Feeding a 0–5.0 V pH module directly into a 3.3 V ADS1115 violates the VDD + 0.3 V = 3.6 V absolute pin maximum and saturates the +/- 4.096 V PGA FSR. Therefore, the hardware specification prescribes a precision 2:1 resistor voltage divider (R1 = R2 = 10 kOhm +/- 0.1%, 0.50x attenuation) ahead of the ADS1115/ESP32 ADC, mapping 0–5.0 V safely to 0–2.50 V <= 3.6 V VDD max, comfortably inside the ADS1115 +/- 4.096 V PGA FSR (Texas Instruments, 2024, Literature No. SBAS444E, paired with precision delta-sigma input-referred noise analysis in Texas Instruments, 2025, SLYY192A). Using the 15 positive magnitude bits (32,768 codes) across 4.096 V, the ADS1115 resolves 0.125 mV/LSB at the ADC pin, which corresponds to 0.250 mV/LSB sensor-referred across the 2:1 divider—resolving a 0.59 mV (0.01 pH bare Nernst) step by 2.37x. By contrast, the native ESP32-S3 12-bit SAR ADC (3.3 V span, ~0.806 mV/LSB at pin; 1.34 mV/LSB sensor-referred behind the bench 10 kOhm / 15 kOhm 0.60x divider) showed 22 mV peak-to-peak jitter (+/- 0.31 pH if the board outputs 59.2 mV per pH before the divider; its real gain must be measured) in SingleNode standalone ESP32-S3-N16R8 bench validation (October 26, 2026 calibration logs)—larger than the ~0.20 pH Davies-corrected margin. The pH driver applies a 20-sample moving average (0.2 s at 100 Hz polling), while omitting DS18B20 Nernst temperature compensation and shipping 0.0 V placeholder defaults that force an uncalibrated pH flag on Node 1 boot. Declaring I2C pins/driver in Node 1 firmware, wiring ADS1115 behind the precision 2:1 divider, adding DS18B20 ATC, and closing Phase 2 HMI calibration are mandatory before automated safety gating.

### **4.3 Reaction Temperature Sensor**

- **Component:** DS18B20 Waterproof Stainless-Steel Temperature Probe.
- **Specifications:** 1-Wire digital protocol (4.7 kOhm pull-up to 3.3 V), -55 °C to +125 °C range, +/- 0.5 °C accuracy (-10 °C to +85 °C), 12-bit (0.0625 °C) resolution.
- **Function:** Verified monotonic across 21 bench cycles (28.25 °C to 30.81 °C in October 26, 2026 calibration logs). In Wave 1 firmware, DS18B20 actively enforces the fail-closed thermal ceiling T >= 45.0 °C (transitioning to hold review). Target consumer models—Arrhenius kinetics (where the backend sets an illustrative default activation energy of 24,500 J/mol = 24.5 kJ/mol and scientific algorithm orchestration remains unimplemented), recursive least squares, evaporation compensation, Nernst pH slope correction, and load-cell thermal drift—remain unwired placeholders pending experimental calibration, while an optional DHT22/SHT31 ambient sensor (ambient temperature and RH) is specified for evaporation calibration in unconditioned rooms.


## **5. Actuators & Control Hardware**

### **5.1 Eggshell Crusher Motor**

- **Component:** 12V DC Worm Gear Motor (Model: 5840-31ZY).
- **Specifications:** 12V DC, 40 RPM, 8 to 10 kg-cm torque, self-locking worm gearbox.
- **Function:** Drives the mechanical crushing mechanism to reduce eggshell particle size (60 s continuous safety ceiling with synchronized crusher PWM on GPIO 16 and relay interlock on GPIO 15; no motor-current stall sensor currently installed).

### **5.2 Motor Driver**

- **Component:** L298N Dual H-Bridge Motor Driver Module.
- **Specifications:** Dual H-Bridge, peak current 2 A per bridge, logic voltage 5 V, load driving voltage 5 V to 35 V.
- **Function:** Provides bi-directional PWM control for the 12 V crusher motor (PWM + active-LOW relay interlock on Node 1). A flyback diode clamps motor back-EMF, and power ground returns separately to the 12 V SMPS (Pawłowski et al., 2023).

### **5.3 Acetic Acid Dosing Pump**

- **Component:** 12V DC Peristaltic Dosing Pump (15 s continuous manual bench-jog safety pulse cap).
- **Specifications:** Flow rate 19 to 100 mL/min, silicone peristaltic tubing, 12V DC operation.
- **Function:** Bench-jog / target dosing actuator for food-grade cane vinegar (4.5% w/v acetic acid; compile-time disabled). Because 4.0 L initial charging is performed by manual pour before batch start in v1, the 15 s ceiling serves strictly as a manual bench-jog safety pulse cap rather than a bulk-charging timer. Flyback diode fitted across pump terminals.

### **5.4 Automated Drainage Valve**

- **Component:** 12V DC Normally-Closed (NC) Solenoid Valve (1/4 inch or 1/2 inch).
- **Specifications:** Operating voltage 12V DC, normally closed, chemical-resistant body.
- **Function:** Target drain actuator gated behind drain-valve actuator interlocks (candidate review or completed record, pH >= 5.20—distinct from the completed-record FSM transition itself, which currently has zero live callers and lacks an IPC opcode until Phase 2 HMI completion closes), T < 45.0 °C (no over-temperature hold), and hardware, DS18B20 ATC, experimental validation, and Phase 2 commissioning sign-off (compile-time physical actuation lockout strictly preserved). Protected upstream by a food-grade 80-mesh (177 µm) stainless-steel inline filter below a 15-deg conical sump, with a flyback diode across the coil.

### **5.5 High-Current Switching Interface**

- **Component:** 4-Channel 5V Optocoupled Relay Module (driven by dedicated active-LOW GPIOs 15, 21, and 38 pre-latched HIGH on governing v1 DualNode Node 1, or via PCF8574 I2C expander on deprecated SingleNode).
- **Specifications:** Optocoupled isolation, trigger current 5 mA, switching capability up to 10 A 250 VAC / 30 VDC.
- **Function:** Galvanically isolates 3.3 V controller logic from 12 V actuator switching. On deprecated SingleNode, sharing I2C between PCF8574 and ADS1115 resolves GPIO 17/43/44 conflicts, but physical PCB trace cuts on GPIO 18 (Touch INT) and GPIO 38 (Touch RST) are still required for HX711 (*IoT Hardware Wiring and System Schematic Specification*), reinforcing DualNode as the governing v1 build.


## **6. Power & Mechanical Infrastructure**

| **Item** | **Technical Specification** | **Function** |
| --- | --- | --- |
| Power Supply (SMPS) | 12V 15A Switching Power Supply | Converts 220 V AC mains power to 12 V DC for motors, pumps, valves, and step-down converters. |
| DC Step-Down | LM2596 / MP1584 Buck Converter Module | Steps down 12 V DC to 5 V DC for ESP32 logic and sensor breakout boards. |
| Precision pH Voltage Divider | Matched 2:1 resistive divider (2 x 10 kOhm +/- 0.1%) | Scales 0–5.0 V pH output to 0–2.50 V <= 3.6 V VDD max ahead of proposed ADS1115 (0.250 mV/LSB sensor-referred) / ESP32 ADC. |
| Ambient Sensor (Optional) | DHT22 or SHT31 (I2C) ambient temperature/RH module | Optional expansion for evaporation modeling in unconditioned spaces (uninstalled in v1 bench BOM). |
| Reaction Vessel | 5 L Food-Grade Polypropylene (PP) Vessel | Corrosion-resistant vessel holding reaction fluid and eggshells (4.0 L working volume). |
| Fluid Tubing & Fittings | Chemical-Resistant Silicone Tubing (4 mm ID x 6 mm OD) | Routes acetic acid and liquid calcium fertilizer securely. |
| Structure & Enclosure | Acrylic / Plywood Framing | Mounts electrical boards and load-cell cantilever; crusher stand mechanically decoupled on rubber grommets. |
| Inductive-load protection | 1N5819 Schottky or 1N4007 flyback diodes | Clamps reverse EMF at crusher motor, dosing pump, and solenoid terminals. |
| Analog rail decoupling | 100 nF ceramic // 10 uF electrolytic at HX711 and ADS1115/pH rails; separate analog ground return | Suppresses conducted RFI and Wi-Fi transmit current spikes (Fishta & Fiori, 2024; Pawłowski et al., 2023). |
| Relay isolation | Optocoupled relay inputs (GPIO 15, 21, 38 DualNode / PCF8574 SingleNode) | Separates 12 V switching transients from measurement ground. |
| Inline sediment filter & sump | Food-grade 80-mesh (177 um) SS strainer + 15-deg conical sump | Retains unreacted shell fragments and membrane debris upstream of the drain valve. |


## **7. Sensor Evaluation: 7-in-1 RS485 Probe Compatibility Analysis**

### **7.1 Probe Capabilities**

A 7-in-1 RS485 probe utilizes Modbus RTU protocol over an RS485 bus to measure: (1) Soil Moisture, (2) Soil Temperature, (3) Soil Electrical Conductivity (EC / Salinity), (4) Soil pH, (5) Nitrogen (N), (6) Phosphorus (P), and (7) Potassium (K).

### **7.2 Compatibility & Application Boundaries**

| **Application Phase** | **Usable?** | **Technical Evaluation** |
| --- | --- | --- |
| Phase A: Reactor Monitoring (In-situ Chemical Extraction) | **NO** | Unsuitable for reactor use: (1) metal pins corrode under continuous CH3COOH immersion; (2) dielectric EC/NPK soil models are invalid in concentrated liquid calcium acetate; (3) cannot track CO2 mass loss for calcium yield. |
| Phase B: Soil & Plant Efficacy Testing (Ex-situ Agricultural Testing) | **YES** | Suitable for ex-situ potting-media comparison before and after fertilizer application during the Objective 7 seedling test. |

### **7.3 Hardware & Software Integration Requirements**

- **Hardware:** MAX485 TTL-to-RS485 transceiver module and external 9 V to 24 V DC power source.
- **Software:** ESP32 Modbus RTU master library over UART.


**References**

Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In *Ullmann's Encyclopedia of Industrial Chemistry* (pp. 1–39). Wiley-VCH. https://doi.org/10.1002/14356007.e19_e01.pub2

Bogdan, R., Paliuc, C., Crişan-Vida, M., Nimară, S., & Barmayoun, D. (2023). Low-cost internet-of-things water-quality monitoring system for rural areas. *Sensors*, *23*(8), Article 3919. https://doi.org/10.3390/s23083919

Dizdar, H., Aydemir, B., & Vatan, C. (2022). Investigation of the effect of load rate on creep and hysteresis errors in strain gauge and piezoelectric force transducer. *Measurement: Sensors*, *22*, Article 100374. https://doi.org/10.1016/j.measen.2022.100374

Ďud’ák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. *IEEE Sensors Journal*, *23*(24), 31178–31195. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. *IEEE Transactions on Electromagnetic Compatibility*, *66*(5), 1515–1524. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. *Heliyon*, *10*(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. *Journal of Physics: Conference Series*, *2849*(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. *Energies*, *16*(3), Article 1060. https://doi.org/10.3390/en16031060

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In *2023 5th International Conference on Frontiers Technology of Information and Computer (ICFTIC)* (pp. 311–314). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Texas Instruments. (2024). *ADS111x ultra-small, low-power, I2C-compatible, 860-SPS, 16-bit ADCs with internal reference, oscillator, and programmable comparator* (Literature No. SBAS444E). https://www.ti.com/lit/ds/symlink/ads1115.pdf

Texas Instruments. (2025). *Fundamentals of precision ADC noise analysis* (Literature No. SLYY192A). https://www.ti.com/lit/pdf/slyy192a

Varma N, M. K., Muppalla, K., Kim, J., Reddy Muli, V. K., & Reddy Pathakunta, L. (2025). Vibration suppression of load cell signal using digital filters. In *2025 7th International Symposium on Advanced Electrical and Communication Technologies (ISAECT)* (pp. 1–7). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Zhuang, S., Yang, W., Zhou, Y., Zou, Y., Liu, C., Zhang, L., Tong, M., & Ma, J. (2024). Temperature field analysis and compensation improvement of load cell. *Scientific Reports*, *14*(1), Article 26213. https://doi.org/10.1038/s41598-024-76688-0
