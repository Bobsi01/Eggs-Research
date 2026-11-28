**CHAPTER 1**

**1.   INTRODUCTION**

**1.1. Background of the Study**


Computing technology now underpins the ordinary functioning of Philippine society. As of October 2025, 98.0 million Filipinos used the internet, equivalent to 83.8 percent of the population, while mobile connections numbered 137 million, or 117 percent of the population (Kemp, 2025). More consequential than these figures, however, is the change in what computers are used for. The computer is no longer confined to clerical and communication work; through low-cost microcontrollers and networked sensors, it now observes and regulates physical processes directly, measuring conditions, recording them, and acting upon them without continuous human supervision. Computing has become an instrument for measuring and managing material resources, and not merely information.


The advantage that computerization confers across sectors follows from this capacity. In education, healthcare, banking, governance, and commerce, replacing manual and paper-based procedures with automated systems has converted activities that were once undocumented and dependent on individual recollection into recorded, auditable, and analyzable data. Agriculture has absorbed the same shift most recently. Mansoor et al. (2025) report that integrating sensor networks with Internet of Things platforms now permits remote monitoring, data analysis, and automated control systems across farming operations, while Miller et al. (2025) document the rapid expansion of such systems throughout precision agriculture, alongside low-cost ESP32 and IIoT monitoring deployments for rural agriculture and bio-organic waste processing (Bogdan et al., 2023; Mastul et al., 2023; Song et al., 2023; Al-Fulaiti et al., 2024; Janratchakool et al., 2024; Chaibi et al., 2026). Three fields of computing carry this capability into practice: embedded and Internet of Things development, which allows equipment to sense and report its own condition; web development, which consolidates the resulting data for decision-makers; and cross-platform mobile development, which delivers that information to end users. The present study is situated at the intersection of these three fields.


This computational capability, however, has rarely been applied to the preparation of agricultural inputs, an omission with measurable costs in the Philippines. Approximately half of the country's upland soils are acidic, which inhibits root growth and restricts the uptake of essential nutrients like calcium, making foliar calcium applications a vital agronomic response (Rahman et al., 2024; Jing et al., 2024). Simultaneously, the nation generates a massive, concentrated stream of chemical calcium in the form of discarded eggshells. With Philippine chicken egg production reaching 847.78 thousand metric tons in 2025 (Avinews, 2026), tens of thousands of metric tons of elemental calcium are thrown away by food service institutions as residual waste. Recovering this material would eliminate disposal costs for businesses while addressing a critical agricultural need in a market where fertilizer prices remain high (Briones, 2024).


Eggshell calcium can be made available to plants by converting insoluble calcium carbonate into water-soluble calcium acetate through a simple acid reaction with commercial vinegar (Chang et al., 2013; Silva et al., 2026). Applied as a foliar spray, this calcium input is shown to reduce blossom-end rot and tipburn and improve marketable crop yields across tomato and leafy greens (Karlsons et al., 2023; Bhargaw et al., 2024; Haleema et al., 2024; Ikiz et al., 2024; Laborte & Hitalia, 2025; Muche et al., 2025; Wu et al., 2025). The primary obstacle to its widespread adoption is not the chemistry, but the inability to specify the final product. Current standard practices rely entirely on visual observation, waiting for bubbling to cease, leaving the pH trajectory, reaction completeness, and ultimate calcium concentration completely unknown. A preparation whose chemical strength cannot be measured cannot be safely or reliably dosed for crops.


This measurement problem is fundamentally a computational one that can be solved using Industrial Internet of Things techniques, specifically soft sensing (Tomažič, 2023; González-Herbón et al., 2024). Because the reaction between eggshells and vinegar releases carbon dioxide, the process announces its progress through a continuous, measurable loss of mass. By sampling this mass loss and pH at fixed intervals, the system can estimate the quantity of dissolved calcium within a validated error margin and evaluate candidate chemical equilibrium without requiring expensive gas sensors (De Lannoye et al., 2024). This applies an established virtual sensing framework, using easily measurable physical signals to calculate complex, otherwise unmeasured variables, to an agricultural preparation that has traditionally relied on guesswork.


In response, this study proposes Eggsfert, a barangay-scale Internet of Things reactor that automates the extraction of liquid calcium fertilizer from waste eggshells. Governed by an ESP32 microcontroller, the device integrates a motor crusher, a peristaltic dosing pump, a load cell, and environmental sensors to feed real-time data to a Python and FastAPI backend. The system translates continuous mass loss into an estimated calcium concentration, validated against EDTA titration for accuracy, and evaluates candidate completion through a deterministic seven-state monitoring controller (with physical drain actuation compile-time disabled pending hardware and safety sign-off). Extraction records and computed dilution ratios are then distributed to agricultural officers and to community gardeners via On-Device Human-Machine Interface (HMI) attached directly to the reactor, while remote monitoring is consolidated into the mobile app. By replacing unverifiable judgment with reproducible measurement, the project transforms commercial waste into a quantified agricultural asset, directly advancing Sustainable Development Goal 12: Responsible Consumption and Production.


**1.2.  Statement of the Problem or Opportunity**


**1.2.1 An abundant source of agricultural calcium is discarded while Philippine soils remain calcium-limited.**

Philippine chicken egg production reached 847.78 thousand metric tons in 2025 (Philippine Statistics Authority data, as reported by Avinews, 2026), which implies on the order of eighty thousand metric tons of eggshell annually once the shell fraction of 9 to 12 percent of egg weight is applied (Saraliev et al., 2025). Secondary poultry egg streams—particularly duck eggs, with Philippine Statistics Authority reports recording roughly 14.01 million ducks in inventory and 12.5 thousand metric tons of duck eggs in Q1 2025, alongside commercial quail egg production—contribute additional calcium-rich shell waste, although salted and incubated duck egg streams introduce distinct salt and tissue contamination constraints (Mopera et al., 2021; Li et al., 2022; Wang et al., 2024; corroborated by earlier salting studies by Kaewmanee et al., 2009). Although chicken eggshell material is 95 to 98.5 percent calcium carbonate (Putri et al., 2025), and although Republic Act No. 9003 mandates the diversion of biodegradable waste toward resource recovery, it is almost entirely landfilled. At the same time, approximately half of Philippine upland soils are acidic, and acidity reduces the calcium available to plants while raising aluminium phytotoxicity that disturbs nutrient uptake (Jing et al., 2024; Rahman et al., 2024). A calcium resource is therefore being discarded in a country whose soils are calcium-limited.


**1.2.2 The calcium concentration of the finished fertilizer is unknown, so it cannot be dosed responsibly.**

Because no instrument monitors the extraction, the strength of the resulting solution is never established. Dilution guidance in circulation consequently ranges from one part in twenty to one part in one thousand, a fiftyfold spread, and a preparer has no basis for choosing between them. Where acetic acid is not fully consumed, the residual solution remains acidic and risks injuring the crop it is intended to nourish. This is the central problem the study addresses: a preparation whose strength cannot be stated cannot be applied safely or consistently, regardless of how sound its underlying chemistry may be.


**1.2.3 The endpoint of the extraction is determined visually and cannot be verified.**

The prevailing protocol instructs the preparer to judge completion by checking whether bubbles are still present in the vessel, adding further shells and waiting one to two additional days whenever bubbling persists (Chang et al., 2013). This visual criterion is not confined to informal practice: Strelec et al. (2023) confirmed dissolution by inspecting the vessel every fifteen minutes, and Silva et al. (2026) defined completion as the point at which eggshell pieces had visibly dissolved. The criterion is perceptual rather than quantitative. It depends on the attentiveness and experience of the individual, it cannot be audited afterward, and it produces no evidence that the reaction reached completion.


**1.2.4 Extraction is slow and labour-intensive, requiring sustained human attendance.**

Every stage of the conventional process is performed by hand. Shells are crushed manually, vinegar is measured and poured manually, the vessel is inspected repeatedly across a seven- to ten-day period, and the finished liquid is strained and decanted manually (Chang et al., 2013). Even under controlled laboratory conditions with continuous stirring, complete dissolution in an open system at room temperature required approximately twenty-nine hours (Silva et al., 2026). The cumulative labour requirement discourages consistent production at community scale, and any lapse in attendance extends the cycle further.


**1.2.5 Barangay operators lack a direct on-device monitoring screen and community gardeners have no notification.**

Where water-soluble calcium is produced at the barangay level, agricultural officers have no mechanism by which to observe an ongoing reaction, compare yields across batches, or account for raw material consumption against finished output, and therefore cannot report diversion or productivity to the local government. Community gardeners participating in programs such as Gulayan sa Barangay likewise have no means of knowing when a batch has been completed, at what strength it was produced, or how it should be diluted, and must rely on informal notification or on physically visiting the production site.


**1.3. Statement of Objectives**


**1.3.1. General Objective**

The general objective of this study is to develop Eggsfert, a barangay-scale Internet of Things reactor that automates the extraction of water-soluble calcium fertilizer from waste eggshell and acetic acid and that applies reaction-kinetic soft-sensing to report the calcium concentration of every batch to within a validated margin of laboratory titration, so that community gardens and agricultural officers receive a concentration-verified, dilution-ready organic calcium input rather than a preparation of unknown strength.


**1.3.2. Specific Objectives**


Specifically, the study aims to accomplish the following:


1\. To gather waste eggshell and acetic acid as physical inputs, process them through a tabletop reactor governed by an ESP32 microcontroller and instrumented with a load cell for gravimetric tracking of evolved carbon dioxide, a pH probe, and a temperature sensor, and produce a continuous timestamped telemetry stream of the reaction in progress, achieving mass resolution of 0.5 grams or better and uninterrupted logging across a full batch;

2\. To gather the mass-loss and pH time series from the reactor, process them through a reaction-kinetic soft-sensor model that converts cumulative carbon dioxide loss into fractional conversion and then into estimated calcium concentration, and produce a live concentration estimate in grams of calcium per litre from the first ten minutes of reaction onward;

3\. To gather the noisy raw telemetry, process it through a Kalman filter that estimates reaction rate together with its statistical uncertainty and through a kinetic model fitted to early reaction data, and produce both a deterministic seven-state monitoring endpoint decision (`BOOT_SAFE` through `COMPLETE_RECORDED`, keeping physical drain actuation disabled by default via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` until hardware and safety release gates `HD01-HD06`/`EV01-EV10` are independently closed) and an advance prediction of completion time issued to the operator within 15 percent of the observed value once kinetic parameters are calibrated;

4\. To gather paired measurements from thirty independent validation batches (of the 35 total research batches budgeted in Financial Feasibility, the remaining five being commissioning and blank runs) spanning the operating concentration range, process them through EDTA complexometric titration performed in triplicate as the reference method, and produce a quantified accuracy statement for the soft sensor of no more than 10 percent mean absolute percentage error with limits of agreement within a pre-specified margin;

5\. To gather matched batches prepared by the conventional manual protocol and by Eggsfert from the same feedstock, process them through identical titration and timing measurement, and produce a comparison of cycle time, calcium yield, and batch-to-batch variance in final concentration that demonstrates a reduction in variance relative to the manual method;

6\. To gather batch records from the system database, process them through a Python and FastAPI backend exposed by a REST API, and produce an On-Device HMI for local hardware operation, alongside a unified cross-platform React Native mobile application that now serves both as an analytics platform for officers and a notification guide for community gardeners;

7\. To gather fertilizer produced by Eggsfert and apply it in a replicated pot trial alongside an untreated control and a commercial calcium product, process the resulting plant measurements, and produce evidence of agronomic effect together with a publicly released dataset of all paired reaction curves and titration values.


**1.4. Scope and Limitations**


**1.4.1. Project Scope**

The scope of the project covers the following deliverables, features, and functions:


1\. Instrumented Reactor Fabrication: The design and assembly of a tabletop reactor governed by an ESP32-S3-N16R8 integrated controller-and-display board (ESP32-S3 class), comprising a worm-geared DC motor crusher for eggshell driven through an L298N H-bridge, a peristaltic pump for controlled dosing of clear, filtered commercial Philippine cane vinegar (Suka ng Tubo) standardised at 4.5 per cent w/v acetic acid, a 5.0-litre reaction vessel operated at a 4.0-litre working volume and mounted on a five-kilogram load cell read through an HX711 amplifier, an analog pH probe read through an ADS1115 sixteen-bit converter, a DS18B20 digital temperature probe, and an actuated normally-closed solenoid drain valve protected by an 80-mesh inline sediment filter and switched through an optocoupled relay bank addressed from a PCF8574 expander. All inductive loads carry flyback diodes and the analog supply to the measurement front ends is separately decoupled.

2\. Gravimetric Reaction Tracking: Reaction progress is tracked primarily by mass loss, since carbon dioxide leaving the vessel is measurable directly and the method rests on conservation of mass rather than on a gas sensor calibration. Because raw mass loss also contains evaporation of water and acetic acid, a blank run charged with vinegar alone and no eggshell, held at matched stirring conditions, establishes an empirical evaporation rate function referenced to measured temperature. This baseline is integrated over the elapsed batch and subtracted from cumulative mass loss at every time step, so that the quantity entering the soft sensor is corrected carbon dioxide mass rather than total mass change. Gravimetric sampling is suspended while the crusher motor is energised and resumes five seconds after de-energisation, and raw readings pass through a five-point median filter before state estimation, so that crushing vibration cannot corrupt the record.

3\. Reaction-Kinetic Soft-Sensor Model: A Python implementation that converts cumulative mass loss into fractional conversion and then into estimated calcium concentration, with a kinetic model fitted to early reaction data in order to predict completion time in advance rather than only detect it after the fact.

4\. Filtered Endpoint Detection and Control Loop: A causal discrete-time linear Kalman filter estimating apparent net mass-loss rate and its uncertainty from noisy telemetry, coupled to a deterministic seven-state monitoring finite state machine (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`) that runs identically in the Server (`algorithm_math.py`) and IoT (`EggsFertAlgorithm`) binary64 libraries. Physical actuation remains compile-time disabled in monitoring mode (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, all automatic actuator permissions `false`) until hardware and safety release gates (`HD01-HD06`, `EV01-EV10`) are independently closed; the pH >= 5.8 floor and T < 45 °C ceiling are retained as fail-closed candidate safety gates rather than installed autonomous defaults. The filter and monitoring state machine execute on the microcontroller rather than in the cloud, so batch monitoring completes reliably during a network outage. Telemetry recorded locally is reconciled with the backend once connectivity is restored, by an idempotent chunked protocol: records are written to the MicroSD card in fixed blocks of fifty, each carrying the batch identifier and a monotonically increasing sequence index, and a local block is deleted only after the backend has acknowledged that block identifier, so that an interruption part-way through reconnection resumes at the first unacknowledged block and can neither duplicate nor lose records.

5\. Extensible Multi-Species Calibration Architecture: The reaction model is implemented behind a species-agnostic `BatchRecipe` contract (`shell_g`, `carbonate_fraction`, `acid_g_l`, `acid_volume_l`) alongside conditional `flake_edges`, `species_scaling`, and `salt_dilution` primitives verified in both the Server and IoT algorithm libraries. This architecture explicitly accommodates supplementary clean avian feedstocks—specifically quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells—once lot-specific composition, kinetic/creep behavior, and titration accuracy are empirically validated under Release Gate `EV09`. Within the funded thesis budget (Ledger 1), only the chicken eggshell and cane vinegar profile is empirically validated across thirty paired batches.

6\. Backend Services and Data Persistence: A Python and FastAPI backend exposing a REST API, with a PostgreSQL database with TimescaleDB for time-series telemetry database persisting full telemetry, reaction states, material consumption, batch durations, estimated concentrations, and titrated reference values for every batch performed.

7\. On-Device HMI and Unified App for Barangay Officers: An intelligent local touchscreen interface that displays live telemetry, predicted completion time, historical yield and concentration comparisons, and raw material consumption against output, enabling the barangay to report diversion and productivity.

8\. Unified Mobile Application for Analytics and Dosing Guidance: A cross-platform React Native application serving as the sole remote interface for the system, operating through secure role-based access to serve distinct user groups. For community gardeners it delivers batch-ready push notifications and presents each batch's estimated concentration alongside a computed dilution ratio for safe foliar application. Because that concentration is an estimate bounded at no more than 10 per cent mean absolute percentage error, the dilution engine applies a conservative 15 per cent agronomic safety margin to the estimate before deriving the ratio, so that a recommendation issued at the upper bound of estimation error yields a more dilute spray than the crop tolerance limit rather than a stronger one. The target concentration is read from a crop tolerance table grounded in published dose-response evidence (Ikiz et al., 2024; Muche et al., 2025; Wu et al., 2025) rather than a single constant, since tolerance is crop and cultivar specific. For barangay agricultural officers and system administrators the application absorbs all remote monitoring functions, presenting live telemetry, predicted completion times, historical yield and concentration comparisons, and raw material consumption against output, to enable accurate barangay productivity reporting. No web portal or web dashboard forms part of the system; local operation is served by the On-Device HMI and remote access solely by this application.

9\. Validation Programme: Thirty independent validation batches titrated in triplicate by the EDTA complexometric method as ground truth, giving ninety titrations, drawn from thirty-five research batches in total of which the remaining five are commissioning and blank runs; a matched manual-versus-automated comparison; and a replicated pot trial against an untreated control and a commercial calcium product.


**1.4.2. Limitations**

The project is bounded by the following limitations, which define what is not included within its coverage:

1\. Feedstock and acid reagent specification. Only the waste chicken eggshell and cane vinegar chemistry is empirically validated across the thirty-batch laboratory programme within Ledger 1 funding (₱1,858.50 headroom cannot absorb additional thirty-batch EDTA campaigns for supplementary species). Feedstock source and avian specificity: the primary validated baseline uses waste chicken eggshells (*Gallus gallus domesticus*) collected from local food-service establishments, bakeries and canteens. Supplementary clean avian eggshells—specifically Japanese quail (*Coturnix japonica*) and clean, unsalted duck (*Anas platyrhynchos* / *Cairina moschata*)—are architecturally supported and stoichiometrically verified in the Server and IoT algorithms (`stoichiometry`, `flake_edges`, `species_scaling`, `salt_dilution`; see `05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md`), as corroborated by quail calcium acetate synthesis (Menglieva et al., 2024) and comparative `2021–2025` avian shell studies (Gautron et al., 2021; Kalbarczyk et al., 2022; Zhang et al., 2022; Fu et al., 2023; Kalaycı et al., 2025; Nowaczewski et al., 2025; Wang et al., 2025). However, duck and quail remain gated under Release Gate `EV09` and excluded from enabled operational profiles pending separate empirical validation because duck shell ultrastructure, organic matrix, and calcium deposition vary across breeds and age (Zhang et al., 2022; Fu et al., 2023; corroborated by earlier breed-range assays reporting 75 to 91 per cent `CaCO3` by Ajayan et al., 2020), thicker duck shells (~0.475 mm) and outer cuticle barriers (Kulshreshtha et al., 2021; Mahato et al., 2024; corroborated by earlier Anseriform lipophilic cuticle studies by Wellman-Labadie et al., 2008, 2010) conditionally rescale cycle duration to roughly 63 to 89 hours (exceeding the 30-hour load-cell creep baseline), and `MgCO3` evolution alters the `Ca/CO2` mass ratio. Salted duck eggs (*itlog na maalat*, which absorb significant `NaCl` per Mopera et al., 2021; Li et al., 2022; Wongnen et al., 2023; Wang et al., 2024; corroborated by earlier microstructure work by Kaewmanee et al., 2009), pidan/century eggs, tissue-contaminated *balut* shells, other uncharacterized avian shells (e.g., ostrich), and non-eggshell calcium materials (animal bone, clam shell, oyster shell) are strictly excluded. Shell colour and composition: white and brown chicken eggshells are equally valid inputs and are treated identically, because brown pigmentation arises from protoporphyrin IX deposited in the outer cuticle (a porphyrin precursor, not iron-containing heme) while the underlying mineral phase of both is calcite (Wang, H. et al., 2023; Kalaycı et al., 2025). Design calculations assume commercial chicken eggs averaging 57.5 grams with a shell fraction of approximately 10.5 per cent of egg mass, consistent with the 56.77 to 66.20 gram range measured across genotype and hen age by Wegner et al. (2026), and a calcium carbonate content of 95 per cent by mass, against the approximately 94 per cent calcium carbonate reported by Kalaycı et al. (2025) alongside about 1 per cent magnesium carbonate, 1 per cent calcium phosphate and 4 per cent organic matter. Acid reagent specificity: extraction is validated strictly using clear, filtered commercial Philippine cane vinegar (*Suka ng Tubo*) at a nominal 4.5 per cent w/v acetic acid (assayed per lot by NaOH titration under `EV01`), operating within the 4.0 to 5.0 per cent w/v retail range that Rahouma (2025) confirmed by titration of retail vinegars, measuring cane vinegar at 5.14 per cent by weight (noting w/w and w/v must not be interchanged without density). Glacial and synthetically concentrated acetic acid, industrial-grade reagents, cloudy/unfiltered or spiced vinegars (such as *pinakurat*), and specialty or flavoured vinegars such as coconut, apple cider or balsamic, which carry residual sugars, suspended solids, and uncalibrated organic acids, are explicitly excluded from the reactor's operational scope. Where the Financial Feasibility study retains a concentrated-acid case at higher w/v, it does so solely as an economic sensitivity scenario that is expressly not adopted, and that scenario lies outside the operational envelope defined here.

2\. The product is a calcium nutrient source and not a liming agent. Dissolving calcium carbonate in acetic acid consumes the carbonate that gives limestone its acid-neutralising capacity. The output supplies calcium as a plant nutrient and does not raise soil pH in the manner of agricultural lime. The system addresses the impaired calcium uptake that accompanies soil acidity, not the acidity itself.

3\. The prototype processes approximately one to five litres per batch; every costed evaluation run in this study standardizes on the 4.0-litre working volume in a 5.0-litre vessel (20 percent freeboard for foaming) described in Financial Feasibility, and the study constructs, calibrates and validates one reactor unit only. Industrial production, continuous-flow operation, and multi-reactor deployment are outside the study, and any barangay-scale figures reported are projections derived from prototype data rather than demonstrated throughput. The six-unit clustered configuration appearing in the Financial Feasibility, Market Feasibility and Cost-Benefit analyses is an illustrative scale-up scenario, included to establish whether the design's unit economics improve under replication; it is neither constructed, procured nor deployed within the scope of this study.

4\. Concentration is estimated rather than directly measured. The system infers calcium concentration from mass loss and pH and does not perform an on-board chemical assay. Its accuracy claim extends only as far as the reported agreement with EDTA titration across the validated concentration range.

5\. Gravimetric tracking cannot by itself distinguish evaporation from carbon dioxide. Measured mass loss includes evaporation of water and acetic acid alongside evolved carbon dioxide, and commercial vinegar is largely water, so over a batch of twenty-four to twenty-nine hours the evaporative term is not negligible. It is corrected by a blank baseline run whose evaporation rate is referenced to measured temperature and integrated over the elapsed batch, but the correction is empirical rather than first-principles: it transfers only across conditions resembling the blank run, and the residual after correction is the dominant contributor to the soft sensor error budget and is reported as such rather than absorbed into the headline accuracy figure. Foam ejection or mechanical vibration will still corrupt individual readings, which is why sampling is inhibited during crushing and a median pre-filter precedes state estimation.

6\. The pot trial is a controlled study on a single crop. It is not a multi-site, multi-season field trial and does not establish yield effects under production conditions.

7\. The system requires uninterrupted mains power to log a continuous reaction curve. Battery backup and uninterruptible power supply integration are not included, and a reaction interrupted by a power failure cannot be reconstructed. Network outages, by contrast, are tolerated through on-device buffering and are not a limitation of the system.

8\. The reactor is an academic prototype for controlled indoor use. It is not weatherproofed, is not certified for unattended industrial deployment, and carries no regulatory certification for the commercial manufacture or sale of fertilizer products.






**CHAPTER 2**

**REVIEW OF RELATED LITERATURE AND COMPARISON OF SYSTEMS**

This chapter presents the review of related literature and studies. The researchers have gone through profound readings of the materials, both printed and published from the internet, which have a great significance to the problem during the research process.


**2.1 Review of Related Literature**

The review of related literature examines the facts, principles, algorithms, and theories on which Eggsfert depends: the chemistry by which eggshell calcium carbonate is converted into plant-available calcium acetate, the analytical principle that permits the extent of that reaction to be measured gravimetrically, the algorithmic basis for estimating an unmeasurable concentration from measurable signals, and the agronomic evidence that the resulting product benefits crops. Sources are drawn from peer-reviewed journals published within the last five years.




**2.1.1 Foreign Literature**

Strelec, Tomičić, Zajec, Ostojčić, and Budžaki (2023) characterised the conversion of eggshell waste into calcium acetate using dilute acetic acid, establishing the quantitative basis for the reaction on which Eggsfert operates. Treating 100 grams of eggshell waste with 10 percent acetic acid at room temperature under stirring at 500 revolutions per minute for three hours produced 111.41 ± 2.13 grams of calcium acetate monohydrate, a chemical yield of 79.16 ± 1.98 percent, at a conversion rate of 22.22 grams per litre-hour. The authors also recovered the eggshell membrane as a usable by-product. Significantly for the present study, the authors determined the completion of the dissolution by inspecting the vessel visually every fifteen minutes and taking completion at the three-hour mark, which demonstrates that even in a controlled laboratory setting the endpoint of this reaction is established by human observation rather than by instrument.

*Source: Eggshell-Waste-Derived Calcium Acetate, Calcium Hydrogen Phosphate and Corresponding Eggshell Membranes. Published in Applied Sciences, Volume 13, Issue 13, Article 7372, 2023.*

*URL: https://doi.org/10.3390/app13137372*

Silva, Bittencourt, Simões, and Alves (2026) determined the most efficient processing route for obtaining calcium acetate from eggshell waste, and confirmed that ordinary commercial vinegar containing four to five percent acetic acid is sufficient to drive the conversion without laboratory-grade reagents. Comparing three configurations, the authors found that complete dissolution required approximately twenty-nine hours in an open system at room temperature with stirring at 1,000 revolutions per minute, approximately six and a half hours using a Soxhlet extractor at 90 degrees Celsius, and four and a half hours using a spherical condenser at 90 degrees Celsius, with comparable membrane by-product yields across all three. As with earlier work, completion was defined as the point at which the eggshell pieces had visibly dissolved. Taken together with Strelec et al. (2023), this establishes both that the reaction is feasible with household-grade acid and that the determination of its endpoint remains an unaided visual judgement in the current literature.

*Source: Determination of the Processing Route for Obtaining Calcium Acetate from Eggshell Waste. Published in Sustainability, Volume 18, Issue 3, Article 1448, 2026.*

*URL: https://doi.org/10.3390/su18031448*

Menglieva, Khozhiev, Usmanova, and Tukhtaev (2024) demonstrated the viability of substituting poultry-sector waste for quarried limestone in the manufacture of calcium acetate. Treating 50 grams of quail eggshells with a 10 percent acetic acid solution yielded 60.09 grams of calcium acetate monohydrate, a maximum chemical transformation yield of 76 percent, and X-ray diffraction confirmed the product as calcium acetate with a crystallinity of 72.57 percent. The study confirms that the reaction produces a single, identifiable, high-purity salt rather than a poorly defined mixture, which is a precondition for the present study's premise that the calcium content of the product can be meaningfully stated as a concentration.

*Source: The Technology of Green Synthesis of Calcium Acetate from Quail Egg Shells. Published in BIO Web of Conferences, Volume 82, Article 04001, 2024.*

*URL: https://doi.org/10.1051/bioconf/20248204001*

Extending gravimetric soft-sensing beyond chicken eggshells to quail (*Coturnix japonica*) and duck (*Anas platyrhynchos* / *Cairina moschata*) eggshells requires accounting for species-level mineral, microstructural, and contamination differences documented in verified `2021–2025` avian biomineralization and food-science literature. Gautron, Stapane, Le Roy, Nys, Rodriguez-Navarro, and Hincke (2021) reviewed avian eggshell biomineralization and confirmed that while calcite predominates across avian taxa, shell thickness, pore architecture, organic matrix proteins, and minor mineral inclusions vary substantially by species. Kalbarczyk, Szcześ, Kantor, May, and Sternik (2022) comparatively characterized quail, hen, duck, and pigeon eggshells (with and without membranes) as calcium precursors, establishing both their common calcium-carbonate utility and their distinct inter-species structural profiles. Focusing specifically on ducks, Zhang et al. (2022) quantified age-dependent physical properties, ultrastructure, and calcium deposition in commercial laying ducks, Fu et al. (2023) established significant relationships between organic matrix fractions and shell properties in Muscovy ducks (*Cairina moschata*), and Wang et al. (2025) demonstrated shell-color-linked differences in duck eggshell strength—findings corroborated by earlier breed-range assays reporting 75 to 91 per cent calcium carbonate across duck varieties (Ajayan et al., 2020, other supporting study). Similarly, Nowaczewski et al. (2025) documented physical and biochemical shell variation across Japanese quail (*Coturnix japonica*) color morphs, confirming that species- and lot-specific characterization is required before enabling fixed kinetic presets. Regarding surface transport barriers, Kulshreshtha et al. (2021) and Mahato et al. (2024) characterized the eggshell cuticle as a primary outer physical and chemical layer governing surface permeability (corroborated by earlier waterfowl cuticle studies demonstrating lipophilic barriers on duck shells by Wellman-Labadie et al., 2008, 2010), explaining why unwashed duck shells can exhibit delayed acid wetting relative to chicken shells. Finally, in the Philippine context where duck eggs are heavily processed into *itlog na maalat* (salted eggs), Mopera, Saludo, Flores, Oliveros, and Tan (2021) measured 1.03 per cent sodium chloride in salted Philippine mallard duck eggs, while Li et al. (2022), Wongnen et al. (2023), and Wang et al. (2024) reviewed and quantified sodium chloride diffusion pathways across duck eggshell barriers during brining (corroborated by earlier salting microstructure work by Kaewmanee et al., 2009), establishing why salted and tissue-contaminated *balut* shells must be excluded from enabled reactor profiles unless validated desalination and ion-specific `Na+`/`Cl-` assays confirm crop-safe salinity after dilution.

*Primary Supporting Sources (2021–2025): BMC Molecular and Cell Biology, 22(1), Article 11 (2021), https://doi.org/10.1186/s12860-021-00350-0; Materials, 15(3), Article 934 (2022), https://doi.org/10.3390/ma15030934; Poultry Science, 101(2), Article 101573 (2022), https://doi.org/10.1016/j.psj.2021.101573; Poultry Science, 102(9), Article 102836 (2023), https://doi.org/10.1016/j.psj.2023.102836; Poultry Science, 103(3), Article 103428 (2024), https://doi.org/10.1016/j.psj.2024.103428; Foods, 10(11), Article 2559 (2021), https://doi.org/10.3390/foods10112559; Food Research, 5(4), 279–287 (2021), https://doi.org/10.26656/fr.2017.5(4).025; Foods, 11(19), Article 2949 (2022), https://doi.org/10.3390/foods11192949; Foods, 12(11), Article 2261 (2023), https://doi.org/10.3390/foods12112261; Sustainable Food Technology, 2(5), 1409–1427 (2024), https://doi.org/10.1039/d4fb00129j; Animal Science Papers and Reports, 43(2), 203–214 (2025), https://doi.org/10.2478/aspr-2025-0014; BMC Genomics, 26(1), Article 410 (2025), https://doi.org/10.1186/s12864-025-11452-w. Other Supporting Studies (Pre-2021): Ajayan et al. (2020), https://doi.org/10.13189/azb.2020.080101; Kaewmanee et al. (2009), https://doi.org/10.1002/jsfa.3492; Wellman-Labadie et al. (2008, 2010), https://doi.org/10.1016/j.cbpb.2008.01.001, https://doi.org/10.1021/jf101954g.*

Memar and Manteghian (2024) conducted a kinetic analysis of the acidification of calcium carbonate using acetic acid, examining the effect of temperature at 35, 45, and 50 degrees Celsius and of acid concentration from five to thirty percent by weight on the reaction rate. Increasing either the temperature or the acid concentration produced a directly proportional increase in reaction rate, but at thirty percent by weight the acid was entirely consumed and calcium acetate precipitated out of solution. Applying Response Surface Methodology, the authors identified an optimum of 19.468 percent acetic acid by weight at 50 degrees Celsius, which achieved the highest reaction velocity while keeping the calcium in solution. For Eggsfert, this defines the upper bound of useful acid strength: the reactor must dose enough acid to drive the reaction quickly, but not so much that the product precipitates and clogs the drain path.

*Source: Synthesis of Calcium Acetate Nanoparticles in the Reaction of Acetic Acid with Calcite. Published in Chemical Process Design, Volume 3, Issue 2, December 2024.*

*URL: https://cpd.usb.ac.ir/article_8752.html*

Bartels, Miller, Cao, Lahiri, Holliman, Stanfield, and Schaef (2024) established the quantitative relationship between evolved carbon dioxide and carbonate content, quantifying carbonate minerals down to parts-per-million levels by measuring the mass of carbon dioxide released during thermal decomposition using thermogravimetric analysis coupled to mass spectrometry. The principle the study validates is the one on which the Eggsfert soft sensor rests: because each mole of carbonate that reacts releases exactly one mole of carbon dioxide, the mass a vessel loses as that gas escapes is directly proportional to the quantity of carbonate consumed, and therefore to the quantity of calcium brought into solution. Although the study operates at high temperature rather than at bench-scale acid dissolution, the stoichiometric relationship it exploits is independent of the mechanism by which the carbonate is decomposed.

*Source: Parts-Per-Million Carbonate Mineral Quantification with Thermogravimetric Analysis–Mass Spectrometry. Published in Analytical Chemistry, Volume 96, Issue 11, 2024.*

*URL: https://doi.org/10.1021/acs.analchem.3c03936*

Schiemer, Weggen, Schmitt, and Hubbuch (2023) developed an adaptive soft sensor for the real-time monitoring of a chemical conjugation reaction, addressing the twin problems of high experimental noise and model uncertainty. The authors implemented an Extended Kalman Filter to fuse discrete sensor measurements with the continuous predictions of a kinetic model, updating the estimated reaction state at each step rather than relying on either source alone. The fused estimator reduced prediction error by up to 23 percent relative to the kinetic model used on its own, with an average improvement of 17.2 percent across the test set. This study supplies the algorithmic foundation of Eggsfert, which applies the same principle of fusing a noisy physical signal with a kinetic model in order to estimate a quantity that no probe measures directly.

*Source: An Adaptive Soft-Sensor for Advanced Real-Time Monitoring of an Antibody-Drug Conjugation Reaction. Published in Biotechnology and Bioengineering, Volume 120, Issue 7, pages 1914–1928, 2023.*

*URL: https://doi.org/10.1002/bit.28428*

Sainz-Hernández, Renganathan, and Rueda Puente (2026) reviewed the valorisation of eggshell waste for sustainable agriculture, synthesising its applications, recent nanotechnology advances, and its place within circular bioeconomy thinking. The review establishes that several million metric tons of eggshell residue are generated worldwide each year, that this residue is predominantly calcium carbonate in the calcite form, and that its conversion into plant-available calcium is a recognised route to agricultural value rather than a novel proposition. The review therefore situates Eggsfert within an established field and confirms that the material supply underpinning the project is substantial and continuous.

*Source: Eggshell Waste Valorization for Sustainable Agriculture: Applications, Nanotechnology Advances, and Circular Bioeconomy Perspectives. Published in Clean Technologies, Volume 8, Issue 3, Article 69, 2026.*

*URL: https://doi.org/10.3390/cleantechnol8030069*


**2.1.2 Local Literature**

Argonza, De Chavez, Supan, and Cabral (2023) conducted a comparative study in the Philippines on the effect of eggshell tea, a liquid calcium fertilizer produced by steeping eggshells, on Capsicum annuum or bell pepper. The researchers tested four mass-per-volume concentrations, namely 0 percent, 2 percent, 4.5 percent, and 7 percent, measuring plant height, leaf surface area, and growth rate. The 4.5 percent concentration produced the fastest and healthiest growth, but the 7 percent concentration caused over-fertilization expressed as leaf yellowing, damage, and curling. This finding is the single strongest local justification for the present study: the same preparation is beneficial at one concentration and harmful at another, so a preparation whose concentration is unknown cannot be applied safely, which is precisely the problem Eggsfert's automated concentration measurement and dilution guidance are designed to solve.

*Source: A Comparative Study on the Effects of Varying Concentrations of Eggshell Tea Fertilizer on Capsicum annum (Bell Pepper). Published in Sinaya: A Philippine Journal for Senior High School Teachers and Students, Volume 2, Issue 1, pages 173–199, 2023.*

*URL: https://doi.org/10.59588/3027-9283.1058*

Laborte and Hitalia (2025) conducted a field trial at the SEAIT Agricultural Research Center in Tupi, South Cotabato, from February to May 2025, comparing calcium sources and application methods on tomato using a four-by-two factorial arrangement in a Randomized Complete Block Design with three replications. Testing commercial calcium nitrate against the organic sources eggshell and snail shell, applied both as powder and as extract, the study found that blossom-end rot was less frequently observed on tomatoes treated with the organic calcium sources, with accompanying improvements in fruit firmness, total soluble solids, marketable fruit weight, and yield, and reported an economic return improved by as much as 323.97 percent. The authors explicitly observe that there is a lack of locally available scientific research on mitigating this disorder using biological calcium sources in the Philippines, which independently confirms the research gap the present study addresses.

*Source: Effects of Various Calcium Sources and Application Methods on the Growth, Yield, and Fruit Quality of Tomato (Solanum lycopersicum L.). Published in International Journal of Biosciences, Volume 27, Issue 6, pages 251–272, December 2025.*

*URL: https://doi.org/10.12692/ijb/27.6.251-272*

