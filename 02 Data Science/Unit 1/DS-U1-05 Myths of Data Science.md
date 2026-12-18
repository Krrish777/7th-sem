---
cssclasses:
  - "exam-notes"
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
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  M["Myth:<br/>popular belief"]:::bad --> C{"Check against<br/>evidence"}:::dec
  C --> R["Reality"]:::proc
  R --> L["Lesson for<br/>practice"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: every myth in this answer follows the same four steps: belief, check, reality, lesson.

## 3. Common myths and the reality

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 15, "rankSpacing": 35}}}%%
flowchart TD
  MY["Myths of<br/>data science"]:::inp --> G1["About data"]:::bad
  MY --> G2["About method<br/>and people"]:::bad
  MY --> G3["About results"]:::bad
  G1 --> L1
  G2 --> L2
  G3 --> L3
  subgraph L1 [" "]
  direction TB
  a1["1 Only big data"]:::bad ~~~ a2["2 More is better"]:::bad
  a2 ~~~ a3["11 Only big firms"]:::bad
  end
  subgraph L2 [" "]
  direction TB
  b1["3 Just ML"]:::bad ~~~ b2["4 Tool = skill"]:::bad
  b2 ~~~ b3["8 Only PhDs"]:::bad
  b3 ~~~ b4["9 AI replaces us"]:::bad
  end
  subgraph L3 [" "]
  direction TB
  c1["5 Objective"]:::bad ~~~ c2["6 Correlation<br/>= causation"]:::bad
  c2 ~~~ c3["7 Certain"]:::bad
  c3 ~~~ c4["10 Build once"]:::bad
  end
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the eleven myths fall into three groups, so a long answer can be organised under three headings.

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

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  P["Past human<br/>decisions"]:::inp --> T["Training data:<br/>past CVs"]:::proc
  T --> M["Model learns<br/>the pattern"]:::proc
  M --> O["Biased output:<br/>women's CVs marked down"]:::bad
  O -.->|"if used"| P
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: bias goes in with the data and comes out in the predictions, which is why algorithms are not neutral.

6. **Myth: Correlation proves causation.**
   *Reality:* two things moving together may both be driven by a third factor. *Example:* ice-cream sales and drowning cases both rise in summer; the hot weather causes both, not the ice-cream.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  H["Hot weather"]:::inp --> I["Ice-cream<br/>sales rise"]:::proc
  H --> D["Drowning<br/>cases rise"]:::proc
  I -.-|"correlated,<br/>not causal"| D
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the hidden third factor at the top drives both; the dotted link is only a correlation.

> [!example] Draw this in the exam
> Draw the hot-weather triangle; it is the quickest way to show why correlation is not causation.

![[spurious-correlation-spelling-bee-spiders.png|420]]
*Figure: a real spurious correlation: letters in the winning word of the US spelling bee track deaths from venomous spiders (1999-2009), with no causal link at all. Credit: Tyler Vigen, CC BY 4.0, https://commons.wikimedia.org/wiki/File:Spurious_correlations_-_spelling_bee_spiders.svg.*

7. **Myth: Data science gives certain answers.**
   *Reality:* results are probabilities with error. *Example:* a model with 90% accuracy is still wrong on 1 in 10 cases, so a weather forecast of 70% rain can still be a dry day.

8. **Myth: Only PhDs or mathematicians can do data science.**
   *Reality:* curiosity, basic statistics and domain knowledge are the core; many analysts come from engineering, economics or business. *Example:* a sales manager who learns basic analytics can find which region needs more stock.

9. **Myth: AI and automation will soon replace data scientists.**
   *Reality:* AutoML automates model fitting, but framing the question, judging data quality and explaining results still need people. *Example:* an AutoML tool can train a model on hospital data, but cannot know that one hospital recorded weight in pounds and another in kilograms.

10. **Myth: Once a model is built, the work is done.**
    *Reality:* the world changes and models decay (model drift), so they must be monitored and retrained. *Example:* demand-forecasting models trained before 2020 failed during the COVID-19 lockdown, when buying patterns changed suddenly.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  B["Build and<br/>test model"]:::inp --> D["Deploy"]:::proc
  D --> W["World changes:<br/>COVID-19 lockdown"]:::bad
  W --> A["Accuracy<br/>drops"]:::bad
  A --> MO{"Monitoring<br/>catches it?"}:::dec
  MO -->|"Yes"| R["Retrain on<br/>new data"]:::out
  R --> D
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: a model is never finished; the loop from retraining back to deployment is the reality behind myth 10.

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

![[gartner-hype-cycle.png|420]]
*Figure: the Gartner hype cycle: media hype pushes a technology to a peak of inflated expectations, then a trough of disillusionment, before real productivity; many data science myths are born at the peak. Credit: Jeremy Kemp., CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Gartner_Hype_Cycle.svg.*

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  subgraph WHY ["Why myths arise"]
  direction TB
  w1["Media hype"]:::inp ~~~ w2["Vendor marketing"]:::inp
  w2 ~~~ w3["Only success stories"]:::inp
  end
  WHY --> MY["Myths<br/>believed"]:::bad
  MY --> EFF
  subgraph EFF ["Effects"]
  direction TB
  e1["Wasted investment"]:::bad ~~~ e2["Wrong decisions"]:::bad
  e2 ~~~ e3["Unfair outcomes"]:::bad
  end
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: causes at the top, effects at the bottom, with the myths in between; sections 5 and 6 in one picture.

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
