# Titanic Dataset – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The objective is to discover patterns, trends, relationships, and anomalies in passenger data and understand the factors associated with survival.

## Objectives
- Explore and understand the Titanic dataset.
- Identify and handle missing values.
- Perform statistical analysis.
- Analyze passenger survival patterns.
- Identify relationships between numerical and categorical variables.
- Detect outliers using visualizations.
- Extract meaningful insights from the data.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Dataset Information

The dataset contains 891 passenger records and 12 columns.

| Column | Description |
|---|---|
| PassengerId | Unique passenger ID |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger class |
| Name | Passenger name |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Siblings/spouses aboard |
| Parch | Parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation |

## Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Inspection:** Used `head()`, `info()`, `shape`, and `describe()`.
3. **Missing Value Analysis:** Identified missing values and calculated percentages.
4. **Data Cleaning:** Filled missing Age values using median, Embarked values using mode, and removed the Cabin column.
5. **Statistical Analysis:** Used descriptive statistics and `value_counts()`.
6. **Data Visualization:** Created different charts to understand data patterns.
7. **Correlation Analysis:** Examined relationships between numerical variables.
8. **Insight Extraction:** Analyzed survival patterns based on gender, passenger class, age, and family size.

## Visualizations
- Count Plots – Passenger survival distribution.
- Histograms – Age and fare distributions.
- Boxplots – Outlier detection.
- Scatterplots – Relationship between age and fare.
- Pairplots – Relationships between numerical variables.
- Heatmaps – Correlation analysis.
- Bar Plots – Survival rates by gender and passenger class.

## Key Findings

- Total passengers: 891.
- Passengers who survived: 342.
- Passengers who did not survive: 549.
- Overall survival rate: 38.38%.
- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a higher survival rate than third-class passengers.
- Fare distribution contains several high-value outliers.
- Survival patterns differ across passenger classes and family sizes.

## Project Structure

```text
Titanic-Dataset-Exploratory-Data-Analysis-EDA/
│
├── train.csv
├── Untitled19.ipynb
├── Titanic_EDA_Report.pdf
└── README.md
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/nishith123640/Titanic-Dataset-Exploratory-Data-Analysis-EDA-.git
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the Jupyter Notebook or upload it to Google Colab.

4. Upload `train
