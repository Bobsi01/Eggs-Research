# Lessons learned

Read relevant entries before revising manuscripts or feasibility studies. Add short dated entries only for observed mistakes, verified risks, or explicit corrections; include evidence, prevention, and verification. Never store secrets or invent incidents.

## 2026-11-28: Mathematical derivation and literature agreement are not empirical validation

- Evidence: prior EggsFert algorithm audits found unverified operational guarantees (fixed duration claims, uncalibrated evaporation/kinetic constants, unvalidated multi-species presets, and unmeasured crop dilution safety) presented as validated facts in prose.
- Prevention: classify every claim by evidence tier (conditional derivation, literature analog, synthetic replay, laboratory assay, or field trial). Withdraw or bound any claim that lacks matched physical evidence.
- Verification: independent numerical recomputation plus explicit Claim-vs-Verification tables separating `Verified` conditional math from `Fixed`/`Withdrawn` physical claims.

## 2026-11-28: Reconcile thesis manuscripts against actual Server and IoT artifacts

- Evidence: historical drafts drifted across controller architecture (SingleNode integrated 5-inch Sunton vs. DualNode Node 1 Controller + Node 2 4-inch SPI HMI), sensor paths (PT100/thermistor vs. DS18B20; native ADC vs. proposed ADS1115; HX711 protocol), and endpoint ownership (cloud vs. edge firmware).
- Prevention: run `algorithm-research-cross-exam` before finalizing technical, hardware, or algorithm claims, and distinguish built/measured hardware from proposed hardware.
- Verification: cross-reference matrix mapping manuscript claims to `Eggs - Server` and `Eggs - IoT` owning files or explicit `Hardware/Evidence Decision Required` markers.

## 2026-11-28: Preserve Two-Ledger separation and synchronize duplicate manuscript files

- Evidence: `02_Chapter_1-3_Final.md` and `03_REVISED_TEMPLATE.md` share an identical SHA-256 hash (`C1136E09...`), `04_Feasibility_Studies.md` is a 2-byte placeholder, and prior CBA drafts conflated Ledger 1 research validation costs with Ledger 2 barangay deployment economics.
- Prevention: keep Ledger 1 and Ledger 2 strictly separate, let Financial Feasibility govern conflicting hardware totals, and check duplicate/stub files before applying revisions so documents do not diverge silently.
- Verification: file-hash comparison, programmatic ledger arithmetic check, and cross-document parameter sweep after substantive revisions.
