# Manuscript synchronization map

## Change propagation routing matrix

|Changed parameter|Primary owning file|Mandatory downstream files to sync|
|---|---|---|
|Feedstock species (chicken, quail, duck)|`02_Chapter_1-3_Final.md` (1.1-1.4, Ch 2-3)|`01_Project_Proposal.md`, `02a_Cover_Page.md`, `03_REVISED_TEMPLATE.md`, `04a`-`04e`, `05a`, `05b`, `07_User_Stories.md`|
|Algorithm, filter, or interlock logic|`04e_TF_Panel_Edition.md` and Ch 3|`01_Project_Proposal.md`, `02_Chapter_1-3_Final.md`, `04d`, `05a`, `05b`|
|Hardware BOM or controller topology|`05b_IoT_Hardware_Specification.md` and `04b`|`02_Chapter_1-3_Final.md` (1.4.1, 3.5), `04a`, `04d`, `04e`, `05a`, `05_Schematic.md`|
|Budget, batch economics, or unit costs|`04b_FF_Panel_Edition.md` (governs)|`04a_Cost-Benefit_Analysis.md`, `04c`, `04d`, `05a` Sec 9, `02_Chapter_1-3_Final.md`|
|Validation batch count or lab protocol|`02_Chapter_1-3_Final.md` (1.3.2, 1.4.1, 3.4)|`01_Project_Proposal.md`, `04a`, `04b`, `04e`|
|User roles, HMI, or mobile features|`02_Chapter_1-3_Final.md` (1.4.1, 3.3)|`01_Project_Proposal.md`, `04d`, `07_User_Stories.md`, `08a_SDP_Reporting.md`|

## File-status watch items in `Paper Revisions/Quill and Duck - proposed/`

- `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md`: kept byte-identical (`249,355` bytes each at last verification). Always record whether both were updated together or whether `03_REVISED_TEMPLATE.md` was intentionally left frozen.
- `04_Feasibility_Studies.md`: currently `2` bytes (empty placeholder). Do not assume it contains consolidated feasibility text.
- `05_Schematic.md`: pin-verified power, `HD01`/`HD06` SingleNode, and DualNode electrical wiring specification (`19,176` bytes). Verify pinout and BOM claims against `Eggs - IoT` before modifying.
- `06_Baranggay_Appointment.md`, `08_TO-DOS.md`, `08a_SDP_Reporting.md`: operational team records; preserve historical wording unless the user explicitly asks to update team trackers. Keep `01_Project_Proposal.md`, `06_Baranggay_Appointment.md`, and `07_User_Stories.md` in plain stakeholder prose without code symbols whenever updated.

## Thesis defense alignment checklist

- Title and Cover Page (`02a_Cover_Page.md`) match the exact scope (e.g., waste avian eggshells vs. waste chicken eggshells if multi-species support is adopted).
- Specific Objectives follow Input-Process-Output phrasing and match measurable validation targets in Chapter 3.
- Scope states characteristics, timeframe, target population/site, and overall process; Delimitations record researcher-set boundaries; Limitations record technical/experimental constraints encountered or inherent to the method.
- Every factual claim in Chapters 1-3 has matching evidence in Literature Studies (`05a`), Hardware Specification (`05b`), and Feasibility Studies (`04a`-`04e`), cited in prose by human document/section title rather than raw `.md` filenames.

## Google Docs sync protocol and watch items

1. **Pre-sync lint gate (run before any Docs write):** Scan target Markdown files to verify (a) zero raw code leaks (`EGGSFERT_`, `.py`/`.cpp`/`.h`/`.ino`, `/api/`, `FAULT_LATCHED`, `Touch::`, internal `04a`-`12_*.md` link text, `QA-0*`, `judge-*`, `HD01-HD06`, `EV01-EV10` in stakeholder prose), (b) zero backticks around ordinary numbers, peso amounts, percentages, dimensions, or part names, (c) zero raw LaTeX/Markdown leaks (`\in`, unformatted `_k`, dangling `*`), and (d) byte-identical `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md` parity when both are in scope.
2. **Baseline inspection & surgical edits:** Run `readonly list-tabs`, `readonly info --json`, and `readonly read --json` first to record inline images, positioned logos, hardware/software photo columns, Drive smart chips, line spacing (`200` double-spacing for thesis chapters), fonts, and table alignments. Use surgical edits (`mutate sed`, targeted `mutate batch`, `mutate update-table`) over `--replace-all` on image- or style-rich tabs; never overwrite tabs with native images, photo columns, or chips unless every asset and style is explicitly restored and verified.
3. **Typography, alignment & tab hierarchy:** Do not emit `Consolas`/grey-pill runs for non-code text; keep numeric/currency table cells right-aligned (`END`); keep tab titles free of emojis/emoticons; never collapse or overwrite parent placeholder tabs that nest child tabs (`Feasibility Studies`, `Schematic`, `TO-DOS`); and re-sync all modified tabs after the final local edit so Docs never lags behind local Markdown.
4. **Per-tab preservation watch items:**
   - `Project Proposal` and `Cover Page`: contain positioned header/seal images and `Google Sans` / centered `Calibri` cover styling.
   - `Chapter 1-3 Final` and `REVISED TEMPLATE`: carry `2.00` (double) line spacing, centered table cells, and native diagrams, flowcharts, ERD, hardware photos, and software logos.
   - `MF: Panel Edition` and `Schematic`: `MF` contains an embedded market figure and shaded callout boxes; `Schematic` originally holds an embedded Drive schematic chip.
   - `FF`, `MF`, `OF`, `TF`, and `Cost-Benefit Analysis`: preserve right alignment (`END`) on numeric/currency table columns.
   - Internal audit logs (`09_Panel_QA_Audit_Summary.md`, `10_Swarm_Panel_Findings_and_Resolutions_Report.md`, `11_Blind_Thesis_Panel_ReEvaluation_Report.md`, `12_Final_Blind_Panel_Convergence_Report.md`): never create or sync internal audit/panel tabs into a stakeholder Google Doc unless explicitly requested (and if requested, translate into clean plain language without worker IDs or code dumps).
