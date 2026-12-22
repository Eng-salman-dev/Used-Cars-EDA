# Exploratory Data Analysis (EDA) on a Used Cars Dataset

**Student Name:** SALMANUL FARIZI A\
**Project Type:** Individual Minor Project (UNLOX)  
**Submission Date:** December 23, 2026  

## Project Overview
This project performs a complete Exploratory Data Analysis (EDA) on a used cars dataset to inspect data quality, clean inconsistencies, calculate descriptive statistics, check for outliers, and visualize key patterns. As specified in the assignment brief, no machine-learning model is built.

## Files in This Repository
* **`Salmanul Farizi A_Used_Cars_EDA_Project.ipynb`** — Complete Jupyter Notebook containing data loading, cleaning, statistical analysis, outlier detection, and visualizations.
* **`Salmanul Farizi A_Used_Cars_EDA_Report.pdf`** — 8-section project report summarizing the methodology, tables, charts, written observations, key findings, limitations, and conclusion.

## Dataset Summary
* **Source File:** uncleaned_used_cars_eda.csv

| STAGE | ROWS | COLUMNS |
|---|---|---|
| Raw data | 123 | 15 |
| After removing duplicates and unused columns | 120 | 13 |
| After outlier removal | 118 | 13 |
| After one-hot encoding | 118 | 33 |

## EDA Workflow
1. **Inspection:** Checked shape, column names, data types, missing values, and duplicates.
2. **Data Cleaning:** Dropped unnecessary columns (`car_id`, `listed_date`), standardized inconsistent category labels (e.g., `toyta` → `toyota`, `hyd → `hyderabad`, `auto` → `automatic`), and converted `km_driven` from text to numeric.
3. **Missing Value Imputation:** Imputed numerical missing values using the median and categorical missing values using the mode.
4. **Visualization & Analysis:** Created univariate, bivariate, and multivariate charts including a count plot, histogram with KDE, bar plot, correlation heatmap, and box plots.
5. ⁠**Outlier Check:** Applied the 1.5 × IQR rule to ⁠ price_inr ⁠ and ⁠ km_driven ⁠ (1 outlier found in each and removed).
6. **Encoding:** Applied one-hot encoding to categorical features and exported the cleaned dataset.

## Key Insights
•⁠  ⁠*Maruti* is the most common brand (35 of 120 cars) and *Hyderabad* is the top city (36).\
•⁠  ⁠*Automatic* cars outnumber manual cars, 73 to 47.\
•⁠  ⁠*Petrol* leads the fuel types (52), followed by *Diesel* (34), *CNG* (17) and *Electric* (17).\
•⁠  ⁠First, second and third-owner cars are equal (40 each).\
•⁠  ⁠No numeric feature has a meaningful linear relationship with price.

## Limitations
•⁠  ⁠The dataset is very small (123 raw rows), so results should not be generalised.\
•⁠  ⁠The original source of the file is not recorded.\
•⁠  ⁠Very regular patterns suggest the data may be artificially generated.\
•⁠  ⁠Median filling adds estimated values to the price column.

## How to Run
1.⁠ ⁠Open the notebook in Google Colab.\
2.⁠ ⁠Select *Run all*.\
3.⁠ ⁠Upload ⁠uncleaned_used_cars_eda.csv⁠ when asked.

*Libraries*: Pandas, NumPy, Matplotlib, Seaborn
