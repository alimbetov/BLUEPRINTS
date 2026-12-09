# BLUEPRINTS Education — trilingual learning bank

Independent web-oriented education project. No Unreal Engine dependency.

## Tracks / Направления / Бағыттар

| Track | Scope | Seed | Target (planning only) |
|---|---|---:|---:|
| school_math | Kazakhstan grades 1–11 | 744 | 6275 (provisional matrix) |
| sat_math | Four College Board math domains | 8 | 1100 |
| sat_rw | Four College Board reading/writing domains | 8 | 1100 |
| general_english | CEFR A1–C2 | 12 | 2700 |
| Total | | 772 | 11175 (provisional) |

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

## R2.3–R2.5 expansion (current inventory)

- [Algebra](bank/math_r23_algebra.json): 200 tasks / 20 parameterized families.
- [Functions](bank/math_r24_functions.json): 150 tasks / 15 parameterized families.
- [Geometry](bank/math_r25_geometry.json): 200 tasks / 20 parameterized families.
- [Transfer tasks](bank/math_r25_transfer.json): 16 individually authored L4–L5 tasks.

Audit of bank content at `e8e1421532aa5ff071b82843b816cee07f2da732`: 772 unique IDs, 744 school math, 8 SAT Math, 8 SAT R&W, 12 English. 566/566 new numeric answer keys matched recomputed family formulas or separately calculated transfer keys. This is not an independent semantic or linguistic review, nor a test that parsed every condition in all three languages. No structural or exact normalized English school-math prompt duplicates found. Editorial L1–L5: 150/229/159/148/58; grades 1–11: 20/30/19/39/68/103/109/119/104/64/69. Matrix 151/1255 occupied, 14 grade-topic pairs have all five levels. No new qualification or simulator implementation. The prior inventory paragraphs are historical snapshots. The next step to exceed 1,000 school math tasks needs at least 257 more items; prioritize missing topic-level cells, younger grades and distinct higher-order families, not merely parameter variation.

## Deep learning authoring standard (G−1)

New content must follow [EDU-BANK-PEDAGOGY-R1](pedagogy/DEEP_LEARNING_STANDARD.md): explain at the preceding grade's language and prerequisite level, show why every step is valid, use alternative strategies where meaningful, include error correction and transfer. The [pilot sidecar](pedagogy/deep_explanations_pilot.json) enriches two existing question IDs (grade 6 ratios and grade 9 quadratics): four worked methods, 21 atomic steps, all with KK/RU/EN fields. Mechanical source snapshot, taxonomy reference and localization-presence audit at `3067599680b03b28eee05badadb62c1bb294a6d6`: zero errors. No independent teacher/native-language review. This is enrichment, not new question inventory: 772 IDs total, 744 school math. The 15,060 public math item estimate is a proposed expanded diversity blueprint, not a replacement for the provisional 6,275 baseline until curriculum and quotas are reviewed. Simulator remains deferred.

## PED-R2–R5 — prerequisite and method registries, deep explanation expansion

- [Prerequisite registry](pedagogy/prerequisite_registry.json): 20 draft nodes, 36 prerequisite edges, 20 localized diagnostic micro-checks (not counted as canonical questions).
- [Method registry](pedagogy/method_registry.json): 15 methods with applicability, prerequisite references and cautions.
- [Grade 6 percentages](pedagogy/deep_grade6_percentages.json): two existing questions enriched with four methods and 13 steps.
- [Grade 9 sequences](pedagogy/deep_grade9_sequences.json): two existing questions enriched with four methods and 16 steps.

Combined with original pilot: six distinct existing questions (3 per priority grade), 12 worked methods, 50 atomic steps, 14 progressive hints and nine mistake/correction pairs. Source snapshots, registry references, DAG acyclicity, localization field presence and G−1 metadata were mechanically checked (no errors at `6ba245f2e2165abcff4dc7b48f341e45c31b119a`); subsequent method applicability adjustment adds sequences to enumeration and equation. Teacher/native-language review, actual readability, all grade-topic prerequisites and complete deep-explanation coverage remain pending. No new canonical questions: 744 school math, 772 overall. PED-R2–R5 remain partial, not accepted. No simulator changes.

