# 🌍 The Streaming Gap: Netflix Global Pricing Elasticity

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Data Science](https://img.shields.io/badge/Data_Science-Econometrics-darkred)
![Pricing Strategy](https://img.shields.io/badge/Tech_Economics-Pricing_Strategy-black)

## 📌 The Business Context
As digital platforms expand globally, a critical question arises for revenue management: **Does a tech giant like Netflix adapt its pricing strategy proportionally to the purchasing power of emerging economies, or do they enforce a rigid global price floor?**

This project applies **Microeconomic Theory, Web Scraping, and Econometrics (OLS Regression)** to analyze the price-income elasticity of Netflix's Standard Plan across 172 countries.

## 💡 Key Business Findings

1. **Highly Regressive Pricing (Elasticity = 0.14):** Our Log-Log OLS regression model proves that for every 1% increase in a country's wealth (GDP per capita), Netflix's price only increases by **0.14%**. The strategy is fundamentally inelastic.
2. **The "Affordability Gap":** Users in low-income economies face an economic effort (Affordability Ratio) up to **17 times higher** than users in high-income economies. In markets like Burundi or Mozambique, a basic subscription consumes >5% of the average annual income.
3. **The Global Price Floor & Piracy Incentives:** The data strongly suggests a global price floor of ~$8 USD. Netflix prioritizes covering global marginal and licensing costs over maximizing local market penetration, creating a structural barrier to entry that inadvertently incentivizes digital piracy in developing nations.

## 🛠️ Methodology & Tech Stack
* **Data Extraction:** Automated Web Scraping (`BeautifulSoup`, `requests`) for 2023 pricing data, integrated with World Bank API (`wbgapi`) for PPP-adjusted GDP per capita.
* **Data Engineering:** Standardization, string manipulation, and currency conversion using `Pandas` and `NumPy`.
* **Statistical Modeling:** Ordinary Least Squares (OLS) Regression utilizing `statsmodels` to calculate price-income elasticity.
* **Data Visualization:** Business-oriented Exploratory Data Analysis (EDA) using `Seaborn` and `Matplotlib` (Custom Netflix corporate palette applied).

## 📂 Repository Structure
* `/data`: Raw datasets (World Bank GDP and Scraped Pricing Data).
* `/notebooks`: Contains the core analysis `netflix_pricing_analysis.ipynb`.

---
*Developed by **Luis Martínez Vicente** - Economist & Data Scientist*
*[Connect on LinkedIn -> still to be updated](https://www.linkedin.com/in/luis-mart%C3%ADnez-77a857331/)*
