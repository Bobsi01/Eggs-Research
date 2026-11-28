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

- `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md`: currently identical (`157,348` bytes). Always record whether both were updated together or whether `03_REVISED_TEMPLATE.md` was intentionally left frozen.
- `04_Feasibility_Studies.md`: currently `2` bytes (empty placeholder). Do not assume it contains consolidated feasibility text.
- `05_Schematic.md`: currently `90` bytes (stub). Do not fabricate schematic pinouts into it without verified hardware evidence.
- `06_Baranggay_Appointment.md`, `08_TO-DOS.md`, `08a_SDP_Reporting.md`: operational team records; preserve historical wording unless the user explicitly asks to update team trackers.

## Thesis defense alignment checklist

- Title and Cover Page (`02a_Cover_Page.md`) match the exact scope (e.g., waste avian eggshells vs. waste chicken eggshells if multi-species support is adopted).
- Specific Objectives follow Input-Process-Output phrasing and match measurable validation targets in Chapter 3.
- Scope states characteristics, timeframe, target population/site, and overall process; Delimitations record researcher-set boundaries; Limitations record technical/experimental constraints encountered or inherent to the method.
- Every factual claim in Chapters 1-3 has matching evidence in Literature Studies (`05a`), Hardware Specification (`05b`), and Feasibility Studies (`04a`-`04e`).