## PED-R2–R5.2 — deep explanation coverage expansion (partial)

- Prerequisite registry expanded to 40 nodes and 71 dependency edges, with 40 diagnostic micro-checks.
- Method registry expanded to 25 entries.
- [Grade 6 algebra](pedagogy/deep_grade6_algebra_r23.json): 30 question-specific worked explanations, 90 steps.
- [Grade 9 algebra](pedagogy/deep_grade9_algebra_r23.json): 30 explanations, 110 steps.
- [Grades 6 and 9 functions and coordinates](pedagogy/deep_grade6_grade9_functions_r24.json): 40 explanations, 130 steps.

Exact-content audit at `b7c077680208046607e6cb6fd54f0d620f51716f`: 106 distinct canonical question references, 53/103 grade 6 and 53/104 grade 9; 112 worked methods, 380 steps, 174 hints, 109 mistake/correction pairs. Six questions have multiple worked methods; 100 new records have one method and alternative review pending. All are draft. Checked source snapshots, IDs, locale field completeness, taxonomy links, method applicability and prerequisite DAG acyclicity; no mechanical errors or warnings. Numeric final keys of the newly materialized families matched formula outputs during authoring, but this is not independent step-by-step or linguistic qualification. Remaining: 60 prerequisite nodes, five method entries, 50 grade 6 and 51 grade 9 explanations, alternative-method suitability review and native-language/learner review. Do not promote PED-R2–R5.2 to accepted. Canonical question inventory unchanged: 772 total, 744 school math. Simulator remains deferred.

## PED-GEO — geometry as a dedicated learning track

[Geometry learning track](pedagogy/GEOMETRY_TRACK.md) defines plane and solid geometry, constructions, proofs, visual models and G−1 rules for all grades. [Geometry family explanations](pedagogy/deep_grade6_grade9_geometry_r25.json) adds 40 records; [Grade 9 geometry and transfer](pedagogy/deep_grade9_geometry_transfer.json) adds seven. Total new: 47 question-specific explanations, 47 static SVG diagrams with localized captions/alternatives, 48 worked methods and 164 steps. Targeted audit at `9218720e9d629efcf9ddbf8d97e21efe1a07b23a` found zero structural errors in these records. No full-bank rerun or visual/browser qualification. Combined with the preceding audited inventory: 153 deep explanations (73/103 grade 6, 80/104 grade 9), 160 methods, 544 steps. 54 priority-grade explanations remain. Existing 772 canonical questions unchanged. Draft only; no simulator changes.

## PED-R2–R5.3 + PED-GEO-R2–R3 — priority grade draft coverage closure

- [Remaining drill explanations](pedagogy/deep_grade6_grade9_drills_remaining.json): 35 questions, 50 worked methods, 125 steps.
- [Grade 6 individual closure](pedagogy/deep_grade6_individual_closure.json): 10 questions, 28 steps.
- [Grade 9 individual closure](pedagogy/deep_grade9_individual_closure.json): 9 questions, 32 steps.
- [Proof and construction prototypes](pedagogy/geometry_proof_construction_pilot.json): 3 staged non-numeric tasks, diagrams and manual review rubrics; not canonical inventory.

