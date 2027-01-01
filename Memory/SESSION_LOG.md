# Session Log

## 2026-12-19 — Repository initialization
- Repository created with starter README, provisional curriculum, references, teaching protocol and memory documents.
- At initialization no exact prior lesson completion was confirmed.

## 2026-12-19 — Approved curriculum migrated
- Transcribed the agreed 16-module EM-01…EM-16 program, including Sadiku chapter coverage, six project umbrellas, 18 prioritized experiments and the illustrative timetable.
- Updated reference map, teaching protocol, source continuity and state to identify the next **proposed** formal lesson, EM-01.1.
- **No lesson, exercise, FEA simulation, EMC test or physical measurement was performed by this documentation update.**

## 2026-12-19 — EM-01.1 taught in conversation; continuity synchronized
- Actual lesson presentation confirmed in the current ChatGPT conversation: **EM-01.1 — Introduction to Electromagnetics**, primarily Sadiku Chapter 1 §1.1 with supplementary conceptual links to §§9.1/10.1.
- Presented fields and basic quantities; Lorentz force and constitutive models; Poynting vector/energy flow; lumped/distributed transmission-line concept; electrical length and digital edge-rate; solver types; first-order buck parasitic estimates and brief Maxwell overview.
- Interactive conceptual examples were shown; **no numerical EM simulation, physical test or instrument measurement executed**.
- Learner asked to minimize handwritten note-taking: explicitly flag formulas/diagrams to copy and independent problems, keep conceptual prose read-only.
- Assigned **PR-001, five independent questions** (details in `Memory/STATE.md`). Answers and notebook work not yet verified.
- The next planned lesson is **EM-01.2 — Scalars, Vectors & Fields**.
- The existing repo files `CURRICULUM.md`, `EXPERIMENTS.md`, `PROJECTS.md`, `REFERENCES.md` and `TEACHING_PROTOCOL.md` were retained; this update reconciles the previous “no lessons confirmed” state with the actual conversation.

## 2026-12-21 — EM-01.1–01.5 continuity checkpoint
- EM-01.1 revisited; EM-01.2 Scalars, Vectors & Fields; EM-01.3 Vector Addition & Position Vectors; EM-01.4 Dot Product & Cross Product; EM-01.5 Cartesian Coordinates presented. Teaching progress 5/14 in EM-01; mastery and independent work unverified.
- EM-01.4: projections, dot/cross products, right-hand rule, triple products, magnetic flux and induced voltage, Lorentz force, motor torque, Poynting vector. PR-004 and eight-question check assigned.
- EM-01.5: fixed Cartesian basis, coordinate surfaces and normals, PCB stackup, spatial vector fields, normal/tangential decomposition, ideal parallel-plate electric field. PR-005 and six-question check assigned. LAB-005 MATLAB quiver/contour code provided, not executed.
- Sadiku PDF now accessible in project; Chapter 1 vector multiplication and Chapter 2 coordinate-system introduction consulted.
- Learner explicitly prefers inline Turkish “DEFTERİNE GEÇİR” markers, selective notes, visuals and multiple-choice assessment; keep token use efficient without reducing teaching substance.
- No verified exercise scores, notebook completion, numerical EM solver runs or physical tests. Prior pending exercises remain open.
- Next: EM-01.6 Cylindrical & Spherical Coordinates, Sadiku Chapter 2 §§2.3–2.4 (verify sections); point and vector transformations, via/coax/motor examples.
- Routine checkpoint: update STATE and append SESSION_LOG at each lesson end; do not defer until learner requests it.

## 2026-12-21 — EM-01.6 taught
- Sadiku Ch2 §§2.3–2.5, pp32–50: cylindrical/spherical point and vector transformations, atan2, moving orthonormal bases, coordinate surfaces, singularities.
- Applications: ideal long conductor/via H=I/(2πρ), point charge E=Q/(4πεr²), coax TEM Poynting direction, generator radial/tangential flux components.
- Inline DEFTERİNE GEÇİR notes; eight-question check and PR-006 five problems assigned (point conversion, vector conversion, via field, point charge, coax Poynting). No submitted answers.
- LAB-006 MATLAB analytical field visualization code supplied, not executed; no FEA or measurements.
- Next EM-01.7 Differential Length, Area & Volume, Sadiku §3.2.
- Learner explicitly requires GitHub checkpoint after every lesson.

## 2026-12-22 — EM-01.6 taught
- Sadiku Chapter 2 §§2.3–2.5: cylindrical and spherical point transformations, atan2 quadrant handling, coordinate singularities, local basis vectors, orthogonal vector transformation matrices and constant-coordinate surfaces/normals.
- Engineering examples: ideal straight via exterior H field, coax TEM Poynting direction, point charge, short dipole far-field angular dependence, machine air-gap radial/tangential B.
- Inline notebook markers for transformation equations, basis vectors and surface normals. Eight-question knowledge check and PR-006 assigned: P(-4,3,12) conversions; cylindrical P(6,120°,4) conversions; E=(100,200,50) at phi=30°; 10 A ideal wire at 0.5/1/5 mm; A=10az at theta=60°, phi=45°; Bx=0.6 T, By=0.8 T at phi=30°.
- LAB-006 MATLAB code for Cartesian-to-cylindrical field components vs angle supplied; not executed. No numerical EM solver or measurement performed. Quiz/exercises not verified.
- User explicitly requires GitHub checkpoint after EVERY lesson, without reminder. Use inline notebook markers rather than requiring full transcription.
- Next: EM-01.7 Differential Length, Area and Volume, Sadiku §3.2. Teaching progress 6/14; mastery not verified.

## 2026-12-22 — EM-01.7 taught
- Sadiku 7th ed., Chapter 3 §3.2, pp. 59–65 consulted directly. Cartesian, cylindrical and spherical differential displacement, oriented surface area and scalar volume; arc-length scale factors, outward normals, radians, general edge-product derivation.
- Engineering examples: plated via annular area and average current density (0.02553 mm², 78.35 A/mm² at 2 A); coax cylinder lateral area; ideal isotropic radiation sphere and inverse-square power density.
- Inline notebook markers, geometric illustrations and interactive arc-length visualization provided; five-question knowledge check and PR-007 assigned: Cartesian prism, cylindrical differential volume, cylinder lateral area integral, sphere volume derivation, plated-via current density. Answers and notebook work not verified.
- No numerical EM simulation or physical measurement executed. Prior LAB-005/006 remain unexecuted.
- Next: EM-01.8 — Line, Surface & Volume Integrals (Sadiku §3.3). EM-01 teaching progress 7/14; mastery not verified.

## 2026-12-22 — EM-01.8 taught
- Sadiku 7th ed., Chapter 3 §3.3 pp. 66–68 consulted directly. Line integral, circulation, oriented surface integral/flux, closed surface outward flux and scalar volume integral; tangential/normal projections and path dependence (A=y ax along three paths).
- Engineering examples: electrostatic potential difference of parallel plates and coax logarithm; magnetostatic Ampere derivation for infinite straight wire; magnetic flux through tilted surface and motor/transformer FEA; Gauss-law preview; integrated volume charge (40 nC); linear magnetic energy density and W=LI²/2.
- Selective notebook markers and diagrams, angle/flux interactive illustration, five-question knowledge check and PR-008 (nonuniform electrostatic potential, ferrite core flux, conductor H, cylindrical volume charge, 33 µH inductor energy) assigned. No answers or notebook completion verified.
- No solver run or physical test performed. Earlier labs remain pending.
- Next: EM-01.9 — Del Operator & Gradient (Sadiku §§3.4–3.5). EM-01 teaching progress 8/14; mastery not verified.

## 2026-12-22 — EM-01.9 taught
- Sadiku 7th ed. §§3.4–3.5 pp. 69–74 consulted directly. Del operator, scalar gradient in Cartesian/cylindrical/spherical coordinates with metric factors, directional derivative, maximum increase and equipotential normals, derivation of electrostatic E=-grad V and time-varying limitation.
- Examples: polynomial gradient at (1,2,3), magnitude sqrt(120)=10.95 V/m; uniform potential versus spatial slope; PCB average gap field and edge concentration (not an insulation safety design); coax logarithmic potential and radial field for 100 V, a=1 mm, b=4 mm; Fourier heat conduction analogy.
- Inline notebook markers, contour/field graphics, directional derivative and gap-field interactive illustrations, five-question quiz and PR-009 assigned (polynomial E, cylindrical log potential, directional derivative, uniform gap, point-charge Coulomb derivation). No submitted answers or notebook verification.
- No numerical EM solver or physical test executed. Earlier labs pending.
- Next: EM-01.10 — Divergence (Sadiku §3.6, local divergence first). EM-01 teaching progress 9/14; mastery not verified.

## 2026-12-23 — EM-01.10 taught
- Sadiku 7th ed. §3.6 pp. 75–78 consulted directly; local divergence only, full divergence theorem deferred to EM-01.13. Net outward flux per unit volume, source/sink/zero divergence, Cartesian differential-box derivation, cylindrical and spherical formulas and geometric factors.
- Maxwell applications: div D=free volume charge density; div E=rho_v/epsilon for constant scalar permittivity; point charge has zero classical divergence away from singularity; div B=0 and fringing/flux continuity; div J=-partial rho_v/partial t, steady-state current continuity, KCL, 20 nC accumulation example.
- Inline notebook markers, field diagrams, interactive radial linear field, five-question knowledge check and PR-010 assigned (Cartesian, cylindrical, spherical divergence, charge density, transient charge accumulation). Answers and notebook completion not verified.
- No numerical solver or physical measurement executed. Earlier labs pending.
- Next EM-01.11 — Curl (Sadiku §3.7, local curl before Stokes theorem). EM-01 teaching progress 10/14; mastery not verified.

## 2026-12-23 — EM-01.11 taught
- Sadiku 7th ed. §3.7 pp. 82–85 consulted directly; local curl definition as circulation per unit area, right-hand direction, Cartesian rectangular-contour derivation, Cartesian/cylindrical/spherical determinant forms; local rotation versus appearance of curved field lines, shear example.
- Examples: A=-2y ax+2x ay yields 4 az; A=3y ax yields -3 az despite straight field lines; infinite cylindrical DC conductor with uniform current density, H inside/outside and curl H=J inside, zero outside; Ampere-Maxwell and Faraday laws, transformer EMF and electrostatic conservative field, curl grad=0 and div curl=0 identities for smooth fields.
- Diagrams, interactive rotation field, five-question knowledge check and PR-011 assigned (Cartesian curl, div/curl comparison, wire current density, Faraday curl E, winding EMF). No solutions or notebook completion verified.
- No numerical EM simulation or physical measurement executed; previous labs pending. Stokes theorem deferred to EM-01.13.
- Next EM-01.12 — Laplacian (Sadiku §3.8). EM-01 teaching progress 11/14; mastery not verified.

## 2026-12-23 — EM-01.12 taught
- Sadiku 7th ed. §3.8 pp. 90–92 consulted directly. Scalar Laplacian = divergence of gradient; Cartesian, cylindrical, spherical forms, second derivatives and curvature cancellation, vector Laplacian identity and source-free lossless wave-equation preview.
- Poisson and Laplace equations derived from electrostatic Gauss law and E=-grad V, constant epsilon assumption and variable scalar epsilon generalization. Examples: polynomial Laplacian, ideal parallel plates solved using boundary conditions (100 V, 2 mm, 50 kV/m), coax logarithmic potential and radial field, spherical radial solution overview.
- Numerical solver intuition: five-point finite-difference stencil and interactive neighbor average; explicitly distinguished FDM from FEM, no solver run. Notebook markers and five-question check, PR-012 (polynomial, harmonic saddle, plate BVP, spherical 1/r, neighbor average) assigned. No answers or notebook completion verified.
- Next EM-01.13 — Gauss and Stokes Theorems (Sadiku §§3.6–3.7). EM-01 teaching progress 12/14; mastery not verified; prior labs pending.

## 2026-12-23 — EM-01.13 taught
- Sadiku 7th ed. §§3.6–3.7 consulted directly. Gauss/divergence theorem (volume to closed boundary flux), Stokes theorem (surface curl flux to boundary circulation), cancellation of internal faces/edges, normal orientation and smoothness/topology conditions.
- Worked verification: A=x ax+2y ay+3z az on unit cube, both flux and volume integral yield 6; A=-y ax+x ay on unit square, both circulation and curl integral yield 2.
- Derived integral forms of all four Maxwell equations from differential forms for fixed surfaces; spherical point-charge Gauss flux, displacement current capacitor spanning-surface example (100 pF, 1 V/ns = 100 mA), local curl-free exterior wire versus enclosing circulation and multiply connected region.
- Inline notebook notes, diagrams, interactive Gauss sphere, five-question check and PR-013 assigned (cube, square, enclosed charge, parasitic capacitive current, Faraday disk EMF). No answers or notebook completion verified; no solver or physical measurement.
- Next EM-01.14 — Classification of Vector Fields (Sadiku §3.9). EM-01 teaching progress 13/14; mastery not verified; prior labs pending.

## 2026-12-23 — EM-01.14 taught; EM-01 theory coverage complete
- Sadiku 7th ed. §3.9 pp. 92–95 consulted directly; classification by divergence/curl, solenoidal fields, irrotational versus globally conservative fields with topology assumptions, both-zero nonuniform examples, general mixed fields, Helmholtz decomposition and boundary/harmonic qualifications.
- Magnetic vector potential B=curl A_m, general E=-grad V-partial A_m/partial t derived from Faraday; gauge qualification. Engineering links to electrostatics, magnetic circuits, DC conduction, induction, and field solvers.
- Visual comparisons and interactive mixed radial/rotational field, five-question knowledge check and PR-014 assigned (four classifications and magnetic potential). EM-01 14/14 theory lessons presented; final mastery assessment, independent exercises and labs have not been verified. No numerical EM solver/physical measurement executed. Earlier labs pending.
- Recommended next: EM-01 cumulative assessment and practical consolidation before EM-02, or proceed to EM-02.1 Charge/Coulomb at learner's choice; do not mark mastery or completed labs without evidence.

## 2026-12-23 — EM-01 cumulative assessment initiated
- Learner chose cumulative level assessment before EM-02. Stage 1: 20 conceptual questions covering field quantities, vector algebra, coordinate systems, integration, gradient/divergence/curl/Laplacian, Gauss/Stokes, field classification and hardware implications. Stage 2: 10 independent written calculation/engineering interpretation problems, to be issued after Stage 1.
- Assessment initiated; no responses, scores, mastery, lab completion or independent problem solutions verified yet. Next: collect Stage 1 responses and diagnose gaps, then Stage 2. Theory coverage remains 14/14.

## 2026-12-23 — EM-02.1 Electric Charge & Coulomb's Law taught
- Learner elected to begin EM-02 before completing the EM-01 cumulative assessment; no score or mastery claim. Sadiku 7th ed. §§4.1–4.2 pp. 111–114 consulted directly.
- Electric charge, neutrality, quantization and conservation; electrostatic point-charge assumptions; Coulomb force magnitude and vector form, source-to-observation displacement, sign and action/reaction, inverse-square intuition, homogeneous dielectric permittivity and superposition. Worked examples: +2 nC and -3 nC separated by 30 mm; Cartesian displacement example; preview F=qE, distinct field versus force and limits of point-charge approximation in PCB/ESD applications.
- Inline notebook notes, force/charge diagrams and interactive inverse-square visualization; PR-015 independent problems and short knowledge checks assigned. No answers, lab runs or measurements verified.
- EM-01 14/14 taught with cumulative assessment pending; EM-02 1/16 taught. Next EM-02.2 Electric Field Intensity (Sadiku §§4.2–4.3).

