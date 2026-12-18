---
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
2. **Supervised learning.** Models learn from labelled data. *Example:* `LogisticRegression` labels an email as spam or not spam.
3. **Unsupervised learning.** Models find structure without labels. *Example:* `KMeans` groups mall customers into 5 segments by income and spending.
4. **Preprocessing.** Scalers and encoders prepare raw data. *Example:* `StandardScaler` brings salary (in lakhs) and age (in years) to the same scale.
5. **Model selection and evaluation.** Tools split data, tune settings and score models. *Example:* `train_test_split` keeps 20% of data for testing; `accuracy_score` reports the result.
6. **Dimensionality reduction.** Reduces many features to a few. *Example:* `PCA` reduces the 64 pixel features of the digits dataset to 2 for a scatterplot.
7. **Built-in datasets.** Small classic datasets load in one line. *Example:* `load_iris()` gives 150 flowers, 4 measurements each, 3 species.

> [!example] Draw this in the exam
> ```mermaid
> flowchart LR
>   A["Load data"] --> B["Preprocess: clean, scale"]
>   B --> C["train_test_split"]
>   C --> D["Choose estimator"]
>   D --> E["fit on training set"]
>   E --> F["predict on test set"]
>   F --> G["Evaluate: accuracy_score"]
> ```

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
X, y = load_iris(return_X_y=True)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2)
print(KNeighborsClassifier(3).fit(X_tr, y_tr).score(X_te, y_te))
```

### 3.2 Main modules

| Module | Task | Example |
|---|---|---|
| `sklearn.linear_model` | Regression and classification | Predict house price from area |
| `sklearn.tree`, `sklearn.ensemble` | Trees, random forest | Loan approve or reject |
| `sklearn.cluster` | Clustering | Customer segmentation |
| `sklearn.decomposition` | PCA | Compress 64 features to 2 |
| `sklearn.preprocessing` | Scaling, encoding | Convert "Male/Female" to 0/1 |
| `sklearn.metrics` | Evaluation | Confusion matrix of a spam filter |

## 4. NLTK
### 4.1 Main functions
1. **Tokenisation.** Splitting text into sentences or words. *Example:* `word_tokenize("I love Python.")` gives `['I', 'love', 'Python', '.']`.
2. **Stop-word removal.** Dropping very common words that carry little meaning. *Example:* NLTK's English stop-word list removes "the", "is" and "a" from "the movie is a hit", leaving "movie", "hit".
3. **Stemming.** Cutting a word to its root by rules; the result may not be a real word. *Example:* `PorterStemmer` turns "running" into "run" and "studies" into "studi".
4. **Lemmatisation.** Reducing a word to its dictionary form using WordNet. *Example:* `WordNetLemmatizer` turns "better" (adjective) into "good" and "studies" into "study".
5. **Part-of-speech (POS) tagging.** Labelling each word as noun, verb and so on. *Example:* `pos_tag` tags "The cat sat" as `The/DT cat/NN sat/VBD` (determiner, noun, past-tense verb).
6. **Named entity recognition.** Finding names of people, places and organisations. *Example:* in "Narendra Modi visited Paris", `ne_chunk` is meant to label the person as PERSON and the city as GPE (geo-political entity).
7. **Corpora and lexical resources.** Ready text collections for practice and training. *Example:* the Brown corpus (about one million words of American English) and the movie_reviews corpus (2,000 reviews labelled positive or negative).
8. **Classification.** Simple text classifiers are built in. *Example:* `NaiveBayesClassifier` trained on movie_reviews predicts the sentiment of a new review.

> [!example] Draw this in the exam
> ```mermaid
> flowchart TD
>   A["Raw text"] --> B["Tokenisation"]
>   B --> C["Lower-case and remove stop words"]
>   C --> D["Stemming or lemmatisation"]
>   D --> E["POS tagging and NER"]
>   E --> F["Features: word counts"]
>   F --> G["Classifier: sentiment, spam"]
> ```

```python
from nltk.tokenize import word_tokenize
from nltk.stem import PorterStemmer
words = word_tokenize("The players were running fast")  # needs NLTK's punkt tokenizer data downloaded
print([PorterStemmer().stem(w) for w in words])
# ['the', 'player', 'were', 'run', 'fast']
```

### 4.2 Stemming vs lemmatisation

| Basis | Stemming | Lemmatisation |
|---|---|---|
| Method | Chops suffixes by rules | Looks up the dictionary form |
| Output | May not be a real word ("studi") | Always a real word ("study") |
| Speed | Faster | Slower |
| Needs POS | No | Gives better results with POS |
| NLTK tool | `PorterStemmer` | `WordNetLemmatizer` |

## 5. Scikit-learn vs NLTK

| Basis | Scikit-learn | NLTK |
|---|---|---|
| Domain | General machine learning on numbers | Natural language (text) |
| Input | Numeric feature arrays | Strings, sentences, documents |
| Strength | Many ready algorithms, evaluation tools | Linguistic processing, corpora |
| Typical output | Predicted class or value | Tokens, tags, parse trees |
| Example | Predicting loan default from income | Finding verbs in a news article |

The two are often used together: NLTK cleans the text, and Scikit-learn's `CountVectorizer` or `TfidfVectorizer` turns it into numbers for a classifier.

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
