
**TECHNICAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*


---

This document presents an executive summary of the technical feasibility study for **Eggsfert**, an IoT-based smart reactor designed to process waste chicken eggshells and cane vinegar into liquid calcium fertilizer with automated concentration measurement. Technical feasibility forms the cornerstone of deployment success, evaluating whether embedded hardware and edge algorithms can reliably perform reaction tracking and automated processing within real-world constraints. Specifically, technical feasibility assesses: 

(1) **System Architecture & Edge Autonomy**, ensuring state estimation and drain actuation operate reliably on local firmware without network dependency; (2) **Soft Sensing & Gravimetric Measurement**, compensating for evaporation loss, mechanical vibration, and load cell thermal drift to track reaction progress accurately; (3) **Thermal Correction & Safety Interlocks**, integrating kinetic rate adjustments and pH/temperature safety checks (>5.8 pH floor, <45 °C limit) to prevent premature draining or phytotoxic acid excess; and (4) **Offline Resilience & Dilution Safety**, employing transactional block telemetry buffering and conservative 15% dilution margins to guarantee agronomic safety and reliable data recovery.

---

**Executive Summary**

- **System Specification & Edge Architecture:** Driven by a  ESP32-S3-N16R8 controller with a 5.0-inch local touchscreen HMI and React Native mobile connectivity, the system is designed to process 134.2 g of dried shell in 4.0 L of 4.5% w/v cane vinegar over 24–29 hours per batch with full offline operational capability.
- **State Estimation & Noise Rejection:** A two-state Kalman filter processes mass loss using a constant-velocity transition model and a median-filtered HX711 load cell signal. Vibration handling decouples motor actuation during sampling, while dynamic evaporation subtraction protects against signal inflation.
- **Operating Environment & Hazard Mitigations:** Requires continuous 220 V AC mains power and a sheltered indoor site. Key hazards are mitigated through embedded hardware/software mechanisms: recursive Kalman filtering against sensor noise, pH interlocks (>5.8 pH) against phytotoxic acid excess, 80-mesh stainless inline filters against valve clogging, and local telemetry buffering during network loss.
- **Agronomic Safety & Validation:** Concentration outputs incorporate an intentional 15% safety margin in the dilution engine to prevent leaf scorch. Performance targets specify ≤ 10% MAPE against EDTA titration over 30 paired test batches alongside offline transactional telemetry recovery via local MicroSD storage.

**The technical claim, in one sentence**

A tabletop reactor will track its own reaction by mass loss, convert that into a live calcium concentration estimate, predict its own completion time, and drain itself at equilibrium — with every one of those decisions taken in firmware on the device, so that the batch finishes correctly whether or not the network is available.



**1.  System architecture**


*Figure 1. Four-tier architecture. Note the allocation of the endpoint decision to the Physical Layer; the Cloud Application Layer performs persistence and analytics and does not determine when a batch ends. Full study, Sections 1 and 2.*

**2.  How the soft sensor works, and the three things that could break it**

The measurement chain is designed around its own failure modes rather than assuming a clean signal.

| **Threat to the estimate** | **Why it matters** | **What the design does** |
| --- | --- | --- |
| **Evaporation counted as CO₂** | Vinegar is largely water; over a 24–29 h batch evaporation is tens of grams. Counted as CO₂ it would inflate the concentration estimate and defeat the whole claim. | A blank run establishes an evaporation rate referenced to measured temperature. Its integral over elapsed time is subtracted at every step: Δm\_CO₂(k) = Δm\_total(k) − ∫₀ᵏ r\_evap(T(τ))dτ. The residual is reported as the dominant error term, not absorbed. |
| **Crusher vibration** | The 12 V worm-gear motor is on the same chassis as the cantilever load cell; vibration rails the 24-bit converter. | Sampling is inhibited while the motor is energised and resumes 5 s after de-energisation. The stand is mechanically decoupled and grommet-isolated. A 5-point median filter precedes the estimator (Varma et al., 2025; Burman et al., 2024). |
| **Load cell drift and creep** | Held under 4–5 kg for 24–29 hours, a single-point aluminium cell drifts and relaxes. | Thermal compensation from the DS18B20 reading, after Jadhav et al. (2025), who measure up to 2.5% drift over 20 °C and 1.2% hysteresis, reduced below 0.5% once corrected. Tare and known-mass check at both ends of every batch; creep characterised over a continuous 30 h run at commissioning. |


**3.  The state estimator, specified**

The filter is stated as mathematics, not as a concept.

