# ICP Scoring Methodology

## ICP definition

- Geography: United States
- Industry: Chemical Manufacturing
- Employee size: 11–50 and 51–200
- Business-fit intent: evidence that the company manufactures, formulates, or develops chemical products, rather than only distributing or reselling them.

## Component scoring

| Component | Points | Implementation |
|---|---:|---|
| Employee Size | 25 | 25 for 11–50 or 51–200 |
| Industry Fit | 25 | 25 for Chemical Manufacturing |
| Geography | 20 | 20 for United States |
| Business Fit | 15 | Qualified 15; Review 7.5; Disqualified 0; blank if not assessed |
| Data Completeness | 15 | Name 3; normalized domain 4; description 3; LinkedIn URL 3; city + state 2 |

## Total score

Total ICP Score = Employee Size Score + Industry Fit Score + Geography Score + Business Fit Score + Data Completeness Score.

The formula treats blank score components as zero for arithmetic, but the Priority Level logic checks Business Fit separately. A company without a business-fit assessment is labeled Review, not Low.

## Priority logic

1. If Business Fit is blank or unassessed → Review.
2. If Business Fit Score = 0 → Disqualified.
3. If Total ICP Score ≥ 80 → High.
4. If Total ICP Score ≥ 60 and < 80 → Medium.
5. Otherwise → Low.

## Interpretation and caveats

Because the source dataset was filtered to the target employee ranges, industry, and U.S. geography, the first three score components are expected to be the same for most or all records. They confirm fit against the sourcing criteria but provide little ranking separation within this dataset.

The most discriminating signal is Business Fit. However, only 20 companies were AI-qualified. Therefore, 180 companies remain in Review pending additional assessment. Do not describe those 180 as disqualified or low-fit.

The data completeness score measures field presence, not factual correctness.
