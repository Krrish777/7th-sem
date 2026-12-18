---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 1
syllabus_topics:
  - "Concept of Data Science"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Concept of Data Science

> [!question] Likely question [predicted, not from a paper]
> "What is data science? Explain the data science process with a suitable example."
> "Explain the concept of data science. Discuss its components, types of analytics and applications."
>
> **For 7 marks write:** sections 2, 3 and 4 (definition, components, process with the diagram).

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: Cielen, Meysman and Ali, *Introducing Data Science* (Manning, 2016); O'Neil and Schutt, *Doing Data Science* (O'Reilly, 2013).

## 1. Introduction
Every UPI payment, Swiggy order and YouTube view leaves a record. On their own these records are only numbers. Data science is the discipline that turns such raw records into knowledge that a person or a machine can act on.

## 2. Definition
> [!note] Definitions
> - **Data science** is an interdisciplinary field that uses statistics, computing and domain knowledge to collect, clean, analyse and interpret data in order to extract knowledge and support decisions.
> - **Data scientist:** a person who combines programming skill, statistical knowledge and understanding of the business to answer questions from data.

**Features**
- **Interdisciplinary.** It borrows from mathematics, computer science and the subject area. *Example:* a crop-yield model needs statistics, code and knowledge of agriculture.
- **Data-driven decisions.** Decisions are based on evidence, not guesswork. *Example:* a retailer stocks more umbrellas in stores where past sales rise in June.
- **Works on all kinds of data.** Structured tables, text, images, audio and streams. *Example:* a bank analyses both transaction tables and customer complaint emails.
- **Iterative.** Results lead to new questions and the process repeats. *Example:* a churn model reveals that network complaints matter, so the team collects tower data next.

