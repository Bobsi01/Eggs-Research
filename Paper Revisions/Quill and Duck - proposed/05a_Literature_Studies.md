### **HARDWARE COMPONENT SELECTION: LITERATURE-BASED JUSTIFICATION FOR IOT SYSTEM ARCHITECTURE**

The Eggsfert V1.0 system requires a hardware architecture capable of real-time sensor monitoring, automated actuation, on-device execution of the reaction-kinetic soft sensor and endpoint decision, and resilient data synchronisation. The hardware stack was selected based on three primary criteria: (1) **functional compatibility** with the four-tier layered architecture of Physical, Network and Communication, Cloud Application and User-Facing Interface layers, (2) **sensor precision** requirements for chemical concentration measurement, and (3) **power efficiency and cost-effectiveness** for prototype-stage development. The following subsections provide literature-based justification for each hardware component, with particular emphasis on the microcontroller selection and comparative analysis against alternative platforms.

---

#### **1. Microcontroller Selection: ESP32 vs. Alternative Platforms**

**Selection: Espressif Systems ESP32**

The ESP32 family was selected as the controller platform for the Eggsfert Physical Layer due to its multi-threaded architecture, integrated wireless capability, and demonstrated suitability for real-time IoT sensor acquisition in resource-constrained environments. Song et al. (2023) build a multi-sensor industrial monitoring system on the ESP32-S3 specifically, and Ashraf et al. (2023) confirm the family as a capable low-power platform for multi-sensor real-time monitoring. While alternative platforms such as the Raspberry Pi are commonly considered for IoT projects, the ESP32 is significantly more appropriate for this application. The specific device adopted is the  ESP32-S3-N16R8, an integrated controller-and-display board built on the ESP32-S3; it is treated throughout this document as an ESP32-S3-class controller that additionally carries the On-Device HMI panel.


**Comparative Analysis: ESP32 vs. Raspberry Pi**

The following table presents a detailed specification comparison:


| **Specification** | **ESP32** | **Raspberry Pi 4B** | **Relevance to Eggsfert** |
| :---: | :---: | :---: | :---: |
| **Architecture** | Dual-core Xtensa (240 MHz) | Quad-core ARM Cortex-A72 (1.5 GHz) | ESP32 sufficient for sensor processing; Pi overkill for thermostat-like control |
| **RAM** | 512 KB SRAM (+ 4 MB PSRAM) | 4-8 GB | Adequate SRAM for buffer management; Pi exceeds requirements |
| **GPIO Pins** | 34 digital I/O pins | 40 GPIO pins | Both adequate; ESP32 directly connects sensors |
| **ADC Channels** | 12-bit ADC (18 channels) | 0 (requires external ADC) | **Critical advantage for ESP32**: direct analog sensor input |
| **Integrated Wireless** | Wi-Fi 802.11 b/g/n, Bluetooth LE | None (requires USB dongle) | ESP32 integrates networking; Pi requires external hardware |
| **Power Consumption** | \~80-160 mA (active), 10 µA (deep sleep) | \~600-900 mA (idle), 2000+ mA (full load) | **ESP32 is 5-10x more efficient**, critical for continuous operation |
| **Cost** | ₱300–600 (bare module) | ₱1,750–2,750 | Bare ESP32 is about one fifth the price while meeting all functional requirements. The  board specified here costs more because it integrates the HMI panel, and replaces a separate controller and display. |
| **Real-Time Capable** | Yes (FreeRTOS multi-threading) | Yes (Linux, less deterministic) | Both capable; ESP32 provides hard real-time guarantees |

**Justification for ESP32 Selection:**

