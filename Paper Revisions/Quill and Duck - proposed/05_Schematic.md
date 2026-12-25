# **EGGSFERT IOT HARDWARE WIRING AND SYSTEM SCHEMATIC SPECIFICATION**

**Document Scope:** Verified electrical wiring, GPIO pin assignments, power distribution, inductive-load isolation, fluidic path, durable telemetry path, and inter-node communications schematic for the EggsFert smart reactor, reconciled across the *IoT Hardware Specification*, *Technical Feasibility Study*, the DualNode controller and HMI gateway firmware pin assignments, and the legacy SingleNode bench reference. The split DualNode (Node 1 and Node 2) build is designated as the governing v1 build; the legacy SingleNode (Sunton ESP32-8048S050C) is retained as a deprecated bench reference requiring an external 16-bit ADC upgrade, an I2C relay expander, and physical PCB trace cuts. Across the system architecture, the linear Kalman mass-loss filter, the 7-state monitoring state machine, and the 21 shared stoichiometric and kinetic calculation primitives match the backend server, whereas the over-temperature hold condition (T >= 45.0 °C) and streaming pH slope ring buffer (512-sample capacity) are currently firmware extensions pending backend replay parity synchronization (where server offline replay caps at 500 samples).

**Safety Lockout and Pre-Commissioning Notice:** All schematic designs enforce fail-closed active-LOW relay pre-latching (setting relay outputs HIGH before configuring output mode), flyback clamping on inductive loads, galvanic optocoupler isolation, thermal cutoff (T >= 45.0 °C transitioning the monitor into a hold-review state), a separate drain-valve actuator interlock (requiring pH >= 5.20 paired with either the candidate-review or completed-record state—distinct from the completed-record state transition itself, which currently has zero live firmware callers and lacks an inter-node completion command until Phase 2 HMI commissioning closes), a manual release rule for the bypass valve (proposed: the operator opens it only when a calibrated probe reads pH 5.20 or higher, temperature is below 45.0 °C, readings are valid, the dwell period has passed, and the batch log is complete; a batch to be discarded follows a separate supervised disposal record instead and is never bottled), a 15 s continuous manual bench-jog safety pulse cap on the acid dosing pump (with 4.0 L initial vinegar charging performed by manual pour in v1), quiescent active gravimetric monitoring after manual mixing at t = 0 (with automatic physical actuation disabled and motion flagging currently fixed to stationary; unflagged agitation passes the 5-point median pre-filter while bypassing motion-hold gating and settling-timer resets until mechanical settling validation closes), synchronized crusher pulse-width modulation and relay interlock (5840-31ZY, 8 to 10 kg-cm torque), and compile-time physical actuation lockout (automatic actuation disabled) pending hardware integration sign-off (external 16-bit pH ADC, 0 to 5 kg load-cell span verification, vessel venting and containment, crusher stall sensing, and physical emergency-stop switch installation; the I2C relay expander applies only to the deprecated SingleNode board and is omitted on DualNode), DS18B20 automatic temperature compensation (ATC), experimental reagent, calibration, titration, pot-trial, and multi-species validation gates (plus archival provenance tracking in the server roadmap), and Phase 2 commissioning sign-off covering HMI calibration and completion controls, non-volatile sequence and batch-ID persistence, and power-resilience recovery. Companion Android mobile builds target Android API levels 24 (minimum) to 36 (target).

---

## **1. Master Power Distribution, Analog Isolation, and Fluidic Block Schematic**

Figure 1 maps the 12 V actuator rail, decoupled 5 V and 3.3 V logic/analog buses, precision 2:1 pH divider (proposed 16-bit ADC upgrade), and fluidic safety path.

