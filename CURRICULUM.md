# Electromagnetics Mastery — Approved Curriculum (v1.0)

**Approved in the Electromagnetics study conversation; transcribed 2026-12-19.** This is the agreed **16-module** training program, not a record of lessons already completed. The code **EM-01 ... EM-16** is the curriculum-level identifier. Lesson numbering within modules is retained below; finer lesson checklists can be expanded from this version without renumbering.

## Purpose

Learn electromagnetic field theory from Sadiku **in full conceptual scope**, then apply it to hardware design: PCB geometries, vias, reference planes, high-speed interfaces, high-voltage insulation, SI/PI, converter parasitics, conducted/radiated EMI, immunity, RF, measurements, standards and practical simulation. Every topic follows **physics → mathematics → analytical calculation → simulation → experiment/measurement (when available) → standards → design decision**.

## Part I — Electromagnetic fundamentals

### EM-01 — Mathematical Foundations
**Sadiku chapters 1–3.** 1.1 Scope and motivation; 1.2 scalars and vectors; 1.3 unit vectors and vector algebra; 1.4 dot/cross products; 1.5 Cartesian coordinates; 1.6 cylindrical and spherical coordinates; 1.7 differential length/area/volume; 1.8 line/surface/volume integrals; 1.9 gradient; 1.10 divergence; 1.11 curl; 1.12 Laplacian; 1.13 Gauss/Stokes theorems; 1.14 classifying vector fields.
**Labs:** Python vector fields and plots, coordinate transforms, interpreting field-solver outputs.

### EM-02 — Electrostatics & Electric Fields
**Sadiku chapters 4–6.** 2.1 charge/Coulomb; 2.2 electric field E; 2.3 flux density D; 2.4 Gauss law; 2.5 potential/voltage; 2.6 field energy; 2.7 conductors/insulators; 2.8 polarization; 2.9 permittivity/dielectric strength; 2.10 current density/conductivity; 2.11 electric boundary conditions; 2.12 Poisson/Laplace; 2.13 capacitance/resistance; 2.14 images; 2.15 electrostatic shielding; 2.16 ESD fundamentals.
**Labs:** PCB trace capacitance, electric-field concentration, dielectric comparison, shielding; use Maxwell Electrostatic/Q3D by default (EM-02-APP-01 and EM-02-APP-02 in EXPERIMENTS.md). FEMM is not required.

### EM-03 — Magnetostatics & Magnetic Materials
**Sadiku chapters 7–8.** 3.1 magnetic field origin; 3.2 Biot–Savart; 3.3 Ampère; 3.4 H; 3.5 B/flux; 3.6 permeability; 3.7 magnetic scalar/vector potential; 3.8 Lorentz force; 3.9 torque; 3.10 dipoles; 3.11 ferromagnetics; 3.12 B-H/hysteresis/saturation; 3.13 boundary conditions; 3.14 magnetic circuits; 3.15 self/mutual inductance; 3.16 energy/co-energy; 3.17 air gap/leakage; 3.18 Maxwell stress tensor.
**Labs:** EM-03-APP-01 (current/return fields), EM-03-APP-02 (gapped core/inductor), EM-03-APP-03 (force/energy on the same core); see EXPERIMENTS.md for the working cases and optional coil coupling, sensor and existing 2.65 MVA synchronous-generator reuse. These are local APPs, not changes to lesson numbering or the 18 main experiments.

### EM-04 — Maxwell's Equations, Waves & Radiation
**Sadiku chapters 9–13.** 4.1 Faraday; 4.2 transformer/motional EMF; 4.3 displacement current; 4.4 four Maxwell equations; 4.5 time variation; 4.6 phasors; 4.7 wave equation; 4.8 wavelength/frequency/velocity; 4.9 plane waves; 4.10 lossy media; 4.11 skin depth; 4.12 polarization; 4.13 Poynting vector; 4.14 reflection/refraction; 4.15 transmission-line theory; 4.16 distributed RLCG; 4.17 characteristic impedance; 4.18 standing waves/VSWR; 4.19 matching/Smith chart; 4.20 transients; 4.21 waveguides; 4.22 TEM/TE/TM; 4.23 cavities; 4.24 antenna operation; 4.25 dipole/monopole/loop; 4.26 near/far field; 4.27 gain/pattern; 4.28 arrays/Friis/radar.
**Labs:** wave animation/FDTD, transmission-line reflection, skin effect, enclosure and elementary antenna.