- **Analog-to-Digital Conversion:** The pH electrode provides a low-level analog voltage that must be digitised with fine resolution. The ESP32 offers a native 12-bit ADC, which the Raspberry Pi lacks entirely, so the platform can acquire analog signals without a mandatory companion converter. In Eggsfert the pH channel is nevertheless routed through an external 16-bit ADS1115, for the resolution reasons set out in Section 3.5.3, while the native ADC remains available for auxiliary analog channels. The temperature channel is not analog at all: it is a DS18B20 digital 1-Wire device, as described in Section 3.5.5.
- **Multi-threaded Real-Time Processing:** The Eggsfert system must execute multiple concurrent tasks: sensor polling at precise intervals, as required by the reaction-kinetic algorithm timing; motor and pump control; local data buffering; and wireless communication. The dual-core architecture with FreeRTOS support enables deterministic real-time execution of these tasks, whereas a Linux environment on a Raspberry Pi introduces unpredictable latency unsuitable for closed-loop control of a chemical reaction. This matters because the endpoint decision is taken on the device rather than in the cloud. Guo et al. (2024) show that executing decision logic on an autonomous edge node is what removes the latency and connectivity dependence that would otherwise govern a cloud-resident control loop.
- **Integrated Wireless (Wi-Fi and Bluetooth LE):** The ESP32 integrates both Wi-Fi and Bluetooth LE, enabling the offline-first architecture specified in the Software Development Plan. The Raspberry Pi requires USB networking adapters, adding cost, power consumption and complexity. The integrated radio aligns with the Network and Communication Layer design, in which MQTT carries live telemetry and HTTP REST carries bulk reconciliation after an outage.
- **Power Efficiency:** Eggsfert operates continuously through extraction cycles that run for approximately twenty-four to twenty-nine hours per batch at ambient temperature, consistent with the twenty-nine-hour open-system dissolution reported by Silva et al. (2026). The ESP32 consumes substantially less power than a Raspberry Pi across a run of that length, which reduces both the thermal load inside the enclosure and the energy cost of an unattended batch. The system is mains-powered and carries no battery backup, so the relevant benefit is continuous-duty efficiency rather than battery endurance; edge autonomy here protects against loss of network, not loss of power.
- **Cost and Complexity:** A bare ESP32 development board costs approximately ₱300 to ₱600, against ₱1,750 or more for a Raspberry Pi whose additional processing power and memory are unnecessary for sensor acquisition and control. The board actually specified, the  ESP32-S3-N16R8, costs more than a bare module because it integrates the five-inch HMI panel; the correct comparison is therefore against a bare controller plus a separate display, against which the integrated board is the cheaper and simpler option. Section 3.5.10 reconciles the component total to the authoritative project ledger.

**Precedent in Literature:** Recent deployments place the ESP32 family at the centre of multi-sensor monitoring in exactly this application domain. Janratchakool et al. (2024) monitor bio-organic fertilizer quality with an ESP32 sensor suite and report 97.77 per cent average measurement accuracy, and Al-Fulaiti et al. (2024) apply the same class of controller to monitoring the conversion of agricultural waste into organic fertilizer. Bogdan et al. (2023) combine an ESP32 with pH and digital temperature sensing for liquid-process monitoring, which is the sensing pattern Eggsfert adopts.

---

#### **2. High-Precision Analog Signal Conditioning: ADS1115 16-Bit ADC**

**Selection: Texas Instruments ADS1115**

The ADS1115 is a 16-bit delta-sigma I²C analog-to-digital converter integrated alongside the controller's native 12-bit ADC. A glass pH electrode delivers roughly 59 mV per pH unit, so resolving 0.01 pH requires discriminating a signal step of about 0.6 mV; across a plus or minus 2.048 V input span a 12-bit converter yields a step of about 1.0 mV, while the ADS1115 at the same span yields about 0.0625 mV, comfortably below the required step. Beard et al. (2023) set out why a high-impedance electrode signal of this kind requires dedicated conditioning rather than direct acquisition. The converter's delta-sigma architecture is also relevant to placement beside a Wi-Fi radio: Fishta and Fiori (2024) characterise the conducted radio-frequency immunity of delta-sigma modulators exposed to a co-located transceiver, which is the interference case present on this board.

**Justification:**

- **Measurement Precision Requirements:** The Eggsfert system determines the endpoint of the calcium extraction reaction by monitoring pH and ion concentration in real time. A pH sensor produces a ±0.01 pH unit signal, which at typical solution concentrations requires 16-bit resolution (0.00015 V per unit) to resolve. The ESP32's 12-bit ADC (resolution of \~1.2 mV) is insufficient; the ADS1115's 16-bit resolution (0.125 mV) provides the necessary precision for reaction-kinetic algorithm triggering .  
- **I²C Communication:** The ADS1115 communicates via I²C, allowing multiple ADCs to chain on a single two-wire bus without consuming additional GPIO pins. This design choice scales the system for multi-channel monitoring (pH, temperature, conductivity) using minimal microcontroller pins.
- **Industry Standard:** The ADS1115 is widely used in scientific and agricultural sensor systems (Arduino documentation, Adafruit sensor libraries) where analog precision is critical. Its prevalence ensures library support and reduces development risk.