```mermaid
flowchart LR
    AC["220 V AC Mains"] --> SMPS["12 V 15 A (180 W) SMPS"]

    subgraph PowerBus["12 V High-Current Actuator Rail (Separate Return)"]
        SMPS -->|"12 V + / PGND"| L298N["L298N H-Bridge Driver"]
        SMPS -->|"12 V + / PGND"| RELAY["4-Ch 5 V Optocoupled Relay Bank (Active-LOW)"]
        L298N -->|"Flyback 1N5819/1N4007"| CRUSHER["12 V 40 RPM Worm-Gear Crusher (5840-31ZY, 8-10 kg-cm)"]
        RELAY -->|"NO Contact + Flyback"| PUMP["12 V Peristaltic Pump (15 s Manual Bench-Jog Cap; 4.0 L Manual Pour v1)"]
        RELAY -->|"NO Contact + Flyback"| VALVE["12 V NC Solenoid Drain Valve (Drain Interlock: pH >= 5.20 + Dwell + T < 45 C; Locked)"]
    end

    subgraph LogicRail["Regulated 5 V / 3.3 V Logic and Decoupled Analog Rail"]
        SMPS -->|"12 V -> 5 V Buck"| BUCK["LM2596 / MP1584 Step-Down"]
        BUCK -->|"5 V Logic + AGND Star Return"| MCU["DualNode Node 1 (ESP32-S3-DevKitC-1 N16R8)"]
        BUCK -->|"5 V + 100 nF // 10 uF"| PHMOD["pH Conditioning (PH-4502C / SEN0161, 0-5.0 V Out)"]
        PHMOD -->|"Precision 2:1 Divider (0-2.50 V <= 3.6 V VDD max)"| ADS["Proposed ADS1115 (+/-4.096 V FSR, 0.250 mV/LSB Sensor-Referred) / Bench ADC1_6"]
        ADS -->|"Proposed I2C SDA/SCL (Undeclared in Node 1) or GPIO 7 Bench"| MCU
        MCU -->|"3.3 V + 100 nF // 10 uF"| HX["HX711 24-Bit ADC + 5 kg Load Cell"]
        MCU -->|"3.3 V + 4.7 kOhm Pull-up"| TEMP["DS18B20 1-Wire Probe"]
        MCU -.->|"Optional I2C/1-Wire"| AMB["Optional DHT22 / SHT31 Ambient Temp & RH"]
    end

    subgraph FluidPath["Reactor Vessel and Fluidic Safety Path"]
        PUMP -->|"4x6 mm Silicone Tubing"| VESSEL["5.0 L PP Vessel (15-deg Conical Sump, 4.0 L Working)"]
        VESSEL -->|"Gravity Sump"| FILTER["80-Mesh (177 um) SS Inline Filter"]
        FILTER --> VALVE
        FILTER -->|"Parallel Manual Drain (While Actuation Locked)"| BYPASS["Manual Bypass Ball Valve"]
    end
```

*Figure 1. EggsFert power-distribution star topology, inductive transient clamping, precision 2:1 pH divider and analog decoupling, optional ambient sensor path, and fluidic containment path.*

---

## **2. Governing v1 DualNode Split-Controller Schematic (Verified Pinout)**

In the governing v1 firmware architecture (Node 1 Controller and Node 2 HMI Gateway), safety-critical sensor acquisition (100 Hz non-blocking polling, 0.5 Hz or 2 s HMI publishing, 60 s persistent logging) and actuator control are isolated on a radio-free Node 1 ESP32-S3-DevKitC-1 N16R8 controller, linked over a CRC16-framed UART1 bus (460,800 bps, 330 to 1,000 Ohm inline series resistors) to a Node 2 ESP32-S3-DevKitC-1 N16R8 HMI and wireless gateway. Both boards enforce compile-time exclusion of Octal PSRAM (GPIO 35 to 37, 33 to 34), internal SPI Flash (GPIO 26 to 32), boot/strapping pins (GPIO 0, 3, 45, 46), native USB (GPIO 19 to 20), UART0 console (GPIO 43 to 44), and onboard RGB LED (GPIO 48). Figure 2 illustrates the split Node 1 / Node 2 wiring, bus isolation, and durable HTTPS telemetry acknowledgment path.

