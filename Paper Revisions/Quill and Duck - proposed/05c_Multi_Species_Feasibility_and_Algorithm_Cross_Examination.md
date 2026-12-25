# MULTI-SPECIES AVIAN EGGSHELL FEASIBILITY VERIFICATION AND SERVER/IOT ALGORITHM CROSS-EXAMINATION

**Document Date:** November 28, 2026

This document asks whether Eggsfert could later use quail (*Coturnix japonica*) and duck (*Anas platyrhynchos* and *Cairina moschata*) eggshells. It covers the chemistry, reaction time, salt, software, and cost.

**Everything here is a calculation or a literature check.** No quail or duck shell has been reacted, titrated, or tested on plants. This thesis tests only chicken eggshell.

---

## 1. Main Findings

1. **Clean quail and clean, unsalted duck shells are possible on paper.** Both are mostly calcium carbonate and react with vinegar in the same way as chicken shell.
2. **Each lot of shell must be assayed.** Purity varies, so the same weight of shell can give less calcium.
3. **Duck shells may be too slow.** Their calculated times are longer than the batch limit of 55.56 hours.
4. **Salted, century, dyed, and *balut* duck shells are excluded.** Their salt or tissue cannot yet be removed and checked reliably.
5. **The research budget cannot cover more species.** The planned ₱2,168.25 of spare cash cannot pay for 30 more titrated batches for each species.

**Recommendation.** Keep chicken eggshell as the only material tested in the thesis. Treat clean quail and unsalted duck shells as topics for a later study.

---

## 2. Chemistry

### 2.1 Calcium from Each Shell

**Bird eggshells are mostly calcite, a form of calcium carbonate** (Gautron et al., 2021; Kalbarczyk et al., 2022). Menglieva et al. (2024) made calcium acetate from quail eggshell in 10% acetic acid, with a yield of 76%.

Shell quality differs by species, age, color, and lot. This has been shown for duck shells (Zhang et al., 2022; Fu et al., 2023; Wang et al., 2025) and quail shells (Nowaczewski et al., 2025). Table 1 shows how purity changes the most calcium that a standard batch of 134.2 g of shell and 4.0 L of vinegar can give.

**Table 1**

*Calculated Calcium per Batch*

| Shell | Assumed purity | Calcium (g) | Concentration (g Ca/L) | Acetic acid left (g) |
| --- | ---: | ---: | ---: | ---: |
| Chicken | 95% | 51.05 | 12.76 | 27.01 |
| Quail | 88% to 94% | 47.29 to 50.51 | 11.82 to 12.63 | 28.62 to 38.28 |
| Duck | 75% to 91% | 40.30 to 48.90 | 10.08 to 12.23 | 33.45 to 59.22 |

*Note.* The other papers round the chicken figure to 51.06 g. The 75% duck value is a stress case and not a measured purity. Kalaycı et al. (2025) report about 94% calcium carbonate for the shells they studied.

A batch of duck shell at 91% purity would need 140.1 g of shell to match the calcium from chicken shell.

**Magnesium is a second concern.** Shells may contain about 1% magnesium carbonate (Kalaycı et al., 2025). It also releases carbon dioxide but gives no calcium, so the scale would show slightly too much calcium. The shell assay must check for it.

**Titration.** The method uses the Patton-Reeder indicator at pH 12 or higher, which responds to calcium and not to magnesium. A similar standard method uses other indicators (U.S. Environmental Protection Agency, 1983), so blanks and samples with added calcium are needed. This matters more for colored quail and duck solutions.

### 2.2 Reaction Time

**Thicker shells should take longer to dissolve.** Table 2 scales an assumed 26-hour chicken batch by shell thickness and by assumed values for how fast the acid moves through the shell. These times are untested and must not be used for scheduling.

**Table 2**

*Calculated Reaction Times*

| Shell | Assumed thickness (mm) | Share of surface on flake edges | Scaled time (hours) |
| --- | ---: | ---: | ---: |
| Quail | 0.205 | 12.02% | 7.29 |
| Chicken | 0.320 | 15.46% | 26 (assumed) |
| Duck, washed | 0.475 | 19.19% | 63.05 |
| Duck, unwashed | 0.475 | 19.19% | 88.66 |

*Note.* Scaling by thickness alone gives 10.67 hours for quail and 57.29 hours for duck. A formula without scaling gives only 0.41, 1.47, and 5.01 hours for quail, chicken, and duck, so it cannot be used without calibration.

Figure 1 compares these times with the 55.56-hour batch limit, shown as the orange line.

**Figure 1**

*Calculated Reaction Times and the Batch Limit*

