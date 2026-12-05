# California Housing — Statistical Inference for Linear Regression

## Project Overview

This project explores statistical inference in simple linear regression using the California Housing dataset. The objective is to examine the relationship between median income and median house value while evaluating the statistical significance, precision, and reliability of the estimated regression coefficients.

Using Python and Statsmodels, an Ordinary Least Squares (OLS) regression model is fitted and analyzed through coefficient estimation, standard errors, t-statistics, p-values, confidence intervals, and model predictions.

This project builds upon previous work in linear regression and regression diagnostics by extending the analysis from predictive modeling to statistical inference.

## Technologies Used

- Python
- Pandas
- NumPy
- Statsmodels
- Scikit-learn
- SciPy
- Matplotlib
- Joblib
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## Dataset

The California Housing dataset contains 20,640 observations derived from the 1990 United States Census.

The dataset is loaded from a local compressed archive to support reproducible execution without requiring internet access.

### Selected Variables

| Variable | Description | Role |
|---|---|---|
| `MedInc` | Median household income in units of $10,000 | Independent variable |
| `MedHouseVal` | Median house value in units of $100,000 | Dependent variable |
| `const` | Constant term used to estimate the intercept | Model parameter |

## Project Objectives

- Prepare the dataset for statistical modeling.
- Fit an Ordinary Least Squares regression model.
- Evaluate model performance using R-squared.
- Extract and interpret regression coefficient statistics.
- Calculate a 95% confidence interval for the estimated slope.
- Generate housing value predictions.
- Visualize the relationship between observed values and model predictions.
- Identify limitations affecting statistical inference and predictive performance.

## Methodology

### 1. Data Preparation

A copy of the original dataset is created to preserve data integrity.

Median income is selected as the independent variable, and median house value is selected as the dependent variable.

A constant term is added using Statsmodels to allow the regression model to estimate an intercept.

The resulting design matrix contains 20,640 observations and two columns.

### 2. Ordinary Least Squares Regression

An OLS regression model is fitted by minimizing the sum of squared residuals between observed and predicted housing values.

The fitted regression equation is approximately:

**Predicted Median House Value = 0.450856 + 0.417938 × Median Income**

### 3. Model Evaluation

The coefficient of determination, R-squared, is used to measure the proportion of variation in median house values explained by median income.

The model achieves an R-squared value of **0.4734**, indicating that approximately 47.34% of the observed variation in housing values is explained by median income.

### 4. Statistical Inference

Regression coefficient statistics are extracted directly from the fitted Statsmodels model.

The analysis evaluates the estimated slope, standard error, t-statistic, and p-value to assess the statistical evidence supporting the relationship between median income and housing values.

### 5. Confidence Interval Estimation

A 95% confidence interval is calculated for the median income coefficient to quantify uncertainty surrounding the estimated slope.

### 6. Model Predictions and Visualization

The fitted regression model generates predictions for all 20,640 observations.

A scatterplot with an overlaid regression line is created using Matplotlib to visualize the relationship between median income and median house value.

## Results

| Metric | Result |
|---|---:|
| Number of observations | 20,640 |
| Intercept | 0.450856 |
| Slope | 0.417938 |
| R-squared | 0.4734 |
| Standard error of slope | 0.003068 |
| T-statistic | 136.222508 |
| P-value | Effectively zero |
| 95% confidence interval — lower bound | 0.4119 |
| 95% confidence interval — upper bound | 0.4240 |
| Predictions generated | 20,640 |

The reported p-value of 0.0 results from numerical underflow and should not be interpreted as a mathematically exact zero.

## Interpretation of Findings

### Regression Coefficient

The estimated slope indicates that a $10,000 increase in median household income is associated with an approximately $41,794 increase in predicted median house value.

This represents an estimated statistical association rather than a demonstrated causal relationship.

### Statistical Significance

The large t-statistic and extremely small p-value provide strong evidence against the null hypothesis that the population slope equals zero, under the conventional OLS assumptions.

### Confidence Interval

The 95% confidence interval for the slope is approximately:

**[0.4119, 0.4240]**

In monetary terms, this corresponds to an estimated increase in median house value of approximately $41,190 to $42,400 for each $10,000 increase in median income.

The interval excludes zero, providing additional evidence of a statistically significant positive association under the model assumptions.

### Predictive Performance

Although median income is a statistically significant predictor, the model explains only approximately 47.34% of the observed variation in housing values.

This demonstrates an important distinction between statistical significance and predictive performance.

## Visualization

The regression visualization displays:

- Actual housing values represented by semi-transparent blue scatterplot markers.
- The fitted OLS regression line represented in red.
- A positive relationship between median income and median house value.
- Considerable variation around the fitted regression line.
- A visible concentration of observations near the dataset's $500,000 housing value ceiling.

The visualization provides additional context for interpreting the statistical results and identifying limitations of the fitted model.

## Model Limitations

- The model uses only one independent variable and does not account for other potentially influential housing characteristics.
- The dataset contains capped housing values near $500,000.
- The regression model can generate predictions above the observed housing value ceiling.
- Potential heteroscedasticity may affect the reliability of conventional OLS standard errors and confidence intervals.
- The model uses nonrobust covariance estimates.
- Predictions are generated using the same observations used to fit the model.
- Out-of-sample predictive performance has not been evaluated.
- The historical dataset may not accurately represent contemporary housing market conditions.
- Statistical association does not establish causation.

## Repository Structure

```text
california-housing-regression-inference/
├── CGC6M3.ipynb
├── cal_housing.tgz
└── README.md
```

## Installation and Execution

### Clone the Repository

```bash
git clone https://github.com/OmegaDeanGrey/california-housing-regression-inference.git

cd california-housing-regression-inference
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn scipy statsmodels joblib jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `CGC6M3.ipynb` and execute the notebook cells sequentially.

The dataset archive must remain in the same directory as the notebook.

## Future Improvements

- Extend the analysis to multiple linear regression.
- Compare conventional and heteroscedasticity-robust standard errors.
- Evaluate regression assumptions through additional diagnostic testing.
- Investigate the effects of influential observations.
- Introduce training and testing datasets.
- Evaluate out-of-sample predictive performance.
- Explore nonlinear relationships and alternative regression models.
- Investigate statistical methods appropriate for censored housing values.

## Key Skills Demonstrated

- Statistical inference
- Ordinary Least Squares regression
- Hypothesis testing
- Regression coefficient interpretation
- Standard error estimation
- Confidence interval estimation
- Statistical model evaluation
- Predictive modeling
- Data visualization
- Reproducible data analysis
- Technical documentation

## Conclusion

This project demonstrates how statistical inference extends linear regression beyond prediction by quantifying uncertainty and evaluating the statistical evidence supporting estimated relationships.

The results indicate a statistically significant positive association between median income and median house value. However, the model's moderate explanatory power and potential violations of regression assumptions highlight the importance of combining statistical inference with regression diagnostics and careful model evaluation.

## Author

**Dean Grey**

Software Engineer | AI Engineering Fellow

- GitHub: https://github.com/OmegaDeanGrey
- LinkedIn: https://www.linkedin.com/in/dean-grey-739377220/

Developed as part of the Clarke University AI Engineering Fellowship.