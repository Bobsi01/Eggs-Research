# Eggs-Research repository map

Present files and directories:

- [AGENTS.md](AGENTS.md): entry instructions, scope boundaries, and task-to-skill routing.
- [SKILL_SOURCES.md](SKILL_SOURCES.md): provenance, justification, license review, and plugin inventory for repository skills.
- [LESSONS_LEARNED.md](LESSONS_LEARNED.md): observed research, audit, and manuscript risks with prevention rules.
- [.agents/rules/workflow.md](.agents/rules/workflow.md): execution, authorization, search limits, destructive confirmation, and no-emoji policy.
- [.agents/rules/security.md](.agents/rules/security.md): mandatory security, trust-boundary, and physical-safety controls.
- [.agents/rules/research-integrity.md](.agents/rules/research-integrity.md): evidence tiers, citation truthfulness, hardware/algorithm parity, and two-ledger rules.
- [.agents/skills/scientific-critical-examination/SKILL.md](.agents/skills/scientific-critical-examination/SKILL.md): adversarial claim appraisal, independent math checks, and multi-species avian eggshell evaluation ([adjudication rubric](.agents/skills/scientific-critical-examination/references/adjudication_rubric.md)).
- [.agents/skills/literature-and-citation-audit/SKILL.md](.agents/skills/literature-and-citation-audit/SKILL.md): search-first literature review, Crossref/DOI metadata checks, and APA 7th parity ([APA 7th checklist](.agents/skills/literature-and-citation-audit/references/apa7_verification_checklist.md)).
- [.agents/skills/algorithm-research-cross-exam/SKILL.md](.agents/skills/algorithm-research-cross-exam/SKILL.md): reconciliation of thesis claims against Server and IoT algorithm, telemetry, and hardware records ([cross-exam matrix](.agents/skills/algorithm-research-cross-exam/references/cross_exam_matrix.md)).
- [.agents/skills/thesis-manuscript-alignment/SKILL.md](.agents/skills/thesis-manuscript-alignment/SKILL.md): multi-file manuscript synchronization, thesis defense readiness, and optional Google Docs export/sync ([manuscript sync map](.agents/skills/thesis-manuscript-alignment/references/manuscript_sync_map.md)).
- [.agents/skills/feasibility-and-cba-modeling/SKILL.md](.agents/skills/feasibility-and-cba-modeling/SKILL.md): two-ledger financial appraisal, switching values, and FF/MF/OF/TF impact verification ([two-ledger checklist](.agents/skills/feasibility-and-cba-modeling/references/two_ledger_checklist.md)).
- [.agents/skills/thesis-defense-panel-judge/SKILL.md](.agents/skills/thesis-defense-panel-judge/SKILL.md): four-seat academic defense panel evaluation of Chapters 1-3, Feasibility Studies, and CBA ([panel defense rubric](.agents/skills/thesis-defense-panel-judge/references/panel_defense_rubric.md)).

## Active manuscript pack: `Paper Revisions/Quill and Duck - proposed/`

Note: the existing folder name uses the spelling `Quill`; biological feedstock discussions refer to quail (*Coturnix japonica*) and duck (*Anas platyrhynchos* / *Cairina moschata*). Preserve the directory name unless a rename is explicitly requested and confirmed under workflow rules.

