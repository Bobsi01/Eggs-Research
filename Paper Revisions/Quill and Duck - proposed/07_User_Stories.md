## **User Stories**

This document describes what the Eggsfert software should do for its two main users: the barangay agricultural officer and the community gardener. Each user story says what a person wants, why, and how we will check that the software provides it.

**Current status.** The mobile application is an early interface that is not yet connected to live data. The stories below describe the planned version. Two features, the QR code scanner and the calcium-deficiency photo guide, are **future features** and are not part of the thesis version.

---

## **1. Users**

**One mobile application serves both users, and each sees only what they need.** Table 1 describes them.

**Table 1**

*Main Users of the Application*

| | Barangay Agricultural Officer | Community Gardener |
| --- | --- | --- |
| **Who they are** | Runs the reactor at the barangay hall, nursery, or agricultural station | Grows plants in a backyard, containers, or a community plot |
| **What they do** | Loads shell and vinegar, zeroes the scale, watches the batch, drains by hand, and enters titration results | Receives batch notices, checks the strength on the label, and measures a dose |
| **Main features** | Batch start, live readings, calcium estimate, time forecast, batch review and holds, titration entry | Batch notices, bottle label check, dilution calculator, application guide, offline use |
| **Access** | Authorized login | Gardener account |

Gardeners without a compatible phone use the printed bottle label and laminated dosing cards.

Table 2 lists the thesis objectives that the stories support.

**Table 2**

*Specific Objectives of the Study*

| No. | Objective in short |
| :---: | --- |
| **1** | Build a tabletop reactor that records mass, pH, and temperature |
| **2** | Estimate dissolved calcium from the carbon dioxide released |
| **3** | Estimate the reaction rate, forecast completion, and detect the end of a batch |
| **4** | Check accuracy against triplicate EDTA titration in 30 batches |
| **5** | Compare Eggsfert with an adapted manual method |
| **6** | Provide a server, on-device screen, web dashboard, and mobile application |
| **7** | Run a four-week, 50-pot tomato seedling test and release an open dataset |

---

## **2. List of User Stories**

Table 3 lists all stories by user and priority.

**Table 3**

*User Stories and Priorities*

| ID | Story | Objective | Priority |
| --- | --- | :---: | --- |
| **US-OFC-01** | Start a batch and zero the scale | 1 | Must have |
| **US-OFC-02** | Watch live readings | 1 | Must have |
| **US-OFC-03** | See the calcium estimate | 2 | Must have |
| **US-OFC-04** | See the forecast completion time | 3 | Must have |
| **US-OFC-05** | Review a finished batch and hold unsafe ones | 3 | Must have |
| **US-OFC-06** | Enter titration results and export data | 4, 5, 7 | Should have |
| **US-GAR-01** | Receive a notice when a batch is ready | 6 | Must have |
| **US-GAR-02** | Check the strength of a bottle | 6 | Must have; **QR scanner is a future feature** |
| **US-GAR-03** | Calculate a dose | 6 | Must have |
| **US-GAR-04** | Read how to apply the product | 6, 7 | Should have; **photo guide is a future feature** |
| **US-GAR-05** | Use the calculator offline | 6 | Should have |

Figure 1 shows the same stories by user.

**Figure 1**

*Use Case Diagram of the Mobile Application*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 14, "rankSpacing": 60, "padding": 14, "wrappingWidth": 330, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart LR
    OFF["<b>Barangay<br/>Agricultural<br/>Officer</b>"]:::ext
    subgraph APP["Eggsfert mobile application (planned)"]
        direction TB
        O1(["Start a batch and zero the scale"]):::main
        O2(["Watch live readings"]):::main
        O3(["See the calcium estimate"]):::main
        O4(["See the forecast completion time"]):::main
        O5(["Review a finished batch and hold unsafe ones"]):::main
        O6(["Enter titration results and export data"]):::main
        G1(["Receive a notice when a batch is ready"]):::store
        G2(["Check the strength of a bottle"]):::store
        G3(["Calculate a dose"]):::store
        G4(["Read how to apply the product"]):::store
        G5(["Use the calculator offline"]):::store
    end
    GAR["<b>Community<br/>Gardener</b>"]:::ext
    OFF --- O1 & O2 & O3 & O4 & O5 & O6
    G1 & G2 & G3 & G4 & G5 --- GAR
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

