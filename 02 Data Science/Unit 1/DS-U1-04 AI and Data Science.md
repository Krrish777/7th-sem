---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 1
syllabus_topics:
  - "AI and data science"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# AI and Data Science

> [!question] Likely question [predicted, not from a paper]
> "Explain the relationship between artificial intelligence and data science. How do they differ?"
> "What is artificial intelligence? Discuss the role of AI in data science with applications."
>
> **For 7 marks write:** sections 2, 3 and 5 (definitions, relationship diagram, comparison table).

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: Russell and Norvig, *Artificial Intelligence: A Modern Approach*; Cielen, Meysman and Ali, *Introducing Data Science* (Manning, 2016).

## 1. Introduction
When Google Maps predicts that a drive will take 42 minutes, data science supplies the analysis of past traffic and artificial intelligence supplies the system that makes the prediction automatically for every user. The two fields overlap heavily but are not the same.

## 2. Definitions
> [!note] Definitions
> - **Artificial intelligence (AI):** the branch of computer science that builds systems able to perform tasks that normally need human intelligence, such as perceiving, reasoning, learning and making decisions. The term was coined by John McCarthy for the 1956 Dartmouth workshop.
> - **Machine learning (ML):** a subset of AI in which systems learn patterns from data instead of being explicitly programmed.
> - **Deep learning (DL):** a subset of ML that uses neural networks with many layers.
> - **Data science:** the field that extracts knowledge from data using statistics, computing and domain knowledge.

## 3. Relationship between AI and data science

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  AI["Artificial<br/>Intelligence"]:::inp --> ML["Machine<br/>Learning"]:::out
  DS["Data<br/>Science"]:::inp --> ML
  DS --> OUT
  ML --> DL["Deep<br/>Learning"]:::proc
  subgraph OUT ["Data science outside AI"]
  direction TB
  ST["Statistics and<br/>Visualisation"]:::proc ~~~ DE["Data Engineering<br/>and Cleaning"]:::proc
  end
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: both AI and data science point into machine learning (green), the shared ground; data science also covers statistics and cleaning outside AI.

> [!example] Draw this in the exam
> Draw AI as a large circle containing ML, and DL inside ML. Draw data science as a second circle that overlaps AI over ML, and also covers statistics, visualisation and data cleaning outside AI.

![[ai-ml-dl-nested.png|420]]
*Figure: the nested circles to draw: deep learning inside machine learning inside artificial intelligence. Credit: Original file: Avimanyu786 SVG version: Tukijaaliwa, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:AI-ML-DL.svg.*

![[data-science-venn-diagram.png|420]]
*Figure: data science as the overlap of mathematics, computer science and domain expertise; machine learning sits on the maths and computer science overlap, which is where data science meets AI. Credit: Colohisto, CC BY 4.0, https://commons.wikimedia.org/wiki/File:Data_science_disciplines_Venn_diagram_en.svg.*

**Machine learning is the common ground.** Data science uses ML as one of its tools; AI uses ML as its main way of learning.

1. **Data science supplies the data AI needs.** AI systems learn from data that has been collected, cleaned and labelled. *Example:* the ImageNet dataset of over a million labelled images made the 2012 AlexNet breakthrough in image recognition possible.
2. **AI supplies tools for data science.** ML algorithms find patterns too complex for manual analysis. *Example:* a random forest predicting loan default from hundreds of customer variables.
3. **Data science evaluates AI.** Statistical testing checks whether an AI system is accurate and fair. *Example:* measuring a face-recognition system's error rate separately for different groups of people.
4. **AI automates data science.** AI tools now help with cleaning, feature selection and model choice (AutoML). *Example:* Google Cloud AutoML trains a model from a labelled dataset with little manual tuning.
5. **Both share a goal of decisions from data.** Data science informs a human decision; AI often takes the decision itself. *Example:* data science tells a bank which customers are risky; an AI system blocks a suspicious card payment instantly.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  DS["Data science"]:::inp -->|"clean, labelled data<br/>and evaluation"| AI["Artificial<br/>intelligence"]:::proc
  AI -->|"learning tools<br/>and AutoML"| DS
  AI --> D["Decisions<br/>from data"]:::out
  DS --> D
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: each field feeds the other, and both end in decisions taken from data.

> [!example] Draw this in the exam
> Draw the two-way arrows between data science and AI with what each gives the other written on the arrow.