Vasquez, Fuentes, and Casinillo (2024) evaluated eco-friendly soil neutralisers, specifically pulverised eggshells and clam shells, for correcting the acidity of rice field soils in Leyte, Philippines. Mixing the pulverised shell material with soil produced a significant adjustment of pH toward the neutral range, reaching a mean of 7.71 after seven days. The study confirms that shell-derived calcium carbonate is chemically available and agriculturally potent under Philippine conditions, and that eggshell waste is abundant enough locally to be treated as a usable input. It is important to note that this study applies the material as a solid soil amendment acting on soil pH, whereas Eggsfert dissolves the same calcium and delivers it as a foliar nutrient; the two therefore address different agronomic routes to the same underlying calcium resource.

*Source: Evaluating Eco-Friendly Soil Neutralizers: The Use of Pulverized Eggshells and Clam Shells in Enhancing Rice Field Soil Acidity. Published in EDUCATUM Journal of Science, Mathematics and Technology, Volume 11, Issue 1, pages 101–109, 2024.*

*URL: https://doi.org/10.37134/ejsmt.vol11.1.10.2024*




**2.2 Review of Related Studies**

The review of related studies surveys existing systems, projects, and applications that share technical ground with Eggsfert, so that the proposed system can be positioned against what has already been built. The systems reviewed fall into three groups: automated instruments that determine a chemical endpoint or concentration without human observation, which is the function Eggsfert contributes; automated reactors and dosing controllers that process a liquid medium under microcontroller supervision; and applications that translate a measured value into a dosing instruction for an end user.


**2.2.1 Foreign Studies**

**Title: Automated System for Performing pH-Based Titrations**

*Authors: Naga P. D. Boppana, Robyn A. Snow, Paul S. Simone, Gary L. Emmert, and Michael A. Brown*

*Reference: Boppana, N. P. D., Snow, R. A., Simone, P. S., Emmert, G. L., & Brown, M. A. (2023). Automated system for performing pH-based titrations. Instrumentation Science & Technology, 51(4), 355–370. https://doi.org/10.1080/10739149.2023.2180031*

Description: This study developed a low-cost, open-source automatic titrator built from a Raspberry Pi single-board computer, a stepper-motor-driven syringe pump for titrant delivery, and a pH electrode, and validated it for potentiometric alkalinity titrations at a working water treatment plant, achieving analyte recoveries between 92 and 104 percent. The system replaces the operator's judgement of the endpoint with a computed determination from the logged pH curve, demonstrating that an inexpensive microcontroller platform can perform an analytical determination to a standard acceptable for operational use. This is the closest published analogue to the measurement function of Eggsfert. The difference in approach is instructive: Boppana et al. add titrant and locate the endpoint of that titration, whereas Eggsfert observes a reaction it is not titrating and infers the concentration of the product from mass loss and pH, then validates that inference against exactly the kind of titration this study automates.

**Title: Calcium Determination by Complexometric Titration with Calcein Indicator Using Webcam for Endpoint Detection**

*Authors: Alexander Shyichuk, Dorota Ziółkowska, Jan Lamkiewicz, and Maria Kowalska*

*Reference: Shyichuk, A., Ziółkowska, D., Lamkiewicz, J., & Kowalska, M. (2025). Calcium determination by complexometric titration with calcein indicator using webcam for endpoint detection. Water, 17(12), Article 1757. https://doi.org/10.3390/w17121757*

Description: This study automated the endpoint detection of an EDTA complexometric titration for calcium specifically, replacing the analyst's visual judgement of the indicator colour change with a webcam that continuously monitors the hue of the solution, achieving a standard deviation of 0.1 micromole. The work is directly relevant because calcium is the analyte and EDTA complexometric titration is the same reference method Eggsfert adopts for validation in Section 3.2.1. It establishes that the perceptual step in calcium determination can be replaced by a computed signal, which is the general principle Eggsfert applies to the reaction itself rather than to the titration. Where Shyichuk et al. instrument the laboratory reference method, Eggsfert instruments the production process and uses the reference method to prove its estimate correct.

**Title: Smart Processing of Organic Waste into Liquid Fertilizer: Automation, Sensor Validation and System Performance Assessment**

*Authors: Sukma Nur'Aden, Ahmad Fauzan 'Adziimaa, and Putri Yeni Aisyah*

*Reference: Nur'Aden, S., 'Adziimaa, A. F., & Aisyah, P. Y. (2025). Smart processing of organic waste into liquid fertilizer: Automation, sensor validation and system performance assessment. In 2025 8th International Conference on Vocational Education and Electrical Engineering (ICVEE) (pp. 120–126). IEEE. https://doi.org/10.1109/ICVEE66651.2025.11281403*

Description: This study designed and validated an automated reactor that converts organic waste into liquid organic fertilizer, using real-time pH and temperature sensors to monitor the breakdown of the waste and to shorten the production cycle, with particular attention to sensor calibration, signal denoising, and empirical validation against standard laboratory indices. It is the closest published precedent for the overall shape of Eggsfert: a sensor-instrumented reactor that turns a waste stream into a liquid agricultural input and validates its own readings against laboratory measurement. Eggsfert differs in the feedstock and chemistry, in adding load-cell gravimetric telemetry alongside pH and temperature, and in reporting a calcium concentration for each finished batch rather than only monitoring process conditions.

**Title: Design of a Smart Hydroponics Monitoring System Using an ESP32 Microcontroller and the Internet of Things**

*Authors: Anees Abu Sneineh and Arafat A. A. Shabaneh*

*Reference: Abu Sneineh, A., & Shabaneh, A. A. A. (2023). Design of a smart hydroponics monitoring system using an ESP32 microcontroller and the Internet of Things. MethodsX, 11, Article 102401. https://doi.org/10.1016/j.mex.2023.102401*

Description: This study built an ESP32-based platform that integrates total dissolved solids, pH, water level, and temperature sensors to track nutrient solution quality in real time, and that automatically actuates water, phosphoric acid, and fertilizer pumps to correct imbalances, while also permitting manual dosing through a smartphone interface. The system successfully regulated nutrient concentration and pH without continuous human supervision. It establishes that the ESP32 can reliably close a sensing-to-actuation loop on a liquid chemical medium, which is the same control pattern Eggsfert targets for controlled acid dosing and candidate endpoint gating (with physical drain actuation compile-time disabled until hardware and safety release gates close). Eggsfert extends the pattern by computing a derived quantity, the calcium concentration, rather than acting only on directly measured setpoints.

**App Name: Simple Fertilizer Calculator**

*Developer: Yeong Han Lau (bealc.com)*

*Reference: Lau, Y. H. (n.d.). Simple Fertilizer Calculator [Mobile application]. Google Play Store. https://play.google.com/store/apps/details?id=com.bealc.fertilizercalculator*

Description: Simple Fertilizer Calculator is a mobile application that computes the quantity of liquid fertilizer required in a stock tank to achieve a target concentration in parts per million, taking as input the target concentration, the tank volume, the injector ratio, and the nutrient analysis of the fertilizer. It is included here as the concept source for the dosing interface of the Eggsfert mobile application. The essential limitation it illustrates is that such a calculator can only be as accurate as the concentration the user enters, and for a home-prepared water-soluble calcium that figure is not known. Eggsfert closes that loop by publishing each batch's measured calcium concentration to its backend, from which the mobile application generates a concentration label and a computed dilution ratio rather than asking the user to supply a value they cannot obtain.


**2.2.2 Local Studies**

**Title: Development of an IoT-Based Intensive Aquaculture Monitoring System with Automatic Water Correction**

*Authors: Lean Karlo S. Tolentino, Cherry P. De Pedro, Jane D. Icamina, John Benedic E. Navarro, Litos Jed D. Salvacion, Gian Carlo D. Sobrevilla, Aaron A. Villanueva, Timothy M. Amado, Maria Victoria C. Padilla, Gilfred Allen M. Madrigal, and Lean Angelo C. Enriquez*

*Reference: Tolentino, L. K. S., De Pedro, C. P., Icamina, J. D., Navarro, J. B. E., Salvacion, L. J. D., Sobrevilla, G. C. D., Villanueva, A. A., Amado, T. M., Padilla, M. V. C., Madrigal, G. A. M., & Enriquez, L. A. C. (2021). Development of an IoT-based intensive aquaculture monitoring system with automatic water correction. International Journal of Computing and Digital Systems, 10(1). https://doi.org/10.12785/ijcds/1001120*

Description: Developed by researchers at the Technological University of the Philippines, this system monitors six water quality parameters in Nile tilapia tanks using an Arduino Mega for acquisition and a Raspberry Pi for processing and transmission over LoRaWAN to a web application. When a reading falls outside its threshold the system automatically actuates a correcting device: a motor that dispenses sodium bicarbonate solution to raise pH, a solenoid-valve water pump for replacement, and a heater. The controlled setup achieved a 30.70 percent weekly fish growth rate against 20.76 percent in the conventional setup, with no fish kills. This is the closest Philippine analogue to Eggsfert: a sensor-triggered chemical dosing loop on a liquid medium, reported through a web interface. Eggsfert differs in that its dosing serves a chemical extraction rather than a corrective set point, and that it reports the concentration of the liquid it produces.

**Title: IoT-Based Monitoring and Automatic Fertilizer for Olmetie Lettuce Growth in Greenhouse Environments**

*Authors: Yuri Christian Santiago, Ericson Forbes, Ira Monica Sial, Hannah Shamira P. Santonil, Dhon Niño B. Canela, and Ronaldo C. Maaño*

*Reference: Santiago, Y. C., Forbes, E., Sial, I. M., Santonil, H. S. P., Canela, D. N. B., & Maaño, R. C. (2025). IoT-based monitoring and automatic fertilizer for Olmetie lettuce growth in greenhouse environments. IOP Conference Series: Earth and Environmental Science, 1572(1), Article 012020. https://doi.org/10.1088/1755-1315/1572/1/012020*

Description: Researchers at the Manuel S. Enverga University Foundation built an IoT-based protective greenhouse cultivation system in Kopia-Sipag Farmers' Village, Lucban, Quezon, in which a microcontroller-driven sensor array tracks microclimate conditions including temperature, humidity, and soil moisture and automates liquid fertilizer sprinkling, with monitoring surfaced through cloud and mobile dashboards. Evaluation by local agricultural experts returned an overall weighted mean of 3.40, indicating positive local perception of automated agricultural systems. The study establishes both the technical feasibility and, importantly for Eggsfert, the community readiness of Filipino growers to adopt sensor-driven agricultural equipment. Eggsfert adopts the same pattern of capturing sensor data, processing it, and surfacing it through an interface, and adds deterministic candidate endpoint evaluation at chemical equilibrium (with physical drain actuation gated pending safety sign-off).

**Title: Design and Architecture of BenguetFresh: An IoT-Enabled Data-Driven System for Sustainable Agriculture**

*Authors: Reygorio E. Palileng, Maria Vekka Katrina A. Ridon, and Thelma Domingo-Palaoag*

*Reference: Palileng, R. E., Ridon, M. V. K. A., & Domingo-Palaoag, T. (2024). Design and architecture of BenguetFresh: An IoT-enabled data-driven system for sustainable agriculture. Journal of Electrical Systems, 20(1), Article 2095. https://doi.org/10.52783/jes.2095*

Description: BenguetFresh is a microcontroller-based precision agriculture platform developed for farmers in Benguet province, combining real-time environmental sensing with a data-driven decision support layer and designed with explicit reference to Philippine Good Agricultural Practices compliance. The study is significant for Eggsfert as a documented Philippine precedent that a locally developed, low-cost sensing platform can be architected for genuine agricultural use and accepted by Filipino growers. Where BenguetFresh advises on field conditions, Eggsfert applies the same architectural pattern to the preparation of an agricultural input, and adds a validated measurement of the product it produces.

**Title: AgriSmart: IoT System-Based Weather Monitoring System for Smart Agriculture in Puerto Princesa, Palawan**

*Authors: Erwin E. Abaa, Angelo Miguel K. P. Vidal, and Lean D. Valiente*

*Reference: Abaa, E. E., Vidal, A. M. K. P., & Valiente, L. D. (2022). AgriSmart: IoT system-based weather monitoring system for smart agriculture in Puerto Princesa, Palawan. In 2022 IEEE 14th International Conference on Humanoid, Nanotechnology, Information Technology, Communication and Control, Environment, and Management (HNICEM). IEEE. https://doi.org/10.1109/HNICEM57413.2022.10109581*

Description: AgriSmart was developed and deployed for farmers in Puerto Princesa City, Palawan, collecting temperature, humidity, light intensity, atmospheric pressure, wind speed, and soil moisture readings and presenting them both through a smartphone application and on an on-device display. Validation against forecast weather data returned low error rates, including 2.50 percent for temperature, 1.00 percent for soil moisture, and 0.07 percent for atmospheric pressure. The study is relevant to Eggsfert as a Philippine precedent for the dual-client pattern, in which the same sensor data is presented both to a remote mobile user and locally at the device. AgriSmart is purely a monitoring system with no actuation, whereas Eggsfert adds real-time reaction-kinetic state estimation and gated candidate endpoint supervision.

**CHAPTER 3**

**DESIGN AND METHODOLOGY**


**3.1 Requirements Analysis**

Requirements analysis for Eggsfert defines the technical, physical, algorithmic, and operational parameters required to build an automated IoT-based reactor. The system digests waste eggshell calcium carbonate (CaCO₃) using acetic acid (CH₃COOH) to produce concentration-verified liquid calcium fertilizer (calcium acetate, Ca(CH₃COO)₂).

To optimize field operations and enforce edge autonomy, Eggsfert V1.0 adopts a Four-Tier Layered IoT Architecture. Remote user interactions and alerts are consolidated into a cross-platform **Mobile Application**, while real-time reactor diagnostics, live gauges, and physical control overrides are handled locally via an **On-Device Human-Machine Interface (HMI) Screen** integrated into the tabletop reactor chassis.

### **3.1.1 Requirements Elicitation and Analysis Methodology**

System requirements were elicited and synthesized using four structured methodologies:

1. **Domain Literature Review:** Evaluated the reaction kinetics and stoichiometry of calcium carbonate and acetic acid:

   CaCO₃(s) + 2 CH₃COOH(aq) -> Ca(CH₃COO)₂(aq) + H₂O(l) + CO₂(g)

   Each mole of evolved carbon dioxide (CO₂, 44.009 g/mol) corresponds stoichiometrically to one mole of solubilized calcium ions (Ca²⁺, 40.078 g/mol), establishing the mathematical foundation for gravimetric soft-sensing.


2. **On-Site Operational Workflow Analysis:** Assessed the operational constraints of barangay agricultural sites and community gardens. This established the requirement for an autonomous **On-Device HMI Screen** so local operators can view real-time pH, temperature, gravimetric mass loss, and reactor status without needing an on-site computer or web portal.


3. **End-User Stakeholder Consultation:** Conducted structured consultations with barangay agricultural officers and community urban gardeners to define mobile push notification workflows, batch-ready alert triggers, concentration labeling (g Ca/L), and crop-specific dilution calculators delivered to mobile devices.


4. **Laboratory Reference Calibration Benchmarking:** Evaluated standard EDTA complexometric titration protocols to specify the accuracy targets (≤ 10% MAPE) and reference calibration datasets required to validate the soft-sensing algorithm.


### **3.1.2 Layered System Architecture and Behavioral Models**


#### **A. Four-Tier Layered Architecture**



1. **Physical Layer (Perception, Processing, and Local HMI):**
    - **Physical Reaction Subsystem:** Automates the chemical digestion of crushed eggshell calcium carbonate with volumetric acetic acid dosing inside a chemical-resistant 5.0 L polypropylene reaction vessel (4.0 L working volume).
    - **Sensory Acquisition Subsystem:** Samples gravimetric mass loss via a 5 kg aluminum cantilever load cell paired with a 24-bit HX711 ADC, solution acidity via an analog SEN0161 pH probe, and thermal variations via a waterproof DS18B20 digital temperature probe.
    - **Signal Integrity Subsystem:** Protects the gravimetric channel on which the concentration estimate depends. Load cell sampling is inhibited for as long as the crusher motor is energised and resumes five seconds after de-energisation to permit mechanical settling; the crusher stand is mechanically decoupled from the load cell base plate and both are seated on isolating grommets; and raw readings pass through a five-point median filter to reject transient impulses before entering the recursive estimator (Burman et al., 2024; Varma et al., 2025). A tare and a known-mass check are recorded at the start and end of every batch, and load cell thermal drift is compensated from the DS18B20 reading (Jadhav et al., 2025), with sustained-load creep characterised over a continuous thirty-hour loading run during commissioning.
    - **Central Microcontroller:** Governed by the ESP32-S3-N16R8 integrated controller-and-display board, built on a dual-core ESP32-S3-class microcontroller (Xtensa LX7, 240 MHz) running FreeRTOS. Core 0 manages sensor polling, digital pre-filtering, and real-time kinetic calculations.
    - **Actuation Subsystem:** Controls physical processing using a 12 V, 40 RPM DC worm gear crusher motor driven by an L298N motor driver, a 12 V peristaltic acid dosing pump, and a 12 V normally-closed solenoid drain valve triggered via optocoupled relay modules (with physical actuation compile-time disabled in monitoring mode pending hardware and safety gates).
    - **Protective Hardware Subsystem:** Flyback diodes are fitted across the crusher motor, the dosing pump and the solenoid valve so that reverse electromotive force is clamped at the source; every relay input is optocoupler-isolated so that switching transients cannot reach the logic ground shared by the measurement front end; and the analog supply to the HX711 and ADS1115 is decoupled with parallel ceramic and electrolytic capacitors and returned separately to the regulator, so that conducted radio-frequency interference and ADC noise from the Wi-Fi radio do not register as measurement error (Pawłowski et al., 2023; Fishta & Fiori, 2024). On the fluid side, a food-grade 80-mesh stainless-steel inline sediment filter of 177 micrometre aperture sits upstream of the solenoid valve inlet and the vessel bottom carries a 15 degree conical sump, so that unreacted shell fragments and membrane residue settle at the base rather than obstructing the valve seat.
    - **Local Reliability Module:** Uses an SPI-interfaced MicroSD module as an offline data buffer, logging time-stamped JSON telemetry locally during network drops and executing an automatic store-and-forward sync upon reconnection (Ďuďák et al., 2023; Guo et al., 2024).
    - **Synchronisation Protocol:** Reconciliation after an outage is transactional rather than best-effort (Demiroglou et al., 2023). Telemetry is written to the card in fixed blocks of fifty records, each block carrying the batch identifier and a monotonically increasing sequence index. On restoration the controller posts blocks sequentially to the backend synchronisation endpoint, and a local block is marked synchronised and eligible for deletion only once the backend has acknowledged that block identifier, so an interruption part-way through reconnection resumes at the first unacknowledged block and can neither duplicate nor lose records. Live telemetry during normal operation is carried over MQTT, which is materially more efficient than HTTP on a constrained link (Tran et al., 2024), while bulk reconciliation and all application programming interface traffic use HTTP REST. Because buffered records may arrive hours after their timestamps, late arrival is handled as an expected ingestion case in the time-series store rather than as an exception (Wang, C. et al., 2023; Zhang, Z. et al., 2023).
    - **On-Device HMI Screen:** Rendered directly on the ESP32-S3-N16R8’s own integrated 5.0-inch display via an integrated RGB/SPI display controller, utilizing Core 1 and embedded GUI graphics libraries (LVGL) to render live reactor pH, temperature, mass-loss kinetics, concentration estimations, and hardware diagnostic statuses for on-site operators.


