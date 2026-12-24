# Independent Research QA Report

**Date:** 2026-12-24
**Scope:** manuscript files 01 to 08a. No manuscript was edited during the audit. Fixes were applied afterwards; see Section 10. Line numbers in Sections 3 to 5 refer to the text before those fixes.
**Not included:** comparison of the paper with the Server, IoT or App code (dropped at the author's request).

## 1. Result

**Not ready for defense yet (result at the time of the audit).** The arithmetic and the reference list are mostly sound. The weak points are the evidence for the leaf spray, the pot-trial design, claims about automation, and the schedule.

| Severity | Count | Meaning |
|---|---|---|
| Blocker | 5 | A panel could reject the claim or the plan as written |
| Major | 25 | Wrong, unsupported or missing; fix before defense |
| Minor | 17 | Wording, consistency or small detail |

**Status labels**

- **Confirmed:** the lead reviewer reopened the manuscript line and recalculated the number or checked the source.
- **Checker only:** found by one checker and not independently repeated. Verify before editing.

Line numbers use these names: CH = `02_Chapter_1-3_Final.md` (file 03 is identical, so fix both), CBA = `04a`, FF = `04b`, MF = `04c`, OF = `04d`, TF = `04e`, US = `07_User_Stories.md`.

## 2. Should the product go on the leaves or the soil?

**Your research does not answer this yet.** The plan is a leaf spray, but no source read in this audit compares leaf and soil application of eggshell-vinegar calcium acetate, and the pot trial has no soil arm.

| Evidence | What it says |
|---|---|
| Haleema 2024, Muche 2025 | Leaf sprays at 0.3 to 0.9% reduced blossom-end rot; the best result was at 0.9% (abstracts read) |
| Wu 2025 | 3 to 6 g/L calcium chloride improved tomato yield and quality; the abstract reports no rot result |
| Karlsons 2023 | None of five sprays raised fruit calcium, prevented rot or raised yield |
| [Clemson Extension](https://hgic.clemson.edu/gardening-myths-fix-blossom-end-rot-with-calcium-sprays/) | Calcium enters through roots, does not move from leaves to fruit, and leaf sprays are not effective; keep soil moisture even |
| Laborte 2025 | Eggshell treatments had less rot; the checker read the method as applied around the plant base |

**Practical reading:** for blossom-end rot in tomato, the case for the root zone plus even watering is at least as strong as the case for spraying. The planned 1:500 spray has no supporting evidence at its strength. Add a soil-drench arm with the same calcium amount as a spray arm, and the thesis can answer the question itself.

## 3. Blockers

### B1. A main citation says the opposite of the claim (Confirmed)

- **Where:** CH:17, CH:124, CH:353.
- **Problem:** Karlsons et al. (2023) is cited as showing that calcium sprays reduce blossom-end rot and improve yield. Its abstract says none of the preparations did. "Consistently mitigates" is therefore false.
- **Related:** the abstract of Wu et al. reports no rot result. No cited study was found that sprays eggshell-vinegar calcium acetate on tomato, so "this input is shown to" is unsupported.
- **Fix:** "Foliar calcium salts at gram-per-litre levels reduced blossom-end rot in some trials (Haleema et al., 2024; Muche et al., 2025) but not in others (Karlsons et al., 2023). Calcium acetate from this process has not been tested."

### B2. The 1:500 dose has no basis and is very weak (Confirmed)

- **Where:** CH:124, CH:499, CH:603, CH:604; TF:172.
- **Problem:** 1:500 gives 25.5 mg Ca/L. The Wu range the paper relies on is 1,083 to 2,167 mg Ca/L, which is 43 to 85 times stronger. TF:172 admits this gap for the 1:300 arm; Chapter 3 does not.
- **Also:** Equation 8 needs a target concentration, and none was found in the chapter. The 1:300 "overdosing check" is still about 26 times below that range, so it cannot test leaf burn at a meaningful strength.
- **Fix:** state a target per crop with its source, the spray volume, and mg Ca per plant. Add stronger arms after a small leaf-injury test. Until then call 1:500 "an untested practitioner dilution".

### B3. The pot trial gives each tomato 0.6 L of growing medium (Confirmed)

- **Where:** CH:598, CH:984; CBA:153; FF:109.
- **Problem:** 30 L across 50 single-plant pots cannot support fruiting tomatoes. Root restriction and drying can themselves cause blossom-end rot, which is the key measurement.
- **Fix:** plan about 10 L or more per plant (general horticultural guidance; confirm with an agronomist), re-budget, and add a watering protocol.

### B4. "Automates the extraction" does not match the procedure (Confirmed)

- **Where:** CH:23, CH:63, CH:406 against CH:864 and OF:100-116.
- **Problem:** people crush, pour, mix and drain by hand, and automatic control is disabled. This is in the general objective, so it will be asked first.
- **Fix:** "monitors the extraction and is designed to estimate its calcium concentration", with automatic control listed as future work.

### B5. The remaining work does not fit before March 2027 (Confirmed that work has not started; durations estimated)

- **Where:** CH:1186, CH:606.
- **Problem:** assembly, calibration, 35 reactor runs, 90 titrations, 5 manual runs, user testing and a tomato trial have not begun. The sprays alone run to about 9 weeks after transplanting, before seedlings and harvest are counted.
- **Fix:** add a dated schedule. The simplest cut is to move fruit yield and rot out of the thesis scope and keep a short leaf-safety test.

## 4. Major findings

### Science and method

| ID | Where | Problem | Fix | Status |
|---|---|---|---|---|
| M1 | CH:451, 866, 1062 | The 24 to 29 h batch time comes from a study stirred at 1,000 rpm (CH:185). This reactor is not stirred after the first mix; the cited manual method takes 7 to 10 days | Say batch time is unknown until bench runs; re-size timeout and logging | Confirmed |
| M2 | CH:489 | Equation 7 corrects for temperature twice. Error is -15 to -24% at 30 C and -27 to -42% at 35 C, against a 15% target | Fit the rate against temperature-scaled time | Confirmed |
| M3 | CH:475, 487 | Equation 7 uses a different reaction curve from Equation 5. If diffusion controls, time remaining is under-predicted by about 53% | Use Equation 5 throughout, or state when the simpler form applies | Confirmed |
| M4 | CH:461, 471 | Equation 4 ignores CO2 that stays dissolved: up to 5.9 g, about 10.5% of the total | Include or bound the retained CO2 | Confirmed |
| M5 | CH:137, 495 | At 5.0% vinegar the paper's own model gives pH 5.16, below the 5.20 limit. The stated vinegar range goes up to 5.0% | Set the limit per vinegar lot, or use excess shell | Confirmed |
| M6 | CH:485 | The proposed "< 2 g/h" finish rule triggers at about 78 to 81% conversion, assuming first-order behavior | Set it from measured end-of-reaction and blank rates | Confirmed |
| M7 | CH:100, 465 | The evaporation correction needs humidity and air temperature, but no such sensor is listed | Add the sensor and specify the lid and vent | Checker only |
| M8 | CH:95 | No weight budget for the 5 kg load cell; liquid, shell and vessel are already about 4.4 to 4.5 kg | Weigh all parts; consider a 10 kg cell | Checker only |
| M9 | CH:78, 588 | The method does not say how one recipe will produce a range of concentrations. A device that always reports 12.8 g/L could pass | Pre-set several shell amounts and compare with a recipe-only estimate | Confirmed |
| M10 | CH:124, 499, 588 | The risk left by the 1.15 safety factor is 14.9%, not 11.6% | Correct the figure | Confirmed |
| M11 | CH:600-607 | The trial does not isolate calcium: boron in T2, untitrated T5, "deionized/tap" water, and a rank test that ignores the blocks | Add a matched-calcium control, titrate T5, use one assayed water and a blocked analysis | Confirmed |
| M12 | CH:606 | "60% value retention" is to be tested, but no formula links it to plant measurements | Define it or remove the claim | Checker only |
| M13 | CH:1139 | Batches wait for all validation gates, but one gate is those same batches | Separate the gates needed before and after the batches | Confirmed |

### Sources and references

| ID | Where | Problem | Fix | Status |
|---|---|---|---|---|
| M14 | CH:353 | Quail conversion "at 4 to 5%" acid is unsupported; the cited quail study used 10% | Limit 4 to 5% to Silva (chicken) | Checker only |
| M15 | CH:17, 353 | The eggshell product in Bhargaw is reported to be calcium nitrate, not vinegar-made acetate | State this or remove it | Checker only |
| M16 | CH:14 | Food service cannot discard "tens of thousands" of tonnes of calcium; about 29 to 39 thousand tonnes is the total for all eggs nationally | "All egg consumption implies about 30 to 40 thousand tonnes" | Confirmed |
| M17 | CH:232 | The cited filter uses a kinetic model; the thesis filter does not yet (CH:76) | Say it motivates the approach | Confirmed |
| M18 | CH:1310 | Four co-authors on the aluminum review are not on the paper. Correct: Yasin, Nawaz, Khan, Du. First author is Ur Rahman | Correct the entry and all in-text citations | Confirmed |
| M19 | CH:320, 344 | Wrong first names for six Tolentino co-authors and all three AgriSmart authors | Copy names from Crossref | Confirmed |
| M20 | MF:37, 248, 253 | The law (PD 1144) also covers fertilizer that is *used* without registration or a permit, not only distributed | Ask the FPA in writing before the pot trial | Text confirmed on an unofficial copy; exemptions not checked |

### Costs and feasibility

| ID | Where | Problem | Fix | Status |
|---|---|---|---|---|
| M21 | CBA:75, FF:185 | "85% conversion" is really about 100% of the shell. At 85% of the shell, net value falls from 19,424 to 6,041 pesos; at 76% it is -1,985 | Relabel it and use a realistic base yield | Confirmed |
| M22 | CBA:441 | One unit makes about 48,100 L of spray a year; one garden uses 1,300 to 15,600 L. Break-even needs 78% of output to replace purchases | Show a demand-limited result beside the headline | Confirmed |
| M23 | CBA:365, 645 | Benefits assume replaced purchases, but there are "zero verified" buyers | Call the result conditional; remove "viable" | Confirmed |
| M24 | FF:23 | Says net value stays positive under stress; CBA:589-592 shows negative cases | Add those cases to the FF summary | Confirmed |

### Safety

| ID | Where | Problem | Fix | Status |
|---|---|---|---|---|
| M25 | US:183 | The gardener example (18 mL of 18.5 g/L in 1.5 L) gives about 219 mg Ca/L if that figure is calcium, roughly 9 times the 1:500 target | Recalculate it from the approved dose | Confirmed |

## 5. Minor findings

1. CH:1242: Haleema et al. is missing its last two authors (confirmed).
2. CH:1248: Indrayan pages should be 435-439 (confirmed).
3. CH:1334: Silveira et al. is article 1, not 19 (confirmed).
4. CH:1286, CBA:688, FF:526: surname should be Farasat Memar, and a DOI is reported to exist (checker only).
5. MF:388 and MF:394: links or titles do not match the cited government documents (checker only).
6. CH:135: the 94% shell composition is reported to be quoted by Kalayci from other work, not measured by them (checker only).
7. CH:133: the 0.475 mm duck shell thickness is above the 0.31 to 0.36 mm reported from the cited papers (checker only; duck is not enabled).
8. CH:40: the 1:20 to 1:1000 dilution range has no citation (confirmed).
9. CH:395: EPA Method 215.2 may name different indicators than the one used; check the original (checker only).
10. CH:477: the source for the 45 C limit could not be opened by anyone in this audit.
11. CH:586: no numeric score bands or pass mark for the software evaluation (confirmed).
12. CH:612: no ethics review body is named (confirmed).
13. CH:851 against TF:136 and TF:195: the documents disagree on whether completion needs pH 5.20 (confirmed).
14. US:29, 113: user stories still describe automated draining and an older prediction model (confirmed).
15. OF:16 gives 2.17 to 2.75 h of labor per batch; other documents start at 2.0 h (confirmed).
16. CBA:100: the wage-order description may be wrong (checker only).
17. CH:554: keep the dated photos or notes that prove the September 15 visit. File 06 is only the earlier request, so it is not a contradiction.

## 6. What held up

- Core chemistry: 51.05 g calcium, 12.76 g/L, 56.06 g CO2, 27.01 g leftover acid.
- pH 5.51 (ideal) and 5.40 (adjusted) at 4.5% vinegar.
- Dilution arithmetic: 1:500 means 1 part concentrate plus 500 parts water (501 total).
- Budget totals, net value of 19,424 pesos, 54.63% return and payback, as arithmetic.
- No conflicting headline cost figures between documents; the negative barangay cash result (-56,880 pesos) is clearly disclosed.
- All 88 DOIs exist, no retractions were found, and in-text citations match the reference lists.
- No published work was found that pairs mass-loss calcium estimation with labeling and dilution, so the research gap looks real. This was a search, not a systematic review.

## 7. Compared with audits 09 to 13

These files were opened only after the checks finished. Report 13 records "Ready for Defense" with zero open manuscript defects. This audit disagrees. A keyword search of those files found no mention of the Karlsons problem, the 0.6 L pots or the 14.9% figure. The low spray strength was noted in report 12, but only for the 1:300 arm.

## 8. Suggested order of work

1. Correct Karlsons and the foliar claims (B1).
2. Reword the general objective (B4).
3. Decide what the pot trial can finish by March 2027, then fix pots, doses and controls together (B2, B3, B5, M11).
4. Write the validation design: concentration levels, gate order, batch-time bench test (M1, M9, M13).
5. Correct the equations and the 14.9% figure (M2 to M6, M10).
6. Reframe the financial headline (M21 to M24).
7. Correct the references and the gardener example (M18, M19, M25, Minor 1 to 5).

## 9. Limits

- This checks documents, calculations and sources. It does not prove that the reactor or fertilizer works; that needs bench runs, titrations and a pot trial.
- Several papers were read as abstracts only, including Muche, Ikiz and Menglieva.
- Philippine Statistics Authority figures, FPA rules, vendor prices and the commercial product's label were not verified from primary sources.
- Google Docs versions and page layout were not checked.

## 10. Fixes applied after the audit

**Date:** 2026-12-24. The author chose a short seedling test for Objective 7. Files changed: 02, 03, 04a to 04e, 05a to 05c, and 07. Files 01, 06, 08, 08a and 09 to 13 were not changed. The edits were checked by the same reviewer who made them, not by an independent one.

| Findings | Status in the documents | Still needed |
|---|---|---|
| B1, B2, M10, M14 to M17 | Corrected | None |
| B3, M11, M12 | Pot trial replaced by a four-week seedling test of leaf spray against soil application at equal calcium; yield, blossom-end rot and value retention moved to a future trial | Adviser approval of the changed Objective 7; run the test |
| B4 | General objective now says "monitors" and "is designed to estimate" | Adviser approval of the changed objective |
| B5 | Proposed dated schedule added (CH Table 3.7.1) | **Open.** 30 batches in 42 days allow about 1.4 days per batch with one reactor |
| M1 | Batch time stated as unmeasured | Bench measurement |
| M2 to M6 | Equations, vinegar limit and finish rule corrected in the text | Bench data. The software was not checked or changed |
| M7, M8 | Hand-logged room humidity and a weight limit with a 10 kg fallback added | Buy or borrow a thermo-hygrometer; weigh the parts |
| M9, M13 | Five concentration levels, early-stopped batches, recipe-only comparison and gate order added | Adviser and chemist review |
| M18, M19 | Names corrected | None |
| M20 | Written inquiry to the FPA added before the test | **Open.** FPA answer |
| M21 to M24 | Headline labeled conditional; 85%, 76% and demand-limited results added | Measure garden size, demand and current purchases |
| M25 | Gardener example is now 3 mL in 1.5 L (1:500) and marked untested | None |
| Minor 1 to 9, 11, 13 to 16 | Corrected | Read the original EPA method (Minor 9) |
| Minor 10 | 45 C now described as a project limit, not a published threshold | None |
| Minor 12 | Ethics clearance step added with a blank for the body | **Open.** Name and clearance number |
| Minor 17 | No text change | **Open.** Keep proof of the September 15 visit |

New design choices that the adviser should confirm: the pre-test strengths, the injury scale, the 2.51 pass mark for the software evaluation, the five batch levels, and all dates.