- `01_Project_Proposal.md`: CS 118 project proposal (objectives, scope, limitations, features).
- `02a_Cover_Page.md`: title and cover page metadata.
- `02_Chapter_1-3_Final.md`: full Chapters 1 to 3 thesis manuscript (1,474 lines).
- `03_REVISED_TEMPLATE.md`: currently byte-identical to `02_Chapter_1-3_Final.md` (verified SHA-256 match); clarify synchronization ownership before editing either file.
- `04_Feasibility_Studies.md`: currently a 2-byte empty placeholder.
- `04a_Cost-Benefit_Analysis.md`: two-ledger Cost-Benefit Analysis (Ledger 1 research phase, Ledger 2 deployed unit).
- `04b_FF_Panel_Edition.md`: Financial Feasibility Study (governs conflicting component cost figures).
- `04c_MF_Panel_Edition.md`: Market Feasibility Study (TAM/SOM, feedstock supply, DA-BAFS regulatory scope).
- `04d_OF_Panel_Edition.md`: Operational Feasibility Study (staffing, power, maintenance, interlocks).
- `04e_TF_Panel_Edition.md`: Technical Feasibility Study (soft sensor, linear KF, thermal/pH interlocks, offline blocks).
- `05_Schematic.md`: pin-verified power, SingleNode `HD01`/`HD06`, and DualNode electrical wiring schematic specification (148 lines).
- `05a_Literature_Studies.md`: hardware component selection literature justification and APA 7th references.
- `05b_IoT_Hardware_Specification.md`: detailed IoT hardware and sensor specification document.
- `05c_Multi_Species_Feasibility_and_Algorithm_Cross_Examination.md`: independent scientific verification, Server/IoT algorithm cross-examination matrix, Two-Ledger sensitivity analysis, and Crossref-verified APA 7th references for quail and duck eggshell support.
- `06_Baranggay_Appointment.md`: barangay appointment and coordination document.
- `07_User_Stories.md`: user stories across agricultural officers, gardeners, and administrators.
- `08_TO-DOS.md`: team task tracker, defense reminders, and TIOC notes.
- `08a_SDP_Reporting.md`: sprint reporting log across Sprints 5 to 8.
- `09_Panel_QA_Audit_Summary.md`: Thesis Defense Panel QA audit summary covering Part I (`96a11a5` baseline QA) and Part II (post-baseline 7-panelist `/swarm` audit, remediation, and `/agent-loop` verification log).
- `10_Swarm_Panel_Findings_and_Resolutions_Report.md`: complete finding-by-finding report across all 7 audited papers and `/agent-loop` Iterations 1–5 resolutions.
- `11_Blind_Thesis_Panel_ReEvaluation_Report.md`: blind thesis-panel re-evaluation report (Round 2 scorecards, cross-paper discoveries, and ranked objections).
- `12_Final_Blind_Panel_Convergence_Report.md`: final Rounds 1–5 blind panel convergence report, post-Round-5 theoretical resolutions (`/agent-loop` Iteration 4 `PASS`), ongoing-build/Phase-2 empirical gate register, and cross-repo verification summary.
- `13_Remaining_Unresolved_Findings_Report.md`: register of findings left open after the earlier audits.
- `14_Independent_Research_QA_Report.md`: independent research QA (2026-12-24) with findings, fixes applied, and items still open.
- `15_Independent_Pre_Testing_QA_Report.md`: independent pre-testing QA (2026-12-24) of the revised protocol, with blockers and major findings.
- `16_Research_QA_and_Fix_Report.md`: research QA and fix report (2026-12-25) with the verdict on each report 15 finding, the full source table, recalculated numbers, decisions still needed, and the responses to the findings of reports 17 and 18.
- `17_Independent_QA_of_Research_Fixes.md`: independent QA of the report 16 changes at commit 78c5806, with 20 findings (kept unchanged).
- `18_Independent_Final_QA_Report.md`: independent QA of commit abfd47b, with 24 findings (kept unchanged). Report 16, section 13, answers them.

## Optional multi-repo cross-examination inputs

Not required for a standalone checkout of `Eggs-Research`. When present in the parent workspace, read-only cross-examination references include:

- `Eggs - Server`: `algorithm/research/` (12 audited algorithm research documents including `12_supplementary_multi_species_avian_eggshell_kinetics.md`), `algorithm/audit/`, `backend/app/algorithm_math.py`, and `docs/ALGORITHM_ENGINE.md`.
- `Eggs - IoT`: `libraries/EggsFertAlgorithm/`, `tests/algorithm/`, `DualNode/`, `SingleNode/`, `calibration_logs/`, and `testing_logs/`.