2. **Network and Communication Layer:**
    - Uses embedded 2.4 GHz Wi-Fi to transmit telemetry over local facility access points via outbound TLS-encrypted HTTPS REST requests or authenticated MQTTS messages, with Bluetooth Low Energy (BLE) reserved for optional short-range local device provisioning or inter-node telemetry (e.g., DualNode HMI relay).


3. **Cloud Application Layer:**
    - Implements asynchronous Python/FastAPI services to manage JWT-based user authentication, role-based access control, real-time telemetry ingestion, post-batch statistical analysis, titration reference calibration, and notification dispatch pipelines.
    - Persists data in a PostgreSQL database augmented with TimescaleDB hypertables optimized for high-frequency time-series telemetry.


4. **User-Facing Interface Layer:**
    - Consists of the cross-platform **React Native Mobile Application**, delivering Firebase Cloud Messaging (FCM) batch-completion alerts, live reaction progress, historical production logs, verified calcium concentration labels (g Ca/L), and crop-specific dilution calculations.


#### **B. System Actor Specifications**

- **Barangay Agricultural Officer / Site Operator:** Conducts feedstock loading and batch configuration, inspects live sensor telemetry and diagnostic logs directly on the **On-Device HMI Screen**, executes manual calibration or emergency drain overrides, and inspects historical production records on the mobile application.
- **Community Urban Gardener:** Receives automated push notifications when a batch completes, views verified calcium concentration labels (g Ca/L), and accesses computed dilution guidelines through the mobile application.
- **ESP32-S3-N16R8 Embedded Node:** Autonomously executes digital signal filtering (Median and Kalman filters), evaluates candidate endpoint criteria through the deterministic seven-state monitoring FSM (with physical drain actuation compile-time disabled via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` pending hardware/safety gates), updates the on-device screen, and buffers telemetry to on-board storage during network drops.


#### **C. Operational Activity Workflow**

The operational execution of a batch processing cycle moves across four primary swimlanes:

1. **Feedstock Loading:** The operator loads prepared eggshells and acetic acid into the reaction vessel and starts the cycle.
2. **Sensory Acquisition & Local Display:** The ESP32-S3-N16R8 samples the load cell, the SEN0161 pH probe conditioned through an ADS1115 16-bit ADC, and the DS18B20 temperature sensor at 1 to 10 s logging intervals (10 Hz raw load-cell sampling). The raw signals pass through an edge median pre-filter and recursive Kalman filter while continuously updating the **On-Device HMI Screen** with live readings.
3. **Kinetic Soft-Sensing & State Estimation:** The ESP32-S3-N16R8 calculates cumulative CO₂ mass loss, determines fractional conversion, estimates current calcium concentration (g Ca/L), and fits the kinetic model to project time-to-completion.
4. **Mass-Balance Correction:** Before fractional conversion is computed, the cumulative mass loss is corrected for evaporation. A blank run charged with vinegar alone establishes an empirical evaporation rate function referenced to measured temperature, and the integral of that rate over the elapsed batch is subtracted from total measured mass loss at each time step, so that the quantity driving the soft sensor is corrected carbon dioxide mass. Formally, the corrected carbon dioxide loss at step k is the total measured loss at k less the integral from zero to k of the evaporation rate evaluated at the temperature actually recorded at each instant. The eggshell inner membrane, being proteinaceous and yielding no carbonate (Zhang et al., 2026), is accounted for in the initial dry tare rather than in the reaction curve.
5. **State Estimator Specification:** The estimator is a discrete-time linear Kalman filter over a two-element state vector comprising cumulative corrected mass loss and its first derivative, the instantaneous reaction rate (Liu, K. et al., 2024). The state propagates as a constant-velocity model whose transition matrix carries the sample interval in its off-diagonal term, and only mass is observed, so the measurement matrix is the row vector [1, 0]. Measurement noise covariance is initialised from the instrument itself, taken as the static variance of the load cell and HX711 output at the operating load, of the order of 0.04 grams squared, corresponding to a standard deviation of about 0.2 grams and consistent with the 0.5-gram resolution requirement. Process noise covariance is a diagonal matrix with terms of the order of 10⁻⁴ on the mass state and 10⁻⁵ on the rate state, expressing the physical expectation that the reaction rate decays smoothly rather than jumping. Both covariances are re-estimated against titrated endpoints during the commissioning runs rather than fixed permanently at these values (Liu & McAuley, 2024).
6. **Discontinuity Handling:** Commanded events that change vessel mass instantaneously, such as a dosing addition or the opening of the drain valve, are known to the state machine; on such an event the mass reference is re-based and the estimator re-initialised at the new level with inflated initial covariance, so the step is not read as an impossible reaction rate. Uncommanded impulses are rejected upstream by the median pre-filter, and any residual outlier exceeding a gate of several standard deviations of the predicted measurement is excluded from the update step. Handling discontinuities outside the filter is deliberate, since a filter tuned to absorb genuine step changes would necessarily be too sluggish to track the true kinetic decay.
7. **Thermal Compensation:** The rate constant used by the kinetic model is corrected for the measured fluid temperature on an Arrhenius basis, the rate constant being the pre-exponential factor multiplied by the exponential of the negative activation energy divided by the product of the gas constant and absolute temperature. The activation energy is treated as a sensitivity input (initialised at 42 kilojoules per mole after Prokudina & Gabisov, 2024), and the pre-exponential factor is fitted from commissioning runs rather than assumed universal across chicken, quail, or duck feedstocks. Above the candidate 45 degrees Celsius ceiling, the firmware raises a thermal warning and transitions to `HOLD_REVIEW`, since aqueous acetic acid volatilisation becomes material at elevated temperature (Hsieh et al., 2025) and the evaporation baseline is no longer valid. The reactor has no heating or cooling actuation, so the designed response to an out-of-range temperature is to warn, widen stated uncertainty, and withhold dispensing rather than to attempt correction.
8. **Monitoring State Machine & Candidate Endpoint Review:** The audited edge and server algorithm libraries (`EggsFertAlgorithm`, `algorithm_math.py`) evaluate observations through a deterministic seven-state monitoring finite state machine (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`). Physical actuation remains compile-time disabled in monitoring mode (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`, all automatic pump, crusher, and drain requests literally `false`) until hardware and safety release gates (`HD01-HD06`, `EV01-EV10`) are independently closed. Entering `CANDIDATE_REVIEW` prompts operator/laboratory verification rather than autonomous valve opening, and `COMPLETE_RECORDED` is an explicit administrative disposition.
9. **Candidate Safety Interlocks:** Two fail-closed candidate gates protect against unsafe dispensing in addition to the kinetic stopping condition. A candidate pH floor of 5.8 guards against residual unreacted acetic acid, because a fully reacted calcium acetate solution is near neutral (British Pharmacopoeia Commission, 2025, specifying pH 7.2 to 8.2 for a 10% w/v solution); however, ideal buffer arithmetic for the 134.2 g chicken baseline (17.66% excess acid) yields an illustrative pH of roughly 5.51 at complete shell conversion, which neither proves pH 5.8 is reached without excess shell nor justifies lowering the safety floor prior to empirical activity and crop validation. A candidate thermal ceiling of 45 degrees Celsius likewise holds dispensing. Both gates remain historical candidate targets for test design and validation—not installed autonomous actuation defaults—and fail safe by retaining the batch and alerting the operator.
10. **Telemetry Uplink & Notification:** The final batch record and time-series telemetry are dispatched via HTTPS REST/MQTT to the FastAPI cloud backend, stored in PostgreSQL/TimescaleDB, and pushed as a batch-ready alert to the Mobile Application.


### **3.1.3 Conceptual Framework (Input-Process-Output Model)**


The system follows an Input-Process-Output (IPO) model integrated with an autonomous continuous feedback loop.

**Table 3.1.1**. Conceptual Framework Element Breakdown

| **Framework Stage** | **Component** | **Description / Technical Details** |
| --- | --- | --- |
| **Input** | **Knowledge Requirements** | Embedded C++ systems programming, FreeRTOS task scheduling, reaction kinetics, Kalman filtering, REST/MQTT API architecture, relational database modeling, and mobile application development. |
|  | **Software Requirements** | VS Code, ESP-IDF/Arduino IDE, Embedded GUI Library (LVGL), Python runtime, FastAPI framework, PostgreSQL with TimescaleDB, and React Native (Expo). |
|  | **Hardware & Physical Inputs** | ESP32-S3-N16R8 controller, **Integrated TFT/LCD Display Screen (5.0-inch 800×480)**, 5 kg Load Cell with HX711 ADC, SEN0161 pH probe, DS18B20 temperature probe, MicroSD module, 12 V DC worm gear motor with L298N driver, 12 V peristaltic pump, 12 V solenoid valve, relay module, waste eggshells (CaCO₃), and acetic acid (CH₃COOH, 4.5% w/v). |
| **Process** | **System Planning** | Hardware component selection, sensor bench testing, load cell gravimetric calibration, and feedstock material preparation. |
|  | **Analysis & Design** | Formulation of Use Case, Activity, and Sequence diagrams, domain modeling, kinetic algorithm formulation, and UI/UX wireframing for the mobile app and on-device screen. |
|  | **System Building** | Microcontroller C++ firmware programming, edge DSP/Kalman filter implementation, on-device display GUI driver integration, FastAPI backend services, database schema setup, and React Native mobile app development. |
|  | **Testing & Validation** | Sensor calibration, 30-batch EDTA complexometric titration validation, batch-to-batch variance benchmarking, and replicated greenhouse pot trials. |
| **Output** | **System Deliverables** | • Automated Tabletop Eggsfert Smart Reactor with **Integrated On-Device HMI Screen**. • Cross-Platform **React Native Mobile Application**. • Validated Open Reaction-Curve Dataset and Technical Documentation. |
| **Feedback** | **System Refinement Loop** | Dynamic signal refinement via the edge Kalman filter, calibration curve adjustments against laboratory titration benchmarks, and mobile interface enhancements from community field testing. |


### **3.1.4 Research Locale and Study Setting**

This study distinguishes between two settings that are frequently conflated in barangay-scale deployment research: the site at which the prototype is installed and validated, and the community for whose benefit the output is produced. The first is deliberately singular; the second is plural. Stating them separately is what allows the validation data to remain attributable to the measurement system rather than to the setting in which it happens to run.

Deployment and validation site. Barangay 173 (Bagumbong area), Zone 15, District 1, Caloocan City was selected as the intended deployment and validation site for the Eggsfert prototype. The barangay has provided approval/support for the future installation and testing of the prototype after the proposal defense. The telemetry, thirty paired validation batches, and comparative manual-versus-automated runs will originate from this prototype once it is constructed and deployed at the approved site.

Basis of site selection. Barangay 173 was selected on three criteria. First, it hosts an operating community garden verified by site visit and interview with Kagawad, Hon. Vergilio L. Magno on September 15, 2026; this supplies the gardener user group on which Objectives 6 and 7 depend. Second, the barangay council has expressed institutional receptiveness to student-led instrumentation projects. Third, the barangay maintains its own digital administrative presence, indicating an operating environment already accustomed to networked administrative tools. Under Republic Act No. 9003, every barangay is additionally required to constitute a Barangay Ecological Solid Waste Management Committee under Section 11 and to be served by a materials recovery facility under Section 32; on-site verification of these facilities in Barangay 173 forms part of the data-collection activity described in Section 3.2.

Beneficiary and replication scope. The beneficiaries are not confined to the deployment barangay. The mobile application, the dilution guidance and the published reaction-curve dataset are addressed to agricultural officers and community gardeners across North Caloocan. Barangay 176-A, Bagong Silang, is characterised in the accompanying Market Feasibility and Financial Feasibility studies as the replication site for any subsequent scale-up, on the strength of its documented solid-waste infrastructure: three materials recovery facilities and ninety-eight trained waste workers established across Barangays 176-A to 176-F under WWF Philippines Project COPE in January 2026. Barangay 176-A is a subject of economic analysis in those studies and is not a site of data collection in this one.

Why the validation site is singular. Objectives 4 and 5 are instrument-characterisation objectives: the first establishes the agreement between the system's estimated calcium concentration and EDTA complexometric titration, and the second compares cycle time, calcium yield and batch-to-batch variance against the conventional manual method. Distributing these batches across two or more sites would vary the feedstock stream, the ambient conditions and the operator simultaneously, inflating residual variance without increasing the number of paired observations against the reference method. The thirty paired batches are therefore drawn from one unit in one setting by design, and the study makes no claim of between-site generalisability.

A note on the documentary record. A desk review of national and city-level urban-agriculture records, including Department of the Interior and Local Government assessments for the National Capital Region, identified no documented ongoing community garden in any North Caloocan barangay. The garden in Barangay 173 was established by direct site visit rather than from secondary sources. The reasonable inference is that barangay-level gardening activity in this district is under-recorded rather than absent, and primary documentation is retained accordingly: dated photographs, garden land area, active gardener count, crops currently grown, and the fertilizer products and prices the gardeners currently purchase.

Permissions. Data collection is conditional on written endorsement by the barangay council of Barangay 173. As of this writing the endorsement request is Approved and supported by the Barangay but no data collection has commenced. A prior expression of institutional interest recorded in 2025 concerned a different instrumentation project and is not treated as consent for the present study.


**3.2 Requirements Documentation** 


This section documents how the requirements presented in Section 3.1 were obtained. Because Eggsfert spans embedded hardware, a chemical process, an on-device HMI, and a mobile application, no single instrument was sufficient on its own. Six data gathering procedures were therefore applied, each addressing a different class of requirement, and their combined output defined the sensor boundaries, the interface behaviour, and the accuracy target that the system must satisfy.

•  **Data Collection.** A structured data collection strategy was adopted to ensure that the system corresponds to the actual conditions of barangay-level fertilizer production rather than to assumed ones. Technical requirements were drawn from published reaction chemistry and instrumentation practice; operational requirements were drawn from the people who would run and use the system; and accuracy requirements were drawn from the laboratory reference method against which the system will ultimately be judged. Each requirement recorded during collection was traced to the specific objective in Section 1.3.2 that it supports, so that no requirement entered the design without a stated purpose.

•  **Internet and Literature Research.** Peer-reviewed literature published from 2021 onward (within the five-year literature window) was reviewed to establish the boundaries of the reaction and, critically, to confirm that the problem the study addresses is still unresolved. Strelec et al. (2023) supplied the stoichiometric yield of calcium acetate from eggshell and acetic acid, while Silva et al. (2026) confirmed that ordinary commercial vinegar at four to five percent acetic acid drives the same conversion and reported the reaction times obtained under different processing routes. Both studies determined the completion of the reaction by visual inspection and neither reported the calcium concentration of the finished product, which established the measurement gap that Eggsfert addresses. This research also fixed the operating ranges that the sensors must cover and identified EDTA complexometric titration as the accepted reference method for calcium determination.

•  **Expert and Stakeholder Interviews.** Structured interviews were conducted with the parties whose requirements the system must satisfy. Barangay agricultural officers were consulted on the reporting they need in order to account for material consumption and output, which defined the content of the On-Device HMI and the officer analytics view within the mobile application. Community gardeners participating in Gulayan sa Barangay were consulted on how they currently learn that an input is available and how they decide on dilution, which defined the notification workflow and the dosage guidance presented in the mobile application. Faculty from the chemistry laboratory were consulted on the titration procedure, reagent availability, and laboratory scheduling, which defined the validation protocol and confirmed its feasibility. Representatives of bakeries and institutional canteens were consulted on their present disposal arrangements, which established the feedstock supply chain.

•  **Direct Observation.** The conventional manual preparation of water-soluble calcium was observed and replicated under controlled conditions. Observation served two purposes. First, it recorded how the endpoint is judged in practice, how long the preparer waits between inspections, and what variability arises between operators, which supplied the behavioural requirements the automated system must improve upon. Second, the observed batches constitute the baseline arm of the comparative evaluation described in Section 3.2.1, so the same procedure that documents the problem also produces the control data against which the prototype will be measured.

•  **Survey Questionnaire.** A researcher-made questionnaire was developed for community gardeners and barangay agricultural personnel. The instrument is organised into four parts: respondent profile and current gardening practice; present use of calcium inputs, including whether any is applied at all and at what cost; knowledge of dilution, in which respondents are asked what ratio they would use and how they arrived at it; and willingness to participate in a barangay-operated collection and distribution scheme. The third part is the most important, because the dispersion of the answers it collects is itself evidence for the problem stated in Section 1.2.2. Responses are captured on a four-point Likert scale where an opinion is sought, and on nominal or ratio scales where a fact is sought.

•  **Prototyping.** Prototyping is used as an elicitation instrument rather than only as a construction activity. An instrumented bench setup consisting of the load cell, the HX711 amplifier, the pH probe, and the ESP32-S3-N16R8 controller is scheduled for iterative bench characterization so that actual sensor noise characteristics can be measured during commissioning runs. Requirements that cannot be fixed purely on paper, including the sampling interval, the width of the median pre-filter, and the magnitude of the evaporation baseline, are finalized empirically during commissioning. Successive prototypes are reviewed with the intended users at the end of each sprint, and the resulting feedback re-enters the product backlog described in Section 3.3.1.

**3.2.1	Evaluation Instrument**

The study employs two distinct evaluation instruments, because Eggsfert makes two distinct claims. The first claim is that the software is of acceptable quality, which is assessed by a standards-based questionnaire. The second claim is that the concentration the system reports is correct, which cannot be settled by opinion and is therefore assessed against a laboratory reference method.

•  **Software Quality Instrument.** The software evaluation instrument is based on the ISO/IEC 25010 Product Quality Model (International Organization for Standardization, 2023), the same standard adopted in comparable community-scale IoT studies. The instrument is administered to two respondent groups, namely information technology experts who assess the system technically and end users comprising barangay agricultural officers and community gardeners who assess it operationally. The evaluation covers functional suitability, meaning the degree to which the system performs the functions stated in Section 1.3.2; performance efficiency, covering response time and resource behaviour under normal load; usability, covering learnability and the clarity of the dosage guidance in particular; reliability, covering behaviour during network interruption and recovery; security, covering authentication and role separation; and maintainability and portability, covering the modularity of the calibration profile and the operation of the mobile application across platforms. Items are rated on a four-point Likert scale, and the weighted mean of each characteristic is interpreted against a fixed descriptive range.

•  **Analytical Validation Instrument.** The accuracy of the soft sensor is evaluated against EDTA complexometric titration performed in the chemistry laboratory (complementing recent automated analytical titration literature such as Yang et al., 2025), which serves as the reference method. Thirty independent batches are prepared so as to span the operating concentration range, and each is titrated in triplicate, giving ninety titrations in total. Agreement between the value reported by the system and the titrated value is assessed by Bland-Altman analysis (Bland & Altman, 1986; foundational method-comparison sizing also discussed by Linnet, 1999), from which the bias and the ninety-five percent limits of agreement are obtained, and is reported together with the mean absolute percentage error and the root mean squared error. The acceptable margin is specified before data collection rather than selected afterwards. Correlation coefficients are reported for completeness but are not treated as evidence of agreement, since a sensor that reads consistently high can still correlate perfectly with the reference.

Justification of the sample size. The choice of thirty validation batches is defended on the precision of the agreement estimate rather than on convention. For a Bland-Altman analysis the standard error of each limit of agreement is the square root of three times the variance of the paired differences divided by the sample size, so at thirty batches the standard error is 0.316 times the standard deviation of the differences and the ninety-five per cent confidence interval about each limit is approximately plus or minus 0.65 standard deviations, using the t value of 2.045 at twenty-nine degrees of freedom. The comparison is stated openly: Bland’s own guidance, as restated by Cesana and Antonelli (2024), gives approximately plus or minus 0.34 standard deviations at one hundred paired observations and plus or minus 0.24 at two hundred. Thirty batches therefore yield limits of agreement roughly twice as wide as a hundred would, which is accepted here as the appropriate precision for a first accuracy statement at prototype scale and within the analytical budget, and is reported as a limitation rather than presented as optimal. Cesana and Antonelli (2024) further argue that precision-based sizing should give way to a formal individual-equivalence test, which would imply a larger sample; that is identified as future work rather than claimed for this study.

Two further points are stated deliberately. First, the ninety-five per cent limits of agreement are a descriptive interval expected to contain most individual differences; they are not confidence intervals for the mean difference, and are not interpreted as such (Silveira et al., 2024). Second, the margin of acceptability is declared before data collection, in accordance with the requirement that Bland-Altman limits be compared against a pre-specified tolerance rather than against a threshold selected after the limits are seen (Indrayan, 2023). Reliance on the central limit theorem is limited to the observation that differences between two measurement methods are expected to be approximately symmetric, the case in which convergence at thirty is most defensible; the thirty rule is otherwise treated as a rule of thumb rather than a guarantee, since it has been shown to be conservative for some distributions and insufficient for others (Randahl, 2024).

The target of no more than ten per cent mean absolute percentage error is likewise placed in context. Ten per cent is the boundary of the highly accurate band in the conventional interpretation scale for this metric (Mahsup et al., 2024), a convention drawn from forecasting practice rather than from a metrological standard, and that provenance is acknowledged. The target is nonetheless comparable to published performance for the same class of task: Gang et al. (2023), estimating calcium concentration in recirculated nutrient solution from an ion-selective electrode array against a laboratory reference, report a root mean squared error of 6.1 milligrams per litre and an average relative error of 10.6 plus or minus 8.0 per cent for calcium. Reference-method precision is characterised rather than assumed, each batch being titrated in triplicate; Wilson (2023) shows triplicate measurement achieving 5.3 per cent precision against 5.7 per cent for duplicate in an analogous validation, and the achievable precision floor for complexometric calcium titration under controlled conditions is a standard deviation as low as 0.1 micromole (Shyichuk et al., 2025).

•  **Comparative Evaluation Instrument.** A matched comparison is conducted between batches prepared by the conventional manual protocol and batches prepared by Eggsfert from the same feedstock. Both arms are measured using the same titration procedure and the same timing method. The comparison reports cycle time, calcium yield, and, most importantly, the batch-to-batch variance in final concentration, since the reduction of that variance is the practical benefit the system claims to deliver.



**3.3 Design of Software, Systems, Product, and/or Processes**


This section presents the design of the software, the system, and the processes that constitute Eggsfert. It begins with the development methodology and its relationship to the Input-Process-Output framework given in Section 3.1.3, proceeds to the visual identity of the system, and then presents the process, data, and network designs through the corresponding diagrams. 

**3.3.1	Project Methodology**

This project uses the Agile (Scrum) method to smoothly combine hardware and software development. By using weekly sprints and daily check-ins, the team can continuously build, test, and adapt all parts of the IoT-based smart calcium extraction reactor and reaction-kinetic soft-sensing platform to ensure everything works together reliably.

**Figure 3.3.1.** Project Methodology: Agile (Scrum) Framework

**Project Phases:**

●     **Requirements and Planning:** The team establishes the foundation for Eggsfert by building the Product Backlog and prioritizing tasks based on technical risk. Critical dependencies—such as the reliable acquisition of the mass signal—are scheduled before deferrable features like historical analytics. Aligning with the System Planning stage, the team focuses on hardware selection, sensor benchmarking, material sourcing, and defining clear Sprint goals. To ensure the system serves its intended users, the team gathers foundational requirements and feedback from key stakeholders, including barangay agricultural officers and community gardeners. This phase also involves compiling baseline laboratory data that will inform the chemical monitoring logic, such as the reaction soft-sensing model.

●     **Design:** The physical and digital blueprints are created, translating the Sprint Backlog into concrete hardware, software, and laboratory tasks with strict definitions of "done." This corresponds to the Analysis and Design stage, where the team formulates structural diagrams, maps out the software domain model, and designs the mathematics for the reaction soft-sensing model.

●     **Development (Scheduled Construction Phase):** Following proposal approval, the team builds the microcontroller firmware, the edge algorithms, the backend, the On-Device HMI, and the mobile application. Because changes to the firmware, soft-sensor model, or dashboard can easily invalidate one another, the team relies on Daily Scrums to keep hardware and software synchronized and resolve integration conflicts immediately.

●     **Testing:** Every Sprint concludes with a testable Product Increment. For Eggsfert, an increment is only considered complete when its behavior is successfully demonstrated on the bench—not just when the code compiles. This rigorous testing includes running the titration programme, conducting comparative batch testing, and executing the crop trial.

●     **Deployment:** The current system increment is presented in a Sprint Review. The team demonstrates the working hardware and software to the project adviser, barangay agricultural officers, and community gardeners. Observations from these real-world demonstrations are recorded as new or revised items in the product backlog.

●     **Review/Maintenance:** The team continually improves both the system's accuracy and their own development process. Real-world usage data drives crucial backend updates, including Kalman filter tuning, calibration curve refinement based on titration logs, and ongoing usability corrections to the client applications.

**Table 3.3.1.** Mapping of Scrum Phases to the Input-Process-Output Framework

| **IPO Framework Stage (3.1.3)** | **Corresponding Scrum Phase** | **Work Performed** |
| --- | --- | --- |
| **System Planning** | Product Backlog, Sprint Planning | Hardware selection, sensor benchmarking, gravimetric setup, material sourcing |
| **Analysis and Design** | Sprint Backlog | Structural diagrams, domain model, reaction soft-sensing model |
| **System Building** | Sprint Execution, Daily Scrum | Firmware, edge algorithm, REST backend, On-Device HMI and mobile application |
| **Testing and Validation** | Product Increment | EDTA titration over thirty batches, comparative variance testing, crop trial |
| **Feedback: System Refinement Loop** | Sprint Review, Sprint Retrospective | Kalman tuning, calibration refinement from titration logs, usability updates |


Agile was chosen over the alternatives for reasons specific to this study. The Waterfall model was rejected because it requires requirements to be fixed before construction begins, whereas several requirements in this project, including the sampling interval, the filter width, and the magnitude of the evaporation baseline, can only be determined by running the reaction and observing the sensors. The Spiral model was considered because it is explicitly risk-driven and this project carries real measurement risk, but its emphasis on extended risk analysis at each cycle suits large projects with long planning horizons rather than a single academic term with a fixed submission date. The Prototyping model was considered and is in fact used within the Agile process as an elicitation instrument, as described in Section 3.2, but on its own it provides no mechanism for scheduling, prioritising, or closing out work. Scrum retains the iterative refinement that this project requires while imposing the time-boxed structure and the regular demonstrable increment that an undergraduate thesis timetable demands.

**3.3.2	Logo Design**


**Figure 3.3.2.** Eggsfert Logo Design

The Eggsfert logo is presented in Figure 3.3.2. It is composed of an illustrative mark and a stylized logotype, each representing core components of the study.

The visual mark features a brown, cracked eggshell from which a vibrant green plant sprouts. The eggshell represents the input of the system—the waste eggshell that is presently discarded as residual waste. The crack at the top, accompanied by small breakaway fragments, signifies that the shell's nutritional value is actively released through processing to cultivate new life. The three-leaf sprout emerging directly from the shell represents the agricultural benefit and the robust growth the fertilizer is intended to support.

Adjacent to the mark, the logotype presents the name "eggsfert" in a bold, flowing green typeface. This fluid, continuous typography reflects the liquid nature of the water-soluble calcium fertilizer output. Scattered around the text are several small, floating leaves, which reinforce the product's application to foliage and the dynamic nature of crop cultivation.

The color palette pairs the earthy, natural browns of the raw eggshell with the rich greens of healthy vegetation. The entire composition is unified by a crisp white and dark green outer stroke, chosen so that the logo remains legible and prominent across various backgrounds.

**3.3.3	System Process Design**

The system process design is presented using two notations, as the guide directs. Because Eggsfert includes a mobile application and an embedded controller, the data flow of the software system is modelled using Data Flow Diagrams at the context, zero, and child levels. Because the system also includes an embedded controller and mobile application, the behaviour of these components is modelled using system flowcharts.

**3.3.3.1   	Data Flow Diagram: Context Diagram**


**Figure 3.3.3.1.** Data Flow Diagram: Context Diagram


Figure 3.3.3.1 presents the context diagram, which models the entire system as a single process numbered zero and identifies the external entities that exchange data with it. Five external entities are recognised. The Barangay Agricultural Officer supplies batch parameters and credentials and receives live telemetry together with yield and consumption reports. The Community Gardener submits a registration request and confirms collection, and receives the batch-ready alert, the concentration label, and the computed dilution ratio. The Eggsfert Reactor Unit, which is treated as an external entity because it is a physical device outside the software boundary, supplies mass, pH, and temperature telemetry and receives its calibration profile and operator-authorized control commands (with autonomous drain actuation compile-time disabled pending safety release gates). The Laboratory Analyst supplies EDTA titration reference values and receives the validation report containing the bias, the limits of agreement, and the mean absolute percentage error. The System Administrator supplies user approvals and role assignments and receives the audit log.



**3.3.3.2   	Data Flow Diagram: Level 0 Diagram**


**Figure 3.3.3.2.** Data Flow Diagram


Figure 3.3.3.2 explodes the single process of the context diagram into the seven major processes of the system and the five data stores that serve them.

Process 1.0, Manage User Access and Roles, authenticates users and applies the role separation between administrators, agricultural officers, and community gardeners, writing to the Users store. Process 2.0, Ingest and Buffer Reactor Telemetry, receives the raw sensor stream, reconciles any readings buffered on the device during a network interruption, and writes the series to the Telemetry store. Process 3.0, Estimate Calcium Concentration, converts that series into a running estimate of calcium concentration and is exploded further in Figure 3.3.3.3. Process 4.0, Evaluate Candidate Endpoint and Monitoring State Machine, evaluates the estimated reaction rate and candidate safety gates (pH and temperature) through the seven-state monitoring FSM and signals candidate completion for operator review (with physical drain actuation compile-time disabled via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` pending `HD01-HD06`/`EV01-EV10`).

