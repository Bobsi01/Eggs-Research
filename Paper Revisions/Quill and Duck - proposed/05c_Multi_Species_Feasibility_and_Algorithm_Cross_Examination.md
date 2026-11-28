# MULTI-SPECIES AVIAN EGGSHELL FEASIBILITY VERIFICATION AND SERVER/IOT ALGORITHM CROSS-EXAMINATION

**Document Date:** November 28, 2026  
**Scope:** Scientific verification, independent recomputation, peer-reviewed literature audit, Two-Ledger economic sensitivity, and cross-examination of quail (*Coturnix japonica*) and duck (*Anas platyrhynchos* / *Cairina moschata*) eggshell feedstock support against the audited EggsFert algorithm in `Eggs - Server` and `Eggs - IoT`.  
**Evidence Boundary:** This document reports mathematical derivations, Crossref-verified literature comparators, independent numerical checks, and software/firmware cross-examination. No laboratory EDTA titrations, physical reactor runs, hardware actuations, or agronomic pot trials were performed during this audit.

---

## 1. Executive Feasibility Verdict

**Overall Verdict: CONDITIONALLY FEASIBLE AT THE ARCHITECTURAL AND STOICHIOMETRIC LEVEL; EMPIRICAL DEPLOYMENT REMAINS GATED UNDER RELEASE GATE `EV09` AND CONSTRAINED BY LEDGER 1 RESEARCH BUDGET HEADROOM.**

1. **Algorithmic and Software Readiness (`Eggs - Server` and `Eggs - IoT`): READY AT PRIMITIVE LEVEL, GATED AT OPERATIONAL LEVEL.**  
   Both `Eggs - Server` (`backend/app/algorithm_math.py`, `docs/ALGORITHM_ENGINE.md`) and `Eggs - IoT` (`libraries/EggsFertAlgorithm/src/EggsFertCalculations.h`, `SingleNode/Blink/src/BlinkAlgorithmAdapter.h`) implement identical binary64 conditional operations (`stoichiometry`, `conversion`, `flake_edges`, `species_scaling`, `salt_dilution`, `edta`, `inventory`, `dilution`) and an identical 7-state deterministic monitoring FSM (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`) with physical actuation compile-time disabled (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`). The `BatchRecipe` interface is already species-agnostic (`shell_g`, `carbonate_fraction`, `acid_g_l`, `acid_volume_l`). However, both repositories explicitly withhold calibrated quail and duck operational presets under **Release Gate `EV09`** until lot-specific composition, kinetic/creep behavior, and contamination controls are empirically validated.

