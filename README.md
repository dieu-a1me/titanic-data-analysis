# Titanic Dataset Analysis

A portfolio project exploring passenger survival patterns using Python, pandas and Matplotlib.

## Objective
Perform data quality checks, clean missing values, engineer useful features, and explore survival patterns by sex, passenger class, age group, family size and embarkation port.

## Dataset
The project uses the Titanic CSV supplied for this analysis (891 rows, 12 columns). The raw copy is preserved in `data/raw/`.

## Key preliminary findings
- Overall survival rate: see the findings report.
- Survival rates differ across sex and passenger class in this dataset.
- Missing values are present in Age, Cabin and Embarked.
- The analysis is descriptive and does not establish causation.

## Repository structure
```text
titanic-data-analysis/
├── data/
│   ├── raw/titanic.csv
│   └── processed/titanic_cleaned.csv
├── notebooks/titanic_analysis.ipynb
├── images/
├── reports/findings.md
├── requirements.txt
└── README.md
```

## How to run
1. Clone or download this repository.
2. Install Python 3.10+.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `notebooks/titanic_analysis.ipynb` and run cells from top to bottom.

## Tools
- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Data cleaning
- Fill missing Age values with the median.
- Fill missing Embarked values with the mode.
- Label missing Cabin values as `Unknown`.
- Add FamilySize, IsAlone and Title features.
- Preserve the original data in `data/raw/`.

## Limitations
This is an exploratory analysis of a historical dataset. Group differences are associations, not proof of causation. Missing data and unequal group sizes should be considered when interpreting results.

## Author
Dieu Aime — Data Analysis portfolio project.
