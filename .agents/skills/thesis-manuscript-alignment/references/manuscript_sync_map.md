# Manuscript synchronization map

## Change propagation routing matrix

|Changed parameter|Primary owning file|Mandatory downstream files to sync|
|---|---|---|
|Feedstock species (chicken, quail, duck)|`02_Chapter_1-3_Final.md` (1.1-1.4, Ch 2-3)|`02a_Cover_Page.md`, `03_REVISED_TEMPLATE.md`, `04a`-`04e`, `05a`, `05b`, `07_User_Stories.md`|
|Algorithm, filter, or interlock logic|`04e_TF_Panel_Edition.md` and Ch 3|`02_Chapter_1-3_Final.md`, `04d`, `05a`, `05b`|
|Hardware BOM or controller topology|`05b_IoT_Hardware_Specification.md` and `04b`|`02_Chapter_1-3_Final.md` (1.4.1, 3.5), `04a`, `04d`, `04e`, `05a`, `05_Schematic.md`|
|Budget, batch economics, or unit costs|`04b_FF_Panel_Edition.md` (governs)|`04a_Cost-Benefit_Analysis.md`, `04c`, `04d`, `05a` Sec 9, `02_Chapter_1-3_Final.md`|
|Validation batch count or lab protocol|`02_Chapter_1-3_Final.md` (1.3.2, 1.4.1, 3.4)|`04a`, `04b`, `04e`|
|User roles, HMI, or mobile features|`02_Chapter_1-3_Final.md` (1.4.1, 3.3)|`04d`, `07_User_Stories.md`, `08a_SDP_Reporting.md`|

## File-status watch items in `Paper Revisions/Quill and Duck - proposed/`

- `01_Project_Proposal.md` (and Google Docs `Project Proposal` tab `t.1jgqlyr6zyj`): **FROZEN — DO NOT EDIT.** Preserved as the original CS 118 project proposal baseline matching `EGGSFERT Repository`.
- `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md`: kept byte-identical (`249,355` bytes each at last verification). Always record whether both were updated together or whether `03_REVISED_TEMPLATE.md` was intentionally left frozen.
- `04_Feasibility_Studies.md`: currently `2` bytes (empty placeholder). Do not assume it contains consolidated feasibility text.
- `05_Schematic.md`: pin-verified power, `HD01`/`HD06` SingleNode, and DualNode electrical wiring specification (`19,176` bytes). Verify pinout and BOM claims against `Eggs - IoT` before modifying.
- `06_Baranggay_Appointment.md`, `08_TO-DOS.md`, `08a_SDP_Reporting.md`: operational team records; preserve historical wording unless the user explicitly asks to update team trackers. Keep `06_Baranggay_Appointment.md` and `07_User_Stories.md` in plain stakeholder prose without code symbols whenever updated.

## Thesis defense alignment checklist

- Title and Cover Page (`02a_Cover_Page.md`) match the exact scope (e.g., waste avian eggshells vs. waste chicken eggshells if multi-species support is adopted).
- Specific Objectives follow Input-Process-Output phrasing and match measurable validation targets in Chapter 3.
- Scope states characteristics, timeframe, target population/site, and overall process; Delimitations record researcher-set boundaries; Limitations record technical/experimental constraints encountered or inherent to the method.
- Every factual claim in Chapters 1-3 has matching evidence in Literature Studies (`05a`), Hardware Specification (`05b`), and Feasibility Studies (`04a`-`04e`), cited in prose by human document/section title rather than raw `.md` filenames.

## Google Docs sync protocol and watch items

