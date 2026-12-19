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
| EX-18 | Small generator | Machine geometry, flux, emf, losses | FEMM, Maxwell |

## Evidence rule
Do not claim pass/fail, EMI limit margin, temperature, bandwidth, S-parameters, material properties or results without computed or measured values. Include frequencies and test standards only when grounded in the test plan.

## Starting experiments
Use EX-01 as an early visualization after foundational wave theory, and EX-02/EX-03 after EM-06; EX-05 follows EM-09/12.
