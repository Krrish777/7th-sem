---
type: "topic"
subject: "Data Science"
unit: 4
syllabus_topics:
  - "text analytics"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Text Analytics

> [!question] Asked: GU paper T-11718, Q9(b), 7 marks
> "What is Text Analytics? Discuss its importance and techniques used in analyzing textual data."
>
> **For 7 marks write:** sections 2, 3, the pipeline diagram, and section 4(a), (b) and (d). **For 14 marks** add the TF-IDF worked example and cosine similarity (4c), applications and challenges (5).

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. Follows Manning, Raghavan & Schütze, *Introduction to Information Retrieval* (tokenisation, stemming, TF-IDF, vector-space model) and Jurafsky & Martin, *Speech and Language Processing* (classification, sentiment, named entities). The TF-IDF and cosine numbers were computed in code. The same answer, sized for the paper, is in [[GU T-11718 Q9 Solutions]].

## 1. Introduction
Emails, reviews, social-media posts, support tickets, contracts and news are **text**: unstructured data with no rows and columns. Computers cannot average or chart a paragraph directly. **Text analytics** turns such text into numbers and structured facts that can be counted, compared, searched and modelled.

## 2. Definition
> [!note] Definition: Text analytics
> **Text analytics** (text mining) is the process of deriving useful, structured information from **unstructured text** by combining natural language processing (NLP), statistics and machine learning. Text is cleaned, converted into a numerical representation (such as TF-IDF vectors), and then analysed to classify documents, measure sentiment, extract entities, find topics or retrieve relevant documents.

> [!example] Draw this (Diagram 1: text analytics pipeline)
~~~
  ┌────────────┐   ┌────────────────┐   ┌──────────────────┐   ┌──────────────────┐   ┌────────────┐
  │ 1. Collect │──►│ 2. Pre-process │──►│ 3. Represent     │──►│ 4. Analyse       │──►│ 5. Insight │
  │ reviews,   │   │ tokenise, case,│   │ bag of words,    │   │ classify, cluster│   │ dashboards,│
  │ emails,    │   │ stop words,    │   │ TF-IDF, n-grams, │   │ sentiment, NER,  │   │ alerts,    │
  │ web, docs  │   │ stem/lemmatise │   │ embeddings       │   │ topics, search   │   │ decisions  │
  └────────────┘   └────────────────┘   └──────────────────┘   └──────────────────┘   └────────────┘
       raw text           clean tokens         numbers (vectors)       patterns            action
~~~

## 3. Importance of text analytics
1. **Most organisational data is text.** Reviews, emails, chats and documents far outnumber structured records; ignoring them ignores most of what customers and staff say.
2. **Scale:** no team can read millions of messages; text analytics reads them all, consistently and quickly.
3. **Customer insight:** sentiment and topic analysis of reviews and social media show what customers like or complain about, in near real time.
4. **Automation:** routing support tickets, filtering spam, tagging documents and screening CVs without manual reading.
5. **Search and knowledge:** information retrieval and question answering find the right document from a short query.
6. **Risk and compliance:** detecting fraud signals, policy breaches or safety issues in claims, contracts and reports.
7. **Better decisions:** text-derived features (sentiment, topics) can be joined with structured data in data-science models.

## 4. Techniques used in analysing textual data
**(a) Pre-processing (cleaning the text)**

| Technique | What it does | Example |
|---|---|---|
| Tokenisation | Split text into words (tokens) | "Great camera!" → [great, camera, !] |
| Lower-casing, punctuation removal | Make "Phone" and "phone" the same token | "Phone!" → phone |
| Stop-word removal | Drop very common words with little meaning | "the phone has a great camera" → phone, great, camera |
| Stemming (Porter) | Cut words to a crude root | connected, connecting, connection → connect |
| Lemmatisation | Reduce to dictionary form using grammar | ran → run; better → good |
| N-grams | Keep word sequences | "not good" as one bigram keeps the negation |

**(b) Representation: turning text into numbers.** In the **bag-of-words / vector-space model** each document becomes a vector with one dimension per vocabulary term; word order is ignored.

> [!example] Draw this (Diagram 2: term-document matrix for the example below)
~~~
                 battery  camera  great  phone  poor     ← terms (vocabulary)
   D1  ────────►    0        1      1      1      0      raw counts
   D2  ────────►    1        0      0      1      1
   D3  ────────►    1        1      2      0      0
   each row is a document vector; each column is a term
