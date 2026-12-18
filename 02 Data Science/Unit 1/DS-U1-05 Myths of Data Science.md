---
type: "topic"
subject: "Data Science"
unit: 1
syllabus_topics:
  - "Myths of Data science"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Myths of Data Science

> [!question] Likely question [predicted, not from a paper]
> "Discuss the common myths about data science and explain the reality behind each."
> "'Data science is only about tools and big data.' Critically examine this statement."
>
> **For 7 marks write:** section 2, then any five myths from section 3 with the reality and an example for each.

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: O'Neil and Schutt, *Doing Data Science* (O'Reilly, 2013); Cielen, Meysman and Ali, *Introducing Data Science* (Manning, 2016).

## 1. Introduction
In 2012 the Harvard Business Review called data scientist "the sexiest job of the 21st century". Such attention created many false beliefs about what data science is and what it can do. These myths lead companies to waste money and students to prepare for the wrong skills.

## 2. Meaning
> [!note] Definition
> A **myth of data science** is a popular but incorrect belief about the nature, requirements or power of data science. Each myth usually contains a small truth stretched too far.

```mermaid
flowchart LR
  M["Myth:<br/>popular belief"] --> C["Check against<br/>evidence"]
  C --> R["Reality"]
  R --> L["Lesson for<br/>practice"]
```

## 3. Common myths and the reality

1. **Myth: Data science is only about big data.**
   *Reality:* most useful analysis is done on small or medium data; the size matters less than the question. *Example:* a clinic analysing 500 patient records in a spreadsheet to find why appointments are missed is doing data science.

2. **Myth: More data always gives better results.**
   *Reality:* biased or noisy data stays biased however large it is. *Example:* Google Flu Trends used billions of search queries but overestimated US flu levels in the 2012-13 season, while the smaller official doctor-visit data was more accurate.

3. **Myth: Data science is just machine learning.**
   *Reality:* modelling is only one of six steps; goal-setting, cleaning, exploration and communication take most of the effort. *Example:* in a churn project most of the time goes in joining recharge, complaint and billing data correctly before any model is trained.

4. **Myth: Knowing a tool makes you a data scientist.**
   *Reality:* tools change; statistics, reasoning and domain understanding last. *Example:* a person can run a regression in R or Python but still draw a wrong conclusion if they do not check its assumptions.

5. **Myth: Data and algorithms are objective.**
   *Reality:* data records past human decisions, so models can repeat past unfairness. *Example:* Amazon scrapped an experimental hiring tool (Reuters, 2018) because, trained on past CVs, it marked down CVs that mentioned women's activities.

6. **Myth: Correlation proves causation.**
   *Reality:* two things moving together may both be driven by a third factor. *Example:* ice-cream sales and drowning cases both rise in summer; the hot weather causes both, not the ice-cream.

7. **Myth: Data science gives certain answers.**
   *Reality:* results are probabilities with error. *Example:* a model with 90% accuracy is still wrong on 1 in 10 cases, so a weather forecast of 70% rain can still be a dry day.

8. **Myth: Only PhDs or mathematicians can do data science.**
   *Reality:* curiosity, basic statistics and domain knowledge are the core; many analysts come from engineering, economics or business. *Example:* a sales manager who learns basic analytics can find which region needs more stock.

9. **Myth: AI and automation will soon replace data scientists.**
   *Reality:* AutoML automates model fitting, but framing the question, judging data quality and explaining results still need people. *Example:* an AutoML tool can train a model on hospital data, but cannot know that one hospital recorded weight in pounds and another in kilograms.

10. **Myth: Once a model is built, the work is done.**
    *Reality:* the world changes and models decay (model drift), so they must be monitored and retrained. *Example:* demand-forecasting models trained before 2020 failed during the COVID-19 lockdown, when buying patterns changed suddenly.

11. **Myth: Data science is only for large tech companies.**
    *Reality:* any organisation that keeps records can use it. *Example:* a kirana store using its billing software's sales report to decide which items to reorder before Diwali.

## 4. Myth vs reality at a glance

| Myth | Reality | Example |
|---|---|---|
| Needs big data | Question matters more than size | Clinic with 500 records |
| More data is always better | Quality beats quantity | Google Flu Trends |
| Data science = ML | ML is one step of six | Cleaning takes most time |
| Algorithms are neutral | They copy bias in data | Amazon hiring tool |
| Correlation = causation | A third factor may drive both | Ice cream and drowning |
| Results are certain | Results are probabilities | 90% accuracy = 1 in 10 wrong |
| Model once, done forever | Models drift | Forecasts during COVID-19 |

> [!example] Draw this in the exam
> Draw the myth-vs-reality table with at least five rows; it shows all points at a glance and earns presentation marks.

## 5. Why the myths arise
- **Media hype.** *Example:* headlines about AI beating world champions suggest data science solves every problem.
- **Vendor marketing.** Software sellers present tools as complete solutions. *Example:* "buy our platform and get insights automatically".
- **Focus on success stories only.** Failed projects are rarely reported. *Example:* Netflix's recommendations are well known, but projects that never reached use are not.

## 6. Effects of believing the myths
- **Wasted investment.** *Example:* a firm buys a costly big-data cluster for data that fits in one laptop.
- **Wrong decisions.** *Example:* cutting ice-cream sales to reduce drowning, from a mistaken causal reading.
- **Unfair outcomes.** *Example:* a biased loan model rejecting applicants from certain areas.

## 7. Conclusion
Most myths of data science treat it as a matter of size, tools or magic. In reality it is a careful process of asking a clear question, cleaning data, modelling with stated uncertainty, checking for bias and maintaining the model. Knowing these myths helps a data scientist set honest expectations and avoid costly mistakes.

> [!tip] Remember
> - Write each myth as "Myth / Reality / Example".
> - Size is not the point: small data can answer good questions.
> - Quality beats quantity: Google Flu Trends.
> - Algorithms copy bias: Amazon hiring tool.
> - Correlation is not causation: ice cream and drowning.
> - Models drift and need monitoring: COVID-19 forecasts.

Previous: [[DS-U1-04 AI and Data Science]] · Next: [[DS-U2-01 Python Toolkits - NumPy and Matplotlib]] · [[DS - Home]]
