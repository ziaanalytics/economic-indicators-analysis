# Pakistan Macroeconomic and Econometric Analysis (2000–2025)

An empirical analysis of Pakistan's economic growth, inflation and unemployment using Python, World Bank data and applied econometric techniques.

## Project Objectives

- Examine Pakistan's macroeconomic performance.
- Investigate relationships between key economic indicators.
- Empirically test Okun's Law and the traditional Phillips Curve.
- Examine inflation persistence using dynamic regression.
- Evaluate stationarity and regression assumptions.

## Data Source

World Bank World Development Indicators (WDI), retrieved through the World Bank API.

- GDP growth
- Consumer price inflation
- Unemployment
- GDP per capita (current US dollars)

Study period: 2000–2025.

## Tools and Technologies

Python | Pandas | NumPy | Matplotlib | Seaborn | Statsmodels | SciPy | Google Colab

## Methodology

- API-based data extraction
- Data cleaning and validation
- Exploratory data analysis
- Descriptive statistics
- Correlation analysis
- Ordinary Least Squares regression
- Breusch-Pagan diagnostic testing
- HAC-robust standard errors
- Augmented Dickey-Fuller stationarity testing
- First differencing and logarithmic transformations
- Dynamic inflation modeling

## Key Findings

| Model | R² | HAC model p-value |
|---|---:|---:|
| Okun's Law | 0.0616 | 0.0531 |
| Phillips Curve | 0.0573 | 0.3376 |
| Dynamic inflation model | 0.3205 | 0.0486 |

- GDP growth exhibited a negative but statistically insignificant relationship with unemployment changes at the 5% level.
- The traditional Phillips Curve was not supported by the estimated relationship.
- Lagged inflation was statistically significant (p = 0.015), suggesting inflation persistence.
- The dynamic inflation model explained approximately 32.1% of in-sample inflation variation.

## Visualizations

### GDP Growth

![GDP Growth](visualizations/GDP_Growth.png)

### Okun's Law

![Okun's Law](visualizations/okuns_law.png)

### Phillips Curve

![Phillips Curve](visualizations/phillips_curve.png)

### Actual vs Fitted Inflation

![Dynamic Inflation Model](visualizations/dynamic_inflation_model.png)

## Reproduce the Analysis

1. Clone this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open the Jupyter notebook in Google Colab or Jupyter.
4. Execute the notebook cells sequentially.

## Limitations

The analysis uses a small annual sample and simplified econometric specifications. Results may be sensitive to structural breaks, omitted variables and lag selection. The models are exploratory and do not establish causality or validated forecasting accuracy.

## Author

**Ziaullah Khan**

BS Economics | Economic Research | Data Analytics | Applied Econometrics

GitHub: GitHub: https://github.com/ziaanalytics

LinkedIn: https://www.linkedin.com/in/zia-developer/

## Data Reference

World Bank, World Development Indicators.

https://data.worldbank.org/country/pakistan
