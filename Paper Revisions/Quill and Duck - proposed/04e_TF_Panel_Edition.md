**TECHNICAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*

---

This study asks whether **Eggsfert** can be built and made to work. Eggsfert is an Internet of Things (IoT) reactor that turns waste chicken eggshells and 4.5% w/v cane vinegar into liquid calcium acetate fertilizer and estimates its calcium concentration, which is then checked by titration.

The project is at the proposal stage. The basic software has been written and checked, but no batch, titration, or plant test has been run. The study covers the system design, the measurement method and its errors, safety, data storage, dosing, risks, and the tests that will decide whether the design works.

---

**Executive Summary**

- **The design is feasible on paper.** It uses low-cost parts that are easy to buy. The reactor parts cost ₱12,246.00, and a unit with its calibration kit costs ₱14,588.00.
- **The method rests on simple chemistry.** Dissolving eggshell releases carbon dioxide, so the weight lost shows how much calcium has dissolved. A full batch gives up to 51.06 g of calcium (12.76 g Ca/L) and releases about 56.06 g of carbon dioxide.
- **The main technical risk is measurement error.** Evaporation and dissolved carbon dioxide are each large enough to break the 10% accuracy target if they are not corrected. Both corrections must come from our own commissioning runs.
- **The reactor only monitors in this version.** The crusher, agitator, pump, and drain valve stay locked. People load, mix, and drain by hand, and a batch is released only at pH 5.20 or higher and below 45.0 °C.
- **Feasibility is not yet proven.** That depends on the 30-batch accuracy test and the four-week tomato seedling test.

---

**1. System architecture**

**The reactor measures and stores data by itself, and the cloud only receives copies.** A lost internet connection therefore does not stop a batch. This follows the general approach of Guo et al. (2024). Figure 1 shows the four layers.

**Figure 1**

*Four-Layer Eggsfert Architecture*

![Four-layer architecture of Eggsfert](figures/layered_architecture.svg)

The reactor has two controller boards. The first has no radio and handles only the sensors, safety checks, and memory card. The second runs the touch screen and the network connection. Separating them keeps screen and Wi-Fi work from disturbing the measurements.

**What exists now and what remains.** Table 1 separates finished work from planned work.

**Table 1**

*Current Status of the System*

| Part | Ready now | Still to be done |
| --- | --- | --- |
| **Sensing** | Drivers for the load cell, pH probe, and temperature probe | Wiring the external pH converter; calibrating the load cell from 0 to 5 kg; correcting pH for temperature |
| **Calculations** | Reaction equations, filter, and seven-state monitor | Connecting the evaporation correction, live calcium estimate, and completion forecast; tuning the filter and the end-of-reaction limit |
| **Storage** | Memory-card storage and confirmed upload to the server | Record numbering that survives a restart; recovery after a power outage |
| **Screens** | On-device screen and web dashboard | Calibration and completion screens; mobile application connected to live data |
| **Safety** | High-temperature hold; all actuators locked | Hardware emergency stop, motor stall protection, valve position feedback, and relay fault check |

*Note.* "Ready now" means written and checked in software or on the bench. It does not mean tested in a reaction batch.

Chapters 1 to 3, Table 3.7.2, lists what must be finished before each activity, from the first bench run to barangay installation.

---

**2. Measuring calcium by weight loss**

**Calcium is estimated from the weight of carbon dioxide that leaves the vessel.** The reaction is:

CaCO₃(s) + 2 CH₃COOH(aq) → Ca(CH₃COO)₂(aq) + H₂O(l) + CO₂(g)

Each gram of carbon dioxide released means 0.9107 g of calcium has dissolved. A batch of 134.2 g of dried shell (95% calcium carbonate) in 4.0 L of vinegar gives up to 51.06 g of calcium. The shell runs out first, and about 27 g of acetic acid, or 15% of the charge, is left over.

