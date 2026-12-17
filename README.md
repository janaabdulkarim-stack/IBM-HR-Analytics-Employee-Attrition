# IBM HR Analytics — Employee Attrition Analysis

## Project Overview

An end-to-end data analysis project using the IBM HR Analytics Employee Attrition dataset to explore workforce patterns and identify factors associated with employee attrition.

The project combines Python-based exploratory data analysis with an interactive Power BI dashboard to transform employee data into meaningful insights and visual reports.

## Dataset

- 1,470 employee records
- 35 original columns
- Target variable: `Attrition`

The dataset is not included in this repository. Download it from the original dataset source and place the CSV file in the `data/` directory, or upload it when prompted if running the notebook in Google Colab. Check the dataset's terms before redistributing the raw file.

## Tools & Technologies

- **Python** — Data analysis
- **Pandas** — Data cleaning and manipulation
- **Matplotlib** — Data visualization
- **Google Colab / Jupyter Notebook** — Analysis environment
- **Microsoft Power BI** — Interactive dashboard and data visualization


## Analysis Workflow

1. Understand the dataset and target variable.
2. Assess data quality, including missing values, duplicates, and non-informative columns.
3. Explore employee attrition patterns across demographic and job-related characteristics.
4. Compare selected variables to examine overlapping relationships.
5. Develop an interactive Power BI dashboard to visualize key metrics and findings.
6. Summarize insights and analytical limitations.

## Key Findings

The analysis reports an overall attrition rate of approximately 16.1%.

Higher attrition rates were observed among several employee groups, including those working overtime, younger employees, and employees with shorter tenure.

These findings represent descriptive associations within the dataset and should not be interpreted as evidence of causation.

## Project Status

- [x] Data quality assessment using Python
- [x] Exploratory data analysis
- [x] Selected multivariate comparisons
- [x] Interactive Power BI dashboard

## Limitations

This is an observational analysis based on a single dataset. The findings cannot establish why an individual employee left or prove causal relationships. Further statistical analysis would be required to estimate the independent effects of different factors.
