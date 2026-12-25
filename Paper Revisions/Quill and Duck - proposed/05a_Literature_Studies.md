### **HARDWARE, SENSOR, KINETICS, AND DATA-PIPELINE LITERATURE RATIONALE (SUPPORTING CHAPTER 3)**

This document explains why each main part of the Eggsfert reactor was chosen and which published studies support the choice. The wider review of eggshell chemistry, crops, and community use is in Chapter 2 of Chapters 1 to 3.

Three questions guided every choice:

1. Does it work with the other parts of the system?
2. Is it precise enough to measure a slow loss of weight, pH, and temperature?
3. Is it affordable and able to run for a whole batch?

The studies below support the design. They do not prove that Eggsfert works, because most used other liquids, crops, or equipment. Only our own tests can show that.

---

#### **1. Controller: ESP32-S3**

**The ESP32-S3 was chosen because it can measure continuously, has built-in Wi-Fi and Bluetooth, and costs little.** The reactor uses two of these boards. One measures and checks safety, and the other runs the screen and network. This keeps network delays away from the measurements. Table 1 compares it with the Raspberry Pi 4B, a common alternative.

**Table 1**

*ESP32-S3 and Raspberry Pi 4B*

| Feature | ESP32-S3 | Raspberry Pi 4B | Why it matters |
| --- | --- | --- | --- |
| Type | Small controller, up to 240 MHz | Small computer, 1.5 GHz | The reactor needs steady timing more than speed |
| Timing | Predictable | Shared with an operating system | Safety checks must run on time |
| Analog inputs | Built in | None | The pH probe gives an analog signal |
| Wireless | Wi-Fi and Bluetooth | Wi-Fi and Bluetooth | Both are suitable |
| Power use | About 3.5 W planned for the whole two-board system (not yet measured) | About 600 to 900 mA idle, board only | Batches run for a day or more |
| Price | ₱595.00 per board; ₱1,190.00 for two | ₱1,750 to ₱2,750 or more, without a screen | The budget is small |

*Note.* Chip specifications are from Espressif Systems (2026). Board and screen prices are in the Financial Feasibility Study, Table 2, lines A1.1 to A1.3.

**Similar systems have used this type of controller:**

- Song et al. (2023) used an ESP32-S3 for industrial environment monitoring.
- Abu Sneineh and Shabaneh (2023) used an ESP32 for a hydroponic system with pH, level, and temperature probes.
- Kalamaras et al. (2024) monitored a 60 L biogas reactor and reported differences of 1.67% for pH and 0.15% for temperature. They also noted the need to recalibrate.

Nur’Aden et al. (2025) automated liquid organic fertilizer production and reported sensor accuracies of 97.76% for pH and 99.12% for temperature. Abaa et al. (2022) paired an on-device display with a mobile application for weather monitoring in Palawan.

**The reactor works without the cloud.** Guo et al. (2024) describe the same general idea for industrial equipment: decisions are made on the device, so a lost connection does not stop the work. The reactor has no battery, so a separate uninterruptible power supply covers short power outages (Chapters 1 to 3, Section 1.4.3).

---

#### **2. pH Converter: ADS1115 (Planned)**

**An external 16-bit converter is planned because the controller's own converter is not steady enough for pH.** A pH probe changes by only about 59 mV for each pH unit (Beard et al., 2023), so 0.01 pH is about 0.59 mV. In our bench test, the controller's own converter varied by about ±0.31 pH. This assumes a standard probe-board output, which must still be measured.

The converter reads steps of 0.250 mV at the probe board (Texas Instruments, 2024). A 2:1 voltage divider in front of it lowers the signal from 5.0 V to 2.50 V, which is within its safe range.

Electrical noise matters as much as fine steps. Texas Instruments (2025) explains how noise limits precise converters, and Fishta and Fiori (2024) show that radio signals can disturb converters of this type. For this reason, the pH circuit is on the board that has no active radio.

**Status.** The converter is in the budget but is not yet wired.

---

#### **3. Weight: Load Cell, Converter, and Kalman Filter**

**A 5 kg load cell with a 24-bit HX711 converter measures the weight lost as carbon dioxide leaves.** Each gram of carbon dioxide means that 0.9107 g of calcium has dissolved. The target is 0.5 g or better over the full range. The main problems are vibration, drift, and noise.

