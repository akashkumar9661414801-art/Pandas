# 🐼 Pandas Tutorial Projects

A hands-on collection of Jupyter notebooks I created while learning **Pandas** for data analysis. It covers the topics step by step, from the basics of Series and DataFrames to a complete analysis project on a real-world **Countries** dataset.

The practice notebooks use DataFrames loaded from **Seaborn's built-in datasets** (e.g., `sns.load_dataset("tips")`), and the final project uses a custom CSV file.

---

## 📚 Topics Covered

| # | Notebook | What it covers |
|---|----------|----------------|
| 01 | `01_Series.ipynb` | Creating and indexing Pandas Series, Series attributes and methods |
| 02 | `02_Data_Frames.ipynb` | Creating DataFrames, selecting rows/columns (`loc`, `iloc`), filtering, sorting, adding/dropping columns |
| 03 | `03_Missing_Data.ipynb` | Detecting missing values (`isna`, `notna`), dropping (`dropna`), filling (`fillna`) |
| 04 | `04_Merging_Joining_andConcatenation.ipynb` | `merge`, `join` and `concat`; inner, outer, left and right joins |
| 05 | `05_GroupBy_and_Aggregation.ipynb` | `groupby`, `agg`, summary statistics per group |
| 06 | `06_PivotTables.ipynb` | `pivot`, `pivot_table`, `crosstab`, reshaping data |
| 07 | `07_Operation.ipynb` | Common DataFrame operations: arithmetic, `apply`, `map`, string and date operations |
| 08 | `08_Feature_Extraction.ipynb` | Extracting new features from raw/messy columns (using `anime.csv`) |
| 09 | `09_Countries.ipynb` | 🌍 Complete analysis project on the Countries dataset |

---

## 🗂️ Repository Structure

```
Pandas/
├── 01_Series.ipynb
├── 02_Data_Frames.ipynb
├── 03_Missing_Data.ipynb
├── 04_Merging_Joining_andConcatenation.ipynb
├── 05_GroupBy_and_Aggregation.ipynb
├── 06_PivotTables.ipynb
├── 07_Operation.ipynb
├── 08_Feature_Extraction.ipynb
├── 09_Countries.ipynb
├── anime.csv
├── Countries.csv
└── README.md
```

---

## 🌍 Project: Countries Dataset Analysis

**Notebook:** `09_Countries.ipynb`  
**Data:** `Countries.csv` (194 countries × 64 columns)

A full exploratory analysis of country-level data covering economy, energy, environment, health, population and politics.

### Dataset Columns

| Category | Columns |
|----------|---------|
| **General info** | `country`, `country_long`, `currency`, `capital_city`, `region`, `continent`, `demonym`, `latitude`, `longitude` |
| **Land use** | `agricultural_land`, `forest_area`, `land_area`, `rural_land`, `urban_land` |
| **Economy** | `gdp`, `inflation`, `central_government_debt_pct_gdp`, `expense_pct_gdp`, `tax_revenue_pct_gdp`, `self_employed_pct`, `unemployment_pct`, `vulnerable_employment_pct` |
| **Electricity & energy** | `electricity_access_pct`, `alternative_nuclear_energy_pct`, `electricty_production_coal_pct`, `electricty_production_hydroelectric_pct`, `electricty_production_gas_pct`, `electricty_production_nuclear_pct`, `electricty_production_oil_pct`, `electricty_production_renewable_pct`, `energy_imports_pct`, `fossil_energy_consumption_pct`, `renewable_energy_consumption_pct` |
| **Emissions** | `co2_emissions`, `methane_emissions`, `nitrous_oxide_emissions`, `greenhouse_other_emissions` |
| **Health** | `health_expenditure_pct_gdp`, `health_expenditure_capita`, `hospital_beds`, `hiv_incidence`, `suicide_rate`, `life_expectancy` |
| **Defence** | `armed_forces`, `military_expenditure_pct_gdp`, `internally_displaced_persons` |
| **Population** | `population`, `population_female`, `population_male`, `rural_population`, `urban_population`, `urban_population_under_5m`, `birth_rate`, `death_rate`, `fertility_rate`, `median_age`, `net_migration` |
| **Technology** | `internet_pct` |
| **Politics & society** | `democracy_score`, `democracy_type`, `press`, `women_parliament_seats_pct`, `political_leader`, `title` |

### Skills Applied in the Project

- Loading and inspecting data (`head`, `info`, `describe`, `shape`)
- Handling missing values
- Filtering and sorting countries by conditions
- Grouping by `continent`, `region` and `democracy_type` with aggregations
- Pivot tables and cross-tabulations
- Creating new columns (feature engineering)
- Insights on economy, energy mix, emissions, health, population and democracy

---

## 🍥 Dataset: Anime (`anime.csv`)

A small dataset (50 rows) with `Rank`, `Title` and `Score`. It is used in `08_Feature_Extraction.ipynb` to practice pulling clean features (such as title, episode count and members) out of a messy text column.

---

## 🛠️ Tech Stack

- **Python 3**
- **Pandas**
- **NumPy**
- **Seaborn / Matplotlib**
- **Jupyter Notebook**

---

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/akashkumar9661414801-art/Pandas.git
   cd Pandas
   ```

2. Install the dependencies
   ```bash
   pip install pandas numpy seaborn matplotlib jupyter
   ```

3. Launch Jupyter and open any notebook
   ```bash
   jupyter notebook
   ```

> Keep `Countries.csv` and `anime.csv` in the same folder as the notebooks so the file paths work.

---

## 🎯 Learning Outcomes

- Understand Pandas data structures (Series and DataFrame)
- Clean and prepare real-world data
- Combine multiple datasets
- Summarise data with GroupBy and Pivot Tables
- Engineer new features from existing data
- Perform an end-to-end analysis on a real dataset

---

## 👤 Author

**Akash Kumar**  
GitHub: [@akashkumar9661414801-art](https://github.com/akashkumar9661414801-art)

⭐ If you found this helpful, consider giving the repo a star!
