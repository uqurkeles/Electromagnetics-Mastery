# Integrated Engineering Projects — Plans, Not Completed Results

## PRJ-01 — High-Speed PCB Electromagnetic Engineering
PCB stack-ups, copper/dielectric parameters, 50-ohm and differential routes, via transitions, ground splits, stitching, crosstalk, TDR and S-parameters; SI/PI and actual Zynq-7000 PCB only if user-approved source files are available.
**Acceptance evidence:** modeled geometry, field solver assumptions, convergence, plots, A/B variants and independent TDR/VNA correlation when possible.

## PRJ-02 — 125 W Buck Converter — EMI/EMC Optimization
Use existing project as input: Q3D RLC extraction of switch/gate/input loops; LTspice ringing and filtering, CM/DM conducted spectrum, hot-loop field distributions and electrothermal trade-offs.
**Acceptance evidence:** pre/post layout parasitics, same-conditions waveform/filter comparison and documented margin assumptions.
Related repository: [125W-Buck-Converter-Design](https://github.com/uqurkeles/125W-Buck-Converter-Design).

## PRJ-03 — High-Voltage Power Electronics & Motor Drive
Simulation-first 400 V half-bridge and motor inverter, isolation coordination, double-pulse *model*, busbar loop, motor cable reflections and common-mode emissions. **No unsupervised high-voltage build or immunity experiment.**

## PRJ-04 — RF & Electromagnetic Sensor Systems
ST25R3911B matching/NFC, TMAG5170 multi-sensor calibration, inductive encoder, planar magnetic devices. Distinguish model predictions from hardware results.

## PRJ-05 — Virtual EMC Laboratory & ECU Qualification
Construct standards-aware LISN, BCI and immunity abstractions, EM sources/path models, enclosure/harness study, calibration and representative test reports. A virtual model does **not** establish compliance. Determine actual applicability/revisions before test claims.

## PRJ-06 — PCB Debug Lab Physical Experiment Platform
A modular educational PCB with controlled A/B layouts for return planes, decoupling placement, line termination, EMI filtering and noise-sensitive analog front ends. Validate with safe low-energy measurements; reusable scripts and reproducible plots.

## Cross-project references
- [2.65 MVA synchronous generator design](https://github.com/uqurkeles/Synchronous-Generator-Design) — machine magnetics; no claim that its prior FEM solves verify this course.
- Other existing PCB/sensor repositories may be linked after checking the exact repo and public/confidential status.

## Deliverables convention
Use `experiments/<ID>/` or `projects/<ID>/` folders **when an actual artifact exists**, not empty placeholder directories. Log derivations, simulation setup, raw outputs when shareable, convergence, measurement conditions and design conclusions.
