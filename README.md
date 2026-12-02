# What Are Irish Homes Selling For?

An end-to-end data analysis project built on Ireland's Property Price Register, which records every residential property sale in Ireland since 2010 (about 819,000 sales up to November 2026).

_To be completed._

## Dataset Source

The dataset was sourced from the [Property Price Register](https://www.propertypriceregister.ie/) (Download page, "All" records zip).

## Getting the Data

1. Go to the [Property Price Register](https://www.propertypriceregister.ie/) Download page and download the "All" records zip.
2. Unzip `PPR-ALL.csv` into `data/raw/`.

The raw CSV is not on GitHub because GitHub has a 100 MB per-file limit and the file is about 112 MB.

Note: the file is Windows-1252 encoded, not UTF-8.

## Project Structure

```
│   .gitignore
│   README.md
│   requirements.txt
│
├───assets
│
├───data
│   ├───processed
│   │
│   └───raw
│           PPR-ALL.csv    (not tracked, download it)
│
└───notebooks
        eda.ipynb
```

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Tech Stack

- **Python**: pandas, DuckDB
- **Storage**: Parquet
- **Dashboard**: Power BI (Power Query, DAX)
- **Data Source**: Property Price Register

## Notebook (EDA)

_To be completed._

### First Look Questions

- [ ] How many rows are there?
- [ ] What does `DESCRIBE` show, and what type does DuckDB give each column (especially date and price)?
- [ ] What are the earliest and latest sale dates?
- [ ] How many rows are there per distinct value of Description of Property?
- [ ] How many rows are there per distinct value of VAT Exclusive?
- [ ] How many rows are there per distinct value of Not Full Market Price?
- [ ] How many rows are there per distinct value of Property Size Description?
- [ ] How many rows have an empty Eircode?

## Key Findings

_To be completed._

## Dashboard

_To be completed._

## Roadmap

_Progress checklist, to be removed before the project is finished._

- [x] 1. Repo setup and getting the data
- [ ] 2. First look in DuckDB (notebook)
- [ ] 3. Cleaning (dates, prices, odd categories, what to filter out)
- [ ] 4. Save as Parquet and compare size to the CSV
- [ ] 5. EDA and key findings in the notebook
- [ ] 6. Power BI part 1 (load the Parquet, Power Query, star schema: sales fact table plus county, date and property type tables)
- [ ] 7. Power BI part 2 (DAX measures: median price, year-over-year change, county ranking)
- [ ] 8. Dashboard pages
- [ ] 9. README, screenshots, GIF, PDF export and final tidy-up
