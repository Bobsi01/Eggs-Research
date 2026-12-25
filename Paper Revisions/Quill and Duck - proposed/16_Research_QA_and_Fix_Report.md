# Research QA and Fix Report (Report 16)

**Date:** December 25, 2026. **Baseline:** commit b24bddc on `docs/research-qa-fixes`. The first set of changes was committed as 78c5806. The follow-up changes in sections 11 and 12 were made after report 17 and committed as abfd47b. The changes in section 13 answer report 18 and are in the commit that adds this version of the report.

**File names used here:** 02 and 03 are Chapters 1 to 3 (identical copies), 04a is the Cost-Benefit Analysis, and 04b to 04e are the Financial, Market, Operational and Technical studies. 05 is the schematic, 05a to 05c are the literature, hardware and multi-species papers, and 07 is the user stories. "02:592" means file 02, line 592 of the current text.

## 1. Summary

**The papers now agree with each other much better, but the protocol is not ready to run.** Every finding in report 15 was correct, or partly correct for the title item, and the text was changed for each one. Some of those changes were incomplete. Report 17 found 20 more points in them (section 11), a second AI model then found 19 and 12 more (section 12), and report 18 found 24 more (section 13). Several of the later findings were caused by rules that we had added in the round before. In section 13 we therefore removed or shortened rules where we could. "Changed" in this report means the text was edited. It does not mean that the point is closed for good, and the very last correction, described at the end of section 13, has been checked only by us.

What still blocks the first test:

- **Approvals.** The adviser, chemist and statistician must accept the proposed rules in section 6.
- **Expert consultation.** A chemist reviews the method before the first batch with shell, and an agriculture expert before the first spray. Both are planned and must be recorded.
- **Work with people and the barangay.** Ethics clearance, consent forms and council endorsement are pending. They affect the interviews, survey and installation, not the bench batches or a seedling test held on campus. A seedling test held at the barangay would need the council endorsement.
- **Time.** Thirty batches in 42 days works only if the average batch takes about 25.6 h or less, assuming 8 h from the accuracy sample to the next batch. Those 8 h already include the 2 h wait for the second sample. Nobody has measured either time yet.
- **Money.** PHP 3,000 of the PHP 32,500 has verbal support only. Without it, cash is short by PHP 831.75.

No batch, titration or plant test has been run. This report checks documents, sources and arithmetic. It does not show that the reactor, the estimate or the fertilizer works.

| What was checked | Result |
|---|---|
| Report 15 findings | 21 checked: 20 confirmed, 1 partly confirmed, 0 rejected |
| Reference entries (a few works appear as more than one entry) | 137 checked: 69 supported, 9 general support only, 45 supported after we corrected the text or the entry, 14 UNVERIFIED |
| How sources were read | 65 full text, 45 abstract, 16 partial record only, 11 not opened |
| Retractions | None found. One paper (Gautron et al., 2021) has a correction notice |
| Main cost results | Unchanged. All tables were reproduced by script |

## 2. Report 15 findings

This table records the first round of changes. Report 18 found that B2, B3, M2, M3, M4, M5, M7, M10, M11 and E5 were only partly solved by them; section 13 gives the later changes. Where a rule is called proposed, it is written in the paper and needs the approval in the last column. E1 to E7 are report 15's editorial items, numbered here in the order they appear there.

| ID | Finding | Verdict | What changed | Where | Still open |
|---|---|---|---|---|---|
| B1 | A needed calibration depends on the first reaction | Confirmed | Validation Gates 3 and 4 are split. Part A (instrument checks) comes before any reaction; Part B (rate limit, evaporation) comes from five supervised commissioning runs. Settings are then locked, and those runs stay outside the 30 validation batches. | 02:537, 02:1171 | Adviser and safety sign-off |
| B2 | Dates conflict with the required order | Confirmed | New proposed calendar: settings lock January 31, validation February 1 to March 14, seedling test on a titrated batch, seedling analysis March 8 to 14, and final analysis March 15 to 21, after the last accepted result. A fallback is written for slow batches. | 02:1224, 02:1252, 02:1254 | Adviser approval. The 42 days for 30 batches stay tight until batch time is measured |
| B3 | No rule for turning a range into one scored prediction | Confirmed | A scoring rule fixes the prediction time, the one scored value, the reference, the error formula, the recipe baseline in grams of calcium, how groups are reported, repeats, invalid references, and a met, not met or inconclusive verdict. The calculation basis was corrected later (section 13, H3 and H6). | 02:592 | Adviser and statistician approval before the first validation batch |
| M1 | Retail vinegar strength mixed up with test dilutions | Confirmed | The five test strengths (2.70 to 4.50% w/v) and their vinegar volumes are listed as experimental dilutions. The 4 to 5% range now applies only to bought vinegar, and each carboy is titrated. | 02:590 | Titrate each carboy |
| M2 | Vinegar demand and titration counts do not match | Confirmed | Expected use is 136 L if every lot is 4.5% w/v (about 142.3 L if the three lowest levels use 4.0% lots), budget basis is 160 L, purchase is 171 L. Sample titrations are at least 142 before standards and blanks. "35-batch validation" is now 30 validation, 5 commissioning and 5 manual. | 02:1020, 04b:127 | None in the text |
| M3 | The laboratory method is not detailed enough to repeat | Confirmed | Aliquot size, dilution, titrant strength, daily standardization, filtering of stopped batches, blanks and spikes are written, with starting limits of 2% for triplicate spread and 95 to 105% for spike recovery. The text says EPA Method 215.2 names other indicators, so Patton-Reeder must be proven here. | 02:598, 05c:54 | Chemist approval of the method and limits. The limits are our starting values, not taken from a source |
| M4 | No rule for judging the finish-time forecast | Confirmed | Forecasts are saved at 2, 6 and 12 h. The 15% criterion is scored at 6 h on the 22 completed batches; stopped batches are left out. The true finish time is read from the raw weight log by someone who has not seen the forecast, with rules for timeouts and missing forecasts. | 02:596, 04e:238 | Adviser approval |
| M5 | Matched pairs were given an unpaired test | Confirmed | The F-test and Brown-Forsythe test are removed. The comparison is a pilot of five pairs, with paired differences and a proposed Pitman-Morgan test. | 02:605, 04e:240 | Statistician approval |
| M6 | Fixed 1:500 dilution conflicts with the guarded calculator | Confirmed | Both are kept as separate cases: 3.0 mL per 1.5 L for a titrated batch, and 2.6 mL per 1.5 L for an estimated batch with the 15% margin. | 02:501, 04d:118, 07:186 | None in the text. No crop target is approved yet |
| M7 | CalBor Supreme strength and use | Confirmed | The maker's page lists 2.85% calcium without saying by weight or volume. Base costs stay at 30 g/L, as instructed, and two sensitivity rows were added. The seedling test records the label, and checks that the product suits seedlings, because the maker promotes it for flowering and fruiting. | 04a:597, 04b:269, 02:615 | Read the label: strength, basis, lot and price |
| M8 | Pre-test failure rules, batch custody and age | Confirmed | Rules now cover a failed 1:500, a failed control and dead plants. One batch is sealed, labeled and retested before every application, with a proposed 45-day limit. | 02:611, 02:612 | Adviser and chemist approval of the 5% change limit and the 45-day limit |
| M9 | Experimental unit and main outcome | Confirmed | One pot with one plant is the unit. The main outcome is the worst injury score per plant, and the main comparison is T4 against T1. Rules for lost plants are added. | 02:619 | Statistician approval |
| M10 | pH model limits and manual release | Confirmed | The pH model is called an illustration. Any drain, including by hand, needs a measured pH of 5.20 or higher, a temperature below 45 °C, valid readings, the dwell period, and a complete log. | 02:137, 04d:114, 05:5, 07:131 | Measure the real end-point pH. It may finish at or near 5.20 |
| M11 | Written permissions missing from the schedule | Confirmed | A recorded review by an agriculture expert comes before the first spray, and ethics clearance, council endorsement and consent before user testing. | 02:1224, 02:611 | The expert review and all three clearances are pending |
| E1 | Title and design-goal wording | Partly confirmed | "Validated" wording is now "planned" or "pending". The cover wording is a title matter, so it was not changed. | 02:133 | Title decision (section 6) |
| E2 | Quail yield, calcite study and novelty claims | Confirmed | Crystallinity is no longer called purity, the calcite study no longer sets our acid limit, and novelty is limited to the studies reviewed. | 02:191, 02:220, 02:353 | None |
| E3 | Labor figures need clear labels | Confirmed | 1.5 h is the optimistic case, 2.0 h is a sensitivity, and 2.17 to 2.75 h is the itemized estimate. | 04a:581, 04b:448 | Measure labor in Objective 5 |
| E4 | Two yield bases in the headline figures | Confirmed | The 76% and 85% rows now use the same shell basis. | 04a:594, 04b:457 | None |
| E5 | Materials tables must follow the changes | Confirmed | Vinegar, titration counts and weighing-mass notes were carried through. No purchase quantity or cost changed. | 02:1020, 04b:99, 05b:6 | None |
| E6 | Multi-species study: refresh and line break | Confirmed | A note links its scenarios to the CalBor sensitivity, duck and quail stay conditional, and the stray line break is gone. | 05c:61 | None |
| E7 | Historical files must be preserved | Confirmed | Files 01, 06, 08, 08a and 09 to 15 match their starting hashes. | Section 5 | None |

Report 15 also reviewed the 47 findings of report 14. The items it reopened are the ones above. Three from report 14 still need outside evidence: the FPA answer (M20), the ethics body and clearance number (Minor 12), and proof of the September 15 visit (Minor 17). None of these can be fixed by editing.

## 3. New problems found and fixed

These came from our own reading. Some overlap with report 15, and those rows point to section 2.

