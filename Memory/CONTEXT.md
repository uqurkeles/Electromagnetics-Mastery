# Conversation Handoff Context

This repository is the durable course record. Treat the latest user message and verified evidence as inputs when reconciling it, not as a reason to ignore existing standards.

## Automatic EM LOAD — every lesson, including "devam"
1. Fetch current `Memory/STATE.md` first; its explicit Next line is the sole live pointer. Historical next lines in `SESSION_LOG.md` are dated history, never instructions to restart.
2. On a new chat read README, `CURRICULUM.md`, `TEACHING_PROTOCOL.md`, `OPEN_QUESTIONS.md`, `DECISIONS.md`, and `REFERENCES.md` (relevant sections) after STATE. Read the latest relevant `SESSION_LOG.md` entries for the immediate previous lesson/checkpoint. On later turns recheck live STATE and relevant sections, using scoped reads/search when available; don't load the entire growing historical log every lesson. Consult `EXPERIMENTS.md` and `PROJECTS.md` for applications.
3. Compare latest user message, assessment results and separate-chat progress. Maintain approved numbering; no silent change of presentation order. Apply the canonical eight-part lesson standard exactly. No repeated request for permission to open the next lesson.
4. Teach/review only the requested or live next lesson; unique lessons count once. Keep practical/assessment tasks separate, preserve current user-selected parallel workflow.

## Automatic EM SAVE — every lesson
Fetch fresh file versions before updates to avoid overwriting another chat. Update compact STATE with latest unique lesson, verified assessment/practice status and exact next lesson; append dated evidence to SESSION_LOG. Update OPEN_QUESTIONS/EXPERIMENTS/DECISIONS only when their state changes. Do not duplicate historical entries in STATE. Record commit/result, report failed save honestly. No need for user to issue EM SAVE manually.

## APP track (separate from next theory)
- On a request for an APP (e.g., `EM-03-APP-01 ile başlayalım`), load EXPERIMENTS, identify the exact local case, ask for existing model/evidence only if necessary, and continue that APP rather than restarting theory. Retain the live theory pointer even when the learner works on an earlier APP.
- The learner wants short, practical, visually explanatory exercises, primarily in Maxwell, with independently performed analytical and simulation work. Follow the defined cases and geometry; reuse models and do not silently expand scope. Ask for verified outputs before claiming completed results. Track the specific active case and remaining steps when evidence arrives, preserving independent progress from other chats.

## EM STATUS
Report live theory progress, exact next lesson, separately evidenced checks, apps and unverified gaps. Distinguish taught, attempted, scored, externally simulated, physically measured and demonstrated mastery.

## EM SYNC
Enumerate repo contents, inspect files and available conversation evidence, reconcile discrepancies while preserving IDs and historical records. Do not infer unavailable prior messages or results; mark uncertainty. Make current-state vs history distinction explicit.

## Repository scope
Independently authored learning notes, reference indexes, simulation code and approved shareable artifacts only. No copyrighted textbooks, confidential data or fabricated results.

## New chat prompt
`EM LOAD — https://github.com/uqurkeles/Electromagnetics-Mastery . GitHub'daki güncel STATE, CONTEXT, CURRICULUM, TEACHING_PROTOCOL, OPEN_QUESTIONS, DECISIONS, ilgili REFERENCES ve son ilgili SESSION_LOG kayıtlarını oku. Mevcut ders sırasını, standart Türkçe anlatımı, fiziksel açıklamaları, formül türetimlerini, DEFTERİNE GEÇİR notlarını, interaktif testi ve PR alıştırmalarını koru. Tam geçmişi her seferinde yükleme. STATE'deki tam sıradaki teori dersinden devam et ve her ders sonunda GitHub'a kaydet. APP istediğimde EXPERIMENTS.md'deki ilgili case'e göre ilerle, teori konumunu değiştirme. Önceki dersleri yeniden başlatma; doğrulanmamış sonuçları tamamlanmış sayma.`