```mermaid
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24", "xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#1F6B3A,#FFFFFF,#FFFFFF,#D9803F", "xAxisLabelColor": "#1F2D24", "yAxisLabelColor": "#4A5A50", "xAxisTitleColor": "#1F2D24", "yAxisTitleColor": "#4A5A50", "xAxisLineColor": "#B8C4BB", "yAxisLineColor": "#B8C4BB", "xAxisTickColor": "#B8C4BB", "yAxisTickColor": "#B8C4BB"}}, "xyChart": {"width": 760, "height": 270, "xAxis": {"labelFontSize": 14}, "yAxis": {"labelFontSize": 13, "titleFontSize": 14}}}}%%
xychart-beta horizontal
    x-axis ["Quail: 7.29 h", "Chicken (assumed): 26 h", "Duck, washed: 63.05 h", "Duck, unwashed: 88.66 h"]
    y-axis "Calculated reaction time (hours)" 0 --> 100
    %% The orange line is the 55.56-hour batch limit. The white bars trim the axis margin.
    bar [7.29, 26, 63.05, 88.66]
    bar [0, 0, 0, 0]
    bar [0, 0, 0, 0]
    line [55.56, 55.56, 55.56, 55.56]
```

**The duck times are probably too long.** The 0.475 mm thickness is an assumption without a source. The cited duck studies measured about 0.31 to 0.36 mm, and Kalaycı et al. (2025) quote 0.36 to 0.42 mm from an earlier source. On the other hand, a starting point of 29 hours, as in the stirred batches of Silva et al. (2026), would make all the times about 12% longer.

**The outer coating of the shell is also uncertain.** It has been described for chicken eggs (Kulshreshtha et al., 2021; Mahato et al., 2024) and studied in waterfowl for its effect on bacteria (Wellman-Labadie et al., 2008, 2010). None of these studies measured how it affects dissolving in acid.

If duck batches do run for 63 to 89 hours, three limits would be passed: the 55.56-hour batch limit, the 30-hour load-cell test, and, for unwashed shell, the 68 hours of stored readings. Evaporation errors and the chance of a power outage would also increase.

### 2.3 Salted Duck Eggs

**Salted duck eggs are common in the Philippines, so they must be kept out on purpose.** The country had about 14.13 million ducks as of March 31, 2025 and produced 12.5 thousand metric tons of duck eggs in the first quarter (Philippine Statistics Authority [PSA], 2025). Many of these eggs are salted or sold as *balut*.

Salted eggs contained 1.03% salt in one Philippine study (Mopera et al., 2021), and salt passes through the shell during curing (Kaewmanee et al., 2009; Li et al., 2022; Wongnen et al., 2023; Wang et al., 2024). The salt content of the shell itself is not known. Table 3 shows two assumed cases.

**Table 3**

*Calculated Salt in the Product*

| Assumed case | Sodium in product (mg/L) | Chloride in product (mg/L) | After 1:500 dilution (mg/L) |
| --- | ---: | ---: | --- |
| 3% salt in 170 g of shell | 501.58 | 773.42 | 1.00 sodium; 1.54 chloride |
| 1.03% salt in 134.2 g of shell | 135.94 | 209.62 | 0.27 sodium; 0.42 chloride |

The diluted amounts are small. Even so, a conductivity check of the rinse water cannot prove that salt has been removed, because it does not identify which salt is present. These shells stay excluded until a washing method and separate sodium and chloride tests have been proven.

---

## 3. Software Check

**The software can already accept other shells.** The server and the reactor use the same equations, filter, and seven-state monitor. A batch is described by shell mass, carbonate content, acid strength, and vinegar volume, so no new equations are needed.

**Quail and duck settings stay turned off until they have been tested.** The two programs also differ in two ways. The 45.0 °C hold exists only in the reactor. The reactor can also process a long batch without stopping, while the server's checking tool accepts at most 500 readings at a time. These must be matched as part of the remaining software work.

The same safety limits apply to every shell: release only at pH 5.20 or higher and below 45.0 °C, with the measured pH deciding. The actuators remain locked. The remaining hardware and software work is listed in Chapters 1 to 3, Table 3.7.2.

---

## 4. Cost

**In the best case, clean quail and duck shells could still give an economic gain.** Table 4 uses the same method as the Financial Feasibility Study and the Cost-Benefit Analysis (Section 9.2). It assumes one unit, 24 batches per year for five years, a 10% discount rate, a unit cost of ₱14,588.00, and calcium valued at ₱19.20 per gram, which is 60% of the commercial price.

**Table 4**

*Five-Year Economic Results by Shell Type*