Current priority-grade coverage: 207/207 existing canonical questions (103 grade 6, 104 grade 9). 229 worked methods, 729 steps, 312 hints, 210 mistake/correction pairs, 47 existing numeric-question SVG diagrams. 22 records have multiple worked methods, 185 have a single method; suitability review is pending. Prerequisite registry: 60 nodes, 106 edges; method registry: 30 methods. Coverage/source snapshot/locale audit at `010a3e052c7ab39cade29a70fa429643c8ec79ba`: zero errors, no missing IDs. Registry and method applicability audit at `717706cf0cdbb7f17f51b5148dee24b659874744`: zero errors after fixing quadratic equation method mapping. No canonical bank content changed between those snapshots. All records remain draft; structural coverage is not full curricular coverage, independent mathematical qualification, native-language review or student-readability evidence. The three staged proof/construction records require format admission and visual/manual grading qualification. Remaining R2: 40 prerequisite nodes to provisional target 100; R5.3–R5.4: alternative-method suitability and independent pedagogical/linguistic qualification. 537 school math questions outside priority grades lack deep sidecars. Canonical bank remains 744 school math, 772 overall; simulator remains deferred.

## PED-R2.2–R5.4 + PED-GEO-R2–R4 — prerequisite target and spatial expansion (partial)

- [Prerequisite registry](pedagogy/prerequisite_registry.json): 100 draft nodes, 169 edges, 100 diagnostic micro-checks; provisional count target met, not curricular completeness.
- [Method registry](pedagogy/method_registry.json): 35 draft methods, including lateral-strip surface calculation, base-height volume, similarity proof and angle chasing.
- [Grade 9 algebra](pedagogy/deep_grade9_algebra_r23.json): 20 additional alternate worked routes (factorization and completing the square), 80 additional steps.
- [Spatial geometry](pedagogy/deep_grade10_grade11_spatial.json): 30 canonical questions enriched, 40 worked routes, 150 steps, 30 teaching-stage diagrams and ten prism nets. Two routes for ten surface-area questions.
- [Proofs](pedagogy/geometry_proofs_r2.json): seven distinct new draft proofs with manual rubrics.
- [Constructions](pedagogy/geometry_constructions_r2.json): five distinct new draft compass-and-straightedge tasks with manual rubrics.

Exact-content aggregate at `faac7d8f5746dcd2f0a54c9966adcd8e2a4a9229`: 237 unique canonical question references, grade 6/9/10/11 coverage 103/104/10/20; 289 worked methods, 959 steps, 372 hints, 240 mistake/correction pairs; 52 questions have multiple worked routes (42 of 207 priority-grade questions). 77 numeric-question diagrams plus ten additional nets; 15 staged geometry tasks (nine proofs, six constructions) with 15 diagrams and 47 proof/construction steps. Staged items are excluded from the unchanged 744 school math / 772 total canonical inventory. Remaining 507 school math questions lack deep sidecars; 165 priority-grade questions have a single worked route and need suitability review (not necessarily a second route). Remaining proof/construction count targets: 41/24.

Targeted audit at the exact SHA above: all 100 nodes, 35 methods, 60 new/modified deep records and 15 staged geometry records passed structural, reference, localization-presence, source snapshot (deep records), G−1 metadata and basic SVG string checks. Zero errors. Aggregate count independently recomputed across all deep sidecars. An attempted full-bank audit exceeded the tool-call limit; targeted audit and aggregate check are not equivalent to a complete requalification of unchanged records. No rendered SVG inspection, independent mathematical proof review, native-language review, reading-level or learner validation. No proof/construction format admission, no simulator work. R2.2 count target met; R5.3, R5.4, GEO-R2–R4 remain partial.


## EDU-BANK-COVERAGE-R1 — missing grade/topic coverage and trilingual G−1 explanations (partial)

Baseline inventory at `8dd85bc99fef502b153ee405e2cc14a29bba4713`: 744 school math / 772 total, 237 deep explanations; grades 1–5 and 7–8 had no deep sidecars. The editorial taxonomy is not a verified national curriculum.

