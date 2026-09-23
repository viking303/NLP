# NLP

Coursework, assignments, and implementations for the NLP course (AIAC 536) at Kathmandu University's Department of AI.

**Author:** Prasanna Guragain — M.Tech, 2nd Semester

Each chapter is a self-contained Jupyter notebook that works through a set of exercises from
first principles, with the generated results written out to a `output/` folder as CSVs so the
numbers can be inspected without re-running the notebook.

## Contents

### [chapter1](chapter1/) — Part-of-Speech Tagging and Named Entity Recognition

Applying core NLP tagging techniques to an English-language news article.

| Notebook | Topic |
|---|---|
| [`PrasannaGuragain_POS_01.ipynb`](chapter1/PrasannaGuragain_POS_01.ipynb) | Extracting nouns and verbs via POS tagging |
| [`PrasannaGuragain_NER_01.ipynb`](chapter1/PrasannaGuragain_NER_01.ipynb) | Identifying named entities and their types (PERSON, ORG, GPE, DATE, …) |

Source text: [`article.txt`](chapter1/article.txt).

### [chapter2](chapter2/) — Word Counts, Vocabulary, Co-occurrence, Smoothing, TF-IDF and Dense Vectors

[`PrasannaGuragain_TextStats_02.ipynb`](chapter2/PrasannaGuragain_TextStats_02.ipynb) — eleven
exercises building up from raw word counting to a next-word predictor:

1. Word counts and frequency distributions
2. Vocabulary construction and vocabulary growth
3. Co-occurrence matrices and collocations
4. Sparsity of co-occurrence data
5. Laplace (add-one) smoothing
6. Bigram prediction and n-gram sparsity
7. TF-IDF weighting and document similarity
8. Cosine similarity
9. Nearest-neighbour words in vector space
10. An end-to-end pipeline over a small article corpus
11. Bigram probabilities with conditional smoothing

Corpora live in [`chapter2/data/`](chapter2/data/); results in [`chapter2/output/`](chapter2/output/).

### [chapter3](chapter3/) — Word2Vec, Pre-trained Embeddings and Contextual Embeddings

[`PrasannaGuragain_Embeddings_03.ipynb`](chapter3/PrasannaGuragain_Embeddings_03.ipynb) — picks up
where chapter 2 runs out of road. Counting produced a co-occurrence matrix that was 97% zero and a
30-dimensional PPMI+SVD compression of it; this notebook moves to learned representations:

- Training Word2Vec and evaluating it on analogies and nearest neighbours
- Comparing against pre-trained embeddings — coverage, learning curves, and a sentiment task
- Contextual embeddings for word-sense disambiguation and sentence similarity

Results in [`chapter3/output/`](chapter3/output/).

## Running the notebooks

The notebooks are stored with their outputs intact, so they can be read straight through on GitHub
without executing anything. To run them yourself:

```bash
git clone https://github.com/viking303/NLP.git
cd NLP
jupyter notebook
```

Chapter 3 downloads pre-trained embedding models on first run; these are gitignored rather than
committed, so expect that cell to take a while.