---

## **3. Stories for the Barangay Agricultural Officer**

### **US-OFC-01: Start a Batch and Zero the Scale**

*As an officer, I want to enter the shell and vinegar amounts and zero the scale, so that the batch starts from a correct weight.*

- Only an authorized officer can open the reactor section. Gardeners cannot reach the reactor controls.
- The officer enters the shell mass and vinegar volume and taps "Tare & Start". The application then records the starting weight and gives the batch its own number.
- A checklist rejects salted, century, and *balut* shells. Quail and duck settings stay locked until those shells have been tested.
- If the scale reading is unsteady, the screen shows a calibration warning before the officer can continue.

### **US-OFC-02: Watch Live Readings**

*As an officer, I want to see live graphs of mass loss, pH, and temperature, so that I can follow the batch without a desktop computer.*

- The graphs update at least once every 5 seconds. They appear on the reactor screen first, and on the phone once live data is connected.
- If no reading arrives for more than 15 seconds, the application shows "Connection interrupted. Reconnecting." It fills in the missing readings when the connection returns.

### **US-OFC-03: See the Calcium Estimate**

*As an officer, I want to see the estimated calcium concentration, so that I can follow the strength of the product during the reaction.*

- The screen shows the estimate in grams of calcium per liter (g Ca/L), together with its uncertainty.
- A progress ring shows how much of the possible calcium has dissolved, from 0% to 100%.

### **US-OFC-04: See the Forecast Completion Time**

*As an officer, I want to see the estimated time remaining, so that I can prepare containers before the batch ends.*

- After at least 2 hours of valid readings, and once the forecast has been calibrated, the application shows the time remaining (for example, "Estimated completion: about 18 hours").
- The forecast is updated as readings and temperature change.
- Forecasts at 2, 6, and 12 hours are saved unchanged so that they can be scored later. The proposed target is an average error of 15% or less at 6 hours, over the batches planned to run to completion. It is not a limit for each batch.

### **US-OFC-05: Review a Finished Batch and Hold Unsafe Ones**

*As an officer, I want to be alerted when a batch looks finished or unsafe, so that no batch is drained too early.*

- When the mass loss and pH are steady, the batch is marked for review and the officer is notified. It is recorded as completed only after a person confirms it.
- The drain valve and other actuators stay locked. The officer drains by hand.
- If a reading is abnormal or a sensor fails, the batch goes on hold. A person must inspect the reactor and acknowledge the problem before it can be used again.
- The application shows "Hold: do not drain" if any of these is true: the pH is below 5.20, the temperature is 45.0 °C or higher, a reading is invalid, the waiting time has not passed, or the batch log is incomplete. The batch is then kept for laboratory review.
- A discarded batch gets a supervised disposal record and is not marked as a finished product.

### **US-OFC-06: Enter Titration Results and Export Data**

*As an officer or researcher, I want to enter titration results and export the batch data, so that the calcium estimate can be checked against the laboratory.*

- The user enters three titration results. The application averages them, subtracts the calcium already in the vinegar and water, and shows the error of the estimate for that batch. The average error is then calculated across batches.
- This applies to batches that finished, were stopped early on purpose, or reached the time limit. If a value is missing, no error is shown and the reason is listed.
- Entering a titration never marks a batch as completed or ready for use.
- "Share / Export Batch Data" creates a CSV file with the readings, estimates, titration results, and how the batch ended.
- The five-pair manual comparison is recorded in a separate dated worksheet, not in the application.

---

## **4. Stories for the Community Gardener**

### **US-GAR-01: Receive a Notice When a Batch Is Ready**

*As a gardener, I want a notice when a batch is ready, so that I can collect it from the barangay.*

- When a batch has passed its release checks and the officer confirms that it is bottled, registered gardeners receive a notice. It shows the batch number and the strength, marked as estimated or titrated.
- The home screen lists the available batches.
- This feature is for use after the thesis. No batch is given to the public before the required Fertilizer and Pesticide Authority clearance.

### **US-GAR-02: Check the Strength of a Bottle**

*As a gardener, I want to look up my bottle, so that I know its calcium concentration and whether it was estimated or titrated.*

- The gardener types the 6-character batch code printed on the label.
- The application shows the batch number, the concentration in g Ca/L (marked as estimated or titrated), and the production date.

