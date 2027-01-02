# Decision Log

## 2026-12-19 — Repository setup
- Use `uqurkeles/Electromagnetics-Mastery` as portable external course memory.
- Keep Markdown, stable section numbering, source references and independent project artifacts.
- Do not commit copyrighted textbook PDFs or confidential project material.

## 2026-12-19 — Curriculum migration
- Transcribe the approved **16-module EM-01…EM-16** curriculum from the current electromagnetics conversation.
- Sadiku 7th edition is the primary theory spine; Ott, Paul, Bogatin, Johnson, Pozar, Williams and others are selected complementary references, not nine compulsory cover-to-cover reads.
- All six integrated projects and the 18-item experiment wishlist are **planned** until supported by artifacts.
- Continue in Turkish with physics → derivation → numerical example → simulation → measurement → applicability of standards → design recommendation.
- Keep actual lesson-completion evidence separate from course planning.
- Safety: simulated 400 V half-bridge, and physical high-voltage/immunity tests only in appropriately equipped facilities.

## 2026-12-19 — Portable learning continuity
- GitHub repository files are the durable cross-chat checkpoint. At new chat: **EM LOAD**; at meaningful checkpoints: **EM SAVE**.
- Avoid duplicate curricula and unnecessary per-lesson files; maintain the existing `Memory/` state/log/context documents.
- **EM-01.1 was presented** in ChatGPT, but notebook transcription, PR-001 solutions and assessment success have **not** been verified.
- In every lesson clearly distinguish **read/learn**, **copy into notebook**, **practice**, **simulation**, **laboratory**, and **critical design guidance**.
- Record every real progress change with an evidence-backed state update, not an assumption.

## 2026-12-27 — EM-01/02 closeout and EM-03 pacing
- Preserve the agreed lesson IDs and all historical log entries. Supplement identified conceptual gaps without falsely claiming mastery or adding duplicate lesson numbers.
- Consolidate remaining practical/assessment work; progress to EM-03 rather than reassigning all prior exercises. Verify external MAG-05 artifacts before crediting their results here.
- Teach EM-03 in six coherent blocks; reuse previous N87, generator and PCB contexts, focus on field theory and derivations instead of repeating magnetic-component design lessons. Estimated times are provisional and based on active focused study only.

## 2026-12-27 — Canonical workflow and repo consistency
- The fixed visible sequence in TEACHING_PROTOCOL is mandatory every lesson; automatic EM LOAD and EM SAVE even for "devam". User need not repeat the agreed teaching format.
- STATE is the only live continuation point; SESSION_LOG stores historical detail. Preserve history, never duplicate dated records into STATE. Merge separate-chat evidence against fresh file versions.
- User chose to finish earlier gaps in a separate chat, focusing on EM-02-APP-01 and EM-02-APP-02. These are local IDs, not additions to 18 EX items/six project umbrellas. No extra electrostatic apps required before continuing theory; no completion without evidence.
- Preserve source scope and approved 16 modules. Use Maxwell/Q3D, LTspice and other relevant preferred tools; no required FEMM/MATLAB. Direct code-based visuals rather than external images unless requested.
- Original 7-day/244 h schedule is an illustrative historical estimate, not a deadline. Adapt to actual study pace and prior knowledge. No unverified mastery claims.

## 2027-01-02 — Magnetostatics APP handoff and efficient continuation
- User requested EM-03 APP cases after starting EM-04.1. Preserve the three compact working cases from the conversation (APP-01 current/return fields; APP-02 core/gap/B-H/inductance; APP-03 force/co-energy/stress using APP-02 model), with optional sensor, coupled coils and generator reuse. Estimate 3–5 hours focused work only. Save detailed proposed setup/acceptance under EXPERIMENTS; no case declared executed by this planning update. Additional baseline dimensions and convergence goals are proposed instructional defaults, not user hardware or results.
- Preserve two separate tracks: ongoing theory and prior module practical/assessment remediation. User may continue EM-04 or request an APP by explicit ID; don't make repeated assessments or APP completion a prerequisite unless user requests it. Never mark a diagnostic scored without actual evidence.
- Learner wants efficient, physically explanatory guidance that improves independent engineering and Maxwell skills. Use one/two reusable models and meaningful output plots/tables instead of unnecessarily expanding project scope or producing long reports.
- New-chat continuity: read compact current STATE, canonical protocol and relevant recent history, not every historical entry repeatedly. Keep historical logs intact and use scoped reads. The repo is the external continuity record; project PDFs stay private. Preserve approved lesson counts and IDs, and separate assumptions, analytic targets, actual solver results and physical measurement.
