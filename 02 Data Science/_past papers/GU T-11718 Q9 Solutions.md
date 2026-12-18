---
type: "paper-solution"
subject: "Data Science"
paper_code: "T-11718"
section: "Q9 (Unit IV)"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
  - "past-paper"
  - "gu-paper"
---

# GU T-11718 (Data Science) · Q9 Solutions

Topic notes with the full 14-mark versions: [[DS-U4-03 Clustering Techniques and Applications]] · [[DS-U4-04 Text Analytics]] · [[DS - Home]]

> [!info] How to use this file
> - **Source of the questions:** the photographed last page of the GU Data Science paper (code T-11718, scan `scans/GU T-11718 page 6.jpeg`); question wording is copied exactly. Only Q9 is visible on that page.
> - **Length:** each 7-mark part fills **3.5-4 pages** (about 850-1,000 handwritten words plus the diagrams and tables).
> - **Sources:** there are no Data Science course notes yet (the professor's PDFs are empty), so these answers follow standard textbooks: Han, Kamber & Pei, *Data Mining: Concepts and Techniques* (3rd ed., chapters 10-11 on cluster analysis); Manning, Raghavan & Schütze, *Introduction to Information Retrieval* (tokenisation and stemming, tf-idf and the vector-space model, flat and hierarchical clustering); Jurafsky & Martin, *Speech and Language Processing* (tokenisation, text classification and sentiment, named entities, embeddings). Check the course syllabus wording once it is available.
> - The k-means and TF-IDF numbers were computed and checked in Python.

---

## Q9(a) Short note on clustering techniques and their applications (7 marks)

> [!question] Q9(a) · 7 marks (exact wording from the paper)
> Write a short note on Clustering techniques and their applications.

*Page plan: Page 1: introduction, definition (boxed), Diagram 1 (data before and after clustering), distance measures · Page 2: types of clustering techniques, Diagram 2 (dendrogram), comparison table · Page 3: k-means algorithm and worked example · Page 4: evaluation, applications table, advantages and limitations, conclusion.*

### 1. Introduction
Much real data has no labels: customer records, documents, pixels, gene readings. **Clustering** finds natural groups in such data without being told what the groups are. It is the main technique of **unsupervised learning** and is often the first step of data exploration: the groups are found first, and analysts name and use them afterwards.

### 2. Definition
> [!note] Definition: Clustering
> **Clustering** (cluster analysis) is the process of partitioning a set of data objects into subsets (**clusters**) so that objects in the same cluster are **similar** to one another and **dissimilar** to objects in other clusters. Similarity is measured by a distance function on the attributes. Because no class labels are used, clustering is **unsupervised** ("learning by observation"). (Han, Kamber & Pei)

**Good clustering:** high **intra-cluster** similarity (tight clusters) and low **inter-cluster** similarity (well separated).

> [!example] Draw this (Diagram 1: the example data before and after clustering)
~~~
   5 ┤                    F
   4 ┤                D   E
   3 ┤            G
   2 ┤    C
   1 ┤    A   B
     └────┬───┬───┬───┬───┬─── x
          1   2   3   4   5

   AFTER k-means (k = 2):  cluster 1 = {A, B, C}, centroid ✚ (1.33, 1.33)
                           cluster 2 = {D, E, F, G}, centroid ✚ (4.25, 4)
   draw a loop around each group and mark ✚ at each centroid
~~~

### 3. Distance (similarity) measures
For points p = (p₁ … pₙ) and q = (q₁ … qₙ):
- **Euclidean:** d(p, q) = √Σ(pᵢ − qᵢ)² (the usual choice; used below).
- **Manhattan:** d(p, q) = Σ|pᵢ − qᵢ|.
- **Cosine similarity** for text vectors: cos θ = p·q / (‖p‖‖q‖).
Attributes on different scales must be **normalised** first, or the attribute with the largest range dominates the distance.

### 4. Types of clustering techniques
1. **Partitioning methods:** divide n objects into k groups, then improve the groups by moving objects. **k-means** represents each cluster by its mean (centroid); **k-medoids (PAM)** uses an actual object, which is less affected by outliers.
2. **Hierarchical methods:** build a tree of clusters (a **dendrogram**). **Agglomerative** (bottom-up, AGNES) starts with each object alone and merges the two closest clusters at each step; **divisive** (top-down, DIANA) starts with one cluster and splits. Closeness of clusters: single link (closest pair), complete link (farthest pair), average link.
3. **Density-based methods:** a cluster is a dense region separated by sparse regions. **DBSCAN** uses a radius ε and a minimum count MinPts: core points have at least MinPts neighbours within ε; clusters grow from core points; isolated points are labelled **noise**. Finds clusters of any shape.
4. **Grid-based methods:** quantise the space into cells and cluster the cells (**STING**, **CLIQUE**); very fast on large data.
5. **Model-based methods:** assume the data come from a mixture of distributions and fit it, e.g. **Gaussian mixture with the EM algorithm**; gives each point a probability of belonging to each cluster (soft clustering).

> [!example] Draw this (Diagram 2: dendrogram, agglomerative clustering of 5 points)
~~~
   height = distance at which clusters merge
       ┤        ┌──────────────┐     ← cut below this level → 2 clusters
       │        │              │       {P, Q, R} and {S, T}
       ┤    ┌───┴──┐        ┌──┴──┐
       ┤  ┌─┴─┐    │        │     │
       │  P   Q    R        S     T
   merge order: (P,Q) → (PQ,R) → (S,T) → all (schematic)
~~~

| Basis | Partitioning (k-means) | Hierarchical | Density-based (DBSCAN) |
|---|---|---|---|
| Needs k in advance? | Yes | No (cut the tree) | No (needs ε, MinPts) |
| Cluster shape | Roughly spherical | Depends on linkage | Any shape |
| Outliers / noise | Sensitive | Sensitive (single link chains) | Labelled as noise |
| Cost | Fast, O(nkt) | Slow, O(n²) or more | Moderate with an index |
| Output | k flat clusters | Tree of nested clusters | Clusters + noise points |

### 5. k-means algorithm
1. Choose k and pick k initial centroids (e.g. k objects).
2. **Assign** each object to the nearest centroid.
3. **Update** each centroid as the mean of its objects.
4. Repeat 2–3 until the assignments (centroids) stop changing.
It minimises the **sum of squared errors SSE = Σ over clusters Σ over points ‖p − cᵢ‖²**.

### 6. Worked example (computed in Python)
**Data:** A(1, 1), B(2, 1), C(1, 2), D(4, 4), E(5, 4), F(5, 5), G(3, 3). k = 2; initial centroids c₁ = A(1, 1), c₂ = B(2, 1). One substitution: d(G, c₁) = √((3 − 1)² + (3 − 1)²) = √8 = 2.8284; d(G, c₂) = √(1 + 4) = 2.2361, so G → C2.

| Iteration | Centroids used | Cluster 1 | Cluster 2 | New centroids | SSE (new) |
|---|---|---|---|---|---|
| 1 | (1, 1), (2, 1) | A, C | B, D, E, F, G | (1, 1.5), (3.8, 3.4) | 16.5 |
| 2 | (1, 1.5), (3.8, 3.4) | A, B, C | D, E, F, G | (1.3333, 1.3333), (4.25, 4) | 6.0833 |
| 3 | (1.3333, 1.3333), (4.25, 4) | A, B, C | D, E, F, G | unchanged | 6.0833 |

> [!success] Result
> Converged after 3 iterations: **C1 = {A, B, C}, centroid (1.3333, 1.3333); C2 = {D, E, F, G}, centroid (4.25, 4)**; SSE fell from 16.5 to 6.0833. In iteration 2, B moved from C2 to C1 (distance 1.118 to (1, 1.5) vs 3 to (3.8, 3.4)): the poor start was corrected.

### 7. Evaluating clusters
- **SSE / within-cluster variance:** lower is tighter; the **elbow method** plots SSE against k and picks the bend.
- **Silhouette coefficient** (−1 to 1): compares a point's distance to its own cluster with the nearest other cluster; near 1 is good.
- **External check:** if some labels exist, compare clusters with them (purity).

### 8. Applications

| Field | Use of clustering |
|---|---|
| Marketing | Customer segmentation for targeted offers |
| Information retrieval | Grouping documents and search results by topic |
| Image processing | Image segmentation, colour quantisation |
| Fraud and security | Outlier (anomaly) detection: points far from every cluster |
| Biology and medicine | Grouping genes with similar expression; patient subgroups |
| City planning, insurance | Grouping houses by type, value and location; policy-holder groups |

| Advantages | Limitations |
|---|---|
| No labelled data needed | Result depends on distance measure and scaling |
| Reveals hidden structure; good first look at data | k-means needs k and is sensitive to start and outliers |
| Reduces large data to a few representatives | Clusters still need a human to interpret them |

### 9. Conclusion
Clustering groups unlabelled data by similarity. The main techniques are partitioning (k-means, k-medoids), hierarchical, density-based (DBSCAN), grid-based and model-based (EM). In the example, k-means separated seven points into two clusters in three iterations. Its applications range from customer segmentation and document grouping to image segmentation and fraud detection.

---

## Q9(b) Text Analytics: meaning, importance and techniques (7 marks)

> [!question] Q9(b) · 7 marks (exact wording from the paper)
> What is Text Analytics? Discuss its importance and techniques used in analyzing textual data.

*Page plan: Page 1: introduction, definition (boxed), Diagram 1 (text analytics pipeline), importance · Page 2: pre-processing techniques with examples (table), representation: bag of words, Diagram 2 (term-document matrix) · Page 3: TF-IDF formula and worked example, cosine similarity · Page 4: analysis techniques table, applications, challenges, conclusion.*

### 1. Introduction
Emails, reviews, social-media posts, support tickets, contracts and news are **text**: unstructured data with no rows and columns. Computers cannot average or chart a paragraph directly. **Text analytics** turns such text into numbers and structured facts that can be counted, compared, searched and modelled.

### 2. Definition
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

### 3. Importance of text analytics
1. **Most organisational data is text.** Reviews, emails, chats and documents far outnumber structured records; ignoring them ignores most of what customers and staff say.
2. **Scale:** no team can read millions of messages; text analytics reads them all, consistently and quickly.
3. **Customer insight:** sentiment and topic analysis of reviews and social media show what customers like or complain about, in near real time.
4. **Automation:** routing support tickets, filtering spam, tagging documents and screening CVs without manual reading.
5. **Search and knowledge:** information retrieval and question answering find the right document from a short query.
6. **Risk and compliance:** detecting fraud signals, policy breaches or safety issues in claims, contracts and reports.
7. **Better decisions:** text-derived features (sentiment, topics) can be joined with structured data in data-science models.

### 4. Techniques used in analysing textual data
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

### 5. Applications and challenges
**Applications:** review and social-media sentiment monitoring, spam filtering, chatbots and ticket routing, resume screening, search engines, news categorisation, medical-record mining.
**Challenges:** ambiguity ("bank" of a river or a bank), sarcasm and negation ("not bad"), spelling errors and slang, many languages, very large and sparse vectors, and privacy of personal text.

### 6. Conclusion
Text analytics converts unstructured text into structured, numerical information. Its pipeline is collect → pre-process → represent (bag of words, TF-IDF) → analyse (classification, sentiment, NER, topics, clustering, retrieval) → act. The worked example shows how TF-IDF gives the distinctive word "poor" the highest weight and how cosine similarity ranks the most relevant document first.

---