| **Element** | **Specification** |
| --- | --- |
| **State vector** | x = \[cumulative corrected mass loss, instantaneous reaction rate\]ᵀ |
| **Transition model** | x\_k = F x\_(k−1) + w\_k, F the constant-velocity matrix with the sample interval dt off-diagonal |
| **Measurement model** | z\_k = H x\_k + v\_k, with H = \[1, 0\] — only mass is observed |
| **Control matrix** | B is null. Dosing and crushing are commanded by the state machine, not fed to the estimator |
| **Measurement noise R** | ≈ 0.04 g², design target based on static variance of the load cell and HX711 at the operating load (σ ≈ 0.2 g, consistent with the 0.5 g resolution requirement) |
| **Process noise Q** | diag(10⁻⁴, 10⁻⁵) — design target values expressing that reaction rate decays smoothly rather than jumping |
| **Tuning method** | Initialise from instrument variance, then fit on the commissioning runs against titrated endpoints. Liu and McAuley (2024) report 3–52% improvement from systematic Q/R tuning over manual selection; Schiemer et al. (2023) report up to 23% from time-variant covariances in a kinetic-model soft sensor |
| **Discontinuities** | Commanded mass steps re-base the reference and re-initialise with inflated covariance. Uncommanded impulses are rejected by the median stage; residual outliers beyond a several-sigma gate are excluded from the update. Handled outside the filter deliberately — a filter tuned to absorb real steps would be too sluggish to track the kinetic decay |


**4.  Thermal behaviour and the safety interlocks**

The system will have no thermal actuation, so it will warn, widen its stated uncertainty, and withhold the drain rather than pretending to correct.

| **Condition** | **Threshold** | **Action** |
| --- | --- | --- |
| **Kinetic rate correction** | continuous | k(T) = A·exp(−Ea/RT), Ea initialised at 42 kJ/mol after Prokudina and Gabisov (2024), A fitted at commissioning |
| **Thermal warning and drain inhibit** | T ≥ 45 °C | Acetic acid volatilisation becomes material and the evaporation baseline is no longer valid; batch is outside the validated envelope |
| **pH safety interlock** | pH < 5.8 | Mass-loss plateau with low pH means unreacted acid in excess, not a finished batch. Drain withheld, acid-excess warning raised, operator prompted to charge supplementary crushed shell |
| **Drain authorised** | d(Δm)/dt ≈ 0 AND pH ≥ 5.8 AND T < 45 °C | All three must hold. Both interlocks fail safe — the default is to retain the batch and alert |

*A fully reacted calcium acetate solution is near neutral — the British Pharmacopoeia (2025) specifies pH 7.2 to 8.2 for a 10% w/v solution — so pH 5.8 is a conservative floor. Residual free acid is the mechanism by which manual preparations burn foliage, which makes this interlock agronomic and not merely chemical.*

**5.  Offline resilience**

**Recovery is transactional, so an interruption part-way through reconnection can neither duplicate nor lose a record.**

·    Telemetry is written to MicroSD in fixed blocks of fifty records, each tagged with the batch identifier and a monotonically increasing sequence index.

·    On restoration the controller posts blocks sequentially to the backend synchronisation endpoint.

·    A local block is marked synchronised and eligible for deletion only after the backend acknowledges that block identifier — so recovery resumes at the first unacknowledged block.

·    Late arrival is an expected ingestion case at the database layer, not an exception (Wang et al., 2023).

·    MQTT carries live telemetry, measured by Tran et al. (2024) at roughly 93× the throughput of HTTP on a constrained link; HTTP REST carries bulk sync and all API traffic.

**6.  Agronomic safety in the dilution engine**

**A 10% estimation error must not become an over-concentrated spray, so the margin runs in the safe direction by construction.**

The displayed ratio will be computed as (C\_estimated × 1.15 ÷ C\_target,crop) − 1. Inflating the assumed concentration produces a more dilute recommendation, so at the upper bound of soft-sensor error the applied spray is still weaker than the crop tolerance limit rather than stronger. The target is read from a crop tolerance table, because tolerance is crop and even cultivar specific.

| **Crop group** | **Published working range** | **Source** |
| --- | --- | --- |
| **Tomato and other Solanaceae** | 3–6 g/L CaCl₂ foliar; efficiency reverses by 9 g/L | Wu et al. (2025) |
| **Tomato, field-tested concentrations** | 0.3%, 0.6%, 0.9% w/v CaCl₂ | Muche et al. (2025) |
| **Leafy greens (Romaine lettuce)** | 200–800 ppm CaO; one cultivar harmed above that | Ikiz et al. (2024) |

*No published source prescribes a standard safety factor for foliar fertilizer rate recommendations. The 15% margin is therefore presented as a design decision of this project, justified by the dose-response evidence above, and stated explicitly so that a reviewer can judge it. It will be revised if the Objective 7 pot trial indicates a different bound.*




**7.  Technical risk register**


*Figure 2. Process and measurement risks. Every item carries a named mitigation in Section 2 of the full study; none is left as an acknowledged-but-unaddressed exposure.*

**8.  Acceptance criteria**

