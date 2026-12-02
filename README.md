# Real Estate Investment Appraisal: A Primer

Pat McAllister, Department of Real Estate and Planning, University of Reading.

A living textbook built with [Quarto](https://quarto.org). The website and a
downloadable PDF are rebuilt automatically whenever a change is pushed.

**Read it online:** <https://240764.github.io/REAppraisalPrimer/>

## How the book is organised

| File | Chapter |
|---|---|
| `index.qmd` | Introduction |
| `chapters/01-financial-calculations.qmd` | 1. Some Basic Financial Mathematics for Real Estate Appraisal |
| `chapters/02-core-concepts.qmd` | 2. Core Concepts and Context in Real Estate Appraisal |
| `chapters/03-target-rates-and-yields.qmd` | 3. Target Rates of Return and Yields in Real Estate Appraisal |
| `chapters/04-comparison-and-income.qmd` | 4. The Comparison and Income Approaches in Real Estate Appraisal |
| `chapters/05-initial-and-equivalent-yields.qmd` | 5. Estimating Market Value Using Net Initial and Equivalent Yields |
| `chapters/06-cash-flow-modelling.qmd` | 6. Cash Flow Modelling in Real Estate Appraisal |
| `chapters/07-debt.qmd` | 7. Introducing Debt into Real Estate Appraisal |
| `chapters/08-environmental-performance.qmd` | 8. Environmental Performance, Valuation and Investment Appraisal |

- `_quarto.yml` holds the book settings (title, chapter order, website and PDF options).
- `images/` holds the chapter covers and figures.
- `.github/workflows/publish.yml` rebuilds and publishes the book.

## Making changes

**In the browser:** open a chapter file on GitHub, click the pencil icon, edit
and commit. The site updates a few minutes later (progress is shown on the
**Actions** tab). Each page of the website also has an "Edit this page" link.

**On your own computer:** install Quarto, then run `quarto preview` in this
folder to see the book update live as you edit.

Chapter text is written in Markdown: `**bold**`, `*italic*`, `## Heading`,
`- bullet`, and footnotes as `[^1]`. Chapters are numbered automatically;
section numbers inside each chapter are typed into the headings.
