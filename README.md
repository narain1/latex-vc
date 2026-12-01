# latex-vc

A GitHub template repository for writing LaTeX documents under version control. On every push to `main`, a GitHub Actions workflow compiles each top-level `.tex` file to PDF and publishes the PDFs as a new GitHub release, so each version of the document has a downloadable PDF next to the commit that produced it.

## Using the template

1. On the repository page, click **Use this template**, then **Create a new repository**. (If the button is not shown, fork the repository instead.)
2. Replace `sample.tex` with your document, or add more `.tex` files at the repository root. Put images under `images/` and refer to them by relative path, for example `\includegraphics{images/figure.png}`.
3. Push to `main`. The workflow runs, and a release named `release-<YYYYMMDDHHMMSS>` appears under **Releases** with one PDF per `.tex` file.

To keep work in progress out of the releases, do it on a branch and merge to `main` through a pull request. Only pushes to `main` (including merges) trigger the workflow.

## What the workflow does

`.github/workflows/tex-to-pdf.yml`, job `build-and-release` on `ubuntu-latest`:

1. `actions/checkout@v4` checks out the repository.
2. `apt install texlive-full` installs TeX Live from the Ubuntu archive.
3. Runs `pdflatex -output-directory output` once for each `*.tex` file in the repository root.
4. Installs the GitHub CLI with apt and exports `GH_TOKEN` from the built-in `GITHUB_TOKEN`.
5. Runs `gh release create release-<timestamp> ./output/*.pdf`, which creates a tag and a release with the PDFs attached.

The workflow declares `permissions: contents: write`, which `gh release create` needs. No third-party actions or extra secrets are used.

## Building locally

```sh
pdflatex sample.tex
```

## File layout

| Path | Purpose |
| --- | --- |
| `.github/workflows/tex-to-pdf.yml` | Build-and-release workflow |
| `sample.tex` | Example document: math, an aligned equation, a table, a figure, a hyperlink |
| `images/sample.jpg` | Image used by `sample.tex` |
| `LICENSE` | Apache 2.0 |

## Limitations

- `pdflatex` runs once per file, so cross-references, the table of contents and bibliographies (BibTeX/biber) are not resolved. For those, replace the compile step with `latexmk -pdf`.
- Installing `texlive-full` downloads several gigabytes, so it takes several minutes per run.
- Pull requests are not built. Only pushes to `main` are.
- Every push to `main` creates a new tag and release, including pushes that only change the README.
- Only `.tex` files in the repository root are compiled. Files in subdirectories are not, which suits chapter fragments pulled in with `\input`, but each root file must be a complete document.