## Part II — Computational electromagnetics

### EM-05 — Numerical Methods & Simulation Engineering
**Sadiku chapter 14 + numerical manuals.** 5.1 analytical vs numerical; 5.2 discretization; 5.3 FDM; 5.4 FDTD; 5.5 FEM; 5.6 MoM; 5.7 quasi-static/full-wave; 5.8 frequency/time domain; 5.9 driven/eigenmode; 5.10 material/geometry; 5.11 boundaries; 5.12 excitation/ports; 5.13 meshing; 5.14 adaptive refinement; 5.15 convergence; 5.16 parametric optimization; 5.17 equivalent extraction; 5.18 circuit-field co-simulation; 5.19 measurement correlation; 5.20 PyAEDT automation.
**Build:** electrostatic solver, magnetostatic solver, 2D FDTD, transmission-line and Touchstone analyzers, simulation automation.

## Part III — PCB electromagnetic engineering

### EM-06 — PCB Geometry, Stack-up & Grounding
6.1 PCB EM structure; 6.2 FR-4/Dk/Df; 6.3 copper thickness/roughness; 6.4 microstrip; 6.5 stripline; 6.6 coplanar waveguide; 6.7 controlled impedance; 6.8 layer count; 6.9 return current/loop L; 6.10 continuous/split ground; 6.11 AGND/DGND/PGND/chassis; 6.12 single/multipoint grounds; 6.13 plane apertures; 6.14 floating/poured copper; 6.15 stitching/fencing; 6.16 via barrels/pads/antipads; 6.17 stubs/backdrilling; 6.18 differential vias/layer transitions; 6.19 BGA/package; 6.20 edges/corners/test points.
**Labs:** controlled A/B comparisons for plane splits, via transition geometries and stack-ups; field plots and S-parameters.

### EM-07 — Signal Integrity & High-Speed Digital Design
7.1 what makes a signal high-speed; 7.2 edge rate vs clock; 7.3 delay/electrical length; 7.4 discontinuity; 7.5 reflection coefficient; 7.6 overshoot/ringing; 7.7 termination; 7.8 NEXT/FEXT; 7.9 differential signaling; 7.10 differential impedance; 7.11 mode conversion; 7.12 length matching/skew; 7.13 S-parameters; 7.14 return/insertion loss; 7.15 TDR/TDT; 7.16 IBIS; 7.17 eye diagram; 7.18 jitter/BER; 7.19 equalization; 7.20 connectors/packages; 7.21 SPI/CAN/RS-485; 7.22 USB; 7.23 LVDS/Ethernet; 7.24 DDR; 7.25 PCIe/SerDes introduction.
**Labs:** transmission-line termination, HFSS 3D Layout, FPGA/Zynq PCB or representative test coupons.

### EM-08 — Power Integrity & Electrothermal PCB Analysis
8.1 PDN; 8.2 DCIR; 8.3 current crowding; 8.4 trace/via resistance; 8.5 frequency-dependent resistance/L; 8.6 target impedance; 8.7 VRM/package/die; 8.8 ESR/ESL; 8.9 resonances; 8.10–8.11 decoupling selection and mounting; 8.12 ground bounce; 8.13 simultaneous switching; 8.14 plane cavity; 8.15 ADC/PLL coupling; 8.16 thermal distribution; 8.17 electrothermal co-simulation; 8.18 copper and cooling.
**Labs:** SIwave DCIR/PDN, capacitor placement and thermal effects.

## Part IV — Power electronics & applied magnetics

### EM-09 — Power Electronics Electromagnetics & High Voltage
9.1 power electronics fields; 9.2 Si/SiC/GaN switching; 9.3 dv/dt and di/dt; 9.4 hot loop; 9.5 gate loop; 9.6 common-source inductance; 9.7 Kelvin source; 9.8 parasitic RLC; 9.9 ringing; 9.10 Miller false turn-on; 9.11 gate resistance; 9.12 snubber; 9.13 double-pulse test; 9.14 busbar; 9.15 high-current vias; 9.16 skin/proximity; 9.17 electric-field concentration; 9.18 creepage/clearance; 9.19 CTI/pollution/altitude; 9.20 insulation classes; 9.21 galvanic isolation; 9.22 capacitive coupling across barrier; 9.23 partial discharge; 9.24 electrothermal; 9.25 motor-cable reflections; 9.26 common-mode voltage/bearing currents.
**Labs:** existing 125 W buck Q3D↔LTspice↔HFSS; simulated 400 V half-bridge, no unsupervised high-voltage experiments.