2. **Chemistry and Process Feasibility: FEASIBLE FOR CLEAN, UNSALTED SHELLS; BLOCKED FOR SALTED OR TISSUE-CONTAMINATED DUCK STREAMS.**  
   Clean quail (*Coturnix japonica*) and clean unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells are predominantly calcite (`CaCO3`, per avian biomineralization reviews by Gautron et al., 2021 and comparative poultry shell synthesis across quail, hen, and duck by Kalbarczyk et al., 2022) and follow the same stoichiometry with `4.5% w/v` Philippine cane vinegar (`2.997402 mol CH3COOH` per `4.0 L` batch). Menglieva et al. (2024) already confirmed calcium acetate synthesis from quail eggshells in 10% acetic acid (`76%` isolated yield). Three physical constraints govern feasibility:
   - **Breed-dependent purity and structural variance:** Recent `2021–2025` duck and multi-species studies document significant variation in eggshell ultrastructure, organic matrix, calcium deposition, and mechanical strength across laying duck age, color, and species (*Anas platyrhynchos* and *Cairina moschata*: Zhang et al., 2022; Fu et al., 2023; Wang et al., 2025; Kalbarczyk et al., 2022), alongside ~`94%` baseline shell characterization by Kalaycı et al. (2025) and color-dependent Japanese quail shell variation by Nowaczewski et al. (2025) — corroborated by earlier breed-range assays reporting `75%` (Patha Tharavu) to `91%` (Plain duck) CaCO3 (Ajayan et al., 2020, other supporting study). Fixed `134.2 g` charges therefore yield `40.30-48.90 g Ca` instead of `51.05 g Ca` unless mass-adjusted (e.g., `140.1 g` — `140.099 g` exact — at `91%` purity), and `MgCO3` evolution breaks a universal `Ca/CO2` mass ratio.
   - **Extended duck kinetics and load-cell creep:** Uncalibrated absolute slab diffusion (`1.47 h` chicken, `0.41 h` quail, `5.01 h` duck) fails to reproduce `26/12/54 h` durations. Relative rescaling from an assumed `26 h` chicken baseline gives conditional hypotheses of `7.29 h` (quail), `63.05 h` (washed duck), and `88.66 h` (raw duck, retarded by thick shell ultrastructure and the outer cuticle barrier documented in Kulshreshtha et al., 2021 and Mahato et al., 2024, and corroborated by earlier Anseriform lipophilic cuticle studies by Wellman-Labadie et al., 2008, 2010). Duck cycles running 2.4x to 3.4x longer exceed the current `30 h` load-cell creep characterization and increase evaporation drift and mains-power outage exposure.
   - **Salted and balut duck egg exclusion:** Philippine duck egg production (~14.01 million bird inventory; `12.5` thousand metric tons in Q1 2025 per PSA reports) heavily feeds *itlog na maalat* (salted duck eggs, `1.03%` NaCl in edible egg per Mopera et al., 2021, with NaCl diffusion through duck shells reviewed and measured in Li et al., 2022; Wongnen et al., 2023; Wang et al., 2024; and corroborated by earlier salting microstructure work by Kaewmanee et al., 2009) and *balut* (incubated tissue-contaminated shells). At `3%` assumed shell `NaCl` (`170 g` feed in `4.0 L`), stock concentrate reaches `501.58 mg Na/L` and `773.42 mg Cl/L` (`135.94 mg Na/L` and `209.62 mg Cl/L` even at `1.03%` on `134.2 g`). Rinse electrical conductivity (EC) cannot prove `NaCl` removal or crop safety; salted, pidan, dyed, and balut shells must remain strictly excluded.

3. **Two-Ledger Economic Feasibility: LEDGER 2 DEPLOYED UNIT IS VIABLE; LEDGER 1 RESEARCH BUDGET CANNOT ABSORB FULL EXTRA-SPECIES VALIDATION.**  
   - **Ledger 2 (Deployed Unit, 24 batches/year, 5-year DCF at 10% including Year-3 PHP 420 solenoid):** Clean quail (`88%-94%` purity) returns NPV `PHP 27,522-33,155` (BCR `1.50-1.60`, payback `12.1-13.8 months`). Clean unsalted duck (`91%` purity, `+PHP 20/batch` extra runtime/wash proxy, `63-89 h` cycle still allowing ~95 batches/year max throughput) returns NPV `PHP 28,519` (`PHP 32,274` if mass-adjusted to `140.1 g` [`140.099 g` exact]; `PHP 26,012` under a `+PHP 47.55/batch` labor-explicit sensitivity combining `0.5 h` extra NCR-27 wash labor at `PHP 47.19` + `3x` electricity at `PHP 0.36`, replacing the `+PHP 20` proxy). Even worst-case `75%` duck purity stays positive (`NPV PHP 13,500`, BCR `1.24`, payback `21.2 months`).
   - **Ledger 1 (Research Phase Budget):** Secured funding (`PHP 28,000.00`) minus net cash requirement (`PHP 26,141.50`) leaves only **`PHP 1,858.50` headroom** (`PHP 1,134.00` uncommitted contingency after the `PHP 1,242.50` collection kit). Adding full 30-batch triplicate EDTA validation programs for quail and duck (`+60 batches / +180 titrations` plus ion assays) is **not affordable inside the current Ledger 1 envelope**.
   - **Recommended Thesis Position:** Retain clean waste chicken eggshell (*Gallus gallus domesticus*) as the **primary empirically validated feedstock** (30 paired batches + 5 commissioning/blank runs within `PHP 28,641.50`), and position clean quail (*Coturnix japonica*) and clean unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells as **architecturally supported, stoichiometrically verified supplementary avian feedstocks gated under `EV09`** for bounded pilot characterization or Phase II validation.

