# Khmer Word Embeddings & Neural Language Model

This repository contains the implementation of **Word Embeddings Project** for a Natural Language Processing (NLP) course. The project focuses on building word representations for the Khmer language using a Skip-Gram model and utilizing those embeddings in a Neural Language Model (NLM) for next-word prediction.

## Project Overview

The objective is to explore word embeddings for the Khmer language using a custom corpus and compare different training approaches for language modeling.

### Key Tasks:
1.  **Skip-Gram Implementation**: Training 50-dimensional word embeddings using context windows and negative sampling.
2.  **Dimensionality Reduction**: Using PCA to visualize word relationships in 2D.
3.  **Neural Language Model (NLM)**: Predicting the next word based on a fixed window of previous words.
4.  **Comparative Analysis**: Comparing pre-trained Skip-Gram embeddings against embeddings learned from scratch during the NLM training process.

---

## Dataset & Preprocessing

The corpus used is `temples.txt`, which contains text from Khmer Wikipedia pages about:
* Angkor Wat (ប្រាសាទអង្គរវត្ត)
* Banteay Srei (ប្រាសាទបន្ទាយស្រី)
* Siem Reap Province (ខេត្តសៀមរាប)

### Preprocessing Steps:
* **Tokenization**: Handled via the `khmer-nltk` library.
* **Filtering**: Words with a frequency of less than 10 are ignored.
* **Stop Words**: Spaces are treated as stop words and removed.

---

## Technical Specifications

### 1. Skip-Gram Model
Used to find representation/embeddings for each Khmer word.
* **Embedding Dimension**: 50
* **Context Window (L)**: $\pm 4$
* **Negative Sampling (k)**: 2



### 2. Neural Language Model (NLM)
An alternative to traditional n-gram models.
* **Architecture**:
    * **Input**: $N=5$ previous words.
    * **Projection**: Words mapped to 50-D embeddings (concatenated).
    * **Hidden Layer**: Size $H=512$ with Sigmoid activation.
    * **Output Layer**: Softmax for next-word prediction.



---

## Requirements

To run the notebook, ensure you have Python 3.8+ installed along with the following dependencies:

```bash
pip install torch khmer-nltk numpy scikit-learn matplotlib