## 4. Types of AI
- **Narrow (weak) AI.** Does one specific task well. All AI in use today is narrow. *Example:* Siri or Alexa understanding voice commands.
- **General (strong) AI.** Would match humans across all intellectual tasks. It does not exist yet. *Example:* a machine that could learn any job a human can.
- **Rule-based (symbolic) AI.** Follows hand-written rules. *Example:* early expert systems such as MYCIN, which suggested antibiotics using if-then rules.
- **Learning-based AI.** Learns from data. *Example:* DeepMind's AlphaGo, which defeated Go champion Lee Sedol in 2016.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  AI["Types of AI"]:::inp --> C["By capability"]:::proc
  AI --> M["By method"]:::proc
  C --> C1["Narrow AI:<br/>Siri, Alexa"]:::out
  C1 --> C2["General AI:<br/>does not exist yet"]:::bad
  M --> M1["Rule-based:<br/>MYCIN"]:::out
  M1 --> M2["Learning-based:<br/>AlphaGo"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: classify AI two ways, by how capable it is and by how it gets its knowledge; general AI is red because it does not exist yet.

![[neural-network.png|420]]
*Figure: a neural network with an input, a hidden and an output layer; deep learning stacks many hidden layers like the middle one. Credit: Glosser.ca, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Colored_neural_network.svg.*

## 5. AI vs data science

| Basis | Artificial Intelligence | Data Science |
|---|---|---|
| Aim | Build machines that act intelligently | Extract knowledge and insight from data |
| Output | An autonomous system or product | Insights, reports, predictions, models |
| Decision-maker | Often the machine itself | Usually a human using the results |
| Core techniques | ML, deep learning, search, reasoning, NLP, computer vision | Statistics, data cleaning, visualisation, ML |
| Role of data | Fuel for learning | The main object of study |
| Scope | Includes robotics and reasoning without big data | Includes analysis without any AI |
| Example | Self-driving car steering itself | Report on why Delhi road accidents peak in winter |

## 6. Role of AI in the data science process
- **Data collection.** *Example:* speech-to-text converts call-centre recordings into text for analysis.
- **Data cleaning.** *Example:* ML models detect duplicate customer records with different spellings.
- **Exploration.** *Example:* clustering groups shoppers into segments without predefined labels.
- **Modelling.** *Example:* a neural network predicts demand for each product in each store.
- **Deployment.** *Example:* a trained spam filter runs on every incoming Gmail message.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  P1["Data collection:<br/>speech-to-text"]:::inp --> P2["Cleaning:<br/>find duplicates"]:::proc
  P2 --> P3["Exploration:<br/>clustering"]:::proc
  P3 --> P4["Modelling:<br/>neural network"]:::proc
  P4 --> P5["Deployment:<br/>Gmail spam filter"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: AI has a job at every step of the data science process, from collecting data to running the final model.

## 7. Applications where both work together
- **Healthcare.** *Example:* deep-learning models that grade diabetic retinopathy from retinal photographs, tested in Indian eye hospitals such as Aravind.
- **Finance.** *Example:* real-time card-fraud detection.
- **Retail.** *Example:* Amazon's product recommendations.
- **Agriculture.** *Example:* detecting crop disease from a photo of a leaf taken on a phone.
- **Language.** *Example:* Google Translate learning translation from large text collections.

## 8. Roles in practice

| Role | Main work | Example task |
|---|---|---|
| Data analyst | Reports and dashboards on past data | Monthly sales summary by region |
| Data scientist | Questions, models and insights | Predicting which customers will churn |
| ML / AI engineer | Building and running AI systems at scale | Serving a recommendation model to millions of users |

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  R1["Data analyst:<br/>reports on the past"]:::inp --> R2["Data scientist:<br/>models and insight"]:::proc
  R2 --> R3["ML / AI engineer:<br/>systems at scale"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: moving down, the work shifts from describing the past to running AI systems for millions of users.

## 9. Limitations and concerns
- **Bias from data.** *Example:* Amazon dropped an experimental hiring tool (reported by Reuters, 2018) because it marked down CVs that mentioned women's activities.
- **Lack of explanation.** *Example:* a deep model rejects a loan but cannot state the reason in plain terms.
- **Dependence on data quality.** *Example:* a model trained on city patients performs worse on rural patients.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  L["AI concerns"]:::inp --> D["From the data"]:::proc
  L --> M["From the model"]:::proc
  D --> B["Bias:<br/>Amazon hiring tool"]:::bad
  B --> Q["Quality gap:<br/>city vs rural"]:::bad
  M --> E["No plain<br/>explanation"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: two of the three concerns come from the data itself, which is why data science checks matter for AI.

## 10. Conclusion
AI aims to build systems that act intelligently; data science aims to understand data. Machine learning is where they meet. Data science provides the clean data and evaluation that AI needs, and AI provides the learning methods and automation that make modern data science possible. Neither replaces the other.

> [!tip] Remember
> - AI > ML > DL are nested; data science overlaps AI at ML.
> - AI builds acting systems; data science produces insight for decisions.
> - Data science gives AI data and evaluation; AI gives data science learning tools.
> - All AI in use today is narrow AI.
> - Draw the overlap diagram and the comparison table.
> - Mention bias: AI copies the faults in its data.

Previous: [[DS-U1-03 Statistical Modelling and Algorithm Modelling]] · Next: [[DS-U1-05 Myths of Data Science]] · [[DS - Home]]
