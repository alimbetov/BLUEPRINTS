# Bank-first decision and simulator compatibility

Status: BANK_BUILD; simulator implementation deferred until pilot-bank admission.
Canonical authoring repository: BLUEPRINTS, education/bank. No Unreal dependency.
Source reference: ckad-dojo commit 0d530d3345da79c08a53032566e89e25bf1b5bc1, simulator/{bank,engine,generation,learning,mastery,localization,study,reserve,timing,app}.py. Do not modify ckad-dojo.

## Data boundary
JSON files are source of truth; SQLite later stores versioned attempt snapshots and progress, not the authoring bank.
Stable item IDs; stable family IDs for parameter variants; locale-independent answer identity; separate track, grade, CEFR, skill and difficulty. Version each changed question and bank release; store content hash, source commit, review status and family in released manifest. Draft items are not qualified exam material.
Math prompts and explanations in kk/ru/en. English/SAT RW stimuli and options stay English, explanations/instructions localized. Numeric scoring must parse decimal comma, dot and exact fractions without float-rounding errors; reject invalid inputs, units unless specified and arbitrary code. Do not execute student expressions.
Option IDs must remain stable if display order changes; seed v1 uses indices, migrate to explicit option IDs before simulator admission.
Use separate student projection and answer-key store, server-only scoring. Independent reserve kept out of public bank and split by family, not by IDs alone.

## Build gates
B1 taxonomy: Kazakhstan curriculum learning objectives and prerequisites, SAT domains/skills, CEFR skill descriptors; grade and CEFR are independent. B2 migrate existing SAT pilot with exact provenance and semantic deduplication. B3 first pilot grades 6 and 9; include varied reasoning, error-specific feedback and independently authored transfer tasks. B4 structural audit plus independent mathematical, language and teacher review. B5 versioned release, family-disjoint study and private reserve, coverage report. Then SIM-R0 adapter and tests; no fixed Java 50-question/120-minute thresholds for children.
Initial pilot planning: 120 math tasks per priority grade, 120 SAT Math foundation tasks, 80 SAT RW, 120 general English A1–B2 tasks; 560 total target, not a verified count or admission threshold. Revisit after taxonomy.
For children use 5–15 questions per practice block, untimed by default, optional age-appropriate timed mode; no public ranking. Separate local profiles and attempts, no child PII in Git. Parent/teacher reports distinguish unassessed, assisted, incorrect, correct and independently confirmed skills. Do not claim CEFR or SAT official scores from local quiz percentages.

## Current inventory
90 draft canonical tasks (50 seed plus 40 numerical variants across eight families). 50 staged source records from SAT, not counted as canonical or unique. No student-facing runtime yet.
