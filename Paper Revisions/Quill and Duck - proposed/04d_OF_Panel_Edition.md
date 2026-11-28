
**OPERATIONAL FEASIBILITY STUDY**

*Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement*


---

This document presents an executive summary of the operational feasibility study for **Eggsfert**, an IoT-based smart reactor designed to process waste chicken eggshells and cane vinegar into liquid calcium fertilizer with automated concentration measurement. Operational feasibility forms the cornerstone of deployment success, evaluating whether local barangay units can reliably operate and maintain the system within real-world constraints. Specifically, operational feasibility assesses: 

(1) **Staffing & Skill Requirements**, ensuring routine tasks require minimal operator time (\~1.5 hours per batch total) and rely on clear, non-technical HMI workflows without requiring chemistry expertise; (2) **Power & Environment Constraints**, defining 220 V AC continuous power as a mandatory requirement while enabling edge autonomy to tolerate intermittent connectivity; (3) **Consumable & Maintenance Logistics**, leveraging locally available commercial vinegar, donated eggshell waste, and a structured per-batch maintenance and sensor calibration routine; and (4) **Safety & Risk Interlocks**, integrating hardware/software safeguards (e.g., pH drain interlocks, inline filtering, thermal monitoring) to guarantee safe operation and product quality.

---

**Executive Summary**