**Integrated Approach:** Rather than moving to a higher-end microcontroller, pairing the ESP32-class controller with an ADS1115 preserves real-time capability, adds the required resolution on the one channel that needs it, and leaves the native ADC free for auxiliary channels. The converter is inexpensive relative to the instrument it serves, and the pH channel can be sampled at a lower duty cycle than the gravimetric channel without loss of information, since pH is used as a corroborating rather than a primary endpoint signal.

---

#### **3. Mass Measurement System: Load Cell and HX711 Amplifier**

**Selection: Analog Load Cell (0-5 kg) + HX711 Instrumentation Amplifier**

**Justification:**

- **Batch Weighing and Process Control:** The Eggsfert system processes waste chicken eggshells in discrete batches. Accurate mass measurement is essential for documenting eggshell input quantities, for calculating yield as recovered calcium against input shell mass, for ensuring batch consistency, and above all because cumulative mass loss is the primary signal from which the soft sensor infers reaction progress. A 0 to 5 kg single-point aluminium cantilever load cell accommodates the 4.0 L working charge in a 5.0 L vessel while maintaining resolution of 0.5 g or better across the relevant range.
- **HX711 Amplifier Necessity:** Load cell sensors produce very low output voltages, in the millivolt range, in the presence of noise from motor vibration and electrical interference. The HX711 is a specialised 24-bit instrumentation amplifier designed for load cell conditioning. Its role is to amplify the differential bridge signal, reject common-mode interference, and present the result as a digital reading over its own two-wire clock-and-data interface. That interface is a dedicated synchronous protocol driven directly by firmware and is not SPI, a distinction recorded here because the compatibility matrix in Section 3.5.8 previously described it as such. Two measurement hazards specific to this sensor class are addressed in the design. Varma et al. (2025) show that mechanical vibration contaminates load cell signals and must be removed by filtering, which is why gravimetric sampling is suspended while the crusher motor is energised and raw readings pass through a five-point median filter before state estimation. Jadhav et al. (2025) quantify temperature-induced error in low-cost load cells at up to 2.5 per cent of output across a 20 degree Celsius ambient change, with 1.2 per cent average hysteresis between heating and cooling, reduced below 0.5 per cent once compensated; the same compensation approach is adopted here, and sustained-load creep is characterised over a continuous thirty-hour loading run during commissioning. Liu et al. (2024) demonstrate an adaptive Kalman filter for load cell estimation on an embedded platform, improving accuracy from 0.05 per cent to 0.01 per cent of full scale, which is the filtering approach this system follows.
- **Cost and Reliability:** The HX711 module costs \~₱100-150 and is standard in agricultural automation. Custom amplifier design would be unnecessary complexity for the prototype stage.

---

#### **4. Environmental Sensing: pH Sensor and Temperature Probe**

**Selections:**

●     **pH Sensor:** Analog potentiometric pH electrode, 0 to 14 pH range, read through the ADS1115

●     **Temperature Probe:** DS18B20 digital 1-Wire temperature sensor

**Justification:**

