**Project Proposal in CS 118 -  Thesis Writing 1**




**Project Title:** Eggsfert: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Measurement

**SDG Alignment:** SDG 12: Responsible Consumption and Production; SDG 2: Zero Hunger; SDG 11: Sustainable Cities and Communities

**Project Objectives:**

**General:** To develop Eggsfert, a barangay-scale Internet of Things reactor that automates the extraction of water-soluble calcium fertilizer from waste eggshell and acetic acid, and that applies reaction-kinetic soft-sensing to report the calcium concentration of every batch to within a validated margin of laboratory titration, so that community urban gardens receive a concentration-verified, dilution-ready organic calcium input rather than a preparation of unknown strength.


 	**Specific:** 

1. To gather waste eggshell and acetic acid as physical inputs, process them through a tabletop reactor governed by an ESP32 microcontroller and instrumented with a load cell for gravimetric tracking of evolved carbon dioxide, a pH probe, and a temperature sensor, and produce a continuous, timestamped telemetry stream of the reaction in progress.
1. To gather the mass-loss and pH time series, process them through a soft-sensor model that converts cumulative carbon dioxide loss into fractional conversion and then into an estimated calcium concentration, and produce a live concentration estimate in grams of calcium per litre for the batch in progress.
1. To gather the noisy raw telemetry, process it through a Kalman filter that estimates reaction rate with an associated uncertainty and through a shrinking-core kinetic model fitted to early reaction data, and produce both an automatic drain action at chemical equilibrium and an advance prediction of completion time issued to the operator.
1. To gather paired measurements from thirty independent batches spanning the operating concentration range, process them through EDTA complexometric titration performed in triplicate as the reference method, and produce a quantified accuracy statement for the soft sensor.
1. To gather matched batches prepared by the conventional manual protocol and by Eggsfert, process them through identical titration and timing measurement, and produce a comparison of cycle time, calcium yield, and, most importantly, batch-to-batch variance in final concentration.
1. To gather batch records from the system database, process them through a Python and FastAPI backend exposed by a REST API, and produce a analytics dashboard for barangay agricultural officers and a cross-platform mobile application that notifies community gardeners when a batch is ready and issues each batch a concentration label with a computed dilution ratio.
1. To gather Eggsfert-produced fertilizer and apply it in a replicated pot trial alongside an untreated control and a commercial calcium foliar product, process the resulting plant measurements, and produce evidence of agronomic effect together with a publicly released dataset of all reaction curves.


**Scope:**

1. Create an automated, sensor-equipped tabletop device to crush eggshells, mix in acid, and monitor the chemical reaction.
1. Monitor the reaction's progress by measuring how much weight it loses as carbon dioxide gas bubbles away.
1. Use a computer program to calculate the calcium produced and predict exactly when the batch will finish based on the weight loss.
1. Apply a mathematical filter to clean up noisy sensor data so the machine knows exactly when the reaction is done and automatically drains the liquid.Q
1. Build the software so other materials (like oyster shells or bones) can easily be used in the future, even though only eggshells are tested right now.
1. Set up a server and database to securely save all the batch statistics, sensor readings, and material usage.
1. Create a Human Computer Interface (HMI) for agricultural officers to watch live machine progress and review historical production data.
1. Build a smartphone app that notifies users when a batch of fertilizer is ready and tells them exactly how much water to mix it with for their plants.
1. Run rigorous lab tests and grow actual plants to prove the automated fertilizer works just as well as commercial products.
1. Release all the project's data and test results online for free so anyone can use them.


**Limitations:**

    1. Test and verify only the eggshell and acetic acid mixture. The system is not tested for other materials like bones or oyster shells.
    1. Produce a calcium fertilizer to feed plants, rather than a liming agent to fix or neutralize acidic soil.
    1. Limit production to small, laboratory-scale batches (about 1 to 5 liters). Large-scale or continuous industrial production is not covered.
    1. Limit plant testing to a single crop in a controlled greenhouse environment for one season, rather than conducting large-scale, outdoor farm trials.
    1. Depend on a constant, uninterrupted power supply to track the reaction. A power outage will ruin the batch's data, as there is no battery backup. 
    1. The device is an indoor academic prototype. It is not weatherproofed, ruggedized, or certified for commercial fertilizer production.

 **Features:**

- Concentration-Verified Output: Every batch is issued a measured calcium concentration and a computed dilution ratio, replacing dilution guidance that presently spans a fiftyfold range.
- Gravimetric Reaction Telemetry: Live tracking of carbon dioxide evolution by direct mass measurement, immune to the saturation and drift that affect gas sensors in a high-concentration headspace.
- Predictive Completion Time: A fitted kinetic model tells the operator when the batch will be ready, rather than only reporting after the fact that it is.
- Algorithmic Auto-Dispensing: Statistically grounded endpoint detection triggers draining at chemical equilibrium without human judgment or attendance.
- Titration-Validated Accuracy: A published accuracy figure against a recognised laboratory reference method, rather than an unquantified claim of correctness.
- Community Dosing Interface: Mobile notification and dilution guidance delivered directly to barangay gardeners.
- Edge Autonomy and Store-and-Forward: Endpoint detection runs on the device, so the reactor completes a batch correctly even when the network is down, and buffered telemetry is reconciled with the backend once connectivity returns.
- Open Reaction-Curve Dataset: Public release of paired telemetry and titration data, a resource that does not currently exist for this or any comparable natural-farming input.



**Submitted by:  BSCS 4B**



 **Approved by:**  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

		**Prof. Joemen G. Barrios, MIT**


