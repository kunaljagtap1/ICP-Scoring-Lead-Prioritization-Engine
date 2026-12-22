# Decision Logic

## Qualification states

| State | Meaning | Score treatment |
|---|---|---:|
| Qualified | AI sample assessment indicates business fit | 15 |
| Review | Partial or uncertain fit requiring human review | 7.5 |
| Disqualified | Assessment indicates the company does not fit | 0 |
| Unassessed | No AI business-fit assessment was run | Blank |

## Priority assignment
- Disqualified records are separated from other priorities.
- Unassessed records remain Review.
- Assessed, non-disqualified records are classified by total score.

## Why Review is important
A blank business-fit score means the workflow does not have an assessment. It does not mean the company has zero fit. This prevents missing data from being converted into a negative decision.

## Review checklist
1. Inspect the company description and actual business model.
2. Check whether the company manufactures, formulates or develops relevant chemical products.
3. Capture evidence and source context.
4. Assign Qualified, Review or Disqualified.
5. Recalculate priority only after the qualification state is known.
