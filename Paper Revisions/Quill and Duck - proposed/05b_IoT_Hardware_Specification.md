# **EGGSFERT IOT HARDWARE & SENSOR SPECIFICATION DOCUMENT**


## **1. System Overview**

The Eggsfert Smart Reactor is an edge-controlled IoT reactor designed primarily around waste chicken eggshells (*Gallus gallus domesticus*, white and brown varieties, ~95% CaCO₃ design baseline) and commercial Philippine cane vinegar (*Suka ng Tubo*, 4.5% w/v acetic acid within a 4.0 to 5.0% w/v retail range) to produce concentration-verified liquid calcium acetate. The on-device binary64 algorithm library (`EggsFertAlgorithm`, parity-matched with `Eggs - Server`) uses a species-agnostic `BatchRecipe` contract capable of accommodating clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshell profiles once empirically validated under Release Gate `EV09`; salted (*itlog na maalat*), pidan, and tissue-contaminated *balut* duck shells remain strictly excluded. All monitoring and candidate endpoint evaluation execute on the controller via a 7-state deterministic FSM (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`) with physical actuation compile-time disabled (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`) pending hardware/evidence release gates (`HD01-HD06`, `EV01-EV10`). A standard chicken baseline batch charges 134.2 g of dried shell into 4.0 L of vinegar in a 5.0 L vessel (~24–29 hours ambient; conditional duck cycles of ~63–89 hours require extended load-cell creep validation beyond 30 hours).

**Implementation Topology Reconciliation (`Eggs - IoT`):** The table below reflects the thesis SingleNode baseline budget (`04b_FF_Panel_Edition.md` line A1 = ₱9,746.00, integrated 5.0-inch ESP32-S3-N16R8 Sunton board with proposed `ADS1115` and `PCF8574` expansion). In active `Eggs - IoT` firmware development, a DualNode ESP32-S3-N16R8 split architecture is also maintained (`Node 1` Controller: `DS18B20` GPIO4, `HX711` GPIO5/6, `PH-4502C` native ADC GPIO7, `EstopInput` GPIO8, ultrasonic `LevelSensor` GPIO1/2, `PwmAgitator` GPIO14, `PwmCrusher` GPIO16, fail-closed relays GPIO15/21/38, FSPI MicroSD GPIO10-13, UART1 GPIO17/18; `Node 2` HMI Gateway: 4.0-inch 480x320 ST7796S SPI touchscreen, `NimBLE` BLE, HTTPS cloud sync). `ADS1115`, `PCF8574`, and motor-current stall sensing remain proposed/uninstalled (`HD01`/`HD04`/`HD06`) until formally reconciled against the Financial Feasibility BOM.


## **2. Summary Table of Selected Hardware Components**

