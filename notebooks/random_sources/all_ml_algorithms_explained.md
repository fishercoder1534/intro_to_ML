This is my notes as I watch this video: https://www.youtube.com/watch?v=E0Hmnixke2g

----------
# Classical Machine Learning

```mermaid
flowchart TD
    CML[Classical Machine Learning] -->|Task Driven| SL["Supervised Learning<br/>(Pre Categorized Data)"]
    CML -->|Data Driven| UL["Unsupervised Learning<br/>(Unlabelled Data)"]
```

## Overview

| Paradigm | Approach | Input Data Type |
| :--- | :--- | :--- |
| **Supervised Learning** | Task Driven | Pre-Categorized Data (Labelled) |
| **Unsupervised Learning** | Data Driven | Unlabelled Data |

## Key Breakdown

* **Supervised Learning** *(Task Driven)*
    * **Data:** Uses **Pre-Categorized Data** (labeled examples with known outputs).
    * **Goal:** Learn a mapping from inputs to known target labels to perform specific tasks (such as classification or regression).

* **Unsupervised Learning** *(Data Driven)*
    * **Data:** Uses **Unlabelled Data** (raw inputs without predefined categories).
    * **Goal:** Discover hidden patterns, groupings, or underlying structure directly from the data (such as clustering or dimensionality reduction).