- [Foundation gap exercises](bank/math_foundation_gap_r1.json): 15 new original numeric questions in grades 1–5, with [15 G−1 explanations](pedagogy/deep_foundation_gap_r1.json).
- [Upper grade gap exercises](bank/math_upper_gap_r1.json): 12 new original questions in grades 7, 8, 10 and 11, with [12 G−1 explanations](pedagogy/deep_upper_gap_r1.json).
- [Existing arithmetic drills](pedagogy/deep_grade1_grade5_arithmetic_r21.json): 50 existing question IDs enriched with specific worked steps.
- [Existing geometry drills](pedagogy/deep_grade7_grade8_geometry_r25.json): 60 existing question IDs enriched, 30 per grade, covering trapezoids, triangle angles, Pythagoras, length scaling and annuli.
- Method registry expanded from 35 to 47. The increment adds 137 deep records, 304 worked steps and 66 schematic SVGs, with KK/RU/EN explanations and localized diagram text alternatives. 110 records enrich existing questions; 27 are new canonical questions.

| Grade | Canonical math items | Deep sidecars | Remaining |
|---|---:|---:|---:|
| 1 | 23 | 13 | 10 |
| 2 | 33 | 13 | 20 |
| 3 | 22 | 8 | 14 |
| 4 | 42 | 8 | 34 |
| 5 | 71 | 23 | 48 |
| 6 | 103 | 103 | 0 |
| 7 | 112 | 33 | 79 |
| 8 | 122 | 33 | 89 |
| 9 | 104 | 104 | 0 |
| 10 | 67 | 13 | 54 |
| 11 | 72 | 23 | 49 |
| Total | 771 | 374 | 397 |

Totals reconciled from the previously audited baseline and current increment: 799 canonical questions, 771 school math, 374 deep records, 426 worked methods, 1263 steps. The 15 staged proof/construction items remain separate. Targeted audit of 77 new/modified records at `46864dc2e14cdaec840bc166b40b855f5fc6bf29` and 60 geometry records at `0fc676862140291a2c5c7a30eeb89eaccb7d33c5`: zero structural errors (source question snapshots, taxonomy grade eligibility, method links, localization presence, G−1 metadata and basic SVG structure). Numeric final keys of the 110 enriched existing drills matched independently computed family calculations during authoring. New items authored with hand-derived keys; no external independent qualification. No full-bank regression, semantic deduplication, rendered SVG inspection, curriculum alignment, native-language or learner-readability qualification. All material remains draft. Some new lessons have only two worked steps, and will need further pedagogical refinement when warranted. Grade 1 uses G−1=0 as a preschool-level editorial target, not an official grade. Remaining 397 existing math questions require deep explanations; coverage gaps in the taxonomy still require new varied questions. Simulator remains deferred.


## EDU-SAT-BANK-R1–R2 — all-domain baseline and deep learning (draft)

College Board taxonomy: https://satsuite.collegeboard.org/practice/content-domains (checked 2026-12-09). The local [SAT registry](taxonomy/sat_registry.json) covers eight domains and 30 broad skill groups; Command of Evidence includes textual and quantitative subtypes. Difficulty L1–L5 is editorial, not an official calibrated SAT score. All items are original practice content, not official exam questions.

Canonical SAT inventory: 56 questions (34 Math, 22 Reading & Writing), of which 40 are new and 16 legacy items enriched. All 56 have linked draft trilingual lessons. Domain counts: Algebra 8, Advanced Math 9, Problem-Solving and Data Analysis 10, Geometry and Trigonometry 7, Information and Ideas 6, Craft and Structure 6, Expression of Ideas 4, Standard English Conventions 6. All 30 groups have at least one item; this does not establish full subtopic or difficulty coverage.

- [SAT Math R1](bank/sat_math_r1.json) and [lessons](pedagogy/sat_math_deep_r1.json): 20 questions, six alternate routes and four solution diagrams.
- [SAT RW R1](bank/sat_rw_r1.json) and [lessons](pedagogy/sat_rw_deep_r1.json): ten questions and forty option reviews.
- [Legacy Math lessons](pedagogy/sat_math_deep_legacy.json) and [legacy RW lessons](pedagogy/sat_rw_deep_legacy.json): sixteen enriched existing items.
- [SAT Math R2](bank/sat_math_r2.json) and [lessons](pedagogy/sat_math_deep_r2.json): six higher-difficulty questions with 25 main action/why/result steps and two alternate routes.
- [SAT RW R2](bank/sat_rw_r2.json) and [lessons](pedagogy/sat_rw_deep_r2.json): four higher-difficulty questions with four analysis steps and four option reviews each.
- [Paired transfer practice](pedagogy/sat_math_transfer_r2.json): six staged exercises, nineteen worked steps; not canonical inventory or independent reserve.

