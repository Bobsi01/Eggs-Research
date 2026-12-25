# 18. Independent final QA of the research revisions

**Review target** `docs/research-qa-fixes` at `abfd47bf6232ed3b6b3d102ec886b6b85392d01f`, compared with `78c58061d9f6b475392710b73affb0296c628426`. Historical baseline `b24bddc`.

The question is whether two readers following the proposal would calculate the same quantities, reach the same decision and find support for the cited statements. This review covers the written methods and the papers. Future observations, pending approvals, software behavior and implementation are outside the verdict. No study data were requested or generated. Numerical counterexamples below are logical checks only.

A second reviewer received the requests and paths without the first reviewer's conclusions. Each retained finding was checked against the cited text or recalculated. Report 16 and the commit description were treated as claims. File numbers refer to this folder at the reviewed commit. Every line cited in 02 also applies to 03.

## 1. Checklist set before the diff

### Explicit requirements

| Question | Result | Evidence |
|---|---|---|
| Was the latest local revision compared with its parent? | YES | Section 2. The parent is the earlier review target. |
| Were 02, 02a, 03, 04a to 04e, 05, 05a to 05c, 07 and the QA reports covered? | YES | Sections 2 to 6. The cover was unchanged. |
| Do the nominal reaction, dilution and assay calculations reproduce? | YES | Section 4, subject to the stated inputs. |
| Are the sampling basis, correction and independent endpoint reproducible? | NO | H1, H3, H6. |
| Do the sample counts, exclusions, comparisons and pass rules agree? | NO | H1 to H4, M4 and M5. |
| Are dates internally ordered after the revision? | YES | 02:1225–1237. Final analysis now follows validation. |
| Are capacity and prerequisites specified for each permitted route? | NO | M1 and M2. |
| Do headline base costs reproduce? | YES | Section 4. |
| Do financial decisions and comparator claims follow from the assumptions? | NO | H5 and M6 to M8. |
| Do the checked citations support the precise claims? | NO | M9, M10 and section 5. |
| Was every reference's metadata and every citing sentence independently verified? | UNVERIFIED | Section 5 records access limits by source. |
| Were all earlier findings revisited or referred for a decision? | YES | Section 6 covers all 21 items in report 15 and 20 in report 17. |
| Are the closure claims in report 16 accurate and complete? | NO | 16:35–55, 413–445, 469–481 compared with sections 3 and 6. |

### Preservation and regression checks

| Question | Result | Evidence |
|---|---|---|
| Are 02 and 03 byte-identical? | YES | Matching SHA-256 below. |
| Are 01, 06, 08, 08a and 09 to 15 unchanged since b24bddc? | YES | Empty comparison below. |
| Did the revisions avoid introducing inconsistent decision rules? | NO | Especially H2, H3 and H4. |
| Was the review limited to documents, with no edits to the thesis or earlier reports? | YES | Only this new report was written. |

## 2. Repository receipts

Commands run from the research repository. Each completed with exit code 0. The first two produced no changes before the report was written.

```powershell
git status --short
git diff
git rev-parse HEAD HEAD^
git diff --stat 78c5806 abfd47b
git diff --check 78c5806 abfd47b
git diff --exit-code b24bddc abfd47b -- '*/01_*' '*/06_*' '*/08*' '*/09_*' '*/1[0-5]_*'
git ls-tree -r --name-only abfd47b -- 'Paper Revisions/Quill and Duck - proposed/'
Get-FileHash 'Paper Revisions/Quill and Duck - proposed/0[23]_*.md' | Format-List Hash
```

The diff reports 15 files, 984 insertions and 357 deletions. It includes report 17 and the repository map. The protected comparison and whitespace check produced no output. Both chapter hashes were `14D334606F9C3CE4F4ECC0603E37047157EDA0D9C1355046D3001E993FEDD369`.

## 3. Findings by severity

High findings can change the study decision or the quantity being evaluated. Medium findings affect reproducibility, source support or interpretation. Low findings are local corrections. IDs in this section are specific to report 18.

### High

#### H1. Objective 3 defines two different success criteria

**02:76, 596, 04e:238, 07:116.** The objective says “required to fall within 15 percent of the observed total time”. The analysis uses “mean absolute percentage error ... at the 6 h checkpoint”. With 21 exact forecasts and one 100% error, MAPE is 4.55%. The average passes while one forecast plainly exceeds 15%.

