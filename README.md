# NLP_KN

This repository contains Jupyter notebooks that demonstrate fundamental natural language processing (NLP) techniques with Python and NLTK.

## Notebooks

- [Tokenization.ipynb](Tokenization.ipynb): Sentence and word tokenization using `sent_tokenize`, `word_tokenize`, `wordpunct_tokenize`, and `TreebankWordTokenizer`.
- [Stopwords.ipynb](Stopwords.ipynb): Listing and removing English and French stop words, with a stemming example.
- [Stemming.ipynb](Stemming.ipynb): Porter stemming, regular-expression stemming, and Snowball stemming.
- [Lemmatization.ipynb](Lemmatization.ipynb): Converting words to their base forms with `WordNetLemmatizer`.
- [Parts_of_Speech.ipynb](Parts_of_Speech.ipynb): Assigning Penn Treebank part-of-speech tags to words.
- [Named_entity_recognition.ipynb](Named_entity_recognition.ipynb): Identifying named entities such as people, locations, organizations, and awards.

## Topics Covered

- Sentence and word tokenization
- English and French stop words
- Porter, regexp, and Snowball stemming
- WordNet lemmatization
- Part-of-speech tagging
- Named-entity recognition

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NLTK
- `svgling` (optional; needed for SVG rendering of NLTK entity trees in Jupyter)

## Setup

Install Jupyter, NLTK, and the optional tree-rendering package:

```bash
python -m pip install jupyter nltk svgling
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

From the project directory, start Jupyter:

```bash
jupyter notebook
```

Open a notebook and run the cells in order. Start with `Tokenization.ipynb`, then continue with the stop-word, stemming, and lemmatization examples before running the POS and named-entity notebooks.
