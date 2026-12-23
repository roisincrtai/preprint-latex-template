# LaTeX preprint template

Choose a single-column or double-column layout with one option in [main.tex](latex/preprint-template/main.tex). Both layouts keep the title, authors, rounded abstract and resource links across the full page width. TikZ draws the GitHub and Hugging Face icons.

## Example preprints

Click either preview to open the full ZetaGPT example PDF.

| [Single column · 2 pages](output/pdf/preprint-template.pdf) | [Double column · 1 page](output/pdf/preprint-template-double-column.pdf) |
| :---: | :---: |
| [![First page of the single-column example](output/preprint-template.png)](output/pdf/preprint-template.pdf) | [![Double-column example](output/preprint-template-double-column.png)](output/pdf/preprint-template-double-column.pdf) |

## Build the example

With a full TeX Live installation, run these commands from the repository root.

```sh
cd latex/preprint-template
latexmk -pdf -halt-on-error main.tex
```

Open `main.pdf` in the same directory. To build the double-column example, change `onecolumn` to `twocolumn` in the document class declaration in `main.tex` and rerun `latexmk`.

```tex
\documentclass[10pt,letterpaper,onecolumn]{article}
```

## Write your paper

Copy [latex/preprint-template](latex/preprint-template) and edit the files in your copy.

- **[main.tex](latex/preprint-template/main.tex)** sets the title, authors, affiliations, abstract and links. Update `\AuthorNames` for the PDF metadata. Replace `\GitHubURL` and `\CheckpointURL` with your own links. The sample checkpoint opens the Hugging Face model directory.
- **[text.tex](latex/preprint-template/text.tex)** contains the paper body. Use `\linewidth` to size figures and tables to the current column. Use `figure*` or `table*` to span both columns.
- **[preamble.tex](latex/preprint-template/preamble.tex)** controls typography, colors, spacing and the abstract panel.
- **[references.bib](latex/preprint-template/references.bib)** contains the BibTeX entries.
- **[plots/](latex/preprint-template/plots)**, **[tables/](latex/preprint-template/tables)** and **[tikz/](latex/preprint-template/tikz)** hold the figures, tables and icon drawings.