Process 5.0, Record Batch and Generate Label, closes the batch record, receives the titration reference values supplied by the analyst, and issues the concentration label and dilution ratio. Process 6.0, Notify Community Users, draws the recipient list from the Users store and dispatches the batch-ready alert, recording each dispatch in the Notifications store. Process 7.0, Generate Analytics and Reports, reads the accumulated batch records and titration references to produce the dashboards and the validation report presented to the agricultural officer.

The five data stores are D1 Users, holding accounts, roles, and approval status; D2 Telemetry, holding the timestamped sensor series for every batch; D3 Batches, holding batch parameters, durations, yields, and estimated concentrations; D4 Titration References, holding the laboratory values used for validation; and D5 Notifications, holding the dispatch record for every alert.



**3.3.3.3   	Data Flow Diagram: Child Diagram**


**Figure 3.3.3.3.** Data Flow Diagram: Child Diagram of Process 3.0


Figure 3.3.3.3 presents the child diagram that explodes Process 3.0, which carries the analytical contribution of the study and is therefore decomposed in full.

Process 3.1 applies a median pre-filter to the incoming series, removing the isolated spikes produced by vibration and by foam contact. Process 3.2 converts the filtered mass series into cumulative mass loss, which by conservation of mass corresponds to the carbon dioxide evolved by the reaction. Process 3.3 subtracts the evaporation baseline established by the blank run held in the Calibration store, since mass is also lost through evaporation of water and acetic acid and that component must not be attributed to the reaction. Process 3.4 converts the corrected carbon dioxide mass into fractional conversion, and Process 3.5 converts fractional conversion into calcium concentration expressed in grams per litre.

Process 3.6 applies a Kalman filter to obtain the rate of change of mass together with its uncertainty, which is the quantity Process 4.0 requires in order to declare the endpoint on a statistical rather than an arbitrary threshold. Process 3.7 fits the kinetic model to the portion of the curve observed so far and issues a predicted completion time, allowing the operator to be told when the batch will be ready rather than only being informed after the fact that it is.



**3.3.3.4   	System Flowchart: Mobile Application**

**Figure 3.3.3.4.** System Flowchart: Mobile Application

Figure 3.3.3.4 presents the system flowchart of the mobile application, which serves the community gardener. On launch the application determines whether the user holds a registered account. An unregistered user submits a registration request to the barangay and waits for administrator approval before proceeding. A registered user supplies credentials, and an invalid attempt returns an error and repeats the prompt rather than terminating the session.

Once authenticated the user reaches the home dashboard, from which five functions are available: viewing the live status of a batch together with its predicted completion time; opening the batch label, which presents the measured calcium concentration and the computed dilution ratio; locating the nearest collection point; receiving the push notification issued when a batch is ready; and reviewing the user profile and contribution history. All paths converge on logout, which terminates the session.




**3.3.3.5   	System Flowchart: IoT Reactor Control Process**


**Figure 3.3.3.5.** System Flowchart: IoT Reactor Control Process