**Correction.** State the same aggregate criterion in the objective and analysis. Use total time from the start, MAPE at 6 h at most 15%, at least 20 of the 22 planned runs scoreable, and the prescribed last pre-finish forecast for early finishes. Identify any individual tolerance separately.

#### H2. A repeat can change which batches count toward accuracy

**02:590, 592(g), 594, 598, 605.** Five full-strength batches serve two objectives. A measuring-system failure “is not repeated”, an invalid reference “is not replaced”, yet if either comparison arm is lost “both arms are repeated once from a new shared lot”. A manual-only spill would also create another automated observation. The choice of observation can affect the 27-pair minimum and three-failure limit.

**Correction.** Assign each original batch an accuracy ID and a separate pair ID. Preserve the original accuracy outcome. Only an eligible outside fault permits one accuracy replacement. Mark other repeats as comparison-only and specify when one repeat satisfies both rules. Recalculate the pair count, confidence interval and descriptive-only cutoff separately for each outcome, including cycle time after timeouts.

#### H3. The reference time and volume can refer to different stages

**02:114, 471, 592, 596, 605, 897 and 04e:136.** The operator uses an “hourly weight log”, the reviewer looks for loss below a limit for “the full dwell period”, and the described candidate dwell is 300 seconds. Hourly observations cannot resolve five minutes. A rolling one-hour change updated every minute could do so, but the text does not choose a calculation. The estimate uses “measured final liquid volume” even though shell remains in the liquid for two more hours. Adding samples back cannot adjust for evaporation or further reaction during that hold.

**Correction.** Define the independent reference window, update interval, missing-reading rule, dwell and timestamp at its end. Distinguish this from the candidate signal. Specify how to determine liquid volume immediately before the first sample for both the estimate and recipe baseline. Record later filtered recovery separately and match its concentration to that same recovery time.

#### H4. The rule suppressing growth comparisons uses the wrong sample size

**02:619, 633, 636.** “Each paired comparison uses the blocks that are complete for its two treatments” but “With only eight complete blocks and ten treatment pairs, this follow-up cannot reach 0.05”. If only T2 is missing in two blocks, eight blocks are complete overall while T4 and T1 remain paired in ten. The minimum two-sided exact signed-rank probability for ten nonzero differences is 2/1024 = 0.001953, below the first Holm threshold of 0.05/10 = 0.005. For eight it is 0.007813.

**Correction.** Choose common or pair-specific blocks consistently. With pair-specific blocks, use each contrast's nonzero count, retain the prespecified family and apply Holm to valid exact probabilities. Recompute the family for the four-treatment branch. State how zeros, tied ranks and untestable comparisons are handled.

#### H5. The stated financial gate can pass a loss-making scenario

**02:542, 605, 04a:586, 607, 655, 04b:453, 471 and 04d:179.** “>= 54.8%” is applied to “2.5–2.75 h/batch” with a dehydrator. At 2.5 hours the switching point is 54.8412%. At 2.75 hours with the same equipment it is 56.2853%. The proposed lower threshold produces five-year NPVs of −PHP 61.19 and −PHP 2,207.73 respectively. The second difference is more than rounding.

**Correction.** Compare unrounded NPV with zero using the chosen staffing and equipment. If approvals use tenths of a percent, round minimums upward to 54.9% and 56.3% respectively. Keep the separate full equipment case at 58.0%. Apply the same convention throughout the feasibility papers.

#### H6. Calibration and scoring use different mass balances

**02:457, 471, 473, 539, 590–592.** Equation 2a defines G = L − E − A − O + I − D. Equation 4 uses G + R. Yet the commissioning residual is calcium expressed as equivalent CO₂ mass T minus “evaporation-corrected mass loss”, or T − (L − E). Substitution gives T − A − O + I − D even on the calibration observation. Unless these extra terms are zero, they are counted twice. The statement “R(t) is therefore measured” also overlooks background calcium and drift.

**Correction.** Use the same basis throughout. Either fit a combined empirical residual to L − E and score on that basis, or fit T − G and specify point corrections for every term in G. Distinguish the fixed residual from physical retained carbon. Define treatment of negative or excessive residuals. No measured value is needed to resolve the algebra.