Exact-content SAT structural audit at `0ef4c1237a691dc4a1fdd5910655bdfaae3a8ebc`: 56 unique items and linked lessons, all 30 skill groups, 160 primary steps (Math transformations and RW reasoning), eight alternate routes with 23 steps, four diagrams, 116 MCQ option rationales, 932 localized field groups; zero structural errors. Transfer audit at `f5d0c5ae3be52b5991759727dfc5f64bf8f67880`: six linked exercises, 19 steps, zero structural errors. SAT Math lesson v1 combines action and reason, v2 separates these fields; future migration to v2 is required. SAT has no assigned school grade: prerequisite-first teaching replaces literal G−1. Reading passages/options remain English, explanations KK/RU/EN. Math is currently overly weighted toward numeric responses relative to the official test; diversify MCQs and subskills in the next increment. No independent mathematical, English/Kazakh/Russian linguistic, learner-readability, SVG rendering, psychometric or full-bank regression qualification has been performed. No score guarantee. All materials remain draft. Based on the previous inventory (799 canonical), adding 40 SAT questions yields 839 canonical items, including unchanged 771 school math and 12 general English. The 15 geometry prototypes, six paired SAT transfer exercises and existing SAT pilot import remain separate. Simulator remains deferred.


## EDU-SAT-BANK-R3–R5 — bulk practice expansion (draft)
- [Algebra and nonlinear practice](bank/sat_math_r3_algebra.json) / [V2 lessons](pedagogy/sat_math_deep_r3_algebra.json): 48 questions, six parameterized families, 40 MCQs, 136 main worked steps, 16 alternative routes.
- [Data analysis and geometry](bank/sat_math_r4_data_geometry.json) / [V2 lessons](pedagogy/sat_math_deep_r4_data_geometry.json): 56 questions, seven parameterized families, 48 MCQs, 168 main steps and 24 SVG solution diagrams.
- [Reading and Writing](bank/sat_rw_r3.json) / [lessons](pedagogy/sat_rw_deep_r3.json): ten distinct original texts/questions covering all ten skill groups, 30 analysis steps and 40 option reviews.

Total increment: 114 canonical questions with linked KK/RU/EN draft lessons, 104 Math variants in 13 training families and 10 original RW questions. Parameterized variants are not independent assessment items and not 104 distinct reasoning structures. Added 334 primary steps, 16 alternate routes (32 steps), 392 option rationales and 24 SVGs. New-package exact-content structural audit at `652b10276e5deadac647f20ba068af8a99df6c6e`: 114 unique IDs and prompts, 2,526 localized field groups, zero errors. Separate answer-key recalculation from English prompts for all 104 new numerical math questions, including numeric equivalence of options: zero errors. All 170 canonical SAT IDs and normalized English prompts are distinct at that SHA.

Updated SAT inventory: 170 questions (138 Math, 32 RW), 95 of 138 Math are MCQ. All 170 have linked lessons (56 prior audited, 114 new). Domain totals: Algebra 40, Advanced Math 25, Problem-Solving and Data Analysis 42, Geometry and Trigonometry 31, Information and Ideas 9, Craft and Structure 9, Expression of Ideas 6, Standard English Conventions 8. Difficulty distribution L1–L5: 2/22/112/33/1. Prior and new aggregate: 494 main steps, 24 alternative routes with 55 steps, 508 option rationales and 28 diagrams. Six paired transfer exercises remain staged separately. Canonical project inventory increases from 839 to 953 (771 school math, 170 SAT, 12 general English).

