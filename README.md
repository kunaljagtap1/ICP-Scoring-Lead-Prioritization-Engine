# ICP Scoring & Lead Prioritization Engine

A no-code account-scoring workflow built in Clay to qualify a 200-company U.S. chemical-manufacturing list.

The important design choice in this project is how it handles missing assessments: a company that has not been reviewed for business fit stays in **Review**. It is not automatically treated as a poor-fit account.

## The problem

A list created from industry and employee-size filters can still contain companies with very different business models. For this use case, a chemical distributor or reseller is not necessarily the same kind of prospect as a company that manufactures, formulates or develops chemical products.

I wanted a scoring process that made the target criteria visible, separated fixed firmographic checks from business-fit research, and showed which records still needed a human decision.

## Target profile and dataset

| Attribute | Scope |
|---|---|
| Geography | United States |
| Industry | Chemical Manufacturing |
| Employee bands | 11–50 and 51–200 |
| Companies sourced | 200 |
| AI business-fit assessments | 20 |

The 20-company assessment was a sample, not a full-dataset qualification run.

## Workflow

```mermaid
flowchart TD
    A["Clay: Find Companies"] --> B["200 U.S. chemical manufacturers"]
    B --> C["Preserve source table"]
    C --> D["Clean names and normalize domains"]
    D --> E["Check duplicates and data completeness"]
    E --> F["Assess business fit for 20 companies"]
    E --> G["Calculate deterministic score fields"]
    F --> H["Business-fit status and score"]
    G --> I["Total ICP score"]
    H --> I
    I --> J["Apply priority rules"]
    J --> K["High / Medium / Low / Review / Disqualified"]
```

## How it works

1. **Source the companies.** I used Clay's Find Companies workflow to create a list of 200 U.S. chemical-manufacturing companies in the selected employee bands.
2. **Keep the original records.** The raw table was preserved, and cleanup was done in a separate working table.
3. **Normalize the company data.** Company names were cleaned and website domains were standardized.
4. **Check data quality.** Normalized domains were checked for duplicates; the 200-row check returned no duplicate domains. Key company fields were also reviewed.
5. **Assess business fit.** AI-assisted research was run on 20 companies to distinguish manufacturers and product developers from businesses whose main activity was distribution or resale.
6. **Calculate the score.** Formula columns combine the business-fit result with employee size, industry, geography and data completeness.
7. **Assign a status.** The priority logic keeps unassessed companies in Review and separates confirmed disqualifications from low scores.

## Scoring model

| Component | Maximum | Implemented rule |
|---|---:|---|
| Employee size | 25 | Target employee bands |
| Industry fit | 25 | Chemical Manufacturing |
| Geography | 20 | United States |
| Business fit | 15 | Qualified: 15; Review: 7.5; Disqualified: 0; unassessed: blank |
| Data completeness | 15 | Name, domain, description, LinkedIn URL, city/state presence |
| **Total** | **100** | Sum of the component scores |

### Priority rules

- **High:** total score of 80 or above, for assessed and non-disqualified records.
- **Medium:** total score from 60 to 79, for assessed and non-disqualified records.
- **Low:** total score below 60, for assessed and non-disqualified records.
- **Review:** business fit has not been assessed.
- **Disqualified:** business-fit assessment returned a score of 0.

An unassessed business-fit field is not the same as a zero business-fit score. This distinction is built into the priority logic.

See [Scoring methodology](scoring-methodology.md) and [Decision logic](docs/decision-logic.md).

## Results

| Priority | Companies |
|---|---:|
| High | 19 |
| Medium | 0 |
| Low | 0 |
| Review | 180 |
| Disqualified | 1 |
| **Total** | **200** |

Only 20 companies received the AI-assisted business-fit assessment: 19 were classified High and one was Disqualified. The remaining 180 were not assessed and remain in Review.

The result should therefore be read as a small assessed sample plus a larger review queue, not as a completed ranking of all 200 companies.

## An important scoring caveat

The source list was already filtered to the target geography, industry and employee bands. As a result, the employee-size, industry and geography components were the same across most or all records. They confirm that the source filters match the ICP, but they do little to separate one company from another in this particular dataset.

The data-completeness component measures whether fields are present. It does not verify whether those fields are factually correct.

## What this project demonstrates

- Translating an ICP into explicit qualification fields.
- Combining fixed formula-based checks with AI-assisted business research.
- Keeping unassessed records separate from disqualified accounts.
- Making scoring rules visible instead of hiding them in a single priority label.
- Managing research coverage within a limited enrichment budget.

## Limitations

- Business-fit assessment covered 20 of the 200 companies.
- The 180 Review records are unassessed, not confirmed poor-fit accounts.
- The score is a prioritization aid; it has not been validated against buying intent, conversion or revenue outcomes.
- Data completeness measures field presence, not data accuracy.
- No contact discovery, email enrichment or outbound campaign was included.

## Next improvements

1. Extend business-fit research to more companies in controlled batches.
2. Store source URLs and short evidence notes with each assessment.
3. Review the scoring weights now that the source filters make several components non-differentiating.
4. Record manual-review outcomes and clear disqualification reasons.
5. Connect qualified accounts to persona discovery and a documented CRM handoff.

## Repository guide

- [Architecture diagrams](architecture.md)
- [Scoring methodology](scoring-methodology.md)
- [Detailed architecture notes](docs/architecture.md)
- [Decision logic](docs/decision-logic.md)
- [Publishing checklist](publishing-checklist.md)

---

**Project 02 · GTM Engineering Portfolio**
