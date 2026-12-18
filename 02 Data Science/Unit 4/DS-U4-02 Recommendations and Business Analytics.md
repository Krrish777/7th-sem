---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 4
syllabus_topics:
  - "Recommendations and business analytics"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Recommendations and Business Analytics

> [!question] Likely question [predicted, not from a paper]
> "What is a recommendation system? Explain content-based and collaborative filtering with an example." (14)
> "What is business analytics? Explain its types and the role of recommendation systems in business." (14)
>
> **For 7 marks write:** sections 2, 3 and the collaborative-filtering example in section 4; for business analytics, section 6.

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. Recommendation systems follow Leskovec, Rajaraman & Ullman, *Mining of Massive Datasets* (a syllabus textbook), Ch. 9; business analytics types follow Dietrich et al., *Data Science and Big Data Analytics* (EMC). The worked example was computed in code.

## 1. Introduction
Amazon sells hundreds of millions of products and Netflix offers thousands of titles, but a person looks at only a few. **Recommendation systems** pick the few items each user is most likely to want. They are one of the clearest examples of data science earning money, and they are one part of the wider field of **business analytics**, which uses data to guide business decisions.

## 2. Definitions
> [!note] Definitions
> - **Recommendation system:** a system that predicts a user's preference (rating) for items they have not yet seen and suggests the items with the highest predicted preference.
> - **Utility matrix:** a users × items table of known ratings; most cells are empty, and the system's job is to predict the empty cells. (Leskovec et al.)
> - **Business analytics:** the use of data, statistics and models to understand business performance and to make better decisions.

![[recommender-system-diagram.png|420]]
*Figure: the basic recommender system: the user and the stored data feed the system, which outputs a ranked list of recommendations. Credit: unknown author, Public domain, https://commons.wikimedia.org/wiki/File:Recommender-system-diagram.png.*

## 3. Types of recommendation systems

```mermaid
flowchart TD
  R["Recommendation<br/>systems"]:::inp --> CB["Content-based"]:::pro
  R --> CF["Collaborative<br/>filtering"]:::pro
  R --> HY["Hybrid"]:::pro
  CF --> T
  subgraph T ["CF types"]
  direction TB
  UB["User-based"] ~~~ IB["Item-based"] ~~~ MF["Model-based:<br/>matrix factorisation"]
  end
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```

1. **Content-based filtering.** Recommends items **similar to what the user liked**, using item features (genre, actors, keywords). Each item gets a feature profile; the user's profile is built from the items they liked. *Example:* a user who watched three Christopher Nolan science-fiction films is shown *Interstellar*.
2. **Collaborative filtering (CF).** Recommends items that **similar users liked**, using only the ratings, not the item features.
   - **User-based:** find users similar to you, recommend what they liked. *Example:* "users like you also watched…".
   - **Item-based:** find items similar to the ones you liked, where similarity is computed from who rated them. *Example:* Amazon's "customers who bought this item also bought". Amazon described its item-to-item method in 2003.
   - **Model-based (matrix factorisation):** learn hidden "taste" factors for users and items. *Example:* this approach was central to the winning team of the **Netflix Prize** (2009), which offered US$1 million for improving Netflix's rating predictions by 10%.
3. **Hybrid.** Combines the two to cover each other's weaknesses. *Example:* Netflix uses viewing history (collaborative) and genres and tags (content).