### Medium

#### M1. Schedule capacity depends on how the two-hour hold is counted

**02:596, 1230, 1252 and 16:436, 449.** The second sample comes “two hours after the accuracy sample while the shell is still in the liquid”. The stated “25.6 h or less” allows eight hours per run for turnaround. If the hold is additional, the reaction budget is (1,008 − 30 × 8 − 22 × 2) / 30 = 24.13 h. If already included, 25.6 h is correct.

**Correction.** Show the time from charge through the second check, emptying and recharge. Count each interval once and account for repeats separately.

#### M2. Site prerequisites disagree

**02:554, 564, 609, 1245–1247, 04e:61 and 16:15.** Installation is “strictly conditional” on endorsement, a future agreement and signed consent in 02:564. The installation row omits the latter two. The technical paper also requires “experimental validation gates”. The nursery may be on campus or in the barangay, yet report 16 excludes the seedling work from the effect of local permission.

**Correction.** Separate campus and barangay nursery work, participant activity, installation, public use and transfer. For each, state the prerequisites and what moves if delayed.

#### M3. Stock, blank and water assumptions do not cover every allowed lot

**02:137, 590, 598, 1019, 04a:119, 04b:127 and 16:285.** “24 L in all” assumes 4.5% stock. Using permitted 4.0% stock for the first three levels requires 6 × (2.70 + 3.15 + 3.60) = 56.7 L instead of 50.4 L. With the upper levels unchanged, validation uses 102.3 L stock and 17.7 L water. Including the other 40 L gives 142.3 L used and 28.7 L spare. Also, “5 blanks” would supply no shell runs for the residual or plant batch.

**Correction.** Label 136 L and 35 L as nominal. Allocate both blank and shell runs within commissioning. Specify how water calcium mass is subtracted from the reference for each charge, separately from the reagent blank. Convert the quantification limit to the original stock basis for each dilution.

#### M4. The recording procedure omits eligible batches and paired outcomes

**07:43, 143–144, 223 and 02:590–596, 605, 644.** “Given a completed batch” covers at most 22 planned completions. Eight deliberate stops count for accuracy, as do usable observations at timeout. These are excluded from completed product. “Triplicate titration entry” and the export description do not say where paired lot, labor, duration and recovered volume are recorded.

**Correction.** List all eligible observations separately from product release. Name the study record or external worksheet combining IDs, exclusions, paired outcomes, variance and denominators.

#### M5. The assessment instrument and decision cover different characteristics

**02:588, 1127.** The cutoff of 2.51 applies to “every evaluated characteristic” in each panel. The administration list omits performance efficiency, maintainability and flexibility, and adds “overall satisfaction”. Readers cannot identify every required mean.

**Correction.** Map each item to its panel, characteristic, weight and inclusion in the decision. Specify how to handle missing responses.

#### M6. Crop response and displaced spending are different measures

**02:638, 04a:339–342 and 04b:519.** The future trial defines value retention through “marketable fruit mass per plant”. The financial model applies it to “Annual displaced fertilizer benefit”. A ratio of yield increases cannot by itself establish the fraction of commercial purchases avoided.

**Correction.** Name the crop-response ratio separately. Document the assumed economic substitution, the evidence needed to demonstrate avoided spending and sensitivity to that mapping. Calculate break-even independently of the assumed 60% case.

#### M7. Two scenarios have no internal rate of return

**04a:425–432, 522, 526 and 04b:333–337.** “Negative” and “negative IRR” imply a root. Fiscal and conservative scenarios have an initial outflow and annual outflows of PHP 11,073.17 and PHP 1,997.89 respectively, plus replacement cost. Every discounted term is negative for any rate greater than −100%.

**Correction.** Use “undefined, no cash-flow sign change”. Retain negative NPVs and no payback.

#### M8. Trial price is still called verified retail

