# Pakistan Macroeconomic and Econometric Analysis (2000–2025)

An independent economic research project examining Pakistan's
macroeconomic performance using World Bank data, Python and
applied econometric methods.

**Author:** Ziaullah Khan

## Project Resources

- [Interactive Dashboard](https://ziaanalytics.github.io/economic-indicators-analysis/)
- [Executive Research Report](reports/Pakistan_Macroeconomic_Executive_Report.pdf)
- [Analysis Notebook](notebooks/Pakistan_Economic_Analysis.ipynb)
- [Economic Dataset](Data/pakistan_economic_data.csv)

## Project Overview

- 26 annual observations covering 2000–2025
- 104 validated economic indicator observations
- 7 successful data integrity checks
- 3 principal econometric models
- 25 leave-one-year-out sensitivity estimations

## Methodology

- World Bank API data extraction
- Data cleaning and validation
- Exploratory and descriptive analysis
- Pearson and Spearman correlation
- Ordinary Least Squares regression
- Augmented Dickey-Fuller stationarity tests
- Residual diagnostic testing
- HAC-robust statistical inference
- Dynamic inflation modelling
- Robustness and sensitivity analysis

## Macroeconomic Overview

![Macroeconomic Overview](visualizations/macroeconomic_overview.png)

## Econometric Results

| Model | Observations | R² | HAC Model P-value |
|---|---:|---:|---:|
| Okun's Law | 25 | 0.0616 | 0.0628 |
| Phillips Curve | 26 | 0.0573 | 0.3566 |
| Dynamic Inflation Model | 25 | 0.3205 | 0.0486 |

## Key Findings

- GDP growth has a negative but statistically insignificant
  association with unemployment changes at the 5% level.

- The traditional inverse Phillips Curve relationship
  is not supported by the estimated specification.

- Lagged inflation has a positive estimated coefficient of
  0.5565 and a HAC p-value of 0.0150.

- Inflation persistence remains statistically significant
  across three tested HAC lag lengths.

- The AR(1) specification is preferred by AIC and BIC
  over the expanded dynamic inflation model.

## Dynamic Inflation Model

![Dynamic Inflation Model](visualizations/dynamic_inflation_model.png)

## Robustness Analysis

![Robustness Analysis](visualizations/dynamic_model_robustness.png)

## Repository Structure

    Data/            Economic datasets
    notebooks/       Documented econometric notebook
    results/         Statistical and regression outputs
    visualizations/  Economic and econometric charts
    docs/            Interactive dashboard
    reports/         Executive research report

## Reproducing the Analysis

Install the required Python packages:

    pip install -r requirements.txt

Open notebooks/Pakistan_Economic_Analysis.ipynb
in Jupyter or Google Colab.

The notebook uses a fixed published dataset by default
and does not require personal Google Drive access.

An optional World Bank API refresh is available.
Historical revisions may change the estimated results.

## Limitations

The analysis uses a small annual sample.
Potential structural breaks, omitted variables,
residual non-normality and influential observations
limit the strength of econometric conclusions.

Results are exploratory and do not establish
causality or validated out-of-sample forecast accuracy.

## Data Source

World Bank - World Development Indicators

https://data.worldbank.org/country/pakistan

## Author

Ziaullah Khan

Economics | Financial Analytics | Applied Econometrics

- [GitHub](https://github.com/ziaanalytics)
- [LinkedIn](https://www.linkedin.com/in/zia-developer/)
