# **EGGSFERT IOT HARDWARE & SENSOR SPECIFICATION DOCUMENT**

This document lists the parts of the Eggsfert reactor, explains why each is needed, and states what must still be done before the parts can be trusted. The wiring and pin numbers are in the *IoT Hardware Wiring and System Schematic Specification*. The published studies behind the choices are discussed in the hardware literature rationale.

---

## **1. System Overview**

**The reactor weighs a batch as it reacts and uses the weight lost to estimate calcium.** Crushed chicken eggshell and 4.5% w/v cane vinegar react in a 5.0 L vessel that rests on a load cell. A standard batch uses 134.2 g of dried shell and 4.0 L of vinegar. A pH probe and a temperature probe check progress and safety.

Figure 1 shows the planned layout. It is not drawn to scale. The agitator and dosing pump, which are also locked, are left out.

**Figure 1**

*Cutaway View of the Reactor (Planned Layout)*

![Cutaway view of the Eggsfert reactor](figures/reactor_cutaway.svg)

Silva et al. (2026) report about 29 hours for this reaction when stirred at 1,000 rpm. Eggsfert batches are left still after mixing, so their duration must be measured.

**Two controller boards share the work.** The first reads the sensors, checks safety, and stores the data. The second runs the touch screen and the network connection. Together with the other reactor parts, they cost ₱12,246.00 (Financial Feasibility Study, Table 2).

**This version only monitors.** The crusher, agitator, pump, and drain valve are locked. The operator pours, mixes, and drains by hand.

*Note on the earlier design.* An earlier single-board design, called SingleNode, used one board with a built-in 5.0-inch screen. It cost ₱9,746.00 but did not have enough free pins and would have needed changes to its circuit board. It has been replaced by the two-board design and is kept only as a record. The first bench tests were done on it.

### **1.1 Work Still to Be Done**

- **pH.** Wire the external 16-bit converter, calibrate with buffers, and correct for temperature.
- **Weight.** Calibrate the load cell from 0 to 5 kg and test it for 30 hours under load.
- **Vessel.** Check free space for foam, venting, and spill containment.
- **Safety parts.** Install the emergency stop switch, motor stall protection, and valve position feedback, and check relay faults.
- **Calculations.** Connect the evaporation correction, live calcium estimate, and completion forecast. Set the end-of-reaction limit, which is not yet tuned, from measured rates.
- **Screens and records.** Finish the calibration and completion screens, keep record numbers after a restart, and test recovery after a power outage.

Chapters 1 to 3, Table 3.7.2, states which of these must be finished before each activity.

---

## **2. Parts List**

Table 1 lists the parts and what each one does.

**Table 1**

*Selected Hardware Parts*

| Part | Main specification | Purpose |
| --- | --- | --- |
| **Controller boards** | 2 x ESP32-S3-DevKitC-1 N16R8 | Measuring and safety on one; screen and network on the other |
| **Touch screen** | 4.0-inch, 480 x 320 (ST7796S with FT6336 touch) | Live readings and operator controls |
| **Memory card** | 8 GB, Class 10, with card module | Stores one record per minute |
| **Load cell and converter** | 5 kg single-point cell with 24-bit HX711 | Measures weight loss |
| **pH probe** | PH-4502C board with E201-BNC probe, 0 to 14 pH, ±0.1 pH at 25 °C | Checks the finish and the release limit |
| **pH converter (planned)** | ADS1115, 16-bit, with a 2:1 voltage divider | Gives finer and steadier pH readings |
| **Temperature probe** | DS18B20, waterproof, ±0.5 °C | Checks the 45.0 °C limit |
| **Crusher motor and driver** | 12 V, 40 RPM, 8 to 10 kg-cm (5840-31ZY) with L298N driver | Crushes shell; locked, 60-second limit in tests |
| **Agitator** | PWM-controlled motor | Stirs; locked |
| **Dosing pump** | 12 V peristaltic, 19 to 100 mL/min | Moves vinegar; locked, 15-second limit in tests |
| **Drain valve** | 12 V solenoid, normally closed | Drains the product; locked |
| **Manual valve** | Ball valve | Used for draining in this version |
| **Relays** | 4 channels, 5 V, electrically isolated | Switch the motors, pump, and valve |
| **Emergency stop** | Normally closed switch | To be installed |
| **Power supply** | 12 V, 15 A (180 W), with 5 V step-down converters | Powers the motors and boards |
| **Vessel** | 5.0 L food-grade polypropylene with a 15-degree conical base | Holds the 4.0 L batch |
| **Filter and tubing** | 80-mesh (177 µm) stainless steel; 4 x 6 mm silicone | Keep shell pieces out of the drain and carry the liquid |
| **Frame** | Plywood or acrylic, with a separate crusher stand on rubber mounts | Supports the parts and reduces vibration |

*Note.* A 500 VA uninterruptible power supply is also needed. It is not part of the ₱12,246.00 reactor cost. The Android application targets API levels 24 to 36.

Two items are optional and not installed. The first is a liquid-level sensor. The second is a room temperature and humidity sensor (DHT22 or SHT31). Until one is installed, room conditions are read from a separate thermo-hygrometer and written down for every blank and reaction batch.

