![R](https://img.shields.io/badge/R-4.x-276DC3?style=flat&logo=r&logoColor=white)
![Python](https://img.shields.io/badge/python-3.10+-blue)
![Quarto](https://img.shields.io/badge/Quarto-1.9-39729E?style=flat)

# Replication materials: *"Likes or Dislikes, Gratifications or Concerns?"*

This repository contains the replication materials for the paper "Likes or Dislikes, Gratifications or Concerns? A One-Week Field Experiment Analyzing the Effects of Popularity Cues on the Privacy Calculus in Online Communication".

In a preregistered one-week field experiment (*N* = 559), participants discussed a political topic on an online platform with like buttons, like and dislike buttons, or no buttons.

All analyses are written as Quarto/R Markdown documents and are also rendered as a website (`docs/`). The data are included in `data/`. The preregistration is on [OSF](https://osf.io/a6tzc/?view_only=5d0ef9fe5e1745878cd1b19273cdf859).

## Reproduce

Install [R](https://www.r-project.org/), [Quarto](https://quarto.org/), and Python 3.10+. Then:

```bash
# Python (only for the 04*.ipynb notebooks)
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

```r
# R packages
install.packages(c("brms", "english", "kableExtra", "knitr", "lavaan",
                   "readr", "readxl", "remotes", "tidycomm", "tidyverse",
                   "writexl"))
remotes::install_github("crsh/papaja")
remotes::install_github("tdienlin/td")
```

```bash
quarto render                                              # whole site
quarto render 01_manuscript.qmd --to apaquarto-pdf    # manuscript PDF (run alone, last)
```

The LLM classification (`04f`, `04h`) used a local model via [Ollama](https://ollama.com/); saved outputs are in the notebooks, so re-running is optional.

To protect the privacy of the participants, the comments themselves are not publicly available. All results can be reproduced without them, because the codes of the comments are included. To also reproduce the coding (`04c`, `04d`, `04f`, `04h`), the comments are needed. Researchers can request access for scientific purposes by sending us an email. For details and instructions, see [`data/comments/README.md`](data/comments/README.md).

## Workflow

```
04a – 04h (content analysis)  ──►  manual coding, reliability, classification of comments
05a – 05f (analyses)          ──►  results reported in the paper, robustness checks
01_manuscript.qmd             ──►  manuscript (HTML + APA PDF)
```

## Structure

| File or folder | Content |
|---|---|
| `01_manuscript.qmd` | Manuscript |
| `02a_prereg_original.qmd`, `02b_prereg_changes.rmd` | Original preregistration, and deviations from it |
| `03a_website.rmd`, `03b_items.rmd` | Website interface and questionnaire items |
| `04a`–`04h` | Procedure of the content analysis, codebook, manual coding and reliability, pretrained model, system prompt, LLM classification, model comparison, final classification |
| `05a`–`05d` | Set-up of the analyses, power, measures (incl. factor validity), preregistered analyses (incl. correlations and distributions) |
| `05e_exploratory.qmd` | Exploratory analyses of communication (incl. moderation), self-disclosure, and its dimensions (RQ2) |
| `05f_robustness.qmd` | Robustness checks |
| `data/data/` | `data_raw.csv` (before cleaning) and `data.csv` (final sample) |
| `data/results/` | Results used in the manuscript |
| `data/comments/` | Codes of the comments (without their text) |
| `data/workspace.RData` | Results of the analyses, loaded by the manuscript |
| `figures/` | Figures of the models (`design/`), the results (`results/`), and the website (`website/`) |
| `codebook/`, `bibliography/` | Codebook PDF, references |
| `docs/` | Rendered website |
| `_quarto.yml`, `styles.css`, `_extensions/` | Site configuration and APA template |
