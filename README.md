# Airbnb-Price-Analysis-Statistical-Inference-Predictive-Modeling

## Overview

This project analyzes Airbnb listings across major U.S. cities to better understand the factors that influence listing prices. We combine statistical inference and predictive modeling techniques to investigate whether a listing's review-based reputation affects its price after accounting for property characteristics and location.

The project compares frequentist and Bayesian approaches for parameter estimation, uses bootstrap resampling to quantify uncertainty, and evaluates predictive models for estimating Airbnb prices.

## Dataset

The dataset contains Airbnb listings from major U.S. cities, including:

* New York City
* Los Angeles
* San Francisco
* Boston
* Chicago
* Washington, D.C.

Each listing includes information such as:

* Listing price (log-transformed)
* Review score
* Number of reviews
* Bedrooms
* Bathrooms
* Number of guests accommodated
* Room type
* City

The data was collected in 2018, so results reflect historical market conditions rather than the current Airbnb market.

## Research Questions

### Inference

How does review-based reputation affect Airbnb listing prices after controlling for property size and location?

To measure reputation, we define a composite feature:

```
review_strength = review_scores_rating × log(1 + number_of_reviews)
```

This metric combines review quality and review quantity while accounting for diminishing returns from additional reviews.

### Prediction

Can we accurately predict Airbnb listing prices using property characteristics, review metrics, and location information?

## Methods

### Statistical Inference

* Multiple linear regression
* Maximum Likelihood Estimation (MLE)
* Frequentist confidence intervals
* Bootstrap confidence intervals
* Hypothesis testing
* Bayesian estimation with Normal priors
* Posterior predictive analysis

### Prediction

* Linear Regression
* Ridge Regression
* Train/test split evaluation
* 5-fold cross-validation
* RMSE and R² metrics
* Bias–variance analysis

## Key Findings

* Review strength has a statistically significant but extremely small negative association with listing price after controlling for other variables.
* Property characteristics such as bedrooms, bathrooms, room type, and city have much larger effects on pricing than review reputation.
* Frequentist confidence intervals and Bayesian credible intervals produce nearly identical results, indicating stable estimates.
* Linear regression achieves good predictive performance and generalizes well to unseen data.
* Ridge regularization does not meaningfully improve prediction accuracy, suggesting the baseline linear model is already stable and not overfitting.

## Technologies Used

* Python
* pandas
* NumPy
* scikit-learn
* statsmodels
* SciPy
* Matplotlib

## Authors

* Jessica Ni
* Jolie Ng
* Chelsea Yang

## Summary

This project demonstrates how classical statistical inference, Bayesian methods, resampling techniques, and machine learning models can be combined to answer both explanatory and predictive questions. The analysis shows that Airbnb pricing is driven primarily by property characteristics and location, while review-based reputation contributes very little after controlling for those factors.
