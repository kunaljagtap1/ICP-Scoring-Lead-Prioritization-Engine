# System Architecture

## End-to-end workflow

~~~mermaid
flowchart TD
 A["Clay company discovery"] --> B["Raw company table"]
 B --> C["Working company table"]
 C --> D["Clean names"]
 D --> E["Domain normalization"]
 E --> F["Duplicate / completeness QA"]
 F --> G["20-row AI qualification sample"]
 G --> H["Business Fit Score"]
 H --> I["Deterministic score components"]
 I --> J["Total ICP Score"]
 J --> K["Priority Level"]
 K --> L["Review and prioritized accounts"]
~~~

## Data architecture

~~~mermaid
flowchart LR
 subgraph SOURCE["Source data"]
  A["Find Companies"]
  B["Raw company table"]
 end
 subgraph PROCESS["Preparation and qualification"]
  C["Clean names"]
  D["Normalized domain"]
  E["AI business-fit sample"]
 end
 subgraph OUTPUT["Scoring and output"]
  F["Score components"]
  G["Total ICP score"]
  H["Priority"]
 end
 A --> B --> C --> D --> E --> F --> G --> H
~~~

## Scoring flow

~~~mermaid
flowchart TD
 A["Company record"] --> B{"Business fit assessed?"}
 B -- "No" --> C["Review"]
 B -- "Yes" --> D{"Disqualified?"}
 D -- "Yes" --> E["Disqualified"]
 D -- "No" --> F["Calculate total score"]
 F --> G{"Score >= 80?"}
 G -- "Yes" --> H["High"]
 G -- "No" --> I{"Score >= 60?"}
 I -- "Yes" --> J["Medium"]
 I -- "No" --> K["Low"]
~~~
