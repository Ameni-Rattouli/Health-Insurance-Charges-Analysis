Health Insurance Charges Analysis

Project Overview

This project focuses on analyzing medical insurance charges paid by insured individuals and identifying the main factors associated with variations in these costs.

Using Python, the project explores the relationship between insurance charges and several individual characteristics, including age, gender, BMI, smoking habits, number of children, and geographical region.

The objective is to better understand which factors are associated with higher medical insurance expenses through data exploration, statistical analysis, data visualization, and feature engineering.

Problem Statement

What are the main factors associated with the amount of medical insurance charges paid by insured individuals?

Medical insurance costs can vary significantly from one individual to another. Understanding these variations can help identify the characteristics associated with higher insurance expenses.

This project investigates the relationships between personal characteristics and medical insurance charges.

Objectives

Explore and understand the insurance dataset.

Analyze the distribution of medical insurance charges.

Identify relationships between individual characteristics and insurance costs.

Examine the impact of smoking habits on medical insurance charges.

Analyze average charges across age groups and geographical regions.

Clean and transform the dataset.

Prepare categorical variables for further analysis.

Export a cleaned and encoded dataset.

Dataset

The project uses the insurance.csv dataset.

It contains information about insured individuals and their medical insurance charges.

Variable

Description

age

Age of the insured individual

sex

Gender

bmi

Body Mass Index

children

Number of children

smoker

Smoking status

region

Geographical region

charges

Medical insurance charges

Target variable: charges

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Google Colab

Project Workflow

1. Data Loading and Understanding

Import the dataset using Pandas.

Display the first five rows.

Examine dataset structure using info().

Generate descriptive statistics using describe().

2. Exploratory Data Analysis (EDA)

Check missing values.

Visualize the distribution of medical insurance charges.

Compare insurance charges between smokers and non-smokers.

Analyze correlations between numerical variables using a heatmap.

3. Data Cleaning

Identify duplicate records.

Remove duplicated rows.

4. Feature Engineering

Three new variables are created:

bmi_category: Classifies individuals into Underweight, Normal, Overweight, and Obese categories.

HighCost: Creates a binary variable indicating whether charges are above the dataset median.

AgeGroup: Groups individuals into Young, Adult, Mature, and Senior categories.

5. Data Encoding

Categorical variables are transformed into numerical variables using Pandas get_dummies() with drop_first=True.

6. Aggregations and Visualization

The project analyzes:

Average insurance charges by smoking status.

Average insurance charges by geographical region.

Average insurance charges by age group.

7. Exporting the Processed Dataset

The cleaned and encoded dataset is exported as:

insurancecleanedd.csv

Key Analyses

The project focuses on understanding:

Whether smokers tend to have higher medical insurance charges.

How insurance costs vary across age groups.

Whether geographical region is associated with differences in average charges.

How BMI and other numerical variables relate to insurance costs.

The results are exploratory and show associations rather than proving causal relationships.

Project Structure

Health-Insurance-Charges-Analysis/
│
├── insurance.csv
├── insurancecleanedd.csv
├── Health_Insurance_Charges_Analysis.ipynb
└── README.md

Conclusion

This project provides an exploratory analysis of medical insurance charges and highlights the relationships between insurance costs and individual characteristics.

Through data cleaning, feature engineering, statistical exploration, and visualization, the dataset is transformed into a structured format suitable for further analysis and future machine learning applications.

Academic Project
