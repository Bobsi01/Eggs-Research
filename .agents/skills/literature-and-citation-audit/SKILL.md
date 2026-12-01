---
name: literature-and-citation-audit
description: "Conducts search-first scientific literature reviews, verifies DOIs and metadata via Crossref/primary sources, checks citation scope fit, and enforces APA 7th parity."
---
# Literature and citation audit

Read [AGENTS.md](../../../AGENTS.md), [research-integrity](../../rules/research-integrity.md), and [apa7_verification_checklist.md](references/apa7_verification_checklist.md) when adding literature, auditing references, or reviewing RRL/RRS sections. Never draft scientific claims first and search backward for supporting citations.

1. Execute search-first discovery across peer-reviewed databases: when Google Scholar is inaccessible or CAPTCHA-gated, query the **OpenAlex API** (`https://api.openalex.org/works`, filtering `has_doi:true`, `type:article`, and the 5-year recency window `2021–present` for primary supporting studies) alongside official `scientific-literature` tools when enabled, Crossref/DOI resolution, PubMed, and authoritative institutional publications (PSA, DA-BAFS, FAO). Keep any retained pre-2021 corroborating or foundational works explicitly separated under `Other Supporting / Foundational Studies (Pre-2021)`, and record search scope, query terms, and inclusion/exclusion criteria.
2. Verify every new or disputed citation against deposited metadata (DOI via Crossref or publisher landing page): confirm exact author list, publication year, title, journal/proceedings name, volume/issue, page or article number, and retraction/erratum status. Flag unresolvable DOIs or unverified secondary citations explicitly.
3. Audit citation scope fit before citing a paper as support: check experimental substrate (avian species, synthetic calcite, mineral vs. acetic acid), reactor scale, agitation/stirring speed, temperature, and measurement method. Label mismatched setups as comparators, never as direct validation of EggsFert's unstirred 4.0 L cane-vinegar reactor.
4. Enforce 1:1 in-text and reference-list parity across `02_Chapter_1-3_Final.md` and `05a_Literature_Studies.md` (every in-text citation must have an exact reference entry, and every reference entry must be cited in prose), and flag missing in-text-to-reference entries in feasibility studies (`04a`-`04e`) while clearly noting or reconciling any carried-over full-study references in panel-edition executive summaries.
5. Format all references strictly in APA 7th Edition with clickable `https://doi.org/...` links where a DOI exists, consistent italics/punctuation, and no fabricated retrieval metadata.
6. Separate foreign literature/studies from Philippine local literature/studies (Chapter 2 structure), and verify statutory/regulatory citations (`RA 9003`, DA-BAFS vs. FPA jurisdiction) against current official texts.

Sources: [apa7_verification_checklist.md](references/apa7_verification_checklist.md), [K-Dense-AI scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (`literature-review`, `citation-management`), [PRISMA 2020](https://doi.org/10.1136/bmj.n71).
