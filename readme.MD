# House Prices – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on performing **Exploratory Data Analysis (EDA)** on the *House Prices –  Regression Techniques* dataset from Kaggle.  

The objective is to understand the structure of the data, analyze key factors influencing house prices, and identify patterns, distributions, and potential outliers through visual and statistical analysis.

The project does **not** include predictive modeling. 

It emphasizes data understanding, data quality assessment, and analytical reasoning

---

## Dataset
- Source: Kaggle – *House Prices: Advanced Regression Techniques*
- Target variable: `SalePrice`
- The dataset contains both numerical and categorical features describing residential properties in Ames, Iowa, United States.

---

## EDA Questions
The analysis aims to answer the following questions:

1. How is the target variable (`SalePrice`) distributed?
2. Is there a relationship between house size (`GrLivArea`) and sale price?
3. How does overall house quality (`OverallQual`) affect sale price?
4. Are there any noticeable outliers that could influence the analysis?

---

## Key Findings
- The distribution of `SalePrice` is right-skewed, with most houses concentrated in the mid-price range and a small number of high-priced properties.

- There is a strong positive relationship between `GrLivArea` and `SalePrice`. However, a few unusually large houses with relatively low prices appear as outliers.

- `OverallQual` shows a strong and consistent effect on `SalePrice`. Higher quality ratings are associated with significantly higher house prices.

- Visual inspection reveals outliers that may affect statistical analysis and should be considered carefully in further steps.

---

## Visualizations
The following visualizations were used in the analysis:

- Distribution of `SalePrice` (Histogram)
- `GrLivArea` vs `SalePrice` (Scatter Plot)
- `SalePrice` by `OverallQual` (Boxplot)

All generated figures are stored in the `figures/` directory.