| ID | Severity | Problem | Fix | Where |
|---|---|---|---|---|
| F01, F37 | Major | "About half of upland soils are acidic" cited two global reviews with no Philippine figure | Now cites Asio et al. (2009), which states it from a 1993 estimate | 02:14 |
| F02 | Major | "Almost entirely landfilled" had no source | Now says shells are generally landfilled or burned worldwide, and that no Philippine figure was found | 02:35 |
| F03 | Major | Unpaired variance test on paired lots | See M5 | 02:605 |
| F04 | Major | "Does not raise soil pH" was too strong | Now says it is not expected to, and that a small effect was not measured | 02:148 |
| F05, F36 | Major | pH model used outside its range and without ion pairing; margins stated as fact | Marked as an illustration; measured pH decides | 02:137 |
| F06 | Minor | Dissolved CO2 "upper bound" left out bicarbonate | Total is now about 6.5 to 7.0 g, with its assumptions stated (first written as 7.1 g because of early rounding) | 02:473 |
| F07 | Minor | 2011 names used for the 2023 quality model | Names updated | 02:588 |
| F08, F16 | Major | No rule if 1:500 injures leaves; no spare plants | Rule added; about 100 seeds sown | 02:612, 02:1224 |
| F09, F10 | Minor | Zero injuries in 3 or 10 plants read as safe | Upper bounds (63% for 3 plants, 26% for 10) are stated, and "safe" is removed | 02:612, 02:637 |
| F11 | Minor | RA 9003 Section 11 cited for a barangay committee | Now cites Sections 10 and 32 | 02:556 |
| F12 | Minor | The conversion figure at the 2 g/h limit hid an assumption | Now about 78% (77.5%), assuming 99% conversion at 29 h. 04e still said 78 to 81% until section 13 | 02:487 |
| F13 | Major | Five commissioning runs do not fit January 18 to 24 | Your first question: confirmed. Now January 18 to 31, enough even at the 55.56 h timeout | 02:1224, 02:1252 |
| F14 | Major | A seven-day score cannot end by January 31 | Your first question: confirmed. Spray February 1, score February 3 and 8, transplant February 8 | 02:1224 |
| F15 | Major | No sowing date or minimum seedling age | Your second question: confirmed. Sow January 11: 21 days old at the pre-test, 28 at transplant, with at least two true leaves | 02:1224, 02:1252 |
| F17 | Major | The 1.8 kg mass set cannot cover the 5 kg range | Borrowed masses or weighed water containers cover the rest | 04b:95 |
| F18 | Minor | Top-up split across five members, but the cover lists seven | Total kept; share per member left for the team | 04b:136 |
| F19, F25, F64 | Minor | Two yield bases in the 76% rows | One basis used | 04a:594 |
| F20 | Minor | Titration count and titrant strength did not fit | 0.01 M EDTA, about 16 mL each, at least 142 samples | 02:598 |
| F21, F52 | Major | CalBor strength | See M7 | 04b:269 |
| F22 | Major | Funding called "secured" though PHP 3,000 has verbal support only | Now "planned"; the PHP 831.75 shortfall without it is stated | 04b:19 |
| F23, F63 | Minor | Spray demand used two different bases | One basis: for six units, about 5,500 to 11,000 plants, or about 19 to 222 gardens | 04b:479 |
| F24 | Minor | Vinegar use not explained | See M2 | 02:1020 |
| F26, F51, F55 | Moderate | Wage credited to NCR-27, which never took effect | Now NCR-28 only | 04b:263 |
| F27 | Minor | NEDA was replaced and the 10% rate was not rechecked | Note added; rate not confirmed | 04a:98 |
| F28 | Major | Output called "concentration-verified" before any test | Now "estimated" or "titrated" | 04e:9 |
| F29 | Major | Missing units in the user stories | Your third question: confirmed. AC-GAR-02.1 and related items now say g Ca/L | 07:172 |
| F30 | Minor | Forecast start and the "45 minutes" example did not fit | Starts at 2 h; example is about 18 h; model name explained | 07:116 |
| F31 | Major | "Ready for Distribution" had no permit gate | Marked as after the thesis and after FPA clearance | 07:159 |
| F32 | Minor | "No battery backup" conflicted with the planned UPS | 500 VA UPS described | 07:238 |
| F33 | Major | pH jitter ignored the board amplifier | Assumption stated; real gain must be measured | 05b:88 |
| F34 | Major | EPA method cited for the wrong indicator | See M3 | 02:598 |
| F35 | Editorial | Internal terms not defined | Defined at first use in Chapter 1; market study terms spelled out | 02:25 |
| F38, F39 | Minor | Calcite and quail studies overstated | See E2 | 02:191 |
| F40 | Major | Vinegar band "confirmed" by a Libyan study | Now says vinegars vary from 1.14 to 5.74% by weight | 02:137 |
| F41 | Major | A control error quoted as an estimation error (Cho et al.) | Meaning corrected | 02:603 |
| F42, F59 | Minor | Filter papers cited for our exact filter | Now "team design", with the papers as general support | 04e:99 |
| F43 | Minor | Probe aging causes not in the source | Now says only that accuracy falls with age | 05b:88 |
| F44 | Minor | 45 °C limit credited to Hsieh et al. | Now a design choice | 04e:134 |
| F45 | Major | Laborte and Hitalia: return on investment misread, and vinegar basis missing | 330.16% (cost table) against 155.79% stated, and named as the closest crop evidence. We first kept the 323.97% printed in the abstract; report 17 caught this | 02:253 |
| F46 | Major | The 29 h benchmark had much more spare acid and strong stirring | Limit stated: our time may be longer | 02:185 |
| F47, F70 | Minor | Duck cuticle said to slow the acid | Now an untested assumption in 02, 04e and 05c | 04e:143 |
| F48, F69 | Minor | Nur'Aden et al. credited with laboratory validation | Now gives the reported sensor accuracy only | 05a:40 |
| F49 | Minor | Vasquez et al. credited with local supply | Removed | 02:259 |
| F50 | Minor | 95% carbonate called the top of a 94% range | Now an assumption slightly above it; each lot is assayed | 04b:183 |
| F53 | Minor | 41,911 barangays | 41,905, with the shares recalculated | 04c:152 |
| F54 | Moderate | 14.01 million ducks and old bulletin titles | 14.13 million; titles corrected | 02:35 |
| F56 | Moderate | "Fertilizer prices remain high" | Now "sharp swings" | 02:14 |
| F57 | Minor | Putri et al. range 95 to 98.5% | 97 to 98.5% | 02:35 |
| F58 | Moderate | Ore study said to govern our kinetics | Now an analogue | 04b:184 |
| F60 | Moderate | "Systematic review" and "every published" claims | Now a structured desk review | 02:167 |
| F61 | Low | Two IoT papers cited for details they do not cover | Now a team design | 02:416 |
| F62, F71 | Low | Three statistics papers credited with points they do not make | Credits removed or narrowed | 02:601 |
| F65 | Medium | Five manual batches of 7 to 10 days did not fit | Run together in separate vessels | 02:605 |
| F66 | Moderate | Pure calcium acetate pH of 7.2 to 8.2 given for 10% w/v | The monograph tests 5% w/v; corrected in 02, 04a, 04d and 04e | 02:497 |
| F67 | Moderate | Market study credited two papers with smartphone and label findings | Both narrowed; the link to labels is marked as our inference | 04c:295 |
| F68 | Moderate | Only the good lettuce result of İkiz et al. was reported | Both cultivars are now reported | 02:17 |
| F72 | Minor | Argonza et al. cited for alerts and labels | Now a design assumption; the dose result is stated correctly | 04c:195 |
| F73 | Minor | Per-batch and across-batch error mixed up in the user stories | Separated | 07:143 |
| F74 | Minor | Reference details: Tolentino pages, Liu D. article number, PSA titles, TI links | Corrected | 02:322 |
| F75 | Moderate | Santiago et al. quoted as "expert usability 3.40 out of 4" | Now awareness 3.40 and technology 4.40 on a five-point scale | 02:332 |
| F76 | Moderate | Strelec et al. yield had no basis | Now per 100 g of wet shell | 02:179 |
| F77 | Minor | Silveira et al. and Randahl credited with our own way of reading the agreement limits | Both narrowed to what they studied; a normality check is added | 02:601 |
| F78 | High | Error made during this work: the market study said Argonza et al. tested pechay | They tested bell pepper. Found by the checker and corrected | 04c:195 |

## 4. Reference entries checked

**How to read this table.** "Used in" gives the reference-list line in each paper. "Supported after correction" means our sentence or entry was wrong and has been changed to match the source. An abstract can confirm a headline result but not every detail. "UNVERIFIED" means we could not open the source or could not find the exact figure. It does not mean the source is false. "Full text" means we had the document and read the passages we rely on, not every page. The entries are counted as listed in the papers, so different editions or pages of one source are separate rows. A supported entry does not mean that every sentence citing it was checked at page level. Vendor quotes and service rates are not in this table.