- **Reaction Monitoring:** Calcium extraction from eggshells requires observation of pH, which corroborates the approach to equilibrium, and of temperature, which governs reaction rate. Real-time monitoring of these parameters feeds the reaction-kinetic soft sensor and the endpoint decision, both of which execute in firmware on the controller rather than on the backend, so that a batch terminates correctly even when the network is unavailable. Temperature matters quantitatively: Prokudina and Gabisov (2024) find calcite dissolution in dilute carboxylic acid to be limited by the surface chemical reaction, with an activation energy of 42 kJ per mole, so the rate constant is strongly temperature-dependent across the ambient range this reactor will experience.
- **pH Measurement Approach:** Potentiometric glass electrodes are the established instrument for liquid chemical monitoring, producing a voltage that varies logarithmically with hydrogen ion activity (Beard et al., 2023). The 16-bit ADS1115 is required to digitise that signal at the resolution derived in Section 3.5.3. Electrode drift is a known constraint: Fratz-Berilla et al. (2024) observe that electrochemical pH probes lose accuracy as batch age increases, which is why the maintenance schedule specifies recalibration against buffer standards rather than assuming a fixed calibration.
- **Temperature Measurement Approach:** The DS18B20 is a digital 1-Wire sensor that performs conversion inside the probe and returns a calibrated reading, so it consumes no analog channel and needs no external converter, signal conditioning or linearisation. This is the decisive advantage over the analog alternatives once considered: a PT100 resistance thermometer requires excitation, a bridge and a dedicated precision front end, and an NTC thermistor requires linearisation and delivers poorer accuracy, whereas the DS18B20 delivers plus or minus 0.5 degrees Celsius over the range of interest on two wires that can be shared with other 1-Wire devices. Bogdan et al. (2023) adopt exactly this sensor alongside pH in a liquid-process IoT monitoring node. An earlier draft of this document specified a PT100 or thermistor read as an analog input; that specification is superseded, and the analog temperature path is removed from the architecture.
- **Precedent:** Recent liquid-process and precision-agriculture monitoring systems pair a potentiometric pH electrode with a digital temperature probe as the foundational sensing set (Bogdan et al., 2023; Janratchakool et al., 2024).

---

#### **5. Data Persistence: MicroSD Card Module**

**Selection: MicroSD Card Module (SPI-based)**

**Justification:**

- **Offline-First Architecture:** As specified in the Software Development Plan, Eggsfert employs an offline-first architecture requiring local storage whenever the network is interrupted. An extraction cycle runs for approximately twenty-four to twenty-nine hours, so the exposure window is long and the probability of at least one connectivity loss during a batch is material; without local logging that telemetry would be lost. Ďuďák et al. (2023) describe precisely this three-mode arrangement, in which a logger writes locally when offline, writes locally and forwards in batches when connectivity is intermittent, and forwards preferentially when online. Demiroglou et al. (2023) show that store-and-forward buffering of this kind is what preserves data integrity across intermittent links.
- **High-Frequency Time-Series Logging:** The system samples mass, pH and temperature at intervals of one to ten seconds during active extraction, generating thousands of records per batch. MicroSD cards provide affordable, high-capacity storage for a time series of that density, and the card is written in fixed-size blocks so that reconciliation after an outage can proceed block by block rather than as a single large transfer.
- **Log Transfer and Analysis:** Recorded sensor logs enable: (a) post-extraction analysis and batch validation, (b) algorithm tuning (adjusting reaction-kinetic parameters), and (c) troubleshooting. The MicroSD card serves as a portable data interchange medium between the IoT device and laboratory computers for offline analysis.
- **Industry Standard:** MicroSD is the de facto standard for data logging in IoT and embedded systems (Arduino, Raspberry Pi, industrial data loggers). SPI-based MicroSD modules are inexpensive (\~₱50-100) and widely supported in open-source libraries.

---

#### **6. Mechanical Actuation: Motor Driver and Pump Control**

**Selections:**

●     **Motor Driver:** L298N dual H-bridge motor driver or equivalent

●     **Pump:** Peristaltic pump or submersible pump (0.1-0.5 L/min capacity)

●     **Solenoid Valve:** 12 V normally-closed solenoid valve for solution dispensing

●     **Relay:**5 V relay for high-current switching (if required)

**Justification:**