---

## **3. Controller and Data Storage**

### **3.1 Controller Boards**

**The ESP32-S3 was chosen because it is low-cost, has built-in Wi-Fi and Bluetooth, and has enough memory for the screen and stored readings.** Song et al. (2023) used the same type of chip for industrial monitoring. Bogdan et al. (2023) used a simpler board for water-quality monitoring.

The first board checks the sensors continuously, updates the screen every 2 seconds, and stores one record every 60 seconds during a batch.

### **3.2 Memory Card and Upload**

**The memory card protects the data when the network is down.** It holds 4,096 waiting records, or about 68 hours. If the card fails, the board keeps only the last 50 records, or about 50 minutes. Ďud’ák et al. (2023) describe a similar data logger.

The second board uploads the records over an encrypted connection. A record leaves the waiting list only after the server confirms that it was saved.

---

## **4. Sensors**

### **4.1 Weight Sensor**

**The load cell is the most important sensor because the calcium estimate depends on it.** The target is 0.5 g or better from 0 to 5 kg. The vinegar and shell weigh about 4.2 kg. All supported parts are therefore weighed before assembly, and a 10 kg cell is used if the total exceeds 4.5 kg.

**Readings are cleaned in three steps:**

1. Readings taken during motion, or within 60 seconds after it, are set aside. In this version the motion signal is not yet connected, so the batch is mixed once at the start and then left still.
2. The middle value of several readings is used, which removes spikes.
3. A Kalman filter smooths the result and gives the rate of loss.

Varma N et al. (2025) also use digital filters against vibration, and Liu et al. (2024) use a different Kalman filter for load-cell calibration.

**The bench test covered only a small part of the range.** On October 26, 2026, the cell held 300.8 g for 60 seconds with noise of about 0.8 g from peak to peak. The full reactor is about 15 times heavier. Drift from temperature (Zhuang et al., 2024) and from long loading (Dizdar et al., 2022) has not been measured. Evaporation must also be subtracted before the calcium estimate can be used.

### **4.2 pH Sensor**

**The pH probe shows whether the reaction is slowing and whether the product meets the pH limit for release.** A batch is released only at pH 5.20 or higher. The calculated finished pH is about 5.4 and may be lower, so the margin is about 0.2 pH or less.

**The controller's own converter is not steady enough for this.** In the bench test, its readings varied by about ±0.31 pH, assuming a standard probe-board output that must still be measured. The planned external converter has two parts:

- **A 2:1 voltage divider** made of two 10 kΩ resistors (0.1%). It lowers the probe board's 0 to 5.0 V signal to 0 to 2.50 V. The converter accepts no more than 3.6 V when powered at 3.3 V.
- **A 16-bit converter** with steps of 0.250 mV at the probe board (Texas Instruments, 2024, 2025). One step is less than half of the 0.59 mV that a bare probe gives for a 0.01 pH change.

Fine steps do not guarantee accuracy. pH probes drift and lose accuracy with use (Beard et al., 2023; Fratz-Berilla et al., 2024), so buffer calibration and temperature correction are still needed.

### **4.3 Temperature Sensor**

**The temperature probe enforces the 45.0 °C limit.** At or above it, the batch goes on hold. The probe gave consistent readings over 21 bench cycles from 28.25 °C to 30.81 °C. Its readings will later be used to correct pH, load-cell drift, and the completion forecast.

---

## **5. Motors, Pump, and Valve**

**All four actuators are locked in this version.** Any powered test is supervised and follows the conditions in Chapters 1 to 3, Table 3.7.2.

- **Crusher.** A self-locking worm-gear motor crushes the shell. It stops after 60 seconds. It has no stall sensor yet.
- **Agitator.** A small motor can stir the batch if tests show that stirring is needed.
- **Pump.** The 15-second limit is only for short bench tests. The full 4.0 L of vinegar is poured by hand.
- **Drain valve.** It stays closed without power. When unlocked, it may open only after the batch has been marked for review, at pH 5.20 or higher and below 45.0 °C.

---

## **6. Power and Noise Protection**

**Motors create electrical noise that can disturb the weight and pH readings.** Four measures reduce it (Pawłowski et al., 2023; Fishta & Fiori, 2024):

1. Motors and sensors use separate power lines and ground returns.
2. A flyback diode across each motor, pump, and valve coil absorbs voltage spikes.
3. Isolated relays separate the 12 V side from the boards.
4. Capacitors (100 nF and 10 µF) near the converters smooth the sensor supply.

---

## **7. The 7-in-1 Soil Probe**

**A 7-in-1 soil probe is optional and is not used inside the reactor.** It measures soil moisture, temperature, conductivity, pH, nitrogen, phosphorus, and potassium.

| Use | Suitable? | Reason |
| --- | :---: | --- |
| Inside the reactor | **No** | Its metal pins corrode in acid, its soil settings do not apply to a calcium acetate solution, and it cannot measure weight loss |
| Potting soil in the seedling test | **Yes** | It can compare the soil before and after fertilizer is applied |

It would need an RS485 adapter and its own 9 V to 24 V supply.

---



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
