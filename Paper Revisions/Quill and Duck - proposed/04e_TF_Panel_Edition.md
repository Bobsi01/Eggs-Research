
**TECHNICAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*


---

This document presents an executive summary of the technical feasibility study for **Eggsfert**, an IoT-based smart reactor designed to process waste chicken eggshells and cane vinegar into liquid calcium fertilizer with automated concentration measurement. Technical feasibility forms the cornerstone of deployment success, evaluating whether embedded hardware and edge algorithms can reliably perform reaction tracking and automated processing within real-world constraints. Specifically, technical feasibility assesses: 

(1) **System Architecture & Edge Autonomy**, ensuring state estimation and deterministic 7-state monitoring FSM decisions operate reliably on local firmware without network dependency (with physical drain actuation compile-time disabled in monitoring mode pending `HD01-HD06`/`EV01-EV10` sign-off); (2) **Soft Sensing & Gravimetric Measurement**, compensating for evaporation loss, mechanical vibration, and load cell thermal drift to track reaction progress accurately; (3) **Thermal Correction & Candidate Safety Interlocks**, integrating kinetic rate adjustments and candidate pH/temperature safety gates (pH ≥ 5.8 floor, T < 45 °C ceiling) to prevent premature dispensing or phytotoxic acid excess; and (4) **Offline Resilience & Dilution Safety**, employing transactional block telemetry buffering and conservative 15% dilution margins to guarantee agronomic safety and reliable data recovery.

---

**Executive Summary**

- **System Specification & Edge Architecture:** Driven by an ESP32-S3-N16R8 controller with a 5.0-inch local touchscreen HMI and React Native mobile connectivity, the system is designed to process 134.2 g of dried shell in 4.0 L of 4.5% w/v cane vinegar over 24–29 hours per batch with full offline operational capability.
- **State Estimation & Noise Rejection:** A two-state Kalman filter processes mass loss using a constant-velocity transition model and a median-filtered HX711 load cell signal. Vibration handling decouples motor actuation during sampling, while dynamic evaporation subtraction protects against signal inflation.
- **Operating Environment & Hazard Mitigations:** Requires continuous 220 V AC mains power and a sheltered indoor site. Key hazards are mitigated through embedded hardware/software mechanisms: recursive Kalman filtering against sensor noise, candidate pH interlocks (≥ 5.8 pH, with physical drain actuation compile-time disabled via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` pending `HD01-HD06`/`EV01-EV10` sign-off) against phytotoxic acid excess, 80-mesh stainless inline filters against valve clogging, and local telemetry buffering during network loss.
- **Agronomic Safety & Validation:** Concentration outputs incorporate an intentional 15% safety margin in the dilution engine to prevent leaf scorch. Performance targets specify ≤ 10% MAPE against EDTA titration over 30 paired test batches alongside offline transactional telemetry recovery via local MicroSD storage.

**The technical claim, in one sentence**

A tabletop reactor tracks its own reaction by mass loss, converts that into an advisory calcium concentration estimate, evaluates candidate completion locally under a deterministic 7-state monitoring FSM, and gates any future drain actuation behind fail-closed safety interlocks (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` until `HD01-HD06`/`EV01-EV10` closure) — with every monitoring decision taken in firmware on the device, whether or not the network is available.



**1.  System architecture**


*Figure 1. Four-tier architecture. Note the allocation of the endpoint decision to the Physical Layer; the Cloud Application Layer performs persistence and analytics and does not determine when a batch ends. Full study, Sections 1 and 2.*

**2.  How the soft sensor works, and the three things that could break it**

The measurement chain is designed around its own failure modes rather than assuming a clean signal.

