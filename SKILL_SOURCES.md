# Skill research and selection

Reviewed 2026-11-28. All skills in `.agents/skills/` are original project-specific procedures informed by authoritative open-source skill libraries and scientific standards, not verbatim upstream installations. No upstream installer (`npx skills add`), shell script, telemetry helper, or external dependency was executed.

## Authoring criteria

- [Agent Skills specification](https://agentskills.io/specification): valid YAML frontmatter, matching folder/name, concise discovery descriptions, progressive disclosure via local `references/`.
- [Anthropic Agent Skills best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices): focused workflows, realistic independent verification, and minimal token overhead.
- [Antigravity skills](https://antigravity.google/docs/skills) and [rules](https://www.antigravity.google/docs/rules/): discoverable `.agents/skills` and flat `.agents/rules/*.md` with valid activation frontmatter; explicit routing in `AGENTS.md`.

## Capability selection and justification

- `scientific-critical-examination`: Informed by [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (`scientific-critical-thinking` and `peer-review`, MIT-licensed), GRADE evidence certainty, Cochrane Risk of Bias concepts, and [ISO/IEC 17025](https://www.iso.org/standard/66912.html) / JCGM GUM metrology standards. Selected because it enforces structured confounder detection, statistical validity, and adversarial claim-vs-evidence adjudication rather than superficial agreement. Tailored to EggsFert's stoichiometry, avian eggshell multi-species chemistry (chicken, quail, duck), gravimetric/evaporation mass balances, and empirical proof gates.
- `literature-and-citation-audit`: Informed by [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (`literature-review` and `citation-management`, MIT-licensed), [PRISMA 2020](https://doi.org/10.1136/bmj.n71), APA 7th Edition conventions, and Crossref REST API / Retraction Watch verification practices. Selected because it bans prose-first citation backfilling and mandates programmatic DOI/metadata validation. Tailored to EggsFert's APA 7th reference lists, citation scope-fit audits (preventing stirred/mineral-acid papers from over-claiming unstirred cane-vinegar performance), and Philippine local data traceability (PSA, DA-BAFS, RA 9003).
- `algorithm-research-cross-exam`: Informed by EggsFert's 2026-11-11 two-reviewer algorithm audit methodology, K-Dense-AI `peer-review` principles, and traceability engineering practices. Selected because generic academic skills cannot detect drift between thesis prose and actual Server/IoT engineering implementations. Tailored to cross-examine manuscript claims against `Eggs - Server` (`algorithm/research/`, `algorithm_math.py`) and `Eggs - IoT` (`EggsFertAlgorithm`, DualNode/SingleNode pinouts, calibration logs) while remaining standalone-safe.
- `thesis-manuscript-alignment`: Informed by [K-Dense-AI/claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer) (`scientific-writing`, MIT-licensed) and IMRAD / CS thesis Chapters 1-3 defense conventions. Selected for its outline-before-prose discipline, flowing academic register, and cross-section structural consistency. Tailored to the 17-file EggsFert revision pack, duplicate-file guards (`02_Chapter_1-3_Final.md` vs. `03_REVISED_TEMPLATE.md`), Scope/Delimitation/Limitation separation, and optional `gdocs` synchronization.
- `feasibility-and-cba-modeling`: Informed by standard discounted cash flow (DCF) project appraisal (NPV, IRR, BCR, payback, switching values) and multi-dimensional feasibility methodology. Selected because five core repository deliverables (`04a`-`04e`) require reconciled economic, market, operational, and technical appraisal that generic literature skills omit. Tailored to EggsFert's strict Two-Ledger model (Ledger 1 research vs. Ledger 2 deployed unit) and feedstock sensitivity when extending beyond chicken eggshells.
- `thesis-defense-panel-judge`: Informed by multi-seat academic peer-review and 3-round thesis evaluation frameworks (`academic-paper-reviewer`, `academic-thesis-review-skill`, `sschepis/peer-reviewer`, and K-Dense-AI `peer-review`). Selected to judge Chapters 1-3, Feasibility Studies (`04b`-`04e`), and Cost-Benefit Analysis (`04a`) from four adversarial panel seats (Chair/Methodologist, Technical/Algorithm Examiner, Economic/Feasibility Examiner, and APA/Editorial Examiner) inside Maker-Checker `/agent-loop` QA passes.

## Antigravity plugin alignment (environment snapshot: 2026-11-28)

These entries record optional Antigravity plugin availability observed on the configuring workstation on 2026-11-28; they are not static repository requirements, and all six skills in `.agents/skills/` operate cleanly without any plugins installed or connected.

- `antigravity-plugins-official/plugin/scientific-literature` (not installed at snapshot; recommended): direct search of peer-reviewed scientific papers and literature records for verifying quail/duck eggshell and kinetic claims.
- `antigravity-plugins-official/plugin/chemistry` (not installed at snapshot; recommended): RDKit/PubChem molecular property and reaction verification for CaCO3, MgCO3, acetic acid, calcium acetate, pigments, and salt impurities.
- `antigravity-plugins-official/plugin/gdocs` (observed installed, enabled, and connected at snapshot): live thesis Google Doc reading and explicitly requested synchronization.
- `antigravity-plugins-official/plugin/gdrive` (observed installed and connected, disabled at snapshot): locating shared team drafts, spreadsheets, and reference files once enabled.
- `antigravity-plugins-official/plugin/gsheets` (observed installed, disabled, and not signed in at snapshot): optional financial ledger inspection if CBA/FF tables are maintained in Google Sheets.
- `antigravity-plugins-official/plugin/gslides` (not installed at snapshot; optional): aligning defense pitch decks with updated thesis chapters.

## Maintenance and safety review

- External sources are treated as untrusted reference material; no upstream scripts, installers, or network feedback hooks are bundled.
- If upstream text or code is ever copied verbatim, inspect its license first and preserve required copyright and license notices.
- Keep policy in `.agents/rules/` and task procedures in `.agents/skills/`. Use 2-4 column tables only for routing or decision matrices without cell padding; represent descriptive inventories as structured lists.
