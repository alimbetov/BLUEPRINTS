# EDU-BANK-PEDAGOGY-R1 — deep learning authoring standard

Status: proposed standard adopted for new authoring; pilot draft, not pedagogically qualified.
Bank first. No simulator work. Existing question IDs and answer keys remain canonical in education/bank.

## Core principle
A large set of numerical variants is useful for fluency, but cannot substitute for different problem structures, strategies or unseen transfer. Track family and mechanism separately; measure both inventory and skill/method coverage. A translation or a solution method does not count as a new question.

## Content layers
1. Knowledge: concept, vocabulary, definition, rule, examples/non-examples, scope and limitations.
2. Prerequisites: directed acyclic graph of skills, grade reference, quick diagnostic and remedial worked example.
3. Method registry: strategy, when to use, why valid, contraindications, prerequisite skills.
4. Question: canonical prompt, answer, format, grade, difficulty, skills, family, revision.
5. Deep explanation: sidecar keyed by canonical question ID and source revision/fingerprint; preserve original concise explanation.
6. Practice/variation: distinguish number substitution, representation change, unknown reversal, condition change, context change, compare strategies, error correction.
7. Combination/transfer: primary skill plus secondary skills; novel reasoning or structure, not just cosmetic rewriting.
8. Private assessment reserve: split at family/mechanism level; no public solutions for truly unseen tests.

## G−1 explanation
For grade G, target the language and assumed foundations of grade max(0,G−1), where 0 means pre-school concrete counting. Grade is not a reading-age certification. Teach new target-grade concepts explicitly; never replace a rigorous rule with a false shortcut. If prerequisites missing, route to a lower-level skill, not automatically the whole prior grade.
Three views: concise (canonical), detailed (selected worked steps), deep (all steps and why). Do not force long explanations before independent attempt. Provide progressive hints; reveal full solution after practice submission or learner request; never during exam.
Every deep worked example must include goal, given information, prerequisite recap, definitions as needed, strategy selection, atomic steps (action, reason, result), verification, mistake-specific correction, takeaway and a short self-explanation prompt.
Every meaningful alternative method must have its own worked steps, not just a name. For simple calculations where no pedagogically distinct alternative is useful, record a reason rather than inventing methods. Prefer concrete/bar model/number line/table before abstract symbolism when appropriate.

## Variation blueprint (proposal)
Per eligible grade-topic-level cell, aim for 12 distinct authored items across roles: 2 worked anchors, 3 fluency variants, 2 changed representations/contexts, 2 inverse/changed conditions, 1 error analysis, 2 novel/mixed transfer. Adapt quotas by grade and suitability; do not force all roles into every cell. Shared worked examples can support multiple tasks through skill/method links, but each question must have its own answer-specific deep steps and verification (templates allowed with exact parameter binding and checks).
The 1,255-cell provisional matrix implies 15,060 public items if retained in full; not an official requirement or verified curriculum mapping. Private reserve is additional. Prefer fewer, thoroughly qualified tasks to inflation.
Recommended pilot: 6 and 9 grades; 12–15 priority grade-topic pairs, five levels, about 720–900 public items if all 12 roles apply. Existing suitable items count after qualification; not a promise or current inventory.

## Sidecar v1
education/pedagogy/deep_explanations_pilot.json contains draft records with question_id, source_ref, source_revision (legacy default 1), grade, explanation_grade, primary_skill, secondary_skills, goal, given, prerequisites, methods, hints, mistakes, takeaway, self_explanation and status.
Each localized text contains kk/ru/en. Each method has id, title, when, steps[{action,why,result}], verification. Each record has source_prompt and source_answer snapshots for drift detection. Method IDs are local to this pilot. No change to existing canonical item schema; sidecar must match canonical prompt and answer before admission.

## Admission
- Structural: IDs, exact source snapshot match, localization completeness, grade rule, no dangling skill links (prerequisite taxonomy refinement pending).
- Semantic: independently solve canonical problem and every alternative, validate all intermediate expressions, units, domains, uniqueness, mistakes and corrections.
- Linguistic: native-language equivalence and accessible G−1 language; validate by teacher and learner pilot. A correct translation does not establish readability.
- Pedagogical: no hidden leaps; distinguish explanation and answer; alternative method is genuinely distinct; combination tasks list necessary skills; avoid overloading novices; transfer and reserve separated by mechanism.
- Track independently: raw count, distinct families, cells with role coverage, percentage of deep-explanation records qualified, reserve isolation, and student mastery on new tasks. No readiness guarantee from raw counts.

## Evidence
- IES Improving Mathematical Problem Solving in Grades 4 Through 8: https://ies.ed.gov/ncee/wwc/practiceguide/16
- IES Organizing Instruction and Study to Improve Student Learning: https://ies.ed.gov/ncee/wwc/PracticeGuide/1
- EEF Using worked examples to support mathematical problem-solving: https://educationendowmentfoundation.org.uk/news/eef-blog-using-worked-examples-to-support-mathematical-problem-solving
These sources support worked examples, multiple strategies and practice design; the G−1 rule, quotas and 12-layer architecture are project-specific design decisions, not research-established thresholds.


## Mandatory trilingual explanation gate (KK / RU / EN)

All learner-facing explanatory content MUST be independently available in Kazakh (`kk`), Russian (`ru`), and English (`en`). This is a release-blocking requirement across all grades, levels and tracks, including school mathematics, geometry, SAT and English. Missing, empty or placeholder translations are not acceptable. No fallback to another language may qualify a record as complete.

- Canonical short explanations must contain natural-language reasoning in all three languages, not merely copied equations.
- Every deep explanation, including G−1 prerequisite recap, goal, given information, each method, every step's action/reason/result, verification, hints, mistakes/corrections, takeaway and self-explanation, must be localized.
- Proofs, constructions, grading rubrics, visual captions and accessible alternatives follow the same rule. Mathematical notation and symbolic expressions can be shared; natural-language labels must be localized. If a diagram contains prose, supply localized diagram variants or a separate localized label layer.
- Preserve the same mathematical meaning, assumptions, domain, units, answer and rigor across languages. Keep test passages and target-language English exercises in English where translation would invalidate assessment; localize instructions and explanations.
- G−1 is a pedagogical target in EACH locale, not merely a grade metadata check. Use age-appropriate terminology and explain new concepts explicitly.
- Structural field-presence checks are necessary but insufficient. Native-language review, independent mathematical equivalence review and learner readability evidence are separate acceptance gates. Drafts cannot be marked qualified solely because all keys exist.

Audit of baseline `6bf59e4a30c93275fa5f728dcf4cf8cc9992a49a`: 772 canonical explanations and 6,479 localized field groups across 237 deep records, 15 staged geometry tasks, 35 methods and 100 prerequisites had all three nonempty values. 34 canonical formula-only/partly identical explanations were enriched with localized prose; one intermediate English-only colour label was localized. Other shared mathematical notation is permitted. This is not independent semantic or linguistic qualification. Simulator remains deferred.
