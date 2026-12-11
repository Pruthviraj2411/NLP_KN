# NLP_KN

This project contains a Jupyter notebook that demonstrates basic natural language processing (NLP) tokenization with Python and NLTK.

## Examples Covered

The `Tokenization1.ipynb` notebook demonstrates:

- Splitting a paragraph into sentences with `sent_tokenize`
- Splitting text into words with `word_tokenize`
- Splitting text and punctuation with `wordpunct_tokenize`
- Tokenizing text using `TreebankWordTokenizer`

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NLTK

## Setup

Install Jupyter and NLTK:

```bash
python -m pip install jupyter nltk
```

Download the NLTK punkt tokenizer data:

```python
import nltk
nltk.download("punkt")
```

## Running the Notebook

From the project directory, start Jupyter:

```bash
jupyter notebook
```

Then open `Tokenization1.ipynb` and run the cells in order.
