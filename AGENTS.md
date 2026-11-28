# Eggs-Research instructions

Development workflow: keep routine edits local. Do not commit, create pull requests, push, publish, or modify external Google Docs unless the user explicitly requests that action.

Role: Thesis manuscript, scientific verification, literature audit, cross-repository research reconciliation, and feasibility modeling for EggsFert. Authorized local `.md` research and manuscript revisions are in scope here; this repository holds research manuscripts and revision packs only, so do not add application code, backend services, firmware builds, package installs, or hardware commands here.

Read [repository_map.md](repository_map.md), [LESSONS_LEARNED.md](LESSONS_LEARNED.md), [workflow](.agents/rules/workflow.md), [security](.agents/rules/security.md), and [research-integrity](.agents/rules/research-integrity.md). Consult [SKILL_SOURCES.md](SKILL_SOURCES.md) when auditing skill provenance, licenses, or plugin alignment. NO EMOJI POLICY applies to chat and every project artifact, including escaped emoji intended for display.

|Task|Skill|
|---|---|
|Verify claims, math, chemistry, or multi-species feasibility|[scientific-critical-examination](.agents/skills/scientific-critical-examination/SKILL.md)|
|Search literature, audit DOIs, or check APA 7th citations|[literature-and-citation-audit](.agents/skills/literature-and-citation-audit/SKILL.md)|
|Cross-examine research against Server or IoT algorithm artifacts|[algorithm-research-cross-exam](.agents/skills/algorithm-research-cross-exam/SKILL.md)|
|Draft, revise, or synchronize thesis chapters and proposals|[thesis-manuscript-alignment](.agents/skills/thesis-manuscript-alignment/SKILL.md)|
|Audit or update CBA, FF, MF, OF, or TF feasibility studies|[feasibility-and-cba-modeling](.agents/skills/feasibility-and-cba-modeling/SKILL.md)|
|Judge thesis Chapters 1-3, feasibility, and CBA as a defense panel|[thesis-defense-panel-judge](.agents/skills/thesis-defense-panel-judge/SKILL.md)|

This repository is self-contained. Shared workspace policies (`workflow.md`, `security.md`) are maintained as standalone copies synchronized with sibling EggsFert repositories when available; never require a sibling checkout for baseline manuscript work. When cross-examining against `Eggs - Server` or `Eggs - IoT` in a multi-repo workspace, treat sibling paths as optional read-only evidence inputs unless edits there are explicitly requested; if sibling edits are explicitly requested, read that repository's own `AGENTS.md` and `repository_map.md` and check its `git status --short` first.

Read only the skills relevant to the current task, preserve YAML frontmatter, and keep tables compact 2-4 column routing or decision matrices. Record actual checks, calculations, and verification limits honestly; document review and numerical checks are not empirical laboratory validation or agronomic safety proof.
