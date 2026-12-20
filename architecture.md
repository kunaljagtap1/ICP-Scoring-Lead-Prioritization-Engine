# Architecture Diagrams

## 1. End-to-end Clay workflow

```mermaid
flowchart TD
    A[Clay Find Companies] --> B[200 U.S. Chemical Manufacturing Companies]
    B --> C[Clean Company Names]
    C --> D[Normalize Website Domains]
    D --> E[Deduplicate by Normalized Domain]
    E --> F[Audit Company Data]
    F --> G[Company Dataset Ready]
    G --> H[AI Qualification Sample: 20 Companies]
    G --> I[Formula-Based ICP Scoring]
    H --> J[Extract Qualification Status]
    J --> K[Business Fit Score]
    I --> L[Employee Size Score]
    I --> M[Industry Fit Score]
    I --> N[Geography Score]
    I --> O[Data Completeness Score]
    K --> P[Total ICP Score]
    L --> P
    M --> P
    N --> P
    O --> P
    P --> Q[Priority Level]
    Q --> R[High / Medium / Low]
    Q --> S[Review]
    Q --> T[Disqualified]
```

## 2. Scoring and decision logic

```mermaid
flowchart TD
    A[Company Record] --> B[Calculate Size, Industry, Geography and Completeness]
    B --> C{Business Fit assessed?}
    C -->|No| R[Review]
    C -->|Yes| D{Business Fit Score = 0?}
    D -->|Yes| X[Disqualified]
    D -->|No| E[Sum Five Score Components]
    E --> F{Total ICP Score >= 80?}
    F -->|Yes| H[High]
    F -->|No| G{Total ICP Score >= 60?}
    G -->|Yes| M[Medium]
    G -->|No| L[Low]
```

## 3. Qualification coverage

```mermaid
flowchart LR
    A[200 Company Records] --> B[20 AI-Qualified Sample]
    A --> C[180 Not Yet AI-Assessed]
    B --> D[19 High Priority]
    B --> E[1 Disqualified]
    C --> F[180 Review]
```

> The diagram reflects the reported final distribution. The 20-company AI sample included the 19 High-priority companies and one Disqualified company. The 180 unassessed companies remain in Review.
