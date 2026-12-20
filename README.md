# Natural Language Processing Notebook Collection

This repository is a hands-on introduction to Natural Language Processing (NLP) using Python, NLTK, scikit-learn, and Gensim.

The notebooks explain common text-processing steps and show how to turn raw text into features for machine-learning models. You can open any notebook independently, but the recommended learning order is explained below.

## Table of Contents

- [Learning Path](#learning-path)
- [NLP Fundamentals](#nlp-fundamentals)
- [Text Representation](#text-representation)
- [Machine Learning Projects](#machine-learning-projects)
- [Notebook Index](#notebook-index)
- [Datasets](#datasets)
- [Requirements](#requirements)
- [Setup](#setup)
- [Running the Notebooks](#running-the-notebooks)
- [Troubleshooting](#troubleshooting)

## Learning Path

Follow the notebooks in this order if you are learning NLP for the first time:

1. **Tokenization** - split text into sentences and words.
2. **Stop words** - remove common words that usually add little meaning.
3. **Stemming** - reduce words to shorter word stems.
4. **Lemmatization** - reduce words to valid dictionary forms.
5. **Part-of-speech tagging** - identify whether words are nouns, verbs, adjectives, and more.
6. **Named-entity recognition** - find people, organizations, locations, and other entities.
7. **Text representation** - convert text into numerical features.
8. **Classification projects** - train and evaluate models on text data.

## NLP Fundamentals

### 1. Tokenization

**Notebook:** [Tokenization.ipynb](Tokenization.ipynb)

**What it teaches**

- Splitting text into sentences.
- Splitting sentences into words.
- Comparing word tokenizers for punctuation and contractions.

**Key tools**

- `sent_tokenize`
- `word_tokenize`
- `wordpunct_tokenize`
- `TreebankWordTokenizer`

**Why it matters**

Most NLP pipelines start with tokenization because a model needs to process a text as individual words or sentences rather than one continuous string.

### 2. Stop Words

**Notebook:** [Stopwords.ipynb](Stopwords.ipynb)

**What it teaches**

- Listing stop words for a language.
- Removing stop words from text.
- Working with English and French stop-word lists.

**Key tool**

- `nltk.corpus.stopwords`

**Why it matters**

Removing very common words such as "the", "is", and "a" can reduce noise and produce smaller feature sets. Stop-word removal should be tested because it is not always beneficial for every model.

### 3. Stemming

**Notebook:** [Stemming.ipynb](Stemming.ipynb)

**What it teaches**

- Porter stemming.
- Regular-expression stemming.
- Snowball stemming.

**Example**

Words such as "playing", "played", and "plays" may be reduced to a shared stem.

**Why it matters**

Stemming groups related word forms. It is fast, but the resulting stem may not be a real word.

### 4. Lemmatization

**Notebook:** [Lemmatization.ipynb](Lemmatization.ipynb)

**What it teaches**

- Converting words to their dictionary base forms.
- Using word and context information with `WordNetLemmatizer`.

**Example**

"better" can become "good", and "studies" can become "study".

**Why it matters**

Lemmatization is generally more linguistically accurate than stemming because it returns valid words.

### 5. Part-of-Speech Tagging

**Notebook:** [Parts_of_Speech.ipynb](Parts_of_Speech.ipynb)

**What it teaches**

- Assigning grammatical categories to words.
- Using Penn Treebank-style tags.
- Recognizing nouns, verbs, adjectives, adverbs, and pronouns.

**Key tool**

- `nltk.pos_tag`

**Why it matters**

Part-of-speech information helps later NLP steps understand word meaning and sentence structure.

### 6. Named-Entity Recognition

**Notebook:** [Named_entity_recognition.ipynb](Named_entity_recognition.ipynb)

**What it teaches**

- Finding names of people.
- Finding locations and organizations.
- Grouping nearby entity words.
- Visualizing entity relationships and parse trees.

**Key tools**

- `nltk.ne_chunk`
- `nltk.pos_tag`

**Why it matters**

Named-entity recognition extracts structured information from unstructured text.

## Text Representation

Machine-learning models need numbers, so text must be converted into numerical features.

### Bag-of-Words

**Notebook:** [BOW+N-GRAM+TF-IDF.ipynb](%20BOW+N-GRAM+TF-IDF.ipynb)

Bag-of-Words represents a document by counting how often each word appears. It ignores word order but works well as a simple baseline.

**Key tool:** `CountVectorizer`

### N-Grams

**Notebook:** [BOW+N-GRAM+TF-IDF.ipynb](%20BOW+N-GRAM+TF-IDF.ipynb)

N-grams are sequences of adjacent words:

- Unigram: `["machine"]`
- Bigram: `["machine", "learning"]`
- Trigram: `["machine", "learning", "model"]`

N-grams preserve limited word-order information.

### TF-IDF

**Notebook:** [BOW+N-GRAM+TF-IDF.ipynb](%20BOW+N-GRAM+TF-IDF.ipynb)

TF-IDF gives important words a higher weight and reduces the influence of words that appear in many documents.

**Key tool:** `TfidfVectorizer`

### Word2Vec

**Notebook:** [Word2vec.ipynb](Word2vec.ipynb)

**What it teaches**

- Training or loading word embeddings.
- Representing words as dense vectors.
- Finding words with similar vector representations.
- Using pretrained Google News vectors.

**Key tools**

- Gensim `Word2Vec`
- Gensim `KeyedVectors`
- Gensim model downloader

**Why it matters**

Unlike one-hot or count vectors, embeddings capture relationships between words. The Google News vectors may require a large download.

## Machine Learning Projects

### SMS Spam Classification with NLTK, BoW, and TF-IDF

**Notebook:** [Spam_ham_project_using_nltk.ipynb](Spam_ham_project_using_nltk.ipynb)

**Workflow**

1. Clean and preprocess SMS messages.
2. Remove stop words and apply stemming.
3. Convert text into Bag-of-Words and TF-IDF features.
4. Split the data into training and test sets.
5. Train a Naive Bayes classifier.
6. Evaluate accuracy and other classification metrics.

**Model:** Multinomial Naive Bayes

### SMS Spam Classification with a Safe Train/Test Split

**Notebook:** [Spam_Ham_BOW_TFIDF_train_test.ipynb](Spam_Ham_BOW_TFIDF_train_test.ipynb)

This notebook fits the CountVectorizer and TfidfVectorizer only on training data. This reduces data leakage and creates a more realistic evaluation.

**Why it matters**

A test set must remain unseen while preprocessing parameters and models are learned.

### SMS Spam Classification with Word2Vec

**Notebook:** [Spam_ham_project_using_word2vec,Avg_word2vec.ipynb](Spam_ham_project_using_word2vec,Avg_word2vec.ipynb)

**Workflow**

1. Clean the SMS messages.
2. Lemmatize the words.
3. Train or load Word2Vec embeddings.
4. Average word vectors to represent each message.
5. Train a Random Forest classifier.
6. Measure the model's performance.

**Model:** Random Forest

### Kindle Review Sentiment Analysis

**Notebook:** [Kindle_review_sentiment_analysis.ipynb](Kindle_review_sentiment_analysis.ipynb)

**Workflow**

1. Download the Kindle review dataset with KaggleHub.
2. Clean HTML and review text.
3. Remove stop words and apply lemmatization.
4. Convert ratings into binary sentiment labels.
5. Create BoW or TF-IDF features.
6. Train a Naive Bayes classifier.

**Model:** Multinomial Naive Bayes

## Notebook Index

| Notebook | Main topic | Libraries or techniques |
|---|---|---|
| [Tokenization.ipynb](Tokenization.ipynb) | Text splitting | NLTK |
| [Stopwords.ipynb](Stopwords.ipynb) | Stop-word removal | NLTK |
| [Stemming.ipynb](Stemming.ipynb) | Word stems | Porter, regexp, and Snowball stemmers |
| [Lemmatization.ipynb](Lemmatization.ipynb) | Dictionary word forms | WordNet |
| [Parts_of_Speech.ipynb](Parts_of_Speech.ipynb) | Grammatical tagging | NLTK POS tagging |
| [Named_entity_recognition.ipynb](Named_entity_recognition.ipynb) | Entity extraction | NLTK chunking |
| [BOW+N-GRAM+TF-IDF.ipynb](%20BOW+N-GRAM+TF-IDF.ipynb) | Text vectorization | CountVectorizer, TfidfVectorizer |
| [Word2vec.ipynb](Word2vec.ipynb) | Dense word vectors | Gensim |
| [Spam_ham_project_using_nltk.ipynb](Spam_ham_project_using_nltk.ipynb) | Spam classification | Naive Bayes |
| [Spam_Ham_BOW_TFIDF_train_test.ipynb](Spam_Ham_BOW_TFIDF_train_test.ipynb) | Leakage-safe text classification | Scikit-learn |
| [Spam_ham_project_using_word2vec,Avg_word2vec.ipynb](Spam_ham_project_using_word2vec,Avg_word2vec.ipynb) | Embedding-based classification | Gensim, Random Forest |
| [Kindle_review_sentiment_analysis.ipynb](Kindle_review_sentiment_analysis.ipynb) | Sentiment classification | KaggleHub, BeautifulSoup, TF-IDF |

## Datasets

### SMS Spam Collection

The `archive/` directory contains the SMS spam dataset in two formats:

- [SMSSpamCollection.csv](archive/SMSSpamCollection.csv)
- [SpamCollectionSMS.txt](archive/SpamCollectionSMS.txt)

These files are used by the SMS spam/ham notebooks.

### Kindle Reviews

The Kindle sentiment notebook downloads the Kindle review dataset through KaggleHub. A Kaggle account or configured Kaggle credentials may be required.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NLTK
- pandas
- NumPy
- scikit-learn
- Gensim
- KaggleHub
- BeautifulSoup4
- `svgling` for optional SVG rendering of NLTK entity trees

## Setup

Create a virtual environment and install the required packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter nltk pandas numpy scikit-learn gensim kagglehub beautifulsoup4 svgling
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Download the NLTK resources used throughout the notebooks:

```python
import nltk

nltk.download("punkt")
nltk.download("punkt_tab")
nltk.download("stopwords")
nltk.download("wordnet")
nltk.download("omw-1.4")
nltk.download("averaged_perceptron_tagger_eng")
nltk.download("maxent_ne_chunker_tab")
nltk.download("words")
```

The older NLTK versions may use `averaged_perceptron_tagger` instead of `averaged_perceptron_tagger_eng`.

## Running the Notebooks

Start Jupyter from the repository directory:

```bash
jupyter notebook
```

Open a notebook and run each code cell in order. Keep the active environment running while using the notebooks.

Recommended notebook sequence:

1. Fundamentals: tokenization, stop words, stemming, lemmatization, POS tagging, and NER.
2. Representation: BoW, n-grams, TF-IDF, and Word2Vec.
3. Projects: spam classification and Kindle sentiment analysis.

## Troubleshooting

### Missing NLTK resource

Run the download command for the resource named in the error message.

### Jupyter cannot find a package

Activate the virtual environment, install the package, and ensure Jupyter is launched from the same environment:

```bash
python -m pip install jupyter
python -m ipykernel install --user --name=nlp-kn
```

Then select the `nlp-kn` kernel inside Jupyter.