| **Category** | **Component Name** | **Key Specifications** | **Primary Project Function** |
| --- | --- | --- | --- |
| Core Controller | ESP32-S3-N16R8 (integrated controller-and-display board) | Dual-Core 240 MHz, 2.4 GHz Wi-Fi, 8 MB Flash, 2-8 MB PSRAM, integrated 5.0" 800x480 touchscreen | Executes edge filtering, soft-sensing, endpoint decisions, actuator control, and cloud telemetry. |
| Offline Storage | MicroSD Card Module + 8 GB Card | SPI Protocol, 3.3V / 5V Compatible, 8 GB Class 10 Card | Buffers telemetry locally during network outages for store-and-forward synchronization. |
| Mass Tracking | 5 kg Load Cell + HX711 Module | 24-Bit Differential ADC, 10 Hz / 80 Hz Output Rate, 0.05% Accuracy | Measures reactor mass loss over time to compute CO2 evolution and calcium concentration. |
| Acidity Tracking | Analog pH Sensor Kit (SEN0161) | 0.00 to 14.00 pH Range, +/- 0.1 pH Accuracy at 25 deg C | Monitors solution neutralization to detect reaction plateau for endpoint validation. |
| Temp Tracking | DS18B20 Waterproof Probe | 1-Wire Digital Protocol, -55 deg C to +125 deg C Range, +/- 0.5 deg C Accuracy | Measures fluid temperature for kinetic rate adjustment and pH thermal calibration. |
| Eggshell Crusher | 12V DC Worm Gear Motor (5840-31ZY) | 12V DC, 40 RPM, 8 to 10 kg-cm Torque, Self-Locking Gearbox | Drives the mechanical crusher to reduce eggshell size and increase surface area. |
| Motor Control | L298N Dual H-Bridge Driver | Dual H-Bridge, 2A Peak per Bridge, 5V Logic, 5V-35V Driving Voltage | Provides bi-directional control and power switching for the 12V crusher motor. |
| Acid Dosing | 12V DC Peristaltic Dosing Pump | 12V DC, 19 to 100 mL/min Flow Rate, Silicone Tubing | Performs automated volumetric dosing of liquid acetic acid into the vessel. |
| Solution Drain | 12V Normally-Closed Solenoid Valve | 12V DC, Normally Closed, 1/4 inch or 1/2 inch Chemical-Resistant Body | Target drain actuator gated behind supervised review (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` in monitoring mode until `HD01-HD06`/`EV01-EV10` sign-off). |
| Actuator Interface | 4-Channel 5V Optocoupled Relay | 5V Optocoupled Trigger (5mA), Switches up to 10A 250VAC / 30VDC | Allows 3.3V ESP32 GPIO pins to safely switch high-current 12V pumps and valves. |
| System Power | 12V 15A Switching Power Supply | 120W, 110V/220V AC Input, 12V DC Output | Supplies main DC power for motors, pumps, solenoid valves, and buck converters. |
| Voltage Regulation | LM2596 / MP1584 Buck Converter | 12V DC Input to 5V DC Output | Steps down main 12V supply to 5V DC for ESP32 and sensor breakout boards. |
| Reaction Vessel | 5 L Food-Grade PP Container | 5 Liters Capacity, Polypropylene (PP) Material | Corrosion-resistant vessel holding eggshells and liquid extraction solution. |
| Fluid Lines | Chemical-Resistant Silicone Tubing | 4 mm Inner Diameter x 6 mm Outer Diameter | Routes acetic acid and finished fertilizer safely between pumps, tanks, and valves. |
| Main Framing | Plywood or Acrylic Framing Structure | Custom Cut Acrylic / Plywood | Supports and secures mechanical assemblies, load cell cantilever, and electrical boards. |
| Auxiliary Sensor | 7-in-1 RS485 Modbus Sensor (Optional) | RS485 Bus, Modbus RTU, 9V-24V Input (Needs MAX485 Transceiver) | Used exclusively for ex-situ agricultural testing in soil/potting media. |

## **3. Core Controller & Data Logging**

### **3.1 Microcontroller Unit (MCU)**

●        Component:  ESP32-S3-N16R8 integrated controller-and-display board 

●        Specifications: Dual-core Xtensa LX7 @ 240 MHz, 2.4 GHz Wi-Fi (802.11 b/g/n), 8 MB SPI Flash, 2 to 8 MB PSRAM, with an integrated 5.0-inch 800×480 capacitive touchscreen driven natively over SPI/parallel interface (no separate serial HMI panel required).

●        Function: Executes edge filtering algorithms, runs kinetic derivative soft-sensing for endpoint detection, manages state machine logic, drives actuators via GPIOs, handles local store-and-forward storage, and transmits telemetry over HTTPS REST / MQTT.

### **3.2 Local Storage Module**

●        Component: MicroSD Card Module (SPI Interface) + 8 GB Class 10 MicroSD Card

●        Specifications: 3.3V / 5V logic compatibility, SPI protocol interface.

●        Function: Serves as an offline data buffer. Automatically logs timestamped reaction telemetry (pH, mass, temperature) during network disconnections and synchronizes stored logs upon backend reconnection.


## **4. Reaction Sensors & ADCs**

### **4.1 Gravimetric Mass Sensor**

●        Component: 5 kg Single-Point Aluminum Load Cell + HX711 24-Bit ADC Module

●        Specifications: 24-bit differential ADC, selectable 10 Hz / 80 Hz output rate, 0.05% rated output accuracy.

●        Function: Measures real-time reactor mass reduction caused by escaping carbon dioxide. The mass-loss differential is used to compute dissolved calcium concentration in real time by stoichiometric soft sensing, after subtraction of the evaporation baseline. Two firmware protocols protect this signal. Gravimetric sampling is inhibited for as long as the L298N energises the crusher motor and resumes five seconds after de-energisation to allow mechanical settling, so that crushing vibration cannot rail the 24-bit converter. Raw 10 Hz readings then pass through a five-point median filter to reject transient mechanical impulses before entering the recursive Kalman estimator. A tare and a known-mass check are recorded at the start and end of every batch, and thermal drift and sustained-load creep are characterised over a continuous thirty-hour loading run during commissioning.

### **4.2 Reaction Acidity Sensor**

●        Component: Analog pH Sensor Kit (SEN0161 / E201-C BNC Probe) + Signal Conditioning Board, read through an ADS1115 16-bit I2C ADC breakout

●        Specifications: Measurement range: 0.00 to 14.00 pH, accuracy: +/- 0.1 pH at 25 deg C, BNC connector, 5V power supply.

●        Function: Monitors acidity neutralisation during extraction to corroborate the reaction plateau condition and evaluate the candidate pH ≥ 5.8 safety gate (physical drain actuation remains disabled in monitoring mode pending `HD01-HD06`/`EV01-EV10` closure). On the plus or minus 4.096 V range required for the probe board's output swing, the proposed ADS1115 resolves 0.125 mV per least significant bit against roughly 0.81 mV for the board's own 12-bit ADC across a 3.3 V span. Since one pH unit is about 59 mV, a 0.01 pH step is about 0.59 mV: the native converter cannot resolve it, whereas the proposed ADS1115 resolves it about five times over.

### **4.3 Reaction Temperature Sensor**

●        Component: DS18B20 Waterproof Stainless-Steel Temperature Probe

●        Specifications: 1-Wire digital protocol, measurement range: -55 deg C to +125 deg C, accuracy: +/- 0.5 deg C from -10 deg C to +85 deg C.

●        Function: Monitors solution temperature to adjust kinetic rate calculations and calibrate temperature-sensitive pH readings.


## **5. Actuators & Control Hardware**

### **5.1 Eggshell Crusher Motor**

●        Component: 12V DC Worm Gear Motor (Model: 5840-31ZY)

●        Specifications: Operating Voltage: 12V DC, Speed: 40 RPM, Torque: 8 to 10 kg-cm, self-locking worm gearbox.

●        Function: Drives the mechanical crushing mechanism to reduce eggshell particle size, increasing surface area for chemical reaction.

### **5.2 Motor Driver**

●        Component: L298N Dual H-Bridge Motor Driver Module

●        Specifications: Dual H-Bridge, peak current 2A per bridge, logic voltage 5V, load driving voltage 5V to 35V.

●        Function: Provides bi-directional control and power switching for the 12 V DC crusher motor from controller PWM signals. A flyback diode is fitted across the motor terminals, and the driver's 12 V supply is returned to the power supply on a separate conductor from the analog ground, so that commutation transients do not appear on the measurement rail.

### **5.3 Acetic Acid Dosing Pump**

●        Component: 12V DC Peristaltic Dosing Pump

●        Specifications: Flow rate: 19 to 100 mL/min, silicone peristaltic tubing, 12V DC operation.

●        Function: Provides automated volumetric dosing of commercial cane vinegar at 4.5 per cent w/v acetic acid into the reaction vessel. Only food-grade cane vinegar is dosed; glacial, synthetic, industrial and flavoured vinegars are outside the operating envelope. A flyback diode is fitted across the pump motor terminals.

### **5.4 Automated Drainage Valve**

●        Component: 12V DC Normally-Closed (NC) Solenoid Valve (1/4 inch or 1/2 inch)

●        Specifications: Operating voltage: 12V DC, normally closed, chemical-resistant body.

●        Function: Target normally-closed drain actuator designed to release finished liquid fertilizer only after candidate endpoint verification (`CANDIDATE_REVIEW`), candidate pH ≥ 5.8 and T < 45 °C safety gates, and explicit hardware/evidence sign-off (`HD01-HD06`/`EV01-EV10`; compile-time disabled via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` in monitoring mode). A food-grade 80-mesh (177 micrometre) stainless-steel inline sediment filter is installed upstream of the valve inlet, and the vessel bottom carries a 15 degree conical sump, so that unreacted shell fragments and membrane residue are retained at the vessel base rather than reaching the valve seat. A flyback diode is fitted across the solenoid coil.