**Future feature: QR code scanner.** A later version may let the gardener scan a QR code on the label instead of typing the batch code. It is not part of the thesis version.

### **US-GAR-03: Calculate a Dose**

*As a gardener, I want to enter my water volume and get the amount of product to add, so that I mix it the same way each time and lower the risk of leaf burn.*

- **Titrated batch.** For a batch of 12.76 g Ca/L, the choice "Tomato (research trial dilution 1:500)", and 1.5 L of water, the application shows: "Add 3 mL of Eggsfert liquid to 1.5 L of water (1:500, about 25 mg Ca/L)."
- **Estimated batch.** For the same target, the application first raises the estimate by 15% and then rounds the dose down. The result is 2.6 mL in a final volume of about 1.5 L, for a measuring step of 0.1 mL.
- For an estimated batch, the dose is calculated from the target calcium concentration. A titrated batch uses the fixed 1:500 recipe.
- The application states that the dilution is untested. It shows no crop recommendation until trials support one.

Figure 2 shows the two ways a dose is found.

**Figure 2**

*How a Dose Is Found*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 60, "rankSpacing": 32, "padding": 14, "wrappingWidth": 230, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TD
    A("Gardener enters the batch and water volume"):::ext --> Q{"How is the<br/>batch marked?"}:::ask
    Q -- "Titrated" --> T("Use the fixed 1:500 recipe"):::main --> T2("<b>Example</b><br/>3 mL in 1.5 L of water"):::strong
    Q -- "Estimated" --> E("Raise the estimate by 15%"):::main --> R("Calculate from the target concentration and round down"):::main --> E2("<b>Example</b><br/>2.6 mL in about 1.5 L"):::strong
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
```

### **US-GAR-04: Read How to Apply the Product**

*As a gardener, I want simple application instructions, so that I know when and how to spray.*

- The dilution screen shows basic advice, such as "Apply before 8:00 AM or after 4:30 PM."

**Future feature: calcium-deficiency photo guide.** A later version may show photos of blossom-end rot in tomatoes and peppers and tip burn in leafy greens. It is not part of the thesis version.

### **US-GAR-05: Use the Calculator Offline**

*As a gardener, I want to use the calculator without internet, so that I can prepare the mixture in the garden.*

- All calculations run on the phone.
- Without a connection, the application keeps its saved crop settings and lets the gardener type the concentration printed on the bottle.

---

## **5. From Objectives to Checks**

Table 4 links each objective to its stories and to what will be shown at the defense.

**Table 4**

*Objectives, Stories, and Checks*

| Objective | Stories | What will be shown |
| --- | --- | --- |
| **1. Reactor and readings** | US-OFC-01, US-OFC-02 | Readings from sensor to screen, updated at least every 5 seconds; scale zero check |
| **2. Calcium estimate** | US-OFC-03 | Correct calculation for known mass-loss steps. Accuracy is tested under Objective 4 |
| **3. Forecast and end of batch** | US-OFC-04, US-OFC-05 | Average forecast error of 15% or less at 6 hours (proposed); batch marked for review with actuators locked |
| **4 and 5. Accuracy and manual comparison** | US-OFC-06 | Entry of three titrations, automatic average error, and CSV export; completed worksheet for the five pairs |
| **6. Application** | US-GAR-01 to US-GAR-05 | Notice delivery test, batch-code lookup, and correct dose calculation. The two future features are not included |
| **7. Seedling test and dataset** | US-OFC-06, US-GAR-04 | Dataset ready for release; application advice that matches the seedling-test findings and states that no yield benefit has been shown |

---

## **6. Limits That Affect the Software**

- **Power.** The reactor has no battery. A separate 500 VA uninterruptible power supply is planned and covers about 2 to 4 hours. A longer outage stops the batch, which is then held and not used. Stored readings protect against network loss only.
- **Batch size.** One batch uses 4.0 L of vinegar in a 5.0 L vessel. Large-scale or continuous production is not covered.
- **Materials.** Only chicken eggshell and cane vinegar will be tested.
- **Product.** Eggsfert is a calcium fertilizer, not a liming agent for acidic soil.
- **Plant evidence.** The seedling test covers one crop for four weeks. It gives no data on fruit yield or blossom-end rot. Settings for other crops are for reference only.
- **Hardware.** The reactor is an indoor academic prototype. It is not weatherproof or certified for commercial production.