## 2026-12-27 — EM-02.2 Electric Field Intensity taught
- Sadiku 7th ed. §§4.2–4.3 pp. 114–124 consulted directly. Test-charge limit, E versus force and sign, point charge vector field, superposition, continuous line/surface/volume charge and density units, source versus observation coordinates and Coulomb integral. Infinite line (1/rho) derivation and isolated infinite sheet (constant field), ideal opposite-charge parallel sheets and finite-geometry limitations.
- Examples: 5 nC at 20 mm in vacuum (112.4 kV/m); -2 nC test charge (-224.75 microN radial); ideal line and PCB/parallel-plate approximation. Interactive two-point-charge vector field in vacuum (charges at ±30 mm, 2 nC), selectable polarity and probe with exact analytical E components; illustrative visualization, no numerical FEA or measurement. Inline notebook markers, short quiz and PR-016 assigned; no answers or lab verification.
- EM-01 assessment remains pending; EM-02 theory 2/16 presented. Next EM-02.3 Electric Flux Density D (Sadiku §4.4).

## 2026-12-27 — EM-02.3 Electric Flux Density D taught
- Sadiku 7th ed. §4.4 pp. 130–132 and preview §§5.5–5.6 pp. 187–191 consulted directly. Derived vacuum D definition motivation from Coulomb field integrated over a sphere; flux units and orientation, point-charge/line/sheet forms, D versus E and J. Explained dielectric polarization and bound/free charge, derived D=epsilon0 E+P using Gauss law preview and rho_bound=-div P, then D=epsilon E for linear isotropic material. Explicitly qualified D's apparent medium independence (fixed free charge/symmetry, not universal).
- Ideal parallel plates, 100 V, 1 mm gap, 10 cm²: fixed-charge vs fixed-voltage dielectric insertion; interactive analytical comparison, no actual ANSYS simulation or measurements. Notebook markers, PR-017 and knowledge check assigned, not verified.
- Learner explicitly requested that future formulas be explained from physical principles, with assumptions and intermediate mathematical steps rather than given as memorized results. Keep this as a standing teaching preference.
- EM-01 cumulative assessment still pending; EM-02 theory 3/16 presented. Next EM-02.4 Gauss's Law (Sadiku §4.5 and symmetric applications).

## 2026-12-27 — EM-02.4 Gauss's Law taught
- Sadiku 7th ed. §§4.5–4.6 pp. 132–139 consulted directly. Integral Gauss law from Coulomb field on sphere and solid angle, superposition, exterior sources and nonzero field with zero net flux; differential form from divergence theorem. Distinction between universal flux law and symmetry needed to extract fields directly.
- Derived fields for infinite line (cylindrical surface), infinite planar sheet (pillbox), uniformly volume-charged sphere interior/exterior. Coax ideal TEM/electrostatic cross-section example with equal opposite conductor charge; electric field concentration near inner conductor. Interactive sphere radius/charge/flux visualization, analytical only. Notebook notes, PR-018 and conceptual checks assigned; no submitted answers or physical/FEA validation.
- EM-01 assessment remains pending; EM-02 theory 4/16 presented. Next EM-02.5 Electric Potential & Voltage. Continue physical and mathematical derivations for each new formula.

## 2026-12-27 — EM-02.5 Electric Potential & Voltage taught
- Sadiku 7th ed. §§4.7–4.8 pp. 141–149 consulted directly. Physical voltage as potential energy per unit charge, work and sign derivation V_B-V_A=-integral E·dl, gravity analogy and differences for negative charge, reference potential and voltmeter polarity, battery charge separation by chemistry. Scalar potential of a point charge and superposition, gradient E=-grad V, equipotentials, electrostatic path independence and curl E=0, Faraday time-varying limitation.
- Parallel plates E=V/d derived from uniform-field line integral; interactive analytical voltage/field/measurement point visualization. Coax radial field integrated to logarithmic voltage, example 10 V, a=1 mm, b=4 mm. Notebook notes, PR-019 and knowledge check assigned; no exercise results, numerical solver or physical measurements verified.
- EM-01 assessment remains pending; EM-02 theory 5/16 presented. Next EM-02.6 Electric Field Energy.

## 2026-12-27 — EM-02.6 Electric Field Energy taught
- Sadiku 7th ed. §4.10 pp. 154–158 consulted directly. Charge assembly and electric potential energy, derivation C=epsilon A/d from Gauss/material/potential relations, incremental charging work dW=Vdq and factor 1/2, W=Q²/(2C)=QV/2=CV²/2. General charge-energy integral and transformation via divergence product identity and vanishing far boundary term to volume field-energy integral; linear lossless nondispersive dielectric energy density u=E·D/2, units and analogy with magnetic energy. Point charge self-energy qualification.
- Analytical interactive capacitor charging Q-V energy area and source energy/resistor loss distinction, PCB field energy example (36 V, 0.2 mm, A=100 mm², epsilon_r=4) and 470 µF/48 V DC bus example. PR-020 and short knowledge check assigned; no submitted answers, physical tests or numerical solver verification.
- EM-01 assessment remains pending; EM-02 theory 6/16 presented. Next EM-02.7 Conductors & Insulators.

## 2026-12-27 — EM-02.7 Conductors & Insulators taught
- Sadiku 7th ed. §§5.2–5.4 consulted directly. Mobile vs bound charge, conductor/semiconductor/insulator distinctions, isolated conductor polarization and electrostatic equilibrium, macroscopic E=0, bulk net free charge density=0 from Gauss law, equipotential from E=-grad V, tangential E=0 and normal external D=free surface charge density via pillbox (boundary conditions preview). Distinguish steady DC current in finite-conductivity metal from electrostatic equilibrium; E=J/sigma, R=l/(sigma A), voltage drop and Joule heating with 50 mm × 2 mm × 35 µm copper trace at 5 A, sigma=5.8e7 S/m. Surface charges sustain driving field.
- Interactive schematic electrostatic induction and analytical PCB trace DC resistance/field/loss calculator; no real FEA, temperature rise prediction or measurements. Notebook notes, PR-021 and knowledge check assigned; answers not verified.
- EM-01 assessment remains pending; EM-02 theory 7/16 presented. Next EM-02.8 Polarization.

## 2026-12-27 — EM-02.8 Polarization taught
- Sadiku 7th ed. §5.5 pp. 187–190 consulted directly. Microscopic charge displacement, dipole moment p=q d (negative-to-positive), linear restoring-force illustration p=alpha E_local, macroscopic P as dipole moment density, electronic/ionic/orientational/interfacial polarization. Bound surface and volume charge derived using dipole counting, projection, charge conservation and differential/divergence arguments; sigma_b=P·n, rho_b=-div P, total bound charge conservation.
- Derived D=epsilon0 E+P from Gauss law with free and bound charge, linear isotropic susceptibility P=epsilon0 chi_e E and epsilon_r=1+chi_e; fixed-voltage parallel-plate FR-4 idealization example (100 V, 1 mm, epsilon_r=4). Interactive illustrative atom, surface-normal and one-dimensional P-gradient diagrams, not numerical FEA or measurement. Notebook notes, PR-022 and short knowledge check assigned; answers not verified.
- EM-01 assessment remains pending; EM-02 theory 8/16 presented. Next EM-02.9 — Permittivity & Dielectric Strength.

## 2026-12-27 — EM-02.9 Permittivity & Dielectric Strength taught
- Sadiku 7th ed. §§5.6–5.7, pp. 190–192 consulted directly. Absolute/relative permittivity and susceptibility, D=epsilon E for linear isotropic dielectrics, fixed-charge versus fixed-voltage dielectric insertion derived from Gauss law and voltage; ideal parallel-plate interactive comparison. Dielectric breakdown physical mechanisms and E_bd versus V_bd=E_bd d under uniform-field approximation; nonuniform fields, defects, humidity, temperature, time dependence. Typical illustrative dielectric constants; no real insulation rating or safety clearance derived.
- Linear, homogeneous and isotropic material distinctions; frequency-dependent polarization and complex permittivity/loss tangent preview, dielectric loss derivation from sinusoidal displacement current and equivalent lossy capacitor; hardware links to PCB stack-up, MLCC DC bias, SI and dielectric loss. Notebook summary, PR-023 and conceptual knowledge check assigned, not verified. Analytical visualizations only; no verified simulation or physical test.
- EM-01 assessment remains pending; EM-02 theory 9/16 presented. Next EM-02.10 — Current Density & Conductivity.

## 2026-12-27 — EM-02.10 Current Density & Conductivity taught
- Sadiku 7th ed. §§5.3–5.4, 5.8 consulted directly. I=dQ/dt, oriented current-density flux, J=nq v_d from carrier counting; net neutrality versus mobile-carrier density. Copper drift example (1 A, 1 mm², n=8.5e28 m^-3, 0.0734 mm/s) distinguished from electromagnetic propagation speed. Drude steady-state momentum balance and sigma=ne² tau/m, local Ohm law J=sigma E. Resistivity, R=l/(sigma A), V=IR and volumetric Joule heating p=J·E; PCB neck-down series cross-section example and interactive uniform DC copper trace calculator.
- Continuity equation derived from charge conservation and divergence theorem, steady current and KCL, charge relaxation time epsilon/sigma for homogeneous linear medium with limitations; convection, conduction and displacement current distinctions. Notebook summary, PR-024 and knowledge check assigned; answers not verified. Analytical illustration only, no verified numerical solver run or measurement.
- EM-01 assessment remains pending; EM-02 theory 10/16 presented. Next EM-02.11 — Boundary Conditions.

## 2026-12-27 — EM-02.11 Boundary Conditions taught
- Sadiku 7th ed. §5.9 pp. 198–204 consulted directly. Normal/tangential vector decomposition, electrostatic E_t continuity via infinitesimal Stokes loop, jump n·(D2-D1)=sigma_free via Gaussian pillbox with n from medium 1 to 2; bound versus free charge, ordinary potential continuity. For linear isotropic dielectrics with no free interface charge, epsilon1 E1n=epsilon2 E2n, tan(theta2)/tan(theta1)=epsilon2/epsilon1 (angles measured from normal); interactive quantitative field-vector comparison.
- Electrostatic conductor–dielectric conditions E_inside=0, V constant, E_t=0, D_n=free surface charge, distinction from finite-conductivity DC; steady-state normal J continuity and clarification div J=0 does not mean J=0. Two-layer series dielectric example (100 V, 0.8 mm FR-4 eps_r=4, 0.2 mm air) derived D and voltage sharing; illustrative field values E_FR4=62.5 kV/m, E_air=250 kV/m, 50 V across each. No insulation safety rating implied. Notebook summary, PR-025 and short knowledge check assigned, unverified. Analytical illustrations only, no FEA or measurement.
- EM-01 assessment pending; EM-02 theory 11/16 presented. Next EM-02.12 — Poisson & Laplace Equations.

## 2026-12-27 — EM-02.12 Poisson & Laplace Equations taught
- Sadiku 7th ed. §§6.1–6.3 pp. 225–228 consulted directly. Derived div(epsilon grad V)=-rho_f from Gauss law and E=-grad V; homogeneous Poisson/Laplace forms, curvature and field interpretation, variable-permittivity interface distinction, 1D parallel-plate boundary-value solution (0–100 V across 2 mm, E=-50 kV/m), uniform free-volume-charge solution, Dirichlet/Neumann and uniqueness/reference qualification.
- Derived five-point finite-difference stencil from central second derivatives; 2D educational homogeneous square domain 10 mm × 10 mm, 11×11 nodes, epsilon_r=4, top boundary 100 V except grounded corners, other edges zero, 250 Gauss–Seidel sweeps. Python verification: center 24.9999999996 V for rho=0; 45.6395089750 V for rho=100 microC/m³; maximum unscaled stencil residual 9.0e-11 V and 1.54e-10 V respectively. Interactive equivalent educational FDM heatmap; not an ANSYS/FEM or physical measurement, discretization error and ideal boundary discontinuities remain. Explained conceptual FEM workflow and DC conduction analog.
- Notebook summary, PR-026 and knowledge check assigned; answers not verified. EM-01 assessment pending; EM-02 theory 12/16 presented. Next EM-02.13 — Capacitance & Resistance.

## 2026-12-27 — EM-02.13 Capacitance & Resistance taught
- Sadiku 7th ed. §6.5 pp. 249–255 consulted directly. C=Q/V from electric flux integral and potential difference, field extraction workflow, parallel plate derivation C=epsilon A/d, i=C dv/dt, interactive PCB overlap geometry and displacement-current calculator (100 mm², 0.2 mm, eps_r=4, 17.71 pF and 354.2 mA at 20 V/ns). Idealized coupling, not measured EMI. Coaxial and spherical capacitance derived from Gauss law and radial voltage integral; coax per-unit-length example a=0.5 mm, b=1.5 mm, eps_r=2.1, C'=106.34 pF/m. Series dielectric and parallel area capacitance geometry.
- Resistance derived from field/current integrals and local Ohm law, uniform path R=l/(sigma A), radial coaxial dielectric leakage R=ln(b/a)/(2 pi sigma L). Conductance-capacitance analogy RC=epsilon/sigma specifically for matching electrode geometry and homogeneous medium, not copper series resistance times arbitrary capacitor. Energy-based capacitance and Joule-loss resistance extraction, multiconductor capacitance matrix preview, lumped approximation limits. Notebook notes, PR-027 and short knowledge check assigned; answers unverified. Analytical calculation only; prior educational FDM verified, no external FEA or physical measurement.
- EM-01 assessment pending; EM-02 theory 13/16 presented. Next EM-02.14 — Method of Images.

## 2026-12-27 — EM-02.14 Method of Images taught
- Sadiku 7th ed. §6.6 pp. 266–271 consulted directly. Grounded infinite conducting plane, electrostatic induction and image charge -q at mirrored location; potential cancellation on plane and uniqueness justification; validity only in physical upper half-space. Derived normal field and induced surface charge sigma_s(r)=-qh/[2 pi (r²+h²)^(3/2)], integrated total induced charge -q; attractive force q²/(16 pi epsilon h²) from real/image separation 2h. Example q=1 nC, h=10 mm in air: peak |sigma_s|=1.592 microC/m², force 22.47 microN. Interactive distance-dependent surface-charge profile; analytical only.
- Thin-wire over grounded plane approximate capacitance per unit length 2 pi epsilon/ln(2h/a) for h>>a; distinction from exact uniform-medium cylinder formula using acosh(h/a); qualitative PCB plane geometry, field confinement and electrostatic versus dynamic return currents. Limits for finite, isolated, different dielectric or nonzero-potential conductors. Notebook notes, PR-028 and short knowledge check assigned; answers unverified. No external FEA or physical measurement.
- EM-01 assessment pending; EM-02 theory 14/16 presented. Next EM-02.15 — Electrostatic Shielding.

## 2026-12-27 — EM-02.15 Electrostatic Shielding taught
- Sadiku 7th ed. §5.9 pp. 202–203 consulted directly; Ott Ch6 and Paul Ch10 identified from uploaded tables of contents for later EMC shielding. Electrostatic induction and conducting equipotential; charge-free closed cavity E=0 proved from Laplace/uniqueness, grounded versus floating potential distinction. Internal charge case Gauss law gives inner surface -q; initially neutral isolated enclosure outer +q, ideal grounded enclosure with no external sources zero exterior field.
- Capacitive coupling and grounded guard/shield model, floating shield capacitive divider and ideal grounding distinction; explicit two-node incremental charge conservation, direct residual coupling and loading assumptions. Interactive 5 V step example with 2 pF direct, 20 pF load, shield case 4 pF per coupling and 0.05 pF residual: unshielded 454.5 mV, ideal grounded 10.40 mV, floating 464.9 mV. Illustrative lumped model only, not a universal enclosure shielding result. Shield effectiveness field ratio 20 log10(E_unshielded/E_shielded), limits for conductive/magnetic coupling, openings and high-frequency bonding; no actual EMC ratings or measurements.
- Notebook summary, PR-029 and knowledge check assigned; answers unverified. EM-01 assessment pending; EM-02 theory 15/16 presented. Next EM-02.16 — Electrostatic Discharge (ESD).

