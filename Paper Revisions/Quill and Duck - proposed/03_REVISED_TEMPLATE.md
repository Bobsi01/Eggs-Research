**CHAPTER 1**

**1. INTRODUCTION**

**1.1 Background of the Study**


Computing technology now underpins the ordinary functioning of Philippine society. As of October 2025, 98.0 million Filipinos used the internet, equivalent to 83.8 percent of the population, while mobile connections numbered 137 million, or 117 percent of the population (Kemp, 2025). More consequential than these figures, however, is the change in what computers are used for. The computer is no longer confined to clerical and communication work; through low-cost microcontrollers and networked sensors, it now observes and regulates physical processes directly, measuring conditions, recording them, and acting upon them without continuous human supervision. Computing has become an instrument for measuring and managing material resources, and not merely information.


The advantage that computerization confers across sectors follows from this capacity. In education, healthcare, banking, governance, and commerce, replacing manual and paper-based procedures with automated systems has converted activities that were once undocumented and dependent on individual recollection into recorded, auditable, and analyzable data. Agriculture has absorbed the same shift most recently. Mansoor et al. (2025) report that integrating sensor networks with Internet of Things platforms now permits remote monitoring, data analysis, and automated control systems across farming operations, while Miller et al. (2025) document the rapid expansion of such systems throughout precision agriculture, alongside low-cost microcontroller, ESP32, and IIoT monitoring deployments for rural agriculture, water quality, and bio-organic waste processing (Bogdan et al., 2023; Mastul et al., 2023; Song et al., 2023; Kalamaras et al., 2024; Chaibi et al., 2026). Three fields of computing carry this capability into practice: embedded and Internet of Things development, which allows equipment to sense and report its own condition; web development, which consolidates the resulting data for decision-makers; and cross-platform mobile development, which delivers that information to end users. The present study is situated at the intersection of these three fields.


This computational capability, however, has rarely been applied to the preparation of agricultural inputs, an omission with measurable costs in the Philippines. Acid soils make up about half of the country's upland soils (Asio et al., 2009, citing a 1993 estimate). Soil acidity inhibits root growth and restricts the uptake of nutrients such as calcium, which makes calcium supply an agronomic concern (Ur Rahman et al., 2024; Jing et al., 2024). Simultaneously, the nation generates a massive, concentrated stream of chemical calcium in the form of discarded eggshells. With Philippine chicken egg production reaching 847.78 thousand metric tons in 2025 (Philippine Statistics Authority [PSA], 2026), the shells from all egg consumption nationwide would contain roughly 30 to 40 thousand metric tons of elemental calcium; food-service establishments generate only a part of that total, and that part has not been measured. Recovering this material could reduce waste for businesses and add a local calcium source in a country where farmers have faced sharp swings in fertilizer prices (Briones et al., 2024).


Eggshell calcium can be made available to plants by converting insoluble calcium carbonate into water-soluble calcium acetate through a simple acid reaction with commercial vinegar (Chang et al., 2013; Silva et al., 2026). Evidence that calcium applied to crops prevents disorders is mixed. Foliar calcium salts at gram-per-litre levels reduced blossom-end rot in some tomato trials (Haleema et al., 2024; Muche et al., 2025) but not in others: none of the preparations tested by Karlsons et al. (2023) raised fruit calcium, prevented blossom-end rot, or increased yield. Wu et al. (2025) reported better tomato yield and quality from foliar calcium chloride, and İkiz et al. (2024) reported promising results against tipburn in a red indoor lettuce cultivar but negative results in a green one. Eggshell-derived products have also been associated with less blossom-end rot, but these were a calcium nitrate made with nitric acid (Bhargaw et al., 2024) and eggshell powder and extract treatments (Laborte & Hitalia, 2025). The Laborte and Hitalia extract was made with brown rice vinegar, so it is the closest available crop evidence for a product of this kind, although its calcium concentration was not controlled in the way proposed here. Calcium acetate from the present process has not been tested on a crop, and no reviewed study compares leaf and soil application of it. Before such a product can be tested or used responsibly, its strength must be known, and this is where current practice fails. Current standard practices rely entirely on visual observation, waiting for bubbling to cease, leaving the pH trajectory, reaction completeness, and ultimate calcium concentration completely unknown. A preparation whose chemical strength cannot be measured cannot be safely or reliably dosed for crops.


This measurement problem is fundamentally a computational one that can be solved using Industrial Internet of Things techniques, specifically soft sensing (Tomažič, 2023; González-Herbón et al., 2025). Because the reaction between eggshells and vinegar releases carbon dioxide, the process announces its progress through a continuous, measurable loss of mass; in bench-scale thermal decomposition of calcium carbonate, De Lannoye et al. (2024) likewise confirmed close agreement between online gravimetric mass-loss rates and direct carbon-dioxide gas-analyzer measurements. By sampling this mass loss and pH at fixed intervals, the system can estimate the quantity of dissolved calcium, with an error margin to be measured in this study, and evaluate candidate chemical equilibrium without requiring expensive gas sensors. This applies an established virtual sensing framework, using easily measurable physical signals to calculate complex, otherwise unmeasured variables, to an agricultural preparation that has traditionally relied on guesswork.


In response, this study proposes Eggsfert, a barangay-scale Internet of Things reactor that monitors the extraction of liquid calcium fertilizer from waste eggshells and is designed to estimate its calcium concentration. In the version evaluated here, the operator crushes, charges, mixes, and drains by hand; automatic control of these steps is future work. Governed by an ESP32-S3-N16R8 microcontroller architecture, the device integrates a motor crusher, a peristaltic dosing pump, a load cell, and environmental sensors to feed real-time telemetry over verified HTTPS REST to a Python and FastAPI backend (with authenticated MQTTS retained as a target telemetry transport).

Two terms are used throughout. The *initial baseline* is the software as it stands before bench validation. *Phase 2 software integration* is the remaining software work, scheduled after bench wiring and before titration validation. In the initial baseline software, the controller already executes deterministic linear Kalman mass-loss rate estimation, 512-sample sliding pH-slope tracking, over-temperature (T >= 45.0 °C) protection, and the seven-state monitoring finite state machine. It operates in monitoring-only mode with automatic physical actuation compile-time disabled pending closure of the hardware integration gates (where legacy SingleNode pin reconciliation is not applicable to DualNode), the active empirical validation gates (retaining archival provenance checks separately), and the operational readiness checks for HMI calibration, non-volatile persistence, and power recovery defined in Section 3.1.3 (Table 3.1.2). Evaporation-corrected calcium soft-sensing and kinetic completion-time wiring close during Phase 2 software integration prior to EDTA titration validation.

Extraction records, commissioning analytics, and computed dilution ratios are surfaced locally via an On-Device Human-Machine Interface (HMI) attached to the reactor and administratively via an implemented React 19 and Vite web commissioning dashboard. For barangay officers and community gardeners, remote delivery targets a cross-platform React Native (0.88.1 / Expo ^58.0.26) mobile client scaffold currently seeded with legacy mock parameters (21-day / 360 g / 450 mL / 5.72 g/L / 1:42) awaiting Phase 2 live REST sync and 134.2 g / 4.0 L parameter alignment, backed by a printed bottle-label and laminated dosing-card fallback for growers without compatible smartphones. By replacing unverifiable judgment with reproducible measurement, the project transforms commercial waste into a quantified agricultural asset, directly advancing Sustainable Development Goal 12: Responsible Consumption and Production.


**1.2 Statement of the Problem or Opportunity**


**1.2.1 An abundant source of agricultural calcium is discarded while Philippine soils remain calcium-limited.**

Philippine chicken egg production reached 847.78 thousand metric tons in 2025 (PSA, 2026), which implies roughly 76 to 102 thousand metric tons of eggshell annually once the shell fraction of 9 to 12 percent of egg weight is applied (Saraliev et al., 2025). From 2025 onward the official total also counts gamefowl eggs used for hatching, so the food-egg share is somewhat smaller. Secondary poultry egg streams—particularly duck eggs, with Philippine Statistics Authority reports recording roughly 14.13 million ducks in inventory as of March 31, 2025 and 12.5 thousand metric tons of duck eggs in Q1 2025 (PSA, 2025), alongside commercial quail egg production—contribute additional calcium-rich shell waste, although salted and incubated duck egg streams introduce distinct salt and tissue contamination constraints (Mopera et al., 2021; Li et al., 2022; Wang et al., 2024; corroborated by earlier salting studies by Kaewmanee et al., 2009). Chicken eggshell is mostly calcium carbonate, with reported values of about 94 percent (Kalaycı et al., 2025) to 97 to 98.5 percent (Putri et al., 2025). Republic Act No. 9003 (2001) requires local governments to divert waste from disposal through reuse, recycling, and composting, but eggshell residues are generally landfilled or incinerated worldwide (Sainz-Hernández et al., 2026), and no Philippine recovery figure for eggshell was found. At the same time, acid soils make up about half of Philippine upland soils (Asio et al., 2009, citing a 1993 estimate), and acidity reduces the calcium available to plants while raising aluminum phytotoxicity that disturbs nutrient uptake (Jing et al., 2024; Ur Rahman et al., 2024). A calcium resource is therefore largely unused in a country where many upland soils are acidic.


**1.2.2 The calcium concentration of the finished fertilizer is unknown, so it cannot be dosed responsibly.**

Because no instrument monitors the extraction, the strength of the resulting solution is never established. Published dilutions for eggshell calcium preparations consequently differ, for example one part in one hundred (Laborte & Hitalia, 2025) against one part in one thousand (Chang et al., 2013), and a preparer has no basis for choosing between them. Where acetic acid is not fully consumed, the residual solution remains acidic and risks injuring the crop it is intended to nourish. This is the central problem the study addresses: a preparation whose strength cannot be stated cannot be applied safely or consistently, regardless of how sound its underlying chemistry may be.


**1.2.3 The endpoint of the extraction is determined visually and cannot be verified.**

The prevailing protocol instructs the preparer to judge completion by checking whether bubbles are still present in the vessel, adding further shells and waiting one to two additional days whenever bubbling persists (Chang et al., 2013). This visual criterion is not confined to informal practice: Strelec et al. (2023) confirmed dissolution by inspecting the vessel every fifteen minutes, and Silva et al. (2026) defined completion as the point at which eggshell pieces had visibly dissolved. The criterion is perceptual rather than quantitative. It depends on the attentiveness and experience of the individual, it cannot be audited afterward, and it produces no evidence that the reaction reached completion.


**1.2.4 Extraction is slow and labor-intensive, requiring sustained human attendance.**

Every stage of the conventional process is performed by hand. Shells are crushed manually, vinegar is measured and poured manually, the vessel is inspected repeatedly across a seven- to ten-day period, and the finished liquid is strained and decanted manually (Chang et al., 2013). Even under controlled laboratory conditions with continuous stirring, complete dissolution in an open system at room temperature required approximately twenty-nine hours, using about 40 percent less shell than the acid could dissolve (Silva et al., 2026). The cumulative labor requirement discourages consistent production at community scale, and any lapse in attendance extends the cycle further.


**1.2.5 Barangay operators lack a direct on-device monitoring screen and community gardeners have no notification.**

Where water-soluble calcium is produced at the barangay level, agricultural officers have no mechanism by which to observe an ongoing reaction, compare yields across batches, or account for raw material consumption against finished output, and therefore cannot report diversion or productivity to the local government. Community gardeners participating in programs such as Gulayan sa Barangay likewise have no means of knowing when a batch has been completed, at what strength it was produced, or how it should be diluted, and must rely on informal notification or on physically visiting the production site.


**1.3 Statement of Objectives**


**1.3.1 General Objective**

The general objective of this study is to develop Eggsfert, a barangay-scale Internet of Things reactor that monitors the extraction of water-soluble calcium fertilizer from waste eggshell and acetic acid and is designed to estimate the calcium concentration of every batch by soft-sensing, with the accuracy of that estimate tested against laboratory titration, so that community gardens and agricultural officers can receive a waste-derived calcium input of stated strength rather than a preparation of unknown strength. Automatic control of crushing, dosing, mixing, and draining is future work.


**1.3.2 Specific Objectives**


Specifically, the study aims to accomplish the following:


1. To gather waste eggshell and acetic acid as physical inputs, process them through a tabletop reactor governed by an ESP32-S3-N16R8 microcontroller architecture and instrumented with a load cell for gravimetric tracking of evolved carbon dioxide, a pH probe, and a temperature sensor, and produce a continuous timestamped telemetry stream of the reaction in progress, achieving static/settled mass resolution of 0.5 grams or better (verified against loaded thermal-drift and 30-hour creep bounds under the load-cell validation gate) and uninterrupted logging across a full batch;

2. To gather the mass-loss and pH time series from the reactor, process them through a reaction-kinetic soft-sensor model (with evaporation correction and stoichiometric conversion wired during Phase 2 software integration, building on the initial baseline firmware replay engine skeleton where live estimated calcium mass remains unassigned and backend readiness still reports the scientific algorithm as not yet integrated) that converts evaporation-corrected cumulative carbon dioxide loss into fractional conversion and then into estimated calcium concentration, and produce a live concentration estimate in grams of calcium per liter once initial settling and empirical nuisance bounds (mass-balance validation gate) are satisfied;

3. To gather the noisy raw telemetry, process it through the initial baseline linear discrete-time Kalman mass-loss filter that estimates apparent net mass-loss rate together with its statistical uncertainty and through a Phase 2 kinetic model (scalar recursive least-squares estimator and Arrhenius calculation, currently standalone library primitives not yet wired into live ingestion), and produce both a deterministic seven-state monitoring endpoint decision (safe startup through recorded completion, keeping physical drain actuation compile-time disabled in monitoring-only mode until the hardware integration, empirical validation, and operational readiness gates in Table 3.1.2 are independently closed) and an advance prediction of completion time (predicted time-to-completion in seconds, currently unassigned and evaluated from t >= 2 h onward once wired and calibrated under the kinetic identification and endpoint validation gates) issued to the operator within 15 percent of the observed value;

4. To gather paired measurements from thirty independent validation batches (of the 35 total automated research batches budgeted in Financial Feasibility, the remaining five being commissioning and blank runs) spanning five pre-set concentration levels (Section 3.2.1), process them through Patton-Reeder (CAS 3737-95-9) EDTA complexometric titration performed in triplicate as the reference method, and produce a quantified accuracy statement for the soft sensor of no more than 10 percent mean absolute percentage error with 95% Bland-Altman limits of agreement within the pre-specified ±15 percent margin (computed on percentage differences, equal to ±1.91 g Ca/L at the 12.76 g Ca/L nominal baseline, and compared with a recipe-only estimate; any exceedance is reported as a failed criterion, the estimate is then not used for dosing, and a retuned version must be tested on new batches);

5. To gather n = 5 matched batches prepared by the conventional manual protocol alongside five split-lot automated Eggsfert batches from the same feedstock, process them through identical titration, cycle timing, and active operator labor time-motion logging (h/batch), and produce a comparison of total cycle time, active operator labor (h/batch, explicitly adjudicating the Financial Feasibility and Cost-Benefit Analysis <= 1.5 h/batch [48.6% VR] versus 2.0–2.75 h/batch [54.8–58.0% VR] deployment thresholds), calcium yield, and batch-to-batch variance in final concentration as a pilot comparison, using the Pitman-Morgan test for paired variances (df = 3, two-sided critical t = 3.182; proposed, for statistician approval) with descriptive SD ratio, CV, and IQR reporting. Five pairs can show only a large difference in variance, so the result is treated as an estimate for planning a larger study;

6. To gather batch records from the system PostgreSQL database, process them through a Python and FastAPI backend exposed by a REST API (supporting the implemented React 19 and Vite web commissioning dashboard for administrators and laboratory operations), and produce an On-Device HMI for local hardware operation alongside the cross-platform React Native (0.88.1 / Expo ^58.0.26) mobile application (completing Phase 2 live REST sync and 134.2 g / 4.0 L parameter alignment over the existing StyleSheet-styled mobile client scaffold and read-only native mobile API) serving as a remote analytics platform for officers and a notification/dosing guide for community gardeners, supplemented by printed bottle-label dosing cards;

7. To gather titrated fertilizer produced by Eggsfert and apply it in a four-week, 50-pot Randomized Complete Block Design (RCBD) tomato seedling test that compares leaf spraying with soil application at the same calcium amount per plant, alongside a water control and a commercial calcium leaf spray, process the leaf-injury and early-growth measurements via blocked ANOVA with Tukey HSD and a blocked rank test, and produce evidence of leaf safety and early growth response together with a publicly released, CC BY 4.0-licensed dataset of all paired reaction curves and titration values. Fruit yield, blossom-end rot, and value retention against commercial products are reserved for a future full-season trial.


**1.4 Scope, Delimitations, and Limitations**


**1.4.1 Scope**

The scope of the project covers the following deliverables, features, and functions:


1. Instrumented Reactor Fabrication and Hardware Topology Reconciliation: The design and assembly of a tabletop reactor built around a 5.0-liter food-grade polypropylene vessel operated at a 4.0-liter working volume (manually charged in v1, while the 12 V peristaltic dosing pump is retained behind a 15 s continuous-run manual bench-jog safety pulse cap under compile-time actuation lockout), mounted on a 5 kg single-point load cell read through a 24-bit HX711 amplifier (the vinegar and shell charge alone weighs about 4.2 kg, leaving about 0.8 kg for the vessel and everything else resting on the cell, so all supported parts are weighed before assembly and a 10 kg cell is substituted if the total exceeds 4.5 kg), with a DS18B20 digital temperature probe, a worm-geared DC motor crusher (PWM crusher motor stage and relay crusher motor stage synchronized under a 60 s hard cutoff), and a normally-closed solenoid drain valve (paralleled by a manual bypass ball valve for v1 operation while physical actuation stays locked) protected by an 80-mesh (177 micrometer) stainless-steel inline sediment filter below a 15-degree conical sump. Two ESP32-S3-N16R8 (16 MB Flash / 8 MB PSRAM) hardware topologies are explicitly distinguished:
   - *Legacy SingleNode Reference (A1 = ₱9,746.00):* An integrated 5.0-inch 800x480 Sunton ESP32-8048S050C controller-and-display board, SEN0161 analog pH probe, L298N H-bridge crusher driver, and 4-channel optocoupled relay bank, paired with proposed 16-bit I2C ADC upgrades (ADS1115 behind a precision 2:1 resistor divider to stay within VDD + 0.3 V = 3.6 V and ±4.096 V full-scale range) and an I2C GPIO expander (PCF8574) plus mandatory physical PCB trace cuts on GPIO 18 (load-cell data and touchscreen interrupt conflict) and GPIO 38 (load-cell clock, touchscreen reset, and drain-solenoid relay three-way conflict), which otherwise remain physically collided in the SingleNode carrier pinout alongside GPIO 17 (temperature probe data pin/pH analog input pin) and GPIO 43/44 (UART0).
   - *Governing v1 Edge-Firmware DualNode Build (A1 = ₱12,246.00, +₱2,500.00 over SingleNode reference; +₱3,500.00 upper stress bound):* A split dual-ESP32-S3-DevKitC-1 N16R8 architecture communicating over full-duplex UART1 (460,800 bps, binary start-of-frame header with CRC16-CCITT) that separates a radio-free Node 1 real-time controller from a Node 2 HMI/wireless gateway (4.0-inch 480x320 ST7796S SPI touchscreen with FT6336 capacitive touch, NimBLE 5.0 BLE GATT relay, and verified-TLS HTTPS cloud client).
   - Node 1 acquires pH via a PH-4502C probe behind a 10 kOhm / 15 kOhm (0.60x) bench resistor divider on native GPIO 7, with an ADS1115 16-bit ADC and precision 2:1 divider budgeted for production precision (the Node 1 pin-mapping header currently declares zero I2C SDA/SCL pins and the Node 1 controller lacks an ADS1115 driver and DS18B20 Automatic Temperature Compensation [ATC]). Node 1 also integrates the HX711, DS18B20, PWM-driven agitator, synchronized PWM- and relay-driven crusher motor stage, a physical normally closed emergency-stop input on GPIO 8 (compile-gated as disabled until switch installation), an optional ultrasonic level sensor (compile-gated as disabled), fail-closed active-LOW relays omitting the legacy-SingleNode-only PCF8574 expander, and a dedicated FSPI MicroSD interface. All inductive loads carry flyback diodes, analog supply rails are separately decoupled, and the +₱2,500.00 DualNode hardware delta is fully itemized and funded in Financial Feasibility (A1 = ₱12,246.00).

2. Gravimetric Reaction Tracking: Reaction progress is tracked primarily by mass loss, since carbon dioxide leaving the vessel is measurable directly and the method rests on conservation of mass rather than on a gas sensor calibration. Because raw mass loss also contains evaporation of water and acetic acid, a blank run charged with vinegar alone and no eggshell, held at matched conditions, establishes an empirical evaporation rate function referenced to measured liquid temperature, room temperature, and room humidity. No ambient sensor is installed in the first version, so room temperature and humidity are read from a stand-alone thermo-hygrometer and logged by hand at the start, at each inspection, and at the end of every blank and reaction batch; the lid and vent opening are kept identical in both. During Phase 2 software integration, this baseline is integrated over the elapsed batch and subtracted from cumulative mass loss at every time step, so that the quantity entering the soft sensor is corrected carbon dioxide mass rather than total mass change; in the initial baseline live ingestion, evaporation correction exists only as a standalone calculation primitive and is not yet wired into live ingestion.

   Gravimetric sampling is gated by the motion-disturbance flag and a post-disturbance settling window (60 s default in the edge and server algorithm libraries, configurable down to a 5 s target after crusher vibration settling tests under the load-cell validation gate), while valid readings pass through a five-point median filter before state estimation so that crushing vibration cannot corrupt the record. Under the initial baseline operational SOP (monitoring-only mode with automatic physical actuation compile-time disabled, PWM-driven agitator locked at 0% duty, and controller task firmware holding the motion-disturbance flag inactive by default), manual initial mixing occurs at t = 0 (initial baseline sample capture), after which active gravimetric logging proceeds quiescently until Phase 2 validation wires motor-activity gating and quantifies quiescent versus stirred cycle duration against the ~29 h stirred benchmark (Silva et al., 2026). That benchmark was stirred at 1,000 revolutions per minute, so the duration of an Eggsfert batch is unknown until bench runs measure it; the batch timeout, logging buffer, and power backup are re-sized from that measurement. Unagitated initial-baseline runs therefore risk hitting the 200,000 s (55.56 h) firmware batch timeout before complete dissolution prior to Phase 2 intermittent agitation calibration, and unflagged mid-batch stirring with an inactive motion flag passes through the 5-point median filter while bypassing motion-hold gating and settling-window reset. Additionally, the load-cell calibration factor and two-point pH calibration parameters ship with uncalibrated placeholder defaults (unity load-cell factor and zero-millivolt pH endpoints, forcing safety hold review on stock boot) until bench calibration values, live motor-activity gating, and HMI runtime calibration (the operator UI readiness gate) are wired during Phase 2 bench validation.

3. Reaction-Kinetic Soft-Sensor Model: An identical binary64 algorithm library (shared between the onboard firmware and the backend server module) paired with standalone calculation primitives (evaporation correction, scalar recursive least-squares estimator, depleted-time calculation, and parameterized Arrhenius calculation without a hardcoded 42 kJ/mol constant in C++, whereas the server configuration contract sets 24,500 J/mol = 24.5 kJ/mol) to convert evaporation-corrected cumulative mass loss into fractional conversion and estimated calcium concentration, and to project completion time. In the initial baseline live ingestion routine, estimated calcium mass and predicted time-to-completion remain unassigned (unavailable), evaporation correction and the scalar recursive least-squares estimator are not yet wired into live ingestion, and the backend readiness overview explicitly reports the scientific algorithm status as not yet implemented; online wiring and calibration close during Phase 2 software integration once empirical nuisance bounds (mass-balance gate) and kinetic parameters (kinetic and titration validation gates) are validated.

4. Filtered Endpoint Detection, Control Loop, and Store-and-Forward Buffering: An initial baseline causal discrete-time linear Kalman mass-loss filter estimating apparent net mass-loss rate and its uncertainty from noisy telemetry, coupled to a deterministic seven-state monitoring finite state machine (safe startup, safe idle, active monitoring, candidate review, safety hold review, latched fault, recorded completion) initialized at startup with the default live configuration and Mode A baseline recipe in both DualNode Node 1 and legacy SingleNode firmware.

   **Parity boundary:** The linear Kalman mass-loss filter, the seven-state monitoring finite state machine, and the 21 calculation primitives are parity-matched across the backend server and edge firmware. By contrast, **the 45.0 °C over-temperature fault ceiling and streaming mode (512-sample sliding pH window) are currently edge firmware extensions pending backend server algorithm parity sync**, as the backend server algorithm configuration, replay routine, and device replay schema still omit those extensions and cap stateless replay at 500 samples. In live streaming configuration, the firmware replay engine replaces the 500-sample batch-replay halt (retained strictly for stateless replay parity when streaming mode is disabled) with a circular 512-sample sliding pH-slope ring buffer sized for the 24–29 hour stirred literature benchmark and to be re-checked against the measured Eggsfert batch duration.

   Physical actuation remains compile-time disabled in monitoring-only mode (with all automatic actuator permissions disabled) until the hardware integration, empirical validation, and operational readiness gates (Table 3.1.2, including DS18B20 ATC) are independently closed. The implemented T >= 45.0 °C fail-closed thermal ceiling latches safety hold review until temperature drops below 45.0 °C, and the drain valve interlock floor is aligned to pH >= 5.20 paired with the candidate review or recorded completion dwell gate (a margin of 0.31 pH below the ideal pHeq = 5.509, or about 0.20 pH with the Davies correction; both are model illustrations, and the real margin is set from measured end-point pH; see Stage 9 in Section 3.1.2, Part C) while keeping physical actuation locked until the pH ADC hardware gate, DS18B20 ATC, and the Objective 7 leaf-safety test confirm broth safety).

   Three initial baseline commissioning and Phase 2 firmware gaps are explicitly disclosed: (a) the shipped default live configuration sets the equilibrium mass-loss rate threshold to 30.0 g/h while the steady-state linear Kalman rate standard deviation is 17.19 g/h (at a 2 s cadence) or 21.85 g/h (at a 60 s cadence) against a ~1.93–2.34 g/h mean batch rate (56.06 g / 24–29 h, stirred benchmark), so the sum of absolute rate and rate standard deviation passes below 30.0 g/h trivially from startup and requires commissioning retuning of process noise and the rate threshold (limit to be set from measured end-of-reaction and blank-run rates); (b) Node 2 HMI runtime 4.01/7.00 pH and load-cell span calibration plus the operator completion-confirmation UI/IPC remain to be wired (the operator UI readiness gate); and (c) Node 1 resets its sample sequence counter to zero on cold reboot while Node 2 regenerates volatile local batch identifiers, risking HTTP 409 unique device-sequence constraint collisions and permanent head-of-line sync stalls in the cloud synchronization queue (the non-volatile persistence readiness gate) alongside lost in-memory batch state on extended blackouts (the power-recovery readiness gate).

   Because the filter and monitoring FSM execute on the microcontroller, batch monitoring continues through network outages. In active Node 1 firmware, 2 s (0.5 Hz) HMI telemetry publishing is decoupled from **60 s persistent batch logging** (plus immediate logging on batch start and recorded completion) written into an SD-primary bounded FIFO (local binary telemetry log file, 4,096-record capacity holding ~68.27 h at 60 s cadence, with crash-safe temporary-file compaction and a 50-record RAM fallback holding 50 min at 60 s without SD; legacy SingleNode does not integrate SD). Node 2 uploads persistent batch log frames (batch identifier, sequence, elapsed time in seconds, mass in grams, pH, temperature in °C, state-machine state, validity flags, and CRC-32 record checksum) via verified-TLS HTTPS REST to **the IoT telemetry ingestion endpoint**, advancing Node 1's SD cursor **only** after PostgreSQL commits the row and returns HTTP 200 durable commit confirmation with matching batch identifier, sequence, and CRC-32 record checksum; the server algorithm replay endpoint remains strictly stateless replay (500-sample cap), and authenticated MQTTS pub/sub remains a target pre-field deliverable.

5. Extensible Multi-Species Calibration Architecture: The reaction model is implemented behind a species-agnostic batch recipe contract (dry eggshell mass in grams, carbonate fraction, acetic acid concentration in g/L, and acid volume in liters) alongside conditional flake edge geometry, species scaling, and salinity dilution primitives verified in both the Server and IoT algorithm libraries. This architecture explicitly accommodates supplementary clean avian feedstocks—specifically quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells—once lot-specific composition, kinetic/creep behavior, and titration accuracy are empirically validated under the multi-species validation gate. Within the planned thesis budget (Ledger 1), only the chicken eggshell and cane vinegar profile will be tested, across thirty planned paired batches.

6. Backend Services and Data Persistence: A Python 3.12+ and FastAPI backend server exposing a REST API, persisting accounts, devices, batches, measurements (ph, electrical conductivity (µS/cm), temperature (°C)), and durable device telemetry (persistent telemetry records via the IoT telemetry ingestion endpoint, storing an unsigned 32-bit CRC-32 record checksum as a 64-bit integer with idempotent device, batch, and sequence unique constraints committed before durable acknowledgment) in PostgreSQL 17, while keeping the server algorithm replay endpoint strictly stateless (500-sample cap) and keeping the legacy simulator telemetry route gated at HTTP 409 for physical devices. Planned pre-field schema extensions add mass (g), concentration estimates, titration reference records, batch labels, collection point records, and eggshell contribution records tables alongside optional TimescaleDB hypertable indexing for continuous 1 Hz reaction curves.

7. On-Device HMI and Administrative Web Commissioning Dashboard: An embedded LVGL touchscreen interface (800x480 on legacy SingleNode Sunton; 480x320 on governing DualNode Node 2) for local hardware operation and live diagnostics (with runtime calibration and the operator completion-confirmation UI queued for Phase 2 integration under the operator UI readiness gate), complemented by the implemented React 19 and Vite web commissioning dashboard used by system administrators and laboratory operators for device credential provisioning, stateless algorithm sandbox replay testing, release management, and batch inspection.

8. Target Mobile Application, Notification, and Dosing Guidance: A cross-platform React Native (0.88.1 / Expo ^58.0.26) mobile client scaffold targeting Android (minimum SDK API Level 24 and target API Level 36). It currently integrates read-only native bearer-token authentication, organization listing, and batch record counts while still seeded in local sandbox state with legacy mock parameters (21-day cycle, 360 g shell, 450 mL acid, 5.72 g/L, 1:42 mix ratio) awaiting Phase 2 live REST sync and 134.2 g / 4.0 L / 12.76 g Ca/L / 1:500 parameter alignment. Firebase Cloud Messaging (FCM) push notifications remain marked as simulation-only, and barangay collection-point and shell-contribution tracking are planned Phase 2 pre-field extensions pending mobile client integration.

   For community gardeners, the completed system delivers batch-ready alerts and presents each batch's titrated or estimated concentration alongside a computed dilution ratio. The working figure of 1:500 (2,000 L nominal / **2,004 L exact** ready-to-use spray per 4.0 L batch, dilution factor D = 501) is an untested practitioner dilution. It supplies about 25.5 mg Ca/L, which is 43 to 85 times weaker than the 1,083 to 2,167 mg Ca/L range reported as effective for foliar calcium chloride on tomato (Wu et al., 2025), so no crop benefit is claimed for it. Crop-specific target concentrations are added only after the Objective 7 seedling test and later trials support them. The fixed 1:500 recipe itself carries no added safety margin and is used only with a titrated batch. For an estimated batch, the dose calculator instead applies a nominal 15 percent safety factor (1.15 * C(hat)) over the <= 10% MAPE bound; under Gaussian errors at MAPE = 10% (sigma ~ 12.53%, 95% LoA ~ ±24.6%), a static 1.15x factor leaves a one-sided exceedance risk of about 14.9% (error expressed relative to the true concentration) unless empirical titration bias and precision support a run-specific k-sigma margin (Objective 4 requires 95% Bland-Altman LoA within ±15% or ±1.91 g Ca/L nominal; if this is exceeded, the criterion fails and the estimate is not used for dosing). To ensure equitable community access for gardeners without compatible smartphones, every dispensed container carries a physical printed bottle label and laminated barangay dosing card showing batch ID, titrated/estimated g Ca/L, and crop dilution ratios.

