---
type: "topic"
subject: "Data Science"
unit: 3
syllabus_topics:
  - "Evaluation"
  - "Deployment"
  - "feedback"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Evaluation, Deployment and Feedback

> [!question] Likely question [predicted, not from a paper]
> "Explain the evaluation, deployment and feedback stages of data science methodology." (14)
> "How is a classification model evaluated? Explain the confusion matrix and ROC curve with an example." (14)
>
> **For 7 marks write:** section 2, the confusion matrix example in section 3, and one paragraph each on deployment and feedback.

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. The ten stages and their order follow John Rollins' *Foundational Methodology for Data Science* (IBM, 2015), which is where this syllabus's stage names come from. The running hospital example is the case study IBM uses to teach it.

## 1. Introduction
A model that scores well on a computer has not yet helped anyone. The last three stages close that gap: **evaluation** checks that the model is accurate **and** answers the business question, **deployment** puts it into daily use, and **feedback** measures its real effect and improves it. Feedback then restarts the cycle, which makes the methodology iterative.

## 2. Definitions
> [!note] Definitions
> - **Evaluation:** assessing the quality of the model on unseen data with diagnostic measures, and checking that it meets the business objective set in stage 1.
> - **Deployment:** making the approved model available to its users in the real environment, often first as a limited pilot.
> - **Feedback:** collecting results and user responses from the deployed model to refine the model and, if needed, the earlier stages.

## 3. Stage 8: Evaluation
Evaluation has two parts.

**(a) Diagnostic measures: is the model technically good?**

**Confusion matrix.** For a yes/no model, it counts the four possible outcomes on the test set.

*Worked example:* a test set has 1,000 CHF patients; 150 were actually readmitted.

| | Predicted readmitted | Predicted not readmitted |
|---|---|---|
| **Actually readmitted (150)** | TP = 105 | FN = 45 |
| **Actually not readmitted (850)** | FP = 85 | TN = 765 |

| Measure | Formula | Value |
|---|---|---|
| Accuracy | (TP + TN) / total | (105 + 765) / 1000 = **87.0%** |
| Precision | TP / (TP + FP) | 105 / 190 = **55.3%** |
| Recall (sensitivity) | TP / (TP + FN) | 105 / 150 = **70.0%** |
| Specificity | TN / (TN + FP) | 765 / 850 = **90.0%** |
| F1 score | 2PR / (P + R) | **0.618** |

*What it means:* a model that says "no" for everyone would score 85% accuracy and catch nobody, so accuracy alone is misleading when classes are imbalanced. Recall shows the model catches 70% of patients who will be readmitted; precision shows 55% of its alarms are real.

**ROC curve.** The model outputs a probability; changing the threshold changes recall and false alarms. The **ROC curve** plots the true positive rate (recall) against the false positive rate (1 − specificity) for every threshold. The **area under the curve (AUC)** summarises it: 0.5 = random guessing, 1.0 = perfect.

> [!example] Draw this in the exam

```mermaid
flowchart LR
  P["Model gives probability"] --> T1["Threshold 0.7: few alarms, low recall"]
  P --> T2["Threshold 0.5: balanced"]
  P --> T3["Threshold 0.3: many alarms, high recall"]
  T1 --> ROC["Plot TPR vs FPR for each threshold = ROC curve"]
  T2 --> ROC
  T3 --> ROC
```
Draw the ROC graph beside it: x-axis false positive rate (0–1), y-axis true positive rate (0–1), a diagonal dashed line for random guessing, and a curve bowed toward the top-left corner for a good model. In the CHF case the team used the ROC curve to choose the tree whose cost setting gave the best trade-off.

**For other model types:** regression uses mean absolute error (MAE) and root mean squared error (RMSE); clustering uses within-cluster SSE and the silhouette score.

**(b) Business check: does it answer the question?**
- **Does it meet the success criteria from stage 1?** *Example:* will catching 70% of high-risk patients reduce readmissions enough to justify the nurses' time?
- **Is it understandable to users?** *Example:* doctors can read the decision-tree rules.
- **Is it fair and legal?** *Example:* the model must not give worse care to one group because of a biased feature.
If not, the team returns to modeling or even business understanding.

## 4. Stage 9: Deployment
**Steps**
1. **Get stakeholder approval.** *Example:* the cardiology head signs off on the risk rules.
2. **Integrate with existing systems.** The model runs where users already work. *Example:* the risk score appears in the hospital's discharge software.
3. **Pilot first (limited rollout).** *Example:* deploy in one ward for three months before the whole network.
4. **Train the users and adjust processes.** *Example:* nurses learn what to do for a "high risk" flag (follow-up call, medicine review).
5. **Plan monitoring and maintenance.** *Example:* re-check accuracy every month.

| Deployment form | Example |
|---|---|
| Batch scoring (report each day) | Daily list of high-risk patients for nurses |
| Real-time API / embedded in an app | Risk score shown when the doctor opens a record |
| Dashboard | Readmission trends for management |
| Rules in a business process | "If high risk, book a follow-up visit within 7 days" |

## 5. Stage 10: Feedback
**What is collected**
- **Outcome data.** *Example:* were flagged patients actually readmitted less?
- **User feedback.** *Example:* nurses report that the flag fires too often for elderly patients.
- **Model drift.** Data changes over time and accuracy falls. *Example:* a new treatment changes who gets readmitted, so the old model becomes less accurate.

**What it leads to:** retraining the model, adding new data (back to requirements), or changing the objective (back to business understanding). *Example:* after the pilot, the hospital adds outpatient visit data and rebuilds the tree.

```mermaid
flowchart TD
  EV["Evaluation: model meets criteria"] --> DE["Deployment: pilot, then full rollout"]
  DE --> FB["Feedback: outcomes, user comments, drift"]
  FB -->|"small issues"| MO["Retrain model"]
  FB -->|"new data needed"| DR["Data requirements"]
  FB -->|"goal changed"| BU["Business understanding"]
  MO --> EV
```
Feedback is what makes the methodology a cycle, not a straight line.

## 6. Comparison of the three stages
| Basis | Evaluation | Deployment | Feedback |
|---|---|---|---|
| Question | Does the model work and answer the question? | Can the business use it? | Is it helping, and how can it improve? |
| Where | On test data | In the real environment | After use |
| Tools | Confusion matrix, ROC, RMSE | APIs, apps, dashboards, pilots | Outcome tracking, surveys, drift monitoring |
| CHF example | 70% recall, ROC used to choose tree | Risk flag in discharge software | Readmission rate tracked; outpatient data added |

## 7. Conclusion
Evaluation measures the model with diagnostic measures such as the confusion matrix, precision, recall and the ROC curve, and checks that it meets the business goal. Deployment puts the model into the users' daily work, ideally through a pilot. Feedback measures the real effect and sends the project back to earlier stages, so the methodology keeps improving the solution.

> [!tip] Remember
> - Evaluation = diagnostic measures + business check.
> - Confusion matrix: TP, FN, FP, TN; accuracy misleads with imbalanced classes.
> - Precision = TP/(TP+FP); recall = TP/(TP+FN).
> - ROC = TPR vs FPR over thresholds; AUC 0.5 random, 1 perfect.
> - Deployment: approve → integrate → pilot → train users → monitor.
> - Feedback: outcomes, user comments, drift → retrain or revisit earlier stages.

Previous: [[DS-U3-03 Data Preparation and Modeling]] · Next: [[DS-U4-01 Prediction and Elections]] · [[DS - Home]]
