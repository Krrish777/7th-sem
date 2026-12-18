---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 3
syllabus_topics:
  - "Data Science Methodology: Business Understanding, Analytic Approach"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Data Science Methodology - Overview, Business Understanding and Analytic Approach

> [!question] Likely question [predicted, not from a paper]
> "What is data science methodology? Explain its stages with a neat diagram." (14)
> "Explain the business understanding and analytic approach stages of data science methodology with an example." (14)
>
> **For 7 marks write:** sections 2, 3 (the diagram) and 4, plus one line on each stage from the table in section 3.

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. The ten stages and their order follow John Rollins' *Foundational Methodology for Data Science* (IBM, 2015), which is where this syllabus's stage names come from. The running hospital example is the case study IBM uses to teach it.

## 1. Introduction
Most data science projects that fail do not fail because the algorithm was weak. They fail because the team answered the wrong question, used the wrong data, or built a model nobody could use. A **methodology** is a fixed sequence of questions that stops this from happening. It tells the team what to ask at each step before moving to the next.

![[data-science-process.png|420]]
*Figure: the general data science process: raw data is collected, processed, explored, modelled, and turned into a data product or a report that feeds decisions; every methodology, IBM's included, refines this loop. Credit: Farcaster at English Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Data_visualization_process_v1.png.*

## 2. Definition
> [!note] Definition
> **Data science methodology** is an iterative, step-by-step framework that guides a data scientist from a business problem to a deployed solution. It consists of ten stages: business understanding, analytic approach, data requirements, data collection, data understanding, data preparation, modeling, evaluation, deployment and feedback. (Rollins, IBM)

**Features**
- **It is problem-driven.** Every step starts from the business question, not from the data or the tool. *Example:* "reduce patient readmissions" comes first; "let's try a neural network" never comes first.
- **It is iterative.** Several stages loop back. *Example:* data understanding often reveals that the data requirements were incomplete, so the team goes back.
- **It is independent of tools.** The same steps apply in Python, R or SPSS. *Example:* a decision tree built in R or in scikit-learn passes through the same evaluation stage.
- **Each stage answers one question.** This makes progress checkable. *Example:* the analytic approach stage is finished when the team can say "this is a classification problem".

## 3. The ten stages

> [!example] Draw this in the exam
> The cycle below is the most important diagram of Unit III. Draw it in every Unit III answer.

```mermaid
flowchart TD
  BU["1 Business<br/>Understanding"]:::inp --> AA["2 Analytic<br/>Approach"]:::dec
  AA --> DR["3 Data<br/>Requirements"]:::pro
  DR --> DC["4 Data<br/>Collection"]:::pro
  DC --> DU["5 Data<br/>Understanding"]:::pro
  DU --> DP["6 Data<br/>Preparation"]:::pro
  DP --> MO["7 Modeling"]:::pro
  MO --> EV["8 Evaluation"]:::dec
  EV --> DE["9 Deployment"]:::out
  DE --> FB["10 Feedback"]:::out
  FB --> BU
  DU -.-> DR
  MO -.-> DP
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The solid arrows are the main path. The dotted arrows are the two most common loops back: data understanding → data requirements, and modeling → data preparation. Feedback restarts the cycle.

| Stage | Question it answers | Output |
|---|---|---|
| 1. Business understanding | What is the problem to solve? | Clear objective and success criteria |
| 2. Analytic approach | How can data answer it? | Type of model (classification, regression, clustering…) |
| 3. Data requirements | What data is needed? | List of variables, format, time period |
| 4. Data collection | Where does the data come from? | Raw dataset |
| 5. Data understanding | Is the data representative and of good quality? | Statistics, plots, quality report |
| 6. Data preparation | How must the data be cleaned and shaped? | Modelling-ready table |
| 7. Modeling | Which model answers the question? | Trained model(s) |
| 8. Evaluation | Does the model really answer the question? | Accuracy, ROC, business check |
| 9. Deployment | Can the business use it? | Model in production |
| 10. Feedback | How can it be improved? | Lessons and new requirements |

The stages fall into four groups: **problem** (1–2), **data** (3–6), **model** (7–8) and **use** (9–10).

```mermaid
flowchart TD
  G1["PROBLEM<br/>1 Business understanding<br/>2 Analytic approach"]:::inp --> G2["DATA<br/>3 Requirements · 4 Collection<br/>5 Understanding · 6 Preparation"]:::pro
  G2 --> G3["MODEL<br/>7 Modeling<br/>8 Evaluation"]:::dec
  G3 --> G4["USE<br/>9 Deployment<br/>10 Feedback"]:::out
  G4 -.->|"new questions"| G1
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read top to bottom: the ten stages collapse into four blocks, and feedback sends the project back to the problem block.

![[crisp-dm-process-diagram.png|420]]
*Figure: CRISP-DM, the industry-standard six-phase cycle that IBM's ten stages expand; note the same two-way arrows between business and data understanding and between preparation and modeling. Credit: Kenneth Jensen, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:CRISP-DM_Process_Diagram.png.*

## 4. Stage 1: Business understanding
This is the most important stage, because every later stage depends on it. The data scientist works with business stakeholders to turn a vague concern into a specific, measurable goal.