1. **Pre-sync lint gate (run before any Docs write):** Scan target Markdown files to verify (a) zero raw code leaks (`EGGSFERT_`, `.py`/`.cpp`/`.h`/`.ino`, `/api/`, `FAULT_LATCHED`, `Touch::`, internal `04a`-`12_*.md` link text, `QA-0*`, `judge-*`, `HD01-HD06`, `EV01-EV10` in stakeholder prose), (b) zero backticks around ordinary numbers, peso amounts, percentages, dimensions, or part names, (c) zero raw LaTeX/Markdown leaks (`\in`, unformatted `_k`, dangling `*`), and (d) byte-identical `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md` parity when both are in scope.
2. **Baseline inspection, indent reset & surgical edits:** Run `readonly list-tabs`, `readonly info --json`, and `readonly read --json` first to record inline images, positioned logos, hardware/software photo columns, Drive smart chips, and per-tab styles. Use surgical edits (`mutate sed`, targeted `mutate batch`, `mutate update-table`) over `--replace-all` on image- or style-rich tabs; never overwrite tabs with native images, photo columns, or chips unless every asset and style is explicitly restored and verified. Whenever running `--replace-all` on a tab, explicitly pass `indent_start: 0` and `indent_first_line: 0` on headings and non-indented body paragraphs so leftover trailing list indents in Google Docs never cause broken hanging indents.
3. **Typography, alignment & tab hierarchy:** Do not emit `Consolas`/grey-pill runs for non-code text; use pure black `#000000` body text (never washed-out `#202124`); promote bold Markdown document titles/subtitles/headings (`**TITLE**`, `**Executive Summary**`) to their exact Google Docs heading/title styles rather than rendering them as body-sized bold text; keep numeric/currency table cells right-aligned (`END`); keep tab titles free of emojis/emoticons; never collapse or overwrite parent placeholder tabs that nest child tabs (`Feasibility Studies`, `Schematic`, `TO-DOS`); and re-sync all modified tabs after the final local edit so Docs never lags behind local Markdown.
4. **Per-paper-type visual & formatting blueprints (matching `EGGSFERT Repository`):**
   - `Project Proposal` (`01_Project_Proposal.md`) and `Cover Page` (`02a_Cover_Page.md`): **Project Proposal is FROZEN — DO NOT EDIT** (`Google Sans` `10 pt`, `pos_objs=2`). `Cover Page` uses centered `Calibri` `18 pt`, `150` line spacing, `pos_objs=1`.
   - `Chapter 1-3 Final` (`02`) and `REVISED TEMPLATE` (`03`): `CHAPTER N` centered `Calibri` `16 pt` bold `#000000`; major headings (`1. INTRODUCTION`) left `14 pt` bold `#000000`; subsection headings left `12 pt` bold `#000000`; body `12 pt` `#000000`, `200` (double) line spacing, `0.5 in` (`36 pt`) `indent_first_line` on narrative paragraphs; plain unshaded (`#FFFFFF`/default) `12 pt` tables with preserved hardware/software photo columns and figures.
   - `FF`, `MF`, `OF`, and `TF: Panel Edition` (`04b`–`04e`): centered `Calibri` `21 pt` bold `#073763` Title; centered `13.5 pt` italic `#073763` Subtitle; left-aligned `12.5 pt` bold `#000000` section headings; left-aligned (`START`, **not** `JUSTIFIED`) `10 pt` `#000000` body and bullets; concise Page-1 Executive Summary; `#12324F` `8.5 pt` tables with `END`-aligned numeric/currency columns plus shaded `1x1` callout boxes (`#FBE9E5` / `#FBF3E4`).
   - `Cost-Benefit Analysis` (`04a`) and `Literature Studies` (`05a`): centered `Calibri` `16 pt` bold `#073763` Title; left-aligned `11–13 pt` bold `#000000` headings; left-aligned `11–12 pt` `#000000` body (`indent_start: 0`, `indent_first_line: 0`); plain unshaded table headers with `END`-aligned numeric/currency columns.
   - `IoT Hardware Specification` (`05b`) and `Schematic` (`05`): `05b` uses centered `Calibri` `14 pt` bold `#073763` Title, `13–17 pt` `#1F1F1F`/`#000000` headings, left-aligned `10–12 pt` `#000000` body, and pale blue `#F8FAFD` `10 pt` table headers; `Schematic` originally displays a single landscape schematic diagram (`Eggsfert IoT Schematic Diagram`)—when rendered as a spec, keep `14 pt` centered `#073763` title, clean `START` alignment, and a crisp master schematic figure.
   - `Baranggay Appointment` (`06`) and `User Stories` (`07`): `06` uses `12 pt` `#000000` bold labels and body; `07` uses `Google Sans` `12 pt` `#000000` with surgical edits only (never `--replace-all`).
   - Internal audit logs (`09_Panel_QA_Audit_Summary.md`, `10_Swarm_Panel_Findings_and_Resolutions_Report.md`, `11_Blind_Thesis_Panel_ReEvaluation_Report.md`, `12_Final_Blind_Panel_Convergence_Report.md`): never create or sync internal audit/panel tabs into a stakeholder Google Doc unless explicitly requested (and if requested, translate into clean plain language without worker IDs or code dumps).
5. **Mandatory post-sync PDF-to-PNG visual check:** After syncing, export each updated tab to PDF (`gdocs readonly export --format pdf --tab ...`), render key pages to PNG, and visually inspect Page 1 and table/figure pages against the `EGGSFERT Repository` PNG baselines to confirm zero hanging indents, correct title/heading hierarchy, pure `#000000` body color, and clean page flow.
