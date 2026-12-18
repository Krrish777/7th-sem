---
type: "topic"
subject: "Data Science"
unit: 3
syllabus_topics:
  - "Data Requirements"
  - "Data Collection"
  - "Data Understanding"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Data Requirements, Data Collection and Data Understanding

> [!question] Likely question [predicted, not from a paper]
> "Explain the data requirements, data collection and data understanding stages of data science methodology." (14)
> "What is data understanding? Explain the techniques used to understand data with examples." (14)
>
> **For 7 marks write:** section 2, then sections 3–5 in brief with one example each, and the diagram in section 6.

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. The ten stages and their order follow John Rollins' *Foundational Methodology for Data Science* (IBM, 2015), which is where this syllabus's stage names come from. The running hospital example is the case study IBM uses to teach it.

## 1. Introduction
After the analytic approach is fixed, the team knows **what kind** of model it will build. The next three stages decide **what data** that model needs, **get** it, and **check** whether it is good enough. A useful comparison is cooking: the recipe is chosen (analytic approach), then the ingredients are listed (requirements), bought (collection) and inspected (understanding).

## 2. Definitions
> [!note] Definitions
> - **Data requirements:** identifying the data content, formats and sources needed to carry out the chosen analytic approach.
> - **Data collection:** gathering the required data from its sources, and deciding what to do about data that is missing or unavailable.
> - **Data understanding:** using descriptive statistics and visualisation to check whether the collected data is relevant, complete and of good quality.

## 3. Stage 3: Data requirements
The analytic approach decides the data. A decision tree for classification needs a table with one row per case and a known outcome column.

**Points to decide**
1. **Unit of analysis.** What one row represents. *Example:* in the CHF case, one row = one patient (not one hospital visit).
2. **Target variable.** The outcome to predict. *Example:* "readmitted within 30 days: yes/no".
3. **Inclusion and exclusion criteria.** Which cases belong. *Example:* include patients admitted for CHF in the past year; exclude patients who died in hospital, since they cannot be readmitted.
4. **Predictor variables.** What might explain the outcome. *Example:* age, gender, number of previous admissions, other diseases (diabetes, hypertension), medicines, length of stay.
5. **Format and granularity.** Structured, unstructured, how detailed. *Example:* diagnosis codes as structured fields; doctors' notes as text.
6. **Time window.** *Example:* events in the 12 months before discharge.

## 4. Stage 4: Data collection
**Sources**

| Source type | Description | Example |
|---|---|---|
| Internal databases | The organisation's own systems | Hospital admission records, billing |
| Transactional systems | Records of operations | Pharmacy dispensing records |
| Surveys / forms | Data collected on purpose | Patient discharge questionnaire |
| External / public data | Government, open data | National health statistics |
| Purchased data | From data vendors | Demographic data by postcode |
| Web and APIs | Scraped or requested | Weather data via an API |
| Sensors / IoT | Machine-generated | Wearable heart-rate monitors |

**Points in this stage**
- **Merge data from several sources.** *Example:* admission, pharmacy and lab databases are joined on patient ID.
- **Handle what cannot be obtained.** Either replace it or postpone it. *Example:* if outpatient data is not available, the first model is built without it and it is added later.
- **Respect privacy and access rules.** *Example:* patient names are removed and IDs are masked before analysis.
- **Collect enough data.** Small data gives unreliable models. *Example:* a few hundred CHF patients may be too few for a deep tree.

## 5. Stage 5: Data understanding
This stage answers: **is the data we collected representative of the problem, and can we trust it?**

**Techniques**
1. **Univariate statistics.** Mean, median, min, max, standard deviation for each column. *Example:* an age column with max = 999 reveals a data-entry code, not a real age.
2. **Frequency counts for categories.** *Example:* "gender" has values M, F, Male, female, so the categories must be standardised.
3. **Missing-value analysis.** Count blanks per column. *Example:* 40% of patients have no recorded weight, so weight may be dropped or imputed.
4. **Pairwise correlations.** Find variables that move together. *Example:* "number of medicines" and "number of diagnoses" are highly correlated, so one may be redundant.
5. **Visualisation.** Histograms for distributions, box plots for outliers, scatter plots for relationships. *Example:* a histogram shows most CHF patients are over 60.
6. **Class balance.** *Example:* only 15% of patients were readmitted, so the model must not simply predict "no" for everyone.
7. **Consistency checks.** *Example:* discharge date before admission date is an error.

**Loop back:** data understanding often shows that a requirement was missing or wrongly defined. *Example:* in the CHF case, the team found that the definition of "CHF admission" needed refining, and went back to the requirements stage.

## 6. How the three stages connect

> [!example] Draw this in the exam

```mermaid
flowchart TD
  AA["Analytic approach: classification"] --> DR["Data requirements: what columns and rows"]
  DR --> DC["Data collection: get data from sources"]
  DC --> DU["Data understanding: statistics and plots"]
  DU -->|"data good enough"| DP["Data preparation"]
  DU -->|"gaps found"| DR
```
Data understanding acts as a gate: the project moves to preparation only if the data passes; otherwise it loops back to requirements.

| Basis | Data requirements | Data collection | Data understanding |
|---|---|---|---|
| Question | What data is needed? | Where do we get it? | Is it good and relevant? |
| Activity | List variables, rows, format | Extract, merge, request | Statistics, plots, quality checks |
| Output | Data specification | Raw dataset | Quality report, insights |
| CHF example | Patient-level table, readmitted yes/no | Join admission + pharmacy + lab records | Find missing weights, class imbalance |
| Analogy | Writing the shopping list | Buying the ingredients | Checking they are fresh |

## 7. Data quality dimensions (use in any of the three stages)
| Dimension | Meaning | Example of a problem |
|---|---|---|
| Completeness | No important values missing | Blank blood-pressure field |
| Accuracy | Values are correct | Age recorded as 999 |
| Consistency | Same thing recorded the same way | "M" vs "Male" |
| Timeliness | Data is recent enough | 2010 records for a 2025 model |
| Validity | Values follow rules | Negative length of stay |
| Uniqueness | No duplicates | Same patient entered twice |

## 8. Conclusion
Data requirements, collection and understanding make sure the model is built on the right data. Requirements define the table the model needs; collection fills it from internal, external and web sources; understanding uses statistics and visualisation to test quality and relevance, and sends the team back if gaps are found. In the CHF case these stages produced a patient-level table with a clear readmission label and a list of quality problems for the preparation stage.

> [!tip] Remember
> - Requirements follow from the analytic approach: unit of analysis, target, predictors, inclusion criteria.
> - Collection: internal, external, purchased, web/API, sensors; merge on a common key; respect privacy.
> - Understanding: descriptive statistics, missing values, correlations, plots, class balance.
> - Understanding is a gate, and loops back to requirements when gaps appear.
> - Six quality dimensions: completeness, accuracy, consistency, timeliness, validity, uniqueness.
> - Cooking analogy: list → buy → inspect.

Previous: [[DS-U3-01 Data Science Methodology - Overview, Business Understanding and Analytic Approach]] · Next: [[DS-U3-03 Data Preparation and Modeling]] · [[DS - Home]]
