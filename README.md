# Profit Optimization by Country using Predictive Modeling and Price Elasticity

**Profit optimization project** combining predictive modeling and price elasticity analysis to maximize country-level gains. Achieved **+6.76% profit increase** and **R² up to 0.96** using polynomial regressions with advanced feature selection.

---

## Table of Contents
1. [Project Objective](#project-objective)  
2. [Dataset Description](#dataset-description)  
3. [Data Preparation](#data-preparation)  
4. [Exploratory Data Analysis](#exploratory-data-analysis)  
5. [Modeling Approach](#modeling-approach)  
6. [Price Elasticity Optimization](#price-elasticity-optimization)  
7. [Results](#results)  
8. [Conclusions and Future Work](#conclusions-and-future-work)  
9. [Technologies Used](#technologies-used)

---

## Project Objective
The goal of this project is to **maximize the profit obtained in each country** by:
- Studying key variables that impact profitability.
- Building predictive models to quantify variable relationships.
- Optimizing product prices based on demand-price elasticity.

---

## Dataset Description
- **Size:** 700 rows × 16 features (14 categorical, 2 numerical).
- **Scope:** Sales, costs, and profits in five different countries.
- **Features:** Product sold, production cost, applied discounts, obtained profit, among others.

---

## Data Preparation
- Cleaned and standardized column names (lowercase, no spaces).
- Removed special characters (e.g., `$`, `-`) and formatted dates to `datetime`.
- Renamed product codes to descriptive product names based on cost and price context.
- One-Hot Encoding applied to categorical features.
- Final dataset: 700 rows × 43 columns (32 boolean, 2 integer, 8 float, 1 date).

---

## Exploratory Data Analysis
Key findings:
- **Total sales by country:** US and Canada show more variability and higher total sales, Mexico shows lower values.
- **Profit vs. sales:** Strong positive correlation; US and Canada have higher profit peaks.
- **Products:** Keyboards and cameras are most profitable; bracelets are most popular in sales volume.

---

## Modeling Approach
Two modeling strategies were compared:
1. **Correlation-based feature selection:** Variables with correlation > 0.5 per country.
2. **Recursive Feature Elimination (RFECV):** Selecting the most relevant predictors.

**Regression models tested:**
- Linear Regression
- Polynomial Regression (degree 1–3)
- Ridge, Lasso, ElasticNet

ElasticNet was added to address low R² scores in some models.

**Output:** Country-specific profit functions derived from model coefficients, enabling “what-if” simulations for variable changes.

---

## Price Elasticity Optimization
A separate study focused on **maximizing profit via price-demand elasticity**:
- Modeled demand as a nonlinear function of elasticity, initial price, and simulated price.
- Searched for the optimal price within 50–100% of the initial price.
- Achieved a **+6.76% profit increase** and **R² = 0.72**.

---

## Results
- Polynomial regressions with RFECV achieved the highest accuracy (**avg. R² = 0.96**).
- Price elasticity analysis significantly improved pricing strategies.
- Developed simulation functions to predict profit changes for different scenarios.

---

## Conclusions and Future Work
- Polynomial regressions + RFECV outperform correlation-based selection.
- Price-demand elasticity optimization provides tangible profit improvements.
- Future work: Investigate new variables affecting profit and refine price optimization.

---

## Technologies Used
- **Languages:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  
- **Techniques:** EDA, Feature Engineering, Regression Modeling, RFECV, ElasticNet, Price Elasticity Modeling
