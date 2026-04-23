# Boston House Price Prediction

## Overview
This project predicts housing prices in Boston, based on several factors such as pollution Level, Distance from home to work, Crime Rate, Number of rooms in the house and many other factors.

## Tech
Python, Pandas, NumPy, Scikit-learn, Matplotlib, seaborn.

## Workflow
- Exploratory Data Analysis
- Building a LinearRegression model
- Testing that model
- Checking for mean and skewness of residuals
- Transforming the 'Price' Attribute to log scale
- Building a LinearRegression Model on log scale
- Comparing both models, by comparing the mean and skewness of thr residuals of both models.
- 

## Results
# With Normal Mode:
  -Mean of Residuals: 1.31907686094078e-15
  
  -Skewness of Residuls: 1.4540184980077646
  
  -R2 Score of the model: 0.67
# After log tranformation:
  -Mean of residuals:  0.006059057893319117
 
  -Skewness of residuals: 0.10428707485627894
 
  -R2 Score of the model: 0.77
  

## Author
Ashfaak Aalam