**Activities**
1. **Identify the business problem.** *Example:* a hospital network notices many congestive heart failure (CHF) patients come back within 30 days of discharge.
2. **Set the objective.** State what success looks like. *Example:* "predict which CHF patients are at high risk of readmission so that nurses can intervene before discharge".
3. **Find the stakeholders and sponsors.** A project without a sponsor is rarely deployed. *Example:* the head of cardiology and the hospital finance team.
4. **Break the goal into sub-questions.** *Example:* Which patients are readmitted? What factors predict it? What would an intervention cost?
5. **Agree on success criteria.** *Example:* "readmissions of high-risk patients fall by a measurable amount within one year".
6. **Note the constraints.** Budget, time, privacy law, available staff. *Example:* patient data must stay inside the hospital network.

```mermaid
flowchart TD
  P["Vague concern:<br/>many CHF readmissions"]:::bad --> O["Set the objective:<br/>predict high-risk patients"]:::pro
  O --> S["Find stakeholders<br/>and sponsor"]:::pro
  S --> Q["Break into<br/>sub-questions"]:::pro
  Q --> SC["Agree success criteria"]:::pro
  SC --> CO["Note constraints:<br/>budget, time, privacy"]:::pro
  CO --> OUT["Clear, measurable<br/>business objective"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The six activities turn a vague worry (red) into a measurable objective (green).

**Why it matters:** a model that answers the wrong question is useless however accurate it is. *Example:* predicting the length of hospital stay very accurately does not help if the real goal is reducing readmissions.

## 5. Stage 2: Analytic approach
Once the problem is clear, the data scientist expresses it as a **statistical or machine-learning question** and chooses the kind of technique that can answer it.

```mermaid
flowchart TD
  Q1{"Answer is<br/>a number?"}:::dec -->|"yes"| R["Regression"]:::out
  Q1 -->|"no"| Q2{"Answer is<br/>a category?"}:::dec
  Q2 -->|"yes"| C["Classification"]:::out
  Q2 -->|"no"| Q3{"Natural groups,<br/>no labels?"}:::dec
  Q3 -->|"yes"| CL["Clustering"]:::out
  Q3 -->|"no"| Q4{"Best action<br/>needed?"}:::dec
  Q4 -->|"yes"| OP["Optimisation<br/>or simulation"]:::out
  Q4 -->|"no"| DS["Descriptive<br/>statistics"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The type of question decides the type of model: ask the orange questions in order and stop at the first "yes".

> [!example] Draw this in the exam
> This question ladder is a quick way to justify the analytic approach in any Unit III answer.

| Type of question | Approach | Example |
|---|---|---|
| Yes/no or category | **Classification** (predictive) | Will this patient be readmitted? |
| A number | **Regression** (predictive) | How many days will the patient stay? |
| Natural groups | **Clustering** (descriptive) | Which patient profiles exist? |
| What happened | **Descriptive** statistics, dashboards | How many readmissions last year? |
| Relationship | **Statistical analysis** / correlation | Does age relate to readmission? |
| Best action | **Prescriptive** / optimisation | How should nurses be scheduled? |

**Further choices made here**
- **Predictive or descriptive.** *Example:* predicting readmission is predictive; describing last year's readmissions is descriptive.
- **Interpretable or black-box.** If doctors must understand the reasons, a decision tree is preferred to a neural network. *Example:* in the CHF case a **decision tree** was chosen because it shows the rule path, e.g. "age > 60 and previous admissions > 2 → high risk".
- **Probability or label.** A probability lets the hospital set its own threshold. *Example:* "72% chance of readmission" rather than just "yes".

## 6. Link between the two stages
| Basis | Business understanding | Analytic approach |
|---|---|---|
| Language | Business terms | Statistical / ML terms |
| Question | What is the problem? | How can data solve it? |
| People | Stakeholders + data scientist | Data scientist |
| Output | Objective, success criteria | Model type |
| CHF example | Reduce 30-day readmissions | Classification with a decision tree |

```mermaid
flowchart TD
  P["Hospital concern:<br/>too many CHF readmissions"]:::inp --> BU["Business understanding:<br/>predict high-risk patients"]:::pro
  BU --> SC["Success criterion:<br/>fewer readmissions in a year"]:::pro
  SC --> AA["Analytic approach:<br/>classification"]:::dec
  AA --> M["Decision tree:<br/>readable rules + probability"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The CHF case moves from business language (top) to statistical language (bottom).

## 7. Conclusion
Data science methodology is a ten-stage, iterative path from problem to deployed solution. Its first two stages decide everything after them: business understanding fixes **what** is being solved and how success will be measured, and the analytic approach fixes **how** data will answer it. In the hospital case, "reduce CHF readmissions" became "classify patients by readmission risk with a decision tree".

> [!tip] Remember
> - Ten stages in four groups: problem (1–2), data (3–6), model (7–8), use (9–10).
> - Methodology = problem-driven, iterative, tool-independent.
> - Business understanding is the most important stage: objective, stakeholders, success criteria.
> - Analytic approach turns the business question into a model type.
> - Category → classification; number → regression; groups → clustering.
> - Two common loops: understanding → requirements, modeling → preparation.
> - Running example: CHF readmission, decision tree.

Previous: [[DS-U2-04 Working with Data - Reading Files and Scraping the Web]] · Next: [[DS-U3-02 Data Requirements, Data Collection and Data Understanding]] · [[DS - Home]]