Next expansion should prioritize genuine diversity: only one item each in linear equations in two variables, nonlinear systems, ratios/rates/units, statistical claims, and lines/angles/triangles; only two each in equivalent expressions and sample inference. More L1, L4–L5, independent families and Reading & Writing are required. This package is predominantly L3 parameterized practice, not a balanced SAT mock examination. No independent linguistic/pedagogical review, rendered SVG inspection, semantic deduplication, psychometric calibration or full-project CI. The numeric recalculation is a programmatic cross-check, not an independent external mathematical review. Keep all content draft and simulator deferred.


## EDU-SAT-BANK-R6–R8 — diversity, advanced reasoning and English expansion (partial)
- [Skill-gap mathematics](bank/sat_math_r6_diversity.json) / [V2 lessons](pedagogy/sat_math_deep_r6_diversity.json): 12 original questions, 39 primary steps, three alternative routes (eight steps), one MCQ.
- [Advanced mathematics and statistics](bank/sat_math_r7_advanced.json) / [V2 lessons](pedagogy/sat_math_deep_r7_advanced.json): eight L4–L5 MCQs with 27 steps and 32 option rationales.
- [Geometry and data](bank/sat_math_r8_geometry_data.json) / [V2 lessons](pedagogy/sat_math_deep_r8_geometry_data.json): eight distinct questions, 25 steps, three schematic SVGs.
- [Reading & Writing diversity](bank/sat_rw_r4_diversity.json) / [lessons](pedagogy/sat_rw_deep_r4_diversity.json): eight new original English passages/questions, 24 analysis steps, 32 option rationales.

Increment: 36 canonical questions, 36 distinct new family IDs, 28 Math and eight RW, 17 MCQ, 115 main steps, three alternate routes (eight steps), 68 option rationales, three SVGs. These are distinct authored constructions in this increment, not 36 proven independent psychometric items. No parameter-only bulk expansion. Corrected integer-feasibility question to a four-choice format, clarified two RW prompts, synchronized source revisions.

Exact-content audit at `0a80604627cdcd95ed4187145df5738266b4d278`: all 36 item/lesson pairs, 717 localized field groups, skill and prerequisite references, keys compared against separately reviewed expected answers, MCQ index and option snapshots, basic SVG strings: zero structural errors. All 206 SAT IDs and normalized English prompts are unique at that SHA. Manual expected-key cross-check is not independent mathematical or linguistic qualification.

Updated canonical SAT inventory: 206 (166 Math, 40 RW), 104 Math MCQ. Domain totals: Algebra 43, Advanced Math 35, Problem-Solving and Data Analysis 51, Geometry and Trigonometry 37; Information and Ideas 11, Craft and Structure 12, Expression of Ideas 7, Standard English Conventions 10. Editorial difficulty L1–L5: 6/26/115/51/8. Aggregate SAT lessons: 206; main steps 609, alternate routes 27 (63 steps), MCQ rationales 576, diagrams 31. Six staged transfer exercises remain separate. Project inventory: 989 canonical questions (771 school math + 206 SAT + 12 General English), 580 linked deep explanations including 374 school math and 206 SAT.

Remaining priorities: statistical claims (2 items), text purpose, central ideas and rhetorical synthesis (3 each), linear equations in two variables, nonlinear systems, ratios/rates/units, and cross-text connections (4 each); additional L1 and L5 items, original RW passages, full lesson V2 migration, transfer exercises, and independent qualification. The previous proposed +600 expansion is not complete. All items remain draft; no independent semantic deduplication, native-language review, learner-readability, rendered SVG inspection, calibrated difficulty, full CI, or simulator implementation.


## EDU-SAT-BANK-GAZ-R9–R12 — audit and targeted expansion (partial)

[Audit report](pedagogy/SAT_AUDIT_R9_R12.md) records the baseline checks of all 206 SAT items/lessons, missing option snapshot remediation (7), and remaining V1/short-lesson review work.