| **Objective** | **Acceptance criterion** |
| --- | --- |
| **1. Instrumented telemetry** | Mass resolution 0.5 g or better; uninterrupted logging across a full batch |
| **2. Live concentration estimate** | An estimate in g Ca/L available from the first ten minutes of reaction onward |
| **3. Prediction and auto-drain** | Completion time predicted within 15% of observed; drain actuated at equilibrium without attendance |
| **4. Accuracy against titration** | **≤ 10% MAPE** against EDTA titration over 30 paired batches, triplicate, with limits of agreement inside a pre-declared margin |
| **5. Comparison to manual method** | Demonstrated reduction in batch-to-batch concentration variance |
| **6. Interfaces** | On-Device HMI operational without network; single mobile application serving both user roles |
| **7. Agronomic evidence** | Replicated pot trial against untreated control and a commercial calcium product, with the dataset published |

*Context for criterion 4: Gang et al. (2023), estimating calcium in recirculated nutrient solution from an ion-selective electrode array against a laboratory reference, report RMSE 6.1 mg/L and average relative error 10.6 ± 8.0%. A ≤ 10% MAPE target is therefore comparable to published performance for this class of task rather than optimistic.*

**References**


Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In Ullmann’s Encyclopedia of Industrial Chemistry. Wiley-VCH. https://doi.org/10.1002/14356007.e19\_e01.pub2

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In British Pharmacopoeia 2025. Medicines and Healthcare products Regulatory Agency.

Burman, A., Solé-Casals, J., & Lew, S. E. (2024). Robust and memory-less median estimation for real-time spike detection. PLOS ONE, 19(11), Article e0308125. https://doi.org/10.1371/journal.pone.0308125

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In Proceedings of the 2023 IEEE World Forum on Internet of Things (WF-IoT). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Ďuďák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. IEEE Sensors Journal. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. IEEE Transactions on Electromagnetic Compatibility. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. Heliyon, 10(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Gang, M.-S., Kim, D.-W., Kim, J., Kim, H.-J., Cho, W.-J., & Jung, D.-H. (2023). Decision-tree-based ion-specific dosing algorithm for enhancing closed hydroponic efficiency and reducing carbon emissions. Frontiers in Plant Science, 14, Article 1301490. https://doi.org/10.3389/fpls.2023.1301490

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In Proceedings of the 2024 IEEE 22nd International Conference on Industrial Informatics (INDIN 2024). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2025). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. Fluid Phase Equilibria, 600, 114546. https://doi.org/10.1016/j.fluid.2025.114546

Ikiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. BIO Web of Conferences, 85, 01003. https://doi.org/10.1051/bioconf/20248501003

Jadhav, A. M., Ranpise, P., Jadhav, O., & Gupta, S. (2025). Quantitative assessment and compensation of temperature-induced errors in load cell measurements using thermal drift and hysteresis analysis. Journal of Scientific Research and Reports, 31(8). https://doi.org/10.9734/jsrr/2025/v31i83452

Janratchakool, W., Jansengrat, P., Boonmee, K., Sarasureeporn, W., Yoosooka, B., Rattanaloeadnusorn, S., Krohkaew, J., Thwe, Y., & Crisnapati, P. N. (2024). IoT-enabled bio-organic fertilizer monitoring for residual palm materials for sustainable agriculture. International Journal of Engineering Trends and Technology, 72(4), 67–73. https://doi.org/10.14445/22315381/ijett-v72i4p107

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. Scientific Reports, 15, Article 87786-y. https://doi.org/10.1038/s41598-025-87786-y

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. Journal of Physics: Conference Series, 2849(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Liu, Q. A., & McAuley, K. B. (2024). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. The Canadian Journal of Chemical Engineering. https://doi.org/10.1002/cjce.25386

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. Energies, 16(3), Article 1060. https://doi.org/10.3390/en16031060

Prokudina, N. A., & Gabisov, A. S. (2024). Peculiarities of calcite interaction with carboxylic acids. Fine Chemical Engineering, 5(1). https://doi.org/10.37256/fce.5120244171

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. Alqalam Journal of Medical and Applied Sciences, 8(2), 576–580. https://doi.org/10.54361/ajmas.258207

Schiemer, R., Weggen, J. T., Schmitt, K. M., & Hubbuch, J. (2023). An adaptive soft-sensor for advanced real-time monitoring of an antibody-drug conjugation reaction. Biotechnology and Bioengineering, 120(7), 1914–1928. https://doi.org/10.1002/bit.28428

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. Sustainability, 18(3), Article 1448. https://doi.org/10.3390/su18031448

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In Proceedings of the 2023 International Conference on Future Technology for Intelligence Control (ICFTIC). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Tran, K. T.-M., Pham, A. X., Nguyen, N. P., & Phuc, D. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. Discover Electronics. https://doi.org/10.1007/s44227-024-00021-4

Varma, M. K. N., Muppalla, K., Kim, J., Muli, V. K. R., & Pathakunta, L. R. (2025). Vibration suppression of load cell signal using digital filters. In 2025 International Symposium on Advanced Electrical and Communication Technologies (ISAECT). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. Proceedings of the ACM on Management of Data, 1(2). https://doi.org/10.1145/3589775

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. Horticulturae, 11(8), Article 986. https://doi.org/10.3390/horticulturae11080986


