# Conversation Handoff Context

This repository is the durable course record. Treat the latest user message and verified evidence as inputs when reconciling it, not as a reason to ignore existing standards.

## Automatic EM LOAD — every lesson, including "devam"
1. Fetch current `Memory/STATE.md` first; its explicit Next line is the sole live pointer. Historical next lines in `SESSION_LOG.md` are dated history, never instructions to restart.
2. Read `CURRICULUM.md`, `TEACHING_PROTOCOL.md`, latest `SESSION_LOG.md`, `OPEN_QUESTIONS.md`, `DECISIONS.md` and `REFERENCES.md` as relevant; consult `EXPERIMENTS.md` and `PROJECTS.md` when doing applications. At a new chat read README as well.
3. Compare latest user message, assessment results and separate-chat progress. Maintain approved numbering; no silent change of presentation order. Apply the canonical eight-part lesson standard exactly. No repeated request for permission to open the next lesson.
4. Teach/review only the requested or live next lesson; unique lessons count once. Keep practical/assessment tasks separate, preserve current user-selected parallel workflow.

## Automatic EM SAVE — every lesson
Fetch fresh file versions before updates to avoid overwriting another chat. Update compact STATE with latest unique lesson, verified assessment/practice status and exact next lesson; append dated evidence to SESSION_LOG. Update OPEN_QUESTIONS/EXPERIMENTS/DECISIONS only when their state changes. Do not duplicate historical entries in STATE. Record commit/result, report failed save honestly. No need for user to issue EM SAVE manually.

## EM STATUS
Report live theory progress, exact next lesson, separately evidenced checks, apps and unverified gaps. Distinguish taught, attempted, scored, externally simulated, physically measured and demonstrated mastery.

## EM SYNC
Enumerate repo contents, inspect files and available conversation evidence, reconcile discrepancies while preserving IDs and historical records. Do not infer unavailable prior messages or results; mark uncertainty. Make current-state vs history distinction explicit.

## Repository scope
Independently authored learning notes, reference indexes, simulation code and approved shareable artifacts only. No copyrighted textbooks, confidential data or fabricated results.

## New chat prompt
`EM LOAD — https://github.com/uqurkeles/Electromagnetics-Mastery . Read current STATE, CURRICULUM, TEACHING_PROTOCOL, latest SESSION_LOG, OPEN_QUESTIONS, DECISIONS and relevant references; continue at exact live next code using fixed lesson format. Save each lesson automatically. Do not restart.`