| **Threat to the estimate** | **Why it matters** | **What the design does** |
| --- | --- | --- |
| **Evaporation counted as CO₂** | Vinegar is largely water; over a 24–29 h batch evaporation is tens of grams. Counted as CO₂ it would inflate the concentration estimate and defeat the whole claim. | A blank run establishes an evaporation rate referenced to measured temperature. Its integral over elapsed time is subtracted at every step: Δm_CO2(k) = Δm_total(k) − ∫₀ᵏ r_evap(T(τ)) dτ. The residual is reported as the dominant error term, not absorbed. |
| **Crusher vibration** | The 12 V worm-gear motor is on the same chassis as the cantilever load cell; vibration rails the 24-bit converter. | Sampling is inhibited while the motor is energised and resumes 5 s after de-energisation. The stand is mechanically decoupled and grommet-isolated. A 5-point median filter precedes the estimator (Varma et al., 2025; Burman et al., 2024). |
| **Load cell drift and creep** | Held under 4–5 kg for 24–29 hours, a single-point aluminium cell drifts and relaxes. | Thermal compensation from the DS18B20 reading, after Jadhav et al. (2025), who measure up to 2.5% drift over 20 °C and 1.2% hysteresis, reduced below 0.5% once corrected. Tare and known-mass check at both ends of every batch; creep characterised over a continuous 30 h run at commissioning. |


**3.  The state estimator, specified**

The filter is stated as mathematics, not as a concept.

| **Element** | **Specification** |
| --- | --- |
| **State vector** | x = [cumulative corrected mass loss, instantaneous reaction rate]ᵀ |
| **Transition model** | x_k = F x_(k−1) + w_k, F the constant-velocity matrix with the sample interval dt off-diagonal |
| **Measurement model** | z_k = H x_k + v_k, with H = [1, 0] — only mass is observed |
| **Control matrix** | B is null. Dosing and crushing are commanded by the state machine, not fed to the estimator |
| **Measurement noise R** | ≈ 0.04 g², design target based on static variance of the load cell and HX711 at the operating load (σ ≈ 0.2 g, consistent with the 0.5 g resolution requirement) |
| **Process noise Q** | diag(10⁻⁴, 10⁻⁵) — design target values expressing that reaction rate decays smoothly rather than jumping |
| **Tuning method** | Initialise from instrument variance, then fit on the commissioning runs against titrated endpoints. Liu and McAuley (2024) report 3–52% improvement from systematic Q/R tuning over manual selection; Schiemer et al. (2023) report up to 23% from time-variant covariances in a kinetic-model soft sensor |
| **Discontinuities** | Commanded mass steps re-base the reference and re-initialise with inflated covariance. Uncommanded impulses are rejected by the median stage; residual outliers beyond a several-sigma gate are excluded from the update. Handled outside the filter deliberately — a filter tuned to absorb real steps would be too sluggish to track the kinetic decay |


**4.  Thermal behaviour, deterministic monitoring FSM, and candidate safety interlocks**

The system has no thermal actuation, so it warns, widens stated uncertainty, and holds for review rather than pretending to correct. In the audited Server (`algorithm_math.py`) and IoT (`EggsFertAlgorithm`) implementations, control executes as a strict 7-state deterministic monitoring FSM (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`) with compile-time physical actuation disabled (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`; all automatic pump, crusher, and drain requests literally `false`) until hardware and evidence release gates (`HD01-HD06`, `EV01-EV10`) are independently closed. The thresholds below are retained as historical candidate design gates for test design and safety review — not installed automation defaults — and must never be relaxed without empirical validation.

| **Condition** | **Candidate threshold** | **Required behavior** |
| --- | --- | --- |
| **Kinetic rate correction** | continuous | k(T) = A·exp(−Ea/RT), Ea treated as sensitivity input (initialised at 42 kJ/mol after Prokudina and Gabisov, 2024); A fitted at commissioning |
| **Thermal warning and hold** | T ≥ 45 °C (40 °C rearm candidate) | Acetic acid volatilisation becomes material and the evaporation baseline is no longer valid; batch transitions to `HOLD_REVIEW` / operator alert |
| **pH candidate safety gate** | pH < 5.8 | Mass-loss plateau with low pH indicates potential excess free acid. Note: ideal buffer arithmetic on the `134.2 g` baseline (`17.66%` excess acid) yields illustrative `pH ~ 5.51`, which neither proves `pH ≥ 5.8` is reached without excess shell nor justifies lowering the safety gate prior to empirical activity and crop validation |
| **Candidate completion review** | Stable rate window AND valid pH window AND T < 45 °C | Enters `CANDIDATE_REVIEW` for operator/laboratory review (`COMPLETE_RECORDED` is an administrative disposition; no autonomous valve actuation in monitoring mode) |

