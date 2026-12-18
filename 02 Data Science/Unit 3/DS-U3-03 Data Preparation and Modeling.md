---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 3
syllabus_topics:
  - "data Preparation"
  - "Modeling"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Data Preparation and Modeling

> [!question] Likely question [predicted, not from a paper]
> "Explain data preparation in data science methodology. Why is it the most time-consuming stage?" (14)
> "Explain the modeling stage of data science methodology. Differentiate descriptive and predictive models." (14)
>
> **For 7 marks write:** sections 2, 3 (the main tasks with an example each) and the diagram in section 4; for modeling, sections 5–6.

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. The ten stages and their order follow John Rollins' *Foundational Methodology for Data Science* (IBM, 2015), which is where this syllabus's stage names come from. The running hospital example is the case study IBM uses to teach it.

## 1. Introduction
Raw data is rarely ready for a model: values are missing, codes are inconsistent and the useful signals are hidden in many tables. **Data preparation** turns raw data into one clean table. **Modeling** then fits a model to that table. Practitioners commonly say preparation takes most of a project's time (often quoted as 70–90%), which is why it gets its own stage.

## 2. Definitions
> [!note] Definitions
> - **Data preparation:** cleaning, integrating, transforming and selecting data so that it is in the form the modeling technique needs.
> - **Modeling:** applying a statistical or machine-learning technique to the prepared data to build a **descriptive** or **predictive** model that answers the business question.

## 3. Stage 6: Data preparation
**Main tasks**
1. **Handling missing values.** Delete the row, fill with mean/median/mode (imputation), or add a "missing" flag. *Example:* missing weight for 5% of patients is filled with the median weight of patients of the same sex and age group.
2. **Removing duplicates.** *Example:* a patient entered twice after a system migration is kept once.
3. **Correcting invalid values and outliers.** *Example:* age = 999 is set to missing; a length of stay of 400 days is checked against the source.
4. **Standardising formats and categories.** *Example:* "M", "Male" and "male" become "M"; all dates become YYYY-MM-DD.
5. **Integrating (merging) data.** Join tables on a common key and aggregate to the unit of analysis. *Example:* many pharmacy rows per patient are rolled up into "number of medicines" per patient.
6. **Transforming data.** Normalisation or scaling (min–max, z-score), log transform of skewed values, encoding categories as numbers (one-hot encoding). *Example:* income ranging from 10,000 to 10,00,000 is scaled to 0–1 so it does not dominate distance-based models.
7. **Feature engineering.** Create new, more useful variables from existing ones. *Example:* "number of admissions in the last 6 months" or "has both diabetes and hypertension". Good features often improve a model more than a better algorithm.
8. **Text to structured data.** *Example:* doctors' notes are searched for words such as "shortness of breath" and turned into yes/no columns.
9. **Feature selection and sampling.** Drop redundant columns, balance classes. *Example:* one of two highly correlated columns is dropped; readmitted cases are over-sampled.
10. **Splitting the data.** Training set to build the model, test set to evaluate it. *Example:* 70% training, 30% test.

> [!example] Draw this in the exam