### EM-10 — Applied Magnetics, Sensors & Electromechanics
10.1 inductors; 10.2 core materials; 10.3 core loss; 10.4 gaps/fringing; 10.5 transformers; 10.6 leakage; 10.7 winding capacitance; 10.8 planar magnetics; 10.9 litz/skin/proximity; 10.10 common-mode choke; 10.11 permanent magnets; 10.12 Hall; 10.13 contactless current sensing; 10.14 Rogowski; 10.15 eddy-current displacement; 10.16 inductive PCB encoder; 10.17 resolver/LVDT; 10.18 sensor arrays; 10.19 wireless power; 10.20 actuators; 10.21 eddy-current brake; 10.22 induction heating; 10.23 levitation; 10.24 linear motors/generators; 10.25 loudspeakers.
**Labs:** TMAG5170 sensor array, planar transformer, generator model, low-energy eddy-current demonstrations.

## Part V — RF, EMI & EMC

### EM-11 — RF & Microwave Engineering
11.1 RF systems; 11.2 dB and power; 11.3 matching; 11.4 Smith chart; 11.5 distributed filters; 11.6 RF connectors; 11.7 front end; 11.8 antenna input Z; 11.9 IFA/monopole; 11.10 patch; 11.11 loop antenna; 11.12 NFC/RFID; 11.13 environment/metal; 11.14 efficiency; 11.15 arrays/beamforming; 11.16 SDR; 11.17 radar sensing.
**Labs:** ST25R3911B antenna/matching, PCB RF filters and antennas.

### EM-12 — Conducted & Radiated EMI
12.1 EMI/EMC; 12.2 source-path-victim; 12.3 capacitive; 12.4 inductive; 12.5 common impedance; 12.6 radiative coupling; 12.7 CM/DM; 12.8 harmonics; 12.9 Fourier/FFT; 12.10 conducted sources; 12.11 LISN; 12.12 CM/DM separation; 12.13 LC/π filters; 12.14 CM chokes; 12.15 safety-rated X/Y capacitors; 12.16 ferrite beads; 12.17 input filter stability; 12.18 spread-spectrum; 12.19 radiated sources; 12.20 near-field scanner; 12.21 PCB/cable antenna; 12.22 loop radiation; 12.23 near-to-far-field; 12.24 emission prediction; 12.25 mitigation comparisons.
**Labs:** 125 W buck, LISN-based simulation, pre/post filter data, switching-loop geometry and near field.

### EM-13 — EMC Immunity, Shielding, Cables & Enclosures
13.1 emissions vs immunity; 13.2 ESD; 13.3 EFT; 13.4 surge; 13.5 conducted RF immunity; 13.6 radiated RF; 13.7 BCI; 13.8 TVS; 13.9 ESD PCB path; 13.10 E/H shielding; 13.11 effectiveness; 13.12 metal enclosure; 13.13 apertures/slots; 13.14 cavity modes; 13.15 gasket/bonding; 13.16 twisted pair/coax; 13.17 cable shielding; 13.18 one/two-ended shield terminations; 13.19 pigtail vs 360°; 13.20 connector pinout; 13.21 harness coupling; 13.22 chassis/ground loops; 13.23 lightning transients; 13.24 HIRF; 13.25 system EMC.
**Labs:** ECU + harness + shielded enclosure conceptual model, grounded comparisons.

## Part VI — Verification, measurement & compliance

### EM-14 — Electronic Measurement & Virtual EMC Laboratory
14.1 uncertainty; 14.2 bandwidth/noise floor; 14.3 scope/probes; 14.4 ground-lead error; 14.5 differential/current probes; 14.6 spectrum analyzer; 14.7 RBW/VBW/detectors; 14.8 EMI receiver; 14.9 peak/quasi-peak/average; 14.10 VNA; 14.11 SOLT/TRL; 14.12 de-embedding; 14.13 TDR; 14.14 LCR/impedance meter; 14.15 LISN; 14.16 E/H probes; 14.17 near-field scanning; 14.18 chambers; 14.19 antennas; 14.20 TEM/GTEM; 14.21 RF amplification/field monitoring; 14.22 BCI; 14.23 ESD/EFT/surge generators; 14.24 hipot; 14.25 double-pulse; 14.26 Python processing; 14.27 model↔measurement correlation.
**Labs:** virtual EMC laboratory with clearly labeled modeling assumptions, reproducible configurations, sample spectra, measurement uncertainty and failure analysis.