*A fully reacted calcium acetate solution is near neutral — the British Pharmacopoeia Commission (2025) specifies pH 7.2 to 8.2 for a 10% w/v solution — so pH 5.8 is retained as a conservative candidate floor. Residual free acid is the mechanism by which manual preparations burn foliage, which makes this gate agronomic and not merely chemical.*

**4b.  Multi-species technical feasibility (quail and duck eggshells — Release Gate `EV09`)**

Cross-examination against `Eggs - Server` (`algorithm/research/12_supplementary_multi_species_avian_eggshell_kinetics.md`, `backend/app/algorithm_math.py`) and `Eggs - IoT` (`libraries/EggsFertAlgorithm/src/EggsFertCalculations.h`, `SingleNode/Blink/src/BlinkAlgorithmAdapter.h`, and `DualNode/Node1_Controller/src/BlinkAlgorithmAdapter.h`) confirms that both engines already provide species-agnostic binary64 stoichiometry (`BatchRecipe`) plus conditional `flake_edges`, `species_scaling`, and `salt_dilution` primitives. Extending EggsFert to clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells is therefore **architecturally and stoichiometrically feasible**, but **empirically gated under `EV09`** due to four verified physical constraints:

- **Breed-dependent carbonate purity and mixed carbonates:** Recent poultry studies document substantial variation in duck eggshell ultrastructure, organic matrix, calcium deposition, and strength across species, age, and shell color (Kalbarczyk et al., 2022; Zhang et al., 2022; Fu et al., 2023; Wang et al., 2025; corroborated by earlier breed-range assays reporting 75% to 91% CaCO₃ in duck shells by Ajayan et al., 2020), while quail shells vary by genotype/color (Nowaczewski et al., 2025; Kalaycı et al., 2025). Fixed `134.2 g` charges yield `40.30–50.51 g Ca` instead of `51.05 g Ca`, and `MgCO3` evolution releases `CO2` without calcium, invalidating a universal `Ca/CO2` conversion factor.
- **Conditional kinetic scaling and extended load-cell creep:** Square-flake edge area (`2L/(w+2L)`) is non-negligible across all three species (`12.02%` quail, `15.46%` chicken, `19.19%` duck). Uncalibrated absolute slab diffusion yields `0.41 h` (quail), `1.47 h` (chicken), and `5.01 h` (duck); rescaling from an assumed `26 h` chicken baseline yields conditional hypotheses of `~7.29 h` (quail), `~63.05 h` (washed duck), and `~88.66 h` (raw duck, retarded by thicker shell ultrastructure and the outer cuticle barrier characterized in Kulshreshtha et al., 2021 and Mahato et al., 2024, and corroborated by earlier Anseriform lipophilic cuticle studies by Wellman-Labadie et al., 2008, 2010). Duck cycles running 2.4×–3.4× longer exceed the `30 h` load-cell creep characterization and require dedicated `EV03`/`EV06` commissioning.
- **Strict salted/balut contamination gate:** Philippine salted duck eggs (*itlog na maalat*, `1.03%` NaCl in edible egg per Mopera et al., 2021; NaCl shell diffusion and pickling mechanisms reviewed in Li et al., 2022, Wongnen et al., 2023, and Wang et al., 2024, corroborated by earlier microstructure work in Kaewmanee et al., 2009) and tissue-contaminated *balut* shells introduce uncalibrated salinity (`501.58 mg Na/L` and `773.42 mg Cl/L` in stock at `3%` assumed shell NaCl on `170 g` feed; diluted via `(C + R * C_water) / (1 + R)`). Rinse EC cannot verify `NaCl` identity or removal; contaminated streams remain strictly excluded.
- **Hardware topology reconciliation:** `Eggs - IoT` currently contains both the legacy SingleNode 5.0-inch Sunton baseline (costed in `04b` line A1) and an active DualNode ESP32-S3-N16R8 split architecture (`Node 1` Controller with `PH-4502C` native ADC, `PwmAgitator` GPIO14, ultrasonic `LevelSensor` GPIO1/2, and `EstopInput` GPIO8 + `Node 2` 4-inch ST7796S SPI HMI Gateway with `NimBLE` BLE). `ADS1115` and `PCF8574` remain proposed upgrades (`HD01`/`HD06`), and no motor-current stall sensor exists to support automated species-specific crushing currents.

