Energy Consumption Analysis and Prediction

Aim
Investigate how weather and temporal factors influence energy consumption using machine learning models.

Project Overview
This project analyzes energy consumption in relation to meteorological and temporal variables.  
It applies exploratory data analysis (EDA) and predictive modeling using:
- Linear Regression
- Ridge Regression
- Random Forest

Feature engineering includes extracting temporal features from the datetime column (hour, day, month, weekend, etc.).  
Random Forest was identified as the best performing model, with high predictive accuracy and insights into feature importance.

Features
- Temporal: hour, day, month, weekend
- Weather: temperature, precipitation, humidity, solar irradiance
- Categorical: holidays

Results
- Random Forest outperformed linear models (lower RMSE, higher R²)
- Temporal features were the most important predictors of energy consumption
- Weather features had moderate to weak influence
- Plots and model evaluation results are generated in the script

How to Run
1. Place the dataset locally on your computer.
2. Update the file path in `Analysis.py` to point to your dataset.
3. Run the script:
