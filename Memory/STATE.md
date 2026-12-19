# Current Learning State

- Checked: **2026-12-19**
- Course: **Electromagnetics Mastery**
- Curriculum: **v1.0, EM-01…EM-16**. Course map in `CURRICULUM.md`.
- Primary theory textbook: **Sadiku, Elements of Electromagnetics, 7th ed.**
- **EM-01.1 — Introduction to Electromagnetics: explanation delivered in ChatGPT conversation on 2026-12-19.**
- Distinguish **taught** from **mastered**: EM-01.1 taught, independent exercise solutions not submitted, notebook transcription not confirmed, knowledge check not verified.
- Module completion: **0 / 16**; within EM-01, first of the planned 14 sublessons has been presented.
- Next lesson: **EM-01.2 — Scalars, Vectors & Fields**; Sadiku Chapter 1 sections 1.2–1.3, roughly pp. 4–5. Verify the exact text/sections before teaching.
- Outstanding practice: **PR-001, questions 1–5** (detailed below).
- No FEA, FDTD, HFSS, PCB, EMC simulation, or laboratory measurement was executed **for this course** during EM-01.1; examples and interactive illustrations were analytical/conceptual.

## Actual EM-01.1 coverage
- Field definition; scalar vs vector fields; charge and current origins of EM fields.
- E, D, B, H, J; linear isotropic constitutive relationships; Lorentz force.
- Poynting vector and energy flow intuition.
- Lumped vs distributed models and RLCG per unit length.
- Wavelength, propagation delay, effective permittivity, rise time and signal bandwidth.
- Electrostatic, magnetostatic, quasi-static and full-wave solver selection.
- 125 W buck first-order estimates using `V_L=L di/dt` and `i_C=C dv/dt`.
- Brief preview of Maxwell equations without detailed vector-calculus derivation.

## Exercise PR-001 — assigned, not yet marked solved
1. 8 nH PCB-loop inductance, current rises 0→12 A in 4 ns; calculate induced voltage and repeat at 2 nH.
2. 400 V switch node, 20 ns transition, 15 pF chassis coupling; calculate displacement/capacitive current.
3. 15 cm PCB line with effective relative permittivity 3.5; compute wavelength, electrical length and delay at 100 MHz and 1 GHz.
4. Two 10 MHz SPI signals, rise times 1 ns and 10 ns; estimate signal bandwidth and explain SI/EMI implications.
5. Explain likely effects of increasing MOSFET gate resistance on dv/dt, di/dt, EMI, overshoot and switching losses.

## Notebook and practical teaching preference
The learner **does not want to hand-copy entire lessons**. Clearly mark: Learn/read, Notebook, Independent practice, Simulation, Laboratory, Critical design note. End each lesson with a compact notebook-ready set of formulas, assumptions, diagrams and key rules (normally ~1–2 pages), then selected independent exercises. Never claim these notes or exercises were actually completed until confirmed.

## Prioritized applications
PCB stack-up, return current/split planes, vias and transitions; SI/PI; 125 W buck; CM/DM EMI and LISN; EMC test setups and standards; magnetic sensors and generators.

## Working constraints
- Use relevant source PDFs as references without committing copyrighted books to GitHub.
- Verify editions, standards scope, test setup and limitations when first applied.
- Track planned projects separately from measured or simulated results.
- Real high-voltage and immunity tests only with appropriate laboratory equipment/safety arrangements.

## Immediate continuation
1. Start EM-01.2 at the agreed teaching depth and notation protocol.
2. PR-001 is still pending; optionally review when the learner submits answers without blocking progress.
3. Append accurate evidence-backed checkpoint entries and update this state after meaningful teaching/practice.