**5.  Offline resilience**

**Recovery is transactional, so an interruption part-way through reconnection can neither duplicate nor lose a record.**

·    Telemetry is written to MicroSD in fixed blocks of fifty records, each tagged with the batch identifier and a monotonically increasing sequence index.

·    On restoration the controller posts blocks sequentially to the backend synchronisation endpoint.

·    A local block is marked synchronised and eligible for deletion only after the backend acknowledges that block identifier — so recovery resumes at the first unacknowledged block.

·    Late arrival is an expected ingestion case at the database layer, not an exception (Wang et al., 2023).

·    MQTT carries live telemetry, measured by Tran et al. (2024) at roughly 93× the throughput of HTTP on a constrained link; HTTP REST carries bulk sync and all API traffic.

**6.  Agronomic safety in the dilution engine**

**A 10% estimation error must not become an over-concentrated spray, so the margin runs in the safe direction by construction.**

The displayed parts-of-water ratio is computed from the background-water-aware mass balance D = (C_s − C_water) / (C_target,crop − C_water), R = D − 1 using conservative stock concentration C_s = C_estimated × 1.15; when background dilution-water calcium C_water is negligible, this reduces to R = (C_estimated × 1.15 / C_target,crop) − 1. Inflating the assumed concentration produces a more dilute recommendation, so at the upper bound of soft-sensor error the applied spray is still weaker than the crop tolerance limit rather than stronger. The target is read from a crop tolerance table, because tolerance is crop and even cultivar specific.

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
| **3. Prediction and endpoint gating** | Completion time target within 15% of observed once kinetic parameters are identified; deterministic 7-state FSM enters `CANDIDATE_REVIEW` with physical drain gated behind `HD01-HD06`/`EV01-EV10` sign-off (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` in monitoring mode) |
| **4. Accuracy against titration** | **≤ 10% MAPE** against EDTA titration over 30 paired batches, triplicate, with limits of agreement inside a pre-declared margin |
| **5. Comparison to manual method** | Demonstrated reduction in batch-to-batch concentration variance |
| **6. Interfaces** | On-Device HMI operational without network; single mobile application serving both user roles |
| **7. Agronomic evidence** | Replicated pot trial against untreated control and a commercial calcium product, with the dataset published |

*Context for criterion 4: Gang et al. (2023), estimating calcium in recirculated nutrient solution from an ion-selective electrode array against a laboratory reference, report RMSE 6.1 mg/L and average relative error 10.6 ± 8.0%. A ≤ 10% MAPE target is therefore comparable to published performance for this class of task rather than optimistic.*

**References (Primary Supporting Studies, 2021–2026)**

*Note: References below include primary 2021–2026 studies cited directly in this panel edition as well as supporting technical references from the corresponding full Technical Feasibility Study.*


Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In Ullmann’s Encyclopedia of Industrial Chemistry. Wiley-VCH. https://doi.org/10.1002/14356007.e19_e01.pub2

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In British Pharmacopoeia 2025. Medicines and Healthcare products Regulatory Agency.

Burman, A., Solé-Casals, J., & Lew, S. E. (2024). Robust and memory-less median estimation for real-time spike detection. PLOS ONE, 19(11), Article e0308125. https://doi.org/10.1371/journal.pone.0308125

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In Proceedings of the 2023 IEEE World Forum on Internet of Things (WF-IoT). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Ďuďák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. IEEE Sensors Journal. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. IEEE Transactions on Electromagnetic Compatibility. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. Heliyon, 10(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Fu, K., Zheng, D., Xiao, Z., Chen, Y., Wang, L., Lian, S., Li, A., & Wu, X. (2023). Correlations between organic matrix and eggshell properties of 3 kinds of eggshells in Muscovy duck (Cairina moschata). Poultry Science, 102(9), Article 102836. https://doi.org/10.1016/j.psj.2023.102836

Gang, M.-S., Kim, D.-W., Kim, J., Kim, H.-J., Cho, W.-J., & Jung, D.-H. (2023). Decision-tree-based ion-specific dosing algorithm for enhancing closed hydroponic efficiency and reducing carbon emissions. Frontiers in Plant Science, 14, Article 1301490. https://doi.org/10.3389/fpls.2023.1301490

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In Proceedings of the 2024 IEEE 22nd International Conference on Industrial Informatics (INDIN 2024). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2025). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. Fluid Phase Equilibria, 600, 114546. https://doi.org/10.1016/j.fluid.2025.114546

Ikiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. BIO Web of Conferences, 85, 01003. https://doi.org/10.1051/bioconf/20248501003

Jadhav, A. M., Ranpise, P., Jadhav, O., & Gupta, S. (2025). Quantitative assessment and compensation of temperature-induced errors in load cell measurements using thermal drift and hysteresis analysis. Journal of Scientific Research and Reports, 31(8). https://doi.org/10.9734/jsrr/2025/v31i83452

Janratchakool, W., Jansengrat, P., Boonmee, K., Sarasureeporn, W., Yoosooka, B., Rattanaloeadnusorn, S., Krohkaew, J., Thwe, Y., & Crisnapati, P. N. (2024). IoT-enabled bio-organic fertilizer monitoring for residual palm materials for sustainable agriculture. International Journal of Engineering Trends and Technology, 72(4), 67–73. https://doi.org/10.14445/22315381/ijett-v72i4p107

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. Scientific Reports, 15(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. Materials, 15(3), Article 934. https://doi.org/10.3390/ma15030934

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and Salmonella adherence in table eggs. Foods, 10(11), Article 2559. https://doi.org/10.3390/foods10112559

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. Foods, 11(19), Article 2949. https://doi.org/10.3390/foods11192949

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. Journal of Physics: Conference Series, 2849(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Liu, Q. A., & McAuley, K. B. (2024). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. The Canadian Journal of Chemical Engineering. https://doi.org/10.1002/cjce.25386

Mahato, P. L., Weatherby, T., Ewell, K., Jha, R., & Mishra, B. (2024). Scanning electron microscope-based evaluation of eggshell quality. Poultry Science, 103(3), Article 103428. https://doi.org/10.1016/j.psj.2024.103428

Mopera, L. E., Saludo, P. M., Flores, F. P., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (Anas platyrhynchos L.) eggs. Food Research, 5(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Muche, G., Tagele, A., Abera, B. B., & Mulugeta, A. (2025). Influence of foliar-applied calcium concentrations on growth, yield, and quality of tomato (Solanum lycopersicum L.) varieties in Fogera District, Northwest Ethiopia. International Journal of Agronomy, 2025, Article 6407796. https://doi.org/10.1155/ioa/6407796

Nowaczewski, S., Grzegrzółka, B., Gruszczyńska, J., Szablewski, T., Stuper-Szablewska, K., Cegielska-Radziejewska, R., Tomczyk, Ł., Biadała, A., Lewko, L., Szulc, K., Kaczmarek, S., Racewicz, P., Jarosz, Ł., & Hejdysz, M. (2025). Physical and biochemical characteristics of Japanese quail (Coturnix japonica) eggs based on shell color. Animal Science Papers and Reports, 43(2), 203–214. https://doi.org/10.2478/aspr-2025-0014

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. Energies, 16(3), Article 1060. https://doi.org/10.3390/en16031060

Prokudina, N. A., & Gabisov, A. S. (2024). Peculiarities of calcite interaction with carboxylic acids. Fine Chemical Engineering, 5(1). https://doi.org/10.37256/fce.5120244171

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. Alqalam Journal of Medical and Applied Sciences, 8(2), 576–580. https://doi.org/10.54361/ajmas.258207

Schiemer, R., Weggen, J. T., Schmitt, K. M., & Hubbuch, J. (2023). An adaptive soft-sensor for advanced real-time monitoring of an antibody-drug conjugation reaction. Biotechnology and Bioengineering, 120(7), 1914–1928. https://doi.org/10.1002/bit.28428

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. Sustainability, 18(3), Article 1448. https://doi.org/10.3390/su18031448

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In Proceedings of the 2023 International Conference on Future Technology for Intelligence Control (ICFTIC). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Tran, K. T.-M., Pham, A. X., Nguyen, N. P., & Phuc, D. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. Discover Electronics. https://doi.org/10.1007/s44227-024-00021-4

Varma, M. K. N., Muppalla, K., Kim, J., Muli, V. K. R., & Pathakunta, L. R. (2025). Vibration suppression of load cell signal using digital filters. In 2025 International Symposium on Advanced Electrical and Communication Technologies (ISAECT). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. Proceedings of the ACM on Management of Data, 1(2). https://doi.org/10.1145/3589775

Wang, L., Liu, H., Yu, S., Lu, M., Zhang, Y., Wang, S., & Hou, S. (2025). Transcriptome-based analysis reveals relationship between duck eggshell color and eggshell strength. BMC Genomics, 26(1), Article 410. https://doi.org/10.1186/s12864-025-11452-w

Wang, X., Zhang, J., Vidyarthi, S. K., Xu, M., Liu, Z., Zhang, C., & Xiao, H. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling technologies and value-added applications. Sustainable Food Technology, 2(5), 1409–1427. https://doi.org/10.1039/d4fb00129j

Wongnen, C., Panpipat, W., Saelee, N., Rawdkuen, S., Grossmann, L., & Chaijan, M. (2023). A novel approach for the production of mildly salted duck egg using ozonized brine salting. Foods, 12(11), Article 2261. https://doi.org/10.3390/foods12112261

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. Horticulturae, 11(8), Article 986. https://doi.org/10.3390/horticulturae11080986

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. Poultry Science, 101(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

**Other Supporting Studies (Pre-2021)**

Ajayan, N., Shahanamol, K. P., Arun, A. U., & Soman, S. (2020). Quantitative variation in calcium carbonate content in shell of different chicken and duck varieties. Advances in Zoology and Botany, 8(1), 1–5. https://doi.org/10.13189/azb.2020.080101

Kaewmanee, T., Benjakul, S., & Visessanguan, W. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of duck egg. Journal of the Science of Food and Agriculture, 89(4), 625–633. https://doi.org/10.1002/jsfa.3492

Wellman-Labadie, O., Lemaire, S., Mann, K., Picman, J., & Hincke, M. T. (2010). Antimicrobial activity of lipophilic avian eggshell surface extracts. Journal of Agricultural and Food Chemistry, 58(18), 10156–10161. https://doi.org/10.1021/jf101954g

Wellman-Labadie, O., Picman, J., & Hincke, M. T. (2008). Antimicrobial activity of the Anseriform outer eggshell and cuticle. Comparative Biochemistry and Physiology Part B: Biochemistry and Molecular Biology, 149(4), 640–649. https://doi.org/10.1016/j.cbpb.2008.01.001