---

## 2. Claim-vs-Verification Adjudication Table

Consistent molar-mass convention matching `Eggs - Server` and `Eggs - IoT`: `CaCO3 = 100.086 g/mol`, `CH3COOH = 60.052 g/mol`, `Ca = 40.078 g/mol`, `CO2 = 44.009 g/mol`, `NaCl = 58.44 g/mol` (`Na = 22.99`, `Cl = 35.45`).

|Claim / Topic|Independent Check|Verdict|Bounded Thesis Disposition|
|---|---|---|---|
|FF/CBA `51.06 g Ca` baseline from `134.2 g` shell and `4.0 L` `4.5% w/v` vinegar|`n_A0 = 2.997402 mol HAc` (`60.0649 g` max Ca); `85%` of acid capacity = `51.0552 g Ca`; `100%` of `134.2 g` shell at `95%` purity = `51.0515 g Ca` (`27.01 g` residual HAc). Applying `85%` to shell mass would double-count to `43.3938 g Ca`.|Bounded|Retain `51.06 g Ca` (`12.76 g/L`) as `85%` acid-capacity / ~`100%` shell-limiting ideal bound; state limiting-reagent basis explicitly.|
|Quail (`88%-94%` CaCO3) and clean duck (`75%-91%` CaCO3) stoichiometry at `134.2 g`|Quail: `47.29-50.51 g Ca` (`11.82-12.63 g/L`), `28.62-38.28 g` residual HAc. Duck: `40.30-48.90 g Ca` (`10.08-12.23 g/L`), `33.45-59.22 g` residual HAc. `140.1 g` duck at `91%` matches `51.05 g Ca`.|Verified|Stoichiometrically feasible under clean-shell lot assay; universal `95%` purity and universal `Ca/CO2` factor (`MgCO3` interference) withdrawn.|
|Square-flake edge area (`3/0.205` quail, `3.5/0.320` chicken, `4/0.475 mm` duck)|`f_edge = 2L/(w+2L)` gives `12.02%` quail, `15.46%` chicken, `19.19%` duck (all exceed `5%`).|Verified|Edge area is non-negligible across all three species; slab model remains a conditional hypothesis.|
|Calibrated species cycle times (`12 h` quail, `26 h` chicken, `54 h` duck)|Absolute slab formula gives `0.41 h` quail, `1.47 h` chicken, `5.01 h` duck. Rescaling from assumed `26 h` chicken gives `7.29 h` quail, `63.05 h` washed duck, `88.66 h` raw duck (`L^2` alone gives `10.67 h` quail, `57.29 h` duck at `0.475 mm`).|Fixed|Withdraw fixed `12/26/54 h` operational ETAs; report rescaled ratios strictly as conditional sensitivity hypotheses pending `EV06`/`EV09` bench runs.|
|Salted duck egg `NaCl` removal by boiling/soaking and rinse EC|At `3%` shell NaCl (`170 g` in `4 L`), stock = `501.58 mg Na/L`, `773.42 mg Cl/L` (`1.00 mg Na/L`, `1.54 mg Cl/L` at `1:500` via `C/(1+R)`). At Mopera et al.'s `1.03%` (`134.2 g`), stock = `135.94 mg Na/L`, `209.62 mg Cl/L`. Rinse EC does not measure `NaCl` identity.|Withdrawn|Strictly exclude salted (*itlog na maalat*), pidan, dyed, and balut duck shells until validated wash protocol and ion-specific `Na+`/`Cl-` assays exist.|
|EDTA indicator: Eriochrome Black T (EBT) for selective calcium titration|EBT at pH 10 measures total `Ca + Mg` hardness, not selective `Ca2+`; Patton-Reeder (`calconcarboxylic acid`, CAS `3737-95-9`) at `pH >= 12` is selective for `Ca2+` (distinct from Calcon CAS `2538-85-4`).|Fixed|Update Chapter 3, CBA, and FF to specify Patton-Reeder (CAS `3737-95-9`) with blanks, matrix-spike recovery (critical for pigmented quail/duck broths), and adequate aliquot volume.|
|Autonomous drain enabled at `pH >= 5.8` and `T < 45 C`|Server and IoT run monitoring-only 7-state FSM (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`). `pH 5.8` and `45 C` are unvalidated historical candidate thresholds; ideal `134.2 g` excess-acid buffer gives `pH ~ 5.51`.|Fixed|Present `pH >= 5.8` and `T < 45 C` as candidate design safety gates awaiting `HD01-HD06`/`EV01-EV10` closure; never relax pH floor without empirical validation.|
|Ledger 2 5-year economics for clean quail and duck (24 batches/yr, 10% DCF)|Chicken baseline reproduces `NPV PHP 34,099.61`, `IRR 97.7%`, `payback 11.8 mo`, `min VR 37.1%` (`PV_B/PV_C = 1.62` vs. FF printed `1.70`). Clean quail NPV `PHP 27.5k-33.2k`; clean duck NPV `PHP 13.5k-32.3k` (`PHP 26.0k` with `+0.5 h` wash labor).|Verified|Clean unsalted quail and duck are economically viable in Ledger 2 deployment, while Ledger 1 (`PHP 1,858.50` headroom) restricts thesis-phase empirical validation to chicken baseline.|

---

## 3. Server and IoT Algorithm Cross-Examination Discrepancy Matrix

|Domain|Eggs-Research Prior Text|Eggs - Server / Eggs - IoT Reality|Classification|Action Taken|
|---|---|---|---|---|
|Quail & duck feedstock scope|`02_Chapter_1-3_Final.md` 1.4.2, `04a`-`04d`, `05b` flatly exclude duck and quail.|Report 12, `algorithm_math.py`, and `EggsFertAlgorithm` implement species-agnostic stoichiometry and `flake_edges`/`species_scaling`/`salt_dilution`, while gating operational presets under `EV09`.|Manuscript-Stale|Updated manuscripts to separate primary chicken validation from `EV09`-gated supplementary clean quail/duck support, while keeping salted/balut duck shells excluded.|
|Endpoint FSM and automatic actuation|Proposal, Ch 1/3, `04e`, `05b`, `07` describe live automatic solenoid drain.|Exact 7-state monitoring FSM (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`) with `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` and all automatic actuator permissions `false`.|Implementation-Gap|Bounded manuscript text to distinguish target automated architecture from current monitoring-only software/firmware verification state pending `HD01-HD06`/`EV01-EV10`.|
|Safety thresholds (`pH >= 5.8`, `T < 45 C`)|Treated as installed active firmware interlocks.|Report 05 classifies `pH 5.80` and `45 C stop / 40 C rearm` as historical candidate thresholds, not installed automation defaults; Report 02 notes `pH ~ 5.51` excess-acid tension.|Evidence-Blocked|Reframed thresholds as fail-closed candidate safety gates awaiting empirical validation; preserved strict prohibition on lowering the pH floor.|
|Hardware topology & peripherals|`05a`, `05b`, `04b`, Ch 3 specify SingleNode integrated 5-inch ESP32-S3-N16R8, `SEN0161` + `ADS1115`, `PCF8574`, no agitator/level/BLE.|`Eggs - IoT` maintains legacy SingleNode Sunton baseline (`04b` A1 budget) AND active DualNode split firmware (`Node 1` with `PH-4502C` native ADC, `PwmAgitator` GPIO14, ultrasonic `LevelSensor` GPIO1/2, `EstopInput` GPIO8 + `Node 2` 4-inch ST7796S SPI HMI with `NimBLE` BLE); `ADS1115`/`PCF8574` remain proposed (`HD01`/`HD06`).|Implementation-Gap|Documented hardware reconciliation in `05b` and `04e` while keeping `04b`'s audited A1 cost ledger (`PHP 9,746.00`) intact pending explicit BOM/budget sign-off.|
|EDTA complexometric indicator|`02_Chapter_1-3_Final.md` Table 3.4.1 and `04a` specify Eriochrome Black T (EBT).|Report 07 / EPA 215.2 specify calcium-selective Patton-Reeder (`calconcarboxylic acid`, CAS `3737-95-9`) at `pH >= 12` (not EBT total `Ca+Mg`, not Calcon CAS `2538-85-4`).|Manuscript-Stale|Updated Chapter 3, `04a`, and `04b` notes to Patton-Reeder indicator with blank and matrix-spike controls.|
|Calibration log provenance|Ch 3 and `04e` cite full calibration and 30 h creep characterization.|`Eggs - IoT/calibration_logs/` and Report 09 document bench native-ADC records, disputed 300.8 g mass-standard certificate, storage-cap pH checks, and 21 DS18B20 cycles; 30 h creep and extended 90 h duck creep remain open (`EV03`).|Evidence-Blocked|Preserved calibration targets as pre-validation commissioning requirements rather than completed certificates.|

