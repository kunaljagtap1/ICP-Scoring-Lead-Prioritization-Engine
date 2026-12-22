# ICP Scoring & Lead Prioritization Engine

> A no-code account qualification system built in Clay to score and prioritize a 200-company U.S. chemical-manufacturing dataset while preserving uncertainty for unassessed records.

## Overview
The project converts a broad company list into a structured account-prioritization dataset. It combines firmographic filters, data-quality checks, a limited AI business-fit assessment and deterministic formula scoring.

The central design principle is **do not confuse missing qualification with poor fit**. Companies without an AI business-fit assessment remain in Review rather than being silently scored as disqualified.

## Business problem
A company list sourced from an industry filter can still contain businesses with different operating models and degrees of relevance. GTM teams need a transparent way to apply an ICP, inspect business fit, account for data completeness and decide which records deserve further research.

## Target ICP and dataset

| Attribute | Target |
|---|---|
| Geography | United States |
| Industry | Chemical Manufacturing |
| Employee bands | 11–50 and 51–200 |
| Dataset | 200 companies |
| AI business-fit sample | 20 companies |

## Solution architecture

~~~mermaid
flowchart TD
 A["Clay: Find Companies"] --> B["200 U.S. chemical manufacturers"]
 B --> C["Preserve raw source table"]
 C --> D["Clean names and normalize domains"]
 D --> E["Duplicate and completeness checks"]
 E --> F["AI business-fit assessment: 20-row sample"]
 F --> G["Extract qualification status"]
 G --> H["Formula-based score components"]
 H --> I["Total ICP score"]
 I --> J["Priority assignment"]
 J --> K["High / Medium / Low / Review / Disqualified"]
~~~

## GTM workflow
1. Source 200 U.S. chemical-manufacturing companies in Clay.
2. Preserve the original source table and work in a separate table.
3. Clean company names and normalize website domains.
4. Check normalized domains for duplicates; the check returned zero duplicates.
5. Review important company fields, including description and LinkedIn URL.
6. Run AI business-fit qualification on 20 companies only.
7. Convert qualification output into a structured business-fit score.
8. Calculate the total ICP score using formula columns.
9. Assign priority while keeping unassessed companies in Review.
10. Review the final distribution and exceptions.

## Scoring methodology

| Component | Maximum | Implemented rule |
|---|---:|---|
| Employee Size Score | 25 | Target employee bands |
| Industry Fit Score | 25 | Chemical Manufacturing |
| Geography Score | 20 | United States |
| Business Fit Score | 15 | Qualified 15; Review 7.5; Disqualified 0; unassessed blank |
| Data Completeness Score | 15 | Name, domain, description, LinkedIn URL, city/state presence |
| **Total** | **100** | Sum of component scores |

### Priority logic
- **High:** total score ≥ 80 for assessed, non-disqualified records.
- **Medium:** total score ≥ 60 and below 80 for assessed, non-disqualified records.
- **Low:** below 60 for assessed, non-disqualified records.
- **Review:** business fit not assessed.
- **Disqualified:** Business Fit Score is 0.

## Results

| Priority | Companies |
|---|---:|
| High | 19 |
| Medium | 0 |
| Low | 0 |
| Review | 180 |
| Disqualified | 1 |
| **Total** | **200** |

Twenty companies received AI qualification. The remaining 180 were not assessed and remain in Review. One assessed company was disqualified; 19 assessed companies were High priority.

## What makes the system useful
- Makes ICP criteria explicit.
- Separates deterministic firmographic scoring from AI-assisted business-fit assessment.
- Keeps unassessed records distinct from confirmed poor-fit records.
- Makes scoring rules explainable and auditable.
- Supports staged enrichment under a limited credit budget.

## Limitations and assumptions
- AI qualification covered 20 of 200 companies, not the full dataset.
- The 180 Review companies are unassessed, not confirmed poor-fit accounts.
- Size, industry and geography scores were identical across the dataset because the source filters already constrained those attributes. They therefore do not differentiate accounts within this cohort.
- The data-completeness formula measures field presence, not factual accuracy.
- No contact sourcing, email enrichment or outreach campaign was included.
- The score is a prioritization aid, not a validated prediction of purchase intent or revenue.

## Tools
Clay for sourcing, cleanup, AI qualification and formula scoring; Mermaid for architecture; GitHub for documentation; Canva and LinkedIn for portfolio communication.

## Repository guide
- [Architecture](architecture.md)
- [Scoring methodology](scoring-methodology.md)
- [Decision logic](docs/decision-logic.md)
- [Publishing checklist](publishing-checklist.md)

## Future improvements
1. Expand business-fit research beyond the initial 20-company sample.
2. Add explicit evidence/source fields to qualification records.
3. Review whether scoring weights differentiate accounts effectively.
4. Add exclusion reasons and manual-review outcomes.
5. Connect qualified accounts to persona discovery and CRM handoff.

---
**Project:** GTM Engineering Portfolio — Project 02