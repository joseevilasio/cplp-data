# CPLP Data

Open data about the Community of Portuguese Language Countries (CPLP), collected from public sources to support studies and data analysis.

## First dataset: Equality Status grants in Portugal

The Equality Status is a bilateral agreement between Brazil and Portugal that gives Brazilian citizens living in Portugal a set of rights in areas such as work, the economy and politics. Every grant is published in Portugal's official gazette, Diário da República, as a PDF.

Requests grew sharply after the CPLP residence permit was introduced, and this project collects those published grants to make the numbers easy to analyse.

## How it works

A command-line pipeline in four steps:

1. **Scrape**: search Diário da República for a date range and collect the links to the published grants.
2. **Download**: fetch the PDF of each result.
3. **Extract**: read each PDF and pull out the name, date and dispatch number of every grant into CSV.
4. **Merge and report**: combine the processed files and print a summary of what was collected.

An automatic mode runs all the steps over the date ranges listed in a control file, so the collection can be resumed where it stopped.

## Stack

Python · Selenium · pandas · PyPDF2 · Typer · Rich · Poetry

## Getting started

Requirements: Python and Poetry.

```shell
git clone https://github.com/joseevilasio/cplp-data.git
cd cplp-data
poetry install
poetry run cplpdata --help
```

![Output of the CLI help command](https://github.com/joseevilasio/cplp-data/blob/main/assets/imgs/cli-help.png)

## Commands

| Command | What it does |
|---|---|
| `start-web-scraping` | Collects results for a date range (`--date-start`, `--date-end`) or in auto mode |
| `start-download-pdf` | Downloads the PDFs found by the scraper |
| `start-extract-pdf` | Extracts names, dates and dispatch numbers from the PDFs |
| `start-automode` | Runs the three steps above in sequence |
| `merge` | Merges all processed files into one |
| `report` | Prints a table with the totals per search range |

![Screen recording of the CLI running](https://github.com/joseevilasio/cplp-data/blob/main/assets/imgs/cli-screenrecord.gif)

## Status

The pipeline is complete and was used to build the first dataset. The project is not under active development. An exploratory analysis is in [`docs/data_exploration.ipynb`](docs/data_exploration.ipynb), and notes on implementation and the difficulties found are in [`docs/about_project.md`](docs/about_project.md) (in Portuguese).
