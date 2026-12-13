# IBM HR Analytics — Employee Attrition Analysis

## Project Overview
An exploratory data analysis project using the IBM HR Analytics Employee Attrition dataset to investigate workforce patterns associated with employee attrition. The project includes data quality checks, exploratory analysis, selected multivariate comparisons, and visualizations. A Power BI dashboard is planned as the next stage.

## Dataset
- 1,470 employee records
- 35 original columns
- Target variable: `Attrition`

The dataset is not included in this repository at this stage. Download it from the original dataset source and place the CSV file in the `data/` directory, or upload it when prompted if running the notebook in Google Colab. Check the dataset's terms before redistributing the raw file.

## Tools
- Python
- Pandas
- Matplotlib
- Google Colab / Jupyter Notebook
- Power BI (planned)

## Repository Structure
```text
IBM-HR-Analytics-Employee-Attrition/
├── data/                  # Add the dataset here if redistribution is permitted
├── notebooks/
│   └── IBM_HR_Employee_Attrition_Analysis.ipynb
├── power-bi/              # Dashboard files and preview (to be added)
└── README.md
```

## Analysis Workflow
1. Understand the dataset and target variable.
2. Check missing values, duplicate records, and non-informative columns.
3. Explore attrition patterns across employee and job characteristics.
4. Compare selected variables to examine overlapping relationships.
5. Summarize findings and limitations.

## Key Findings
The notebook reports an overall attrition rate of approximately 16.1%. Higher attrition rates were observed in several groups, including employees working overtime, younger employees, and employees with shorter tenure. These are descriptive associations in this dataset, not evidence of causation.

## Project Status
- [x] Python data quality assessment and exploratory analysis
- [x] Selected multivariate comparisons
- [ ] Power BI dashboard

## Limitations
The analysis is observational and cannot establish why an individual employee left or prove causal relationships. Further statistical analysis would be needed to estimate independent effects.