- **Vibration.** Varma N et al. (2025) used digital filters to reduce load-cell vibration. Liu et al. (2022) used another method for weighing noise, and Kok et al. (2024) built a self-calibrating weighing sensor for fluid delivery. Eggsfert sets aside readings taken during motion, uses the middle value of several readings, and mounts the crusher on a separate stand.
- **Drift.** Dizdar et al. (2022) measured slow drift and other errors in loaded force sensors. Zhuang et al. (2024) showed how uneven temperature shifts the readings. Eggsfert therefore needs a 30-hour load test and a check with a known mass at the start and end of each batch.
- **Smoothing.** Liu et al. (2024) used a Kalman filter that adjusts itself during load-cell calibration. Eggsfert uses a simpler one with fixed settings. Liu and McAuley (2025) showed in a simulation that tuning such filters with recorded data improves their estimates. Eggsfert will do this with commissioning data.

**Status.** The filter works in software, but its end-of-reaction limit is not yet tuned. The evaporation correction and live calcium estimate are not yet connected.

---

#### **4. pH and Temperature Probes**

**The pH probe confirms the finish of a batch, and the temperature probe checks safety and supports the forecast.** Bogdan et al. (2023) used the same type of temperature probe with a pH probe in a low-cost water monitor.

- **pH.** A batch is released only at pH 5.20 or higher. The calculated finished pH is about 5.51 in the ideal case and about 5.40 or lower when the salt content is considered, so the measured value decides (Technical Feasibility Study, Section 4). Fratz-Berilla et al. (2024) found that single-use electrochemical pH probes tended to lose accuracy as a batch aged. Eggsfert therefore calibrates with buffers and replaces the probe every 12 months.
- **Temperature.** The DS18B20 is digital and accurate to ±0.5 °C, so it needs no extra converter. At or above 45.0 °C the batch goes on hold.

**The reaction rate must be measured for our own materials.** Silva et al. (2026) dissolved chicken eggshell in commercial vinegar in about 29 hours with stirring. Raiymbekov et al. (2024) studied carbonate ore in other organic acids. They found that sensitivity to temperature depends on the acid: 14.69 kJ/mol for formic acid and 35.78 kJ/mol for citric acid. Neither study used unstirred eggshell in cane vinegar, so our values will come from commissioning.

---

#### **5. Data Storage: Memory Card**

**Readings are stored on a memory card first and uploaded later, so a weak network does not lose data.** The card holds about 68 hours of records at one per minute. Ďud’ák et al. (2023) tested a data logger that also stores readings on a card and sends them when a connection is available. Demiroglou et al. (2023) describe a related design for unstable networks.

**Status.** Storage and confirmed upload work in software. Record numbering still starts again after a full loss of power, which can block later uploads. This must be fixed before field use.

---

#### **6. Motors, Pump, Valve, and Noise Protection**

**The actuators were chosen for low cost and for contact with a weak acid.** All are locked in this version (Chapters 1 to 3, Table 3.7.2).

- **Pump.** In a peristaltic pump, the vinegar touches only the replaceable tubing.
- **Drain valve.** It closes when power is lost, and an 80-mesh filter protects it from shell pieces. A manual valve is used in this version.
- **Crusher.** Its worm gear holds its position when stopped. The mains power must be disconnected and locked before anyone clears a jam.

Motors and valves cause voltage spikes that can disturb sensors. Pawłowski et al. (2023) showed that supply noise increases measurement uncertainty. Eggsfert uses protective diodes, isolated relays, separate grounds, and small capacitors near the converters.

---

#### **7. Network, Database, and Security**

**Sending data.** The reactor uses an encrypted web connection, and the server confirms each record after saving it. A lighter messaging protocol, MQTT, is a possible later improvement. Tran et al. (2024) compared such protocols in a solar power system.

**Database.** Eggsfert uses PostgreSQL because it keeps related records, such as devices, batches, and readings, consistent. It is not the fastest option. Elkomy et al. (2026) compared TimescaleDB, an extension of PostgreSQL, with MongoDB. MongoDB stored records about 2.5 times faster and used 35% less disk space, while TimescaleDB answered three of five analysis queries faster. One reactor stores only one record per minute, far below the limit of either system. TimescaleDB is a possible later addition.

**Late records.** After a network outage, old records arrive late. Wang et al. (2023) and Zhang et al. (2023) show how time-series databases handle records that arrive out of order.

**Security.** Web sessions and passwords follow published guidance (Barth, 2011; Temoshok et al., 2025), as described in Chapters 1 to 3, Section 3.3.5. The Bluetooth link follows the Bluetooth 5.0 standard (Bluetooth Special Interest Group, 2016).

---

#### **8. Alternatives Not Chosen**

Table 2 lists the other controllers that were considered.

**Table 2**

*Controllers Considered and Not Chosen*