### EM-15 — Standards, Qualification & Failure Analysis
15.1 requirements, applicability, product classes, revision control, limit lines, uncertainty, test plans, traceability.
- Commercial: IEC 61000-4 family; IEC 61000-6-2/-6-4; CISPR 11/16/32/35; IEC 61326-1; IEC 61800-3; IEC 61000-3 family.
- Defense/aviation: MIL-STD-461 (CE/RE/CS/RS methods where applicable); MIL-STD-464; RTCA DO-160; MIL-STD-704; MIL-STD-1275.
- Automotive: CISPR 25; ISO 11452; ISO 7637; ISO 10605; ISO 16750; UNECE R10.
- PCB/safety: IPC-2221/2222/2152/6012; IPC-A-600/A-610; IEC 60664; IEC 61800-5-1; IEC 62368-1.
- 15.6 Failure analysis: determine failing frequency/margin → source/path/victim → test hypothesis → model/measure → revise → retest → root-cause report.
**Important:** verify the applicable **edition and product scope**, never invent limit values; simulation and pre-compliance do not establish formal certification.

## Part VII — Integrated engineering projects

### EM-16 — Integrated Projects & Multiphysics
Six project umbrellas (proposed, not completed):
1. **High-Speed PCB Electromagnetic Engineering** — stack-up, via transitions, reference-plane discontinuities, TDR, crosstalk, S-parameters, Zynq test case if data are available.
2. **125 W Buck Converter Electromagnetic & EMC Optimization** — layout hot loop, RLC extraction, switching transients, conducted/radiated EMI, filter, thermal.
3. **High-Voltage Power Electronics & Motor Drive** — simulated 400 V half bridge, power-module layout, cable, inverter, safety/EMC.
4. **RF & Electromagnetic Sensor Systems** — ST25R3911B NFC, TMAG5170, inductive encoder, planar magnetics.
5. **Virtual EMC Laboratory & ECU Qualification** — harness/enclosure, LISN, EMC tests, MIL/DO-160 test matrices with explicit applicability.
6. **PCB Debug Lab Physical Experiment Platform** — reconfigurable comparisons of correct/incorrect PCB layouts and measurements.

## Prioritized experiment wishlist (18)

1. Animate propagation and reflection along PCB transmission lines.
2. Analyze 3D via transitions.
3. Compare high-speed trace over continuous vs split reference.
4. SI/PI analysis of an existing Zynq board.
5. Conducted EMI of the 125 W buck.
6. PCB and cable unintended-antenna behavior.
7. Metal enclosure/shielding.
8. Design NFC antenna.
9. Optimize magnetic sensor array.
10. PCB inductive encoder.
11. Planar transformer.
12. Build near-field scanner.
13. Virtual EMC lab.
14. Analyze an actual published EMC failure case.
15. Implement FDTD solver.
16. PCB Debug Lab physical test PCB.
17. Motor drive multiphysics.
18. Design a small generator.

## Schedule (original planning estimate; not completion history or mandatory deadline)

Retain this initial estimate for context, not as the learner's current pace. Update active-module estimates in STATE using observed focused time. Mastery, derivations, practice and physical verification can take longer.

- **7-day theoretical overview**: day 1 Sadiku 1–3, day 2 4–6, day 3 7–8, day 4 9, day 5 10, day 6 11–13, day 7 14. The overview is **not mastery of all derivations/problems**.
- **8-week application phase**: W1 EM-06 (~12 h), W2 EM-07 (~16 h), W3 EM-08 (~12 h), W4 EM-09 (~16 h), W5 EM-10–11 (~16 h), W6 EM-12 (~16 h), W7 EM-13 (~12 h), W8 EM-14–15 (~16 h).
- **Projects**: additional estimated 100 h for selected demonstrators; complete full prototype and compliance campaigns may require much more.
- Total *illustrative* budget: 28 h overview + 116 h applied phase + 100 h chosen projects = 244 h. No guaranteed schedule.

## Completion evidence

Mark a lesson **presented** only when taught/reviewed with a dated record (unique IDs; revisits do not inflate progress). Record mastery separately. Separately track solved exercises, simulation artifacts, measured data, source version, assumptions and unresolved issues. Never equate a course plan with delivered simulation, physical test or compliance qualification.
