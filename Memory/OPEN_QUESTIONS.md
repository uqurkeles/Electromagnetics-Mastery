# Open Questions

## Current teaching/learning tasks
- EM-01: all 14 lessons presented; 20-question cumulative assessment assigned, no responses; written stage pending. LAB-005/006 not executed.
- EM-02: all 16 lessons presented plus closure supplement (dipole field, analytical 2D Laplace example, microstrip fringing, high-k/piezo/supercapacitor overview). First 10-question diagnostic score evidenced by screenshot: 8/10. Q1 incorrect (dipole midpoint E nonzero, V=0); Q2/Q3 correct; other incorrect item not visible. Written derivation and engineering stage pending.
- PR-001–055 and lesson knowledge checks/notebook transcription independently unverified; full PR-002/003 exact questions not recovered, coverage/assignment summaries restored in SESSION_LOG. Prioritize correction based on diagnostic gaps rather than repeating all lessons.
- Pending EM-02-APP-01 (see EXPERIMENTS.md): Maxwell/Q3D plate/trace capacitance, electric-field distribution/fringing, dielectric and gap sweeps, field/energy-derived C and mesh convergence.
- Pending EM-02-APP-02 (see EXPERIMENTS.md): one induction/shielding model comparing grounded and floating conductor boundary conditions. No actual numerical FEA/physical results yet. EM-02.12 educational FDM is recorded separately.
- Advanced multi-boundary image cases and general Fourier boundary-value practice optional; graphene and RF MEMS deferred. Full PCB microstrip extraction EM-04/06.
- EM-03: EM-03.1–3.18 presented in fixed format (18/18); PR-031–048 and interactive checks unverified. EM-03 cumulative diagnostic stage 1 (10-question screening) assigned; awaiting submitted results and missed questions; written derivation and engineering applications follow. User elected to start EM-04 before submitting results; no score inferred. No verified EM-03 external solver runs. User plans to finish EM-01/02 gaps and only these two immediate electrostatic APPs in a separate chat; no completion evidence from that chat retrieved. Wait for supporting evidence before marking any completed. Use Maxwell / LTspice as appropriate; no FEMM/MATLAB required.
- EM-03 APP plans (EXPERIMENTS.md): APP-01 single/return conductors and field/loop-L comparison; APP-02 U-I core, two gaps, B/H/L, nonlinear B-H, fringing/leakage; APP-03 reuse U-I model for force/energy/co-energy and stress. All three planned; no model, plot or actual solver data verified. Optional APP-04 magnetic sensor/dipole, APP-05 coupled coils, APP-06 existing generator reuse deferred/non-blocking. Do not infer that all EM-03 topics have been validated through these three cases.
- Selective EM-03 recall targets from learner's related questions: field directions/angles in Biot–Savart and flux, H vs B vs magnetization M, what MMF actually describes (free-current excitation, not a mechanical force), how a gap changes B and L with stated fixed variables, attraction/energy vs co-energy, return-current field cancellation away from the pair. Check understanding through the APP comparisons and actual diagnostic outcomes; these are topics of interest, not independently graded errors. Torque/dipole/mutual-inductance can be checked using selective PRs or optional APPs. Specialist Sadiku §7.9/7.10/8.12/8.13 applications (lightning, polywells, levitation, SQUID) remain non-blocking application extensions; magnetic levitation can be revisited in EM-10.

- EM-04: EM-04.1–4.7 presented, PR-049–055 and interactive checks unverified. Next EM-04.8 — Wavelength, Frequency & Velocity. EM-03 remediation stays independently pending.

## Current practical dependencies
- Confirm what simulation licenses are available (HFSS, SIwave, Q3D, Maxwell, Icepak, EMC Plus) before planning large jobs.
- Confirm access to actual Altium/PCB exports and nonconfidential project data for Zynq-7000, 125 W buck, ECU, TMAG5170, ST25R3911B and 2.65 MVA generator.
- Confirm available laboratory instruments and safe testing facilities before measurement-based labs.
- At each standards lesson, check exact revision, product applicability, official limit curves and test setup requirements.

## Resolution rules
Resolve an item only with an actual reference, calculation, instrument/test observation or commit. Separate hypotheses and proposed experiments from proven results.
