# Titanic Dataset Analysis — Findings Report

## Executive summary
This project explores survival patterns among 891 passenger records in the supplied Titanic dataset. The overall survival rate is **38.4%**. The strongest descriptive differences in this analysis appear across sex and passenger class. These are associations in the available dataset and should not be interpreted as proof of causation.

## Dataset overview
- Rows: 891
- Columns: 12
- Duplicate rows: 0
- Target: `Survived` (0 = did not survive, 1 = survived)

## Data quality
Missing values in the raw dataset:
|          |   Missing values |
|:---------|-----------------:|
| Age      |              177 |
| Cabin    |              687 |
| Embarked |                2 |

Cleaning decisions:
- Missing `Age`: filled with the median (28).
- Missing `Embarked`: filled with the mode (S).
- Missing `Cabin`: labelled `Unknown`, because the cabin was not recorded.
- Added `FamilySize`, `IsAlone`, and `Title` derived columns.
- The raw dataset was preserved separately.

## Findings

### Overall survival
The overall survival rate was **38.4%** (342 survivors out of 891 records).

### Survival by sex
| Sex    |   Passengers | Survival rate   |
|:-------|-------------:|:----------------|
| female |          314 | 74.2%           |
| male   |          577 | 18.9%           |

Female passengers in this dataset had a higher observed survival rate than male passengers. This is a descriptive comparison, not a causal conclusion.

### Survival by passenger class
|   Pclass |   Passengers | Survival rate   |
|---------:|-------------:|:----------------|
|        1 |          216 | 63.0%           |
|        2 |          184 | 47.3%           |
|        3 |          491 | 24.2%           |

Observed survival rates were highest in first class and lowest in third class. Passenger class may be associated with other factors not tested here.

### Survival by age group
| AgeGroup            |   Passengers with recorded age | Survival rate   |
|:--------------------|-------------------------------:|:----------------|
| Child (0–12)        |                             69 | 58.0%           |
| Teen (13–18)        |                             70 | 42.9%           |
| Adult (19–35)       |                            358 | 38.3%           |
| Middle-aged (36–60) |                            195 | 40.0%           |
| Senior (60+)        |                             22 | 22.7%           |

Age-group analysis excludes passengers whose age was missing in the raw dataset.

### Survival by embarkation port
| Embarked   |   Passengers | Survival rate   |
|:-----------|-------------:|:----------------|
| C          |          168 | 55.4%           |
| Q          |           77 | 39.0%           |
| S          |          644 | 33.7%           |

Embarkation-port comparisons are descriptive and should be interpreted cautiously because the group sizes differ.

## Recommendations for further analysis
1. Compare sex and passenger class together to understand how the patterns overlap.
2. Examine family size and title groups, checking group sizes before drawing conclusions.
3. Add confidence intervals or appropriate statistical tests if making inferential claims.
4. Consider a separate dashboard project for interactive exploration.

## Limitations
- The dataset contains missing information, especially for cabin and age.
- Median/mode imputation is a practical cleaning choice but changes the distribution and does not recover the true missing values.
- The dataset is historical and may not represent other populations or situations.
- This project is exploratory; it does not establish causation or build a validated predictive model.

## Files
- `data/raw/titanic.csv`: original supplied dataset
- `data/processed/titanic_cleaned.csv`: cleaned dataset with derived features
- `notebooks/titanic_analysis.ipynb`: reproducible analysis notebook
- `images/`: exported charts