**04a:31, 308, 316, 339, 735 and 04b:267, 269.** “Price-verified” and “low-end retail” overstate the evidence. The [manufacturer's page](https://nutrihydro.com/nutrihydro-calbor-supreme/) describes PHP 960 as a trial release. The paper itself says the ordinary price and concentration basis need confirmation.

**Correction.** Keep PHP 960/L and 30 g/L as scenario assumptions, including in the headline comparison. Retain the separate research-pack quote and sensitivity to 2.85% on different bases.

#### M9. Prior papers did report calcium in finished solids

**02:574.** The inherited claim that “neither reported the calcium concentration of the finished product” is too broad. The [2023 study, Table 3](https://www.mdpi.com/2076-3417/13/13/7372) gives 22.46 ± 0.43% calcium on a dry basis. The [2026 study, methods and Table 3](https://www.mdpi.com/2071-1050/18/3/1448) analyzes evaporated material by X-ray fluorescence. Neither result is a real-time estimate of dissolved calcium in g/L.

**Correction.** Limit the research gap to real-time dissolved calcium estimation in the reacting liquid under the proposed conditions.

#### M10. The adapted manual endpoint is incomplete

**02:50, 605.** “A manual batch takes seven to ten days” treats the initial waiting period as a fixed duration. The [extension procedure, page 2](https://www3.ctahr.hawaii.edu/oc/freepubs/pdf/SA-10.pdf#page=2) allows further checks and additions if bubbling persists. The adaptation disallows additions and leaves the continuing-bubble case open.

**Correction.** Define first observation, inspection frequency, stopping criterion, maximum wait and handling of unfinished pairs under the adaptation. Use explicit start and end events for both arms.

#### M11. Steady-state uncertainty does not establish startup behavior

**02:112, 483–487, 897, 04e:121, 136, 227, 05a:69 and 05b:82.** “Any live rate < 12.81 g/h passes trivially from startup” does not follow from steady-state covariance. Iterating the printed equations gives rate SDs of 17.1944 and 21.8515 g/h at 2 s and 60 s. Allowable absolute rates are below 12.8056 and 8.1485 g/h respectively. A rate of 10 g/h separates the cases. The equations omit initial covariance and the corrected state update.

**Correction.** Distinguish cadence and startup. Give initial conditions and the measurement update x⁺ = x⁻ + K(z − Hx⁻). A 2 g/h combined threshold cannot pass with either uncertainty floor. For rate alone, assuming 99% conversion at 29 h, the crossing is about 77.5%, so update “78 to 81%” in 04e:121.

### Low

| ID and location | Quotation and problem | Suggested correction |
|---|---|---|
| L1 · 02:635 | “1 = up to 5%, 2 = 6 to 25%” leaves 5.5% and 25.5% unclassified and can overlap zero. | Use 0, (0,5], (5,25], (25,50], (50,100] percent or define integer rounding first. |
| L2 · 04d:33, 04e:143–144 | “exceeds the ~68.27 h” limit generalizes across both duck cases. On the 26 h basis, 63.05 < 68.27 < 88.66. | Name raw duck only on this basis. On the 29 h basis, washed duck also reaches about 70.3 h. |
| L3 · 05c:67 | “140.099 g exact” and “23,524.57” mix precisions. 134.2 × 0.95 / 0.91 = 140.0989011 g. | Carry full precision to obtain PHP 23,524.55 gross, 8,573.88 net and 17,598.21 NPV. |
| L4 · 04d:311, 04b:579 | “residential rate (~₱14.73/kWh)” omits the planning qualification. The published example is PHP 14.7833/kWh. | Copy the planning qualification and identify the [utility's household example](https://www.meralco.com.ph/media/lower-rates-august-2026). |
| L5 · 04e:134, 238 | “T < 45.0 °C hold” reverses the apparent direction of the hold. | Say hold at or above 45 °C. Cooling below 45 °C is one prerequisite for release. |
| L6 · 02:473, 04e:98, 16:283 | “6.5 to 7.1 g” is sensitive to early rounding. At 5.88 g, the printed activity assumptions give 6.458 to 7.034 g. | Report 6.5 to 7.0 g using 5.88 × (1 + 10^(pH − 6.35)/0.72), or identify the rounded 5.9 g input. |
| L7 · 02:497 | “resolves the equilibrium deadlock” overstates the revised models. The ion-pair illustration itself gives about 5.20 at nominal strength, with essentially no margin. | Say that lowering the floor removes the conflict in the ideal model only. Retain measured release conditions. |

## 4. Independent calculation receipts

These are checks on written assumptions. The paper's economic production basis and chemical ceiling are slightly different.

| Check | Recalculation |
|---|---|
| Reaction, 02:455–473, 590 | 134.2 × 0.95 / 100.086 = 1.2738 mol carbonate. Multiplying by 40.078 and 44.009 gives 51.05154 g Ca and 56.05886 g CO₂. Of 180 g acid, 27.01098 g remains. At 4 L the five ideal concentrations are 7.66, 8.93, 10.21, 11.49 and 12.76 g Ca/L. |
| Conditional pH, 02:497 | At 4.5% and 5.0% respectively, ideal buffer 5.509 and 5.268, Davies without pairing 5.403 and 5.163, illustrative pairing 5.201 and 4.960. These depend on the stated assumptions and extrapolation. |
| Assay, 02:590–598 | 12.76 g/L × 0.025 L / 50 = 6.38 mg Ca, requiring 15.92 mL of 0.01 M EDTA. 90 + 22 + 15 + 3 + 12 = 142 planned sample titrations, before controls and repeats. |
| Dilution, 02:501, 04d:118, 07:185 | 3 mL into 1,500 mL water gives 25.47 mg/L at 12.76 g/L. The guarded stock volume at equal final volume is 3/1.15 = 2.609 mL, rounded down to 2.6 mL. |
| Statistics, 02:594–605, 612, 636 | A fourth failed estimate fails before the 27-pair check. Approximate agreement-limit half-width at n = 30 is 2.045√(3/30) = 0.647 SD. For five pairs the variance test has 3 df and critical absolute r ≈ 0.878. Zero-event one-sided 95% upper bounds from 1 − 0.05^(1/n) are 63.2%, 31.2%, 28.3% and 25.9% at n = 3, 8, 9 and 10. |
| Calendar, 02:611, 1225–1237 | January 11 to February 1 is 21 days. February 8 to March 8 is 28 days. January 18–31 to March 4 gives 32–45 days. The separate 45-day research rule and 30-day user assumption are clear. February 1 through March 14 is 42 days inclusive. At 8 h turnaround, 1,008/(29 + 8) allows 27 whole runs and 1,008/(55.56 + 8) allows 15 under that simplified model. Final analysis starts March 15 after accepted results. |
| Research budget, 04a:119, 04b:127–138 | Nine 19 L carboys × PHP 618.48 = PHP 5,566.32. PHP 32,831.75 less 2,500 in kind = 30,331.75 cash. Planned funding of 32,500 leaves 2,168.25, or a shortfall of 831.75 without the tentative 3,000. |
| Operating model, 04a:339–342, 425–432, 04b:453–458 | The 85% acid-capacity case gives 51.05520 g/batch. At 24 batches and PHP 32/g, 60% value gives PHP 23,526.24 per year. Annual economic cost is PHP 14,470.67. Five-year economic NPV is PHP 19,424.19, fiscal NPV −56,879.56 and full equipment NPV 3,048.27. |

For H5, the five-year annuity factor at 10% is 3.79078677. Full-value discounted benefit is PHP 148,638.25. Base cost is 14,588 + 14,470.665795 × 3.79078677 + 420/1.1³ = PHP 69,758.76. Adding 2,500 initially and 2,265 + 176.76 annually gives PHP 81,514.95. Another 0.25 h × 24 × 755/8 annually raises cost to PHP 83,661.49. Divide each cost by full-value benefit to obtain its threshold.

## 5. Source evidence and limits

Full text means the relevant passage in the original publication was read. It does not imply a cover-to-cover read. Public source identifiers were used without including private or project information in searches.

| Citation and location | Access and support |
|---|---|
| Applied Sciences 13(13), 7372 (2023) and Sustainability 18(3), 1448 (2026), 02:50, 574 | Full texts linked under M9. The latter's route 1 gives about 29 h with 500 mL and 1,000 rpm. It does not establish the unstirred duration. The broad absence claim fails. |
| Extension publication SA-10 (2013), 02:50, 605 | Full text, page 2 linked under M10. Supports the starting procedure. Extensions matter for the adaptation. |
| [International Journal of Biosciences 27(6), 251–272, Table 16](https://innspub.net/wp-content/uploads/2026/01/IJB-V27-No6-p251-272.pdf#page=17), 02:253, 365 and 16:194 | Full-text table and abstract. 9,351.28 / 2,832.32 × 100 = 330.16%. The abstract gives 323.97%. Control is 155.79%. The revision correctly uses the table. |
| [International Journal of Agronomy, article 6407796](https://onlinelibrary.wiley.com/doi/10.1155/ioa/6407796), 04e:169 and 16:210, 419 | Indexed publisher methods ``2.2–2.3 and abstract only. The text names CaCl₂·2H₂O but assumes 36% Ca. At 40.078/147.01, the stated 8.33, 16.67 and 25 g per liter of water supply about 2.27, 4.54 and 6.82 g Ca before final-volume adjustment. Keep 3, 6 and 9 g/L strictly nominal if % w/v. Flag the source discrepancy. Actual final concentration is UNVERIFIED. |
| Manufacturer, 04a:316, 04b:269 and 02:615 | Product page linked under M8. Supports the trial price and stated 2.85%. Ordinary retail and concentration basis remain UNVERIFIED. |
| [Waste review, 8(3), 69](https://www.mdpi.com/2571-8797/8/3/69) and utility notice linked at L4 | Full-text review passage supports the 8.5 to 9 million range. The utility notice supports the household illustration only. |
| [PD 1144, section 9](https://lawphil.net/statutes/presdecs/pd1977/pd_1144_1977.html) and [agency charter, page 49](https://fpa.da.gov.ph/wp-content/uploads/2025/11/Citizens-Charter-View-Report_FY-2025-External-Services_updated.pdf#page=49), 02:611, 16:310, 488 | Statutory text and charter passage. Manufacture and use are relevant. Registration-related trial procedures do not settle applicability to internal work. The team decision is documented. No legal conclusion is drawn here. |

Report 16:131 describes an entry-level review. Its 137 rows are not independent evidence of sentence-level support. All source and metadata checks outside the access records above remain UNVERIFIED in this final pass. This includes any retraction status not independently established. No conclusion about an unread source is inferred from an abstract or an earlier reviewer.

## 6. Earlier findings and accuracy of report 16

“Resolved” here means the specific writing issue was corrected or explicitly referred with a clear choice. It does not certify the future decision. The first column uses the original report's IDs. References to section 3 use this report's IDs.

### Report 17 against the new commit

| Original ID | Disposition | Current evidence |
|---|---|---|
| H1 | Partly resolved | 02:1170, 1243–1247 separate supervised work from installation. Site conditions still differ, section 3 M2. |
| H2 | Partly resolved | 02:592–598 establish priority and minimum counts. Overlap, volume and calibration remain open, H2, H3, H6. |
| H3 | Partly resolved | 02:596 fixes total time and timeout handling. Objective and clock remain inconsistent, H1 and H3. |
| H4 | Partly resolved | 02:619–636 add branches, plant losses and day-28 analysis. H4 remains. Label the 50 pots in 02:84 and 04e:242 as the default given the 40-pot branch at 02:630. |
| H5 | Partly resolved | 02:611, 1230–1236, 04d:118 fix storage and final analysis. Account for the hold, M1. |
| H6 | Resolved | 02:253, 365 use the table ROI. See section 5. |
| M1 | Partly resolved | 04e:169 labels nominal values. Reconcile the published hydrate and elemental fraction, section 5. |
| M2 | Partly resolved | 02:497 distinguishes models. L6 and L7 remain. |
| M3 | Partly resolved | 02:615 and 04b:269 qualify the formulation. Retail language remains, M8. |
| M4 | Partly resolved | 02:605 aligns recipes and adds recovered mass. Define continuing bubbling and shared repeats, M10 and H2. |
| M5 | Partly resolved | 02:137, 598 and 04c:59 fix weak-lot eligibility, assay count and shell demand. See M3. |
| M6 | Resolved | The six specific statements were narrowed in 05b:6, 04d:102, 04b:194, 02:197, 05c:39 and 04d:229. M9 is a separate inherited claim. |
| M7 | Partly resolved | 02:605 separates labor and equipment. H5 and M6 still affect the economic decision. |
| M8 | Resolved | 02:644 and 04d:114 distinguish disposal from product release. |
| M9 | Resolved | 16:298–299 distinguish 48,096 L for one unit from 288,576 L for six. |
| M10 | Resolved | 16:131 and 428 disclose limits on entry-level review. Full verification is still outstanding. |
| L1 | Resolved | Range restored and exactly 10% identified as a project choice at 02:603. |
| L2 | Partly resolved | The main calculations and 04b:579 improve. L3 and L4 remain in companion papers. |
| L3 | Partly resolved | 04e:144 corrected. 04d:33 still generalizes, L2. |
| L4 | Resolved | 16:3 dates the report and 16:271 identifies the published-title decision. |

**Total** of 20 findings, 7 resolved or referred, 13 partly resolved, 0 wholly unaddressed. The tariff qualification in 04d:311 keeps L2 open even though the main financial paper now distinguishes the two rates.

### Report 15 against the new commit

| Original ID | Disposition | Current evidence |
|---|---|---|
| B1 | Resolved | 02:537–540, 1170 split pre-reaction checks and commissioning. |
| B2 | Partly resolved | 02:1225–1252 order corrected. Capacity and site branches remain, M1 and M2. |
| B3 | Partly resolved | 02:592 gives a single score. H3 and H6 affect its value. |
| M1 | Resolved | 02:137, 590 distinguish retail stock, weak lots and experimental strengths. |
| M2 | Partly resolved | 02:598 reconciles 142 titrations. See M3 on stock and blanks. |
| M3 | Partly resolved | 02:592, 598 add quality limits. Clarify sampling volume, dilution and corrections, H3, H6, M3. |
| M4 | Partly resolved | Total time is named at 02:596. See H1 and H3. |
| M5 | Partly resolved | 02:605 now uses paired methods. See H2 and M10. |
| M6 | Resolved | 02:501, 04d:118 and 07:185 distinguish fixed and guarded doses. |
| M7 | Partly resolved | 02:615 and 04b:269 clarify label and formulation. See M8. |
| M8 | Resolved | 02:611–612, 625–632 state pre-test, age, retesting, replacement and stop rules. |
| M9 | Resolved | 02:619, 636 define unit, worst score, primary contrast and growth time. H4 is a new follow-up issue. |
| M10 | Partly resolved | 04d:114 separates manual product release from disposal. L5 and L7 remain. |
| M11 | Partly resolved | 02:1243–1247 and 16:488 document sequencing and the team decision. See M2. |
| E1 | Resolved | 02:133, 02a and 16:307 expressly refer the title choice. |
| E2 | Resolved | 02:191, 220, 353 limit the crystallinity, acid and novelty claims. |
| E3 | Resolved | 02:80, 605 identify labor scenarios. The financial decision in H5 is separate. |
| E4 | Resolved | 04b:455–458 distinguish shell conversion from the economic basis. |
| E5 | Partly resolved | 02:1019 and 04b:127 updated. 04a:119 still says five blanks, M3. |
| E6 | Resolved | 05c:61–63 keep species and price assumptions conditional. See separate rounding issue L3. |
| E7 | Resolved | Historical files unchanged, section 2. |

**Total** of 21 findings, 11 resolved or referred, 10 partly resolved, 0 wholly unaddressed.

### Report 16 and regressions

The revision improves the bench sequence, failure priority, date order, custody rules and disclosure of source limitations. The statements “All were then fixed in the text” and “All 12 were right and are now fixed” at 16:445, 469 overstate closure. The new pair rule in 16:480 leaves H2 open. The new eight-block limit in 16:481 produces H4. The second sample in 16:449 leaves H3 and M1 open. The fit in 02:592 still differs from Equation 2a. The change to 05c:67 corrected NPV alone.

Update report 16:9, 35–55 and 413–432 to distinguish text added, issues resolved and decisions still needed. Keep 16:488 as the record of the team's choice. The older source overstatement at 02:574 and the all-negative IRR labels are inherited issues.

## 7. Verification limits and verdict

This review cannot certify every source attribution, actual purchased formulation, tariff class, supplier quote or regulatory interpretation. It makes no finding about experimental performance, unavailable observations or implementation. Outstanding approvals and future lab values do not drive the verdict.

The written method can still give different scores or include different observations for the same record. The financial rule can also approve a negative NPV. Resolve the six high findings first, then reconcile the companion papers and revise the closure claims.

**FAIL**