### **5.5 High-Current Switching Interface**

●        Component: 4-Channel 5V Optocoupled Relay Module, switched through a PCF8574 I2C I/O expander

●        Specifications: Optocoupled isolation, trigger current 5mA, switching capability up to 10A 250VAC / 30VDC.

●        Function: Interface allowing low-voltage ESP32 GPIO pins (3.3V) to safely switch 12V loads (dosing pump, solenoid valve). The PCF8574 expander drives the relay bank over the same I2C bus already used by the ADS1115, freeing native GPIOs on the  board for the crusher motor driver and sensor lines.


## **6. Power & Mechanical Infrastructure**

| **Item** | **Technical Specification** | **Function** |
| --- | --- | --- |
| Power Supply (SMPS) | 12V 15A Switching Power Supply (120W) | Converts AC grid power to 12V DC for motors, pumps, valves, and step-down converters. |
| DC Step-Down | LM2596 / MP1584 Buck Converter Module | Steps down 12V DC to 5V DC for powering the ESP32 logic and sensor breakout boards. |
| Reaction Vessel | 5 L Food-Grade Polypropylene (PP) Vessel | Corrosion-resistant vessel holding reaction fluid and eggshells. |
| Fluid Tubing & Fittings | Chemical-Resistant Silicone Tubing (4mm ID x 6mm OD) | Routes liquid acetic acid and liquid calcium fertilizer securely. |
| Structure & Enclosure | Acrylic / Plywood Framing | Mounts electrical boards, load cell cantilever assembly and fluid lines. The crusher motor stand is mechanically decoupled from the load cell base plate and both are seated on rubber isolating grommets, so that crushing vibration is not transmitted into the weighing path. |
| Inductive-load protection | 1N5819 Schottky or 1N4007 flyback diodes, one per inductive load | Clamps reverse electromotive force from the crusher motor, dosing pump and solenoid valve at the source, preventing switching transients from reaching the logic and analog rails. |
| Analog rail decoupling | 100 nF ceramic in parallel with 10 microfarad electrolytic at each of the HX711 and ADS1115 supply pins; separate analog ground return to the LM2596 output | Suppresses supply-rail disturbance at the precision front ends, including the current step drawn by the Wi-Fi radio during transmit, which would otherwise register as measurement noise. |
| Relay isolation | Optocoupled relay inputs, driven from the PCF8574 expander | Galvanically separates the 12 V switching side from controller logic, so that no actuator transient shares a conductive path with the measurement circuitry. |
| Inline sediment filter | Food-grade 80-mesh (177 micrometre) stainless-steel strainer, upstream of the drain valve | Retains unreacted shell fragments and membrane residue, protecting the solenoid valve seat from mechanical obstruction at drain time. |
| Vessel sump | 15 degree conical bottom profile | Directs liquid through the mesh filter while settling insoluble heavy particulates at the vessel base. |

