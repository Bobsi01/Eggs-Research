**CHAPTER 1**

**1. INTRODUCTION**

**1.1 Background of the Study**


Computing technology now underpins the ordinary functioning of Philippine society. As of October 2025, 98.0 million Filipinos used the internet, equivalent to 83.8 percent of the population, while mobile connections numbered 137 million, or 117 percent of the population (Kemp, 2025). The computer is also no longer confined to clerical and communication work. Through low-cost microcontrollers and networked sensors, it now observes and regulates physical processes directly. It measures conditions, records them, and acts on them without continuous human supervision.


Agriculture has recently absorbed this shift. Mansoor et al. (2025) report that sensor networks combined with Internet of Things (IoT) platforms now permit remote monitoring, data analysis, and automated control across farming operations, and Miller et al. (2025) document the rapid growth of such systems in precision agriculture. Low-cost microcontroller and ESP32 systems have also been used for rural agriculture, water quality, and bio-organic waste processing (Bogdan et al., 2023; Mastul et al., 2023; Song et al., 2023; Kalamaras et al., 2024; Chaibi et al., 2026). Three fields of computing carry this capability into practice: embedded and IoT development, web development, and mobile development. This study brings the three together.


This capability has rarely been applied to the preparation of agricultural inputs. Acid soils make up about half of the country's upland soils (Asio et al., 2009, citing a 1993 estimate). Soil acidity inhibits root growth and restricts the uptake of nutrients such as calcium (Ur Rahman et al., 2024; Jing et al., 2024). At the same time, the country discards a large amount of calcium in the form of eggshells. Philippine chicken egg production reached 847.78 thousand metric tons in 2025 (Philippine Statistics Authority [PSA], 2026), and the shells from those eggs would contain roughly 30 to 40 thousand metric tons of elemental calcium. Food-service establishments generate only a part of that total, and that part has not been measured. Recovering this material could reduce waste and add a local calcium source in a country where farmers have faced sharp swings in fertilizer prices (Briones et al., 2024).


Eggshell calcium can be made available to plants by dissolving the insoluble calcium carbonate in commercial vinegar, which produces water-soluble calcium acetate (Chang et al., 2013; Silva et al., 2026). Evidence that calcium applied to crops prevents disorders is mixed. Foliar calcium salts reduced blossom-end rot in some tomato trials (Haleema et al., 2024; Muche et al., 2025), but none of the preparations tested by Karlsons et al. (2023) raised fruit calcium, prevented blossom-end rot, or increased yield. Wu et al. (2025) reported better tomato yield and quality from foliar calcium chloride. İkiz et al. (2024) reported promising results against tipburn in a red indoor lettuce cultivar but negative results in a green one.


Eggshell-derived products have also been associated with less blossom-end rot, but these were a calcium nitrate made with nitric acid (Bhargaw et al., 2024) and eggshell powder and extract treatments (Laborte & Hitalia, 2025). The Laborte and Hitalia extract was made with brown rice vinegar, so it is the closest available crop evidence, although its calcium concentration was not controlled in the way proposed here. Calcium acetate from the present process has not been tested on a crop, and no reviewed study compares leaf and soil application of it.


Before such a product can be tested or used responsibly, its strength must be known, and this is where current practice fails. Current practice relies on watching for the bubbling to stop. The pH, the completeness of the reaction, and the final calcium concentration all remain unknown. A preparation whose strength is unknown cannot be dosed safely or reliably.


This measurement problem can be addressed by soft sensing, which means calculating a quantity that is hard to measure from signals that are easy to measure (Tomažič, 2023; González-Herbón et al., 2025). The reaction between eggshell and vinegar releases carbon dioxide, so the vessel becomes lighter as the calcium dissolves. In bench-scale thermal decomposition of calcium carbonate, De Lannoye et al. (2024) confirmed close agreement between online mass-loss rates and direct carbon dioxide measurements. By recording mass loss and pH at fixed intervals, the system can estimate the dissolved calcium without expensive gas sensors. The error of that estimate will be measured in this study.


In response, this study proposes Eggsfert, a barangay-scale IoT reactor that monitors the extraction of liquid calcium fertilizer from waste eggshells and is designed to estimate its calcium concentration. In the version evaluated here, the operator crushes, charges, mixes, and drains by hand. Automatic control of these steps is future work. An ESP32-S3 microcontroller reads a load cell, a pH probe, and a temperature sensor, shows the readings on a screen attached to the reactor, and sends them over a secure connection to a Python and FastAPI server.


The software is partly complete. The current version records and filters the readings, estimates the rate of mass loss, applies the temperature limit, and tracks the stage of each batch. It only monitors, and automatic actuation is disabled. The *remaining software work* (called Phase 2 in the companion studies) covers the evaporation correction, the live calcium estimate, and the completion-time forecast. It is scheduled to finish before the validation batches begin.


Results reach users in three ways: the on-device screen, a web dashboard for administrators and laboratory staff, and a planned mobile application for officers and gardeners. Printed bottle labels and laminated dosing cards serve growers without a compatible smartphone. By replacing unverifiable judgment with measurement, the project aims to turn commercial waste into an agricultural input of stated strength, in support of Sustainable Development Goal 12: Responsible Consumption and Production.


**1.2 Statement of the Problem or Opportunity**


**1.2.1 An abundant source of agricultural calcium is discarded while Philippine soils remain calcium-limited.**

Philippine chicken egg production of 847.78 thousand metric tons in 2025 (PSA, 2026) implies roughly 76 to 102 thousand metric tons of eggshell, because the shell is 9 to 12 percent of egg weight (Saraliev et al., 2025). From 2025 onward the official total also counts gamefowl eggs used for hatching, so the food-egg share is somewhat smaller. Duck eggs add a smaller stream of 12.5 thousand metric tons in the first quarter of 2025 (PSA, 2025). Chicken eggshell is mostly calcium carbonate, with reported values of about 94 percent (Kalaycı et al., 2025) to 97 to 98.5 percent (Putri et al., 2025).

Republic Act No. 9003 (2001) requires local governments to divert waste from disposal through reuse, recycling, and composting. Eggshell residues are nevertheless generally landfilled or incinerated worldwide (Sainz-Hernández et al., 2026), and no Philippine recovery figure for eggshell was found. A calcium resource is therefore largely unused in a country where about half of the upland soils are acidic and hold less plant-available calcium (Asio et al., 2009; Jing et al., 2024; Ur Rahman et al., 2024).


**1.2.2 The calcium concentration of the finished fertilizer is unknown, so it cannot be dosed responsibly.**

Because no instrument monitors the extraction, the strength of the resulting solution is never established. Published dilutions for eggshell calcium preparations consequently differ, for example one part in one hundred (Laborte & Hitalia, 2025) against one part in one thousand (Chang et al., 2013), and a preparer has no basis for choosing between them. Where acetic acid is not fully consumed, the solution remains acidic and risks injuring the crop. This is the central problem of the study: a preparation whose strength cannot be stated cannot be applied safely or consistently.


**1.2.3 The endpoint of the extraction is determined visually and cannot be verified.**

The prevailing protocol tells the preparer to check for bubbles, and to add shells and wait one to two more days whenever bubbling persists (Chang et al., 2013). Laboratory studies also rely on the eye. Strelec et al. (2023) inspected the vessel every fifteen minutes, and Silva et al. (2026) defined completion as the point at which the eggshell pieces had visibly dissolved. A visual check depends on the attention and experience of the person, cannot be audited afterward, and gives no evidence that the reaction was complete.


**1.2.4 Extraction is slow and labor-intensive, requiring sustained human attendance.**

Every stage of the conventional process is done by hand. Shells are crushed, vinegar is measured and poured, the vessel is inspected repeatedly over a standing period of seven to ten days or longer, and the finished liquid is strained (Chang et al., 2013). Even in a laboratory with continuous stirring, complete dissolution at room temperature took about twenty-nine hours, using about 40 percent less shell than the acid could dissolve (Silva et al., 2026). This labor discourages consistent production at community scale.


**1.2.5 Barangay operators lack a direct on-device monitoring screen and community gardeners have no notification.**

Where water-soluble calcium is produced at the barangay level, agricultural officers cannot observe a reaction in progress, compare yields across batches, or account for raw materials against output. They therefore cannot report waste diversion or productivity to the local government. Community gardeners in programs such as Gulayan sa Barangay cannot know when a batch is ready, how strong it is, or how to dilute it, and must rely on informal notice or a visit to the production site.


**1.3 Statement of Objectives**


**1.3.1 General Objective**

The general objective of this study is to develop Eggsfert, a barangay-scale IoT reactor that monitors the extraction of water-soluble calcium fertilizer from waste eggshell and acetic acid and is designed to estimate the calcium concentration of every batch by soft sensing. The accuracy of that estimate is tested against laboratory titration, so that community gardens and agricultural officers can receive a calcium input of stated strength. Automatic control of crushing, dosing, mixing, and draining is future work.


**1.3.2 Specific Objectives**


Specifically, the study aims to accomplish the following:


1. To gather waste eggshell and acetic acid as physical inputs, process them in a tabletop reactor governed by an ESP32-S3 microcontroller with a load cell, a pH probe, and a temperature sensor, and produce a continuous, timestamped record of the reaction. The target is a settled mass resolution of 0.5 grams or better, checked against temperature drift and a 30-hour creep test, with uninterrupted logging over a full batch;

2. To gather the mass-loss and pH readings from the reactor, process them through a soft-sensor model that corrects for evaporation and converts carbon dioxide loss into calcium, and produce a live estimate of calcium concentration in grams per liter. The live estimate is planned and is not connected yet;

3. To gather the noisy raw readings, process them through a Kalman filter that estimates the rate of mass loss and its uncertainty and through a planned kinetic model, and produce a monitoring decision on whether the reaction has ended and an advance forecast of the completion time from 2 h onward. The target is a mean absolute percentage error of no more than 15 percent in the forecast total time at the 6 h checkpoint, averaged over the batches planned to run to completion. It is not a limit for each batch;

4. To gather paired measurements from thirty planned validation batches at five concentration levels, process them through triplicate EDTA titration with the Patton-Reeder indicator (CAS 3737-95-9) as the reference method, and produce an accuracy statement for the soft sensor. The targets are a mean absolute percentage error (MAPE) of no more than 10 percent and 95% Bland-Altman limits of agreement within ±15 percent (±1.91 g Ca/L at 12.76 g Ca/L). The estimate is also compared with a recipe-only estimate. The result is reported as met, not met, or inconclusive, and the estimate is not used for dosing unless the targets are met;

5. To gather five matched pairs of batches, one prepared by an adapted manual method and one by Eggsfert from the same lot, process them through identical titration, cycle timing, and labor logging, and produce a pilot comparison of cycle time, active labor (hours per batch), calcium concentration, recovered calcium mass, and batch-to-batch variance. The variances are compared by the Pitman-Morgan test for paired data (proposed, for statistician approval) with descriptive measures of spread;

6. To gather batch records from the system database, process them through a Python and FastAPI server, and produce an on-device screen for local operation, a web dashboard for administrators and laboratory staff, and a cross-platform mobile application that serves officers as a remote monitoring tool and gardeners as a notification and dosing guide, supported by printed dosing cards;

7. To gather titrated fertilizer produced by Eggsfert, apply it in a four-week, 50-pot tomato seedling test (40 pots if the commercial spray is dropped) that compares leaf spraying with soil application at the same calcium amount per plant, alongside a water control and a commercial calcium leaf spray, process the measurements by blocked ANOVA with Tukey's test and by a blocked rank test, and produce evidence of leaf safety and early growth response, together with an openly licensed (CC BY 4.0) dataset of the reaction curves and titration values. Fruit yield, blossom-end rot, and value retention against commercial products are reserved for a future full-season trial.


**1.4 Scope, Delimitations, and Limitations**


**1.4.1 Scope**

The project covers the following deliverables, features, and functions:


1. Reactor. The study builds one tabletop reactor with a 5.0-liter food-grade polypropylene vessel and a 4.0-liter working volume. The vessel rests on a 5 kg load cell and is fitted with a pH probe, a temperature probe, a sediment filter, and a drain. The unit also carries a motor crusher, an agitator, a dosing pump, and a solenoid drain valve, but these stay locked in this version. The operator crushes, pours, mixes, and drains by hand. The shell and vinegar alone weigh about 4.2 kg, so all supported parts are weighed before assembly, and a 10 kg load cell is used instead if the total exceeds 4.5 kg.

2. Mass-loss tracking. Reaction progress is tracked by mass loss, because the carbon dioxide leaving the vessel can be weighed directly. Raw mass loss also includes evaporation, so blank runs with vinegar and no eggshell measure how fast the liquid evaporates under matched conditions. That evaporation is subtracted from the mass loss of each batch. Room temperature and humidity are logged by hand at the start, at each inspection, and at the end of every run, and the lid and vent opening are kept the same.

3. Soft-sensor model. The corrected mass loss is converted into an estimated calcium concentration and a forecast of the completion time. This part belongs to the remaining software work.

4. Filtering, monitoring, and storage. A median filter removes sudden spikes, and a Kalman filter estimates the rate of mass loss and its uncertainty. A seven-state monitor then tracks each batch from startup to recorded completion. Readings are stored on a memory card in the reactor and uploaded when the network is available, so a network outage does not stop monitoring.

5. Recipe settings for other shells. The software accepts the shell mass, carbonate fraction, acid strength, and volume as settings, so that other clean eggshells can be studied later. Only chicken eggshell is tested in this study.

6. Server and database. A Python and FastAPI server stores accounts, devices, batches, and sensor readings in a PostgreSQL database. Tables for concentration estimates, titration results, labels, collection points, and shell contributions are planned.

7. On-device screen and web dashboard. The reactor screen shows live readings and diagnostics. The web dashboard is used by administrators and laboratory staff for device setup, batch inspection, and checks of the calculations.

8. Mobile application and dosing guidance. A React Native application for Android is planned to deliver batch-ready alerts and to show the concentration of each batch, marked as estimated or titrated, with a dilution ratio. The current version is an early interface that is not yet connected to live data. Every dispensed container also carries a printed label, and laminated dosing cards show the batch number, concentration, and dilution.

9. Test program. The program consists of five commissioning runs, thirty validation batches with triplicate titration, five manual batches for the paired comparison, and the four-week tomato seedling test.

The working dilution of 1:500 is an untested practitioner figure. One 4.0-liter batch would make 2,000 L of ready-to-use spray (2,004 L exact) at about 25.5 mg Ca/L. This is 43 to 85 times weaker than the 1,083 to 2,167 mg Ca/L reported as effective for foliar calcium chloride on tomato (Wu et al., 2025), so no crop benefit is claimed for it. The fixed 1:500 recipe has no added safety margin and is used only with a titrated batch. For an estimated batch, the dose calculator adds a 15 percent safety margin (Equation 8 in Section 3.1.2).


**1.4.2 Delimitations**

The researchers set the following boundaries for the study:

1. Feedstock. Only waste chicken eggshell (*Gallus gallus domesticus*) from local food-service establishments, bakeries, and canteens is tested, together with cane vinegar. White and brown shells are treated the same, because the mineral in both is calcite and the brown color comes mainly from a pigment (H. Wang et al., 2023; Kalaycı et al., 2025). Design calculations assume eggs averaging 57.5 grams with a shell fraction of about 10.5 percent, consistent with the 56.77 to 66.20 gram range measured by Wegner et al. (2026), and a calcium carbonate content of 95 percent. The inner membrane is removed, or its share is measured and subtracted, and the shells are oven-dried before weighing.

2. Other shells. Clean quail and clean, unsalted duck eggshells are possible future feedstocks and are examined only on paper, in the Multi-Species Feasibility Cross-Examination. They would need their own composition, reaction, and titration tests first. Salted duck eggs (*itlog na maalat*), century eggs, *balut* shells, other uncharacterized shells, and non-eggshell materials such as bone, clam, or oyster shell are excluded.

3. Vinegar. Only clear, filtered Philippine cane vinegar (*Suka ng Tubo*) with a nominal 4.5 percent w/v acetic acid is used. Vinegar strength varies widely. Rahouma (2025) titrated thirteen commercial vinegars sold in Libya and found 1.14 to 5.74 percent by weight, including 5.14 percent in the one cane vinegar. Percent by weight and percent w/v must not be interchanged without the density. Every purchased lot is therefore assayed by sodium hydroxide titration and handled as shown in Table 1.1. Glacial, synthetic, or industrial acetic acid and cloudy, spiced, or flavored vinegars are excluded. A stronger acid appears in the Financial Feasibility study only as a cost scenario that is not adopted.

   **Table 1.1.** Handling of Each Vinegar Lot (Proposed)

   | Assayed acidity (w/v) | What is done |
   | --- | --- |
   | Above 4.5% | Diluted with clean water to 4.5% before charging, because stronger acid would lower the finished pH |
   | 4.5% | Used as it is |
   | From 4.0% to below 4.5% | Used at its own strength with less shell in proportion, which keeps the same acid excess (at 4.0%, 119.3 g of shell and at most 11.34 g Ca/L). Not used for the 100 percent validation level, the manual comparison, or the seedling-test batch |
   | Below 4.0% | Rejected |

   If no purchased lot reaches 4.5 percent, the adviser and chemist approve a weaker full-strength recipe before the settings are locked.

4. One 4.0-liter prototype. One reactor is built, calibrated, and tested. Industrial production, continuous flow, and multi-reactor use are outside the study. The six-unit cluster in the feasibility and cost studies is an illustration of scale and is not built. Barangay-scale figures are projections and not demonstrated output.

5. One crop at the seedling stage. The plant test covers leaf safety and early growth of tomato seedlings (*Solanum lycopersicum*) in 50 small pots for four weeks. It does not measure fruit yield, blossom-end rot, value retention, or field performance.


**1.4.3 Limitations**

The system and methods have the following limits:

1. The product is a calcium source and not a liming agent. Dissolving the shell in acid uses up the carbonate that gives limestone its ability to neutralize soil acidity. Acetate that soil microbes break down can have a small alkaline effect, which this study does not measure or claim.

2. The concentration is estimated and not directly measured. The accuracy claim extends only as far as the reported agreement with EDTA titration over the tested concentration range.

3. Mass loss cannot by itself separate carbon dioxide from evaporation, and some carbon dioxide stays dissolved in the liquid. Both are corrected from commissioning runs, but the corrections hold only under similar conditions. The error left after correction is expected to be the largest part of the soft-sensor error and is reported. Foam or vibration can also disturb single readings, so readings taken during motion are set aside and the rest are filtered.

4. The system needs continuous mains power. An external 500 VA uninterruptible power supply (UPS) gives about 2 to 4 hours of backup. The current version cannot resume a batch after a longer outage. Network outages are tolerated for about 68 hours of stored readings, but for only about 50 minutes if the memory card is missing.

