---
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
flowchart TD
  AI["Artificial Intelligence"] --> ML["Machine Learning"]
  ML --> DL["Deep Learning"]
  DS["Data Science"] --> ST["Statistics and<br/>Visualisation"]
  DS --> ML
  DS --> DE["Data Engineering<br/>and Cleaning"]
```

> [!example] Draw this in the exam
> Draw AI as a large circle containing ML, and DL inside ML. Draw data science as a second circle that overlaps AI over ML, and also covers statistics, visualisation and data cleaning outside AI.

**Machine learning is the common ground.** Data science uses ML as one of its tools; AI uses ML as its main way of learning.

1. **Data science supplies the data AI needs.** AI systems learn from data that has been collected, cleaned and labelled. *Example:* the ImageNet dataset of over a million labelled images made the 2012 AlexNet breakthrough in image recognition possible.
2. **AI supplies tools for data science.** ML algorithms find patterns too complex for manual analysis. *Example:* a random forest predicting loan default from hundreds of customer variables.
3. **Data science evaluates AI.** Statistical testing checks whether an AI system is accurate and fair. *Example:* measuring a face-recognition system's error rate separately for different groups of people.
4. **AI automates data science.** AI tools now help with cleaning, feature selection and model choice (AutoML). *Example:* Google Cloud AutoML trains a model from a labelled dataset with little manual tuning.
5. **Both share a goal of decisions from data.** Data science informs a human decision; AI often takes the decision itself. *Example:* data science tells a bank which customers are risky; an AI system blocks a suspicious card payment instantly.

## 4. Types of AI
- **Narrow (weak) AI.** Does one specific task well. All AI in use today is narrow. *Example:* Siri or Alexa understanding voice commands.
- **General (strong) AI.** Would match humans across all intellectual tasks. It does not exist yet. *Example:* a machine that could learn any job a human can.
- **Rule-based (symbolic) AI.** Follows hand-written rules. *Example:* early expert systems such as MYCIN, which suggested antibiotics using if-then rules.
- **Learning-based AI.** Learns from data. *Example:* DeepMind's AlphaGo, which defeated Go champion Lee Sedol in 2016.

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

## 9. Limitations and concerns
- **Bias from data.** *Example:* Amazon dropped an experimental hiring tool (reported by Reuters, 2018) because it marked down CVs that mentioned women's activities.
- **Lack of explanation.** *Example:* a deep model rejects a loan but cannot state the reason in plain terms.
- **Dependence on data quality.** *Example:* a model trained on city patients performs worse on rural patients.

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
