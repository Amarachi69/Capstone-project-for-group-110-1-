# Climate-Sensitive Mortality Prediction

## Project Overview
This project applies machine learning techniques to predict whether a recorded death is climate-sensitive using demographic, geographical, and weather-related variables.

The aim is to explore patterns in the data and develop a classification model that can support the identification of deaths potentially associated with climate-sensitive conditions.

## Project Objectives
- Explore and understand the dataset.
- Perform data cleaning and preprocessing.
- Conduct exploratory data analysis (EDA).
- Identify important predictive features.
- Train and compare multiple machine learning classification models.
- Evaluate model performance and identify a suitable model.

## Dataset Description
The dataset contains demographic, geographical, and meteorological information.

Key features include:
- Age and gender
- Geographical zone and location
- Average, maximum, and minimum temperature
- Precipitation
- Latitude and longitude

**Target variable:** `is_climate_sensitive`

- `0` – Not classified as climate-sensitive
- `1` – Classified as climate-sensitive

## Methodology
The project followed these stages:

1. Data inspection and understanding
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Feature preparation
5. Training and evaluation of machine learning models
6. Model comparison and selection
7. Feature importance analysis

## Models Evaluated
- Decision Tree
- Random Forest
- K-Nearest Neighbours (KNN)
- Gradient Boosting
- Logistic Regression

## Model Performance
The optimised Gradient Boosting model achieved:

- Accuracy: 74.29%
- Macro F1-score: 70.17%

Age was identified as the most influential feature in the model's feature importance analysis.

## Conclusion
The project demonstrates how machine learning can be applied to investigate patterns associated with climate-sensitive mortality. Gradient Boosting provided the strongest overall performance among the evaluated models.

The findings should be interpreted cautiously because the scientific definition and source of the target variable were not independently verified.

## Limitations
- The target variable's underlying scientific definition was not available for independent verification.
- The dataset may not capture all factors associated with mortality.
- Model performance may be improved through additional data and further validation.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Files
The Jupyter Notebook contains the data analysis, preprocessing, model development, evaluation, and conclusions.

## Author
Machine Learning Capstone Project