- **System Specification & Edge Architecture:** Driven by an ESP32-S3-N16R8 controller with a 5.0-inch local touchscreen HMI and React Native mobile connectivity, the system is designed to process 134.2 g of dried shell in 4.0 L of 4.5% w/v cane vinegar over 24–29 hours per batch with full offline operational capability.
- **Role Division & Operational Training:** Operations will require 1.0 h operator time and 0.5 h feedstock collection. Barangay agricultural officers will manage loading, basic hardware maintenance, and two-point pH buffer calibration, while community gardeners will receive automated batch completion alerts and crop-specific dilution guidance via the mobile application.
- **Operating Environment & Hazard Mitigations:** Require continuous 220 V AC mains power and a sheltered indoor site. Key hazards are mitigated through embedded hardware/software mechanisms: recursive Kalman filtering against sensor noise, candidate pH interlocks (≥ 5.8 pH, with physical drain actuation compile-time disabled via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` pending `HD01-HD06`/`EV01-EV10` sign-off) against phytotoxic acid excess, 80-mesh stainless inline filters against valve clogging, and local telemetry buffering during network loss.
- **Maintenance & Regulatory Strategy:** Routine maintenance centers on per-batch pH/load cell calibration, filter cleaning, and periodic probe replacement (\~150 batches), with single solenoid replacement at Year 3. Regulatory compliance aligns with RA 9003 for waste feedstock diversion under DA-BAFS jurisdiction, maintaining product safety without triggering commercial fertilizer registration requirements during pilot deployment.

**The operational question**

Can a barangay actually run this — with the staff it has, the power and connectivity it has, and the training a volunteer operator can absorb? The answer rests on two design choices: the reactor evaluates candidate completion locally on-device under a deterministic seven-state monitoring FSM (gating any future drain actuation behind hardware and safety sign-off), and it can be operated entirely from a touchscreen on the machine with no network at all.



**1.  System in one table**

| **Attribute** | **Specification** |
| --- | --- |
| **Inputs** | Primary baseline: waste chicken eggshell (white or brown, ~95% CaCO₃ design baseline vs. ~94% in Kalaycı et al., 2025) and 4.5% w/v cane vinegar. Supplementary `EV09`-gated profiles: clean quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos*) eggshells; salted (*itlog na maalat*), pidan, and *balut* duck shells are strictly rejected at intake. |
| **Batch** | 134.2 g dried shell into 4.0 L vinegar in a 5.0 L vessel; ~24–29 hours chicken baseline (conditional rescaled sensitivity: ~7.3 h quail; ~63–89 h clean duck, which increases continuous mains-power exposure and requires extended creep/evaporation verification prior to enabling) |
| **Output** | Liquid calcium acetate at 12.76 g Ca/L, 51.06 g Ca per batch, with a stated concentration and dilution ratio |
| **Controller** | ESP32-S3-N16R8 integrated controller-and-display board (ESP32-S3 class) |
| **Local interface** | On-Device HMI on the board’s own 5.0-inch panel — full operation with no network |
| **Remote interface** | One React Native mobile application: analytics for officers, notifications and dosing for gardeners |
| **Attendance required** | 1.0 h operator time per batch, plus 0.5 h feedstock collection and preparation |
| **Units deployed in this study** | **One.** The six-unit configuration in the economic analyses is illustrative only |

**2.  Who operates it, and what they must learn**

| **Role** | **Responsibilities** | **Training** |
| --- | --- | --- |
| **Barangay agricultural officer / site operator** | Feedstock loading, batch configuration, inspection, calibration prompts, filter cleaning | System login; On-Device HMI operation; basic hardware operation; safety; two-point pH buffer calibration and tare |
| **Community gardener** | Receives notification, collects and dilutes the output | Mobile application only: read the concentration, follow the crop-specific dilution ratio |
| **Barangay BESWMC and waste workers** | Feedstock collection under the deployed arrangement | Segregation and rinse-at-source protocol; three-day maximum residence before pickup |

**3.  Operating environment requirements**

| **Requirement** | **Specification** | **If unavailable** |
| --- | --- | --- |
| **Mains power** | Continuous 220 V AC for the duration of a batch | Hard requirement. No battery backup; a batch interrupted by power failure could not be reconstructed |
| **Network** | 2.4 GHz Wi-Fi with a stable local access point | Not required for a batch to complete. Telemetry buffers locally and reconciles on reconnection |
| **Siting** | Indoor, sheltered, ventilated, level bench away from foot traffic | Not weatherproofed; vibration on the bench corrupts individual readings |
| **Water and drainage** | Access for rinsing vessel, tubing and the inline filter | Post-batch routine cannot be completed |

**4.  Problem-to-solution mapping**

Each operational hazard will be answered by a specific mechanism, not by an instruction to be careful.

| **Problem** | **Solution** |
| --- | --- |
| Manual preparations have unknown concentration, risking crop burn | The soft sensor estimates concentration and the application computes a crop-specific dilution ratio with a conservative 15% agronomic safety margin, so a recommendation at the upper bound of estimation error is still more dilute than the crop tolerance limit |
| Sensor noise risks early or late termination | Sampling inhibited during crushing, 5-point median pre-filter, then a recursive Kalman filter; a shrinking-core model identifies the plateau. All on the device |
| Acid dosed in excess leaves residual free acid — the actual cause of leaf burn | Fail-closed monitoring FSM (`BOOT_SAFE` through `COMPLETE_RECORDED`) with physical actuation disabled by default (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`) pending hardware/evidence gates (`HD01-HD06`, `EV01-EV10`); historical candidate pH ≥ 5.8 interlock retained as a non-relaxed target requiring operator/lab verification before dispensing |
| Shell fragments obstruct the drain valve | 80-mesh (177 µm) inline stainless filter upstream of the valve and a 15° conical sump; filter inspected and rinsed in the post-batch routine (additional fine-particle and membrane inspection required if quail or duck profiles are later enabled) |
| High ambient temperature shifts rate and accelerates evaporation | Continuous temperature logging, Arrhenius rate correction, evaporation baseline subtraction, and candidate thermal drain inhibit above 45 °C. No thermal actuation exists, so the response is to warn, widen uncertainty, and hold for operator review |
| Intermittent connectivity in community gardens | Edge autonomy: batches complete offline, telemetry stored locally and reconciled by an acknowledge-before-delete protocol that cannot duplicate or lose records |
| Sensor calibration drift across batches | Mandatory calibration prompts in the On-Device HMI; two-point pH buffer calibration at 4.0 and 7.0 and tare-weight procedure. Fratz-Berilla et al. (2024) document accuracy loss with batch age |


**5.  Maintenance and calibration schedule**

| **Item** | **Interval** | **Action** |
| --- | --- | --- |
| **pH probe** | Every batch / as prompted | Two-point buffer calibration at pH 4.0 and 7.0; rinse and store wet |
| **pH probe replacement** | \~150 batches | Amortised at ₱11.21 per batch in the cost model |
| **Load cell** | Every batch | Tare and known-mass verification at start and end |
| **Inline sediment filter** | Every batch | Inspect, remove, rinse, refit |
| **Vessel and tubing** | Every batch | Rinse; inspect tubing for hardening or discolouration |
| **Solenoid valve** | Year 3 | Scheduled replacement, ₱420.00 in the five-year cost of ownership |
| **Metrological calibration** | Once, before the batch programme | pH meter and weighing calibration under line A2, ₱2,342.00 |

