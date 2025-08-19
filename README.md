# Diabetes-Dataset-Analysis
Overview
This Jupyter Notebook contains an analysis of a diabetes dataset. The dataset includes various health metrics related to diabetes, such as glucose levels, blood pressure, skin thickness, insulin levels, BMI, diabetes pedigree function, age, and outcome (whether the patient has diabetes).

Dataset Description
The dataset contains 768 entries with the following columns:

Pregnancies: Number of times pregnant

Glucose: Plasma glucose concentration

BloodPressure: Diastolic blood pressure (mm Hg)

SkinThickness: Triceps skin fold thickness (mm)

Insulin: 2-Hour serum insulin (mu U/ml)

BMI: Body mass index (weight in kg/(height in m)^2)

DiabetesPedigreeFunction: Diabetes pedigree function

Age: Age in years

Outcome: Class variable (0 if no diabetes, 1 if diabetes)

Analysis Steps
Data Loading: The dataset is loaded using pandas.

Data Exploration: Basic exploration of the dataset, including checking columns, data types, and missing values.

Data Cleaning: Handling missing values by replacing zeros with NaN and then filling them with the median values.

Visualization:

Count plot of diabetes outcomes.

Histogram of age distribution.

Further Analysis: Additional steps can be added to explore relationships between variables, feature engineering, and predictive modeling.

Requirements
Python 3.x

Libraries: pandas, numpy, seaborn, matplotlib