- **Pump Selection and Control:** The Eggsfert system must dispense commercial cane vinegar, a dilute aqueous solution of acetic acid at 4.5 per cent w/v, into the reaction vessel at controlled rates to dissolve eggshell calcium carbonate. No mineral acid is used anywhere in the process; an earlier draft of this document named hydrochloric acid in this passage, which was an error, and the reagent is and has always been food-grade cane vinegar as fixed in the project scope. A peristaltic pump is appropriate because the pumped fluid contacts only the tubing and not the pump mechanism, because it delivers a constant flow rate largely independent of back-pressure, and because it is standard in laboratory and food-processing automation. The pump is controlled through the motor driver, which receives pulse-width-modulated signals from the controller to modulate flow rate.
- **Motor Driver Necessity:** The crusher and pump motors draw far more current, of the order of 500 mA to 2 A, than a controller GPIO pin can supply at under 40 mA. The L298N dual H-bridge provides current amplification, reversible direction control, and a path for the reverse electromotive force generated when an inductive load is switched off. Protection against that transient is treated as mandatory rather than optional in this design: flyback diodes are fitted across the crusher motor, the dosing pump and the solenoid valve, and every relay input is driven through an optocoupler so that switching transients cannot reach the logic ground shared by the measurement front end. The reason is quantitative rather than precautionary. Pawłowski et al. (2023) show that supply-rail noise directly degrades the measurement uncertainty of an analog-to-digital converter, and Fishta and Fiori (2024) show that a delta-sigma converter is specifically vulnerable to conducted interference from a co-located radio; an unclamped inductive spike on a shared rail therefore corrupts the very gravimetric and pH readings on which the endpoint decision depends.
- **Solenoid Valve for Automated Dispensing:** A solenoid valve provides binary (on/off) control of solution flow, complementing the pump's rate control. When energized, it opens a liquid pathway; when de-energized, it blocks flow. This enables: (a) pre-charging of tubing before the reaction begins, (b) emergency cutoff if the algorithm detects over-saturation, and (c) separation of different reaction phases. The solenoid is controlled by a digital GPIO pin via the relay (if high current) or directly (if low current).
- **Relay and I/O Expansion: A relay bank isolates the controller's low-voltage logic from the 12 V switching transients of the motors and the valve. The relays are addressed through a PCF8574 I²C expander rather than from individual GPIO pins, which conserves the controller's limited free I/O once the integrated display, the HX711 interface, the 1-Wire bus and the MicroSD SPI bus have been allocated, and which places all actuator switching behind a single deterministic bus transaction.**

**Precedent:** H-bridge drivers for variable-speed motor control and relay banks for high-current switching are long-established industrial automation practice, and the protective measures described above, namely freewheeling diodes across inductive loads and optocoupler isolation of relay drive stages, are standard protective design rather than novel engineering. The consequence they guard against, degradation of precision analog measurement by supply-rail and radio-frequency disturbance, is documented by Pawłowski et al. (2023) and Fishta and Fiori (2024).

---

#### **7. System Integration and Compatibility**

**Compatibility Matrix: Hardware Components and System Layers**

The following matrix maps the selected hardware components to the layered architecture specified in the SDP:

| **Component** | **System Layer** | **Function** | **Integration Method** |
| :---: | :---: | :---: | :---: |
| **ESP32-S3-N16R8 (ESP32-S3 class)** | Physical | Sensor polling, soft sensor and endpoint decision, actuation, On-Device HMI | Primary controller with integrated display |
| **ADS1115 16-bit ADC** | Physical | High-resolution pH signal conversion | I²C bus |
| **Load cell + HX711** | Physical | Gravimetric mass-loss measurement | HX711 two-wire clock-and-data interface (not SPI) |
| **pH electrode** | Physical | Reaction acidity, endpoint corroboration and safety interlock | Analog input via ADS1115 |
| **DS18B20 temperature probe** | Physical | Process temperature for rate compensation | Digital 1-Wire bus |
| **MicroSD module** | Physical | Local telemetry buffering for offline resilience | SPI bus |
| **L298N driver + crusher motor and dosing pump** | Physical | Shell crushing and vinegar dosing | PWM from controller, flyback-protected |
| **Solenoid valve + relay bank** | Physical | Automated drainage and flow control | PCF8574 I²C expander, optocoupler-isolated, flyback-protected |
| **LM2596 regulator and 12 V supply** | Physical | System power distribution and 5 V rail | 12 V input, regulated 5 V output, decoupled analog rail |
| **Tubing, vessel and inline sediment filter** | Physical | Chemical containment and valve protection | Mechanical, 80-mesh filter upstream of the valve |
| **FastAPI + PostgreSQL with TimescaleDB** | Cloud Application | Persistence, analytics, notification, authentication | MQTT for live telemetry, HTTP REST for bulk sync |
| **React Native mobile application** | User-Facing Interface | Remote analytics for officers, notifications and dilution guidance for gardeners | HTTPS REST over Wi-Fi or mobile data |
| **On-Device HMI (integrated 5.0-inch panel)** | User-Facing Interface | Local operation, live telemetry, predicted completion, acid-excess and thermal warnings | Rendered directly by the  controller, no network required |

**Key Integration Insights:**