~~~

**(c) TF-IDF weighting (Manning, Raghavan & Schütze).** Raw counts over-weight words that appear everywhere. TF-IDF rewards words that are frequent **in a document** but rare **across documents**:
- **tf(t, d)** = (count of t in d) / (number of terms in d)
- **idf(t)** = log₁₀(N / df(t)), where N = number of documents and df(t) = number of documents containing t
- **tf-idf(t, d) = tf(t, d) × idf(t)**

**Worked example (computed in Python).** Documents after pre-processing (stop words removed): D1 = "phone great camera"; D2 = "phone battery poor"; D3 = "great camera great battery". N = 3.
One substitution: "poor" appears only in D2, so df = 1, idf = log₁₀(3/1) = 0.4771; tf in D2 = 1/3 = 0.3333; tf-idf = 0.3333 × 0.4771 = **0.1590**. Every other term appears in 2 documents, so idf = log₁₀(3/2) = 0.1761.

| Term | df | idf | TF-IDF in D1 | TF-IDF in D2 | TF-IDF in D3 |
|---|---|---|---|---|---|
| battery | 2 | 0.1761 | 0 | 0.0587 | 0.0440 |
| camera | 2 | 0.1761 | 0.0587 | 0 | 0.0440 |
| great | 2 | 0.1761 | 0.0587 | 0 | 0.0880 |
| phone | 2 | 0.1761 | 0.0587 | 0.0587 | 0 |
| poor | 1 | 0.4771 | 0 | **0.1590** | 0 |

**Using the vectors: cosine similarity.** cos(d₁, d₂) = d₁·d₂ / (‖d₁‖ ‖d₂‖). Results: D1–D3 = **0.7071** (both about a great camera), D1–D2 = 0.1889, D2–D3 = 0.1336. For the search query "great camera", the scores are D3 = **0.8660**, D1 = 0.8165, D2 = 0, so D3 is ranked first. "poor" gets the highest weight in D2 because it is the word that makes D2 different.

**(d) Analysis techniques**

| Technique | Purpose | Typical method |
|---|---|---|
| Text classification | Assign a label (spam/ham, topic) | Naive Bayes, logistic regression, SVM on TF-IDF |
| Sentiment analysis | Positive / negative / neutral opinion | Lexicon word lists or a trained classifier |
| Named entity recognition (NER) | Find people, places, organisations, dates | Sequence labelling (CRF, neural taggers) |
| Topic modelling | Discover themes in a collection | Latent Dirichlet Allocation (LDA) |
| Document clustering | Group similar documents without labels | k-means on TF-IDF vectors with cosine similarity |
| Information retrieval | Rank documents for a query | TF-IDF / BM25 + cosine similarity |
| Summarisation, keyword extraction | Short version, key terms | Highest TF-IDF sentences or terms; neural models |
| Word embeddings | Capture meaning ("good" ≈ "great") | word2vec, GloVe, transformer models |

## 5. Applications and challenges
**Applications:** review and social-media sentiment monitoring, spam filtering, chatbots and ticket routing, resume screening, search engines, news categorisation, medical-record mining.
**Challenges:** ambiguity ("bank" of a river or a bank), sarcasm and negation ("not bad"), spelling errors and slang, many languages, very large and sparse vectors, and privacy of personal text.

## 6. Conclusion
Text analytics converts unstructured text into structured, numerical information. Its pipeline is collect → pre-process → represent (bag of words, TF-IDF) → analyse (classification, sentiment, NER, topics, clustering, retrieval) → act. The worked example shows TF-IDF giving the distinctive word "poor" the highest weight, and cosine similarity ranking the most relevant document first for a query.

> [!tip] Remember
> - Text = unstructured; text analytics = NLP + statistics + ML to structure it.
> - Pipeline: collect → pre-process → represent → analyse → insight.
> - Pre-processing: tokenise, lower-case, stop words, stem/lemmatise, n-grams.
> - TF-IDF = tf × log(N/df): frequent in the document, rare in the collection.
> - Cosine similarity compares document vectors.
> - Techniques: classification, sentiment, NER, topic modelling (LDA), clustering, retrieval.
> - Challenges: ambiguity, sarcasm, negation, slang, many languages, sparsity, privacy.

Previous: [[DS-U4-03 Clustering Techniques and Applications]] · [[DS - Home]]
