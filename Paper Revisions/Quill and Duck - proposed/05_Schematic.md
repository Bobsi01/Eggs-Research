# **EGGSFERT IOT HARDWARE WIRING AND SYSTEM SCHEMATIC SPECIFICATION**

**Document Scope:** Verified electrical wiring, GPIO pin assignments, power distribution, inductive-load isolation, fluidic path, durable telemetry path, and inter-node communications schematic for the EggsFert smart reactor, reconciled across the *IoT Hardware Specification*, *Technical Feasibility Study*, `Eggs - IoT/DualNode/Node1_Controller/src/node1_pins.h`, `Eggs - IoT/DualNode/Node2_HmiGateway/src/node2_pins.h`, and legacy `Eggs - IoT/SingleNode/Blink/src/esp32_8048s050_pins.h`. The split **DualNode** (`Node 1` + `Node 2`) build is designated as the **governing v1 build**; the legacy SingleNode (`Sunton ESP32-8048S050C`) is retained as a deprecated bench reference requiring `HD01`/`HD06` plus physical PCB trace cuts. Across repositories, `LossFilter`, `Monitor`, and the `21` `calculate()` primitives match `Eggs - Server`, whereas `OverTemp` (`T >= 45.0 °C`, `Reason::OverTemp = 1024`) and `streaming_mode = true` (`PhWindowCapacity = 512`) are currently `Eggs - IoT` extensions pending `algorithm.py` parity sync (where `DeviceReplay` caps at `max_length = 500`).