| Case | Calcium per batch (g) | Yearly net gain (₱) | Net present value (₱) | Internal rate of return | Payback (months) | Break-even value retention |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Chicken, 95% purity | 51.0515 | 9,053.88 | 19,417.79 | 54.6% | 19.3 | 46.9% |
| Quail, 94% purity | 50.5142 | 8,806.26 | 18,479.09 | 52.7% | 19.9 | 47.4% |
| Quail, 88% purity | 47.2898 | 7,320.49 | 12,846.88 | 40.6% | 23.9 | 50.7% |
| Duck, 91% purity | 48.9020 | 7,583.37 | 13,843.41 | 42.8% | 23.1 | 50.3% |
| Duck, 91%, using 140.1 g of shell | 51.0515 | 8,573.88 | 17,598.21 | 50.8% | 20.4 | 48.2% |
| Duck, 91%, with extra washing labor | 48.9020 | 6,922.17 | 11,336.94 | 37.3% | 25.3 | 52.0% |
| Duck, 75% purity (stress case) | 40.3038 | 3,621.35 | -1,175.80 | 6.8% | 48.3 | 61.0% |

*Note.* Break-even value retention is the share of the commercial price at which the unit neither gains nor loses. Duck cases add ₱20.00 per batch for longer running time and washing, except the labor case, which adds ₱47.55. The other cost papers use 51.0552 g for chicken, which gives ₱19,424.19. The ₱6.40 difference comes only from rounding.

**These are upper limits.** They assume that all of the shell dissolves and that all output replaces purchased fertilizer. If only 85% of chicken shell dissolved, the net present value would fall to ₱6,041.30, and at 76% it would be -₱1,984.58. The commercial price also assumes a label of 3.0% calcium. The Cost-Benefit Analysis (Section 8.4) shows the effect of the maker's 2.85% figure.

**Low-purity duck shell loses money** unless more shell is used in each batch. This is another reason to assay every lot.

**The research budget is only enough for chicken shell.** The study costs ₱32,831.75, or ₱30,331.75 in cash, against planned funding of ₱32,500.00. This includes ₱3,000.00 from the barangay that is only a verbal commitment. Testing quail and duck in the same way would add 60 batches and 180 titrations, plus salt tests.

---

## 5. What a Later Study Would Need

1. An assay of calcium carbonate, magnesium, and membrane for each lot of shell.
2. Measured reaction times without stirring.
3. A load-cell test longer than 90 hours before any duck batch.
4. Titrated batches for each species.
5. Motor stall protection, because shell hardness varies.
6. For salted shells, a proven washing method with sodium and chloride tests.

---

## References

Fu, K., Zheng, D., Xiao, Z., Chen, Y., Wang, L., Lian, S., Li, A., & Wu, X. (2023). Correlations between organic matrix and eggshell properties of 3 kinds of eggshells in Muscovy duck (*Cairina moschata*). *Poultry Science*, *102*(9), Article 102836. https://doi.org/10.1016/j.psj.2023.102836

Gautron, J., Stapane, L., Le Roy, N., Nys, Y., Rodriguez-Navarro, A. B., & Hincke, M. T. (2021). Avian eggshell biomineralization: An update on its structure, mineralogy and protein tool kit. *BMC Molecular and Cell Biology*, *22*(1), Article 11. https://doi.org/10.1186/s12860-021-00350-0

Kalaycı, T., Türköz Altuğ, D., Kaya Kınaytürk, N., & Tunalı, B. (2025). Characterization and potential usage of selected eggshell species. *Scientific Reports*, *15*(1), Article 6241. https://doi.org/10.1038/s41598-025-87786-y

Kalbarczyk, M., Szcześ, A., Kantor, I., May, Z., & Sternik, D. (2022). Synthesis and characterization of calcium phosphate materials derived from eggshells from different poultry with and without the eggshell membrane. *Materials*, *15*(3), Article 934. https://doi.org/10.3390/ma15030934

Kulshreshtha, G., Benavides-Reyes, C., Rodriguez-Navarro, A. B., Diep, T., & Hincke, M. T. (2021). Impact of different layer housing systems on eggshell cuticle quality and *Salmonella* adherence in table eggs. *Foods*, *10*(11), Article 2559. https://doi.org/10.3390/foods10112559

Li, X., Chen, S., Yao, Y., Wu, N., Xu, M., Zhao, Y., & Tu, Y. (2022). The quality characteristics formation and control of salted eggs: A review. *Foods*, *11*(19), Article 2949. https://doi.org/10.3390/foods11192949

