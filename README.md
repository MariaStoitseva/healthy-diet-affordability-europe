# Healthy Diet Affordability Across European Union Countries

## Project Overview

This project investigates the cost and affordability of a healthy diet across the 27 European Union (EU) countries between 2017 and 2024.

The analysis combines data from the Food and Agriculture Organization of the United Nations (FAO) and Eurostat to examine how healthy diet costs, income levels, and household consumption expenditure patterns relate to the percentage of people who cannot afford a healthy diet.

The project was developed as part of the Data Science course in the AI and Machine Learning program at SoftUni.

### Main Research Hypothesis

EU countries with higher median equivalised incomes tend to have lower percentages of people who cannot afford a healthy diet.

The analysis uses descriptive statistics, data visualisation, and correlation tests to evaluate this hypothesis.

## Research Objectives

The main objectives of this project are to:

1. Compare the estimated cost of a healthy diet across EU countries.
2. Identify countries with the highest and lowest healthy diet affordability.
3. Examine differences in median equivalised income across EU countries.
4. Investigate the relationship between income levels and healthy diet unaffordability.
5. Analyse household expenditure patterns, including food and other selected consumption categories.
6. Examine changes in healthy diet costs and affordability between 2017 and 2024.
7. Compare countries with high and low healthy diet affordability.

## Scope of the Analysis

- **Geographical coverage:** 27 European Union countries
- **Time period:** 2017–2024
- **Data sources:** FAO and Eurostat
- **Programming language:** Python
- **Analysis environment:** Jupyter Notebook
- **Methods:** Data cleaning, data integration, descriptive statistics, exploratory data analysis (EDA), data visualisation, Pearson correlation, and Spearman correlation

The analysis uses country-level indicators and focuses on statistical associations rather than causal relationships.

## Data Sources

The project combines three publicly available datasets from two official statistical sources: the Food and Agriculture Organization of the United Nations (FAO) and Eurostat.

### 1. FAO — Cost and Affordability of a Healthy Diet

**Data provider:** Food and Agriculture Organization of the United Nations (FAO)

**Data platform:** World Bank Data360

**Dataset:** Cost and Affordability of a Healthy Diet (CoAHD)

**File:** `FAO_CAHD.csv`

**Source URL:** https://data360.worldbank.org/en/dataset/FAO_CAHD

This dataset provides estimates of healthy diet costs and affordability.

The following indicators are used:

| Indicator | Description | Unit |
|---|---|---|
| Cost of a healthy diet | Estimated daily cost of meeting healthy dietary requirements | PPP dollars per person per day |
| Prevalence of unaffordability | Percentage of the population unable to afford a healthy diet | % |
| Number of people unable to afford a healthy diet | Estimated population unable to afford a healthy diet | Millions of people |

The FAO indicators are used to compare healthy diet costs and unaffordability across EU countries and over time.

### 2. Eurostat — Median Equivalised Net Income

**Source:** Eurostat

**Dataset code:** `ilc_di03`

**File:** `ilc_di03__custom_24589830_linear_2_0.csv`

This dataset provides median equivalised annual net income, expressed in Purchasing Power Standards (PPS).

Equivalised income accounts for differences in household size and composition, making income comparisons more meaningful.

The indicator is used to investigate the association between national income levels and healthy diet unaffordability.

### 3. Eurostat — Household Final Consumption Expenditure

**Source:** Eurostat

**Dataset code:** `nama_10_cp18`

**File:** `nama_10_cp18__custom_24591186_linear_2_0.csv`

This dataset provides household final consumption expenditure by consumption purpose.

The analysis uses five selected expenditure categories, expressed as percentages of total household consumption expenditure:

- Food and non-alcoholic beverages
- Housing
- Health
- Transport
- Restaurants and accommodation services

These indicators provide additional context for understanding differences in household expenditure patterns and healthy diet affordability.

## Data Integration

The three datasets were cleaned, standardised, and merged using country and year as common keys.

The analysis covers 27 EU countries from 2017 to 2024, resulting in **216 country-year observations**.

The final processed dataset contains 11 columns, including country, year, and nine numerical indicators.

The merged dataset is available at:

`data/processed/healthy_diet_eu_2017_2024.csv`

One expenditure observation is incomplete: Lithuania in 2017 has missing values for the five selected expenditure categories. These values were retained as missing rather than artificially estimated.