Silva et al. (2026) report about 29 hours for this reaction when stirred at 1,000 rpm. Eggsfert batches are mixed by hand once at the start and then left still, so they may take longer. Their real duration is not yet known.

**Several effects can make the estimate wrong.** Table 2 lists them with the planned remedy for each.

**Table 2**

*Sources of Measurement Error*

| Source | Why it matters | What we will do |
| --- | --- | --- |
| **1. Evaporation** | Water and acetic acid also leave the vessel (Hsieh et al., 2026). An assumed loss of 0.2 g per hour adds up to 5.8 g in 29 hours, or 10.3% of the carbon dioxide. This alone would break the 10% target | Measure it in blank runs with vinegar and no shell, then subtract it |
| **2. Dissolved carbon dioxide** | About 6.5 to 7.0 g can stay in the liquid, so the scale shows too little calcium, mostly early in the batch | Measure one combined correction, R, in the commissioning runs. No forecast is given in the first 2 hours |
| **3. Vibration and mixing** | Motors and stirring shake the scale (Varma N et al., 2025) | Mix once at the start, ignore readings during motion, and filter the rest |
| **4. Load-cell drift** | A loaded scale drifts with time and temperature (Dizdar et al., 2022; Zhuang et al., 2024) | Test from 0 to 5 kg and under load for 30 hours; check with a known mass at the start and end of each batch |
| **5. pH noise and probe aging** | The controller's own converter is too noisy, and probes lose accuracy with use (Beard et al., 2023; Fratz-Berilla et al., 2024) | Add an external 16-bit pH converter, calibrate with buffers, and correct for temperature |

*Note.* Liu et al. (2022) and Kok et al. (2024) treat weighing noise with other methods. The filter steps used here are the team's own design.

A conductivity probe is not used to estimate calcium. It responds to all dissolved salts and acids, not to calcium alone.

**Bench tests have been limited so far.** They were done on October 26, 2026 with an earlier single-board setup:

- **Load cell.** It was tested only at 300.8 g for 60 seconds, with noise of about 0.8 g from peak to peak. The loaded reactor weighs about 4.5 kg, roughly 15 times more. The target is 0.5 g over the full range.
- **pH probe.** Using the controller's own converter, readings varied by about ±0.31 pH. This assumes a standard probe-board output, which must still be measured. The planned converter has much finer steps (Texas Instruments, 2024), and a quiet electrical supply also matters (Pawłowski et al., 2023; Fishta & Fiori, 2024).
- **Temperature probe.** It gave consistent readings over 21 cycles from 28.25 °C to 30.81 °C.

---

**3. Filtering the signal and forecasting the finish**

**A Kalman filter turns noisy weight readings into a smooth mass loss and a rate of loss.** At each reading, it predicts the next value from the last one, compares the prediction with the new weight, and settles between the two. It also reports how uncertain the rate is. Sudden spikes are removed first by taking the middle value of five readings.

Figure 2 shows the path from a weight reading to the two results. Dashed boxes are planned.

**Figure 2**

*From a Weight Reading to the Calcium Estimate*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 34, "rankSpacing": 42, "padding": 14, "wrappingWidth": 210, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    W["Weight reading from the load cell"]:::ext --> F("Ignore readings during motion and remove spikes"):::main
    F --> L("Weight lost so far"):::main
    L --> K("Kalman filter: smooth loss and rate of loss"):::main
    K --> END("End-of-reaction check"):::strong
    L --> E("Subtract evaporation (planned)"):::plan
    BL[("Blank and commissioning runs")]:::store --> E
    E --> R("Add correction R (planned)"):::plan
    BL --> R
    R --> CA("Multiply by 0.9107 to get dissolved calcium (planned)"):::plan
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

The filter will be tuned with commissioning data, following the general practice of matching such filters to measured results (Liu & McAuley, 2025; Schiemer et al., 2023). Two points remain open:

