# Netflix Data Analysis

Exploratory analysis of the Netflix Movies and TV Shows catalogue using Python and Pandas. The project examines catalogue composition, release periods, recorded Netflix additions, and the countries associated with titles.

**Project status: In progress.** The notebook currently contains completed analysis of the catalogue overview, release/addition timelines, and country-level title counts. Country-by-year analysis and further content-rating and genre analysis remain in scope.

## Project Overview

The aim of this project is to explore the structure of the Netflix titles dataset, assess its data quality, prepare fields for analysis, and use focused questions to identify patterns in the catalogue.

The analysis is descriptive. It looks at what is recorded in the dataset; it does not measure what viewers watched, what they preferred, or how much revenue Netflix generated.

## Dataset

- **Dataset:** [Netflix Movies and TV Shows — Kaggle](https://www.kaggle.com/shivamb/netflix-shows)
- **File in this repository:** `netflix_titles.csv`
- **Size:** 8,807 rows × 12 columns
- **Release-year range in this file:** 1925–2021
- **Recorded Netflix addition years:** 2008–2021

The dataset includes title ID, content type, title, director, cast, country, date added, release year, maturity rating, duration, listed categories, and description. The Kaggle dataset page identifies the dataset as CC0: Public Domain; refer to that page for the source and licence details.

This file is a historical catalogue dataset. It should not be treated as a live snapshot of everything currently available on Netflix.

## Tools and Libraries

- **Python** — analysis
- **Jupyter Notebook** — exploratory work and documentation
- **Pandas** — data inspection, cleaning, grouping, and analysis
- **NumPy** — numerical operations
- **Matplotlib** — imported in the notebook for visual analysis as the project develops
- **Git and GitHub** — version control and project hosting

## Repository Contents

```text
Netflix-Data-Analysis/
├── netflix_titles.csv       # Source dataset
├── Netflix Analysis.ipynb   # Exploratory analysis notebook
├── README.md                # Project overview and findings
├── .gitignore
└── .gitattributes
```

## Data Preparation

The original DataFrame is retained as the source, while cleaning and analysis are performed on working copies.

### Data quality checks

- The dataset contains **8,807 unique show IDs** and **8,807 distinct titles**.
- No fully duplicated rows were found.
- The initial missing-value assessment reported **4,307 missing cells** across the dataset.
- The `director` field has the most missing values (**2,634**), followed by `country` (**831**) and `cast` (**825**).
- Ten records have no `date_added` value.

Missing values are considered in the context of each question. A record is excluded from a particular calculation when the field required for that calculation is unavailable; missing information in an unrelated column does not automatically remove the entire title from the working dataset.

### Corrections and type handling

Three movie records had duration values stored incorrectly in `rating`: `74 min`, `84 min`, and `66 min`. These values were moved to `duration`, and the corresponding `rating` values were set to missing. After this correction, `duration` has no missing values, while seven records have a missing `rating`.

The `date_added` column was converted from text to a Pandas datetime type. Its ten missing values were retained. The `release_year` column remains numeric because it represents a year rather than a complete date.

### Country data preparation

For country-level analysis, records with a missing `country` value were excluded from the country-specific working table. Titles associated with multiple countries were split into separate country-title rows, whitespace was trimmed, and empty country strings were removed.

As a result, country counts represent **title-country associations**, not mutually exclusive title totals by country. A title associated with more than one country contributes to more than one country's count.

## Analysis and Findings

### 1. Catalogue composition

The dataset contains **8,807 titles**:

| Content type | Titles | Share |
|---|---:|---:|
| Movies | 6,131 | 69.6% |
| TV Shows | 2,676 | 30.4% |
| **Total** | **8,807** | **100%** |

Movies account for approximately seven out of every ten records in this dataset.

### 2. Release timeline

The `release_year` values range from **1925 to 2021**. Grouping titles by release decade shows that the largest group is the 2010s.

| Release decade | Titles |
|---|---:|
| 1920s | 1 |
| 1940s | 15 |
| 1950s | 11 |
| 1960s | 25 |
| 1970s | 70 |
| 1980s | 129 |
| 1990s | 274 |
| 2000s | 810 |
| 2010s | 5,927 |
| 2020s* | 1,545 |

\*The dataset ends at 2021, so the 2020s group contains only titles with release years 2020 and 2021.

### 3. Titles added to Netflix by year

The `date_added` field is used to count recorded additions by calendar year. Ten titles have no addition date, so this analysis covers the **8,797 records with a usable `date_added` value**.

| Year | Titles added |
|---|---:|
| 2008 | 2 |
| 2009 | 2 |
| 2010 | 1 |
| 2011 | 13 |
| 2012 | 3 |
| 2013 | 11 |
| 2014 | 24 |
| 2015 | 82 |
| 2016 | 429 |
| 2017 | 1,188 |
| 2018 | 1,649 |
| 2019 | 2,016 |
| 2020 | 1,879 |
| 2021 | 1,498 |

The highest annual count in the dataset is **2019, with 2,016 recorded additions**.

For a period comparison in the notebook, the average was **8 titles per year during 2008–2014**, compared with approximately **1,207 titles per year during 2015–2020**. This comparison reflects the counts and time coverage in this dataset; it is not a measure of viewership or business performance.

Comparing each year with the preceding year:
- The largest positive change was in **2017: +759 titles** compared with 2016.
- The largest negative change was in **2021: −381 titles** compared with 2020.

### 4. Country-level catalogue analysis

After separating multi-country entries, the country analysis contains **10,012 title-country associations across 122 country labels**.

The five countries most frequently associated with titles are:

| Country | Title-country associations |
|---|---:|
| United States | 3,690 |
| India | 1,046 |
| United Kingdom | 806 |
| Canada | 445 |
| France | 393 |

The United States has the highest association count for both content types:

- **Movies:** 2,752 associations
- **TV Shows:** 938 associations

India has the second-highest movie association count (**962**). For TV Shows, the next highest counts after the United States are the United Kingdom (**272**), Japan (**199**), South Korea (**170**), and Canada (**126**).

These country figures are not exclusive national totals: one title can be associated with several countries in the source data.

## Current Project Scope

The notebook currently covers:

- Initial data inspection and missing-value assessment
- Duplicate and uniqueness checks
- Correction of the three misplaced duration values
- Conversion of `date_added` to datetime
- Movie and TV Show distribution
- Release-decade distribution
- Year-wise Netflix addition counts and year-over-year changes
- Country-wise title associations
- Country-wise comparison of Movies and TV Shows

The following parts of the original project scope are still being developed:

- Country-wise changes in recorded additions over time
- Content-rating distributions and comparisons
- Genre/category analysis using `listed_in`
- Charts to communicate the main findings
- A concise final summary of the most important insights

An interactive dashboard was included as an optional extension, not as a completed deliverable.

## Dataset Limitations

The dataset contains catalogue metadata. It does **not** include viewing figures, watch time, revenue, subscription activity, or audience-engagement metrics. Therefore, the analysis supports statements about the composition and recorded history of this dataset—not claims about viewer preferences, title popularity, or Netflix's financial performance.

Some fields, including country, director, cast, rating, and date added, contain missing values. Counts for analyses using those fields are based only on records with the required information. Country-level totals are multi-country associations and should not be interpreted as exclusive production totals.

## Notebook

The complete working analysis, including the code and intermediate results, is available in [Netflix Analysis.ipynb](Netflix%20Analysis.ipynb). The notebook is being updated as additional questions are investigated and findings are validated.
