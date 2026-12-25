
# Bike Rental Prediction using Machine Learning

## Project Overview

This project focuses on analyzing bike rental data and
predicting daily bike rental counts based on environmental
and seasonal settings.

## Problem Statement

1. Perform complete Exploratory Data Analysis (EDA).
2. Predict daily bike rental counts.
3. Compare multiple machine learning regression models.
4. Identify the best-performing model.

## Dataset Description

The Bike Sharing Dataset contains daily and hourly bike
rental information collected during 2011 and 2012.

The daily dataset contains 731 records.

Important features include:

- Season
- Year
- Month
- Holiday
- Weekday
- Working Day
- Weather Situation
- Temperature
- Feeling Temperature
- Humidity
- Windspeed
- Casual Users
- Registered Users
- Total Bike Rentals

Target Variable: cnt

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Algorithms

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. AdaBoost Regressor

## Project Workflow

1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Engineering
6. Train-Test Splitting
7. Model Building
8. Model Evaluation
9. Hyperparameter Tuning
10. Final Prediction

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R2 Score

## Project Structure

Bike_Rental_Prediction/
|
|-- Bike_Rental_Prediction.ipynb
|-- README.md
|-- requirements.txt
|-- .gitignore
|-- dataset/
|   |-- day.csv
|   |-- hour.csv
|-- bike_rental_model.pkl

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   pip install -r requirements.txt

3. Download the Bike Sharing Dataset if it is not included.
4. Place day.csv in the dataset folder.
5. Open Jupyter Notebook.
6. Run Bike_Rental_Prediction.ipynb.

## Dataset Source

Bike Sharing Dataset:
https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1018-BikeRental.zip

Original research publication:

Fanaee-T, Hadi, and Gama, Joao.
Event labeling combining ensemble detectors and background knowledge.
Progress in Artificial Intelligence (2013).
DOI: 10.1007/s13748-013-0040-3

## Conclusion

This project demonstrates the application of machine learning
for predicting daily bike rental demand using environmental
and seasonal information.