- **The end-of-reaction limit is not yet tuned.** The present limit of 30 g per hour is far above the average loss of about 1.93 g per hour, so it cannot yet show that a reaction has ended. The final limit will come from measured end-of-reaction and blank-run rates.
- **The forecast is not yet connected.** The completion time depends on how fast the shell dissolves and on temperature. Raiymbekov et al. (2024) studied carbonate ore in other organic acids, so the constants for eggshell in vinegar must be fitted to our own batches.

The equations are in Chapters 1 to 3, Section 3.1.2 and Appendix A.

---

**4. Monitoring and safety limits**

**A seven-state monitor follows each batch, and any doubtful reading puts the batch on hold.** Figure 3 shows the states.

**Figure 3**

*Seven-State Batch Monitor*

![Seven-state batch monitor](figures/batch_monitor_states.svg)

*Note.* A serious fault moves the monitor from any state to Fault. The arrows are left out to keep the figure readable. The completion screen is still to be connected.

Three limits protect the batch and the user:

1. **Temperature: 45.0 °C.** At or above this limit, the batch goes on hold. This is a conservative project choice. Warmer liquid evaporates faster, so the evaporation measured at room temperature would no longer apply.
2. **Acidity: pH 5.20.** A batch is released only when a calibrated probe reads 5.20 or higher. Pure calcium acetate is near neutral (British Pharmacopoeia Commission, 2025), but leftover acid lowers the pH of our product.
3. **Time: 55.56 hours.** A batch that has not finished by then stops and goes on hold. Unstirred batches may reach this limit.

**The pH margin is small.** Our calculations put the finished pH at about 5.51 in the ideal case, about 5.40 when the high salt content is considered, and possibly as low as 5.20. The measured pH therefore decides, not the calculation. This is also why the external pH converter is needed: noise of ±0.31 pH is larger than the margin.

**Actuators.** The crusher, agitator, pump, and drain valve are locked in software. They will be unlocked only after the powered-test and installation conditions in Chapters 1 to 3, Table 3.7.2 are met. Until then, a manual valve is used for draining, under the same pH and temperature limits.

**4b. Quail and duck shells**

**Other clean shells are possible later but are not part of this study.** The software accepts any shell mass and carbonate content as settings. Clean quail and clean, unsalted duck shells would still need their own assays, reaction tests, and titrations. Thick duck shells might run longer than the 55.56-hour limit. Salted duck eggs and *balut* shells stay excluded. The Multi-Species Feasibility Cross-Examination gives the calculations and sources.

---

**5. Data storage during network and power problems**

**A network outage does not stop a batch, but a long power outage does.**

- **Recording.** The screen updates every 2 seconds, and one record is stored on the memory card every 60 seconds during a batch.
- **Network outage.** The card holds 4,096 records, or about 68 hours. Without a card, the reactor holds only about 50 minutes. Storing data locally first follows the data logger of Ďud’ák et al. (2023).
- **Upload.** A record is cleared from the waiting list only after the server confirms that it was saved.
- **Power outage.** A 500 VA uninterruptible power supply keeps the reactor running for about 2 to 4 hours.

Figure 4 shows how a record is stored, sent, and confirmed.

**Figure 4**

*Storing and Uploading a Record*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24", "actorBkg": "#E9F4EC", "actorBorder": "#1F6B3A", "actorTextColor": "#1F2D24", "actorLineColor": "#B8C4BB", "signalColor": "#4A5A50", "signalTextColor": "#1F2D24", "labelBoxBkgColor": "#FFF6DB", "labelBoxBorderColor": "#C79A1B", "labelTextColor": "#3A2E08", "loopTextColor": "#1F2D24", "noteBkgColor": "#FBEFE6", "noteBorderColor": "#C2683A", "noteTextColor": "#3A2416"}, "sequence": {"actorMargin": 36, "mirrorActors": false, "messageFontSize": 15, "width": 150, "boxMargin": 8}}}%%
sequenceDiagram
    participant C as Controller board
    participant M as Memory card
    participant D as Display board
    participant S as Server
    loop Every 60 seconds
        C->>M: Store one record
    end
    alt Network available
        C->>D: Pass the waiting record
        D->>S: Encrypted upload
        S-->>D: Confirm that it was saved
        D-->>C: Pass on the confirmation
        C->>M: Clear it from the waiting list
    else Network outage
        Note over C,M: Records wait on the card<br/>(4,096 records, or about 68 hours)
    end