5. The reactor is an academic prototype for controlled indoor use. It is not weatherproof, is not certified for unattended or industrial use, and has no regulatory approval for the commercial manufacture or sale of fertilizer.


**CHAPTER 2**

**REVIEW OF RELATED LITERATURE AND COMPARISON OF SYSTEMS**

This chapter presents the review of related literature and studies. The researchers conducted a structured desk review, not a registered systematic review, of peer-reviewed journal articles, conference proceedings, technical standards, and institutional datasets directly relevant to the research problem.


**2.1 Review of Related Literature**

This section covers the facts and theories on which Eggsfert depends: how eggshell calcium carbonate becomes plant-available calcium acetate, how the extent of that reaction can be measured by weight, how an unmeasured concentration can be estimated from measurable signals, and whether such products benefit crops. Most sources were published from 2021 to 2026. Statutes and older foundational works (e.g., U.S. Environmental Protection Agency [EPA], 1983; Bland & Altman, 1986) are listed separately.


**2.1.1 Foreign Literature**

Strelec et al. (2023) characterized the conversion of eggshell waste into calcium acetate using dilute acetic acid, establishing the quantitative basis for the reaction on which Eggsfert operates. Treating wet eggshell waste with 10 percent acetic acid at room temperature under stirring at 500 revolutions per minute for three hours produced 111.41 ± 2.13 grams of calcium acetate monohydrate per 100 grams of wet shell, a chemical yield of 79.16 ± 1.98 percent, at a conversion rate of 22.22 grams per liter-hour. The authors also recovered the eggshell membrane as a usable by-product. The authors judged completion by inspecting the vessel every fifteen minutes and took it at the three-hour mark, so even in a laboratory the endpoint was set by human observation and not by an instrument.

*Source: Eggshell-Waste-Derived Calcium Acetate, Calcium Hydrogen Phosphate and Corresponding Eggshell Membranes. Published in Applied Sciences, Volume 13, Issue 13, Article 7372, 2023.*

*URL: https://doi.org/10.3390/app13137372*

Silva et al. (2026) compared processing routes for calcium acetate from eggshell waste and confirmed that commercial vinegar with four to five percent acetic acid is enough to drive the conversion. Complete dissolution took approximately twenty-nine hours in an open system at room temperature with stirring at 1,000 revolutions per minute, approximately six and a half hours with a Soxhlet extractor at 90 degrees Celsius, and four and a half hours with a spherical condenser at 90 degrees Celsius. Completion was again defined as the point at which the eggshell pieces had visibly dissolved.

The authors used about 40 percent less shell than the acid could dissolve and stirred strongly. Eggsfert plans only about 15 percent spare acid and little or no stirring, so twenty-nine hours may be optimistic for an Eggsfert batch. Together with Strelec et al. (2023), this study shows that the reaction is feasible with household-grade acid and that its endpoint is still judged by eye.

*Source: Determination of the Processing Route for Obtaining Calcium Acetate from Eggshell Waste. Published in Sustainability, Volume 18, Issue 3, Article 1448, 2026.*

*URL: https://doi.org/10.3390/su18031448*

Menglieva et al. (2024) demonstrated the viability of substituting poultry-sector waste for quarried limestone in the manufacture of calcium acetate. Treating 50 grams of quail eggshells with a 10 percent acetic acid solution yielded 60.09 grams of calcium acetate monohydrate, a maximum chemical transformation yield of 76 percent, and X-ray diffraction supported the identification of the product as calcium acetate, with a crystallinity of 72.57 percent. Crystallinity is not a measure of purity. The study supports quail shell as a raw material for this salt; the calcium content of an Eggsfert batch still has to be measured by titration.

*Source: The Technology of Green Synthesis of Calcium Acetate from Quail Egg Shells. Published in BIO Web of Conferences, Volume 82, Article 04001, 2024.*

*URL: https://doi.org/10.1051/bioconf/20248204001*

Other bird species also produce calcite shells, but their shells differ. Gautron et al. (2021) reviewed eggshell formation and reported that thickness, pores, organic matrix, and minor minerals vary by species. Kalbarczyk et al. (2022) compared quail, hen, duck, and pigeon eggshells as calcium sources, and Zhang et al. (2022) found that the shells of laying ducks change with age. Salted duck eggs add another problem, since Mopera et al. (2021) measured 1.03 percent sodium chloride in salted Philippine mallard duck eggs. For these reasons, this study tests only chicken eggshell. Clean quail and duck shells are discussed in the Multi-Species Feasibility Cross-Examination.

*Supporting Sources:*

