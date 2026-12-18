---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 2
syllabus_topics:
  - "Toolkits using Python: Scikit-learn, NLTK"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Python Toolkits - Scikit-learn and NLTK

> [!question] Likely question [predicted, not from a paper]
> "Explain Scikit-learn and NLTK as Python toolkits for data science. Describe their main features and modules with examples."
> "What is NLTK? Explain tokenisation, stemming, lemmatisation and POS tagging with examples."
>
> **For 7 marks write:** sections 2 and 3 for Scikit-learn, or sections 2 and 4 for NLTK, with the matching diagram.

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: Steven Bird, Ewan Klein and Edward Loper, *Natural Language Processing with Python* (O'Reilly, the NLTK book); the official Scikit-learn user guide; Joel Grus, *Data Science from Scratch*.

## 1. Introduction
A bank that wants to flag fraudulent card payments needs a ready, tested machine-learning algorithm, not one written from scratch. An e-commerce site that wants to read thousands of product reviews needs a way to break text into words and their roots. Scikit-learn serves the first need and NLTK serves the second.

## 2. Definitions
> [!note] Definitions
> - **Scikit-learn (sklearn)** is an open-source Python library for machine learning. It provides classification, regression, clustering, dimensionality reduction, preprocessing and model-evaluation tools behind one consistent interface, and is built on NumPy, SciPy and Matplotlib.
> - **NLTK (Natural Language Toolkit)** is an open-source Python library for working with human-language text. It provides tokenisers, stemmers, taggers, parsers, classifiers and over 50 corpora and lexical resources such as WordNet. It was developed by Steven Bird and Edward Loper at the University of Pennsylvania.

## 3. Scikit-learn
### 3.1 Features
1. **Consistent estimator API.** Every model is an object with `fit()` to learn, `predict()` to output and `transform()` to change data. *Example:* switching from `DecisionTreeClassifier` to `KNeighborsClassifier` changes only one line.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 15, "rankSpacing": 35}}}%%
flowchart TD
  EST["Any estimator<br/>object"]:::inp --> FIT["fit X, y:<br/>learn"]:::proc
  FIT --> P["predict:<br/>output"]:::out
  FIT --> T["transform:<br/>change data"]:::out
  FIT --> S["score:<br/>evaluate"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: every Scikit-learn model learns with fit and is then used through the same three methods.

2. **Supervised learning.** Models learn from labelled data. *Example:* `LogisticRegression` labels an email as spam or not spam.
3. **Unsupervised learning.** Models find structure without labels. *Example:* `KMeans` groups mall customers into 5 segments by income and spending.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  SK["Scikit-learn<br/>tasks"]:::inp --> SU["Supervised:<br/>labelled data"]:::proc
  SK --> UN["Unsupervised:<br/>no labels"]:::proc
  SU --> CL["Classification:<br/>spam or not"]:::out
  CL --> RG["Regression:<br/>house price"]:::out
  UN --> CU["Clustering:<br/>KMeans segments"]:::out
  CU --> DR["Dimensionality<br/>reduction: PCA"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: two families of learning, two tasks in each, with the Scikit-learn example that solves it.

4. **Preprocessing.** Scalers and encoders prepare raw data. *Example:* `StandardScaler` brings salary (in lakhs) and age (in years) to the same scale.
5. **Model selection and evaluation.** Tools split data, tune settings and score models. *Example:* `train_test_split` keeps 20% of data for testing; `accuracy_score` reports the result.
6. **Dimensionality reduction.** Reduces many features to a few. *Example:* `PCA` reduces the 64 pixel features of the digits dataset to 2 for a scatterplot.
7. **Built-in datasets.** Small classic datasets load in one line. *Example:* `load_iris()` gives 150 flowers, 4 measurements each, 3 species.

> [!example] Draw this in the exam
> Draw the workflow below as a vertical chain.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  A["Load data"]:::inp --> B["Preprocess:<br/>clean, scale"]:::proc
  B --> C["train_test_split"]:::proc
  C --> D{"Choose<br/>estimator"}:::dec
  D --> E["fit on<br/>training set"]:::proc
  E --> F["predict on<br/>test set"]:::proc
  F --> G["Evaluate:<br/>accuracy_score"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the seven-step Scikit-learn workflow, from loading data to a score.

*In code:* `X, y = load_iris(return_X_y=True)`, then `train_test_split(X, y, test_size=0.2)`, then `KNeighborsClassifier(3).fit(X_tr, y_tr).score(X_te, y_te)` prints the test accuracy.

![[iris-dataset-scatterplot.png|420]]
*Figure: the iris dataset from `load_iris()`: every pair of the 4 measurements plotted for 150 flowers, coloured by the 3 species; setosa (red) separates cleanly. Credit: Nicoguaro, CC BY 4.0, https://commons.wikimedia.org/wiki/File:Iris_dataset_scatterplot.svg.*

### 3.2 Main modules

| Module | Task | Example |
|---|---|---|
| `sklearn.linear_model` | Regression and classification | Predict house price from area |
| `sklearn.tree`, `sklearn.ensemble` | Trees, random forest | Loan approve or reject |
| `sklearn.cluster` | Clustering | Customer segmentation |
| `sklearn.decomposition` | PCA | Compress 64 features to 2 |
| `sklearn.preprocessing` | Scaling, encoding | Convert "Male/Female" to 0/1 |
| `sklearn.metrics` | Evaluation | Confusion matrix of a spam filter |

![[sklearn-estimator-cheat-sheet.png|420]]
*Figure: the official Scikit-learn algorithm cheat-sheet: start at START, answer questions about sample size and labels, and end at the estimator to use for classification, regression, clustering or dimensionality reduction. Credit: scikit-learn developers, BSD-3-Clause, https://scikit-learn.org/stable/machine_learning_map.html.*

## 4. NLTK
### 4.1 Main functions
1. **Tokenisation.** Splitting text into sentences or words. *Example:* `word_tokenize("I love Python.")` gives `['I', 'love', 'Python', '.']`.
2. **Stop-word removal.** Dropping very common words that carry little meaning. *Example:* NLTK's English stop-word list removes "the", "is" and "a" from "the movie is a hit", leaving "movie", "hit".
3. **Stemming.** Cutting a word to its root by rules; the result may not be a real word. *Example:* `PorterStemmer` turns "running" into "run" and "studies" into "studi".
4. **Lemmatisation.** Reducing a word to its dictionary form using WordNet. *Example:* `WordNetLemmatizer` turns "better" (adjective) into "good" and "studies" into "study".
5. **Part-of-speech (POS) tagging.** Labelling each word as noun, verb and so on. *Example:* `pos_tag` tags "The cat sat" as `The/DT cat/NN sat/VBD` (determiner, noun, past-tense verb).

![[parse-tree.jpg|420]]
*Figure: a constituency parse tree for "John hit the ball": the sentence (S) splits into a noun (N) and a verb phrase (VP), and each word carries a POS tag; NLTK's taggers and parsers produce this structure. Credit: Tjo3ya, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Parse_tree_1.jpg.*

6. **Named entity recognition.** Finding names of people, places and organisations. *Example:* in "Narendra Modi visited Paris", `ne_chunk` is meant to label the person as PERSON and the city as GPE (geo-political entity).
7. **Corpora and lexical resources.** Ready text collections for practice and training. *Example:* the Brown corpus (about one million words of American English) and the movie_reviews corpus (2,000 reviews labelled positive or negative).
8. **Classification.** Simple text classifiers are built in. *Example:* `NaiveBayesClassifier` trained on movie_reviews predicts the sentiment of a new review.

> [!example] Draw this in the exam
> Draw the NLTK pipeline below.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  A["Raw text"]:::inp --> B["Tokenisation"]:::proc
  B --> C["Lower-case and<br/>remove stop words"]:::proc
  C --> D["Stemming or<br/>lemmatisation"]:::proc
  D --> E["POS tagging<br/>and NER"]:::proc
  E --> F["Features:<br/>word counts"]:::proc
  F --> G["Classifier:<br/>sentiment, spam"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the NLTK pipeline turns raw sentences into clean, tagged units that a classifier can use.

*In code:* `word_tokenize("The players were running fast")` (needs NLTK's punkt tokenizer data downloaded), then `PorterStemmer().stem(w)` on each word, gives `['the', 'player', 'were', 'run', 'fast']`.

### 4.2 Stemming vs lemmatisation

| Basis | Stemming | Lemmatisation |
|---|---|---|
| Method | Chops suffixes by rules | Looks up the dictionary form |
| Output | May not be a real word ("studi") | Always a real word ("study") |
| Speed | Faster | Slower |
| Needs POS | No | Gives better results with POS |
| NLTK tool | `PorterStemmer` | `WordNetLemmatizer` |

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  W["studies"]:::inp --> ST["PorterStemmer:<br/>chop suffix"]:::proc
  W --> LE["WordNetLemmatizer:<br/>dictionary lookup"]:::proc
  ST --> S2["studi:<br/>not a word"]:::bad
  LE --> L2["study:<br/>real word"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the same word goes down two paths; only lemmatisation returns a dictionary word.

## 5. Scikit-learn vs NLTK

| Basis | Scikit-learn | NLTK |
|---|---|---|
| Domain | General machine learning on numbers | Natural language (text) |
| Input | Numeric feature arrays | Strings, sentences, documents |
| Strength | Many ready algorithms, evaluation tools | Linguistic processing, corpora |
| Typical output | Predicted class or value | Tokens, tags, parse trees |
| Example | Predicting loan default from income | Finding verbs in a news article |

The two are often used together: NLTK cleans the text, and Scikit-learn's `CountVectorizer` or `TfidfVectorizer` turns it into numbers for a classifier.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  R["Product reviews"]:::inp --> N["NLTK: tokenise,<br/>remove stop words"]:::proc
  N --> V["Scikit-learn:<br/>TfidfVectorizer"]:::proc
  V --> C["Scikit-learn:<br/>Naive Bayes"]:::proc
  C --> O["Positive or<br/>negative"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: NLTK prepares the text and Scikit-learn turns it into numbers and classifies it.

> [!example] Draw this in the exam
> Draw this combined pipeline when the question asks how the two toolkits work together.

## 6. Advantages and limitations
- **Advantage: free, well documented, beginner friendly.** *Example:* the NLTK book is available free online.
- **Advantage: one interface for many algorithms (Scikit-learn).** *Example:* comparing five classifiers needs only a loop over model objects.
- **Limitation: Scikit-learn is not meant for deep learning or GPUs.** *Example:* image recognition with large neural networks uses TensorFlow or PyTorch.
- **Limitation: NLTK is slower and more teaching-oriented than production libraries.** *Example:* large-scale pipelines often use spaCy instead.

## 7. Applications
- **Spam filtering.** *Example:* NLTK tokenises emails; Scikit-learn's Naive Bayes classifies them.
- **Sentiment analysis.** *Example:* classifying Flipkart product reviews as positive or negative.
- **Customer segmentation.** *Example:* K-Means on purchase history.
- **Medical prediction.** *Example:* logistic regression on the breast-cancer dataset bundled with Scikit-learn.

## 8. Conclusion
Scikit-learn gives data scientists ready, consistent machine-learning tools for numeric data, while NLTK gives the tools to turn raw text into clean, tagged units. Used together, they cover a full text-analytics pipeline from raw sentences to a trained, evaluated model.

> [!tip] Remember
> - Scikit-learn pattern: **fit, predict, transform, score**.
> - Workflow: load, preprocess, split, choose, fit, predict, evaluate.
> - NLTK pipeline: tokenise, stop words, stem or lemmatise, tag, classify.
> - Stemming chops (studi); lemmatisation looks up (study).
> - Iris: 150 samples, 4 features, 3 classes.
> - NLTK = text; Scikit-learn = numbers; together = text classification.

**Links:** previous [[DS-U2-01 Python Toolkits - NumPy and Matplotlib]] · next [[DS-U2-03 Visualizing Data - Bar Charts, Line Charts and Scatterplots]] · [[DS - Home]]