```

**One known problem must be fixed before field use.** After a full loss of power, record numbering starts again from the beginning. The server may then reject new records as duplicates, and uploads would stop. Numbering that survives a restart is part of the remaining software work.

Possible later improvements are sending records in groups (Demiroglou et al., 2023, describe a related design), better handling of late records (Wang et al., 2023), and a lighter messaging protocol (Tran et al., 2024).

---

**6. Dosing and plant safety**

**The dose calculator is built to avoid spraying more calcium than intended.** For an estimated batch, it treats the product as 15% stronger than the estimate and rounds the dose down. This lowers the risk but does not remove it. If the average error were exactly 10% and the errors were normally distributed, about 14.9% of batches could still be stronger than assumed. The accuracy test will show whether 15% is enough.

**No crop dose is recommended yet.** Table 3 lists published calcium ranges. They are for other calcium products and are not doses for Eggsfert.

**Table 3**

*Published Calcium Levels for Leaf Sprays*

| Crop | Level in the study | Calcium (g Ca/L) | Source |
| --- | --- | --- | --- |
| Tomato | 3 to 6 g/L calcium chloride; less effective at 9 g/L | 1.08 to 2.17; 3.25 at 9 g/L | Wu et al. (2025) |
| Tomato, field varieties | 0.3%, 0.6%, and 0.9% calcium | 3.0, 6.0, and 9.0 if the percentages mean w/v of calcium | Muche et al. (2025) |
| Romaine lettuce | 200 to 800 ppm CaO, promising in a red cultivar; 600 to 1,000 ppm, no benefit in a green cultivar | 0.143 to 0.572; 0.429 to 0.715 | İkiz et al. (2024) |

*Note.* Only the abstract of Muche et al. (2025) was read. The basis of its percentages must be checked in the full text before these levels are used.

**The common 1:500 dilution is very weak.** It gives about 25.5 mg of calcium per liter, which is 43 to 85 times below the range of Wu et al. (2025). It is an untested practitioner figure, and no crop benefit is claimed for it.

The seedling test therefore begins with a leaf-injury pre-test on spare plants at 1:500, 1:100, 1:50, 1:20, and 1:10 (about 25 to 1,160 mg Ca/L). The strongest dilution that causes no more than slight injury, with every weaker one also passing, is used in the test. If 1:500 itself fails, a weaker dilution such as 1:1,000 is tried first.

**The commercial spray is not a perfect comparison.** At 2 mL per liter, NutriHydro CalBor Supreme supplies about 60 mg of calcium per liter if it contains 3.0% w/v calcium. The maker's page gives 2.85%, so the label must be confirmed. It also contains boron (about 18.7 mg per liter of spray) and chelators. Any difference between the two products may therefore not be due to calcium alone.

---

**7. Technical risks**

Table 4 lists the main technical risks and what is being done about each.

**Table 4**

*Technical Risk Register*

| No. | Risk | Effect | Response |
| :---: | --- | --- | --- |
| 1 | pH readings too noisy | The pH limit and end-of-reaction check cannot be trusted | Add the external converter, buffer calibration, and temperature correction |
| 2 | Finished pH near or below 5.20 | A good batch may not be releasable | Measure it in commissioning; the chemist and adviser review the limit if complete batches fall below it |
| 3 | Evaporation or dissolved carbon dioxide not corrected well | The calcium estimate misses the 10% target | Blank runs and correction R; same lid, vent, and room conditions |
| 4 | Load cell not proven at full weight | Wrong mass loss | Test from 0 to 5 kg and for 30 hours; use a 10 kg cell if supported parts exceed 4.5 kg |
| 5 | Unstirred batches too slow | Batches reach the 55.56-hour limit, and the schedule slips | Measure real batch times first; ask for approval of a stirring method if needed |
| 6 | End-of-reaction limit too loose | A batch is marked finished too early | Set the limit from measured rates |
| 7 | Movement not detected automatically | Bad readings enter the filter | Mix once at the start and leave the batch still; connect the motion signal later |
| 8 | Motor stall, valve blockage, or relay fault | Damage or an unsafe drain | Actuators stay locked; 60-second crusher limit, 15-second pump limit, filter before the drain, and hardware emergency stop to be added |
| 9 | Long power outage | Batch stops; later uploads may be blocked | Backup power, restart-safe record numbering, and a tested recovery procedure |

---

**8. Acceptance criteria**

**The design will be judged by the planned targets in Table 5.** None has been tested yet.

**Table 5**

*Targets for Each Objective*

| Objective | Target |
| --- | --- |
| **1. Measurement and recording** | Mass resolution of 0.5 g or better from 0 to 5 kg; one stored record per minute without gaps; screen update every 2 seconds |
| **2. Live calcium estimate** | An estimate in g Ca/L with its uncertainty, shown only after the evaporation and R corrections are in place |
| **3. Forecast and end of reaction** | Average error of the forecast total time within 15% at the 6-hour checkpoint, on the 22 batches planned to run to completion, with no more than 2 that cannot be scored (proposed) |
| **4. Accuracy** | Mean absolute percentage error of 10% or less against triplicate EDTA titration over 30 batches, with 95% limits of agreement within ±15%. At least 27 usable pairs are needed, and more than 3 failed estimates is a fail (proposed) |
| **5. Comparison with the manual method** | Calcium concentration, calcium recovered, time, labor, and variation reported for five paired batches. Five pairs can show only a very large difference in variation |
| **6. Screens and applications** | On-device screen that works without a network; web dashboard; mobile application for officers and gardeners |
| **7. Seedling test** | A four-week test with 50 potted tomato seedlings in five treatments. A leaf-injury score of 0 or 1 is needed on every scored plant sprayed with Eggsfert, with at least eight plants scored per treatment. Growth from leaf and soil application is also compared |

*Note.* The 10% target is a project choice. For scale, Cho et al. (2023) reported an error of 10.6 ± 8.0% when controlling calcium in a nutrient solution, which is a different task. The five treatments are described in Chapters 1 to 3, Section 3.2.2.

**Conclusion.** Eggsfert can be built with available parts, and its basic software already works in software checks. Its accuracy, batch time, finished pH, and plant safety are still unknown. The bench checks, commissioning runs, 30-batch accuracy test, and seedling test will answer these questions. Fruit yield and value to growers need a later full-season trial.

---


---

**References**

Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In *Ullmann's Encyclopedia of Industrial Chemistry* (pp. 1–39). Wiley-VCH. https://doi.org/10.1002/14356007.e19_e01.pub2

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In *British Pharmacopoeia 2025*. Medicines and Healthcare products Regulatory Agency. https://www.pharmacopoeia.com/

Cho, W.-J., Gang, M.-S., Kim, D.-W., Kim, J., Jung, D.-H., & Kim, H.-J. (2023). Decision-tree-based ion-specific dosing algorithm for enhancing closed hydroponic efficiency and reducing carbon emissions. *Frontiers in Plant Science*, *14*, Article 1301490. https://doi.org/10.3389/fpls.2023.1301490

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In *Proceedings of the 2023 IEEE 9th World Forum on Internet of Things (WF-IoT)* (pp. 1–6). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Dizdar, H., Aydemir, B., & Vatan, C. (2022). Investigation of the effect of load rate on creep and hysteresis errors in strain gauge and piezoelectric force transducer. *Measurement: Sensors*, *22*, Article 100374. https://doi.org/10.1016/j.measen.2022.100374

Ďud’ák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. *IEEE Sensors Journal*, *23*(24), 31178–31195. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. *IEEE Transactions on Electromagnetic Compatibility*, *66*(5), 1515–1524. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. *Heliyon*, *10*(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In *2024 IEEE 22nd International Conference on Industrial Informatics (INDIN)* (pp. 1–6). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2026). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. *Fluid Phase Equilibria*, *600*, Article 114546. https://doi.org/10.1016/j.fluid.2025.114546

İkiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. *BIO Web of Conferences*, *85*, Article 01003. https://doi.org/10.1051/bioconf/20248501003

Kok, C. L., Ho, C. K., Dai, Y., Lee, T. K., Koh, Y. Y., & Chai, J. P. (2024). A novel and self-calibrating weighing sensor with intelligent peristaltic pump control for real-time closed-loop infusion monitoring in IoT-enabled sustainable medical devices. *Electronics*, *13*(9), Article 1724. https://doi.org/10.3390/electronics13091724

Liu, D., Liao, X., Ouyang, S., & Li, C. (2022). Combined EEMD with a novel flexible wavelet threshold function for weighing signal denoising approach. *Journal of Sensors*, *2022*, Article 5314532. https://doi.org/10.1155/2022/5314532

Liu, Q. A., & McAuley, K. B. (2025). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. *The Canadian Journal of Chemical Engineering*, *103*(1), 323–338. https://doi.org/10.1002/cjce.25386

Muche, G., Tagele, A., Belay Abera, B., & Mulugeta, A. (2025). Influence of foliar-applied calcium concentrations on growth, yield, and quality of tomato (*Solanum lycopersicum* L.) varieties in Fogera District, Northwest Ethiopia. *International Journal of Agronomy*, *2025*(1), Article 6407796. https://doi.org/10.1155/ioa/6407796

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. *Energies*, *16*(3), Article 1060. https://doi.org/10.3390/en16031060

Raiymbekov, Y., Abdurazova, P., & Nazarbek, U. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids as leaching agents. *Mining*, *4*(4), 766–776. https://doi.org/10.3390/mining4040043

Schiemer, R., Weggen, J. T., Schmitt, K. M., & Hubbuch, J. (2023). An adaptive soft-sensor for advanced real-time monitoring of an antibody-drug conjugation reaction. *Biotechnology and Bioengineering*, *120*(7), 1914–1928. https://doi.org/10.1002/bit.28428

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Texas Instruments. (2024). *ADS111x ultra-small, low-power, I2C-compatible, 860-SPS, 16-bit ADCs with internal reference, oscillator, and programmable comparator* (Literature No. SBAS444E). https://www.ti.com/lit/ds/symlink/ads1115.pdf

Tran, K. T. M., Pham, A. X., Nguyen, N. P., & Dang, P. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. *International Journal of Networked and Distributed Computing*, *12*(1), 131–143. https://doi.org/10.1007/s44227-024-00021-4

Varma N, M. K., Muppalla, K., Kim, J., Reddy Muli, V. K., & Reddy Pathakunta, L. (2025). Vibration suppression of load cell signal using digital filters. In *2025 7th International Symposium on Advanced Electrical and Communication Technologies (ISAECT)* (pp. 1–7). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. *Proceedings of the ACM on Management of Data*, *1*(2), 1–27. https://doi.org/10.1145/3589775

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. *Horticulturae*, *11*(8), Article 986. https://doi.org/10.3390/horticulturae11080986

Zhuang, S., Yang, W., Zhou, Y., Zou, Y., Liu, C., Zhang, L., Tong, M., & Ma, J. (2024). Temperature field analysis and compensation improvement of load cell. *Scientific Reports*, *14*(1), Article 26213. https://doi.org/10.1038/s41598-024-76688-0

