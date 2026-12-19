# NLP_KN

This repository contains Jupyter notebooks that demonstrate fundamental natural language processing (NLP) techniques with Python and NLTK.

## Notebooks

- [Tokenization.ipynb](Tokenization.ipynb): Sentence and word tokenization using `sent_tokenize`, `word_tokenize`, `wordpunct_tokenize`, and `TreebankWordTokenizer`.
- [Stopwords.ipynb](Stopwords.ipynb): Listing and removing English and French stop words, with a stemming example.
- [Stemming.ipynb](Stemming.ipynb): Porter stemming, regular-expression stemming, and Snowball stemming.
- [Lemmatization.ipynb](Lemmatization.ipynb): Converting words to their base forms with `WordNetLemmatizer`.
- [Parts_of_Speech.ipynb](Parts_of_Speech.ipynb): Assigning Penn Treebank part-of-speech tags to words.
- [Named_entity_recognition.ipynb](Named_entity_recognition.ipynb): Identifying named entities such as people, locations, organizations, and awards.
- [BOW+N-GRAM+TF-IDF.ipynb](BOW+N-GRAM+TF-IDF.ipynb): Creating Bag-of-Words, n-gram, and TF-IDF text features.
- [Spam_ham_project_using_nltk.ipynb](Spam_ham_project_using_nltk.ipynb): SMS spam/ham classification with NLTK preprocessing, BoW, TF-IDF, and Naive Bayes.
- [Spam_Ham_BOW_TFIDF_train_test.ipynb](Spam_Ham_BOW_TFIDF_train_test.ipynb): SMS spam/ham classification with the train/test split before fitting the BoW and TF-IDF vectorizers.
- [Spam_ham_project_using_word2vec,Avg_word2vec.ipynb](Spam_ham_project_using_word2vec,Avg_word2vec.ipynb): SMS spam/ham classification with lemmatization, Gensim Word2Vec embeddings, average-word vectors, and a Random Forest classifier.
- [Word2vec.ipynb](Word2vec.ipynb): Word embeddings with Gensim Word2Vec and pretrained Google News vectors.
- [Kindle_review_sentiment_analysis.ipynb](Kindle_review_sentiment_analysis.ipynb): Preprocessing Kindle reviews, mapping ratings to positive/negative labels, and creating Bag-of-Words and TF-IDF features.

## Data

The `archive/` directory contains the SMS spam dataset in two formats:

- `SMSSpamCollection.csv`
- `SpamCollectionSMS.txt`

The Kindle review notebook downloads the `bharadwaj6/kindle-reviews` dataset using KaggleHub.

## Topics Covered

- Sentence and word tokenization
- English and French stop words
- Porter, regexp, and Snowball stemming
- WordNet lemmatization
- Part-of-speech tagging
- Named-entity recognition
- Bag-of-Words, n-gram, and TF-IDF text vectorization
- SMS spam/ham classification with Naive Bayes
- Word2Vec word embeddings
- Average Word2Vec document embeddings
- SMS spam/ham classification with a Random Forest classifier
- Kindle review sentiment labeling and text feature extraction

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
- `svgling` (optional; needed for SVG rendering of NLTK entity trees in Jupyter)

## Setup

Install the notebook dependencies and the optional tree-rendering package:

```bash
python -m pip install jupyter nltk pandas numpy scikit-learn gensim kagglehub beautifulsoup4 svgling
```

Download the NLTK resources used by the notebooks:

```python
import nltk
nltk.download("punkt")
nltk.download("stopwords")
nltk.download("wordnet")
nltk.download("omw-1.4")
nltk.download("averaged_perceptron_tagger_eng")
nltk.download("maxent_ne_chunker_tab")
nltk.download("words")
```

You can also open the NLTK downloader interface:

```python
nltk.download()
```

## Running the Notebooks

From the project directory, start Jupyter so the notebooks can access the files in `archive/`:

```bash
jupyter notebook
```

Open a notebook and run the cells in order. Start with the tokenization, stop-word, stemming, and lemmatization examples, then try the POS and named-entity notebooks. The BoW/TF-IDF and spam/ham notebooks demonstrate text classification, while `Word2vec.ipynb` demonstrates word embeddings. The Word2Vec notebook downloads pretrained Google News vectors and may require a large download.

## Adding Files to Git

Check which files are new or changed, then stage only the files you want to include:

```bash
git status --short
git add path/to/new-file
git diff --cached --stat
git commit -m "Add description of the new file"
```

Replace `path/to/new-file` with the file path. To stage multiple specific files, list each path after `git add`.