Figure 3.3.3.5 presents the control flowchart executed by the ESP32-S3-N16R8 controller within the reactor unit. The operator loads the prepared eggshell and sets the batch parameters, after which the controller tares the load cell and references the blank evaporation baseline. Under commissioned bench operation, the crusher and peristaltic pump charge the vessel (while physical actuation remains compile-time disabled via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` in software monitoring mode), and sampling of mass, pH, and temperature begins at the configured interval.

Each sample passes through the median pre-filter and then into the Kalman filter, which maintains an estimate of the reaction rate and of the uncertainty attached to it. Candidate endpoint readiness is evaluated on every cycle under the deterministic seven-state monitoring FSM (`BOOT_SAFE`, `IDLE_SAFE`, `MONITORING`, `CANDIDATE_REVIEW`, `HOLD_REVIEW`, `FAULT_LATCHED`, `COMPLETE_RECORDED`), requiring the estimated rate to stabilize within a commissioned dwell window alongside valid candidate pH and temperature safety gates (specific rate-floor and dwell values are unvalidated targets to be calibrated under `EV03`/`EV08` rather than fixed arbitrary cutoffs). Requiring both rate stability and valid safety gates prevents a momentary lull in bubbling or residual excess acid from being mistaken for completion.

While candidate readiness is not satisfied, the reading is written to the on-board microSD card. If the network is available, the buffered telemetry is uploaded to the backend; if it is not, the reading remains buffered and sampling continues regardless. This is the reason endpoint evaluation executes on the device rather than in the cloud: batch monitoring completes reliably even when connectivity is lost, and telemetry is reconciled once the link returns. When candidate criteria are satisfied, the controller computes the advisory calcium concentration, transitions to `CANDIDATE_REVIEW` for operator/laboratory verification (keeping the solenoid drain valve closed while `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` pending `HD01-HD06`/`EV01-EV10` sign-off), logs the batch, issues the label upon administrative `COMPLETE_RECORDED` disposition, and triggers the push notification.


**3.3.4	Database Design**


**Figure 3.3.4.** Database Design: Entity Relationship Diagram


Figure 3.3.4 presents the entity relationship diagram of the Eggsfert database, which is implemented in PostgreSQL. Eight entities are defined.

The users entity holds every account together with its role, barangay, and approval status, and is the parent of both the batches an operator runs and the notifications a gardener receives. The devices entity registers each deployed reactor with its location, firmware version, and last contact time, which allows more than one unit to report into the same installation.

The batches entity is the centre of the schema. Each row records one extraction run, carrying foreign keys to the device that performed it and the operator who initiated it, together with the shell mass, the acid volume, the acid concentration, the start and end times, and the batch status. Four entities depend on it. The telemetry entity holds the timestamped mass, pH, and temperature readings, and is the highest-volume table in the schema because it accumulates one row per sensor sample per second. The concentration\_estimates entity holds the successive soft-sensor outputs with their associated uncertainty. The titration\_references entity holds the laboratory values, carrying both the batch it validates and the analyst who performed it, with one row per replicate so that the triplicate structure of the validation programme is preserved. The batch\_labels entity holds the single issued label for a completed batch, recording the final concentration, the computed dilution ratio, and the code printed on the container, and therefore stands in a one-to-one relationship with batches.

The notifications entity records each alert dispatched, referencing both the batch that triggered it and the user who received it, and retains the channel and delivery status so that failed deliveries can be identified.

**3.3.5	Network Design**


**Figure 3.3.5.** Network Design


Figure 3.3.5 presents the network design, which is organised into a deployment tier at the barangay and an application tier in the cloud.

At the deployment site the Eggsfert reactor unit carries the ESP32-S3-N16R8 controller, the load cell with its HX711 amplifier, the pH probe conditioned through the ADS1115 ADC, the temperature sensor, the PCF8574 actuator expander, and the on-board microSD buffer. The controller connects over Wi-Fi to the wireless access point at the barangay facility, and from there over HTTPS to the public internet. No inbound connection to the reactor is required, since the device initiates all communication; this avoids the need for port forwarding and keeps the device unreachable from outside the local network.

In the application tier the FastAPI application server exposes the REST interface and hosts the soft-sensor service, and communicates over SQL with the PostgreSQL database server. Push notifications are dispatched through a third-party notification service rather than being delivered by the application server directly, so that alerts continue to reach community gardeners whose devices are not actively connected.

One remote client type consumes the service. The React Native mobile application serves both user groups over HTTPS under role-based access: barangay agricultural officers, who operate the reactor through the On-Device HMI at the unit itself and consult historical analytics remotely through the application, and community gardeners, who receive their batch data over HTTPS and their batch-ready alerts through the notification service. Because the endpoint decision executes at the edge, an interruption anywhere along this path suspends reporting but does not suspend production.


**3.4   	Development and Testing**

●     **Development Phase Requirements**

1\.    Hardware Requirements:

| **Hardware** **Image** | **Name/** **Description/** **Model** | **Purpose in the Project** | **Price** **(original price and discounted price)** | **Availability in the Phil.** |
| :---: | :---: | :---: | :---: | :---: |
|  | **Microcontroller (ESP32-S3-N16R8)** | Main controller of Eggsfert. Reads sensor data and controls the motor, pump, and valve, and communicates with the backend via Wi-Fi/MQTT. The board integrates its own 5.0-inch 800×480 touchscreen display, so the On-Device HMI runs directly on this controller without a separate display module. | ₱2,500.00 | Shopee / Lazada PH import, verified August 2026 |
|  | **Load Cell (5 kg Single-Point Load Cell)** | Measures the weight of eggshells placed into the system for input-weight measurement and yield tracking. | ₱99-₱150 | Makerlab PH |
|  | **ADC (HX711 24-bit ADC Breakout)** | Converts the load cell's analog signal into digital weight data that can be processed by the ESP32. | ₱55-₱80 | Circuitrocks |
|  | **pH Sensor (Analog pH Sensor Kit + BNC Probe / SEN0161)** | Measures the pH of the reaction mixture to monitor reaction conditions and help determine the appropriate reaction state. | ₱1,256–₱2,900 | PowerMav / Erovoutika (DFRobot) |
|  | **16-Bit ADC Module (ADS1115, I2C — Planned Upgrade `HD01`)** | Conditions the analog pH sensor output at 16-bit resolution to improve SNR over native ESP32 ADC (`HD01` upgrade; active `Eggs - IoT` DualNode bench prototype currently reads `PH-4502C` via native ADC pending integration). Included in reconciled Ledger 1 A1 (`₱9,746.00`). | Included in A1 (`₱9,746.00`) | Makerlab PH / Circuitrocks |
|  | **Temperature Probe (DS18B20 Waterproof Temperature Probe)** | Monitors the temperature of the reaction mixture as an additional parameter for analyzing reaction behavior. | ₱105-₱200 | Erovoutika |
|  | **Non-Volatile Data Storage (MicroSD Module + 8GB Card)** | Stores sensor readings and system logs locally for data backup and store-and-forward telemetry. | ₱230-₱300 | Shopee / Circuitrocks |
|  | **Electromechanical Actuator (DC Worm Gear Motor, 12V 40RPM, 8 kg-cm)** | Provides high-torque rotational movement for the eggshell-crushing mechanism. This is the recommended crusher motor for the prototype. | ₱405-₱505 | Erovoutika |
|  | **Motor Driver (L298N)** | Controls the direction and operation of the DC worm gear motor used for crushing the eggshells. | ₱79 | Erovoutika |
|  | **Peristaltic Pump (12V, INTLLAB, 19–100 mL/min)** | Automatically transfers and doses liquid into the reaction vessel while keeping the liquid isolated from the pump mechanism. | ₱370-₱500 | Makerlab PH |
|  | **Solenoid Valve (12V Normally-Closed)** | Controls the drainage of the processed solution from the reaction vessel. | ₱350-₱427 | Createk / Lazada FUXING |
|  | **Inline Sediment Filter (80-Mesh / 177 µm Food-Grade Stainless Steel)** | Installed upstream of the solenoid drain valve below the 15-degree conical sump to trap unreacted shell fragments and membrane residue. Included in reconciled Ledger 1 A1 (`₱9,746.00`). | Included in A1 (`₱9,746.00`) | Shopee / Hardware stores |
|  | **4-Channel Relay Module + I2C Expander (PCF8574 — Planned Upgrade `HD06`)** | Optocoupler-isolated relay bank safely switching higher-current 12 V actuators; `PCF8574` I2C GPIO expander (`HD06`) frees controller pins on the SingleNode branch (while `Eggs - IoT` also maintains a split DualNode ESP32-S3-N16R8 bench topology). Included in reconciled Ledger 1 A1 (`₱9,746.00`). | ₱65-₱150 *(relay; expander in A1)* | Circuitrocks |
|  | **Power Supply (12V 15A SMPS + LM2596 Buck Regulator)** | Provides stable 12 V power for actuators and regulated decoupled 5 V logic/analog rails via LM2596 step-down converter (included in reconciled Ledger 1 A1 `₱9,746.00`). | ₱450-₱600 *(SMPS; LM2596 in A1)* | Shopee / Plusivo |
|  | **Containment Container (5L Food-Grade PP Reaction Vessel)** | Holds the eggshell material and liquid during the extraction/reaction process. | ₱100-₱200 | ACE / True Value / Wilcon |
|  | **Tubing (Chemical-Resistant Silicone Tubing + Fittings)** | Transfers liquid between the pump, reaction vessel, valve, and collection container while providing resistance to the acidic solution. | ₱150-₱400 | Shopee |
|  | **Frame / Enclosure (Plywood or Acrylic)** | Supports and protects the mechanical and electronic components of the prototype. | ₱300-₱800 | Hardware store / Divisoria acrylic shops |
|  | **Wiring, Perfboard, Connectors, Terminal Blocks** | Provides organized and secure electrical connections between the ESP32, sensors, motor driver, relay, power supply, and actuators. | ₱400-₱800 | Circuitrocks |
|  | **Fasteners and Mounting Hardware** | Secures the motor, sensors, pump, tubing, frame, and other components during prototype assembly. | ₱200-₱400 | Hardware stores |
|  | **Chemical Reagent and Chelating Agent (Disodium EDTA Dihydrate, 50g, Reagent Grade)** | Used in the laboratory titration procedure to determine the calcium concentration of the produced WCA fertilizer. | ₱400-₱1,400 | Chemline Scientific / University stockroom |
|  | **Caustic Soda (Sodium Hydroxide USP Grade, 500g)** | Used to adjust the sample pH as required during the calcium analysis procedure. | ₱530 | Dalkem Corp. |
|  | **Complexometric Chemical Indicator (Patton-Reeder / Calconcarboxylic Acid, CAS 3737-95-9, 25g; supersedes Eriochrome Black T)** | Used at pH >= 12 for calcium-selective EDTA complexometric titration (EBT at pH 10 measures total Ca + Mg hardness and is unsuitable for selective Ca assay in mixed-carbonate chicken, quail, or duck shells; distinct from Calcon CAS 2538-85-4). Run with blanks and matrix-spike recovery checks. | ₱600-₱1,200 | Chemline Scientific |
|  | **Calcium Carbonate USP, 250g (EDTA Standard)** | Used as a reference/standard material for the calcium analysis procedure. | ₱300-₱1,500 | Dalkem Corp. |
|  | **Distilled Water (\~15L)** | Used for laboratory preparation, cleaning, dilution, and analytical procedures. | ₱150-₱450 | Refilling station / iMed Pharmacy |
|  | **Filter Paper and Funnel** | Separates solid eggshell residue from the liquid WCA solution during laboratory processing. | ₱400-₱800 | Chemline / Shopee |
|  | **Burette, Pipettes, Volumetric and Erlenmeyer Flasks** | Used for titration, sample preparation, measurement, and preparation of laboratory solutions. | ₱0 *(Borrowed; valued at ₱2,500.00 in-kind in Ledger 1 / Financial Feasibility Table 2.7; ₱6,000 if purchased new)* | University Chemistry Laboratory |
|  | **Optional Calcium by AAS, up to 3 samples** | Provides an independent cross-check of calcium concentration if additional laboratory verification is required. EDTA complexometric titration remains the primary/reference method for Objective 4. AAS is not included in the base-case validation budget; if invoked, the verified UPLB CAFS-IPB per-sample rate is ₱1,950 for 3 samples (the ₱4,750 figure below reflects the earlier bundled proposal quote). | ₱1,950 *(per-sample UPLB rate)* / ₱4,750 *(earlier bundled quote)* | UPLB CAFS-IPB Analytical Services Lab |
|  | **Tomato Seeds (Super Pope Determinate, 200 pcs)** | Used in the plant-growth experiment to evaluate the effectiveness of the WCA fertilizer. | ₱69-₱200 | Lazada PH |
|  | **Planting Bags, 50 pcs** | Used as containers for growing tomato plants during the fertilizer effectiveness experiment. | ₱105-₱200 | Anilapack |
|  | **Potting Mix, 30L** | Provides the growing medium for tomato plants used in the experimental evaluation. | ₱450 | Greengarden.ph / Campus soil |
|  | **NutriHydro CalBor Supreme, 1L (Commercial Positive Control)** | Serves as the commercial calcium fertilizer control for comparison with the WCA fertilizer produced by Eggsfert. Replaces the originally specified Yara Caltrac, which was confirmed unavailable at Philippine retail. *The ₱1,080.00 price represents the current procurement price adopted for the agronomic positive-control product. For financial comparison, the analysis uses the verified low-end retail price of ₱960/L for NutriHydro NH Bio CalBor Supreme.* | ₱1,080.00 | Own store, Lazada PH / Shopee PH |
|  | **Complete Fertilizer 14-14-14, 500g** | Provides standard basal nutrients for the plant-growth experiment so that calcium can be evaluated as the main treatment variable. | ₱200-₱350 | Agricultural supply store |
|  | **Hand Sprayer and Pest Control** | Used to maintain the experimental plants and apply pest-control treatments when necessary. | ₱230-₱500 | Shopee / Agricultural supply store |
|  |  |  | **₱16,917 (Original Unreconciled Proposal Subtotal — see Ledger 1 total ₱28,641.50 gross / ₱26,141.50 net cash below)** |  |

**Table 3.4.1.** Hardware Costings

*Table 3.4.1 itemizes prototype hardware and consumable components only. The reconciled, audited project cost—including metrological calibration, protective equipment, feedstock, and contingency—is presented in full in Financial Feasibility Table 2.7, which totals ₱28,641.50 gross (₱26,141.50 net cash requirement); figures in this table should be read alongside that reconciliation rather than summed on their own.*

2\.    Software Requirements:

| **Software** **Image** | **Software Name** | **Purpose in the Project** | **Minimum version needed** |
| :---: | :---: | :---: | :---: |
|  | Visual Studio Code | Main development environment used for developing the Eggsfert backend, On-Device HMI firmware, mobile application, and other project source code. | 1.90+ |
|  | PostgreSQL | Database management system used to store user accounts, batch information, sensor readings, fertilizer records, and system logs. | 14+ |
|  | Arduino IDE | Used to program, compile, and upload the firmware to the ESP32 microcontroller. | 2.0+ |
|  | TimescaleDB | PostgreSQL extension used to efficiently store and query time-series sensor data such as mass, pH, temperature, and timestamps. | 2.x |
|  | Github | Used for source-code storage, version control, collaboration, and tracking changes made by the development team. | Web based |
|  | Figma | Used to design and prototype the Eggsfert On-Device HMI and mobile application user interfaces before implementation. | Web based |
|  | Node.js | JavaScript runtime required for installing and running the React frontend development environment and related packages. | 18+ LTS |
|  | React | Used to develop the Eggsfert mobile application interface. | 18+ |
|  | TypeScript | Used as the programming language for the React frontend to provide type safety and improve code maintainability. | 5+ |
|  | NativeWind (Tailwind CSS for React Native) | Used to design and style the Eggsfert mobile application interface. | 3+ |
|  | Python | Main programming language for the backend, data processing, sensor-data analysis, and reaction-kinetic calculations. | 3.10+ |
|  | FastAPI | Asynchronous Python web framework providing the REST API, JWT authentication, telemetry sync endpoints, and analytics services. | 0.100+ |
|  | MQTT Broker (Eclipse Mosquitto / EMQX) | Authenticated MQTTS message broker handling live telemetry pub/sub between the ESP32-S3 reactor node and the FastAPI backend. | 2.0+ (MQTT 3.1.1 / 5.0) |
|  | LVGL (Light and Versatile Graphics Library) | Embedded C/C++ GUI library running on Core 1 of the ESP32-S3-N16R8 to render the local 5.0-inch On-Device HMI touchscreen interface. | 8.3+ / 9.x |
|  | NumPy | Used for numerical calculations and processing of sensor data used by the reaction analysis. | 1.24+ |
|  | Pandas | Used for organizing, processing, and analyzing recorded sensor and experimental data. | 2.0+ |
|  | SciPy | Used for mathematical and scientific computations, including signal processing and derivative calculations for reaction analysis. | 1.10+ |
|  | C++ | Programming language used for the ESP32 firmware to control sensors, motors, pumps, valves, and other hardware components. | C++17-compatible |
|  | React Native | Used to develop the cross-platform mobile application, rendering native user interface components to deliver real-time batch notifications, live reaction progress, and automated calcium dilution calculators directly to community gardeners | 0.72+ |
|  | Android SDK | Provides the essential compiler toolchains, platform libraries, and native APIs needed to compile and package the React Native JavaScript/TypeScript codebase into an installable Android app for gardeners' smartphones. | API Level 33+ (Android 13.0+) |
|  | Expo (with Expo CLI) | Provides a specialized suite of developer tools and unified libraries built on top of React Native to streamline push notifications , simplify local physical device testing during Agile sprints and manage build configurations. | SDK 49+ (CLI 6.0+) |


●     **Testing Procedures**

The developed Eggsfert system will undergo several testing procedures to verify that the hardware, software, communication modules, and automated reaction control operate correctly. The following testing methods will be employed:


**1.    Functional Testing**

● 	**Unit Testing**

**Objective:**

To verify that each hardware and software module functions correctly on its own before system integration.

**Testing Procedure:**

1\.	Connect each hardware component individually to the ESP32.

2\.	Upload a dedicated test program for the component.

3\.	Verify that the component performs its intended function.

4\.	Record the output and compare it with the expected result.

5\.    Repeat the test three times to ensure consistency.

● 	**Integration Testing**

                                	**Objective:**

To verify that all hardware and software modules communicate correctly after integration.

**Testing Procedure:**

1\.	Assemble the complete Eggsfert prototype.

2\.	Connect the ESP32 to the backend through MQTT.

3\.	Start the FastAPI server.

4\.	Activate the extraction process.

5\.	Observe whether:

○ 	Sensor readings are transmitted successfully.

○ 	The backend receives the data.

○ 	Data is stored in PostgreSQL/TimescaleDB.

○ The On-Device HMI updates in real time.	

○ 	Mobile application receives notifications upon batch completion.

6\.    Record any communication failures or delays.

● 	**Functional Testing**

**Objective:**

To determine whether every feature of Eggsfert meets the system requirements.


| Feature | Test Procedure | Expected Result |
| :---: | :---: | :---: |
| Automatic Crushing | Place the required amount of eggshells into the crushing chamber and start the extraction process. | The crusher motor operates and crushes the eggshells as programmed. |
| Eggshell Weight Measurement | Place a known amount of eggshells on the load cell before crushing. | The system detects and displays a weight that corresponds to the loaded eggshells. |
| pH Monitoring | Place the pH probe in the reaction mixture and start the extraction process. | The ESP32 receives the pH reading and the On-Device HMI displays the current pH value. |
| Temperature Monitoring | Place the DS18B20 temperature probe in the reaction vessel during extraction. | The system records and displays the reaction temperature. |
| Automatic Liquid Dosing | Start an extraction cycle requiring liquid addition. | The peristaltic pump activates and transfers the required liquid into the reaction vessel. |
| Motor and Actuator Control | Start and stop the crusher, pump, and valve through the programmed system controls. | Each connected actuator responds to the corresponding command correctly. |
| Reaction Monitoring | Run the extraction process until the collected reaction data meets the predefined equilibrium condition. | Sensor readings are continuously collected and associated with the current extraction batch. |
| Sensor Data Transmission | Operate the system while the ESP32 is connected to the network. | Sensor data is transmitted from the ESP32 to the backend through MQTT. |
| Data Storage | Run an extraction cycle and generate sensor readings. | Sensor readings, timestamps, and batch information are stored in the database. |
| On-Device HMI Monitoring | Observe the Eggsfert On-Device HMI during an active extraction cycle. | The On-Device HMI displays the current batch status and available sensor readings. |
| Batch Recording | Complete an extraction cycle and check the batch records. | The system saves the batch information, including relevant measurements and status. |
| User Login | Enter valid and invalid login credentials. | Valid credentials provide access; invalid credentials are rejected. |
| Role-Based Access | Log in using different authorized user roles. | Each user can access only the functions assigned to their role. |
| Manual Control | Use the authorized manual-control function to operate an actuator. | The selected actuator responds to the command while unauthorized users cannot access the function. |
| Local Data Backup | Disconnect network communication while the system is recording sensor data. | Sensor data is temporarily stored locally and can be retained for later synchronization. |

*Safety Gate Note: During software QA and monitoring-mode operation, physical actuator outputs (crusher motor, peristaltic pump, and solenoid drain valve) remain compile-time disabled (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0`). Bench actuation tests (`Automatic Crushing`, `Automatic Liquid Dosing`, `Motor and Actuator Control`, and `Manual Control`) execute only under isolated, supervised hardware commissioning after electrical and safety gate verification (`HD01-HD06`, `EV01-EV10`).*


**2.    Non-Functional Testing**

● 	**Performance Testing**

**Objective:**

To evaluate the responsiveness and efficiency of Eggsfert’s system.

**Testing Procedure:**

Start a complete extraction cycle.

Measure:

●  Sensor response time

●  MQTT message transmission delay

●   API response time

●  On-Device HMI refresh rate

●  Notification delivery time

Record the response times.

Repeat the test under normal operating conditions.

●     **Accuracy Testing**

**Objective:**

To determine the accuracy of the sensors and the reaction-kinetic algorithm.

**Testing Procedure:**

●     Calibrate the pH sensor using standard two-point buffer solutions at pH 4.0 and 7.0 (with an optional pH 10.0 check; Beard et al., 2023; Fratz-Berilla et al., 2024).

●     Compare the sensor readings with the known buffer values.

●     Verify the HX711 calibration sensor readings by observing physical mass-loss weight changes during the reaction.

●     Conduct multiple extraction trials.

●     Compare the algorithm's detected equilibrium point with the observed stabilization of pH and mass-loss rate

● 	Record any measurement errors.

**3.    User Acceptance Testing (UAT)**

**Objective:**\
 To determine whether the developed prototype is acceptable and easy to use for its intended users.

**Testing Procedure:**

●     Invite selected evaluators (e.g., agricultural officers, faculty advisers, or target users).

●     Demonstrate the operation of Eggsfert.

●     Allow the evaluators to interact with:

○     The On-Device HMI

○     The mobile application

●     Ask them to perform common tasks, such as monitoring sensor data, viewing batch status, and checking notifications.

●     After testing, ask them to complete a questionnaire (a 4-point Likert scale consistent with Sections 3.2 and 3.2.1) evaluating:

○     Ease of use

○     Functionality

○     Reliability

○     User interface

○ 	Overall satisfaction


**3.5   	Description of the Prototype**


