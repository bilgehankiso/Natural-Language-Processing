# Natural Language Processing

## Project Overview

A set of Jupyter notebooks demonstrating common text-processing and introductory NLP techniques with Python.

## Features and Flow

- Tokenizes words and sentences and expands contractions.
- Demonstrates regular-expression split/search/substitution and stop-word removal.
- Applies Porter, Lancaster, and Snowball stemming and WordNet lemmatization.
- Preprocesses tweet text, including hashtags, mentions, links, punctuation, digits, and emoji.
- Demonstrates NLTK part-of-speech tagging.

## Technology Stack

- Python and Jupyter notebooks.
- Tracked imports include NLTK, `contractions`, pandas, and `emot`; Python's standard `re` module is also used.
- No dependency manifest or pinned versions are present.

## Repository Structure

- `introToPartOfSpeechTagging.ipynb`: NLTK POS tagging.
- `introToRegex.ipynb`: regular expressions and stop words.
- `stemming_and_lemmatization.ipynb`: word normalization methods.
- `textPreprocessingOfTweets.ipynb`: tweet-cleaning examples.
- `tokenization_and_fixing_contractions.ipynb`: sentence/word tokenization and contractions.

## Setup and Run

Install Python, Jupyter, and the imported packages (`nltk`, `contractions`, `pandas`, and `emot`), then launch:

```sh
jupyter lab
```

Open and run notebooks individually. Some cells call `nltk.download`; run those cells when prompted for the
NLTK data resources. No automated tests are included.

## Architecture and Integrations

Each notebook is an independent, interactive example. The tweet-preprocessing notebook reads a CSV file by
relative path; the notebooks also rely on NLTK corpora/tokenizer resources.

## Roadmap and Known Limitations

- The referenced `Coachella-2015-2-DFE.csv` input is not included.
- Package versions and notebook execution order are not pinned.
- No TODO/FIXME markers or automated tests were found.

## Verification Required

The external tweet dataset and exact NLTK resource versions required by each notebook are not specified.
