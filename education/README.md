# BLUEPRINTS Education — trilingual learning bank

Independent web-oriented education project. No Unreal Engine dependency.

## Tracks / Направления / Бағыттар

| Track | Scope | Seed | Target (planning only) |
|---|---|---:|---:|
| school_math | Kazakhstan grades 1–11 | 178 | 6275 (provisional matrix) |
| sat_math | Four College Board math domains | 8 | 1100 |
| sat_rw | Four College Board reading/writing domains | 8 | 1100 |
| general_english | CEFR A1–C2 | 12 | 2700 |
| Total | | 206 | 11175 (provisional) |

School math grade placement and CEFR tags are provisional pending independent curriculum and language review. Grade is separate from difficulty and CEFR; English and SAT tasks are not assigned a fixed grade. First expansion prioritizes grades 6 and 9 and prerequisite gaps.

## Files

- [School math](bank/school_math.json)
- [Grade 6 and 9 drills](bank/grade6_grade9_drills.json)
- [Staged SAT pilot](imports/sat-pilot-staged.json) — 50 source records, excluded from canonical count
- [Bank-first decision and simulator compatibility](BANK_FIRST.md)
- [SAT Math](bank/sat_math.json)
- [SAT Reading and Writing](bank/sat_rw.json)
- [English](bank/english.json)

## Data contract v1

Each item has unique id, track, grade (1–11 or null), skill, difficulty (1–5), format, prompt, answer, explanation and status. English additionally has cefr. MCQ has four ordered options and zero-based answer_index; numeric accepts equivalent rational/decimal values, without units unless requested separately. A punctuation choice containing an empty string means no inserted punctuation and must be displayed as such. Numeric equivalence and runtime scoring are not implemented yet.

Difficulty: 1 recall/direct operation, 2 standard application, 3 multi-step or interpretation, 4 complex transfer, 5 unfamiliar synthesis. Difficulty is a proposed editorial rating, not psychometric calibration.

Math prompts and worked solutions are available in kk/ru/en. English and SAT RW retain English questions/options, with kk/ru/en instructions and explanations; do not translate target text during scored assessment. SAT Math examination mode uses English only. A translation does not create a new question ID.

## Learning and assessment

Diagnostic → prerequisite gap → explanation → independent practice → retest on unseen item → spaced review. Training mode reveals explanations after submission; examination mode hides keys until completion. Never expose bank JSON containing keys as a public examination API.

Future formats: diagrams/tables, audio with transcripts, writing and speaking prompts with rubrics; CEFR competence cannot be inferred from grammar MCQ alone. SAT simulator must implement official section timing, adaptive modules and independent reserve forms; raw percent is not an official scaled SAT score.

## Quality gates

All seed items are draft. Before acceptance: independent mathematical verification, trilingual semantic equivalence, correct grade learning-objective mapping, plausible distractors, accessibility, duplicate/family audit, assessment security, teacher review and pilot. Add source references at skill level; original questions are not official SAT exam questions. Avoid personal student information in Git.

## Source blueprint

- Kazakhstan curriculum: https://adilet.zan.kz/rus/docs/V2200029767
- SAT domains: https://satsuite.collegeboard.org/higher-ed-professionals/sat-validity/content-domains
- SAT structure: https://satsuite.collegeboard.org/sat/whats-on-the-test/structure
- CEFR descriptors: https://www.coe.int/en/web/common-european-framework-reference-languages/cefr-descriptors-search

Prior work: https://github.com/alimbetov/SAT/tree/feat/kz-school-bilingual-pilot (reference only; no bulk import in R1). Existing Unreal course remains isolated in its original branch.

## Mathematics taxonomy and levels

[Registry](taxonomy/math_registry.json): 17 domains, 61 topics, 251 proposed grade-topic pairs and 1,255 level cells. Grade eligibility is editorial, not a verified Kazakhstan curriculum mapping. [Level ladders](bank/math_level_ladders.json): ten draft tasks, all five levels for grade 6 proportions and grade 9 sequences. Structural audit: 100 unique IDs total, 72 school math tasks, 34/1,255 occupied cells, no unmapped school math items (legacy `geometry` alias maps to `pythagoras` for the current drills only). Independent review and semantic deduplication pending. Target 3 practice + 2 transfer items per cell = 6,275 public school math items if the entire provisional matrix is retained; private reserve additional. Priority pilot remains 560 tasks. See BANK_FIRST for original decision and prior inventory snapshot.

## R2.1–R2.2 expansion (current inventory)

- [Arithmetic practice](bank/math_r21_arithmetic.json): 50 parameter variants, ten families.
- [Arithmetic reasoning](bank/math_r21_reasoning.json): 26 authored tasks.
- [Additional level ladders](bank/math_r22_ladders.json): 30 tasks in six grade-topic ladders.

Current 206 canonical draft IDs, including 178 school math, 8 SAT Math, 8 SAT R&W and 12 English. Prior inventory above is a historical snapshot. Math levels L1/L2/L3/L4/L5: 50/79/19/15/15. Occupied matrix cells: 91/1255; fourteen grade-topic pairs contain every level (not five tasks per cell). One pre-existing identical Pythagoras prompt across grades was revised, with revision=2. No independent semantic/linguistic verification or psychometric calibration; parameter variants are not independent assessment evidence. Simulator deferred. Staged 50 imports excluded.