Mahato, P. L., Weatherby, T., Ewell, K., Jha, R., & Mishra, B. (2024). Scanning electron microscope-based evaluation of eggshell quality. *Poultry Science*, *103*(3), Article 103428. https://doi.org/10.1016/j.psj.2024.103428

Menglieva, S., Khozhiev, S., Usmanova, Z., & Tukhtaev, K. (2024). The technology of green synthesis of calcium acetate from quail egg shells. *BIO Web of Conferences*, *82*, Article 04001. https://doi.org/10.1051/bioconf/20248204001

Mopera, L. E., Saludo, P. M., Flores, F. P., Sumague, M. J. V., Oliveros, B. R. R., & Tan, W. T. (2021). Physicochemical, nutritional and sensory qualities of salted Philippine mallard duck (*Anas platyrhynchos* L.) eggs. *Food Research*, *5*(4), 279–287. https://doi.org/10.26656/fr.2017.5(4).025

Nowaczewski, S., Grzegrzółka, B., Gruszczyńska, J., Szablewski, T., Stuper-Szablewska, K., Cegielska-Radziejewska, R., Tomczyk, Ł., Biadała, A., Lewko, L., Szulc, K., Kaczmarek, S., Racewicz, P., Jarosz, Ł., & Hejdysz, M. (2025). Physical and biochemical characteristics of Japanese quail (*Coturnix japonica*) eggs based on shell color. *Animal Science Papers and Reports*, *43*(2), 203–214. https://doi.org/10.2478/aspr-2025-0014

Philippine Statistics Authority. (2025). *Livestock and poultry quarterly bulletin, January to March 2025*. https://psa.gov.ph/content/livestock-and-poultry-quarterly-bulletin-january-march-2025

Silva, J. K. de O., Bittencourt, C., Simões, A. Z., & Alves, A. P. R. (2026). Determination of the processing route for obtaining calcium acetate from eggshell waste. *Sustainability*, *18*(3), Article 1448. https://doi.org/10.3390/su18031448

Wang, L., Liu, H., Yu, S., Lu, M., Zhang, Y., Wang, S., & Hou, S. (2025). Transcriptome-based analysis reveals relationship between duck eggshell color and eggshell strength. *BMC Genomics*, *26*(1), Article 410. https://doi.org/10.1186/s12864-025-11452-w

Wang, X., Zhang, J., Vidyarthi, S. K., Xu, M., Liu, Z., Zhang, C., & Xiao, H. (2024). A comprehensive review on salted eggs: Quality formation mechanisms, innovative pickling technologies and value-added applications. *Sustainable Food Technology*, *2*(5), 1409–1427. https://doi.org/10.1039/d4fb00129j

Wongnen, C., Panpipat, W., Saelee, N., Rawdkuen, S., Grossmann, L., & Chaijan, M. (2023). A novel approach for the production of mildly salted duck egg using ozonized brine salting. *Foods*, *12*(11), Article 2261. https://doi.org/10.3390/foods12112261

Zhang, Y., Deng, Y., Jin, Y., Wang, S., Huang, X., Li, K., Xia, W., Ruan, D., Wang, S., Chen, W., & Zheng, C. (2022). Age-related changes in eggshell physical properties, ultrastructure, calcium metabolism-related serum indices, and gene expression in eggshell gland during eggshell formation in commercial laying ducks. *Poultry Science*, *101*(2), Article 101573. https://doi.org/10.1016/j.psj.2021.101573

### Earlier Supporting Studies (Before 2021)

Kaewmanee, T., Benjakul, S., & Visessanguan, W. (2009). Effect of salting processes on chemical composition, textural properties and microstructure of duck egg. *Journal of the Science of Food and Agriculture*, *89*(4), 625–633. https://doi.org/10.1002/jsfa.3492

U.S. Environmental Protection Agency. (1983). *Method 215.2: Calcium (titrimetric, EDTA)*. In *Methods for chemical analysis of water and wastes* (EPA-600/4-79-020, rev. March 1983). U.S. Environmental Protection Agency.

Wellman-Labadie, O., Lemaire, S., Mann, K., Picman, J., & Hincke, M. T. (2010). Antimicrobial activity of lipophilic avian eggshell surface extracts. *Journal of Agricultural and Food Chemistry*, *58*(18), 10156–10161. https://doi.org/10.1021/jf101954g

Wellman-Labadie, O., Picman, J., & Hincke, M. T. (2008). Antimicrobial activity of the Anseriform outer eggshell and cuticle. *Comparative Biochemistry and Physiology Part B: Biochemistry and Molecular Biology*, *149*(4), 640–649. https://doi.org/10.1016/j.cbpb.2008.01.001