- **Communication Protocols:** The hardware uses SPI for the MicroSD module, I²C for the ADS1115 converter and the PCF8574 actuator expander, the HX711's own two-wire clock-and-data interface for the load cell, the 1-Wire bus for the DS18B20 temperature probe, an analog input for the pH electrode, and digital outputs for motor and valve control. The controller supports all of these natively, so no protocol translation hardware is required.
- **Real-Time Synchronisation: All sensor acquisitions are timestamped locally on the controller and written to the MicroSD card. During normal operation the Network and Communication Layer publishes live telemetry over MQTT, which Tran et al. (2024) measure at approximately ninety-three times the throughput of HTTP on a constrained link. After an outage, buffered blocks are reconciled to the PostgreSQL and TimescaleDB store over HTTP REST, each block carrying a batch identifier and a monotonic sequence index and being deleted locally only once the backend has acknowledged it, so that an interrupted reconnection can neither duplicate nor lose records. Late arrival is expected by design rather than exceptional, and is a recognised requirement of time-series ingestion at the database layer (Wang et al., 2023; Zhang et al., 2023).**
- **Layered Processing:** The Physical Layer, comprising the controller and its sensors, performs real-time sampling, executes the reaction-kinetic soft sensor and the Kalman-filtered endpoint decision, and drives actuation including the automatic drain. The Cloud Application Layer, built on FastAPI and Python, performs persistence, aggregation across batches, historical analytics, notification dispatch and authentication; it does not decide when a batch ends. This allocation is deliberate and is the basis of the system's edge-autonomy claim, since a batch must terminate correctly during a network outage (Guo et al., 2024). An earlier draft of this document placed endpoint determination in the processing layer, which contradicted that claim and is superseded.

---

#### **8.  Alternative Platforms Considered and Rejected**

**Why Arduino Uno/Nano:**

●     **Reason:** Single-core, no integrated wireless, limited ADC (10-bit), insufficient processing for concurrent sensor handling and algorithm triggers.

●     **Outcome:** Rejected in favor of ESP32's superior multi-threading and networking.

**Why Raspberry Pi:**

●     **Reason:** Already addressed in Section 3.5.2. Excessive processing power, no native analog-to-digital conversion, high power consumption, high cost, and a general-purpose Linux scheduler unsuited to a deterministic closed-loop control task.

●     **Outcome:** Rejected as over-engineered and inefficient for the Eggsfert application domain.

**Why STM32 or other Industrial Microcontrollers:**

●     **Reason:** Higher cost (\~₱800-1,500), require external ADC and wireless modules, steeper learning curve, overkill for prototype development.

●     **Outcome:** Not cost-justified for a thesis-stage prototype, though suitable for production systems.

---

#### **9. Cost-Effectiveness and Prototype Suitability**

The component families discussed in this section, priced as generic modules, total approximately ₱4,964. That figure is indicative of module-level pricing only and is not the project's hardware budget. The authoritative figure is line A1 of the Financial Feasibility study, ₱9,746.00, which prices the twenty actually specified line items including the  integrated controller-and-display board, the vessel and mechanical assembly, wiring, power regulation and protective components; with metrological calibration under line A2 the replicable unit capital cost is ₱12,088.00, within a total project cost of ₱28,641.50 and a net cash requirement of ₱26,141.50. Where this section and the Financial Feasibility study differ, the Financial Feasibility study governs. The component choices prioritise:

- **Sensor Precision:** High-resolution ADCs and industry-standard sensors enable reliable chemical monitoring.
- **Power Efficiency:** The ESP32's low power consumption ensures feasible continuous operation during extraction cycles.
- **Cost Efficiency:** Module-level component pricing of approximately ₱4,964, against the reconciled A1 hardware line of ₱9,746.00, leaves the build well within the funded envelope of ₱28,000.00 and preserves headroom of ₱1,858.50 for iteration and redesign during development.
- **Scalability:** All components are commercially available, easily replaced, and upgradeable, supporting evolution from prototype to production.

