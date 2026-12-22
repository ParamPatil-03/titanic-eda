# Titanic Exploratory Data Analysis

A beginner machine learning task: exploring the Titanic passenger dataset with Python.

## What it does
- Loads the dataset with pandas
- Shows its shape, column types, missing values and basic statistics
- Plots four charts with seaborn and matplotlib

## Dataset
[Titanic CSV](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv): 891 rows and 12 columns.

## Charts
1. Histogram of passenger ages
2. Survival rate by sex
3. Fare by passenger class (outliers hidden)
4. Correlation heatmap

## Key findings
- About 74% of women survived, compared with 19% of men.
- First class passengers paid much higher fares.
- Passenger class and fare are related to survival.
- Cabin and Age have many missing values.

## How to run
Open `titanic_eda.ipynb` in Google Colab and select **Runtime → Run all**.
## Task 2: Preprocessing
Notebook: `titanic_preprocessing.ipynb`
- Handles missing values, encodes text columns and scales numbers
- Splits the data 80/20 into training and test sets
- Selects five key features: Sex, Pclass, Age, Fare and FamilySize

## Tools
Python, pandas, matplotlib, seaborn, Google Colab

## Author
[Param Patil](https://github.com/ParamPatil-03)
