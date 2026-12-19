# Engineering Teaching Protocol

## Open each complete lesson with
1. Exact curriculum module/lesson code, title, source chapters/sections and planned coverage.
2. Why it matters for hardware engineering and the motivating real physical problem.
3. The physical mechanism, with geometric intuition and diagrams where helpful.
4. Derivation from basic laws; introduce each variable, unit, assumption and validity range.
5. Worked numerical examples with dimensional checks, limiting cases and engineering interpretation.
6. PCB/SI/PI, power-converter, RF, magnetic device or EMC connection appropriate to the topic.
7. Relevant simulation workflow: model geometry, ports/excitations, materials, boundaries, meshing, convergence, plots, parameter sweeps.
8. Measurement/test setup: instrument settings, calibration, uncertainty, comparison to simulation when feasible.
9. Standards **only when applicable**; verify revision and clause, distinguish pre-compliance from formal testing.
10. Independent problems, a practical mini-lab and a compact wrap-up with notebook-worthy formulas and the next step.

## Style and pacing
- Explain naturally in Turkish with clear physical cause → mathematical relationship → engineering consequence.
- Do not list unexplained jargon or numeric results. Discuss why they change design decisions.
- Theory first, then practice, with practical examples embedded during theory.
- Do not compress an entire difficult section into unexplained formula summaries; explain at depth and finish one coherent lesson when feasible.
- Use well-labeled schematics for geometry, graphs for quantitative relationships and tables as summaries, not substitutes for prose.
- Clearly separate derivations, assumptions, simplified diagrams, actual simulation results and actual measurements.
- Challenge overgeneralized heuristics, e.g. 'always split AGND/DGND', 'lower switching frequency guarantees low EMI', 'simulation alone proves compliance'.
- Mention what is worthwhile copying into a physical notebook without requiring verbatim transcription.

## Continuity
- At start: read README.md, CURRICULUM.md, this file, Memory/STATE.md, latest Memory/SESSION_LOG.md, Memory/OPEN_QUESTIONS.md and Memory/DECISIONS.md.
- Use the **approved EM-01…EM-16 numbering** from CURRICULUM.md. Preserve the course map when elaborating lessons; add sublesson documents without silent renumbering.
- Do not mark anything studied, simulated, tested, passed or completed without evidence.
- At lesson end: update STATE and append a dated SESSION_LOG entry. Record exercise/model artifact path, open questions, decisions and exact next lesson.
- If memory and source conversation disagree, explicitly identify the discrepancy and correct only with supporting evidence.
- For substantial changes, use a topic branch and pull request. Never commit textbook PDFs or private/confidential PCB files to a public repo.

## Standard lesson artifact outline
```
# EM-XX.Y — Title
Status: planned | in-progress | completed
Sources (edition, chapter/section):
Objectives:
Physical mechanism:
Mathematical derivation:
Worked examples:
Engineering application:
Simulation setup/results (label planned vs executed):
Measurement setup/results (label planned vs executed):
Applicable standards / edition checks:
Independent exercises:
Notebook takeaways:
Open questions:
Next:
```

## Active learning and assessment (2026-12-19)
- Open with objectives and a motivating engineering problem; explain physical intuition before derivation. Use accurate labeled diagrams, quantitative plots and interactive parameter explorations where they materially aid learning. Distinguish conceptual illustrations from computed or measured results.
- End each coherent lesson with compact notebook-ready notes (normally 1–2 pages), 5–8 multiple-choice questions and 3–6 independent exercises, adjusted to complexity. Include conceptual, analytical, visual interpretation and engineering judgment questions; use plausible distractors and unambiguous assumptions.
- Hide assessment answers until submission; then explain correct answers and misconceptions. Provide a way to report results in chat; never infer completion from unsubmitted UI state.
- Exercises progress from L1 fundamentals through L2 application and L3 engineering judgment; reserve L4 challenges mainly for module reviews. Do not reveal solutions before the learner attempts them unless requested.
- Use short retrieval checks from earlier lessons and cumulative module reviews. A suggested 80% quiz score is a diagnostic, not proof of mastery; independent problem solving and relevant practical evidence also matter. Revisit misconceptions rather than automatically restarting entire lessons.
- Clearly label read/learn, notebook, practice, simulation, laboratory and critical design notes. Do not require transcription of the entire lesson or force irrelevant simulations or standards.