## 2026-12-27 — EM-02.16 ESD fundamentals taught; EM-02 theory coverage complete
- Henry Ott, Electromagnetic Compatibility Engineering Ch15 pp. 580–605 consulted directly, linked to Sadiku electrostatic energy, permittivity/breakdown, conduction and relaxation. Charge separation/contact electrification, environment-dependent body capacitance, Q=CV and W=CV²/2; illustrative 100 pF, 2 kV, 200 nC, 0.2 mJ. RC discharge equation from KCL, V=V0 exp(-t/RC), I=V0/R exp(-t/RC); 1.5 kOhm example gives 1.333 A initial current, 150 ns time constant. Interactive normalized discharge model, not standardized waveform or physical test.
- Component HBM/CDM vs equipment-level IEC 61000-4-2 scope preview (no edition or test levels specified), breakdown, device damage/upset, TVS conceptual clamp, parasitic L di/dt example 5 nH × 2 A/ns = 10 V; connector-to-protection return-path geometry and shielding. No homemade/high-voltage experiment proposed. PR-030 and conceptual check assigned, answers unverified.
- EM-01 14/14 and EM-02 16/16 theory lessons presented; neither module has verified cumulative mastery assessment or completed lab requirements. Educational FDM verified in EM-02.12 only; no external FEA/physical measurements. Suggested EM-02 cumulative assessment and analytical/practical consolidation; next theory EM-03.1 Magnetic Field Origin (Sadiku Ch7), per approved curriculum.

## 2026-12-27 — EM-02 cumulative diagnostic initiated
- Assigned first 10-question diagnostic covering Coulomb superposition, E/D and Gauss law, potential, electrostatic energy, conductors, polarization and dielectric interfaces, continuity, Poisson/Laplace, PCB capacitance and ESD/shielding concepts. Follow-up written derivation and engineering reasoning will be based on results.
- Awaiting learner answers; no score or mastery claimed. EM-03.1 remains next theory lesson.

## 2026-12-27 — EM-01/02 coverage audit and bridge to EM-03
- Compared approved curriculum, chronological lesson logs and uploaded Sadiku 7th ed. chapter 1–8 contents. EM-01 14/14 and EM-02 16/16 planned lessons presented. Duplicate historical EM-01.6 entry is a revisit; not a new lesson. EM-01 cumulative diagnostic assigned but never scored; EM-02 first 10 questions assigned but no result. PR-001–030 and all external practical work remain unverified; do not infer mastery. Educational FDM verification in EM-02.12 remains the only recorded executed numerical example in this course.
- Bridged gaps without renumbering: electric dipole far electrostatic potential and field from superposition and gradient (Sadiku §4.9), separation of variables for 2D Laplace with sinusoidal top boundary (Sadiku §6.4; analytic interactive model), microstrip fringing and C'=Q'/V (§6.7; detailed design deferred to EM-06/EM-04), short high-k, piezoelectric and supercapacitor overview (§§5.10, 5.12, 6.9). Graphene and RF MEMS application notes explicitly deferred; multi-boundary images and general Fourier-series BVP practice remain optional extensions, not claimed mastered. ESD direct Sadiku application note is §4.11. Source verification was an audit of TOC, available extracts and prior logs, not a line-by-line re-review of all chats.
- Carry forward core distinctions: E=0 in electrostatic conductor versus E=J/sigma with steady DC; div J=0 does not imply J=0; curl-free fields need topology conditions for global conservativity; D and E differ with polarization. No new independent solutions or simulator runs/measurements verified. Two compact electrostatic lab checkpoints planned: plate/trace C–field–energy extraction (including dielectric/gap/edge and mesh comparison); grounded/floating shield/induction comparison. Use Maxwell Electrostatic/Q3D where appropriate; no FEMM or MATLAB required.
- EM-03 plan retains all 18 approved codes. Six study blocks: (1) 3.1–3.5 magnetic sources, Biot–Savart, Ampere, H/B/flux and static Maxwell equations; (2) 3.6–3.7 permeability and scalar/vector potentials (including assumptions, topology, and gauge; §7.8 derivations); (3) 3.8–3.10 Lorentz force, torque, dipoles; (4) 3.11–3.13 microscopic magnetization, material classification, B–H/hysteresis/saturation and magnetic boundaries; (5) 3.14–3.17 reluctance, self/mutual/partial inductance, energy/co-energy, air gap/leakage; (6) 3.18 Maxwell stress tensor and cumulative assessment. Hall-effect application and levitation can be briefly tied to force/sensors; specialist SQUID/polywell and lightning topics optional/deferred.
- Reuse the learner's E42/21/20 N87 and synchronous-generator work as contexts rather than blindly repeating all MAG-05 simulations; consult actual artifacts before transfer of verified results. Prioritize field/return-current geometry, field-to-circuit extraction, force calculation and magnetic sensors; frequency-dependent losses, Faraday and waves are later-module topics. Integration checkpoints: analytically calibrated loop/straight conductor, air-gap inductance vs energy and force, and one PCB send/return loop or generator/Hall sensor field case. Real simulations not performed by this audit.
- Proposed pacing only: roughly 7–11 h active study and 2–4 h additional initial applied work if tools/models are ready; recalibrate after first two lessons using actual focused time, not assumed elapsed time. Next theory EM-03.1, with diagnostic gaps carried as open tasks rather than blocked progression. Keep per-lesson state/log updates.

## 2026-12-27 — EM-03.1 Magnetic Field Origin taught
- Sadiku 7th ed. §7.1 pp. 297–298 consulted directly. Magnetic fields of moving charge, steady volume/line currents, neutral current-carrying conductors and conventional current versus electron drift; reference-frame distinction (an individual moving charge generally has a time-varying spatial field at a fixed observer, whereas a steady current distribution gives magnetostatic fields).
- Microscopic magnetic moments (electron spin and orbital contributions, spin not literal classical rotation), domains and macroscopic permanent magnetization without external conduction current. Previewed H and B (A/m, T), B=mu0(H+M) in SI and B=mu H in linear isotropic media; free-current curl H and divergence B in magnetostatics. Magnetic field lines are illustrative, not material trajectories; B flux has zero net through a closed surface.
- Long straight wire analytical preview from magnetostatic Ampere integral and cylindrical symmetry, H=I/(2 pi r), B=mu0 I/(2 pi r) in air; 5 A at 5 mm gives 200 microT. Interactive signed current/distance and right-hand circulation calculator, ideal infinite wire only. Opposing send/return currents add fields between wires and partially cancel outside; DC field geometry preview, not a high-frequency return-current or EMI analysis.
- Notebook notes, five conceptual checks and PR-031 assigned; no answers or new external numerical solver/measurements verified. User explicitly elects to complete EM-01/02 gaps and electrostatic APPs in another chat; keep prior tasks open until that chat supplies actual evidence, do not block EM-03. Next EM-03.2 — Biot–Savart's Law (Sadiku §7.2).

## 2026-12-27 — EM-03.1 revisited in standardized lesson format
- User explicitly requested consistent lesson header, source, current module progress, lesson goals, numbered physical content, derivation, engineering connection, notebook notes, and interactive multiple-choice quiz with final score and option-specific corrective feedback (as in EM-02 diagnostic). Update TEACHING_PROTOCOL.md to preserve this across chats.
- Re-presented EM-03.1 (one unique lesson, 1/18, not an extra lesson): stationary/moving charge and reference frame, neutral current-carrying copper, magnetostatic conditions, microscopic magnetic moments/domains, H/B/M, static Maxwell equations; derived infinite-line formula from Ampere's law and symmetry, illustrative variable current/distance and loop-return geometry. No external simulator run or measurement. PR-031 retained; six-question interactive check assigned, no EM-03 response verified.
- User's supplied EM-02 diagnostic result screenshot explicitly shows 8/10 correct. Q1 (electric dipole midpoint: V=0, E nonzero) incorrect, Q2 and Q3 correct; second incorrect item not visible, so do not guess it. First diagnostic stage now evidenced; written derivations, engineering stage, and electrostatic APPs remain pending. No EM-01 score verified.
- Next theory EM-03.2 — Biot–Savart's Law; user completing previous gaps/apps in a separate chat. Keep the approved numbering and do not restart the module automatically.