---

## 4. Five-Year Deployed Unit Sensitivity Summary (Ledger 2)

Assumptions matching `04b_FF_Panel_Edition.md`: CAPEX `PHP 12,088.00` (Year 0), base OPEX `PHP 11,258.82/yr`, Year-3 solenoid `PHP 420.00`, `24 batches/yr`, `10%` discount rate, `60%` value retention (`PHP 19.20/g Ca`). Note: direct discounted `PV_benefits / PV_costs` equals `1.62` on the printed base-case cash flows (versus `1.70` printed in `04b`); both are noted transparently below.

- **Chicken baseline (`134.2 g`, `95%` CaCO3, `51.0552 g Ca`):** Gross `PHP 23,526.24/yr`, OPEX `PHP 11,258.82/yr`, Net `PHP 12,267.42/yr`, NPV `PHP 34,099.61`, BCR `1.62` (`1.70` in `04b`), IRR `97.7%`, Payback `11.8 mo`, Switching VR `37.1%`.
- **Clean quail high (`134.2 g`, `94%` CaCO3, `50.5142 g Ca`, `+PHP 0/batch`):** Gross `PHP 23,276.94/yr`, Net `PHP 12,018.12/yr`, NPV `PHP 33,154.59`, BCR `1.60`, IRR `95.5%`, Payback `12.1 mo`, Switching VR `37.5%`.
- **Clean quail low (`134.2 g`, `88%` CaCO3, `47.2898 g Ca`, `+PHP 0/batch`):** Gross `PHP 21,791.14/yr`, Net `PHP 10,532.32/yr`, NPV `PHP 27,522.23`, BCR `1.50`, IRR `82.3%`, Payback `13.8 mo`, Switching VR `40.0%`.
- **Clean unsalted duck Plain (`134.2 g`, `91%` CaCO3, `48.9020 g Ca`, `+PHP 20/batch` power/wash):** Gross `PHP 22,534.04/yr`, OPEX `PHP 11,738.82/yr`, Net `PHP 10,795.22/yr`, NPV `PHP 28,518.83`, BCR `1.50`, IRR `84.7%`, Payback `13.4 mo`, Switching VR `40.0%`.
- **Clean unsalted duck mass-adjusted (`140.1 g` [`140.099 g` exact], `91%` CaCO3, `51.0515 g Ca`, `+PHP 20/batch`):** Gross `PHP 23,524.53/yr`, Net `PHP 11,785.71/yr`, NPV `PHP 32,273.57`, BCR `1.57`, IRR `93.5%`, Payback `12.3 mo`, Switching VR `38.3%`.
- **Clean unsalted duck labor-explicit (`134.2 g`, `91%`, `+PHP 47.55/batch` = `0.5 h` extra wash labor `PHP 47.19` + `3x` electricity `PHP 0.36`, replacing the `+PHP 20` proxy):** Gross `PHP 22,534.04/yr`, OPEX `PHP 12,400.02/yr`, Net `PHP 10,134.02/yr`, NPV `PHP 26,012.36`, BCR `1.44`, IRR `78.8%`, Payback `14.3 mo`, Switching VR `41.7%`.
- **Clean unsalted duck low-breed (`134.2 g`, `75%` CaCO3, `40.3038 g Ca`, `+PHP 20/batch`):** Gross `PHP 18,571.99/yr`, Net `PHP 6,833.17/yr`, NPV `PHP 13,499.54`, BCR `1.24`, IRR `48.1%`, Payback `21.2 mo`, Switching VR `48.5%`.

