# SAT audit R9–R12 — partial qualification

Baseline: `937c38192f90c293ea1d7e5fa41134dcfe559601`. Scope: all SAT bank and deep lesson files, not the whole school mathematics/general English bank. Results from executed ad hoc structural checks, not independent editorial review.

| Metric | Baseline | After increment |
|---|---:|---:|
| Canonical SAT Math | 166 | 178 |
| Canonical SAT RW | 40 | 46 |
| Linked lessons | 206 | 224 |
| Math skill × L1–L5 cells | 53/100 | 64/100 |
| RW skill × L1–L5 cells | 20/50 | 26/50 |
| Total occupied cells | 73/150 | 90/150 |
| Main steps | 609 | 673 |
| MCQ rationales | 576 | 612 |
| Paired transfer practice (separate) | 6 | 9 |

Correction to cell calculation: R11 nonlinear_one L5 was already occupied before this increment; the other three R11 cells were empty. R9 fills eight Math cells; R10 fills six RW cells. Thus 53+8+3=64 Math and 20+6=26 RW. Difficulty is editorial and not calibrated to SAT scoring.

## Baseline observations
- 166 Math records: 3403 localized field groups checked, zero structural errors, 28 V1 lessons and 138 V2 lessons; 11 lessons with fewer than three main steps; seven missing MCQ option snapshots.
- 40 RW records: 586 localized field groups checked, zero structural errors; 18 lessons with fewer than three analysis steps. Step count is a review signal, not a sufficient quality metric.
- No automated proof of correctness, semantic uniqueness, or language quality. Bank remains draft.
- The baseline audit split Math and RW due to tool call limits. No independent exam-score estimate.

## Remediation and increment
- Seven missing MCQ option snapshots restored in `sat_math_deep_legacy.json` and `sat_math_deep_r1.json` (commits 38abaee, a288e8e).
- R9: eight statistics items (26 main steps).
- R10: six RW items (21 analysis steps and 24 choice reviews).
- R11: four combined L5 math items (17 steps).
- R12: three paired learning-only transfer exercises (11 steps), not canonical bank or independent reserve.
- Exact-content incremental audit at `9be2a99b4ce6bb2569f7bec8f45cb357855ed895`: 18 item/lesson pairs, 18 unique new family IDs, 384 localized field groups including transfer fields, 36 choice rationales, 64 primary steps, 3 transfer items and 11 steps. Zero structural errors; answer keys matched separately reviewed expected values. Not independent expert qualification.
- Editorial difficulty L1–L5 after increment: 10/30/116/51/17. Full proposed +300 expansion remains incomplete.
- Prior inventory 989 canonical items +18 = 1007 (771 school math, 224 SAT, 12 General English); deep sidecars 374 school math +224 SAT=598. These project totals use prior school inventory; not a fresh whole-project recount.

## Open work
V1 migration needs authored, non-redundant why fields (not duplicate text). Review 29 short baseline lessons individually, add independent checks and context-specific misconceptions as warranted. Complete missing 60 skill-level cells, prioritize underrepresented statistical claims and RW, strengthen transfer and geometry models. Check cross-file family semantic overlap, render SVGs, native-speaker and student readability review. No CI executed, no simulator implementation, no release admission.
