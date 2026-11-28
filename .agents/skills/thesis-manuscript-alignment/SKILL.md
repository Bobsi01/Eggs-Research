---
name: thesis-manuscript-alignment
description: "Drafts, revises, and synchronizes EggsFert thesis chapters, proposals, literature studies, hardware specs, and user stories while maintaining academic prose and defense alignment."
---
# Thesis manuscript alignment

Read [AGENTS.md](../../../AGENTS.md), [repository_map.md](../../../repository_map.md), [research-integrity](../../rules/research-integrity.md), and [manuscript_sync_map.md](references/manuscript_sync_map.md) before editing thesis documents. Do not edit manuscripts during a read-only audit; do not sync to external Google Docs unless explicitly requested.

1. Pre-edit hygiene check: inspect `git status --short`, check whether `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md` remain byte-identical, and confirm with the user (or follow the stated scope) whether updates apply to one file or both so duplicate templates never silently diverge. Never delete or rename files/folders (such as `Quill and Duck - proposed`) without destructive-action confirmation.
2. Outline before prose: for any substantive revision (such as adding quail and duck eggshell support), first map every impacted section across all 17 pack files (Proposal, Cover Page, Chapters 1-3, Feasibility Studies, CBA, Literature Studies, Hardware Spec, User Stories) and verify supporting evidence before drafting paragraphs.
3. Enforce academic register and structural discipline: write thesis sections (Chapters 1-3, Literature Studies, Executive Summaries) in cohesive, evidence-grounded paragraphs rather than fragmented bullet dumps; preserve Philippine CS thesis conventions (Background storytelling, Input-Process-Output Specific Objectives, distinct Scope vs. Delimitations vs. Limitations, and TIOC defense alignment).
4. Synchronize core invariants across every touched document: feedstock species (*Gallus gallus domesticus*, *Coturnix japonica*, *Anas platyrhynchos* / *Cairina moschata*), exact spelling (`quail`, not `quill`, in scientific prose), batch volume/mass basis, reagent specification (`4.5% w/v` cane vinegar), controller/sensor architecture, validation batch counts, and Ledger 1/Ledger 2 figures.
5. Maintain clean Markdown hygiene: follow NO EMOJI POLICY, avoid raw HTML or broken links, keep tables compact, and preserve existing formatting conventions of the manuscript being revised.
6. Optional Google Docs alignment: if the user explicitly requests comparing or syncing with the live EggsFert Google Doc, check whether the `gdocs` plugin is available and connected, and read/diff read-only first before any explicitly requested remote edit; otherwise report `gdocs` unavailability and keep all edits local.

Sources: [manuscript_sync_map.md](references/manuscript_sync_map.md), [K-Dense-AI claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer) (`scientific-writing`).
