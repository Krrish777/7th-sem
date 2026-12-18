---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 4
syllabus_topics:
  - "Data Science Application: Prediction and elections"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Prediction and Elections

> [!question] Likely question [predicted, not from a paper]
> "How is data science used to predict elections? Explain the steps and the challenges with examples." (14)
> "Explain the role of data science in elections and political campaigns." (14)
>
> **For 7 marks write:** sections 2, 4 (the diagram and steps) and 6 (challenges), with the Literary Digest example.

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. Sampling and poll-aggregation ideas follow standard statistics texts and Nate Silver, *The Signal and the Noise* (2012). Election facts are from widely reported public records.

## 1. Introduction
An election is a prediction problem with a hard deadline and a clear answer on results day. Before the vote, only samples of opinion exist: opinion polls, past results, demographics and economic data. Data science combines these into a forecast with a stated uncertainty, and campaigns use the same data to decide where to spend money and whom to contact.

## 2. Definition
> [!note] Definition
> **Election prediction (forecasting)** is the use of polls, past voting data, demographic and economic data and statistical models to estimate the vote share or the probability of victory of each candidate or party, together with a measure of uncertainty.

**Two uses of data science in elections**
- **Forecasting the result** (media, analysts). *Example:* FiveThirtyEight's state-by-state win probabilities in US elections.
- **Running the campaign** (parties). *Example:* deciding which voters to call and which areas to visit.

