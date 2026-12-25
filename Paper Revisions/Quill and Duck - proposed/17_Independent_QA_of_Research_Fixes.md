# 17. Independent QA of the thesis revisions

**Review target** | **Value**
---|---
Branch | `docs/research-qa-fixes`
Reviewed commit | `78c58061d9f6b475392710b73affb0296c628426`
Parent | `b24bddc48e8570114513b942a55efcec02466563`
Earlier findings | [Report 15](15_Independent_Pre_Testing_QA_Report.md)
Claims under review | [Report 16](16_Research_QA_and_Fix_Report.md) and the commit message
Scope | 02, 02a, 03, 04a through 04e, 05, 05a through 05c, 07 and 16

## Handoff for Claude

The principal financial figures reproduce. The revisions also separate commissioning from validation, define a single scored concentration estimate and preserve the matched pilot design. **The written protocol still allows different reviewers to reach different pass decisions from the same observations.** Six high, ten medium and four low findings follow.

Start with H1 through H5 before finalizing the experimental protocol. H6 and M1 concern numerical claims that conflict with the cited studies. For each correction, record the revised location and the evidence that closes it. Where a decision belongs to an adviser, statistician, chemist or regulator, state the exact question, affected activity and outcome if approval is withheld. Keep pending measurements pending.

All line numbers refer to the reviewed commit. A reference such as `02:592` means line 592 of [Chapters 1 to 3](02_Chapter_1-3_Final.md). It also applies to [03](03_REVISED_TEMPLATE.md), which was byte-identical. File numbers follow the [repository map](../../repository_map.md). Preserve the historical reports as evidence of what was reviewed at each stage.

This report records the earlier independent, read-only review. No application repository, implementation behavior or installed equipment was examined. No second agent participated. The subsequent request to save this report authorized a separate Markdown file. No experimental observation is inferred from a calculation or a cited analogue.

## 1. Checklist established before inspecting the diff

| Question | Result | Receipt or finding |
|---|---|---|
| Correct checkout, branch, commit and parent? | YES | Section 2 |
| Are 02 and 03 byte-identical? | YES | SHA-256 and Git blob |
| Are 01, 06, 08, 08a and 09 through 15 unchanged? | YES | Parent comparison |
| Are chemistry, equations and units consistent throughout? | NO | M1 to M3 |
| Do the main budgets and financial outcomes reproduce? | YES | Section 4 |
| Do the assumptions attached to those costs agree? | NO | M3, M5, M7, M9, L2 |
| Are the units, sample sizes and analyses specified for all cases? | NO | H2 to H4, M4 |
| Are acceptance and failure rules reproducible? | NO | H2 to H4 |
| Do schedule dates and prerequisites agree? | NO | H1, H5 |
| Do objectives, methods, dates and quantities agree across papers? | NO | Sections 3 and 4 |
| Is every bibliographic field independently verified? | UNVERIFIED | Section 5 |
| Does each source support every sentence attributed to it? | NO | H6, M1, M4, M6, L1 |
| Does report 16 address all report 15 IDs? | YES | 16:34–54 and section 6 |
| Is every finding fully closed or explicitly referred for a sufficient decision? | NO | Section 6 |
| Is report 16 accurate and complete? | NO | M9, M10 and section 7 |
| Did the edits avoid new substantive contradictions? | NO | Section 8 |
| Are the main experiments described as pending? | YES | 02:133, 1225 and 16:13–18 |
| Did the audit stay within the read-only research scope? | YES | Section 2 |

## 2. Repository evidence

The working tree was clean at the time of the audit. All of the following commands exited 0 in the research repository.

```powershell
git status --short
git branch --show-current
git rev-parse HEAD docs/research-qa-fixes 78c5806^ b24bddc
git diff
git diff --stat b24bddc 78c5806
git diff --name-only b24bddc 78c5806
git diff --check b24bddc 78c5806
git diff --exit-code b24bddc 78c5806 -- '*/01_*' '*/06_*' '*/08*' '*/09_*' '*/1[0-5]_*'
git ls-tree -r 78c5806 -- 'Paper Revisions/Quill and Duck - proposed/'
Get-FileHash 'Paper Revisions/Quill and Duck - proposed/0[23]_*.md'
```

The diff contained 801 insertions and 363 deletions across 14 files. Twelve manuscript documents changed, report 16 was added and the map changed. The cover stayed unchanged. The protected-file comparison and whitespace check returned no differences or errors.

- SHA-256 for both manuscript copies was `049B94F32F2F32622567FB4A6A9456056FF44361976C28D4C401BE9DCC8A4CE7`.
- Their committed Git blob was `1425c9d853c94f0c339e9576c17f6c4c6a663298`.

## 3. Ranked findings

### High

#### H1. Different sections allow validation to begin under different conditions

**Evidence.** 02:554, 564, 609, 1154, 1209–1219, 1221. 04d:107, 115. 16:35, 47.