9. Validation Program: Thirty independent automated validation batches titrated in triplicate by the Patton-Reeder (CAS 3737-95-9) EDTA complexometric method as ground truth (90 titrations), drawn from thirty-five automated research batches in total of which five are commissioning and blank runs; n = 5 matched split-lot manual-versus-automated comparison batches; and a replicated four-week, 50-pot Randomized Complete Block Design (RCBD) tomato seedling test of leaf safety and early growth, comparing leaf spray with soil application at equal calcium per plant against a water control and a commercial calcium leaf spray.


**1.4.2 Delimitations**

The researchers intentionally bounded the study by the following author-chosen parameters:

1. Feedstock and acid reagent specification. Only the waste chicken eggshell and cane vinegar chemistry will be tested in the planned thirty-batch laboratory program within Ledger 1 funding (₱2,168.25 cash headroom plus ₱1,514.93 uncommitted contingency cannot absorb additional thirty-batch EDTA campaigns for supplementary species). The primary baseline, whose validation is pending, uses waste chicken eggshells (*Gallus gallus domesticus*) collected from local food-service establishments, bakeries and canteens. Supplementary clean avian eggshells—specifically Japanese quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*)—are architecturally supported and stoichiometrically verified in the Server and IoT algorithms (stoichiometry, flake edge geometry, species scaling, salinity dilution; see the Multi-Species Feasibility Cross-Examination), as corroborated by quail calcium acetate synthesis (Menglieva et al., 2024) and comparative 2021–2025 avian shell studies (Gautron et al., 2021; Kalbarczyk et al., 2022; Zhang et al., 2022; Fu et al., 2023; Kalaycı et al., 2025; Nowaczewski et al., 2025; Wang et al., 2025). However, duck and quail remain gated under the multi-species validation gate and excluded from enabled operational profiles pending separate empirical validation because duck shell ultrastructure, organic matrix, and calcium deposition vary across breeds and age (Zhang et al., 2022; Fu et al., 2023; Wang et al., 2025), thicker duck shells (0.475 mm is an uncited planning assumption used for scaling; the cited duck studies measured about 0.31 to 0.36 mm) and outer cuticle barriers (described for chicken eggs by Kulshreshtha et al., 2021, and Mahato et al., 2024; a delaying effect on duck shell is an untested assumption) conditionally rescale cycle duration to roughly 63 to 89 hours (exceeding the 30-hour load-cell creep baseline), and MgCO3 evolution alters the Ca/CO2 mass ratio. Salted duck eggs (*itlog na maalat*, which absorb significant NaCl per Mopera et al., 2021; Li et al., 2022; Wongnen et al., 2023; Wang et al., 2024; corroborated by earlier microstructure work by Kaewmanee et al., 2009), pidan/century eggs, tissue-contaminated *balut* shells, other uncharacterized avian shells (e.g., ostrich), and non-eggshell calcium materials (animal bone, clam shell, oyster shell) are strictly excluded.

   Regarding shell color and composition, white and brown chicken eggshells are equally valid inputs and are treated identically, because brown pigmentation arises mainly from protoporphyrin IX (a porphyrin precursor, not iron-containing heme) while the underlying mineral phase of both is calcite (H. Wang et al., 2023; Kalaycı et al., 2025). Design calculations assume commercial chicken eggs averaging 57.5 grams with a shell fraction of approximately 10.5 percent of egg mass, consistent with the 56.77 to 66.20 gram range measured across genotype and hen age by Wegner et al. (2026), and a calcium carbonate content of 95 percent by mass, against the approximately 94 percent calcium carbonate summarized from earlier work by Kalaycı et al. (2025) alongside about 1 percent magnesium carbonate, 1 percent calcium phosphate and 4 percent organic matter. Because the proteinaceous inner membrane contributes non-carbonate mass, shells are stripped of membrane (or adjusted via a lot-specific dry membrane tare fraction) and oven-dried before weighing into dry eggshell mass (g).

   Regarding acid reagent specificity, extraction will be tested only with clear, filtered commercial Philippine cane vinegar (*Suka ng Tubo*) at a nominal 4.5 percent w/v acetic acid (assayed per lot by NaOH titration under the vinegar acidity validation gate as the primary verification control, operating within an assumed 4.0 to 5.0 percent w/v retail range that must be confirmed on the purchased lots). Vinegar strength varies widely: Rahouma (2025) titrated thirteen commercial vinegars sold in Libya and found 1.14 to 5.74 percent by weight, including 5.14 percent in the one cane vinegar. Percent by weight and percent w/v must not be interchanged without density. Because the equilibrium model predicts a finished pH of about 5.16 at 5.0 percent w/v, below the 5.20 drain limit, any lot assayed above 4.5 percent w/v is diluted with clean water to 4.5 percent before charging. Glacial and synthetically concentrated acetic acid, industrial-grade reagents, cloudy/unfiltered or spiced vinegars (such as *pinakurat*), and specialty or flavored vinegars such as coconut, apple cider or balsamic, which carry residual sugars, suspended solids, and uncalibrated organic acids, are explicitly excluded from the reactor's operational scope. Where the Financial Feasibility study retains a concentrated-acid case at higher w/v, it does so solely as an economic sensitivity scenario that is expressly not adopted, and that scenario lies outside the operational envelope defined here.

2. Single 4.0-liter prototype unit. The prototype processes approximately one to five liters per batch; every costed evaluation run in this study standardizes on the 4.0-liter working volume in a 5.0-liter vessel (20 percent freeboard for foaming) described in Financial Feasibility (2,000 L nominal / **2,004 L exact** ready-to-use spray at the untested 1:500 working dilution, D = 501), and the study constructs, calibrates and validates one reactor unit only. Industrial production, continuous-flow operation, and multi-reactor deployment are outside the study, and any barangay-scale figures reported are projections derived from prototype data rather than demonstrated throughput. The six-unit clustered configuration appearing in the Financial Feasibility, Market Feasibility and Cost-Benefit analyses is an illustrative scale-up scenario, included to establish whether the design's unit economics improve under replication; it is neither constructed, procured nor deployed within the scope of this study.

3. Single-crop tomato seedling test. The agronomic evaluation is bounded to a controlled four-week test on tomato seedlings (*Solanum lycopersicum*, determinate tomato) in 50 small pots arranged in a Randomized Complete Block Design. It measures leaf safety and early growth only. It does not measure fruit yield, blossom-end rot, or value retention against commercial products, and it does not establish effects under field conditions; these require a future full-season trial in larger containers.


**1.4.3 Limitations**

The system and methodology are subject to the following technical, analytical, and operational constraints:

1. The product is a calcium nutrient source and not a liming agent. Dissolving calcium carbonate in acetic acid consumes the carbonate that gives limestone its acid-neutralizing capacity. The output supplies calcium as a plant nutrient and is not expected to raise soil pH in the manner of agricultural lime. Acetate that soil microbes break down can have a small alkaline effect, which this study does not measure or claim. The system is aimed at calcium supply, not at the acidity itself.

2. Concentration is estimated rather than directly measured. The system infers calcium concentration from mass loss and pH and does not perform an on-board chemical assay. Its accuracy claim extends only as far as the reported agreement with EDTA titration across the validated concentration range.

3. Gravimetric tracking cannot by itself distinguish evaporation from carbon dioxide, nor can raw CO2 mass escape capture transient aqueous dissolved inorganic carbon (DIC) and headspace gas holdup without Henry's-law and mass-balance accounting (the mass-balance validation gate). Measured mass loss includes evaporation of water and acetic acid alongside evolved carbon dioxide, and commercial vinegar is largely water, so over a batch lasting a day or longer the evaporative term is not negligible. It is corrected by a blank baseline run whose evaporation rate is referenced to measured liquid temperature and ambient humidity and integrated over the elapsed batch, but the correction is empirical rather than first-principles: it transfers only across conditions resembling the blank run, and the residual after correction is the dominant contributor to the soft sensor error budget and is reported as such rather than absorbed into the headline accuracy figure. Foam ejection or mechanical vibration will still corrupt individual readings, which is why sampling is gated by a motion-disturbance flag and post-disturbance settling window and a median pre-filter precedes state estimation.

4. The system requires uninterrupted mains power to log a continuous reaction curve. Battery backup and uninterruptible power supply integration are not built into the reactor chassis (requiring an external **500 VA uninterruptible power supply [UPS]** on site—never a bare Automatic Voltage Regulator [AVR], with Base CAPEX ₱14,588.00 assuming an existing municipal UPS vs. ₱16,088.00 for Year-0 UPS capitalization—sustaining ~2–4 h practical blackout ride-through after inverter quiescent tare and tropical SLA aging), and a reaction interrupted by an extended power failure cannot be reconstructed until persistent power-outage reboot recovery is implemented under the power-recovery readiness gate. Network outages, by contrast, are tolerated on DualNode Node 1 only up to the SD-primary bounded FIFO ceiling (4,096 records, or approximately 68.27 hours at the 60 s persistent log cadence, which covers the 24–29 hour stirred literature benchmark but may not cover a slower unstirred batch); if the MicroSD card is absent or unmounted (including on the legacy SingleNode build without SD integration), the 50-record RAM fallback saturates after 50 minutes at the 60 s cadence and overwrites/drops excess unacknowledged records (dropped-packet overflow counters).

5. The reactor is an academic prototype for controlled indoor use. It is not weatherproofed, is not certified for unattended industrial deployment, and carries no regulatory certification for the commercial manufacture or sale of fertilizer products.






**CHAPTER 2**

**REVIEW OF RELATED LITERATURE AND COMPARISON OF SYSTEMS**

This chapter presents the review of related literature and studies. The researchers conducted a structured desk review, not a registered systematic review, of peer-reviewed journal articles, conference proceedings, technical standards, and institutional datasets directly relevant to the research problem.


**2.1 Review of Related Literature**

The review of related literature examines the facts, principles, algorithms, and theories on which Eggsfert depends: the chemistry by which eggshell calcium carbonate is converted into plant-available calcium acetate, the analytical principle that permits the extent of that reaction to be measured gravimetrically, the algorithmic basis for estimating an unmeasurable concentration from measurable signals, and the agronomic evidence on whether such products benefit crops. Primary supporting sources are drawn predominantly from peer-reviewed journals and conference proceedings published within the 2021–2026 recency window, complemented by statutory/regulatory instruments and clearly separated pre-2021 foundational works (e.g., U.S. Environmental Protection Agency [EPA], 1983; Bland & Altman, 1986).




**2.1.1 Foreign Literature**

Strelec et al. (2023) characterized the conversion of eggshell waste into calcium acetate using dilute acetic acid, establishing the quantitative basis for the reaction on which Eggsfert operates. Treating wet eggshell waste with 10 percent acetic acid at room temperature under stirring at 500 revolutions per minute for three hours produced 111.41 ± 2.13 grams of calcium acetate monohydrate per 100 grams of wet shell, a chemical yield of 79.16 ± 1.98 percent, at a conversion rate of 22.22 grams per liter-hour. The authors also recovered the eggshell membrane as a usable by-product. Significantly for the present study, the authors determined the completion of the dissolution by inspecting the vessel visually every fifteen minutes and taking completion at the three-hour mark, which demonstrates that even in a controlled laboratory setting the endpoint of this reaction is established by human observation rather than by instrument.

*Source: Eggshell-Waste-Derived Calcium Acetate, Calcium Hydrogen Phosphate and Corresponding Eggshell Membranes. Published in Applied Sciences, Volume 13, Issue 13, Article 7372, 2023.*

*URL: https://doi.org/10.3390/app13137372*

Silva et al. (2026) determined the most efficient processing route for obtaining calcium acetate from eggshell waste, and confirmed that ordinary commercial vinegar containing four to five percent acetic acid is sufficient to drive the conversion without laboratory-grade reagents. Comparing three configurations, the authors found that complete dissolution required approximately twenty-nine hours in an open system at room temperature with stirring at 1,000 revolutions per minute, approximately six and a half hours using a Soxhlet extractor at 90 degrees Celsius, and four and a half hours using a spherical condenser at 90 degrees Celsius, with comparable membrane by-product yields across all three. As with earlier work, completion was defined as the point at which the eggshell pieces had visibly dissolved. The authors used about 40 percent less shell than the acid could dissolve and stirred strongly, whereas Eggsfert plans only about 15 percent spare acid and little or no stirring, so twenty-nine hours may be optimistic for an Eggsfert batch. Taken together with Strelec et al. (2023), this establishes both that the reaction is feasible with household-grade acid and that the determination of its endpoint remains an unaided visual judgment in the current literature.

*Source: Determination of the Processing Route for Obtaining Calcium Acetate from Eggshell Waste. Published in Sustainability, Volume 18, Issue 3, Article 1448, 2026.*

*URL: https://doi.org/10.3390/su18031448*

Menglieva et al. (2024) demonstrated the viability of substituting poultry-sector waste for quarried limestone in the manufacture of calcium acetate. Treating 50 grams of quail eggshells with a 10 percent acetic acid solution yielded 60.09 grams of calcium acetate monohydrate, a maximum chemical transformation yield of 76 percent, and X-ray diffraction supported the identification of the product as calcium acetate, with a crystallinity of 72.57 percent. Crystallinity is not a measure of purity. The study supports quail shell as a raw material for this salt; the calcium content of an Eggsfert batch still has to be measured by titration.

*Source: The Technology of Green Synthesis of Calcium Acetate from Quail Egg Shells. Published in BIO Web of Conferences, Volume 82, Article 04001, 2024.*

*URL: https://doi.org/10.1051/bioconf/20248204001*

Extending gravimetric soft-sensing beyond chicken eggshells to quail (*Coturnix japonica*) and duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells requires accounting for species-level mineral, microstructural, and contamination differences documented in verified 2021–2025 avian biomineralization and food-science literature. Gautron et al. (2021) reviewed avian eggshell biomineralization and confirmed that while calcite predominates across avian taxa, shell thickness, pore architecture, organic matrix proteins, and minor mineral inclusions vary substantially by species. Kalbarczyk et al. (2022) comparatively characterized quail, hen, duck, and pigeon eggshells (with and without membranes) as calcium precursors, establishing both their common calcium-carbonate utility and their distinct inter-species structural profiles. Focusing specifically on ducks, Zhang et al. (2022) quantified age-dependent physical properties, ultrastructure, and calcium deposition in commercial laying ducks, Fu et al. (2023) established significant relationships between organic matrix fractions and shell properties in Muscovy ducks (*Cairina moschata*), and Wang et al. (2025) demonstrated shell-color-linked differences in duck eggshell strength—confirming inter-breed variability across duck varieties without relying on fixed defaults. Similarly, Nowaczewski et al. (2025) documented physical and biochemical shell variation across Japanese quail (*Coturnix japonica*) color morphs, confirming that species- and lot-specific characterization is required before enabling fixed kinetic presets. Regarding surface transport barriers, Kulshreshtha et al. (2021) and Mahato et al. (2024) characterized the eggshell cuticle as a primary outer physical and chemical layer governing surface permeability in chicken eggs. Earlier work on waterfowl shells examined antimicrobial proteins and lipid-soluble cuticle extracts (Wellman-Labadie et al., 2008, 2010). Whether the duck cuticle delays wetting by dilute acetic acid was not tested in any of these studies and remains an untested assumption here. Finally, in the Philippine context where duck eggs are heavily processed into *itlog na maalat* (salted eggs), Mopera et al. (2021) measured 1.03 percent sodium chloride in salted Philippine mallard duck eggs, while Li et al. (2022), Wongnen et al. (2023), and Wang et al. (2024) reviewed and quantified sodium chloride diffusion pathways across duck eggshell barriers during brining (corroborated by earlier salting microstructure work by Kaewmanee et al., 2009), establishing why salted and tissue-contaminated *balut* shells must be excluded from enabled reactor profiles unless validated desalination and ion-specific Na+/Cl- assays confirm crop-safe salinity after dilution.

*Primary Supporting Sources (2021–2025):*