```mermaid
flowchart TB
    subgraph Node1["Node 1: Radio-Free Controller (ESP32-S3-DevKitC-1 N16R8)"]
        N1_TEMP["GPIO 4: DS18B20 1-Wire (4.7 kOhm PU; T >= 45.0 C Over-Temp Hold)"]
        N1_HX["GPIO 5 DOUT / GPIO 6 SCK: HX711 24-Bit ADC"]
        N1_PH["GPIO 7 (ADC1_6): Bench 10k/15k Div (<=3.0 V) | Proposed: ADS1115 + 2:1 Div (I2C SDA/SCL Pending)"]
        N1_ESTOP["GPIO 8 (Pull-Up): NC E-Stop Loop (Hardware Switch Pending)"]
        N1_LVL["GPIO 1 TRIG / GPIO 2 ECHO: Ultrasonic Level (3.3 V Div, Optional)"]
        N1_SD["GPIO 10 CS, 11 MOSI, 12 SCK, 13 MISO: FSPI MicroSD (4096-Rec FIFO / 50-Rec RAM)"]
        N1_ACT["GPIO 14 PWM Agitator, 15 Relay Crusher, 16 PWM Crusher, 21 Relay Drain, 38 Relay Acid"]
        N1_UART["UART1: GPIO 17 TX / GPIO 18 RX (460.8 kbps + 330-1k Ohm)"]
    end

    subgraph Node2["Node 2: HMI & Wireless Gateway (ESP32-S3-DevKitC-1 N16R8)"]
        N2_UART["UART1: GPIO 18 RX / GPIO 17 TX"]
        N2_TFT["FSPI ST7796S 4.0-in 480x320: DC=9, CS=10, MOSI=11, SCLK=12, MISO=13, RST=14, BL=21"]
        N2_TCH["FT6336 I2C Touch: SDA=4, SCL=5, RST=6, INT=7"]
        N2_NET["Wi-Fi 2.4 GHz (TLS HTTPS Telemetry + 256 KiB PSRAM) & Auth BLE Relay (NVS Wi-Fi)"]
    end

    N1_UART <-->|"Logged Record -> TLS Commit -> Durable Acknowledgment"| N2_UART
```

*Figure 2. Governing v1 DualNode split architecture wiring, bus isolation, and durable telemetry acknowledgment path.*

### **2.1 Node 1 Controller Pinout Table**

