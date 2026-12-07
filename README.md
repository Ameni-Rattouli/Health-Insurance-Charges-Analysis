# Health Insurance Charges Analysis

## Project Overview

This project aims to analyze medical insurance charges paid by insured individuals and identify the main factors associated with variations in these costs.

Using Python, the analysis explores the relationships between insurance charges and several individual characteristics, including age, gender, BMI, smoking habits, number of children, and geographical region.

## Problem Statement

**What are the main factors associated with the amount of medical insurance charges paid by insured individuals?**

Understanding these factors helps explore why medical insurance costs vary from one individual to another.

## Objectives

- Explore and understand the insurance dataset.
- Analyze the distribution of medical insurance charges.
- Study the relationship between smoking habits and insurance costs.
- Examine the impact of age, BMI, gender, number of children, and region.
- Clean and transform the dataset.
- Perform feature engineering and categorical encoding.
- Prepare a processed dataset for further analysis.

## Dataset

The project uses the `insurance.csv` dataset.

| Feature | Description |
|---|---|
| age | Age of the insured individual |
| sex | Gender |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status |
| region | Geographical region |
| charges | Medical insurance charges |

**Target variable:** `charges`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Workflow

### 1. Data Loading and Understanding
- Load the dataset using Pandas.
- Display the first five records.
- Explore dataset information and descriptive statistics.

### 2. Exploratory Data Analysis (EDA)
- Check missing values.
- Visualize the distribution of insurance charges.
- Compare charges between smokers and non-smokers.
- Analyze correlations between numerical variables.

### 3. Data Cleaning
- Identify duplicate records.
- Remove duplicated rows.

### 4. Feature Engineering

Create three new features:

- `bmi_category`: Categorizes BMI into Underweight, Normal, Overweight, and Obese.
- `HighCost`: Identifies individuals whose charges are above the median.
- `AgeGroup`: Groups individuals into Young, Adult, Mature, and Senior categories.

### 5. Data Encoding
- Apply One-Hot Encoding using `pd.get_dummies()`.
- Convert categorical variables into numerical features.

### 6. Aggregations and Visualizations
- Calculate average charges by smoking status.
- Calculate average charges by geographical region.
- Analyze average charges across age groups.
- Visualize the results using charts.

### 7. Export Processed Data
Export the cleaned and encoded dataset as:

`insurancecleanedd.csv`

## Key Questions Explored

- Do smokers have higher average medical insurance charges?
- How do insurance charges vary with age?
- Is BMI associated with medical insurance costs?
- Do average charges differ between geographical regions?
- What relationships can be observed between individual characteristics and insurance expenses?

## Project Structure

```text
Health-Insurance-Charges-Analysis/
│
├── insurance.csv
├── insurancecleanedd.csv
├── Health_Insurance_Charges_Analysis.ipynb
└── README.md
```

## Conclusion

This project provides an exploratory analysis of medical insurance charges and investigates the characteristics associated with higher insurance costs.

The analysis highlights the importance of exploring factors such as smoking habits, age, and BMI when studying variations in medical insurance expenses.

The processed dataset can also serve as a starting point for future statistical analysis and machine learning projects.

**Note:** This project focuses on exploratory data analysis and feature engineering. It does not include a predictive machine learning model.

## Academic Project

Developed as part of academic work in Data Science and Software Development.
