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


## Supervised Learning

```mermaid
flowchart LR
    subgraph Known_In [KNOWN]
        direction TB
        I((Input)) ~~~ I_desc["INPUT VARIABLES,<br/>INDEPENDENT VARIABLES,<br/>FEATURES"]
    end
    subgraph Unknown_Fn [UNKNOWN]
        direction TB
        F[Function]
    end
    subgraph Known_Out [KNOWN]
        direction TB
        O((Output)) ~~~ O_desc["OUTPUT VARIABLES, TARGET,<br/>DEPENDENT VARIABLE, LABELS"]
    end

    I --> F --> O

    style I_desc fill:none,stroke:none
    style O_desc fill:none,stroke:none
```

### Overview

| Component | Status | Terminology |
| :--- | :--- | :--- |
| **Input** | Known | Input Variables, Independent Variables, Features (`X`) |
| **Function** | Unknown | Mapping Function / Model (`f(X)`) |
| **Output** | Known | Output Variables, Target, Dependent Variable, Labels (`Y`) |

### Key Breakdown

* **Input** *(Known)*
  * **Also known as:** Input Variables, Independent Variables, Features.
  * **Role:** The observed data fed into the model.

* **Function** *(Unknown)*
  * **Role:** The underlying relationship or mapping rule (`Y = f(X)`) that the learning algorithm approximates from the known input-output pairs.

* **Output** *(Known)*
  * **Also known as:** Output Variables, Target, Dependent Variable, Labels.
  * **Role:** The ground-truth answers used to train and evaluate the function.

### Linear Regression: the Mother of all ML Algorithms
Linear regression is a supervised machine learning algorithm that predicts a continuous numeric output from one or more input features by fitting a **straight line** (or hyperplane)

### Logistic Regression

### K Nearest Neighbors Algorithm (KNN)
This one can be used for both **Regression** and **Classification**.

Non-Parametric Algorithm

### Support Vector Machine (SVM)
* Draw decision boundary



## Unsupervised Learning
* unlabeled data
* trying to find potential clustering


### K-Means Clustering
* `k` is a hyperparameter, stands for the number of clusters

### Principal Component Analysis (PCA)


## Appendix:
scikit-learn machine learning algorithms cheat sheet

![](../../assets/images/scikit-learn_machine_learning_algos_cheat_sheet_cleaned.png)