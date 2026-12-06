# HDB Resale Price Analysis (Singapore, Jan–Jun 2024)

Cleaning, analysing and predicting the prices of about 12,000 HDB resale flats with **Pandas**, **Seaborn** and **Scikit-Learn**.

## What this project does

1. **Checks the data for errors**: missing values, duplicates, inconsistent labels, wrong data types
2. **Fixes them**: each decision is explained in the notebook
3. **Summarises the data**: averages, counts per category, prices by flat type and month
4. **Visualises it** with Seaborn: price distribution, prices by flat type and town, correlations
5. **Predicts resale prices** with Linear Regression and Random Forest

## Results

| Model | R² | Mean absolute error |
|---|---|---|
| Linear Regression | 0.87 | ~$49,000 |
| Random Forest | **0.93** | **~$31,000** |

Features used: town, flat type, floor area, storey and remaining lease.

## Project structure

```
hdb-resale-analysis/
├── data/
│   └── hdb_resale_2024.csv          # raw data (not included, see Data below)
├── notebooks/
│   └── hdb_resale_analysis.ipynb    # full analysis
├── requirements.txt                 # Python libraries needed
└── README.md
```

Running the notebook creates `data/hdb_resale_cleaned.csv`.

## How to run

```bash
git clone https://github.com/ivanmugisha1/hdb-resale-analysis.git
cd hdb-resale-analysis
pip install -r requirements.txt
jupyter notebook notebooks/hdb_resale_analysis.ipynb
```

Then choose **Run All**.

## Data

HDB resale flat prices, January–June 2024, based on public data from [data.gov.sg](https://data.gov.sg). The data files are not included in this repository.

To run the notebook, download the "Resale flat prices based on registration date from Jan-2017 onwards" dataset from data.gov.sg, keep the rows from January to June 2024, and save them as `data/hdb_resale_2024.csv`.
