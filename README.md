📌 Project Overview

This project analyzes and predicts GDP growth trends of G20 countries using historical macroeconomic indicators.
The goal is to understand economic patterns across countries and build a machine learning model to estimate GDP growth based on key factors such as inflation, unemployment, trade, and population.

This project follows a complete real-world ML workflow:
EDA → Data Preparation → Model Training → Evaluation → Visualization → Interpretation.

🧠 Problem Statement

Can we predict the GDP growth rate (%) of G20 countries using historical economic indicators?

This is a regression problem since GDP growth is a continuous numeric value.

🌍 Dataset Description

The dataset contains yearly economic data for G20 countries.

🔹 Features

country – Country name

year – Year of observation

gdp – Gross Domestic Product (USD)

inflation_rate – Inflation rate (%)

unemployment_rate – Unemployment rate (%)

exports_percent_gdp – Exports as % of GDP

imports_percent_gdp – Imports as % of GDP

population – Total population

🎯 Target Variable

gdp_growth – GDP growth rate (%)

🔍 Exploratory Data Analysis (EDA)

EDA was performed to:

Understand data distribution and structure

Identify missing values and inconsistencies

Analyze GDP growth trends across countries

Study correlations between GDP growth and economic indicators

Key EDA steps:

Summary statistics and data inspection

Country-wise and year-wise GDP growth analysis

Correlation heatmaps and trend plots

🧹 Data Preparation

Handled missing values

Selected relevant features

Encoded categorical variables (country)

Split data into training and testing sets

🤖 Model Building

Since the target variable is numeric, regression models were used.

Models Implemented:

Linear Regression (baseline)

Decision Tree Regressor

📉 Model Evaluation

The model was evaluated using Mean Absolute Error (MAE).

Why MAE?

It measures average prediction error

Easy to interpret in percentage terms

Suitable for regression problems

MAE tells us how much the predicted GDP growth deviates from the actual value on average.

📊 Visualization

The project includes:

GDP growth trends across G20 countries

Actual vs Predicted GDP growth plots

Error (residual) visualization

Feature importance analysis (Decision Tree)

📌 Results & Interpretation

GDP growth patterns vary significantly across developed and emerging economies

Inflation and unemployment show noticeable impact on GDP growth

Decision Tree captured non-linear relationships better than linear models

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib / Seaborn

Scikit-learn