- *Fu et al. (2023):* *Poultry Science*, 102(9), Article 102836. https://doi.org/10.1016/j.psj.2023.102836
- *Gautron et al. (2021):* *BMC Molecular and Cell Biology*, 22(1), Article 11. https://doi.org/10.1186/s12860-021-00350-0
- *Kalbarczyk et al. (2022):* *Materials*, 15(3), Article 934. https://doi.org/10.3390/ma15030934
- *Kulshreshtha et al. (2021):* *Foods*, 10(11), Article 2559. https://doi.org/10.3390/foods10112559
- *Li et al. (2022):* *Foods*, 11(19), Article 2949. https://doi.org/10.3390/foods11192949
- *Mahato et al. (2024):* *Poultry Science*, 103(3), Article 103428. https://doi.org/10.1016/j.psj.2024.103428
- *Mopera et al. (2021):* *Food Research*, 5(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025
- *Nowaczewski et al. (2025):* *Animal Science Papers and Reports*, 43(2), 203–214. https://doi.org/10.2478/aspr-2025-0014
- *Wang et al. (2024):* *Sustainable Food Technology*, 2(5), 1409–1427. https://doi.org/10.1039/d4fb00129j
- *Wang et al. (2025):* *BMC Genomics*, 26(1), Article 410. https://doi.org/10.1186/s12864-025-11452-w
- *Wongnen et al. (2023):* *Foods*, 12(11), Article 2261. https://doi.org/10.3390/foods12112261
- *Zhang et al. (2022):* *Poultry Science*, 101(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

*Other Supporting Studies (Pre-2021):*

- *Kaewmanee et al. (2009):* *Journal of the Science of Food and Agriculture*, 89(4), 625–633. https://doi.org/10.1002/jsfa.3492
- *Wellman-Labadie et al. (2008):* *Comparative Biochemistry and Physiology Part B: Biochemistry and Molecular Biology*, 149(4), 640–649. https://doi.org/10.1016/j.cbpb.2008.01.001
- *Wellman-Labadie et al. (2010):* *Journal of Agricultural and Food Chemistry*, 58(18), 10156–10161. https://doi.org/10.1021/jf101954g

Farasat Memar and Manteghian (2024) conducted a kinetic analysis of the acidification of calcium carbonate using acetic acid, examining the effect of temperature at 35, 45, and 50 degrees Celsius and of acid concentration from five to thirty percent by weight on the reaction rate. The reaction rate rose with both temperature and acid concentration, but at thirty percent by weight the acid was entirely consumed and calcium acetate precipitated out of solution. Applying Response Surface Methodology, the authors identified an optimum of 19.468 percent acetic acid by weight at 50 degrees Celsius, which achieved the highest reaction velocity while keeping the calcium in solution. Eggsfert works far below these strengths, at 4.5 percent w/v and near room temperature, so the study is used only to show the direction of the temperature and acid effects and the risk of precipitation in concentrated acid.

*Source: Synthesis of Calcium Acetate Nanoparticles in the Reaction of Acetic Acid with Calcite. Published in Chemical Process Design, Volume 3, Issue 2, December 2024.*

*URL: https://cpd.usb.ac.ir/article_8752.html*

Bartels et al. (2024) established the quantitative relationship between evolved carbon dioxide and carbonate content, quantifying carbonate minerals down to parts-per-million levels by measuring the mass of carbon dioxide released during thermal decomposition using thermogravimetric analysis coupled to mass spectrometry. The principle the study validates is the one on which the Eggsfert soft sensor rests: because each mole of carbonate that reacts releases exactly one mole of carbon dioxide, the mass a vessel loses as that gas escapes is directly proportional to the quantity of carbonate consumed, and therefore to the quantity of calcium brought into solution. Although the study operates at high temperature rather than at bench-scale acid dissolution, the stoichiometric relationship it exploits is independent of the mechanism by which the carbonate is decomposed.

*Source: Parts-Per-Million Carbonate Mineral Quantification with Thermogravimetric Analysis–Mass Spectrometry. Published in Analytical Chemistry, Volume 96, Issue 11, 2024.*

*URL: https://doi.org/10.1021/acs.analchem.3c03936*

Schiemer et al. (2023) developed an adaptive soft sensor for the real-time monitoring of a chemical conjugation reaction, addressing the twin problems of high experimental noise and model uncertainty. The authors implemented an Extended Kalman Filter to fuse discrete sensor measurements with the continuous predictions of a kinetic model, updating the estimated reaction state at each step rather than relying on either source alone. The fused estimator reduced prediction error by up to 23 percent relative to the kinetic model used on its own, with an average improvement of 17.2 percent across the test set. This study motivates the approach taken in Eggsfert. The present Eggsfert filter is simpler: it smooths the mass-loss signal and its rate without a kinetic model, so the error reduction reported by Schiemer et al. cannot be assumed to transfer. Adding a kinetic model remains later work.

*Source: An Adaptive Soft-Sensor for Advanced Real-Time Monitoring of an Antibody-Drug Conjugation Reaction. Published in Biotechnology and Bioengineering, Volume 120, Issue 7, pages 1914–1928, 2023.*

*URL: https://doi.org/10.1002/bit.28428*

Sainz-Hernández et al. (2026) reviewed the valorization of eggshell waste for sustainable agriculture, synthesizing its applications, recent nanotechnology advances, and its place within circular bioeconomy thinking. The review establishes that about 8.59 million metric tons of eggshell residue are generated worldwide each year, that this residue is predominantly calcium carbonate in the calcite form, and that its conversion into plant-available calcium is a recognized route to agricultural value rather than a novel proposition. The review therefore situates Eggsfert within an established field and shows that the global supply of the raw material is large.

*Source: Eggshell Waste Valorization for Sustainable Agriculture: Applications, Nanotechnology Advances, and Circular Bioeconomy Perspectives. Published in Clean Technologies, Volume 8, Issue 3, Article 69, 2026.*

*URL: https://doi.org/10.3390/cleantechnol8030069*


**2.1.2 Local Literature**

Argonza et al. (2023) conducted a comparative study in the Philippines on the effect of eggshell tea, a liquid preparation produced by steeping eggshells in water, on *Capsicum annuum* or bell pepper. The researchers tested four mass-per-volume concentrations, namely 0 percent, 2 percent, 4.5 percent, and 7 percent, measuring plant height, leaf surface area, and growth rate. The 4.5 percent concentration produced the fastest and healthiest growth, whereas the 7 percent concentration caused over-fertilization expressed as leaf yellowing, damage, and curling. Crucially, plain aqueous eggshell tea differs chemically from acetic-acid-extracted water-soluble calcium (calcium acetate) and does not provide an equivalent bioavailable calcium-ion dose curve; rather, Argonza et al. (2023) provide a local empirical caution that uncalibrated homemade eggshell preparations can injure crops when over-applied, motivating Eggsfert's concentration measurement and conservative dilution guidance.

*Source: A Comparative Study on the Effects of Varying Concentrations of Eggshell Tea Fertilizer on Capsicum annum (Bell Pepper). Published in Sinaya: A Philippine Journal for Senior High School Teachers and Students, Volume 2, Issue 1, pages 173–199, 2023.*

*URL: https://doi.org/10.59588/3027-9283.1058*

Laborte and Hitalia (2025) conducted a field trial at the SEAIT Agricultural Research Center in Tupi, South Cotabato, from February to May 2025, comparing calcium sources and application methods on tomato using a four-by-two factorial arrangement in a Randomized Complete Block Design with three replications. Testing commercial calcium nitrate against the organic sources eggshell and snail shell, applied both as powder and as extract, the study found that blossom-end rot was less frequently observed on tomatoes treated with the organic calcium sources, with accompanying improvements in fruit firmness, total soluble solids, marketable fruit weight, and yield, and reported a highest return on investment of 323.97 percent against 155.79 percent for the untreated control. The extract was prepared with brown rice vinegar and applied at one part in one hundred, 250 milliliters per plant, so it is the closest published crop evidence for an eggshell and vinegar preparation. It does not show that the much weaker Eggsfert working dilution would have the same effect. The authors explicitly observe that there is a lack of locally available scientific research on mitigating this disorder using biological calcium sources in the Philippines, which supports the research gap the present study addresses.

*Source: Effects of Various Calcium Sources and Application Methods on the Growth, Yield, and Fruit Quality of Tomato (Solanum lycopersicum L.). Published in International Journal of Biosciences, Volume 27, Issue 6, pages 251–272, December 2025.*

*URL: https://doi.org/10.12692/ijb/27.6.251-272*

Vasquez et al. (2024) evaluated eco-friendly soil neutralizers, specifically pulverized eggshells and clam shells, for correcting the acidity of rice field soils in Leyte, Philippines. Mixing the pulverized shell material with soil produced a significant adjustment of pH toward the neutral range, reaching a mean of 7.71 after seven days, close to the 7.84 of a commercial neutralizer. The study shows that ground shell can neutralize an acidic Philippine rice soil. It did not measure local eggshell supply or crop response. It is important to note that this study applies the material as a solid soil amendment acting on soil pH, whereas Eggsfert dissolves the same calcium and delivers it in liquid form, to be tested on leaves and in soil; the two therefore address different agronomic routes to the same underlying calcium resource.

*Source: Evaluating Eco-Friendly Soil Neutralizers: The Use of Pulverized Eggshells and Clam Shells in Enhancing Rice Field Soil Acidity. Published in EDUCATUM Journal of Science, Mathematics and Technology, Volume 11, Issue 1, pages 101–109, 2024.*

*URL: https://doi.org/10.37134/ejsmt.vol11.1.10.2024*




**2.2 Review of Related Studies**

The review of related studies surveys existing systems, projects, and applications that share technical ground with Eggsfert, so that the proposed system can be positioned against what has already been built. The systems reviewed fall into three groups: automated instruments that determine a chemical endpoint or concentration without human observation, which is the function Eggsfert contributes; automated reactors and dosing controllers that process a liquid medium under microcontroller supervision; and applications that translate a measured value into a dosing instruction for an end user.


**2.2.1 Foreign Studies**

**Title: Automated System for Performing pH-Based Titrations**

*Authors: Naga P. D. Boppana, Robyn A. Snow, Paul S. Simone, Gary L. Emmert, and Michael A. Brown*

**Reference:** Boppana, N. P. D., Snow, R. A., Simone, P. S., Emmert, G. L., & Brown, M. A. (2023). Automated system for performing pH-based titrations. *Instrumentation Science & Technology*, *51*(5), 574–590. https://doi.org/10.1080/10739149.2023.2180031

Description: This study developed a low-cost, open-source automatic titrator built from a Raspberry Pi single-board computer, a stepper-motor-driven syringe pump for titrant delivery, and a pH electrode, and validated it for potentiometric alkalinity titrations at a working water treatment plant, achieving analyte recoveries between 92 and 104 percent. The system replaces the operator's judgment of the endpoint with a computed determination from the logged pH curve, demonstrating that an inexpensive microcontroller platform can perform an analytical determination to a standard acceptable for operational use. Among the studies reviewed, this is the closest analogue to the measurement function of Eggsfert. The difference in approach is instructive: Boppana et al. add titrant and locate the endpoint of that titration, whereas Eggsfert observes a reaction it is not titrating and infers the concentration of the product from mass loss and pH, then validates that inference against exactly the kind of titration this study automates.

**Title: Calcium Determination by Complexometric Titration with Calcein Indicator Using Webcam for Endpoint Detection**

*Authors: Alexander Shyichuk, Dorota Ziółkowska, Jan Lamkiewicz, and Maria Kowalska*

**Reference:** Shyichuk, A., Ziółkowska, D., Lamkiewicz, J., & Kowalska, M. (2025). Calcium determination by complexometric titration with calcein indicator using webcam for endpoint detection. *Water*, *17*(12), Article 1757. https://doi.org/10.3390/w17121757

Description: This study automated the endpoint detection of an EDTA complexometric titration for calcium specifically, replacing the analyst's visual judgment of the indicator color change with a webcam that continuously monitors the hue of the solution, achieving a standard deviation as low as 0.1 micromole. The work is directly relevant because calcium is the analyte and EDTA complexometric titration is the same reference method Eggsfert adopts for validation in Section 3.2.1. It establishes that the perceptual step in calcium determination can be replaced by a computed signal, which is the general principle Eggsfert applies to the reaction itself rather than to the titration. Where Shyichuk et al. instrument the laboratory reference method, Eggsfert instruments the production process and uses the reference method to test its estimate.

**Title: Smart Processing of Organic Waste into Liquid Fertilizer: Automation, Sensor Validation and System Performance Assessment**

*Authors: Sukma Nur’Aden, Ahmad Fauzan Adziimaa, and Putri Yeni Aisyah*

**Reference:** Nur’Aden, S., Fauzan Adziimaa, A., & Aisyah, P. Y. (2025). Smart processing of organic waste into liquid fertilizer: Automation, sensor validation and system performance assessment. In *2025 Eight International Conference on Vocational Education and Electrical Engineering (ICVEE)* (pp. 120–126). IEEE. https://doi.org/10.1109/ICVEE66651.2025.11281403

Description: This study designed and validated an automated reactor that converts organic waste into liquid organic fertilizer, using real-time pH and temperature sensors to monitor the breakdown of the waste and to shorten the production cycle, with sensor validation and a system performance assessment. Only the abstract could be read. It is the closest reviewed precedent for the overall shape of Eggsfert: a sensor-instrumented reactor that turns a waste stream into a liquid agricultural input. Eggsfert differs in the feedstock and chemistry, in adding load-cell gravimetric telemetry alongside pH and temperature, and in reporting a calcium concentration for each finished batch rather than only monitoring process conditions.

**Title: Design of a Smart Hydroponics Monitoring System Using an ESP32 Microcontroller and the Internet of Things**

*Authors: Anees Abu Sneineh and Arafat A. A. Shabaneh*

**Reference:** Abu Sneineh, A., & Shabaneh, A. A. A. (2023). Design of a smart hydroponics monitoring system using an ESP32 microcontroller and the Internet of Things. *MethodsX*, *11*, Article 102401. https://doi.org/10.1016/j.mex.2023.102401

Description: This study built an ESP32-based platform that integrates total dissolved solids, pH, water level, and temperature sensors to track nutrient solution quality in real time, and that automatically actuates water, phosphoric acid, and fertilizer pumps to correct imbalances, while also permitting manual dosing through a smartphone interface. The system successfully regulated nutrient concentration and pH without continuous human supervision. It shows that an ESP32 can close a sensing-to-actuation loop on a liquid chemical medium, which is the same control pattern Eggsfert targets for controlled acid dosing and candidate endpoint gating (with physical drain actuation compile-time disabled until hardware and safety release gates close). Eggsfert extends the pattern by computing a derived quantity, the calcium concentration, rather than acting only on directly measured setpoints.

**App Name: Simple Fertilizer Calculator**

*Developer: Yeong Han Lau (bealc.com)*

**Reference:** Lau, Y. H. (n.d.). *Simple Fertilizer Calculator* [Mobile application]. Google Play Store. Retrieved November 28, 2026, from https://play.google.com/store/apps/details?id=com.bealc.fertilizercalculator

Description: Simple Fertilizer Calculator is a mobile application that computes the quantity of liquid fertilizer required in a stock tank to achieve a target concentration in parts per million, taking as input the target concentration, the tank volume, the injector ratio, and the nutrient analysis of the fertilizer. It is included here as the concept source for the dosing interface of the Eggsfert mobile application. The essential limitation it illustrates is that such a calculator can only be as accurate as the concentration the user enters, and for a home-prepared water-soluble calcium that figure is not known. Eggsfert is designed to close that loop by publishing each batch's estimated or titrated calcium concentration to its backend, from which the mobile application generates a concentration label and a computed dilution ratio rather than asking the user to supply a value they cannot obtain.


**2.2.2 Local Studies**

**Title: Development of an IoT-Based Intensive Aquaculture Monitoring System with Automatic Water Correction**

*Authors: Lean Karlo S. Tolentino, Celline P. De Pedro, Jatt D. Icamina, John Benjamin E. Navarro, Luigi James D. Salvacion, Gian Carlo D. Sobrevilla, Apolo A. Villanueva, Timothy M. Amado, Maria Victoria C. Padilla, Gilfred Allen M. Madrigal, and Lejan Alfred C. Enriquez*

**Reference:** Tolentino, L. K. S., De Pedro, C. P., Icamina, J. D., Navarro, J. B. E., Salvacion, L. J. D., Sobrevilla, G. C. D., Villanueva, A. A., Amado, T. M., Padilla, M. V. C., Madrigal, G. A. M., & Enriquez, L. A. C. (2021). Development of an IoT-based intensive aquaculture monitoring system with automatic water correction. *International Journal of Computing and Digital Systems*, *10*(1), 1355–1365. https://doi.org/10.12785/ijcds/1001120

Description: Developed by researchers at the Technological University of the Philippines, this system monitors six water quality parameters in Nile tilapia tanks using an Arduino Mega for acquisition and a Raspberry Pi for processing and transmission over LoRaWAN to a web application. When a reading falls outside its threshold the system automatically actuates a correcting device: a motor that dispenses sodium bicarbonate solution to raise pH, a solenoid-valve water pump for replacement, and a heater. The controlled setup achieved a 30.70 percent weekly fish growth rate against 20.76 percent in the conventional setup, with no fish kills. This is the closest Philippine analogue to Eggsfert: a sensor-triggered chemical dosing loop on a liquid medium, reported through a web interface. Eggsfert differs in that its dosing serves a chemical extraction rather than a corrective set point, and that it reports the concentration of the liquid it produces.

**Title: IoT-Based Monitoring and Automatic Fertilizer for Olmetie Lettuce Growth in Greenhouse Environments**

*Authors: Yuri Christian Santiago, Ericson Forbes, Ira Monica Sial, Hannah Shamira P. Santonil, Dhon Niño B. Canela, and Ronaldo C. Maaño*

**Reference:** Santiago, Y. C., Forbes, E., Sial, I. M., Santonil, H. S. P., Canela, D. N. B., & Maaño, R. C. (2025). IoT-based monitoring and automatic fertilizer for Olmetie lettuce growth in greenhouse environments. *IOP Conference Series: Earth and Environmental Science*, *1572*(1), Article 012020. https://doi.org/10.1088/1755-1315/1572/1/012020

Description: Researchers at the Manuel S. Enverga University Foundation built an IoT-based protective greenhouse cultivation system in Kopia-Sipag Farmers' Village, Lucban, Quezon, in which a microcontroller-driven sensor array tracks microclimate conditions including temperature, humidity, and soil moisture and automates liquid fertilizer sprinkling, with monitoring surfaced through cloud and mobile dashboards. Community participants gave an awareness score averaging 3.40 on a five-point scale and a score of 4.40 for their perception of greenhouse technology. The study shows that such a system can be built locally and that this community viewed it favorably. Eggsfert adopts the same pattern of capturing sensor data, processing it, and surfacing it through an interface, and adds deterministic candidate endpoint evaluation at chemical equilibrium (with physical drain actuation gated pending safety sign-off).

**Title: Design and Architecture of BenguetFresh: An IoT-Enabled Data-Driven System for Sustainable Agriculture**

*Authors: Reygorio E. Palileng, Maria Vekka Katrina A. Ridon, and Thelma Domingo-Palaoag*

**Reference:** Palileng, R. E., Ridon, M. V. K. A., & Domingo-Palaoag, T. (2024). Design and architecture of BenguetFresh: An IoT-enabled data-driven system for sustainable agriculture. *Journal of Electrical Systems*, *20*(4s), 736–742. https://doi.org/10.52783/jes.2095

Description: BenguetFresh is a microcontroller-based precision agriculture platform developed for farmers in Benguet province, combining real-time environmental sensing with a data-driven decision support layer and designed with explicit reference to Philippine Good Agricultural Practices compliance. The study is significant for Eggsfert as a documented Philippine precedent that a locally developed, low-cost sensing platform can be designed for local agricultural use. Where BenguetFresh advises on field conditions, Eggsfert applies the same architectural pattern to the preparation of an agricultural input, and adds an estimate of product strength that will be tested against titration.

**Title: AgriSmart: IoT System-Based Weather Monitoring System for Smart Agriculture in Puerto Princesa, Palawan**

*Authors: Evanrose E. Abaa, Alyssa Mier Karleen P. Vidal, and Leonardo D. Valiente*

**Reference:** Abaa, E. E., Vidal, A. M. K. P., & Valiente, L. D. (2022). AgriSmart: IoT system-based weather monitoring system for smart agriculture in Puerto Princesa, Palawan. In *2022 IEEE 14th International Conference on Humanoid, Nanotechnology, Information Technology, Communication and Control, Environment, and Management (HNICEM)* (pp. 1–6). IEEE. https://doi.org/10.1109/HNICEM57413.2022.10109581

Description: AgriSmart was developed and deployed for farmers in Puerto Princesa City, Palawan, collecting temperature, humidity, light intensity, atmospheric pressure, wind speed, and soil moisture readings and presenting them both through a smartphone application and on an on-device display. Validation against forecast weather data returned low error rates, including 2.50 percent for temperature, 1.00 percent for soil moisture, and 0.07 percent for atmospheric pressure. The study is relevant to Eggsfert as a Philippine precedent for the dual-client pattern, in which the same sensor data is presented both to a remote mobile user and locally at the device. AgriSmart is purely a monitoring system with no actuation, whereas Eggsfert adds real-time reaction-kinetic state estimation and gated candidate endpoint supervision.


**2.3 Critical Synthesis of Related Literature and Studies**

Taken together, the foreign and local literature establish four complementary pillars and a clear unresolved gap that Eggsfert addresses: (1) calcium acetate conversion from chicken and quail eggshells has been demonstrated with 10% acetic acid (Strelec et al., 2023; Menglieva et al., 2024) and, for chicken eggshell, with household-strength 4–5% vinegar (Silva et al., 2026), yet the batch-preparation routes reviewed here that state how completion was judged (Chang et al., 2013; Strelec et al., 2023; Silva et al., 2026) relied on unaided visual inspection; (2) evidence for foliar calcium is mixed, with some trials reporting less blossom-end rot, less tipburn in one of two cultivars, or better yield (Haleema et al., 2024; İkiz et al., 2024; Muche et al., 2025; Wu et al., 2025), and another reporting no benefit (Karlsons et al., 2023), while eggshell-based results come from calcium nitrate (Bhargaw et al., 2024) and from eggshell powder and a vinegar-made extract used at a much stronger dilution than planned here (Laborte & Hitalia, 2025), and unmeasured homemade eggshell extracts risk phytotoxic over-application (Argonza et al., 2023); (3) analytical endpoint automation exists for laboratory titrations (Boppana et al., 2023; Shyichuk et al., 2025) and gravimetric carbonate assay (Bartels et al., 2024), while Kalman soft sensing that includes a kinetic model has reduced estimation error in a noisy chemical process (Schiemer et al., 2023); and (4) Philippine and international ESP32/microcontroller IoT systems demonstrate local and remote telemetry and, in one community survey, favorable perception (Tolentino et al., 2021; Abaa et al., 2022; Palileng et al., 2024; Nur’Aden et al., 2025; Santiago et al., 2025), but none of the systems reviewed pairs gravimetric mass-loss soft sensing with concentration labeling and conservative crop dilution. Table 2.1 synthesizes these technical benchmarks against Eggsfert.

**Table 2.1.** Comparative Synthesis Matrix of Related Literature and Systems

| **Study** | **Domain / Feedstock** | **Sensing & Estimation Method** | **Platform & Transport** | **Reported Benchmark / Performance** | **Gap Addressed by Eggsfert** |
| --- | --- | --- | --- | --- | --- |
| Strelec et al. (2023); Silva et al. (2026) | Chicken eggshell in 4–10% acetic acid | Manual visual inspection (every 15 min / dissolution end) | Open stirred flask / Soxhlet / condenser | 79.16% yield (10%, 3 h); ~29 h open ambient at 1,000 rpm (4–5%) | Replaces subjective visual endpoint and unmeasured product strength with gravimetric soft sensing |
| Menglieva et al. (2024); Kalaycı et al. (2025) | Quail & multi-species avian shells | XRD crystallinity; thermogravimetric / compositional assay | Laboratory synthesis & characterization | 76% yield (72.57% crystallinity); ~94% chicken CaCO3 baseline | Quantifies species variance and gates supplementary quail/duck profiles under the multi-species validation gate |
| Bartels et al. (2024); Schiemer et al. (2023) | Carbonate mass loss; chemical conjugation | TGA-MS CO2 stoichiometry; Extended Kalman Filter soft sensor | Analytical lab instrument; bioprocess estimator | ppm carbonate sensitivity; up to 23% error reduction (17.2% avg) | Adapts CO2 mass-loss stoichiometry and linear Kalman filtering to low-cost ESP32-S3 load cell |
| Boppana et al. (2023); Shyichuk et al. (2025) | Alkalinity & Ca2+ complexometric titration | Automated pH electrode titrator; webcam calcein color detection | Raspberry Pi + stepper syringe; webcam | 92–104% recovery; 0.1 µmol Ca SD | Instruments the production reactor and uses Patton-Reeder (CAS 3737-95-9) EDTA titration as reference truth |
| Nur’Aden et al. (2025); Abu Sneineh & Shabaneh (2023) | Organic liquid fertilizer; hydroponic nutrients | pH, TDS, temperature, water level | Microcontroller / ESP32-based closed loop | Shortened cycle; automated nutrient pH/TDS regulation | Adds gravimetric CO2 tracking, derived [Ca] estimation, and monitoring-only actuation lockout gating |
| Tolentino et al. (2021); Abaa et al. (2022); Santiago et al. (2025) | Philippine aquaculture, weather, greenhouse lettuce | Multi-probe environmental sensing | Arduino/RPi LoRaWAN; ESP/MCU local + mobile | 30.70% vs 20.76% fish growth; 0.07–2.5% sensor error; mean awareness 3.40 on a five-point scale | Extends Philippine dual-display IoT pattern to chemical extraction with offline buffering and dosing safety |
| Argonza et al. (2023); Laborte & Hitalia (2025) | Philippine bell pepper & tomato Ca trials | Comparative concentration & RCBD field trials | Manual steeping / organic extracts | 4.5% optimal vs 7% leaf damage; return on investment up to 323.97% (control 155.79%), reduced BER | Aims to reduce the risk of over-application by stating concentration with a 15% safety margin; leaf safety is tested in Objective 7 |

**CHAPTER 3**

**DESIGN AND METHODOLOGY**


**3.1 Requirements Analysis**

Requirements analysis for Eggsfert defines the technical, physical, algorithmic, and operational parameters required to build an IoT-based reactor with automated monitoring. The system digests waste eggshell calcium carbonate (CaCO₃) using acetic acid (CH₃COOH) to produce liquid calcium fertilizer (calcium acetate, Ca(CH₃COO)₂) whose concentration is estimated by the system and checked by titration.

To optimize field operations and enforce edge autonomy, Eggsfert V1.0 adopts a Four-Tier Layered IoT Architecture. Real-time reactor diagnostics, live gauges, and physical control overrides are handled locally via an **On-Device Human-Machine Interface (HMI) Screen**, administrative commissioning and algorithm replay run on an implemented **React 19 and Vite Web Dashboard**, and remote community notifications and dosing guidance target a cross-platform **React Native Mobile Application** backed by printed bottle-label dosing cards.

**3.1.1 Requirements Elicitation and Analysis Methodology**

System requirements were elicited and synthesized using four structured methodologies:

1. **Domain Literature Review:** Evaluated the reaction kinetics and stoichiometry of calcium carbonate and acetic acid:

   CaCO₃(s) + 2 CH₃COOH(aq) -> Ca(CH₃COO)₂(aq) + H₂O(l) + CO₂(g)

   Each mole of evolved carbon dioxide (CO₂, 44.009 g/mol) corresponds stoichiometrically to one mole of solubilized calcium ions (Ca²⁺, 40.078 g/mol), establishing the mathematical foundation for gravimetric soft-sensing.


2. **On-Site Operational Workflow Analysis:** Assessed the operational constraints of barangay agricultural sites and community gardens. This established the requirement for an autonomous **On-Device HMI Screen** so local operators can view real-time pH, temperature, gravimetric mass loss, and reactor status without needing an on-site computer, alongside printed bottle-label dosing cards for gardeners without compatible smartphones.


3. **End-User Stakeholder Consultation:** Defined structured consultation protocols with barangay agricultural officers and community urban gardeners (pending formal Barangay 173 council endorsement) to specify mobile notification workflows, batch-ready alert triggers, concentration labeling (g Ca/L), and crop-specific dilution calculators.


4. **Laboratory Reference Calibration Benchmarking:** Evaluated EDTA complexometric titration protocols (U.S. Environmental Protection Agency [EPA], 1983, Method 215.2, modified in this study to use the Patton-Reeder indicator, CAS 3737-95-9) to specify the accuracy targets (<= 10% MAPE) and reference calibration datasets required to validate the soft-sensing algorithm.


**3.1.2 Layered System Architecture and Behavioral Models**


**A. Four-Tier Layered Architecture**



1. **Physical Layer (Perception, Processing, and Local HMI):**
    - **Physical Reaction Subsystem:** Holds and monitors the chemical digestion of crushed eggshell calcium carbonate by a manually charged volume of acetic acid inside a chemical-resistant 5.0 L polypropylene reaction vessel (4.0 L working volume, 20% freeboard).
    - **Sensory Acquisition Subsystem:** Samples gravimetric mass loss via a 5 kg single-point aluminum cantilever load cell paired with a 24-bit HX711 ADC, thermal variations via a waterproof DS18B20 1-Wire digital temperature probe, and solution acidity via an analog pH probe. Two verified hardware topologies govern the pH and display path:
      - *Legacy SingleNode Reference (A1 = ₱9,746.00):* Pairs a SEN0161 probe with a proposed 16-bit I2C ADS1115 ADC upgrade (behind a precision 2:1 resistor divider, 2 x 10 kOhm ±0.1%, scaling 0–5.0 V to 0–2.50 V <= 3.6 V VDD + 0.3 V abs max inside ±4.096 V PGA FSR for 0.125 mV/LSB at pin = 0.250 mV/LSB sensor-referred) and a proposed PCF8574 I2C expander on an integrated 5.0-inch 800x480 Sunton ESP32-8048S050C board. It requires **mandatory physical PCB trace cuts on GPIO 18 (load-cell data and touchscreen interrupt conflict) and GPIO 38 (load-cell clock, touchscreen reset, and drain-solenoid relay three-way conflict)** to resolve remaining expansion-header collisions in the Sunton pin map (alongside GPIO 17 and GPIO 43/44).
      - *Governing v1 Edge-Firmware DualNode Build (A1 = ₱12,246.00, +₱2,500.00 delta):* Splits a radio-free Node 1 controller from a Node 2 gateway (4.0-inch 480x320 ST7796S SPI LCD with FT6336 capacitive touch, NimBLE 5.0 BLE GATT relay, and verified-TLS HTTPS cloud sync) over 460,800 bps UART1 (binary start-of-frame header with CRC16-CCITT). Node 1 acquires pH via PH-4502C behind a 10 kOhm / 15 kOhm (0.60x) bench divider on native ADC GPIO 7, with the ADS1115 and 2:1 divider budgeted for production precision (the Node 1 pin-mapping configuration currently declares zero I2C SDA/SCL pins and the Node 1 controller lacks an ADS1115 driver and DS18B20 Automatic Temperature Compensation [ATC] in the non-blocking pH driver). Node 1 also hosts the optional ultrasonic level sensor on GPIO 1/2 (compile-gated as disabled until headspace verification), physical normally closed emergency-stop input on GPIO 8 (compile-gated as disabled until switch installation), PWM-driven agitator on GPIO 14, synchronized PWM- and relay-driven crusher motor stage on GPIO 16/15, active-LOW relays on GPIO 15/21/38 (omitting the legacy-SingleNode-only PCF8574 expander), and FSPI MicroSD on GPIO 10–13.
      - *Initial Baseline Calibration State:* Initial baseline controller task firmware ships with uncalibrated placeholder defaults (unity load-cell calibration factor and zero-millivolt neutral/acid pH endpoints), so uncalibrated probe status forces safety hold review until bench calibration values are flashed or HMI runtime calibration (operator UI readiness gate) is wired during Phase 2 load-cell and pH bench calibration.
    - **Signal Integrity Subsystem:** Protects the gravimetric channel on which the concentration estimate depends. Load cell sampling (100 Hz MCU polling of 10 Hz HX711 DRDY, 2 s publish cadence to the algorithm task) is gated by the motion-disturbance flag while the crusher motor is energized and enters a configurable settling window (60 s default in the edge and server algorithm libraries, with a 5 s target after crusher vibration settling is empirically verified under the load-cell validation gate, while noting initial baseline controller task firmware keeps the motion-disturbance flag inactive by default and batches proceed quiescently after t = 0 manual mixing until motor-activity wiring closes in Phase 2); the crusher stand is mechanically decoupled from the load cell base plate and both are seated on isolating grommets; and fresh valid readings pass through a seven-sample driver median plus five-point algorithm median filter to reject transient impulses before entering the recursive estimator. Published work shows the need for filtering of load-cell and sensor noise (Liu et al., 2022; Kok et al., 2024; Varma N et al., 2025); the filter lengths used here are design choices to be checked on the bench. A tare and a known-mass check are recorded at the start and end of every batch, and load cell thermal drift and hysteresis are characterized and compensated from the DS18B20 reading (Dizdar et al., 2022; Zhuang et al., 2024), with sustained-load creep characterized over a continuous thirty-hour loading run during commissioning (load-cell validation gate).
    - **Central Microcontroller:** Built on the ESP32-S3-N16R8 class (16 MB Flash / 8 MB PSRAM, dual-core Xtensa LX7 at 240 MHz running FreeRTOS with watchdog timers). In the SingleNode topology, Core 0/1 share acquisition, binary64 estimation, and LVGL rendering; in the governing DualNode topology, Node 1 isolates real-time 100 Hz (10 ms) safety/sensor/UART polling, SD logging, and the onboard firmware algorithm while Node 2 runs the LVGL HMI, NimBLE, and TLS uplink.
    - **Actuation Subsystem:** Controls physical processing using a 12 V, 40 RPM DC worm gear crusher motor (driven via L298N H-bridge on SingleNode or synchronized relay crusher motor stage/PWM crusher motor stage on DualNode with 60 s hard cutoff), a 12 V peristaltic dosing pump (15 s continuous-run manual bench-jog safety pulse cap, with initial 4.0 L vinegar charging performed by manual pour in v1), a PWM agitator (Node 1 GPIO 14 on DualNode, locked at 0% duty in monitoring-only mode), and a 12 V normally-closed solenoid drain valve (paralleled by a manual bypass ball valve for v1 drainage while physical actuation remains compile-time disabled in monitoring-only mode pending closure of the hardware integration, active empirical validation, and operational readiness gates).
    - **Protective Hardware Subsystem:** Flyback diodes are fitted across inductive loads so reverse electromotive force is clamped at the source; every relay input is optocoupler-isolated so switching transients cannot reach the logic ground shared by the measurement front end; and the analog supply is decoupled with parallel ceramic and electrolytic capacitors and returned separately to the regulator so conducted RFI and ADC noise from the Wi-Fi radio do not register as measurement error (Pawłowski et al., 2023; Fishta & Fiori, 2024). On the fluid side, a food-grade 80-mesh stainless-steel inline sediment filter of 177 micrometer aperture sits upstream of the solenoid valve inlet and the vessel bottom carries a 15-degree conical sump so unreacted shell fragments and membrane residue settle at the base rather than obstructing the valve seat.
    - **Local Reliability Module:** Uses a dedicated SPI MicroSD interface (FSPI GPIO 10–13 on DualNode Node 1) as the primary bounded durable FIFO queue (stored in the local binary telemetry log file, 4,096-record capacity = ~68.27 h at 60 s persistent log cadence, with crash-safe temporary-file compaction and a 50-record RAM ring fallback = 50 min at 60 s without SD). The local-storage approach follows the data logger of Ďud’ák et al. (2023); keeping control at the edge follows the general approach of Guo et al. (2024).
    - **Transport and Synchronization Protocol:** Live cloud uplink in the implemented edge firmware and backend server codebases runs over **verified-TLS HTTPS REST** (the IoT telemetry ingestion endpoint using X.509 CA validation, SNTP wall-clock gating, 256 KiB PSRAM response buffering, and 2 s–60 s exponential backoff; the backend readiness overview explicitly marks MQTT as not yet integrated, while the legacy simulator telemetry route returns HTTP 409 for physical devices and the server algorithm replay endpoint remains strictly stateless replay). In governing DualNode Node 1 firmware, 2 s (0.5 Hz) HMI telemetry publishing is decoupled from **60 s persistent batch logging** (plus immediate logging on batch start and recorded completion) into the 4,096-record SD-primary FIFO (or 50-record RAM fallback without SD). Node 2 uploads persistent batch log frames (batch identifier, sequence, elapsed time in seconds, mass in grams, pH, temperature in °C, state-machine state, validity flags, and CRC-32 record checksum) to the IoT telemetry ingestion endpoint and issues a durable log acknowledgment to advance Node 1's SD checkpoint **only** after PostgreSQL commits the telemetry record (64-bit integer CRC-32 record checksum and idempotent device, batch, and sequence unique constraint) and returns HTTP 200 durable commit confirmation with matching batch identifier, sequence, and CRC-32 record checksum (requiring non-volatile persistence under the firmware readiness gate so rebooting Node 1 sample sequence counters and Node 2 volatile local batch identifiers do not collide with the unique device-sequence constraint under HTTP 409 and stall head-of-line SD acknowledgment). Authenticated MQTTS pub/sub (Tran et al., 2024) and sending MicroSD records in blocks of 50 (a team design value; Demiroglou et al., 2023, describe a related architecture for unstable links) remain target pre-field optimizations; late-arriving timestamps are handled in order by sequence and monotonic event time (C. Wang et al., 2023; Zhang et al., 2023).
    - **On-Device HMI Screen:** Rendered via LVGL 8.x (800x480 RGB ST7262 on legacy SingleNode Sunton; 480x320 SPI ST7796S on governing DualNode Node 2) to display live reactor pH, temperature, mass-loss kinetics, concentration status, and hardware diagnostics for on-site operators.


2. **Network and Communication Layer:**
    - Uses embedded 2.4 GHz Wi-Fi to transmit telemetry over local facility access points via outbound TLS-encrypted HTTPS REST requests (using the IoT telemetry ingestion endpoint for durable batch telemetry persistence, distinct from the stateless server algorithm replay endpoint), with authenticated MQTTS reserved as a target transport upgrade. On DualNode Node 2, the BLE gateway service implements authenticated local **NimBLE 5.0 BLE GATT telemetry relay and three remote commands (emergency hold, acknowledge, and start)**, whereas cloud synchronization initialization reads Wi-Fi and API credentials read-only from pre-flashed NVS, with field BLE Wi-Fi provisioning reserved as a Phase 2 target.


3. **Cloud Application Layer:**
    - Implements asynchronous Python 3.12+ / FastAPI services in the backend server managing Argon2id password hashing, TOTP MFA, session/CSRF and bearer-token authentication, role-based access control, durable device telemetry ingestion, stateless algorithm replay verification, and durable job/notification queues (Redis + Celery).
    - Persists data in PostgreSQL 17 (including persistent telemetry records with 64-bit integer CRC-32 record checksum and device, batch, and sequence idempotency), with planned schema extensions for gravimetric mass (g) on measurements, concentration estimates, titration reference records, batch labels, and optional TimescaleDB hypertable indexing prior to 1 Hz field logging.


4. **User-Facing Interface Layer:**
    - Consists of two distinct client tiers: (a) the **implemented React 19 and Vite Web Admin / Commissioning Dashboard** serving system administrators and laboratory operators for device provisioning, stateless algorithm sandbox replay, and release oversight; and (b) the **cross-platform React Native (0.88.1 / Expo ^58.0.26) mobile client scaffold**, currently an existing StyleSheet-styled UI/scaffold repository wired to the implemented read-only native bearer API (mobile authentication, MFA policy, and organization listing endpoints) and seeded in local mock state with legacy parameters (21-day cycle, 360 g shell, 450 mL acid, 5.72 g/L, 1:42 mix ratio) awaiting Phase 2 live REST sync and 134.2 g / 4.0 L / 12.76 g Ca/L / 1:500 parameter alignment to deliver simulated/eventual FCM batch-ready alerts, concentration labels, and conservative dilution ratios to barangay officers and community gardeners—supplemented at the barangay site by printed bottle labels and laminated dosing cards.


**B. System Actor Specifications**

- **Barangay Agricultural Officer / Site Operator:** Conducts feedstock loading and batch configuration, inspects live sensor telemetry and diagnostic logs directly on the **On-Device HMI Screen**, executes authorized manual calibration or emergency stops, inspects production records on the web/mobile client, and applies printed concentration labels to dispensed containers.
- **System Administrator / Laboratory Analyst:** Provisions device credentials, audits algorithm replay diagnostics on the implemented React 19 web dashboard, enters triplicate Patton-Reeder EDTA titration reference values, and verifies Bland-Altman accuracy reports.
- **Community Urban Gardener:** Receives batch-ready notifications and views concentration labels (g Ca/L, marked as estimated or titrated) and crop dilution guidelines via the target mobile application or printed bottle-label dosing cards.
- **ESP32-S3-N16R8 Embedded Node:** Autonomously executes digital signal filtering (five-point median and linear Kalman mass-loss filter), evaluates candidate endpoint criteria through the deterministic seven-state monitoring FSM (in monitoring-only mode with automatic physical actuation compile-time disabled), updates the on-device HMI, and buffers telemetry locally during network drops.


**C. Operational Activity Workflow and Governing Mathematical Equations**

The operational execution of a batch processing cycle spans ten stages governed by explicit stoichiometric, mass-balance, kinetic, and filtering equations (with the linear Kalman mass-loss filter, the seven-state monitoring FSM, and the 21 calculation primitives parity-matched across the backend server and edge firmware, while over-temperature fault latching and streaming mode remain edge firmware extensions pending backend algorithm parity sync). **Implementation maturity boundary:** in the initial baseline codebase, the firmware replay engine and Node 1 firmware execute batch recipe stoichiometry, the 5-point median pre-filter, 512-sample sliding pH-slope ring buffer, Joseph-form linear Kalman mass-loss filter (apparent mass-loss rate and standard deviation in g/h), the 7-state monitoring FSM, over-temperature fault latching, drain valve pH >= 5.20 interlocking, SD-primary batch logging, and IoT telemetry ingestion persistence. Conversely, evaporation correction (E(t) subtraction), scalar recursive least-squares estimation, parameterized Arrhenius time projection, live estimated calcium mass and predicted time-to-completion (currently unassigned), live motor-activity motion gating (motion-disturbance flag currently inactive by default), uncalibrated stock probe defaults (unity load-cell factor and zero-millivolt pH endpoints), non-volatile sequence and batch-identifier persistence across reboots (the firmware and power-recovery readiness gates), DS18B20 ATC in the pH driver, HMI runtime calibration and operator completion-confirmation UI (the operator UI readiness gate), and backend scientific algorithm integration (currently reported as not yet implemented by the server readiness service) are **not yet wired into live ingestion or controller task firmware** and close during **Phase 2 software integration**:

1. **Feedstock Loading and Membrane/Dry-Tare Preparation:** To eliminate unmeasured proteinaceous membrane mass (Zhang et al., 2026) and moisture bias, collected chicken eggshells are washed/sanitized via the boiling-water plus air-dry primary protocol, stripped of inner membrane (or adjusted using an empirically assayed dry membrane tare fraction under the shell validation gate), oven-dried, crushed, and weighed as dry eggshell mass (134.2 g baseline) alongside 4.0 L of 4.5% w/v cane vinegar (45.0 g/L HAc, assayed per lot under the vinegar acidity gate, manually poured in v1 with manual initial mixing at t = 0 for initial baseline sample capture followed by quiescent logging until motor-activity validation, noting that unagitated initial-baseline runs risk hitting the 200,000 s [55.56 h] firmware batch timeout before complete dissolution prior to Phase 2 intermittent agitation calibration). On the conventional molar-mass basis (CaCO3 = 100.086, CH3COOH = 60.052, Ca = 40.078, CO2 = 44.009 g/mol), the balanced stoichiometry and limiting-reagent upper bounds are:

   CaCO₃(s) + 2 CH₃COOH(aq) → Ca(CH₃COO)₂(aq) + H₂O(l) + CO₂(g)        (1a)

   n(B,0) = (m(s) · f) / M(CaCO₃),   n(A,0) = (c(a) · V(a)) / M(CH₃COOH),   ξ_max = min(n(B,0), n(A,0) / 2),   m(Ca,max) = M(Ca) · ξ_max,   m(CO₂,max) = M(CO₂) · ξ_max        (1b)

   where m(s) (g) is dry eggshell mass, f ∈ [0, 1] (dimensionless) is the dry CaCO₃ mass fraction, c(a) (g/L) is the acetic acid mass concentration (45.0 g/L nominal), V(a) (L) is the working vinegar volume (4.0 L), M(CaCO₃) = 100.086 g/mol, M(CH₃COOH) = 60.052 g/mol, M(Ca) = 40.078 g/mol, and M(CO₂) = 44.009 g/mol are the respective molar masses matching the firmware stoichiometric calculation library, n(B,0), n(A,0), and ξ_max (mol) are initial carbonate moles, initial acetic acid moles, and limiting reaction extent, and m(Ca,max) and m(CO₂,max) (g) are the stoichiometric upper bounds on dissolved calcium and evolved CO₂. For the 134.2 g (f = 0.95) baseline in 4.0 L of 45.0 g/L acid (c(a)·V(a) / M(CH₃COOH) = (45.0 × 4.0) / 60.052), n(B,0) = 1.27380 mol and n(A,0) = 2.99740 mol (17.66% stoichiometric acid excess, leaving 27.01 g or 15.01% unreacted acetic acid), giving an ideal limiting bound of 51.0515 g Ca (12.76 g/L) and 56.0589 g CO₂ (an average evolution rate of ~1.93–2.34 g/h if the batch took the 24–29 h of the 1,000 rpm stirred benchmark; the unstirred Eggsfert duration is unmeasured).

2. **Sensory Acquisition & Local Display:** On governing DualNode Node 1, deterministic 100 Hz (10 ms) safety/sensor/UART polling reads the HX711 (10 Hz DRDY, seven-sample driver median), pH probe, and DS18B20 temperature probe, publishing live HMI telemetry at 0.5 Hz (2 s) while decoupling persistent batch logging to a 60 s cadence. Valid samples require an inactive motion-disturbance flag and elapsed time past the post-disturbance settling window (60 s default, 5 s target after vibration validation; noting initial baseline controller task firmware keeps the motion-disturbance flag inactive and retains uncalibrated unity/zero placeholder sensor defaults until Phase 2 calibration and motor gating are wired) before entering the five-point median pre-filter and updating the **On-Device HMI Screen**.

3. **Mass-Balance Correction and Carbon Inventory:** Measured apparent cumulative mass loss L(t) = m(read)(0) − m(read)(t) combines net CO₂ escape G(t) with evaporation E(t), entrained aerosol A(t), nongaseous outputs O(t), inputs I(t), and sensor/creep drift D(t):

   G(t) = L(t) − E(t) − A(t) − O(t) + I(t) − D(t)        (2a)

   Because aqueous dissolved inorganic carbon (Δn(DIC)), headspace CO₂ (Δn(CO₂,head)), and retained bubbles (Δn(bubbles)) lag net gas escape (governed at dilute equilibrium by Henry's law c*(CO₂) = H(cp)(T) · p(CO₂)), total reacted carbonate relates to net escaped gas as:

   n(carb,reacted)(t) = n(CO₂,escaped)(t) + Δn(DIC)(t) + Δn(CO₂,head)(t) + Δn(bubbles)(t)        (2b)

   A blank run charged with vinegar alone under matched conditions establishes an empirical evaporation baseline E(t) = ∫₀ᵗ r(evap)(τ) dτ, modeled as an illustrative vapor-pressure driving force:

   r(evap)(t) = 1000 · A(s) · h · [f(sol) · e(s)(T(liq)(t)) − RH · e(s)(T(amb)(t))],   e(s)(T) = 0.61078 · exp((17.27 · T) / (T + 237.3)) kPa        (3)

   where r(evap)(t) is the evaporation rate (g/h), A(s) (m²) is the exposed liquid cross-sectional surface area, h (kg·m⁻²·h⁻¹·kPa⁻¹, implemented in the firmware stoichiometric calculation library) is the empirical mass-transfer coefficient paired with the leading 1000 g/kg conversion factor to yield g/h (equivalently, when h is expressed per second as h(s) in g·m⁻²·s⁻¹·kPa⁻¹, h = 3.6 · h(s) and 1000 · h = 3600 · h(s), yielding r(evap) = 3600 · A(s) · h(s) · [...] g/h), f(sol) (dimensionless) is the solute/acetic-acid vapor-pressure lowering factor, RH ∈ [0, 1] (dimensionless) is ambient relative humidity (hand-logged from a room thermo-hygrometer in the first version), and e(s)(T) (kPa) is the Tetens saturation vapor pressure evaluated at liquid temperature T(liq) and ambient temperature T(amb) (°C). In the initial baseline firmware, the evaporation calculation exists only as a standalone primitive and is not yet wired into live replay ingestion; until Phase 2 integration and empirical nuisance bounds close, estimated calcium mass remains unavailable rather than emitting an unverified point estimate.

4. **Stoichiometric Calcium & Concentration Conversion:** Under Phase 2 wiring with bounded nuisance terms and known final liquid volume V(final), corrected gas evolution yields estimated dissolved calcium and concentration:

   m(Ca)(t) = (M(Ca) / M(CO₂)) · [G(t) + R(t)] = 0.910677 · [G(t) + R(t)],   R(t) = M(CO₂) · [Δn(DIC)(t) + Δn(CO₂,head)(t) + Δn(bubbles)(t)],   C(Ca)(t) = m(Ca)(t) / V(final)        (4)

   where R(t) (g) is the carbon dioxide that has formed but not yet left the vessel, following Equation (2b). At saturation under one atmosphere of carbon dioxide at 25 °C, 4.0 L of liquid can hold about 5.9 g as dissolved carbon dioxide (10.5 percent of the 56.06 g total) plus about 0.6 to 1.2 g as bicarbonate at pH 5.2 to 5.5, or about 6.5 to 7.1 g in all, before counting the headspace. The dissolved part alone equals 1.34 g Ca/L, which is 10.5 percent of the full-strength result and 17.5 percent of the 60 percent level, so leaving it out could by itself break the 10 percent error target. R(t) is therefore measured in the commissioning runs. Until then, the live display reports a range from R(t) = 0 to the upper bound. For validation, one fixed correction rule set before the first validation batch turns this range into the single value that is scored (Section 3.2.1).

5. **Conditional Depleted-Slab Kinetics & Thermal Sensitivity:** For candidate completion-time modeling (standalone depleted-time and Arrhenius primitives in the firmware algorithm library), conversion X ∈ [0, 1] under first-order acid depletion (β = 2 · n(B,0) / n(A,0), β·X < 1) and surface/diffusive resistances (a(s) > 0, b(s) ≥ 0) follows:

   t(X) = ∫₀ˣ ((a(s) + 2·b(s)·u) / (1 − β·u)) du = −(a(s)/β + 2·b(s)/β²) · ln(1 − β·X) − (2·b(s)·X)/β,   A(T) = exp[−(E(a)/R) · (1/T − 1/T(ref))]        (5)

   where t(X) (s) is predicted elapsed reaction time, X ∈ [0, 1] (dimensionless) is fractional conversion, β = 2 · n(B,0) / n(A,0) (dimensionless, β·X < 1) is the carbonate-to-acid equivalence ratio, a(s) > 0 (s) and b(s) ≥ 0 (s) are the surface-reaction and slab-diffusion time-scale resistance constants, A(T) (dimensionless) is the Arrhenius thermal acceleration factor, T (K) is liquid absolute temperature, T(ref) = 298.15 K (25 °C) is the reference absolute temperature, R = 8.31446 J/(mol·K) is the universal gas constant, and E(a) (J/mol) is an explicitly parameterized activation energy in the Arrhenius calculation (the C++ firmware algorithm library does not hardcode 42 kJ/mol, whereas the server calculation example sets 24,500 J/mol = 24.5 kJ/mol and research sensitivity modeling also examines 42 kJ/mol; carbonate-ore organic-acid leaching kinetics are documented by Raiymbekov et al., 2024 as a literature analog reporting 14.69–35.78 kJ/mol in formic/citric acid systems, while the Arrhenius and depleted-time primitives remain unwired standalone tools until Phase 2 eggshell-vinegar calibration). The 45.0 °C thermal ceiling is a conservative project limit, not a published threshold; evaporation of water and acetic acid increases with temperature (see Hsieh et al., 2026, on acetic acid solutions). At or above it, the edge firmware immediately sets an over-temperature fault reason, forces an invalid sample flag, and latches the safety hold review state across acknowledgments until temperature drops below 45.0 °C (note: the 45.0 °C over-temperature interlock is currently an edge firmware extension pending backend algorithm parity sync).

6. **Linear Kalman State Estimator (Loss Filter):** Apparent net mass loss x(1) = L (g) and instantaneous mass-loss rate x(2) = dL/dt (g/s) are estimated live in initial baseline replay ingestion by a discrete-time constant-velocity Kalman filter using actual monotonic step intervals Δt(k) (Liu et al., 2024; Liu & McAuley, 2025), continuous white-noise acceleration (CWNA) process noise q = 10⁻⁶ g²/s³, measurement variance R (initialized at 0.04 g² in the default live configuration and re-estimated during empirical calibration), and the Joseph-form covariance update to preserve positive semidefiniteness:

   x⁻(k) = F(k) · x⁺(k−1),   F(k) = [1, Δt(k); 0, 1],   H = [1, 0],   Q(Δt(k)) = q · [Δt(k)³/3, Δt(k)²/2; Δt(k)²/2, Δt(k)]        (6a)

   P⁻(k) = F(k) · P⁺(k−1) · F(k)ᵀ + Q(Δt(k)),   S(k) = H · P⁻(k) · Hᵀ + R,   K(k) = (P⁻(k) · Hᵀ) / S(k),   P⁺(k) = (I − K(k)·H) · P⁻(k) · (I − K(k)·H)ᵀ + K(k) · R · K(k)ᵀ        (6b)

   With shipped default live configuration (R = 0.04 g^2, q = 1e-6 g^2/s^3), steady-state linear Kalman rate standard deviation converges to 17.19 g/h (dt = 2 s) or 21.85 g/h (dt = 60 s), while the shipped equilibrium mass-loss rate threshold (30.0 g/h) exceeds both the uncertainty floor and the ~1.93–2.34 g/h batch average rate; process noise q and the equilibrium rate threshold therefore require commissioning retuning under the load-cell and kinetic validation gates before the gravimetric rate criterion becomes discriminating. A fixed limit of 2 g/h is not adopted, because, assuming first-order behavior that reaches 99 percent conversion at 24 to 29 h, it would be met at only about 78 to 81 percent conversion; the limit is set from the rates measured at the end of reaction and in blank runs.

7. **Scalar RLS Parameter Fitting & Conditional ETA (Scalar RLS):** For one controlling resistance in Equation (5), y(k) = Φ(g)(X(k)) = φ(k)·θ, where φ(k) = Σ A(T(i))·Δt(i) is elapsed time scaled to the reference temperature (s) and θ = 1/τ (s⁻¹) is the rate constant at that temperature, with forgetting factor λ ∈ (0, 1], parameter and covariance updates follow:

   θ(k) = (λ·θ(k−1) + P(k−1)·φ(k)·y(k)) / (λ + φ(k)²·P(k−1)),   P(k) = P(k−1) / (λ + φ(k)²·P(k−1)),   ETA = (Φ(g)(X(target)) − Φ(g)(X(now))) / (θ(k) · A(T(now)))        (7)

   where Φ(g)(X) is taken from Equation (5) so that both equations describe the same reaction curve: Φ(g)(X) = −(2/β²) · ln(1 − β·X) − (2/β) · X with τ = b(s) when diffusion controls, and Φ(g)(X) = −(1/β) · ln(1 − β·X) with τ = a(s) when the surface reaction controls. The simpler form X² applies only as β approaches zero, that is, with a large acid excess, and is not used for the baseline recipe (β = 0.85). Temperature is corrected once, through φ(k); the factor A(T(now)) in the ETA only converts the remaining reference-temperature time to clock time at the present temperature. If neither resistance dominates, a(s) and b(s) are fitted together. Φ(g)(X) denotes the dimensionless conversion function—distinct from G(t) (g) in Equations (2a) and (4), which strictly denotes cumulative evolved CO₂ mass—so ETA evaluates dimensionally in seconds (s). In the initial baseline firmware, the scalar RLS estimator exists only as a standalone primitive and is not yet wired into live replay ingestion; predicted time-to-completion remains unavailable and the overview endpoint reports the scientific algorithm as not yet implemented until Phase 2 wiring and empirical identification.

8. **Discontinuity Handling:** Commanded mass changes (mass additions (g), mass removals (g)) or physical disturbances (vessel motion is detected) clear the median window, trigger post-disturbance settling window, and route the FSM to safety hold review rather than allowing step changes to corrupt rate estimates.

9. **Monitoring State Machine, Candidate Safety Gates, and Conservative Dilution:** The linear Kalman mass-loss filter, the seven-state monitoring finite state machine (safe startup, safe idle, active monitoring, candidate review, safety hold review, latched fault, recorded completion), and the 21 calculation primitives are parity-matched across the onboard edge firmware algorithm and the backend server, enforcing monitoring-only operation (automatic physical actuation compile-time disabled) and startup initialization with the default live settings and Mode A baseline recipe—whereas **the 45.0 °C over-temperature fault ceiling and streaming mode (512-sample sliding pH window) are currently edge firmware extensions pending backend server parity sync** (where the backend server's algorithm configuration, replay routine, and device replay schema still omit those extensions and cap samples at 500). Two fail-closed safety gates govern discharge readiness: the edge firmware T < 45.0 °C thermal interlock and the updated drain valve release floor of **pH >= 5.20 paired with the candidate review or recorded completion dwell gate**. Whereas pure calcium acetate is near neutral (pH 7.2–8.2 at 5% w/v, British Pharmacopoeia Commission, 2025), ideal Henderson-Hasselbalch buffer arithmetic (pKa = 4.756) for the 134.2 g (17.66% excess acid) baseline predicts **pHeq = 5.509** (~5.51) at complete shell conversion at 4.5% w/v acid; applying a Davies ionic-strength activity correction at **I ~ 0.955 M** shifts **pHeq to ~5.40**, narrowing the theoretical margin above the pH >= 5.20 floor from 0.31 pH to **~0.20 pH**. These values are illustrations, not predictions to rely on. The Davies equation is normally used only up to about 0.5 M, and it leaves out calcium-acetate ion pairing, which binds acetate and lowers the pH further. With an assumed association constant of about log K = 1.2 (to be checked by the chemist), the same calculation gives a pH close to 5.20, so a complete batch may finish at or near the floor. Release of any batch, including manual drainage, therefore depends on a measured pH of at least 5.20 from a calibrated probe, a temperature below 45.0 °C, and valid sensor readings. If complete commissioning batches finish below 5.20, the chemist and adviser review the floor before validation starts. The same model gives about 5.16 at 5.0% w/v acid, which would never reach the 5.20 floor, so lots above 4.5% w/v are diluted to 4.5% before charging. Updating the firmware drain valve floor from 5.80 to 5.20 (paired with candidate review or recorded completion dwell stability) resolves the equilibrium deadlock while keeping monitoring-only actuation lockout strictly enforced until the pH ADC hardware gate (ADS1115 + precision 2:1 divider eliminating ±0.31 pH native ADC jitter once I2C pins and driver are added to Node 1), DS18B20 ATC, the operational readiness gates (HMI runtime calibration, non-volatile persistence, and power recovery), and empirical pH, titration, and Objective 7 leaf-safety results confirm safe finished broth pH and dilution bounds. Ready-to-use foliar dosing uses the conservative quantized floor formula with a 15% stock safety factor (C(stock),upper = 1.15 · Ĉ(Ca)):

   V(dose) = floor((V(final) · (C(target) − C(water))) / (ΔV_res · (C(stock),upper − C(water)))) · ΔV_res,   V(water) = V(final) − V(dose)        (8)

   where V(dose) and V(water) (mL, matching V(final)) are the quantized WCA stock and diluent water volumes, V(final) (mL) is the target ready-to-use spray volume, ΔV_res (mL) is the volumetric dispenser step resolution, C(stock),upper = 1.15 · Ĉ(Ca) (g Ca/L) is the conservative upper-bound stock concentration, C(target) (g Ca/L) is the target concentration for the crop and application route, and C(water) (g Ca/L, 0 ≤ C(water) < C(target) < C(stock),upper) is the background diluent water calcium concentration. Explicit statistical caveat: under Gaussian concentration errors at the upper MAPE ≤ 10% ceiling (σ ≈ 12.53%, 95% LoA ≈ ±24.6%), a static 1.15 · Ĉ(Ca) safety factor leaves approximately 14.9% one-sided probability that true [Ca] exceeds C(stock),upper when error is expressed relative to the true concentration (11.6% if it is expressed relative to the estimate); accordingly, Objective 4 enforces a pre-specified 95% Bland-Altman LoA acceptability bound of ±15% (±1.91 g Ca/L at 12.76 g Ca/L nominal), and any exceedance is reported as a failed criterion. The estimate is then not used for dosing. A wider safety factor (a run-specific k·σ multiplier) or a retuned model may be proposed afterwards, but it must be tested on new batches. The Objective 7 test does not depend on the estimate, because its product is titrated. No approved value of C(target) exists yet for any crop: the 1:500 working dilution corresponds to about 0.0255 g Ca/L and is an untested practitioner dilution, so Equation (8) is used only to prepare research treatments until the seedling test in Section 3.2.2 and later trials support a target. The fixed recipe and the calculator give different doses and are not interchangeable. With 1,500 mL of calcium-free water, the fixed 1:500 recipe uses 3.0 mL of titrated 12.76 g Ca/L stock (25.5 mg Ca/L in the final 1,503 mL). For the same final volume and target, Equation (8) with the 1.15 factor gives 2.61 mL, or 2.6 mL with a 0.1 mL dispenser step. If the result is zero, or if C(target) is not between C(water) and C(stock),upper, no dose is given.

10. **Telemetry Uplink & Notification:** Synchronized 60 s batch telemetry records are uploaded over verified-TLS HTTPS REST (the IoT telemetry ingestion endpoint) to the FastAPI backend, committed transactionally to PostgreSQL (persistent telemetry records) before durable commit acknowledgment, reviewed on the React web dashboard, and routed to community notifications / printed bottle labels.


**3.1.3 Conceptual Framework (Input-Process-Output Model)**


The system follows an Input-Process-Output (IPO) model integrated with an autonomous continuous feedback loop, as summarized in Table 3.1.1 and governed by the formal hardware integration gates (with legacy SingleNode carrier pin reconciliation not applicable to DualNode), experimental evidence validation gates (plus an archival provenance gate), and operational commissioning readiness gates (HMI calibration UI, non-volatile sequence/batch persistence, and power-outage recovery) defined in Table 3.1.2.

**Table 3.1.1.** Conceptual Framework Element Breakdown

| **Framework Stage** | **Component** | **Description / Technical Details** |
| --- | --- | --- |
| **Input** | **Knowledge Requirements** | Embedded C++17 systems programming, FreeRTOS task scheduling, reaction stoichiometry/kinetics, linear Kalman mass-loss filtering, HTTPS REST / target MQTTS architecture, PostgreSQL schema modeling, React 19 web dashboards, and React Native mobile development. |
|  | **Software Requirements** | VS Code, Arduino CLI/IDE + ESP32 core, LVGL 8.x, Python 3.12+, FastAPI, PostgreSQL 17 (with planned TimescaleDB extension), React 19 + Vite (implemented web dashboard), and React Native 0.88.1 / Expo ^58.0.26 (StyleSheet mobile client scaffold awaiting Phase 2 REST sync). |
|  | **Hardware & Physical Inputs** | ESP32-S3-N16R8 controller (16 MB Flash / 8 MB PSRAM), **governing DualNode build (A1 = ₱12,246.00)** (Node 1 PH-4502C + planned ADS1115 with 2:1 divider [I2C SDA/SCL pins and driver pending in Node 1], DS18B20 ATC pending, PWM-driven agitator, synchronized PWM- and relay-driven crusher motor stage, physical emergency-stop input on GPIO 8, 4,096-record FSPI MicroSD FIFO, manual bypass ball valve + Node 2 4.0-inch 480x320 ST7796S + NimBLE GATT relay) alongside **legacy 5.0-inch 800x480 Sunton SingleNode reference (A1 = ₱9,746.00)** (SEN0161 + planned ADS1115 + PCF8574 I2C expander + GPIO 18/38 trace cuts + L298N), 5 kg load cell + HX711, DS18B20, 12 V peristaltic pump (15 s manual bench-jog cap; 4.0 L manual pour in v1), 12 V NC solenoid valve + 80-mesh filter, waste eggshells (CaCO₃), and cane vinegar (4.5% w/v CH₃COOH). |
| **Process** | **System Planning** | Hardware topology reconciliation, sensor bench calibration (load-cell and pH validation gates), gravimetric baseline setup, and feedstock/vinegar lot assay (acidity and carbonate validation gates). |
|  | **Analysis & Design** | Formulation of DFD, Flowchart, ERD, Network, and Hierarchy diagrams, domain modeling, numbered soft-sensor equations (Eqs. 1–8), RCBD seedling-test protocol, and UI/UX wireframing. |
|  | **System Building** | DualNode/SingleNode C++17 firmware, binary64 onboard algorithm port, Phase 2 evaporation correction and scalar recursive least-squares estimator wiring, LVGL On-Device HMI, FastAPI + PostgreSQL backend, React 19 web commissioning dashboard, and React Native mobile client sync/alignment. |
|  | **Testing & Validation** | Bench sensor calibration, 30-batch triplicate Patton-Reeder EDTA titration validation (thirty-batch EDTA validation gate), n = 5 split-lot manual-versus-automated comparison, four-week 50-pot RCBD tomato seedling test (Obj 7), and ISO/IEC 25010 / UAT evaluation. |
| **Output** | **System Deliverables** | Single-unit Eggsfert Smart Reactor (operating in monitoring-only mode with automatic physical actuation compile-time disabled until hardware integration, active empirical validation, and operational readiness gates close), implemented FastAPI + React 19 web dashboard, React Native mobile client scaffold (awaiting Phase 2 REST sync) + printed bottle-label dosing cards, and CC BY 4.0 Open Reaction-Curve & Titration Dataset. |
| **Feedback** | **System Refinement Loop** | Kalman noise/covariance tuning (R, q, and equilibrium mass-loss rate threshold set from measured end-of-reaction and blank-run rates) from commissioning runs, blank evaporation calibration updates, and client usability refinements from field UAT. |

**Table 3.1.2.** Hardware Integration, Experimental Validation, and Operational Commissioning Release Gates

| **Release Gate** | **Engineering / Evidence Scope & Disposition** |
| --- | --- |
| **Hardware Gate 1: pH ADC & Pin Integration** | Integrated pin conflicts, PCB/BOM sign-off, and precision 2:1 resistor voltage divider (0–2.50 V <= 3.6 V) + ADS1115 16-bit I2C pH acquisition (the Node 1 pin-mapping configuration currently declares zero I2C SDA/SCL pins and the Node 1 controller lacks an ADS1115 driver; active bench reads PH-4502C via native GPIO 7 10k/15k divider, so wiring/driver implementation closes this gate prior to barangay deployment). |
| **Hardware Gate 2: Full-Span Load-Cell Range** | Gross/dynamic load capacity and calibrated 0–5 kg multi-point operating range (bench check verified only 300.8 g; full 0–5 kg span required before deployment). |
| **Hardware Gate 3: Headspace & Vent Containment** | Gas/foam/venting, headspace freeboard (5.0 L vessel, 4.0 L working charge, 20% freeboard), and receiving-vessel containment procedure. |
| **Hardware Gate 4: Motor Stall & Valve Feedback** | Crusher motor-current stall protection, flow/drain valve position feedback, and independent hardware shutdown (no stall sensor installed in v1). |
| **Hardware Gate 5: Relay Fault & Hardware E-Stop** | Separately powered relay/expander fault behavior, power-sequencing, and physical latching NC hardware emergency-stop input (GPIO 8, compile-gated as disabled until switch installation). |
| **Hardware Gate 6: SingleNode Carrier Pin Reconciliation** | Concurrent wiring for pH/temp/mass with display/network; maps to the PCF8574 I2C relay expander + mandatory PCB trace cuts (GPIO 18/38) on **legacy SingleNode only** (**N/A on governing DualNode**, where Node 1 and Node 2 pin assignments have zero pin collisions). |
| **Validation Gate 1: Vinegar Acidity Assay** | Reagent total acidity, composition, density, and lot characterization (4.5% w/v Philippine cane vinegar by NaOH titration). |
| **Validation Gate 2: Shell Carbonate & Membrane Tare** | Feedstock dry carbonate fraction, membrane tare, and acid-consuming impurities (lot/species-specific assay vs. 95% CaCO3 chicken baseline). |
| **Validation Gate 3: Load-Cell Creep & Kalman Tuning** | *Part A, before any reaction batch:* load-cell gain, noise, thermal drift, and creep. *Part B, from the commissioning runs:* rate threshold and filter settings. Scope: load-cell gain, noise, thermal drift, 30 h (>90 h duck) viscoelastic creep, motion-flag wiring (PWM-driven agitator vs. quiescent SOP characterization), and linear Kalman process noise / equilibrium mass-loss rate threshold commissioning to a limit set from measured end-of-reaction and blank-run rates. |
| **Validation Gate 4: pH Calibration, ATC & Evaporation** | *Part A, before any reaction batch:* pH calibration. *Part B, from the blank runs:* evaporation rate. Scope: pH probe two-point buffer calibration, ADS1115 + 2:1 divider front-end gain, DS18B20 Automatic Temperature Compensation ((T + 273.15) / 298.15 slope correction, currently unimplemented in the non-blocking pH driver), fouling, and blank-run evaporation rate calibration (plus k·σ dilution safety check). |
| **Validation Gate 5: Mass-Balance & CO2 Retention Bounds** | Closed from the commissioning runs, before the settings lock. Evaporation subtraction, aerosol loss, Henry's-law aqueous CO2 retention, and final-volume nuisance bounds (gating live calcium mass availability). |
| **Validation Gate 6: Kinetic Identification & Endpoint Verification** | Settings closed from the commissioning runs, before the settings lock; accuracy of the forecast is then scored on the validation batches. Reactor geometry, wetting, agitation, kinetic identification (Arrhenius, scalar recursive least-squares, and predicted time-to-completion wiring), and linear Kalman endpoint verification. |
| **Validation Gate 7: Thirty-Batch EDTA Accuracy Validation** | Laboratory Patton-Reeder (CAS 3737-95-9, pH >= 12) EDTA titration matrix recovery, blanks/spikes, and <= 10% MAPE Bland-Altman validation across 30 paired batches. |
| **Validation Gate 8: Leaf-Safety & Application-Route Test** | Four-week Objective 7 tomato seedling test of leaf injury and early growth, comparing leaf spray with soil application at equal calcium per plant, with product pH, EC, and titrated calcium recorded. Passing this gate permits further trials only. Public deployment also requires a future full-season trial that measures yield and value retention (VR) against the **tiered value-retention thresholds** (>= 54.8% realistic staffing + dehydrator; >= 58.0% [57.95% exact] Full Simultaneous Operational Stack; 48.6% only if Objective 5 proves <= 1.5 h/batch dry-season labor). |
| **Validation Gate 9: Multi-Species Shell Profile Gate** | Supplementary clean quail (*Coturnix japonica*), clean unsalted duck (*Anas platyrhynchos* / *Cairina moschata*), or salted/*balut* feedstock exclusion/validation (excluded from enabled profiles until separately validated). |
| **Archival Provenance Gate (Research Roadmap)** | Archival provenance gate in the server research roadmap for unverified upstream extracts and historical simulation claims (not listed in the firmware algorithm adapter, which gates physical actuation on the active hardware integration and empirical validation gates; seedling-test scope is governed by Validation Gate 8). |
| **Operational Gate 1: HMI Runtime Calibration & Completion UI** | Pre-deployment HMI & IPC commissioning gate: wire runtime 4.01/7.00 pH calibration, load-cell span calibration, 85–105% Nernst slope screen, and the operator completion-confirmation command across the inter-processor communication protocol, gateway task firmware, manual control display module, and diagnostics display module, replacing initial-baseline unity/zero defaults. |
| **Operational Gate 2: Non-Volatile Sequence & Batch Persistence** | Pre-deployment non-volatile sequence & batch-ID persistence gate: eliminate BOTH Node 1 volatile sample sequence counter resets to zero on reboot AND Node 2 volatile local batch-identifier regeneration, preventing unique device-sequence constraint HTTP 409 collisions that permanently stall cloud synchronization head-of-line SD acknowledgment. |
| **Operational Gate 3: Power-Outage Recovery & Clock Signaling** | Pre-deployment power & clock recovery gate: persist active batch/UPS recovery state across safe startup -> safe idle (unset batch identifier) outages exceeding ~2–4 h practical 500 VA UPS hold-up and forward SNTP clock-readiness status / bad-clock escalation between Node 2 and Node 1. |


**3.1.4 Research Locale and Study Setting**

This study distinguishes between two settings that are frequently conflated in barangay-scale deployment research: the site at which the prototype is installed and validated, and the community for whose benefit the output is produced. The first is deliberately singular; the second is plural. Stating them separately is what allows the validation data to remain attributable to the measurement system rather than to the setting in which it happens to run.

Deployment and validation site. Barangay 173 (Bagumbong area), Zone 15, District 1, Caloocan City was selected as the intended deployment and validation site for the Eggsfert prototype. During exploratory stakeholder coordination, the barangay leadership extended verbal receptiveness and support for future prototype installation and testing after the proposal defense, conditional on formal written barangay council endorsement. The telemetry, thirty paired validation batches, and comparative manual-versus-automated runs will originate from this prototype once written endorsement, hardware commissioning (Hardware Gates 1–5, with SingleNode pin reconciliation not applicable to DualNode), operational readiness gates (HMI runtime calibration, non-volatile sequence/batch persistence, power-outage recovery, and DS18B20 ATC), and safety sign-off are completed and the unit is deployed at the approved site.

Basis of site selection. Barangay 173 was selected on three criteria. First, it hosts an operating community garden verified during pre-proposal site reconnaissance and stakeholder coordination with Kagawad Hon. Vergilio L. Magno (conducted on September 15, 2026); this supplies the gardener user group on which Objectives 6 and 7 depend. Second, the barangay council has expressed verbal institutional receptiveness to student-led instrumentation projects. Third, the barangay maintains its own digital administrative presence, indicating an operating environment already accustomed to networked administrative tools. Under Republic Act No. 9003 (2001), segregation and collection of biodegradable, compostable, and reusable waste are done at the barangay level (Section 10), and every barangay or cluster of barangays must have a materials recovery facility (Section 32); on-site verification of the barangay's solid waste committee and materials recovery facility in Barangay 173 forms part of the post-endorsement data-collection activity described in Section 3.2.

Beneficiary and replication scope. The beneficiaries are not confined to the deployment barangay. The mobile application, the printed bottle-label dilution guidance, and the published reaction-curve dataset are addressed to agricultural officers and community gardeners across North Caloocan. Barangay 176-A, Bagong Silang, is characterized in the accompanying Market Feasibility and Financial Feasibility studies as the replication site for any subsequent scale-up, on the strength of its documented solid-waste infrastructure: three materials recovery facilities and ninety-eight trained waste workers established across Barangays 176-A to 176-F under WWF-Philippines Project COPE (WWF-Philippines, 2026). Barangay 176-A is a subject of economic analysis in those studies and is not a site of data collection in this one.

Why the validation site is singular. Objectives 4 and 5 are instrument-characterization objectives: the first establishes the agreement between the system's estimated calcium concentration and EDTA complexometric titration, and the second compares cycle time, calcium yield and batch-to-batch variance against the conventional manual method. Distributing these batches across two or more sites would vary the feedstock stream, the ambient conditions and the operator simultaneously, inflating residual variance without increasing the number of paired observations against the reference method. The thirty paired batches are therefore drawn from one unit in one setting by design, and the study makes no claim of between-site generalizability.

A note on the documentary record. A desk review of national and city-level urban-agriculture records, including Department of the Interior and Local Government assessments for the National Capital Region, identified no documented ongoing community garden in any North Caloocan barangay. The garden in Barangay 173 was confirmed qualitatively by exploratory site reconnaissance on September 15, 2026 (retaining dated site photographs and exploratory coordination observations) rather than from secondary sources. The reasonable inference is that barangay-level gardening activity in this district is under-recorded rather than absent; however, formal quantitative baseline enumeration—measured garden land area, verified active gardener headcount/roster, crops currently grown, and fertilizer products and prices currently purchased—is scheduled as a post-endorsement Phase 2 field activity (pending written Barangay 173 council endorsement and signed Republic Act No. 10173 consent) rather than yet compiled.

Permissions. Formal field data collection, prototype installation, and any post-thesis asset transfer remain strictly conditional on formal written endorsement (and future Memorandum of Agreement) from the barangay council of Barangay 173 and signed informed consent under Republic Act No. 10173 (2012). As of this writing (November 2026), only verbal support from the September 15, 2026 stakeholder coordination is in place; written council endorsement, physical prototype deployment, and formal human-subjects or field data collection have not yet commenced. A prior expression of institutional interest recorded in 2025 concerned a different instrumentation project and is not treated as consent for the present study.


**3.2 Requirements Documentation**


This section documents how the requirements presented in Section 3.1 are gathered and verified. Because Eggsfert spans embedded hardware, a chemical process, an on-device HMI, a web commissioning dashboard, and a target mobile application, no single instrument is sufficient on its own. Six data gathering procedures are applied, each addressing a different class of requirement, and their combined output defines the sensor boundaries, interface behavior, and accuracy targets that the system must satisfy.

- **Data Collection.** A structured data collection strategy ensures that the system corresponds to the actual conditions of barangay-level fertilizer production rather than to assumed ones. Technical requirements are drawn from published reaction chemistry and instrumentation practice; operational requirements are gathered from the personnel who will operate and use the system; and accuracy requirements are anchored to the laboratory reference method. Each recorded requirement is traced to the specific objective in Section 1.3.2 that it supports.

- **Internet and Literature Research.** Peer-reviewed literature published mainly from 2021 onward was reviewed to establish the boundaries of the reaction and confirm that the problem remains unresolved. Strelec et al. (2023) supplied the stoichiometric yield of calcium acetate from eggshell and acetic acid, while Silva et al. (2026) confirmed that ordinary commercial vinegar at four to five percent acetic acid drives the same conversion and reported the reaction times obtained under different processing routes. Both studies determined reaction completion by visual inspection and neither reported the calcium concentration of the finished product, establishing the measurement gap that Eggsfert addresses. This research also fixed the operating ranges that the sensors must cover and identified Patton-Reeder (CAS 3737-95-9) EDTA complexometric titration as the selective reference method for calcium determination.

- **Expert and Stakeholder Interviews.** Structured interview protocols are scheduled following written Barangay 173 council endorsement with four stakeholder groups: (a) barangay agricultural officers (n = 3–5) regarding diversion and output reporting needs for the On-Device HMI and analytics views; (b) community gardeners participating in *Gulayan sa Barangay* (n = 10–15) regarding notification workflows and printed bottle-label dosing clarity; (c) university chemistry laboratory faculty (n = 2) regarding Patton-Reeder EDTA titration protocols, reagent availability, and laboratory scheduling; and (d) local bakery and institutional canteen representatives (n = 3–5) regarding raw shell supply logistics.

- **Direct Observation.** Following endorsement and bench commissioning, the conventional manual preparation of water-soluble calcium will be observed and replicated under controlled conditions (n = 5 split-lot manual batches). Observation serves two purposes: first, recording how visual endpoints are judged, inspection intervals, active operator labor time-motion (h/batch), and operator-to-operator variability; second, generating the baseline control data for the comparative evaluation in Section 3.2.1.

- **Survey Questionnaire.** A researcher-made questionnaire will be administered post-endorsement to purposively sampled community gardeners and barangay agricultural personnel across Barangay 173 and neighboring North Caloocan urban-agriculture clusters (N = 30–50 target respondents, subject to the post-endorsement active gardener roster and written Republic Act No. 10173 consent; if the verified consenting Barangay 173 active roster is below 30, census sampling of all consenting active gardeners will be reported transparently alongside neighboring North Caloocan respondents, distinct from the n = 10–15 interview subgroup and n = 15 UAT panel). The instrument is organized into four parts: respondent profile and current gardening practice; present use and cost of calcium inputs; knowledge of dilution ratios (whose dispersion directly tests the problem in Section 1.2.2); and willingness to participate in a barangay-operated collection and distribution scheme, including smartphone vs. printed bottle-label access. Responses are captured on a four-point Likert scale where an opinion is sought, and on nominal or ratio scales where a fact is sought.

- **Prototyping.** Prototyping is used as an iterative elicitation instrument alongside construction. While the backend server/web dashboard and edge firmware DualNode/SingleNode baselines have undergone initial-baseline software/compile verification (through November 2026), Phase 2 software integration (evaporation correction, scalar recursive least-squares estimation, Arrhenius time projection, live calcium mass and completion-time output, motion-disturbance flag gating, non-volatile sample sequence and collision-free batch persistence, power/clock recovery, DS18B20 ATC, and HMI runtime calibration / completion-confirmation UI) plus physical bench sensor characterization (Validation Gates 3 and 4) with the load cell, HX711, pH probe, and DS18B20 remain scheduled for commissioning runs so actual sensor noise covariances (R, q), equilibrium mass-loss rate threshold (limit to be set from measured end-of-reaction and blank-run rates), settling delay (post-disturbance settling window target reduction from 60 s to 5 s), and evaporation baselines are empirically established.

**3.2.1 Evaluation Instrument**

The study employs three complementary evaluation instruments corresponding to software quality, analytical measurement agreement, and comparative process efficiency.

- **Software Quality and User Acceptance Instrument.** The software evaluation instrument adapts the ISO/IEC 25010 Product Quality Model (International Organization for Standardization, 2023) for two purposively selected respondent panels: n = 5 information technology experts (evaluating functional suitability, performance efficiency, reliability, security, maintainability, and flexibility, which the 2023 edition uses in place of portability) and n = 15 target end users comprising barangay agricultural officers and community gardeners (evaluating functional suitability and interaction capability, the 2023 name for usability, of the On-Device HMI, web/mobile views, and printed dosing labels). Items are rated on a four-point Likert scale (4 = Strongly Agree / Highly Acceptable to 1 = Strongly Disagree / Unacceptable), and weighted means are interpreted against fixed descriptive bands: 3.26 to 4.00 Highly Acceptable, 2.51 to 3.25 Acceptable, 1.76 to 2.50 Slightly Acceptable, and 1.00 to 1.75 Unacceptable. The software passes when the overall mean and the mean of every evaluated characteristic are at least 2.51 in each respondent panel.

- **Analytical Validation Instrument.** The accuracy of the soft sensor is evaluated against Patton-Reeder (CAS 3737-95-9) EDTA complexometric titration at pH >= 12 performed in the chemistry laboratory (complementing automated analytical titration literature such as Yang et al., 2025, alongside reagent blanks and matrix-spike recovery checks under Validation Gate 7). Thirty independent automated batches (N = 30, drawn from 35 total research runs including 5 commissioning/blank runs) are prepared at five pre-set levels with six batches per level: 60, 70, 80, 90, and 100 percent of the baseline recipe, scaling shell mass and acetic acid together in a constant 4.0 L so that the acid excess stays the same and the expected final pH changes little (7.66, 8.93, 10.21, 11.49, and 12.76 g Ca/L at complete conversion). The acid strengths are 2.70, 3.15, 3.60, 4.05, and 4.50% w/v, made by diluting 2.4, 2.8, 3.2, 3.6, and 4.0 L of 4.5% vinegar with clean water to 4.0 L. These are experimental dilutions, so the 4.0 to 5.0% w/v retail range applies to the purchased vinegar and not to the diluted charge. Run order is randomized. At each of the four lower levels, two of the six batches (eight in all) are stopped before completion at times chosen in advance, so that the final concentration cannot be known from the recipe alone. A sample from a stopped batch is filtered at once, because calcium keeps dissolving while shell is present. The six batches at 100 percent run to completion, and five of them form the automated arm of the split-lot comparison below. The person recording the soft-sensor estimate does so before the titration result is disclosed. Each batch is titrated in triplicate (90 titrations total). Sensor settings are fixed from the commissioning runs before the first validation batch.

  *Scoring rule (proposed, for adviser and statistician approval; locked and dated before the first validation batch).* (a) The scored value is one number per batch: the calcium concentration from Equation (4) at the last valid reading before sampling, using the retained carbon dioxide correction R fixed from the commissioning runs and the measured final liquid volume. The range from R = 0 to the upper bound is reported as uncertainty and is not scored. (b) The reference is the mean of the three titrations of the filtered sample. (c) The percentage error is 100 × (estimate − titrated value) / titrated value, and it is used for both MAPE and the limits of agreement. (d) The recipe-only estimate is C(recipe) = 40.078 × min[m(s) · f / 100.086, c(a) · V(a) / (2 × 60.052)] / V(final) in g Ca/L, with the assayed carbonate fraction and acidity and complete conversion assumed. (e) The accuracy criteria apply to all 30 batches together. Results for the 22 completed and the 8 stopped batches are also reported separately. (f) The soft sensor is called useful only if its MAPE over all 30 batches is lower than that of the recipe-only estimate. The recipe-only estimate should do well on completed batches, so the stopped batches show whether the sensor adds information. (g) No batch is dropped because of its error. A batch lost to a recorded technical fault before titration may be repeated, and both the fault and the repeat are reported.

  *Completion-time forecast (Objective 3; proposed).* On the 22 completed batches, the forecast total time is recorded at 2, 6, and 12 h and is not changed afterwards. The reference completion time does not come from the system's own finish signal. After each run, a person who has not seen the forecast reads it from the raw weight log, corrected for evaporation, as the first time the hourly weight loss stays below the locked end-of-reaction limit for the full dwell period. This reading is checked in the commissioning runs by titrating two filtered samples taken at that time and two hours later, which should agree within the repeatability of the titration. A batch that reaches the 55.56-hour timeout has no completion time and is reported as a timeout. A missing or unusable forecast is reported as a failed forecast, and the numbers of eligible batches and usable forecasts are given; the criterion is not met if more than 2 of the 22 forecasts are missing. The 15 percent criterion applies to the mean absolute percentage error at the 6 h checkpoint; the other two are reported. Stopped batches have no observed endpoint and are left out of this score.

  *Titration details (proposed, for chemist approval).* The filtered stock is diluted so that each aliquot holds about 5 to 10 mg of calcium, for example 1 in 50 at full strength and 1 in 30 at the 60 percent level with a 25 mL aliquot (about 6.4 mg Ca, or about 16 mL of 0.01 M EDTA). This range follows EPA Method 215.2 (EPA, 1983). That method names murexide and Eriochrome Blue Black R as indicators, so the use of Patton-Reeder is a change that must be shown to work with standards, blanks, and matrix spikes. The titrant is standardized against the calcium carbonate standard on each day of use. As starting limits for the chemist to confirm or change, a triplicate is accepted if its relative standard deviation is no more than 2 percent, and a day's results are accepted if the matrix-spike recovery is 95 to 105 percent. A failed triplicate or day is repeated once from the same filtered sample, and both results are kept in the record. If the repeat also fails, the batch is reported as having no valid reference value and is not replaced without a recorded reason. The program needs at least 108 sample titrations (90 for validation, 15 for the manual batches, and 3 for the seedling-test batch), plus standardizations, blanks, spikes, commissioning batches, and repeat checks of the seedling-test batch.
  Agreement between the soft-sensor estimate and titrated reference value is assessed by Bland-Altman analysis (Bland & Altman, 1986; foundational method-comparison sizing also discussed by Linnet, 1999), reporting bias, 95% limits of agreement (LoA), MAPE, and RMSE. Two explicit acceptability bounds are specified before data collection: (1) <= 10% MAPE, and (2) 95% Bland-Altman LoA within ±15%, computed on percentage differences because the levels differ (±1.91 g Ca/L at the 12.76 g Ca/L nominal baseline); if observed 95% LoA exceed ±15% (±1.91 g Ca/L nominal), the criterion is reported as failed and the estimate is not used for dosing. Any later retuning or wider safety factor (> 1.15x via empirical k·σ sizing in Equation [8]) is treated as a new model and tested on new batches (about 14.9% one-sided exceedance risk remains under Gaussian error at the 10% MAPE ceiling if a static 1.15x factor were retained). Correlation coefficients are reported for completeness only and are not treated as evidence of agreement.

  *Justification of sample size:* For Bland-Altman analysis, the standard error of each limit of agreement is √(3 · s(d)² / n), so at n = 30 the standard error is 0.316 · s(d) and the 95% confidence interval about each limit is ±0.65 · s(d) (t = 2.045, df = 29). The same formula gives ±0.34 · s(d) at n = 100 and ±0.24 · s(d) at n = 200. Sample-size methods for agreement studies are discussed by Cesana and Antonelli (2024). Thus n = 30 yields LoA confidence bands roughly twice as wide as n = 100, which is accepted openly as a prototype-scale budget constraint and noted as a limitation rather than claimed optimal (formal equivalence testing is future work). The LoA are compared with the ±15% (±1.91 g Ca/L nominal) bound set in advance, in line with the use of preset tolerance limits described by Indrayan (2023). Silveira et al. (2024) propose formal tests as an alternative to the plot, which are left for future work. The LoA assume that the differences are roughly normal, so a histogram and a Shapiro-Wilk check are reported. Thirty batches do not remove this assumption; in a related setting, linear regression, Randahl (2026) found that the sample size needed depends on skewness and that a fixed rule of thumb can be too small.

  *Accuracy benchmark context:* The <= 10% MAPE target is a project choice. It matches the band called highly accurate in forecasting studies (Mahsup et al., 2024), which is not a chemical accuracy standard. For scale, Cho et al. (2023) reported a 10.6 ± 8.0% average relative error when controlling calcium in a hydroponic nutrient solution with ion-selective electrodes. Complexometric titration with instrumented endpoint detection reached a standard deviation as low as 0.1 µmol (Shyichuk et al., 2025); the precision of the manual titration used here is measured from its triplicates.

- **Comparative Evaluation Instrument.** A matched split-lot comparison is conducted between n = 5 batches prepared by the conventional manual protocol (Chang et al., 2013) and n = 5 split-lot automated Eggsfert batches drawn from identical homogenized eggshell and vinegar stock. The comparison is a pilot. Each of the five shell and vinegar lots is split into one manual and one automated batch, so the data are five pairs. A manual batch takes seven to ten days, so the five manual batches run at the same time in separate food-grade vessels. Both arms use identical triplicate Patton-Reeder EDTA titration, synchronized total cycle timing, and structured active operator labor time-motion logging (h/batch, disaggregating shell sanitization/prep, active reactor/stirring attendance, and filtration/cleaning-in-place) to compare cycle duration, active operator labor (h/batch), calcium yield (g Ca/L), and batch-to-batch variance / coefficient of variation (CV%). Specifically, Objective 5 active labor logs adjudicate the Financial Feasibility and Cost-Benefit Analysis tiered value-retention (VR) thresholds (<= 1.5 h/batch dry-season labor corresponding to the 48.6% threshold versus 2.0–2.75 h/batch realistic staffing corresponding to the 54.8–58.0% [57.95% exact] thresholds), which only a future full-season trial can test. Because the two arms share lots, their results are paired, and the ordinary F-test and Brown-Forsythe test, which assume independent groups, do not apply. The proposed analysis, for statistician approval, is the Pitman-Morgan test: the correlation r between the sum and the difference of each pair is tested with t = r · √(n − 2) / √(1 − r²), df = 3, two-sided critical value 3.182 (|r| > 0.878). Mean yield and labor time are compared by paired differences with 95% confidence intervals. With five pairs only a very large difference in variance can be detected, so the standard-deviation ratio, CV%, and interquartile range (IQR) are reported as planning estimates, and a non-significant result is not read as equal variance.

**3.2.2 Tomato Seedling Test Protocol and Open-Dataset Publication Plan (Objective 7)**

Specific Objective 7 is met by a four-week screenhouse test on tomato seedlings (*Solanum lycopersicum* cv. Super Pope) at Barangay 173 or a designated campus nursery. It asks two questions: does the Eggsfert solution injure leaves, and does early growth differ when the same amount of calcium is given to the leaves or to the soil? It uses the materials in Table 3.4.1 (50 planting bags, 30 L potting mix, basal 14-14-14 fertilizer). About 0.5 L of mix per pot is enough for a four-week seedling but not for a fruiting plant, so no fruit data are collected.

- **Product and Water Control:** All Eggsfert treatments, including the pre-test, use one finished commissioning batch whose calcium has been titrated in triplicate and whose pH and electrical conductivity are recorded. Because the batch is titrated directly, this test does not depend on the accuracy of the soft sensor and may run while validation is still under way. The batch is kept sealed, cool, and dark under one label and log. It will be more than 30 days old at the last application, so calcium and pH are measured again before the first and the last application, and the dose uses the latest result. If calcium has changed by more than 5 percent or the liquid shows mold, turbidity, or a sour smell, it is not used further, and the adviser decides on a titrated replacement (proposed limits). All treatments use one water source, assayed once for calcium and pH. The Fertilizer and Pesticide Authority is asked in writing whether this internal research use needs a permit, because Presidential Decree No. 1144 also covers the use of an unregistered fertilizer. No plant is treated until its written reply is on file.
- **Leaf-Injury Pre-Test:** About 5 L of the potting mix raises the seedlings and spare plants. About 100 seeds are sown so that 18 plants for the pre-test, 50 for the main test, and spares are available at the same stage. Before the main test, three spare seedlings per strength are sprayed once at 1:500, 1:100, 1:50, 1:20, and 1:10 (about 25, 126, 250, 608, and 1,160 mg Ca/L) and with water, then scored after 48 hours and seven days. The strongest dilution that leaves every plant at an injury score of 0 or 1 becomes the test strength. If only 1:500 passes, the test strength is 1:500 and treatment T3 is replaced by a second set of water-control plants. If plants at 1:500 score above 1, no leaf spraying of Eggsfert goes ahead: the cause is reviewed with the adviser and chemist, and a weaker dilution such as 1:1,000 is pre-tested before any main test. If a water-only plant scores above 1, or if plants die from another cause, the pre-test is repeated. Three plants per strength is a screening number only: no injury in three plants still allows a true injury rate of up to about 63 percent (one-sided 95% bound).
- **Experimental Design:** Randomized Complete Block Design (RCBD) with 5 treatments × 10 replicates (50 single-plant pots in 10 blocks arranged along the light gradient). All pots receive the same basal 14-14-14 rate:
  - T1 (Water Control): water on leaves and water on soil.
  - T2 (Commercial Leaf Spray): NutriHydro CalBor Supreme on leaves at its labeled maintenance rate (2 mL/L on the maker's page), water on soil. The strength on the label of the purchased bottle, and whether it is by weight or by volume, is recorded. This product also contains boron and a chelating agent, so a difference between T2 and the Eggsfert treatments cannot be attributed to calcium alone. The maker promotes it for flowering and fruiting plants, so T2 is a formulation comparator only, and no benefit at the seedling stage is assumed. Before purchase, the label is checked for use on seedlings; if it is not suitable, the adviser chooses another calcium spray or drops T2.
  - T3 (Eggsfert Leaf Spray, 1:500): the untested practitioner dilution (about 25.5 mg Ca/L) on leaves, water on soil.
  - T4 (Eggsfert Leaf Spray, Test Strength): the strength chosen in the pre-test on leaves, water on soil.
  - T5 (Eggsfert Soil Application): the same volume and strength as T4 applied to the soil, water on leaves. T4 and T5 therefore receive the same calcium per plant.
- **Experimental Unit and Main Outcome (proposed):** The experimental unit is one pot with one plant. The main outcome is one value per plant, the highest leaf-injury score recorded for it at any scoring time, so repeated scores are not counted as extra plants. The main comparison is T4 against T1 for leaf injury. All other comparisons are secondary. A plant that dies with leaf injury is given a score of 4. A plant lost for another recorded reason, such as breakage or pests, is not replaced after the first application, keeps its scores up to that day, and is reported as missing. Comparisons use the blocks that are complete for the treatments compared, and a treatment with fewer than eight remaining plants is reported as inconclusive (proposed limit).
- **Application:** Four weekly applications are made between 06:00 and 08:00, starting three days after transplanting. The volume per plant is fixed in the pre-test and is the same for every treatment. The amount of calcium per plant (mg) is calculated from the volume and the titrated strength and is reported for every treatment. The soil surface is covered during leaf spraying so that spray does not drip into the pot. Pots are watered to the same target weight each day.
- **Measurements:** The primary measure is the leaf-injury score (0 = none, 1 = up to 5%, 2 = 6 to 25%, 3 = 26 to 50%, 4 = more than 50% of leaf area), recorded 48 hours after each application and on day 28 by a scorer who does not know the treatment. Secondary measures are plant height (cm), stem diameter (mm), and leaf count each week, and shoot fresh and dry mass (g) and potting-mix pH and electrical conductivity on day 28.
- **Statistical Analysis:** Growth measures are analyzed by ANOVA with treatment and block as factors (alpha = 0.05), with Shapiro-Wilk and Levene checks on the residuals, followed by Tukey's Honestly Significant Difference (HSD). Leaf-injury scores are analyzed with the Friedman test, which keeps the blocks, followed by Holm-adjusted Wilcoxon signed-rank comparisons. After the main comparison of T4 against T1, the planned secondary comparisons are T4 against T5 (leaf or soil) and T5 against T1. The pass rule applies to the Eggsfert leaf treatments, T3 and T4: a treatment passes only if none of its 10 plants scores above 1. This is reported as "no injury above score 1 seen in 10 plants" and not as proof of safety, because zero injured plants out of 10 still allows a true injury rate of up to about 26 percent (one-sided 95% bound). With 10 blocks, a paired comparison has about 80% power only for a difference of about one standard deviation, so a non-significant result is reported as inconclusive and not as proof that two treatments are equal.
- **Limits of the Test:** The test cannot separate injury caused by calcium from injury caused by residual acetic acid, because both rise together with strength. It does not show whether either route prevents blossom-end rot or raises yield.
- **Future Full-Season Trial:** Fruit yield, blossom-end rot, and value retention are left to a later trial with larger containers (about 10 L or more per plant, to be confirmed with an agronomist), a fixed watering plan, and a commercial comparator matched for calcium. For that trial, value retention (VR) is proposed as (Y(Eggsfert) − Y(control)) / (Y(commercial) − Y(control)) at equal calcium per plant, where Y is marketable fruit mass per plant; it can be calculated only if the commercial product performs measurably better than the control. The 60% value used in the cost studies remains an untested assumption until then, and so do the 54.8% and 58.0% deployment thresholds derived from it.
- **Open-Dataset Publication Specification:** Upon thesis completion, all paired 30-batch sensor time series (timestamp (s), mass (g), ph, temperature (°C), state-machine state, moving flags), blank evaporation curves, and 90 triplicate EDTA titration records will be de-identified of personal operator names, documented with a JSON/CSV schema data dictionary and accompanying plain-text documentation, and published openly under a Creative Commons Attribution 4.0 International (CC BY 4.0) license via a permanent public repository (GitHub release archived to Zenodo DOI).

**3.2.3 Research Ethics, Data Privacy (RA 10173), and Chemical/Biosafety Protocol**

- **Human-Subjects Ethics & Data Privacy Act Compliance (Republic Act No. 10173, 2012):** Participation in all barangay officer interviews, community gardener surveys, and ISO/IEC 25010 / UAT evaluations is strictly voluntary and conditional on clearance from the university's research ethics review body (name and clearance number to be inserted once issued), written Barangay 173 council endorsement, and signed written informed consent (available in English and Tagalog). In compliance with Republic Act No. 10173 (Data Privacy Act of 2012), respondent names are replaced with alphanumeric participant codes (BRG-G01..BRG-G50), contact details collected solely for consent verification are stored encrypted separately from analytical responses, raw survey records are retained strictly for thesis defense/verification and purged or anonymized upon graduation, and participants may withdraw at any stage without penalty.
- **Biological & Chemical Laboratory Safety Protocol:** Because raw commercial chicken eggshells carry *Salmonella* and organic residue hazards (Kulshreshtha et al., 2021), all collected shells undergo source rinsing followed strictly by a **boiling-water sanitization and clean air-dry primary protocol**, membrane stripping/assay, and oven drying (<= 80 °C) using chemical splash goggles, N95/particulate dust masks, nitrile gloves, and lab coats prior to reactor loading. **Sodium hypochlorite (NaOCl) bleach is strictly prohibited inside or adjacent to the reactor and vinegar workspace** because contact between hypochlorite and acetic acid (CH3COOH) evolves toxic chlorine gas (Cl2). During Objective 4 EDTA titrations using reagent-grade sodium hydroxide (NaOH, pH >= 12), analysts wear chemical splash goggles, nitrile gloves, and lab coats inside a ventilated university chemistry laboratory; spent alkaline titrant and residual acidic solutions are neutralized (pH 6–8) and disposed of according to university hazardous/chemical waste protocols rather than municipal drains. Reactor hardware runs strictly in monitoring-only mode with automatic physical actuation compile-time disabled during software QA, and automated actuator testing occurs only under supervised bench commissioning after closure of the hardware integration gates.



**3.3 Design of Software, Systems, Product, and/or Processes**


This section presents the design of the software, the system, and the processes that constitute Eggsfert. It begins with the development methodology and its relationship to the Input-Process-Output framework given in Section 3.1.3, proceeds to the visual identity of the system, and then presents the process, data, and network designs through the corresponding diagrams. 

**3.3.1 Project Methodology**

This project uses the Agile (Scrum) method to smoothly combine hardware and software development. By using weekly sprints and daily check-ins, the team can continuously build, test, and adapt all parts of the IoT-based smart calcium extraction reactor and reaction-kinetic soft-sensing platform to ensure everything works together reliably, as illustrated in Figure 3.3.1.

```mermaid
flowchart LR
    PB["Product Backlog (Hardware, Soft Sensor, API, UI)"] --> SP["Sprint Planning & Sprint Backlog"]
    SP --> SE["Weekly Sprint Execution & Daily Scrum"]
    SE --> PI["Testable Product Increment (Bench + Software QA)"]
    PI --> SR["Sprint Review (Adviser & Barangay Feedback)"]
    SR --> RET["Sprint Retrospective & Backlog Refinement"]
    RET --> PB
```

**Figure 3.3.1.** Project Methodology: Agile (Scrum) Framework

**Project Phases:**

- **Requirements and Planning:** The team establishes the foundation for Eggsfert by building the Product Backlog and prioritizing tasks based on technical risk. Critical dependencies—such as the reliable acquisition of the mass signal—are scheduled before deferrable features like historical analytics. Aligning with the System Planning stage, the team focuses on hardware selection, sensor benchmarking, material sourcing, and defining clear Sprint goals. To ensure the system serves its intended users, the team gathers foundational requirements and feedback from key stakeholders, including barangay agricultural officers and community gardeners. This phase also involves compiling baseline laboratory data that will inform the chemical monitoring logic, such as the reaction soft-sensing model.

- **Design:** The physical and digital blueprints are created, translating the Sprint Backlog into concrete hardware, software, and laboratory tasks with strict definitions of "done." This corresponds to the Analysis and Design stage, where the team formulates structural diagrams, maps out the software domain model, and designs the mathematics for the reaction soft-sensing model.

- **Development (Scheduled Construction Phase):** Following proposal approval, the team integrates the microcontroller firmware, the edge algorithms, the backend, the On-Device HMI, and the client applications. Because changes to the firmware, soft-sensor model, or dashboard can easily invalidate one another, the team relies on Daily Scrums to keep hardware and software synchronized and resolve integration conflicts immediately.

- **Testing:** Every Sprint concludes with a testable Product Increment. For Eggsfert, an increment is only considered complete when its behavior is successfully demonstrated on the bench—not just when the code compiles. This rigorous testing includes running the titration program, conducting comparative batch testing, and carrying out the tomato seedling test.

- **Deployment:** The current system increment is presented in a Sprint Review. The team demonstrates the working hardware and software to the project adviser, barangay agricultural officers, and community gardeners. Observations from these real-world demonstrations are recorded as new or revised items in the product backlog.

- **Review/Maintenance:** The team continually improves both the system's accuracy and their own development process. Data from use guide backend updates, including Kalman filter tuning, calibration curve refinement based on titration logs, and ongoing usability corrections to the client applications. Filter and calibration settings are not changed between the settings lock and the end of the 30 validation batches; later changes count as a new version. Table 3.3.1 maps these Scrum phases onto the Input-Process-Output framework.

**Table 3.3.1.** Mapping of Scrum Phases to the Input-Process-Output Framework

| **IPO Framework Stage (3.1.3)** | **Corresponding Scrum Phase** | **Work Performed** |
| --- | --- | --- |
| **System Planning** | Product Backlog, Sprint Planning | Hardware topology reconciliation, sensor benchmarking, gravimetric setup, material sourcing |
| **Analysis & Design** | Sprint Backlog | Structural diagrams, domain model, numbered soft-sensor equations, RCBD seedling-test design |
| **System Building** | Sprint Execution, Daily Scrum | Firmware, binary64 edge algorithm, FastAPI backend, React 19 web dashboard, On-Device HMI, target mobile app |
| **Testing and Validation** | Product Increment | Patton-Reeder EDTA titration over 30 batches, n = 5 paired manual comparison (pilot), four-week 50-pot seedling test |
| **Feedback: System Refinement Loop** | Sprint Review, Sprint Retrospective | Kalman tuning (R, q), evaporation baseline refinement, usability updates |


Agile was chosen over the alternatives for reasons specific to this study. The Waterfall model was rejected because it requires requirements to be fixed before construction begins, whereas several requirements in this project, including the sampling interval, the filter width, and the magnitude of the evaporation baseline, can only be determined by running the reaction and observing the sensors. The Spiral model was considered because it is explicitly risk-driven and this project carries real measurement risk, but its emphasis on extended risk analysis at each cycle suits large projects with long planning horizons rather than a single academic term with a fixed submission date. The Prototyping model was considered and is in fact used within the Agile process as an elicitation instrument, as described in Section 3.2, but on its own it provides no mechanism for scheduling, prioritizing, or closing out work. Scrum retains the iterative refinement that this project requires while imposing the time-boxed structure and the regular demonstrable increment that an undergraduate thesis timetable demands.

**3.3.2 Logo Design**

The visual identity of the platform is presented in Figure 3.3.2, matching the implemented brand logo asset composition (symbol mark at 384 x 533 px paired with wordmark at 960 x 326 px).

```mermaid
flowchart TB
    ROOT["Eggsfert Brand Logo Component (React 19 Asset Suite)"] --> SYM["Eggsfert Symbol (384 x 533 px Visual Mark)"]
    ROOT --> WMK["Eggsfert Wordmark (960 x 326 px Logotype)"]
    ROOT --> SURFACES["Implemented & Target Brand Surfaces"]

    SYM --> SHELL["Cracked Brown Eggshell & Fragments (Waste CaCO3 Input)"]
    SYM --> SPROUT["Three-Leaf Green Sprout (Bioconversion & Plant Growth)"]
    WMK --> TYPE["Flowing Green 'eggsfert' Script + Floating Leaves (Liquid WCA Foliar Spray)"]
    WMK --> STROKE["Earthy Brown & Vibrant Green Palette + Crisp White/Dark-Green Stroke"]

    SURFACES --> WEB["Implemented React 19 Web Commissioning Dashboard (Header & Login)"]
    SURFACES --> HMI["On-Device LVGL HMI (Node 2 480x320 / SingleNode 800x480)"]
    SURFACES --> MOB["Target React Native Client & Printed Bottle-Label Dosing Cards"]
```

**Figure 3.3.2.** Eggsfert Logo Design and Implemented Brand Component Architecture (Brand Logo Asset Composition Across Web, HMI, and Printed Label Surfaces)

As illustrated in Figure 3.3.2, the Eggsfert logo is composed of an illustrative mark and a stylized logotype, each representing core components of the study.

The visual mark features a brown, cracked eggshell from which a vibrant green plant sprouts. The eggshell represents the input of the system—the waste eggshell that is presently discarded as residual waste. The crack at the top, accompanied by small breakaway fragments, signifies that the shell's nutritional value is actively released through processing to cultivate new life. The three-leaf sprout emerging directly from the shell represents the agricultural benefit and the robust growth the fertilizer is intended to support.

Adjacent to the mark, the logotype presents the name "eggsfert" in a bold, flowing green typeface. This fluid, continuous typography reflects the liquid nature of the water-soluble calcium fertilizer output. Scattered around the text are several small, floating leaves, which reinforce the product's application to foliage and the dynamic nature of crop cultivation.

The color palette pairs the earthy, natural browns of the raw eggshell with the rich greens of healthy vegetation. The entire composition is unified by a crisp white and dark green outer stroke, chosen so that the logo remains legible and prominent across various backgrounds.

**3.3.3 System Process Design**

The system process design is presented using two notations, as the guide directs. Because Eggsfert includes a web/mobile application suite and an embedded controller, the data flow of the software system is modeled using Data Flow Diagrams at the context, zero, and child levels. Because the system also includes an embedded controller and client interfaces, the behavior of these components is modeled using system flowcharts.

**3.3.3.1 Data Flow Diagram: Context Diagram**

Figure 3.3.3.1 presents the context diagram, modeling the entire system as a single process numbered zero and identifying the five external entities that exchange data with it.

```mermaid
flowchart LR
    BAO["Barangay Agricultural Officer"] -->|"Batch config & credentials"| SYS(("0.0 Eggsfert System"))
    SYS -->|"Live telemetry, yield & consumption reports"| BAO
    CG["Community Gardener"] -->|"Registration & collection confirmation (Phase 2)"| SYS
    SYS -->|"Alerts, g Ca/L label & dilution ratio"| CG
    RX["Eggsfert Reactor Unit (External Hardware)"] -->|"Mass, pH, temperature telemetry"| SYS
    SYS -->|"Batch recipe & operator-authorized commands (actuation locked)"| RX
    LAB["Laboratory Analyst"] -->|"Triplicate EDTA titration values"| SYS
    SYS -->|"Bland-Altman bias, LoA & MAPE report"| LAB
    ADM["System Administrator"] -->|"User approvals, device tokens & roles"| SYS
    SYS -->|"Audit logs & replay diagnostics"| ADM
```

**Figure 3.3.3.1.** Data Flow Diagram: Context Diagram


In Figure 3.3.3.1, five external entities are recognized. The Barangay Agricultural Officer supplies batch parameters and credentials and receives live telemetry together with yield and consumption reports. The Community Gardener submits a registration request (and, under Phase 2 target pre-field mobile extensions, collection confirmation via eggshell contribution records), and receives the batch-ready alert, the concentration label, and the computed dilution ratio. The Eggsfert Reactor Unit, which is treated as an external entity because it is a physical device outside the software boundary, supplies mass, pH, and temperature telemetry and receives its calibration profile and operator-authorized control commands (with autonomous drain actuation compile-time disabled pending safety release gates). The Laboratory Analyst supplies EDTA titration reference values and receives the validation report containing the bias, the limits of agreement, and the mean absolute percentage error. The System Administrator supplies user approvals and role assignments and receives the audit log.



**3.3.3.2 Data Flow Diagram: Level 0 Diagram**

Figure 3.3.3.2 presents the Level 0 Data Flow Diagram, exploding the single process of the context diagram into the seven major processes of the system and the five logical data stores that serve them.

```mermaid
flowchart TD
    BAO["Barangay Agricultural Officer"] --> P1["1.0 Manage User Access & Roles"]
    ADM["System Administrator"] --> P1
    P1 <--> D1[("D1 Users")]
    RX["Reactor Unit"] -->|"TLS HTTPS IoT Telemetry Uplink (Target: MQTTS)"| P2["2.0 Ingest & Buffer Telemetry"]
    P2 --> D2[("D2 Telemetry / Measurements")]
    D2 --> P3["3.0 Estimate Calcium Concentration"]
    P3 --> P4["4.0 Evaluate Candidate Endpoint & FSM"]
    P4 --> D3[("D3 Batches")]
    P4 --> P5["5.0 Record Batch & Generate Label"]
    LAB["Laboratory Analyst"] -->|"EDTA references"| D4[("D4 Titration References")]
    D4 --> P5
    P5 --> D3
    P5 --> P6["6.0 Notify Community Users"]
    D1 --> P6
    P6 --> D5[("D5 Notifications")]
    P6 --> CG["Community Gardener"]
    D3 --> P7["7.0 Generate Analytics & Reports"]
    D4 --> P7
    P7 --> BAO
    P7 --> LAB
```

**Figure 3.3.3.2.** Data Flow Diagram: Level 0 Diagram


As detailed in Figure 3.3.3.2, the seven major processes interact with the five logical data stores as follows.

Process 1.0, Manage User Access and Roles, authenticates users and applies the role separation between administrators, agricultural officers, and community gardeners, writing to the Users store. Process 2.0, Ingest and Buffer Reactor Telemetry, receives the persistent 60 s device telemetry stream over verified-TLS HTTPS REST (the IoT telemetry ingestion endpoint, persisting transactionally into persistent telemetry records before returning durable commit confirmation to advance Node 1's log cursor; while the server algorithm replay endpoint remains strictly stateless replay, the legacy simulator telemetry route returns HTTP 409 for physical devices, and MQTTS remains a planned transport upgrade), reconciles buffered readings, and writes the series to the Telemetry/Measurements store. Process 3.0, Estimate Calcium Concentration, represents the analytical pipeline (initial baseline linear Kalman mass-loss filter and 5-point median active today; Phase 2 evaporation correction, live calcium mass estimation, and scalar recursive least-squares / Arrhenius completion-time target wiring) and is exploded further in Figure 3.3.3.3. Process 4.0, Evaluate Candidate Endpoint and Monitoring State Machine, evaluates the estimated reaction rate and safety gates (T < 45.0 °C over-temperature ceiling and pH >= 5.20 drain floor) through the seven-state monitoring FSM and signals candidate completion for operator review (with physical drain actuation compile-time disabled in monitoring-only mode pending closure of the hardware integration, active empirical validation, and operational readiness gates in Table 3.1.2).

Process 5.0, Record Batch and Generate Label, closes the batch record, receives the titration reference values supplied by the analyst, and issues the concentration label (digital and printed bottle card) and dilution ratio. Process 6.0, Notify Community Users, draws the recipient list from the Users store and dispatches the batch-ready alert, recording each dispatch in the Notifications store. Process 7.0, Generate Analytics and Reports, reads the accumulated batch records and titration references to produce the web/mobile dashboards and the validation report presented to the agricultural officer and laboratory analyst.

The five logical data stores are D1 Users, holding accounts, roles, and approval status; D2 Telemetry/Measurements, holding the timestamped sensor series for every batch; D3 Batches, holding batch parameters, durations, yields, and estimated concentrations; D4 Titration References, holding the laboratory values used for validation; and D5 Notifications, holding the dispatch record for every alert. (Section 3.3.4 distinguishes which of these tables are currently implemented in the backend server versus planned pre-field extensions.)



**3.3.3.3 Data Flow Diagram: Child Diagram**

Figure 3.3.3.3 presents the child diagram that explodes Process 3.0, separating initial-baseline implemented stages from Phase 2 software integration targets.

```mermaid
flowchart LR
    RAW["Raw Load-Cell, pH & Temp Stream"] --> P31["3.1 Gate Motion/Settling & 5-Pt Median (Initial Baseline; Motion Inactive)"]
    P31 --> P32["3.2 Compute Apparent Loss L(t) (Initial Baseline)"]
    CAL[("Calibration & Blank Store")] --> P33
    P32 --> P33["3.3 Subtract Evap E(t) (Phase 2 Calibration)"]
    P33 --> P34["3.4 Convert CO2 G(t) to X (Phase 2 Mass Balance)"]
    P34 --> P35["3.5 Estimate Ca & [Ca] (Phase 2 Soft Sensor)"]
    P32 --> P36["3.6 Linear Kalman Rate & SD (Initial Baseline)"]
    P34 --> P37["3.7 RLS & Arrhenius ETA (Phase 2 Time Prediction)"]
    P36 --> OUT4["To Process 4.0 Monitoring FSM"]
    P37 --> OUT4
```

**Figure 3.3.3.3.** Data Flow Diagram: Child Diagram of Process 3.0


Within the Process 3.0 decomposition shown in Figure 3.3.3.3, the individual estimation stages are divided as follows:

Process 3.1 gates samples by the motion-disturbance flag and post-disturbance settling window and applies a five-point median pre-filter (implemented in the initial baseline firmware replay engine, while controller task firmware leaves the motion-disturbance flag inactive by default until Phase 2 motor-activity wiring). Process 3.2 converts the filtered mass series into cumulative apparent mass loss (implemented in the initial baseline). Process 3.3 (evaporation subtraction), Process 3.4, and Process 3.5 (calcium mass estimation from Eq. 4) are **Phase 2 integration targets**: in initial baseline live ingestion, evaporation calculation exists only as a standalone helper, estimated calcium mass remains unassigned, and the backend readiness overview service still reports the scientific algorithm status as not yet implemented.

Process 3.6 applies the initial baseline linear Kalman mass-loss filter to obtain the apparent mass-loss rate (g/h) together with its uncertainty (standard deviation in g/h) directly from apparent loss for Process 4.0, subject to commissioning retuning of process noise q and the equilibrium rate threshold (limit to be set from measured end-of-reaction and blank-run rates) under Validation Gates 3 and 6. Process 3.7 fits the conditional kinetic primitives (scalar recursive least-squares estimator and parameterized Arrhenius calculation, both standalone in the initial baseline and not yet wired into live ingestion, leaving predicted time-to-completion unassigned until Phase 2 kinetic identification).



**3.3.3.4 System Flowchart: Mobile and Client Application**

Figure 3.3.3.4 presents the system flowchart of the target community-gardener mobile and client application workflow, covering account registration, authentication, and role-scoped dashboard actions.

```mermaid
flowchart TD
    START(["Launch Client App"]) --> REG{"Registered Account?"}
    REG -- "No" --> SUBMIT["Submit Registration Request"]
    SUBMIT --> WAIT["Await Admin Approval & MFA Policy"]
    WAIT --> LOGIN
    REG -- "Yes" --> LOGIN["Enter Credentials / MFA"]
    LOGIN --> AUTH{"Valid Credentials?"}
    AUTH -- "No" --> ERR["Display Error & Retry"]
    ERR --> LOGIN
    AUTH -- "Yes" --> HOME["Role-Scoped Home Dashboard"]
    HOME --> F1["View Live Batch Status & Telemetry"]
    HOME --> F2["View Concentration Label & Dilution Ratio (15% Margin)"]
    HOME --> F3["View Nearest Barangay Collection Point (Phase 2 Target)"]
    HOME --> F4["View Batch-Ready Alerts (or Printed Dosing Card)"]
    HOME --> F5["View Profile & Contribution History (Phase 2 Target)"]
    F1 --> OUT["Logout / End Session"]
    F2 --> OUT
    F3 --> OUT
    F4 --> OUT
    F5 --> OUT
```

**Figure 3.3.3.4.** System Flowchart: Client Application Workflow

Consistent with Figure 3.3.3.4, on the server side, the implemented initial-baseline read-only native mobile API (server mobile API service) currently exposes mobile authentication and MFA policy, organization listing, and per-organization batch record count endpoints. On launch the application determines whether the user holds a registered account. An unregistered user submits a registration request to the barangay and waits for administrator approval before proceeding. A registered user supplies credentials, and an invalid attempt returns an error and repeats the prompt rather than terminating the session.

Once authenticated the user reaches the home dashboard, from which five target client functions are planned: viewing the live status of a batch together with its predicted completion time (once kinetically calibrated under Validation Gate 6); opening the batch label, which presents the measured/estimated calcium concentration and the computed dilution ratio; and receiving the push notification issued when a batch is ready (with printed bottle-label dosing cards available on-site for non-smartphone users). **Phase 2 target pre-field extensions** beyond the initial-baseline server mobile API service explicitly add F3 (*View Nearest Barangay Collection Point*), F5 (*View Profile & Contribution History*), and collection confirmation (Figure 3.3.3.1), backed by the planned collection-point and eggshell-contribution tables and their corresponding mobile endpoints defined in Section 3.3.4. All paths converge on logout, which terminates the session.




**3.3.3.5 System Flowchart: IoT Reactor Control Process**

Figure 3.3.3.5 presents the deterministic seven-state monitoring finite state machine executed by the ESP32-S3-N16R8 controller (the onboard firmware algorithm) operating in monitoring-only mode with physical drain actuation compile-time disabled.

```mermaid
stateDiagram-v2
    state "Safe Startup" as SafeStartup
    state "Safe Idle" as SafeIdle
    state "Active Monitoring" as ActiveMonitoring
    state "Candidate Review" as CandidateReview
    state "Safety Hold Review" as SafetyHold
    state "Latched Fault" as LatchedFault
    state "Recorded Completion" as RecordedCompletion
    [*] --> SafeStartup
    SafeStartup --> SafeIdle : "Startup config valid & safe sensors"
    SafeStartup --> SafetyHold : "Missing/invalid config or gap"
    SafeStartup --> LatchedFault : "Hard fault or invalid/non-monotonic time"
    SafeIdle --> ActiveMonitoring : "New batch & baseline profile"
    ActiveMonitoring --> CandidateReview : "Rate & pH slope dwell satisfied (T < 45.0 C; actuation locked)"
    ActiveMonitoring --> SafetyHold : "Gap, motion, transfer, over-temp (T >= 45.0 C), or invalid"
    ActiveMonitoring --> LatchedFault : "Hard fault, duplicate seq, or numerical fault"
    CandidateReview --> RecordedCompletion : "Operator completion sign-off (no pH check, pH >= 5.20 applies to drain permission only, actuation locked)"
    CandidateReview --> ActiveMonitoring : "Criterion lost before completion"
    CandidateReview --> SafetyHold : "Gap, motion, over-temp (T >= 45.0 C), or invalid"
    CandidateReview --> LatchedFault : "Hard fault, duplicate seq, or numerical fault"
    SafetyHold --> SafeIdle : "Explicit acknowledge & T < 45.0 C"
    LatchedFault --> SafeIdle : "Acknowledge + E-stop clear + valid sensors"
    RecordedCompletion --> SafeIdle : "Explicit operator acknowledge"
```

**Figure 3.3.3.5.** System Flowchart / State Machine: IoT Reactor Monitoring FSM (Monitoring-Only Mode; Automatic Physical Actuation Compile-Time Disabled)

In Figure 3.3.3.5, the onboard firmware algorithm is initialized at startup with the default live settings and Mode A baseline recipe (134.2 g, 0.95 carbonate fraction, 45.0 g/L acetic acid, 4.0 L volume, streaming mode enabled, and a 45.0 °C thermal ceiling) in both DualNode Node 1 and legacy SingleNode firmware. **Repository parity qualification:** the linear Kalman mass-loss filter, the seven-state monitoring FSM, and the 21 calculation primitives are parity-matched across the backend server and edge firmware, whereas **the 45.0 °C over-temperature fault ceiling and streaming mode (512-sample sliding pH window) are currently edge firmware extensions pending backend algorithm parity sync** (where the backend server's algorithm configuration, replay routine, and device replay schema still omit those extensions and cap stateless replay at 500 samples). Two clock and calibration behaviors verified in firmware are explicitly distinguished: (1) the cloud synchronization time-readiness check (requiring a valid epoch clock threshold) gates Node 2 HTTPS TLS upload only—Node 1 timestamps samples monotonically from a microsecond hardware timer, never enters latched fault from SNTP loss, and cold-reboots into safe startup and safe idle (with an unset batch identifier) during outages exceeding 500 VA UPS hold-up unless power-recovery resumption (Operational Gate 3) is added; and (2) initial baseline controller task firmware ships with uncalibrated placeholder defaults (unity load-cell calibration factor and zero-millivolt neutral/acid pH endpoints, forcing safety hold review), keeps the motion-disturbance flag inactive by default, omits DS18B20 ATC in the non-blocking pH driver and I2C/ADS1115 declarations/drivers on Node 1 (Hardware Gate 1), leaves Node 2 HMI runtime calibration and the operator completion-confirmation UI unimplemented (Operational Gate 1), and resets Node 1 sample sequence numbers to zero while regenerating Node 2 volatile local batch identifiers on reboot (Operational Gate 2) until Phase 2 software integration.

The operator loads prepared eggshells and manually pours the 4.0 L vinegar charge with manual initial mixing at t = 0 (initial baseline sample capture). Active gravimetric logging then proceeds quiescently until Validation Gate 3 wires agitator motion gating—noting that unagitated initial-baseline runs risk hitting the 200,000 s (55.56 h) firmware batch timeout before complete dissolution prior to Phase 2 intermittent agitation calibration, and unflagged stirring with an inactive motion flag passes through the 5-point median filter while bypassing safety-hold motion gating and settling-window reset. Meanwhile, the peristaltic pump stays governed by a 15 s continuous-run manual bench-jog safety pulse cap and monitoring-only mode locks autonomous actuation, after which the controller tares the load cell and references the blank evaporation baseline. Sampling of mass, pH, and temperature executes at 100 Hz (10 ms) MCU polling (10 Hz HX711 DRDY) with 0.5 Hz (2 s) HMI updates and decoupled 60 s persistent batch logging on governing DualNode Node 1.

Each sample passes through the motion/settling gate (motion-disturbance flag and post-disturbance settling window), the five-point median pre-filter, and then the linear Kalman mass-loss filter, which maintains an estimate of the apparent mass-loss rate and its uncertainty, while streaming mode (an edge firmware extension) replaces the 500-sample total-run halt (retained in the backend server for stateless replay) with the 512-sample circular sliding pH-slope ring buffer for uninterrupted batches of at least the 24–29 hour stirred benchmark; the buffer, timeout, and storage are re-checked once the unstirred duration is measured. If measured liquid temperature reaches T >= 45.0 °C, the firmware replay engine immediately triggers an over-temperature fault, marks the sample invalid, and latches safety hold review across acknowledgments until temperature falls below 45.0 °C. Candidate endpoint readiness is evaluated on every cycle, requiring the estimated rate and rolling OLS pH slope plus their conservative uncertainty bounds to remain within commissioned dwell targets (300 s candidate dwell duration, minimum 6 candidate samples) alongside the implemented drain valve floor of pH >= 5.20 paired with the candidate review or recorded completion dwell gate (preserving a 0.31 pH ideal margin—or ~0.20 pH under Davies ionic-strength I ~ 0.955 M activity shift—below the pHeq = 5.509 baseline equilibrium while keeping physical drain actuation locked pending Hardware Gate 1 + DS18B20 ATC, Operational Gates 1–3, and Validation Gates 4, 7, and 8). Importantly, shipped default live configuration sets the equilibrium mass-loss rate threshold to 30.0 g/h while the steady-state linear Kalman rate standard deviation is 17.19 g/h (at dt = 2 s) or 21.85 g/h (at dt = 60 s) against a ~1.93–2.34 g/h average batch rate (56.06 g / 24–29 h), so the sum of absolute rate and Kalman rate standard deviation passes below 30.0 g/h trivially from startup and requires retuning of process noise q and the equilibrium rate threshold (limit to be set from measured end-of-reaction and blank-run rates) during Validation Gates 3 and 6 commissioning.

Every 60 s persistent batch snapshot (plus batch start and recorded completion events) is written by the Node 1 SD batch logger into the local binary telemetry log file as an SD-primary bounded FIFO (4,096-record capacity, holding ~68.27 h at 60 s cadence, with crash-safe temporary-file compaction at a 200-record threshold and a 50-record RAM fallback holding 50 min at 60 s if SD is unmounted). When Wi-Fi and TLS server readiness hold, Node 2 uploads persistent batch log frames via verified-TLS HTTPS REST to the IoT telemetry ingestion endpoint, persisting into persistent telemetry records (64-bit integer CRC-32 record checksum and idempotent device, batch, and sequence constraint) and advancing Node 1's SD checkpoint **only** when HTTP 200 returns durable commit confirmation with matching batch identifier, sequence, and CRC-32 record checksum; if offline, records remain buffered in the SD FIFO (or RAM fallback tracking dropped-packet overflow counters beyond 50 slots). When candidate criteria are satisfied, the controller transitions to candidate review for operator/laboratory verification (keeping the solenoid drain valve closed in monitoring-only mode pending hardware integration, active empirical validation, and operational readiness sign-off), logs the batch, issues the label upon administrative recorded completion disposition, and triggers notification dispatch.


**3.3.4 Database Design**

Figure 3.3.4 presents the entity relationship diagram of the Eggsfert database in PostgreSQL 17, separating implemented core ORM entities from planned pre-field analytical extensions.

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ MEMBERSHIPS : contains
    USERS ||--o{ MEMBERSHIPS : holds
    ORGANIZATIONS ||--o{ DEVICES : owns
    ORGANIZATIONS ||--o{ COLLECTION_POINTS : "hosts (planned)"
    DEVICES ||--o| DEVICE_ALGORITHM_CREDENTIALS : authenticates
    DEVICES ||--o{ DEVICE_TELEMETRY_RECORDS : "persists (idempotent)"
    DEVICES ||--o{ BATCHES : executes
    USERS ||--o{ BATCHES : "initiates (planned)"
    USERS ||--o{ SHELL_CONTRIBUTIONS : "logs (planned)"
    COLLECTION_POINTS ||--o{ SHELL_CONTRIBUTIONS : "receives (planned)"
    BATCHES ||--o{ MEASUREMENTS : records
    BATCHES ||--o{ CONCENTRATION_ESTIMATES : "produces (planned)"
    BATCHES ||--o{ TITRATION_REFERENCES : "validated_by (planned)"
    BATCHES ||--o| BATCH_LABELS : "issues (planned)"
    BATCHES ||--o{ NOTIFICATIONS : "triggers (planned)"
    USERS ||--o{ NOTIFICATIONS : creates
    NOTIFICATIONS ||--o{ NOTIFICATION_RECIPIENTS : targets
    USERS ||--o{ NOTIFICATION_RECIPIENTS : receives
```

**Figure 3.3.4.** Database Design: Entity Relationship Diagram (Implemented Core, Durable Telemetry Table, and Planned Analytical Extensions)


As modeled in Figure 3.3.4, the PostgreSQL 17 schema explicitly separates **implemented core entities** in the backend ORM model layer from **planned pre-field analytical extensions**:

- **Implemented Core Tables:** The core relational schema covers users, organizations, memberships, control center, browser sessions, mobile sessions, mobile access policy, devices (including kind, hardware, firmware, desired configuration, reported configuration, and last contact timestamp), and device algorithm credentials (hashed per-device bearer tokens).
  - *Telemetry and Batch Persistence:* Persistent telemetry records (added via persistent telemetry schema migration) store device identifier, batch identifier, sequence, elapsed time in seconds, mass in grams, pH, temperature in °C, state-machine state, validity flags, unsigned 32-bit CRC-32 record checksum as a 64-bit integer, and receipt timestamp under unique device-sequence constraint idempotency for the IoT telemetry ingestion endpoint. Batches record id, device identifier, and creation timestamp, while measurements store batch identifier, sequence, measurement timestamp, receipt timestamp, pH, electrical conductivity (µS/cm), and temperature (°C).
  - *Operations and Governance:* Additional implemented tables track device logs, device requests, notifications, notification recipients (linking each notification identifier to targeted user identifier), releases, deployments, experiments, and audit trails. The legacy simulator telemetry endpoint remains gated at HTTP 409 for physical devices, while the server algorithm replay endpoint performs strictly stateless algorithm replay verification.
- **Planned Pre-Field Schema Extensions:** Prior to Barangay 173 field validation, an additive database schema migration will add mass (g) (and optional TimescaleDB hypertable partitioning for 1 Hz curves) to measurements, extend batches with operator identifier (linking USERS to BATCHES), dry eggshell mass (g), acid volume (L), acetic acid concentration (g/L), and status, link notifications directly to batch identifier, and introduce five dedicated pre-field tables: concentration estimates (soft-sensor series with uncertainty), titration reference records (preserving replicate rows for triplicate Patton-Reeder EDTA validation by the analyst), batch labels (1:1 issued label with g Ca/L marked as estimated or titrated, 15%-margin dilution ratio, and printed container code), collection point records (barangay eggshell drop-off locations and operating hours, exposed via a planned mobile collection-point endpoint), and eggshell contribution records (gardener feedstock mass deposits, sanitization status, and collection confirmation, exposed via a planned mobile contribution endpoint).


**3.3.5 Network Design**

Figure 3.3.5 presents the Eggsfert network design, organized into a deployment tier at the barangay and an application tier in the cloud.

```mermaid
flowchart LR
    subgraph SITE["Barangay Deployment Tier"]
        N1["Node 1 / Reactor Sensors, Relays & SD FIFO Buffer (Actuation = 0)"]
        N2["Node 2 / On-Device LVGL HMI + TLS Gateway"]
        AP["Barangay 2.4 GHz Wi-Fi AP"]
        N1 <-->|"UART1 Binary Frame + CRC16-CCITT (460800 bps) + Durable Log Ack"| N2
        N2 -->|"Outbound TLS 1.2+ HTTPS Telemetry Uplink (Target: MQTTS)"| AP
    end
    subgraph CLOUD["Cloud Application Tier (Backend Server)"]
        API["FastAPI Backend (REST API + Auth/RBAC)"]
        DB[("PostgreSQL 17 + Redis/Celery")]
        API <--> DB
    end
    AP -->|"Public Internet HTTPS"| API
    API -->|"HTTPS"| WEB["React 19 + Vite Web Admin Dashboard (Implemented)"]
    API -.->|"Bearer API + Simulated FCM"| MOB["React Native App (Mobile Client Scaffold; Phase 2 Sync)"]
    N2 -.->|"NimBLE 5.0 BLE (GATT Telemetry & Hold/Ack/Start; Wi-Fi Provisioning Target)"| MOB
    SITE -->|"Printed Bottle Labels & Dosing Cards"| GARD["Community Gardeners (Offline Fallback)"]
```

**Figure 3.3.5.** Network Design (Implemented Durable HTTPS Telemetry / Web Admin Baseline and Target Mobile/MQTTS Extensions)


As structured in Figure 3.3.5, communication flows across the barangay deployment tier and the cloud application tier as follows.

At the deployment site, the Node 1 controller acquires load-cell (HX711), pH (PH-4502C via a 10k/15k bench divider on GPIO 7 or the planned ADS1115 behind a precision 2:1 divider once Node 1 declares I2C pins and adds the ADS1115 driver; SEN0161 on legacy SingleNode), and DS18B20 temperature telemetry, logging persistent 60 s snapshots directly on Node 1's dedicated FSPI MicroSD FIFO (4,096 records = ~68.27 h, with 50-record RAM fallback = 50 min at 60 s without SD) while streaming 2 s (0.5 Hz) updates over UART1 to Node 2's On-Device HMI. The Node 2 gateway connects over 2.4 GHz Wi-Fi during cloud synchronization initialization using read-only pre-flashed NVS credentials to the facility access point and initiates all outbound traffic via verified-TLS HTTPS REST (using the IoT telemetry ingestion endpoint, advancing Node 1's SD cursor only upon PostgreSQL durable commit confirmation; authenticated MQTTS remains a target upgrade). Because the device initiates all connections, no inbound port forwarding is required and the reactor remains unreachable from outside the local network; Node 2's NimBLE 5.0 BLE gateway service implements authenticated local BLE GATT telemetry relay and remote emergency-hold, acknowledge, and start commands, while field BLE Wi-Fi provisioning remains a Phase 2 target.

In the application tier, the FastAPI server exposes the REST API, verifies device/user credentials, commits durable telemetry to persistent telemetry records, executes stateless algorithm replay checks (the server algorithm replay endpoint for commissioning diagnostics), and communicates with PostgreSQL 17 and Redis/Celery workers. Two client tiers consume the service: the **implemented React 19 and Vite web admin/commissioning dashboard** used by administrators and laboratory analysts, and the **cross-platform React Native (0.88.1 / Expo ^58.0.26) mobile client scaffold**—currently an existing StyleSheet-styled UI/scaffold repository wired to the read-only native bearer API (mobile authentication, MFA policy, and organization listing endpoints) and seeded with legacy mock parameters (21-day / 360 g / 450 mL / 5.72 g/L / 1:42) awaiting Phase 2 REST sync, 134.2 g / 4.0 L alignment, and live FCM notifications for barangay officers and gardeners, supplemented by printed bottle-label dosing cards for smartphone-free access. Because endpoint evaluation executes at the edge, connectivity interruptions suspend cloud reporting without halting batch monitoring (up to the ~68.27 h SD FIFO capacity on DualNode Node 1).


**3.4 Development and Testing**

**Development Phase Requirements**

1. Hardware Requirements: Table 3.4.1 itemizes the prototype hardware, metrological calibration standards, analytical reagents, feedstock, and Objective 7 agronomic consumables reconciled into Ledger 1.

**Table 3.4.1.** Hardware Costings

| **Name / Description / Model** | **Purpose in the Project** | **Price (Original / Reconciled Benchmark)** | **Availability in the Philippines** |
| :--- | :--- | :--- | :--- |
| **Microcontroller & HMI (2x ESP32-S3-DevKitC-1 N16R8 + 4.0-in ST7796S/FT6336 DualNode; vs. 5.0-in Sunton SingleNode)** | Governing v1 **DualNode** (Node 1 controller + Node 2 HMI/TLS gateway, A1 = ₱12,246.00, +₱2,500.00 over ₱9,746.00 SingleNode reference; +₱3,500.00 upper stress bound). Runs the onboard firmware algorithm (including the streaming mode extension), monitoring-only actuation lockout, HTTPS telemetry uplink, and LVGL HMI. | ₱3,140.00 *(DualNode 2x ₱595.00 + ₱1,950.00 4.0-in HMI)* / ₱2,500.00 *(SingleNode ref)* | Shopee / Lazada PH import, verified August 2026 |
| **Load Cell (5 kg Single-Point Load Cell)** | Measures input eggshell mass and reactor mass-loss telemetry for yield tracking (100 Hz MCU polling of 10 Hz HX711 DRDY, 2 s publish cadence to the algorithm task, tare-zeroed with eggshell membrane removed). | ₱99–₱150 *(₱135.00 in A1)* | Makerlab PH |
| **ADC (HX711 24-Bit ADC Breakout)** | Converts the load cell differential analog bridge signal into digital mass readings for the ESP32-S3 controller. | ₱55–₱80 *(₱70.00 in A1)* | Circuitrocks |
| **pH Sensor (PH-4502C + E201-BNC / SEN0161)** | Measures reaction mixture pH during extraction to track neutralization toward equilibrium (pHeq = 5.509 ideal / ~5.40 Davies ionic-strength corrected; implemented drain valve floor pH >= 5.20 paired with candidate review or recorded completion). | ₱1,256–₱2,900 *(₱2,078.00 in A1)* | PowerMav / Erovoutika (DFRobot) |
| **16-Bit ADC Module (ADS1115, I2C Integration + Precision 2:1 Divider)** | Conditions the analog pH sensor output (0–5.0 V scaled via 2 x 10 kOhm ±0.1% divider to 0–2.50 V <= 3.6 V VDD + 0.3 V max; ±4.096 V FSR = 0.250 mV/LSB sensor-referred). **Pending pre-deployment integration:** Node 1 pin configuration currently declares zero I2C SDA/SCL pins and the Node 1 controller lacks an ADS1115 driver and DS18B20 ATC (active bench reads PH-4502C via native GPIO 7 10k/15k divider until Hardware Gate 1 and Operational Gate 1 close). | ₱260.00 *(in DualNode A1; ₱195.00 SingleNode ref)* | Makerlab PH / Circuitrocks |
| **Temperature Probe (DS18B20 Waterproof Temperature Probe)** | Monitors reaction mixture temperature (°C) for T >= 45.0 °C fail-closed over-temperature protection (edge firmware extension pending backend algorithm parity sync), Arrhenius compensation (T(ref) = 25 °C), and pending DS18B20 ATC in the pH driver. | ₱105–₱200 *(₱155.00 in A1)* | Erovoutika |
| **Non-Volatile Data Storage (MicroSD Module + 8 GB Card)** | Hosts the local binary telemetry log file as an SD-primary bounded FIFO (4,096-record capacity = ~68.27 h at 60 s persistent log cadence; 50-record RAM fallback = 50 min without SD; safe temporary-file compaction) on DualNode Node 1. | ₱230–₱300 *(₱265.00 in A1)* | Shopee / Circuitrocks |
| **Electromechanical Actuator (DC Worm Gear Motor, 12 V 40 RPM, 8–10 kg-cm)** | Provides high-torque rotational drive for the mechanical eggshell-crushing stage (5840-31ZY, 8-10 kg-cm). | ₱405–₱505 *(₱455.00 in A1)* | Erovoutika |
| **Motor Driver (L298N) & Agitator Stage (PWM-Driven Agitator)** | L298N (₱79.00) drives the synchronized PWM- and relay-driven crusher motor stage; DualNode adds a PWM-driven agitator (GPIO 14, ₱750.00, absent in SingleNode; locked at 0% duty under monitoring-only actuation lockout). | ₱79.00 *(L298N)* + ₱750.00 *(DualNode agitator)* | Erovoutika / Makerlab PH |
| **Peristaltic Pump (12 V, INTLLAB, 19–100 mL/min)** | Retained behind a 15 s continuous-run manual bench-jog safety pulse cap (4.0 L initial 4.5% w/v cane vinegar charging is manual pour in v1). | ₱370–₱500 *(₱435.00 in A1)* | Makerlab PH |
| **Solenoid Valve (12 V NC) + Manual Bypass Ball Valve** | Controls fail-closed drainage (compile-time disabled in monitoring-only mode, pH >= 5.20 + dwell gate); DualNode adds parallel manual bypass ball valve (₱240.00) for v1 operation while solenoid stays locked off. | ₱350–₱427 solenoid *(₱390.00 solenoid + ₱240.00 bypass = ₱630.00 combined in A1)* | Createk / Lazada FUXING |
| **Inline Sediment Filter (80-Mesh / 177 µm Food-Grade Stainless Steel)** | Installed upstream of the solenoid/bypass drain path below the 15-degree conical sump to trap unreacted shell fragments and membrane residue. | ₱240.00 *(in A1)* | Shopee / Hardware stores |
| **4-Channel Optocoupled Relay Module (+ Hardware NC E-Stop)** | Active-LOW optocoupled relay bank switching 12 V actuators (GPIO 8 NC mushroom switch budgeted at ₱220.00 in DualNode A1, compile-gated as disabled until switch installation; DualNode omits SingleNode's PCF8574 I2C expander, ₱115.00, which is legacy-SingleNode-only). | ₱65–₱150 *(₱110.00 relay + ₱220.00 E-stop in DualNode A1)* | Circuitrocks |
| **Power Supply (12 V 15 A SMPS + 2x LM2596/MP1584 Buck Regulators)** | Provides 12 V actuator power and separate decoupled Node 1/Node 2 5 V logic/analog rails + flyback diodes (₱239.00 DualNode vs. ₱139.00 SingleNode). | ₱450–₱600 *(₱525.00 SMPS + ₱239.00 DualNode reg.)* | Shopee / Plusivo |
| **Containment Container (5 L Food-Grade PP Reaction Vessel)** | Holds crushed eggshell feedstock and vinegar solution during batch processing (4.0 L nominal acid charge). | ₱100–₱200 *(₱185.00 in A1)* | ACE / True Value / Wilcon |
| **Tubing (Chemical-Resistant Silicone Tubing + Fittings)** | Connects pump, reaction vessel, filter, valve, and collection container while resisting weak acetic acid. | ₱150–₱400 *(₱275.00 in A1)* | Shopee |
| **Frame / Dual-Node Enclosure (Plywood or Acrylic + Grommets)** | Supports and protects mechanical and electronic components with dedicated HMI bezel and vibration grommets (₱920.00 DualNode vs. ₱550.00 SingleNode). | ₱300–₱920 *(₱920.00 in DualNode A1)* | Hardware store / Divisoria acrylic shops |
| **Wiring, UART1 Harness, Connectors, Terminal Blocks** | Provides star-ground AGND/PGND terminations and cross-wired UART1 (460,800 bps + 330–1,000 Ohm series resistors; ₱780.00 DualNode vs. ₱550.00 SingleNode). | ₱400–₱800 *(₱780.00 in DualNode A1)* | Circuitrocks |
| **Fasteners and Mounting Hardware** | Secures motor, sensors, pump, tubing, frame, and vessel during prototype assembly. | ₱200–₱400 *(₱300.00 in A1)* | Hardware stores |
| **Subtotal A1 Reactor Hardware (DualNode v1 vs. SingleNode Ref.)** | Itemized DualNode controller, sensors, actuators, enclosure, and harness subtotal (+₱2,500.00 over SingleNode reference; +₱3,500.00 upper stress bound). | **₱12,246.00** *(DualNode A1)* / **₱9,746.00** *(SingleNode ref)* | Reconciled across A1.1–A1.25 |
| **Metrological Calibration Standards (A2: Mass Set, Buffers/KCl, Ref. Thermometer)** | Certified calibration weights (100 g–1 kg, ₱1,450.00), pH 4.01/7.00/10.00 buffers + 3 M KCl (₱592.00), and reference thermometer check (₱300.00); carries into Ledger 2 CAPEX (₱14,588.00 = A1 + A2). | **₱2,342.00** *(Subtotal A2)* | DOST-ITDI / Chemline Scientific |
| **Chemical Reagent and Chelating Agent (Disodium EDTA Dihydrate, 50 g, Reagent Grade)** | Primary titrant for laboratory complexometric EDTA assay (Objectives 4, 5 & 7: at least 108 sample titrations, plus standards, blanks, and spikes) to quantify finished WCA calcium concentration (g/L). | ₱400–₱1,400 *(₱900.00 in A3)* | Chemline Scientific / University stockroom |
| **Caustic Soda (Sodium Hydroxide USP Grade, 500 g)** | Adjusts sample pH >= 12 during calcium-selective EDTA titration. | ₱530.00 *(in A3)* | Dalkem Corp. |
| **Complexometric Indicator (Patton-Reeder / Calconcarboxylic Acid, CAS 3737-95-9, 25 g; supersedes EBT)** | Calcium-selective endpoint indicator at pH >= 12 (superseding Eriochrome Black T, which co-titrates Mg2+ at pH 10; distinct from Calcon CAS 2538-85-4). Run with reagent blanks and matrix-spike recovery checks. | ₱600–₱1,200 *(₱900.00 in A3)* | Chemline Scientific |
| **Calcium Carbonate USP, 250 g (EDTA Primary Standard)** | Standardizes EDTA titrant molarity prior to batch validation assays. | ₱300–₱1,500 *(₱900.00 in A3)* | Dalkem Corp. |
| **Distilled Water (20 L)** | Used for standard preparation, glassware rinsing, dilution, and analytical blanks (15 L base + 5 L Obj. 5). | ₱400.00 *(in A3)* | Refilling station / iMed Pharmacy |
| **Filter Paper, Funnel, Sample Vials & Obj. 5 Consumables** | Separates residual solids from liquid WCA filtrate and covers blanks/spikes plus Objective 5 n = 5 triplicate consumables (₱620 + ₱500 + ₱200). | ₱1,320.00 *(in A3)* | Chemline / Shopee |
| **Burette, Pipettes, Volumetric and Erlenmeyer Flasks** | Used for titration, dilution, and analytical sample preparation (₱4,950.00 cash + ₱2,500.00 in-kind = **₱7,450.00 Subtotal A3**). | ₱0 cash for glassware *(Borrowed; ₱2,500.00 in-kind in A3; ₱6,000 if bought new)* | University Chemistry Laboratory |
| **Optional Calcium by AAS, up to 3 samples (Excluded from Base Cash Budget)** | Optional external cross-check of calcium concentration. EDTA titration remains the primary/reference method for Objective 4; AAS is excluded from the base-case cash budget (₱0.00 in Ledger 1 base; ₱1,950 verified UPLB CAFS-IPB rate vs. ₱4,750 earlier bundled quote). | ₱0.00 base *(Optional ₱1,950 / ₱4,750 external)* | UPLB CAFS-IPB Analytical Services Lab |
| **Tomato Seeds (Super Pope Determinate, 200 pcs)** | Plant material for the Objective 7 50-pot seedling test, the leaf-injury pre-test, and spares. | ₱69–₱200 *(₱150.00 in A4)* | Lazada PH |
| **Planting Bags, 50 pcs** | Containers for the 5-treatment × 10-replicate RCBD tomato seedling test (Objective 7). | ₱105–₱200 *(₱175.00 in A4)* | Anilapack |
| **Potting Mix, 30 L** | Growing medium for the four-week seedling test (about 0.5 L per pot plus 5 L for raising seedlings; not enough for fruiting plants). | ₱450.00 *(in A4)* | Greengarden.ph / Campus soil |
| **NutriHydro CalBor Supreme, 1 L (Commercial Positive Control)** | Commercial calcium leaf-spray comparator for the Objective 7 seedling test (replacing retail-unavailable Yara Caltrac). | ₱1,080.00 *(research procurement)* / ₱960.00/L *(CBA low-end commercial benchmark)* | Own store, Lazada PH / Shopee PH |
| **Complete Fertilizer 14-14-14, 500 g** | Provides uniform basal NPK nutrition across all experimental treatments so calcium source/dose remains the primary treatment factor. | ₱200–₱350 *(₱265.00 in A4)* | Agricultural supply store |
| **Hand Sprayer and Pest Control (₱2,470.00 Subtotal A4)** | Uniform leaf spraying and routine crop protection during the tomato seedling test (A4 total = ₱2,470.00). | ₱230–₱500 *(₱350.00 in A4)* | Shopee / Agricultural supply store |
| **Cane Vinegar Feedstock (A5: 9 x 19 L Carboys, 40 Research Batches)** | Discrete 19 L (₱618.48/carboy) 4.5% w/v Philippine cane vinegar purchasing across 35 automated + 5 Objective 5 manual batches. The budget assumes a full 4.0 L per batch (160 L nominal; 171 L purchased). Because the lower validation levels use diluted vinegar, the expected use is about 136 L, which leaves about 35 L for repeats and spillage. | **₱5,566.32** *(Subtotal A5)* | Metro Manila food-service wholesale |
| **Contingency (A7, 10% of Cash Subtotal A1–A6)** | Allocates ₱1,242.50 for the barangay shell collection/drying kit and leaves ₱1,514.93 in uncommitted contingency (A6 software/cloud = ₱0.00 on free tiers). | **₱2,757.43** *(Subtotal A7)* | Research contingency reserve |
| **Subtotal Summary (Historical Proposal vs. Reconciled Ledger 1)** | Reconciles A1 (₱12,246.00) + A2 (₱2,342.00) + A3 (₱7,450.00) + A4 (₱2,470.00) + A5 (₱5,566.32) + A6 (₱0.00) = ₱30,074.32 subtotal (₱27,574.32 cash + ₱2,500.00 in-kind) plus A7 (₱2,757.43) against ₱32,500.00 planned funding (incl. ₱4,500.00 student top-up and a ₱3,000.00 barangay counterpart that has verbal support only). | **₱16,917.00** *(historical proposal)* / **₱32,831.75 gross (₱30,331.75 net cash; ₱2,168.25 headroom)** *(reconciled Ledger 1)* | Reconciled across Chapter 3, CBA, and Financial Feasibility |

*Note: Table 3.4.1 reconciles the full audited Ledger 1 project budget (A1–A7, ₱30,074.32 subtotal and ₱32,831.75 gross / ₱30,331.75 net cash after ₱2,500.00 in-kind university glassware, leaving ₱2,168.25 cash headroom against ₱32,500.00 planned funding; if the ₱3,000.00 barangay counterpart, which has verbal support only, is not released, cash falls short by ₱831.75; Optional Calcium by AAS is excluded from base cash totals). Each 4.0 L batch yields 51.06 g Ca (51.0552 g on the 85%-acid-capacity basis vs. 51.0515 g on the 40.078 / 100.086 shell-limited stoichiometric basis—a 0.0037 g Ca/batch [₱6.40 five-year NPV: ₱19,424.19 vs. ₱19,417.78] basis difference) and 2,000 L nominal / 2,004 L exact (D = 501) ready-to-use spray at the untested 1:500 working dilution. These figures assume that essentially all of the shell reacts; the "85% acid-capacity" basis equals about 100% shell conversion. In Ledger 2 deployment economics (24 batches/yr, 10% SDR, ₱1,080.00/L research-pack control vs. ₱960.00/L low-end commercial benchmark, 100% of ₱755.00/day statutory minimum wage [Regional Tripartite Wages and Productivity Board – National Capital Region [RTWPB-NCR], 2026; Wage Order No. NCR-28, effective September 26, 2026], and strictly 12-month pH-probe replacement [4 probes across Years 1–4 over 5 yr]), Base CAPEX = ₱14,588.00 assumes an existing municipal 500 VA UPS (never a bare AVR, charging a ₱300.00/yr reserve; greenfield Year-0 500 VA UPS capitalization raises CAPEX to ₱16,088.00, Cash MOOE to ₱10,773.17/yr, Economic NPV to ₱19,061.43, and Fiscal NPV to -₱57,242.32, or CAPEX = ₱17,330.50 / Economic NPV = ₱17,818.93 / Fiscal -₱58,484.82 with collection kit), yielding a conditional, maximum-yield Base Economic NPV = ₱19,424.19 (₱6,041.30 at 85% shell conversion and -₱1,984.58 at 76%, and negative if one garden's demand limits use; see the Cost-Benefit Analysis, Section 8.4) and Barangay Fiscal NPV = -₱56,879.56. At full shell conversion and full use of the output, Economic NPV stays positive across 2.0–2.75 h/batch barangay volunteer labor (₱15,131.12–₱8,691.52), monsoon electric dehydrator backup (<= 80 °C, ₱16,254.13 standalone / ₱7,668.00 combined with 2.5 h/batch), and the **Full Simultaneous Operational Stack** (2.75 h/batch + dehydrator + kit + upper DualNode + 4 discrete 12-month probes: CAPEX = ₱19,330.50, OPEX = ₱16,133.88/yr, Economic NPV = ₱3,048.27, PV(B) / PV(C) = 1.04, IRR = 15.8%, switching VR = 57.95%), establishing the **tiered value-retention thresholds** for a future full-season trial (>= 54.8% realistic staffing + dehydrator; >= 58.0% Full Simultaneous Operational Stack; 48.6% only if Objective 5 proves <= 1.5 h/batch dry-season labor and solar drying avoids electric dehydration).*

2. Software Requirements: Table 3.4.2 itemizes the implemented baseline software stack and target pre-field deliverables across firmware, backend services, client interfaces, and offline analysis.

**Table 3.4.2.** Software Stack (Implemented Baseline and Target Deliverables)

| **Software Name** | **Purpose in the Project** | **Minimum Version & Status** |
| --- | --- | --- |
| Visual Studio Code | Primary IDE for backend, web dashboard, firmware, and target mobile codebases. | 1.90+ (Active) |
| Arduino CLI / Arduino IDE | Compiles and flashes ESP32-S3-N16R8 C++17 firmware (esp32:esp32@3.3.0). | CLI 1.5.1 / IDE 2.0+ (Active) |
| C++17 / FreeRTOS | Dual-core task scheduling, the onboard firmware algorithm, the inter-processor communication protocol, and sensor drivers. | C++17 (Active) |
| LVGL | Embedded C/C++ GUI rendering the local On-Device HMI (800x480 legacy SingleNode; 480x320 governing DualNode). | 8.3+ (Active) |
| Python | Backend API runtime, numerical engine (backend server algorithm math module), and statistical validation. | 3.12+ (Active; Ch 3 min 3.10+) |
| FastAPI | Asynchronous REST API, Argon2id/TOTP auth, CSRF, durable IoT telemetry ingestion, stateless algorithm replay verification, and mobile API endpoints. | 0.115+ (Active; min 0.100+) |
| PostgreSQL | Relational persistence (persistent telemetry records, batches, measurements, notification recipients); TimescaleDB 2.x planned as pre-field time-series extension. | 17 (Active; min 14+; TimescaleDB Planned) |
| Redis & Celery | Durable background worker queues and notification outbox processing (backend server). | Redis 7 / Celery 5.5 (Active) |
| React + Vite + TypeScript | Implemented Web Admin & Commissioning Dashboard (backend web frontend) for device tokens and stateless replay checks. | React 19 / TS 5.9 / Vite 8 (Active) |
| NumPy, Pandas, SciPy | Offline Bland-Altman, MAPE/RMSE, ANOVA/Tukey HSD, and calibration data analysis. | NumPy 1.24+, Pandas 2.0+, SciPy 1.10+ (Analysis) |
| GitHub | Source control and future CC BY 4.0 dataset publication archive. | Web-based (Active) |
| Figma | UI/UX wireframing for On-Device HMI, web dashboard, and target mobile layouts. | Web-based (Active) |
| React Native + Expo (StyleSheet) | Existing cross-platform community gardener mobile client scaffold (styled with React Native StyleSheet; currently seeded with legacy mock parameters [21-day / 360 g / 450 mL / 5.72 g/L / 1:42]) awaiting Phase 2 live REST sync and 134.2 g / 4.0 L parameter alignment over the read-only native mobile API (with printed bottle-label fallback). | RN 0.88.1 / Expo ^58.0.26 / StyleSheet (Scaffold; Phase 2 Sync Target) |
| Android SDK | Packages target React Native client for Android (minimum SDK API Level 24 and target API Level 36). | API Level 24 min / 36 target (Target) |
| MQTT Broker (Mosquitto / EMQX) & FCM | **Target** pre-field MQTTS telemetry broker (reported as not yet integrated) and live FCM push (marked as simulation-only). | 2.0+ / FCM (Target) |


- **Testing Procedures**

The Eggsfert system undergoes structured software, hardware-commissioning, analytical, and acceptance testing:


**1. Functional Testing**

- **Unit Testing**

**Objective:** To verify that each hardware driver and numerical software module functions accurately in isolation prior to system integration.

**Testing Procedure:**

1. Execute host C++17 (Zig 0.17.1 binary64 parity) and Python pytest suites verifying all 21 operations and 6 replay scenarios across the backend server and the onboard firmware algorithm libraries (reference algorithm baseline suite, 29-hour streaming 512-sample sliding pH window, T >= 45.0 °C over-temperature protection, pH >= 5.20 drain gate, and 4,096-record SD FIFO / 50-record RAM fallback logging).
2. Connect each hardware component individually to the ESP32-S3-N16R8 under isolated bench power.
3. Upload a dedicated driver test sketch (HX711, DS18B20, pH ADC, MicroSD, UART1 binary start-of-frame header with CRC16-CCITT) and compare outputs against reference meters/buffers across three trials.

- **Integration Testing**

**Objective:** To verify end-to-end communication across DualNode/SingleNode firmware, HTTPS REST API, PostgreSQL persistence, On-Device HMI, and client dashboards.

**Testing Procedure:**

1. Assemble the commissioned Eggsfert prototype (operating in monitoring-only mode with automatic physical actuation compile-time disabled for software QA; isolated bench power for supervised hardware-gate actuator checks).
2. Connect the ESP32-S3 gateway to Wi-Fi and authenticate against the FastAPI server (the IoT telemetry ingestion endpoint for durable persistence and the stateless server algorithm replay endpoint for parity checks, with X.509 CA trust and device bearer token).
3. Run a controlled test cycle and verify that:
   - Sensor readings and FSM states update live (2 s cadence) on the On-Device HMI;
   - Validated HTTPS REST 60 s telemetry payloads commit transactionally into persistent telemetry records (returning durable commit confirmation to advance Node 1's SD cursor) in PostgreSQL and appear on the React 19 web dashboard;
   - Outage buffering retains records in the Node 1 SD batch logger (local binary telemetry log file, 4,096-record SD FIFO) and synchronizes upon reconnection;
   - Target mobile notifications/labels match recorded batch outputs.

- **Functional Feature Verification**

Table 3.5.1 summarizes the ten-row functional feature verification procedures and expected pass criteria across hardware, sensing, telemetry, and security controls.

**Table 3.5.1.** Functional Feature Verification Matrix

| Feature | Test Procedure | Expected Result |
| --- | --- | --- |
| Automatic Crushing (Hardware Gate 4 Required) | Load dry shells and run supervised commissioning test with synchronized PWM- and relay-driven crusher motor stage (60 s cutoff) and motion-disturbance flag active. | Crusher PWM and relay toggle synchronously within current/timeout bounds while gravimetric updates hold during active motion and the post-disturbance settling window. |
| Eggshell Weight Measurement | Place traceable calibration weights (Hardware Gate 2 & Validation Gate 3) on the load cell before crushing. | HX711 resolves within <= 0.5 g static/settled specification without thermal drift exceedance. |
| pH Monitoring | Immerse calibrated probe in pH 4.01, 7.00, and reaction broth (Validation Gate 4, Hardware Gate 1 + DS18B20 ATC + Operational Gate 1). | On-Device HMI displays calibrated pH within ±0.1 pH; readings < 5.20 (or outside candidate review or recorded completion) block drain permission while keeping automatic physical actuation compile-time disabled in monitoring-only mode. |
| Temperature Monitoring | Place DS18B20 probe in vessel during reaction (Validation Gates 4 and 6). | System logs fluid temperature and immediately triggers an over-temperature fail-closed safety hold review if T >= 45.0 °C (edge firmware extension). |
| Vinegar Charging & Bench-Jog Pump Cap (Hardware Gates Required) | Charge 4.0 L cane vinegar manually in v1 with t = 0 initial mixing (initial baseline sample) followed by quiescent logging until Validation Gate 3, and run supervised <= 15 s continuous-run manual bench-jog pump pulse under bench commissioning. | Manual 4.0 L pour matches gravimetric tare; peristaltic bench-jog pulse cuts off cleanly at 15 s and remains locked off during software QA. |
| Solenoid & Actuator Safety Interlocks | Verify boot, E-stop (GPIO 8 compile-gated as disabled until NC switch installation), and fault states in monitoring-only mode. | All relays boot active-LOW fail-closed (de-energized); manual bypass ball valve handles v1 drainage; E-stop triggers latched fault when installed. |
| Reaction Monitoring & 7-State FSM | Run one full extraction batch (duration to be measured; 24–29 h is the stirred literature benchmark) under streaming mode with a 512-sample pH window (an edge firmware extension) through active monitoring to candidate rate/pH stability. | FSM executes startup initialization with the default live settings and Mode A baseline recipe and transitions safe startup -> safe idle -> active monitoring -> candidate review without hitting the 500-sample replay cap or opening drain autonomously. |
| HTTPS REST Telemetry & Sync | Operate controller online and through deliberate Wi-Fi disconnect (Operational Gates 2 and 3 required). | 60 s persistent records buffer in the SD batch logger (4,096-record SD FIFO / 50-record RAM fallback) offline and commit to the IoT telemetry ingestion endpoint (returning durable commit acknowledgment) on reconnection without HTTP 409 sequence/batch-ID collision. |
| Data Storage & Web/Mobile Views | Complete batch and inspect PostgreSQL records via React web dashboard and target mobile API. | Batch ID, telemetry series, estimated/titrated [Ca], and 15%-margin dilution ratios match database state. |
| User Login & RBAC | Test valid/invalid logins, MFA/CSRF, and role scopes (admin, officer, gardener). | Unauthorized mutations return HTTP 401/403; viewers cannot access admin or device-provisioning actions. |

*Safety Gate Note: During software QA and monitoring-mode operation, physical actuator outputs remain compile-time disabled in monitoring-only mode. Bench actuation tests execute only under isolated, supervised hardware commissioning after closure of the hardware integration, active empirical validation, operational readiness, and DS18B20 ATC release gates (Table 3.1.2).*


**2. Non-Functional Testing**

- **Performance Testing**

**Objective:** To evaluate responsiveness and resource margins under normal operating load.

**Testing Procedure:** Measure sensor acquisition latency, UART1 IPC round-trip latency, HTTPS REST IoT telemetry ingestion and stateless server algorithm replay API response times (and target MQTTS latency when added), LVGL On-Device HMI refresh rate (0.5 Hz / 2 s publish), free heap/PSRAM high-water marks, and notification dispatch latency across complete cycles.

- **Accuracy Testing**

**Objective:** To determine sensor calibration integrity and soft-sensor agreement against Patton-Reeder EDTA titration (Validation Gates 4, 5, and 7).

**Testing Procedure:**

- Calibrate the pH probe using traceable two-point buffers at pH 4.01 and 7.00 (with pH 10.00 check; Beard et al., 2023; Fratz-Berilla et al., 2024) and verify slope/offset stability.
- Calibrate the load cell + HX711 across 0–5 kg, including a continuous 30-hour creep run (Validation Gate 3). The budgeted mass set totals about 1.8 kg, so the upper range, where the filled reactor works, is covered with borrowed traceable masses or with water-filled containers weighed on a calibrated laboratory balance.
- Conduct the 30 paired validation batches (90 triplicate Patton-Reeder EDTA titrations) and compute Bland-Altman bias, 95% LoA, RMSE, and MAPE (<= 10% MAPE target; pre-specified 95% Bland-Altman LoA within ±15% [±1.91 g Ca/L at 12.76 g Ca/L nominal], reported as failed if exceeded), following the scoring rule in Section 3.2.1.

**3. User Acceptance Testing (UAT)**

**Objective:** To determine whether the developed prototype, On-Device HMI, client views, and printed dosing labels are usable and acceptable for intended users.

**Testing Procedure:**

- Invite purposively selected evaluators (n = 5 IT experts and n = 15 barangay agricultural officers/community gardeners, subject to written consent under RA 10173).
- Demonstrate Eggsfert operation and allow evaluators to interact with the On-Device HMI, web/mobile views, and printed bottle-label dosing cards to perform monitoring, batch-status review, and dilution lookup tasks.
- Administer the four-point Likert ISO/IEC 25010 / UAT questionnaire evaluating functional suitability, ease of use, reliability, user interface clarity, security, and overall satisfaction.


**3.5 Description of the Prototype**


Eggsfert is structured at prototype stage as a four-part system built around a single physical reactor: an ESP32-S3-N16R8-governed tabletop unit (governed by the collision-free DualNode Node 1 + Node 2 4.0-inch build at A1 = ₱12,246.00, reconciled against the legacy SingleNode 5.0-inch reference at A1 = ₱9,746.00 which requires an ADS1115 ADC behind a 2:1 resistor divider, a PCF8574 I2C expander, and physical PCB trace cuts on GPIO 18 [load-cell data and touchscreen interrupt conflict] and GPIO 38 [load-cell clock, touchscreen reset, and drain-solenoid relay conflict]), a Python/FastAPI + PostgreSQL 17 backend server, an implemented React 19 + Vite Web Admin & Commissioning Dashboard, and a React Native (0.88.1 / Expo ^58.0.26) mobile client scaffold (currently an existing StyleSheet-styled UI/scaffold seeded with legacy mock parameters awaiting Phase 2 REST sync and 134.2 g / 4.0 L alignment) backed by printed bottle-label dosing cards. Figure 3.5.1 presents the system hierarchy consistent with the network design (Figure 3.3.5) and ERD (Figure 3.3.4).

```mermaid
flowchart TD
    ROOT["Eggsfert System Architecture"] --> RX["Reactor Unit (ESP32-S3-N16R8 DualNode)"]
    ROOT --> BE["Backend Server (FastAPI + PostgreSQL 17)"]
    ROOT --> WEB["Web Admin Dashboard (React 19 + Vite - Implemented)"]
    ROOT --> MOB["Mobile Client & Physical Fallback"]

    RX --> RX1["Node 1 Sensors: HX711, pH (PH-4502C / Planned ADS1115 + 2:1 Div), DS18B20"]
    RX --> RX2["Node 1 DSP & FSM: Median, Kalman Filter, 512-Pt pH Window, Thermal >=45C, pH >=5.20 (Actuation Locked)"]
    RX --> RX3["Node 1 SD Batch Logger (4096-Rec SD FIFO / 50-Rec RAM) -> Node 2 LVGL HMI + TLS HTTPS"]

    BE --> BE1["REST API: Auth (Argon2id/TOTP/CSRF) & RBAC"]
    BE --> BE2["Durable Telemetry Ingestion + Stateless Replay Verification"]
    BE --> BE3["Redis/Celery Outbox & Titration/Dilution Services"]

    WEB --> WEB1["Device Credential Provisioning & Replay Sandbox"]
    WEB --> WEB2["Batch Audit & Release Management"]

    MOB --> MOB1["React Native Mobile Client Scaffold (0.88.1 / Expo ^58.0.26 StyleSheet; Phase 2 Sync)"]
    MOB --> MOB2["Printed Bottle Labels & Laminated Barangay Dosing Cards"]
```

**Figure 3.5.1.** System Hierarchy Chart


The Reactor Unit branch executes initial-baseline sensor acquisition (100 Hz polling on Node 1), five-point median pre-filtering, linear Kalman mass-loss estimation, and the deterministic seven-state monitoring FSM (safe startup through recorded completion initialized with the default live settings and Mode A baseline recipe, operating in monitoring-only mode with automatic physical actuation compile-time disabled pending closure of the hardware integration, active empirical validation, operational readiness, and DS18B20 ATC gates in Table 3.1.2), buffering 60 s persistent records on Node 1's SD-primary FIFO (SD batch logger, 4,096 records = ~68.27 h, with 50-record RAM fallback) while Node 2 renders 2 s live telemetry on the On-Device HMI and uploads records via verified-TLS HTTPS REST (the IoT telemetry ingestion endpoint), with evaporation subtraction, scalar recursive least-squares estimation, Arrhenius time projection, live calcium mass and completion-time output, motion-disturbance flag gating, and runtime calibration UI queued for Phase 2 software integration. The Backend Server branch groups FastAPI services for Argon2id/TOTP authentication, RBAC, device credential management, transactional telemetry persistence, stateless algorithm replay verification, PostgreSQL persistence, and Celery/Redis notification queuing. The Web Admin Dashboard supports administrator provisioning and commissioning diagnostics, while the Mobile Client branch (the mobile client scaffold awaiting Phase 2 REST sync and parameter alignment, plus printed bottle-label dosing cards) delivers batch availability alerts, estimated or titrated g Ca/L concentrations, and conservative crop dilution ratios to officers and community gardeners. Everything under the Reactor Unit firmware is bounded to the chicken-eggshell/cane-vinegar chemistry to be validated (Validation Gate 9 gating quail and duck profiles), whereas backend and client services remain source-agnostic.

**3.6 Implementation Plan**

- **Implementation Overview**

The implementation of Eggsfert integrates, commissions, and deploys the hardware and software components required for water-soluble calcium extraction with a stated concentration at an indoor, ventilated workspace with mains power and Wi-Fi connectivity.

Hardware integration mounts the 5.0 L PP vessel (15-degree conical sump and 80-mesh inline filter), load cell/HX711, pH probe (via 10k/15k bench divider on GPIO 7 or the planned ADS1115 behind a precision 2:1 resistor divider scaling 0–5.0 V to 0–2.50 V once I2C pins and driver are added to Node 1), DS18B20, synchronized PWM- and relay-driven crusher motor stage, PWM-driven agitator, peristaltic pump (15 s manual bench-jog cap; 4.0 L manual pour in v1 with t = 0 manual mixing then quiescent logging until Validation Gate 3), solenoid valve with parallel manual bypass ball valve, and active-LOW optocoupled relays on the decoupled chassis according to the verified pinout (deploying the collision-free DualNode UART1 architecture, whereas legacy SingleNode requires the ADS1115 + 2:1 divider, PCF8574 I2C expander, and physical PCB trace cuts on GPIO 18 [load-cell data and touchscreen interrupt conflict] and GPIO 38 [load-cell clock, touchscreen reset, and drain-solenoid relay conflict]).

Software deployment configures the ESP32-S3 firmware, FastAPI backend, PostgreSQL 17 database (plus planned TimescaleDB and analytical/mobile schema extensions including collection point records and eggshell contribution records), Redis/Celery worker, React 19 web dashboard, On-Device HMI, and mobile client / bottle-label workflow. All physical valve and pump actuation remains compile-time disabled in monitoring-only mode until the hardware integration, active empirical validation, operational readiness, and DS18B20 ATC release gates (Table 3.1.2) are signed off. The research batches do not wait for all of these gates, because some gates are closed by the batches themselves. The proposed order is: (1) before any reaction batch, close Hardware Gates 1 to 3, Validation Gates 1 and 2, and Part A of Validation Gates 3 and 4, and obtain a safety sign-off; (2) under supervision, use the five commissioning and blank runs, with provisional settings, to measure batch duration, evaporation, retained carbon dioxide, and the end-of-reaction rate, which close Part B of Gates 3 and 4 and the settings for Gates 5 and 6; (3) lock the settings, the software version, and the scoring rule in a dated record; (4) run the 30 validation batches with nothing changed, which closes Validation Gate 7, together with the n = 5 manual comparison runs; and (5) run the seedling test with one titrated commissioning batch, which closes Validation Gate 8. Step 5 needs steps 1 and 2 and the written reply on fertilizer use, but not steps 3 and 4. All steps use manual operation with actuators locked.

- **Security**

Eggsfert enforces defense-in-depth controls grounded in the backend server and edge firmware security policies:

- **User Authentication & MFA:** Users authenticate via Argon2id-hashed passwords (argon2-cffi), with TOTP multi-factor authentication (pyotp) enforced for administrative and native mobile policy flows.
- **Role-Based Access Control:** Strict organization-scoped RBAC separates system administrators, barangay agricultural officers, and read-only community gardeners (viewer).
- **Session, CSRF & Device Bearer Tokens:** Browser dashboards use HttpOnly, Secure, SameSite session cookies with explicit X-CSRF-Token and origin validation; native mobile and IoT devices use SHA-256-hashed, revocable, expiring opaque bearer tokens for mobile sessions and device algorithm credentials, never storing secrets in browser localStorage or firmware source.
- **Request Limits & Rate Limiting:** Payload body-limit middleware caps ordinary request sizes, and Redis/database rate limiters protect login, provisioning, and device ingestion routes.
- **Encrypted Communication:** Verified TLS 1.2+ HTTPS (with X.509 root CA validation and SNTP wall-clock verification on Node 2) is enforced outside isolated loopback development, with authenticated MQTTS planned if MQTT telemetry is enabled.
- **Hardware Failsafe & Watchdogs:** Active-LOW relay pre-latching, physical emergency stop (GPIO 8 input, compile-gated as disabled until the normally closed switch is installed), T >= 45.0 °C over-temperature fail-closed safety hold review, watchdog timer tasks, and compile-time monitoring-only actuation lockout protect physical hardware.
- **Database Access Control & Environment Variables:** Backend database connections authenticate as the dedicated PostgreSQL application role (eggsfert) with all passwords, tokens, and signing keys supplied strictly via environment variables and NVS provisioning (with separate least-privilege migration and runtime roles specified as a production-hardening control prior to field deployment).

- **Deployment Phase Requirements**

1. Hardware Requirements: Deployment requires the unified hardware specification itemized in Table 3.4.1 (single commissioned reactor unit—governed by the A1 = ₱12,246.00 DualNode Node 1 + Node 2 build, reconciled against the ₱9,746.00 SingleNode reference requiring the ADS1115 ADC + 2:1 divider, PCF8574 I2C expander, and physical PCB trace cuts on GPIO 18 [load-cell data and touchscreen interrupt conflict] and GPIO 38 [load-cell clock, touchscreen reset, and drain-solenoid relay conflict] alongside GPIO 17 and GPIO 43/44 pin-map awareness—plus the 12 V 15 A SMPS, vessel/tubing/filter/bypass valve, analytical chemistry glassware/reagents, seedling-test materials, a host computer/laptop with >= 8 GB RAM for backend/database hosting, and a 2.4 GHz Wi-Fi router), together with support equipment (USB-C programming cables, hand tools, multimeter, soldering station, laboratory glassware, and PPE/spill neutralization kit).

2. Software Requirements: Deployment requires the verified software stack itemized in Table 3.4.2 (Arduino CLI 1.5.1 / IDE 2.0+, C++17 / FreeRTOS, LVGL 8.3+, Python 3.12+, FastAPI 0.115+, PostgreSQL 17 + planned TimescaleDB 2.x, Redis 7 / Celery 5.5, React 19 + Vite + TypeScript 5.9, NumPy/Pandas/SciPy, and the existing React Native 0.88.1 / Expo ^58.0.26 StyleSheet-styled mobile client scaffold [awaiting Phase 2 REST sync and parameter alignment] / Android SDK minimum API Level 24 and target API Level 36 alongside planned Mosquitto/EMQX MQTTS).

3. Physical Facilities and Materials: The installation site requires continuous 220 V AC electrical power (paired with an external **500 VA uninterruptible power supply [UPS]** for brownout ride-through—never a bare AVR; Base CAPEX ₱14,588.00 assumes an existing municipal UPS vs. ₱16,088.00 Year-0 capitalization—strictly isolated from any <= 80 °C electric dehydrator), adequate mechanical/natural ventilation for evolved CO₂ and trace acetic acid vapor, a rigid vibration-isolated bench surface, stable 2.4 GHz Wi-Fi, sheltered indoor storage for sanitized dry shells and reagent vinegar, PPE and acid/alkali neutralization supplies, a clean water source for post-batch rinsing, and university/barangay waste disposal access.

- **Personnel / Target User**

  - *Researchers:* Hardware assembly, sensor/EDTA calibration (Validation Gates 3–7), firmware/backend deployment, five commissioning and blank runs, 30-batch validation, 50-pot seedling test, UAT facilitation, and open-dataset curation.
  - *Agricultural Officers / Site Operators:* Feedstock loading, On-Device HMI operation, two-point pH buffer calibration, inline filter cleaning, bottle labeling, and diversion reporting.
  - *Community Gardeners:* Viewing batch readiness, g Ca/L concentration labels, and conservative crop dilution ratios via the target mobile app or printed barangay dosing cards.

- **User Training**

Before Barangay 173 deployment, researchers conduct hands-on operator and gardener training covering: (1) Account Login & RBAC; (2) On-Device HMI & Web Dashboard Monitoring; (3) Mobile App & Printed Bottle-Label Dosing Card Interpretation; (4) Safe Feedstock Sanitization, Loading & Two-Point pH Calibration; (5) Chemical/Biological Safety & E-Stop Shutdown; and (6) Basic Power, Wi-Fi, and Sensor Connection Troubleshooting.


**3.7 Implementation Result**

Implementation is currently in a split **initial-baseline software and firmware pre-commissioning stage** (Proposal Defense baseline as of November 2026). On the cloud and administrative side, the FastAPI backend server, PostgreSQL 17 core schema (including persistent telemetry schema migration for persistent telemetry records and the IoT telemetry ingestion endpoint), and React 19 + Vite web commissioning dashboard have been implemented and unit-tested.

On the embedded side, the binary64 onboard firmware algorithm and DualNode (Node 1/Node 2) firmware have been implemented and compile/unit-tested in monitoring-only mode (automatic physical actuation compile-time disabled). Implemented components cover batch recipe stoichiometry, the 5-point median pre-filter, the Joseph-form linear Kalman mass-loss filter, the 7-state monitoring FSM, and the 21 calculation primitives parity-matched with the backend server, alongside edge firmware extensions for streaming mode, the 512-sample sliding pH-slope ring buffer, and over-temperature fault latching at T >= 45.0 °C (pending backend algorithm parity sync), plus the drain valve pH >= 5.20 interlock, 4,096-record SD batch logger FIFO, BLE GATT telemetry and emergency-hold/acknowledge/start relay, and verified-TLS cloud synchronization.

At the same time, the following **Phase 2 software integration items and pre-deployment commissioning gates (Hardware Gates 1–5, Operational Gates 1–3, and DS18B20 ATC)** remain open prior to physical batch runs:

- **Soft-Sensor and Kinetic Wiring:** Evaporation correction (E(t) subtraction), scalar recursive least-squares estimation, and parameterized Arrhenius calculation exist as standalone primitives not yet wired into live ingestion; live estimated calcium mass and predicted time-to-completion remain unassigned (the backend readiness overview service reports the scientific algorithm status as not yet implemented).
- **Sensor Hardware and ATC Integration:** Node 1 I2C SDA/SCL pin declarations and ADS1115 driver integration (Hardware Gate 1) plus DS18B20 ATC in the non-blocking pH driver remain pending (Hardware Gate 6 PCF8574 is legacy-SingleNode-only / N/A on DualNode).
- **Baseline Calibration and Motion Gating:** Controller task firmware leaves the motion-disturbance flag inactive by default (requiring t = 0 manual mixing followed by quiescent logging until Validation Gate 3, with unagitated runs risking the 200,000 s [55.56 h] batch timeout) and ships uncalibrated unity/zero sensor defaults (forcing safety hold review), while the shipped default equilibrium mass-loss rate threshold (30.0 g/h) requires retuning of process noise q and the rate threshold (limit to be set from measured end-of-reaction and blank-run rates) during Validation Gates 3 and 6 commissioning.
- **HMI, Persistence, and Power Recovery:** Node 2 HMI runtime 4.01/7.00 pH and load-cell span calibration plus the operator completion-confirmation UI/IPC remain to be wired (Operational Gate 1). Both volatile Node 1 sample sequence counters (resetting to zero) and volatile Node 2 local batch identifiers reset or collide on reboot (Operational Gate 2), risking HTTP 409 head-of-line SD stalls in cloud synchronization alongside cold-reboot batch recovery (Operational Gate 3).
- **Mobile Client Alignment:** Planned Phase 2 mobile collection-point and shell-contribution tables and endpoints remain queued pre-field extensions while the React Native (0.88.1 / Expo ^58.0.26) StyleSheet mobile client scaffold awaits Phase 2 live REST sync to replace legacy 21-day / 360 g / 450 mL / 5.72 g/L / 1:42 mock seed data.

Physical reactor assembly, written Barangay 173 council endorsement, field deployment, sensor calibration (Hardware Gates 1–5 and Validation Gates 1–4), the 30 paired EDTA validation batches (Validation Gate 7), n = 5 manual comparison runs, and the four-week, 50-pot tomato seedling test (Validation Gate 8) have **not yet commenced** and are scheduled across the remaining Agile sprints through the Final Defense in March 2027.

Table 3.7.1 gives the proposed order of work, subject to adviser confirmation.

**Table 3.7.1.** Proposed Schedule for the Remaining Work

| Period (2027) | Work | Depends on |
| --- | --- | --- |
| January 4 to 17 | Purchase, assembly, weighing of parts, load-cell and pH calibration, 30-hour creep run; written questions to the Fertilizer and Pesticide Authority; ethics application; request for council endorsement; chemist review of the titration method | Adviser approval |
| January 11 | About 100 tomato seeds sown | Seeds and potting mix |
| January 18 to 31 | Five supervised commissioning and blank runs; batch duration measured; first finished batch titrated | Step 1 of the order in Section 3.6 complete |
| January 31 | Settings, software version, and scoring rule locked; decision on batch count (below) | Commissioning results |
| February 1 to 8 | Leaf-injury pre-test: sprayed February 1 on 21-day-old seedlings, scored February 3 and February 8 | One titrated batch; Fertilizer and Pesticide Authority reply |
| February 1 to March 14 | 30 validation batches and titrations; 5 manual batches run in parallel | Settings lock |
| February 8 | Test strength chosen, then transplanting of 28-day-old seedlings | Seven-day pre-test score |
| February 11, 18, and 25 and March 4 | Four weekly applications, each scored after 48 hours | Transplanted seedlings |
| February 15 to 28 | Stakeholder interviews, gardener survey (30 to 50 people), garden baseline count, and user acceptance testing | Working displays; ethics clearance; council endorsement; consent forms |
| March 8 | Day 28 measurements and harvest | Fourth application |
| March 8 to 21 | Analysis and writing; the dataset is released after the final corrections | All results |

*Dependencies.* Validation and the seedling test can overlap because the seedling test uses a batch that is titrated directly. If the titrated batch, the written reply on fertilizer use, or healthy seedlings with at least two true leaves are not ready by February 1, the pre-test, transplanting, and all later plant dates move by the same number of days. The 14 days for commissioning allow about 2.8 days per run, enough for five runs at the 55.56-hour timeout with cleaning. Seedling age and stage are to be confirmed with an agronomist.

*Schedule risk.* With one reactor, 30 validation batches in the 42 days available allow about 1.4 days per batch including cleaning. A batch that ran to the 55.56-hour timeout would allow only about 15 batches in that time. This is possible only if an unstirred batch finishes in roughly the time of the stirred literature benchmark. If the measured duration is longer, the adviser and panel are asked to approve a stirring method, a smaller number of validation batches with wider stated uncertainty, or a later defense date before validation starts.

This section will be populated after execution with the realized reactor build, calibrated soft-sensor accuracy metrics, comparative variance results, seedling-test statistics, and ISO/IEC 25010 UAT outcomes.







**REFERENCES (PRIMARY SUPPORTING STUDIES, 2021–2026)**

Abaa, E. E., Vidal, A. M. K. P., & Valiente, L. D. (2022). AgriSmart: IoT system-based weather monitoring system for smart agriculture in Puerto Princesa, Palawan. In *2022 IEEE 14th International Conference on Humanoid, Nanotechnology, Information Technology, Communication and Control, Environment, and Management (HNICEM)* (pp. 1–6). IEEE. https://doi.org/10.1109/HNICEM57413.2022.10109581

Abu Sneineh, A., & Shabaneh, A. A. A. (2023). Design of a smart hydroponics monitoring system using an ESP32 microcontroller and the Internet of Things. *MethodsX*, *11*, Article 102401. https://doi.org/10.1016/j.mex.2023.102401

Argonza, A. C. L., De Chavez, A. R. D., Supan, R. B., & Cabral, K. P. (2023). A comparative study on the effects of varying concentrations of eggshell tea fertilizer on *Capsicum annum* (bell pepper). *Sinaya: A Philippine Journal for Senior High School Teachers and Students*, *2*(1), 173–199. https://doi.org/10.59588/3027-9283.1058

Bartels, M. F., Miller, Q. R. S., Cao, R., Lahiri, N., Holliman, J. E., Stanfield, C. H., & Schaef, H. T. (2024). Parts-per-million carbonate mineral quantification with thermogravimetric analysis–mass spectrometry. *Analytical Chemistry*, *96*(11), 4385–4393. https://doi.org/10.1021/acs.analchem.3c03936

Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In *Ullmann’s Encyclopedia of Industrial Chemistry* (pp. 1–39). Wiley-VCH. https://doi.org/10.1002/14356007.e19_e01.pub2

Bhargaw, A., Dasgupta, R., Pooja, D. V., Hadimani, A., Shetty, M. G., & Ghosh, S. K. (2024). PRANAM-Ca: An eggshell derived calcium fertilizer and its impact on blossom end rot in tomato cultivation. *Journal of Experimental Agriculture International*, *46*(2), 78–85. https://doi.org/10.9734/jeai/2024/v46i22310

Bogdan, R., Paliuc, C., Crişan-Vida, M., Nimară, S., & Barmayoun, D. (2023). Low-cost internet-of-things water-quality monitoring system for rural areas. *Sensors*, *23*(8), Article 3919. https://doi.org/10.3390/s23083919

Boppana, N. P. D., Snow, R. A., Simone, P. S., Emmert, G. L., & Brown, M. A. (2023). Automated system for performing pH-based titrations. *Instrumentation Science & Technology*, *51*(5), 574–590. https://doi.org/10.1080/10739149.2023.2180031

Briones, R. M., Pastolero, H. L. C., & Galang, I. M. R. (2024). *Prospects for widespread adoption of organic-based fertilizers in the Philippines: A rapid appraisal* (PIDS Discussion Paper Series No. 2024-30). Philippine Institute for Development Studies. https://www.pids.gov.ph/publication/discussion-papers/prospects-for-widespread-adoption-of-organic-based-fertilizers-in-the-philippines-a-rapid-appraisal

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In *British Pharmacopoeia 2025*. Medicines and Healthcare products Regulatory Agency.

Cesana, B. M., & Antonelli, P. (2024). Sample size for agreement studies on quantitative variables. *Epidemiology Biostatistics and Public Health*, *19*(1). https://doi.org/10.54103/2282-0930/23479

Chaibi, R., El Hammoumi, A., & Motahhir, S. (2026). An examination of IIoT and fog computing architectures, applications and challenges from IoT to Industry 4.0. *Discover Computing*, *29*, Article 264. https://doi.org/10.1007/s10791-026-10161-6

Cho, W.-J., Gang, M.-S., Kim, D.-W., Kim, J., Jung, D.-H., & Kim, H.-J. (2023). Decision-tree-based ion-specific dosing algorithm for enhancing closed hydroponic efficiency and reducing carbon emissions. *Frontiers in Plant Science*, *14*, Article 1301490. https://doi.org/10.3389/fpls.2023.1301490

De Lannoye, K., Belt, A., Reinecke, E.-A., & Arnold, L. (2024). The tube furnace with online mass loss measurement as a new bench scale test for pyrolysis. *Fire Technology*, *60*(5), 3689–3707. https://doi.org/10.1007/s10694-024-01590-0

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In *2023 IEEE 9th World Forum on Internet of Things (WF-IoT)* (pp. 1–6). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Dizdar, H., Aydemir, B., & Vatan, C. (2022). Investigation of the effect of load rate on creep and hysteresis errors in strain gauge and piezoelectric force transducer. *Measurement: Sensors*, *22*, Article 100374. https://doi.org/10.1016/j.measen.2022.100374

Ďud’ák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. *IEEE Sensors Journal*, *23*(24), 31178–31195. https://doi.org/10.1109/jsen.2023.3328357

Farasat Memar, K., & Manteghian, M. (2024). Synthesis of calcium acetate nanoparticles in the reaction of acetic acid with calcite. *Chemical Process Design*, *3*(2), 7–33. https://doi.org/10.22111/cpd.2024.49666.1039

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. *IEEE Transactions on Electromagnetic Compatibility*, *66*(5), 1515–1524. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. *Heliyon*, *10*(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Fu, K., Zheng, D., Xiao, Z., Chen, Y., Wang, L., Lian, S., Li, A., & Wu, X. (2023). Correlations between organic matrix and eggshell properties of 3 kinds of eggshells in Muscovy duck (*Cairina moschata*). *Poultry Science*, *102*(9), Article 102836. https://doi.org/10.1016/j.psj.2023.102836

Gautron, J., Stapane, L., Le Roy, N., Nys, Y., Rodriguez-Navarro, A. B., & Hincke, M. T. (2021). Avian eggshell biomineralization: An update on its structure, mineralogy and protein tool kit. *BMC Molecular and Cell Biology*, *22*(1), Article 11. https://doi.org/10.1186/s12860-021-00350-0

González-Herbón, R., González-Mateos, G., Rodríguez-Ossorio, J. R., Prada, M. A., Morán, A., Alonso, S., Fuertes, J. J., & Domínguez, M. (2025). Assessment and deployment of a LSTM-based virtual sensor in an industrial process control loop. *Neural Computing and Applications*, *37*(17), 10507–10519. https://doi.org/10.1007/s00521-024-10560-0

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In *2024 IEEE 22nd International Conference on Industrial Informatics (INDIN)* (pp. 1–6). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Haleema, B., Shah, S. T., Basit, A., Hikal, W. M., Arif, M., Khan, W., Said-Al Ahl, H. A. H., & Fhatuwani, M. (2024). Comparative effects of calcium, boron, and zinc inhibiting physiological disorders, improving yield and quality of *Solanum lycopersicum*. *Biology*, *13*(10), Article 766. https://doi.org/10.3390/biology13100766

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2026). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. *Fluid Phase Equilibria*, *600*, Article 114546. https://doi.org/10.1016/j.fluid.2025.114546

İkiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. *BIO Web of Conferences*, *85*, Article 01003. https://doi.org/10.1051/bioconf/20248501003

Indrayan, A. (2023). Direct use of clinical tolerance limits for assessing the degree of agreement between two methods of measuring blood pressure. *Southern Medical Journal*, *116*(5), 435–439. https://doi.org/10.14423/smj.0000000000001551

International Organization for Standardization. (2023). *ISO/IEC 25010: Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model*.

Jing, T., Li, J., He, Y., Shankar, A., Saxena, A., Tiwari, A., Maturi, K. C., Solanki, M. K., Singh, V., Eissa, M. A., Ding, Z., Xie, J., & Awasthi, M. K. (2024). Role of calcium nutrition in plant physiology: Advances in research and insights into acidic soil conditions — A comprehensive review. *Plant Physiology and Biochemistry*, *210*, Article 108602. https://doi.org/10.1016/j.plaphy.2024.108602

Kalamaras, S. D., Tsitsimpikou, M.-A., Tzenos, C. A., Lithourgidis, A. A., Pitsikoglou, D. S., & Kotsopoulos, T. A. (2024). A low-cost IoT system based on the ESP32 microcontroller for efficient monitoring of a pilot anaerobic biogas reactor. *Applied Sciences*, *15*(1), Article 34. https://doi.org/10.3390/app15010034

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. *Plants*, *12*(8), Article 1640. https://doi.org/10.3390/plants12081640

Kemp, S. (2025). *Digital 2026: The Philippines*. DataReportal. https://datareportal.com/reports/digital-2026-philippines

Kok, C. L., Ho, C. K., Dai, Y., Lee, T. K., Koh, Y. Y., & Chai, J. P. (2024). A novel and self-calibrating weighing sensor with intelligent peristaltic pump control for real-time closed-loop infusion monitoring in IoT-enabled sustainable medical devices. *Electronics*, *13*(9), Article 1724. https://doi.org/10.3390/electronics13091724

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and *Salmonella* adherence in table eggs. *Foods*, *10*(11), Article 2559. https://doi.org/10.3390/foods10112559

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (*Solanum lycopersicum* L.). *International Journal of Biosciences*, *27*(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Liu, D., Liao, X., Ouyang, S., & Li, C. (2022). Combined EEMD with a novel flexible wavelet threshold function for weighing signal denoising approach. *Journal of Sensors*, *2022*, Article 5314532. https://doi.org/10.1155/2022/5314532

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. *Journal of Physics: Conference Series*, *2849*(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Liu, Q. A., & McAuley, K. B. (2025). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. *The Canadian Journal of Chemical Engineering*, *103*(1), 323–338. https://doi.org/10.1002/cjce.25386

Mahato, P. L., Weatherby, T., Ewell, K., Jha, R., & Mishra, B. (2024). Scanning electron microscope-based evaluation of eggshell quality. *Poultry Science*, *103*(3), Article 103428. https://doi.org/10.1016/j.psj.2024.103428

Mahsup, M., Febriani, P. A., Syaharuddin, S., Mandailina, V., Abdillah, A., & Ibrahim, I. (2024). Accuracy rate of least square support vector machine method and its various modifications: A forecasting evaluation on multi-type data. *Ingénierie des Systèmes d’Information*, *29*(3), 927–936. https://doi.org/10.18280/isi.290337

Mansoor, S., Iqbal, S., Popescu, S. M., Kim, S. L., Chung, Y. S., & Baek, J.-H. (2025). Integration of smart sensors and IoT in precision agriculture: Trends, challenges and future prospectives. *Frontiers in Plant Science*, *16*, Article 1587869. https://doi.org/10.3389/fpls.2025.1587869

Mastul, A.-R. H., Awae, A., Bara, Z. J., & Yaro, Y. (2023). The use of IoT on smart agriculture in the Philippines: A narrative review. *Bincang Sains dan Teknologi*, *2*(3), 98–107. https://doi.org/10.56741/bst.v2i03.416

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. *BIO Web of Conferences*, *82*, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Miller, T., Mikiciuk, G., Durlik, I., Mikiciuk, M., Łobodzińska, A., & Śnieg, M. (2025). The IoT and AI in agriculture: The time is now — A systematic review of smart sensing technologies. *Sensors*, *25*(12), Article 3583. https://doi.org/10.3390/s25123583

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Muche, G., Tagele, A., Belay Abera, B., & Mulugeta, A. (2025). Influence of foliar-applied calcium concentrations on growth, yield, and quality of tomato (*Solanum lycopersicum* L.) varieties in Fogera District, Northwest Ethiopia. *International Journal of Agronomy*, *2025*, Article 6407796. https://doi.org/10.1155/ioa/6407796

Nowaczewski, S., Grzegrzółka, B., Gruszczyńska, J., Szablewski, T., Stuper-Szablewska, K., Cegielska-Radziejewska, R., Tomczyk, Ł., Biadała, A., Lewko, L., Szulc, K., Kaczmarek, S., Racewicz, P., Jarosz, Ł., & Hejdysz, M. (2025). Physical and biochemical characteristics of Japanese quail (*Coturnix japonica*) eggs based on shell color. *Animal Science Papers and Reports*, *43*(2), 203–214. https://doi.org/10.2478/aspr-2025-0014

Nur’Aden, S., Fauzan Adziimaa, A., & Aisyah, P. Y. (2025). Smart processing of organic waste into liquid fertilizer: Automation, sensor validation and system performance assessment. In *2025 Eight International Conference on Vocational Education and Electrical Engineering (ICVEE)* (pp. 120–126). IEEE. https://doi.org/10.1109/ICVEE66651.2025.11281403

Palileng, R. E., Ridon, M. V. K. A., & Domingo-Palaoag, T. (2024). Design and architecture of BenguetFresh: An IoT-enabled data-driven system for sustainable agriculture. *Journal of Electrical Systems*, *20*(4s), 736–742. https://doi.org/10.52783/jes.2095

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. *Energies*, *16*(3), Article 1060. https://doi.org/10.3390/en16031060

Philippine Statistics Authority. (2025). *Livestock and poultry quarterly bulletin, January to March 2025*. https://psa.gov.ph/content/livestock-and-poultry-quarterly-bulletin-january-march-2025

Philippine Statistics Authority. (2026). *Livestock and poultry quarterly bulletin, October to December 2025*. https://psa.gov.ph/statistics/livestock-poultry

Putri, N. K., Winarno, B., Setiawan, F. P. D., Hidayatullah, F. S., Dananjaya, M. K., Azqiyah, N., Rafii’, N. ‘A., Syahidah, S. N., Kinasih, S. A., Sari, Z. A., & Hapsari, Z. A. (2025). Optimizing the utilization of egg shell waste for the production of liquid organic fertilizer in Trangsan Village, Gatak, Sukoharjo: Improving welfare and environmental sustainability. *Media Ilmiah Teknik Lingkungan*, *10*(1), 46–51. https://doi.org/10.33084/mitl.v10i1.9941

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. *AlQalam Journal of Medical and Applied Sciences*, *8*(2), 576–580. https://doi.org/10.54361/ajmas.258207

Raiymbekov, Y., Abdurazova, P., & Nazarbek, U. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids as leaching agents. *Mining*, *4*(4), 766–776. https://doi.org/10.3390/mining4040043

Randahl, D. (2026). This is not normal! (Re-) Evaluating the lower n guidelines for regression analysis. *Teaching Statistics*, *48*(2), 130–137. https://doi.org/10.1111/test.70012

Regional Tripartite Wages and Productivity Board – National Capital Region. (2026). *Wage Order No. NCR-28: Providing for a minimum wage increase for private workers in the National Capital Region* (effective September 26, 2026). Department of Labor and Employment. https://nwpc.dole.gov.ph/wp-content/uploads/2026/09/Wage-Order-No.-NCR-28.pdf

Sainz-Hernández, J. C., Renganathan, P., & Rueda Puente, E. O. (2026). Eggshell waste valorization for sustainable agriculture: Applications, nanotechnology advances, and circular bioeconomy perspectives. *Clean Technologies*, *8*(3), Article 69. https://doi.org/10.3390/cleantechnol8030069

Santiago, Y. C., Forbes, E., Sial, I. M., Santonil, H. S. P., Canela, D. N. B., & Maaño, R. C. (2025). IoT-based monitoring and automatic fertilizer for Olmetie lettuce growth in greenhouse environments. *IOP Conference Series: Earth and Environmental Science*, *1572*(1), Article 012020. https://doi.org/10.1088/1755-1315/1572/1/012020

Saraliev, P., Kolev, N., Vlahova-Vangelova, D., Dragoev, S., & Balev, D. (2025). Egg by-products: Composition, bioactive potential, and utilization in the circular economy. *Biomass*, *5*(4), Article 80. https://doi.org/10.3390/biomass5040080

Schiemer, R., Weggen, J. T., Schmitt, K. M., & Hubbuch, J. (2023). An adaptive soft-sensor for advanced real-time monitoring of an antibody-drug conjugation reaction. *Biotechnology and Bioengineering*, *120*(7), 1914–1928. https://doi.org/10.1002/bit.28428

Shyichuk, A., Ziółkowska, D., Lamkiewicz, J., & Kowalska, M. (2025). Calcium determination by complexometric titration with calcein indicator using webcam for endpoint detection. *Water*, *17*(12), Article 1757. https://doi.org/10.3390/w17121757

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Silveira, P. S. P., Vieira, J. E., & Siqueira, J. de O. (2024). Is the Bland-Altman plot method useful without inferences for accuracy, precision, and agreement? *Revista de Saúde Pública*, *58*, Article 1. https://doi.org/10.11606/s1518-8787.2024058005430

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In *2023 5th International Conference on Frontiers Technology of Information and Computer (ICFTIC)* (pp. 311–314). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Strelec, I., Tomičić, K., Zajec, M., Ostojčić, M., & Budžaki, S. (2023). Eggshell-waste-derived calcium acetate, calcium hydrogen phosphate and corresponding eggshell membranes. *Applied Sciences*, *13*(13), Article 7372. https://doi.org/10.3390/app13137372

Tolentino, L. K. S., De Pedro, C. P., Icamina, J. D., Navarro, J. B. E., Salvacion, L. J. D., Sobrevilla, G. C. D., Villanueva, A. A., Amado, T. M., Padilla, M. V. C., Madrigal, G. A. M., & Enriquez, L. A. C. (2021). Development of an IoT-based intensive aquaculture monitoring system with automatic water correction. *International Journal of Computing and Digital Systems*, *10*(1), 1355–1365. https://doi.org/10.12785/ijcds/1001120

Tomažič, S. (2023). Intelligent soft sensors [Editorial]. *Sensors*, *23*(15), Article 6895. https://doi.org/10.3390/s23156895

Tran, K. T. M., Pham, A. X., Nguyen, N. P., & Dang, P. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. *International Journal of Networked and Distributed Computing*, *12*(1), 131–143. https://doi.org/10.1007/s44227-024-00021-4

Ur Rahman, S., Han, J.-C., Ahmad, M., Ashraf, M. N., Khaliq, M. A., Yousaf, M., Wang, Y., Yasin, G., Nawaz, M. F., Khan, K. A., & Du, Z. (2024). Aluminum phytotoxicity in acidic environments: A comprehensive review of plant tolerance and adaptation strategies. *Ecotoxicology and Environmental Safety*, *269*, Article 115791. https://doi.org/10.1016/j.ecoenv.2023.115791

Varma N, M. K., Muppalla, K., Kim, J., Reddy Muli, V. K., & Reddy Pathakunta, L. (2025). Vibration suppression of load cell signal using digital filters. In *2025 7th International Symposium on Advanced Electrical and Communication Technologies (ISAECT)* (pp. 1–7). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Vasquez, F. Y. C., Fuentes, A. G. P., & Casinillo, L. F. (2024). Evaluating eco-friendly soil neutralizers: The use of pulverized eggshells and clam shells in enhancing rice field soil acidity. *EDUCATUM Journal of Science, Mathematics and Technology*, *11*(1), 101–109. https://doi.org/10.37134/ejsmt.vol11.1.10.2024

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. *Proceedings of the ACM on Management of Data*, *1*(2), 1–27. https://doi.org/10.1145/3589775

Wang, H., Ge, Y., Zhang, L., Wei, Y., Li, Q., Zhang, X., & Pan, Y. (2023). The pigments in eggshell with different colour and the pigment regulatory gene expression in corresponding chicken’s shell gland. *Animal*, *17*(5), Article 100776. https://doi.org/10.1016/j.animal.2023.100776

Wang, L., Liu, H., Yu, S., Lu, M., Zhang, Y., Wang, S., & Hou, S. (2025). Transcriptome-based analysis reveals relationship between duck eggshell color and eggshell strength. *BMC Genomics*, *26*(1), Article 410. https://doi.org/10.1186/s12864-025-11452-w

Wang, X., Zhang, J., Vidyarthi, S. K., Xu, M., Liu, Z., Zhang, C., & Xiao, H. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling technologies and value-added applications. *Sustainable Food Technology*, *2*(5), 1409–1427. https://doi.org/10.1039/d4fb00129j

Wegner, M., Kokoszyński, D., & Piwczyński, D. (2026). Quality parameters of table eggs depending on genotype and age in selected laying hens. *Animal Science Papers and Reports*, *44*(1), 113–122. https://doi.org/10.2478/aspr-2026-0008

Wongnen, C., Panpipat, W., Saelee, N., Rawdkuen, S., Grossmann, L., & Chaijan, M. (2023). A novel approach for the production of mildly salted duck egg using ozonized brine salting. *Foods*, *12*(11), Article 2261. https://doi.org/10.3390/foods12112261

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. *Horticulturae*, *11*(8), Article 986. https://doi.org/10.3390/horticulturae11080986

WWF-Philippines. (2026). *Project COPE (Circular Operations for a Plastic Pollution-Free Environment): Caloocan City capacity-building and material recovery facility operations*. https://plasticsmartcities.org/project-cope-circular-operations-for-pollution-free-environment/

Yang, J., Yamamoto, S., Morioka, K., Hemmi, A., Kayanne, H., & Nakajima, H. (2025). Proof-of-concept study of a CD-type microfluidic titration system with an ISFET sensor for microlitre-scale analysis. *Microchimica Acta*, *192*(10), Article 707. https://doi.org/10.1007/s00604-025-07574-3

Zhang, X., Zhang, H., Song, S., Huang, X., Wang, C., & Wang, J. (2023). Backward-sort for time series in Apache IoTDB. In *2023 IEEE 39th International Conference on Data Engineering (ICDE)* (pp. 3196–3208). IEEE. https://doi.org/10.1109/icde55515.2023.00245

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. *Poultry Science*, *101*(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

Zhang, Y., Wen, Z., Wei, T., Wu, N., Yao, Y., Zhao, Y., & Tu, Y. (2026). Eggshell membrane: Composition, extraction, functional properties, and high-value applications in functional foods and nutraceuticals. *Comprehensive Reviews in Food Science and Food Safety*, *25*(3), Article e70485. https://doi.org/10.1111/1541-4337.70485

Zhuang, S., Yang, W., Zhou, Y., Zou, Y., Liu, C., Zhang, L., Tong, M., & Ma, J. (2024). Temperature field analysis and compensation improvement of load cell. *Scientific Reports*, *14*(1), Article 26213. https://doi.org/10.1038/s41598-024-76688-0


**STATUTORY & LEGAL REFERENCES**

Presidential Decree No. 1144. (1977). *Creating the Fertilizer and Pesticide Authority and abolishing the Fertilizer Industry Authority*. Office of the President of the Philippines.

Republic Act No. 9003. (2001). *Ecological Solid Waste Management Act of 2000*. Congress of the Philippines.

Republic Act No. 10173. (2012). *Data Privacy Act of 2012*. Congress of the Philippines. https://privacy.gov.ph


**OTHER SUPPORTING, SOFTWARE, & FOUNDATIONAL STUDIES (PRE-2021 / UNDATED)**

Asio, V. B., Jahn, R., Perez, F. O., Navarrete, I. A., & Abit, S. M., Jr. (2009). A review of soil degradation in the Philippines. *Annals of Tropical Research*, *31*(2), 69–94. https://atr.vsu.edu.ph/article/download/351/342/665

Bland, J. M., & Altman, D. G. (1986). Statistical methods for assessing agreement between two methods of clinical measurement. *The Lancet*, *327*(8476), 307–310. https://doi.org/10.1016/S0140-6736(86)90837-8

Chang, K. C. S., McGinn, J. M., Weinert, E., Jr., Miller, S. A., Ikeda, D. M., & DuPonte, M. W. (2013). *Natural farming: Water-soluble calcium* (Sustainable Agriculture SA-10). College of Tropical Agriculture and Human Resources, University of Hawai‘i at Mānoa.

Kaewmanee, T., Benjakul, S., & Visessanguan, W. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of duck egg. *Journal of the Science of Food and Agriculture*, *89*(4), 625–633. https://doi.org/10.1002/jsfa.3492

Lau, Y. H. (n.d.). *Simple Fertilizer Calculator* [Mobile application]. Google Play Store. Retrieved November 28, 2026, from https://play.google.com/store/apps/details?id=com.bealc.fertilizercalculator

Linnet, K. (1999). Necessary sample size for method comparison studies based on regression analysis. *Clinical Chemistry*, *45*(6), 882–894. https://doi.org/10.1093/clinchem/45.6.882

U.S. Environmental Protection Agency. (1983). *Method 215.2: Calcium (titrimetric, EDTA)*. In *Methods for chemical analysis of water and wastes* (EPA-600/4-79-020, rev. March 1983). U.S. Environmental Protection Agency.

Wellman-Labadie, O., Lemaire, S., Mann, K., Picman, J., & Hincke, M. T. (2010). Antimicrobial activity of lipophilic avian eggshell surface extracts. *Journal of Agricultural and Food Chemistry*, *58*(18), 10156–10161. https://doi.org/10.1021/jf101954g

Wellman-Labadie, O., Picman, J., & Hincke, M. T. (2008). Antimicrobial activity of the Anseriform outer eggshell and cuticle. *Comparative Biochemistry and Physiology Part B: Biochemistry and Molecular Biology*, *149*(4), 640–649. https://doi.org/10.1016/j.cbpb.2008.01.001


