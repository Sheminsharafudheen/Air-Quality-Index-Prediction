# Air Quality Index (AQI) Prediction – India (2024)

## Introduction
Air pollution is a major environmental and public health concern in India. Poor air quality increases the risk of respiratory diseases, cardiovascular problems, and other health complications.

This project predicts the Air Quality Index (AQI) for Indian cities using real-world air quality data from 2024. The objective is to analyze air pollution patterns and accurately estimate AQI levels to assess environmental conditions and potential health risks.

This project demonstrates how machine learning can support air quality monitoring and public health awareness.

---

## Problem Type
- Supervised Learning
- Regression

## Target Variable
- AQI Value

## Algorithms Used
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

---

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## Problem Statement
Air pollution significantly affects public health and environmental sustainability in India. Manual monitoring alone may not provide fast predictive insights for preventive action.

The goal of this project is to build machine learning models that predict AQI values using 2024 air quality data. Accurate predictions can help authorities issue early warnings, plan pollution control measures, and allow citizens to take necessary health precautions.

---

## Dataset Description
Dataset: India Air Quality Index (2024) – Kaggle

The dataset contains real-world air quality information collected from multiple monitoring stations across Indian cities in 2024.

### Key Columns:
- Min – Minimum recorded AQI value  
- Max – Maximum recorded AQI value  
- Avg – Average AQI value  
- Value – Current AQI value (Target variable)  
- Latitude – Geographical latitude of monitoring station  
- Longitude – Geographical longitude of monitoring station  
- Predominant_Parameter – Major pollutant influencing AQI  

This dataset reflects real pollution conditions and is suitable for regression-based machine learning models.

---

## Project Workflow
1. Data Collection
2. Data Cleaning and Preprocessing
   - Handling missing values
   - Feature selection
3. Exploratory Data Analysis (EDA)
4. Model Training
   - Linear Regression
   - Decision Tree
   - Random Forest
5. Model Evaluation
   - MAE
   - MSE
   - RMSE
   - R² Score
6. Result Comparison and Interpretation

---

## Impact
- Uses latest 2024 real-world air quality data, ensuring relevance.
- Supports public health awareness by identifying harmful pollution levels.
- Helps government agencies and policymakers plan pollution control measures.
- Demonstrates practical machine learning application in environmental monitoring.

---

## Conclusion
The machine learning models successfully predict AQI values based on environmental parameters. Among the tested models, ensemble methods like Random Forest typically provide better accuracy for complex environmental datasets.

This project highlights how data science can contribute to environmental sustainability and public health decision-making.
