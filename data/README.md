# Jane Austen corpus provenance

The corpus contains three English novels by **Jane Austen (1775–1817)** for exploring literary vocabulary and semantic word similarity. The files are byte-for-byte copies of the Austen subset of NLTK's **Project Gutenberg Selections** resource. [NLTK Book corpus description](https://www.nltk.org/book/ch02.html) · [NLTK corpus reader examples](https://www.nltk.org/howto/corpus.html) · [NLTK data repository](https://github.com/nltk/nltk_data)

## Selected documents and integrity

| Novel and source edition | File under `data/corpus/` | Bytes | SHA-256 |
|---|---|---:|---|
| [Emma, ebook 158](https://www.gutenberg.org/ebooks/158) | `austen-emma.txt` | 887,071 | `71b0923d75fcf2f1faa897b22da8de8e2476d7478a2b22388eb58a3420e00215` |
| [Persuasion, ebook 105](https://www.gutenberg.org/ebooks/105) | `austen-persuasion.txt` | 466,292 | `cec097657cbfeb62aafe178973f514fa07ab66a5e28ea025ebd5d51ca870e40f` |
| [Sense and Sensibility, ebook 161](https://www.gutenberg.org/ebooks/161) | `austen-sense.txt` | 673,022 | `57b169c7cfa502896dee25bd66616f61cc1d21084caf31f015176ee46fda9718` |

Use the NLTK package to reproduce the exact files. The catalog pages identify the source works and may link to revised electronic editions. The verified NLTK `gutenberg.zip` is **4,251,829 bytes** with SHA-256 `2d3c3ab548c653944310f37f536443ec85d0a0ad855fcae217a0c9efdce2d611`, which matches the official package index. The three selected files are ASCII with LF line endings. The Git attributes preserve their bytes on checkout. [NLTK data index](https://github.com/nltk/nltk_data/blob/gh-pages/index.xml) · [Official NLTK archive](https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/corpora/gutenberg.zip)

## Copyright and redistribution

- **Literary works.** Project Gutenberg lists all three texts as public domain in the United States on the catalog pages above. The original novels are also public domain in Canada based on Austen's death in 1817 and Canada's copyright term. Copyright status may vary by jurisdiction. [Canadian Copyright Act, section 6](https://laws-lois.justice.gc.ca/eng/acts/C-42/section-6.html)
- **NLTK distribution.** The NLTK data index classifies the `gutenberg` package as public domain. The actual archive's `gutenberg/README` credits the Project Gutenberg e-texts, explains that NLTK removed general headers and some end notices, and reproduces historical Project Gutenberg terms. Those terms distinguish copies distributed under the trademark from copies with its references removed. The archive README is available in the official ZIP linked above. The selected text files already lack the archive's boilerplate and trademark references. This repository includes only those three unbranded text files and records their attribution here. [NLTK dataset license inventory](https://github.com/nltk/nltk_data/blob/gh-pages/DATASET-LICENSES.md#public-domain)
- **Project Gutenberg terms.** The current terms distinguish the individual public-domain works, the compilation copyright, and redistribution under the trademark. Keeping the name associated with a distributed electronic work brings additional notice and license requirements. The selected novels carry their public-domain status. The archive and its branded notices stay with the original distributor. [Project Gutenberg License, sections 1.B–1.E](https://www.gutenberg.org/policy/license) · [Project Gutenberg permissions guidance](https://www.gutenberg.org/policy/permission.html)

## Reacquire the exact source files

The notebook reads the local files and checks their SHA-256 values. To recreate the files from NLTK, run the following from the repository root after setting up the Python environment.

```powershell
$labPython = '.\.venv\Scripts\python.exe'
& $labPython -c "from pathlib import Path; import nltk; nltk.download('gutenberg', download_dir=str(Path('nltk_data').resolve()), raise_on_error=True)"
if ($LASTEXITCODE -ne 0) { throw 'NLTK Gutenberg download failed.' }

$labCorpusFiles = @('austen-emma.txt', 'austen-persuasion.txt', 'austen-sense.txt')
New-Item -ItemType Directory -Force data/corpus | Out-Null
foreach ($labFile in $labCorpusFiles) {
    Copy-Item -LiteralPath (Join-Path 'nltk_data/corpora/gutenberg' $labFile) -Destination 'data/corpus'
}
Get-FileHash -Algorithm SHA256 -LiteralPath ($labCorpusFiles | ForEach-Object { Join-Path 'data/corpus' $_ })
```

## Transformations and limitations

The local files retain all their source bytes. From each in-memory copy, the notebook verifies and removes the exact first line and its LF. This excludes `[Emma by Jane Austen 1816]` (27 characters), `[Persuasion by Jane Austen 1818]` (33), and `[Sense and Sensibility by Jane Austen 1811]` (44). The years are as printed in the NLTK source headers. Everything after those lines, including chapter labels and endings, enters sentence tokenization. The notebook reports this exclusion separately from punctuation filtering and records the rules and counts for each normalization step.

These three novels reflect a single author and period. Spelling, punctuation, sentence segmentation, and retained chapter labels can influence the learned vocabulary. Counts reflect the notebook's tokenizer and header handling and can differ from the NLTK corpus reader's published examples.
