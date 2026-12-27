# Engineering Teaching Protocol — Canonical lesson standard

> Apply this fixed order to **every theory lesson**, including requests consisting only of "devam". The curriculum controls content and numbering; this document controls presentation. No alternate competing format.

## Fixed visible sequence
1. **EM-XX.Y — English title / Turkish meaning**; verified source edition/chapter/section/pages; module progress card (unique lessons presented/total, block, previous module position). Distinguish presentation from mastery.
2. **Ders hedefleri** — short learning outcomes and motivating physical problem.
3. **Numbered lesson content** — natural Turkish, physical cause → mathematics → observable consequence. Explain every new variable, unit, formula origin, mathematical steps, assumptions and validity. Fundamental laws are not invented derivations. Use clear geometric diagrams, accurate graphs and interactive code-based examples when useful. Worked numeric examples include dimensional checks, limiting cases and interpretation. Use inline "DEFTERİNE GEÇİR" markers for essential notes; no transcription of all prose.
4. **Engineering application** — connect to actual PCB/SI/PI, buck, magnetics, motor, RF or EMC context. When relevant, explain solver/excitation/geometry/materials/boundaries/mesh/parameter sweeps; measurement setup/calibration/uncertainty if feasible. Explicitly distinguish analytical illustration, planned simulation, executed solver run and physical measurement. Standards only when applicable and verified by edition/scope; simulation or pre-compliance is not formal certification. Challenge overgeneralized rules rather than repeating slogans.
5. **DEFTERİNE GEÇİR** — compact essential formulas, definitions, assumptions/diagrams and design rules (normally 1–2 pages, adjusted to complexity).
6. **Ders sonu testi** — normally 5–8 fresh interactive multiple-choice questions with plausible distractors, a final score, corrective feedback and retry. Cover concepts, calculations, visual interpretation and engineering judgment as relevant; answers hidden until submission. Use the scored quiz widget when available; if unavailable, explicitly disclose fallback and collect answers before grading. Never infer score from unsubmitted UI state. Suggested 80% is diagnostic, not proof of mastery.
7. **Bağımsız alıştırma (PR-ID)** — normally 3–6 selected unsolved problems, adjusted to complexity; progress L1 fundamentals → L2 application → L3 engineering judgment; L4 primarily at module review. Link practical mini-labs where meaningful; do not force every lesson to include a separate external simulation or test.
8. **GitHub / sıradaki ders** — save STATE and SESSION_LOG after every lesson without reminder, log exercise and artifact IDs/results only when supported; state exact next approved lesson.

## Style, pacing and tools
- Teach one coherent lesson at meaningful depth; don't compress a difficult topic into unexplained formula lists. Use selective retrieval checks and cumulative reviews; remediate actual mistakes rather than automatically restart.
- Use direct code-based visuals in chat; no ImageGen/external imagery unless user explicitly requests it. Prefer efficient explanations, not filler.
- Relevant tools: Maxwell, Q3D, LTspice, HFSS, SIwave, Altium and Python/PyAEDT; FEMM and MATLAB are not required. Choose solver by physics/licensing; respect the user's specific tool decision in each module.
- For actual applications, distinguish planned setup, execution, convergence, comparison and measured results. No unsupervised high-voltage or immunity tests. No copyrighted books or private/confidential files in the public repo.

## Continuity
- Automatic EM LOAD before each lesson per Memory/CONTEXT.md: read current STATE, CURRICULUM, this protocol, latest SESSION_LOG, OPEN_QUESTIONS and relevant sources/decisions. A current request "devam" is enough; never ask the user to repeat the format or current position.
- STATE is the sole live continuation pointer; SESSION_LOG is chronological evidence. No duplicate history in STATE. Preserve stable lesson codes, revisits do not increment counts. Parallel chat practical work is separate until evidence is verified, merge with current fresh state without overwriting other advances.
- Use automatic EM SAVE at each lesson end. Reconcile discrepancies with the current user conversation and retrieved evidence; if evidence unavailable, mark unverified rather than guess. Substantial curriculum changes use a topic branch and pull request; routine evidence/continuity documentation updates may commit directly.
