# Probabilistic Language Models — NLP Workshop

**Course:** PROG8245 — Building Blocks for AI Agents  
**Student:** Muthuraj Jayakumar  
**Date:** April 2026

---

## Overview

This project implements a complete NLP pipeline and two probabilistic language models (unigram and bigram) from scratch using Python. The notebook walks through every step — from loading raw text to estimating sentence probabilities — with explanations, visualizations, and talking points.

### What's Inside

| File | Description |
|------|-------------|
| `ProbabilisticLanguageModels.ipynb` | Main notebook: NLP pipeline + language models |
| `requirements.txt` | Pinned Python dependencies |
| `README.md` | This file |

### Pipeline Components

1. **Corpus Loading** — Reuters news corpus (10,788 documents)
2. **Tokenization** — Regex-based word tokenizer
3. **Normalization** — Stopword removal + Porter stemming
4. **Inverted Index** — Word-to-document lookup structure
5. **Unigram Model** — Single-word probability estimation (MLE)
6. **Bigram Model** — Word-pair conditional probability estimation (MLE)
7. **Sentence Scoring** — Chain rule applied with both models, plus log-probability comparison

---

## Dataset

**Reuters-21578** — a standard benchmark corpus distributed with NLTK.

- **Source:** NLTK `reuters` corpus (`nltk.corpus.reuters`)
- **Size:** 10,788 news articles from 1987
- **Topics:** Trade, finance, agriculture, energy, and more
- **License:** Public domain for research and educational use
- **Link:** [NLTK Reuters Corpus documentation](https://www.nltk.org/book/ch02.html)

---

## Setup and Reproducibility

### Requirements
- Python 3.10+
- Internet access for first run (to download NLTK data)

### Installation

```bash
# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate      # Linux/Mac
# .venv\Scripts\activate       # Windows

# Install dependencies
pip install -r requirements.txt
```

### Running the Notebook

```bash
jupyter notebook ProbabilisticLanguageModels.ipynb
```

On first run, NLTK will download the Reuters corpus and tokenizer data (~30 MB). Subsequent runs use cached data.

### Expected Runtime

- Full notebook execution: **~30 seconds** on a modern laptop
- No GPU required