| Subsystem | Component / Interface | ESP32-S3 GPIO | Electrical Conditioning & Safety Gate |
| --- | --- | --- | --- |
| Temperature | DS18B20 Waterproof Probe | GPIO 4 (ADC1_3) | 3.3 V supply, 4.7 kOhm external pull-up to 3.3 V, non-blocking 1-Wire (1.5 s minimum sample period); enforces T >= 45.0 °C over-temperature hold gate (firmware extension); DS18B20 automatic temperature compensation (ATC) for pH Nernst slope pending Phase 2 wiring |
| Gravimetric Mass | 5 kg Load Cell + HX711 | GPIO 5 (DOUT), GPIO 6 (SCK) | 3.3 V logic, 100 nF // 10 uF decoupling, synchronous bit-bang (<= 25 us SCK burst), 10/80 Hz output data rate polled at 100 Hz (7-sample driver median); quiescent monitoring after t = 0 manual mixing (motion flag fixed to stationary pending mechanical settling validation) |
| Acidity (Bench vs. Proposed 16-bit ADC) | PH-4502C + E201-BNC (Bench) / ADS1115 (Proposed) | GPIO 7 (ADC1_6) or Proposed I2C (undeclared in Node 1 firmware) | Bench Node 1 uses 10 kOhm / 15 kOhm (0.60x, 0 to 5.0 V mapped to 0 to 3.0 V) on GPIO 7 with a 20-sample moving average (0.2 s at 100 Hz; 0.0 V placeholder defaults force uncalibrated pH hold on boot). The target upgrade specifies a precision 2:1 resistor divider (2 x 10 kOhm 0.1%, 0 to 5.0 V mapped to 0 to 2.50 V <= 3.6 V VDD + 0.3 V max) into ADS1115 (+/-4.096 V PGA FSR, 0.125 mV/LSB at pin = 0.250 mV/LSB sensor-referred); Node 1 firmware does not yet declare I2C SDA/SCL pins or an ADS1115 driver (proposed), and runtime calibration awaits Phase 2 HMI completion and DS18B20 ATC. |
| Safety E-Stop | NC Emergency Stop Switch | GPIO 8 (ADC1_7) | Internal pull-up to 3.3 V, NC loop to GND; compile-time gated pending physical E-stop switch fitment |
| Tank Level (Optional) | Ultrasonic Level Sensor | GPIO 1 (TRIG), GPIO 2 (ECHO) | 3.3 V divider on ECHO if 5 V sensor; compile-time disabled by default |
| Offline Storage | MicroSD Card Module (FSPI) | GPIO 10 (CS), 11 (MOSI), 12 (SCK), 13 (MISO) | Dedicated FSPI bus (10 MHz), 3.3 V logic; SD-primary bounded FIFO (4,096 pending records at 60 s cadence, 50-record RAM fallback, safe temporary-file compaction; volatile boot-reset of sample sequence and HMI batch ID mitigated via Phase 2 non-volatile persistence and 500 VA UPS before deployment) |
| Agitator PWM | PWM Stirrer Stage | GPIO 14 (LEDC) | 5 kHz 8-bit PWM, 0% duty on boot; locked while automatic physical actuation is disabled |
| Crusher Control | L298N + Relay Interlock (5840-31ZY, 8 to 10 kg-cm) | GPIO 15 (Relay), GPIO 16 (PWM) | Active-LOW relay pre-latched HIGH before output configuration; crusher PWM synchronized (full-on/off) with crusher relay; 60 s hard cutoff (motor-current stall sense uninstalled) |
| Drain Valve | 12 V NC Solenoid via Relay | GPIO 21 | Active-LOW relay pre-latched HIGH before output configuration; drain-valve actuator interlock requiring pH >= 5.20 + candidate-review or completed-record state (distinct from the completed-record state transition itself, which currently has zero live callers until Phase 2 HMI completion closes) + T < 45.0 °C + physical actuation lockout; flyback diode + 80-mesh filter |
| Acid Dosing | 12 V Peristaltic Pump via Relay | GPIO 38 | Active-LOW relay pre-latched HIGH before output configuration; 15 s manual bench-jog safety pulse cap (4.0 L initial charging is manual pour in v1) |
| Inter-Node Link | UART1 to Node 2 | GPIO 17 (TX), GPIO 18 (RX) | Cross-wired to Node 2 RX=18 / TX=17 via 330 to 1,000 Ohm series protection + common GND |

### **2.2 Node 2 HMI and Gateway Pinout Table**

| Subsystem | Component / Interface | ESP32-S3 GPIO | Electrical Conditioning & Notes |
| --- | --- | --- | --- |
| HMI Display | ST7796S 4.0-in 480x320 SPI | DC=9, CS=10, MOSI=11, SCLK=12, MISO=13, RST=14, BL=21 | Contiguous FSPI DMA bus; backlight on non-strapping GPIO 21 |
| Capacitive Touch | FT6336 I2C (Default) | SDA=4, SCL=5, RST=6, INT=7 | 3.3 V I2C (XPT2046 SPI fallback on CS=15, IRQ=16 disabled by default) |
| Inter-Node Link | UART1 to Node 1 | GPIO 17 (TX), GPIO 18 (RX) | 460,800 bps binary frames (0xAA 0x55 start-of-frame, CRC16-CCITT, replay protection); record-complete command opcode pending Phase 2 HMI completion |
| Wireless Radio | Wi-Fi 2.4 GHz + NimBLE 5.0 | Internal SoC RF | TLS HTTPS REST to durable telemetry ingestion endpoint (requiring durable database commit acknowledgment before advancing Node 1 SD cursor) + stateless algorithm replay endpoint + authenticated BLE GATT telemetry and emergency-hold/acknowledge/start command relay (Wi-Fi/API credentials pre-flashed read-only in NVS, not BLE Wi-Fi provisioning) |

