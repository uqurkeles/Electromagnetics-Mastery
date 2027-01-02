# Electromagnetics Mastery

**From Maxwell's equations to PCB layout, electromagnetic simulation, signal and power integrity, power converters and verified EMC engineering.**

This is a structured **learning and experiment repository**, not a claim that the curriculum or hardware qualification has been completed.

## Start here

| File | Purpose |
| --- | --- |
| [CURRICULUM.md](CURRICULUM.md) | Agreed 16-module syllabus, exact EM-01…EM-16 codes, experiments and six capstone umbrellas |
| [TEACHING_PROTOCOL.md](TEACHING_PROTOCOL.md) | Canonical eight-part lesson presentation and per-lesson save rule |
| [REFERENCES.md](REFERENCES.md) | Textbooks, standards, vendor references and simulation tool map |
| [EXPERIMENTS.md](EXPERIMENTS.md) | 18 main experiments; EM-02 and EM-03 foundation APP case specifications |
| [PROJECTS.md](PROJECTS.md) | Six integrated project plans and cross-links to existing hardware |
| [Memory/STATE.md](Memory/STATE.md) | Verified current position and next lesson |
| [Memory/CONTEXT.md](Memory/CONTEXT.md) | Commands EM LOAD / EM SAVE / EM STATUS / EM SYNC |
| [Memory/SESSION_LOG.md](Memory/SESSION_LOG.md) | Evidence-based dated checkpoints |
| [Memory/OPEN_QUESTIONS.md](Memory/OPEN_QUESTIONS.md) | Unresolved technical questions and access dependencies |
| [Memory/DECISIONS.md](Memory/DECISIONS.md) | Stable course and design decisions |

## Structure

1. **EM-01–04:** Electromagnetic mathematics and fields (Sadiku chapters 1–13).
2. **EM-05:** Numerical EM and field-solver verification (Sadiku chapter 14).
3. **EM-06–08:** PCB geometries, reference planes/vias, high-speed SI and PDN/PI.
4. **EM-09–10:** Converter parasitics, high-voltage insulation, magnetics and sensors.
5. **EM-11–13:** RF/microwave, conducted and radiated EMI, EMC immunity and shielding.
6. **EM-14–15:** Measurement, calibration, pre-compliance and standards.
7. **EM-16:** Six real-world integrated engineering projects.

## Expected engineering evidence

An experiment should record the physical problem, the analytical model, geometry/materials, assumptions, numerical solver/mesh and convergence, parameter sweep, instrument settings and calibration where applicable, actual results and uncertainty, then the engineering design decision. Label anything not yet run as **planned**.

## Getting started

Start with `Memory/STATE.md` (sole live continuation point), `Memory/CONTEXT.md` (new-chat commands), `CURRICULUM.md` (approved numbering), and `TEACHING_PROTOCOL.md` (fixed lesson format). Read the latest relevant `Memory/SESSION_LOG.md` entries for dated evidence, not the entire growing log at each turn. For application work, open `EXPERIMENTS.md` and the relevant project scope. Follow automatic EM LOAD/SAVE in `Memory/CONTEXT.md` before/after every lesson, including “devam”. Historical next lines do not override current STATE. Do not restart unless requested. Log teaching, scored assessments, independently solved problems and actual simulations/measurements separately.

## Source and IP policy

Do not upload copyrighted textbook PDFs or restricted standards, personal credentials, proprietary schematics, or employer-confidential data. Use bibliographic references, authorized links and independently produced analyses. Simulation and pre-compliance do not constitute formal EMC certification.