```mermaid
flowchart TD
  R["Raw data from<br/>many tables"]:::inp --> C["Clean: missing values,<br/>duplicates, errors"]:::pro
  C --> I["Integrate: join and<br/>aggregate per patient"]:::pro
  I --> T["Transform:<br/>scale, encode, log"]:::pro
  T --> F["Feature engineering<br/>and selection"]:::pro
  F --> S["Split: training<br/>and test sets"]:::pro
  S --> M["Ready for modeling"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read top to bottom: each step makes the data closer to the one clean table that the model needs.

**Handling missing values (task 1) as a decision:**

```mermaid
flowchart TD
  MV["Column has<br/>missing values"]:::bad --> Q1{"Only a few<br/>rows affected?"}:::dec
  Q1 -->|"yes"| DEL["Delete those rows"]:::out
  Q1 -->|"no"| Q2{"Numeric<br/>column?"}:::dec
  Q2 -->|"yes"| MEAN["Impute mean<br/>or median"]:::out
  Q2 -->|"no"| MODE["Impute mode or add<br/>a missing flag"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Ask the two orange questions in order; each green box is one of the three remedies listed in task 1.

## 4. Why preparation takes the most time
- **Data comes from many systems** with different keys and formats. *Example:* lab results use a lab ID that must be mapped to patient ID.
- **Quality problems are found one by one.** *Example:* fixing one date format reveals another.
- **Feature engineering is a creative, repeated process.** *Example:* the team tries several definitions of "frequent visitor" before one helps.
- **Mistakes here spread to every later stage** ("garbage in, garbage out"). *Example:* duplicated readmitted patients would make the model look more accurate than it is.

```mermaid
flowchart TD
  subgraph W ["Why it is slow"]
  direction TB
  w1["Many systems,<br/>different keys"] ~~~ w2["Problems found<br/>one by one"] ~~~ w3["Feature engineering<br/>is trial and error"] ~~~ w4["Errors spread:<br/>garbage in, garbage out"]
  end
  W --> L["Preparation is the<br/>longest stage"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The four red-flag reasons stack up into the longest stage of the project.

## 5. Stage 7: Modeling
**Steps**
1. **Choose candidate algorithms** that fit the analytic approach. *Example:* for classification, decision tree, logistic regression, random forest.
2. **Train on the training set.** The algorithm learns the relationship between predictors and target. *Example:* the decision tree learns splits such as "previous admissions > 2".
3. **Tune parameters.** *Example:* the maximum depth of the tree, or the **relative cost** of a missed readmission versus a false alarm. In the CHF case the team built several trees with different cost settings, because missing a high-risk patient (false negative) is worse than an unnecessary follow-up call.
4. **Validate and compare** on data not used for training (validation set or cross-validation). *Example:* 5-fold cross-validation gives an average accuracy for each tree.
5. **Iterate with data preparation.** Modeling often shows a feature is missing or wrongly built, so the team returns to stage 6.

```mermaid
flowchart TD
  C["Choose candidate<br/>algorithms"]:::inp --> TR["Train on the<br/>training set"]:::pro
  TR --> TU["Tune parameters:<br/>depth, cost"]:::pro
  TU --> V["Validate:<br/>5-fold cross-validation"]:::pro
  V --> D{"Good enough?"}:::dec
  D -->|"no: feature missing"| P["Back to data<br/>preparation"]:::bad
  P --> TR
  D -->|"yes"| E["Best model goes<br/>to evaluation"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The red loop is the preparation-modeling iteration shown with a dotted arrow in the ten-stage cycle.

![[k-fold-cross-validation.png|420]]
*Figure: k-fold cross-validation: the data is cut into k parts; each iteration holds out a different part as the test fold and trains on the rest, and the k scores are averaged. Credit: Gufosowa, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:K-fold_cross_validation_EN.svg.*

**Types of model**

| Basis | Descriptive model | Predictive model |
|---|---|---|
| Purpose | Explain what is in the data | Predict an unknown or future value |
| Target variable | Not needed | Needed (labelled data) |
| Learning type | Mostly unsupervised | Supervised |
| Techniques | Clustering, association rules, summary statistics | Classification, regression |
| Output | Groups, rules, patterns | Predicted class / probability / number |
| Example | Group CHF patients into 3 profiles | Predict readmission yes/no for a new patient |

```mermaid
flowchart TD
  M["Types of model"]:::inp --> D
  M --> P
  subgraph D ["Descriptive"]
  direction TB
  d1["Clustering"] ~~~ d2["Association<br/>rules"] ~~~ d3["Summary<br/>statistics"]
  end
  subgraph P ["Predictive"]
  direction TB
  p1["Classification"] ~~~ p2["Regression"] ~~~ p3["Random<br/>forest"]
  end
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Two families: the left one describes patterns, the right one predicts a labelled outcome.

**Common modeling techniques**

| Technique | Type | Example use |
|---|---|---|
| Linear regression | Predictive, number | Predict length of stay |
| Logistic regression | Predictive, class with probability | Probability of readmission |
| Decision tree | Predictive, interpretable rules | "Age > 60 and admissions > 2 → high risk" |
| Random forest | Predictive, many trees | More accurate readmission risk |
| k-means clustering | Descriptive | Patient segments |
| Association rules | Descriptive | Medicines often prescribed together |

![[decision-tree-titanic.png|420]]
*Figure: a real decision tree (Titanic survival): each internal node is a yes/no test on one variable and each leaf gives the predicted class with its probability, which is exactly the kind of readable rule path the CHF team wanted. Credit: Stephen Milborrow, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:CART_tree_titanic_survivors.png.*

## 6. Training set vs test set
```mermaid
flowchart TD
  DATA["Prepared data 100%"]:::inp --> TR["Training set 70%"]:::pro
  DATA --> TE["Test set 30%<br/>kept aside"]:::pro
  TR --> MOD["Fit model"]:::pro
  MOD --> EV["Evaluate on test set"]:::out
  TE --> EV
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The test set is kept aside so that the evaluation measures performance on data the model has never seen; otherwise the score is too optimistic (**overfitting**).

![[overfitting.png|420]]
*Figure: overfitting: the green boundary bends around every training point and scores perfectly on training data, while the smoother black boundary will do better on new data such as the test set. Credit: Chabacano, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Overfitting.svg.*

## 7. Conclusion
Data preparation converts raw, scattered, imperfect data into a single clean, well-featured table, and is usually the longest stage. Modeling chooses algorithms suited to the analytic approach, trains them on the training set, tunes them and compares them, and often loops back to preparation. In the CHF case, preparation built one row per patient with features like previous admissions, and modeling produced decision trees tuned for the higher cost of missing a high-risk patient.

> [!tip] Remember
> - Preparation tasks: missing values, duplicates, errors, standardise, integrate, transform, feature engineering, select, split.
> - Preparation is the longest stage; "garbage in, garbage out".
> - Feature engineering often helps more than a better algorithm.
> - Modeling: choose → train → tune → validate → iterate with preparation.
> - Descriptive (no target, clustering) vs predictive (target, classification/regression).
> - Keep a test set apart to detect overfitting.

Previous: [[DS-U3-02 Data Requirements, Data Collection and Data Understanding]] · Next: [[DS-U3-04 Evaluation, Deployment and Feedback]] · [[DS - Home]]