```mermaid
flowchart TD
  E["Data science<br/>in elections"]:::inp --> F["Forecast<br/>the result"]:::pro
  E --> C["Run the<br/>campaign"]:::pro
  F --> F1["Media: win<br/>probability"]:::out
  C --> C1["Parties: whom<br/>to call, where<br/>to go"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Two branches: the left predicts the outcome, the right tries to change it.

## 3. Key concepts
1. **Population and sample.** The population is all voters; a poll asks a sample. *Example:* 1,000 people represent crores of voters.
2. **Random and representative sampling.** Every voter should have a fair chance of being asked. *Example:* polling only through landline phones misses young people.
3. **Margin of error.** For a proportion near 50%, the 95% margin of error is about 1.96 × √(0.25 / n). *Example:* n = 1,000 gives ±3.1%; n = 3,000 gives ±1.8%.
4. **Sampling bias.** The sample differs systematically from the population. *Example:* the **Literary Digest poll of 1936** collected about 2.4 million replies, mostly from car and telephone owners, and predicted that Alf Landon would beat Franklin Roosevelt. Roosevelt won in a landslide. George Gallup, with a much smaller but more representative sample, predicted correctly. **A large biased sample is worse than a small representative one.**
5. **Probability vs certainty.** A forecast of 70% means the other side still wins 3 times in 10. *Example:* FiveThirtyEight's final 2016 forecast gave Donald Trump about a 29% chance; his win was unlikely, not impossible.

```mermaid
flowchart TD
  P["Population:<br/>all voters"]:::inp --> Q{"How is the<br/>sample drawn?"}:::dec
  Q -->|"random"| G["Small fair sample:<br/>Gallup 1936"]:::pro
  Q -->|"biased"| L["Huge biased sample:<br/>Literary Digest 1936"]:::bad
  G --> GO["Right forecast<br/>± margin of error"]:::out
  L --> LO["Wrong forecast:<br/>Landon over Roosevelt"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The sampling method, not the sample size, decides whether the poll is right: compare the green and red paths.

![[margin-of-error.png|420]]
*Figure: margin of error shrinks as the sample grows: about ±3% at n = 1,067 and ±2% at n = 2,401 for a 50% result, which matches the formula 1.96 × √(0.25 / n). Credit: Fadethree at English Wikipedia, Public domain, https://commons.wikimedia.org/wiki/File:Marginoferror95.PNG.*

![[normal-distribution-sd.png|420]]
*Figure: the normal curve behind the margin of error: about 95% of sample results fall within roughly 2 standard deviations (exactly 1.96) of the true value. Credit: M. W. Toews, CC BY 2.5, https://commons.wikimedia.org/wiki/File:Standard_deviation_diagram.svg.*

## 4. How an election is predicted

> [!example] Draw this in the exam

```mermaid
flowchart TD
  D1["Polls"]:::inp --> A["Aggregate and<br/>weight polls"]:::pro
  D2["Past results,<br/>demographics"]:::inp --> F["Fundamentals<br/>model"]:::pro
  D3["Economy"]:::inp --> F
  A --> C["Combine poll average<br/>with fundamentals"]:::pro
  F --> C
  C --> S["Simulate the election<br/>thousands of times"]:::pro
  S --> O["Win probability and<br/>seat or vote range"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The forecast is not one poll: it is many polls corrected and combined with background data, then simulated to show the range of outcomes.

**Steps**
1. **Collect polls.** *Example:* all published polls for each state or constituency.
2. **Aggregate and weight them.** Bigger, more recent and historically accurate polls get more weight. *Worked example:* Poll 1 (n = 1,000) gives candidate A 52%; Poll 2 (n = 500) gives 48%; Poll 3 (n = 1,500) gives 50%. Weighted by sample size: (0.52×1000 + 0.48×500 + 0.50×1500) / 3000 = 1510 / 3000 = **50.3%** for A.
3. **Adjust for house effects.** Some pollsters lean consistently to one side; their figures are corrected. *Example:* a pollster that has overstated party X by 2 points in the past is adjusted by 2 points.
4. **Add fundamentals.** Economy, incumbency, past voting patterns. *Example:* a strong economy tends to help the party in power.
5. **Model correlation between regions.** If polls are wrong in one state, they are likely wrong in similar states. *Example:* states with similar demographics move together.
6. **Simulate.** Run the election many times with random errors, and count wins. *Example:* if candidate A wins 7,000 of 10,000 simulations, the win probability is 70%.
7. **Communicate uncertainty.** Give a range, not a single number. *Example:* "party X: 240–290 seats, most likely 265".

```mermaid
flowchart TD
  S1["1 Collect polls"]:::inp --> S2["2 Aggregate and weight"]:::pro
  S2 --> S3["3 Adjust for<br/>house effects"]:::pro
  S3 --> S4["4 Add fundamentals:<br/>economy, incumbency"]:::pro
  S4 --> S5["5 Model correlation<br/>between regions"]:::pro
  S5 --> S6["6 Simulate many times,<br/>count wins"]:::pro
  S6 --> S7["7 Communicate range<br/>and probability"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The seven steps as one column: learn it as the order of work in a forecast.

## 5. Data science in campaigns
| Use | How it works | Example |
|---|---|---|
| Voter targeting | Model each voter's probability of supporting and of turning out | Call only persuadable voters |
| Micro-targeted messages | Segment voters by issues | Education message to young parents |
| Resource allocation | Simulations show which areas are close | Spend money in swing states |
| A/B testing | Compare two versions of an email or web page | The version that raises more donations is used |
| Social-media analytics | Sentiment analysis of posts | Track reaction to a debate |

*Example:* Barack Obama's 2012 campaign had a large analytics team that, as reported by *Time* magazine, simulated the election tens of thousands of times each night to decide where to send resources.

**Track record:** Nate Silver's FiveThirtyEight correctly called 49 of 50 US states in 2008 and all 50 in 2012, which made poll aggregation widely known.

![[electoral-college-2012.png|420]]
*Figure: the actual 2012 US Electoral College result (blue Obama, red Romney); FiveThirtyEight's poll-aggregation forecast called every one of these 50 states correctly. Credit: Gage, Public domain, https://commons.wikimedia.org/wiki/File:ElectoralCollege2012.svg.*

## 6. Challenges and limitations
1. **Sampling and non-response bias.** People who answer polls differ from those who do not. *Example:* the Literary Digest 1936 failure.
2. **Shy voters / social desirability.** People may hide an unpopular choice. *Example:* this is one of the explanations offered for poll errors in 2016.
3. **Turnout is hard to predict.** *Example:* a candidate leading among all adults can lose if their supporters do not vote.
4. **Correlated errors.** All polls can miss in the same direction. *Example:* in 2016, polls in several Midwestern US states underestimated Trump together.
5. **Late swings.** Opinion changes after the last poll. *Example:* a major event in the final week.
6. **Complex electoral systems.** In first-past-the-post systems like India's, vote share does not convert simply to seats. *Example:* a party can gain votes and still lose seats.
7. **Misreading probabilities.** *Example:* a 29% chance is often read as "no chance".
8. **Ethical issues.** Micro-targeting and misuse of personal data. *Example:* the Cambridge Analytica controversy over Facebook data (2018).

```mermaid
flowchart TD
  subgraph CH ["Why forecasts go wrong"]
  direction TB
  c1["Sampling and<br/>non-response bias"] ~~~ c2["Shy voters"] ~~~ c3["Turnout hard<br/>to predict"] ~~~ c4["Correlated errors"] ~~~ c5["Late swings"] ~~~ c6["Complex electoral<br/>systems"] ~~~ c7["Misread<br/>probabilities"] ~~~ c8["Ethical issues"]
  end
  CH --> E["Forecast error<br/>or misuse"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The eight limitations in one stack; any of them can push the forecast away from the result.

| Basis | Single opinion poll | Data-science forecast |
|---|---|---|
| Data | One sample | Many polls + fundamentals |
| Error | Sampling error of one poll | Reduced by averaging, corrected for house effects |
| Output | One vote share | Probability and range |
| Uncertainty | Margin of error only | Simulated, includes correlated errors |
| Example | "A 52%, B 48%" | "A wins in 70% of simulations" |

## 7. Conclusion
Data science predicts elections by aggregating and weighting many polls, correcting their known biases, adding background data, and simulating the election to produce a probability and a range. The same methods help campaigns target voters and allocate resources. Its main weaknesses are biased samples, turnout and correlated errors, as the Literary Digest poll of 1936 and the polling errors of 2016 show. A good forecast states its uncertainty honestly.

> [!tip] Remember
> - Two uses: forecasting results and running campaigns.
> - Margin of error ≈ 1.96√(0.25/n): ±3.1% for n = 1,000.
> - Literary Digest 1936: 2.4 million biased replies lost to Gallup's representative sample.
> - Steps: collect → aggregate/weight → house effects → fundamentals → correlation → simulate → communicate.
> - FiveThirtyEight: 49/50 states in 2008, 50/50 in 2012; about 29% for Trump in 2016.
> - Challenges: bias, shy voters, turnout, correlated errors, late swings, seat conversion, ethics.

Previous: [[DS-U3-04 Evaluation, Deployment and Feedback]] · Next: [[DS-U4-02 Recommendations and Business Analytics]] · [[DS - Home]]
