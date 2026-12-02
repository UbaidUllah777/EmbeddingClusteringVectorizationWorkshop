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

The raw vocabulary had 12,391 types. Lowercasing alone would reduce that to 11,560 without removing occurrences. The normalized vocabulary contains 11,539 types. Start Phase 3 with **`min_count=3`** for both models. It covers **5,408 types and 97.89% of token occurrences**. The candidate queries are `family` (235), `love` (234), `friend` (313), `marriage` (106), and `house` (329).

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
& $labPython -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=embedding-clustering-workshop --ExecutePreprocessor.timeout=120 EmbeddingClusteringVectorizationWorkshop.ipynb
```

## Instructor reference

The original instructor notebook is kept locally as `EmbeddingClusteringVectorizationWorkshop_Fall2025.ipynb`. The working notebook summarizes the Part 1 demonstrations and retains the instructor's Part 2 instructions. The Austen workflow requires the English Punkt tables and the three local novels. The Brown corpus and pretrained Stanford GloVe files are used only by the original tutorial.
