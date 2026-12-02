# Lab 3 — Embeddings, Clustering & Vectorization Workshop

- **Student Name** Ubaid Ullah
- **Student Number** 9110715
- **Institution** Conestoga College

[Workshop notebook](EmbeddingClusteringVectorizationWorkshop.ipynb) · [Dataset provenance, terms, and checksums](data/README.md)

## Objective and dataset

Explore literary vocabulary by comparing Word2Vec and GloVe trained on the same three Jane Austen novels. The corpus uses the NLTK Gutenberg editions of *Emma*, *Persuasion*, and *Sense and Sensibility*. The original novels are public domain in the United States and Canada. The provenance file identifies the exact NLTK archive and Project Gutenberg source editions and explains the separate terms for distribution under the Project Gutenberg trademark. [NLTK Gutenberg corpus](https://www.nltk.org/book/ch02.html) · [Project Gutenberg terms](https://www.gutenberg.org/policy/license)

## Corpus preparation

The notebook verifies each source file by SHA-256 and removes its checked opening title line in memory. English Punkt splits each novel into sentences, and the NLTK word tokenizer operates on each sentence. Normalization lowercases, applies Unicode NFC, standardizes apostrophes and hyphens, and removes empty or punctuation-only tokens. Numbers, stop words, and contraction fragments are retained. Both models use the same sentence boundaries and the same frequency filter.

Character counts cover the full source files. Sentence and token counts start after the three title lines are excluded.

| Novel | Characters | Raw sentences | Normalized sentences | Raw tokens | Retained tokens | Removed tokens | Unique normalized words |
|---|---:|---:|---:|---:|---:|---:|---:|
| Emma | 887,071 | 7,493 | 7,460 | 191,848 | 161,516 | 30,332 | 7,895 |
| Persuasion | 466,292 | 3,654 | 3,654 | 97,933 | 83,882 | 14,051 | 5,905 |
| Sense and Sensibility | 673,022 | 4,833 | 4,833 | 141,431 | 120,451 | 20,980 | 6,626 |
| **Combined** | **2,026,385** | **15,980** | **15,947** | **431,212** | **365,849** | **65,363** | **11,539** |

The three source files were present and nonempty. Header exclusions accounted for 104 characters and 23 separately counted tokens. The body filter removed **15.16%** of raw tokens and emptied 33 punctuation-only segments. The checks reconciled all retained and filtered tokens per novel. Lowercasing alone reduces the distinct vocabulary from 12,391 to 11,560 and full normalization leaves 11,539 types.

## Models and findings

A minimum frequency of 3 leaves **15,942 training sentences**, **358,141 tokens** (97.89% of normalized occurrences), and **5,408 vocabulary types**. The five sentences that became empty were dropped. Both models use the same filtered sentences, a maximum distance of five tokens, 50 embedding dimensions, 30 epochs, and seed 42. Distances are measured after frequency filtering.

| Model | Method and settings | Saved CPU fit time |
|---|---|---:|
| Word2Vec | Gensim 4.3.3 Skip-gram, 5 negative samples, 1 worker, fixed window, frequent-word subsampling disabled, learning rate from 0.025 to 0.0001 | 73.91 s |
| GloVe | NumPy 1.26.4, inverse-distance counts, weighted least squares on log counts, mini-batch AdaGrad with 4,096 pairs per batch, initial learning rate 0.05, x_max 100, alpha 0.75 | 125.41 s |

The **5,408 × 50** matrices contain finite, nonzero-norm rows. The two terms `m.d` and `phoo` have no observed positive context and stay at initialization for the returned embeddings. Rankings exclude both. GloVe used **748,254** observed directed pairs, or **2.5584%** of the logical co-occurrence matrix. Its weighted mean squared error decreased from **4.79635855** to **0.40571164** (**91.54%**). This measures improvement in reproducing observed log counts. The notebook saves the loss curve, gradient checks, and complete cosine comparison. Word2Vec fit time excludes vocabulary construction. GloVe fit time excludes pair construction and includes epoch-end loss evaluation. [Gensim Word2Vec documentation](https://radimrehurek.com/gensim/models/word2vec.html) · [Original GloVe paper](https://aclanthology.org/D14-1162/)

| Query (frequency) | Top Word2Vec neighbor | Top GloVe neighbor |
|---|---|---|
| `family` (235) | `landed` (0.7793) | `happiness` (0.9378) |
| `love` (234) | `interested` (0.6647) | `feelings` (0.9042) |
| `friend` (313) | `smith` (0.7056) | `situation` (0.9137) |
| `marriage` (106) | `engagement` (0.7264) | `conduct` (0.8965) |
| `house` (329) | `rooms` (0.7153) | `subject` (0.9547) |

The top-five lists had zero exact token overlap for each query. Word2Vec's `house → rooms` and GloVe's `house → room` still show a related association. Names, rare terms, function words, and retained markup such as `_he_` can influence the ranks. Cosine scores measure directional alignment in each model's own space. The corpus covers three novels by one author, and this comparison uses no human-labeled benchmark.

## Project files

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

## Reproduce on Windows

Clone the [public repository](https://github.com/UbaidUllah777/EmbeddingClusteringVectorizationWorkshop) and run these PowerShell commands from the clone root. Use 64-bit CPython 3.12. The saved run used 3.12.10.

### Create the virtual environment

With a registered Python 3.12 installation, run:

```powershell
py -3.12 -m venv .venv
```

If the Windows launcher has no Python 3.12, this alternative downloads the official 64-bit CPython 3.12.10 NuGet runtime, checks its SHA-256, and keeps it local to the checkout. Run the block once from a fresh clone. [Python on Windows](https://docs.python.org/3.12/using/windows.html#the-nuget-org-packages) · [Official NuGet package](https://www.nuget.org/packages/python/3.12.10)

```powershell
$workshopRuntime = New-Item -ItemType Directory -Force .python
$workshopPackage = Join-Path $workshopRuntime.FullName 'python.3.12.10.nupkg'
$workshopPythonHome = Join-Path $workshopRuntime.FullName 'python-3.12.10'
Invoke-WebRequest -UseBasicParsing -Uri 'https://api.nuget.org/v3-flatcontainer/python/3.12.10/python.3.12.10.nupkg' -OutFile $workshopPackage
if ((Get-FileHash -Algorithm SHA256 -LiteralPath $workshopPackage).Hash -ne '0EB85C2DFCCCCF1B17352DE4C397F69194035B7D37149EACC16F1147D93DE3B8') {
    throw 'Unexpected CPython package checksum.'
}
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::ExtractToDirectory($workshopPackage, $workshopPythonHome)
& (Join-Path $workshopPythonHome 'tools\python.exe') -m venv .venv
```

### Install dependencies and tokenizer data

The three novels ship with the repository. The workflow needs only NLTK's `punkt_tab` resource, which it reads from `nltk_data/`. The original instructor notebook, Brown corpus, and pretrained Stanford GloVe vectors are optional tutorial materials outside the execution path. [NLTK data installation](https://www.nltk.org/data.html)

```powershell
$labPython = '.\.venv\Scripts\python.exe'
& $labPython --version
& $labPython -m pip install -r requirements.txt
& $labPython -m pip check
& $labPython -m ipykernel install --sys-prefix --name embedding-clustering-workshop --display-name 'Python 3.12 (.venv) - Embedding Workshop'
& $labPython -c "from pathlib import Path; import nltk; nltk.download('punkt_tab', download_dir=str(Path('nltk_data').resolve()), raise_on_error=True)"
```

### Execute and verify

Use the following command to run every cell and save the results into the notebook. In VS Code, select the `.venv` interpreter as the notebook kernel. Launch VS Code from a terminal with `PYTHONHASHSEED` set to 42 to carry that setting into a new kernel.

```powershell
$labPython = '.\.venv\Scripts\python.exe'
$env:PYTHONHASHSEED = '42'
& $labPython -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=embedding-clustering-workshop --ExecutePreprocessor.timeout=300 EmbeddingClusteringVectorizationWorkshop.ipynb
```

A successful run verifies the corpus checksums, shared vocabulary, matrix shapes, finite values, co-occurrence examples, and GloVe gradients. Compare those results, the loss endpoints, and the ranked neighbors with the saved notebook. Allow for timing variation and small numeric differences on other systems. Cross-platform numerical equality has not been established.