### **2.3 Governing v1 DualNode vs. Legacy SingleNode Hardware BOM Comparison**

| Component / Subsystem | Governing v1 DualNode Build (Line A1 = PHP 12,246.00, +PHP 2,500.00 Delta) | Legacy SingleNode Baseline (Financial Feasibility Line A1 Ref. = PHP 9,746.00) |
| --- | --- | --- |
| Controller & HMI Display | 2 x ESP32-S3-DevKitC-1 N16R8 + 4.0-in 480x320 ST7796S/FT6336 SPI touchscreen | 1 x Sunton ESP32-8048S050C (ESP32-S3-N16R8 + integrated 5.0-in ST7262/GT911 RGB display) |
| MicroSD Storage | External FSPI MicroSD breakout + 8 GB Class 10 card (Node 1 GPIO 10 to 13) | Onboard SPI MicroSD slot + 8 GB Class 10 card (GPIO 10 to 13, unintegrated in legacy SingleNode firmware) |
| pH Sensor & Conditioning | PH-4502C + E201-BNC (bench 10k/15k divider on GPIO 7; proposed ADS1115 + 2:1 precision divider included in A1 budget, I2C SDA/SCL undeclared in Node 1 firmware) | SEN0161 BNC pH kit + proposed ADS1115 + 2:1 precision divider |
| GPIO Expansion & Trace Cuts | PCF8574 I2C expander (legacy-SingleNode-only; N/A and omitted on DualNode, zero collisions across Node 1 and Node 2) | Proposed PCF8574 I2C expander + mandatory physical PCB trace cuts on GPIO 18 and GPIO 38 |
| Shared Reactor Hardware | 5 kg load cell + HX711, DS18B20, 12 V 40 RPM 8 to 10 kg-cm worm-gear crusher (5840-31ZY), L298N, 12 V peristaltic pump, 12 V NC solenoid, 80-mesh SS filter, 4-ch 5 V optocoupled relay, 12 V 15 A SMPS, 5 L PP conical-sump vessel, 4x6 mm silicone tubing, fasteners | Same shared reactor sensors, actuators, power supply, vessel, tubing, and fasteners |
| DualNode-Specific Additions (Line A1 = PHP 12,246.00) | 2 x LM2596/MP1584 5 V bucks, PWM agitator motor/driver (GPIO 14), manual bypass ball valve, dedicated GPIO 8 NC E-stop switch (hardware switch pending), dual enclosure, UART1 harness (+PHP 2,500.00 net delta; +PHP 3,500.00 upper sensitivity); companion Android mobile app targets API levels 24 to 36; optional GPIO 1/2 ultrasonic level & DHT22/SHT31 ambient sensors excluded | Single LM2596 buck, no agitator stage/manual bypass/hardware E-stop in original SingleNode A1; no ultrasonic pins due to RGB bus exhaustion |

---

## **3. Legacy SingleNode Baseline (Financial Feasibility Line A1) and Collision Resolution (Deprecated)**

The legacy *Financial Feasibility Study* baseline (Line A1 = PHP 9,746.00) prices an integrated 5.0-inch Sunton ESP32-8048S050C (ESP32-S3-N16R8, 16 MB Flash, 8 MB Octal PSRAM) running an ST7262 16-bit parallel RGB LCD (GPIO 1 to 2, 4 to 9, 14 to 16, 21, 39 to 42, 45 to 48), GT911 I2C touch (SDA=19, SCL=20, RST=38, INT=18), and onboard SPI MicroSD (CS=10, MOSI=11, SCK=12, MISO=13).

### **3.1 Verified Legacy Pin Collisions in SingleNode Firmware**

On the Sunton ESP32-8048S050C carrier board, parallel RGB and MicroSD consume nearly all free GPIOs, leaving only GPIO 17, GPIO 18, and UART0 (GPIO 43/44) on expansion headers P1/P2. As flagged in the legacy SingleNode pin definitions, the SingleNode pin assignment has four unresolved conflicts, and two (GPIO 18 and GPIO 38) remain physically collided even after installing the external ADS1115 ADC and PCF8574 I2C expander unless PCB traces are cut:

| Legacy Assignment | Conflicting Signal / Bus | Defect Severity | Required Hardware + PCB Resolution |
| --- | --- | --- | --- |
| GPIO 17 (DS18B20 data & pH analog input) | Dual sensor assignment on one pin | Blocker (ADC Upgrade) | Move pH analog input to external ADS1115 Ch0 via precision 2:1 divider on I2C (SDA=19, SCL=20); retain GPIO 17 solely for DS18B20 1-Wire (4.7 kOhm pull-up). |
| GPIO 18 (HX711 DOUT) | Hardwired to GT911 Touch INT | Blocker (ADC Upgrade + Trace Cut) | Poll GT911 over I2C without interrupt and physically cut/depopulate the Touch INT PCB trace/jumper on GPIO 18 to isolate HX711 DOUT. |
| GPIO 38 (HX711 SCK & Solenoid Drain Relay) | Hardwired to GT911 Touch RST | Blocker (ADC/Expander + Trace Cut) | Move solenoid drain relay onto PCF8574 I2C expander, and physically cut the Touch RST trace on GPIO 38 (tie GT911 RST to chip enable/RC reset or relocate) so HX711 SCK toggles cleanly without resetting touch. |
| GPIO 43 / 44 (Crusher & Acid Pump Relays) | Shared with UART0 TX/RX debug/flash | Blocker (I2C Expander) | Move all 3 actuator relays (Crusher, Acid Pump, Solenoid Drain) onto PCF8574 (0x20) I2C I/O expander with active-LOW pull-ups so boot/UART0 traffic cannot chatter relays. |

### **3.2 Target Collision-Free SingleNode I2C Expansion Bus (ADS1115 + PCF8574 + PCB Trace Cuts)**

Figure 3 details the deprecated legacy SingleNode I2C expansion bus (external ADS1115 ADC and PCF8574 I2C expander) paired with mandatory GPIO 18 and GPIO 38 PCB trace cuts.

```mermaid
flowchart LR
    S3["Sunton ESP32-8048S050C (GPIO 18 & 38 Touch Traces Cut)"] -->|"I2C Bus (4.7 kOhm Pull-ups)"| ADS["ADS1115 16-Bit ADC (0x48)"]
    S3 -->|"I2C Bus"| PCF["PCF8574 I/O Expander (0x20)"]
    SEN["SEN0161 / PH-4502C Analog pH Out (0-5.0 V)"] -->|"Precision 2:1 Divider (0-2.50 V <= 3.6 V VDD max)"| ADS
    ADS -->|"AIN0 (+/-4.096 V FSR, 0.250 mV/LSB Sensor-Referred)"| S3
    PCF -->|"P0 Active-LOW"| R1["Relay Ch1: Crusher Motor"]
    PCF -->|"P1 Active-LOW"| R2["Relay Ch2: Acid Dosing Pump"]
    PCF -->|"P2 Active-LOW"| R3["Relay Ch3: NC Solenoid Drain"]
    PCF -->|"P3..P7 Unused (Pull-up Safe)"| SAFE["Fail-Closed Pull-Ups"]
```

*Figure 3. Legacy SingleNode I2C expansion bus (ADS1115 behind precision 2:1 divider and PCF8574 relay expander) with mandatory GPIO 18 (Touch INT) and GPIO 38 (Touch RST) PCB trace cuts.*

**Topology Governance Note:** Because the ESP32-8048S050C carrier exposes too few unallocated expansion GPIOs for simultaneous HX711, DS18B20, L298N PWM, and E-stop and still requires physical PCB trace cuts on GPIO 18 (Touch INT) and GPIO 38 (Touch RST) even after adding ADS1115/PCF8574, the DualNode (Node 1 + Node 2) architecture in Section 2 is adopted as the governing v1 build. Legacy SingleNode remains documented solely for historical Ledger 1 Line A1 traceability.
