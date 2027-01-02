# Experiment Backlog — Planned (18)

These are *ideas approved for inclusion in the curriculum*, not executed tests. For every experiment: derive an analytical baseline, define a controlled baseline and a changed geometry/parameter, choose a solver, document mesh/convergence/uncertainty, and compare with instrumentation if available.

| ID | Experiment | Core comparison / expected study | Tools (suggested) |
| --- | --- | --- | --- |
| EX-01 | PCB wave propagation and reflection | Matched vs mismatched load, delay and TDR | Python, LTspice, openEMS |
| EX-02 | 3D PCB via transition | Barrel/pad/antipad/stub/stitching via, S11/S21 | HFSS, scikit-rf |
| EX-03 | Split ground plane | Solid vs split reference, return current, CM radiation | HFSS, SIwave |
| EX-04 | Zynq board SI/PI | Existing layer stack, interfaces, DCIR/PDN | Altium, SIwave |
| EX-05 | 125 W buck conducted EMI | Hot-loop geometry, LISN, DM/CM and filters | LTspice, Q3D |
| EX-06 | Unintended antennas | PCB loop and harness length vs radiation | HFSS / CST |
| EX-07 | Enclosure and shielding | Aperture, seams, bond, gasket and cavity modes | HFSS / CST |
| EX-08 | NFC antenna | Loop geometry, resonance/matching and metal | HFSS, VNA |
| EX-09 | Magnetic sensor array | Magnet positions, sensor offsets, calibration | Maxwell, Python |
| EX-10 | PCB inductive encoder | Coil/rotor geometry vs inductive signal | Maxwell |
| EX-11 | Planar transformer | Leakage, fringing, winding capacitance | Maxwell, Q3D |
| EX-12 | Near-field scanner | Probe coupling, spatial map and calibration | Python, analyzer |
| EX-13 | Virtual EMC laboratory | LISN, CM/DM, test configurations and simulated spectra | SPICE, Python |
| EX-14 | EMC failure analysis | Published failure → root cause → mitigations | Reports, SPICE |
| EX-15 | Build FDTD solver | Yee grid, boundaries, stability, verification | Python |
| EX-16 | Physical PCB Debug Lab card | Intentional SI/PI/grounding faults vs corrected layouts | Altium, scope/VNA |
| EX-17 | Motor drive multiphysics | Inverter, cable, machine, thermal, emissions | Maxwell, HFSS, Simulink |
| EX-18 | Small generator | Machine geometry, flux, emf, losses | Maxwell (FEMM optional only if requested) |

## Foundation applications — local module IDs (not additional EX items)

Preserve EX-01…EX-18. These are compact module-level learning checkpoints, not additional numbered EX projects or new curriculum lessons. The two electrostatic APPs remain the only immediate EM-02 exercises; the three magnetostatic APPs below were proposed in the course conversation on 2027-01-02 and are now recorded as the working plan, not completed results.

| Local ID | Scope | Evidence/status |
| --- | --- | --- |
| EM-02-APP-01 | Maxwell Electrostatic / Q3D: plate + trace/ground capacitance and field, gap and dielectric sweeps, edge/fringing, charge- and energy-based C extraction, mesh convergence, analytical comparison | Planned; no verified solver output yet |
| EM-02-APP-02 | Maxwell Electrostatic: grounded vs floating conductor/guard or shield; induction, surface charge and field/capacitive coupling, boundary and mesh comparison | Planned; no verified solver output yet |

Use an identical controlled geometry and documented excitations, materials/boundaries, solver configuration, convergence and actual result table for each comparison. Do not infer physical EMI or compliance from electrostatic models. If another chat completes a checkpoint, bring actual artifacts/results and update live state. Do not require additional electrostatic applications before EM-03 theory.

### EM-03 — Magnetostatics application cases (working plan, all planned)

**Purpose:** consolidate EM-03.1–3.18, visualize physical mechanisms, gain practical Maxwell experience and transfer the results to PCB/power electronics/machine design. Three core APPs, two reusable geometries, approximately 3–5 hours focused work if the solver is ready. User runs the models; tutor supplies scoped requirements, analytical hints, setup guidance when requested, and reviews actual results. Avoid a long report, a new full magnetics design project, or unnecessary extra simulations. Do not block EM-04 theory; run these in parallel if preferred. No APP is marked attempted or completed until evidence is received.