```mermaid
flowchart TD
  U["User's history"]:::inp --> CB["Content-based:<br/>item features"]:::pro
  U --> CF["Collaborative:<br/>similar users' ratings"]:::pro
  CB --> H["Hybrid:<br/>combine the scores"]:::dec
  CF --> H
  H --> R["Final recommendations"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
A hybrid runs both methods and merges their scores, so each covers the other's blind spot.

## 4. Worked example: user-based collaborative filtering

Utility matrix (ratings 1–5; ? = not rated):

| User | Inception | Interstellar | Tenet | Titanic | The Notebook |
|---|---|---|---|---|---|
| Alice | 5 | 4 | **?** | 1 | 1 |
| Bob | 4 | 5 | 5 | 1 | ? |
| Carol | 1 | 1 | 2 | 5 | 4 |

**Goal:** predict Alice's rating for *Tenet*.

**Step 1: similarity (cosine) on films both users rated.** cos(a, b) = a·b / (‖a‖ ‖b‖).
- Alice–Bob (Inception, Interstellar, Titanic): (5, 4, 1)·(4, 5, 1) = 20 + 20 + 1 = 41; ‖a‖ = ‖b‖ = √42; similarity = 41 / 42 = **0.976**.
- Alice–Carol (Inception, Interstellar, Titanic, Notebook): (5, 4, 1, 1)·(1, 1, 5, 4) = 18; ‖a‖ = ‖b‖ = √43; similarity = 18 / 43 = **0.419**.

**Step 2: weighted average of neighbours' ratings for Tenet.**
prediction = (0.976 × 5 + 0.419 × 2) / (0.976 + 0.419) = **4.10**

> [!success] Result
> Alice's predicted rating for *Tenet* is **4.10**, so Tenet is recommended. Bob, whose tastes match Alice's, rated it 5, and his opinion counts more than Carol's.

> [!example] Draw this in the exam

```mermaid
flowchart TD
  UM["Utility matrix:<br/>users x items"]:::inp --> SIM["Compute similarity<br/>between users"]:::pro
  SIM --> NB["Pick most similar<br/>users: neighbours"]:::pro
  NB --> PR["Weighted average<br/>of their ratings"]:::pro
  PR --> TOP["Recommend items with<br/>highest predicted rating"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```

## 5. Comparison and challenges
| Basis | Content-based | Collaborative filtering |
|---|---|---|
| Uses | Item features | Ratings of many users |
| Idea | "More like what you liked" | "People like you liked this" |
| New item (no ratings) | Can recommend it | Cannot (cold start) |
| New user | Needs a few likes | Cannot (cold start) |
| Surprise / variety | Low (stays in the same genre) | High (finds unexpected items) |
| Example | Spotify songs with similar audio features | Amazon "customers also bought" |

**Challenges**
- **Cold start.** No data for new users or items. *Example:* a new film has no ratings, so CF cannot suggest it; Netflix asks new users to pick a few titles they like.
- **Sparsity.** Most of the matrix is empty. *Example:* a user rates a few dozen of thousands of titles.
- **Scalability.** Millions of users × items. *Example:* item similarities are pre-computed offline.
- **Filter bubble.** Users see only more of the same. *Example:* a news app showing one political view.
- **Shilling attacks.** Fake ratings push a product. *Example:* sellers posting fake 5-star reviews.

```mermaid
flowchart TD
  subgraph CH ["Challenges"]
  direction TB
  c1["Cold start:<br/>new user or item"] ~~~ c2["Sparsity:<br/>matrix mostly empty"] ~~~ c3["Scalability:<br/>millions x millions"] ~~~ c4["Filter bubble"] ~~~ c5["Shilling attacks"]
  end
  CH --> W["Weaker or biased<br/>recommendations"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Five problems, one result: poorer recommendations.

![[recommender-feedback-loop.png|420]]
*Figure: the recommender feedback loop: the platform's model recommends, the user interacts, and those interactions retrain the model, which is how a filter bubble builds up. Credit: Metalicat, CC0, https://commons.wikimedia.org/wiki/File:Recommender_feedback_loop.svg.*

## 6. Business analytics
**Four types (in increasing value and difficulty)**

```mermaid
flowchart TD
  DE["Descriptive:<br/>what happened?"]:::inp --> DI["Diagnostic:<br/>why did it happen?"]:::pro
  DI --> PR["Predictive:<br/>what will happen?"]:::pro
  PR --> PS["Prescriptive:<br/>what should we do?"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```

| Type | Question | Technique | Example |
|---|---|---|---|
| Descriptive | What happened? | Reports, dashboards, averages | Sales fell 8% last quarter |
| Diagnostic | Why did it happen? | Drill-down, correlation | The fall was in one region after a price rise |
| Predictive | What will happen? | Regression, classification, forecasting | Which customers are likely to leave next month |
| Prescriptive | What should we do? | Optimisation, simulation, recommendations | Offer a discount to the 500 customers most likely to leave |

**Applications of business analytics**
1. **Customer segmentation.** *Example:* clustering customers by spending for targeted offers.
2. **Churn prediction.** *Example:* a telecom company predicts which subscribers will switch operators.
3. **Recommendations and cross-selling.** *Example:* Amazon and Flipkart product suggestions.
4. **Market basket analysis.** Association rules on purchases. *Example:* {bread, butter} → {jam} decides shelf placement.
5. **Demand forecasting and inventory.** *Example:* a supermarket orders more umbrellas before the monsoon.
6. **Pricing.** *Example:* airline and ride-hailing fares change with demand.
7. **Fraud detection.** *Example:* banks flag unusual card transactions.

Recommendation systems are **prescriptive analytics** at the level of each customer: they predict preference and then act on it by choosing what to show.

## 7. Conclusion
Recommendation systems predict the empty cells of the user-item utility matrix. Content-based filtering uses item features, collaborative filtering uses the ratings of similar users or items, and hybrid systems combine both; the worked example predicted a 4.10 rating from two neighbours. They face cold start, sparsity and scalability problems. They belong to business analytics, which moves from descriptive to diagnostic, predictive and prescriptive analysis to support decisions such as churn prevention, pricing and inventory.

> [!tip] Remember
> - Utility matrix: users × items, mostly empty; predict the blanks.
> - Content-based = item features; collaborative = other users' ratings; hybrid = both.
> - CF: user-based, item-based (Amazon), model-based (Netflix Prize, matrix factorisation).
> - Cosine similarity, then a similarity-weighted average of neighbours' ratings.
> - Challenges: cold start, sparsity, scalability, filter bubble, shilling.
> - Business analytics: descriptive → diagnostic → predictive → prescriptive.

Previous: [[DS-U4-01 Prediction and Elections]] · Next: [[DS-U4-03 Clustering Techniques and Applications]] · [[DS - Home]]
