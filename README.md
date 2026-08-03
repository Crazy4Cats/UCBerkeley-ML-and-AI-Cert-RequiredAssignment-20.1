# GDP and Income Inequality Exploration
**Student:** _Claudia Jardon_

## Overview
This capstone project explores the complex interaction between income inequality (measured by the Gini coefficient) and GDP per capita, and how these factors collectively predict quality of living outcomes such as life expectancy, education index, and the Human Development Index (HDI). The primary objective is to move beyond aggregate economic output and identify clusters of countries where high GDP growth fails to translate into improved living standards due to severe wealth inequality.

## Data Sources
The analysis integrates data from three primary global databases:
* **Gini Coefficient:** World Bank Poverty and Inequality Platform (1963-2024). Measures the extent to which the distribution of income among individuals deviates from perfect equality.
* **GDP Per Capita, PPP (Current International $):** World Bank / International Comparison Program (1990-2024). Provides gross domestic product per person adjusted for purchasing power parity.
* **Human Development Index (HDI):** UNDP Human Development Reports. A composite index measuring achievements in health, knowledge, and standard of living.

## Methodology
The analysis leverages robust data preprocessing pipeline design and statistical modeling to handle economic datasets:
* **Data Preprocessing Pipelines:** Systematic handling of sparse and irregular Gini data, utilizing appropriate interpolation or aggregation strategies while preserving original target variable distribution.
* **Multiple Linear Regression:** Modeling quality-of-living indicators as a function of the Gini coefficient, GDP per capita, and their interaction.
* **Regularization Techniques:** Applying strict regularization (such as Ridge or Lasso) to manage severe multicollinearity between economic factors (e.g., GDP and education indices).
* **Unsupervised Clustering (K-Means):** Grouping countries based on inequality, economic output, and quality-of-life metrics to reveal structural development archetypes simultaneously.

## Findings
* **Regression Analysis & Penalty Effects:** After applying regularization to account for multicollinearity, the multiple linear regression models demonstrate that while GDP per capita strongly predicts the Human Development Index (HDI), the interaction term with the Gini coefficient exerts a statistically significant negative penalty. This confirms that severe inequality dampens the quality-of-living benefits typically associated with economic growth.
* **K-Means Clustering Archetypes:** The unsupervised clustering successfully grouped nations into distinct developmental profiles. A prominent "Growth-Decoupled" cluster emerged, containing countries that exhibit high economic output but stagnant education and life expectancy metrics. These nations consistently feature Gini coefficients above the global median.

## Methodological Challenges
* **Data Sparsity:** Gini coefficients are derived from infrequent household surveys, creating "ragged" time series that complicate predictive modeling.
* **Multicollinearity:** High correlation between GDP per capita and HDI subcomponents requires robust regularization to isolate the impacts of inequality.
* **Lagged Effects:** Economic growth translates to human development on a multi-year lag, necessitating the introduction of lagged independent variables into the models.
* **Data Reliability & Omitted Variables:** Methodological variations in surveys across countries and the presence of unmeasured institutional factors mean models must be interpreted as associative rather than strictly causal.