| Option | Why it was not chosen |
| --- | --- |
| Arduino Uno or Nano | Too little memory for the screen, filter, and encrypted upload; no built-in Wi-Fi. It suits simpler systems, such as that of Bogdan et al. (2023) |
| Raspberry Pi 4B | Needs an external converter, uses more power, costs more with a screen, and may damage its card if power is lost |
| Industrial controller (PLC) | ₱8,000 to ₱50,000 or more before the screen and wireless parts. It may suit a later factory version |
| Bare STM32 board | Low price, but needs separate wireless and screen parts |

---

#### **9. Cost and Scope**

**The reactor parts cost ₱12,246.00, and a unit with its calibration kit costs ₱14,588.00.** The Financial Feasibility Study gives the full list, the research budget, and the yearly cost.

**The hardware will be tested only with chicken eggshell and cane vinegar.** The plan has 40 batches: 5 for commissioning, 30 for accuracy, and 5 for the manual comparison. Clean quail and unsalted duck shells need their own tests first. Duck shells may take 63 to 89 hours by calculation, which is longer than the 30-hour load test and the 55.56-hour batch limit. Salted duck and *balut* shells are excluded.

---

#### **10. Summary of the Literature**

Table 3 shows what each group of studies supports and where that support ends.

**Table 3**

*Studies, Findings, and Limits*

| Topic | Main studies | What they support | Limit |
| --- | --- | --- | --- |
| Controller | Song et al. (2023); Kalamaras et al. (2024); Abu Sneineh and Shabaneh (2023) | ESP32 boards can monitor reactors and growing systems | None used eggshell and vinegar |
| pH measurement | Beard et al. (2023); Fratz-Berilla et al. (2024) | Probes need calibration and replacement | Different liquids |
| Weight measurement | Varma N et al. (2025); Dizdar et al. (2022); Zhuang et al. (2024) | Vibration, drift, and temperature must be controlled | Different load cells |
| Filtering | Liu et al. (2024); Liu and McAuley (2025) | Kalman filters can be tuned with recorded data | Different process; one is a simulation |
| Reaction rate | Silva et al. (2026); Raiymbekov et al. (2024) | About 29 hours when stirred; the rate depends on acid and temperature | Not unstirred eggshell in cane vinegar |
| Storage and network | Ďud’ák et al. (2023); Tran et al. (2024); Elkomy et al. (2026) | Store locally first, then send | Different uses and scales |

---


---

**References**

Abaa, E. E., Vidal, A. M. K. P., & Valiente, L. D. (2022). AgriSmart: IoT system-based weather monitoring system for smart agriculture in Puerto Princesa, Palawan. In *2022 IEEE 14th International Conference on Humanoid, Nanotechnology, Information Technology, Communication and Control, Environment, and Management (HNICEM)* (pp. 1–6). IEEE. https://doi.org/10.1109/HNICEM57413.2022.10109581

Abu Sneineh, A., & Shabaneh, A. A. A. (2023). Design of a smart hydroponics monitoring system using an ESP32 microcontroller and the Internet of Things. *MethodsX*, *11*, Article 102401. https://doi.org/10.1016/j.mex.2023.102401

Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In *Ullmann’s Encyclopedia of Industrial Chemistry* (pp. 1–39). Wiley-VCH. https://doi.org/10.1002/14356007.e19_e01.pub2

Bogdan, R., Paliuc, C., Crişan-Vida, M., Nimară, S., & Barmayoun, D. (2023). Low-cost internet-of-things water-quality monitoring system for rural areas. *Sensors*, *23*(8), Article 3919. https://doi.org/10.3390/s23083919

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In *2023 IEEE 9th World Forum on Internet of Things (WF-IoT)* (pp. 1–6). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Dizdar, H., Aydemir, B., & Vatan, C. (2022). Investigation of the effect of load rate on creep and hysteresis errors in strain gauge and piezoelectric force transducer. *Measurement: Sensors*, *22*, Article 100374. https://doi.org/10.1016/j.measen.2022.100374

Ďud’ák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. *IEEE Sensors Journal*, *23*(24), 31178–31195. https://doi.org/10.1109/jsen.2023.3328357

Elkomy, M., Noboa, E., Verőné Wojtaszek, M., & Eigner, G. (2026). TimescaleDB with PostGIS versus MongoDB for agricultural database workloads. In *2026 IEEE 24th International Symposium on Intelligent Systems and Informatics (SISY)* (pp. 621–626). IEEE. https://doi.org/10.1109/sisy71351.2026.11738543

