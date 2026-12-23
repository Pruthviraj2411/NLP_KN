# Natural Language Processing with Python

This repository contains Jupyter notebooks for learning and practicing core Natural Language Processing (NLP) concepts. The examples use NLTK, scikit-learn, and Gensim with SMS spam and Kindle review datasets.

The repository progresses from basic text preprocessing to text-vectorization techniques and supervised text classification.

## Table of Contents

- [Learning Path](#learning-path)
- [Notebooks](#notebooks)
- [Text-Processing Fundamentals](#text-processing-fundamentals)
- [Text Representation](#text-representation)
- [Classification Projects](#classification-projects)
- [Datasets](#datasets)
- [Requirements](#requirements)
- [Setup](#setup)
- [Running the Notebooks](#running-the-notebooks)

## Learning Path

1. [Tokenization](Tokenization.ipynb)
2. [Stop-word removal](Stopwords.ipynb)
3. [Stemming](Stemming.ipynb)
4. [Lemmatization](Lemmatization.ipynb)
5. [Part-of-speech tagging](Parts_of_Speech.ipynb)
6. [Named-entity recognition](Named_entity_recognition.ipynb)
7. [Bag-of-Words, n-grams, and TF-IDF](BOW%2BN-GRAM%2BTF-IDF.ipynb)
8. [Word2Vec](Word2vec.ipynb)
9. SMS spam and Kindle sentiment projects

## Notebooks

| Notebook | Topic | Key techniques |
|---|---|---|
| [Tokenization.ipynb](Tokenization.ipynb) | Sentence and word tokenization | `sent_tokenize`, `word_tokenize`, `wordpunct_tokenize` |
| [Stopwords.ipynb](Stopwords.ipynb) | Stop-word removal | NLTK English and French stop-word lists |
| [Stemming.ipynb](Stemming.ipynb) | Word stemming | Porter, regexp, and Snowball stemmers |
| [Lemmatization.ipynb](Lemmatization.ipynb) | Dictionary-base word forms | `WordNetLemmatizer` |
| [Parts_of_Speech.ipynb](Parts_of_Speech.ipynb) | POS tagging | NLTK `pos_tag` |
| [Named_entity_recognition.ipynb](Named_entity_recognition.ipynb) | Named entities | NLTK POS tagging and `ne_chunk` |
| [BOW+N-GRAM+TF-IDF.ipynb](BOW%2BN-GRAM%2BTF-IDF.ipynb) | Text feature representation | Bag-of-Words, n-grams, binary vectors, TF-IDF |
| [Word2vec.ipynb](Word2vec.ipynb) | Word embeddings | Gensim `Word2Vec`, `KeyedVectors`, Google News vectors |
| [Spam_ham_project_using_nltk.ipynb](Spam_ham_project_using_nltk.ipynb) | SMS spam classification | Cleaning, stemming, BoW, TF-IDF, Multinomial Naive Bayes |
| [Spam_Ham_BOW_TFIDF_train_test.ipynb](Spam_Ham_BOW_TFIDF_train_test.ipynb) | Leakage-safe SMS classification | Train/test split before vectorization, BoW, TF-IDF |
| [Spam_ham_project_using_word2vec,Avg_word2vec.ipynb](Spam_ham_project_using_word2vec%2CAvg_word2vec.ipynb) | Embedding-based SMS classification | Word2Vec and averaged vectors with Random Forest |
| [Kindle_review_sentiment_analysis.ipynb](Kindle_review_sentiment_analysis.ipynb) | Product-review sentiment | KaggleHub, text cleaning, TF-IDF, Multinomial Naive Bayes |

## Text-Processing Fundamentals

### Tokenization

[Tokenization.ipynb](Tokenization.ipynb) demonstrates how to split a paragraph into sentences and how to split sentences into words.

It compares NLTK tokenizers such as `sent_tokenize`, `word_tokenize`, `wordpunct_tokenize`, and `TreebankWordTokenizer`.

### Stop-Word Removal

[Stopwords.ipynb](Stopwords.ipynb) lists and removes common words that add limited meaning in many text-processing tasks.

The notebook includes English and French stop-word sets, then applies stemming after stop-word removal.

### Stemming

[Stemming.ipynb](Stemming.ipynb) covers:

- Porter stemming
- Regular-expression stemming
- Snowball stemming

These methods reduce inflected words to stems, although a stem is not always a valid dictionary word.

### Lemmatization

[Lemmatization.ipynb](Lemmatization.ipynb) uses `WordNetLemmatizer` to convert words to valid base forms. POS information can be passed to improve results for words that differ between noun and verb usage.

### Part-of-Speech Tagging

[Parts_of_Speech.ipynb](Parts_of_Speech.ipynb) applies `nltk.pos_tag` to identify parts of speech such as nouns, verbs, adjectives, and adverbs.

### Named-Entity Recognition

[Named_entity_recognition.ipynb](Named_entity_recognition.ipynb) combines POS tagging and NLTK's `ne_chunk` to identify names, organizations, locations, dates, and other entities in text.

## Text Representation

### Bag-of-Words

[BOW+N-GRAM+TF-IDF.ipynb](BOW%2BN-GRAM%2BTF-IDF.ipynb) uses `CountVectorizer` to represent each document using word frequencies or binary word presence.

Bag-of-Words is simple and effective as a baseline, but it does not preserve long-range word order.

### N-Grams

The text-vectorization notebook demonstrates n-grams, including word sequences of length one through seven. N-grams preserve limited local word-order information.

### TF-IDF

`TfidfVectorizer` converts text into weighted feature vectors where repeated words receive frequency-based weighting and common words receive lower document-level importance.

### Word2Vec

[Word2vec.ipynb](Word2vec.ipynb) demonstrates Gensim word vectors and pretrained Google News embeddings. It also shows:

- Loading `KeyedVectors`
- Inspecting vector dimensions
- Finding semantically similar words
- Querying nearest neighbors

## Classification Projects

### SMS Spam Detection with NLTK

[Spam_ham_project_using_nltk.ipynb](Spam_ham_project_using_nltk.ipynb) implements an end-to-end SMS spam classifier:

1. Load the SMS dataset.
2. Remove non-letter characters.
3. Convert text to lowercase.
4. Remove English stop words.
5. Apply stemming.
6. Create BoW or TF-IDF features.
7. Split data into training and test sets.
8. Train Multinomial Naive Bayes.
9. Evaluate accuracy and the classification report.

### SMS Spam Detection with a Safe Train/Test Split

[Spam_Ham_BOW_TFIDF_train_test.ipynb](Spam_Ham_BOW_TFIDF_train_test.ipynb) explicitly creates the train/test split before fitting `CountVectorizer` and `TfidfVectorizer`.

This prevents vectorization settings learned from test messages from leaking into model training.

### SMS Spam Detection with Word2Vec

[Spam_ham_project_using_word2vec,Avg_word2vec.ipynb](Spam_ham_project_using_word2vec%2CAvg_word2vec.ipynb) preprocesses messages, creates Word2Vec embeddings, averages word vectors to represent each SMS, and trains a `RandomForestClassifier`.

### Kindle Review Sentiment Analysis

[Kindle_review_sentiment_analysis.ipynb](Kindle_review_sentiment_analysis.ipynb) downloads the Kindle review dataset with KaggleHub and predicts sentiment from review text.

The workflow includes HTML and text cleaning, stop-word removal, lemmatization, binary sentiment labeling from review ratings, TF-IDF vectorization, and Multinomial Naive Bayes classification.

## Datasets

### SMS Spam Collection

The `archive/` directory contains the SMS spam/ham dataset:

- [SMSSpamCollection.csv](archive/SMSSpamCollection.csv)
- [SpamCollectionSMS.txt](archive/SpamCollectionSMS.txt)

The text file uses tab-separated `label` and `message` columns. Labels are usually `ham` or `spam`.

### Kindle Reviews

The sentiment notebook downloads the Kindle Reviews dataset through KaggleHub:

```text
bharadwaj6/kindle-reviews
```

A Kaggle account or configured Kaggle credentials may be needed by KaggleHub.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NLTK
- pandas
- NumPy
- scikit-learn
- Gensim
- KaggleHub
- Beautiful Soup
- `svgling` for optional SVG rendering

## Setup

Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter nltk pandas numpy scikit-learn gensim kagglehub beautifulsoup4 svgling
```

Download the NLTK resources used by the notebooks:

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

Older NLTK releases may require `averaged_perceptron_tagger` instead of `averaged_perceptron_tagger_eng`.

## Running the Notebooks

```bash
jupyter notebook
```

Open the repository in Jupyter and run cells in order. Notebook paths containing local absolute dataset locations may need to be changed to paths relative to this repository.
