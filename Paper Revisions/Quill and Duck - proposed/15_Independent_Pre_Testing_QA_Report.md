# EggsFert research QA report 15

**By 6.3 astra**

**Finalized 2026-12-24 22:39:28 Philippine Standard Time (Asia/Manila, UTC+08:00)**

**Scope** Pre-testing review of Chapters 1 to 3, feasibility studies, cost-benefit analysis and related research documents

**Review method** Independent same-model second review, followed by reconciliation against the manuscripts, primary sources and recalculated results

## 1. Decision for the research team

**Keep the revised proposal. Resolve three Chapter 3 problems before treating the protocol as ready for validation.** The latest draft correctly narrows the work to monitoring, estimates checked against laboratory measurements, and a four-week seedling study. No experimental result has failed. The team has yet to collect the data needed to judge performance.

| Decision | Assessment | What this means |
|---|---|---|
| Continue proposal development and adviser review | CONDITIONAL PASS | The research question, conditional chemistry and revised scope support further work. |
| Freeze Chapter 3 for formal validation | HOLD | Correct the sequence of calibration, reconcile the calendar and define how a prediction is scored. See B1 to B3. |
| Begin the seedling study | HOLD | Resolve the pre-test decisions, product, batch age and applicable written clearances before first use. |
| Claim verified accuracy, crop benefit, savings or deployment readiness | PENDING EVIDENCE | These conclusions require measurements, approvals or verified purchases. No adverse experimental result is inferred. |

The earlier broad failure label applied a strict document check to the whole project. This report separates those decisions. The final binary verdict concerns whether all testable manuscript requirements are satisfied at the reviewed commit. Adviser or panel approval remains a separate decision.

### What changed since the previous QA

