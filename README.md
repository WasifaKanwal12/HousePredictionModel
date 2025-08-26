# House Price Prediction Project

## Overview
This project implements a machine learning model to predict house prices based on various features such as area, number of bedrooms, bathrooms, stories, and several categorical attributes.

## Dataset
The dataset (`Housing.csv`) contains 545 entries with 13 features:
- **Numerical features**: price, area, bedrooms, bathrooms, stories, parking
- **Categorical features**: mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea, furnishingstatus

## Project Structure
1. Data Loading and Exploration
2. Data Visualization
3. Data Preprocessing
4. Model Training (Random Forest Regressor)
5. Model Evaluation
6. Prediction Function

## Key Results
- **Root Mean Squared Error (RMSE)**: $1,403,563.81
- **R-squared (R²)**: 0.6103

## Dependencies
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Usage
The notebook includes a function `predict_new_house()` to predict prices for new house listings by providing the required features.

## How to Run
1. Mount Google Drive in Colab
2. Load the dataset from the specified path
3. Run all cells sequentially to train the model and make predictions