```mermaid
flowchart TD
  DS["Data science"]:::proc --> F1["Interdisciplinary"]:::inp
  F1 --> F2["Data-driven<br/>decisions"]:::proc
  F2 --> F3["All kinds<br/>of data"]:::proc
  F3 --> F4["Iterative"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the four features, one under the other, are the four points to write under "Features".

## 3. Components of data science

```mermaid
flowchart TD
  M["Maths and<br/>Statistics"]:::inp --> DS["DATA<br/>SCIENCE"]:::proc
  C["Computer<br/>Science"]:::inp --> DS
  D["Domain<br/>Knowledge"]:::inp --> DS
  DS --> PR["Six-step<br/>process"]:::proc
  PR --> V["Communication and<br/>Visualisation"]:::proc
  V --> K["Knowledge and<br/>Decisions"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: three skills feed in at the top, and communication turns the result into a decision at the bottom.

> [!example] Draw this in the exam
> Draw the three input boxes, the central "Data Science" box and the output; or draw the three-circle Venn diagram below.

![[data-science-venn-diagram.png|420]]
*Figure: Venn diagram: data science sits where mathematics, computer science and domain expertise overlap, with machine learning, statistical research and data processing on the pairwise overlaps. Credit: Colohisto, CC BY 4.0, https://commons.wikimedia.org/wiki/File:Data_science_disciplines_Venn_diagram_en.svg.*

Drew Conway's well-known Venn diagram (2010) shows data science as the overlap of hacking skills, maths and statistics knowledge, and substantive expertise.

1. **Mathematics and statistics.** Gives the tools to summarise data, measure uncertainty and build models. *Example:* calculating the probability that a loan applicant will default.
2. **Computer science and programming.** Needed to store, process and automate work on large data. *Example:* writing a script that cleans one lakh sales records in seconds instead of days by hand.
3. **Domain knowledge.** Tells which question matters and whether an answer makes sense. *Example:* a doctor knows that a "normal" blood-sugar value differs for fasting and after-meal tests.
4. **Communication and visualisation.** A result is useless if the decision-maker cannot understand it. *Example:* a single bar chart showing sales falling in three states convinces a manager faster than a table of figures.

## 4. Data science process (life cycle)
Cielen, Meysman and Ali describe six steps.

```mermaid
flowchart TD
  A["1 Set the<br/>research goal"]:::inp --> B["2 Retrieve<br/>data"]:::proc
  B --> C["3 Prepare<br/>data"]:::proc
  C --> D["4 Explore<br/>data"]:::proc
  D --> E["5 Build<br/>the model"]:::proc
  E --> F["6 Present<br/>and automate"]:::out
  F -.-> A
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the six steps run top to bottom, and the dotted arrow shows that results raise new questions, so the cycle repeats.

> [!example] Draw this in the exam
> Draw the six-step cycle above, with the dotted arrow from step 6 back to step 1 to show that the process repeats.


![[crisp-dm-process.png|420]]
*Figure: CRISP-DM, the industry standard version of the same cycle: business understanding, data understanding, preparation, modelling, evaluation and deployment around the data. Credit: Kenneth Jensen, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:CRISP-DM_Process_Diagram.png.*

![[data-science-process-schutt.png|420]]
*Figure: the data science process from O'Neil and Schutt, *Doing Data Science*: raw data is processed, cleaned, explored, modelled, then turned into a data product or a report for decisions. Credit: Farcaster at English Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Data_visualization_process_v1.png.*

Running example: a telecom operator wants to know which prepaid customers are likely to leave (churn) next month.

1. **Setting the research goal.** Define what is to be found, why, and how success is measured. *Example:* "Identify customers likely to leave in the next 30 days, so the retention team can call them."
2. **Retrieving data.** Collect data from internal databases or outside sources and check that it is usable. *Example:* recharge history, call drops and complaint records from the company's systems.
3. **Data preparation.** Clean errors, fill or remove missing values, combine sources and convert formats. *Example:* removing duplicate customer IDs and converting all dates to one format.
4. **Data exploration.** Use summary statistics and graphs to understand patterns. *Example:* a histogram shows that customers with more than five call drops a week leave far more often.
5. **Data modelling.** Choose a model, train it on past data and test it on unseen data. *Example:* a decision tree trained on last year's customers predicts who will leave this year.
6. **Presentation and automation.** Report the findings and put the model into regular use. *Example:* a weekly dashboard lists the 1,000 customers most at risk for the call centre.

## 5. Types of analytics

| Type | Question answered | Example |
|---|---|---|
| **Descriptive** | What happened? | Monthly sales report of a Big Bazaar store |
| **Diagnostic** | Why did it happen? | Sales fell because a competitor opened nearby |
| **Predictive** | What will happen? | Forecast of Diwali-week demand for sweets |
| **Prescriptive** | What should we do? | Suggesting the best discount to clear old stock |

Value and difficulty rise from descriptive to prescriptive.

```mermaid
flowchart TD
  A1["Descriptive<br/>What happened?"]:::inp --> A2["Diagnostic<br/>Why did it happen?"]:::proc
  A2 --> A3["Predictive<br/>What will happen?"]:::proc
  A3 --> A4["Prescriptive<br/>What should we do?"]:::out
  A4 -.- N["Value and difficulty<br/>rise downwards"]:::dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: each step down answers a harder question and is worth more to the business.

> [!example] Draw this in the exam
> Draw the four analytics as a ladder, descriptive at the top, prescriptive at the bottom.

## 6. Applications
- **Recommendation systems.** Suggest items from past behaviour. *Example:* Netflix recommends shows from viewing history; its Netflix Prize (2006-2009) offered one million dollars for a 10% better recommendation algorithm.
- **Healthcare.** Predict disease risk and read medical images. *Example:* models that screen retinal photographs for diabetic eye disease.
- **Banking and finance.** Fraud detection and credit scoring. *Example:* a card payment from a new country at 3 a.m. is flagged for checking.
- **E-commerce and retail.** Demand forecasting and pricing. *Example:* Amazon shows "customers who bought this also bought".
- **Transport.** Route and arrival-time prediction. *Example:* Google Maps estimates travel time from live traffic data.
- **Agriculture.** Yield and weather prediction. *Example:* advising farmers on sowing dates from rainfall records.

```mermaid
flowchart TD
  DS["Data science<br/>applications"]:::proc --> S
  subgraph S ["Where it is used"]
  direction TB
  P1["Recommendations: Netflix"]:::out ~~~ P2["Healthcare: eye screening"]:::out
  P2 ~~~ P3["Banking: fraud alerts"]:::out
  P3 ~~~ P4["Retail: Amazon"]:::out
  P4 ~~~ P5["Transport: Google Maps"]:::out
  P5 ~~~ P6["Agriculture: sowing dates"]:::out
  end
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: one example per field is enough for the applications section.

## 7. Data science and related fields

| Basis | Statistics | Business Intelligence | Data Science |
|---|---|---|---|
| Focus | Inference from samples | Reports on past business data | Prediction and discovery |
| Data | Mostly small, structured | Structured, from company databases | Any size and type |
| Main question | Is the effect significant? | What happened? | What will happen and what to do? |
| Tools | Tests, regression | Dashboards, SQL | Statistics, machine learning, programming |
| Example | Testing a new fertiliser on 50 plots | Quarterly sales dashboard | Predicting which customer will churn |

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25}}}%%
flowchart TD
  Q["Same data,<br/>different<br/>question"]:::inp --> S["Statistics"]:::proc
  Q --> B["BI"]:::proc
  Q --> D["Data<br/>science"]:::out
  S --> S2["Is the effect<br/>significant?"]:::proc
  B --> B2["What<br/>happened?"]:::proc
  D --> D2["What will<br/>happen?"]:::out
  S2 --> S3["Fertiliser<br/>trial"]:::proc
  B2 --> B3["Sales<br/>dashboard"]:::proc
  D2 --> D3["Churn<br/>prediction"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the three fields differ mainly in the question they answer; data science looks forward.

## 8. Conclusion
Data science is the organised use of statistics, computing and domain knowledge to turn data into decisions. It follows a repeating process from a clear goal to an automated result, and its value is seen in every field from healthcare to retail. Its success depends less on tools and more on asking the right question and using clean data.

> [!tip] Remember
> - Data science = statistics + computing + domain knowledge, aimed at decisions.
> - Six-step process: goal, retrieve, prepare, explore, model, present and automate.
> - Data preparation is often the longest step.
> - Four analytics: descriptive, diagnostic, predictive, prescriptive.
> - Data science differs from statistics in scale and from BI in looking forward.
> - Keep one running example (churn) through the whole answer.

Next: [[DS-U1-02 Traits of Big Data]] · [[DS - Home]]