## **7. Sensor Evaluation: 7-in-1 RS485 Probe Compatibility Analysis**

### **7.1 Probe Capabilities**

A 7-in-1 RS485 probe utilizes Modbus RTU protocol over an RS485 bus to measure:

1\.       Soil Moisture

2\.       Soil Temperature

3\.       Soil Electrical Conductivity (EC / Salinity)

4\.       Soil pH

5\.       Nitrogen (N)

6\.       Phosphorus (P)

7\.       Potassium (K)

### **7.2 Compatibility & Application Boundaries**

| **Application Phase** | **Usable?** | **Technical Evaluation** |
| --- | --- | --- |
| Phase A: Reactor Monitoring (In-situ Chemical Extraction) | NO | Unsuitable for Reactor Use: 1. Corrosion Risk: Metal contact pins are designed for soil moisture, not continuous immersion in acetic acid (CH3COOH). Acid immersion corrodes contacts and degrades accuracy. 2. Calibration Mismatch: EC and NPK sensing algorithms rely on soil dielectric matrix models and produce inaccurate readings in pure liquid solutions. 3. Inability to Track Mass/CO2: Cannot measure mass reduction, which is required for calculations of calcium yield (Ca2+). |
| Phase B: Soil & Plant Efficacy Testing (Ex-situ Agricultural Testing) | YES | Suitable for Agricultural Efficacy Testing: 1. Can be inserted into soil/potting media before and after applying the produced Calcium Acetate fertilizer. 2. Evaluates real-world soil parameter changes (pH correction, EC alteration, and nutrient retention). |

### **7.3 Hardware & Software Integration Requirements**

To interface the 7-in-1 RS485 probe with the ESP32 during agricultural testing:

●        Hardware: MAX485 TTL-to-RS485 transceiver module and an external 9V to 24V DC power source (probe operating voltage requirement).

●        Software: ESP32 ModbusMaster C++ library for Modbus RTU serial communications over UART.



**References**


Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In Ullmann’s Encyclopedia of Industrial Chemistry. Wiley-VCH. https://doi.org/10.1002/14356007.e19\_e01.pub2

Bogdan, R., Paliuc, C., Crişan-Vida, M., Nimară, S., & Barmayoun, D. (2023). Low-cost internet-of-things water-quality monitoring system for rural areas. Sensors, 23(8), Article 3919. https://doi.org/10.3390/s23083919

Ďuďák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. IEEE Sensors Journal. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. IEEE Transactions on Electromagnetic Compatibility. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. Heliyon, 10(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Jadhav, A. M., Ranpise, P., Jadhav, O., & Gupta, S. (2025). Quantitative assessment and compensation of temperature-induced errors in load cell measurements using thermal drift and hysteresis analysis. Journal of Scientific Research and Reports, 31(8). https://doi.org/10.9734/jsrr/2025/v31i83452

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. Journal of Physics: Conference Series, 2849(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. Energies, 16(3), Article 1060. https://doi.org/10.3390/en16031060

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. Sustainability, 18(3), Article 1448. https://doi.org/10.3390/su18031448

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In Proceedings of the 2023 International Conference on Future Technology for Intelligence Control (ICFTIC). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Texas Instruments. (2025). Fundamentals of precision ADC noise analysis (Rev. A, Application Report SLYY192). https://www.ti.com/lit/SLYY192

Varma, M. K. N., Muppalla, K., Kim, J., Muli, V. K. R., & Pathakunta, L. R. (2025). Vibration suppression of load cell signal using digital filters. In 2025 International Symposium on Advanced Electrical and Communication Technologies (ISAECT). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687