**Safety Lockout & Pre-Commissioning Notice:** All schematic designs enforce fail-closed active-LOW relay pre-latching (`HIGH` before `pinMode(OUTPUT)`), flyback clamping on inductive loads, galvanic optocoupler isolation, thermal cutoff (`T >= 45.0 °C` -> `Reason::OverTemp = 1024` `HOLD_REVIEW` in `EggsFertReplay.h`), separate `DrainValve` actuator interlock (`pH >= 5.20` paired with `CandidateReview || CompleteRecorded` in `passesActuatorInterlocks(BlinkActuator::DrainValve, ...)`, `BlinkAlgorithmAdapter.h:216-224`—distinct from the `COMPLETE_RECORDED` FSM transition in `EggsFertAlgorithm.h:352-357` and `BlinkAlgorithmAdapter.h:154-160`, which currently has **zero callers** across DualNode/SingleNode firmware and lacks a `RecordComplete` opcode in `EggsFertIpc::CommandType` until Phase 2 gate **`OP-UI-01`** closes), `MaxAcidPumpContinuousUs = 15 s` manual bench-jog safety pulse cap (with `4.0 L` initial vinegar charging performed by manual pour in v1), quiescent active gravimetric monitoring after `t = 0` manual mixing (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, `msg.moving = false`; unflagged agitation passes `EggsFertReplay.h:126-154`'s 5-point median while bypassing `HOLD_REVIEW` motion gating and `settling_s` reset until `EV03`), synchronized `PwmCrusher`/`RelayCrusher` (`5840-31ZY`, `8-10 kg-cm` torque), and compile-time physical actuation lockout (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`) pending **`HD01–HD05`** (`HD06` `PCF8574` legacy-SingleNode-only, N/A on DualNode), **`DS18B20` ATC**, **`EV01–EV09`** (`EV10` archival provenance in the server roadmap), **`OP-UI-01`**, **`OP-FW-01`**, and **`OP-PW-01`** sign-off (`BlinkAlgorithmAdapter.h:9-10`). Companion `Eggs - App` mobile builds target Android `minSdkVersion 24` / `targetSdkVersion 36`.

---

## **1. Master Power Distribution, Analog Isolation, and Fluidic Block Schematic**

Figure 1 maps the 12 V actuator rail, decoupled 5 V / 3.3 V logic/analog buses, precision `2:1` pH divider (`HD01`), and fluidic safety path.

```mermaid
flowchart LR
    AC["220 V AC Mains"] --> SMPS["12 V 15 A (180 W) SMPS"]

    subgraph PowerBus["12 V High-Current Actuator Rail (Separate Return)"]
        SMPS -->|"12 V + / PGND"| L298N["L298N H-Bridge Driver"]
        SMPS -->|"12 V + / PGND"| RELAY["4-Ch 5 V Optocoupled Relay Bank (Active-LOW)"]
        L298N -->|"Flyback 1N5819/1N4007"| CRUSHER["12 V 40 RPM Worm-Gear Crusher (5840-31ZY, 8-10 kg-cm)"]
        RELAY -->|"NO Contact + Flyback"| PUMP["12 V Peristaltic Pump (15 s Manual Bench-Jog Cap; 4.0 L Manual Pour v1)"]
        RELAY -->|"NO Contact + Flyback"| VALVE["12 V NC Solenoid Drain Valve (DrainValve Interlock: pH >= 5.20 + Dwell + T < 45 C; Locked = 0)"]
    end

    subgraph LogicRail["Regulated 5 V / 3.3 V Logic and Decoupled Analog Rail"]
        SMPS -->|"12 V -> 5 V Buck"| BUCK["LM2596 / MP1584 Step-Down"]
        BUCK -->|"5 V Logic + AGND Star Return"| MCU["DualNode Node 1 (ESP32-S3-DevKitC-1 N16R8)"]
        BUCK -->|"5 V + 100 nF // 10 uF"| PHMOD["pH Conditioning (PH-4502C / SEN0161, 0-5.0 V Out)"]
        PHMOD -->|"Precision 2:1 Divider (0-2.50 V <= 3.6 V VDD max)"| ADS["HD01 Proposed ADS1115 (+/-4.096 V FSR, 0.250 mV/LSB Sensor-Referred) / Bench ADC1_6"]
        ADS -->|"Proposed I2C SDA/SCL (Undeclared in node1_pins.h) or GPIO 7 Bench"| MCU
        MCU -->|"3.3 V + 100 nF // 10 uF"| HX["HX711 24-Bit ADC + 5 kg Load Cell"]
        MCU -->|"3.3 V + 4.7 kOhm Pull-up"| TEMP["DS18B20 1-Wire Probe"]
        MCU -.->|"Optional I2C/1-Wire (EV04)"| AMB["Optional DHT22 / SHT31 Ambient T_amb & RH"]
    end

    subgraph FluidPath["Reactor Vessel and Fluidic Safety Path"]
        PUMP -->|"4x6 mm Silicone Tubing"| VESSEL["5.0 L PP Vessel (15-deg Conical Sump, 4.0 L Working)"]
        VESSEL -->|"Gravity Sump"| FILTER["80-Mesh (177 um) SS Inline Filter"]
        FILTER --> VALVE
        FILTER -->|"Parallel Manual Drain (While ACTUATION=0)"| BYPASS["Manual Bypass Ball Valve"]
    end
```

*Figure 1. EggsFert power-distribution star topology, inductive transient clamping, precision `2:1` pH divider and analog decoupling, optional `EV04` ambient sensor path, and fluidic containment path.*

---

## **2. Governing v1 `Eggs - IoT` DualNode Split-Controller Schematic (Verified Pinout)**

In the governing v1 `Eggs - IoT` firmware (`DualNode/Node1_Controller` and `DualNode/Node2_HmiGateway`), safety-critical sensor acquisition (`100 Hz` non-blocking polling, `0.5 Hz` / `2 s` HMI publishing, `60 s` persistent logging) and actuator control are isolated on a radio-free `Node 1` ESP32-S3-DevKitC-1 N16R8 controller, linked over a CRC16-framed `UART1` bus (`460,800 bps`, `330-1000 Ohm` inline series resistors) to a `Node 2` ESP32-S3-DevKitC-1 N16R8 HMI and wireless gateway. Both boards enforce compile-time `static_assert` exclusion of Octal PSRAM (`GPIO 35-37`, `33-34`), internal SPI Flash (`GPIO 26-32`), boot/strapping (`GPIO 0, 3, 45, 46`), native USB (`GPIO 19-20`), UART0 console (`GPIO 43-44`), and onboard RGB LED (`GPIO 48`). Figure 2 illustrates the split `Node 1` / `Node 2` wiring, bus isolation, and durable `POST /api/v1/iot/telemetry` acknowledgment path.

```mermaid
flowchart TB
    subgraph Node1["Node 1: Radio-Free Controller (ESP32-S3-DevKitC-1 N16R8)"]
        N1_TEMP["GPIO 4: DS18B20 1-Wire (4.7 kOhm PU; T >= 45.0 C OverTemp)"]
        N1_HX["GPIO 5 DOUT / GPIO 6 SCK: HX711 24-Bit ADC"]
        N1_PH["GPIO 7 (ADC1_6): Bench 10k/15k Div (<=3.0 V) | HD01 Proposed: ADS1115 + 2:1 Div (I2C SDA/SCL Undeclared in node1_pins.h)"]
        N1_ESTOP["GPIO 8 (INPUT_PULLUP): NC E-Stop Loop (HD05-Gated)"]
        N1_LVL["GPIO 1 TRIG / GPIO 2 ECHO: Ultrasonic Level (3.3 V Div, Optional)"]
        N1_SD["GPIO 10 CS, 11 MOSI, 12 SCK, 13 MISO: FSPI MicroSD (4096-Rec FIFO / 50-Rec RAM)"]
        N1_ACT["GPIO 14 PWM Agitator, 15 Relay Crusher, 16 PWM Crusher, 21 Relay Drain, 38 Relay Acid"]
        N1_UART["UART1: GPIO 17 TX / GPIO 18 RX (460.8 kbps + 330-1k Ohm)"]
    end

    subgraph Node2["Node 2: HMI & Wireless Gateway (ESP32-S3-DevKitC-1 N16R8)"]
        N2_UART["UART1: GPIO 18 RX / GPIO 17 TX"]
        N2_TFT["FSPI ST7796S 4.0-in 480x320: DC=9, CS=10, MOSI=11, SCLK=12, MISO=13, RST=14, BL=21"]
        N2_TCH["FT6336 I2C Touch: SDA=4, SCL=5, RST=6, INT=7"]
        N2_NET["Wi-Fi 2.4 GHz (TLS HTTPS POST /api/v1/iot/telemetry + 256 KiB PSRAM) & Auth BLE Relay (NVS Wi-Fi)"]
    end

    N1_UART <-->|"MSG_LOG_RECORD -> TLS Commit -> durable:true MSG_LOG_ACK"| N2_UART
```

*Figure 2. Governing v1 `Eggs - IoT` DualNode split architecture wiring, bus isolation, and durable telemetry ACK path (`node1_pins.h`, `node2_pins.h`, `EggsFertHttps.h`, `CloudSync.cpp`).*

### **2.1 Node 1 Controller Pinout Table (`DualNode/Node1_Controller/src/node1_pins.h`)**

| Subsystem | Component / Interface | ESP32-S3 GPIO | Electrical Conditioning & Safety Gate |
| --- | --- | --- | --- |
| Temperature | DS18B20 Waterproof Probe | `GPIO 4` (`ADC1_3`) | `3.3 V` supply, `4.7 kOhm` external pull-up to `3.3 V`, non-blocking 1-Wire (`MinSamplePeriodUs = 1.5 s`); enforces `T >= 45.0 °C` `OverTemp` gate (`Eggs - IoT` extension); `DS18B20` ATC for pH Nernst slope pending Phase 2 wiring |
| Gravimetric Mass | 5 kg Load Cell + HX711 | `GPIO 5` (`DOUT`), `GPIO 6` (`SCK`) | `3.3 V` logic, `100 nF // 10 uF` decoupling, synchronous bit-bang (`<= 25 us` SCK burst), `10/80 Hz` ODR polled at `100 Hz` (`WindowSize = 7U`); quiescent monitoring after `t = 0` manual mixing (`msg.moving = false`, `EV03`) |
| Acidity (Bench vs. `HD01` Proposed) | PH-4502C + E201-BNC (Bench) / `ADS1115` (`HD01` Proposed) | `GPIO 7` (`ADC1_6`) or `Proposed I2C` (`HD01`, undeclared in `node1_pins.h`) | Bench `Node 1` uses `10 kOhm / 15 kOhm` (`0.60x`, `0-5.0 V -> 0-3.0 V`) on `GPIO 7` with a `20`-sample moving average (`NonBlockingPH4502C.h:28`, `0.2 s` at `100 Hz`; `0.0F` placeholder defaults force `ph_ok = false` on boot, `ControlTasks.cpp:37-40`). `HD01` target specifies a **precision `2:1` resistor divider** (`2 x 10 kOhm 0.1%`, `0-5.0 V -> 0-2.50 V <= 3.6 V` `VDD + 0.3 V` max) into `ADS1115` (`+/- 4.096 V` PGA FSR, `0.125 mV/LSB` at pin = **`0.250 mV/LSB` sensor-referred**); `node1_pins.h` does not yet declare I2C `SDA/SCL` pins or an `ADS1115` driver (`Proposed`), and runtime calibration awaits **`OP-UI-01`** + **`DS18B20` ATC**. |
| Safety E-Stop | NC Emergency Stop Switch | `GPIO 8` (`ADC1_7`) | `INPUT_PULLUP` to `3.3 V`, NC loop to `GND`; gated `#if NODE1_ESTOP_HARDWARE_INSTALLED` (`HD05`) |
| Tank Level (Optional) | Ultrasonic `LevelSensor` | `GPIO 1` (`TRIG`), `GPIO 2` (`ECHO`) | `3.3 V` divider on `ECHO` if `5 V` sensor; gated `#if NODE1_LEVEL_SENSOR_INSTALLED` (`0` by default) |
| Offline Storage | MicroSD Card Module (FSPI) | `GPIO 10` (`CS`), `11` (`MOSI`), `12` (`SCK`), `13` (`MISO`) | Dedicated `FSPI` bus (`10 MHz`), `3.3 V` logic; `SdBatchLogger` SD-primary FIFO (`MaxSdPendingRecords = 4096U` at `60 s` cadence, 50-record RAM fallback, safe `.tmp` compaction; volatile `ControlTasks.cpp:469` `sample_seq = 0UL` + `GatewayTasks.cpp:113-125` `HMI_B_<millis/1000>_<ui_batch_nonce>` reboot resets mitigated via **`OP-FW-01`** + **`OP-PW-01`** `500 VA` UPS before deployment) |
| Agitator PWM | PWM Stirrer Stage | `GPIO 14` (`LEDC`) | `5 kHz` 8-bit PWM, `0%` duty on boot; locked when `EGGSFERT_ALLOW_PHYSICAL_ACTUATION == 0` |
| Crusher Control | L298N + Relay Interlock (`5840-31ZY`, `8-10 kg-cm`) | `GPIO 15` (`Relay`), `GPIO 16` (`PWM`) | Active-LOW relay pre-latched `HIGH` before `pinMode`; `PwmCrusher` synchronized (`255`/`0`) with `RelayCrusher` (`ControlTasks.cpp:273-277,347-354`); `60 s` hard cutoff (`HD04` stall sense uninstalled) |
| Drain Valve | 12 V NC Solenoid via Relay | `GPIO 21` | Active-LOW relay pre-latched `HIGH` before `pinMode`; `DrainValve` actuator interlock (`passesActuatorInterlocks(BlinkActuator::DrainValve, ...)` requiring `pH >= 5.20` + `CandidateReview \|\| CompleteRecorded`, `BlinkAlgorithmAdapter.h:216-224`, distinct from `COMPLETE_RECORDED` which currently has `0` live callers until **`OP-UI-01`**) + `T < 45.0 °C` + `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`; flyback diode + 80-mesh filter |
| Acid Dosing | 12 V Peristaltic Pump via Relay | `GPIO 38` | Active-LOW relay pre-latched `HIGH` before `pinMode`; `15 s` manual bench-jog safety pulse cap (`MaxAcidPumpContinuousUs`; `4.0 L` initial charging is manual pour in v1) |
| Inter-Node Link | UART1 to Node 2 | `GPIO 17` (`U1TXD`), `GPIO 18` (`U1RXD`) | Cross-wired to Node 2 `RX=18 / TX=17` via `330-1000 Ohm` series protection + common `GND` |

### **2.2 Node 2 HMI & Gateway Pinout Table (`DualNode/Node2_HmiGateway/src/node2_pins.h`)**

| Subsystem | Component / Interface | ESP32-S3 GPIO | Electrical Conditioning & Notes |
| --- | --- | --- | --- |
| HMI Display | ST7796S 4.0" `480x320` SPI | `DC=9, CS=10, MOSI=11, SCLK=12, MISO=13, RST=14, BL=21` | Contiguous `FSPI` DMA bus; backlight on non-strapping `GPIO 21` |
| Capacitive Touch | FT6336 I2C (Default) | `SDA=4, SCL=5, RST=6, INT=7` | `3.3 V` I2C (`XPT2046` SPI fallback on `CS=15, IRQ=16` disabled by default) |
| Inter-Node Link | UART1 to Node 1 | `GPIO 17` (`U1TXD`), `GPIO 18` (`U1RXD`) | `460,800 bps` binary frames (`SOF 0xAA 0x55`, `CRC16-CCITT`, replay protection); `RecordComplete` opcode pending **`OP-UI-01`** |
| Wireless Radio | Wi-Fi 2.4 GHz + NimBLE 5.0 | Internal SoC RF | TLS HTTPS REST (`EggsFertHttps.h:53-56`, `CloudSync.cpp:201-269`) to durable `POST /api/v1/iot/telemetry` (`"durable": true` ACK before `MSG_LOG_ACK`) + stateless `/api/v1/iot/algorithm/replay` + `BleGateway.cpp` authenticated BLE GATT telemetry/`E_HOLD`/`ACK`/`START` command relay (Wi-Fi/API credentials pre-flashed read-only in NVS `"eggsfert_net"`, NOT BLE Wi-Fi provisioning) |

### **2.3 Governing v1 DualNode vs. Legacy SingleNode Hardware BOM Comparison**

| Component / Subsystem | Governing v1 DualNode Build (`A1 = PHP 12,246.00`, `+PHP 2,500.00` Delta) | Legacy SingleNode Baseline (`04b` A1 Ref. = `PHP 9,746.00`) |
| --- | --- | --- |
| Controller & HMI Display | `2 x ESP32-S3-DevKitC-1 N16R8` + `4.0-in 480x320 ST7796S/FT6336` SPI touchscreen | `1 x Sunton ESP32-8048S050C` (`ESP32-S3-N16R8` + integrated `5.0-in ST7262/GT911` RGB display) |
| MicroSD Storage | External `FSPI` MicroSD breakout + 8 GB Class 10 card (`Node 1` `GPIO 10-13`) | Onboard `SPI` MicroSD slot + 8 GB Class 10 card (`GPIO 10-13`, unintegrated in `Blink.ino`) |
| pH Sensor & Conditioning | `PH-4502C` + `E201-BNC` (bench `10k/15k` div on `GPIO 7`; `HD01` **Proposed** `ADS1115` + `2:1` precision divider included in `A1`, I2C `SDA/SCL` undeclared in `node1_pins.h`) | `SEN0161` BNC pH kit + proposed `HD01` `ADS1115` + `2:1` precision divider |
| GPIO Expansion & Trace Cuts | `PCF8574` (`HD06` legacy-SingleNode-only; **N/A / omitted** on DualNode, zero collisions in `node1_pins.h`/`node2_pins.h`) | Proposed `HD06` `PCF8574` I2C expander + **mandatory physical PCB trace cuts** on `GPIO 18`/`GPIO 38` |
| Shared Reactor Hardware | 5 kg load cell + `HX711`, `DS18B20`, 12 V 40 RPM `8-10 kg-cm` worm-gear crusher (`5840-31ZY`), `L298N`, 12 V peristaltic pump, 12 V NC solenoid, 80-mesh SS filter, 4-ch 5 V optocoupled relay, 12 V 15 A SMPS, `5 L` PP conical-sump vessel, `4x6 mm` silicone tubing, fasteners | Same shared reactor sensors, actuators, power supply, vessel, tubing, and fasteners |
| DualNode-Specific Additions (`A1 = PHP 12,246.00`) | `2 x LM2596/MP1584` 5 V bucks, `PwmAgitator` motor/driver (`GPIO 14`), manual bypass ball valve, dedicated `GPIO 8` NC E-stop switch (`NODE1_ESTOP_HARDWARE_INSTALLED = 0`), dual enclosure, `UART1` harness (`+PHP 2,500.00` net delta; `+PHP 3,500.00` upper sensitivity); companion `Eggs - App` Android target `minSdkVersion 24` / `targetSdkVersion 36`; optional `GPIO 1/2` `LevelSensor` (`0`) & `DHT22`/`SHT31` (`EV04`) excluded | Single `LM2596` buck, no agitator stage/manual bypass/hardware E-stop in original SingleNode A1; no ultrasonic pins due to RGB bus exhaustion |

---

## **3. Legacy SingleNode Baseline (`04b` Line A1) and `HD01`/`HD06` Collision Resolution (Deprecated)**

The legacy *Financial Feasibility Study* baseline (line A1 = `PHP 9,746.00`) prices an integrated 5.0-inch **Sunton `ESP32-8048S050C`** (`ESP32-S3-N16R8`, 16 MB Flash, 8 MB Octal PSRAM) running an `ST7262` 16-bit parallel RGB LCD (`GPIO 1-2, 4-9, 14-16, 21, 39-42, 45-48`), `GT911` I2C touch (`SDA=19, SCL=20, RST=38, INT=18`), and onboard SPI MicroSD (`CS=10, MOSI=11, SCK=12, MISO=13`).

### **3.1 Verified Legacy Pin Collisions in `SingleNode/Blink/src/esp32_8048s050_pins.h`**

On the Sunton `ESP32-8048S050C` carrier board, parallel RGB and MicroSD consume nearly all free GPIOs, leaving only `GPIO 17`, `GPIO 18`, and UART0 (`GPIO 43/44`) on expansion headers P1/P2. As explicitly flagged in `esp32_8048s050_pins.h:55-56,68-90`, the legacy SingleNode pin assignment has four unresolved conflicts, and **two (`GPIO 18` and `GPIO 38`) remain physically collided even after installing `HD01` (`ADS1115`) and `HD06` (`PCF8574`) unless PCB traces are cut**:

| Legacy Assignment | Conflicting Signal / Bus | Defect Severity | Required `HD01`/`HD06` + PCB Resolution |
| --- | --- | --- | --- |
| `GPIO 17` (`DS18B20_DATA` & `PH_ANALOG_IN`) | Dual sensor assignment on one pin | **Blocker (`HD01`)** | Move pH analog input to external `ADS1115` Ch0 via precision `2:1` divider on `I2C` (`SDA=19, SCL=20`); retain `GPIO 17` solely for `DS18B20` 1-Wire (`4.7 kOhm` pull-up). |
| `GPIO 18` (`HX711_DOUT`) | Hardwired to `Touch::INT` (`GT911`) | **Blocker (`HD01` + Trace Cut)** | Poll `GT911` over I2C without interrupt and **physically cut/depopulate the `Touch::INT` PCB trace/jumper on `GPIO 18`** to isolate `HX711_DOUT`. |
| `GPIO 38` (`HX711_SCK` & `RELAY_SOLENOID_DRAIN`) | Hardwired to `Touch::RST` (`GT911`) | **Blocker (`HD01`/`HD06` + Trace Cut)** | Move `RELAY_SOLENOID_DRAIN` onto `PCF8574` (`HD06`), and **physically cut the `Touch::RST` trace on `GPIO 38`** (tie `GT911` `RST` to `EN`/RC reset or relocate) so `HX711_SCK` toggles cleanly without resetting touch. |
| `GPIO 43 / 44` (`RELAY_CRUSHER`, `RELAY_ACID_PUMP`) | Shared with `UART0 TX/RX` debug/flash | **Blocker (`HD06`)** | Move all 3 actuator relays (`Crusher`, `AcidPump`, `SolenoidDrain`) onto `PCF8574` (`0x20`) I2C I/O expander with active-LOW pull-ups so boot/UART0 traffic cannot chatter relays. |

### **3.2 Target Collision-Free SingleNode I2C Expansion Bus (`HD01` + `HD06` + PCB Trace Cuts)**

Figure 3 details the deprecated legacy SingleNode I2C expansion bus (`HD01` `ADS1115` and `HD06` `PCF8574`) paired with mandatory `GPIO 18` and `GPIO 38` PCB trace cuts.

```mermaid
flowchart LR
    S3["Sunton ESP32-8048S050C (GPIO 18 & 38 Touch Traces Cut)"] -->|"I2C Bus (4.7 kOhm Pull-ups)"| ADS["ADS1115 16-Bit ADC (0x48, HD01)"]
    S3 -->|"I2C Bus"| PCF["PCF8574 I/O Expander (0x20, HD06)"]
    SEN["SEN0161 / PH-4502C Analog pH Out (0-5.0 V)"] -->|"Precision 2:1 Divider (0-2.50 V <= 3.6 V VDD max)"| ADS
    ADS -->|"AIN0 (+/-4.096 V FSR, 0.250 mV/LSB Sensor-Referred)"| S3
    PCF -->|"P0 Active-LOW"| R1["Relay Ch1: Crusher Motor"]
    PCF -->|"P1 Active-LOW"| R2["Relay Ch2: Acid Dosing Pump"]
    PCF -->|"P2 Active-LOW"| R3["Relay Ch3: NC Solenoid Drain"]
    PCF -->|"P3..P7 Unused (Pull-up Safe)"| SAFE["Fail-Closed Pull-Ups"]
```

*Figure 3. Legacy SingleNode I2C expansion bus (`HD01` `ADS1115` behind precision `2:1` divider and `HD06` `PCF8574`) with mandatory `GPIO 18` (`Touch::INT`) and `GPIO 38` (`Touch::RST`) PCB trace cuts.*

**Topology Governance Note:** Because the `ESP32-8048S050C` carrier exposes too few unallocated expansion GPIOs for simultaneous `HX711`, `DS18B20`, `L298N` PWM, and `E-stop` and still requires physical PCB trace cuts on `GPIO 18` (`Touch::INT`) and `GPIO 38` (`Touch::RST`) even after adding `ADS1115`/`PCF8574`, the **DualNode (`Node 1` + `Node 2`) architecture** in Section 2 is adopted as the **governing v1 build**. Legacy SingleNode remains documented solely for historical Ledger 1 A1 traceability.