02:554 requires “written endorsement, hardware commissioning (Hardware Gates 1–5” plus operational readiness, sign-off and deployment. The February 1 validation row at 02:1214 lists only “Settings lock”. Step 1 at 02:1154 requires Hardware Gates 1 to 3 before supervised reactions. Step 4 does not explicitly add the remaining field requirements. Council endorsement appears in the February 15 participant-work row, after field validation is meant to start.

02:609 says “No plant is treated until its written reply is on file.” A reply could require further authorization. Section 9 covers activities beyond public distribution. The precise applicability to this work remains open. [PD 1144, section 9](https://lawphil.net/statutes/presdecs/pd1977/pd_1144_1977.html) and [FPA Citizen’s Charter](https://fpa.da.gov.ph/wp-content/uploads/2025/11/Citizens-Charter-View-Report_FY-2025-External-Services_updated.pdf).

**Correction.** Give supervised laboratory commissioning, installation, field validation, human participation and plant application separate prerequisites in one table. Require the written determination and any resulting clearances before the first covered activity. Specify which dates move when a prerequisite is late.

#### H2. The accuracy decision is undefined for missing or unusable observations

**Evidence.** 02:473, 592, 596–599. 04e:239. 07:143. 15:82–88. 16:36, 309, 313.

02:592 says “The accuracy criteria apply to all 30 batches together.” After a repeated assay failure, 02:596 allows “no valid reference value”. A missing or zero reference cannot be used in the stated percentage error. Near-zero values can dominate it. A missing estimate, an approved reduction in sample size or a failed distributional check also lacks a final decision rule.

The blinded estimate, reference denominator, recipe baseline and pooled comparison improve the design. Yet a second analyst still needs the exact calculation for the retained-carbon correction, coverage requirement and the intended role of the completed and interrupted subgroup comparisons.

**Correction.** Prespecify the quantification limit, reportable pairs, failed-prediction count, minimum coverage, repeats, missing references, subgroup comparisons and inconclusive conditions. Define the commissioning calculation for the retained-carbon term and the response to unsuitable percentage differences. Test the rule on 29 usable pairs and one invalid reference before locking it.

#### H3. Forecast accuracy changes with the definition of time

**Evidence.** 02:76, 594. 04e:238. 07:116. 16:40, 354.

The objective uses “time-to-completion”, the display uses “estimated time remaining” and the score uses “forecast total time”. At hour six, a forecast of completion at hour eleven for a batch finishing at hour ten gives 10% error in total duration but 25% in remaining duration. That crosses the 15% criterion.

More than two missing forecasts cause failure, yet a timeout has no observed completion time. Three timeouts with nineteen otherwise perfect forecasts leave the decision unclear. The reference time is reviewed retrospectively, while the commissioning check needs samples at that time and two hours later.

**Correction.** Define one scored quantity, its clock origin and the conversion to the display value. State how early completion, timeouts, missing predictions and missing endpoints affect the denominator and verdict. Document how samples for the retrospective endpoint comparison will be available prospectively.

#### H4. Pre-test outcomes can invalidate the stated plant design

**Evidence.** 02:84, 610–620. 04e:242. 16:44–45, 308, 352.

02:610 allows “T3 is replaced by a second set of water-control plants”. The scoring paragraph still calls T3 and T4 the experimental leaf treatments. At 02:613 the adviser may “drop T2”, while the plans still require five treatments and fifty pots.

| Case | Decision missing from the analysis |
|---|---|
| Only 1:500 passes | Identify the second water group and remove its experimental leaf pass criterion. |
| 1:500 fails and a weaker dilution later passes | Specify what replaces the failed T3. |
| An intermediate concentration fails while a stronger one passes | Decide whether confirmation is needed before selecting a strength. |
| T2 is dropped | Revise treatment count, total pots, analysis and objectives. |
| Eight or nine plants remain | Reconcile the minimum of eight with “none of its 10 plants”. |
| Different blocks have losses | Define common complete blocks for Friedman and paired blocks for each contrast. |
| All injury scores are identical | Specify the descriptive result and treatment of undefined rank tests. |

One pot per plant, the maximum injury score and T4 versus T1 are now clear. Weekly growth still needs a defined analysis time or repeated-measures method. The 80% power approximation applies to a paired-normal comparison with a standardized effect of one. It does not establish power for tied ordinal scores with multiple comparisons.

**Correction.** Add a branch-specific analysis table covering all cases above. Fix the growth endpoint and define what is reported when testing is impossible or inconclusive.

#### H5. Calendar, storage expiry and final analysis disagree

**Evidence.** 02:609, 1211–1223. 04d:118, 201. 16:15, 35, 44.

The single study lot “will be more than 30 days old at the last application”. The operational plan specifies a “30-day cool-shaded expiry”. A January 18–31 batch is 32–45 days old on March 4. A calcium and pH recheck alone does not establish stability beyond the proposed limit. An alternative lot changes the one-lot design.

“All results” is a prerequisite for analysis starting March 8, although validation continues through March 14. At the stated timeout, 1,008 hours divided by 55.56 hours permits 18 complete cycles before turnaround. “Only about 15 batches” needs a stated allowance. The 33.6-hour average includes eight interrupted runs and all turnaround.

**Correction.** Align lot selection with expiry or explicitly request a supported storage and replacement decision. Separate interim drafting from analysis after the final accepted data. Publish the capacity calculation with cleaning, review and repeat allowances.

#### H6. The cited field trial contains two conflicting returns on investment

**Evidence.** 02:253, 365. 16:102, 193, 363.

The revision gives “highest return on investment of 323.97 percent against 155.79 percent”. The abstract reports 323.97%. The discussion and Table 16 give 330.16% for eggshell extract. The underlying figures settle which number reproduces.

| Treatment | Cost in PHP | Net income in PHP | Net income divided by cost |
|---|---:|---:|---:|
| Control | 2,594.32 | 4,041.68 | 155.79% |
| Eggshell extract | 2,832.32 | 9,351.28 | 330.16% |

The full-text methods support brown rice vinegar, 25 mL extract in 2.5 L water and 250 mL per plant. [Original paper, methods and Table 16](https://innspub.net/wp-content/uploads/2026/01/IJB-V27-No6-p251-272.pdf).

**Correction.** Cite 330.16% as the table-derived result and disclose the abstract discrepancy. Distinguish the mixing ratio from actual calcium exposure when stock concentrations are unknown.

### Medium

#### M1. The calcium chloride table uses the wrong experimental basis

**Evidence.** 04e:169 and 16:209 give “1.08, 2.17, 3.25 g Ca/L (anhydrous basis)”. These fit 3, 6 and 9 g/L anhydrous salt. The indexed publisher methods identify the dihydrate, describe 8.33, 16.67 and 25 g added per liter of water, and also assume 36% calcium. [Published methods](https://onlinelibrary.wiley.com/doi/10.1155/ioa/6407796).

| Added salt, g per liter water | Dihydrate, g Ca using 40.078/147.01 | Paper’s 36% assumption, g Ca |
|---:|---:|---:|
| 8.33 | 2.27 | 3.00 |
| 16.67 | 4.54 | 6.00 |
| 25.00 | 6.82 | 9.00 |

**Correction.** Quote the preparation and identify the conflicting hydrate and mass-fraction assumptions. Neither calculation establishes the measured final concentration.

#### M2. Different pH models are treated as interchangeable

**Evidence.** 02:473, 497. 04d:115, 217. 04e:98. 16:281–283.

“The same model gives about 5.16 at 5.0% w/v acid” follows the introduction of ion pairing. The 5.16 value comes from the unpaired calculation. The “0.31 pH margin” is the ideal-model difference only.

| Calculation | 4.5% acid | 5.0% acid |
|---|---:|---:|
| Ideal buffer | 5.509 | 5.268 |
| Davies without ion pairing | 5.403 | 5.163 |
| Illustrative one-pair model, assumed log K of 1.2 | 5.201 | 4.960 |

The one-pair example solves `x = 10^1.2 × γCa × (C − x) × (2C − x)` with total calcium `C = 0.31845 mol/L` and ionic strength `3C − 2x`. This conditional calculation illustrates the effect of changing models. Davies is being extrapolated and the association constant is unconfirmed.

The stated bicarbonate-inclusive “6.5 to 7.1 g” also lacks an explicit equilibrium basis. For comparison, `5.88 × (1 + 10^(pH − 6.35))` yields 6.30 to 6.71 g CO₂ equivalent at pH 5.2 to 5.5. Activity assumptions can change the answer. [USGS carbonate-equilibrium reference](https://pubs.usgs.gov/ds/609/pdf/ds609.pdf#page=55).

**Correction.** Name each model and its assumptions. Remove guaranteed-margin language. Keep measured release criteria and distinguish conditional saturation calculations from an established bound.

#### M3. Commercial concentration units and comparator status conflict

**Evidence.** 02:613, 1000. 04a:308, 316, 597, 735. 04b:110, 269. 04c:218. 04e:174.

“3.0% calcium by volume (30 g Ca/L)” confuses volume fraction with mass per volume. The equivalent is 3.0% w/v. A 2.85% mass fraction requires density. The [manufacturer’s product page](https://nutrihydro.com/nutrihydro-calbor-supreme/) gives 2.85%, discusses reproductive-stage use and lists PHP 960 as a field-trial price. The ordinary price and purchased label remain open.

02:613 calls T2 a formulation comparator. 02:1000 and 04b:110 still call it a “Commercial Positive Control”. The market study uses “Yes (label declared)” beside the assumed formulation.

**Correction.** Retain 30 g/L as a scenario. State the basis of the 28.5 and 34.2 g/L cases, distinguish trial and ordinary prices, and use formulation comparator consistently.

#### M4. The manual comparison needs a reproducible adaptation

**Evidence.** 02:80, 603. 04e:240. 16:41.

The “conventional manual protocol” uses shared cane-vinegar lots here. The [original extension publication](https://www.ctahr.hawaii.edu/oc/freepubs/pdf/SA-10.pdf) describes roasted shell and brown rice vinegar at a 1:10 mass ratio. Matching the vinegar can be defensible if the adaptation is explicit. “Calcium yield (g Ca/L)” measures concentration. Recovered mass also depends on recovered volume.

**Correction.** Specify the adapted protocol, matching identifiers and volumes. Report paired differences for time, labor, concentration and recovered mass. Keep dispersion exploratory and state the assumptions of the paired variance test.

#### M5. Material usage and assay wording do not follow the revised design

**Evidence.** 02:137, 590, 596, 623, 989–1003, 1101. 04a:119. 04b:127. 04c:59. 16:38, 52.

“90 triplicate EDTA titration records” could mean 270 determinations. The validation design has 30 triplicates and 90 determinations. The “40-batch research phase uses 5.37 kg” assumes all charges are full. The scaled validation charges represent 24 full equivalents or 3.2208 kg. Ten additional full charges would bring that to 4.5628 kg before accounting for blanks and the actual manual recipe.

The stock rule covers lots above 4.5%. Four liters at 4.0% contain 160 g acid versus the 180 g baseline. Dilution cannot supply the deficit.

**Correction.** Distinguish procurement allowances from expected use, give the disposition for under-strength stock, and reconcile samples, determinations, controls, water, repeats and blank runs.

#### M6. Literature support is narrower than the cited sentences

| Location and wording | Evidence | Correction |
|---|---|---|
| 05b:6 “24–29 h” and 04e:143 “26.0 h” | The [study](https://www.mdpi.com/2071-1050/18/3/1448) reports approximately 29 h for stirred dissolution. The 24 h step concerns drying. | Keep 26 h as an assumed scaling reference, consistent with 05c:38. |
| 04d:102 “<= 3 days” | The [cuticle study](https://www.mdpi.com/2304-8158/10/11/2559) does not establish this storage limit. | Identify the limit as a proposal requiring review. |
| 04b:194 “91% CaCO3” | The [characterization paper](https://www.nature.com/articles/s41598-025-87786-y.pdf) does not establish this duck-shell composition. | Label it a scenario or supply a directly applicable study. |
| 02:197 “confirming inter-breed variability” | [Age](https://doi.org/10.1016/j.psj.2021.101573) and [shell color](https://doi.org/10.1186/s12864-025-11452-w) are different contrasts from breed. | Limit the claim to measured characteristics. |
| 05c:39 “1.03%” | The [abstract](https://doi.org/10.26656/fr.2017.5(4).025) reports salted egg composition. The discarded shell fraction is unknown. | Mark the shell calculation as hypothetical. |
| 04d:229 “not authorized under international organic standards” | A [US board decision](https://www.ams.usda.gov/sites/default/files/media/CSCalciumAcetateApr2019FinalRec.pdf) addresses one system. | State the jurisdiction and leave other classifications open. |

#### M7. Labor hours do not uniquely determine the financial threshold

**Evidence.** 02:80, 603. 04a:581. 04b:447–454. 04d:105. 16:50.

“2.0–2.75 h/batch realistic staffing corresponding to the 54.8–58.0%” conflates distinct combinations. The itemized lower bound is 2.17 hours.

| Scenario | Switching value retention |
|---|---:|
| Base | 46.9% |
| Hardware, probe and kit | 48.6% |
| Labor only at 2.0, 2.5 and 2.75 h | 49.8%, 52.7% and 54.2% |
| 2.5 h plus dehydrator | 54.8% |
| Full operational combination | 57.95% |

**Correction.** Keep 2.0 hours as a sensitivity and name the capital and operating assumptions alongside each threshold.

#### M8. Interrupted and held batches lack a consistent disposition pathway

**Evidence.** 02:590, 628. 04c:253. 04d:114–117. 05:5. 07:129–131.

“Once commissioned and recorded complete” describes normal release. Eight interrupted runs, timeouts and incomplete commissioning material may never meet it. The phrases “rather than municipal drains” and “utility-sink disposal” also require reconciliation.

**Correction.** Keep the existing manual release checks and automatic lockout. Specify a separate supervised disposition record for non-product material under approved institutional procedures.

#### M9. Six-unit output is attributed to one unit

**Evidence.** 16:297 says “Plants one unit could cover” but gives 5,500 to 11,000 plants. Compare 04a:441, 04b:479 and 04c:112.

| Configuration | Annual liters | Approximate plants at 26–52 L/year | Whole gardens needed at 1,300–15,600 L/year |
|---|---:|---:|---:|
| One unit | 48,096 | 925–1,850 | 4–37 |
| Six units | 288,576 | 5,550–11,099 | 19–222 |

**Correction.** Relabel the row or use the one-unit figures. Round garden requirements upward when reporting the count needed to absorb all output.

#### M10. Report 16 overstates source coverage

**Evidence.** 16:23–26, 128–130, 180, 193, 209, 270, 272. 04a:734–736. 04b:582.

“Every source” covers 137 entries. Rows 56 and 57, 72 and 73, and 84 and 86 reuse underlying sources. Vendor quotations and institutional rates still need separate records. Row 47 says “No abstract is available”, although a [publisher abstract](https://www.sciencedirect.com/science/article/abs/pii/S037838122500216X) is available. H6 and M1 show why a correct title or DOI cannot establish quantitative support.

**Correction.** Separate unique works, bibliography entries, individual claims and unpublished evidence. Record the page, table or passage, access level and unresolved details for material claims.

### Low

#### L1. Preserve numerical ranges and classification boundaries

**Evidence.** 02:238 gives “8.59 million metric tons”. The [review](https://www.mdpi.com/2571-8797/8/3/69) gives approximately 8.5 to 9 million. At 02:601, “<= 10% MAPE” includes exactly 10%, outside the below-10% classification in the [forecasting paper](https://www.iieta.org/download/file/fid/131427).

**Correction.** Preserve the published range and describe the inclusive criterion as the project’s own decision.

#### L2. Round at the end and document the tariff

**Evidence.** 04a:595, 608, 734. 04b:214, 458. 05c:61, 63. “76.2%” derives from 76.25442%, which rounds to 76.3%. The shell NPV of “19,417.78” and acid-case NPV of “9,981.28” become PHP 19,417.79 and PHP 9,981.29 with unrounded inputs. The adopted “14.73/kWh” differs from the [published typical residential rate](https://www.meralco.com.ph/media/lower-rates-august-2026) of PHP 14.7833/kWh.

**Correction.** Use unrounded inputs and identify the applicable rate class and billing basis.

#### L3. The duck scenarios cross different limits

**Evidence.** 04e:144 says “duck cycles exceed” the approximately 68.27 h storage duration. The washed case is 63.05 h and the raw case is 88.66 h.

**Correction.** Both exceed the 55.56 h timeout. Only the raw scenario exceeds 68.27 h.

#### L4. Preserve historical status and publication titles

**Evidence.** 16:3 says “All changes are uncommitted.” This describes the earlier working state. At 16:270 the publication title was “silently corrected” in 02:1287, 04d:271 and 04e:274. [Printed publication](https://www.bio-conferences.org/articles/bioconf/pdf/2024/04/bioconf_i-craft2024_01003.pdf).

**Correction.** Date the pre-commit statement in any follow-up and distinguish the printed title from editorial normalization.

## 4. Independent calculation receipts

The original review ran in-memory Python calculations with `python -X utf8 -B -`, including equilibrium, statistical and discounted cash-flow calculations. The processes exited 0. These are conditional numerical checks.

### Chemistry and assay quantities

| Quantity | Recalculation |
|---|---|
| Dry carbonate | 134.2 × 0.95 = 127.49 g, or 1.273805 mol |
| Acid | 180 / 60.052 = 2.997402 mol |
| Calcium and CO₂ ceilings | 51.05154 g and 56.05886 g |
| Acid remaining | 27.01098 g. Excess relative to requirement is 17.66%, residual relative to initial acid is 15.01%. |
| Calcium per gram CO₂ | 40.078 / 44.009 = 0.910677 |
| Shell ceiling and 85% acid-capacity economic case | 51.05154 g and 51.05520 g respectively |
| CO₂ retention sensitivity | 5.88 g corresponds to 1.34 g Ca/L in 4 L |
| Nominal aliquot | 25 mL at 1 in 50 contains 6.38 mg Ca, consuming about 15.92 mL of 0.01 M EDTA |
| EDTA capacity | 50 g disodium EDTA dihydrate gives about 13.43 L at 0.01 M |
| Minimum determinations | 90 validation + 15 manual + 3 selected commissioning lot = 108, before controls, further commissioning samples and repeats |

[EPA Method 215.2](https://nepis.epa.gov/Exe/ZyPURL.cgi?Dockey=30000Q10.TXT) supports the calcium mass range. The original analytical volume and indicators differ. Document blank correction, sample synchronization, matrix recovery and handling of low-concentration interrupted samples for the proposed adaptation.

| Recipe | Stock + water in L | Shell in g | Ceiling in g Ca/L |
|---|---|---:|---:|
| 60% | 2.4 + 1.6 | 80.52 | 7.66 |
| 70% | 2.8 + 1.2 | 93.94 | 8.93 |
| 80% | 3.2 + 0.8 | 107.36 | 10.21 |
| 90% | 3.6 + 0.4 | 120.78 | 11.49 |
| 100% | 4.0 + 0.0 | 134.20 | 12.76 |

Six runs per level need 96 L stock and 24 L dilution water. Assuming 20 L each for commissioning and manual comparison gives 136 L stock. Nine 19 L carboys supply 171 L, leaving 35 L expected or 11 L against the 160 L full-charge budget.

The fixed ratio gives `12,760 × 3 / 1,503 = 25.4691 mg Ca/L`. At that same final volume and target, `3 / 1.15 = 2.6087 mL`. Rounding down gives 2.6 mL stock and 1,500.4 mL water. Reconcile the initial water volume in 07:185 with 02:501. The stated Gaussian one-sided exceedance probability of 14.90% reproduces under the proposed assumptions.

### Statistics and dates

| Check | Independent result |
|---|---|
| Batch counts | 22 planned completions and 8 interrupted runs. Five matched reactor runs are already in the 30. |
| Approximate 95% CI half-width per agreement limit | 0.647s, 0.344s and 0.242s for n = 30, 100 and 200 |
| Pitman-Morgan critical values | df = 3, two-sided t = 3.18245, absolute correlation = 0.87831 |
| One-sided 95% injury upper bounds | 1 − 0.05^(1/n) gives 63.16% for 0/3 and 25.89% for 0/10 |
| Paired-normal power | 80.31% at n = 10 and standardized effect of one, conditional on that model |
| Filter rate SD | 17.1944 g/h at 2 s and 21.8515 g/h at 60 s |
| First-order conversion illustration | 77.53% to 81.41% under the stated assumptions |
| Participant groups | 02:580, 588, 1109 give 30–50 survey respondents, 10–15 interviews, 5 expert and 15 user evaluators. Define weighting and rounding at 2.51. |
| Sowing and pre-test | January 11 to February 1 is 21 days. February 3 and 8 are 48 hours and seven days after spraying. |
| Transplant and applications | February 8 at 28 days. February 11, 18, 25 and March 4 are seven days apart. March 6 is 48 hours after the final application. |
| Final plant assessment | March 8 is day 28 after transplant. |
| Commissioning | 336 h less five 55.56 h cycles leaves 58.2 h for other work. |
| Validation | February 1 to March 14 inclusive gives 1,008 h or 33.6 h per run including turnaround. |

### Ledger 1. Research affordability

| Item | PHP |
|---|---:|
| Hardware | 12,246.00 |
| Calibration | 2,342.00 |
| Laboratory including borrowed glassware | 7,450.00 |
| Plant study | 2,470.00 |
| Vinegar | 5,566.32 |
| In-kind deduction | 2,500.00 |
| Contingency calculated on net base | 2,757.43 |
| Gross project value | 32,831.75 |
| Net cash requirement | 30,331.75 |
| Headroom at 32,500 planned funding | 2,168.25 |
| Shortfall without the verbal 3,000 contribution | 831.75 |

### Ledger 2. Deployed unit

At 24 batches per year, the benefit is `24 × 51.055202 × 32 × 0.60`. Annual economic cost is `5,209.28 + 24 × (244.328575 + 1.5 × 755/8)`. The five-year NPV discounts annual net benefits at 10%, deducts PHP 14,588 initially and discounts the PHP 420 replacement in year three.

| Metric | Independent result |
|---|---:|
| Annual benefit | PHP 23,526.24 |
| Annual economic cost | PHP 14,470.67 |
| Annual cash cost | PHP 11,073.17 |
| Economic five-year TCO | PHP 87,361.33 |
| Economic NPV | PHP 19,424.19 |
| Fiscal NPV | PHP −56,879.56 |
| Discounted benefit-cost ratio | 1.27845 |
| IRR | 54.63% |
| Simple and discounted payback | 19.33 and 22.19 months |
| Operating and discounted break-even | 8.76 and 15.38 batches/year |

| Scenario | Base NPV in PHP | Full operational NPV in PHP |
|---|---:|---:|
| Maximum-yield economic case | 19,424.19 | 3,048.27 |
| 85% shell conversion | 6,041.30 | −10,334.61 |
| 76% shell conversion | −1,984.58 | −18,360.50 |
| Comparator at 28.5 g/L | 24,118.03 | 7,742.11 |
| Comparator at 34.2 g/L | 8,471.90 | −7,904.02 |

The conditional quail range is PHP 12,846.88 to 18,479.09. The duck cases give PHP 13,843.41 with PHP 20 extra cost or PHP 11,336.94 with PHP 47.55 extra cost. The assumed species compositions require independent measurement.

The allocation case reproduces approximately PHP 19,010,942 annually and PHP 3,802,188 for the 20% share, using 41,905 barangays and the stated pool. [DBM Local Budget Memorandum No. 90](https://www.dbm.gov.ph/wp-content/uploads/Issuances/2024/Local-Budget-Memorandum/LOCAL-BUDGET-MEMORANDUM-NO-90.pdf).

## 5. Independent source access and limits

Report 16 lines 134–270 supply the source IDs below. Of 137 entries, 89 have DOIs. OpenAlex records were located for 89 and Crossref records for 88. The [remaining publisher record](https://cpd.usb.ac.ir/article_8752.html) was located separately. No retraction flag appeared in the checked OpenAlex records. A [correction to source 42](https://link.springer.com/article/10.1186/s12860-021-00351-z) exists. Complete APA field parity remains UNVERIFIED.

Full-text access means the relevant passages of the original document were inspected. It does not imply page-by-page reading. Abstract-only checks establish only what appears in the abstract. The register records the evidence available to this reviewer.

| Access level | Report 16 IDs |
|---|---|
| Full-text sections, original laws, technical documents or public pages | 4, 6, 18, 25, 26, 34, 37, 44, 53, 56, 57, 59, 60, 68, 78, 88, 94–96, 99–102, 104, 107, 110, 112–114, 117, 121, 130, 137 |
| Abstract or abstract-level record | 1–3, 5, 10, 12, 13, 16, 17, 19, 22, 23, 32, 33, 35, 39–43, 45–48, 50–52, 54, 55, 58, 62–67, 69–71, 74, 75, 79–82, 89–92, 105, 106, 108, 109, 116, 118–120, 122–129, 131–136 |
| Abstract plus indexed method passages | 9, 76 |
| Preprint text and published metadata | 103 |
| Contents, abstract landing page, excerpt or preamble | 7, 14, 111, 115 |
| Listing, summary, alternate official publication or indexed passages | 11, 24, 28–31, 36, 38, 49, 77, 83–87, 93, 97, 98 |
| Indirect reference only | 72, 73 |
| Particular source or cited edition unexamined | 8, 15, 20, 21, 27, 61 |

### Evidence that helps resolve earlier uncertainties

- **4, 19 and 71.** The [historic upland soil estimate](https://atr.vsu.edu.ph/index.php/atr/article/download/351/342/665) is attributed to an earlier estimate. The [calcium-control abstract](https://doi.org/10.3389/fpls.2023.1301490) supports a dosing-control error of 10.6 ± 8.0%. The [quail study abstract](https://doi.org/10.1051/bioconf/20248204001) distinguishes the 76% yield from 72.57% crystallinity.
- **3, 89 and 90.** The abstracts support [bell pepper response](https://doi.org/10.59588/3027-9283.1058), the [reported carbonate range](https://doi.org/10.33084/mitl.v10i1.9941) and the [foreign vinegar survey](https://doi.org/10.54361/ajmas.258207). None establishes the chemistry of a purchased project lot.
- **84–87.** The 14.13 million duck inventory and 847.78 thousand tonnes of chicken eggs are corroborated by the [quarterly bulletin](https://psa.gov.ph/sites/default/files/lpsd/Q1%202025%20Livestock%20and%20Poultry%2C%20May2025.pdf) and [annual publication](https://psa.gov.ph/sites/default/files/infographics/2025_L%26P_Annual_Infographics_March2026.pdf). Separate official releases give [42,011 nationally](https://psa.gov.ph/system/files/scd/Press-Release-July2025PSGC_0.pdf#page=2) and [1,715 in NCR](https://psa.gov.ph/content/highlights-national-capital-region-ncr-population-2024-census-population-2024-popcen?vcode=132).
- **93, 103 and 114.** The [official wage board](https://nwpc.dole.gov.ph/ncr/) corroborates the wage and date. The [preprint](https://www.preprints.org/manuscript/202509.1227) supports the 3.40 and 4.40 assessment figures. [Table I of the aquaculture paper](https://www.researchgate.net/publication/357337192_Development_of_an_IoT-based_Intensive_Aquaculture_Monitoring_System_with_Automatic_Water_Correction) gives 30.70% and 20.76%.
- **104, 110, 130 and 137.** The [shell fraction review](https://doi.org/10.3390/biomass5040080), [wet-shell experiment](https://www.mdpi.com/2076-3417/13/13/7372), [anhydrous calcium treatment](https://www.mdpi.com/2311-7524/11/8/986) and [cultivar-specific lettuce results](https://www.bio-conferences.org/articles/bioconf/pdf/2024/04/bioconf_i-craft2024_01003.pdf) support the corresponding narrower claims.

For exceptions to source support, see H6, M1, M3, M4, M6, M10 and L1. The source classifications must not be interpreted as blanket approval of every citing sentence.

## 6. Disposition of every report 15 finding

| ID | Disposition | Evidence and remaining work |
|---|---|---|
| B1 | Resolved | 02:537–540, 1154 split pre-reaction checks from commissioning-derived settings. |
| B2 | Partly resolved | H1 and H5. Correct plant dates still depend on field readiness, storage and data availability. |
| B3 | Partly resolved | H2. A point estimate exists. Missing references and coverage still need decisions. |
| M1 | Partly resolved | 02:137, 590. Retail stock and dilutions are separated. Weak lots remain open. |
| M2 | Partly resolved | 02:623, 1003, 1101 and 04c:59. Stock arithmetic works. Assay wording and shell demand differ. |
| M3 | Partly resolved | 02:596. Starting QC limits exist. Specify blank correction, sampling alignment and low values. |
| M4 | Partly resolved | H3. Checkpoints and independent review exist. Resolve duration and timeout rules. |
| M5 | Partly resolved | 02:603. Matched test corrected. Define adaptation, paired timing and recovered mass. |
| M6 | Partly resolved | 02:501 and 07:185. Separate examples exist. Align the final volume and water volume. |
| M7 | Partly resolved | 02:613, 04b:269 and 04c:218. Fix units and comparator classification. |
| M8 | Partly resolved | H4 and H5. Reconcile storage, replacement, non-monotonic results and treatment changes. |
| M9 | Partly resolved | 02:617–620. Unit and primary comparison fixed. Specify missing plants, ties and weekly analysis. |
| M10 | Partly resolved | 02:497, 04d:114–117, 05:5 and 07:129–131. Checks improved. Reconcile model and disposition. |
| M11 | Partly resolved | 02:609, 1213–1217. Require any authorization arising from the reply and all field prerequisites. |
| E1 | Resolved for decision | 02:133 and 16:305 identify pending validation and refer the unchanged 02a title to the adviser. |
| E2 | Resolved | 02:191, 220, 353 distinguish crystallinity, limit the calcite analogy and narrow novelty. |
| E3 | Partly resolved | 04a:581 and 04b:448 differentiate the cases. 02:80, 603 still conflate them. |
| E4 | Resolved | 04a:594, 608 and 04b:457–458 distinguish yield bases. |
| E5 | Partly resolved | 02:989–1003, 04b:95–127, 05a:151 and 05b:6, 23 carry revisions. See remaining M5 discrepancies. |
| E6 | Resolved | 05c:61–63 cross-references sensitivities and retains conditional species assumptions. Git whitespace check is clean. |
| E7 | Resolved | Protected files match the parent. |

**Totals.** Five resolved, one adequately referred for decision, fifteen partly resolved and zero wholly untouched. A broad request for approval does not settle a branch that the written rule never describes.

## 7. Accuracy of report 16

| Claim | Result | Basis |
|---|---|---|
| 21 earlier findings represented | YES | All IDs appear in 16:34–54. |
| 137 reference entries and the four status counts | YES | The register contains 73, 9, 41 and 14 entries in its four categories. Their labels still require scrutiny. |
| Historical count of 65 full-text readings | UNVERIFIED | The register mixes document types and access categories. The earlier reading activity cannot be reconstructed. |
| No retraction flag found | YES | Within the checked records only. One correction is known. |
| Main financial results | YES | Section 4 reproduces the principal outcomes. |
| Schedule, forecast and plant rules are consistent | NO | H1 to H5 |
| Source and comparator issues are closed | NO | H6, M1, M3, M4, M6 and M10 |
| One-unit demand coverage | NO | M9 |
| All remaining decisions are listed adequately | NO | Missing handling of failure, dependency and treatment branches |
| Protected files and manuscript identity | YES | Section 2 |

## 8. Changes that introduced or sharpened inconsistencies

| Revised location | Difference requiring attention |
|---|---|
| 02:253, 365 | The earlier ambiguous return became an explicit highest-ROI claim that conflicts with Table 16. |
| 02:497 | Pairing was introduced, then an unpaired result was attributed to the same model. |
| 02:592, 596 | The all-thirty rule and invalid-reference pathway now coexist without a joint verdict. |
| 02:594 and 07:116 | Saved forecasts and the displayed estimate use different definitions of time. |
| 02:609 | The schedule now explicitly anticipates use beyond the stated expiry. |
| 02:610, 613, 620 | Added treatment changes do not propagate to the analysis. |
| 02:617, 620 | Eight remaining plants can be eligible while passing requires ten. |
| 02:1219 | Analysis starts before all required results can be available. |
| 04a:597 and 04b:269 | The new sensitivity discussion retains incorrect percentage terminology. |
| 16:297 | The new summary assigns six-unit coverage to one unit. |

## 9. What remains UNVERIFIED

**Documentary evidence.** Every sentence in sources available only by abstract, complete APA parity, the cited 2025 pharmacopoeia edition, the full ISO standard, original MMDA text, local records, full applicable fee schedule, the current status of the historical discount rate, original quotations, institutional service prices and the purchased comparator label and density remain incompletely verified.

**Evidence expected later.** Actual cycle time, conversion, acidity, shell composition, endpoint pH, retained CO₂, evaporation, analytical performance, forecast accuracy, shelf life, plant outcomes, labor, local demand, purchase displacement, site evidence and formal approvals remain pending. Their absence at proposal stage was not counted as a defect. The review assesses whether the documents state what to do when those results or decisions arrive.

**Review boundary.** No claim about implementation parity, installed hardware or empirical safety was independently tested.

## 10. Verdict

The corrected financial arithmetic and clearer commissioning sequence support continued adviser discussion. Unresolved scoring branches, field prerequisites, conflicting expiry rules and source discrepancies prevent independent clearance of the written protocol at `78c5806`.

**FAIL**