| Local ID | Core case | Suggested tool | Time | Status |
| --- | --- | --- | --- | --- |
| EM-03-APP-01 | Current Paths & Magnetic Field Analysis | Maxwell 2D Magnetostatic (planar); Q3D optional later | 45–75 min | Planned |
| EM-03-APP-02 | Magnetic Core & Inductor Analysis | Maxwell 2D Magnetostatic (planar) | 90–120 min | Planned |
| EM-03-APP-03 | Electromagnetic Force & Energy | Reuse APP-02, Maxwell 2D Magnetostatic | 45–75 min | Planned |

#### EM-03-APP-01 — Current Paths & Magnetic Field Analysis

1. **Single conductor:** 2 mm diameter copper cross-section, uniform +10 A DC in +z, air region; infinite-long, planar 2D approximation. Calculate H and B versus radius, including interior and exterior. For a=1 mm, exterior B=mu0 I/(2 pi r), r>=a; interior B=mu0 I r/(2 pi a^2) assuming uniform current. Extract values at r=0.5, 1, 2, 5, 10 mm; compare against analytical results. A single-wire model represents a local field with an implicit remote return; do not extract an absolute isolated-wire loop inductance.
2. **Forward + return:** add a second identical conductor at -10 A in -z, with centers at x=±s/2, y=0. Sweep center spacing s=4, 10, 20 mm. Plot actual vector sum of B (not separate circles interpreted as total field): compare between conductors and at fixed external points, e.g. x=0, y=30 mm. Use vector superposition of the two analytical wire fields for validation. Keep geometry, field color scale, current and observation locations consistent; expand outer air domain once to check truncation.
3. **Magnetic energy (optional extension within APP-01):** with balanced send/return, compare W_m per unit length at each spacing, and extract linear loop L'=2 W_m'/I^2 in H/m. Record model depth/energy normalization. A DC uniform-current model includes internal field energy; distinguish from high-frequency or Q3D AC inductance.
4. **Output:** B/H plots or line traces, one analytical-vs-solver table, spacing vs exterior B plot, optional L' comparison, two short PCB/hot-loop/busbar design conclusions. Aim for <=5% discrepancy at nonsingular analytical sample points after mesh/domain checks; investigate and document deviations rather than changing values to pass.
5. **Physics:** Ampère/Biot–Savart, superposition, field direction, current density and closed current return, loop inductance. Static results explain geometry, not actual radiated emissions, dynamic return current or converter overshoot. Full PCB extraction and EMI reserved for EM-06/09/12.

#### EM-03-APP-02 — Magnetic Core & Inductor Analysis

**Baseline:** simple U-I core, uniform 10 x 10 mm cross-section (A=100 mm²), outer width 40 mm, 50 turns, nominal 1 A, initially linear isotropic relative permeability 2000, air permeability 1, *each* of the two equal air gaps g=0.5 mm; total gap 2g. To remove geometry ambiguity in a new chat, suggested additional dimensions: U height 40 mm, bottom yoke 10 mm, two 10 mm limbs, full-width I-bar height 10 mm, planar depth 10 mm; approximate mean core path 140 mm excluding air gaps. These dimensions are instructor-proposed defaults, not a measured E42/N87 core. Define the same two coil-side regions around one limb with opposite signed z ampere-turns (+NI and -NI), using a stranded/uniform-current approximation and the correct solver winding normalization; do not multiply turns twice. If user has begun a compatible model, preserve it and document actual dimensions instead.

1. **Air core vs magnetic core:** hold winding/current/air domain identical; compare no magnetic material to the linear core. Plot H, B and A_z contours, integrate signed normal B over a common core-leg section for flux, and interpret B=mu0(H+M), M and why H distribution may also change with geometry/material. Constant current does not guarantee a fixed local H everywhere. Examine normal B continuity and tangential H at an interface without free surface current; separate fringing and leakage.
2. **Gap sweep:** each g=0.1, 0.25, 0.5, 1, 2 mm, fixed NI. Derive R_core=l_c/(mu0 mu_r A), R_gaps=2g/(mu0 A), Phi=NI/R_total, B=Phi/A and L=N^2/R_total in the ideal single-path, equal-area, linear, no-leakage/fringing model. Compare to FEA flux linkage lambda/I and 2W_m/I^2 (linear only). Record B, H, flux linkage, L and energy in core vs air; inspect the gaps and corner/edge concentration. Correctly distinguish an increase in energy density at the same B from the drop in total stored energy when increasing g at fixed I in the ideal linear case.
3. **Saturation:** replace linear permeability with one verified manufacturer B-H curve (e.g. N87 only if actual curve/source and temperature are available), or a clearly labeled illustrative reversible nonlinear curve if no real material data. Start with g=0.1 mm to show saturation at a practical current; sweep current from low bias toward saturation, choose additional points around the knee and record actual range. Plot section-average B(I), lambda(I), L_sec=lambda/I and differential inductance d(lambda)/dI, with appropriate finite differences and nonzero-I handling. Show local peak vs section average; record source, temperature and interpolation of curve. Do not treat a static single-valued B-H curve as a hysteresis loop or calculate real AC core loss from it.
4. **Fringing/leakage:** use same field scales to compare gaps, observe magnetic field spreading and flux outside the intended path. Explain why alternating fields could affect adjacent copper, but defer frequency-dependent eddy, proximity and core-loss analysis.
5. **Output:** one reusable parameterized Maxwell model; B/H/A_z plots; gap-vs-L and current-vs-B/L curves; analytical vs solver table and physical explanation of disagreement (fringing/leakage, finite cross section, approximate mean path). Check refinement/domain stability for L and section B: aim for <=3% change on final refinement. The ideal magnetic circuit is an approximation, not an exact acceptance tolerance for the finite core. Reuse an existing appropriate MAG-05/N87 model only with its actual artifacts and documented equivalent scope.