Espressif Systems. (2026, March 5). *ESP32-S3 series datasheet: 2.4 GHz Wi-Fi + Bluetooth LE SoC* (Version 2.2). https://documentation.espressif.com/esp32-s3_datasheet_en.pdf

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. *IEEE Transactions on Electromagnetic Compatibility*, *66*(5), 1515–1524. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. *Heliyon*, *10*(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In *2024 IEEE 22nd International Conference on Industrial Informatics (INDIN)* (pp. 1–6). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Kalamaras, S. D., Tsitsimpikou, M.-A., Tzenos, C. A., Lithourgidis, A. A., Pitsikoglou, D. S., & Kotsopoulos, T. A. (2024). A low-cost IoT system based on the ESP32 microcontroller for efficient monitoring of a pilot anaerobic biogas reactor. *Applied Sciences*, *15*(1), Article 34. https://doi.org/10.3390/app15010034

Kok, C. L., Ho, C. K., Dai, Y., Lee, T. K., Koh, Y. Y., & Chai, J. P. (2024). A novel and self-calibrating weighing sensor with intelligent peristaltic pump control for real-time closed-loop infusion monitoring in IoT-enabled sustainable medical devices. *Electronics*, *13*(9), Article 1724. https://doi.org/10.3390/electronics13091724

Liu, D., Liao, X., Ouyang, S., & Li, C. (2022). Combined EEMD with a novel flexible wavelet threshold function for weighing signal denoising approach. *Journal of Sensors*, *2022*, Article 5314532. https://doi.org/10.1155/2022/5314532

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. *Journal of Physics: Conference Series*, *2849*(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Liu, Q. A., & McAuley, K. B. (2025). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. *The Canadian Journal of Chemical Engineering*, *103*(1), 323–338. https://doi.org/10.1002/cjce.25386

Nur’Aden, S., Fauzan Adziimaa, A., & Aisyah, P. Y. (2025). Smart processing of organic waste into liquid fertilizer: Automation, sensor validation and system performance assessment. In *2025 Eight International Conference on Vocational Education and Electrical Engineering (ICVEE)* (pp. 120–126). IEEE. https://doi.org/10.1109/ICVEE66651.2025.11281403

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. *Energies*, *16*(3), Article 1060. https://doi.org/10.3390/en16031060

Raiymbekov, Y., Abdurazova, P., & Nazarbek, U. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids as leaching agents. *Mining*, *4*(4), 766–776. https://doi.org/10.3390/mining4040043

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In *2023 5th International Conference on Frontiers Technology of Information and Computer (ICFTIC)* (pp. 311–314). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Temoshok, D., Fenton, J. L., Choong, Y.-Y., Lefkovitz, N., Regenscheid, A., Galluzzo, R., & Richer, J. P. (2025). *Digital identity guidelines: Authentication and authenticator management* (NIST Special Publication 800-63B-4). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-63B-4

Texas Instruments. (2024). *ADS111x ultra-small, low-power, I2C-compatible, 860-SPS, 16-bit ADCs with internal reference, oscillator, and programmable comparator* (Literature No. SBAS444E). https://www.ti.com/lit/ds/symlink/ads1115.pdf

Texas Instruments. (2025). *Fundamentals of precision ADC noise analysis* (Literature No. SLYY192A). https://www.ti.com/lit/pdf/slyy192a

Tran, K. T. M., Pham, A. X., Nguyen, N. P., & Dang, P. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. *International Journal of Networked and Distributed Computing*, *12*(1), 131–143. https://doi.org/10.1007/s44227-024-00021-4

Varma N, M. K., Muppalla, K., Kim, J., Reddy Muli, V. K., & Reddy Pathakunta, L. (2025). Vibration suppression of load cell signal using digital filters. In *2025 7th International Symposium on Advanced Electrical and Communication Technologies (ISAECT)* (pp. 1–7). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. *Proceedings of the ACM on Management of Data*, *1*(2), 1–27. https://doi.org/10.1145/3589775

Zhang, X., Zhang, H., Song, S., Huang, X., Wang, C., & Wang, J. (2023). Backward-sort for time series in Apache IoTDB. In *2023 IEEE 39th International Conference on Data Engineering (ICDE)* (pp. 3196–3208). IEEE. https://doi.org/10.1109/icde55515.2023.00245

Zhuang, S., Yang, W., Zhou, Y., Zou, Y., Liu, C., Zhang, L., Tong, M., & Ma, J. (2024). Temperature field analysis and compensation improvement of load cell. *Scientific Reports*, *14*(1), Article 26213. https://doi.org/10.1038/s41598-024-76688-0

### Foundational Technical Standards (Pre-2021)

Barth, A. (2011). *HTTP state management mechanism* (RFC 6265). Internet Engineering Task Force. https://doi.org/10.17487/RFC6265

Bluetooth Special Interest Group. (2016). *Bluetooth core specification* (Version 5.0). https://www.bluetooth.com/specifications/specs/core-specification-5-0/