The original source files are preserved in `data/raw/`.

## Project Structure

The project is organised as follows:

```text
healthy-diet-affordability-europe/
│
├── data/
│   ├── raw/
│   │   ├── FAO_CAHD.csv
│   │   ├── ilc_di03__custom_24589830_linear_2_0.csv
│   │   └── nama_10_cp18__custom_24591186_linear_2_0.csv
│   │
│   └── processed/
│       └── healthy_diet_eu_2017_2024.csv
│
├── notebooks/
│   └── healthy_diet_affordability_analysis.ipynb
│
├── figures/
│   └── [generated visualisations]
│
├── .gitignore
├── README.md
└── requirements.txt
```

### Directory Description

- **`data/raw/`** — Contains the original FAO and Eurostat datasets, preserved without modification.
- **`data/processed/`** — Contains the cleaned and integrated dataset used for the analysis.
- **`notebooks/`** — Contains the main Jupyter Notebook, including data preparation, exploratory analysis, statistical tests, visualisations, and conclusions.
- **`figures/`** — Contains the visualisations generated during the analysis and saved as image files.
- **`README.md`** — Provides project documentation, methodology, research findings, and instructions.
- **`requirements.txt`** — Lists the Python packages required to reproduce the analysis.
- **`.gitignore`** — Excludes local environments, temporary files, and other unnecessary files from version control.

## Methodology and Analysis Workflow

The project follows a structured data science workflow, from data preparation and integration to statistical analysis and interpretation.

### 1. Data Loading and Inspection

The three source datasets were loaded using Python and pandas.

The initial inspection included:

- Examining dataset dimensions and column names.
- Identifying relevant indicators and measurement units.
- Checking data types and missing values.
- Identifying the countries and years available for analysis.

### 2. Data Cleaning and Preparation

The datasets were filtered to include the 27 EU countries and the period 2017–2024.

The preparation process included:

- Selecting the relevant statistical indicators.
- Reshaping data into a consistent country-year format.
- Standardising column names and data types.
- Checking for duplicate country-year combinations.
- Identifying and preserving missing observations.

### 3. Data Integration and Validation

The FAO and Eurostat datasets were merged using country and year as common keys.

The merged dataset was validated by checking:

- The expected number of observations.
- Unique country-year combinations.
- Missing values.
- The consistency of the merged indicators.

The cleaned dataset was exported to a CSV file for subsequent analysis.

### 4. Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to examine differences and trends in healthy diet affordability.

The analysis included:

- Descriptive statistics for the main numerical indicators.
- Cross-country comparisons of healthy diet costs and unaffordability.
- Ranking countries by median equivalised income.
- Comparing household consumption expenditure categories.
- Analysing trends between 2017 and 2024.
- Comparing Bulgaria with the average of the other 26 EU countries.
- Comparing groups of countries with high and low healthy diet affordability.

Visualisations were created using Matplotlib and Seaborn.

### 5. Statistical Analysis

Pearson and Spearman correlation tests were used to examine relationships between selected indicators.

The main relationships investigated were:

- Healthy diet cost and healthy diet unaffordability.
- Median equivalised income and healthy diet unaffordability.
- Household food expenditure share and healthy diet unaffordability.

Pearson correlation measures linear association, while Spearman correlation measures monotonic association based on ranks.

Statistical significance was assessed using p-values, with a significance level of 0.05.

The findings were interpreted as statistical associations, not evidence of causation.

### 6. Research Findings and Conclusions

The final stage summarised the findings in relation to the six research questions and evaluated the main research hypothesis.

The study also documented methodological limitations, including the use of aggregated country-level data, different measurement units, unweighted country averages, and missing expenditure observations.

## Key Findings

The analysis identified several important patterns in healthy diet affordability across the 27 EU countries.

### Healthy Diet Costs in 2024

- **Bulgaria** recorded the highest estimated healthy diet cost at **5.52 PPP dollars per person per day**.
- **Ireland** recorded the lowest estimated cost at **3.00 PPP dollars per person per day**.
- The unweighted average across the 27 EU countries was approximately **4.17 PPP dollars per person per day**.

### Healthy Diet Unaffordability in 2024

- **Hungary** had the highest estimated unaffordability rate (**30.0%**).
- **Luxembourg** had the lowest estimated unaffordability rate (**0.9%**).
- The unweighted average across the EU countries was approximately **9.57%**.

### Income and Healthy Diet Affordability

