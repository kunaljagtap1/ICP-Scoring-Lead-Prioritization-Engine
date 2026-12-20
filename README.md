# ICP Scoring & Lead Prioritization Engine

A no-code GTM Engineering project built in Clay to source, clean, qualify, score, and prioritize a dataset of 200 U.S. chemical-manufacturing companies.

> **Project status:** Core workflow completed in Clay. Documentation and final evidence capture are the remaining portfolio tasks.

## Project overview

The goal was to create a repeatable company-level ICP scoring workflow that turns a raw company list into a prioritized account list.

The workflow uses:
- **Clay** for company sourcing, data preparation, qualification, and formula-based scoring.
- **Formula columns** for deterministic scoring and priority assignment.
- **AI qualification on a limited 20-company sample** to assess business fit without consuming credits on the full dataset.

This is a company-level prioritization project. It does not include contact sourcing or email enrichment.

## Dataset and ICP

| Attribute | Target |
|---|---|
| Geography | United States |
| Industry | Chemical Manufacturing |
| Employee size | 11–50 and 51–200 |
| Dataset size | 200 companies |

The business-fit assessment aimed to distinguish actual chemical manufacturers, formulators, or developers from companies whose industry label or description alone did not establish that fit.

## Workflow

1. Source 200 U.S. chemical-manufacturing companies in Clay.
2. Clean company names and normalize website domains.
3. Check for duplicate normalized domains. The deduplication check returned zero duplicates.
4. Audit important fields, retaining descriptions and LinkedIn company URLs for later review.
5. Run AI qualification on a 20-company sample only.
6. Extract the qualification status into a separate field.
7. Create formula-based scoring columns.
8. Calculate a total ICP score and assign a priority status.
9. Review exceptions and preserve unassessed companies as Review rather than treating them as confirmed poor-fit accounts.

See [the architecture diagrams](docs/architecture.md) and [the scoring methodology](docs/scoring-methodology.md).

## Scoring model

| Component | Maximum points | Rule |
|---|---:|---|
| Employee Size Score | 25 | 11–50 or 51–200 employees |
| Industry Fit Score | 25 | Chemical Manufacturing |
| Geography Score | 20 | United States |
| Business Fit Score | 15 | Qualified = 15; Review = 7.5; Disqualified = 0; unassessed = blank |
| Data Completeness Score | 15 | Name 3; normalized domain 4; description 3; LinkedIn URL 3; city and state 2 |
| **Total ICP Score** | **100** | Sum of the five components |

### Priority rules

- **High:** Total score ≥ 80, provided business fit is not Disqualified and is assessed.
- **Medium:** Total score ≥ 60 and < 80, provided business fit is assessed and not Disqualified.
- **Low:** Total score < 60, provided business fit is assessed and not Disqualified.
- **Review:** Business fit is missing or not yet assessed.
- **Disqualified:** Business Fit Score = 0.

A blank Business Fit Score is not treated as zero. This prevents unassessed companies from being mislabeled as poor-fit leads.

## Results

Final counts reported from the Clay table:

| Priority status | Companies |
|---|---:|
| High | 19 |
| Medium | 0 |
| Low | 0 |
| Review | 180 |
| Disqualified | 1 |
| **Total** | **200** |

Additional observations:
- 20 companies received AI qualification.
- 180 companies were not AI-qualified and remain in Review.
- One AI-qualified company was classified as Disqualified.
- The 19 High-priority companies are the assessed, non-disqualified companies meeting the score threshold.

## Important limitations

1. **Limited AI sample:** AI qualification was run on 20 companies, not all 200. The 180 Review records are not confirmed poor-fit accounts; they need further business-fit assessment.
2. **Scoring distribution:** Employee size, industry, and geography scores are the same for all 200 records because the dataset was sourced using those ICP filters. These dimensions validate the filters but do not differentiate companies within this dataset.
3. **Data completeness:** All records received 15/15 in the implemented completeness formula. This indicates the checked fields were populated according to that formula; it does not independently validate their accuracy.
4. **Company-level scope:** No decision-maker sourcing, contact enrichment, or email verification is included in this project.
5. **Manual exception handling:** One qualification status was entered manually as Review after inspecting the original AI response because its extraction cell was out of date.

## Repository structure

```text
icp-scoring-lead-prioritization/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── scoring-methodology.md
│   └── publishing-checklist.md
├── assets/
│   ├── canva-carousel.md
│   └── screenshots/
│       └── README.md
└── linkedin-announcement.md
```

## Tools

- Clay
- Mermaid
- GitHub
- Canva
- LinkedIn

## Portfolio takeaway

This project demonstrates a practical no-code GTM workflow: structured company sourcing, data normalization, transparent ICP scoring, limited-sample AI qualification, exception handling, and account prioritization.

The key design decision was to preserve uncertainty: companies without a business-fit assessment remain in **Review** rather than being assigned an unsupported score.

---

**Author:** Kunal Jagtap  
**Project:** GTM Engineering Portfolio — Project 02
