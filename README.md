# Google Play Store Data Cleaning & Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

An end-to-end **data cleaning, feature engineering, and exploratory data analysis (EDA)** project using a historical Google Play Store app dataset. The notebook investigates app ratings, reviews, downloads, pricing, categories, and Android compatibility, then answers business-oriented analytical questions using Python.

## Project overview

The goal is to turn a messy app-store dataset into a more analysis-friendly format and explore patterns in the Google Play Store catalog.

The notebook covers:

- Inspecting data types, missing values, duplicates, and anomalous records
- Cleaning numeric fields stored as text (reviews, installs, prices, and app sizes)
- Handling missing values and inconsistent version information
- Encoding categorical features for analysis
- Detecting and filtering outliers with the interquartile range (IQR) method
- Visualizing distributions and comparing data before and after outlier filtering
- Answering **12 analytical questions** about app popularity, prices, ratings, and categories

> **Scope:** This is a data analysis project, not a machine learning prediction model. The dataset contains historical app listings (the example records include 2018 updates), so results should not be interpreted as current Play Store statistics.

## Dataset

The notebook loads `googleplaystore.csv`.

| Attribute | Value |
|---|---|
| Rows in raw dataset | 10,841 |
| Columns in raw dataset | 13 |
| Full-row duplicates identified | 483 |
| Rows after the notebook's main cleaning steps | 10,837 |

### Original columns

| Column | Description |
|---|---|
| `App` | App name |
| `Category` | Store category |
| `Rating` | User rating |
| `Reviews` | Number of reviews |
| `Size` | App size (originally formatted as text, e.g. `19M`) |
| `Installs` | Installs bracket / count label (e.g. `1,000,000+`) |
| `Type` | Free or paid |
| `Price` | Listed app price |
| `Content Rating` | Intended audience rating |
| `Genres` | App genre |
| `Last Updated` | Last update date |
| `Current Ver` | App version |
| `Android Ver` | Android version requirement |

## Data processing workflow

### 1. Data investigation

Use Pandas to inspect the dataset structure, missing values, descriptive statistics, and duplicates. The notebook reports **483 duplicate rows** in the original dataset.

### 2. Data cleaning

- Convert `Reviews` to integers and fill non-numeric values using the notebook's chosen fallback.
- Fill missing `Rating` values with the mode.
- Convert supported size strings such as `19M` to numeric values; fill unsuccessful conversions with the mode.
- Remove commas and `+` signs from `Installs` before numeric conversion.
- Strip dollar signs from `Price` and convert prices to floating-point values.
- Remove anomalous rows, including a record with invalid category `1.9`.
- Replace `Varies with device` in version fields and extract major version numbers.
- Parse `Last Updated` into a datetime column.
- Drop rows missing `Type`.

### 3. Feature engineering

- Encode `Type`: `Free = 0`, `Paid = 1`.
- Map content ratings into a numeric `Content_Rating_Code`.
- Apply scikit-learn's `LabelEncoder` to `Category` and `Genres`.

### 4. Outlier analysis and visualization

The notebook applies an **IQR-based filter** to a separate `df_cleaned` dataframe for the following fields:

`Rating`, `Reviews`, `Size`, `Installs`, `Price`, and `Content_Rating_Code`.

It uses **Plotly histograms** to inspect distributions and **Seaborn box plots** to compare distributions before and after filtering.

> The later analytical questions are calculated using the main cleaned dataframe (`df`), not the outlier-filtered dataframe (`df_cleaned`).

## Selected findings

The following figures are taken from the notebook's saved outputs; they are **descriptive results for this dataset**, not live market data.

| Question | Notebook result |
|---|---|
| Most expensive listed app | **I'm Rich - Trump Edition** — **$400.00** |
| Most frequent genre in the original data | **Tools** — **842 apps** |
| Apps with more than 50,000 reviews | **2,782** |
| Apps rated above 4.7 | **595** |
| Average listed price for apps rated above 4.7 | **~$0.50** |
| Mean processed size of free apps | **~20.24 MB** |
| Mean processed size of paid apps | **~19.45 MB** |

The notebook also examines:

- The five most expensive apps rated 5.0
- Average app price by genre and install bracket
- Minimum and maximum sizes for free versus paid apps
- Correlations among ratings, reviews, size, and price
- Free/paid app counts by content rating
- Android major-version counts
- An illustrative calculation using a 30% commission assumption

## Tech stack

- **Python** — analysis and transformations
- **Pandas / NumPy** — data manipulation and numerical processing
- **Matplotlib / Seaborn** — statistical plots and box plots
- **Plotly Express** — interactive histograms
- **scikit-learn** — categorical label encoding
- **Jupyter Notebook** — interactive execution and documentation

## Getting started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn plotly notebook
```

### 4. Add the dataset

Place `googleplaystore.csv` in the **same directory as the notebook**, or update the `pd.read_csv("googleplaystore.csv")` path in the notebook to match where your data is stored.

### 5. Open and run the notebook

```bash
jupyter notebook
```

Open your `.ipynb` file and run its cells in order.

## Suggested repository structure

```text
.
├── README.md
├── <your-notebook-name>.ipynb
└── googleplaystore.csv       # Required to rerun, if redistribution is permitted
```

The original notebook filename was not included with the pasted content. Replace `<your-notebook-name>` with the actual filename in your repository. If the dataset is not committed, provide instructions or an authorized download source so others can reproduce the analysis.

## Notes and limitations

- The notebook **identifies 483 duplicates** but does not explicitly remove those duplicates.
- The current size conversion function handles `M` suffixes but does **not reliably handle `K` suffixes**, so processed size statistics should be interpreted cautiously.
- Version parsing retains only the leading major version number, discarding minor-version details.
- The IQR filter can exclude large, legitimately popular apps; it is used to demonstrate outlier handling rather than to establish that such values are erroneous.
- The commission calculation sums listed prices for apps above an install threshold and applies 30%; it **does not multiply by paid install counts**, so it should not be treated as an estimate of actual Google revenue.
- The notebook's Android query counts records with major version **4 or higher**, not only Android `4.x`.
- The results reflect a historical dataset and may differ from current app-store data.

## Possible improvements

- Make the app-size parser robust to `K`, `M`, and `Varies with device` values.
- Clearly document the treatment of duplicate app listings.
- Refactor repeated cleaning operations into reusable functions.
- Keep a reproducible, cleaned CSV export and add validation checks.
- Present charts and summary statistics in a lightweight dashboard.

---

**Project type:** Data Cleaning · Feature Engineering · Exploratory Data Analysis (EDA) · Python