---

## 5. Crossref- and OpenAlex-Verified APA 7th References (Zero Retractions Verified 2026-11-28)

### 5.1 Primary Verified Supporting Studies (2021–2026)

Fu, K., Zheng, D., Xiao, Z., Chen, Y., Wang, L., Lian, S., Li, A., & Wu, X. (2023). Correlations between organic matrix and eggshell properties of 3 kinds of eggshells in Muscovy duck (*Cairina moschata*). *Poultry Science*, *102*(9), Article 102836. https://doi.org/10.1016/j.psj.2023.102836

Gautron, J., Stapane, L., Le Roy, N., Nys, Y., Rodriguez-Navarro, A. B., & Hincke, M. T. (2021). Avian eggshell biomineralization: An update on its structure, mineralogy and protein tool kit. *BMC Molecular and Cell Biology*, *22*(1), Article 11. https://doi.org/10.1186/s12860-021-00350-0

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and *Salmonella* adherence in table eggs. *Foods*, *10*(11), Article 2559. https://doi.org/10.3390/foods10112559

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Mahato, P. L., Weatherby, T., Ewell, K., Jha, R., & Mishra, B. (2024). Scanning electron microscope-based evaluation of eggshell quality. *Poultry Science*, *103*(3), Article 103428. https://doi.org/10.1016/j.psj.2024.103428

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. *BIO Web of Conferences*, *82*, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Mopera, L. E., Saludo, P. M., Flores, F. P., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Nowaczewski, S., Grzegrzółka, B., Gruszczyńska, J., Szablewski, T., Stuper-Szablewska, K., Cegielska-Radziejewska, R., Tomczyk, Ł., Biadała, A., Lewko, L., Szulc, K., Kaczmarek, S., Racewicz, P., Jarosz, Ł., & Hejdysz, M. (2025). Physical and biochemical characteristics of Japanese quail (*Coturnix japonica*) eggs based on shell color. *Animal Science Papers and Reports*, *43*(2), 203–214. https://doi.org/10.2478/aspr-2025-0014

