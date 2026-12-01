# Scientific adjudication rubric for EggsFert

## Evidence tier decision matrix

|Tier|Evidence type|Permitted claim|
|---|---|---|
|1|Stoichiometric or kinetic derivation|Conditional mathematical relation under stated assumptions|
|2|Literature analog (other reactor/species)|External comparator or sensitivity hypothesis only|
|3|Synthetic simulation or replay|Numerical consistency check, not physical accuracy|
|4|Bench sensor characterization|Hardware behavior under recorded test conditions only|
|5|Triplicate EDTA / laboratory assay|Measured chemical concentration within analytical uncertainty|
|6|Replicated pot or field trial|Agronomic efficacy and crop-safety evidence for tested cultivar|

## Recurring EggsFert verification pitfalls

- Stoichiometry and mass bases: verify `CaCO3` (`100.086-100.087 g/mol`), `CO2` (`44.009 g/mol`), `Ca` (`40.078 g/mol`), and `CH3COOH` (`60.052 g/mol`) consistently; keep `4.5% w/v` commercial cane vinegar distinct from `% w/w` and titratable acidity.
- Kinetic model traps: check shrinking-core square-slab edge-area fractions (`4wL / (2w^2 + 4wL) = 2L / (w + 2L)`) and slab-vs-sphere geometry assumptions, singular initial derivatives, non-monotone depleted-acid formulas, and uncalibrated Arrhenius `Ea` transfers from mineral-acid or stirred (e.g., 1000 rpm) studies to an unstirred 4.0 L reactor.
- Gravimetric mass balance: account for water and acetic-acid evaporation, aerosol/droplet entrainment, liquid transfers, load-cell creep/thermal drift, and retained dissolved inorganic carbon; flag unidentifiable nuisance trajectories rather than hiding them in a blank subtraction.
- Multi-species avian eggshells (chicken, quail, duck):
  - Check whether cited thickness, shell-mass fraction, and `CaCO3` purity represent fresh clean shell, membrane-free shell, calcined ash, XRF oxide-normalized bases, or dried commercial waste; check XRD Bragg's law wavelength and minor-phase detection limits.
  - Check cuticle lipid/wax thickness (notably thicker/hydrophobic on duck eggshells), tortuosity convention ambiguity (`eps/tau` vs. `eps/tau^2`), and slab `tau` scaling: uncalibrated absolute slab diffusion (`~1.47 h` chicken, `~0.41 h` quail, `~5.01 h` duck) contradicts claimed `26/12/54 h` cycles, and even rescaled ratios (`~7.29 h` quail, `~88.66 h` raw duck, `~63.05 h` washed duck) remain conditional scaling hypotheses, not calibrated cycle durations.
  - Exclude salted duck eggs (*itlog na maalat*), century eggs, and unwashed balut waste unless a validated desalination/wash protocol and residual `Na+`/`Cl-` ion assay (not rinse EC alone) prove crop-safe salinity after dilution (`C_final = C_stock / (1 + R) + C_water`).
  - Do not extrapolate chicken-shell crusher torque, foaming freeboard, or EDTA matrix behavior to duck or quail shells without matched bench evidence.
- Analytical EDTA titration pitfalls: distinguish Patton-Reeder (`calconcarboxylic acid`, CAS `3737-95-9`) from Calcon/Mordant Black 17 (CAS `2538-85-4`); note EBT at pH 10 measures total `Ca+Mg` hardness rather than selective `Ca`; check pigmented/protein-rich quail and duck broths for endpoint obscuration and matrix-spike recovery; check sample volume sufficiency (`15 mL - 3 mL discard = 12 mL < 3 x 5 mL` aliquots); and separate analytical replicates from independent batch replication.
- Safety and interlock claims: distinguish actual firmware monitoring-only reality (`EGGSFERT_ALLOW_PHYSICAL_ACTUATION = 0` in internal code/audit records; installed `T >= 45.0 C` -> `HOLD_REVIEW` firmware gate pending server parity; and installed `pH >= 5.20` `DrainValve` interlock superseding historical `pH >= 5.80`) from unvalidated physical automation guarantees. Note the Davies-shifted equilibrium (`pH_eq ~ 5.40` at `I ~ 0.955 M`, vs. ideal `pH ~ 5.51`, leaving `~0.20 pH` margin against `+/- 0.31 pH` native ADC jitter), which neither justifies relaxing below the installed `5.20` floor nor proves historical `pH >= 5.80` is reachable without excess shell or empirical activity validation. Never exceed the `5 kg` load-cell rating or assert crop-safe dilution ratios without cultivar-specific agronomic validation.

## Required adjudication output fields

- Claim ID and source location (file path and line range).
- Original claim or formula quoted concisely.
- Independent calculation or evidence check (including exact formula/script inputs and boundary conditions).
- Verdict: `Verified`, `Bounded`, `Fixed`, or `Withdrawn`.
- Corrected bounded statement (written in plain academic/engineering prose without raw env flags or code identifiers when intended for manuscript text) and remaining empirical gate (if any).
