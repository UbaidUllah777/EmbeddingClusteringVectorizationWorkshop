# Lab 3 — Embeddings, Clustering & Vectorization Workshop

- **Student Name** Ubaid Ullah
- **Student Number** 9110715
- **Institution** Conestoga College

[Working notebook](EmbeddingClusteringVectorizationWorkshop.ipynb) · [Dataset provenance and recovery](data/README.md)

## Dataset and use case

Explore semantic word similarity and English literary vocabulary using Word2Vec and GloVe trained on the same three Jane Austen novels. The corpus contains the NLTK editions of *Emma*, *Persuasion*, and *Sense and Sensibility*. The original works are public domain in the United States and Canada. The dataset notes link to the source editions, explain the separate archive and trademark terms, and list the SHA-256 values for the three local files. [NLTK Gutenberg corpus](https://www.nltk.org/book/ch02.html) · [Project Gutenberg terms](https://www.gutenberg.org/policy/license)

## Phase 2 results

Character counts cover the complete source files. Sentence and token counts come from the bodies of the novels after removing the three verified opening title lines in memory.

| Novel | Characters | Raw sentences | Normalized sentences | Raw tokens | Retained tokens | Removed tokens | Unique normalized words |
|---|---:|---:|---:|---:|---:|---:|---:|
| Emma | 887,071 | 7,493 | 7,460 | 191,848 | 161,516 | 30,332 | 7,895 |
| Persuasion | 466,292 | 3,654 | 3,654 | 97,933 | 83,882 | 14,051 | 5,905 |
| Sense and Sensibility | 673,022 | 4,833 | 4,833 | 141,431 | 120,451 | 20,980 | 6,626 |
| **Combined** | **2,026,385** | **15,980** | **15,947** | **431,212** | **365,849** | **65,363** | **11,539** |

All three files were present and nonempty. The title lines accounted for 104 characters and 23 separately counted tokens. Normalization removed 65,363 punctuation-only tokens (**15.16%** of the raw body tokens), mostly commas, periods, and semicolons. Thirty-three punctuation-only segments in *Emma* became empty. The checks reconciled every raw token and verified sentence and document boundaries.

The raw vocabulary had 12,391 types. Lowercasing alone would reduce that to 11,560 without removing occurrences. The normalized vocabulary contains 11,539 types.

## Phase 3 embeddings

Both models train on the same **15,942 sentences**, **358,141 tokens**, and **5,408 vocabulary types**. The minimum frequency of 3 retains 97.89% of normalized token occurrences and removes five sentences that became empty. The context window is five tokens on each side of a center word, measured in the frequency-filtered sentences. Each model produces a **5,408 × 50** embedding matrix.

| Model | Settings and objective | CPU fit time |
|---|---|---:|
| Word2Vec | Gensim 4.3.3 Skip-gram, 5 negative samples, 1 worker, 30 epochs, seed 42, fixed window, subsampling disabled | 83.41 s |
| GloVe | NumPy 1.26.4, inverse-distance counts, weighted least squares on log counts, mini-batch AdaGrad with 4,096 pairs per batch, learning rate 0.05, x_max 100, alpha 0.75, 30 epochs, seed 42 | 72.75 s |

Word2Vec time excludes vocabulary construction. GloVe time excludes pair construction and includes epoch-end loss evaluations. The GloVe fit used **748,254 observed directed pairs** (2.5584% of the logical matrix). Its weighted mean squared error fell from **4.79635855** to **0.40571164**. The notebook includes the Matplotlib loss plot, the gradient check, and the full neighbor tables. [Gensim Word2Vec documentation](https://radimrehurek.com/gensim/models/word2vec.html) · [Original GloVe paper](https://aclanthology.org/D14-1162/)

The terms `m.d` and `phoo` meet the frequency cutoff but only occur in singleton sentences. The two rows stay at initialization in each model and are excluded from both neighbor rankings. The remaining 5,406 rows have observed context and learned values.

| Query (frequency) | Top Word2Vec neighbor | Top GloVe neighbor |
|---|---|---|
| `family` (235) | `landed` (0.7793) | `happiness` (0.9378) |
| `love` (234) | `interested` (0.6647) | `feelings` (0.9042) |
| `friend` (313) | `smith` (0.7056) | `situation` (0.9137) |
| `marriage` (106) | `engagement` (0.7264) | `conduct` (0.8965) |
| `house` (329) | `rooms` (0.7153) | `subject` (0.9547) |

The two top-five lists for each query had zero exact token matches in the saved run. These are preliminary observations from one author and three novels. The cosine scores express alignment in each model's embedding space. The corpus has no human similarity labels for these queries.

## Project structure

```text
EmbeddingClusteringVectorizationWorkshop.ipynb
README.md
requirements.txt
.gitattributes
.gitignore
data/
  README.md
  corpus/
    austen-emma.txt
    austen-persuasion.txt
    austen-sense.txt
```

## Run the notebook

Use 64-bit CPython 3.12. The current project environment uses 3.12.10. On a fresh checkout, create the environment and register its kernel from the repository root in PowerShell. With the existing `.venv`, use its Python executable directly.

```powershell
py -3.12 -m venv .venv
$labPython = '.\.venv\Scripts\python.exe'
& $labPython -m pip install -r requirements.txt
& $labPython -m pip check
& $labPython -m ipykernel install --sys-prefix --name embedding-clustering-workshop --display-name 'Python 3.12 (.venv) - Embedding Workshop'
```

This Windows workspace uses the official NuGet CPython 3.12.10 interpreter under `.python\`. On a machine with that package expanded under `.python\python-3.12.10`, create the environment with `& .\.python\python-3.12.10\tools\python.exe -m venv .venv` in place of the `py` command. [Official Python runtime](https://www.nuget.org/packages/python/3.12.10)

Install the English Punkt tables once if `nltk_data/tokenizers/punkt_tab/english/` is missing. The repository supplies the three corpus files. The notebook reads them from disk and can run offline after the tokenizer setup. [NLTK data installation guide](https://www.nltk.org/data.html)

```powershell
$labPython = '.\.venv\Scripts\python.exe'
& $labPython -c "from pathlib import Path; import nltk; nltk.download('punkt_tab', download_dir=str(Path('nltk_data').resolve()), raise_on_error=True)"
```

In VS Code, choose **Select Kernel → Python Environments → `.venv`** and run all cells from the repository root. To execute headlessly and save the generated outputs into the working notebook, run:

```powershell
$env:PYTHONHASHSEED = '42'
& $labPython -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=embedding-clustering-workshop --ExecutePreprocessor.timeout=300 EmbeddingClusteringVectorizationWorkshop.ipynb
```

## Instructor reference

The original instructor notebook is kept locally as `EmbeddingClusteringVectorizationWorkshop_Fall2025.ipynb`. The working notebook summarizes the Part 1 demonstrations and retains the instructor's Part 2 instructions. The Austen workflow requires the English Punkt tables and the three local novels. The Brown corpus and pretrained Stanford GloVe files are used only by the original tutorial.