Wang, L., Liu, H., Yu, S., Lu, M., Zhang, Y., Wang, S., & Hou, S. (2025). Transcriptome-based analysis reveals relationship between duck eggshell color and eggshell strength. *BMC Genomics*, *26*(1), Article 410. https://doi.org/10.1186/s12864-025-11452-w

Wang, X., Zhang, J., Vidyarthi, S. K., Xu, M., Liu, Z., Zhang, C., & Xiao, H. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling technologies and value-added applications. *Sustainable Food Technology*, *2*(5), 1409–1427. https://doi.org/10.1039/d4fb00129j

Wongnen, C., Panpipat, W., Saelee, N., Rawdkuen, S., Grossmann, L., & Chaijan, M. (2023). A novel approach for the production of mildly salted duck egg using ozonized brine salting. *Foods*, *12*(11), Article 2261. https://doi.org/10.3390/foods12112261

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. *Poultry Science*, *101*(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

### 5.2 Other Supporting / Foundational Studies (Pre-2021)

Ajayan, N., Shahanamol, K. P., Arun, A. U., & Soman, S. (2020). Quantitative variation in calcium carbonate content in shell of different chicken and duck varieties. *Advances in Zoology and Botany*, *8*(1), 1–5. https://doi.org/10.13189/azb.2020.080101

Kaewmanee, T., Benjakul, S., & Visessanguan, W. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of duck egg. *Journal of the Science of Food and Agriculture*, *89*(4), 625–633. https://doi.org/10.1002/jsfa.3492

Wellman-Labadie, O., Lemaire, S., Mann, K., Picman, J., & Hincke, M. T. (2010). Antimicrobial activity of lipophilic avian eggshell surface extracts. *Journal of Agricultural and Food Chemistry*, *58*(18), 10156–10161. https://doi.org/10.1021/jf101954g

Wellman-Labadie, O., Picman, J., & Hincke, M. T. (2008). Antimicrobial activity of the Anseriform outer eggshell and cuticle. *Comparative Biochemistry and Physiology Part B: Biochemistry and Molecular Biology*, *149*(4), 640–649. https://doi.org/10.1016/j.cbpb.2008.01.001