Eggsfert is presented at prototype stage as a four-part system built around a single physical reactor: an ESP32-S3-N16R8-governed tabletop unit that performs the eggshell-acetic acid reaction and publishes its telemetry over MQTT, a FastAPI backend that subscribes to that telemetry and persists it to PostgreSQL/TimescaleDB, an On-Device HMI running on the controller’s own integrated display, and a React Native mobile application serving officers remotely and community gardeners. The system hierarchy below breaks each of these four parts down into the functions they are responsible for, consistent with the network design in Figure 3.3.5 and the entity relationships in Figure 3.3.4.



**•   System Hierarchy Chart**


**Figure 3.5.1.** System Hierarchy Chart


The Reactor Unit branch covers everything that runs on the ESP32-S3-N16R8 itself: acquiring raw sensor data from the load cell/HX711, the analog pH probe conditioned through the ADS1115 ADC, and the DS18B20 temperature probe; cleaning and converting that telemetry into a live concentration estimate through the median pre-filter, the Kalman filter, and the shrinking-core kinetic model; evaluating candidate chemical equilibrium through the deterministic seven-state monitoring FSM (`BOOT_SAFE` through `COMPLETE_RECORDED`) and dual rate-and-pH/temperature candidate safety gates (with physical drain actuation compile-time disabled via `EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` pending `HD01-HD06`/`EV01-EV10` sign-off); and publishing readings over MQTT while buffering them to the on-board microSD card whenever the network connection drops, so no data is lost while offline. The Backend Server branch groups the FastAPI services that ingest and reconcile that MQTT telemetry into PostgreSQL/TimescaleDB, compute the calcium concentration and its corresponding dilution ratio, log each batch's titration validation result, authenticate users and enforce role-based access through JWT, and dispatch notifications once a batch is ready. The Mobile Application branch carries two user-facing scopes on one codebase: its officer-facing analytics view covers what an agricultural officer needs day to day—a live view of the batch currently in progress, a searchable history of past production, and the accuracy and comparison analytics drawn from the titration trials. Its gardener-facing scope covers the other side of the same application: account registration and login, a push notification when fertilizer is ready, the computed dilution ratio for that batch, and a simple label view of the batch's verified concentration.

This hierarchy reflects the boundary drawn in the Scope and Limitations of Chapter 1: everything under the Reactor Unit is device-side firmware validated against the eggshell-and-acetic-acid reaction only, while everything under the Backend Server and Mobile Application branches, including its officer-facing analytics functions, is software that can, in later iterations, be pointed at other calcium sources without change.

**3.6   	Implementation Plan**

●        **Implementation Overview**

The implementation of Eggsfert will involve installing, configuring, integrating, and deploying the hardware and software components required for the automated water-soluble calcium extraction process. The system will be installed in a suitable laboratory or designated workspace with sufficient electrical power, ventilation, internet connectivity, and workspace.

The implementation will begin with preparing the physical workspace and assembling the reactor prototype. The ESP32 microcontroller, sensors, DC worm gear motor, motor driver, peristaltic pump, and solenoid valve will then be installed and connected in accordance with the system design.

After hardware installation, the ESP32 firmware, Python/FastAPI backend, PostgreSQL database with TimescaleDB, On-Device HMI, and mobile application will be configured. The ESP32 will be connected to the backend through MQTT to transmit sensor readings. The backend will process the sensor data and store the telemetry in the database, while the On-Device HMI will display the reaction status and sensor readings.