- [R9 statistics](bank/sat_math_r9_statistics.json) / [V2 lessons](pedagogy/sat_math_deep_r9_statistics.json): 8 new tasks.
- [R10 academic English](bank/sat_rw_r5_academic.json) / [lessons](pedagogy/sat_rw_deep_r5_academic.json): 6 new original tasks.
- [R11 combined mathematics](bank/sat_math_r11_combined.json) / [V2 lessons](pedagogy/sat_math_deep_r11_combined.json): 4 new L5 tasks.
- [R12 paired transfer](pedagogy/sat_math_transfer_r12.json): 3 learning-only exercises, outside canonical counts and independent reserve.

224 canonical SAT tasks (178 Math, 46 RW; 107 Math MCQ), 224 deep lessons, 673 primary steps, 612 option rationales. 90/150 skill-level cells occupied (64/100 Math, 26/50 RW); L1–L5 10/30/116/51/17. Exact-content incremental audit at `9be2a99b4ce6bb2569f7bec8f45cb357855ed895`: 18 item/lesson pairs and 3 transfer items, 384 localized field groups, zero structural errors; manual expected-key cross-check matched. Full SAT bank identity/coverage recount at `8c66561290ce91ba914ba47f662cf3ed0220d932`: 224 unique IDs and normalized English prompts, zero exact duplicates, confirms 90 cells. 1007 project items and 598 linked deep lessons based on previous school/general English counts. 28 V1 math lessons and 29 baseline short lessons need further review. Draft only, no full CI, no independent editorial/psychometric review or simulator work. Proposed +300 expansion is incomplete; prioritize the remaining 60 empty skill-level cells before further same-family numeric variants.


## EDU-SAT-BANK-GAZ-R9–R12.2 — foundation coverage, V2 migration and validator (partial)

- [Math foundation](bank/sat_math_r9_2_foundation.json) / [V2 lessons](pedagogy/sat_math_deep_r9_2_foundation.json): 8 L1 tasks, 24 action/why/result steps, eight previously empty cells.
- [RW foundation and transfer](bank/sat_rw_r10_2_foundation.json) / [lessons](pedagogy/sat_rw_deep_r10_2_foundation.json): six original tasks (five L1 and one L5), 19 analysis steps, 24 choice explanations, six previously empty cells. English prompts/options retained.
- [Legacy SAT Math V2](pedagogy/sat_math_deep_legacy.json): eight migrated lessons with separately authored KK/RU/EN actions and reasons; original source prompts/keys unchanged. One formerly two-step lesson now has an additional explicit verification step.
- [Paired transfer](pedagogy/sat_math_transfer_r12_2.json): three staged exercises with nine worked steps; not canonical or independent reserve.
- [Permanent structural validator](tools/validate_sat.mjs): dependency-free Node.js CLI, run `node education/tools/validate_sat.mjs` from repository root. Discovers SAT banks, linked deep lessons and staged transfer files; checks IDs, normalized prompts, skill and prerequisite references, source snapshots, KK/RU/EN field presence, exact numeric MCQ equivalence, option review indices, schema-specific steps, basic SVG safety envelope and transfer links. Nonzero exit on errors; short lessons are review warnings, not automatic semantic defects. Core function executed against 22 actual item/lesson pairs (387 localized groups, zero errors and warnings); deliberately modified fixture correctly detected an incorrect answer snapshot and missing Kazakh reason. Whole-repository CLI and CI have not been run; no assertion of full validator pass. Source SHA syntax is checked, not historical blob retrieval. SVG check is not a parser or renderer.

Full SAT bank recount at `0edd02bc7d44547ab5f7365801641ddb5959ad30`: 238 canonical items (186 Math, 52 RW; 107 Math MCQ); all IDs and normalized English prompts unique, 14 new keys match separately reviewed expected values. Math cells 72/100, RW cells 32/50, combined 104/150 (69.3%); editorial difficulty L1–L5 23/30/116/51/18. Incremental transfer check: three links/keys and nine steps, no errors. Cumulative 238 linked lessons, 717 primary steps, 636 MCQ rationales, 27 alternate routes, 31 diagrams, 12 staged transfer exercises. Prior school counts imply 1021 project items and 612 deep lessons, not a new school audit.