#### EM-03-APP-03 — Electromagnetic Force & Energy

Reuse the APP-02 U-I geometry, with I-bar as movable armature. No new geometry from scratch. Start from linear baseline so the three force estimates can be compared.

1. Keep gap, I and mesh controlled. Calculate attractive pressure p≈B_g²/(2mu0) using gap-normal B for approximately uniform normal flux. Total magnitude on the bar is approximately 2 p A for two equal pole faces. Compare with Maxwell Stress Tensor integrated on a closed air contour enclosing the bar (with planar depth accounted for), not through magnetic material. Report sign relative to increasing gap (attraction reduces g); record integrated force and refine mesh/contour around both gaps.
2. **Force vs gap:** vary each gap g over the same APP-02 set at fixed current. Compare stress result with co-energy derivative F_g=(∂W'_m/∂g)_I; g is physical bar displacement so varying it changes both equal gaps. For linear material W'_m=L(g)I²/2; use centered finite differences by perturbing bar position and test step sensitivity, or slope of the resolved energy curve. Force is negative along increasing g. For nonlinear reversible material integrate lambda(i,g) over current for co-energy; do not blindly use LI²/2.
3. **Force vs current:** fix g; compare linear F proportional to I² with nonlinear saturation behavior from the verified/illustrative B-H law. Interpret departures from the ideal magnetic-pressure estimate at fringing edges.
4. **Output:** force-gap and force-current plots, baseline analytical/Maxwell/energy comparison, direction and actuator interpretation. Aim for stress/co-energy results stable within 5% on refinement and close agreement in linear baseline; report discrepancies and uncertainty. Tie to solenoid, relay and actuator; no actual force measurement, machine torque or hardware validation implied.

#### Optional follow-ons (non-blocking; no extra immediate requirement)
- EM-03-APP-04 — Magnetic Sensor: permanent magnet/Hall position, dipole field and validity of far-distance approximation; natural reuse in EM-10/EX-09.
- EM-03-APP-05 — Coupled Coils: L1/L2/M/k versus distance and alignment; static coupling first, transformer/induced voltage in EM-04 and detailed magnetics in EM-10.
- EM-03-APP-06 — Electrical Machine: reuse existing 2.65 MVA generator results/geometry if supplied; air-gap B, regional saturation, stress torque and eccentricity under documented excitation/operating point. No unverified reuse credit. Defer to EM-10/PRJ-03 as appropriate.
- Mutual inductance, dipole/sensor and rotational torque are not fully exercised by the three core APPs; revisit through these optional cases or selective independent problems, not by claiming the basic APPs prove all 18 topics.

### Common APP handoff and acceptance
Start by reading this plan and checking learner's actual previous outputs; avoid rebuilding models already created. Provide problem, dimensions, excitation, units, assumptions, required quantities, controlled sweep and acceptance criteria, then let the learner calculate and run Maxwell; guide step-by-step only as requested, not a mandatory lengthy report. Record actual results and assumptions, screenshots/plots with scales and units, model files when shareable, mesh and outer-boundary convergence, a compact analytical comparison and engineering conclusion. Numerical targets above are proposed learning/verification targets, not certification limits. Keep planned/attempted/verified separate; upload technically shareable artifacts only after they exist. A plot/screenshot alone does not establish full validation.

## Evidence rule
Do not claim pass/fail, EMI limit margin, temperature, bandwidth, S-parameters, material properties or results without computed or measured values. Include frequencies and test standards only when grounded in the test plan.

## Starting experiments
Use EX-01 as an early visualization after foundational wave theory, and EX-02/EX-03 after EM-06; EX-05 follows EM-09/12.