- *Gautron et al. (2021):* *BMC Molecular and Cell Biology*, 22(1), Article 11. https://doi.org/10.1186/s12860-021-00350-0
- *Kalbarczyk et al. (2022):* *Materials*, 15(3), Article 934. https://doi.org/10.3390/ma15030934
- *Mopera et al. (2021):* *Food Research*, 5(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025
- *Zhang et al. (2022):* *Poultry Science*, 101(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

Farasat Memar and Manteghian (2024) conducted a kinetic analysis of the acidification of calcium carbonate using acetic acid, examining the effect of temperature at 35, 45, and 50 degrees Celsius and of acid concentration from five to thirty percent by weight on the reaction rate. The reaction rate rose with both, but at thirty percent by weight the acid was entirely consumed and calcium acetate precipitated out of solution. The authors identified an optimum of 19.468 percent acetic acid by weight at 50 degrees Celsius. Eggsfert works far below these strengths, at 4.5 percent w/v and near room temperature, so the study is used only to show the direction of the temperature and acid effects and the risk of precipitation in concentrated acid.

*Source: Synthesis of Calcium Acetate Nanoparticles in the Reaction of Acetic Acid with Calcite. Published in Chemical Process Design, Volume 3, Issue 2, December 2024.*

*URL: https://cpd.usb.ac.ir/article_8752.html*

Bartels et al. (2024) established the quantitative relationship between evolved carbon dioxide and carbonate content, quantifying carbonate minerals down to parts-per-million levels by measuring the mass of carbon dioxide released during thermal decomposition using thermogravimetric analysis coupled to mass spectrometry. The principle the study validates is the one on which the Eggsfert soft sensor rests: because each mole of carbonate that reacts releases exactly one mole of carbon dioxide, the mass a vessel loses as that gas escapes is directly proportional to the quantity of carbonate consumed, and therefore to the quantity of calcium brought into solution. Although the study operates at high temperature rather than at bench-scale acid dissolution, the stoichiometric relationship it exploits is independent of the mechanism by which the carbonate is decomposed.

*Source: Parts-Per-Million Carbonate Mineral Quantification with Thermogravimetric Analysis–Mass Spectrometry. Published in Analytical Chemistry, Volume 96, Issue 11, 2024.*

*URL: https://doi.org/10.1021/acs.analchem.3c03936*

Schiemer et al. (2023) developed an adaptive soft sensor for the real-time monitoring of a chemical conjugation reaction, addressing the twin problems of high experimental noise and model uncertainty. The authors implemented an Extended Kalman Filter to fuse discrete sensor measurements with the continuous predictions of a kinetic model, updating the estimated reaction state at each step rather than relying on either source alone. The fused estimator reduced prediction error by up to 23 percent relative to the kinetic model used on its own, with an average improvement of 17.2 percent across the test set. The Eggsfert filter is simpler. It smooths the mass-loss signal and its rate without a kinetic model, so the same error reduction cannot be assumed.

*Source: An Adaptive Soft-Sensor for Advanced Real-Time Monitoring of an Antibody-Drug Conjugation Reaction. Published in Biotechnology and Bioengineering, Volume 120, Issue 7, pages 1914–1928, 2023.*

*URL: https://doi.org/10.1002/bit.28428*

Sainz-Hernández et al. (2026) reviewed the valorization of eggshell waste for sustainable agriculture, synthesizing its applications, recent nanotechnology advances, and its place within circular bioeconomy thinking. The review establishes that an estimated 8.5 to 9 million metric tons of eggshell waste are generated worldwide each year, that this residue is predominantly calcium carbonate in the calcite form, and that its conversion into plant-available calcium is a recognized route to agricultural value rather than a novel proposition. The review therefore situates Eggsfert within an established field and shows that the global supply of the raw material is large.

*Source: Eggshell Waste Valorization for Sustainable Agriculture: Applications, Nanotechnology Advances, and Circular Bioeconomy Perspectives. Published in Clean Technologies, Volume 8, Issue 3, Article 69, 2026.*

*URL: https://doi.org/10.3390/cleantechnol8030069*


**2.1.2 Local Literature**

Argonza et al. (2023) conducted a comparative study in the Philippines on the effect of eggshell tea, a liquid preparation produced by steeping eggshells in water, on *Capsicum annuum* or bell pepper. The researchers tested four mass-per-volume concentrations, namely 0 percent, 2 percent, 4.5 percent, and 7 percent, measuring plant height, leaf surface area, and growth rate. The 4.5 percent concentration produced the fastest and healthiest growth, whereas the 7 percent concentration caused over-fertilization expressed as leaf yellowing, damage, and curling. Eggshell tea made with water differs chemically from calcium acetate made with vinegar, so these percentages cannot be used as doses for Eggsfert. The study is a local caution that homemade eggshell preparations of unknown strength can injure crops when over-applied.

*Source: A Comparative Study on the Effects of Varying Concentrations of Eggshell Tea Fertilizer on Capsicum annum (Bell Pepper). Published in Sinaya: A Philippine Journal for Senior High School Teachers and Students, Volume 2, Issue 1, pages 173–199, 2023.*

*URL: https://doi.org/10.59588/3027-9283.1058*

Laborte and Hitalia (2025) conducted a field trial at the SEAIT Agricultural Research Center in Tupi, South Cotabato, from February to May 2025, comparing calcium sources and application methods on tomato using a four-by-two factorial arrangement in a Randomized Complete Block Design with three replications. Testing commercial calcium nitrate against the organic sources eggshell and snail shell, applied both as powder and as extract, the study found that blossom-end rot was less frequently observed on tomatoes treated with the organic calcium sources, with accompanying improvements in fruit firmness, total soluble solids, marketable fruit weight, and yield, and reported a return on investment of 330.16 percent for eggshell extract against 155.79 percent for the untreated control. These are the values in the paper's cost table and discussion, and they agree with the listed costs and net incomes; the abstract prints 323.97 percent instead.

The extract was prepared with brown rice vinegar and applied at one part in one hundred, 250 milliliters per plant. Its calcium concentration is not known here, so the mixing ratio alone does not give the calcium dose. It is the closest published crop evidence for an eggshell and vinegar preparation. It does not show that the much weaker Eggsfert working dilution would have the same effect. The authors also note the lack of local research on biological calcium sources for this disorder, which supports the research gap addressed here.

*Source: Effects of Various Calcium Sources and Application Methods on the Growth, Yield, and Fruit Quality of Tomato (Solanum lycopersicum L.). Published in International Journal of Biosciences, Volume 27, Issue 6, pages 251–272, December 2025.*

*URL: https://doi.org/10.12692/ijb/27.6.251-272*

Vasquez et al. (2024) evaluated eco-friendly soil neutralizers, specifically pulverized eggshells and clam shells, for correcting the acidity of rice field soils in Leyte, Philippines. Mixing the pulverized shell material with soil produced a significant adjustment of pH toward the neutral range, reaching a mean of 7.71 after seven days, close to the 7.84 of a commercial neutralizer. The study shows that ground shell can neutralize an acidic Philippine rice soil. It did not measure local eggshell supply or crop response. The study used solid shell to change soil pH, whereas Eggsfert dissolves the shell and supplies the calcium as a liquid.

*Source: Evaluating Eco-Friendly Soil Neutralizers: The Use of Pulverized Eggshells and Clam Shells in Enhancing Rice Field Soil Acidity. Published in EDUCATUM Journal of Science, Mathematics and Technology, Volume 11, Issue 1, pages 101–109, 2024.*

*URL: https://doi.org/10.37134/ejsmt.vol11.1.10.2024*


**2.2 Review of Related Studies**

This section reviews existing systems that share technical ground with Eggsfert. They fall into three groups: automated instruments that determine a chemical endpoint or concentration without human observation, which is the function Eggsfert contributes; automated reactors and dosing controllers that process a liquid medium under microcontroller supervision; and applications that translate a measured value into a dosing instruction for an end user.


**2.2.1 Foreign Studies**

**Title: Automated System for Performing pH-Based Titrations**

*Authors: Naga P. D. Boppana, Robyn A. Snow, Paul S. Simone, Gary L. Emmert, and Michael A. Brown*

**Reference:** Boppana, N. P. D., Snow, R. A., Simone, P. S., Emmert, G. L., & Brown, M. A. (2023). Automated system for performing pH-based titrations. *Instrumentation Science & Technology*, *51*(5), 574–590. https://doi.org/10.1080/10739149.2023.2180031

Description: This study developed a low-cost, open-source automatic titrator built from a Raspberry Pi single-board computer, a stepper-motor-driven syringe pump for titrant delivery, and a pH electrode, and validated it for potentiometric alkalinity titrations at a working water treatment plant, achieving analyte recoveries between 92 and 104 percent. The system replaces the operator's judgment of the endpoint with a computed determination from the logged pH curve, demonstrating that an inexpensive microcontroller platform can perform an analytical determination to a standard acceptable for operational use. Among the studies reviewed, this is the closest analogue to the measurement function of Eggsfert. The approaches differ. Boppana et al. add titrant and locate the endpoint of that titration, whereas Eggsfert observes a reaction, estimates the concentration of the product from mass loss, and then tests that estimate against titration.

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

Description: This study built an ESP32-based platform that integrates total dissolved solids, pH, water level, and temperature sensors to track nutrient solution quality in real time, and that automatically actuates water, phosphoric acid, and fertilizer pumps to correct imbalances, while also permitting manual dosing through a smartphone interface. The system successfully regulated nutrient concentration and pH without continuous human supervision. It shows that an ESP32 can both sense and control a liquid chemical medium. Eggsfert adds a calculated quantity, the calcium concentration, but only monitors in its first version. Automatic control is left for future work.

**App Name: Simple Fertilizer Calculator**

*Developer: Yeong Han Lau (bealc.com)*

**Reference:** Lau, Y. H. (n.d.). *Simple Fertilizer Calculator* [Mobile application]. Google Play Store. Retrieved November 28, 2026, from https://play.google.com/store/apps/details?id=com.bealc.fertilizercalculator

Description: Simple Fertilizer Calculator is a mobile application that computes the quantity of liquid fertilizer required in a stock tank to achieve a target concentration in parts per million, taking as input the target concentration, the tank volume, the injector ratio, and the nutrient analysis of the fertilizer. It is included here as the concept source for the dosing interface of the Eggsfert mobile application. The essential limitation it illustrates is that such a calculator can only be as accurate as the concentration the user enters, and for a home-prepared water-soluble calcium that figure is not known. Eggsfert is designed to supply that figure. Each batch is labeled with its estimated or titrated concentration, from which the application computes the dilution.


**2.2.2 Local Studies**

**Title: Development of an IoT-Based Intensive Aquaculture Monitoring System with Automatic Water Correction**

*Authors: Lean Karlo S. Tolentino, Celline P. De Pedro, Jatt D. Icamina, John Benjamin E. Navarro, Luigi James D. Salvacion, Gian Carlo D. Sobrevilla, Apolo A. Villanueva, Timothy M. Amado, Maria Victoria C. Padilla, Gilfred Allen M. Madrigal, and Lejan Alfred C. Enriquez*

**Reference:** Tolentino, L. K. S., De Pedro, C. P., Icamina, J. D., Navarro, J. B. E., Salvacion, L. J. D., Sobrevilla, G. C. D., Villanueva, A. A., Amado, T. M., Padilla, M. V. C., Madrigal, G. A. M., & Enriquez, L. A. C. (2021). Development of an IoT-based intensive aquaculture monitoring system with automatic water correction. *International Journal of Computing and Digital Systems*, *10*(1), 1355–1365. https://doi.org/10.12785/ijcds/1001120

Description: Developed by researchers at the Technological University of the Philippines, this system monitors six water quality parameters in Nile tilapia tanks using an Arduino Mega for acquisition and a Raspberry Pi for processing and transmission over LoRaWAN to a web application. When a reading falls outside its threshold the system automatically actuates a correcting device: a motor that dispenses sodium bicarbonate solution to raise pH, a solenoid-valve water pump for replacement, and a heater. The controlled setup achieved a 30.70 percent weekly fish growth rate against 20.76 percent in the conventional setup, with no fish kills. This is the closest Philippine analogue to Eggsfert: a sensor-triggered chemical dosing loop on a liquid medium, reported through a web interface. Eggsfert differs in that its dosing serves a chemical extraction rather than a corrective set point, and that it reports the concentration of the liquid it produces.

**Title: IoT-Based Monitoring and Automatic Fertilizer for Olmetie Lettuce Growth in Greenhouse Environments**

*Authors: Yuri Christian Santiago, Ericson Forbes, Ira Monica Sial, Hannah Shamira P. Santonil, Dhon Niño B. Canela, and Ronaldo C. Maaño*

**Reference:** Santiago, Y. C., Forbes, E., Sial, I. M., Santonil, H. S. P., Canela, D. N. B., & Maaño, R. C. (2025). IoT-based monitoring and automatic fertilizer for Olmetie lettuce growth in greenhouse environments. *IOP Conference Series: Earth and Environmental Science*, *1572*(1), Article 012020. https://doi.org/10.1088/1755-1315/1572/1/012020

Description: Researchers at the Manuel S. Enverga University Foundation built an IoT-based protective greenhouse cultivation system in Kopia-Sipag Farmers' Village, Lucban, Quezon, in which a microcontroller-driven sensor array tracks microclimate conditions including temperature, humidity, and soil moisture and automates liquid fertilizer sprinkling, with monitoring surfaced through cloud and mobile dashboards. Community participants gave an awareness score averaging 3.40 on a five-point scale and a score of 4.40 for their perception of greenhouse technology. The study shows that such a system can be built locally and that this community viewed it favorably. Eggsfert follows the same pattern of capturing sensor data, processing it, and showing it to users, and adds a check for the end of a chemical reaction.

**Title: Design and Architecture of BenguetFresh: An IoT-Enabled Data-Driven System for Sustainable Agriculture**

*Authors: Reygorio E. Palileng, Maria Vekka Katrina A. Ridon, and Thelma Domingo-Palaoag*

**Reference:** Palileng, R. E., Ridon, M. V. K. A., & Domingo-Palaoag, T. (2024). Design and architecture of BenguetFresh: An IoT-enabled data-driven system for sustainable agriculture. *Journal of Electrical Systems*, *20*(4s), 736–742. https://doi.org/10.52783/jes.2095

Description: BenguetFresh is a microcontroller-based precision agriculture platform developed for farmers in Benguet province, combining real-time environmental sensing with a data-driven decision support layer and designed with explicit reference to Philippine Good Agricultural Practices compliance. The study is significant for Eggsfert as a documented Philippine precedent that a locally developed, low-cost sensing platform can be designed for local agricultural use. Where BenguetFresh advises on field conditions, Eggsfert applies the same architectural pattern to the preparation of an agricultural input, and adds an estimate of product strength that will be tested against titration.

**Title: AgriSmart: IoT System-Based Weather Monitoring System for Smart Agriculture in Puerto Princesa, Palawan**

*Authors: Evanrose E. Abaa, Alyssa Mier Karleen P. Vidal, and Leonardo D. Valiente*

**Reference:** Abaa, E. E., Vidal, A. M. K. P., & Valiente, L. D. (2022). AgriSmart: IoT system-based weather monitoring system for smart agriculture in Puerto Princesa, Palawan. In *2022 IEEE 14th International Conference on Humanoid, Nanotechnology, Information Technology, Communication and Control, Environment, and Management (HNICEM)* (pp. 1–6). IEEE. https://doi.org/10.1109/HNICEM57413.2022.10109581

Description: AgriSmart was developed and deployed for farmers in Puerto Princesa City, Palawan, collecting temperature, humidity, light intensity, atmospheric pressure, wind speed, and soil moisture readings and presenting them both through a smartphone application and on an on-device display. Validation against forecast weather data returned low error rates, including 2.50 percent for temperature, 1.00 percent for soil moisture, and 0.07 percent for atmospheric pressure. The study is relevant to Eggsfert as a Philippine precedent for the dual-client pattern, in which the same sensor data is presented both to a remote mobile user and locally at the device. Both systems only monitor, but Eggsfert also estimates the state of a chemical reaction from its readings.


**2.3 Critical Synthesis of Related Literature and Studies**

The literature supports four points and leaves one clear gap.

First, calcium acetate has been made from chicken and quail eggshells with 10 percent acetic acid (Strelec et al., 2023; Menglieva et al., 2024) and from chicken eggshell with household-strength vinegar (Silva et al., 2026). The studies that state how they judged completion relied on the eye (Chang et al., 2013; Strelec et al., 2023; Silva et al., 2026).

Second, evidence for foliar calcium is mixed. Some trials reported less blossom-end rot, less tipburn in one of two cultivars, or better yield (Haleema et al., 2024; İkiz et al., 2024; Muche et al., 2025; Wu et al., 2025), and another reported no benefit (Karlsons et al., 2023). Eggshell-based results come from calcium nitrate (Bhargaw et al., 2024) and from eggshell powder and a vinegar-made extract used much stronger than planned here (Laborte & Hitalia, 2025). Homemade extracts of unknown strength can injure plants (Argonza et al., 2023).

Third, automated endpoints exist for laboratory titrations (Boppana et al., 2023; Shyichuk et al., 2025), carbonate can be measured by weight loss (Bartels et al., 2024), and a Kalman filter with a kinetic model has reduced estimation error in a noisy chemical process (Schiemer et al., 2023).

Fourth, low-cost microcontroller systems have been built for local and remote monitoring in the Philippines and abroad (Tolentino et al., 2021; Abaa et al., 2022; Palileng et al., 2024; Nur’Aden et al., 2025; Santiago et al., 2025).

The gap is that none of the systems reviewed estimates concentration from mass loss and then labels the product with its strength and a conservative dilution. Table 2.1 compares these studies with Eggsfert.

**Table 2.1.** Comparative Synthesis Matrix of Related Literature and Systems

| **Study** | **Domain / Feedstock** | **Sensing & Estimation Method** | **Platform & Transport** | **Reported Benchmark / Performance** | **Gap Addressed by Eggsfert** |
| --- | --- | --- | --- | --- | --- |
| Strelec et al. (2023); Silva et al. (2026) | Chicken eggshell in 4–10% acetic acid | Manual visual inspection (every 15 min / dissolution end) | Open stirred flask / Soxhlet / condenser | 79.16% yield (10%, 3 h); ~29 h open ambient at 1,000 rpm (4–5%) | Aims to replace the visual endpoint with mass-loss sensing and to estimate dissolved calcium during the reaction, which these studies did not report |
| Menglieva et al. (2024); Kalaycı et al. (2025) | Quail & multi-species avian shells | XRD crystallinity; thermogravimetric / compositional assay | Laboratory synthesis & characterization | 76% yield (72.57% crystallinity); ~94% chicken CaCO3 baseline | Tests chicken eggshell only; other shells need their own tests first |
| Bartels et al. (2024); Schiemer et al. (2023) | Carbonate mass loss; chemical conjugation | TGA-MS CO2 stoichiometry; Extended Kalman Filter soft sensor | Analytical lab instrument; bioprocess estimator | ppm carbonate sensitivity; up to 23% error reduction (17.2% avg) | Applies carbon dioxide mass loss and a Kalman filter to a low-cost load cell |
| Boppana et al. (2023); Shyichuk et al. (2025) | Alkalinity & Ca2+ complexometric titration | Automated pH electrode titrator; webcam calcein color detection | Raspberry Pi + stepper syringe; webcam | 92–104% recovery; 0.1 µmol Ca SD | Puts the sensors on the production reactor and uses EDTA titration as the reference |
| Nur’Aden et al. (2025); Abu Sneineh & Shabaneh (2023) | Organic liquid fertilizer; hydroponic nutrients | pH, TDS, temperature, water level | Microcontroller / ESP32-based closed loop | Shortened cycle; automated nutrient pH/TDS regulation | Adds mass-loss tracking and an estimated calcium concentration; monitors only |
| Tolentino et al. (2021); Abaa et al. (2022); Santiago et al. (2025) | Philippine aquaculture, weather, greenhouse lettuce | Multi-probe environmental sensing | Arduino/RPi LoRaWAN; ESP/MCU local + mobile | 30.70% vs 20.76% fish growth; 0.07–2.5% sensor error; mean awareness 3.40 on a five-point scale | Applies local and remote display to a chemical extraction, with offline storage and dosing guidance |
| Argonza et al. (2023); Laborte & Hitalia (2025) | Philippine bell pepper & tomato Ca trials | Comparative concentration & RCBD field trials | Manual steeping / organic extracts | 4.5% optimal vs 7% leaf damage; return on investment 330.16% for eggshell extract (control 155.79%), reduced blossom-end rot | Aims to reduce the risk of over-application by stating concentration with a 15% safety margin; leaf safety is tested in Objective 7 |


**CHAPTER 3**

**DESIGN AND METHODOLOGY**

This chapter explains what is built, how it works, and how it is tested. All tests described here are planned. The main text gives the method in plain steps, and Appendices A to E give the detailed rules needed in the laboratory. Rules marked *proposed* still need the approval of the adviser, chemist, statistician, or agriculture expert.


**3.1 Requirements Analysis**

Eggsfert dissolves waste eggshell (calcium carbonate) in vinegar (acetic acid) to produce liquid calcium fertilizer (calcium acetate). The system monitors the reaction, estimates the calcium concentration, and is checked by titration.

**3.1.1 Requirements Elicitation and Analysis Methodology**

The system requirements came from four sources:

1. **Literature review.** Each mole of carbon dioxide released corresponds to one mole of calcium dissolved. This is the basis of estimating calcium from mass loss.

2. **Workflow analysis.** Barangay sites and gardens may not have a computer nearby, so the reactor needs its own screen, and gardeners without a compatible smartphone need printed dosing cards.

3. **Stakeholder consultation.** Interviews and a survey are planned to define alerts, labels, and dilution guidance. They wait for the written endorsement of the Barangay 173 council.

4. **Laboratory reference method.** EDTA titration (U.S. Environmental Protection Agency [EPA], 1983, Method 215.2, modified in this study to use the Patton-Reeder indicator) sets the reference values and the accuracy target.


**3.1.2 Layered System Architecture and Behavioral Models**


**A. Four-Tier Layered Architecture**

Eggsfert has four layers, as shown in Figure 3.1.1:

1. **Physical layer.** This is the reactor with its sensors, controller, and screen.
    - *Vessel:* 5.0 L polypropylene, with a 4.0 L working volume and 20 percent free space for foam. A 15-degree conical base and an 80-mesh (177 micrometer) stainless-steel filter keep shell fragments out of the drain.
    - *Sensors:* a 5 kg load cell with a 24-bit converter for mass, a pH probe, and a waterproof temperature probe. A separate 16-bit converter for the pH probe is planned.
    - *Controllers:* two ESP32-S3 boards. The first reads the sensors, runs the calculations, and stores the data. The second runs the touchscreen and the network connection.
    - *Actuators:* crusher motor, agitator, dosing pump, and solenoid drain valve. All are locked in this version, and a manual valve is used for draining. In supervised tests, the crusher is limited to 60 s and the pump to 15 s per run.
    - *Signal protection:* the crusher stand is separated from the load cell, readings taken during motion are set aside, and valid readings pass through a five-reading median filter. Published work shows the need for filtering load-cell and sensor noise (Liu et al., 2022; Kok et al., 2024; Varma N et al., 2025). The electrical supply is also protected from motor and radio noise (Pawłowski et al., 2023; Fishta & Fiori, 2024).
    - *Load-cell checks:* the scale is zeroed and checked with a known mass at the start and end of every batch. Temperature drift and creep are measured before use (Dizdar et al., 2022; Zhuang et al., 2024).
    - *Storage:* one record per minute is kept on a memory card, following the data-logger approach of Ďud’ák et al. (2023). Control stays on the device, as in the general approach of Guo et al. (2024).

2. **Network layer.** The reactor sends its records over Wi-Fi through an encrypted HTTPS connection. A stored record is released only after the server confirms that it has been saved. Late records are placed in order by sequence and time (C. Wang et al., 2023; Zhang et al., 2023). A messaging protocol called MQTT (Tran et al., 2024) and sending records in groups (Demiroglou et al., 2023, describe a related design for unstable links) are possible later improvements.

3. **Cloud application layer.** A Python and FastAPI server manages accounts, devices, batches, and notifications, and stores data in PostgreSQL.

4. **User-facing layer.** Administrators and laboratory staff use the web dashboard. Officers and gardeners will use the planned mobile application or the printed labels and dosing cards.


![Four-layer architecture of Eggsfert](figures/layered_architecture.svg)

**Figure 3.1.1.** Four-Layer System Architecture


**B. System Actor Specifications**

Figure 3.1.2 shows what each actor does with the system.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 14, "rankSpacing": 70, "padding": 14, "wrappingWidth": 290, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart LR
    OFF["<b>Barangay officer<br/>or site operator</b>"]:::ext
    ADM["<b>Administrator or<br/>laboratory analyst</b>"]:::ext
    GAR["<b>Community<br/>gardener</b>"]:::ext
    subgraph SYS["Eggsfert System"]
        direction TB
        U1(["Load and configure a batch"]):::main
        U2(["Watch the reactor screen"]):::main
        U3(["Calibrate, or stop in an emergency"]):::main
        U4(["Label the containers"]):::main
        U5(["Register devices"]):::main
        U6(["Enter titration results"]):::main
        U7(["Review the accuracy report"]):::main
        U8(["Receive a batch-ready notice"]):::main
        U9(["View the label and dilution guide"]):::main
        U10(["Filter readings and track the batch"]):::main
        U11(["Update the screen"]):::main
        U12(["Store data during a network outage"]):::main
    end
    RC["<b>Reactor<br/>controller</b>"]:::store
    OFF --- U1 & U2 & U3 & U4
    ADM --- U5 & U6 & U7
    GAR --- U8 & U9
    U10 & U11 & U12 --- RC
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.1.2.** Use Case Diagram

- **Barangay Agricultural Officer or Site Operator:** loads and configures batches, watches the reactor screen, performs calibration and emergency stops, and labels the containers.
- **System Administrator or Laboratory Analyst:** registers devices, enters titration results, and reviews the accuracy report.
- **Community Gardener:** receives batch-ready notices and views the concentration label and dilution guide in the mobile application or on printed cards.
- **Reactor Controller:** filters the readings, tracks the stage of the batch, updates the screen, and stores data during network outages.


**C. Operational Activity Workflow and Governing Mathematical Equations**

A batch passes through the seven steps below. The equations needed to explain the method are given here. The supporting equations are in Appendix A with their original numbers.

Figure 3.1.3 shows the main idea. The vessel loses weight as carbon dioxide leaves, and the loss is converted into dissolved calcium. The amounts shown are calculated for a complete batch.

![How weight loss becomes a calcium estimate](figures/calcium_from_weight_loss.svg)

**Figure 3.1.3.** How Weight Loss Becomes a Calcium Estimate

1. **Prepare and load.** The shells are cleaned with boiling water, stripped of the inner membrane (Zhang et al., 2026), oven-dried, crushed, and weighed. The full recipe is 134.2 g of dry shell and 4.0 L of cane vinegar at 4.5% w/v. The operator pours and mixes by hand at the start, and the batch then stands without stirring.

   The reaction is:

   CaCO₃(s) + 2 CH₃COOH(aq) → Ca(CH₃COO)₂(aq) + H₂O(l) + CO₂(g)        (1a)

   The most calcium and carbon dioxide that a charge can give depends on whichever runs out first, the shell or the acid:

   n(B,0) = (m(s) · f) / M(CaCO₃),   n(A,0) = (c(a) · V(a)) / M(CH₃COOH),   ξ_max = min(n(B,0), n(A,0) / 2),   m(Ca,max) = M(Ca) · ξ_max,   m(CO₂,max) = M(CO₂) · ξ_max        (1b)

   Here m(s) is the dry shell mass (g), f is the calcium carbonate fraction of the shell, c(a) is the acid concentration (g/L), and V(a) is the vinegar volume (L). M is the molar mass: 100.086 g/mol for CaCO₃, 60.052 for CH₃COOH, 40.078 for Ca, and 44.009 for CO₂. n(B,0) and n(A,0) are the starting moles of carbonate and acid, and ξ_max is the most the reaction can proceed (mol).

   With 134.2 g of shell (f = 0.95) and 4.0 L of 45.0 g/L acid, the shell runs out first. The acid is 17.66 percent more than needed, so about 15 percent of it remains. A complete batch gives at most 51.06 g of calcium, or 12.76 g Ca/L, and releases about 56.06 g of carbon dioxide. Equation (1b) by itself gives 51.05 g. The cost studies use a slightly different rounding (51.0552 g), and 51.06 g is used throughout so that the papers agree.

2. **Measure.** The controller reads the mass, pH, and temperature, updates the screen every 2 s, and stores one record every 60 s. Readings taken during motion, or within the settling time after it, are not used.

3. **Correct for evaporation.** The mass loss L(t) is the starting mass minus the present mass. Part of it is evaporation, E(t), which is measured in blank runs that contain vinegar and no shell.

4. **Estimate calcium.** The corrected mass loss is converted into dissolved calcium:

   m(Ca)(t) = (M(Ca) / M(CO₂)) · [L(t) − E(t) + R] = 0.910677 · [L(t) − E(t) + R],   C(Ca)(t) = m(Ca)(t) / V(liq)(t),   V(liq)(t) = V(charge) − E(t) / 1000        (4)

   Here m(Ca) is the estimated dissolved calcium (g), C(Ca) is its concentration (g Ca/L), V(charge) is the volume of liquid put in the vessel (L), and V(liq) is the volume left after evaporation (L). L, E, and R are in grams.

   R is one combined correction for what the scale does not show, mainly the carbon dioxide still held in the liquid. It is measured in the commissioning runs, its value is to be determined, and it may even be negative. If R were left out, the dissolved carbon dioxide alone could break the 10 percent error target. The bracketed sum is kept between zero and the carbon dioxide that the charge can release. Only Equation (4) is used for calibration, display, and scoring.

5. **Filter the signal and forecast the finish.** A Kalman filter smooths the mass-loss readings and estimates the rate of loss and its uncertainty (Liu et al., 2024; Liu & McAuley, 2025). A kinetic model then fits how fast the remaining shell is dissolving, adjusts for temperature, and forecasts the completion time. The model follows published studies of carbonate dissolution in organic acids (Raiymbekov et al., 2024), but its constants must be fitted to our own batches. The forecast is part of the remaining software work.

6. **Decide when the batch is finished.** When the rate of loss and the change in pH both stay low, the monitor marks the batch as a candidate for completion, and the operator confirms it. Movement, missing data, or an unsafe reading places the batch on hold.

   Our calculations put the finished pH at about 5.2 to 5.5, but a real batch may finish at or below the 5.20 limit. Pure calcium acetate is near neutral (British Pharmacopoeia Commission, 2025), and the leftover acid lowers the pH of our product. Any batch, including one drained by hand, is released only when a calibrated probe reads at least 5.20, the liquid is below 45.0 °C, and the sensor readings are valid. If complete commissioning batches finish below 5.20, the chemist and adviser review the limit before validation starts.

   At or above 45.0 °C the system goes on safety hold until the liquid cools. This is a conservative project limit and not a published threshold. Evaporation of water and acetic acid increases with temperature (see Hsieh et al., 2026, on acetic acid solutions).

7. **Label and dilute.** The batch record is saved and a label is issued. For an estimated batch, the dose calculator adds a 15 percent safety margin and rounds down:

   V(dose) = floor((V(final) · (C(target) − C(water))) / (ΔV_res · (C(stock),upper − C(water)))) · ΔV_res,   V(water) = V(final) − V(dose)        (8)

   Here V(dose), V(water), and V(final) are the volumes of product, water, and finished spray (mL). ΔV_res is the smallest step of the measuring device (mL). C(target) is the calcium concentration wanted in the spray, C(water) is the calcium already in the water, and C(stock),upper is 1.15 times the estimated concentration Ĉ(Ca), all in g Ca/L. No dose is given if the result is zero or if C(target) is not between C(water) and C(stock),upper.

   No approved C(target) exists yet for any crop, so Equation (8) is used only to prepare research treatments until the seedling test and later trials support a target. The estimate is not used for dosing unless the accuracy targets in Section 3.2.1 are met. Even then, a fixed 15 percent margin does not remove all risk. If the MAPE were exactly 10 percent and the errors were normally distributed, about 14.9 percent of batches could still be stronger than the assumed upper value. Appendix A gives a worked example.


**3.1.3 Conceptual Framework (Input-Process-Output Model)**

The study follows an Input-Process-Output (IPO) model with a feedback loop, as shown in Figure 3.1.4 and described in Table 3.1.1. The conditions that must be met before each activity are in Table 3.7.2.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 34, "rankSpacing": 40, "padding": 14, "wrappingWidth": 260, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart LR
    IN("<b>INPUT</b><br/><br/><b>Knowledge</b><br/>Programming, chemistry,<br/>signal filtering, web and<br/>mobile development<br/><br/><b>Software</b><br/>Development tools, server,<br/>database, dashboard,<br/>mobile software<br/><br/><b>Hardware and materials</b><br/>Reactor parts, reagents,<br/>chicken eggshell,<br/>cane vinegar"):::ext
    PR("<b>PROCESS</b><br/><br/>1. System planning<br/><br/>2. Analysis and design<br/><br/>3. System building<br/><br/>4. Testing and validation"):::main
    OUT("<b>OUTPUT</b><br/><br/>Monitoring-only reactor<br/><br/>Server and<br/>web dashboard<br/><br/>Mobile application<br/><br/>Printed dosing cards<br/><br/>Open dataset"):::strong
    IN ==> PR ==> OUT
    OUT -. "Feedback:<br/>refine settings<br/>and interface" .-> PR
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.1.4.** Conceptual Framework

**Table 3.1.1.** Conceptual Framework Element Breakdown

| **Framework Stage** | **Component** | **Description** |
| --- | --- | --- |
| **Input** | **Knowledge Requirements** | Embedded programming, reaction chemistry, signal filtering, web services, databases, and web and mobile development. |
|  | **Software Requirements** | Development tools, server, database, dashboard, and mobile software listed in Table 3.4.2. |
|  | **Hardware and Physical Inputs** | Reactor parts and reagents listed in Table 3.4.1, waste chicken eggshells, and cane vinegar (4.5% w/v). |
| **Process** | **System Planning** | Hardware selection, sensor calibration, mass-loss setup, and testing of each shell and vinegar lot. |
|  | **Analysis and Design** | Data flow, flowchart, database, network, and hierarchy diagrams; soft-sensor equations (Equations 1 to 8); seedling-test design; and interface design. |
|  | **System Building** | Controller software, server, database, dashboard, on-device screen, and mobile application, including the remaining software work. |
|  | **Testing and Validation** | Sensor calibration, 30 validation batches with triplicate titration, five paired manual batches, four-week seedling test, and software evaluation. |
| **Output** | **System Deliverables** | One monitoring-only Eggsfert reactor, server and web dashboard, mobile application, printed dosing cards, and an open dataset (CC BY 4.0). |
| **Feedback** | **System Refinement Loop** | Filter and evaporation settings adjusted from commissioning runs, and interface changes from user testing. |


**3.1.4 Research Locale and Study Setting**

The study has two settings: the supervised bench where the one prototype is tested, and the barangay where it may later be installed.

Bench site. As proposed for adviser approval, all commissioning, validation, and manual comparison batches run on a supervised bench at the university or another site the adviser approves, with the actuators locked.

Deployment site. Barangay 173 (Bagumbong area), Zone 15, District 1, Caloocan City is the intended deployment site. It was selected for three reasons. It has an operating community garden, confirmed during a site visit and coordination with Kagawad Hon. Vergilio L. Magno on September 15, 2026. Its leaders have expressed verbal support for student-led projects. It also maintains its own digital administrative presence. Under Republic Act No. 9003 (2001), waste segregation and collection are done at the barangay level (Section 10), and every barangay or cluster must have a materials recovery facility (Section 32). The facility in Barangay 173 will be checked after endorsement. Installation comes after bench validation and has no date yet.

Beneficiaries. The mobile application, printed dilution guide, and published dataset are meant for agricultural officers and gardeners across North Caloocan. Barangay 176-A, Bagong Silang, is used in the Market and Financial Feasibility studies as a possible replication site because of its documented waste facilities: three materials recovery facilities and ninety-eight trained waste workers across Barangays 176-A to 176-F (WWF-Philippines, 2026). No data are collected there in this study.

Why one test site. Objectives 4 and 5 test the measuring system. Using several sites would change the shells, room conditions, and operators at the same time and add variation without adding information about accuracy. The study therefore makes no claim about differences between sites.

Garden records. A desk review of national and city records found no documented ongoing community garden in any North Caloocan barangay. The garden in Barangay 173 was confirmed only by the site visit. A count of its land area, active gardeners, crops, and fertilizer products and prices is planned after written endorsement and signed consent.

Permissions. Bench batches and a campus seedling test need no barangay endorsement. Any activity at Barangay 173 or with its people needs written council endorsement, and activities with participants also need ethics clearance and signed consent under Republic Act No. 10173 (2012). Installation or transfer of the unit also needs a Memorandum of Agreement. As of November 2026, only verbal support is in place. An expression of interest recorded in 2025 concerned a different project and is not treated as consent for this one.


**3.2 Requirements Documentation**

Six data-gathering procedures define what the system must do and how well it must perform. Each recorded requirement is traced to the objective it supports.

- **Data Collection.** Technical requirements come from published chemistry and instrumentation practice, operational requirements come from the people who will use the system, and accuracy requirements come from the laboratory reference method.

- **Internet and Literature Research.** Strelec et al. (2023) and Silva et al. (2026) supplied the reaction yields and times. Both judged completion by eye and analyzed the dried product (Strelec et al. reported about 22.5 percent calcium on a dry basis). Neither reported the calcium concentration of the liquid or estimated it during the reaction. That is the measurement gap this study addresses.

- **Expert and Stakeholder Interviews.** Short structured interviews are planned with four groups: barangay agricultural officers (3 to 5), community gardeners (10 to 15), university chemistry faculty (2), and bakery and canteen representatives (3 to 5). They cover reporting needs, notifications and label clarity, titration practice, and shell supply. They start after written Barangay 173 endorsement.

- **Direct Observation.** The five manual batches will be observed to record how visual endpoints are judged, how often the vessel is inspected, and how many labor hours are used.

- **Survey Questionnaire.** A questionnaire will be given to 30 to 50 purposively sampled gardeners and barangay agricultural personnel in Barangay 173 and nearby North Caloocan garden groups. It covers gardening practice, present use and cost of calcium inputs, knowledge of dilution ratios (which tests the problem in Section 1.2.2), and willingness to join a barangay collection and distribution scheme. Opinions use a four-point Likert scale. If fewer than 30 active gardeners in Barangay 173 consent, all who consent are surveyed and reported alongside the nearby respondents. The survey group is separate from the interview group and the user-acceptance panel.

- **Prototyping.** The software and hardware are improved in short cycles as they are built. The commissioning runs supply the real sensor noise, settling time, evaporation rate, and end-of-reaction limit.


**3.2.1 Evaluation Instrument**

The study uses four evaluation instruments: a software questionnaire, an accuracy test against titration, a completion-time forecast test, and a comparison with manual preparation.

**A. Software quality and user acceptance**

The questionnaire adapts the ISO/IEC 25010 product quality model (International Organization for Standardization, 2023). Two purposively selected panels answer it, as shown in Table 3.2.1.

**Table 3.2.1.** Respondent Panels and Characteristics Rated

| Panel | Characteristics rated |
| --- | --- |
| 5 information technology experts | Functional suitability, performance efficiency, reliability, security, maintainability, and flexibility |
| 15 end users (officers and gardeners) | Functional suitability and interaction capability |

Items use a four-point Likert scale. Means are read as Highly Acceptable (3.26 to 4.00), Acceptable (2.51 to 3.25), Slightly Acceptable (1.76 to 2.50), or Unacceptable (1.00 to 1.75). The mean of a characteristic is the average of all answered items under it, and the overall mean gives each characteristic equal weight. Blank answers are left out and counted.

The software passes when, in each panel, the overall mean and the mean of every characteristic are at least 2.51 before rounding. One item on overall satisfaction is reported separately and is not part of the pass rule. The weights and pass rule are proposed.

**B. Accuracy of the calcium estimate (Objective 4)**

This test asks how close the soft-sensor estimate is to the calcium found by titration. Thirty validation batches are made at five levels, with six batches per level. Shell and acid are scaled together, so every level keeps the same share of spare acid. Table 3.2.2 shows the levels.

**Table 3.2.2.** Levels of the Accuracy Test

| Level | Expected calcium if complete (g Ca/L) | Vinegar (4.5% w/v) in 4.0 L of charge | Batches completed | Batches stopped early |
| --- | --- | --- | --- | --- |
| 60% | 7.66 | 2.4 L | 4 | 2 |
| 70% | 8.93 | 2.8 L | 4 | 2 |
| 80% | 10.21 | 3.2 L | 4 | 2 |
| 90% | 11.49 | 3.6 L | 4 | 2 |
| 100% | 12.76 | 4.0 L | 6 | 0 |
| Total |  |  | 22 | 8 |

Eight batches are stopped early on purpose. A complete batch has a strength that can be calculated from the recipe alone, so only the stopped batches show whether the sensor adds information.

The steps are:

1. Finish the commissioning runs. Two blank runs and three runs with shell (proposed) measure evaporation, the correction R, and the end-of-reaction limit.
2. Lock the sensor settings, software version, and scoring rule in a dated record before the first validation batch.
3. Run the 30 batches in random order. The stopping times of the eight stopped batches are chosen in advance.
4. Take the accuracy sample when the batch is complete or stopped. Filter it at once, because calcium keeps dissolving while shell is present.
5. Record the soft-sensor estimate before the titration result is known.
6. Titrate the sample three times with EDTA at pH 12 or higher, using the Patton-Reeder indicator.
7. Subtract the calcium already in the water and vinegar, which is assayed once for the water source and for each vinegar lot.
8. Compare the estimate with the titrated value.

The accuracy criterion has two targets, both set in advance: a MAPE of 10 percent or lower, and 95% Bland-Altman limits of agreement within ±15 percent (Bland & Altman, 1986). The limits of agreement show the range that should contain about 95 percent of the differences between the two methods. Correlation is reported but is not treated as evidence of agreement.

The verdict (proposed) is decided in this order:

1. If more than 3 of the 30 batches are failed estimates, the criterion is **not met**.
2. Otherwise, if fewer than 27 usable pairs remain, the result is **inconclusive**. A usable pair has one valid estimate and one valid titration result.
3. Otherwise, the criterion is **met** only if both targets are met. If either is missed, it is **not met**.

There is one exception. The limits of agreement assume that the differences are roughly normal, and if the backup check in Appendix B gives a different verdict, the result is inconclusive.

Figure 3.2.1 shows the order of the decision without this exception.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 50, "rankSpacing": 40, "padding": 14, "wrappingWidth": 210, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    A("30 validation batches scored"):::main --> Q1{"More than 3<br/>failed estimates?"}:::ask
    Q1 -- "Yes" --> NO("<b>Not met</b>"):::stop
    Q1 -- "No" --> Q2{"Fewer than 27<br/>usable pairs?"}:::ask
    Q2 -- "Yes" --> INC("<b>Inconclusive</b>"):::plan
    Q2 -- "No" --> Q3{"MAPE 10% or lower, and<br/>limits of agreement<br/>within ±15%?"}:::ask
    Q3 -- "No" --> NO
    Q3 -- "Yes" --> YES("<b>Met</b>"):::strong
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.2.1.** Deciding the Accuracy Verdict (Proposed)

The soft sensor is also compared with a recipe-only estimate, which uses the assayed shell and acid and assumes a complete reaction. The sensor is called useful only if its MAPE is lower. This is reported separately from the two targets.

A batch lost to an outside fault, such as a power failure or a spill, is repeated once. A fault of the measuring system itself that leaves no valid estimate counts as a failed estimate and is not repeated. No batch is dropped because its error is large. Unless the criterion is met, the estimate is not used for dosing, and a changed model must be tested on new batches.

Thirty batches is a limit set by time and budget. It gives limits of agreement about twice as uncertain as 100 batches would. The 10 percent target is a project choice. For scale, Cho et al. (2023) reported an average relative error of 10.6 ± 8.0 percent when controlling calcium in a hydroponic solution with ion-selective electrodes. Appendix B gives the full scoring, titration, and statistical rules.

**Titration workload.** The study needs at least 142 sample titrations, as listed in Table 3.2.3, plus standards, blanks, spikes, other commissioning samples, and repeats. The EDTA solution is standardized on each day of use, and blanks and matrix spikes check each day's results.

**Table 3.2.3.** Minimum Number of Sample Titrations

| Purpose | Titrations |
| --- | --- |
| 30 validation batches, three each | 90 |
| Completion checks, one for each of 22 completed batches | 22 |
| Five manual batches, three each | 15 |
| Seedling-test batch, three | 3 |
| Seedling-test rechecks, three before each of four applications | 12 |
| Total | 142 |

**C. Completion-time forecast (Objective 3; proposed)**

This test asks how well the system predicts when a batch will finish. It uses the 22 batches planned to run to completion.

1. Record the forecast total time, counted from mixing, at 2, 6, and 12 h.
2. Read the actual finish from the raw weight log, corrected for evaporation, and not from the system's own finish signal. The reaction is complete when the loss rate stays below the locked limit for six readings in a row.
3. Have a person who has not seen the forecast confirm that time.
4. Take a second sample 2 h later, while the shell is still in the liquid, and titrate it once. If its calcium is higher than the first sample by more than the set limit, the reaction had not finished, and the batch has no valid finish time.

The target is a mean absolute percentage error of 15 percent or lower at the 6 h checkpoint. If more than 2 of the 22 batches cannot be scored, the target is not met. Appendix C gives the detailed rules.

**D. Comparison with manual preparation (Objective 5; pilot)**

This test compares Eggsfert with a manual method adapted from Chang et al. (2013). It estimates the differences in time, labor, and consistency, and helps plan a larger study.

Five shell and vinegar lots are each split into one manual batch and one automated batch, which gives five pairs. Both batches use the same cleaned, unroasted shell, the same cane vinegar, and the same recipe of 134.2 g of shell in 4.0 L. The result therefore describes our adapted method and not the published one.

1. Run the automated batch to completion. These five batches are named in advance from the 100 percent validation level.
2. Check the manual batch on day 7 and then once a day. It is finished at the first check with no visible bubbles, or on day 14 at the latest.
3. Titrate both batches in triplicate for calcium concentration.
4. Record the cycle time, active labor hours, and recovered calcium mass.
5. Compare the average difference within pairs, with a 95% confidence interval. Compare the variances with the Pitman-Morgan test (proposed, for statistician approval).

If either batch of a pair is lost, the pair is dropped and is not repeated for this comparison. Five pairs can show only a very large difference in variance, so a non-significant result does not mean that the variances are equal.

The recovered calcium mass of the automated batch uses a sample that is titrated only once. It is therefore less precise than the manual value, and this is stated with the result.

The labor log shows which assumption in the cost studies is realistic: the base case of 1.5 hours per batch or the itemized 2.17 to 2.75 hours. The effect on break-even is explained in the Cost-Benefit Analysis. Appendix D gives the detailed rules.


**3.2.2 Tomato Seedling Test Protocol and Open-Dataset Publication Plan (Objective 7)**

This four-week test asks two questions. Does the Eggsfert solution injure leaves? Does early growth differ when the same amount of calcium is given to the leaves or to the soil? It uses tomato seedlings (*Solanum lycopersicum* cv. Super Pope) at a campus nursery (proposed), or at Barangay 173 if written endorsement arrives in time.

**Expert review and permits.** A chemist reviews the recipe, titration method, and safety limits before the first batch that contains shell. An agriculture expert reviews the doses and injury scale before any plant is treated. Both consultations are planned, and the name, position, date, and advice of each expert will be recorded. Under the course requirements and the adviser's guidance, an outside permit is not a condition for this small, supervised test, and the liquid and plants are not sold or given away. This does not mean that no permit is legally needed. Presidential Decree No. 1144 (1977) covers the manufacture and use of unregistered fertilizer, and the team has not confirmed with the Fertilizer and Pesticide Authority (FPA) how it applies to small internal research. Public distribution requires FPA registration or a written exemption first.

**The research batch.** All Eggsfert treatments use one finished commissioning batch that has been titrated in triplicate, so this test does not depend on the soft sensor. The batch is kept sealed, cool, and dark, and is used for up to 45 days (proposed, for chemist approval). Its calcium and pH are measured again before every application, and the dose follows the latest result. The 30-day limit printed on bottled product is a separate, untested planning limit for users.

**Leaf-injury pre-test.** The pre-test finds the strongest spray that does not injure leaves.

1. Spray three spare seedlings once at each strength: 1:500, 1:100, 1:50, 1:20, and 1:10 (about 25, 126, 250, 608, and 1,160 mg Ca/L), and three with water.
2. Score them after 48 hours and after seven days. A strength passes when every plant scores 0 or 1.
3. Choose as the *test strength* the strongest one that passes together with every weaker strength.
4. If 1:500 fails, review the cause with the adviser and chemist, and pre-test a weaker dilution such as 1:1,000. If that also fails, the leaf-spray test does not start.

Figure 3.2.2 shows how the pre-test leads to the main test.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 40, "rankSpacing": 30, "padding": 14, "wrappingWidth": 290, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    B("One finished commissioning batch, titrated in triplicate"):::ext --> P("<b>Leaf-injury pre-test</b><br/>1:500, 1:100, 1:50, 1:20, 1:10, and water"):::main
    P --> Q{"Does 1:500<br/>pass?"}:::ask
    Q -- "No" --> R("Review the cause, then pre-test a weaker dilution"):::main
    R --> Q2{"Does it<br/>pass?"}:::ask
    Q2 -- "No" --> X("The leaf-spray test does not start"):::stop
    Q2 -- "Yes" --> T
    Q -- "Yes" --> T("<b>Choose the test strength</b><br/>The strongest one that passes, along with every weaker one"):::main
    T --> M("<b>Main test: 50 pots</b><br/>5 treatments in 10 blocks, four weekly applications, final measurements on day 28"):::strong
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.2.2.** From the Pre-Test to the Main Test

**Main test.** The design is a Randomized Complete Block Design with five treatments in 10 blocks, or 50 pots with one plant each. Each block holds one pot of every treatment. Table 3.2.4 lists the treatments.

**Table 3.2.4.** Treatments in the Seedling Test

| Treatment | On the leaves | On the soil |
| --- | --- | --- |
| T1, water control | Water | Water |
| T2, commercial calcium spray (NutriHydro CalBor Supreme) | Product at its labeled maintenance rate (2 mL/L) | Water |
| T3, Eggsfert at 1:500 | Eggsfert, about 25.5 mg Ca/L | Water |
| T4, Eggsfert at the test strength | Eggsfert | Water |
| T5, Eggsfert soil application | Water | Same volume and strength as T4 |

T4 and T5 therefore receive the same calcium per plant. If the label of the commercial spray does not allow use on seedlings, the adviser chooses another one or drops T2, which leaves 40 pots. If the test strength is 1:500, T3 becomes a second water control, because it would otherwise repeat T4. Table E.1 in Appendix E gives the design for every other outcome.

Figure 3.2.3 shows an example layout. The order of the pots in each block is only an illustration.

![Layout of the seedling test](figures/seedling_test_layout.svg)

**Figure 3.2.3.** Example Layout of the 50-Pot Seedling Test

**Procedure.**

1. Give all pots the same potting mix, basal 14-14-14 fertilizer, and target watered weight.
2. Apply the treatments four times, once a week, between 06:00 and 08:00, starting three days after transplanting. Cover the soil during leaf spraying.
3. Score leaf injury 48 hours after each application and on day 28. The scorer does not know the treatment. The scale is 0 (none), 1 (up to 5% of leaf area), 2 (above 5 to 25%), 3 (above 25 to 50%), and 4 (above 50%).
4. Measure plant height, stem diameter, and leaf count each week.
5. On day 28, measure shoot fresh and dry mass and the pH and electrical conductivity of the potting mix.

**Analysis (proposed).** The main comparison is T4 against T1 for leaf injury, using the highest score recorded for each plant and an exact Wilcoxon signed-rank test. The main growth measure is shoot dry mass on day 28, analyzed by ANOVA with treatment and block, followed by Tukey's test. If the ANOVA checks fail, the Friedman test is used, because it also keeps the blocks.

**Pass rule.** An Eggsfert leaf spray passes only if at least 8 of its plants are scored and none scores above 1. This is reported as "no injury above score 1 seen" in that number of plants. It is not proof of safety, because even 10 uninjured plants allow a true injury rate of up to about 26 percent. A non-significant result is reported as inconclusive and not as proof that two treatments are equal.

**Limits.** The test cannot separate injury caused by calcium from injury caused by leftover acetic acid. It does not show whether either route prevents blossom-end rot or raises yield. Those questions, and value retention against commercial products, need a full-season trial. The 60 percent value retention used in the cost studies remains an untested assumption until then.

**Open dataset.** After completion, the sensor records of the 30 batches, the blank evaporation curves, and the 90 validation titrations will be published without operator names under a CC BY 4.0 license, with a data dictionary, in a permanent public repository.

Appendix E gives the detailed rules.


**3.2.3 Research Ethics, Data Privacy (RA 10173), and Chemical/Biosafety Protocol**

**Participants and privacy.** Interviews, surveys, and user evaluations are voluntary. They need clearance from the university's research ethics review body (name and clearance number to be inserted once issued), written Barangay 173 council endorsement, and signed consent in English or Tagalog. Under Republic Act No. 10173 (2012), names are replaced with codes, and contact details are encrypted and stored apart from the answers. Raw records are kept only for the defense and are deleted or anonymized upon graduation. Participants may withdraw at any time without penalty.

**Shell handling.** Raw eggshells can carry *Salmonella* (Kulshreshtha et al., 2021). All shells are rinsed, cleaned with boiling water, air-dried, stripped of membrane, and oven-dried at 80 °C or lower. Handlers wear goggles, dust masks, nitrile gloves, and laboratory coats.

**No bleach.** Bleach is strictly prohibited in or near the reactor and vinegar area, because bleach and acetic acid produce toxic chlorine gas.

**Titration and waste.** Titrations use sodium hydroxide, so analysts wear goggles, gloves, and coats in a ventilated university laboratory. Waste is neutralized to pH 6 to 8 and disposed of through the university.

**Liquid that is not released.** Stopped, timed-out, blank, and failed batches follow the same disposal route (proposed). The liquid is removed by hand under supervision, below 45.0 °C, and kept in a closed, labeled container. The disposal record gives the batch number, reason, volume, pH before and after neutralizing, date, operator, and supervisor. This liquid is never bottled or applied to plants. The release checks do not apply to it, and it is not recorded as a finished product.

**Actuators.** Automatic actuation stays off. Any powered test of the crusher, pump, or valve is supervised and follows the conditions in Table 3.7.2.


**3.3 Design of Software, Systems, Product, and/or Processes**

This section presents the development method, the logo, and the process, data, and network designs of Eggsfert.

**3.3.1 Project Methodology**

The project uses the Agile (Scrum) method, as shown in Figure 3.3.1. Weekly sprints and daily check-ins let the team build, test, and adjust the hardware and software together.

![Agile Scrum cycle of the project](figures/scrum_cycle.svg)

**Figure 3.3.1.** Project Methodology: Agile (Scrum) Framework

**Project Phases:**

- **Requirements and Planning:** The team lists the needed work in the Product Backlog and schedules the riskiest parts first, such as a reliable mass signal. This phase covers hardware selection, sensor tests, material sourcing, and feedback from officers and gardeners.

- **Design:** The team prepares the diagrams, the software model, and the soft-sensor calculations, and defines when each task is done.

- **Development:** After proposal approval, the team integrates the controller software, server, on-device screen, and client applications. Daily check-ins keep the parts consistent with one another.

- **Testing:** Every sprint ends with a working increment that is demonstrated on the bench, not only compiled. Later sprints include the titration program, the paired comparison, and the seedling test.

- **Deployment:** The current increment is shown to the adviser, officers, and gardeners in a Sprint Review. Their comments go into the backlog.

- **Review/Maintenance:** The team adjusts the filter, calibration, and interface based on results. Filter and calibration settings are not changed between the settings lock and the end of the 30 validation batches. Later changes count as a new version.

Table 3.3.1 maps these phases onto the Input-Process-Output framework.

**Table 3.3.1.** Mapping of Scrum Phases to the Input-Process-Output Framework

| **IPO Framework Stage (3.1.3)** | **Corresponding Scrum Phase** | **Work Performed** |
| --- | --- | --- |
| **System Planning** | Product Backlog, Sprint Planning | Hardware selection, sensor tests, mass-loss setup, material sourcing |
| **Analysis and Design** | Sprint Backlog | Diagrams, software model, soft-sensor equations, seedling-test design |
| **System Building** | Sprint Execution, Daily Scrum | Controller software, server, web dashboard, on-device screen, mobile application |
| **Testing and Validation** | Product Increment | Titration of 30 batches, five paired manual batches (pilot), four-week seedling test |
| **Feedback: System Refinement Loop** | Sprint Review, Sprint Retrospective | Filter tuning, evaporation settings, interface changes |


Agile was chosen for reasons specific to this study. The Waterfall model needs fixed requirements before construction, but several settings here, such as the filter and the evaporation rate, can be known only by running the reaction. The Spiral model suits large projects with long planning periods. Prototyping is used within the Agile process, but by itself it gives no way to schedule and close out work. Scrum allows repeated improvement while keeping the fixed time periods and regular demonstrations that an undergraduate thesis needs.

**3.3.2 Logo Design**

Figure 3.3.2 presents the parts of the Eggsfert logo and where it is used.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 14, "rankSpacing": 50, "padding": 14, "wrappingWidth": 290, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart LR
    ROOT("<b>Eggsfert<br/>brand logo</b>"):::strong --> SYM("<b>Symbol</b>"):::main
    ROOT --> WMK("<b>Wordmark</b>"):::main
    ROOT --> USE("<b>Where it is used</b>"):::main
    SYM --> A1("Cracked brown eggshell: waste input"):::ext
    SYM --> A2("Three-leaf green sprout: plant growth"):::ext
    WMK --> B1("Flowing green 'eggsfert' lettering and leaves: liquid product"):::ext
    WMK --> B2("Brown and green palette with white and dark green outline"):::ext
    USE --> C1("Web dashboard"):::store
    USE --> C2("On-device screen"):::store
    USE --> C3("Mobile application and printed dosing cards (planned)"):::plan
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.3.2.** Eggsfert Logo Design

The symbol is a cracked brown eggshell from which a green plant sprouts. The eggshell stands for the waste that enters the system, the crack stands for the nutrient released by processing, and the three-leaf sprout stands for the growth the fertilizer is intended to support.

The wordmark presents the name "eggsfert" in a flowing green typeface with small floating leaves, which suggest a liquid product applied to plants. The brown and green colors come from eggshell and healthy leaves. The white and dark green outline keeps the logo readable on different backgrounds.

**3.3.3 System Process Design**

Data Flow Diagrams at the context, zero, and child levels show how data move through the software. System flowcharts show how the client application and the reactor controller behave.

**3.3.3.1 Data Flow Diagram: Context Diagram**

Figure 3.3.3.1 shows the whole system as one process that exchanges data with five external entities.

![Context diagram of the Eggsfert System](figures/context_diagram.svg)

**Figure 3.3.3.1.** Data Flow Diagram: Context Diagram


The Barangay Agricultural Officer supplies batch settings and receives live readings and reports. The Community Gardener registers and receives alerts, labels, and dilution ratios. The Reactor Unit is treated as external because it is a physical device. It sends readings and receives the batch recipe and operator commands. The Laboratory Analyst supplies titration values and receives the accuracy report. The System Administrator approves users, assigns roles, and receives the audit log.


**3.3.3.2 Data Flow Diagram: Level 0 Diagram**

Figure 3.3.3.2 breaks the system into seven processes and five data stores.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 16, "rankSpacing": 34, "padding": 14, "wrappingWidth": 135, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    RX["Reactor Unit"]:::ext -->|"Encrypted upload<br/>over HTTPS"| P2("<b>2.0</b> Receive and Store Readings"):::main
    P2 --> D2[("D2 Readings")]:::store --> P3("<b>3.0</b> Estimate Calcium Concentration"):::main
    P3 --> P4("<b>4.0</b> Check End of Reaction and Safety"):::main
    P4 --> P5("<b>5.0</b> Record Batch and Generate Label"):::main
    P4 --> D3[("D3 Batches")]:::store
    P5 --> D3
    LAB["Laboratory Analyst"]:::ext -->|"EDTA references"| D4[("D4 Titration References")]:::store
    D4 --> P5
    BAO["Barangay Agricultural Officer"]:::ext --> P1("<b>1.0</b> Manage User Access and Roles"):::main
    ADM["System Administrator"]:::ext --> P1
    P1 <--> D1[("D1 Users")]:::store
    D1 --> P6("<b>6.0</b> Notify Community Users"):::main
    P5 --> P6
    P6 --> D5[("D5 Notifications")]:::store
    P6 --> CG["Community Gardener"]:::ext
    D3 --> P7("<b>7.0</b> Generate Analytics and Reports"):::main
    D4 --> P7
    P7 --> BAO2["Barangay Agricultural Officer"]:::ext
    P7 --> LAB2["Laboratory Analyst"]:::ext
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.3.3.2.** Data Flow Diagram: Level 0 Diagram


The processes work as follows:

1. *Manage User Access and Roles* checks logins and separates the rights of administrators, officers, and gardeners.
2. *Receive and Store Readings* accepts the reactor records and confirms each one after it is saved.
3. *Estimate Calcium Concentration* turns the readings into an estimate and is broken down further in Figure 3.3.3.3.
4. *Check End of Reaction and Safety* applies the temperature and pH limits in Section 3.1.2 and marks a batch for operator review.
5. *Record Batch and Generate Label* closes the batch, adds titration values, and issues the label and dilution ratio.
6. *Notify Community Users* sends the batch-ready alert.
7. *Generate Analytics and Reports* prepares the dashboards and the accuracy report.

The five data stores hold user accounts, sensor readings, batch records, titration references, and sent notifications. Section 3.3.4 shows which tables already exist and which are planned.


**3.3.3.3 Data Flow Diagram: Child Diagram**

Figure 3.3.3.3 breaks down Process 3.0 and shows which steps already work and which are planned.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 34, "rankSpacing": 42, "padding": 14, "wrappingWidth": 210, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    RAW["Raw mass, pH, and temperature readings"]:::ext --> P31("<b>3.1</b> Set aside motion readings and apply median filter"):::main
    P31 --> P32("<b>3.2</b> Compute mass loss L(t)"):::main
    P32 --> P36("<b>3.6</b> Kalman filter: loss rate and uncertainty"):::main
    P32 --> P33("<b>3.3</b> Subtract evaporation E(t) (planned)"):::plan
    CAL[("Calibration and blank-run data")]:::store --> P33
    P33 --> P34("<b>3.4</b> Add correction R and compute reacted share (planned)"):::plan
    P34 --> P37("<b>3.7</b> Forecast completion time (planned)"):::plan
    P34 --> P35("<b>3.5</b> Estimate calcium concentration (planned)"):::plan
    P36 --> OUT["To Process 4.0"]:::ext
    P37 --> OUT
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.3.3.3.** Data Flow Diagram: Child Diagram of Process 3.0


Processes 3.1, 3.2, and 3.6 are implemented, although the automatic motion signal used in Process 3.1 is not yet connected. Processes 3.3, 3.4, 3.5, and 3.7 are part of the remaining software work. They use Equation (4) and the supporting equations in Appendix A.


**3.3.3.4 System Flowchart: Mobile and Client Application**

Figure 3.3.3.4 presents the planned workflow of the client application.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 16, "rankSpacing": 34, "padding": 14, "wrappingWidth": 130, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    START(["Launch client app"]):::strong --> REG{"Registered<br/>account?"}:::ask
    REG -- "No" --> SUBMIT("Submit registration request"):::main --> WAIT("Await admin approval"):::main --> LOGIN
    REG -- "Yes" --> LOGIN("Enter credentials"):::main --> AUTH{"Valid<br/>credentials?"}:::ask
    AUTH -- "No" --> ERR("Display error and retry"):::stop --> LOGIN
    AUTH -- "Yes" --> HOME("<b>Home dashboard</b> for the user's role"):::strong
    HOME --> F1("Live batch status"):::main & F2("Concentration label and dilution ratio (15% margin)"):::main & F3("Nearest barangay collection point"):::main & F4("Batch-ready alerts (or printed dosing card)"):::main & F5("Profile and contribution history"):::main
    F1 & F2 & F3 & F4 & F5 --> OUT(["Logout / end session"]):::strong
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.3.3.4.** System Flowchart: Client Application Workflow

A new user submits a registration request and waits for approval. A registered user logs in, and a wrong password returns an error and repeats the prompt. The home dashboard then offers five functions: live batch status with the forecast completion time, the concentration label and dilution ratio, the nearest collection point, batch-ready alerts, and the user's profile and contribution history. The current mobile application supports only login, organization listing, and batch counts. The five functions are planned.


**3.3.3.5 System Flowchart: IoT Reactor Control Process**

Figure 3.3.3.5 shows the seven states through which the controller tracks a batch. The controller only monitors, and all actuators are locked.

![States of the reactor monitor](figures/reactor_states.svg)

**Figure 3.3.3.5.** System Flowchart / State Machine: IoT Reactor Monitoring

The operator loads the shell, pours the 4.0 L of vinegar, mixes by hand, and starts the batch. The controller then moves to active monitoring, updates the screen every 2 s, and stores a record every 60 s.

When the loss rate and the change in pH stay low for at least 300 s, over at least six readings, the batch becomes a candidate for completion. The operator reviews and confirms it. Confirming completion does not release the liquid. Release needs the checks in Section 3.1.2.

A data gap, movement, invalid reading, or temperature of 45.0 °C or higher places the batch on safety hold. A hard fault stops the batch until the operator clears it. If the network fails, records stay on the memory card and are uploaded later.


**3.3.4 Database Design**

Figure 3.3.4 presents the main tables of the PostgreSQL database and their relationships. Tables and relationships with dashed lines are planned and do not exist yet.

![Entity relationship diagram](figures/entity_relationships.svg)

**Figure 3.3.4.** Database Design: Entity Relationship Diagram


- **Existing tables** store users, organizations and memberships, login sessions, devices and their credentials, sensor readings, batches, notifications, and audit records. Each reactor reading stores the device, batch, order number, time, mass, pH, temperature, and batch state. A repeated upload of the same record is not stored twice.
- **Planned tables and fields** must be added before use at the barangay. They cover the batch recipe and operator, concentration estimates, titration results (each of the three replicates), batch labels, collection points, and shell contributions.


**3.3.5 Network Design**

Figure 3.3.5 presents the network design, with one part at the site and one part in the cloud.

![Network design](figures/network_design.svg)

**Figure 3.3.5.** Network Design


At the site, the sensor controller reads the sensors and stores the records. It passes them through a wired link to the second controller, which shows them on the screen and uploads them over Wi-Fi. The reactor starts every connection itself, so no outside device can connect to it through the internet. An authenticated Bluetooth link can show readings nearby and send hold, acknowledge, and start commands.

In the cloud, the server checks user and device credentials, stores the records, and serves the web dashboard and mobile application. Monitoring runs on the reactor, so losing the connection delays the reports but does not stop the batch.


**3.4 Development and Testing**

**Development Phase Requirements**

1. Hardware Requirements: Table 3.4.1 lists the reactor parts, calibration standards, reagents, feedstock, and seedling-test materials in the research budget.

**Table 3.4.1.** Hardware Costings

| **Name / Description** | **Purpose in the Project** | **Price Range or Quotation (Amount Budgeted)** | **Source in the Philippines** |
| :--- | :--- | :--- | :--- |
| **Two ESP32-S3 controller boards and 4.0-inch touchscreen** | Read the sensors, run the calculations, store data, show the screen, and upload records. | 2 x ₱595.00 + ₱1,950.00 *(₱3,140.00)* | Shopee / Lazada, verified August 2026 |
| **Load cell (5 kg, single point)** | Measures the mass loss of the vessel. | ₱99–₱150 *(₱135.00)* | Makerlab PH |
| **Load-cell converter (HX711, 24-bit)** | Converts the load-cell signal into digital readings. | ₱55–₱80 *(₱70.00)* | Circuitrocks |
| **pH probe and board (PH-4502C with E201-BNC)** | Measures the pH of the reaction liquid. | ₱1,256–₱2,900 *(₱2,078.00)* | PowerMav / Erovoutika (DFRobot) |
| **pH converter (ADS1115, 16-bit) with voltage divider** | Gives a more precise pH reading. Wiring and driver are pending. | *(₱260.00)* | Makerlab PH / Circuitrocks |
| **Temperature probe (DS18B20, waterproof)** | Measures liquid temperature for the 45.0 °C limit and for temperature correction. | ₱105–₱200 *(₱155.00)* | Erovoutika |
| **Memory-card module and 8 GB card** | Stores batch records during network outages. | ₱230–₱300 *(₱265.00)* | Shopee / Circuitrocks |
| **Crusher motor (12 V, 40 RPM worm gear)** | Crushes eggshells. Locked in this version. | ₱405–₱505 *(₱455.00)* | Erovoutika |
| **Motor driver (L298N) and agitator** | Drive the crusher and agitator. Locked in this version. | *(₱79.00 + ₱750.00)* | Erovoutika / Makerlab PH |
| **Peristaltic pump (12 V, 19–100 mL/min)** | Doses vinegar. Locked in this version; vinegar is poured by hand. | ₱370–₱500 *(₱435.00)* | Makerlab PH |
| **Solenoid drain valve and manual ball valve** | The solenoid stays locked, and the manual valve is used for draining. | ₱350–₱427 for the solenoid *(₱390.00 + ₱240.00)* | Createk / Lazada |
| **Sediment filter (80-mesh stainless steel)** | Keeps shell fragments out of the drain. | *(₱240.00)* | Shopee / hardware stores |
| **Four-channel relay module and emergency stop** | Switch the 12 V actuators. The emergency stop is not yet installed. | ₱65–₱150 for the relay *(₱110.00 + ₱220.00)* | Circuitrocks |
| **Power supply (12 V 15 A) and regulators** | Supply the actuators, controllers, and sensors. | ₱450–₱600 for the supply *(₱525.00 + ₱239.00)* | Shopee / Plusivo |
| **Reaction vessel (5 L, food-grade polypropylene)** | Holds the shell and vinegar. | ₱100–₱200 *(₱185.00)* | ACE / True Value / Wilcon |
| **Silicone tubing and fittings** | Connect the pump, vessel, filter, and valve. | ₱150–₱400 *(₱275.00)* | Shopee |
| **Frame and enclosure** | Supports and protects the parts. | ₱300–₱920 *(₱920.00)* | Hardware stores / Divisoria acrylic shops |
| **Wiring, connectors, and terminal blocks** | Connect the electrical parts. | ₱400–₱800 *(₱780.00)* | Circuitrocks |
| **Fasteners and mounting hardware** | Secure the parts. | ₱200–₱400 *(₱300.00)* | Hardware stores |
| **Subtotal A1: Reactor hardware** |  | **₱12,246.00** |  |
| **Subtotal A2: Calibration standards** | Calibration weights (₱1,450.00), pH buffers and storage solution (₱592.00), and thermometer check (₱300.00). | **₱2,342.00** | DOST-ITDI / Chemline Scientific |
| **EDTA (disodium dihydrate, 50 g, reagent grade)** | Titrant for at least 142 sample titrations, plus standards, blanks, and spikes. | ₱400–₱1,400 *(₱900.00)* | Chemline Scientific / university stockroom |
| **Sodium hydroxide (500 g)** | Raises samples to pH 12 or higher. | *(₱530.00)* | Dalkem Corp. |
| **Patton-Reeder indicator (CAS 3737-95-9, 25 g)** | Shows the calcium endpoint at pH 12 or higher. It replaces Eriochrome Black T, which also responds to magnesium. | ₱600–₱1,200 *(₱900.00)* | Chemline Scientific |
| **Calcium carbonate (USP, 250 g)** | Standard for checking the strength of the EDTA. | ₱300–₱1,500 *(₱900.00)* | Dalkem Corp. |
| **Distilled water (20 L)** | Standards, dilution, rinsing, and blanks. | *(₱400.00)* | Refilling station / iMed Pharmacy |
| **Filter paper, funnel, vials, and Objective 5 supplies** | Sample filtering and storage. | *(₱1,320.00)* | Chemline / Shopee |
| **Burette, pipettes, and flasks** | Titration glassware, borrowed from the university. | No cash cost *(₱2,500.00 in kind; ₱6,000 if bought new)* | University Chemistry Laboratory |
| **Subtotal A3: Laboratory** | ₱4,950.00 cash and ₱2,500.00 in kind. | **₱7,450.00** |  |
| **Tomato seeds (Super Pope, 200 pieces)** | Pre-test, main test, and spares. | ₱69–₱200 *(₱150.00)* | Lazada PH |
| **Planting bags (50 pieces)** | Pots for the seedling test. | ₱105–₱200 *(₱175.00)* | Anilapack |
| **Potting mix (30 L)** | About 0.5 L per pot, plus 5 L for raising seedlings. | *(₱450.00)* | Greengarden.ph / campus soil |
| **NutriHydro CalBor Supreme (1 L)** | Commercial calcium spray for comparison. | *(₱1,080.00)*; the Cost-Benefit Analysis assumes ₱960.00/L | Own store, Lazada PH / Shopee PH |
| **Complete fertilizer (14-14-14, 500 g)** | Same basal feeding for all pots. | ₱200–₱350 *(₱265.00)* | Agricultural supply store |
| **Hand sprayer and pest control** | Leaf spraying and plant protection. | ₱230–₱500 *(₱350.00)* | Shopee / agricultural supply store |
| **Subtotal A4: Seedling test** |  | **₱2,470.00** |  |
| **Subtotal A5: Cane vinegar (9 x 19 L)** | 171 L for 35 automated and 5 manual batches at ₱618.48 per container, with an allowance for repeats and spillage. | **₱5,566.32** | Metro Manila food-service wholesale |
| **Subtotal A6: Software and cloud** | Free service levels. | **₱0.00** |  |
| **Subtotal A7: Contingency (10% of cash items)** | Includes ₱1,242.50 for the shell collection and drying kit. | **₱2,757.43** |  |
| **Total research cost** | Subtotal of ₱30,074.32 plus contingency. | **₱32,831.75 gross; ₱30,331.75 net cash** |  |

*Note: The research budget is separate from the cost of a deployed unit. Planned funding is ₱32,500.00, which leaves ₱2,168.25. It includes a ₱3,000.00 barangay counterpart that has only verbal support, and cash falls short by ₱831.75 if that share is not released. An optional outside calcium test by atomic absorption is not in the budget.*

*A deployed unit costs ₱14,588.00 (A1 plus A2) and assumes that the barangay already has a 500 VA UPS. Its yearly operating cost is ₱14,470.67 in economic terms and ₱11,073.17 in cash, with labor valued at the ₱755.00 daily minimum wage (Regional Tripartite Wages and Productivity Board – National Capital Region, 2026). The economic net present value is ₱19,424.19. This figure assumes that essentially all of the shell reacts (51.06 g of calcium per batch) and that all of the output is used, and it falls if either is not true. The barangay fiscal net present value is -₱56,879.56. The Financial Feasibility study governs all cost figures, and the Cost-Benefit Analysis covers other cases.*

2. Software Requirements: Table 3.4.2 lists the software used and its status.

**Table 3.4.2.** Software Stack

| **Software** | **Purpose in the Project** | **Version and Status** |
| --- | --- | --- |
| Visual Studio Code | Code editor | 1.90+ (in use) |
| Arduino CLI / Arduino IDE | Compiles and loads the controller software | CLI 1.5.1 / IDE 2.0+ (in use) |
| C++ and FreeRTOS | Controller software and task scheduling | C++17 (in use) |
| LVGL | On-device screen | 8.3+ (in use) |
| Python | Server, calculations, and statistical analysis | 3.12+ (in use) |
| FastAPI | Web service, login, and storage of readings | 0.115+ (in use) |
| PostgreSQL | Database | 17 (in use) |
| Redis and Celery | Background jobs and notifications | Redis 7 / Celery 5.5 (in use) |
| React, Vite, and TypeScript | Web dashboard | React 19 / Vite 8 / TypeScript 5.9 (in use) |
| NumPy, Pandas, and SciPy | Accuracy and plant-test statistics | 1.24+ / 2.0+ / 1.10+ (for analysis) |
| GitHub | Source control and dataset publication | Web-based (in use) |
| Figma | Interface design | Web-based (in use) |
| React Native and Expo | Mobile application | 0.88.1 / 58.0.26 (early interface; live data planned) |
| Android SDK | Android version of the mobile application | API level 24 minimum, 36 target (planned) |
| Push notifications and MQTT | Live alerts and a possible later upload method | Planned |


- **Testing Procedures**

The system goes through functional, non-functional, and user acceptance testing.


**1. Functional Testing**

- **Unit Testing**

**Objective:** To verify that each sensor, driver, and calculation works by itself.

**Testing Procedure:**

1. Run the automated software tests for the calculations on both the controller and the server.
2. Connect each hardware part individually under isolated bench power.
3. Compare each sensor with reference meters, weights, or buffers over three trials.

- **Integration Testing**

**Objective:** To verify that the reactor, server, database, screen, and dashboards work together.

**Testing Procedure:**

1. Assemble the prototype with the actuators locked.
2. Connect the reactor to Wi-Fi and authenticate it with the server.
3. Run a controlled test cycle and verify that:
   - readings and batch states update on the reactor screen every 2 s;
   - the 60 s records are saved in the database and appear on the web dashboard;
   - records stored during a network outage are uploaded after reconnection; and
   - planned mobile notifications and labels match the recorded batch.

- **Functional Feature Verification**

Table 3.5.1 lists the feature tests and their pass criteria.

**Table 3.5.1.** Functional Feature Verification Matrix

| Feature | Test Procedure | Expected Result |
| --- | --- | --- |
| Automatic crushing (powered test) | Run the crusher with dry shells under supervision after the powered-test conditions in Table 3.7.2 are met. | The crusher stops within its current limit and 60 s time limit, and mass readings pause during motion and settling. |
| Eggshell weight measurement | Place traceable weights on the load cell. | Settled resolution is 0.5 g or better, with drift within limits. |
| pH monitoring | Place the calibrated probe in pH 4.01 and 7.00 buffers and in the reaction liquid. | The screen reads within ±0.1 pH, and a reading below 5.20 blocks release. |
| Temperature monitoring | Place the probe in the vessel during a reaction. | The temperature is logged, and safety hold starts at 45.0 °C or higher. |
| Vinegar charging and pump limit | Pour 4.0 L by hand. Test the pump under supervision after the powered-test conditions are met. | The poured mass matches the scale, and the pump stops at 15 s. |
| Actuator safety | Check startup, emergency stop (after it is installed), and fault states. | All actuators start and stay off, and the emergency stop triggers a fault. |
| Reaction monitoring | Run one full batch from start to candidate review. | The seven-state monitor follows the batch without stopping early or opening the drain. |
| Data upload | Disconnect and reconnect the Wi-Fi during operation. | Stored records upload after reconnection without loss or duplicates. |
| Data storage and views | Compare a finished batch in the database, dashboard, and mobile application. | Batch number, readings, concentration, and dilution ratio match. |
| User login and roles | Test valid and invalid logins and each role. | Unauthorized actions are refused. |

**2. Non-Functional Testing**

- **Performance Testing**

**Objective:** To check the speed and resource use of the system under normal load.

**Testing Procedure:** Measure sensor delay, communication delay between the controllers, server response time, screen refresh, free memory, and notification delay over complete cycles.

- **Accuracy Testing**

**Objective:** To check sensor calibration and the agreement of the soft sensor with titration.

**Testing Procedure:**

- Calibrate the pH probe at pH 4.01 and 7.00, with a check at pH 10.00 (Beard et al., 2023; Fratz-Berilla et al., 2024). The electrode slope should be 85 to 105 percent of its ideal value.
- Calibrate the load cell from 0 to 5 kg and run a continuous 30-hour creep test. The budgeted weights total about 1.8 kg, so the upper range is covered with borrowed traceable weights or with water-filled containers weighed on a calibrated laboratory balance.
- Run the 30 validation batches and apply the targets and verdict in Section 3.2.1. Report the average bias, limits of agreement, MAPE, and root mean square error.

**3. User Acceptance Testing (UAT)**

**Objective:** To determine whether the reactor screen, client views, and printed labels are usable and acceptable to intended users.

**Testing Procedure:**

- Invite the two panels described in Section 3.2.1, with written consent under Republic Act No. 10173.
- Demonstrate the system and let the evaluators monitor a batch, check its status, and look up a dilution.
- Administer the questionnaire and score it by the rules in Section 3.2.1.


**3.5 Description of the Prototype**

Eggsfert has four parts built around one reactor, as shown in Figure 3.5.1.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 14, "rankSpacing": 50, "padding": 14, "wrappingWidth": 290, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart LR
    ROOT("<b>Eggsfert<br/>System</b>"):::strong --> RX("<b>Reactor unit</b>"):::main
    ROOT --> BE("<b>Server and database</b>"):::main
    ROOT --> WEB("<b>Web dashboard</b>"):::main
    ROOT --> MOB("<b>Mobile application and printed cards</b>"):::main
    RX --> RX1("Load cell, pH probe, temperature probe"):::store
    RX --> RX2("Filtering, batch monitoring, and safety limits (actuators locked)"):::store
    RX --> RX3("Memory card, touchscreen, and encrypted upload"):::store
    BE --> BE1("Accounts and roles"):::store
    BE --> BE2("Storage of readings"):::store
    BE --> BE3("Notifications, titration, and dilution services"):::store
    WEB --> WEB1("Device setup and calculation checks"):::store
    WEB --> WEB2("Batch review"):::store
    MOB --> MOB1("Mobile application (live data planned)"):::plan
    MOB --> MOB2("Printed bottle labels and dosing cards"):::store
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

**Figure 3.5.1.** System Hierarchy Chart


The reactor unit measures the reaction, filters the readings, tracks the batch, and stores the records. The server manages accounts, devices, and data. The web dashboard serves administrators and laboratory staff. The mobile application and printed cards will bring batch alerts, concentrations, and dilution ratios to officers and gardeners. The reactor settings apply only to chicken eggshell and cane vinegar.

Figure 3.5.2 shows the planned layout of the reactor. It is not drawn to scale. The agitator and dosing pump, which are also locked, are left out.

![Cutaway view of the Eggsfert reactor](figures/reactor_cutaway.svg)

**Figure 3.5.2.** Cutaway View of the Reactor (Planned Layout)


**3.6 Implementation Plan**

- **Implementation Overview**

The team assembles the reactor, connects the software, completes the bench tests, and only then prepares for installation at the barangay. The proposed order of work is:

1. **Bench checks.** Before any reaction batch, complete the bench checks listed in the first row of Table 3.7.2 and obtain a safety sign-off.
2. **Commissioning.** Under supervision and with provisional settings, run two blank batches and three batches with shell (proposed). Measure batch duration, evaporation, the correction R, and the end-of-reaction rate.
3. **Settings lock.** Finish the evaporation correction, live calcium estimate, and completion-time forecast. Check them on the commissioning data. Then lock the settings, software version, and scoring rule in a dated record.
4. **Validation.** Run the 30 validation batches and the five manual batches with nothing changed.
5. **Seedling test.** Use one titrated commissioning batch. This step needs steps 1 and 2 and the recorded review by the agriculture expert, but not steps 3 and 4.

Any run that contains shell first needs the recorded chemist review. All steps use manual operation with the actuators locked.

- **Security**

The system applies the following controls:

- **User login:** Passwords are stored in hashed form. Administrators also need a second login step.
- **Roles:** Administrators, officers, and gardeners can access only what their role allows.
- **Sessions and devices:** Login sessions are protected against misuse, and each device has its own credential that can expire or be revoked.
- **Request limits:** Large requests and repeated login or upload attempts are limited.
- **Encryption:** All data sent over the internet use HTTPS with certificate checks.
- **Hardware safety:** Actuators start in the off state, the 45.0 °C limit places the batch on hold, and an emergency stop will be installed before any powered use.
- **Database access:** The server uses a dedicated database account, and passwords and keys are kept outside the source code.

- **Deployment Phase Requirements**

1. Hardware Requirements: one commissioned reactor (Table 3.4.1), a host computer with at least 8 GB of memory, a 2.4 GHz Wi-Fi router, basic tools, protective equipment, and a spill kit.

2. Software Requirements: the software listed in Table 3.4.2.

3. Physical Facilities and Materials: an indoor, ventilated space with 220 V power, an external 500 VA UPS that is not shared with any electric dehydrator, a rigid bench free of vibration, stable Wi-Fi, dry storage for shells and vinegar, clean water, and access to proper waste disposal.

- **Personnel / Target User**

  - *Researchers:* assembly, calibration, bench batches, seedling test, user evaluation, and dataset preparation.
  - *Agricultural Officers / Site Operators:* feedstock loading, reactor operation, pH calibration, filter cleaning, bottle labeling, and reporting.
  - *Community Gardeners:* viewing batch notices, concentration labels, and dilution ratios.

- **User Training**

Before deployment at Barangay 173, the researchers train operators and gardeners in: (1) login and roles; (2) the reactor screen and web dashboard; (3) the mobile application and dosing cards; (4) shell cleaning, loading, and pH calibration; (5) chemical and biological safety and emergency shutdown; and (6) basic power, Wi-Fi, and sensor troubleshooting.


**3.7 Implementation Result**

As of November 2026, the software is partly built and no physical test has started. The server, database, and web dashboard are implemented and unit-tested. The controller software records, filters, and stores readings, estimates the loss rate, tracks the batch, applies the temperature and pH limits, and uploads records. It has been compiled and unit-tested but not run on a real batch.

The following work remains:

- **Calcium estimate and forecast:** Connect the evaporation correction, live calcium estimate, and completion-time forecast before the first validation batch.
- **pH measurement:** Install the pH converter and add temperature compensation to the pH reading.
- **Calibration:** Calibrate the load cell and pH probe and connect the motion signal. The controller stays on safety hold until calibration values are entered.
- **Rate limit:** The present end-of-reaction limit of 30.0 g/h is not tuned. It would accept a reaction that is still running, so the limit is set from the rates measured in commissioning.
- **Batch timeout:** A batch stops at 55.56 h. An unstirred batch may need longer, so this limit is checked against the measured batch duration.
- **Use at the barangay:** Add calibration and completion screens, record numbering that survives a restart, and recovery after a power outage.
- **Mobile application:** Replace the sample data with live data and the current recipe.

Reactor assembly, calibration, the 30 validation batches, the manual comparison, the seedling test, and written council endorsement have **not yet commenced or been obtained**. The bench and plant tests are scheduled before the final defense in March 2027. Installation at the barangay has no date yet and may follow the defense.

Table 3.7.1 gives the proposed schedule, subject to adviser confirmation.

**Table 3.7.1.** Proposed Schedule for the Remaining Work

| Period (2027) | Work | Depends on |
| --- | --- | --- |
| January 4 to 17 | Purchase, assembly, and weighing of parts; bench checks and safety sign-off; start of the remaining software work; ethics application; request for council endorsement; chemist and agriculture expert reviews | Adviser approval |
| January 11 | About 100 tomato seeds sown | Seeds and potting mix |
| January 18 to 31 | Five supervised commissioning runs (two blank and three with shell, at least one of them at full strength for the seedling test, proposed); batch duration measured; first finished batch titrated | Bench checks complete; for runs with shell, the recorded chemist review |
| January 31 | Evaporation correction, live calcium estimate, and forecast checked on commissioning data; settings, software version, and scoring rule locked; decision on batch count | Commissioning results |
| February 1 to 8 | Leaf-injury pre-test: sprayed February 1 on 21-day-old seedlings, scored February 3 and February 8 | One titrated batch; recorded review by an agriculture expert |
| February 1 to March 14 | 30 validation batches and titrations; five manual batches run in parallel | Settings lock |
| February 8 | Test strength chosen, then transplanting of 28-day-old seedlings | Seven-day pre-test score |
| February 11, 18, and 25 and March 4 | Four weekly applications, each scored after 48 hours | Transplanted seedlings |
| February 15 to 28 | Interviews, gardener survey (30 to 50 people), garden count, and user acceptance testing | Working displays; ethics clearance; council endorsement; consent forms |
| March 8 | Day 28 measurements and harvest | Fourth application |
| March 8 to 14 | Seedling-test analysis; drafting of methods and tables, with no accuracy verdict yet | Day 28 data |
| March 15 to 21 | Final analysis and writing; the dataset is released after the final corrections | Last accepted validation and manual results |
| No date set | Installation and field use at the barangay site; may follow the defense | Conditions in Table 3.7.2 |

Figure 3.7.1 shows the same schedule as a chart.

```mermaid
%%{init: {"theme": "base", "themeCSS": ".grid .tick line{stroke:#D5DED8} .grid path{stroke:none}", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24", "sectionBkgColor": "#F1F7F2", "altSectionBkgColor": "#FFFFFF", "sectionBkgColor2": "#F1F7F2", "taskBkgColor": "#CFE5D5", "taskBorderColor": "#1F6B3A", "taskTextColor": "#1F2D24", "taskTextDarkColor": "#1F2D24", "taskTextOutsideColor": "#1F2D24", "activeTaskBkgColor": "#FBE3D0", "activeTaskBorderColor": "#D9803F", "critBkgColor": "#1F6B3A", "critBorderColor": "#1F6B3A", "gridColor": "#D5DED8", "todayLineColor": "transparent"}, "gantt": {"barHeight": 24, "barGap": 7, "fontSize": 13, "sectionFontSize": 14, "leftPadding": 125, "rightPadding": 20, "topPadding": 46, "gridLineStartPadding": 40, "useWidth": 800}}}%%
gantt
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 2week
    weekday monday
    inclusiveEndDates
    todayMarker off
    section Bench
    Assembly, checks, and reviews :a1, 2027-01-04, 2027-01-17
    Five commissioning runs :a2, 2027-01-18, 2027-01-31
    Settings lock :milestone, m1, 2027-01-31, 0d
    30 validation and 5 manual batches :a3, 2027-02-01, 2027-03-14
    section Seedling test
    Seeds sown :milestone, m2, 2027-01-11, 0d
    Leaf-injury pre-test :active, b1, 2027-02-01, 2027-02-08
    Transplanting :milestone, m3, 2027-02-08, 0d
    Four weekly applications :active, b2, 2027-02-11, 2027-03-04
    Day 28 harvest :milestone, m4, 2027-03-08, 0d
    Seedling-test analysis :active, b3, 2027-03-08, 2027-03-14
    section Users
    Interviews, survey, and acceptance :c1, 2027-02-15, 2027-02-28
    section Writing
    Final analysis and writing :d1, 2027-03-15, 2027-03-21
```

**Figure 3.7.1.** Proposed Schedule, January to March 2027

**Table 3.7.2.** Conditions That Must Be Met Before Each Activity (Proposed)

| Activity | Must be complete first | If late |
| --- | --- | --- |
| Commissioning and blank runs on the bench | Adviser approval. *Bench checks:* pH converter wired and working; pH probe calibrated; load cell checked from 0 to 5 kg for accuracy, noise, temperature drift, and 30-hour creep; free space, venting, and spill containment checked; each vinegar lot assayed for acidity; each shell lot assayed for carbonate and membrane. Then safety sign-off, with actuators locked. For runs with shell, the recorded chemist review | If only the chemist review is late, blank runs go ahead and runs with shell move. If anything else is late, no run starts. All later dates move |
| Validation and manual comparison batches on the bench | Commissioning results: evaporation rate, correction R, liquid-volume check, filter settings, end-of-reaction limit, and forecast settings. Evaporation correction, live calcium estimate, and forecast connected and checked. Settings, software version, and scoring rule locked in a dated record | Validation and final analysis move; fewer batches need approval first |
| Leaf-injury pre-test and seedling test on campus | One titrated batch; recorded review by an agriculture expert; healthy seedlings; permission to use the nursery. No barangay endorsement is needed | Pre-test, transplanting, applications, and harvest move together |
| Seedling test at Barangay 173, if chosen instead | The same, plus written council endorsement | The test is held on campus |
| Interviews, survey, and user acceptance testing | Ethics clearance; written council endorsement; signed consent; working displays | Only these activities and their analysis move |
| Any powered crusher, pump, or valve test | pH converter, load-cell range, and venting and spill checks; motor stall protection and valve position feedback; relay fault check and hardware emergency stop; supervision | The actuators stay locked, and work continues by hand |
| Installation and use at the barangay site | Written council endorsement and Memorandum of Agreement; all bench checks, commissioning results, and powered-test conditions above; the 30-batch accuracy test; calibration and completion screens; restart-safe record numbering; recovery after a power outage; pH temperature compensation; safety sign-off | Installation moves; bench results are not affected |
| Automatic actuation in normal use | All installation conditions and the seedling test | Operation stays manual |
| Public distribution or sale | Outside this study: FPA registration or written exemption, and a full-season trial | Not applicable |

*Dependencies.* Validation and the seedling test can overlap because the seedling test uses a batch that is titrated directly. If the titrated batch, the agriculture expert's review, or healthy seedlings with at least two true leaves are not ready by February 1, the pre-test, transplanting, and all later plant dates move by the same number of days. The 14 days for commissioning allow about 2.8 days per run. Seedling age and stage are to be confirmed with an agronomist.

*Schedule risk.* One reactor has 42 days (1,008 h) for 30 validation batches, or 33.6 h per batch including cleaning and recharging. With an assumed turnaround of 8 h, which includes the 2 h wait for the second sample, all 30 fit only if the average batch, counting the eight stopped early, takes about 25.6 h or less. Batches of about 29 h, the stirred benchmark of Silva et al. (2026), would allow about 27, and batches at the 55.56 h timeout would allow about 15. Repeats need more time. The real times are to be determined in commissioning. If batches are too slow, the adviser and panel are asked, before validation starts, to approve a stirring method, fewer batches with wider stated uncertainty, or a later defense date.

This section will be completed after the tests with the finished reactor, accuracy results, comparison results, seedling-test statistics, and user evaluation results.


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

Gautron, J., Stapane, L., Le Roy, N., Nys, Y., Rodriguez-Navarro, A. B., & Hincke, M. T. (2021). Avian eggshell biomineralization: An update on its structure, mineralogy and protein tool kit. *BMC Molecular and Cell Biology*, *22*(1), Article 11. https://doi.org/10.1186/s12860-021-00350-0

González-Herbón, R., González-Mateos, G., Rodríguez-Ossorio, J. R., Prada, M. A., Morán, A., Alonso, S., Fuertes, J. J., & Domínguez, M. (2025). Assessment and deployment of a LSTM-based virtual sensor in an industrial process control loop. *Neural Computing and Applications*, *37*(17), 10507–10519. https://doi.org/10.1007/s00521-024-10560-0

Guo, C., Yang, S., & Thiede, S. (2024). An autonomous edge box system architecture for industrial IoT applications. In *2024 IEEE 22nd International Conference on Industrial Informatics (INDIN)* (pp. 1–6). IEEE. https://doi.org/10.1109/indin58382.2024.10774355

Haleema, B., Shah, S. T., Basit, A., Hikal, W. M., Arif, M., Khan, W., Said-Al Ahl, H. A. H., & Fhatuwani, M. (2024). Comparative effects of calcium, boron, and zinc inhibiting physiological disorders, improving yield and quality of *Solanum lycopersicum*. *Biology*, *13*(10), Article 766. https://doi.org/10.3390/biology13100766

Hsieh, C.-J., Hamid, U., Wu, H., Valentino, L., Urgun-Demirtas, M., & Chen, C.-C. (2026). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions. *Fluid Phase Equilibria*, *600*, Article 114546. https://doi.org/10.1016/j.fluid.2025.114546

İkiz, B., Daşgan, H. Y., & Öz, B. C. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos lettuce. *BIO Web of Conferences*, *85*, Article 01003. https://doi.org/10.1051/bioconf/20248501003

Indrayan, A. (2023). Direct use of clinical tolerance limits for assessing the degree of agreement between two methods of measuring blood pressure. *Southern Medical Journal*, *116*(5), 435–439. https://doi.org/10.14423/smj.0000000000001551

International Organization for Standardization. (2023). *ISO/IEC 25010: Systems and software engineering - Systems and software Quality Requirements and Evaluation (SQuaRE) - Product quality model*.

Jing, T., Li, J., He, Y., Shankar, A., Saxena, A., Tiwari, A., Maturi, K. C., Solanki, M. K., Singh, V., Eissa, M. A., Ding, Z., Xie, J., & Awasthi, M. K. (2024). Role of calcium nutrition in plant physiology: Advances in research and insights into acidic soil conditions: A comprehensive review. *Plant Physiology and Biochemistry*, *210*, Article 108602. https://doi.org/10.1016/j.plaphy.2024.108602

Kalamaras, S. D., Tsitsimpikou, M.-A., Tzenos, C. A., Lithourgidis, A. A., Pitsikoglou, D. S., & Kotsopoulos, T. A. (2024). A low-cost IoT system based on the ESP32 microcontroller for efficient monitoring of a pilot anaerobic biogas reactor. *Applied Sciences*, *15*(1), Article 34. https://doi.org/10.3390/app15010034

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Karlsons, A., Osvalde, A., Čekstere, G., & Āboliņa, L. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end rot. *Plants*, *12*(8), Article 1640. https://doi.org/10.3390/plants12081640

Kemp, S. (2025). *Digital 2026: The Philippines*. DataReportal. https://datareportal.com/reports/digital-2026-philippines

Kok, C. L., Ho, C. K., Dai, Y., Lee, T. K., Koh, Y. Y., & Chai, J. P. (2024). A novel and self-calibrating weighing sensor with intelligent peristaltic pump control for real-time closed-loop infusion monitoring in IoT-enabled sustainable medical devices. *Electronics*, *13*(9), Article 1724. https://doi.org/10.3390/electronics13091724

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and *Salmonella* adherence in table eggs. *Foods*, *10*(11), Article 2559. https://doi.org/10.3390/foods10112559

Laborte, A. C., & Hitalia, M. C. (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit quality of tomato (*Solanum lycopersicum* L.). *International Journal of Biosciences*, *27*(6), 251–272. https://doi.org/10.12692/ijb/27.6.251-272

Liu, D., Liao, X., Ouyang, S., & Li, C. (2022). Combined EEMD with a novel flexible wavelet threshold function for weighing signal denoising approach. *Journal of Sensors*, *2022*, Article 5314532. https://doi.org/10.1155/2022/5314532

Liu, K., He, C., Zhao, X., Di, R., Li, X., & Sun, M. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm. *Journal of Physics: Conference Series*, *2849*(1), Article 012132. https://doi.org/10.1088/1742-6596/2849/1/012132

Liu, Q. A., & McAuley, K. B. (2025). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary disturbances, multi-rate data, and measurement delays. *The Canadian Journal of Chemical Engineering*, *103*(1), 323–338. https://doi.org/10.1002/cjce.25386

Mahsup, M., Febriani, P. A., Syaharuddin, S., Mandailina, V., Abdillah, A., & Ibrahim, I. (2024). Accuracy rate of least square support vector machine method and its various modifications: A forecasting evaluation on multi-type data. *Ingénierie des Systèmes d’Information*, *29*(3), 927–936. https://doi.org/10.18280/isi.290337

Mansoor, S., Iqbal, S., Popescu, S. M., Kim, S. L., Chung, Y. S., & Baek, J.-H. (2025). Integration of smart sensors and IoT in precision agriculture: Trends, challenges and future prospectives. *Frontiers in Plant Science*, *16*, Article 1587869. https://doi.org/10.3389/fpls.2025.1587869

Mastul, A.-R. H., Awae, A., Bara, Z. J., & Yaro, Y. (2023). The use of IoT on smart agriculture in the Philippines: A narrative review. *Bincang Sains dan Teknologi*, *2*(3), 98–107. https://doi.org/10.56741/bst.v2i03.416

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. *BIO Web of Conferences*, *82*, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Miller, T., Mikiciuk, G., Durlik, I., Mikiciuk, M., Łobodzińska, A., & Śnieg, M. (2025). The IoT and AI in agriculture: The time is now: A systematic review of smart sensing technologies. *Sensors*, *25*(12), Article 3583. https://doi.org/10.3390/s25123583

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Muche, G., Tagele, A., Belay Abera, B., & Mulugeta, A. (2025). Influence of foliar-applied calcium concentrations on growth, yield, and quality of tomato (*Solanum lycopersicum* L.) varieties in Fogera District, Northwest Ethiopia. *International Journal of Agronomy*, *2025*, Article 6407796. https://doi.org/10.1155/ioa/6407796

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

Wegner, M., Kokoszyński, D., & Piwczyński, D. (2026). Quality parameters of table eggs depending on genotype and age in selected laying hens. *Animal Science Papers and Reports*, *44*(1), 113–122. https://doi.org/10.2478/aspr-2026-0008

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

Lau, Y. H. (n.d.). *Simple Fertilizer Calculator* [Mobile application]. Google Play Store. Retrieved November 28, 2026, from https://play.google.com/store/apps/details?id=com.bealc.fertilizercalculator

Linnet, K. (1999). Necessary sample size for method comparison studies based on regression analysis. *Clinical Chemistry*, *45*(6), 882–894. https://doi.org/10.1093/clinchem/45.6.882

U.S. Environmental Protection Agency. (1983). *Method 215.2: Calcium (titrimetric, EDTA)*. In *Methods for chemical analysis of water and wastes* (EPA-600/4-79-020, rev. March 1983). U.S. Environmental Protection Agency.


**APPENDICES: DETAILED RULES FOR LABORATORY USE**

These appendices hold the detail that the team needs while running the tests. The main method is in Chapter 3. All rules here are proposed until the adviser, chemist, statistician, or agriculture expert approves them.


**APPENDIX A. SUPPORTING EQUATIONS**

The equations keep the numbers used in Chapter 3. Equations (1), (4), and (8) are in Section 3.1.2.

**A.1 Mass balance.** The mass loss on the scale is not only carbon dioxide:

   G(t) = L(t) − E(t) − A(t) − O(t) + I(t) − D(t)        (2a)

   n(carb,reacted)(t) = n(CO₂,escaped)(t) + Δn(DIC)(t) + Δn(CO₂,head)(t) + Δn(bubbles)(t)        (2b)

G is the carbon dioxide that has left the vessel, L is the mass loss on the scale, E is evaporation, A is fine droplets carried out, O is other outputs, I is inputs, and D is sensor drift, all in grams. Equation (2b) says that the carbonate that has reacted (mol) equals the carbon dioxide that escaped plus the amounts still dissolved (DIC), in the headspace (head), and in bubbles. These two equations explain where the correction R in Equation (4) comes from. R covers all the terms that are not measured one by one.

**A.2 Evaporation.** The blank runs give the evaporation rate, which is added up over time to give E(t):

   r(evap)(t) = 1000 · A(s) · h · [f(sol) · e(s)(T(liq)(t)) − RH · e(s)(T(amb)(t))],   e(s)(T) = 0.61078 · exp((17.27 · T) / (T + 237.3)) kPa        (3)

r(evap) is the evaporation rate (g/h), A(s) is the liquid surface area (m²), and h is a transfer coefficient fitted from the blank runs (kg·m⁻²·h⁻¹·kPa⁻¹). f(sol) is the lowering of vapor pressure by the acid, RH is the room relative humidity (0 to 1), e(s) is the saturation vapor pressure (kPa), and T(liq) and T(amb) are the liquid and room temperatures (°C).

**A.3 Size of the correction R.** At 25 °C under one atmosphere of carbon dioxide, 4.0 L of liquid can hold about 5.9 g as dissolved gas plus about 0.6 to 1.2 g as bicarbonate, or about 6.5 to 7.0 g in all, before counting the headspace. The dissolved gas alone equals 1.34 g Ca/L. This is 10.5 percent of the full-strength result and 17.5 percent of the 60 percent level, so it cannot be ignored. Until R is measured, the display shows an illustrative range from R = 0 to about 7.0 g. This range is not scored, and the measured R may fall outside it.

**A.4 Reaction time.** The planned kinetic model gives the time needed to reach a conversion X:

   t(X) = ∫₀ˣ ((a(s) + 2·b(s)·u) / (1 − β·u)) du = −(a(s)/β + 2·b(s)/β²) · ln(1 − β·X) − (2·b(s)·X)/β,   A(T) = exp[−(E(a)/R) · (1/T − 1/T(ref))]        (5)

X is the share of shell carbonate that has reacted (0 to 1), and β = 2 · n(B,0) / n(A,0) is the ratio of carbonate to acid (0.85 for the full recipe). a(s) and b(s) are time constants (s) for the surface reaction and for diffusion. A(T) adjusts the speed for temperature, T is the liquid temperature (K), T(ref) is 298.15 K, and E(a) is the activation energy (J/mol). In this equation only, R is the gas constant, 8.31446 J/(mol·K). The values of a(s), b(s), and E(a) must be fitted to our own batches. As a literature comparison, Raiymbekov et al. (2024) reported 14.69 to 35.78 kJ/mol for carbonate ore in formic and citric acid.

**A.5 Kalman filter.** The filter tracks the mass loss (g) and its rate (g/s):

   x⁻(k) = F(k) · x⁺(k−1),   F(k) = [1, Δt(k); 0, 1],   H = [1, 0],   Q(Δt(k)) = q · [Δt(k)³/3, Δt(k)²/2; Δt(k)²/2, Δt(k)]        (6a)

   P⁻(k) = F(k) · P⁺(k−1) · F(k)ᵀ + Q(Δt(k)),   S(k) = H · P⁻(k) · Hᵀ + R(z),   K(k) = (P⁻(k) · Hᵀ) / S(k),   x⁺(k) = x⁻(k) + K(k) · [z(k) − H · x⁻(k)],   P⁺(k) = (I − K(k)·H) · P⁻(k) · (I − K(k)·H)ᵀ + K(k) · R(z) · K(k)ᵀ        (6b)

x is the estimated loss and rate, z is the filtered scale reading, Δt is the time between readings, and P is the uncertainty of the estimate. F predicts the next value, H selects the mass loss, K is the weight given to the new reading, S is the uncertainty of the prediction, and I is the identity matrix. Q and q describe how much the rate may change, and R(z) is the scale noise. The present settings, q = 10⁻⁶ g²/s³ and R(z) = 0.04 g², are starting values. They and the end-of-reaction limit are tuned from the commissioning runs. The start of a batch is tested separately, because the filter has not yet settled.

**A.6 Completion-time forecast.** The model updates one rate constant as readings arrive and converts the remaining reaction into time:

   θ(k) = (λ·θ(k−1) + P(k−1)·φ(k)·y(k)) / (λ + φ(k)²·P(k−1)),   P(k) = P(k−1) / (λ + φ(k)²·P(k−1)),   ETA = (Φ(g)(X(target)) − Φ(g)(X(now))) / (θ(k) · A(T(now)))        (7)

θ is the rate constant at the reference temperature (s⁻¹), λ is a forgetting factor (above 0, up to 1), and ETA is the time remaining (s). φ(k) is the elapsed time adjusted for temperature (s), P is the uncertainty of θ, and y(k) = Φ(g)(X(k)). Φ(g) comes from Equation (5):

- When diffusion controls the reaction, Φ(g)(X) = −(2/β²) · ln(1 − β·X) − (2/β) · X and θ = 1/b(s).
- When the surface reaction controls it, Φ(g)(X) = −(1/β) · ln(1 − β·X) and θ = 1/a(s).
- If neither controls it alone, a(s) and b(s) are fitted together.

**A.7 Finished pH.** Three calculations for a complete batch give the values below. They are illustrations and not predictions to rely on. The activity correction is used beyond its normal range, and the ion-pairing constant (log K = 1.2) is an assumption to be checked by the chemist. For this reason, release depends on a measured pH. Table A.1 lists the results.

**Table A.1.** Calculated pH of a Complete Batch

| Calculation | 4.5% w/v acid | 5.0% w/v acid |
| --- | --- | --- |
| Simple buffer calculation | 5.51 | 5.27 |
| With a correction for dissolved salts (Davies) | About 5.40 | 5.16 |
| With the correction and assumed calcium-acetate pairing | Close to 5.20 | 4.96 |

**A.8 Dosing example.** With 1,500 mL of calcium-free water, the fixed 1:500 recipe uses 3.0 mL of titrated 12.76 g Ca/L product and gives 25.5 mg Ca/L in 1,503 mL. For the same final volume and target, Equation (8) with its 15 percent margin gives 2.61 mL, or 2.6 mL with a 0.1 mL measuring step. The two methods give different doses and are not interchangeable.

**A.9 Settling time.** The settling time after motion is 60 s. It may be shortened to 5 s only after vibration tests support it.


**APPENDIX B. ACCURACY TEST RULES (OBJECTIVE 4)**

**B.1 Preparing the levels**

- The acid strengths of the five levels are 2.70, 3.15, 3.60, 4.05, and 4.50% w/v. For a lot of another strength, the vinegar volume is 4.0 L × (level strength / assayed strength), and clean water fills the rest.
- A lot from 4.0% to below 4.5% fills only the levels it can reach by dilution, with the usual shell mass for that level. A 4.0% lot can serve only the 60, 70, and 80 percent levels.
- The dilution water comes from one source.
- Background calcium = (water concentration × water volume + vinegar concentration × vinegar volume) / 4.0 L. It is subtracted from the titrated value before scoring and is separate from the reagent blank.
- Five of the 100 percent batches, named in advance in the dated record, are also used in the manual comparison.

**B.2 Finding the correction R**

- R is the average, over the commissioning batches with shell, of the carbon dioxide equal to the titrated calcium minus the evaporation-corrected mass loss at the same reading. The first term is (titrated concentration less background) × V(liq) × 44.009 / 40.078.
- These runs include at least one batch at full strength and one at the 60 percent level, to show whether R changes with strength.
- Their samples are timed with a provisional end-of-reaction limit, because the final limit is locked only after these runs.
- V(liq) is compared with the measured volume of filtered liquid.
- One value of R is used for all validation batches.

**B.3 Scoring**

1. *Estimate.* Each batch has one scored value: the result of Equation (4) at the last valid reading before sampling.
2. *Reference.* The reference is the mean of the three titrations of the accuracy sample. This is the first liquid removed from the batch. It is taken at completion, at the planned stop, or at the timeout, and is filtered at once. The operator times it from the weight log and not from the system's finish signal.
3. *Error.* Percentage error = 100 × (estimate − titrated value) / titrated value. It is used for both the MAPE and the limits of agreement.
4. *Recipe-only estimate.* C(recipe) = 40.078 × min[m(s) · f / 100.086, c(a) · V(a) / (2 × 60.052)] / V(liq), in g Ca/L, using the assayed carbonate and acidity and the same V(liq).
5. *Grouping.* The targets are calculated on all usable pairs together. Results for the completed and stopped batches are also shown separately, as description only.

**B.4 Faults, repeats, and timeouts**

Table B.1 shows what is done for each type of fault.

**Table B.1.** Handling of Faults, Repeats, and Timeouts

| Event | What is done |
| --- | --- |
| Outside fault before titration (power failure, leak, spill, or handling mistake) | Repeat once at the same level and stopping time, and report both. This rule comes first, even if the fault also removed the estimate |
| The repeat is also lost, or no time is left | List the batch as lost. It gives no usable pair |
| Measuring-system fault (sensor, wiring, controller software, over-temperature stop, or data logging) with no valid estimate | Failed estimate. Not repeated |
| Completed batch reaches the 55.56 h timeout | Sample it at the timeout and keep it in the accuracy score |
| Invalid, missing, or zero titration reference | Never used in a percentage error. The batch is listed and gives no usable pair |
| Neither an estimate nor a reference | Failed estimate, unless lost to an outside fault |

A reference is invalid if its repeat titration also fails or if it falls below the quantification limit. That limit is ten times the standard deviation of the commissioning reagent blanks, expressed as g Ca/L in the diluted sample and multiplied by the dilution. Its value is to be determined.

**B.5 Verdict details**

- Example: 29 usable pairs and one invalid reference are judged on the 29 pairs, and the invalid batch is listed.
- If fewer batches are approved before validation starts, at most 10 percent may be failed estimates (rounded down) and at least 90 percent must be usable pairs (rounded up). The numbers are written in the dated record at the settings lock and are not changed afterwards.

**B.6 Titration**

1. Dilute the filtered sample so that each portion holds about 5 to 10 mg of calcium. For example, use 1 in 50 at full strength and 1 in 30 at the 60 percent level, with a 25 mL portion (about 6.4 mg of calcium, or about 16 mL of 0.01 M EDTA). Samples from stopped batches are diluted less.
2. Standardize the EDTA against calcium carbonate on each day of use.
3. Subtract a reagent blank from every titration.
4. Accept a triplicate if its relative standard deviation is 2 percent or lower.
5. Accept a day's results if the matrix-spike recovery is 95 to 105 percent.
6. Repeat a failed triplicate or day once from the same filtered sample, and keep both results. If the repeat fails, the reference is invalid and the batch is not replaced.

The 5 to 10 mg range follows EPA Method 215.2 (EPA, 1983). That method names other indicators, so the use of Patton-Reeder must be shown to work with standards, blanks, and spikes. The limits in steps 4 and 5 are starting values for the chemist to confirm. Automated titration is also available in the literature (Yang et al., 2025), but this study titrates by hand.

**B.7 Statistics**

- Report the average bias, the 95% limits of agreement, the MAPE, and the root mean square error.
- *Normality check (proposed, for statistician approval).* Show a histogram and run a Shapiro-Wilk test. If its p-value is below 0.05, report the observed 2.5th and 97.5th percentiles beside the limits of agreement. If the two lead to different verdicts, the result is inconclusive.
- If the percentage error changes with concentration, also show it by level. The verdict rule stays the same.
- *Sample size.* The standard error of each limit is √(3 · s(d)² / n), where s(d) is the standard deviation of the differences. At n = 30, the 95% confidence interval of each limit is ±0.65 · s(d). It would be ±0.34 · s(d) at n = 100 and ±0.24 · s(d) at n = 200. Sample size for agreement studies is discussed by Linnet (1999) and Cesana and Antonelli (2024).
- Preset limits follow the approach described by Indrayan (2023). Formal tests such as those of Silveira et al. (2024) are left for future work.
- Thirty batches do not remove the need for the normality check. In linear regression, Randahl (2026) found that the sample size needed depends on skewness and that a fixed rule of thumb can be too small.
- A MAPE below 10 percent is called highly accurate in forecasting studies (Mahsup et al., 2024). That is not a chemical standard, and counting exactly 10 percent as a pass is this project's own choice.


**APPENDIX C. COMPLETION-TIME FORECAST RULES (OBJECTIVE 3)**

**C.1 Forecast value**

- The scored value is the total time from mixing to completion, which is the elapsed time at the checkpoint plus the displayed time remaining. It is not changed after it is recorded.
- The target applies at 6 h. Results at 2 h and 12 h and the error in time remaining are also reported.
- If a batch finishes before a checkpoint, the last forecast made before it finished is used.
- Stopped batches are left out, because they have no observed finish.

**C.2 Actual finish time**

- The raw weight log has one reading every 60 s and is corrected for evaporation. The loss rate (g/h) at each reading is the loss over the 60 minutes just before it.
- The reaction is complete at the end of the first 300 s in which six readings in a row are below the locked limit.
- The rule starts only after the rate has first risen above the limit, because early loss can be small while gas dissolves in the liquid.
- If a reading, or the one 60 minutes before it, is missing, the count of six starts again.
- The rule is checked in the commissioning runs. If the scale is too noisy for a 60-minute window, a longer one is set at the settings lock.
- The operator uses this rule to time the accuracy sample. The time confirmed afterwards by a person who has not seen the forecast is the one used. The forecast must be set to predict this same point.

**C.3 Second-sample check**

- The second sample is taken 2 h after the accuracy sample, filtered at once, and titrated once. If that titration fails its quality check, it is repeated once from the same filtered sample.
- Its calcium should match the accuracy sample within a limit set from the titration repeatability found in commissioning (to be determined).
- The batch has no valid finish time if the second sample is higher by more than that limit, is missed, or gives no valid result, or if the accuracy sample has no valid reference.
- The accuracy sample still counts in the accuracy test, because it is compared with the reading taken just before it.

**C.4 Batches that cannot be scored**

A batch cannot be scored if its 6 h forecast is missing or unusable, if it reaches the 55.56 h timeout, if it has no valid finish time, or if it was lost and not successfully repeated. If more than 2 of the 22 batches cannot be scored, the target is not met. Otherwise, the result is decided on the batches that can be scored, and the others are listed with the reason. If fewer batches are approved, at most 10 percent may be unscored (rounded down).


**APPENDIX D. MANUAL COMPARISON RULES (OBJECTIVE 5)**

**D.1 Changes to the published method.** Chang et al. (2013) use roasted shell and brown rice vinegar at 1:10 by weight. We keep the standing time, the bubble check, and the straining, and we change four things: the shell is not roasted, both arms use the same cane vinegar lot, both use the same recipe, and no extra shell is added. At 1:10, 4.0 L would take about 400 g of shell and the acid would limit the result to about 15.0 g Ca/L. The comparison would then show the recipe and not the method.

**D.2 Running the pairs**

- Each pair has a shared lot number. The volume charged and the filtered volume recovered are recorded for both arms.
- The five manual batches run at the same time in separate food-grade vessels.
- If a lost automated batch is repeated under Appendix B, the repeat counts for the accuracy and forecast tests but not for this comparison.
- A failed soft-sensor estimate alone does not remove a pair, because this comparison uses titrated values.

**D.3 Measured outcomes**

- *Cycle time* runs from mixing to the completion time in Appendix C (automated) or to the first daily check with no visible bubbles (manual). A batch that reaches its limit first, 55.56 h or 14 days, is sampled and reported as longer than that limit. Its pair is left out of the cycle-time average.
- *Active labor* is logged in hours per batch in three parts: shell cleaning and preparation, attendance and stirring, and filtration and cleaning.
- *Calcium concentration* uses triplicate titration. The automated arm uses its accuracy sample.
- *Recovered calcium mass* is the concentration at recovery multiplied by the filtered volume plus any sample volumes already taken. The automated arm uses the second sample, or the timeout sample if it timed out. The manual arm uses the same filtered liquid for both concentration and mass.

**D.4 Statistics**

- Each outcome uses the pairs that have a valid value for it, and that number, n, is reported. With fewer than four pairs, only descriptive values are given.
- Concentration, recovered mass, cycle time, and labor are compared by the mean paired difference with a 95% confidence interval (df = n − 1).
- *Variance (proposed).* The Pitman-Morgan test finds the correlation r between the sum and the difference of each pair and tests t = r · √(n − 2) / √(1 − r²) with df = n − 2. The two-sided critical value is 3.182 with five pairs (|r| above 0.878) and 4.303 with four pairs (|r| above 0.950).
- The test assumes independent pairs and roughly normal data, which five pairs cannot confirm, so its result is exploratory. The ordinary F-test and Brown-Forsythe test do not apply, because the two arms share lots.
- The standard-deviation ratio, coefficient of variation, and interquartile range are reported as planning estimates.


**APPENDIX E. SEEDLING TEST RULES (OBJECTIVE 7)**

**E.1 Research batch and water**

- The pH, electrical conductivity, and titrated calcium of the batch are recorded. One water source is used for all treatments and is assayed once for calcium and pH.
- The batch is not used further if its calcium has changed by more than 5 percent, if it shows mold, turbidity, or a sour smell, or if it is older than 45 days (proposed limits).
- The remaining applications may then use a second batch only if the adviser and chemist approve it. That batch must be titrated, no more than 45 days old on each day of use, and diluted to the same mg Ca/L. The change is reported as a departure from the one-batch design.
- Without an approved replacement, spraying stops and the results up to that day are reported.
- The retests show whether this batch has changed. They do not establish a shelf life.

**E.2 Pre-test**

- About 100 seeds are sown to supply 18 plants for the pre-test, 50 for the main test, and spares at the same stage.
- If a water-only plant scores above 1, or if plants die from another cause, the pre-test is repeated.
- Three plants per strength is only a screening number. No injury in three plants still allows a true injury rate of up to about 63 percent (one-sided 95% bound).

**Table E.1.** Design and Analysis for Each Possible Outcome (Proposed)

| Outcome | What changes in the design | What is reported |
| --- | --- | --- |
| The test strength is stronger than 1:500 | None: T3 is 1:500 and T4 is the test strength | Pass rule applied to T3 and T4 |
| The test strength is 1:500 | T4 and T5 use 1:500; T3 becomes a second water control, labeled as such | Pass rule applied to T4 only; T1 stays the control in the main comparison, and T3 shows the background score |
| 1:500 fails and the test strength becomes 1:1,000 after its own pre-test | T4 and T5 use 1:1,000; T3 becomes a second water control; all plant dates move | Same as above, and the failure at 1:500 is reported as a main finding |
| 1:500 and 1:1,000 both fail | The leaf-spray test does not start | Pre-test result only; the adviser decides whether a soil-only test is worth doing |
| A strength fails but a stronger one passes | The stronger one is not used; the test strength is the strongest one below the failure, and the row above for that strength applies | Both results |
| T2 is dropped | Four treatments in 10 blocks (40 pots) | Objective 7 without the commercial comparison |
| Eight or nine plants of a treatment remain | None | Pass rule applied to the plants scored, with their number and upper bound |
| Fewer than eight plants of a treatment remain | None | That treatment is inconclusive |
| Fewer than eight blocks are complete for a comparison | None | That comparison is not tested and is inconclusive |
| All injury scores are the same, or fewer than six pairs differ (seven for a secondary comparison, unless the other one is already significant) | None | Counts per score only; no p-value is claimed |

**E.3 Treatments and application**

- *T2, commercial spray.* The strength on the purchased label is recorded, and whether it is by weight or by volume. The product also contains boron and a chelating agent, so a difference from Eggsfert cannot be credited to calcium alone. Its maker promotes it for flowering and fruiting plants, so no seedling benefit is assumed. If the label does not allow use on seedlings, the adviser chooses another calcium spray or drops T2.
- The volume per plant is fixed in the pre-test and is the same for every treatment. The calcium per plant (mg) is reported for every treatment.
- The 10 blocks are arranged along the light gradient.

**E.4 Scoring and lost plants**

- The unit is one pot with one plant. Its main outcome is the highest injury score recorded at any time, so repeated scores are not counted as extra plants.
- A plant that dies with leaf injury is scored 4.
- A plant lost for another recorded reason, such as breakage or pests, is not replaced after the first application, and its scores up to that day are listed.
- A plant counts as scored if it reaches the last injury scoring, dies with leaf injury, or had already scored above 1 before it was lost. Any other lost plant counts as missing.
- A treatment or comparison with fewer than eight plants or blocks is inconclusive.

**E.5 Statistics**

- *Injury.* T4 against T1 is tested alone with an exact Wilcoxon signed-rank test at alpha = 0.05. The Friedman test and two secondary comparisons, T4 against T5 (leaf or soil) and T5 against T1, follow. The two secondary comparisons use the Holm adjustment.
- *Growth.* Day-28 shoot dry mass is the main measure. Day-28 height, stem diameter, leaf count, and fresh mass are secondary. Weekly values are plotted and not tested.
- *Growth tests.* The ANOVA uses treatment and block at alpha = 0.05, with Shapiro-Wilk and Levene checks on the residuals, followed by Tukey's Honestly Significant Difference test.
- *Backup.* If the checks fail, the Friedman test is used on the complete blocks. If it is significant, exact paired Wilcoxon tests follow for all treatment pairs (ten, or six if T2 is dropped) with the Holm adjustment for the full number of pairs.
- *Blocks used.* The Friedman test uses the blocks that are complete for all treatments. Each paired test uses the blocks complete for its two treatments. A pair with fewer than eight blocks is not tested but still counts in the Holm number. The number of blocks is always reported.
- *Ties.* Zero differences are dropped, and tied differences are given their average rank.
- *Few blocks.* A result with few blocks may be unable to reach significance after the adjustment, so it is reported as inconclusive and not as no difference.
- *Upper bounds.* With no injured plants, the true injury rate could still be up to about 26 percent with 10 plants, 28 percent with nine, and 31 percent with eight (one-sided 95% bounds).
- *Power.* With 10 blocks, a paired comparison of a growth measure has about 80 percent power only for a difference of about one standard deviation. This figure does not apply to the injury scores.

**E.6 Future full-season trial**

- A later trial needs larger containers (about 10 L or more per plant, to be confirmed with an agronomist), a fixed watering plan, and a commercial product matched for calcium.
- It can measure crop response only if the commercial product performs measurably better than the control.
- Crop response is not the same as value retention, which is the share of the commercial price that users really save. The trial must therefore also record what users stop buying. The Cost-Benefit Analysis explains the value-retention thresholds.