| No. | Source | Used in | Metadata | Support for our text | Read | Result |
|---|---|---|---|---|---|---|
| 1 | Abaa et al. (2022). AgriSmart: IoT system-based weather monitoring system for smart agriculture in Puerto Princesa, | 02:1266, 05a:174 | Matches Crossref and OpenAlex; no retraction flag. | IoT weather-monitoring system for farmers in Puerto Princesa. Used only as a local example of sensor use. | Abstract | Supported |
| 2 | Abu Sneineh & Shabaneh (2023). Design of a smart hydroponics monitoring system using an ESP32 microcontroller and the Internet | 02:1268, 05a:176 | Matches Crossref and OpenAlex; no retraction flag. | ESP32 hydroponic system reading pH, TDS, water level and temperature, with a phone app. Matches the text. | Full text | Supported |
| 3 | Argonza et al. (2023). A comparative study on the effects of varying concentrations of eggshell tea fertilizer on Caps | 02:1270, 04c:310 | Matches Crossref and OpenAlex; no retraction flag. | Eggshell tea at 0, 2, 4.5 and 7%: best at 4.5%, plant damage at 7%. It did not support the sentence on alerts and dilution guidance, so that sentence is now marked as a design assumption. | Abstract | Supported after correction |
| 4 | Asio, V. B., Jahn, R., Perez, F. O., Navarrete, I. A., & Abit, S. M., Jr (2009). A review of soil degradation in the Philippines | 02:1456 | Not in Crossref. Found at the publisher (Annals of Tropical Research). | Page 80 says acid upland soils cover about half of uplands, citing a 1993 estimate. Now carries the soil claim in place of two global reviews. | Full text | Supported |
| 5 | Bartels et al. (2024). Parts-per-million carbonate mineral quantification with thermogravimetric analysis–mass spectro | 02:1272 | Matches Crossref and OpenAlex; no retraction flag. | Measures very small amounts of calcite from the CO2 released on heating. Used as an example of an automated mass-based carbonate assay. | Abstract | Supported |
| 6 | Barth (2011). HTTP state management mechanism (RFC 6265) | 05a:236 | Matches Crossref and OpenAlex; no retraction flag. | Defines HTTP cookies, including the HttpOnly and Secure attributes. | Abstract | Supported |
| 7 | Beard et al. (2023). pH measurement and control | 02:1274, 04e:252, 05a:178, 05b:168 | Matches Crossref and OpenAlex; no retraction flag. | Reference chapter on pH electrodes and measurement. Used for general probe behaviour. | Abstract | Supported (general point only) |
| 8 | BetterCaloocan (2025). List of barangays in Caloocan City (Districts 1, 2, and 3) | 04c:312 | Page could not be confirmed by us. | Used for the list of barangays only. Not opened. | Not opened | UNVERIFIED |
| 9 | Bhargaw et al. (2024). PRANAM-Ca: An eggshell derived calcium fertilizer and its impact on blossom end rot in tomato c | 02:1276 | Matches Crossref and OpenAlex; no retraction flag. | Eggshell-derived foliar calcium (a calcium nitrate made with nitric acid) on tomato. The text says it is a different product from ours. | Abstract | Supported |
| 10 | Bland & Altman (1986). Statistical methods for assessing agreement between two methods of clinical measurement | 02:1458 | Matches Crossref and OpenAlex; no retraction flag. | The original limits-of-agreement method. | Metadata and method; full text not opened | Supported (general point only) |
| 11 | Bluetooth Special Interest Group (2016). Bluetooth core specification (Version 5.0) | 05a:238 | Official site blocks automated access (403). | Used only for the name of the Bluetooth 5 specification. | Not opened | UNVERIFIED |
| 12 | Bogdan et al. (2023). Low-cost internet-of-things water-quality monitoring system for rural areas | 02:1278, 05a:180, 05b:170 | Matches Crossref and OpenAlex; no retraction flag. | Low-cost Arduino water monitor using a DS18B20 and a pH sensor. Matches the text. | Full text | Supported |
| 13 | Boppana et al. (2023). Automated system for performing pH-based titrations | 02:1280 | Matches Crossref and OpenAlex; no retraction flag. | Low-cost automatic titrator for water alkalinity. Matches the text. | Abstract | Supported |
| 14 | Briones, R. M., Pastolero, H. L. C., & Galang, I. M. R (2024). Prospects for widespread adoption of organic-based fertilizers in the Philippines: A rapid appr | 02:1282, 04c:314 | Not a DOI record. Read at PIDS. | Shows idle composters, training needs and fertilizer price swings. It did not support "prices remain high" or the wording on labels, so both were corrected. | Full text | Supported after correction |
| 15 | British Pharmacopoeia Commission (2025). Calcium acetate (Ph. Eur. monograph 2128) | 02:1284, 04a:684, 04b:529, 04d:259, 04e:254 | The 2025 edition is paywalled. | The European Pharmacopoeia 7.0 text of the same monograph (2128) gives pH 7.2 to 8.2 at 5% w/v. Our papers said 10% w/v; corrected. The 2025 edition itself was not opened. | Full text of an earlier edition; 2025 text not opened | Supported after correction |
| 16 | Cesana & Antonelli (2024). Sample size for agreement studies on quantitative variables | 02:1286 | Matches Crossref and OpenAlex; no retraction flag. | Discusses sample size for agreement studies. The abstract does not restate the formula we credited to it; the credit was removed. | Abstract | Supported after correction |
| 17 | Chaibi et al. (2026). An examination of IIoT and fog computing architectures, applications and challenges from IoT to | 02:1288 | Matches Crossref and OpenAlex; no retraction flag. | Review of fog and edge architecture in industrial IoT. Matches the text. | Abstract | Supported |
| 18 | Chang, K. C. S., McGinn, J. M., Weinert, E., Jr., Miller, S. A., Ikeda, D. M., & DuPonte, M. W (2013). Natural farming: Water-soluble calcium (Sustainable Agriculture SA-10) | 02:1460 | Extension bulletin, no DOI. Read at the University of Hawaii. | Describes making water-soluble calcium from eggshell and vinegar and judging the end by eye. | Full text | Supported |
| 19 | Cho et al. (2023). Decision-tree-based ion-specific dosing algorithm for enhancing closed hydroponic efficiency an | 02:1290, 04e:256 | Matches Crossref and OpenAlex; no retraction flag. | The 10.6 ± 8.0% figure is the error in controlling calcium during dosing, not in estimating it. Corrected. | Full text | Supported after correction |
| 20 | Citypopulation.de (2025). Barangay 173, Caloocan City: 2020 and 2024 Census of Population [Data compiled from Philippine | 04c:316 | Page opened. | Gives Barangay 173 population of 15,165 and 15,702. It is a compiled secondary source. | Full page | Supported |
| 21 | Daily Tribune (2024). Caloocan earmarks P10.7B 2025 budget | 04c:318 | Page opened. | Reports the PHP 10.7 billion Caloocan budget for 2025. | Full article | Supported |
| 22 | De Lannoye et al. (2024). The tube furnace with online mass loss measurement as a new bench scale test for pyrolysis | 02:1292 | Matches Crossref and OpenAlex; no retraction flag. | Furnace with a built-in balance for continuous mass loss. Used as a method analogy. | Abstract | Supported |
| 23 | Demiroglou et al. (2023). A combined MQTT 5.0 and DTN architecture for mobile edge IoT nodes | 02:1294, 04d:261, 04e:258, 05a:182 | Matches Crossref and OpenAlex; no retraction flag. | Combines MQTT 5.0 with delay-tolerant networking. It does not describe 50-record blocks; the block size is now called a team choice. | Abstract | Supported after correction |
| 24 | Department of Agriculture – Bureau of Agriculture and Fisheries Standards (2023). Organic soil amendments and plant supplements (OSAPS) - Product standard - Specifications (PNS/ | 04c:320 | Document could not be opened. | PNS/BAFS 183:2023 is cited for the product class. Not opened. | Not opened | UNVERIFIED |
| 25 | Department of Budget and Management, Department of Finance, & Department of the Interior and Local Government (2020). Revised guidelines on the appropriation and utilization of the twenty percent (20%) of the Annu | 04a:718, 04b:563, 04c:386, 04d:295 | Joint Memorandum Circular No. 1, s. 2020. Official text read. | Rules on the 20% development fund. Matches the text. | Full text | Supported |
| 26 | Department of Budget and Management (2024). Indicative FY 2025 National Tax Allotment (NTA) shares of Local Government Units (LGUs) and gui | 04c:322 | LBM No. 90. Official text read. | States 41,905 barangays and a PHP 206,920,973,800 pool. Our 41,911 was wrong and has been corrected. | Full text | Supported after correction |
| 27 | Department of Education (2025). National Inventory Dashboard: Schools Division Office of Caloocan City (89 public schools) | 04c:324 | Dashboard could not be opened. | The figure of 89 public schools was not confirmed. | Not opened | UNVERIFIED |
| 28 | Department of Finance (2025). DOF Hearts series: DOF funds LGUs' Hearts projects through higher NTA. https://www.dof.gov.ph/d | 04c:326 | Official page found. | Reports higher tax-allotment funding for local projects. | Official page | Supported |
| 29 | Department of the Interior and Local Government (2010). Full disclosure of local budget and finances, and bids and public offerings (Memorandum Circula | 04c:388 | Official record located. | Full disclosure policy. Used only for the rule that local budgets are posted. The circular text itself was not read in full. | Record only | Supported (general point only) |
| 30 | Department of the Interior and Local Government (2023). Implementation of the Halina't Magtanim ng Prutas at Gulay (HAPAG) sa Barangay Project (Memoran | 04c:328 | MC 2023-001 found. | The HAPAG barangay gardening project. Matches the text. | Official page | Supported |
| 31 | Department of the Interior and Local Government (2024). Revised implementing guidelines on the Full Disclosure Policy and the Full Disclosure Policy Po | 04c:330 | Official record located. | Revised full disclosure guidelines. The circular text itself was not read in full. | Record only | Supported (general point only) |
| 32 | Dizdar et al. (2022). Investigation of the effect of load rate on creep and hysteresis errors in strain gauge and pie | 02:1296, 04e:260, 05a:184, 05b:172 | Matches Crossref and OpenAlex; no retraction flag. | Measured creep and load-rate effects in force sensors. Supports creep as an error source. | Abstract | Supported |
| 33 | Elkomy et al. (2026). TimescaleDB with PostGIS versus MongoDB for agricultural database workloads | 05a:188 | Matches Crossref and OpenAlex; no retraction flag. | Database speed, memory and delay figures match the text. | Abstract | Supported |
| 34 | Espressif Systems (2026). ESP32-S3 series datasheet: 2.4 GHz Wi-Fi + Bluetooth LE SoC (Version 2.2) | 05a:190 | Official PDF, version 2.2, dated 5 March 2026: matches. | ADC range 0 to 2900 mV with ±50 mV error, Wi-Fi peaks of 283 to 340 mA, and modem-sleep mode confirmed. | Full text | Supported |
| 35 | Farasat Memar & Manteghian (2024). Synthesis of calcium acetate nanoparticles in the reaction of acetic acid with calcite | 02:1300, 04a:686, 04b:531 | OpenAlex record; no retraction flag. Not in Crossref (404). Confirmed at the publisher and OpenAlex. | Rate rises with temperature and acid strength. The paper used 5 to 30% acid at 35 to 50 °C and does not say "directly proportional" or set a drain limit. Corrected. | Full text | Supported after correction |
| 36 | Fertilizer and Pesticide Authority (2023). Reinforcement of guidelines for application/filing fee, product registration fee, and Certifica | 04c:332 | FPA site could not be reached. | Registration fees (PHP 9,130 to 15,680) not confirmed. The text now says they must be confirmed with the FPA. | Not opened | UNVERIFIED |
| 37 | Fertilizer and Pesticide Authority (2025). Citizen's charter: External services (FY 2025 updated) | 04c:334 | FPA site could not be reached. | Same fees and steps as above, not confirmed. | Not opened | UNVERIFIED |
| 38 | Fertilizer and Pesticide Authority (n.d.). Frequently asked questions: Jurisdiction over organic and inorganic fertilizers | 04c:390 | FPA site could not be reached. | Split of duties between the FPA and BAFS not confirmed from this page. The law itself (PD 1144) was read. | Not opened | UNVERIFIED |
| 39 | Fishta & Fiori (2024). On the robustness of discrete-time and continuous-time sigma-delta modulators to conducted RFI | 02:1302, 04e:264, 05a:192, 05b:176 | Matches Crossref and OpenAlex; no retraction flag. | Studies radio interference in discrete-time ADC modulators. Supports shielding the ADC from Wi-Fi noise in general. | Abstract | Supported (general point only) |
| 40 | Fratz-Berilla et al. (2024). Evaluation of single-use optical and electrochemical pH sensors in upstream bioprocessing | 02:1304, 04d:265, 04e:266, 05a:194, 05b:178 | Matches Crossref and OpenAlex; no retraction flag. | Single-use pH probes lost accuracy as cultures aged. It does not name electrolyte loss or membrane fouling. Corrected. | Full text | Supported after correction |
| 41 | Fu et al. (2023). Correlations between organic matrix and eggshell properties of 3 kinds of eggshells in Muscovy | 02:1306, 04e:268, 05c:77 | Matches Crossref and OpenAlex; no retraction flag. | Muscovy duck shells of different quality had different organic matter and thickness. Matches the text. | Full text | Supported |
| 42 | Gautron et al. (2021). Avian eggshell biomineralization: An update on its structure, mineralogy and protein tool kit | 02:1308, 05c:79 | Matches Crossref and OpenAlex; no retraction flag. A correction notice exists (10.1186/s12860-021-00351-z). It is not a retraction. | Eggshell is calcite with a protein matrix. Matches the text. | Full text | Supported |
| 43 | González-Herbón et al. (2025). Assessment and deployment of a LSTM-based virtual sensor in an industrial process control loop | 02:1310 | Matches Crossref and OpenAlex; no retraction flag. Online 2024, issue 2025. | Estimates a hard-to-measure variable from other readings. Matches the text. | Abstract | Supported |
| 44 | Government Procurement Policy Board (2025). Implementing Rules and Regulations of Republic Act No | 04c:336 | Official text read (Sections 32 and 34). | Procurement modes match the text. | Full text | Supported |
| 45 | Guo et al. (2024). An autonomous edge box system architecture for industrial IoT applications | 02:1312, 04d:267, 04e:270, 05a:196 | Matches Crossref and OpenAlex; no retraction flag. | Edge box for smaller manufacturers. It does not cover clock sync, pin conflicts or SD storage. Corrected to "general approach". | Abstract | Supported after correction |
| 46 | Haleema et al. (2024). Comparative effects of calcium, boron, and zinc inhibiting physiological disorders, improving y | 02:1314 | Matches Crossref and OpenAlex; no retraction flag. | Foliar calcium at 0 to 0.9% on tomato in the field, with less blossom-end rot. Matches the text. | Full text | Supported |
| 47 | Hsieh et al. (2026). Thermodynamic modeling of aqueous acetic acid, butyric acid, and lactic acid solutions | 02:1316, 04d:269, 04e:272 | Matches Crossref and OpenAlex; no retraction flag. No abstract was in the indexes we used, and the publisher page refused access. Report 17 says the publisher shows one. | Title shows activity models for acetic acid solutions. It cannot support a 45 °C limit; that limit is now called a design choice. | Title only | Supported after correction |
| 48 | Indrayan (2023). Direct use of clinical tolerance limits for assessing the degree of agreement between two metho | 02:1320 | Matches Crossref and OpenAlex; no retraction flag. | Compares differences with tolerance limits set in advance. Supports setting the ±15% bound first. | Abstract | Supported |
| 49 | International Organization for Standardization (2023). ISO/IEC 25010: Systems and software engineering - Systems and software Quality Requirements and | 02:1322 | Paywalled standard; official page blocks automated access. | The 2023 edition renamed usability to interaction capability and portability to flexibility, and added safety (confirmed from a secondary summary by arc42). Our text used the 2011 names; corrected. | Secondary summary | Supported after correction |
| 50 | Jing et al. (2024). Role of calcium nutrition in plant physiology: Advances in research and insights into acidic so | 02:1324, 04c:338 | Matches Crossref and OpenAlex; no retraction flag. | Global review of soil acidity. It gives no Philippine figure and no longer carries that claim. | Abstract | Supported after correction |
| 51 | Kaewmanee et al. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of | 02:1462, 04c:412, 04e:328, 05c:109 | Matches Crossref and OpenAlex; no retraction flag. | Changes in salted duck eggs. Used for background only. | Abstract | Supported |
| 52 | Kalamaras et al. (2024). A low-cost IoT system based on the ESP32 microcontroller for efficient monitoring of a pilot an | 02:1326, 05a:198 | Matches Crossref and OpenAlex; no retraction flag. | ESP32 monitoring of a 60 L biogas reactor, checked against laboratory methods. Matches the text. | Full text | Supported |
| 53 | Kalaycı et al. (2025). Characterization and potential usage of selected eggshell species | 02:1328, 04a:688, 04b:533, 04c:340, 04d:273, 04e:276, 05c:81 | Matches Crossref and OpenAlex; no retraction flag. | Gives about 94% calcium carbonate, quoted from earlier work. Our 95% is now called an assumption that is slightly higher. It does not support 91% for duck, now called an assumed scenario. | Full text | Supported after correction |
| 54 | Kalbarczyk et al. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from diffe | 02:1330, 04a:690, 04b:535, 04c:342, 04e:278, 05c:83 | Matches Crossref and OpenAlex; no retraction flag. | Compared quail, hen, duck and pigeon shells as a calcium source. Matches the text. | Full text | Supported |
| 55 | Karlsons et al. (2023). Effects of Ca sprays on fruit Ca content and yield of tomato variety susceptible to blossom-end | 02:1332, 04a:692, 04b:537 | Matches Crossref and OpenAlex; no retraction flag. | Five calcium sprays gave no benefit on the tested outcomes. Matches the text. | Full text | Supported |
| 56 | Kemp, S (2025). Digital 2026: The Philippines | 02:1334 | Same report as the next row; now cited the same way. | 83.8% internet use in the Philippines. Matches the text. | Full page | Supported |
| 57 | Kemp, S (2025). Digital 2026: The Philippines | 04c:344 | Page opened. | 83.8% internet use in the Philippines. Matches the text. | Full page | Supported |
| 58 | Kok et al. (2024). A novel and self-calibrating weighing sensor with intelligent peristaltic pump control for real | 02:1336, 04e:280, 05a:200 | Matches Crossref and OpenAlex; no retraction flag. | Smart infusion device with a peristaltic pump and weight sensing. Used as a hardware analogy. | Full text | Supported (general point only) |
| 59 | Kulshreshtha et al. (2021). Impact of different layer housing systems on eggshell cuticle quality and Salmonella adherence | 02:1338, 04d:275, 04e:282, 05c:85 | Matches Crossref and OpenAlex; no retraction flag. | Cuticle of chicken eggs under different housing. It does not test duck shell in acid, and it gives no three-day storage limit. Corrected. | Full text | Supported after correction |
| 60 | Laborte & Hitalia (2025). Effects of various calcium sources and application methods on the growth, yield, and fruit qual | 02:1340, 04a:694, 04b:539, 04c:346 | Matches Crossref and OpenAlex; no retraction flag. | Eggshell extract in brown rice vinegar on tomato, 1:100, 250 mL per plant. Return on investment for the extract is 330.16% in the cost table and discussion, but 323.97% in the abstract (control 155.79%). We now cite the table value. | Full text | Supported after correction |
| 61 | Lau, Y. H (n.d.). Simple Fertilizer Calculator [Mobile application] | 02:1464 | Store page returned 404. | Used only to name an existing calculator app. | Not opened | UNVERIFIED |
| 62 | Li et al. (2022). The quality characteristics formation and control of salted eggs: A review | 02:1342, 04a:696, 04b:541, 04c:348, 04d:277, 04e:284, 05c:87 | Matches Crossref and OpenAlex; no retraction flag. | Review of how salted eggs form. Used for background on salted shells only. | Full text | Supported |
| 63 | Linnet (1999). Necessary sample size for method comparison studies based on regression analysis | 02:1466 | Matches Crossref and OpenAlex; no retraction flag. | Sample size for method comparison by regression; often more than 40 to 100 samples. Cited only for sizing in general. | Abstract | Supported |
| 64 | Liu et al. (2022). Combined EEMD with a novel flexible wavelet threshold function for weighing signal denoising ap | 02:1344, 04d:279, 04e:286, 05a:202 | Matches Crossref and OpenAlex; no retraction flag. Article number 5314532; the old page range was wrong and is corrected. | Uses EEMD and wavelets, not a Kalman filter. Now cited only for the need to remove weighing noise. | Abstract | Supported after correction |
| 65 | Liu et al. (2024). Study of load cell calibration based on adaptive Kalman filter algorithm | 02:1346, 05a:204, 05b:180 | Matches Crossref and OpenAlex; no retraction flag. | Adaptive Kalman filter for load-cell calibration. Matches the narrowed text. | Abstract | Supported |
| 66 | Liu & McAuley (2025). Simultaneous state-estimator tuning and parameter estimation for systems with nonstationary dis | 02:1348, 04e:288, 05a:206 | Matches Crossref and OpenAlex; no retraction flag. Online 2024, issue 2025. | Tuning of Kalman-type estimators in chemical processes. Matches the text. | Abstract | Supported |
| 67 | Mahato et al. (2024). Scanning electron microscope-based evaluation of eggshell quality | 02:1350, 04e:290, 05c:89 | Matches Crossref and OpenAlex; no retraction flag. | Layers and minerals of chicken eggshell. It does not test duck shell in acid. Corrected. | Full text | Supported after correction |
| 68 | Mahsup et al. (2024). Accuracy rate of least square support vector machine method and its various modifications: A fo | 02:1352 | Matches Crossref and OpenAlex; no retraction flag. | Reviews forecasting accuracy by MAPE; its top band is below 10%. The text now says that exactly 10% is our own choice and that this is not a chemistry standard. | Full text | Supported after correction |
| 69 | Mansoor et al. (2025). Integration of smart sensors and IoT in precision agriculture: Trends, challenges and future pr | 02:1354 | Matches Crossref and OpenAlex; no retraction flag. | Review of smart farm sensors. Matches the text. | Abstract | Supported |
| 70 | Mastul et al. (2023). The use of IoT on smart agriculture in the Philippines: A narrative review | 02:1356, 04c:350 | Matches Crossref and OpenAlex; no retraction flag. | Names connectivity and investment cost as barriers. It does not cover smartphone skills. Corrected. | Full text | Supported after correction |
| 71 | Menglieva et al. (2024). The technology of green synthesis of calcium acetate from quail egg shells | 02:1358, 04a:698, 04b:543, 05c:91 | Matches Crossref and OpenAlex; no retraction flag. | Quail shell with 10% acid: 76% yield, 72.57% crystallinity. It does not show high purity. Corrected. | Abstract | Supported after correction |
| 72 | Metropolitan Manila Development Authority (1999). MMDA Regulation No | 04a:720, 04b:565, 04d:297 | Issuance located in secondary listings only. | Used for waste separation at source. Official text not opened. | Record only | UNVERIFIED |
| 73 | Metropolitan Manila Development Authority (1999). Regulation governing proper refuse management at source in Metro Manila area and for other purp | 04c:392 | Same regulation as the row above, under a shorter title. | As above. | Record only | UNVERIFIED |
| 74 | Miller et al. (2025). The IoT and AI in agriculture: The time is now - A systematic review of smart sensing technolog | 02:1360 | Matches Crossref and OpenAlex; no retraction flag. | Review of IoT and AI in farming. Matches the text. | Full text | Supported |
| 75 | Mopera et al. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (Anas plat | 02:1362, 04a:700, 04b:545, 04c:352, 04d:281, 04e:292, 05c:93 | Matches Crossref and OpenAlex; no retraction flag. | The 1.03% is the salt content of salted eggs, not of shell. The shell calculation is now called hypothetical. | Abstract | Supported after correction |
| 76 | Muche et al. (2025). Influence of foliar-applied calcium concentrations on growth, yield, and quality of tomato (Sol | 02:1364, 04e:294 | Matches Crossref and OpenAlex; no retraction flag. | The abstract gives 0.3, 0.6 and 0.9% as calcium, not as calcium chloride. Our converted values were wrong and are corrected; the salt and its hydrate still need the full text. | Abstract | Supported after correction |
| 77 | National Economic and Development Authority Investment Coordination Committee (2016). Revisions on ICC guidelines and procedures: Updating the social discount rate from 15% to 10% | 04a:722, 04b:567, 04c:394 | Document could not be opened. | The 10% rate and whether it is still current were not confirmed. The text now says so, and 8% and 15% are shown. | Not opened | UNVERIFIED |
| 78 | National Organic Standards Board (2019). Formal recommendation on calcium acetate | 04c:396 | Official record read. | The board voted 0 to 14 on calcium acetate. Matches the text. | Full text | Supported |
| 79 | Nowaczewski et al. (2025). Physical and biochemical characteristics of Japanese quail (Coturnix japonica) eggs based on sh | 02:1366, 04e:296, 05c:95 | Matches Crossref and OpenAlex; no retraction flag. | Japanese quail eggs differed in shell thickness and calcium by shell colour. Matches the text. | Abstract | Supported |
| 80 | Nur’Aden et al. (2025). Smart processing of organic waste into liquid fertilizer: Automation, sensor validation and sys | 02:1368, 05a:208 | Matches Crossref and OpenAlex; no retraction flag. | pH 97.76% and DS18B20 99.12% accuracy, with a user screen. The abstract does not mention denoising or laboratory indices. Corrected. | Abstract | Supported after correction |
| 81 | Palileng et al. (2024). Design and architecture of BenguetFresh: An IoT-enabled data-driven system for sustainable agri | 02:1370 | Matches Crossref and OpenAlex; no retraction flag. Author order on the journal page could not be confirmed. | Design of an IoT farm system in Benguet. Used only as a local example of sensor use. | Abstract | Supported |
| 82 | Pawłowski et al. (2023). The influence of noise level on the value of uncertainty in a measurement system containing an | 02:1372, 04e:298, 05a:210, 05b:182 | Matches Crossref and OpenAlex; no retraction flag. | Measures ADC uncertainty under power-line interference. Supports the noise point in general. | Full text | Supported |
| 83 | Philippine Statistics Authority (2021). 2020 Census of Population and Housing (Proclamation No | 04c:354 | Site blocks automated access (403). | Population figure matched through search-index text of the official page. | Search-index text | Supported (general point only) |
| 84 | Philippine Statistics Authority (2025). Livestock and poultry quarterly bulletin, January to March 2025 | 02:1374, 05c:97 | Title corrected. Site blocks automated access. | 14.13 million ducks as of March 31, 2025. Our 14.01 million was wrong and is corrected. | Search-index text | Supported after correction |
| 85 | Philippine Statistics Authority (2025a). Philippine Standard Geographic Code (PSGC): National summary of provinces, cities, municipaliti | 04c:356 | Site blocks automated access. | Barangay counts (42,011 and 1,715) not confirmed on the page. | Not opened | UNVERIFIED |
| 86 | Philippine Statistics Authority (2025b). Livestock and poultry quarterly bulletin, January to March 2025 | 04c:358 | Same bulletin as the 2025 row above, cited as 2025b in the market study. | 14.13 million ducks as of March 31, 2025. | Search-index text | Supported after correction |
| 87 | Philippine Statistics Authority (2026). Livestock and poultry quarterly bulletin, October to December 2025 | 02:1376, 04c:360 | Title corrected. Site blocks automated access. | National chicken egg production for 2025 (847.78 thousand tonnes) matched only through search-index text. | Search-index text | Supported (general point only) |
| 88 | Presidential Decree No. 1144 (1977). Creating the Fertilizer and Pesticide Authority and abolishing the Fertilizer Industry Authorit | 02:1447, 04a:724, 04b:569, 04c:398, 04d:299 | Official text read. | Sections 8 and 9 cover handlers, registration and use. Matches the text. | Full text | Supported |
| 89 | Putri et al. (2025). Optimizing the utilization of egg shell waste for the production of liquid organic fertilizer i | 02:1378 | Matches Crossref and OpenAlex; no retraction flag. | Eggshell with 97 to 98.5% calcium carbonate. Our 95 to 98.5% was wrong and is corrected. | Full text | Supported after correction |
| 90 | Rahouma (2025). Estimating the weight percentage of acetic acid in samples of commercial vinegar from local mar | 02:1380, 04a:702, 04b:547, 04c:362, 04d:283 | Matches Crossref and OpenAlex; no retraction flag. | Thirteen vinegars in Libya, 1.14 to 5.74% by weight; one cane vinegar at 5.14%. It does not confirm a 4 to 5% band. Corrected. | Full text | Supported after correction |
| 91 | Raiymbekov et al. (2024). Dissolution kinetics of carbonates in low-grade microgranular phosphate ore using organic acids | 02:1382, 04a:704, 04b:549, 04e:300, 05a:212 | Matches Crossref and OpenAlex; no retraction flag. | Organic acids on phosphate ore. Only an analogy for eggshell. Corrected. | Full text | Supported after correction |
| 92 | Randahl (2026). This is not normal! (Re-) Evaluating the lower n guidelines for regression analysis | 02:1384 | Matches Crossref and OpenAlex; no retraction flag. Online 2025, issue 2026. | Sample size and skewness in linear regression, not limits of agreement. Corrected. | Full text | Supported after correction |
| 93 | Regional Tripartite Wages and Productivity Board – National Capital Region (2026). Wage Order No | 02:1386, 04a:706, 04b:551, 04c:364, 04d:285 | Official PDF read. | PHP 755 per day, non-agriculture. It also says NCR-27 never took effect. The effective date (26 September 2026) was seen only in secondary pages. | Full text | Supported |
| 94 | Republic Act No. 10068 (2010). Organic Agriculture Act of 2010 | 04a:728, 04b:573, 04c:404, 04d:305 | Official text read (Section 16). | Matches the text. | Full text | Supported |
| 95 | Republic Act No. 10173 (2012). Data Privacy Act of 2012 | 02:1451, 04a:730, 04b:575, 04c:406, 04d:307 | Official agency page could not be opened. | Used only to say that consent and data protection are required. | Not opened | UNVERIFIED |
| 96 | Republic Act No. 11511 (2020). An Act amending Republic Act No | 04c:408 | Official record located. | Adds the participatory guarantee system. The text was not read in full. | Record only | Supported (general point only) |
| 97 | Republic Act No. 11545 (2021). An Act reapportioning the First Legislative District of the City of Caloocan into two (2) legis | 04c:366 | Text read. | Splits the first district of Caloocan. Matches the text. | Full text | Supported |
| 98 | Republic Act No. 11993 (2024). An Act dividing Barangay 176 in Caloocan City into six separate and independent barangays (Bara | 04c:368 | Text read. | Divides Barangay 176 into six. Matches the text. | Full text | Supported |
| 99 | Republic Act No. 12009 (2024). New Government Procurement Act | 04c:370 | Read through its implementing rules. | Procurement law. Matches the text. | Implementing rules | Supported |
| 100 | Republic Act No. 7160 (1991). Local Government Code of 1991 | 04c:400, 04d:301 | Text read (Sections 285, 287, 352). | Shares and posting rules match the text. | Full text | Supported |
| 101 | Republic Act No. 9003 (2001). Ecological Solid Waste Management Act of 2000 | 02:1449, 04a:726, 04b:571, 04c:402, 04d:303 | Text read (Sections 10, 11, 32). | Section 11 does not require a barangay committee as our text said; Sections 10 and 32 give the barangay duties. Corrected. | Full text | Supported after correction |
| 102 | Sainz-Hernández et al. (2026). Eggshell waste valorization for sustainable agriculture: Applications, nanotechnology advances, | 02:1388 | Matches Crossref and OpenAlex; no retraction flag. | Eggshell waste is mostly landfilled or burned worldwide. Now carries that claim, with the note that no Philippine figure was found. The world total is now given as 8.5 to 9 million tons, not 8.59. | Full text | Supported after correction |
| 103 | Santiago et al. (2025). IoT-based monitoring and automatic fertilizer for Olmetie lettuce growth in greenhouse environm | 02:1390 | Matches Crossref and OpenAlex; no retraction flag. | Awareness 3.40 and technology 4.40 on a five-point scale. It did not show "expert usability of 3.40 out of 4". Corrected. | Full text (preprint) | Supported after correction |
| 104 | Saraliev et al. (2025). Egg by-products: Composition, bioactive potential, and utilization in the circular economy | 02:1392, 04c:372 | Matches Crossref and OpenAlex; no retraction flag. | Review of egg by-products and shell share. Matches the text. | Full text | Supported |
| 105 | Schiemer et al. (2023). An adaptive soft-sensor for advanced real-time monitoring of an antibody-drug conjugation react | 02:1394, 04e:302 | Matches Crossref and OpenAlex; no retraction flag. | Extended Kalman filter fitted to process data. Matches the text. | Abstract | Supported |
| 106 | Shyichuk et al. (2025). Calcium determination by complexometric titration with calcein indicator using webcam for endpo | 02:1396 | Matches Crossref and OpenAlex; no retraction flag. | Automatic titration with a standard deviation as low as 0.1 µmol. Now described as instrumented, not manual. | Full text | Supported after correction |
| 107 | Silva et al. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste | 02:1398, 04a:708, 04b:553, 04c:374, 04d:287, 04e:304, 05a:214, 05b:184 | Matches Crossref and OpenAlex; no retraction flag. | Eggshell in vinegar at 500 mL and 1,000 rpm, about 29 hours (the 24 h in the paper is a drying step), with about 40% less shell than the acid could dissolve. The text now says our unstirred batch may be slower. | Full text | Supported after correction |
| 108 | Silveira et al. (2024). Is the Bland-Altman plot method useful without inferences for accuracy, precision, and agreemen | 02:1400 | Matches Crossref and OpenAlex; no retraction flag. | Proposes formal tests as an alternative to the Bland-Altman plot. Our text credited it with our own way of reading the limits. Corrected. | Full text | Supported after correction |
| 109 | Song et al. (2023). Design of factory environmental monitoring system based on ESP32 | 02:1402, 05a:216, 05b:186 | Matches Crossref and OpenAlex; no retraction flag. | ESP32-S3 factory monitoring node. Matches the text. | Abstract | Supported |
| 110 | Strelec et al. (2023). Eggshell-waste-derived calcium acetate, calcium hydrogen phosphate and corresponding eggshell m | 02:1404 | Matches Crossref and OpenAlex; no retraction flag. | Yield is per 100 g of wet shell (90 g shell in 1,350 mL). The basis was missing and is corrected. | Full text | Supported after correction |
| 111 | Temoshok et al. (2025). Digital identity guidelines: Authentication and authenticator management (NIST Special Publicat | 05a:218 | Matches Crossref and OpenAlex; no retraction flag. | NIST rules on passwords and authenticators. Matches the text. | Full text | Supported |
| 112 | Texas Instruments (2024). ADS111x ultra-small, low-power, I2C-compatible, 860-SPS, 16-bit ADCs with internal reference, o | 04e:306, 05a:220, 05b:188 | SBAS444E, December 2024: matches. | ±4.096 V range = 0.125 mV per step; input limit VDD + 0.3 V. Matches the text. | Full text | Supported |
| 113 | Texas Instruments (2025). Fundamentals of precision ADC noise analysis (Literature No | 05a:222, 05b:190 | SLYY192A, 2025: matches. Link and number made the same in both papers. | General ADC noise terms. Matches the text. | Full text | Supported |
| 114 | Tolentino et al. (2021). Development of an IoT-based intensive aquaculture monitoring system with automatic water correc | 02:1406 | Matches Crossref and OpenAlex; no retraction flag. | Local aquaculture system that reads six water values and corrects them automatically. The growth figures of 30.70% and 20.76% are not in the abstract and could not be confirmed. | Abstract | UNVERIFIED |
| 115 | Tomažič (2023). Intelligent soft sensors [Editorial] | 02:1408 | Matches Crossref and OpenAlex; no retraction flag. | Editorial that introduces soft sensors. Matches the text. | Full text | Supported |
| 116 | Tran et al. (2024). Analysis and performance comparison of IoT message transfer protocols applying in real photovol | 02:1410, 04e:308, 05a:224 | Matches Crossref and OpenAlex; no retraction flag. | Compares HTTP, MQTT and AMQP. Matches the text. | Abstract | Supported |
| 117 | U.S. Environmental Protection Agency (1983). Method 215.2: Calcium (titrimetric, EDTA) | 02:1468, 05c:111 | Official method read. | EDTA titration at pH 12 to 13 with murexide or Eriochrome Blue Black R. It does not name Patton-Reeder. Corrected. | Full text | Supported after correction |
| 118 | Ur Rahman et al. (2024). Aluminum phytotoxicity in acidic environments: A comprehensive review of plant tolerance and ad | 02:1412 | Matches Crossref and OpenAlex; no retraction flag. | Global review of aluminium toxicity. It gives no Philippine figure and no longer carries that claim. | Abstract | Supported after correction |
| 119 | Varma N et al. (2025). Vibration suppression of load cell signal using digital filters | 02:1414, 04e:310, 05a:226, 05b:192 | Matches Crossref and OpenAlex; no retraction flag. | Digital filters for load-cell vibration. Matches the narrowed text. | Abstract | Supported |
| 120 | Vasquez et al. (2024). Evaluating eco-friendly soil neutralizers: The use of pulverized eggshells and clam shells in e | 02:1416 | Matches Crossref and OpenAlex; no retraction flag. | Ground eggshell brought rice soil to pH 7.71, near a commercial product (7.84). It does not show local supply. Corrected. | Abstract | Supported after correction |
| 121 | WWF-Philippines (2026). Project COPE (Circular Operations for a Plastic Pollution-Free Environment): Caloocan City capa | 02:1432, 04c:380 | Official page opened. | Plastic and materials-recovery project in Caloocan. Matches the text. | Full page | Supported |
| 122 | Wang et al. (2023). Apache IoTDB: A time series database for IoT applications | 02:1418, 04e:312, 05a:228 | Matches Crossref and OpenAlex; no retraction flag. | Apache IoTDB handles late data. Matches the text. | Abstract | Supported |
| 123 | Wang et al. (2023). The pigments in eggshell with different colour and the pigment regulatory gene expression in co | 02:1420 | Matches Crossref and OpenAlex; no retraction flag. | Pigments in blue eggshells. Matches the text. | Abstract | Supported |
| 124 | Wang et al. (2025). Transcriptome-based analysis reveals relationship between duck eggshell color and eggshell stre | 02:1422, 04e:314, 05c:99 | Matches Crossref and OpenAlex; no retraction flag. | Green duck shells were stronger than white ones within one line. It does not compare breeds. Corrected. | Full text | Supported after correction |
| 125 | Wang et al. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling techno | 02:1424, 04c:376, 04e:316, 05c:101 | Matches Crossref and OpenAlex; no retraction flag. | Salted eggs. Used for background only. | Abstract | Supported |
| 126 | Wegner et al. (2026). Quality parameters of table eggs depending on genotype and age in selected laying hens | 02:1426, 04a:710, 04b:555 | Matches Crossref and OpenAlex; no retraction flag. | Egg quality. Matches the text. | Abstract | Supported |
| 127 | Wellman-Labadie et al. (2010). Antimicrobial activity of lipophilic avian eggshell surface extracts | 02:1470, 04e:330, 05c:113 | Matches Crossref and OpenAlex; no retraction flag. | Tested antimicrobial activity of waxy shell extracts; the duck extract showed none. It did not measure wetting or dissolution. Corrected. | Abstract | Supported after correction |
| 128 | Wellman-Labadie et al. (2008). Antimicrobial activity of the Anseriform outer eggshell and cuticle | 02:1472, 04e:332, 05c:115 | Matches Crossref and OpenAlex; no retraction flag. No abstract in the open index. | Antimicrobial proteins of waterfowl shells. It did not measure wetting or dissolution. Corrected. | Title and record | Supported after correction |
| 129 | Wongnen et al. (2023). A novel approach for the production of mildly salted duck egg using ozonized brine salting | 02:1428, 04e:318, 05c:103 | Matches Crossref and OpenAlex; no retraction flag. | Salted duck eggs with ozonized brine. Used for background only. | Full text | Supported |
| 130 | Wu et al. (2025). Exogenous calcium on calcium accumulation, uptake and utilization in tomato | 02:1430, 04a:712, 04b:557, 04c:378, 04d:289, 04e:320 | Matches Crossref and OpenAlex; no retraction flag. | Calcium chloride at 1,083 to 2,167 mg Ca/L raised tomato yield and quality. Matches the text. | Full text | Supported |
| 131 | Yang et al. (2025). Proof-of-concept study of a CD-type microfluidic titration system with an ISFET sensor for micr | 02:1434 | Matches Crossref and OpenAlex; no retraction flag. | Automated titration on a small spinning disc with an ion sensor. Used only as an example of automated titration. | Full text | Supported |
| 132 | Zhang et al. (2023). Backward-sort for time series in Apache IoTDB. In 2023 IEEE 39th International Conference on Da | 02:1436, 05a:230 | Matches Crossref and OpenAlex; no retraction flag. | Sorting of late sensor data. Matches the text. | Abstract | Supported |
| 133 | Zhang et al. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related | 02:1438, 04a:714, 04b:559, 04c:382, 04e:322, 05c:105 | Matches Crossref and OpenAlex; no retraction flag. | Compared shells of young and old laying ducks. It does not compare breeds. Corrected. | Full text | Supported after correction |
| 134 | Zhang et al. (2026). Eggshell membrane: Composition, extraction, functional properties, and high-value applications | 02:1440, 04d:291 | Matches Crossref and OpenAlex; no retraction flag. | Review of eggshell membrane uses and separation. Matches the text. | Abstract | Supported |
| 135 | Zhuang et al. (2024). Temperature field analysis and compensation improvement of load cell | 02:1442, 04e:324, 05a:232, 05b:194 | Matches Crossref and OpenAlex; no retraction flag. | Temperature effects on load cells. Supports the need for a drift check. | Full text | Supported |
| 136 | Ďud’ák et al. (2023). A low-power data logger with simple file system for long-term environmental monitoring in remot | 02:1298, 04d:263, 04e:262, 05a:186, 05b:174 | Matches Crossref and OpenAlex; no retraction flag. | Data logger with three connection modes. Matches the text. | Abstract | Supported |
| 137 | İkiz et al. (2024). Mitigating tipburn through foliar calcium application in indoor hydroponically grown mini Cos l | 02:1318, 04d:271, 04e:274 | Matches Crossref and OpenAlex; no retraction flag. The published title has spelling errors ("Mitigating Tipburn True Foliar..."); ours is silently corrected. Decide whether to keep the printed form. | Red lettuce: promising at 200 to 800 ppm. Green lettuce: negative at 600 to 1,000 ppm. The text gave only the good result. Corrected. | Full text | Supported after correction |

Every in-text citation has a reference entry, and every entry is cited in its own paper.

## 5. Recalculated numbers

| Quantity | Inputs | Result | Changed? |
|---|---|---|---|
| Calcium at full conversion | 134.2 g shell at 95% carbonate; 4.0 L of 4.5% w/v acid | 51.05 g Ca, or 12.76 g/L | No |
| CO2 released; acid left | Same | 56.06 g; 27.01 g | No |
| Calcium at the five levels | 60, 70, 80, 90 and 100% recipe in 4.0 L | 7.66, 8.93, 10.21, 11.49 and 12.76 g/L | Now listed |
| Final pH | pKa 4.756; ionic strength 0.955 M | 5.51 ideal; 5.40 Davies; about 5.20 with assumed ion pairing (log K about 1.2) | Third value is new. At 5.0% acid: 5.27, 5.16 and 4.96 |
| CO2 kept in the liquid | 4.0 L at 25 °C and 1 atm; pH 5.2 to 5.5 | 5.88 g dissolved; 6.46 to 7.03 g with bicarbonate, written as 6.5 to 7.0 g | Was 5.89 g without bicarbonate |
| Effect of that CO2 on the estimate | 5.88 g in 4.0 L | 1.34 g Ca/L: 10.5% at full strength, 17.5% at the 60% level | Now stated |
| Vinegar use | 30 validation (96 L), 5 commissioning (20 L), 5 manual (20 L) | 136 L expected with 4.5% lots; 142.3 L if the three lowest levels use 4.0% lots; 160 L budgeted; 171 L bought, so 35 L or 28.7 L is left | 136 L is new; the 4.0% case was added in section 13 |
| Sample titrations | 90 validation + 15 manual + 3 seedling batch + 12 rechecks + 22 completion checks | At least 142 | Was 105, then 108, then 120 |
| Fixed 1:500 spray | 3.0 mL of 12.76 g/L stock + 1,500 mL water | 25.5 mg Ca/L | No |
| Calculator dose | Same target, 15% margin | 2.61 mL, rounded down to 2.6 mL | New |
| Injury upper bound (one-sided 95%) | 0 of 3 plants; 0 of 10 plants | 63%; 26% | New |
| Filter rate uncertainty | q = 0.000001, R(z) = 0.04 | 17.19 g/h at 2 s; 21.85 g/h at 60 s | No |
| Rates that pass the shipped 30.0 g/h check once settled | 30.0 minus the values above | Below 12.81 g/h at 2 s; below 8.15 g/h at 60 s | Second value is new |
| Break-even value retention with a dehydrator | 2.5 h; 2.75 h per batch | 54.8412% and 56.2853%, so the gates are 54.9% and 56.3% | The old gate of 54.8% gave NPV -PHP 61.19 and -PHP 2,207.73 |
| Break-even value retention, full stack | Without and with the UPS bought in Year 0 | 57.9492% and 58.1933%, so the gates are 58.0% and 58.2% | 58.2% was written as 58.19% |
| Duck shell, mass-adjusted | 134.2 × 0.95 / 0.91 = 140.0989 g | PHP 23,524.55 gross; PHP 8,573.88 net; NPV PHP 17,598.21 | Was 23,524.57 and 8,573.90 |
| Research cost, net of glassware | Itemized costs + 10% contingency | PHP 30,331.75 | No |
| Research headroom | PHP 32,500 planned | PHP 2,168.25, or short PHP 831.75 without the barangay share | Shortfall is new |
| Base economic NPV; fiscal NPV | 24 batches a year, 10%, 5 years | PHP 19,424.19; -PHP 56,879.56 | No |
| NPV at 76% of the shell limit | 38.7992 g Ca per batch | -PHP 1,984.58; full stack -PHP 18,360.50 | Was -1,979.72; -18,355.64 |
| NPV if CalBor is 28.5 g/L | PHP 33.68 per g Ca | PHP 24,118.03; full stack PHP 7,742.11 | New sensitivity |
| NPV if CalBor is 34.2 g/L | 2.85% by weight, assumed density 1.2; PHP 28.07 per g Ca | PHP 8,471.90; full stack -PHP 7,904.02 | New sensitivity |
| National tax share per barangay | PHP 206,920,973,800 pool; 41,905 barangays | PHP 3,802,188 a year (20% fund share); PHP 19,010,942 in all | Was 3,802,124; 19,010,619 |
| Plants one unit could cover | 48,096 L a year; 26 to 52 L per plant | About 925 to 1,850 plants; 4 to 37 gardens | Now listed |
| Plants six units could cover | 288,576 L a year; same basis | About 5,550 to 11,100 plants; 19 to 222 gardens | Was 11,000 to 22,000; 20 to 80 |

**File checks.** 02 and 03 have the same SHA-256 hash. Files 01, 06, 08, 08a and 09 to 15 match the hashes taken before editing. At that time, a search for the old values above found none left in the edited papers. Report 18 later found others that we had missed (section 13).

## 6. Decisions needed

| Who | Decision | Proposed answer in the papers | Where |
|---|---|---|---|
| Adviser | Title. "Automated Concentration Measurement" promises more than an estimate checked by titration | Suggested: "EGGSFERT: An IoT-Based Smart Reactor for Converting Waste Eggshells into Liquid Calcium Fertilizer with Automated Concentration Estimation". Title not changed | 02a |
| Adviser | Schedule, and whether March 2027 is still possible | Table 3.7.1; decide on batch count on January 31 | 02, Section 3.7 |
| Adviser | Where the 30 batches are run | Supervised bench at the university or another approved site, before barangay installation | 02, Section 3.1.4 |
| Adviser | Expert consultation in place of a permit | The team reports that the course and adviser do not require a permit for the supervised test. Please confirm this in writing. How PD 1144 applies to small internal research is not confirmed with the Fertilizer and Pesticide Authority (FPA) | 02, Sections 3.2.2, 3.6 and 3.7 |
| Adviser | Adapted manual method | Same cane vinegar, same recipe and unroasted shell in both arms | 02, Section 3.2.1 |
| Chemist | Age limit of the research batch; use of weak vinegar | 45 days with retests before each application; less shell for lots of 4.0 to 4.5% | 02, Sections 1.4.2 and 3.2.2 |
| Adviser | If batches are slow | Stir the reactor, run fewer batches with wider uncertainty, or move the defense | 02, Section 3.7 |
| Adviser | Pre-test and plant rules, injury scale, batch age and retest limits | Section 3.2.2 text marked proposed | 02 |
| Adviser and statistician | Scoring rule and forecast rule | One value per batch; at least 27 usable pairs and at most 3 failed estimates; total time scored at 6 h, with at most 2 of 22 batches unscored | 02, Section 3.2.1 |
| Statistician | Paired test for five lots; main plant outcome; other comparisons as secondary | Pitman-Morgan, with a lost pair dropped and not repeated, and each outcome using its own number of pairs; worst injury score per plant; day-28 dry mass for growth; follow-up tests on the blocks each pair has, with Holm adjustment for all pairs; Table 3.2.1 | 02, Sections 3.2.1 and 3.2.2 |
| Adviser | How the manual batches end | First check on day 7, then daily; finished at the first check with no visible bubbles; 14 days at most | 02, Section 3.2.1 |
| Adviser and chemist | How the end of the reaction is read from the weight log | Loss over the last 60 minutes, updated every 60 s, below the limit for six readings in a row | 02, Section 3.2.1 |
| Adviser and chemist | How the five commissioning runs are divided | Two blank and three with shell, with at least one at full strength and one at the 60% level | 02, Sections 3.2.1 and 3.7 |
| Adviser | Place of the seedling test | Campus nursery; Barangay 173 only with written endorsement | 02, Sections 3.2.2 and 3.7 |
| Adviser | What must be ready before installation at the barangay | Endorsement and Memorandum of Agreement, Hardware Gates 1 to 5, Validation Gates 1 to 7, operational gates, temperature compensation, safety sign-off. Still to decide: whether Validation Gate 7 must be passed, or only completed and reported | 02, Table 3.7.2 |
| Adviser and statistician | What to do if a batch spills in the 2 h after the accuracy sample | No separate rule is written yet | 02, Section 3.2.1 |
| Statistician | Whether the Friedman test is run when fewer than eight blocks are complete | No separate rule is written yet | 02, Section 3.2.2 |
| Adviser and statistician | Scoring of the software questionnaire | Equal weight for each characteristic; blank answers left out and counted; overall satisfaction reported but not in the pass rule | 02, Section 3.2.1 |
| Chemist | Titration method, indicator proof, replicate and recovery limits | 0.01 M EDTA, 5 to 10 mg Ca per aliquot; 2% spread; 95 to 105% recovery | 02, Section 3.2.1 |
| Chemist | Release pH of 5.20 and the ion-pairing value | Hold any batch below 5.20 | 02, Section 3.1.2; 04d |
| Chemist | Whether one fixed correction, R, may cover kept CO2 and the other small losses | Average of the commissioning runs with shell, fitted and used on the same basis | 02, Sections 3.1.2 and 3.2.1 |
| Chemist | Calcium already in the vinegar and water | Assayed once per lot and subtracted from the titrated value | 02, Section 3.2.1 |
| Adviser | Whether CalBor Supreme suits seedlings | Check the label before buying; otherwise choose another calcium spray or drop T2 | 02, Section 3.2.2 |
| Agronomist | Seedling age and stage | 21 days at pre-test, 28 at transplant, two true leaves | 02, Section 3.7 |
| Team | Share per member of the PHP 4,500 top-up (seven names on the cover) | Total only | 04b |
| Team | Which CalBor label values to use | 3.0% base, 2.85% as a sensitivity | 04a, 04b |

## 7. What is UNVERIFIED or needs lab or field work

**Could not be opened or confirmed**

- FPA website: registration fees, charter steps, and the split of duties with the Bureau of Agriculture and Fisheries Standards.
- Whether the 10% government discount rate is still current, and the 2016 document behind it.
- Philippine Statistics Authority pages (blocked): values were matched through search-index text only, and the barangay counts were not confirmed.
- The count of 89 public schools, the product standard PNS/BAFS 183:2023, the MMDA regulation text, the Data Privacy Act page, the barangay list page, the Bluetooth specification, and the calculator app page.
- The ISO 25010 text and the 2025 pharmacopoeia edition. We used a secondary summary and an earlier edition.
- Growth figures of 30.70% and 20.76% in Tolentino et al. (2021).
- The CalBor Supreme label: strength, basis, density and ordinary price (PHP 960 is listed as a field-trial price).
- The effective date of the wage order, seen only in secondary pages.

**Needs lab or field work**

- Batch time without stirring, conversion, final pH, evaporation and kept CO2.
- Carbonate content of each shell lot and acidity of each vinegar carboy.
- Whether Patton-Reeder titration works in this acidic, concentrated liquid.
- Load-cell creep and loaded weight, and the real gain of the pH board.
- Accuracy of the estimate and the forecast, labor time, leaf injury, plant growth and shelf life.
- Local shell supply, garden demand and real purchases. The positive cost result depends on these.

## 8. Independent checker

**The checker's verdict was FAIL.** It ran once, read-only, on the text before the fixes below. As instructed, no second checker was started, so these last fixes were rechecked only by us.

It confirmed the main numbers, the protected files, the matching copies of 02 and 03, and the details of all 89 DOI references. It compared 25 claims with their sources, mostly abstracts.

| Checker finding | Valid? | What we did |
|---|---|---|
| High: Argonza et al. described as a pechay study | Yes. We introduced this error | Changed to bell pepper in 04c |
| Medium: main plant comparison stated two ways | Yes | T4 against T1 is the main one everywhere; the others are secondary |
| Medium: 1:500 and the 15% margin still mixed | Yes | Separated in 02, 04a and 04d |
| Medium: seedling pass rule differs in 04e | Yes | Now applies to T3 and T4 in both papers, or T4 only when T3 becomes a water control |
| Medium: interviews, survey and garden count missing from the schedule | Yes | Added to February 15 to 28 |
| Medium: forecast scored against the system's own finish signal | Yes | Separate reference time, timeout rule and missing-forecast rule added as proposals |
| Medium: no laboratory acceptance limits | Yes | Starting limits and a repeat rule added as proposals for the chemist |
| Low: no rule for lost plants | Yes | Rule added as a proposal |
| Low: CalBor suitability for seedlings | Yes | Label check added before purchase |
| Low: "proves" in 04a | Yes | Changed to "shows" |
| Low: line endings of 05 | No | The file had the same line endings before our edits |
| Low: code-style names at 02:896-906 | Old text | Left as is. They name database tables in the design section |
| `repository_map.md` changed | Expected | You asked for reports 15 and 16 to be added there |
| İkiz et al. result by cultivar not confirmed | Confirmed by us | The full text says the green cultivar had negative tipburn results and the red one was promising |
| Laborte and Hitalia details not confirmed | Confirmed by us | The full text gives brown rice vinegar, 25 mL in 2.5 L, 250 mL per plant, and 155.79%. The extract value was still wrong at this stage (see section 11) |
| Cover title | Adviser's decision | Listed in section 6 |

**What it did not see:** this report, reports 09 to 14, and the fixes in the table above. It could not open the CalBor page or the statistics authority site, and could not confirm the Asio et al. figure or the 4.40 score in Santiago et al. We read the last two in full text, and the CalBor page earlier in this work.

## 9. Skills used

| Skill | Why |
|---|---|
| scientific-critical-examination | Chemistry, statistics and method checks |
| literature-and-citation-audit | Source checks. Its advice to add an email to index requests was not followed, as instructed |
| thesis-manuscript-alignment | Carrying each change through all papers |
| feasibility-and-cba-modeling | Cost model and sensitivities |
| thesis-defense-panel-judge | Looking for questions a panel would ask |

No installed skill outside the repository added anything for citations, statistics, experimental design or academic editing. These plugins looked useful but need installing, so they were not used: Research Desk, Three Pass Research, Research integrity, Research Paper Writing, and research-superpowers.

## 10. Google Doc tabs to update

The Google Doc "Bobs Copy of EGGSFERT Repository" was opened read-only to list its tabs. Nothing in it was changed.

| Tab | Local file | Needs updating |
|---|---|---|
| Chapter 1-3 Final | 02 | Yes, the largest change |
| Cost-Benefit Analysis | 04a | Yes |
| FF: Panel Edition | 04b | Yes |
| MF: Panel Edition | 04c | Yes |
| OF: Panel Edition | 04d | Yes |
| TF: Panel Edition | 04e | Yes |
| Schematic :) | 05 | Yes, one sentence |
| Literature Studies | 05a | Yes |
| IoT Hardware Specification | 05b | Yes |
| Multi-Species Feasibility & Cross-Exam | 05c | Yes |
| User Stories | 07 | Yes |
| Cover Page | 02a | Only if a new title is approved |
| Project Proposal, Baranggay Appointment, TO-DOS, SDP Reporting | 01, 06, 08, 08a | No |
| Feasibility Studies | None | No, it is an empty parent tab |

## 11. Report 17 findings

Report 17 reviewed commit 78c5806 and gave a FAIL with 20 findings. We checked each one against the papers and, where we could open it, the source. None was wrong. Fifteen were confirmed in full and five in part. "Proposed" means the rule is written in the papers and still needs approval. Report 18 later judged 13 of these 20 points only partly solved (H1 to H5, M1 to M5, M7, L2 and L3). The table shows what was changed at the time; section 13 shows the later changes.

| ID | Verdict | What changed | Where | Still open |
|---|---|---|---|---|
| H1 | Confirmed | Validation runs on a supervised bench; barangay installation comes later. Table 3.7.2 lists what each activity needs first and what moves if it is late | 02, Sections 3.1.4, 3.6 and 3.7 | Adviser approval of the site and of testing without a permit |
| H2 | Confirmed | Usable pair, quantification limit, repeats, failed estimates and a three-step verdict are defined | 02, Section 3.2.1; 04e | Statistician approval of 27 usable pairs and 3 failed estimates; the values of R and the quantification limit come from commissioning |
| H3 | Confirmed | Total time from the start is the scored value. A timeout counts as a batch that cannot be scored | 02, 04e, 07 | Statistician approval |
| H4 | Confirmed | Table 3.2.1 covers each pre-test and plant-loss outcome. Growth is tested at day 28 only | 02, Section 3.2.2; 04e | Statistician and adviser approval |
| H5 | Partly confirmed | Final analysis starts March 15. The research batch has its own 45-day limit and is retested before every application. The papers had already stated its age | 02, 04d | Chemist approval; batch and turnaround times |
| H6 | Confirmed | 330.16% replaces 323.97% | 02 | None |
| M1 | Partly confirmed | The levels are 0.3, 0.6 and 0.9% calcium, so 3.0, 6.0 and 9.0 g Ca/L nominal | 04e | Salt and hydrate: we could not open the full paper |
| M2 | Confirmed | Each pH model is named. At 5.0% acid they give 5.27, 5.16 and 4.96 | 02, 04d, 04e | Chemist; measured pH |
| M3 | Confirmed | 3.0% w/v is stated as an assumption, PHP 960 as a field-trial price, and T2 as a formulation comparator | 02, 04a to 04e, 05c | Bottle label and ordinary price |
| M4 | Confirmed | The manual method is now an adapted one, with the same vinegar and recipe in both arms. Recovered calcium mass is added | 02, 04e, 07 | Statistician and adviser approval |
| M5 | Confirmed | Weak vinegar has a rule, shell use is at most about 4.56 kg, and 90 titrations are 30 sets of three | 02, 04c | Titrate each carboy |
| M6 | Confirmed | All six statements narrowed, everywhere they appear | 02, 04a to 04e, 05a to 05c | None |
| M7 | Confirmed | Labor hours and equipment are named separately for each threshold | 02 | Labor time from Objective 5 |
| M8 | Partly confirmed | Liquid that is not released has its own disposal record. The two drain statements covered different settings, and both now name their route | 02, 04c, 04d, 05, 07 | Written waste route for the site |
| M9 | Confirmed | Section 5 of this report now gives one unit and six units separately | Section 5 | None |
| M10 | Partly confirmed | Section 4 is renamed and states its limits. We could not open the page said to show the Hsieh et al. abstract | Section 4 | Page-level notes for each claim are not done |
| L1 | Confirmed | 8.5 to 9 million tons; exactly 10% is called our own choice | 02 | None |
| L2 | Confirmed | 76.3%, PHP 19,417.79 and PHP 9,981.29. The tariff stays a planning rate, with the published PHP 14.7833 beside it | 02, 04a, 04b, 05c | Rate class of the site |
| L3 | Confirmed | Only raw duck passes the 68.27 h storage limit on the 26 h reference | 04e | Real batch time |
| L4 | Partly confirmed | The status line is dated. The printed title of İkiz et al. was already disclosed | This report | Choose the title form |

**Found while checking report 17**

- With an assumed 8 h turnaround, batches at the stirred 29 h would allow only about 27 runs in the 42 days. All 30 need an average of about 25.6 h or less. This is now in Section 3.7 of 02.
- At the published 1:10 ratio, 4.0 L of vinegar takes about 400 g of shell and could reach about 15.0 g Ca/L, so the two arms would not have been alike.
- PD 1144 covers making fertilizer as well as using it. The papers now say so.
- "24 to 29 h" was wrong in seven papers. The source says about 29 h.

**Left as to be determined, because they need test data:** the kept-CO2 correction, the end-of-reaction limit, the quantification limit, batch and turnaround time, conversion, final pH, the test strength, labor time, accuracy, shelf life and plant results.

## 12. Independent double-check by a second AI model

After the section 11 changes, a second AI model checked the papers without seeing our explanation of the changes. It gave a FAIL with 2 high, 8 medium and 9 low findings. We checked each one and all 19 were right. Most were gaps in rules we had just written. The text was changed for each one, but not every change held: report 18 found problems in some of them, and those rows point to section 13. "Proposed" rules still need approval.

| Finding | Level | What changed | Where |
|---|---|---|---|
| Sampling at the end of a batch did not fit the accuracy and titration rules | High | One named accuracy sample, taken before any other. One later check sample, titrated once. Total is now at least 142 titrations. Section 13 (H3 and M1) then fixed the time and volume used | 02, Section 3.2.1; 04b |
| Pre-test table contradicted the text when a middle strength fails | High | Rows now depend on the chosen test strength | 02, Table 3.2.1; 04e |
| A power cut fitted two opposite rules | Medium | An outside fault comes first and is repeated once. It is never a failed estimate | 02, Section 3.2.1 |
| No rule if the research batch passes 45 days | Medium | It is not used further; the replacement rule applies | 02, Section 3.2.2 |
| Batches could be made before the permit answer | Medium | First fixed by waiting for the FPA reply. The team then removed that wait (see below) | 02, 04a to 04d |
| Installation had no date | Medium | Shown as "No date set"; it may follow the defense | 02, Section 3.7 |
| Old wording said the barangay was the validation site | Medium | Bench and barangay sites are separated | 02, Section 3.1.4 |
| Old pre-test rule in the technical study | Medium | Matches Chapter 3 | 04e |
| Garden counts in three papers | Medium | 19 to 222 gardens for six units | 04a, 04b, 04c |
| Lost plants and the pass rule | Medium | "Scored" is defined | 02, Section 3.2.2 |
| pH margin without the ion-pairing case | Low | Caveat added | 02, 04e, 05a |
| Table number | Low | Renumbered to Table 3.2.1 | 02 |
| Duck value PHP 17,598.27 | Low | PHP 17,598.21, as in 04a and 04b | 05c |
| Seedling titrations listed as 3 | Low | 15, with the rechecks | 04b |
| Sink wording | Low | Sink is for rinse water only | 04d |
| Weak vinegar in validation | Low | A 4.0% lot serves the 60, 70 and 80% levels only | 02, Section 1.4.2 |
| Shell roasting in one arm only | Low | No roasting in either arm | 02, Section 3.2.1 |
| Wrong line reference for CalBor | Low | Corrected | This report |
| Smallest number of pairs for the adjusted tests | Low | Seven for the two secondary comparisons; a follow-up test is named for growth | 02, Section 3.2.2 |

**Second check, on the corrected papers.** A fresh copy of the same model gave another FAIL, with no high findings, 6 medium and 6 low. All 12 were right, and the text was changed for each. We checked these changes ourselves. Report 18 then showed that two of the new rules, on lost pairs and on eight blocks, were wrong or in conflict with others. Section 13 replaces them.

| Finding | Level | What changed | Where |
|---|---|---|---|
| One reference still named the old table number, although we had called it fixed | Medium | Corrected | 02, Section 3.2.2 |
| Blank runs could start with a safety item missing | Medium | Only a late chemist review lets blank runs go ahead | 02, Table 3.7.2 |
| The software that gives the scored values was not listed as needed first | Medium | Added before the settings lock, with other January work | 02, Sections 3.6 and 3.7 |
| A user story said "validated" | Medium | Now "validation pending" | 07 |
| No age rule for a replacement batch | Medium | No more than 45 days old on each day of use | 02, Section 3.2.2 |
| Sensor faults could be classed two ways | Medium | Measuring-system faults count as failed estimates; power cuts, leaks, spills and handling mistakes do not | 02, Section 3.2.1 |
| No rule for a missed check sample | Low | The batch then has no valid reference time | 02, Section 3.2.1 |
| No rule for a lost manual pair | Low | Repeat once from a new lot, or drop the pair and recalculate. Replaced in section 13 (H2): the pair is dropped | 02, Section 3.2.1 |
| Smallest number of pairs was stated too simply | Low | Corrected, with a limit for eight blocks. The limit was wrong and was removed in section 13 (H4) | 02, Section 3.2.2 |
| Evaporation example used 26 h and 29 h | Low | 29 h, 5.8 g and 10.3% in each place | 04e, 05b |
| Three old phrases | Low | Match the verdict rule, the adapted method and the planned status | 02, 04a |
| Two rules for powered bench tests | Low | Hardware Gates 1 to 5 first, under supervision | 02, Sections 3.4 and 3.6 |

Neither check confirmed the outside sources again.

**Change after these checks, by team decision.** The team said that the course and adviser ask for proof that the system works and for expert consultation, not for permits. The papers no longer make an FPA reply or permit a condition for the test batches or the seedling test. Recorded reviews by a chemist and an agriculture expert take its place. We did not find a source that says internal research is exempt from PD 1144, so the papers state this as an open point. FPA registration still applies before public distribution.

## 13. Report 18 findings

Report 18 reviewed commit abfd47b and gave a FAIL with 24 findings: 6 high, 11 medium and 7 low. We checked each one against the papers and by calculation. All 24 were real. In two of them (L2 and L4) some papers were already right and others were not. Several came from rules that we had added in the round before, mainly H2, H3, H4, H6 and M1. For those we replaced or shortened the rule instead of adding another one on top.

"Changed" means the text was edited and we checked the edit ourselves. Rules marked proposed still need approval.

| ID | Verdict | What changed | Where | Still open |
|---|---|---|---|---|
| H1 | Confirmed | Objective 3 now states the same rule as the analysis: mean error of the forecast total time at 6 h of no more than 15% over the planned completed batches. It says this is an average and not a limit for each batch | 02:76, 02:596; 07:116, 07:223 | Adviser approval |
| H2 | Confirmed; caused by our lost-pair rule | A pair that loses either batch is dropped, reported, and never repeated. Only the outside-fault rule can repeat an automated batch, and that repeat counts for the accuracy and forecast scores, not for the comparison. Each result uses its own number of pairs, with critical values for five and four pairs | 02:592, 02:605 | Statistician approval |
| H3 | Confirmed | One completion time: evaporation-corrected loss over the last 60 minutes, updated every 60 s, below the limit for six readings in a row. One liquid volume: the volume charged minus evaporation, at the moment of the accuracy sample. The volume filtered later is used only for recovered calcium | 02:469, 02:592, 02:596, 02:605 | Limit and window from commissioning; adviser and chemist approval |
| H4 | Confirmed; caused by our eight-block limit | The limit is removed. Each follow-up test uses the blocks that its own two treatments have, with Holm adjustment for all pairs. A pair with fewer than eight blocks is not tested but is still counted. With 10 blocks the smallest exact p-value is 0.00195, which can pass the first step of 0.005 | 02:633, 02:637 | Statistician approval |
| H5 | Confirmed | Gates are rounded up: 54.9% (2.5 h with dehydrator), 56.3% (2.75 h with dehydrator), 58.0% (full stack), and 58.2% if the UPS is bought in Year 0. A gate is met only if the unrounded NPV is zero or higher. The computed break-even points stay as they were | 02:542, 02:605, 02:1024; 04a to 04e; 05c | Labor time from Objective 5 |
| H6 | Confirmed; the equation and the rule did not match | Equation 4, calibration and scoring now use one basis: mass loss minus evaporation, plus one combined correction R. R is no longer called a pure measure of kept CO2, and it may be negative | 02:469 to 02:473, 02:539, 02:592, 02:1171; 04e:75, 04e:98 | Size of R from commissioning; chemist approval |
| M1 | Confirmed; the 2 h hold was added without saying where it counts | The 8 h turnaround starts at the accuracy sample and includes the 2 h hold, so 25.6 h stays correct. If the hold were extra, the figure would be 24.13 h | 02:1254 | Real batch and turnaround time |
| M2 | Confirmed | Table 3.7.2 separates the campus seedling test, a barangay seedling test, work with people, installation, and public use. Other places refer to it | 02:554, 02:564, 02:609, 02:1246 to 02:1249; 04e:61 | Adviser approval of the installation list |
| M3 | Confirmed | 136 L, 35 L and 24 L are now called the 4.5% case, and the 4.0% case (142.3 L used, 28.7 L left) is stated. Five commissioning runs are two blank and three with shell. Background calcium is subtracted by mass, and the quantification limit is multiplied by the dilution | 02:590, 02:592, 02:1020; 04a:119; 04b:127; 04c:59 | Adviser and chemist approval |
| M4 | Confirmed | The titration story accepts completed, stopped and timed-out batches, separately from product release. Paired data are kept in a dated study worksheet outside the app | 07:143 to 07:145, 07:224 | None in the text |
| M5 | Confirmed | Both places list the same characteristics for each panel. Weights, blank answers and the separate satisfaction item are defined | 02:588, 02:1128 | Adviser and statistician approval |
| M6 | Confirmed | The field-trial measure is renamed the crop-response ratio. Value retention means the share of the commercial price really saved, and equating the two is stated as an assumption | 02:639; 04a:321, 04a:655; 04b:271 | Evidence of avoided purchases |
| M7 | Confirmed | "Negative" is now "Undefined", because every cash flow in those two cases is negative. The real negative rates (-12.6%, -3.3% and -38.7%) stay | 04a:432, 04a:526; 04b:337 | None |
| M8 | Confirmed | PHP 960/L is called an assumed price, taken from the maker's field-trial price. "Price-verified" and "low-end retail" are gone. Base costs did not change | 02:1017, 02:1024; 04a; 04b | Ordinary price and label basis |
| M9 | Confirmed | The gap is now limited to dissolved calcium estimated in the liquid during the reaction. The text says that the 2023 study reported calcium in the dry solid | 02:359, 02:574 | None |
| M10 | Confirmed | A manual batch is checked on day 7 and then daily, ends at the first check with no visible bubbles, and stops at 14 days. An unfinished batch is sampled and reported as longer than 14 days | 02:50, 02:605 | Adviser approval |
| M11 | Confirmed | The text now says "once the filter has settled" and gives both limits (12.81 and 8.15 g/h). Startup is tested separately. The state update and starting values are added to Equation 6 | 02:112, 02:481 to 02:487, 02:898; 04e:121, 04e:227; 05a:69; 05b:82 | Settings from commissioning |
| L1 | Confirmed | The injury scale has no gaps: above 0 to 5, above 5 to 25, above 25 to 50, and above 50% | 02:636 | None |
| L2 | Partly confirmed: 04e was right, 04d was not | On the 26 h reference, only raw duck passes the storage limit | 04d:33, 04d:86 | Real batch time |
| L3 | Confirmed | PHP 23,524.55 gross, PHP 8,573.88 net and 140.0989 g | 05c:18, 05c:23, 05c:67 | None |
| L4 | Partly confirmed: 04b was right, 04d was not | The planning-rate note and the published PHP 14.7833 are added | 04d:311 | Rate class of the site |
| L5 | Confirmed | The hold is at or above 45.0 °C. Cooling below it is only one condition for release | 04e:134, 04e:238 | None |
| L6 | Confirmed | 6.5 to 7.0 g | 02:473; 04e:98; section 5 | None |
| L7 | Confirmed | Lowering the pH floor removes the conflict in the ideal model only. A real batch may finish near or below 5.20 | 02:497; 04d:217, 04d:250; 05c:41, 05c:52 | Measured final pH |

**Other problems of the same kinds that we found and fixed**

- Vinegar can also contain calcium. The estimate covers only calcium from the shell, so background from both the vinegar and the water is now subtracted (02:590).
- Early in a batch, gas dissolves in the liquid and little mass is lost. The completion rule could have ended a batch at the start, so it now applies only after the rate has first risen above the limit (02:596).
- The 2.75 h case with a dehydrator had no gate of its own in any paper. It now has one, 56.3%.
- R stood for both the filter's measurement variance and the kept-CO2 correction. The variance in Equation 6 is now R(z) (02:481 to 02:487; 04e:118, 04e:121; 05a:69; 05b:82).
- The user stories summary said that thirty batches were "validated". It now says they are planned (07:42).
- 50 pots is now called the planned size, with 40 pots if the commercial spray is dropped (02:84, 04e:78, 04e:242).
- 04a said "5 blanks" for the commissioning runs. Runs with shell are needed too (04a:119).

**Source difference that we could not settle.** For Muche et al. (2025), our abstract gives 0.3, 0.6 and 0.9% calcium. Report 18 says the indexed methods text gives calcium chloride dihydrate at 8.33, 16.67 and 25 g/L, which is only about 2.27, 4.54 and 6.82 g Ca/L. We did not read the full paper. 04e:169 keeps 3, 6 and 9 g/L as nominal values. It says that the calcium basis is not confirmed, that the levels would be lower for a hydrated salt, and that the full text must be checked. The lower figures stay in this report only, because we have not read their source.

**Further independent check.** After these changes, a further independent check found one contradiction and some wording points. The contradiction was about a repeated automated comparison batch: one rule counted it only for accuracy, and another also scored its forecast. It now counts for both scores, but not for the comparison (02:596, 02:605). The wording points were the source note above, the name of the filter variance, background calcium in the titration story (07:143), the range shown for R (02:473, 02:592), the provisional limit used in commissioning (02:592), and naming the five comparison batches in advance (02:590). We corrected all of them afterwards. A later independent check covered these corrections and found one more contradiction, rated low. Both arms of the manual comparison were said to be titrated three times, but the recovered calcium mass of the automated arm uses the check sample, which is titrated once. The text now says so and calls that value less precise (02:605). The count stays at 142 titrations. We checked this last change ourselves.

**Not checked again in this round:** the 137 source entries, the CalBor page, supplier prices, and whether the papers match the software. No batch, titration or plant test has been run.