A strong negative association was identified between median equivalised annual income and healthy diet unaffordability:

- **Pearson correlation:** r = -0.841
- **Spearman correlation:** rho = -0.926
- **Statistical significance:** p < 0.001

These findings support the research hypothesis that countries with higher median incomes generally have lower healthy diet unaffordability rates.

### Food Expenditure and Healthy Diet Affordability

A strong positive association was observed between household food expenditure shares and healthy diet unaffordability:

- **Pearson correlation:** r = 0.788
- **Spearman correlation:** rho = 0.852
- **Statistical significance:** p < 0.001

Countries allocating a larger proportion of household consumption expenditure to food generally recorded higher healthy diet unaffordability rates.

### Trends Between 2017 and 2024

- The unweighted average healthy diet cost increased by approximately **53.17%**.
- The unweighted average unaffordability rate declined from **15.66% to 9.57%**.
- Bulgaria's unaffordability rate decreased from **51.7% to 23.1%**.

Despite increasing diet costs, healthy diet affordability generally improved across the observed countries during the study period.

### Overall Finding

Healthy diet affordability is strongly associated with national income levels and is also related to estimated diet costs and household food expenditure patterns.

These associations are based on observational, country-level data and do not establish causal relationships.

## Installation and How to Run

### Prerequisites

To run this project locally, you need:

- Python 3.13 (the project was developed using Python 3.13.1)
- Git
- Jupyter Notebook or Visual Studio Code with the Jupyter extension

### 1. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/MariaStoitseva/healthy-diet-affordability-europe.git
cd healthy-diet-affordability-europe
```

### 2. Create a Virtual Environment

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

Install the required Python packages:

```bash
python -m pip install -r requirements.txt
```

### 4. Open the Jupyter Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

`notebooks/healthy_diet_affordability_analysis.ipynb`

Alternatively, open the repository in VS Code, select the Python interpreter from `.venv`, and open the notebook using the Jupyter extension.

### 5. Run the Analysis

Run all notebook cells in order using **Restart Kernel and Run All**.

The notebook performs data loading, cleaning, integration, statistical analysis, visualisation, and interpretation.

Input datasets are stored in `data/raw/`. The cleaned dataset is saved to `data/processed/`, and generated visualisations are saved to `figures/`.

**Important:** The notebook uses relative file paths based on the `notebooks/` directory. When using Jupyter, ensure that the working directory is set to `notebooks/` before running the analysis.

## Study Limitations

The findings of this project should be interpreted with the following limitations in mind:

- **Country-level analysis:** The datasets contain aggregated national indicators rather than individual household observations.
- **Correlation versus causation:** Statistical associations do not demonstrate causal relationships.
- **Measurement units:** Healthy diet costs are expressed in PPP dollars per person per day, while median equivalised annual income is measured in PPS. These indicators cannot be directly subtracted or treated as identical monetary measures.
- **Unweighted averages:** Country-level averages give equal weight to all 27 EU countries, regardless of population size.
- **Incomplete expenditure data:** Lithuania has missing expenditure values for 2017, which were retained as missing.
- **Estimated indicators:** FAO healthy diet cost and unaffordability values are statistical estimates rather than direct observations of individual household spending.
- **Time coverage:** The analysis covers 2017–2024 and does not provide forecasts for future years.
- **Income-related methodology:** FAO unaffordability estimates incorporate information about income or expenditure distributions. Therefore, the relationship between median income and unaffordability should not be interpreted as an entirely independent association or evidence of causation.

## References and Data Sources

1. **Food and Agriculture Organization of the United Nations (FAO)**  
   Cost and Affordability of a Healthy Diet (CoAHD).  
   Accessed through World Bank Data360.  
   https://data360.worldbank.org/en/dataset/FAO_CAHD

2. **Eurostat — Mean and Median Income by Age and Sex**  
   Dataset: `ilc_di03` — Median equivalised net income.  
   https://ec.europa.eu/eurostat/databrowser/view/ilc_di03/default/table?lang=en

3. **Eurostat — Final Consumption Expenditure of Households by Consumption Purpose**  
   Dataset: `nama_10_cp18`.  
   https://ec.europa.eu/eurostat/databrowser/view/nama_10_cp18/default/table?lang=en

## Author

**Maria Stoitseva**

Data Science Course Project  
AI and Machine Learning Program — SoftUni, 2026