The reaction-kinetic algorithm will then be configured to analyze the collected pH and mass-loss data and evaluate candidate equilibrium readiness through the deterministic seven-state monitoring FSM. Physical valve or pump actuation remains gated behind hardware and evidence release sign-off (`HD01-HD06`, `EV01-EV10`) and compile-time actuation interlocks (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` in monitoring mode).

Finally, the complete system will undergo testing and validation before being placed into operational use.

●        **Security**

Eggsfert will implement basic security measures to protect system data, user accounts, and communication between system components.

The following security measures will be implemented:

●     **User Authentication** – Users will be required to log in before accessing protected system functions.

●     **Role-Based Access Control** – Different access permissions will be provided for administrators/agricultural officers and community users.

●     **JWT Authentication** – JSON Web Tokens will be used to maintain authenticated sessions between the client applications and backend.

●     **Password Protection** – User passwords will be securely stored using maintained password hashing (Argon2id).

●     **MQTT Authentication** – The ESP32 will use authenticated credentials when communicating with the MQTT broker.

●     **Encrypted Communication** – TLS/HTTPS and authenticated MQTTS with certificate verification will be enforced outside isolated local development to protect data transmitted between devices and servers.

●     **Database Access Control** – Database credentials will be restricted to authorized backend services.

● 	**Environment Variables** – Sensitive credentials such as database passwords, API secrets, and MQTT credentials will not be directly stored in the source code.

●     **Deployment Phase Requirements**

1\.    Hardware Requirements:

                    	The following hardware will be required to deploy the Eggsfert prototype:


| Hardware | Minimum Specification | Purpose |
| :---: | :---: | :---: |
| ESP32-S3-N16R8 | Dual-core Xtensa LX7, Wi-Fi 2.4 GHz, 16 MB Flash / 8 MB PSRAM (minimum 4 MB Flash) | Main microcontroller responsible for reading sensors and controlling the motor, pump, valve, and relay. |
| 5 kg Load Cell + HX711 | 5 kg single-point load cell; 24-bit HX711 ADC | Measures the weight of eggshells loaded into the system. |
| Analog pH Sensor Kit + BNC Probe | SEN0161-compatible analog pH sensor | Measures the pH of the reaction mixture during the extraction process. |
| 16-Bit ADC Module (ADS1115) | I2C 16-bit sigma-delta ADC (`HD01` upgrade; active `Eggs - IoT` DualNode bench build uses native ADC with `PH-4502C` pending integration) | Conditions the analog pH channel with higher resolution and noise rejection. |
| DS18B20 Temperature Probe | Waterproof stainless-steel probe, 1-Wire | Monitors the temperature of the reaction mixture. |
| DC Worm Gear Motor | 12 V, 40 RPM, approximately 8 kg-cm torque | Drives the eggshell-crushing mechanism. |
| L298N Motor Driver | Dual H-bridge, suitable for 12 V DC motor | Controls the operation and direction of the crusher motor. |
| 12 V Peristaltic Pump | 12 V DC, approximately 19–100 mL/min | Automatically transfers and doses liquid into the reaction vessel. |
| 12 V Normally-Closed Solenoid Valve | 12 V DC, normally closed | Controls the drainage of the processed WCA solution. |
| 80-Mesh Inline Sediment Filter | 177 µm food-grade stainless-steel mesh, inline housing | Protects the solenoid valve seat against unreacted shell fragments and membrane debris. |
| 4-Channel Optocoupled Relay Module + PCF8574 Expander | 5 V optocoupler-isolated relay bank; I2C GPIO expander (`HD06` SingleNode upgrade; split DualNode topology also maintained in `Eggs - IoT`) | Electrically isolates and expands actuator control outputs for the pump, valve, and crusher. |
| 12 V 15 A SMPS + LM2596 Buck Regulator | 12 V DC, 15 A main supply; LM2596 5 V step-down with decoupling capacitors | Powers 12 V actuators and supplies decoupled 5 V logic/sensor rails. |
| 5 L Food-Grade PP Reaction Vessel | Approximately 5 L capacity; PP material | Contains the eggshell and liquid during the extraction process. |
| Chemical-Resistant Silicone Tubing + Fittings | Approximately 4–6 mm tubing compatible with the pump | Transfers liquids between the reaction vessel, pump, valve, and collection container. |
| MicroSD Module + 8 GB Card | SPI-compatible MicroSD module | Provides local storage for sensor readings and system logs. |
| Frame / Enclosure | Plywood or acrylic structure | Supports and protects the hardware components. |
| Wiring, Connectors, Terminal Blocks and Mounting Hardware | Suitable for low-voltage electronics and 12 V loads | Provides electrical connections and secures the components of the prototype. |
| Computer/Laptop | Minimum 8 GB RAM, dual-core processor, Wi-Fi/Ethernet | Used to deploy the backend and database and perform system administration. |
| Wi-Fi Router | 2.4 GHz Wi-Fi with stable local network | Provides network connectivity between the ESP32 and the backend system. |

        	    **Support Equipment**

●     USB cable for ESP32 programming

●     Basic hand tools

●     Multimeter

●     Soldering equipment

●     Laboratory glassware

●     PPE and laboratory safety equipment


2\.    Software Requirements:


| Software | Minimum Version | Purpose |
| :---: | :---: | :---: |
| Arduino IDE | 2.0+ | Used to upload and maintain the ESP32 firmware. |
| C++ / Arduino Framework | C++17-compatible | Programming language/framework used for the ESP32 firmware. |
| LVGL (Light and Versatile Graphics Library) | 8.3+ / 9.x | Renders the On-Device HMI touchscreen gauges, status, and diagnostic controls on the ESP32-S3-N16R8. |
| MQTT Broker (Eclipse Mosquitto / EMQX) | 2.0+ (MQTT 3.1.1 / 5.0) | Provides authenticated MQTTS telemetry transport between the reactor controller and backend. |
| Python | 3.10+ | Used for the Eggsfert backend and data-processing components. |
| FastAPI | 0.100+ | Provides the backend API for handling system requests and sensor data. |
| PostgreSQL | 14+ | Stores user accounts, batch records, system data, and other persistent information. |
| TimescaleDB | 2.x | Extends PostgreSQL for storing and managing time-series sensor telemetry. |
| React | 18+ | Used to develop the React Native mobile application for monitoring the Eggsfert system. |
| TypeScript | 5+ | Provides typed programming for the React Native mobile application. |
| Node.js | 18+ LTS | Runtime and package management environment required for the React Native mobile application. |
| NativeWind (Tailwind CSS for React Native) | 3+ | Used for styling the mobile application interface. |
| NumPy | 1.24+ | Performs numerical calculations and processing of sensor data. |
| Pandas | 2.0+ | Organizes and analyzes sensor and batch data. |
| SciPy | 1.10+ | Performs mathematical and signal-processing operations for reaction analysis. |
| GitHub | Web-based | Stores and manages the project's source code repository. |
| React Native | v0.72+ | It provides the primary interface for community gardeners. |
| Expo | SDK 49+ | It handles complex, platform-specific configurations like push notifications and build settings out of the box. |
| Android SDK | API Level 33+ | Once the React Native/Expo codebase is complete, the Android SDK compiles and packages it into an installable Android application file. |


3\.    Physical Facilities and Materials

The Eggsfert prototype will require a suitable workspace for assembling, operating, and monitoring the reactor.

The implementation site should have:

●     **Stable electrical power** for the prototype and computer equipment.

●     **Adequate ventilation** because the eggshell-acetic acid reaction produces gas.

●     **Sufficient workspace** for the reactor, computer, and supporting equipment.

●     **Stable work surface** for the reactor assembly.

●     **Internet/Wi-Fi connection** for MQTT communication and online system functions.

●     **Proper storage area** for eggshells, vinegar/acetic acid, and produced solution.

●     **Appropriate laboratory safety equipment** for handling the materials used in the experiment.

●     **Water source** for cleaning the equipment after operation.

●     **Waste disposal area** for the appropriate processing and disposal of experimental waste.

●        **Personnel/Target User**

The implementation of Eggsfert will involve the researchers, agricultural officers, and community users.

### **Researchers**

The researchers will be responsible for:

● 	Installing the hardware.

● 	Configuring the ESP32.

● 	Installing and configuring the software.

● 	Setting up the database.

● 	Deploying the backend.

● Configuring the On-Device HMI and mobile application.	

●     Performing system testing and maintenance

**Agricultural Officers / Administrators**

Agricultural officers or authorized administrators will be responsible for:

● 	Monitoring the extraction process.

● 	Viewing sensor readings and reaction status.

● 	Monitoring raw material consumption.

● 	Reviewing batch records.

● 	Monitoring fertilizer output.

●     Performing authorized manual controls when necessary. 

**Community Users**

Community users will primarily use the mobile application to:

●     View fertilizer availability.

●     Receive batch-ready notifications.

●     Check information regarding available fertilizer output.

**User Training**

Before deployment, the researchers will provide basic training to the intended users.

The training will cover:

1\.    **System Login**

○     How to log into the mobile application.

2\.    **On-Device HMI Operation**

○     How to view pH levels.

○     How to view mass-loss rates and estimated calcium concentration.

○     How to monitor reaction status.

○     How to view batch information.

3\.    **Mobile Application**

○     How to view fertilizer availability.

○     How to receive and interpret notifications.

4\.    **Basic Hardware Operation**

○     How to start and stop an extraction batch.

○     How to load the required raw materials.

○     How to monitor the physical reactor.

5\.    **Safety Procedures**

○     Proper handling of the reactor and materials.

○     What to do in case of abnormal system behavior.

○     Proper shutdown procedures.

6\.    **Basic Troubleshooting**

○     Checking power connections.

○     Checking network connectivity.

○     Checking sensor connections.

○     Reporting hardware or software errors to the system administrators.


**3.7   	Implementation Result**

●        **Implementation Result**

The Implementation of the Eggsfert prototype has not yet commenced as of this writing. The hardware assembly, firmware development, soft-sensor implementation, backend and client development, and the validation programme described in Sections 3.4 through 3.6 are scheduled to be carried out over the sprints planned under the Agile (Scrum) methodology set out in Section 3.3.1. The governing schedule for those sprints is the milestone and sprint-tracking table in the project's Software Development Plan, which runs from the commencement of Sprint 1 in July 2026 through the Final Defense in March 2027 across five phases: Research and Design; Development and Iteration; Testing and Quality Assurance; Validation and Refinement; and the Final Defense. That table is the single authoritative timeline for this project, and any date referred to in this chapter is drawn from it rather than maintained separately. This section will report the realized system once development is complete, following the structure of the planned work: the reactor hardware and firmware; the soft-sensor and endpoint detection logic; telemetry, store-and-forward buffering, and data reconciliation; the backend, database, and security implementation; the On-Device HMI and mobile application; and the outcomes of the testing and validation procedures.







**REFERENCES (PRIMARY SUPPORTING STUDIES, 2021–2026, & STATUTORY/STANDARDS SOURCES)**

Abaa, E. E., Vidal, A. M. K. P., & Valiente, L. D. (2022). AgriSmart: IoT system-based weather monitoring system for smart agriculture in Puerto Princesa, Palawan. In 2022 IEEE 14th International Conference on Humanoid, Nanotechnology, Information Technology, Communication and Control, Environment, and Management (HNICEM). IEEE. https://doi.org/10.1109/HNICEM57413.2022.10109581

Abu Sneineh, A., & Shabaneh, A. A. A. (2023). Design of a smart hydroponics monitoring system using an ESP32 microcontroller and the Internet of Things. MethodsX, 11, Article 102401. https://doi.org/10.1016/j.mex.2023.102401

Al-Fulaiti, S. A., Al-Hakmani, A. S. H., Al-Breiki, A. S., Al-Khanbashi, S., Al-alawi, A. I., & Qureshi, I. (2024). A case of study on the role of Internet of Things technology in enhancing the efficiency of converting agricultural waste into organic fertilizer. In Proceedings of the 2024 IEEE International Conference on Computational Data Analysis (ICCDA 2024). IEEE. https://doi.org/10.1109/iccda64887.2024.10867347

Argonza, A. C. L., De Chavez, A. R. D., Supan, R. B., & Cabral, K. P. (2023). A comparative study on the effects of varying concentrations of eggshell tea fertilizer on Capsicum annum (bell pepper). Sinaya: A Philippine Journal for Senior High School Teachers and Students, 2(1), 173–199. https://doi.org/10.59588/3027-9283.1058

Avinews. (2026). Philippines records 8.3% increase in 2025 chicken egg production (847.78 thousand metric tons; citing Philippine Statistics Authority 2025 data). aviNews International. https://avinews.com/

Bartels, M. F., Miller, Q. S., Cao, R., Lahiri, N., Holliman, J. E., Stanfield, C. H., & Schaef, H. T. (2024). Parts-per-million carbonate mineral quantification with thermogravimetric analysis–mass spectrometry. Analytical Chemistry, 96(11). https://doi.org/10.1021/acs.analchem.3c03936

Beard, A., Joseph, D., Schmidt, S., & Galster, H. (2023). pH measurement and control. In Ullmann’s Encyclopedia of Industrial Chemistry. Wiley-VCH. https://doi.org/10.1002/14356007.e19_e01.pub2

Bhargaw, A., Dasgupta, R., Pooja, D. V., Hadimani, A., Shetty, M. G., & Ghosh, S. K. (2024). PRANAM-Ca: An eggshell derived calcium fertilizer and its impact on blossom end rot in tomato cultivation. Journal of Experimental Agriculture International, 46(2), 78–85. https://doi.org/10.9734/jeai/2024/v46i22310

Bogdan, R., Paliuc, C., Crişan-Vida, M., Nimară, S., & Barmayoun, D. (2023). Low-cost internet-of-things water-quality monitoring system for rural areas. Sensors, 23(8), Article 3919. https://doi.org/10.3390/s23083919

Boppana, N. P. D., Snow, R. A., Simone, P. S., Emmert, G. L., & Brown, M. A. (2023). Automated system for performing pH-based titrations. Instrumentation Science & Technology, 51(4), 355–370. https://doi.org/10.1080/10739149.2023.2180031

Briones, R. M. (2024). Prospects for widespread adoption of organic-based fertilizers in the Philippines (PIDS Discussion Paper Series No. 2024-30). Philippine Institute for Development Studies.

British Pharmacopoeia Commission. (2025). Calcium acetate (Ph. Eur. monograph 2128). In British Pharmacopoeia 2025. Medicines and Healthcare products Regulatory Agency.

Burman, A., Solé-Casals, J., & Lew, S. E. (2024). Robust and memory-less median estimation for real-time spike detection. PLOS ONE, 19(11), Article e0308125. https://doi.org/10.1371/journal.pone.0308125

Cesana, B. M., & Antonelli, P. (2024). Sample size for agreement studies on quantitative variables. Epidemiology Biostatistics and Public Health, 21(2). https://doi.org/10.54103/2282-0930/23479

Chaibi, R., El Hammoumi, A., & Motahhir, S. (2026). An examination of IIoT and fog computing architectures, applications and challenges from IoT to Industry 4.0. Discover Computing, 29, Article 264. https://doi.org/10.1007/s10791-026-10161-6

De Lannoye, K., Belt, A., Reinecke, E.-A., & Arnold, L. (2024). The tube furnace with online mass loss measurement as a new bench scale test for pyrolysis. Fire Technology. https://doi.org/10.1007/s10694-024-01590-0

Demiroglou, V., Manzoni, P., & Tsaoussidis, V. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes. In Proceedings of the 2023 IEEE World Forum on Internet of Things (WF-IoT). IEEE. https://doi.org/10.1109/wf-iot58464.2023.10539391

Ďuďák, J., Gašpar, G., Budjač, R., Sládek, I., & Husár, P. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remote areas. IEEE Sensors Journal. https://doi.org/10.1109/jsen.2023.3328357

Fishta, M., & Fiori, F. (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI. IEEE Transactions on Electromagnetic Compatibility. https://doi.org/10.1109/temc.2024.3414594

Fratz-Berilla, E. J., Kohnhorst, C., Trunfio, N., Bush, X., Gyorgypal, A., & Agarabi, C. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing. Heliyon, 10(3), Article e25512. https://doi.org/10.1016/j.heliyon.2024.e25512

Fu, K., Zheng, D., Xiao, Z., Chen, Y., Wang, L., Lian, S., Li, A., & Wu, X. (2023). Correlations between organic matrix and eggshell properties of 3 kinds of eggshells in Muscovy duck (Cairina moschata). Poultry Science, 102(9), Article 102836. https://doi.org/10.1016/j.psj.2023.102836

Gang, M.-S., Kim, D.-W., Kim, J., Kim, H.-J., Cho, W.-J., & Jung, D.-H. (2023). Decision-tree-based ion-specific dosing algorithm for enhancing closed hydroponic efficiency and reducing carbon emissions. Frontiers in Plant Science, 14, Article 1301490. https://doi.org/10.3389/fpls.2023.1301490

Gautron, J., Stapane, L., Le Roy, N., Nys, Y., Rodriguez-Navarro, A. B., & Hincke, M. T. (2021). Avian eggshell biomineralization: An update on its structure, mineralogy and protein tool kit. BMC Molecular and Cell Biology, 22(1), Article 11. https://doi.org/10.1186/s12860-021-00350-0

González-Herbón, R., González-Mateos, G., Rodríguez-Ossorio, J. R., Prada, M. A., Morán, A., Alonso, S., Fuertes, J. J., & Domínguez, M. (2024). Assessment and deployment of a LSTM-based virtual sensor in an industrial process control loop. Neural Computing and Applications, 37(17), 10507–10519. https://doi.org/10.1007/s00521-024-10560-0

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In Proceedings of the 2024 IEEE 22nd International Conference on Industrial Informatics (INDIN 2024). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Haleema, B., Shah, S. T., Basit, A., Hikal, W. M., Arif, M., & Khan, W. (2024). Comparative effects of calcium, boron, and zinc inhibiting physiological disorders, improving yield and quality of Solanum lycopersicum. Biology, 13(10), Article 766. https://doi.org/10.3390/biology13100766

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2025). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. Fluid Phase Equilibria, 600, 114546. https://doi.org/10.1016/j.fluid.2025.114546

Ikiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. BIO Web of Conferences, 85, 01003. https://doi.org/10.1051/bioconf/20248501003

Indrayan, A. (2023). Direct use of clinical tolerance limits for assessing the degree of agreement between two methods of measuring blood pressure. Southern Medical Journal, 116(5). https://doi.org/10.14423/smj.0000000000001551

International Organization for Standardization. (2023). ISO/IEC 25010: Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model.

Jadhav, A. M., Ranpise, P., Jadhav, O., & Gupta, S. (2025). Quantitative assessment and compensation of temperature-induced errors in load cell measurements using thermal drift and hysteresis analysis. Journal of Scientific Research and Reports, 31(8). https://doi.org/10.9734/jsrr/2025/v31i83452

Janratchakool, W., Jansengrat, P., Boonmee, K., Sarasureeporn, W., Yoosooka, B., Rattanaloeadnusorn, S., Krohkaew, J., Thwe, Y., & Crisnapati, P. N. (2024). IoT-enabled bio-organic fertilizer monitoring for residual palm materials for sustainable agriculture. International Journal of Engineering Trends and Technology, 72(4), 67–73. https://doi.org/10.14445/22315381/ijett-v72i4p107

Jing, T., Li, J., He, Y., Shankar, A., Saxena, A., Tiwari, A., Maturi, K. C., Solanki, M. K., Singh, V., Eissa, M. A., Ding, Z., Xie, J., & Awasthi, M. K. (2024). Role of calcium nutrition in plant physiology: Advances in research and insights into acidic soil conditions — A comprehensive review. Plant Physiology and Biochemistry, 210, Article 108602. https://doi.org/10.1016/j.plaphy.2024.108602

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. Scientific Reports, 15(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. Materials, 15(3), Article 934. https://doi.org/10.3390/ma15030934

Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. Plants, 12(8), Article 1640. https://doi.org/10.3390/plants12081640

Kemp, S. (2025). Digital 2026: The Philippines. DataReportal. https://datareportal.com/reports/digital-2026-philippines

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and Salmonella adherence in table eggs. Foods, 10(11), Article 2559. https://doi.org/10.3390/foods10112559

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (Solanum lycopersicum L.). International Journal of Biosciences, 27(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Lau, Y. H. (n.d.). Simple Fertilizer Calculator [Mobile application]. Google Play Store. https://play.google.com/store/apps/details?id=com.bealc.fertilizercalculator

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. Foods, 11(19), Article 2949. https://doi.org/10.3390/foods11192949

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. Journal of Physics: Conference Series, 2849(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Liu, Q. A., & McAuley, K. B. (2024). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. The Canadian Journal of Chemical Engineering. https://doi.org/10.1002/cjce.25386

Mahato, P. L., Weatherby, T., Ewell, K., Jha, R., & Mishra, B. (2024). Scanning electron microscope-based evaluation of eggshell quality. Poultry Science, 103(3), Article 103428. https://doi.org/10.1016/j.psj.2024.103428

Mahsup, M., Febriani, P. A., Syaharuddin, S., Mandailina, V., Abdillah, A., & Ibrahim, I. (2024). Accuracy rate of least square support vector machine method and its various modifications: A forecasting evaluation on multi-type data. Ingénierie des Systèmes d’Information, 29(3). https://doi.org/10.18280/isi.290337

Mansoor, S., Iqbal, S., Popescu, S. M., Kim, S. L., Chung, Y. S., & Baek, J.-H. (2025). Integration of smart sensors and IoT in precision agriculture: Trends, challenges and future prospectives. Frontiers in Plant Science, 16, Article 1587869. https://doi.org/10.3389/fpls.2025.1587869

Mastul, A.-R. H., Awae, A., Bara, Z. J., & Yaro, Y. (2023). The use of IoT on smart agriculture in the Philippines: A narrative review. Bincang Sains dan Teknologi. https://journal.iistr.org/index.php/BST/article/view/416

Memar, K. F., & Manteghian, M. (2024). Synthesis of calcium acetate nanoparticles in the reaction of acetic acid with calcite. Chemical Process Design, 3(2). https://cpd.usb.ac.ir/article_8752.html

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. BIO Web of Conferences, 82, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Miller, T., Mikiciuk, G., Durlik, I., Mikiciuk, M., Łobodzińska, A., & Śnieg, M. (2025). The IoT and AI in agriculture: The time is now — A systematic review of smart sensing technologies. Sensors, 25(12), Article 3583. https://doi.org/10.3390/s25123583

Mopera, L. E., Saludo, P. M., Flores, F. P., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (Anas platyrhynchos L.) eggs. Food Research, 5(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Muche, G., Tagele, A., Abera, B. B., & Mulugeta, A. (2025). Influence of foliar-applied calcium concentrations on growth, yield, and quality of tomato (Solanum lycopersicum L.) varieties in Fogera District, Northwest Ethiopia. International Journal of Agronomy, 2025, Article 6407796. https://doi.org/10.1155/ioa/6407796

Nowaczewski, S., Grzegrzółka, B., Gruszczyńska, J., Szablewski, T., Stuper-Szablewska, K., Cegielska-Radziejewska, R., Tomczyk, Ł., Biadała, A., Lewko, L., Szulc, K., Kaczmarek, S., Racewicz, P., Jarosz, Ł., & Hejdysz, M. (2025). Physical and biochemical characteristics of Japanese quail (Coturnix japonica) eggs based on shell color. Animal Science Papers and Reports, 43(2), 203–214. https://doi.org/10.2478/aspr-2025-0014

Nur’Aden, S., ’Adziimaa, A. F., & Aisyah, P. Y. (2025). Smart processing of organic waste into liquid fertilizer: Automation, sensor validation and system performance assessment. In 2025 8th International Conference on Vocational Education and Electrical Engineering (ICVEE) (pp. 120–126). IEEE. https://doi.org/10.1109/ICVEE66651.2025.11281403

Palileng, R. E., Ridon, M. V. K. A., & Domingo-Palaoag, T. (2024). Design and architecture of BenguetFresh: An IoT-enabled data-driven system for sustainable agriculture. Journal of Electrical Systems, 20(1), Article 2095. https://doi.org/10.52783/jes.2095

Pawłowski, E., Szlachta, A., & Otomański, P. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an analog-to-digital converter. Energies, 16(3), Article 1060. https://doi.org/10.3390/en16031060

Prokudina, N. A., & Gabisov, A. S. (2024). Peculiarities of calcite interaction with carboxylic acids. Fine Chemical Engineering, 5(1). https://doi.org/10.37256/fce.5120244171

Putri, N. K., Winarno, B., Setiawan, F. P. D., Hidayatullah, F. S., Dananjaya, M. K., Azqiyah, N., Rafii’, N. ‘A., Syahidah, S. N., Kinasih, S. A., Sari, Z. A., & Hapsari, Z. A. (2025). Optimizing the utilization of egg shell waste for the production of liquid organic fertilizer in Trangsan Village, Gatak, Sukoharjo: Improving welfare and environmental sustainability. Media Ilmiah Teknik Lingkungan, 10(1), 46–51. https://doi.org/10.33084/mitl.v10i1.9941

Rahman, S., Han, J.-C., Ahmad, M., Ashraf, M. N., Khaliq, M. A., Yousaf, M., Wang, Y., Yousaf, S., Danish, M. S. S., Munir, M. A. M., & Kamran, M. (2024). Aluminum phytotoxicity in acidic environments: A comprehensive review of plant tolerance and adaptation strategies. Ecotoxicology and Environmental Safety, 269, Article 115791. https://doi.org/10.1016/j.ecoenv.2023.115791

Rahouma, K. (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local markets in Tripoli. Alqalam Journal of Medical and Applied Sciences, 8(2), 576–580. https://doi.org/10.54361/ajmas.258207

Randahl, D. (2024). This is not normal! (Re-)evaluating the lower n guidelines for regression analysis [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2409.06413

Republic Act No. 9003. (2001). Ecological Solid Waste Management Act of 2000. Congress of the Philippines.

Sainz-Hernández, J. C., Renganathan, P., & Rueda Puente, E. O. (2026). Eggshell waste valorization for sustainable agriculture: Applications, nanotechnology advances, and circular bioeconomy perspectives. Clean Technologies, 8(3), Article 69. https://doi.org/10.3390/cleantechnol8030069

Santiago, Y. C., Forbes, E., Sial, I. M., Santonil, H. S. P., Canela, D. N. B., & Maaño, R. C. (2025). IoT-based monitoring and automatic fertilizer for Olmetie lettuce growth in greenhouse environments. IOP Conference Series: Earth and Environmental Science, 1572(1), Article 012020. https://doi.org/10.1088/1755-1315/1572/1/012020

Saraliev, P., Kolev, N., Vlahova-Vangelova, D., Dragoev, S., & Balev, D. (2025). Egg by-products: Composition, bioactive potential, and utilization in the circular economy. Biomass, 5(4), Article 80. https://doi.org/10.3390/biomass5040080

Schiemer, R., Weggen, J. T., Schmitt, K. M., & Hubbuch, J. (2023). An adaptive soft-sensor for advanced real-time monitoring of an antibody-drug conjugation reaction. Biotechnology and Bioengineering, 120(7), 1914–1928. https://doi.org/10.1002/bit.28428

Shyichuk, A., Ziółkowska, D., Lamkiewicz, J., & Kowalska, M. (2025). Calcium determination by complexometric titration with calcein indicator using webcam for endpoint detection. Water, 17(12), Article 1757. https://doi.org/10.3390/w17121757

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. Sustainability, 18(3), Article 1448. https://doi.org/10.3390/su18031448

Silveira, P. S. P., Vieira, J. E., & Siqueira, J. de O. (2024). Is the Bland-Altman plot method useful without inferences for accuracy, precision, and agreement? Revista de Saúde Pública, 58, Article 19. https://doi.org/10.11606/s1518-8787.2024058005430

Song, W., Wang, X., Wang, T., Li, Z., Zhang, Z., & Yang, L. (2023). Design of factory environmental monitoring system based on ESP32. In Proceedings of the 2023 International Conference on Future Technology for Intelligence Control (ICFTIC). IEEE. https://doi.org/10.1109/icftic59930.2023.10456317

Strelec, I., Tomičić, K., Zajec, M., Ostojčić, M., & Budžaki, S. (2023). Eggshell-waste-derived calcium acetate, calcium hydrogen phosphate and corresponding eggshell membranes. Applied Sciences, 13(13), Article 7372. https://doi.org/10.3390/app13137372

Tolentino, L. K. S., De Pedro, C. P., Icamina, J. D., Navarro, J. B. E., Salvacion, L. J. D., Sobrevilla, G. C. D., Villanueva, A. A., Amado, T. M., Padilla, M. V. C., Madrigal, G. A. M., & Enriquez, L. A. C. (2021). Development of an IoT-based intensive aquaculture monitoring system with automatic water correction. International Journal of Computing and Digital Systems, 10(1). https://doi.org/10.12785/ijcds/1001120

Tomažič, S. (2023). Intelligent soft sensors [Editorial]. Sensors, 23(15), Article 6895. https://doi.org/10.3390/s23156895

Tran, K. T.-M., Pham, A. X., Nguyen, N. P., & Phuc, D. T. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovoltaic system. Discover Electronics. https://doi.org/10.1007/s44227-024-00021-4

Varma, M. K. N., Muppalla, K., Kim, J., Muli, V. K. R., & Pathakunta, L. R. (2025). Vibration suppression of load cell signal using digital filters. In 2025 International Symposium on Advanced Electrical and Communication Technologies (ISAECT). IEEE. https://doi.org/10.1109/isaect68904.2025.11318687

Vasquez, F. Y. C., Fuentes, A. G. P., & Casinillo, L. F. (2024). Evaluating eco-friendly soil neutralizers: The use of pulverized eggshells and clam shells in enhancing rice field soil acidity. EDUCATUM Journal of Science, Mathematics and Technology, 11(1), 101–109. https://doi.org/10.37134/ejsmt.vol11.1.10.2024

Wang, C., Qiao, J., Huang, X., Song, S., Hou, H., Jiang, T., Rui, L., Wang, J., & Sun, J. (2023). Apache IoTDB: A time series database for IoT applications. Proceedings of the ACM on Management of Data, 1(2). https://doi.org/10.1145/3589775

Wang, H., Ge, Y., Zhang, L., Wei, Y., Li, Q., Zhang, X., & Pan, Y. (2023). The pigments in eggshell with different colour and the pigment regulatory gene expression in corresponding chicken’s shell gland. Animal, 17(5), 100776. https://doi.org/10.1016/j.animal.2023.100776

Wang, L., Liu, H., Yu, S., Lu, M., Zhang, Y., Wang, S., & Hou, S. (2025). Transcriptome-based analysis reveals relationship between duck eggshell color and eggshell strength. BMC Genomics, 26(1), Article 410. https://doi.org/10.1186/s12864-025-11452-w

Wang, X., Zhang, J., Vidyarthi, S. K., Xu, M., Liu, Z., Zhang, C., & Xiao, H. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling technologies and value-added applications. Sustainable Food Technology, 2(5), 1409–1427. https://doi.org/10.1039/d4fb00129j

Wegner, M., Kokoszyński, D., & Piwczyński, D. (2026). Quality parameters of table eggs depending on genotype and age in selected laying hens. Animal Science Papers and Reports. https://doi.org/10.2478/aspr-2026-0008

Wilson, R. J. (2023). The application of capability indices in the validation of ELISA methodology. Bioanalysis, 15(18). https://doi.org/10.4155/bio-2023-0065

Wongnen, C., Panpipat, W., Saelee, N., Rawdkuen, S., Grossmann, L., & Chaijan, M. (2023). A novel approach for the production of mildly salted duck egg using ozonized brine salting. Foods, 12(11), Article 2261. https://doi.org/10.3390/foods12112261

Wu, C., Xia, N., & Wang, W. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato. Horticulturae, 11(8), Article 986. https://doi.org/10.3390/horticulturae11080986

Yang, J., Yamamoto, S., Morioka, K., Hemmi, A., Kayanne, H., & Nakajima, H. (2025). Proof-of-concept study of a CD-type microfluidic titration system with an ISFET sensor for microlitre-scale analysis. Microchimica Acta. https://doi.org/10.1007/s00604-025-07574-3

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. Poultry Science, 101(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

Zhang, Y., Wen, Z., Wei, T., Wu, N., Yao, Y., Zhao, Y., & Tu, Y. (2026). Eggshell membrane: Composition, extraction, functional properties, and high-value applications in functional foods and nutraceuticals. Comprehensive Reviews in Food Science and Food Safety. https://doi.org/10.1111/1541-4337.70485

Zhang, Z., Zhang, H., Song, S., Huang, X., Wang, C., & Wang, J. (2023). Backward-sort for time series in Apache IoTDB. In Proceedings of the 39th IEEE International Conference on Data Engineering (ICDE 2023) (pp. 3196–3208). IEEE. https://doi.org/10.1109/icde55515.2023.00245


**OTHER SUPPORTING & FOUNDATIONAL STUDIES (PRE-2021)**

Ajayan, N., Shahanamol, K. P., Arun, A. U., & Soman, S. (2020). Quantitative variation in calcium carbonate content in shell of different chicken and duck varieties. Advances in Zoology and Botany, 8(1), 1–5. https://doi.org/10.13189/azb.2020.080101

Bland, J. M., & Altman, D. G. (1986). Statistical methods for assessing agreement between two methods of clinical measurement. The Lancet, 327(8476), 307–310. https://doi.org/10.1016/S0140-6736(86)90837-8

Chang, K. C. S., McGinn, J. M., Weinert, E., Jr., Miller, S. A., Ikeda, D. M., & DuPonte, M. W. (2013). Natural farming: Water-soluble calcium (Sustainable Agriculture SA-10). College of Tropical Agriculture and Human Resources, University of Hawai‘i at Mānoa.

Kaewmanee, T., Benjakul, S., & Visessanguan, W. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of duck egg. Journal of the Science of Food and Agriculture, 89(4), 625–633. https://doi.org/10.1002/jsfa.3492

Linnet, K. (1999). Necessary sample size for method comparison studies based on regression analysis. Clinical Chemistry, 45(6), 882–894. https://doi.org/10.1093/clinchem/45.6.882

Wellman-Labadie, O., Lemaire, S., Mann, K., Picman, J., & Hincke, M. T. (2010). Antimicrobial activity of lipophilic avian eggshell surface extracts. Journal of Agricultural and Food Chemistry, 58(18), 10156–10161. https://doi.org/10.1021/jf101954g

Wellman-Labadie, O., Picman, J., & Hincke, M. T. (2008). Antimicrobial activity of the Anseriform outer eggshell and cuticle. Comparative Biochemistry and Physiology Part B: Biochemistry and Molecular Biology, 149(4), 640–649. https://doi.org/10.1016/j.cbpb.2008.01.001