## 2026-12-27 — Full repository consistency audit (EM SYNC)
- Enumerated and read all 11 Markdown files on main at pre-audit snapshot de9ab15e33f634efce481c3e88a29f9003f8c323; tree complete. Compared available conversation history, recovered past conversation excerpts, source PDF title/metadata and prior records. Full verbatim prior chat transcript was not available; no claim of reading unavailable messages.
- Found identical dated history duplicated in STATE and SESSION_LOG, producing outdated embedded continuation pointers. All common dated headings matched byte-for-byte after trimming. Consolidated the historical records in SESSION_LOG, retained the unique historical EM-01.1 coverage and exact PR-001 assignment below; current STATE is concise, with one live next lesson. Earlier versions remain in Git history.
- Recovered EM-01.2 and .3 supporting evidence from Dec 19 and 21 prior lesson messages: 1.2 Sadiku §§1.2–1.4 (pp. 4–6), scalar/vector fields, units and Cartesian magnitude/components, time dependence, field magnitude/component plots, E=-grad V and I=integral J·dA preliminary applications. PR-002 assigned (E magnitude/unit vector, H at two points, PCB current density, time-varying E; six-question check; LAB-001 not run). 1.3 Sadiku §§1.4–1.6, §1.8 introductory link (pp. 5–10 plus component preview), unit vectors/normalization, vector operations/decomposition, position/distance, superposition, source/observation displacement and Coulomb/return-path applications. PR-003 assigned (vector operations, P/Q displacement, closed path, field superposition, Coulomb example; KC-003; LAB-002 not run). Exact full numerical questions and learner submissions not recovered; assistant-solved examples do not prove independent mastery.
- EM-01 14/14, EM-02 16/16 plus supplement, EM-03.1 1/18 remains correct; EM-02 diagnostic 8/10 screenshot remains the only evidenced cumulative score; earlier/other unsubmitted checks not verified. Other chat request was to finish electrostatic gaps together and focus on only APP-01/02; no model outputs or measurement evidence retrieved. Formalized local APP IDs without changing EX-01…EX-18 or PRJ-01…06. Earlier 7-day/244 h estimate is historical, not a mandatory deadline.
- Unified fixed presentation order in TEACHING_PROTOCOL, made EM LOAD/SAVE automatic at every lesson boundary, recorded precedence and parallel-chat evidence merging (preserve other edits). Preferred Maxwell/Q3D/LTspice/other relevant tools, no mandatory FEMM/MATLAB; deferred specialist applications do not silently change module scope. All 11 referenced project PDFs accounted for as available locally; supplementary resources optional, exact standard revisions still need verification when applied.
- No new lesson, assessment result, solver run or physical measurement produced by the audit itself. Next EM-03.2.
 
### Preserved unique historical content from prior STATE
#### Actual EM-01.1 coverage
- Field definition; scalar vs vector fields; charge and current origins of EM fields.
- E, D, B, H, J; linear isotropic constitutive relationships; Lorentz force.
- Poynting vector and energy flow intuition.
- Lumped vs distributed models and RLCG per unit length.
- Wavelength, propagation delay, effective permittivity, rise time and signal bandwidth.
- Electrostatic, magnetostatic, quasi-static and full-wave solver selection.
- 125 W buck first-order estimates using `V_L=L di/dt` and `i_C=C dv/dt`.
- Brief preview of Maxwell equations without detailed vector-calculus derivation.

#### Exercise PR-001 — assigned, not yet marked solved
1. 8 nH PCB-loop inductance, current rises 0→12 A in 4 ns; calculate induced voltage and repeat at 2 nH.
2. 400 V switch node, 20 ns transition, 15 pF chassis coupling; calculate displacement/capacitive current.
3. 15 cm PCB line with effective relative permittivity 3.5; compute wavelength, electrical length and delay at 100 MHz and 1 GHz.
4. Two 10 MHz SPI signals, rise times 1 ns and 10 ns; estimate signal bandwidth and explain SI/EMI implications.
5. Explain likely effects of increasing MOSFET gate resistance on dv/dt, di/dt, EMI, overshoot and switching losses.

## 2026-12-27 — EM-03.2 Biot–Savart's Law taught (canonical format)
- Sadiku 7th ed. §7.2, pp. 298–308 consulted directly; distinction of empirical magnetostatic law and later derivation via vector potential in §7.8. Differential line-current field dH=I dl × Rhat/(4pi R²), orientation, sine factor, inverse-square contribution of element versus total field, vector superposition, source/observation geometry. Surface and volume current generalization (K, J). Analytical interactive current-element angle.
- Derived finite centered straight-wire contribution by Cartesian integration, H=I L/(2pi r sqrt(L²+4r²)), infinite limit I/(2pi r); example L=20 mm, r=5 mm, I=5 A yields B≈178.9 microT vs infinite 200 microT. Finite open segment only a contribution from a closed steady-current circuit. 
- Derived circular loop on-axis field from element direction, transverse cancellation and angular integration, Bz=mu0 N I a²/[2(a²+z²)^(3/2)] for closely coincident turns; at center B=mu0 NI/(2a), far along axis 1/z³. Example a=20 mm, N=10, I=2 A gives 628.3 microT at center, 222.1 microT at z=a. Interactive analytical loop model; finite-solenoid connection and PCB loop geometry, distinction from full-wave EMI. No FEA or measurement performed.
- Six-question scored interactive test and PR-032 assigned, no learner response verified. EM-03 progress 2/18 taught; EM-02 earlier APPs and written assessment remain independent pending tasks. Next EM-03.3 — Ampère's Law (Sadiku §§7.3–7.4). 

## 2027-01-01 — EM-03.3 Ampère's Law taught
- Sadiku 7th ed. §§7.3–7.4, printed pp. 309–317 (section boundary verified in project PDF). Magnetostatic integral and differential forms, Stokes equivalence, enclosed signed free current, symmetry requirement for extracting H, zero circulation versus zero local field, comparison to Biot–Savart.
- Derived infinite line H=I/(2πr), uniform DC cylindrical conductor interior H=Ir/(2πa²), exterior H=I/(2πr), limiting behavior and numerical example I=10 A, a=2 mm. Interactive analytical radial field model; infinite current sheet H=K/2 and ideal coaxial return-current cancellation. PCB return path/loop implications, no FEA or measurement claimed.
- Six-question scored interactive check and PR-033 (four independent problems: solid-wire inside/outside H/B, signed enclosed currents, ideal coax, current-sheet fields) assigned; no answers or mastery verified.
- Next EM-03.4 — Magnetic Field Intensity H. EM-03 presented 3/18. Earlier independent APPs and assessments remain pending.

## 2027-01-01 — EM-03.4 Magnetic Field Intensity H taught
- Sadiku 7th ed. §§7.2–7.4 (pp. 298–316), §7.5 intro and §8.5 magnetization (pp. 368–371, conceptual preview); project PDF section/page references checked. Distinguished H, B, M; macroscopic H=B/μ0−M and linear isotropic B=μH, susceptibility; H is not universally independent of material/geometry. Revisited the imaginary Ampère integration path.
- Derived long ideal solenoid H=NI/L and uniformly wound ideal toroid H=NI/(2πr) from circulation and symmetry; MMF NI with units A-turn. Worked example N=200, I=0.5 A, L=100 mm gives H=1000 A/m and air B≈1.257 mT. Interactive analytic toroid model varying turns, current, radius and linear relative permeability; no FEA or measurements. Discussed B-H slope, saturation and converter inductor consequences conceptually; full material treatment deferred.
- Six-question scored interactive knowledge check and PR-034 (four independent problems: solenoid H/B, toroid radial variation, ideal permeability comparison, engineering saturation interpretation) assigned, no verified results. EM-03 lessons presented 4/18. Next EM-03.5 — Magnetic Flux Density B & Magnetic Flux (Sadiku §7.5). Prior assessments and separate electrostatic APP work remain pending verification.