**6.  Operational risk assessment**


*Figure 1. Process and measurement risk register. Every item carries a named mitigation; the full operational risk table, including personnel and procurement risks, is in Section 5 of the full study.*


**7.  Regulatory and compliance position**

·   RA 9003, the Ecological Solid Waste Management Act, and MMDA Regulation 99-004 provide the compliance basis for the feedstock arrangement. Segregation compliance is a prerequisite for Metro Manila business permit renewal, which is what makes a non-monetary supplier incentive work.

·   Waste diversion is framed as statutory compliance, not as financial return. The full six-unit modelled configuration would divert 19.32 kg per year — worth roughly ₱7.73/yr at a ₱400/tonne tipping fee (₱1.29/yr per unit), or at most ₱386.40/yr (₱64.40/yr per unit) even at an illustrative ₱20/kg upper-bound sensitivity. The study does not claim otherwise.

·   Jurisdiction over organic inputs sits with DA-BAFS rather than the FPA following RA 10068. Calcium acetate is not an authorised input under international organic standards, and the study therefore claims only that the product is a waste-derived, locally produced liquid calcium input.

·   During the research phase the output will be consumed in the team’s own pot trial and is not distributed, so no registration question is triggered by this study.

**8.  Summary of findings**

| **Dimension** | **Assessment** |
| --- | --- |
| **Staffing** | **Feasible** — 1.5 h per batch, within an existing officer or volunteer role |
| **Skill requirement** | **Feasible** — six trainable procedures, none requiring chemistry background |
| **Power** | **Constraint** — continuous mains required; no battery backup is in scope |
| **Connectivity** | **Not a constraint** — batches complete offline by design |
| **Consumables** | **Feasible** — vinegar is a commodity; feedstock is donated waste |
| **Maintenance** | **Feasible** — per-batch routine plus one scheduled part replacement in five years |
| **Safety** | **Managed** — food-grade reagent at 4.5% w/v, two fail-safe interlocks, no mineral acid anywhere in the process |


**References (Primary Supporting Studies, 2021–2026)**

*Note: References below include primary 2021–2026 studies cited directly in this panel edition as well as supporting operational and instrumentation references from the corresponding full Operational Feasibility Study.*


Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In Proceedings of the 2023 IEEE World Forum on Internet of Things (WF-IoT). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Ďuďák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. IEEE Sensors Journal. https://doi.org/10.1109/jsen.2023.3328357

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. Heliyon, 10(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In Proceedings of the 2024 IEEE 22nd International Conference on Industrial Informatics (INDIN 2024). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2025). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. Fluid Phase Equilibria, 600, 114546. https://doi.org/10.1016/j.fluid.2025.114546

Ikiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. BIO Web of Conferences, 85, 01003. https://doi.org/10.1051/bioconf/20248501003

Janratchakool, W., Jansengrat, P., Boonmee, K., Sarasureeporn, W., Yoosooka, B., Rattanaloeadnusorn, S., Krohkaew, J., Thwe, Y., & Crisnapati, P. N. (2024). IoT-enabled bio-organic fertilizer monitoring for residual palm materials for sustainable agriculture. International Journal of Engineering Trends and Technology, 72(4), 67–73. https://doi.org/10.14445/22315381/ijett-v72i4p107

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. Scientific Reports, 15(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Prokudina, N. A., & Gabisov, A. S. (2024). Peculiarities of calcite interaction with carboxylic acids. Fine Chemical Engineering, 5(1). https://doi.org/10.37256/fce.5120244171

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. Alqalam Journal of Medical and Applied Sciences, 8(2), 576–580. https://doi.org/10.54361/ajmas.258207

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. Sustainability, 18(3), Article 1448. https://doi.org/10.3390/su18031448

Tran, K. T.-M., Pham, A. X., Nguyen, N. P., & Phuc, D. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. Discover Electronics. https://doi.org/10.1007/s44227-024-00021-4

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. Horticulturae, 11(8), Article 986. https://doi.org/10.3390/horticulturae11080986