**Conclusion of Hardware Justification:** The Eggsfert hardware architecture represents a deliberate, literature-informed selection of complementary components optimised for real-time chemical process monitoring and fail-closed edge supervision. The ESP32-S3-N16R8 controller (costed in `04b` line A1 as the integrated SingleNode baseline, alongside the active DualNode split-board firmware in `Eggs - IoT` documented in `05b`), the HX711 load-cell front end, the pH and DS18B20 sensing channels, the MicroSD buffer, and the optocoupled actuator chain together integrate with the four-tier architecture and the FastAPI backend, executing the 7-state monitoring FSM (`BOOT_SAFE` through `COMPLETE_RECORDED`, `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` pending `HD01-HD06`/`EV01-EV10` sign-off) locally on the device. That architecture supports the project's primary validated baseline (waste chicken eggshells and 4.5% w/v cane vinegar) while accommodating supplementary clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos*) eggshell profiles under Release Gate `EV09` once extended load-cell creep (>30 h for duck) and lot-specific calibration are empirically verified.


**References**


Al-Fulaiti, S. A., Al-Hakmani, A. S. H., Al-Breiki, A. S., Al-Khanbashi, S., Al-alawi, A. I., & Qureshi, I. (2024). A case of study on the role of Internet of Things technology in enhancing the efficiency of converting agricultural waste into organic fertilizer. In Proceedings of the 2024 IEEE International Conference on Computational Data Analysis (ICCDA 2024). IEEE. https://doi.org/10.1109/iccda64887.2024.10867347

Ashraf, S., Khattak, S. P., & Iqbal, M. T. (2023). Design and implementation of an open-source and internet-of-things-based health monitoring system. Journal of Low Power Electronics and Applications, 13(4), Article 57. https://doi.org/10.3390/jlpea13040057

Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In Ullmann’s Encyclopedia of Industrial Chemistry. Wiley-VCH. https://doi.org/10.1002/14356007.e19\_e01.pub2

Bogdan, R., Paliuc, C., Crişan-Vida, M., Nimară, S., & Barmayoun, D. (2023). Low-cost internet-of-things water-quality monitoring system for rural areas. Sensors, 23(8), Article 3919. https://doi.org/10.3390/s23083919

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In Proceedings of the 2023 IEEE World Forum on Internet of Things (WF-IoT). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Ďuďák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. IEEE Sensors Journal. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. IEEE Transactions on Electromagnetic Compatibility. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. Heliyon, 10(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In Proceedings of the 2024 IEEE 22nd International Conference on Industrial Informatics (INDIN 2024). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Jadhav, A. M., Ranpise, P., Jadhav, O., & Gupta, S. (2025). Quantitative assessment and compensation of temperature-induced errors in load cell measurements using thermal drift and hysteresis analysis. Journal of Scientific Research and Reports, 31(8). https://doi.org/10.9734/jsrr/2025/v31i83452

Janratchakool, W., Jansengrat, P., Boonmee, K., Sarasureeporn, W., Yoosooka, B., Rattanaloeadnusorn, S., Krohkaew, J., Thwe, Y., & Crisnapati, P. N. (2024). IoT-enabled bio-organic fertilizer monitoring for residual palm materials for sustainable agriculture. International Journal of Engineering Trends and Technology, 72(4), 67–73. https://doi.org/10.14445/22315381/ijett-v72i4p107

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. Journal of Physics: Conference Series, 2849(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. Energies, 16(3), Article 1060. https://doi.org/10.3390/en16031060

Prokudina, N. A., & Gabisov, A. S. (2024). Peculiarities of calcite interaction with carboxylic acids. Fine Chemical Engineering, 5(1). https://doi.org/10.37256/fce.5120244171

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. Sustainability, 18(3), Article 1448. https://doi.org/10.3390/su18031448

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In Proceedings of the 2023 International Conference on Future Technology for Intelligence Control (ICFTIC). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Tran, K. T.-M., Pham, A. X., Nguyen, N. P., & Phuc, D. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. Discover Electronics. https://doi.org/10.1007/s44227-024-00021-4

Varma, M. K. N., Muppalla, K., Kim, J., Muli, V. K. R., & Pathakunta, L. R. (2025). Vibration suppression of load cell signal using digital filters. In 2025 International Symposium on Advanced Electrical and Communication Technologies (ISAECT). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. Proceedings of the ACM on Management of Data, 1(2). https://doi.org/10.1145/3589775

Zhang, Z., Zhang, H., Song, S., Huang, X., Wang, C., & Wang, J. (2023). Backward-sort for time series in Apache IoTDB. In Proceedings of the 39th IEEE International Conference on Data Engineering (ICDE 2023) (pp. 3196–3208). IEEE. https://doi.org/10.1109/icde55515.2023.00245