## 2027-01-01 — EM-03.5 Magnetic Flux Density B & Magnetic Flux taught
- Sadiku 7th ed. §7.5, printed pp. 317–319, consulted in project PDF. Flux density B (T = Wb/m²) vs signed surface flux Φ (Wb), oriented normal and dot product, surface integral and uniform planar limit Φ=BS cosθ. Interactive analytical angle/field/area model; example B=0.2 T, S=100 mm² gives 20 μWb at normal incidence and 10 μWb at 60°.
- Derived nonuniform flux through coplanar rectangular loop beside an ideal infinite straight wire, Φ=μ0 I L/(2π) ln(b/a), for chosen normal; I=10 A, L=30 mm, a=5 mm, b=20 mm gives Φ≈83.18 nWb. Gauss law for magnetism integral and differential forms via divergence theorem; zero net closed-surface flux not zero local B; no observed isolated magnetic monopoles.
- Engineering connections: integrate normal air-gap B over one pole surface of synchronous generator, cylindrical area Rg Lstack dθ; flux linkage λ=NΦ when all turns link same flux; fixed-coil Faraday preview. Illustrations analytical/conceptual, no FEA or physical test performed and no actual generator result claimed.
- Six-question scored knowledge check and PR-035 (four independent problems: signed uniform flux, flux linkage, nonuniform rectangular-loop flux, closed-surface flux/Gauss interpretation) assigned; responses unverified. EM-03 presented 5/18; block 1 presented, next block 2. Next EM-03.6 — Magnetic Permeability, Sadiku §§8.5–8.6. Earlier assessments and separate electrostatic APP evidence remain pending.

## 2027-01-01 — EM-03.6 Magnetic Permeability taught
- Sadiku 7th ed. §§8.5–8.6, printed pp. 368–376 verified in project PDF. Physical consequences of B, microscopic moment/domain response, M=χmH under linear isotropic assumption, μr=1+χm, μ=μ0μr, B=μH; material classifications and conductivity distinction.
- Interactive linear B-H model varying H and μr; illustrative comparison H=200 A/m for μr=1,10,100,1000. Introduced secant and differential permeability separately; detailed hysteresis/material treatment deferred to EM-03.11–12.
- Derived ideal gapped-core estimate B=μ0 NI/(lc/μr+g) from Ampère and equal flux/cross section; lc=100 mm, μr=1000, NI=10 A-turn gives 125.66 mT ungapped and 20.94 mT at g=0.5 mm. Assumes linear homogeneous core, no leakage or fringing, fixed current; actual design and energy deferred. No external FEA or measurement.
- Six-question scored quiz and PR-036 (four independent problems: susceptibility/permeability, comparing linear B values, gap effect, interpretation of differential slope) assigned, responses unverified. EM-03 presented 6/18. Next EM-03.7 — Magnetic Scalar & Vector Potentials (Sadiku §§7.7–7.8).

## 2027-01-01 — EM-03.7 Magnetic Scalar & Vector Potentials taught
- Sadiku 7th ed. §§7.7–7.8, printed pp. 320–327 verified in project PDF. H=−∇Vm locally in current-free region; single-valued potential requires suitable topology, wire exterior example Vm=−Iφ/(2π)+C, nonzero linked circulation. Magnetic potential drop example 20 A over 1 mm gives H=20 kA/m, B≈25.13 mT in air.
- B=∇×A from solenoidal B and vector identity, A units Wb/m, component example Az=−0.2x gives By=0.2 T. Interactive analytical Az=−B0x+C model; gauge transformation A'=A+∇f preserves B; Coulomb gauge ∇·A=0. Derived homogeneous-medium vector Poisson ∇²A=−μJ and free-space integral solution to Biot–Savart via curl; Ampère consistency via Stokes, not independent empirical proof.
- Engineering application: Stokes flux Φ=∮A·dl, 2D Az contours as B field lines and variable-permeability curl formulation for magnetostatic FEA. No external solver execution or measurement.
- Six-question scored interactive check and PR-037 (four independent problems: scalar potential gradient, curl components, gauge/linked current topology, Stokes flux from Az difference) assigned; responses unverified. EM-03 presented 7/18, block 2 presented, next block 3. Next EM-03.8 — Lorentz Force (Sadiku §8.2).

## 2027-01-01 — EM-03.8 Lorentz Force taught
- Sadiku 7th ed. §8.2, printed pp. 349–361 verified in project PDF. Point-charge F=q(E+v×B), charge sign and right-hand rule, magnitude |q|vB sinθ, Tesla physical meaning, magnetic power Fm·v=0; derived nonrelativistic circular orbit radius mv/(|q|B) and cyclotron angular frequency, helical motion when parallel speed nonzero.
- Derived volume force dF=(J×B)dV from carrier population and current density, line force dF=I dl×B, straight wire F=IL×B with uniform external B. Interactive analytic wire force model varying I, B, L and angle; example 5 A, 0.2 m, 0.8 T gives 0.8 N. Derived ideal parallel-wire force per length μ0 I1 I2/(2πd), attraction/repulsion; example 10 A each, d=10 mm gives 0.002 N/m.
- Engineering application: axial current and radial air-gap B produce tangential force in machines, illustrative 390 mm active length, 0.8 T and 10 A yields 3.12 N per ideal conductor, not actual generator result; explained electrical energy supply vs point-particle magnetic work. No external FEA or measurement.
- Six-question scored knowledge check and PR-038 (four independent problems: vector particle force, circular trajectory, wire force, parallel-wire forces) assigned; responses unverified. EM-03 presented 8/18. Next EM-03.9 — Magnetic Torque (Sadiku §8.3).

## 2027-01-02 — EM-03.9 Magnetic Torque taught
- Sadiku 7th ed. §8.3, printed pp. 361–363 verified in project PDF. Torque r×F, force couple with zero net force but nonzero torque; derived planar N-turn loop torque NISB sinθ from Lorentz forces and projected moment arms in uniform external B. Dipole moment m=NIS n and τ=m×B; angle between normal and B. Example N=100, I=2 A, S=0.002 m², B=0.8 T, θ=30° yields τ=0.16 N·m.
- Interactive ideal coil cross-section and normalized torque-angle plot varying N, I, B, θ. Discussed fixed dipole interaction energy U=−m·B, alignment as stable equilibrium, anti-alignment unstable. Brushed commutation, BLDC/PMSM inverter and q-axis torque concept (not a full machine model), mechanical power P=τω example 2 N·m at 1500 rpm yields 314.16 W. No external FEA or measurements.
- Six-question scored knowledge check and PR-039 (three independent problems: loop torque, vector direction, force couple and commutation) assigned; responses unverified. EM-03 presented 9/18. Next EM-03.10 — Magnetic Dipoles (Sadiku §8.4).

## 2027-01-02 — EM-03.10 Magnetic Dipoles taught
- Sadiku 7th ed. §8.4 printed pp. 363–368 verified in private project PDF. Current-loop moment m=NIS n, permanent magnet analogy and atomic orbital/spin moments; derived far-source vector potential via expansion of inverse distance and cancellation of closed-loop zeroth term, then B via spherical curl. Axial and equatorial dipole fields, 1/r³ magnetostatic decay, direction and validity r≫a.
- Interactive ideal dipole field and on-axis exact circular-loop vs dipole relative error models; numerical example 5 A, 2 cm² gives m=0.001 A·m², axial approximation 1.6 µT at 5 cm and 0.2 µT at 10 cm. PCB hot-loop comparison 10 A and 100 vs 10 mm² gives 0.2 vs 0.02 µT at 10 cm on axis in ideal dipole model; not actual converter EMI or compliance. No external FEA or measurement.
- Previous response interrupted after theory; closure delivered in next turn: notebook summary, six-question scored check, PR-040 (coil moment/fields, axial approximation errors, PCB loop reduction). No responses verified. EM-03 presented 10/18, block 3 presented. Next EM-03.11 — Ferromagnetic Materials & Magnetization (Sadiku §§8.5–8.6).

## 2027-01-02 — EM-03.11 Ferromagnetic Materials & Magnetization taught
- Sadiku 7th ed. §§8.5–8.6, printed pp. 368–375 verified in project PDF. Magnetization as net magnetic moment per unit volume; exchange interaction, domains/domain-wall motion and moment rotation, ferrimagnetic/antiferromagnetic distinction and Curie temperature. Interactive two-direction domain population illustration M=Ms(2f−1), not a dynamical or hysteretic material model.
- Derived bound volume/surface currents Jb=curl M and Kb=M×n via integrated dipole vector potential, then B=μ0(H+M) from total current and definition of H. Linear isotropic M=χmH and μr=1+χm; local H can depend on geometry and material. Ideal closed toroid example N=100, I=0.1 A, lm=0.1 m, assumed μr=1000 gives H=100 A/m, M=99900 A/m, B=0.125664 T. Surface current illustration clockwise viewed from page corresponds to moments into page (central dots should be crosses).
- Applications: qualitative power ferrite, laminated electrical steel and powder-core selection for converter/machine; real B-H, bias, loss and temperature data required. No specific material datasheet, FEA or measurement claimed.
- Six-question interactive check and PR-041 (moment density, toroid H/M/B, uniformly magnetized cylinder bound currents, material selection) assigned; results unverified. EM-03 presented 11/18, next EM-03.12 — B-H Curves, Hysteresis & Saturation (Sadiku §8.6).