Remaining: 28 Math +18 RW empty cells; 20 Math V1 lessons (R1); 28 previously flagged short lessons still to review; 88 more staged transfer exercises toward proposed 100; independent mathematical and native-language review, semantic deduplication, rendered diagrams, learner testing, CI. All draft. Difficulty labels remain editorial, not calibrated SAT difficulty. The +300 and 500-item targets are not complete. Simulator remains deferred.


## EDU-SAT-BANK-GAZ-R9–R12.3 — full skill-level matrix and automated structural admission (partial package)

- R9.3: 28 Math tasks in [Algebra](bank/sat_math_r9_3_algebra.json), [Advanced Math](bank/sat_math_r9_3_advanced.json), and [Data/Geometry](bank/sat_math_r9_3_data_geometry.json), with corresponding V2 deep lesson files.
- R10.3: 18 RW tasks in [Information/Craft](bank/sat_rw_r10_3_information.json) and [Craft/Expression/Conventions](bank/sat_rw_r10_3_expression.json), with linked trilingual lessons.
- Baseline at 549d3ed identified 46 empty skill-level cells. Incremental exact-content audit at baee456dffe9b410fb42a92e6e72d5efa7a6fae5 verified all 46 expected cells closed, 46 item/lesson pairs, 138 steps, 80 MCQ rationales and 782 localized field groups; expected-key cross-check matched, zero structural errors.
- R11.2: migrated remaining 20 Math V1 lessons (60 main + 18 alternate steps) to V2 at 549d3ed5e8eb4c0b4d39857a995e24d806c8ab31. All 214 Math lessons now V2.
- R11.3: 28 formerly short lessons (10 Math, 18 RW) enriched with additional verification or text-specific reasoning at e821f10d92c55e0edbd6584c6103a9e2318bab1b. Step count alone does not establish pedagogical quality.
- R11.4: four additional alternate routes (12 steps); 31 total routes.
- R12.2: four additional [paired transfer exercises](pedagogy/sat_math_transfer_r12_3.json) (12 steps); 16 total staged transfers, separate from canonical inventory. Both changes atomically committed at 7db6a4ba1089f7537c4df798f3b97ade4f46cf01.
- R12.3: GitHub Actions workflow `.github/workflows/education-sat-validation.yml` runs Node 22 CLI and uploads JSON report. Actual successful workflow runs: [full bank at baee456](https://github.com/alimbetov/BLUEPRINTS/actions/runs/48360452617), [alternate/transfer at 7db6a4b](https://github.com/alimbetov/BLUEPRINTS/actions/runs/48360874290), [strict matrix and V2 gates at 2d02b28](https://github.com/alimbetov/BLUEPRINTS/actions/runs/48360933725). Intermediate question-only commits failed before corresponding lessons were added; use atomic item/lesson commits henceforth. Latest short-lesson commit requires its own CI result; do not reuse prior SHA as final evidence.

Inventory from previous verified counts plus qualified increment: 284 SAT (214 Math, 70 RW; 109 Math MCQ), 150/150 skill-level cells, editorial difficulty L1–L5: 30/42/119/60/33. 284 linked lessons, 883 main steps, 716 option rationales, 31 alternate routes, 31 diagrams, 16 staged transfer exercises. Prior school/general English counts imply 1067 canonical project items and 658 deep sidecars. No new school inventory audit.

Remaining: 69 alternate routes and 84 paired transfer exercises toward the proposed 100 each; at least 216 further canonical SAT tasks toward 500. Full matrix is minimum coverage, not sufficient exam preparation. Some L4/L5 labels and same-mechanism questions need calibration and semantic deduplication; no native-language, independent pedagogical/mathematical, rendering or psychometric acceptance. All draft. Simulator deferred.