[Report 14](14_Independent_Research_QA_Report.md#10-fixes-applied-after-the-audit) records pre-edit findings and later author corrections. Its earlier line numbers point to the prior text. This review checks the revised files directly. Both local branches contain the same fixes. Reviewing them gives one set of manuscript evidence.

- **Retain** the corrected treatment of conflicting crop studies, monitoring-only objective, analytical comparison against a recipe baseline, four-week seedling scope, and negative economic scenarios.
- **Reopen** the method dependencies and statistical decisions below. Timing, accuracy scoring and trial controls can be specified before any observations exist.
- **Keep pending** calibration results, titrations, plant outcomes, user ratings and demand measurements. Do not fill these gaps with modeled values.

## 2. Scope and evidence

| Item | Observation |
|---|---|
| Research checkout | Eggs - Research, Paper Revisions/Quill and Duck - proposed |
| Local master and docs/research-qa-fixes | Both at `50f01afd515affbb926d11b1c5897edcd0982698` |
| Remote default branch | origin/master at `fa8221a4cb946e6308ac8ccc5347f3d04c57150f`. No branch named main was returned. |
| Difference | One local commit. 13 changed files, 578 insertions and 320 deletions. |
| Chapter copies | Same SHA-256 in both files, `0374fb721933f1284fed02380a4ad89ca31e36acd6015ae7387335beff778788` |
| Limits | Research documents only. No sibling repository, firmware execution, laboratory work, physical device, external document edit or live deployment was part of this review. |

Line numbers below refer to the local commit. **CH** means [Chapters 1 to 3](02_Chapter_1-3_Final.md) and its identical [template](03_REVISED_TEMPLATE.md). **CBA** is the [cost-benefit analysis](04a_Cost-Benefit_Analysis.md). **FF**, **MF**, **OF** and **TF** mean the [financial](04b_FF_Panel_Edition.md), [market](04c_MF_Panel_Edition.md), [operational](04d_OF_Panel_Edition.md) and [technical](04e_TF_Panel_Edition.md) studies. **US** means [user stories](07_User_Stories.md). The financial study governs manuscript cost conflicts.

### Reading the evidence

A calculation can verify a numerical implication of assumed inputs. A published study can support a comparison under its own conditions. Neither establishes how this unit performs. Sensor calibration, independent laboratory assays and replicated crop experiments each answer different questions. A missing future result belongs in the pending register when the claim is appropriately limited. A contradiction in the proposed method can be resolved today.

## 3. Three blockers before formal validation

### B1. A required calibration depends on the first reaction

**Evidence** CH:487, 537-540, 1146, 1189. Report 14:83, 90, 183.

Validation Gate 3 includes a rate threshold derived from the end of a reaction and from blanks. The deployment order requires Gates 1 through 4 to close before any reaction. A blank alone cannot supply the end-of-reaction measurement. The revised sequence still depends on a result it prevents the team from collecting.

**Close when** the method distinguishes prerequisite instrument and safety checks from later tuning. List the checks possible without a reaction, the supervised commissioning observations needed to set the rate limit, and the point where the team locks the settings. Keep commissioning observations outside the 30 validation batches. Preserve the automatic actuation lockout and all applicable safety requirements.

### B2. The dates conflict with the prerequisite order

**Evidence** CH:78, 590, 602-615, 1093, 1146, 1193-1209. Report 14:179 already acknowledges schedule risk.

| Planned event | Current dates in 2027 | Conflict or limit |
|---|---|---|
| Fix settings and decide batch count | Jan 25 to 31 | Validation can start Jan 25, before the settings are necessarily fixed. |
| Run 30 validation batches | Jan 25 to Mar 7 | 42 calendar days give 33.6 hours per run including turnaround. A Feb 1 start gives 35 days, or 28 hours per run. |
| Pre-test and main seedling study | Jan 25 to 31 and Feb 1 to Mar 1 | The main study ends six days before scheduled validation completion. The chapter requires accuracy review and any necessary retuning before Objective 7. |
| Analysis and dataset release | Mar 1 to 14 | The row depends on all results. Interim cleaning can start earlier, but final analysis and release need the last valid records. |

Eight deliberately interrupted runs may save time. The actual cycle lengths, interruptions, cleaning, assay queue and reruns remain unknown. The [Silva et al. experiment](https://www.mdpi.com/2071-1050/18/3/1448) used 500 mL at 1,000 rpm for its approximately 29-hour route. It cannot establish the duration of this 4 L quiescent design. The calendar shows a dependency conflict. Whether the March defense is feasible remains open.

**Close when** one approved dependency table governs all chapters. Under the current sequential design, place settings lock before validation, complete the accuracy decision before Objective 7, and release the dataset after data checks. If the adviser permits a parallel plant study using independently titrated material, explicitly revise the dependency in the objectives, methods, gate table and schedule. Keep all safety and authorization conditions. Record the fallback if measured throughput cannot meet the dates.

### B3. The scoring rule needs a single prediction or a defined interval method

**Evidence** CH:74, 78, 459-473, 539-541, 590-592. TF:98, 237-239.

Equation 4 reports a range while retained carbon dioxide is uncertain. Objective 4 asks for mean absolute percentage error (MAPE), root mean square error (RMSE) and Bland-Altman limits of agreement. Those calculations require a defined prediction for each paired assay. The commitment to record a prediction before revealing the assay is useful, but the rule for deriving that prediction from a range is missing.

At the chapter's illustrative 5.9 g of retained CO2, the liquid term alone shifts the estimate by about **1.34 g Ca/L** at 4 L. That is about 10.5% of the nominal full-strength estimate and 17.5% of the 60% estimate. These are sensitivity calculations. The assumed equilibrium case does not establish an upper bound for every liquid, headspace and bubble condition.

**Close when** a second analyst can calculate the same result from blinded inputs. Specify all of the following before the validation runs.

1. Define the prediction time, independently measured final volume, treatment of retained carbon, point estimate and accompanying uncertainty interval. If only an interval is defensible, specify interval coverage and width and revise the point-accuracy objective accordingly.
2. Define the batch reference from acceptable triplicates, the percentage-difference denominator, and how to handle invalid, near-zero or missing values. Report failed predictions and coverage across all attempted batches.
3. Define a unit-consistent recipe baseline. If the input is grams of calcium carbonate, multiply by 40.078/100.086 to obtain grams of calcium, apply the acid limit, then divide by measured final liters. Name the metric on which the sensor must outperform that baseline.
4. Keep one independent result per batch. Report the 22 planned completed runs and eight interrupted runs separately as well as together. Predetermine the comparison between the sensor and recipe for both subsets.
5. Lock the estimator and acceptance criteria before viewing validation assays. If tuning changes after a failure, preserve the original result and evaluate the revised model on fresh independent data.

## 4. Major findings and how to close them

### M1. Distinguish retail stock from experimental dilutions

**Evidence** CH:137, 445, 535, 590, 995. CBA:72. FF:127, 184. MF:53.

These calculations assume a stock assayed at 4.5% weight per volume, a constant 4 L working volume and complete conversion for the theoretical ceiling.

| Recipe level | Working acid, % w/v | Equivalent stock per run | Theoretical Ca ceiling |
|---|---:|---:|---:|
| 60% | 2.70% | 2.4 L | 7.66 g/L |
| 70% | 3.15% | 2.8 L | 8.93 g/L |
| 80% | 3.60% | 3.2 L | 10.21 g/L |
| 90% | 4.05% | 3.6 L | 11.49 g/L |
| 100% | 4.50% | 4.0 L | 12.76 g/L |

Three working concentrations fall below the stated retail range. This is compatible with a dilution experiment if the scope separates purchased stock, laboratory test conditions and the deployment recipe. [Rahouma's Tripoli study](https://journal.utripoli.edu.ly/index.php/Alqalam/article/download/835/697/1661) reports cane vinegar by weight. It cannot establish a Philippine retail range by volume.

**Close when** the scope states what is assayed, which dilutions are experimental and how lots outside the target are handled. Constant stoichiometric ratios alone do not establish identical measured pH.

### M2. Reconcile stock demand, reserves and assay counts

**Evidence** CH:590, 596, 602, 615, 981-986, 995, 1170, 1202. FF:99-106, 125-127.

- Six runs at each of the five levels require 96 L of 4.5% stock equivalent. If five commissioning/blank and five manual runs each use 4 L of that stock, total demand is **136 L**. Combined working liquid still totals 160 L. Nine 19 L carboys supply 171 L, leaving 35 L in this scenario.
- The 30 validation batches account for 90 determinations. Five manual batches add 15. The five paired reactor runs are already among the 30. The first commissioned batch scheduled for titration, water assay, standards, blanks, spikes and repeats need their own entries. One additional triplicate commissioned batch would bring the subtotal to 108 before other quality controls.
- CH:1170 calls the program a 35-batch validation. Use 30 validation runs, five commissioning/blank runs and five manual runs consistently. Clarify that the validation dataset contains 90 individual determinations grouped into 30 triplicates.

**Close when** a table accounts for working liquid, purchased stock, dilution water, reserves, assay purposes and costs. Confirm actual recipes before changing the nine-carboy appropriation. These figures alone imply no budget shortfall.

### M3. Make the laboratory comparison reproducible

**Evidence** CH:395, 590, 596, 981-987. FF:99-106. TF:239.

The chapter appropriately describes Patton-Reeder as an adaptation. [EPA Method 215.2, sections 5.2 and 6.2](https://www.nemi.gov/methods/method_pdf/5281/) describes other indicators and a diluted analytical sample. That water method does not establish recovery in this concentrated, acidic matrix.

**Close when** a chemist-approved method states sampling time, solids separation, handling of continued reaction in interrupted samples, aliquot and dilution basis, titrant standardization, blank correction, acceptable replicate spread and spike recovery, and rules for reruns or exclusions. Link the assay to the same time as the blinded estimate.

### M4. Define how the completion forecast is judged

**Evidence** CH:76, 489-493, 590, 1069, 1093. TF:238.

The 15% forecast goal starts at two hours, but the paper leaves the forecast time, independent completion reference, denominator and batch-level success rule open. An interrupted batch has no observed natural completion. Scoring a model against its own endpoint can make apparent accuracy misleading.

**Close when** the method fixes forecast checkpoints, names the independent observed endpoint, distinguishes total duration from remaining time and defines aggregation, late forecasts and timeouts. Exclude deliberately interrupted runs from ordinary completed-time error unless a justified censored analysis is used. Retain them in the concentration study. Report how many runs were eligible and how many generated a usable forecast.

### M5. Analyze matched manual comparisons as a pilot

**Evidence** CH:80, 596. TF:240.

Five manual and five reactor runs share matched source lots. An ordinary two-sample variance-ratio F test assumes independent samples. Brown-Forsythe alone does not account for matching. Square roots of critical variance ratios are observed rejection cutoffs. They do not establish statistical power. TF calls for a demonstrated reduction while the chapter proposes a comparison. See the [discussion of paired and independent variance tests](https://jaqm.ro/issues/volume-13%2Cissue-2/pdfs/3_BE_AN_DE_PA_.pdf#page=2).

**Close when** the method preserves pair IDs, reports paired differences in time, labor and concentration, and treats dispersion as descriptive unless a justified paired variance method is specified. Separate concentration in g/L from recovered mass in g. Record the observed direction even if variability increases.

### M6. Separate a fixed research dilution from guarded dosing

**Evidence** CH:124, 497-501, 603-610. TF:162-174. OF:117, 127. US:183-184.

At zero background calcium, 3 mL of 12.76 g/L stock in 1,500 mL water gives 1,503 mL final liquid at **25.47 mg Ca/L**. That correctly describes a fixed 1:500 ratio. For that same final volume and target, Equation 8 with the 1.15 multiplier gives **2.61 mL before rounding down**. US:184 requires a concentration calculation, so a fixed-ratio example alone cannot verify the calculator.

**Close when** the two cases have separate acceptance examples. Specify initial water versus final volume, water calcium, titrated versus estimated stock, dispenser step and handling of zero or infeasible doses. No crop target is approved in this study. The 14.9% calculation in section 6 concerns an assumed error distribution. Leaf injury remains unmeasured.

### M7. Reconcile the comparator and its intended use

**Evidence** CH:606, 992. CBA:300, 316, 735. FF:110, 265, 576. MF:218. TF:174, 242.

The papers use 3.0% calcium, 30 g/L and PHP 960/L to derive PHP 32/g. The [manufacturer's CalBor Supreme page](https://nutrihydro.com/nutrihydro-calbor-supreme/) lists **2.85% calcium**, describes reproductive-stage foliar support and identifies PHP 960 for one liter as a field-trial price. The actual research lot, percentage basis and regular price remain unverified. The public page alone cannot establish whether the team has a different formulation.

If 2.85% means weight per volume, the corresponding figures would be 28.5 g/L, PHP 33.68/g and about 56.89 mg Ca/L for 2 mL in 1 L of zero-calcium water. A weight fraction requires density for conversion. These are sensitivity checks only.

**Close when** the team records the label, percentage basis, lot, pack size, dated ordinary purchase evidence and suitability for seedlings. Describe T2 as a formulation comparator unless a positive response at this stage is justified. Boron and other formulation differences remain confounders. Update the cost and trial tables together.

### M8. Complete the pre-test and batch custody rules

**Evidence** CH:602-613, 1202-1205. MF:253. OF:117, 213. TF:242.

- The protocol covers the case where only 1:500 passes. It gives no decision if none pass, the control is injured, or 1:500 fails while another strength passes. A failed dilution could remain assigned to T3.
- CH specifies one finished batch. MF says the trial consumes all output. Account separately for the selected lot, unused material, blanks, interrupted batches and assay waste.
- Under the current schedule, a Jan 24 batch used after a Feb 1 transplant would be 32 days old at the fourth application on Feb 25. This exceeds OF's own proposed 30-day limit if the same lot serves both studies. The limit itself lacks product-specific stability evidence in this pack.

**Close when** the decision tree stops or defers the study if no acceptable strength exists, excludes failed treatments, addresses control failure and non-monotonic results, and specifies how a changed T3 affects analysis. Identify the lot, storage evidence, rechecks and disposition. Do not extend an unverified shelf life to fit the calendar.

### M9. Define the experimental unit and primary time point

**Evidence** CH:604-614. TF:242.

Ten blocks and 50 pots give ten plants per treatment. Repeated scores on one plant are correlated. Blocking addresses spatial differences but does not automatically model time. TF's phrase “every plant” also needs a stated scope for the control and commercial arms. See [Penn State's repeated-measures guidance](https://online.stat.psu.edu/stat502/Lesson11).

**Close when** the analysis identifies a primary endpoint per plant or explicitly models repeated measures. One option for adviser review is maximum injury per plant over a prespecified period, day-28 growth outcomes and descriptive weekly plots. Define missing plants, tied scores, planned comparisons and multiple testing. Keep treatment tolerance, route comparison and yield claims separate. One product lot limits generalization across batches.

### M10. Bound the pH inference and manual release procedure

**Evidence** CH:110, 137, 497, 858, 873, 1065. OF:112-115. TF:135-136, 195.

Ideal buffer arithmetic gives pH 5.509. Substituting the stated ionic strength of about 0.955 M into Davies gives about 5.403. [EPA Method 1627, discussion of activity coefficients](https://www.epa.gov/sites/default/files/2015-08/documents/method_1627_2011.pdf#page=35) describes customary accuracy to about 0.5 M. The adjusted value and predicted 5.16 at stronger acid are extrapolations. Neither guarantees an actual endpoint or margin.

CH and TF distinguish administrative completion from valve permission. OF's manual bypass step follows recorded completion. That sequence needs an explicit independent release check because completion alone does not enforce the physical valve conditions.

**Close when** the model is labeled illustrative and the manual procedure explicitly requires recorded, valid, calibrated checks against the project's pH floor of 5.20, temperature below 45 °C, readiness and fault conditions before release. Missing or invalid evidence must keep the batch on hold. Preserve monitoring-only operation and automatic actuation lockout.

### M11. Make written permissions part of the schedule

**Evidence** CH:564, 602, 619, 1201-1206. MF:37, 248, 253. OF:228. CBA:633.

The feasibility studies require an answer from the Fertilizer and Pesticide Authority (FPA). The chapter schedules an inquiry without listing the reply as a predecessor to first use. [FPA's explanation of Section 9](https://fpa.da.gov.ph/department-circular-no-1-series-of-2022-approved-by-sec-dar/) covers use. Its [Citizen's Charter](https://fpa.da.gov.ph/wp-content/uploads/2024/05/FPA-CC-2024.pdf#page=13) discusses registration-related trials. The exact status of this internal screenhouse study remains open.

**Close when** the schedule identifies a written determination and any applicable authorization before the first covered activity, including the pre-test. Record university ethics clearance, council endorsement and consent as prerequisites for applicable human-participant work. Leave unknown clearance numbers pending. An inquiry or visit does not establish approval.

## 5. Report 14 reconciliation and paper-by-paper impact

The earlier reviewer recorded five blockers, 25 major findings and 17 minor findings before editing. The table tracks those original IDs. The B and M numbers elsewhere in this report are new. “Retain” means the observed document change is useful. It does not certify empirical success.

| Report 14 IDs | Revised evidence | Disposition |
|---|---|---|
| B1, M14-M17 | CH:14, 17, 185, 191, 232, 353 | Retain the mixed evidence, narrower acid and substrate claims, national waste scope and filter limitations. Qualify remaining extrapolations below. |
| B2, M10, M25 | CH:124, 501. TF:164-174. US:183-184 | Risk arithmetic and fixed dilution improved. Reopen calculator consistency under M6. |
| B3, M11-M12 | CH:84, 141, 600-614 | Fruiting in undersized pots was removed from the present study. The new seedling test cannot establish yield, rot prevention or value retention. See M7-M9. |
| B4 | CH:63, 110, 406, 1146 | Retain monitoring and estimation as the objective. Actual automation remains gated. |
| B5, M1 | CH:445, 451, 1069, 1189, 1193-1209 | The schedule and uncertainty are visible. Sequence and throughput remain open under B2. |
| M2-M3 | CH:477-493 | Reference-temperature time and separate single-resistance cases are now explicit. Evaluate ETA under M4. |
| M4-M6 | CH:471-473, 487, 497, 537 | Retained gas, endpoint selection and lot acidity are addressed in part. B1, B3 and M10 remain. |
| M7-M8 | CH:95, 100, 467 | Manual room readings and a supported-weight decision now appear. Actual readings, loaded weight and replacement consequences remain pending. |
| M9, M13 | CH:537, 590, 1146 | Keep the five levels, blinded recording and recipe comparator. Resolve B1-B3 and M1-M3. |
| M18-M19 | CH:320, 344, 1369 | Revised author names match the selected metadata checks. Whole-bibliography clearance remains unverified. |
| M20 | CH:602. MF:37, 248, 253 | Retain written inquiry. Specify the decision dependency under M11. |
| M21-M24 | CBA:19-21, 365, 587-607. FF:23, 448-455 | Negative cases and conditional valuation verified arithmetically. Verify real prices and demand separately. |
| Minor 1-5 | CH:1255, 1269, 1275, 1357. MF:388, 394 | Selected author, page, article and DOI corrections confirmed. Independent clearance of both government links and every APA field remains UNVERIFIED. |
| Minor 6-10 | CH:40, 133-135, 395, 479 | Revised attribution, hypothetical duck thickness, method adaptation and project temperature limit observed. Assay qualification remains open. |
| Minor 11-12, 17 | CH:556-564, 588, 619 | The 2.51 threshold is a proposed team decision. Adviser confirmation, ethics record and visit evidence remain pending. |
| Minor 13-16 | CH:858. TF:136, 195. US:29, 113. OF:105. CBA:100, 581, 608 | Completion and drain permission are distinguished. Label 2.0 h as sensitivity throughout, since OF starts at 2.17 h. Retain dated wage assumptions. |

### Remaining editorial and source issues

| Location | Priority | Required revision or boundary |
|---|---|---|
| Cover:2-6 and CH:63, 74, 116, 133, 137, 1193 | Major | Clarify that automated concentration measurement is a design goal based on indirect estimation. Change completed-validation wording to planned chicken-only validation. Seek adviser agreement on the title. |
| CH:191, 220, 353 | Major | Isolated quail salt yield and crystallinity cannot establish purity or reactor conversion. A calcite-powder study cannot define this reactor's acid limit. Bound novelty claims to the literature actually searched. |
| CH:80, 596. OF:105. CBA:581, 608. FF:463 | Minor | Distinguish the 1.5 h optimistic benchmark, 2.0 h sensitivity and 2.17-2.75 h itemized staffing estimate. |
| CBA:21, 594, 606. FF:451 | Minor | Label the two yield bases in headline comparisons. The differing 76% figures are reconcilable. |
| CH:983-995. FF:99-113. [Hardware literature](05a_Literature_Studies.md):151. [Hardware specification](05b_IoT_Hardware_Specification.md):23 | Follow-up | Carry any approved equipment, stock, assay and trial changes into the materials tables. No installed hardware claim was independently checked. |
| [Multi-species study](05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md):22, 61-63 | Minor | Refresh scenarios after any comparator revision. Keep quail and duck conditional. Line 22 has a Markdown hard break flagged by Git. |
| Proposal 01, appointment 06, trackers 08 and 08a, reports 09-14 | Preserve | Historical records were left unchanged. The empty 04 placeholder is not the feasibility study. Use 04a through 04e. |

## 6. Independent calculation receipts

### Science and measurement

| Claim and location | Inputs and independent result | Status |
|---|---|---|
| Limiting reagent, CH:445-451 | Carbonate = 134.2 × 0.95 / 100.086 = 1.273805 mol. Acid = 180 / 60.052 = 2.997402 mol. The smaller of carbonate and half the acid is 1.273805 mol. | Verified conditional math |
| Calcium, CO2 and acid, CH:451 | Multiplying that extent by 40.078 and 44.009 gives 51.05154 g Ca and 56.05886 g CO2. The ideal residual acid is 27.01098 g. At exactly 4 L, calcium is 12.76288 g/L. | Verified ceiling. Actual conversion, gas escape and final volume pending. |
| pH, CH:497 | With extent x and initial acid a, 4.756 + log10(2x / (a - 2x)) gives 5.50912. | Bounded by model assumptions. See M10. |
| Kinetics, CH:477-493 | Differentiating the integrated time gives (a + 2bX)/(1 - βX). Equation 7 uses the corresponding single-resistance shape and reference-time accumulation. | Algebra consistent for the stated cases. Dominant resistance, activation energy and ETA accuracy remain unmeasured. |
| Filter uncertainty, CH:483-487 | Iterating the stated covariance recurrence 1,000 times from identity with q = 10⁻⁶ and R = 0.04 gives rate SDs of 17.1944 g/h at 2 s and 21.8515 g/h at 60 s. | Verified numerical model. Neither value measures live noise. |
| Error illustration, CH:501 | For centered Gaussian error relative to true concentration, σ = 0.10 × √(π/2). The tail below 1/1.15 - 1 gives 14.9003%. | Bounded. A 10% mean error alone cannot guarantee a per-batch limit. |
| Plant observations, CH:612 | Even with zero injuries above the cutoff in ten independent plants, the one-sided exact 95% upper bound on the event probability is 1 - 0.05^(1/10) = 25.9%. | Hypothetical illustration. Report observed tolerance under test conditions and retain uncertainty. |

### Ledger 1. Research affordability

FF:57-81, 95-113 and 123-138 supply the itemized costs. Independent sums give PHP 12,246.00 for hardware, PHP 2,342.00 for calibration, PHP 7,450.00 for analytical validation, PHP 2,470.00 for the seedling test and PHP 5,566.32 for nine carboys. Software is budgeted at zero. The A1-A6 subtotal is PHP 30,074.32.

Subtract PHP 2,500.00 in-kind glassware before computing the 10% contingency of PHP 2,757.43. Gross cost is **PHP 32,831.75**. Net cash is **PHP 30,331.75**. Against the stated PHP 32,500.00 funding, headroom is **PHP 2,168.25**. After the PHP 1,242.50 kit, unused contingency is PHP 1,514.93. Headroom and remaining contingency are separate. Funding commitments, invoices and any revised validation costs remain unverified.

### Ledger 2. Conditional deployed-unit economics

**Inputs** FF:181-190, 212-220, 250-261, 303-313, 434-455. CBA:336-342, 587-607. One unit, 24 batches annually, five years, 10% discount, zero salvage, PHP 14,588 upfront and PHP 420 replacement in year 3. The economic scenario assumes full use, PHP 32/g comparator value and 60% value retention. The fiscal scenario assumes zero municipal receipts.

| Calculation | Independent result | Interpretation |
|---|---:|---|
| Fixed cost plus variable cost | PHP 5,209.28/year + PHP 385.8911/batch | Includes 1.5 hours of imputed labor at PHP 755 per eight hours. This is an optimistic workload. |
| Annual economic cost / cash outlay | PHP 14,470.67 / PHP 11,073.17 | Economic cost includes PHP 3,397.50 imputed labor. |
| Annual gross / net economic benefit | PHP 23,526.24 / PHP 9,055.57 | Based on the published acid-capacity convention. |
| Five-year total cost of ownership | PHP 87,361.33 | Undiscounted, including replacement. |
| Economic net present value (NPV) | **PHP 19,424.19** | Conditional value of displaced product. |
| Barangay fiscal NPV | **-PHP 56,879.56** | Cash cost if no prior purchases are displaced. |
| Discounted benefit-cost ratio / internal rate of return | 1.27845 / 54.6277% | Economic stream only. |
| Simple / discounted payback | 19.33 / 22.19 months | Linear interpolation within the recovery year. |
| Operating / NPV break-even | 8.76 / 15.38 batches per year | At constant cost and full use, equivalent to 9 and 16 whole batches respectively. |
| Minimum retained value / utilization at base retention | 46.93% / 78.22% | Separate thresholds with the other input held at its base value. |

**Reproduction rule.** Let A be the sum of (1 + r) raised to -t for years 1 through 5. Economic NPV equals annual net benefit times A, less upfront capital and 420 / (1 + r)³. Fiscal NPV applies the same rule to negative annual cash outlay. Divide discounted gross benefits by discounted total costs for the benefit-cost ratio. Solve for the rate giving zero economic NPV for the internal rate of return. Use unrounded values before displaying cents.

| Sensitivity | Recomputed economic NPV | Reading |
|---|---:|---|
| Exact 134.2 g shell ceiling | PHP 19,417.79 | PHP 6.40 below the published headline using 85% of acid capacity. |
| 85% of shell ceiling | PHP 6,041.30 | Still positive in the base case. |
| 76% of shell ceiling | -PHP 1,984.58 | Using the paper's slightly larger 51.0552 g proxy gives -PHP 1,979.72. CBA:594 discloses both bases. |
| Combined higher costs, headline yield | PHP 3,048.27 | PHP 19,330.50 capital, PHP 16,133.88 annual cost, four PHP 1,681 probe replacements in years 1-4 plus year-3 solenoid. Switching retention 57.95%. |
| Combined higher costs, 85% shell conversion | -PHP 10,334.61 | Lower conversion reverses the investment result. |
| One garden uses 15,600 L of 48,096 L produced | -PHP 40,832.16 | Assumes 24 batches and zero benefit on surplus. |
| Production matches that garden's demand | -PHP 17,111.52 | Uses 15,600 / 2,004 = 7.7844 annual batch equivalents. The displayed 7.8 is rounded. |

**Decision implication.** The positive economic case depends on real substitution. CBA:365 reports zero verified baseline buyers. At 1:500, the upper single-garden scenario absorbs about 32.4% of output, well below the modeled 78.2% threshold. A later crop-response ratio, even if measured, cannot alone establish purchase displacement. Obtain garden demand, purchase history, repeat pricing and measured labor before recommending deployment. The six-unit scenario is illustrative.

## 7. Literature and metadata checks

The review compared DOI strings in the 18 documents numbered 01 through 08a. Duplicate links were counted once. The previous revision had **88** unique DOIs and the local revision has **89**. A fresh OpenAlex lookup returned all 89 with no retraction flags. The earlier Crossref check in this review found 88 records. The added DOI, [Farasat Memar and Manteghian](https://cpd.usb.ac.ir/article_8752.html), resolves via the publisher and [OpenAlex](https://openalex.org/W7106560214) despite a Crossref 404. CH:1255 matches that article's bibliographic details.

| Check | Observed support | Boundary |
|---|---|---|
| CH:17, 124, 353 | [Karlsons et al.](https://www.mdpi.com/2223-7747/12/8/1640) reported no benefit on the specified outcomes. [Wu et al.](https://www.mdpi.com/2311-7524/11/8/986) reported tomato yield and quality gains with calcium chloride. | Different formulations and conditions. The evidence supports mixed results. |
| CH:185, 191, 220 | [Silva et al.](https://www.mdpi.com/2071-1050/18/3/1448) used a stirred route. [Menglieva et al.](https://www.bio-conferences.org/articles/bioconf/pdf/2024/01/bioconf_msnbas2024_04001.pdf) used 10% acid for quail and reported 76% isolated product yield. The [calcite study](https://cpd.usb.ac.ir/article_8752.html) used powder, 35-50 °C and 5-30% acid by weight. | These studies cannot establish this unit's runtime, chicken-shell conversion or operational acid limit. |
| CH:14, 35, 135 | [PSA annual figures](https://psa.gov.ph/sites/default/files/infographics/2025_L%26P_Annual_Infographics_March2026.pdf) support the national egg-production figure. [Kalaycı et al.](https://www.nature.com/articles/s41598-025-87786-y) summarize shell composition from earlier sources. | Local recoverable supply and actual carbonate content require local records or assays. |
| CBA:100, FF:218-219 | [NCR wage schedule](https://nwpc.dole.gov.ph/ncr/) supports the PHP 755 non-agriculture benchmark effective September 26, 2026. | Distinguish the wage reference date from the August price base. Applicability to actual staffing remains an assumption. |

Searches used exact DOIs, paper titles, product name, method numbers and official agency records. Primary sources were preferred for disputed claims. DOI resolution and a negative retraction flag do not establish that a citation supports every sentence. Full APA parity, every full text, all corrections and errata, and the uniqueness of the research gap remain **UNVERIFIED**. This was a targeted review.

## 8. Evidence still to collect

These are future deliverables. The absence of data at this stage is expected.

| Stage | Evidence to retain | What it can establish |
|---|---|---|
| Before commissioning | Approved method and roles, supported mass, instrument checks, ambient readings, containment and applicable safety sign-offs | Whether commissioning can proceed under supervision |
| Commissioning | Blank and reaction logs, evaporation and gas-retention uncertainty, calibrated sensor behavior, complete cycle duration and logging coverage | Settings that can be locked for independent evaluation |
| Validation | Blinded estimates, time-matched assays, quality-control records, missing estimates, forecasts and analysis by batch | Accuracy and applicability across the tested range |
| Manual comparison and user acceptance | Matched lot records, complete labor logs, approved questionnaire, consent and results by respondent group | Pilot comparison and usability for the sampled participants |
| Seedling study | Written permissions, product lot and stability evidence, water analysis, assigned treatments, actual dose per plant, injury and growth records | Short-term observations for the tested seedlings and lot |
| Future work | Full-season trials, verified replacement purchases, additional species-specific studies and deployment approvals | Yield, blossom-end rot, economic substitution and any broader use |

## 9. Independent QA checklist and receipts

The same-model reviewer received the user requests and research location without the first reviewer's findings. The reviewer returned a separate checklist and evidence before this report was finalized. Both reviews independently identified B1-B3. The second review also drew attention to forecasting, the matched-pair analysis and prospective wording. The combined findings above include additional source and financial checks. The strict verdict below applies to the current written protocol.

### Explicit requests

| Question | Answer | Receipt |
|---|---|---|
| Did the review stay in the requested research checkout? | YES | Only the research checkout supplied repository evidence. Public sources were used for factual checks. |
| Were both local branches and the remote baseline compared? | YES | Matching local commits and distinct remote commit in section 2. |
| Was Report 14 checked against the revised files? | YES | Sections 3-5 identify the source lines and distinguish the pre-edit assessment. |
| Was the missing experimental data treated as pending? | YES | CH:1193 and section 8. No measured outcome was invented. |
| Did an independent same-model reviewer complete a blind review first? | YES | The reviewer returned the findings, calculations and verdict before finalization. |

### Consistency and safeguards

| Question | Answer | Evidence |
|---|---|---|
| Are the chapter copies identical and historical records preserved? | YES | Matching file hashes and scoped Git comparison. |
| Does the current scope distinguish monitoring from automatic actuation? | YES | CH:63, 110, 1146. Implementation remains outside scope. |
| Is the calibration order executable as written? | NO | B1 |
| Do all scheduled milestones follow their stated prerequisites? | NO | B2, M11 |
| Are concentration predictions and completion times independently scorable? | NO | B3, M3-M4 |
| Do the stock, assay and comparison plans reconcile? | NO | M1-M2, M5 |
| Do the user story and guarded calculator specify the same computation? | NO | M6 |
| Is the comparator basis established for pricing and seedling use? | NO | M7 |
| Does the plant protocol cover adverse outcomes, timing and repeated scores? | NO | M8-M9 |
| Is manual release explicitly conditional on valid readings in the release step? | NO | M10 |
| Do core mathematical and financial results reproduce on their stated bases? | YES | Section 6 |
| Did the current DOI set return OpenAlex records without retraction flags? | YES | Section 7 |
| Is every citation independently cleared for metadata and claim scope? | UNVERIFIED | Targeted review only. |

### Command receipts before report creation

Commands ran in the research repository unless the active manuscript folder is indicated. Inline Python checks used the source lines and arithmetic documented in sections 4, 6 and 7.

| Command | Exit | Observation |
|---|---:|---|
| `git status --short` | 0 | Clean before report creation. |
| `git diff` | 0 | No working-tree diff. |
| `git branch -avv` | 0 | Two local branches, master ahead by one. |
| `git ls-remote --symref origin HEAD 'refs/heads/*'` | 0 | Only master returned as a remote branch. |
| `git rev-parse master docs/research-qa-fixes origin/master` | 0 | Commit IDs in section 2. |
| `git diff --exit-code master docs/research-qa-fixes` | 0 | No differences. |
| `git diff --stat origin/master master` | 0 | 13 files, 578 insertions, 320 deletions. |
| `git diff --check origin/master master` | 2 | One pre-existing Markdown hard break at 05c:22. Formatting only. |
| `git ls-files '*package.json' '*pyproject.toml' '*Makefile' '*requirements*.txt'` | 0 | No matching application test manifests. |
| `Get-FileHash 'Paper Revisions/Quill and Duck - proposed/0[23]_*.md'` | 0 | Matching chapter hashes. |
| `python -X utf8 -B -` | 0 | In-memory calculations, itemized sums, unique DOI comparison and OpenAlex flag checks. |

## 10. Handoff for the next review

1. **Methodologist and adviser** should settle B1-B3 and M4-M5 first. Request a single dependency table and a mock scoring example with clearly labeled illustrative inputs. No measured result is needed to resolve the logic.
2. **Laboratory and plant reviewers** should check M1-M3 and M6-M11 against the same sample, lot and calendar. Require a defined outcome for an invalid result or a failed pre-test.
3. **Feasibility reviewer** should reconcile stock, comparator, labor and demand assumptions with FF as cost authority. Show both economic benefit and municipal cash cost.
4. **Final checker** should reopen the revised lines, compare both chapter copies, rerun the numerical checks and record the new commit or file hashes. Leave genuinely future results in the evidence register.

**CONDITIONAL PASS for continued proposal development and adviser discussion.** The missing experimental results have no adverse score.

**Readiness to execute the protocol as written | FAIL**