## 2027-01-02 — EM-03.12 B-H Curves, Hysteresis & Saturation taught
- Sadiku 7th ed. §8.6 pp. 373–375 checked in project PDF. Initial magnetization curve, domain response, saturation M→Ms with B still increasing at asymptotic slope μ0; secant B/H versus differential dB/dH and small-signal implications. Interactive reversible tanh saturation and parameterized closed-loop illustrations (not measured material curves). Remanent B, normal coercive H, distinction from intrinsic coercivity; corrected textbook p. 374 wording: low coercivity is magnetically soft, not hard.
- Derived cycle energy density ∮H dB via ideal closed-core terminal voltage, current and volume; P=f Vc ∮H dB for repeated identical loops. Example 20 J/m³, 4 cm³, 50 kHz gives 4 W. Interactive numerical loop area model with fixed loop shape versus frequency, not dynamic core-loss prediction.
- After interrupted previous response, finished engineering example: derived ideal ungapped uniform-core differential inductance N²Ac/lm·dB/dH and constant-voltage current ramp di/dt=v/Ldiff. Two-region illustrative interactive current ramp with 100 µH before saturation, variable post-saturation L, initial 2 A; 100 to 20 µH raises slope fivefold. Distinguished Isat vs RMS thermal rating; no real converter, FEA, measurement or material datasheet result claimed.
- Six-question scored check and PR-042 (secant/differential B-H calculation, hysteresis power, saturation current slope, motor stator vs magnet selection) assigned; responses unverified. EM-03 presented 12/18. Next EM-03.13 — Magnetic Boundary Conditions (Sadiku §8.7).

## 2027-01-02 — EM-03.13 Magnetic Boundary Conditions taught
- Sadiku 7th ed. §8.7 pp. 376–380 consulted in project PDF. Normal/tangential projection, Gauss pillbox derivation B1n=B2n, Ampère infinitesimal loop derivation n×(H2−H1)=Kf (n from 1 to 2), distinction free and bound currents. Ht continuous if Kf=0; linear isotropic implications for Hn and Bt; derived tanθ2=(μ2/μ1)tanθ1, angles from normal, not wave refraction.
- Interactive local linear boundary model with B1=50 mT, permeability ratio and angle controls; direction arrows not magnitude-scaled. Worked z=0 example μ1=2μ0, μ2=10μ0, H1=(3,0,4) A/m gives H2=(3,0,0.8) A/m, B1=μ0(6,0,8), B2=μ0(30,0,8). Normal B≈10.05 µT. Example ideal perpendicular core-air interface B=0.1 T, μr=1000 gives Hcore≈79.58, Hair≈79577.47 A/m; links to generator gap and magnetic shielding (qualitative, no generator simulation or measurement). No FEA run.
- Six-question scored check and PR-043 (planar and inclined boundary vector calculations, air gap H, shield saturation interpretation) assigned; responses unverified. EM-03 presented 13/18, block 4 presented. Next EM-03.14 — Magnetic Circuits (Sadiku §8.8).

## 2027-01-02 — EM-03.14 Magnetic Circuits taught
- Corrected previous lesson's source mapping: Sadiku 7th ed. §8.10, printed pp. 392–394, not §8.8. Derived MMF NI, reluctance l/(μA), flux Φ=NI/ℛ from Ampère's law, material relation, and flux integral for uniform cross-section; permeance, electric/magnetic circuit analogy and distinction from resistive dissipation. Series and parallel circuits from flux conservation and MMF drops; linear assumptions.
- Derived ideal equal-area gapped-core B=μ0NI/(lc/μr+g). Interactive analytical model varying NI, gap and μr; N=100, I=0.2 A, lc=100 mm, A=100 mm², μr=1000, g=0.5 mm gives ℛc=795775 A/Wb, ℛg=3978874 A/Wb, Φ=4.189 µWb, B=41.89 mT, compared with 251.33 mT ungapped. Nonlinear B-H solution via sum of H(B)l. Leakage/fringing/saturation excluded from linear example.
- Generator engineering connection: illustrative 0.8 T and 5 mm gap requires 3183 At per gap or 6366 At for two identical gaps; not actual measured/simulated generator data. No external FEA or measurement.
- Six-question scored knowledge check and PR-044 (closed core, air gap, parallel branches, nonlinear B-H) assigned; responses unverified. EM-03 presented 14/18, active block 5. Next EM-03.15 — Self & Mutual Inductance (Sadiku §8.8).

## 2027-01-02 — EM-03.15 Self & Mutual Inductance taught
- Sadiku 7th ed. §8.8 pp. 381–384 checked in project PDF; Paul Inductance: Loop and Partial §5.1–5.2 source map. Flux linkage sum over turns and uniform NΦ approximation; linear L=λ/I, derived L=μN²A/l=N²/ℛ from Ampère and constitutive relation. Explained Faraday/Lenz and passive terminal voltage v=dλ/dt=Ldi/dt, nonlinear differential versus secant inductance. Faraday treated as preview of EM-04.1, not independent derivation.
- Interactive constant-voltage ideal current ramp varying L and v. Mutual flux notation, M21=N2Φ21/I1, reciprocal M12=M21, common-path ideal M=N1N2/ℛ, k=|M|/sqrt(L1L2), dot convention and coupled inductance matrix. Interactive linear k/L2/di1dt open-secondary voltage model; field drawing schematic, not a solver.
- Introduced internal/external and partial inductances, loop L=Lp1+Lp2−2Mp for same referenced direction and opposite physical currents; close return reduces loop L in comparable geometry. Buck example 10 A change over 20 ns and 20 nH yields 10 V inductive contribution, not measured or simulated switching peak. Q3D/LTspice link planned, no solver or measurement executed.
- Six-question scored assessment and PR-045 (self L, gap comparison, mutual coupling, PCB loop inductance) assigned; responses unverified. EM-03 presented 15/18, next EM-03.16 — Magnetic Energy & Co-energy (Sadiku §8.9).

## 2027-01-02 — EM-03.16 Magnetic Energy & Co-energy taught
- Sadiku 7th ed. §8.9 pp. 384–391 checked in project PDF; co-energy and electromechanical derivatives explicitly derived as extension, not attributed to textbook chapter. Derived fixed-geometry lossless reversible W=∫i dλ from terminal power and v=dλ/dt; linear W=LI²/2; uniform-core w=∫H dB and linear w=B·H/2=B²/(2μ), integrated over field volume.
- Energy distribution in ideal equal-area gapped core: wg/wc=μr at same B, Wg/Wc=μr g/lc; interactive current/gap/permeability model, clarified adding gap at fixed current decreases total W in linear model while allowing higher energy at saturation-limited B. Reversible co-energy W'=∫λ di=iλ−W; interactive λ-i piecewise-linear saturation model (4 mH before 1 A, 1 mH afterwards) and linear case; hysteresis distinction.
- Electromechanical balance i dλ=dW+F dx, F=−∂W/∂x|λ=∂W'/∂x|i; linear F=i²/2·dL/dx; ideal single uniform gap attraction |F|=B²A/(2μ0) (0.5 T, 100 mm² → 9.95 N). Torque ∂W'/∂θ|i and single-winding linear expression, not general PM machine torque. Buck illustrative 50 µH, 9 A → 2.025 mJ stored. No external FEA or measurement; field-energy comparison planned.
- Six-question scored check and PR-046 (stored energy, gap energy, nonlinear energy/co-energy, actuator force) assigned; responses unverified. EM-03 presented 16/18. Next EM-03.17 — Air Gap & Leakage Flux (Sadiku §§8.7, 8.10; applied extension).

## Future entries
Record dated course section, exact concepts/derivations/problems actually completed, tool/models/results, any unresolved questions and precise continuation point.
